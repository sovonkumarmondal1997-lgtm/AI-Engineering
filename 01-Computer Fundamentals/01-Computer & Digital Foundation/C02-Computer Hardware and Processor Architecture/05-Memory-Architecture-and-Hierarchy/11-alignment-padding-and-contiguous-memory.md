# 11 — Alignment, Padding and Contiguous Memory

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core byte-layout arithmetic, alignment, padding, array stride and line-boundary reasoning; introductory ABI and ISA distinctions.

Use the [module README](README.md), [learning-notes workbook](learning-notes.md), [lesson 01 — addresses](01-memory-addresses-address-space-and-addressability.md), [lesson 06 — lines and locality](06-cache-lines-and-spatial-temporal-locality.md) and [lesson 08 — mapping](08-cache-mapping-associativity-and-eviction-intuition.md). The byte-addressable paper models in this lesson are independent of the actual learner's operating system, compiler or processor. No real memory access or programming is required.

## 1. Introduction — why memory layout matters

Imagine arranging boxes along a numbered shelf. A large box may need to begin at a marked position, even when there are empty spaces immediately before that position. The empty spaces are padding; the requirement to start on a mark is alignment. If boxes occupy consecutive shelf positions, their storage is contiguous. These ideas are separate: a continuous row of boxes can start at the wrong mark, and individually aligned boxes may be scattered across the shelf.

Computers store bytes in address spaces. A record can contain fields of different sizes, such as a one-byte status value, a four-byte identifier and a two-byte count. An implementation may leave unused positions between fields so that each field begins at its required alignment. A record may also contain trailing unused bytes so that the next record in an array begins correctly. You need to count all occupied positions, including padding, when planning memory capacity.

Earlier lessons established that the processor can access bytes and that caches hold aligned blocks. Here we study the placement of software data within those blocks. A contiguous array can improve spatial locality when accessed in order, but contiguity alone neither proves alignment nor guarantees a hit. This lesson provides the arithmetic to reason about layout without assuming any particular programming language, hardware timing or cache implementation.

## 2. Learning objectives and depth boundaries

By the end of the lesson, independently:

- Distinguish alignment, natural alignment, internal padding, tail padding, field size, field offset, record size, payload and stride.
- Calculate the smallest aligned address at or above an arbitrary nonnegative address and the padding needed to reach it.
- Draw a record layout from an explicitly declared set of field sizes and alignments; prove each field fits and begins at the required address.
- Calculate a record's size, payload, padding, array stride and absolute field addresses using zero-based indexing.
- Compare two field orders while preserving the field definitions, and explain why size savings may not justify changing an external interface.
- Distinguish contiguous virtual addresses from contiguous physical addresses.
- Calculate the exact byte range and memory blocks touched by a multi-byte access for a specified line size; distinguish crossing a boundary from violating an alignment rule.
- Explain the roles of ABI and ISA, including execution-environment-dependent misaligned accesses in RV32I.
- Complete two fresh record layouts (one reordered comparison), a fresh line-crossing calculation and an independent explanation of alignment versus contiguity.

| Depth | Required treatment |
|---|---|
| Core | Alignment arithmetic, internal/tail padding, invented record model, array addresses, stride, line crossing, virtual/physical distinction |
| Introductory | ABI, ISA, natural alignment, packing, cache effects, serialized representation, data layouts for numeric arrays |
| Deferred | Detailed compiler layout rules, actual language object representations, packed-field access implementation, page translation, DMA allocation, GPU tensor kernels and performance benchmarking |

## 3. Prerequisite diagnostic

Cover the answer column and attempt the prompts first. If a prerequisite fails, revisit the relevant earlier lesson and solve a fresh variant before proceeding.

| Question | Expected result |
|---|---|
| What does a byte address identify? | A byte location, not the value stored there. |
| What is the quotient and remainder of 19 divided by 4? | Quotient 4, remainder 3. |
| What are the decimal values of `0x3F` and `0x40`? | 63 and 64. |
| What is the inclusive range of a 4 B request at 20? | 20–23; exclusive end 24. |
| Which block and offset contain address 23 for 4 B lines? | Block 5, offset 3; block 5 spans 20–23. |
| Does locating a block determine whether it is a cache hit? | No; eligible placement, validity and resident identity are also necessary. |
| Does adjacent virtual memory prove adjacent physical memory? | No; translation can map adjacent virtual regions to nonadjacent physical regions. |
| How many bytes are in 1 KiB? | 1,024 B. |

## 4. Alignment: the starting-address rule

### 4.1 What alignment actually constrains

In a byte-addressed model, a starting address `a` is aligned to a positive integer boundary `k` bytes when:

$$a \bmod k = 0$$

The remainder is zero exactly when `a` is divisible by `k`. Use the **starting address**, not the final address or payload value. A 4 B aligned value starting at 20 occupies bytes 20–23; its last byte does not need to be divisible by four. Address zero is numerically aligned to every positive boundary, but that does not establish whether it is mapped or accessible.

`k = 1` permits every integer byte address. `k = 2` permits even starts; `k = 4` permits starts divisible by four. Power-of-two alignments are typical in the architecture examples in this lesson. The arithmetic of rounding up works for any positive integer `k`; the record model below deliberately restricts field alignments to powers of two.

```text
Byte address:  16 17 18 19 | 20 21 22 23 | 24 25 26 27
4 B boundary:  ^           | ^           | ^
Request at 20: .  .  .  .  | X  X  X  X  | .  .  .  .
Request at 19: .  .  .  X  | X  X  X  .  | .  .  .  .
```

The second request begins at a nonmultiple of four. Both requests are mathematically contiguous byte ranges; only the first is aligned to four. Whether either can be executed is a separate question requiring the access width, instruction, mapped memory and execution environment.

| Address (decimal) | Remainder modulo 4 | Aligned to 4 B? |
|---:|---:|---|
| 16 | 0 | Yes |
| 17 | 1 | No |
| 18 | 2 | No |
| 19 | 3 | No |
| 20 | 0 | Yes |

### 4.2 Round up, do not round to the nearest boundary

Let `a` be a nonnegative integer byte address or offset, and `k` a positive integer alignment in bytes. The next aligned location **at or above** `a` is

$$\operatorname{alignUp}(a,k)=\left\lceil\frac{a}{k}\right\rceil k.$$

The ceiling function returns the smallest integer greater than or equal to its input. The required padding is

$$p=\operatorname{alignUp}(a,k)-a=(k-(a\bmod k))\bmod k.$$

Why the second remainder? If the start is already aligned, `a mod k = 0`. The expression `k - 0` would incorrectly reserve another full boundary. Taking the remainder again returns zero. For a nonzero remainder `r`, the distance to the next boundary is `k-r`. Therefore `0 <= p < k`, and `a+p` is divisible by `k`. No smaller nonnegative padding reaches an aligned location.

| Start a | Alignment k | Remainder | Padding p | Aligned start |
|---:|---:|---:|---:|---:|
| 19 | 4 | 3 | 1 | 20 |
| 20 | 4 | 0 | 0 | 20 |
| 29 | 8 | 5 | 3 | 32 |
| 32 | 8 | 0 | 0 | 32 |
| 33 | 16 | 1 | 15 | 48 |

Example: at address 29 and alignment 8, write `29 = 3×8 + 5`. The next multiple of 8 is `4×8 = 32`. Three intervening positions are 29, 30 and 31. Start 32 is not part of those padding bytes. Verify `32 mod 8 = 0` and that 24, the preceding multiple, is below 29.

For `k = 2^q`, a binary address is divisible by `k` exactly when its lowest `q` bits are zero. Thus 28 (`11100` binary) is 4 B aligned because its two low bits are zero, but is not 8 B aligned because its lowest three bits are `100`. The same reasoning underlies the offset fields in lesson 08. Do not confuse zero cache-line offset with every possible type alignment: the cache line size and type alignment may be different boundaries.

### 4.3 Natural alignment, ABI and ISA

Natural alignment commonly describes an address divisible by the accessed scalar width: a 4 B access at a multiple of four, for example. Size and required alignment are nevertheless separate quantities. A 12 B record may require 4 B alignment rather than 12 B alignment. An ABI (application binary interface) specifies binary-level interoperability conventions, including type sizes, alignments and layouts where applicable. An ISA (instruction set architecture) specifies the machine instructions and their architectural behavior. An execution environment supplies additional rules about valid addresses and supported operations.

For example, the Microsoft x64 ABI describes member alignment, aggregate alignment and rounding a record's size so that successive array elements remain aligned. That is an example of a concrete platform contract, not a universal rule for all languages or ABIs. Actual packing controls, explicit alignment attributes, types and compiler settings matter. The invented ABI in section 5 has its own explicitly stated rules, independent of the host.

For RV32I, a naturally aligned ordinary load/store does not produce an address-misaligned exception. It can still fail for other reasons, such as an inaccessible address. Misaligned loads/stores may succeed (in hardware or through execution-environment handling), or may raise an exception according to the execution environment. A successful misaligned operation is not necessarily atomic or fast. Do not generalize RV32I behavior to all other instruction sets, vector instructions or device accesses. In particular, this is not permission to dereference arbitrary addresses. A paper request at a numerical address is not a machine instruction.

## 5. Invented record layout model

A record is a collection of fields representing related information. For the following problems, use this model only:

- Byte-addressed memory, integer byte offsets, no address wrap. A field occupies a positive integer number of bytes. Field alignment is a positive power of two, supplied independently of size.
- Preserve declared field order. The record alignment `K` is given, is a power of two and is at least every field alignment. Hence each field alignment divides `K`.
- The base address `B` is divisible by `K`. If a proposed base violates that condition, reject it as a record start; do not silently shift it or hide leading allocation padding in the record size.
- Begin the next-free-offset cursor at zero. Place each field at the smallest aligned offset at or above the cursor; fill any intervening bytes with internal padding. Then advance the cursor by the field size.
- Round the final cursor up to `K`. The additional positions are tail padding. The resulting positive record size `T` is also the array stride in a densely stored array of these identical records.
- All record bytes including padding are accounted for. There are no headers, hidden fields, bit-fields, unions, flexible arrays, pointer objects, alignment overrides beyond the given rules, extra array gaps or implementation-specific metadata.
- No value is assigned to padding bytes. Their contents are unspecified by this teaching model; do not assume they are zero.

Why can offsets be aligned instead of absolute addresses? If `B` is divisible by `K`, and `K` is divisible by field alignment `k`, then `B mod k = 0`. Thus `(B+offset) mod k` is equal to `offset mod k`. If a real layout has different assumptions, this shortcut may not hold. The model is not a claim about an arbitrary C struct or Python object.

### 5.1 Layout algorithm and invariants

Use `s_j` for field size, `k_j` for field alignment, `q_j` for the cursor before field `j`, `o_j` for the aligned field offset, and `p_j` for the padding preceding it. All sizes and offsets are measured in bytes.

$$o_j=\operatorname{alignUp}(q_j,k_j)$$
$$p_j=o_j-q_j$$
$$q_{j+1}=o_j+s_j$$

After the last field, let `q_end` be the exclusive end offset before tail padding. Then

$$T=\operatorname{alignUp}(q_{end},K),\qquad p_{tail}=T-q_{end}$$
$$P=\sum_j s_j,\qquad P_{internal}=\sum_j p_j$$
$$T=P+P_{internal}+p_{tail}.$$

Verify these invariants before accepting any result: base and each absolute field start satisfy their required alignment; fields do not overlap; internal padding covers only gaps; the tail completes the record; size is a multiple of `K`; and the next record begins at `B+T`. The size is an exclusive end offset, not the largest occupied offset. In a 12 B record the last offset is 11.

```text
Set cursor = 0
For each field in declared order:
    aligned_offset = alignUp(cursor, field_alignment)
    internal_padding = aligned_offset - cursor
    field_range = aligned_offset .. aligned_offset + field_size - 1
    cursor = aligned_offset + field_size
After last field:
    total_size = alignUp(cursor, record_alignment)
    tail_padding = total_size - cursor
```

This is pseudocode for arithmetic, not a program that accesses memory. Perform the operations on paper first.

## 6. Original worked layout — A, B, C

Record base is decimal 32 (`0x20`), record alignment is 4 B. The three fields are A (size 1 B, alignment 1 B), B (size 4 B, alignment 4 B), C (size 2 B, alignment 2 B). The letter B used as a field label is distinct from the base variable; below use `base` to avoid ambiguity.

**Step 1 — place A.** Cursor 0, alignment 1, aligned offset 0. A occupies offset 0 and absolute address 32. No internal padding. Next cursor is `0+1=1`.

**Step 2 — place B.** Cursor 1, alignment 4. Round up: `ceil(1/4)×4=4`. Padding = `4−1=3 B`, occupying offsets 1–3. B occupies offsets 4–7, absolute addresses 36–39. Next cursor is `4+4=8`.

**Step 3 — place C.** Cursor 8, alignment 2. Offset 8 is already aligned, so no padding. C occupies offsets 8–9, absolute addresses 40–41. Next cursor is `8+2=10`.

**Step 4 — round record size.** `ceil(10/4)×4=12`. Tail padding = `12−10=2 B`, at offsets 10–11 (addresses 42–43).

| Field | Size B | Alignment B | Cursor before | Offset | Internal padding B | Inclusive offsets | Absolute addresses |
|---|---:|---:|---:|---:|---:|---|---|
| A | 1 | 1 | 0 | 0 | 0 | 0 | 32 |
| B | 4 | 4 | 1 | 4 | 3 | 4–7 | 36–39 |
| C | 2 | 2 | 8 | 8 | 0 | 8–9 | 40–41 |

```text
Offset :  0 | 1 2 3 | 4 5 6 7 | 8 9 | 10 11
Contents: A | pad   | B       | C   | pad
Record starts: 32, 44, 56, ... (each divisible by 4)
```

For an expanded byte grid, let I denote internal padding and T denote tail padding:

```text
Offset:     0  1  2  3 | 4  5  6  7 | 8  9 10 11
Address:   32 33 34 35 |36 37 38 39 |40 41 42 43
Occupant:   A  I  I  I | B  B  B  B | C  C  T  T
```

Payload is `1+4+2=7 B`. Internal padding is 3 B, tail padding is 2 B, total padding is 5 B. Check `7+3+2=12 B`. The payload fraction is `7/12 ≈ 58.33%` and padding fraction is `5/12 ≈ 41.67%` of record size. Those fractions use total size as denominator; relative overhead compared with payload would instead be `5/7 ≈ 71.43%`.

Absolute field start checks: `32 mod 1=0`, `36 mod 4=0`, `40 mod 2=0`. Base and size are divisible by 4. Record #1 (zero-based) begins at `32+12=44`. Its B field starts at `44+4=48`. Record #2 starts at 56. No actual language implementation is presumed to use this example.

## 7. Reordering, padding and compatibility trade-offs

Consider the same record with fields ordered B,C,A, all sizes and alignments unchanged, base 32 and record alignment 4 B. Field B starts at offset 0 and ends at 3. C starts at 4 and ends at 5. A starts at 6. End cursor 7 rounds to 8, leaving one tail byte. There is no internal padding.

| Field | Size B | Alignment B | Cursor before | Offset | Internal padding B | Inclusive offsets | Absolute addresses |
|---|---:|---:|---:|---:|---:|---|---|
| B | 4 | 4 | 0 | 0 | 0 | 0–3 | 32–35 |
| C | 2 | 2 | 4 | 4 | 0 | 4–5 | 36–37 |
| A | 1 | 1 | 6 | 6 | 0 | 6 | 38 |

```text
Old order A,B,C: [A I I I][B B B B][C C T T] = 12 B
New order B,C,A: [B B B B][C C A T]         =  8 B
I = internal padding; T = tail padding
```

The new record size is `8 B`, payload still `7 B`, padding `1 B`. Next record begins at 40. Size reduction per record is `12−8=4 B`, or `4/12 × 100 ≈ 33.33%` of the old footprint. For a hypothetical array of 1,000 records, old footprint is 12,000 B, new footprint is 8,000 B and the difference is 4,000 B (3.90625 KiB). This is raw record storage, not whole-program RAM usage or observed process memory savings.

| Metric | Original | Reordered |
|---|---:|---:|
| Payload | 7 B | 7 B |
| Internal padding | 3 B | 0 B |
| Tail padding | 2 B | 1 B |
| Record size / array stride | 12 B | 8 B |
| Payload percentage | 58.33% | 87.5% |

Why not always reorder or pack fields? Existing file formats, network protocols and ABI contracts may require fixed offsets. Old readers could interpret an identifier as another field or step through the wrong stride. A compiler may have platform-specific requirements; altering layout may require coordinated changes, explicit serialization and migration. Reducing padding can help footprint and locality, but memory layout must still satisfy correctness and compatibility.

A separate hypothetical packed representation could store A,B,C consecutively at offsets 0,1,5 with no padding and a seven-byte stride. This is **not** a valid record under the original ABI model: the 4 B aligned field at offset 1 and the 2 B aligned field at offset 5 violate their declared alignments for an aligned base of 32. To use a byte-packed protocol, a decoder must honor the actual protocol and language/platform rules (e.g., decode bytes into properly aligned objects rather than assuming a raw packed buffer can be accessed as a native object). No specific compiler packing command is required here. Packing and reordering are different operations; both require an explicit contract.

## 8. Contiguous memory and array stride

### 8.1 Consecutive addresses in a stated address space

A range is contiguous if all byte addresses from its start through its inclusive end are part of the range, with no missing addresses. A contiguous array of equal-size scalar elements has no gaps between element representations; a contiguous array of our records has no gaps between records, but each record can contain internal and tail padding. Contiguity does not require meaningful payload at every byte. The whole record, including padding, occupies a contiguous region.

For an array with `n` elements, base `base`, equal element size `e` bytes and stride `s` bytes, use zero-based index `i`:

$$a_i=base+i\times s,\qquad 0\le i<n$$
$$\text{element range}=[a_i,a_i+e-1].$$

In a densely stored array `s=e`, where `e` means the entire element representation (including record padding). For `n>0` the total footprint is `n×e` and the inclusive end is `base+n×e−1`. An empty array occupies zero modeled bytes; it has no element or inclusive last byte. For a positive strided view with `s>=e`, the span from the first byte to the last byte of `n>0` elements is `(n−1)s+e`, not always `n×s`. This is a range span, not a claim that the view owns the entire underlying buffer. For strided views the gaps need not be accessed or owned by the view.

### 8.2 Original contiguous scalar example

Four 4 B elements beginning at decimal 64; stride 4 B. Base is 4 B aligned. For zero-based index 2, `64+2×4=72`. Element #3 is the fourth element, starting at 76.

| Index | Start calculation | Start | Inclusive range |
|---:|---|---:|---|
| 0 | 64 + 0×4 | 64 | 64–67 |
| 1 | 64 + 1×4 | 68 | 68–71 |
| 2 | 64 + 2×4 | 72 | 72–75 |
| 3 | 64 + 3×4 | 76 | 76–79 |

```text
Addresses: [64 65 66 67][68 69 70 71][72 73 74 75][76 77 78 79]
Elements:  [    0     ][    1     ][    2     ][    3     ]
```

Total 16 B, inclusive last address 79, exclusive end 80. For a separate view containing elements of size 4 B at 64, 72, 80 (stride 8 B), payload is 12 B and addressed span is `2×8+4=20 B` (64–83). Four-byte gaps are not part of the three element payloads. Every start in this view is 4 B aligned, although the selected elements are not contiguous. By contrast a sequence of 4 B elements starting at 65, 69, 73 is contiguous but none of those starts is 4 B aligned.

### 8.3 Arrays of records

The original A,B,C record has size 12 B. A three-element array at 32 occupies 36 B, addresses 32–67, exclusive end 68. For field C of record #2 use `32+2×12+8=64`. Its range is 64–65. Formula for arbitrary field offset `o_j` is `base+i×T+o_j`, with range extended by field size minus one. Check that each index is valid before applying the formula. A numerically computable out-of-range index does not become a legal element.

| Record index | Start | Full byte range | B field start | C field start |
|---:|---:|---|---:|---:|
| 0 | 32 | 32–43 | 36 | 40 |
| 1 | 44 | 44–55 | 48 | 52 |
| 2 | 56 | 56–67 | 60 | 64 |

Tail padding is why a stride of 10 B, the cursor before final rounding, is wrong here: the next base would be 42, not divisible by 4. Dropping tail padding violates the model even though the first record's fields were aligned. Verify alignment for every element algebraically: both `base` and `T` are multiples of `K`, so `base+i×T` is always a multiple of `K` for an in-range integer index.

### 8.4 Virtual and physical contiguity

Ordinary software typically addresses virtual memory. Translation maps virtual regions to physical storage where present. Consecutive virtual addresses need not correspond to consecutive physical addresses across mapping boundaries. Use a conceptual four-byte-region mapping solely for illustration, not a real page-size claim:

```text
Virtual addresses             Physical addresses (fictional)
100..103  ------------------>  400..403
104..107  ------------------>  800..803
108..111  ------------------>  404..407

Virtual range 100..111 is contiguous; translated regions
are not in consecutive physical-address order.
```

A physical address space can also contain unmapped regions and device mappings. Do not assume an arbitrary physical address is installed DRAM. Detailed translation, page tables, allocation guarantees, pinned memory and DMA requirements belong to later modules. Use the phrase "contiguous in the declared address space" in diagrams and evidence. Do not inspect physical addresses to prove virtual contiguity.

## 9. Cache-line boundaries and multi-byte accesses

### 9.1 Derive the crossing condition

Alignment is a property of the start relative to a required boundary. Line crossing is a property of an entire byte range relative to the cache-line size `L`. Specify both. For a positive access width `w` bytes at address `a`, let `end=a+w−1`. Check that the complete range fits within the declared address space before evaluating blocks (lesson 01). Then:

$$b_{first}=\left\lfloor\frac{a}{L}\right\rfloor,\qquad b_{last}=\left\lfloor\frac{a+w-1}{L}\right\rfloor$$
$$n_{blocks}=b_{last}-b_{first}+1$$

A request touches more than one block exactly when `b_last > b_first`. With offset `o=a mod L`, there are `L−o` bytes remaining in the first block, including the requested start. The equivalent condition is `w > L−o` (or `o+w > L`). Equality means the access ends on the final byte of the first block, not across the boundary. The formulas also handle a request spanning more than two blocks. These results count **distinct address ranges** in the declared linear address space; they are not a prediction of hardware transactions or hit/miss events.

### 9.2 Original crossing example — address 67

First declare `L=4 B`, width `w=4 B`, decimal starting address 67. The range is 67–70 inclusive. Block `floor(67/4)=16` starts at 64 and ends at 67. Block `floor(70/4)=17` starts at 68 and ends at 71. Offset in block 16 is `67 mod 4=3`. Only `4−3=1 B` remains in the first block. The other three requested bytes belong to the next block.

```text
Block:        16          | 17
Byte:         64 65 66 67 | 68 69 70 71
Requested:    .  .  .  X  | X  X  X  .
```

A 4 B access beginning at 64, 68, 72 or 76 in this model touches exactly one block because its start is 4 B aligned and its width equals the line size. Now change **only** the line size to 16 B in a separate synthetic model. Address 67 still has `67 mod 4=3`, so the request remains unaligned to 4 B. But `floor(67/16)=4` and `floor(70/16)=4`; the entire access lies in block 4, range 64–79. No line crossing.

| Start a | Width w (B) | Line size L (B) | Inclusive request | Blocks | 4 B aligned start? |
|---:|---:|---:|---|---|---|
| 64 | 4 | 4 | 64–67 | 16 | Yes |
| 67 | 4 | 4 | 67–70 | 16, 17 | No |
| 67 | 4 | 16 | 67–70 | 4 | No |
| 60 | 4 | 64 | 60–63 | 0 | Yes |
| 63 | 4 | 64 | 63–66 | 0, 1 | No |
| 64 | 8 | 4 | 64–71 | 16, 17 | Yes |

The last row is also naturally aligned to 8 B and still spans two 4 B lines. Thus neither aligned nor unaligned alone answers the crossing question. The 4 B and 16 B models here are arithmetic models. Real cache-line sizes are architecture-specific, and physical cache indexing can require translation. These examples do not establish actual data-access permissions or physical line counts across virtual page boundaries.

### 9.3 What happens in a cache when a request crosses a line?

In a typical cache the data required by a multi-byte request may belong to different blocks. A hardware implementation can service the request with multiple internal accesses, use specialized split-access mechanisms, or reject an unsupported access. If a block is already resident it may not need a line fill. If an instruction traps, the modeled memory operation may never complete in the assumed form. The number of blocks touched is therefore not automatically the number of misses, line fills, bus transactions, cycles or architectural instructions.

For a controlled illustration only, assume a cold cache with 4 B lines, enough eligible capacity for blocks 16 and 17, and a hypothetical service procedure that fetches each required block once. The 4 B request at 67 then requires two line fills: `2×4=8 B` of modeled fill payload, compared with four requested bytes. If block 16 is already valid and resident, only block 17 needs a fill under the same assumptions. If both are resident, no fill is needed. These are conditional predictions, not real CPU behavior.

Model M in lessons 06–08 accepts **one-byte** reads only. To study the effect with M, explicitly replace a conceptual wider request by a separate synthetic sequence of four one-byte reads `[67,68,69,70]`. This is not claiming a hardware load decomposes in exactly this way. With cold direct-mapped model D, block 16 maps to set 0 and block 17 maps to set 1, so the trace is M,M,H,H with 8 B total fill traffic. Each byte belongs to the following set and offset:

| Step | Byte address | Block | Set | Offset | Result | Fill bytes |
|---:|---:|---:|---:|---:|---|---:|
| 1 | 67 | 16 | 0 | 3 | M | 4 |
| 2 | 68 | 17 | 1 | 0 | M | 4 |
| 3 | 69 | 17 | 1 | 1 | H | 0 |
| 4 | 70 | 17 | 1 | 2 | H | 0 |

One can verify the sequence with the canonical model's equations: `b=floor(a/4)`, `i=b mod 4`, `t=floor(b/4)`, `o=a mod 4`. Both blocks have tag 4, but they are in different sets. The trace's hit rate is `2/4=50%` for four byte requests, not a hit rate for a single wider architectural load. Do not alter the model's definition or merge the byte trace with the later graded fixtures.

### 9.4 Line-size trade-offs and useful data density

Consider a hypothetical array of the original 12 B records starting at 32. For B fields of the first four records, the starts are 36, 48, 60 and 72. In an independent 16 B line model these occupy blocks 2,3,3,4. The corresponding B fields in the reordered 8 B layout start at 32,40,48 and 56, occupying blocks 2,2,3,3. Each field is four bytes and none crosses a 16 B boundary. The two layouts touch three versus two distinct blocks for that field scan. Under a cold, sufficiently capacious cache with no intervening eviction and one fill per distinct block, the fill payloads would be 48 B versus 32 B, for the same 16 B of field payload. This conditional calculation illustrates spatial density, not a measured performance gain. Real results depend on the complete workload, field access order, prefetch, alignment, replacement, shared activity and cache topology.

## 10. Second worked layout — verify the roadmap exercise

Try first: three fields in order X (size/alignment 2/2), Y (1/1), Z (4/4), base 16, record alignment 4 B. Draw offsets and calculate the record size before reading the explanation.

X starts at offset 0, occupies offsets 0–1, cursor 2. Y starts at 2, occupies offset 2, cursor 3. Z must start at a multiple of 4, so offset 3 is internal padding. Z starts at 4, occupies 4–7, cursor 8. The cursor is already aligned to 4, so tail padding is zero.

```text
Offset:   0  1  2  3 | 4  5  6  7
Address: 16 17 18 19 |20 21 22 23
Occupant: X  X  Y  I | Z  Z  Z  Z
```

| Field | Size/alignment B | Offset | Absolute start | Preceding padding B |
|---|---|---:|---:|---:|
| X | 2/2 | 0 | 16 | 0 |
| Y | 1/1 | 2 | 18 | 0 |
| Z | 4/4 | 4 | 20 | 1 |

Payload = 7 B; internal padding = 1 B; tail padding = 0 B; size = 8 B. Next record begins at 24. The absolute starts satisfy `16 mod 2=0`, `18 mod 1=0` and `20 mod 4=0`. Record #1's field starts are 24,26,28, satisfying the same alignments. This is a complete check of both field placement and array stride.

## 11. Engineering relevance — when layout becomes important

### 11.1 Software and systems engineering

A binary file may prescribe byte offsets independently of a language's native object layout. A network message may specify byte order, field widths and an exact serialized size. A native record may have padding and different field offsets. Treat the serialization format as a separate contract. Endianness concerns byte significance inside a multi-byte value; alignment concerns where the value begins; padding concerns reserved layout bytes. Changing one does not automatically change the others. Never read a binary record by assuming its padding, endianness or native layout matches the sender. Padding contents can be unspecified; explicitly serialize defined fields rather than exposing unused bytes.

An array of records (AoS) groups fields of each logical object together. A structure of arrays (SoA) groups each field into its own array. For many operations that read every field of one object, a record-based layout can be convenient. For a scan of only one field across many objects, a field-wise array can make useful bytes adjacent. Neither is universally faster; different computations, update patterns, vectorization, external formats and allocation costs may favor different choices.

```text
AoS (logical groups): [A0 B0 C0] [A1 B1 C1] [A2 B2 C2]
SoA (logical groups): A:[A0 A1 A2] B:[B0 B1 B2] C:[C0 C1 C2]
```

The boxes show grouping only, not actual field widths or padding. Each SoA array must satisfy its own allocation and element-alignment requirements. The arrays need not share one contiguous region. Avoid confusing this illustration with the specific A,B,C byte layouts above.

### 11.2 Data engineering and AI infrastructure

Column-oriented analytical processing often benefits from scanning the fields actually used by a query instead of accessing every record field. An array or tensor library can represent data with element sizes and strides. A contiguous dense numeric buffer differs from a strided view or a collection of references to separate objects. A matrix traversal can reuse adjacent elements when its inner-loop direction matches the memory layout. These facts help explain why preprocessing, copies, batching, representation and data movement matter in an ML pipeline.

For an explicitly synthetic row-major 2×3 matrix of 4 B scalars starting at decimal 128, define row stride 12 B and column stride 4 B. Then `a(r,c)=128+r×12+c×4`, for `0<=r<2` and `0<=c<3`. Element `(1,2)` starts at `128+12+8=148`; the six elements occupy 128–151, 24 B. A transposed *view* can change index interpretation and strides without moving the original payload, depending on library operations. Do not infer a library's actual layout, allocation, GPU placement or copying behavior without its contract. Detailed tensor-library semantics are deferred.

For capacity planning, a million synthetic records reduced from 12 B to 8 B would save `1,000,000×4=4,000,000 B` (4 MB, approximately 3.8147 MiB) of record representation under the given layout. Real service memory also includes allocators, object headers, indexes, runtime metadata, intermediate buffers and potentially multiple copies. A footprint prediction is not a cost reduction guarantee or a measured latency improvement. Measure appropriate workload boundaries in later benchmarking study before claiming production benefit.

## 12. Guided practical activity — construct and verify a byte grid

### 12.1 Safety, tools and evidence

Use paper, a text editor and a basic calculator. All addresses are abstract numbers. Do not read or write arbitrary pointers, raw physical addresses, memory belonging to another process or memory-mapped devices. Do not change compiler packing settings, firmware, memory configuration or OS memory policy. No large allocations, external simulator, elevated privileges or paid compute are necessary. Keep evidence in a private learner workspace; record only synthetic fields and values. A completed paper execution is acceptable if recorded as such. A predicted table and an independent observation are distinct; never label the provided answer as an observed learner result.

Use the layout worksheet in section 7.1 of [learning-notes.md](learning-notes.md) and its lesson 11 entry. Record the model, base, field order, sizes/alignments, `K`, line size, route (paper), timestamp, original prediction, independently executed grid, comparison, correction and retest. Write the prediction before checking any reference answers.

### 12.2 Procedure

1. On a blank sheet, draw a row of 24 numbered byte boxes starting at base 96. Declare the record alignment to be 8 B. For this synthetic record Q size/alignment 1/1, R 2/2 and S 8/8, predict the size, padding, field starts and second-record start. Stop at the actual rounded record end, not the 24-box drawing length.
2. Independently execute the placement procedure using labeled paper cards: place Q in the first box, move a cursor until the next offset is divisible by R's alignment, place R, then repeat for S. Mark skipped boxes I. Mark the final rounding positions T. Record the resulting grid separately from the prediction.
3. Check every absolute field start, account for every byte exactly once and compute size by the payload-plus-padding identity. Verify the second record start and all field starts in that record. Compare to your original prediction. Do not erase an incorrect first result.
4. Predict a different arrangement S,R,Q under the same model; repeat the physical placement procedure from an empty grid. Compare size and padding. Explain the compatibility restriction and whether reordering is permissible only in this fictional model or in a specified actual protocol.
5. Use a separate synthetic line size 4 B. Examine a 4 B requested range beginning at 99. Enumerate its addresses and touched blocks, then independently verify with quotient and remainder. Repeat with 16 B lines. State the natural alignment status and why line-crossing counts do not establish actual execution.
6. Invent a new record with at least three different field specifications and an appropriate aligned base, then solve it twice (arithmetic and grid). Compare an allowed reordered variant. Use a fresh boundary example with a specified line size. Record what changed, what remains unknown and an engineering use case.

### 12.3 Expected guided reference (open only after recording)

Q,R,S at base 96: Q offset 0, I at 1, R offsets 2–3, I at 4–7, S offsets 8–15. Cursor 16, no tail padding. Payload `1+2+8=11 B`, internal padding `1+4=5 B`, size 16 B. Starts 96,98,104, next record 112. S,R,Q: offsets S=0–7, R=8–9, Q=10, tail 11–15; payload 11 B, internal padding zero, tail 5 B, size also 16 B. Reordering changes where the padding appears but does not reduce size in this case. The example prevents the mistaken claim that reordering always reduces footprint.

Request at 99 covers 99–102. With 4 B lines, blocks 24 (96–99) and 25 (100–103) are touched; with 16 B lines, only block 6 (96–111) is touched. Start 99 is not 4 B aligned. Compare each computed item to your own execution evidence. This is a reference result, not an observation.

| Evidence field | Learner entry (complete independently) |
|---|---|
| Model, base, order and line size | ___ |
| Original prediction and timestamp | ___ |
| Paper execution grid and route | ___ |
| First divergent field/byte, if any | ___ |
| Cause and corrected calculation | ___ |
| Fresh retest and evidence path | ___ |
| Engineering trade-off and limitations | ___ |
| Mastery score (0/1/2) | ___ |

If prediction and execution agree, document the independent checks instead of inventing an error. The module-wide requirement for a documented correction may be fulfilled with a separately labeled controlled mistake elsewhere in the notes. If you cannot solve a fresh variant, keep mastery unassessed or incomplete and revisit the relevant subsection.

## 13. Common mistakes and systematic troubleshooting

| Mistake | Why it fails | Correction |
|---|---|---|
| Alignment always equals size | Record and instruction contracts may specify different boundaries. | Read the declared alignment independently. |
| Padding always equals alignment | Already aligned positions require no padding; otherwise padding is smaller than boundary. | Use the double-remainder rule. |
| Round to nearest multiple | It can place a field inside earlier bytes. | Round upward only. |
| Align the last byte instead of start | The rule applies to the beginning of the field/access. | Verify the starting address. |
| Align relative offsets with an unaligned base | Absolute addresses can still violate requirements. | Establish base alignment first. |
| Count the last offset as record size | Off-by-one error. | Use the exclusive end offset. |
| Ignore tail padding | The next record may start at an unaligned base. | Round final cursor to record alignment. |
| Assume padding is zero-filled | Contents are unspecified in this model. | Do not interpret unused bytes as data. |
| Assume aligned means contiguous | Separate aligned objects may have gaps. | Inspect stride and range separately. |
| Assume contiguous implies physical contiguity | Address translation can separate physical regions. | Name the address space; mark physical mapping unknown. |
| Assume misaligned always traps or always works | ISA, instruction and execution environment determine behavior. | Consult the exact platform contract. |
| Count touched blocks as actual misses | The blocks may already be resident. | Declare cache state and access model. |
| Assume a smaller record always improves performance | Other workload effects may dominate. | Treat footprint as one hypothesis; measure later. |
| Use the toy ABI for Python or arbitrary C objects | Native layouts depend on implementation and types. | Keep the fictional contract distinct. |

Debug in dependency order. First check base, field definitions and the record alignment, then verify cursor advancement one field at a time. The first differing aligned offset usually reveals the earliest arithmetic error. Next check exclusive versus inclusive endpoints, payload/padding conservation, tail rounding and next start. Only after the record is correct should you compute array positions and cache-line intersections. Record the first divergence, rather than merely replacing the final answer.

## 14. Independent practice questions

Work without the solutions. State the assumptions, intermediate values and units. These practice problems are distinct from the module's later graded project and final practical. All record questions use the invented ABI, not a language-specific compiler. All addresses are decimal unless marked `0x`.

1. Is address 45 aligned to 1, 2, 4 or 8 B? Show remainders.
2. Round address 29 upward to the nearest 16 B boundary. List the padding byte addresses.
3. Round 48 upward to an 8 B boundary. Explain why adding eight bytes is incorrect.
4. Address `0x34`: find decimal value and determine whether it is aligned to 4 and 8 B.
5. Explain the difference between alignment and natural alignment for a synthetic 12 B record with record alignment 4 B.
6. Lay out fields A 1/1, B 8/8, C 2/2 at base 40, K=8. Find offsets, internal/tail padding, total and second start.
7. Reorder the fields in question 6 as B,C,A. Compute all offsets, total, savings per record and explain the compatibility concern.
8. Lay out P 2/2, Q 4/4, R 1/1 at base 20, K=4. Find field starts and size, payload and padding.
9. For question 8, is base 22 admissible? Explain why the same aligned offsets do not automatically repair that base.
10. A contiguous scalar array has five 2 B elements at base 100. Find element #3's start/range and total footprint.
11. A positive-stride view has three 2 B elements at base 100 with stride 6 B. Find starts, payload and span. Are the selected elements contiguous?
12. Use question 6's original layout. Find field C of record #3 for an array of four records at base 40; give its inclusive byte range.
13. Calculate the byte range and block IDs for a 4 B access at address 31, L=16 B. Check natural alignment.
14. Repeat question 13 with start 32. Compare crossing and alignment.
15. Calculate the range and number of blocks for a 10 B request at 14, L=4 B. List the block IDs.
16. For a cold canonical direct-mapped M run, decompose the independent byte-read sequence `[15,16,17,18]` and predict H/M, fills and hit rate. Explain why this is not a wider-load timing prediction.
17. Explain how a contiguous virtual buffer can have nonconsecutive physical mappings. Is a cache-line crossing enough to infer a page crossing?
18. Compare a byte-packed external format with a native padded record. Explain at least two trade-offs and how to avoid making unsafe layout assumptions. Relate one trade-off to a numeric array or ML data-processing pipeline.

## 15. Worked answers and independent verification

1. `45 mod 1=0`, `mod 2=1`, `mod 4=1`, `mod 8=5`; aligned only to 1 B among these choices.
2. `29 mod 16=13`, padding `16−13=3`, next start 32. Padding addresses 29,30,31. Check 32 is divisible by 16.
3. `48 mod 8=0`, next start 48, padding 0. 56 would be aligned but is not the smallest aligned address at or above 48.
4. `0x34=3×16+4=52`. Remainders 0 modulo 4, 4 modulo 8: 4 B aligned, not 8 B aligned.
5. Size is 12 B, required record start is a multiple of 4. The record need not begin on a multiple of 12. Natural alignment is commonly a scalar-width rule; do not substitute it for the stated record ABI.
6. Cursor sequence: A offset 0, next 1; B aligned offset 8, pad 7, next 16; C offset 16, next 18. Round 18 to 24; tail 6. Payload 11 B, padding 13 B, size 24 B. Absolute starts 40,48,56; second record 64. `24=11+7+6`.
7. B at 0–7, C at 8–9, A at 10; cursor 11 rounds to 16. Internal padding 0, tail 5, size 16 B. Saves 8 B per record. Offsets and stride change, so existing ABI/protocol consumers may become incompatible. A space saving alone does not authorize reordering.
8. P at offsets 0–1, cursor 2; Q at 4–7, internal padding offsets 2–3; R at 8, cursor 9; tail offsets 9–11. Absolute starts 20,24,28. Size 12 B, payload 7 B, internal padding 2 B, tail 3 B. Second record starts at 32.
9. No: `22 mod 4=2`. Even with correct relative offsets, Q would start at 26, which violates its 4 B alignment. Reject the base rather than adding undocumented leading padding.
10. Start `100+3×2=106`, range 106–107. Total `5×2=10 B`, complete array range 100–109.
11. Starts 100,106,112; payload `3×2=6 B`; span `(3−1)×6+2=14 B`, range 100–113. Selected elements have gaps; they are not contiguous, even though each start is 2 B aligned.
12. Original record stride 24 B, C offset 16. Record #3 starts at `40+3×24=112`, C starts at 128, range 128–129. The fourth record is valid for a four-element array.
13. Range 31–34; first block 1 (16–31), last block 2 (32–47); two blocks. `31 mod 4=3`, not naturally aligned for a 4 B request.
14. Range 32–35, block 2 only; `32 mod 4=0`. It is naturally aligned and does not cross a 16 B line. This result does not imply that alignment and crossing are universally equivalent.
15. Range 14–23, first block 3, last block 5; blocks 3 (12–15), 4 (16–19), 5 (20–23). Three blocks. Enumerating two bytes in block 3, four in block 4 and four in block 5 confirms ten bytes.
16. Blocks `[3,4,4,4]`, offsets `[3,0,1,2]`, sets `[3,0,0,0]`, tags `[0,1,1,1]`; cold M,M,H,H. Two fills = 8 B, hits `2/4=50%`. A sequence of one-byte requests is an independent model; a real wider load may follow different microarchitectural rules.
17. Translation maps virtual regions to physical frames. Consecutive virtual regions can be backed by nonadjacent physical ranges. Line and page boundaries are different; without page size, base and address-space context, line crossing does not establish page crossing.
18. Packed formats may reduce representation size but can place fields at addresses unsuitable for native accesses. Padded layouts can satisfy alignment and ABI requirements but consume more space. Reordering can break compatibility; padding bytes must not be treated as defined payload. Decode the specified serialized fields, verify their byte order and sizes, and construct valid typed representations. Numeric array layout and stride can affect locality and copy overhead, but actual performance requires evidence.

For numerical verification, repeat one calculation with explicit byte enumeration and one with the formulas. For each record, make a labeled grid with exactly `T` boxes; check absolute starts, nonoverlap, payload sum and next start. For block-crossing questions, count blocks by listing the distinct quotient for every requested byte, independently of the first/last formula. For question 16, use model D's four resident-slot cards and cold reset, not a copied answer key. Your observed route and resulting ledger belong in the learning notes.

## 16. Fresh mastery assessment and remediation

Complete these tasks on a new sheet before reading the reference checks. These are lesson-level mastery tasks, not the module-wide final assessment. You must demonstrate all required competencies independently. The two fresh layout cases include a reorder comparison; the crossing case and oral explanation are separate. Use score 0 (not demonstrated), 1 (partial or assisted), 2 (independently correct and explained), consistent with the module README. Do not award yourself 2 for copying a solution. After an error, correct the concept and solve a genuinely fresh variation.

### Task A — fresh record layout

Base 48, K=8. Fields X size/alignment 2/2, Y 8/8, Z 1/1. Draw the entire record. Determine relative offsets, absolute ranges, internal padding, tail padding, payload, total size and field Y's start in record #1. Check the next base's alignment.

### Task B — fresh layout with reordered fields

Base 64, K=4. Fields U 1/1, V 4/4, W 1/1, X 2/2. First solve U,V,W,X, then V,X,U,W using exactly the same field specifications. For both, draw every byte and compute the footprint of a five-element contiguous record array. State the absolute footprint difference, whether all starts remain aligned, and one reason the order might not be changeable.

### Task C — fresh line crossing

A synthetic six-byte request starts at decimal 46 in a 512 B byte-addressed range. L=16 B. Find inclusive end, exclusive end, offset, first and last block, block ranges and bytes requested in each block. Check alignment to a separately stated boundary of 2 B and 4 B. Repeat the block calculation for L=8 B. State why the geometric result is not a count of actual hardware transactions. Do not execute a six-byte load or claim natural alignment without a specified instruction/type contract.

### Task D — conceptual explanation and independent variation

Explain alignment, padding and contiguity separately. Construct two counterexamples: an aligned but noncontiguous set of elements, and a contiguous but unaligned range of elements. Draw a virtual-to-physical mapping with nonadjacent physical frames. Explain when a footprint-saving reordering might be acceptable and when it is incompatible. Explain why neither natural alignment nor a one-line access implies an address is permitted. Complete the independent invented-record example in the learning notes with evidence and a fresh line-crossing calculation.

### Reference checks (read only after completing the tasks)

**A:** X offsets 0–1, absolute 48–49. Internal padding offsets 2–7 (6 B). Y offsets 8–15, absolute 56–63. Z offset 16, absolute 64. Cursor 17 rounded to 24; tail offsets 17–23 (7 B). Payload 11 B, size 24 B, padding 13 B. Record #1 starts at 72, Y starts at 80. Both base and stride are divisible by 8.

**B:** U offset 0; internal padding 1–3; V offsets 4–7; W offset 8; internal padding 9; X offsets 10–11; cursor 12, no tail. Size 12 B, payload 8 B, internal padding 4 B. Absolute field starts 64,68,72,74. Reordered V offsets 0–3, X offsets 4–5, U offset 6, W offset 7; total 8 B, no padding. Absolute field starts 64,68,70,71 respectively. Five original records = 60 B; five reordered = 40 B; savings 20 B. Both bases/strides satisfy K=4. An external format can fix offsets and stride.

**C:** Range 46–51, exclusive end 52. L=16, offset 14, blocks 2 (32–47) and 3 (48–63). Two requested bytes 46–47 in block 2 and four bytes 48–51 in block 3. Start divisible by 2, not 4. L=8, offset 6, blocks 5 (40–47) and 6 (48–55), again two and four requested bytes. A cache may already have either line, and a real instruction or environment may not permit this access.

**D:** A valid example of aligned noncontiguous elements is 4 B elements starting at 16 and 24; a valid contiguous but 4 B unaligned example is 4 B elements starting at 17 and 21. Your examples need not match these. A correctly explained virtual mapping must not imply the physical frames are consecutive. Your layout evidence should include explicit field rules, an independent byte grid, arithmetic, a comparison, correction/retest if applicable and an engineering limitation.

If Task A or B fails, return to section 5 and reproduce the cursor ledger on a fresh set of fields. If Task C fails, revisit section 9 and enumerate every byte before applying the formula. If Task D fails, redraw the address-space diagram and explain the distinctions without notes. Ask for feedback only after making your own attempt. Revisit weak concepts at the phase review, and before the module-wide fresh assessment.

## 17. Summary and mastery checklist

Alignment is a start-address constraint. Padding is reserved space required by a layout model, and contiguous storage means adjacent addresses in a specified space. Internal padding separates fields; tail padding makes the next record start satisfy the required alignment. Compute with exact byte offsets and verify with a grid. A smaller layout may improve data density, but correctness and binary compatibility take precedence. A line crossing describes a geometric intersection, not a guaranteed miss, trap, cycle count or hardware transaction. Virtual contiguity does not prove physical contiguity.

- [ ] I can derive the round-up and padding formulas, including the already-aligned case.
- [ ] I can explain natural alignment, ABI, ISA and execution-environment differences.
- [ ] I can independently reconstruct the original A,B,C and reordered layouts.
- [ ] I can verify payload, internal/tail padding, total size and absolute field alignment.
- [ ] I can calculate dense array stride and positive-stride view span without off-by-one errors.
- [ ] I can distinguish alignment, contiguity and cache-line crossing.
- [ ] I can independently solve the two fresh layout cases and the crossing problem.
- [ ] I can explain virtual versus physical contiguity, layout compatibility and limitations.
- [ ] I have preserved independent prediction, paper execution and verification evidence in my notes.

Record the lesson 11 competency score and evidence path in the learning-notes workbook. Do not progress on the assumption that reading alone establishes mastery. Review phase 4 with the subsequent NUMA and ECC lessons before the module lab. The next scheduled lesson is `12-memory-controllers-and-numa-awareness.md`; it connects controller and channel concepts to local and remote memory access. Do not undertake real memory placement experiments here.
