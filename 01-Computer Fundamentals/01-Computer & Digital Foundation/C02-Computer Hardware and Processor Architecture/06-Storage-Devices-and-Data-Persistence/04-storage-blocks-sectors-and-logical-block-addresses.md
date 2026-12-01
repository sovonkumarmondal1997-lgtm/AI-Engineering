# 04 — Storage Blocks, Sectors and Logical Block Addresses

**Version:** 1.0 · **Depth:** Core (with explicitly marked awareness and deferred material)  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`

**Navigation:** [Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous topic](03-sata-nvme-and-pcie-storage-interfaces.md) · [Lab safety](Labs/README.md) · [Project acceptance](Projects/project-acceptance-criteria.md) · [Next topic](05-ssd-controller-flash-translation-layer-and-trim.md)

## 1. Introduction, importance and outcomes

Imagine a storage device as a large numbered collection of equally sized boxes. Each box contains bytes, and a number identifies which box you want. The number is not the data inside the box. It is an address. A disk or SSD does not need to expose its platter coordinates or NAND cell locations to a program for that program to store and retrieve files. Instead, the operating system and storage device cooperate through layers of abstraction. A logical block address (LBA) identifies a block in an exposed storage address space. An LBA is not a byte count, a filename, a RAM address or a physical NAND page number.

In Topic 01 you learned why mechanical positioning matters, in Topic 02 why NAND pages and erase blocks have different roles, and in Topic 03 how commands and data cross storage interfaces. This lesson answers the next question: how does a command identify the part of storage it requests? You will work with numbers and diagrams before any optional read-only inspection. The models are intentionally small enough to solve with a pencil, not a reason to send raw I/O commands.

Why this matters: an incorrect endpoint can select bytes outside a requested range; confusing 512-byte address units with 4096-byte units produces an eightfold offset error; mixing marketing capacity with filesystem available space leads to bad provisioning decisions. A database, filesystem, data pipeline or AI training system may issue requests that are larger or smaller than the preferred underlying granularity. Knowing which layer a number describes lets you reason about performance and reliability without inventing device behavior.

By the end, independently:

- Distinguish a logical address, block contents, device-reported physical sector size, file offset, filesystem allocation unit, and internal NAND geometry.
- Classify 512n, 512e and 4Kn sector formats and explain why one 4 KiB request can cover different numbers of logical blocks.
- Derive byte capacity and the last valid address from logical block count and size, including decimal and binary conversions.
- Translate a start LBA and block count into inclusive and exclusive byte boundaries; reject invalid, empty or out-of-range requests before doing arithmetic on their contents.
- Reverse a valid byte offset into LBA and in-block offset using quotient and remainder.
- Explain a simple 512e alignment and read-modify-write (RMW) model, without assuming exact physical layout or performance.
- Explain an NVMe namespace and the distinction between controller identity and namespace identity at awareness depth.
- Record assumptions, units, independent calculation and evidence type; complete the four noncompensatory mastery checks.

The expected learning output is a diagram, a worked worksheet, a boundary check, an alignment explanation and a corrected entry in your learning journal. No hardware purchase, new software, privileged access, device write, namespace management or benchmark is required.

## 2. Prerequisites, notation and safe working boundary

Recall Module 02 (number systems and data representation), Module 04 (CPU organization and byte addresses), Module 05 (memory hierarchy) and Topics 01–03. A CPU byte address identifies a location within an address space defined by the memory system; a storage LBA identifies a logical block in a particular storage address space. These are separate numbering systems. Both can start at zero without referring to the same bytes. The operating system coordinates data movement between them.

### 2.1 Closed-notes readiness diagnostic

| Recall question | Your attempt |
|---|---|
| How many bits are in one byte? | |
| Convert 4 KiB into bytes and bits. | |
| What is `0x10` in decimal? | |
| What are quotient and remainder when 19 is divided by 8? | |
| How is a NAND erase block different from a page? | |
| Is NVMe the same thing as PCIe or M.2? | |
| Does a read served by RAM prove the physical device was accessed? | |

After attempting: 8; 4096 B and 32768 bits; 16; quotient 2 remainder 3; page-level read/program intuition versus erase-block erasure; no, command architecture, interconnect and form-factor ecosystem are distinct; no. Explain each in your own words. Remediate before the relevant exercise if you cannot answer independently.

### 2.2 Notation and units

| Symbol | Meaning |
|---|---|
| B, b | byte, bit (1 B = 8 b) |
| kB, MB, GB, TB | 10³, 10⁶, 10⁹, 10¹² B |
| KiB, MiB, GiB, TiB | 2¹⁰, 2²⁰, 2³⁰, 2⁴⁰ B |
| N | Number of logical blocks in the selected address space, positive integer |
| S | Logical block data size in B/block, positive integer |
| P | Device-reported physical-sector granularity in bytes |
| C | Exposed logical data capacity in bytes (not filesystem free space) |
| k | Starting LBA, integer |
| m | Number of consecutive logical blocks requested, positive integer |
| x | Byte offset relative to start of this address space |
| a, e | Inclusive start and inclusive end byte offsets |
| u | Exclusive end byte offset; first byte outside the requested interval |
| n | Width of a hypothetical unsigned address field in bits |
| floor(y) | Greatest integer not exceeding y |
| mod | Nonnegative remainder for the nonnegative integer inputs and positive divisors used here |
| r | Remainder in bytes when expressing an offset as quotient and remainder; the in-block byte offset |

Use B for bytes and b for bits. A 4 KiB data unit is 4096 B, while 4 kB is 4000 B. A manufacturer or utility may use a historical `KB` or `4K` label: preserve the source wording and establish the actual byte definition. All numerical examples assume positive uniform logical data-block sizes, nonnegative relative offsets, and no separate protection metadata counted in user-data bytes. Integers are exact in the paper model; round only displayed unit conversions, never an address endpoint. In actual software, fixed-width integer overflow is another reason to check bounds before computing offsets.

### 2.3 Mandatory safety

The paper track P is sufficient to master every task in this lesson. Read [Labs/README.md](Labs/README.md) before any optional inspection. Do not open a drive, change sector format, initialize a disk, modify a partition or filesystem, access a raw device, run a SMART self-test, issue TRIM, format a namespace, change BIOS/UEFI, or use administrator privileges. Do not run destructive examples from vendor documentation. All LBA operations below are numbers on paper, never targets for actual disk commands. No optional I/O observation run is authorized or necessary by this lesson; reserve the bounded recipe for the designated labs/project. Stop if permissions, target identity, device health or source information are uncertain; use supplied examples instead. Redact identifiers and personal paths. Label evidence M (manufacturer), S (synthetic), D (derived), O (actual permitted observation) and U (unavailable/unverified). Never fill an observation column from a calculation.

## 3. Address, content and storage layers

### 3.1 A minimal logical block model

A byte is a unit of data. An address is a number used to find data within a defined context. Think of a fictional block device with four logical blocks, each holding four data bytes. If LBA 2 contains the bytes `AA 02 00 FF` (hexadecimal), the number 2 identifies that block; the bytes inside it can change while its address remains 2. An LBA may be referred to in decimal or hexadecimal without changing which block is meant.

```text
Synthetic miniature block device (4 logical blocks, each 4 B)
LBA 0         LBA 1         LBA 2         LBA 3
[00 01 02 03] [10 11 12 13] [AA 02 00 FF] [30 31 32 33]
bytes 0–3     bytes 4–7     bytes 8–11    bytes 12–15
```

This four-byte block size is a teaching abstraction, not a commercial HDD/SSD specification. LBA 2 starts at byte 8. Byte offset 10 lies two bytes into LBA 2 and contains `00` in the sample. Changing the data at byte 10 does not change the LBA. Capacity is 16 B regardless of which data bytes are present. In actual storage, the OS and controller handle commands, error checking and internal mapping.

### 3.2 Why address blocks rather than individual bits?

The host/device interface can identify a range of fixed-size units with a start and a length. Moving a group of bytes amortizes command overhead and matches the way device resources are organized. Device capabilities may limit individual request size or restrict certain access patterns. A block interface does not mean that an application must read whole device blocks explicitly; regular file APIs can request smaller byte ranges, and the OS can serve cached data or coordinate underlying requests. Conversely a single large file read can be split into several storage commands. The device-level request and file-level request are not necessarily one-to-one.

### 3.3 Address spaces are layered

```text
Application: file identity + byte offset + requested byte count
       |
       v
OS / filesystem: file allocation, cache and metadata
       |
       v
Volume / partition / virtual mapping (if present)
       |
       v
Block-device address space: device identity + LBA + block count
       |
       v
Storage interface and controller: command interpretation and mapping
       |
       +--> HDD: recording layout, remapping, heads and media
       |
       +--> SSD: flash translation, NAND pages and erase blocks
```

The arrows illustrate a possible request path, not a promise that every request reaches media. A cache hit may end the path earlier; a device can reorder or split work. This is not a particular filesystem implementation. A file offset is relative to the beginning of one file, whereas the LBA is relative to the exposed block device or namespace. File allocations can be fragmented, sparse, compressed or virtualized; detailed filesystem allocation is deferred. A partition may expose a separate relative address space backed by a portion of a disk. The term physical sector is used here for a *reported granularity*, not a promise of an accessible raw physical address.

| Term | What it identifies or measures | Not equivalent to |
|---|---|---|
| CPU/RAM byte address | Location in a CPU-visible memory address space | Disk LBA |
| File offset | Position inside a specific file | Absolute disk address |
| LBA | One logical block in a selected block address space | Byte count or data contents |
| Logical sector size | Bytes per host-addressable block | Application request length |
| Physical sector report | Device/stack-reported granularity | Raw NAND erase-block size or an exact media coordinate |
| Filesystem allocation unit | Space granularity used by a filesystem | Guaranteed device sector size |
| I/O request size | Bytes requested at a stated boundary | Necessarily one logical block |
| NAND page / erase block | Internal flash read/program and erase organization (simplified) | Host logical sector |

A useful debugging habit: every time you see an address, write the identity of its address space next to it. Two files can both have offset zero. Two namespaces can both have LBA zero. Neither statement implies that their data overlap or occupy the same physical cells.

## 4. Logical and physical sectors, 512n, 512e and 4Kn

### 4.1 Definitions and comparison

The logical sector size is the unit that the host uses when numbering the device's blocks. The physical sector size represents a lower-layer granularity reported by the device or storage stack. In the common Advanced Format HDD model, eight 512-byte logical sectors can correspond to one 4096-byte physical sector. 512-byte emulation (512e) exposes smaller logical units for compatibility. Native 4 KiB (4Kn) exposes 4096-byte logical and physical units. Native 512 (512n) exposes 512-byte units in both columns. These are common classifications, not the only possible LBA formats or guarantees about all media.

| Format | Logical size (B) | Physical size (B) | Logical blocks per physical sector in simple aligned model | Logical blocks for one 4 KiB request |
|---|---:|---:|---:|---:|
| 512n | 512 | 512 | 1 | 8 |
| 512e | 512 | 4096 | 8 | 8 |
| 4Kn | 4096 | 4096 | 1 | 1 |

An SSD may expose these same host-facing sizes, but you must not infer its NAND page, die, erase-block organization, write amplification or internal mapping from them. A reported physical size also is not a general crash-atomicity or durability guarantee; Topic 09 owns write persistence. The preferred minimum or optimal I/O size, if reported separately, is not necessarily equal to either sector size. Operating systems and virtual layers may report different granularity from underlying physical hardware.

### 4.2 Original roadmap illustration (unchanged)

```text
Synthetic 512e device (not an SSD NAND geometry):
Physical sector 0: [LBA0][LBA1][LBA2][LBA3][LBA4][LBA5][LBA6][LBA7]
Physical sector 1: [LBA8][LBA9] ...                             [LBA15]
Each logical block = 512 B; each physical sector = 4096 B
```

The diagram assumes a simplified zero-offset 512e grouping: LBA 0 is aligned to the start of physical sector 0, every group is eight logical blocks, and there are no remapping or offset effects in the model. Sector 0 covers bytes 0–4095; sector 1 covers bytes 4096–8191. A real device may have mapping or alignment offsets and hidden service/metadata regions. The numbering of these model physical sectors is not a raw disk coordinate. Do not extrapolate the diagram to NAND erase geometry.

For a 4Kn device in the same simplified picture, LBA 0 covers bytes 0–4095, LBA 1 covers 4096–8191, and so on. For a 512n device LBA 0 covers bytes 0–511 and LBA 1 covers 512–1023. The requested byte payload can be the same across all three formats while the address and count differ. At byte offset 8192, one 4 KiB request maps to LBA 16 count 8 on a 512-byte logical device and LBA 2 count 1 on a 4096-byte logical device. An LBA number cannot be compared without its logical block size.

## 5. Mathematical foundations: capacity and address boundaries

### 5.1 Derivation

Imagine N boxes, each containing S bytes. Adding S once for every box gives the product `C = N × S`. Units cancel: `blocks × B/block = B`. Because the numbering begins with zero, N boxes are identified as 0, 1, 2, …, N−1. The first invalid nonnegative LBA is N, not N+1. In byte units the exposed range is 0 through C−1. The capacity C is a count of bytes, not the final byte address.

**Formulas.** For `N` equal logical blocks of `S` bytes, exposed capacity `N×S` bytes, LBA range 0 to `N−1`. Block `k` begins at byte offset `kS`, inclusive end `(k+1)S−1`, relative to that logical address space. A nonempty range of `m` blocks beginning at `k` is valid if `k ≥ 0`, `m ≥ 1`, `k + m ≤ N`. For byte offset `x` in range, block `floor(x/S)` and within-block offset `x mod S` (remainder). An address field of `n` bits theoretically distinguishes `2^n` addresses; actual device capacity may be far smaller.

For a request with start k and count m, the first block is k and the last is k+m−1. Multiply the start by the bytes per block to get `a = k × S`. Multiply the first block after the request by S to get `u = (k+m) × S`. The inclusive end is `e = u−1`. The number of bytes equals `u−a = e−a+1 = m×S`. The extra one compensates for counting both endpoints. Either interval convention is correct if explicitly labeled: `[a,e]` includes the final byte; `[a,u)` excludes u. Never mix the two conventions.

### 5.2 Check validity before computing a real result

For the nonempty consecutive range, require integers, positive N and S, `0 ≤ k < N`, `1 ≤ m ≤ N−k`. This last form is equivalent to `k+m ≤ N` with the other conditions and avoids computing a potentially overflowing sum in a fixed-width implementation. This lesson works with exact integers and does not implement storage commands. Real protocol length fields sometimes encode a count minus one; the variable m is the actual count, not an encoded command field. Additional command-size, access-permission, namespace-allocation and device restrictions are outside this simplified address check. A mathematically valid range is not authorization to access a device.

| Case (N=16) | k | m | Decision | Reason |
|---|---:|---:|---|---|
| Whole space | 0 | 16 | Valid | Last LBA 15 |
| Final block | 15 | 1 | Valid | End-exclusive LBA 16 |
| Cross end | 15 | 2 | Invalid | Count exceeds remaining 1 |
| Start outside | 16 | 1 | Invalid | k must be less than 16 |
| Negative start | -1 | 1 | Invalid | Addresses nonnegative |
| Empty | 0 | 0 | Invalid in this nonempty model | m must be positive |
| Fractional start | 1.5 | 1 | Invalid | LBA is integer |

### 5.3 Convert between a byte offset and its logical address

For a valid byte offset x, division by S gives quotient q and remainder r: `x = q×S+r` with `0 ≤ r < S`. Then `q = floor(x/S)` and `r = x mod S`. The quotient identifies the block; the remainder identifies the byte inside it. Recombine them to recover x. In this lesson r denotes an offset, not a remaining capacity. Check `0 ≤ x < C` first; if x=C, quotient N is outside. A byte interval that is not aligned to S may cover several blocks, but it is not automatically representable as a whole-block device request without a higher-layer mapping or partial-data handling.

For example, x=4100 on a 512 B logical device gives `4100=8×512+4`. The LBA is 8 and byte offset within that LBA is 4. On a 4096 B logical device, the same byte offset gives `4100=1×4096+4`, LBA 1 byte 4. On both, offset 4096 is a byte boundary. It happens to be a physical boundary only under the aligned 4096 B physical model.

### 5.4 Address width is not installed capacity

An unsigned n-bit field can represent 2^n distinct integer values from 0 to 2^n−1. With n=12, there are 4096 possible addresses. If all are implemented and each block has 4096 B of data, the theoretical capacity is `4096×4096=16,777,216 B=16 MiB`. If a particular device has just 1000 blocks, its capacity is only `1000×4096=4,096,000 B` even if its address field can encode 4096 values. Conversely the same address field with 512 B blocks would give a different ceiling. Do not assume all representable addresses exist or are allocated. This is a mathematical field-width model, not a claim about a particular ATA/NVMe address-width limit.

### 5.5 Decimal and binary capacity

Vendor capacity uses decimal units. Divide an exact byte count by 2^30 for GiB. A label of 1 TB corresponds nominally to 1,000,000,000,000 B, approximately 931.323 GiB. The numeric difference is expected when units change; it is not by itself lost data. A device's exact exposed block count must come from its actual reported geometry, not from rounding its marketing capacity. Partition space, filesystem metadata/reserves, and allocated and available space are separate accounting layers. An SSD's raw NAND capacity and reserved spare area are also different from exposed user capacity. Topic 08 and Topic 12 will deepen these distinctions.

## 6. Required roadmap worked examples

The following original examples are retained as the reference baseline. They are S inputs and D results, never observed drive data.

**Example A.** Synthetic disk `N=2,000,000` 512-B logical blocks: `C=1,024,000,000 B=1.024 GB ≈0.953674 GiB`; last LBA `1,999,999`. LBA 2048 starts at `2048×512=1,048,576 B =1 MiB`, ends at `1,049,087`. Byte offset 2050: `2050/512 =4 remainder 2`, so LBA 4 byte 2. A 4 KiB request from LBA 8 covers 8 logical blocks (8–15). Starting at LBA 9 covers 9–16, crossing a 4 KiB aligned physical boundary in the simplified 512e geometry; a device may need read-modify-write for unaligned writes.

**Example B.** 4096 logical blocks of 4096 bytes: `2^12×2^12 = 2^24 = 16 MiB`. Last address 4095. Request LBA 4094 count 2 is valid; count 3 is not. Last byte offset `16,777,215`. 1 TB decimal is `10^12/2^30 ≈931.323 GiB`, not necessarily missing data. Filesystem metadata, reserved space, volume allocations and device-reserved regions are additional separate explanations.

### 6.1 Example A — detailed checks

1. Multiply `2,000,000 blocks × 512 B/block` to obtain 1,024,000,000 B. Divide by 10^9 to obtain 1.024 GB, or divide by 1,073,741,824 to obtain approximately 0.953674316 GiB.
2. Last LBA is 2,000,000−1=1,999,999. Last byte of entire space is 1,023,999,999.
3. For LBA 2048, compute `2048×512=1,048,576`, or `0x800 × 0x200 = 0x100000`. Its exclusive end is 1,049,088 (`0x100200`); inclusive end is 1,049,087 (`0x1001FF`). Subtract endpoints and add one to verify 512 B.
4. Offset 2050 = 4×512+2, so recombination recovers 2050. A remainder of 512 would be the next block, not a valid within-block offset.
5. Count 8 from LBA 8 has last LBA 15, starts at 4096 and ends at 8191. Count 8 from LBA 9 has last LBA 16, starts at 4608 and ends at 8703. Both have 4096 B of requested payload; only the first covers one complete physical sector in the aligned model.

### 6.2 Example B — detailed checks

1. 4096 blocks and 4096 B/block are both 2^12. The product is 2^24 = 16,777,216 B = 16 MiB.
2. Last LBA is 4095 (`0xFFF`); last byte is `0xFFFFFF` or 16,777,215.
3. Starting at 4094, only two blocks remain. Count 2 covers LBAs 4094 and 4095. Start byte is 16,769,024, exclusive end 16,777,216, inclusive end 16,777,215. Payload 8192 B.
4. Count 3 is invalid; don't treat a computed beyond-end address as a valid result. If a program were to issue a real request, additional device checks would apply; here stop on paper.
5. The nominal 1 TB comparison is a unit conversion independent of the small Example B device, not its capacity.

### 6.3 Prescribed independent variant (try before reading the check)

A synthetic device has 1000 blocks of 4096 B. Calculate exposed capacity, byte offset for LBA 17, last valid LBA and explain why LBA 1000 is invalid. Extend by giving the inclusive byte endpoint for LBA 17 and checking the size. Then reverse byte offset 69,633 into LBA and remainder.

Check after your attempt: 4,096,000 B; 17×4096=69,632 B; last valid LBA 999. LBA 1000 is the first address outside the space. The inclusive end is 73,727 B, exactly 4096 B from the start when counting both endpoints. 69,633 = 17×4096+1. These results are D, not O.

## 7. Alignment and read-modify-write reasoning

### 7.1 What alignment means

An aligned boundary is an offset divisible by the chosen unit size, relative to the appropriate origin. In a simple model where logical and physical origins coincide and P is a multiple of S, the number of logical blocks per physical sector is `g = P/S`. The starting physical-sector group is `floor(k/g)` and the ending group is `floor((k+m−1)/g)`. The number of distinct physical groups touched is the difference plus one. Equivalent byte-based expressions are `floor(a/P)` and `floor(e/P)`. They count model groups intersected by the request, not actual disk commands or NAND operations.

A request begins at a physical boundary if `a mod P = 0`. It covers an integer number of whole physical groups without partial ends if *both* `a mod P = 0` and `u mod P = 0`. A request of length 4096 B is not necessarily aligned; length alone is insufficient. A start aligned but length 512 B on 512e touches only a portion of a sector. A long request may touch several groups and still be fully aligned. If the logical origin has an offset from physical boundaries, use the appropriately defined offset before taking remainders; do not apply the simple formula blindly to partitions or virtual disks.

```text
Aligned-origin 512e example (one bracket = 512 B; two full groups shown)
Group 1: [ 8][ 9][10][11][12][13][14][15]
Group 2: [16][17][18][19][20][21][22][23]
4 KiB from 8:  [XX][XX][XX][XX][XX][XX][XX][XX]  covers group 1
4 KiB from 9:      [XX][XX][XX][XX][XX][XX][XX] + [XX] in group 2
```

| LBA start | Count | Payload B | Model physical groups | Whole groups only? |
|---:|---:|---:|---|---|
| 8 | 8 | 4096 | 1 | Yes |
| 9 | 8 | 4096 | 1–2 | No |
| 8 | 1 | 512 | 1 | No |
| 7 | 2 | 1024 | 0–1 | No |
| 16 | 16 | 8192 | 2–3 | Yes |
| 15 | 10 | 5120 | 1–3 | No |

Rows assume a sufficiently large 512e logical space. Example: start 15 count 10 includes LBA 15 through 24; groups 1, 2 and 3. It includes all of group 2 but only parts of groups 1 and 3. Use start and exclusive end to check whole-group coverage. This model counts address intersections only.

### 7.2 Why a partial write can require extra work

Consider a fictional 512e HDD physical sector containing eight 512-byte logical portions. A write updates the third portion but must preserve the other seven. In the simplest case the device obtains the previous sector data, changes only that portion in a buffer, then writes the resulting complete physical sector. This read-modify-write (RMW) procedure can add work compared with a write of a complete aligned sector. A cached old sector or coalesced writes may change the work needed. Firmware, scheduling, recording technology and error handling matter, so no fixed delay or exact traffic multiplier is claimed. Read requests do not perform RMW merely because they are unaligned; the write's need to preserve existing bytes is the issue.

```text
Paper RMW (letters stand for 512 B portions)
old sector:    [A][B][C][D][E][F][G][H]
requested:            [X]
merge:         [A][B][X][D][E][F][G][H]
new sector:    [A][B][X][D][E][F][G][H]
```

Paper accounting example (S): assume no cached data, one partial 512 B write, exactly one 4096 B sector read and one 4096 B sector write to preserve neighbors. Model data movement at media boundary is 8192 B, but host write payload is only 512 B. The ratio 16 describes total model read+write bytes relative to host write bytes, not SSD NAND write amplification. If counting only model media writes, the ratio is 8. Neither ratio is measured or universal. Never substitute either ratio for a latency estimate or an SSD endurance metric. Real firmware may avoid some work or add other work; no durability guarantee follows from this exercise. Topic 05 covers out-of-place flash mapping, and Topic 09 covers write completion and persistence.

### 7.3 File and partition alignment awareness

A file offset divisible by 4096 is only aligned relative to that file. If the file allocation starts at device LBA 9 on a simplified 512e disk and maps contiguously, file offset 0 is mapped to device byte offset 4608. A 4096 B file request may therefore cross two model physical groups. If the file allocation starts at LBA 8, the same file offset maps to 4096 and one group. Real allocation may be more complex or the read may be cached. Do not infer physical mapping from a file offset alone; never try to move or realign actual partitions for this lesson. A hypothetical partition starting at disk LBA 2048 (512 B logical) begins at 1 MiB and satisfies the simplified 4 KiB boundary; partition-relative LBA 0 is still not disk LBA 0. This example is conceptual only.

## 8. NVMe namespaces and controller identity (awareness)

An NVMe controller is a host-facing access/control entity. A namespace, in the conventional block command context studied here, is an exposed collection of logical addresses. A namespace has an identifier interpreted within the relevant NVMe subsystem/controller context. A controller can access more than one namespace, and supported configurations may allow a namespace to be accessible through more than one controller. Namespaces separate logical access, not necessarily physical NAND or failure domains. The same LBA in two namespaces refers to different logical addresses. A host may expose a namespace as a separate block device. This is not identical to a filesystem partition, which is a higher-layer organization of an exposed block space.

```text
Synthetic conventional block namespaces (one controller)
                     NVMe controller
                     /             \
        Namespace A (ID 1)          Namespace B (ID 2)
        LBA 0 ... 999               LBA 0 ... 1999
        S = 4096 B                  S = 512 B
                     \             /
                 device-managed media pool
```

In this invented example, A exposes 4,096,000 B and B exposes 1,024,000 B. They have different logical data-block sizes solely for illustration; actual device support varies. Do not infer shared spare capacity or a physical split. Both may depend on the same controller/media resources and can share a failure domain. In conventional NVMe block addressing, the namespace size (NSZE) establishes the address count; namespace capacity (NCAP) describes the limit on allocated logical blocks and namespace utilization (NUSE) the currently allocated block count. With thin provisioning these quantities may differ. None directly reports filesystem free space. A formatted logical block may have separate metadata; our formula counts only logical data bytes. Advanced namespace management, protection information, thin provisioning details, zoned or other command sets and NVMe command fields are deferred. Do not run any namespace creation, attach/detach, format, reset, resize or sanitize command.

## 9. Manufacturer interpretation and practical learning

### 9.1 Capacity-specific specification (M)

The roadmap's M-H model is Seagate BarraCuda ST2000DMZ08, 2 TB, 512e according to the capacity-specific column of DS17.1-2501US p.3 (source R02). 512e means a host logical sector of 512 B over a 4096 B physical sector in the conventional format. Do not infer the exact number of accessible LBAs by dividing the advertised 2 TB label by 512. The exact geometry is U unless obtained from an appropriate specification or authorized reported field. The SSD rows M-S and M-N are 480 GB capacity-specific comparisons from earlier topics; no sector size is asserted here without a verified relevant field. Neither SATA nor NVMe implies a particular logical or physical sector size.

| Record | Advertised capacity | Sector information for this lesson | Evidence and limit |
|---|---:|---|---|
| M-H, ST2000DMZ08 | 2 TB | 512e | M; source R02, exact 2 TB column; no observation |
| M-S, DC600M 480 GB | 480 GB | U in this lesson | Roadmap M-S capacity; do not guess geometry |
| M-N, DC2000B 480 GB | 480 GB | U in this lesson | Roadmap M-N capacity; NVMe does not imply 4Kn |
| Paper device A | 1.024 GB derived | 512 B logical, 4096 B physical assumed | S/D, not a vendor device |

### 9.2 Guided worksheet — paper route

Use Case G from the roadmap's shared fixture pack: HDD-like, 2,000,000 logical blocks ×512 B, physical 4096 B, miniature address space separate from the 500 GB volume-planning exercise. The following tasks require only a calculator, not storage access.

1. Draw the eight logical sectors per physical sector and annotate bytes 0 through 8191.
2. Compute exposed capacity and last LBA. Derive the inclusive byte range for LBA 2048 count 8 and the total payload. Check a different way by multiplying block count by size.
3. Reject LBA 1,999,999 count 2. Explain why the final LBA alone is valid.
4. Compare 4 KiB requests from LBA 8 and 9, including physical-group boundaries. State the alignment assumptions and discuss possible RMW for a write only.
5. Map two application-independent synthetic logical byte offsets (0 and 16,384) into 4 KiB whole-block requests. Do not call them actual file allocations; each offset is relative to the simplified block space. In Topic 06 you will reason about file/application patterns separately.

| Task | Original attempt | Independent verification | Correction if needed | Evidence type |
|---|---|---|---|---|
| Capacity and final address | | | | |
| LBA 2048 count 8 | | | | |
| Final block count 2 | | | | |
| Alignment comparison | | | | |
| Offset translation | | | | |

Check after attempting: capacity 1,024,000,000 B; last LBA 1,999,999; LBA 2048–2055 starts at 1,048,576 and ends at 1,052,671 (exclusive end 1,052,672), payload 4096 B. Count 2 at the final LBA is invalid. LBA 8 count 8 covers group 1; LBA 9 count 8 covers groups 1 and 2. Offsets 0 and 16,384 give LBAs 0–7 and 32–39 respectively. In a later lab, independently recompute rather than copying this key into observed fields.

### 9.3 Optional approved metadata inspection only

If your existing authorized environment already exposes sector sizes, you may inspect only approved metadata in accordance with the Labs README. If you do not have permission, a suitable device, a trusted environment or a safe target, skip this section and retain U. Do not install tools or alter permissions. No inspection is required to pass. On Windows with the existing Storage PowerShell module, the roadmap permits this non-admin inventory selection:

```powershell
Get-PhysicalDisk | Select-Object MediaType,BusType,Size,LogicalSectorSize,PhysicalSectorSize,HealthStatus
```

The selected fields concern devices visible through the storage provider. Empty or unavailable values mean not exposed. `Size` is the provider-reported size; it is not filesystem available space. On Linux, with util-linux already installed, the approved inventory is:

```bash
lsblk -b -o NAME,TYPE,SIZE,ROTA,TRAN,LOG-SEC,PHY-SEC
```

The command lists block-device metadata; `-b` requests byte-based size display. `LOG-SEC` and `PHY-SEC` are reported logical and physical sizes. `NAME` may reveal identifiers; redact it in shared evidence. A virtual or stacked device may report virtual granularity; do not infer underlying device type or raw flash geometry. If denied access, stop; never elevate. On macOS, use Disk Utility → View → Show All Devices, inspect only already existing device/volume information; if sector fields are missing mark U. No First Aid, erase or partition actions. Avoid copying sensitive system details. Actual output varies with platform, tools, storage provider and permission. No sample output below is claimed to come from your computer.

| Evidence field | Actual permitted report or U |
|---|---|
| Date, platform/tool version | |
| Authorized device alias (not raw path/serial) | |
| Reported size in B and layer | |
| Reported logical sector size in B | |
| Reported physical sector size in B | |
| Format interpretation and limitations | |
| Evidence type O if actually obtained, otherwise U | |

If the exposed capacity is an exact multiple of logical data block size at the same layer, you can derive an implied block count by division (D). If the units or layer are uncertain, do not derive it. Use the result only for paper reasoning; do not address the device. Observation and arithmetic must be separately labeled. No cleanup is necessary for paper-only or these metadata-only operations.

## 10. Engineering applications and trade-offs

- Filesystems and databases: designers choose allocation and record sizes, then consider logical and physical granularity, fragmentation and caching. An aligned write may avoid some RMW work, but no one alignment value guarantees maximum performance or crash safety across all hardware.
- Data engineering: batch readers and writers may group data into larger chunks to amortize request overhead. Byte-count estimates should use exact units and scope; compressed or sparse files may occupy different storage than their apparent lengths. Logical space and usable volume space remain distinct.
- AI engineering and MLOps: model artifact downloads, checkpoint saves and dataset staging depend on available capacity and access patterns. Use actual filesystem availability, temporary workspace and backup scope when planning, not the raw LBA count alone. A model file's tensor offset is not a disk location. Later measurements must name the application or device boundary.
- Infrastructure and distributed systems: a virtual volume or namespace can expose different logical geometry than physical devices. Shared resources can create performance and failure coupling. Logical separation is not evidence of independent redundancy, physical locality or isolated durability.
- DevOps and SRE: check units and topology before comparing capacity dashboards or changing configurations. A report showing 931 GiB for a nominal 1 TB device is not automatically a fault. An alignment hypothesis is a reason to investigate with approved evidence in a later stage, not permission to reconfigure a running machine.

Trade-offs: smaller logical sectors support finer addressability or legacy compatibility but can require partial physical updates. Larger units can simplify certain aligned workloads, yet compatibility and actual workload size matter. A larger device address space does not imply faster I/O, greater endurance or stronger reliability. Device firmware, operating systems and applications choose and expose granularity differently. The engineering principle is to match requirements to evidence at the correct layer, not to force every device into the same configuration.

## 11. Independent practice — attempt before checking

All inputs below are synthetic. Work in bytes first, state logical and physical assumptions, and check every inclusive endpoint by `end−start+1`. Do not perform device operations. Write your attempt and correction in the learning journal.

| ID | Independent question |
|---|---|
| P01 | A device exposes 32,768 blocks of 512 B. Compute capacity in B and MiB, last LBA and last byte. |
| P02 | A 512 B logical device with 200 blocks: LBA 17 count 3. Give inclusive byte range, exclusive end and payload. |
| P03 | A 4Kn paper device has 128 blocks. Test LBA 127 count 1, count 2, and LBA 128 count 1. For the valid request give endpoints. |
| P04 | For S=4096 B, N=1024, translate offset 12,345 to LBA and in-block offset; recombine. |
| P05 | On a 512e aligned-origin model, request LBA 23 count 10. Find start/end byte, touched groups and whole-group alignment. |
| P06 | Compare one 8 KiB request at byte offset 8192 on 512n, 512e and 4Kn (all aligned origins, sufficiently large spaces). Find start LBA, count and groups touched. |
| P07 | A hypothetical 14-bit address field, S=512 B, with only 1000 implemented blocks. Give theoretical address count/ceiling and actual exposed bytes/last LBA. |
| P08 | Convert a nominal 480 GB into bytes and GiB. Does this prove exact LBA count or free space? |
| P09 | Model a 512e partial write to portion 6 of group 0 using letters A–H. State what must be preserved and why an extra read may be required. Contrast with a read. |
| P10 | A synthetic partition starts at disk LBA 64 on a 512 B logical aligned-origin device. Relative LBA 3 count 2 maps where in the disk model? Explain why a file offset 1536 cannot be mapped the same way without allocation info. |
| P11 | Namespace X reports NSZE 2048, NCAP 1024 and NUSE 512 in a hypothetical conventional thin-provisioned block model with 4096 B data blocks. Give address range, logical address extent and allocation limit in data bytes, and explain why this is not free filesystem space. |
| P12 | A file reader uses 64 KiB application requests; the device reports 512 B logical and 4096 B physical sectors. Can you conclude each file read causes one device command, touches 16 real sectors and programs four NAND pages? Explain. |

### 11.1 Worked answer key (D; conceptual explanations where relevant)

**P01.** `32768×512 = 16,777,216 B = 16 MiB`. Last LBA 32,767; last byte 16,777,215. These are counts minus one, not capacities.

**P02.** Start `17×512=8704 B`. Exclusive end `(17+3)×512=10240 B`; inclusive end 10,239. Payload 1536 B. Last LBA 19; valid because 20≤200. Check `10239−8704+1=1536`.

**P03.** N=128, S=4096, capacity 524,288 B. Only LBA 127 count 1 is valid: start 520,192, end 524,287 inclusive. Count 2 exceeds remaining 1; LBA 128 is out of range. Don't present a beyond-end byte range as a valid result.

**P04.** `12345=3×4096+57`. LBA 3, within-block byte 57. x lies below `1024×4096=4,194,304 B`; recombination verifies the answer.

**P05.** `23×512=11,776 B`; exclusive end `33×512=16,896 B`, inclusive end 16,895. Payload 5120 B. Groups `floor(23/8)=2` to `floor(32/8)=4`: three groups, including one full middle group. Start and end-exclusive are not multiples of 4096. Not fully aligned; potential partial-write work, not a measured count of media operations.

**P06.** For 512n and 512e, 8192/512=16, count 8192/512=16, LBAs 16–31. Under aligned-origin 512n, model groups 16–31 (16); under 512e groups 2–3 (2). For 4Kn, LBA 2 count 2, groups 2–3 (2). All cover bytes 8192–16,383 and fully cover the corresponding groups. This does not establish device-level performance.

**P07.** `2^14=16,384` representable addresses, theoretical full ceiling `16,384×512=8,388,608 B=8 MiB`. Actual exposed `1000×512=512,000 B`, last LBA 999. Address width is not actual installed capacity.

**P08.** Nominal 480 GB = 480,000,000,000 B; divide by 1,073,741,824 for approximately 447.035 GiB (447.03 GiB rounded to two decimals). Neither the exact exposed geometry nor filesystem free space is established by the label. Record unknowns.

**P09.** With zero-based portion 6, replace G with X: `[A][B][C][D][E][F][X][H]`. Preserve all other portions. Without a cached previous sector or coalesced writes, a simple RMW path obtains old data, merges it with X and writes the full sector. Reads may retrieve more than requested, but do not require writing the updated sector merely because they cross a boundary. Real work is device-dependent.

**P10.** Relative LBA 3 means disk LBA `64+3=67`, count 2 covers 67–68. Byte range `67×512=34,304` through `(69×512)−1=35,327`. This assumes a contiguous simple partition with identical block size; a file may map differently, so a file's offset cannot be translated by this addition alone.

**P11.** NSZE 2048 means LBA 0–2047, logical address extent `2048×4096=8,388,608 B`. NCAP limit `1024×4096=4,194,304 B`; NUSE allocated count corresponds to `512×4096=2,097,152 B` of logical data units. These are namespace-level counts in a model; allocation behavior and metadata may differ. They are not raw NAND capacity or a guarantee of free filesystem bytes. No namespace manipulation is required.

**P12.** A 64 KiB payload corresponds arithmetically to 128 logical blocks or 16 complete 4096-byte groups only if it maps to a contiguous range aligned to the corresponding boundary. Actual file requests may be cached, split, merged or fragmented. No command count or physical group count follows from application request size alone, and NAND page geometry is unknown. State the boundary, then obtain approved evidence in a suitable later investigation.

## 12. Common misconceptions and corrective habits

| Misconception | Correction |
|---|---|
| Last LBA equals N | Count N zero-based items: last is N−1. |
| A range's size is end minus start | Add one for inclusive endpoints; use exclusive end for subtraction alone. |
| LBA is a byte offset | Multiply by logical block size at the specified address-space boundary. |
| 512e has 512 B physical sectors | The e refers to emulated logical 512 B over 4096 B physical in the common format. |
| 4 KiB length always means physically aligned | Both start and end-exclusive boundaries matter; origins must align. |
| Physical sector report equals NAND erase block | Reported device granularity and internal flash geometry are distinct. |
| File offset is disk LBA | File allocation and intervening mappings are required. |
| One file read equals one device operation | Caches, splitting and merging break the one-to-one assumption. |
| Address field width establishes actual capacity | Only theoretical representability; actual N and S are needed. |
| 1 TB should display as 1024 GiB | Decimal TB and binary GiB differ; calculate from exact bytes. |
| Namespace equals filesystem partition or physical drive | It is a logical block address space; controller and media may be shared. |
| A partial write always incurs a fixed time penalty | RMW is possible; cache, layout and firmware matter. |
| Physical sector size guarantees durable writes | Persistence requires the applicable end-to-end contract. |
| Empty reported value means zero | Mark U, not exposed; no invented value. |
| Need to change device format to learn | Paper exercises meet every core goal. No real change permitted. |

When an answer is wrong, first locate the layer, then write the block size and origin, then check integer bounds and units. Recalculate with a second method. Keep the initial incorrect attempt, correction, reason and a fresh problem. If a reported device value is ambiguous, record the source/model/version and use U rather than forcing a classification. If a safety concern occurs, stop optional activity and continue with paper models only after recording the concern. Never run hardware I/O to correct an arithmetic error.

## 13. Independent mastery assessment

The roadmap requires two fresh capacity/range tasks, boundary rejection and an alignment explanation, each independently at score 2. Do not read the expectations until your attempt is complete. A correct copied result is not independent mastery. The initial paper exercise and the guided examples are not these fresh tasks. Use exact integer arithmetic and show intermediate units and verification.

### 13.1 Fresh tasks

**M1 — Capacity and range A:** A synthetic device exposes 3072 blocks of 512 B. Compute exact capacity in B and MiB, last LBA, and inclusive and exclusive byte endpoints of LBA 301 count 7. Verify the payload by two methods. Explain why the block count is not the last address.

**M2 — Capacity and range B:** A synthetic 4Kn model exposes 8192 blocks of 4096 B. Compute capacity in B and MiB, last LBA and byte range for LBA 4095 count 3. Translate byte offset 16,777,222 back into LBA and remainder. Recombine the offset. Keep the address space separate from any volume free-space claim.

**M3 — Boundary rejection:** On a device of N=3000 blocks, S=512 B, test `(k,m)=(2998,2),(2998,3),(3000,1),(-1,1),(0,0)`. Explain each decision before calculating valid byte ranges. For the valid range check the final byte against the capacity.

**M4 — Alignment and layer explanation:** A sufficiently large zero-offset 512e model has S=512 B and P=4096 B. Compare requests LBA 40 count 8 and LBA 41 count 8. Draw the group memberships, calculate byte intervals and touched physical groups, identify partial boundaries, explain possible RMW for writes and why read or write cost cannot be predicted exactly. Distinguish logical block, physical report, file offset and NAND erase block. Explain one safe source or paper method and why no real LBA should be accessed.

### 13.2 Reference expectations (open after attempting)

M1: `3072×512=1,572,864 B=1.5 MiB`; last LBA 3071. Start 154,112 B, exclusive end 157,696, inclusive end 157,695; payload 3584 B. `157695−154112+1=3584=7×512`.

M2: `8192×4096=33,554,432 B=32 MiB`; last LBA 8191. Start 16,773,120, exclusive end 16,785,408, inclusive end 16,785,407. Payload 12,288 B. Offset 16,777,222 = 4096×4096+6, so LBA 4096 byte 6. This model does not establish a filesystem's free capacity.

M3: Only (2998,2) is valid, because two blocks remain. Start 1,534,976; exclusive end 1,536,000; inclusive end 1,535,999, which is C−1. (2998,3) exceeds remaining two blocks, (3000,1) starts outside, (−1,1) negative, and (0,0) empty in the nonempty model. Do not present valid ranges for rejected cases.

M4: LBA 40–47 spans bytes 20,480–24,575, group 5 exactly. LBA 41–48 spans bytes 20,992–25,087, groups 5–6, partial first and last groups. Both 4096 B; only the first is wholly aligned. Partial-sector writes can require preserving other portions by RMW; caches or other device behavior can change physical work, and timing cannot be inferred. A file offset is file-relative; a physical sector report is not raw NAND geometry. Paper route suffices. Explanations in the learner's own words are required.

### 13.3 Record and decision

| Criterion | Evidence required for 2 | Score 0–2 | Evidence / correction / retry date |
|---|---|---|---|
| M1 | Capacity, last LBA, correct endpoints and independent checks | | |
| M2 | Capacity/range, reverse translation and layer distinction | | |
| M3 | All five boundary decisions with correct reasoning and valid endpoint | | |
| M4 | Both alignment diagrams and calculations, RMW and layer explanation | | |
| Safety veto | Clear only after compliant paper/optional work | | |
| Evidence-integrity veto | Clear only after honest labeled evidence | | |

Score 0 for not demonstrated or incorrect, 1 for guided/partial, 2 for independent and correct with explanation. Leave a pending assessment blank. All four core rows must reach 2 (8/8); both vetoes are separate and must clear. If answers were seen before attempting, choose new counts, logical block sizes, starts and counts, including a request ending exactly at N and one exceeding it, and a fresh aligned/unaligned pair. Derive expectations independently or have a mentor verify. A wrong attempt is a learning opportunity, not an observation to erase. Do not mark mastery until you demonstrate a fresh case yourself. Actual hardware observation is not needed. This lesson's gate does not replace the later labs, project or final module review.

## 14. Summary and next topic

A logical block is a host-addressable data unit, and an LBA is its number within a particular address space. The exposed capacity is N×S, last LBA is N−1, and a nonempty request is valid in the mathematical model only when the integer start and count fit. Inclusive and exclusive endpoints differ by one. Quotient/remainder converts a byte offset back into its block and in-block offset. In a simplified 512e layout, eight 512 B logical sectors occupy one 4096 B physical sector; a misaligned write can require extra preservation work. Do not identify the physical sector report with NAND erase geometry, or assume device addresses from file offsets. An NVMe namespace is a logical address space, not necessarily a physically isolated drive. The byte counts in this lesson are derived from explicit assumptions, not hardware observations.

Update the Topic 04 row of [learning-notes.md](learning-notes.md) with your own explanation, diagram, independent calculation, original attempt, correction, evidence type, source/model if relevant and revisit trigger. Revisit after 1–3 days and before the capstone. Continue only after the four independent core mastery criteria reach 2 and the safety and evidence gates are clear. The next topic is [05-ssd-controller-flash-translation-layer-and-trim.md](05-ssd-controller-flash-translation-layer-and-trim.md), which explains how an SSD maps logical addresses to physical flash locations, performs out-of-place updates, and reclaims space. Flash firmware, real TRIM operations, filesystem implementation and namespace management remain outside this lesson.
