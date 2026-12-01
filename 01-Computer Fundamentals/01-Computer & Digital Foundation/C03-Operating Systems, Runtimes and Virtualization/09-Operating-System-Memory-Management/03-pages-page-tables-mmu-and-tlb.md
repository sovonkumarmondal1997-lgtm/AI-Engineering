# 03 — Pages, Page Tables, MMU and TLB

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `03-pages-page-tables-mmu-and-tlb.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Previous lesson](02-process-address-spaces-and-isolation.md) · [Next lesson](04-page-faults-demand-paging-and-memory-mapping.md)

## 1. Introduction: how the processor finds the right byte

In Lesson 01, you learned that an address identifies a location, not the value stored there. Lesson 02 explained why a virtual address belongs to an address-space context. Two processes can use identical virtual addresses while accessing different physical memory, and intentionally shared mappings can lead to the same physical bytes.

Now consider a process with millions of possible byte addresses. How can the operating system keep track of the locations without maintaining a separate translation for every byte? And how can the processor perform these translations frequently without excessive overhead?

**Paging** answers the first question by grouping addresses into fixed-size units. A **page table** describes how these units are mapped. The processor's **Memory Management Unit (MMU)** participates in translation and protection, and a **Translation Lookaside Buffer (TLB)** caches translation information to avoid repeatedly consulting page tables.

Imagine an apartment building with numbered floors and rooms. Instead of recording the location of every object in every room separately, a directory can identify the floor, and a room number identifies a location within it. Paging similarly uses one number to select a page and an offset to identify a byte within it. Unlike the analogy, the physical frames need not be arranged in the same order as the virtual pages. The mathematical model below makes this precise.

### 1.1 Why engineers need this knowledge

A program may have a large virtual address space without owning an equivalent amount of RAM. It can access adjacent virtual addresses even when the underlying physical frames are scattered. Mapping permissions help isolate workloads, while efficient translation is important for memory-intensive computation. Understanding the difference between a translation miss, a data-cache miss, and a page fault prevents incorrect performance diagnoses.

This is foundational knowledge for software and AI engineering. It does not require systems programming or access to real page tables.

### 1.2 Prerequisites and readiness

| Prerequisite | Recall before continuing |
|---|---|
| Module 02 — digital data representation | Binary and hexadecimal, powers of two, integer division and remainder, binary units |
| Module 04 — CPU organization | Load/store instructions, instruction fetch, CPU execution and privilege awareness |
| Module 05 — hardware memory hierarchy | Physical RAM, cache, locality, latency, byte addressability |
| Module 08 — operating systems and process management | Process identity, threads, kernel/user distinction |
| Lesson 01 | Virtual versus physical addresses, address width and theoretical capacity |
| Lesson 02 | Process-specific mappings, R/W/X permissions, private and intentional shared memory |

Readiness check (closed notes, calculator allowed):

1. How many bytes are in 4 KiB? Express the result as a power of two.
2. How many possible addresses are in a fully usable 16-bit byte-addressed teaching model?
3. Divide 4660 by 256, giving the integer quotient and remainder.
4. Convert `0x34` to decimal.
5. Can two processes use the same VA to reach different physical bytes? Why?
6. In model E, can a write succeed against a genuinely read-only mapping?

**Check only after attempting:** 4096 = 2^12 B; 65,536; quotient 18, remainder 52; 52; yes, because translation is scoped to the address space; no, because W permission is absent. Review the relevant earlier lesson for any incorrect answer. Previous lesson gates must be complete or remediated; having received a file is not evidence of mastery.

### 1.3 Learning objectives and scope

By the end, independently:

- Explain paging, pages, frames, mappings and why page granularity matters.
- Compute page/frame counts, the number of offset bits and the address fields for power-of-two page sizes.
- Read an abstract page table, check permissions and translate a permitted resident address using arithmetic and hexadecimal verification.
- Explain how the MMU, page tables, TLB and memory hierarchy cooperate, including on hits and misses.
- Distinguish unmapped, nonresident and prohibited accesses, without inventing a usable physical address when an access fails.
- Draw the complete conceptual translation workflow and explain why a TLB miss is not necessarily a fault.

| Depth | Coverage |
|---|---|
| M — master and demonstrate | Base page size, VPN/PFN/offset, PTE, MMU, TLB, translation arithmetic, lookup and fault distinctions, permission checks |
| A — awareness | Multilevel page tables, huge pages, address-space identifiers, translation invalidation, page-table storage and translation overhead |
| D — deferred | Hardware PTE bit encoding, translation-register programming, walk caches, cross-core TLB shootdown implementation, performance counters, kernel fault-handler implementation |

All numerical exercises in this lesson are M. Awareness-level mechanisms should be explained in plain language; implementation is not required. Demand paging and memory mappings are developed in Lesson 04. CPU data-cache architecture remains Module 05's subject. No live benchmark or real hardware page-table inspection is required.

## 2. Pages and physical frames

### 2.1 Why paging exists

A process uses a virtual address range, but the machine has finite physical memory. Mapping individual bytes would require an impractical amount of metadata. Instead, paging divides a virtual address space into aligned fixed-size units, and divides the corresponding model of physical memory into equally sized slots.

- A **virtual page** is a block of virtual addresses. It may have a mapping, be nonresident, or be unmapped.
- A **physical page frame** is a corresponding aligned block of physical memory addresses that can hold the contents of a resident page. Real physical address spaces may have holes and non-RAM ranges; do not equate every numerical frame label with installed RAM.
- The **page size** is the size of one page and corresponding frame, expressed in bytes for the byte-addressed model.
- A **mapping** associates a virtual page in a particular address space with backing information. For a permitted resident mapping, a physical frame can be identified.

Paging lets the OS allocate available frames instead of requiring one physically contiguous region for every virtually contiguous range. Multiple address spaces can intentionally reference one frame; a legal virtual region may also lack resident physical backing until later. Those behaviors require separate accounting, as later lessons explain.

### 2.2 Model diagram: adjacent pages, scattered frames

```text
Process A virtual pages             Physical memory frames (selected)
+----------------------+            +----------------------+
| VPN 0x12             |----------->| PFN 0x05             |
| 0x1200 .. 0x12FF     |            | 0x0500 .. 0x05FF     |
+----------------------+            +----------------------+
| VPN 0x13             |-----+      | PFN 0x06 (not used   |
| 0x1300 .. 0x13FF     |     |      | by these mappings)  |
+----------------------+     |      +----------------------+
                             +----->| PFN 0x17             |
                                    | 0x1700 .. 0x17FF     |
                                    +----------------------+
```

MODEL: each page/frame is 256 B; both shown mappings are resident and R/W; unspecified VPNs are unmapped in this standalone fixture. The displayed physical frames are selected examples, not a complete physical memory layout. This fixture is independent of Lesson 02 unless explicitly reused. A byte 4 positions into VPN 0x12 maps to byte 4 of frame 0x05, whereas a byte 4 positions into VPN 0x13 maps to byte 4 of frame 0x17. The within-page position remains unchanged.

### 2.3 Page size and its consequences

A 4 KiB page contains 4096 byte positions, numbered 0 through 4095. A 16 KiB page contains 16,384 positions. The appropriate sizes are determined by supported CPU translation modes, OS configuration and the mapping type. A 4 KiB base page is common, but not universal. Some platforms use 16 KiB base pages; some support larger mappings in addition to a base page size.

| Page size | Bytes | Offset bits | Offset range (decimal) |
|---|---:|---:|---|
| 256 B (model E only) | 256 | 8 | 0–255 |
| 4 KiB | 4096 | 12 | 0–4095 |
| 16 KiB | 16,384 | 14 | 0–16,383 |
| 2 MiB (larger mapping example) | 2,097,152 | 21 | 0–2,097,151 |

A larger page covers more bytes with one mapping. This can reduce the number of mappings and increase the amount of memory covered by a limited translation cache. However, if a workload only needs a small portion of a page, the remainder may be unused within that allocation or mapping. This is one form of **internal fragmentation**. Large mappings can also have stricter physical-contiguity and alignment requirements. Smaller pages provide finer mapping granularity but may require more metadata and translation-cache entries for the same range. Neither page size is universally optimal.

## 3. Common educational paging model E

The following model is the same contract used in the module overview and previous lessons. It is deliberately small so that every calculation can be checked on paper.

| Property | Value |
|---|---|
| Addressable unit | 1 byte (B) |
| Virtual address width | 16 bits; `0x0000–0xFFFF` |
| Theoretical virtual coverage | 65,536 B = 64 KiB |
| Physical address width | 15 bits; `0x0000–0x7FFF` |
| Modeled physical RAM | 32,768 B = 32 KiB |
| Page/frame size P | 256 B = 2^8 B |
| Virtual pages | 256, VPN `0x00–0xFF` |
| Physical frames | 128, PFN `0x00–0x7F` |
| Access type | One byte, user-mode, no cross-page access unless expressly stated |
| Translation | Single-level abstract page table; per-address-space context |
| Other assumptions | No huge pages, ASLR, kernel mappings, within-process aliases or dirty/accessed-bit accounting unless stated |

E is not a specification for x86, Arm or RISC-V. Its metadata is logical, not a hardware bit encoding. For a legal nonresident mapping, real OSs may need additional metadata outside a PTE to decide whether and how the access can be resolved. Unspecified VPNs are unmapped in every E exercise. Fixtures are independent unless a continuation is explicitly identified. TLB exercises specify their initial entries. No eviction or timing is modeled unless stated. No actual page-table, TLB or RAM access is required.

### 3.1 Terminology and mathematical notation

| Symbol | Meaning |
|---|---|
| `V` or `VA` | Virtual address, a numerical byte label |
| `PA` | Physical address, available as an authorized result only on successful translation |
| `P` | Page/frame size, measured in bytes |
| `n` | Number of usable independent virtual address bits in a full-range teaching model |
| `m` | Number of usable independent physical address bits in that model |
| `b` | Number of offset bits, when P is a power of two |
| `VPN` | Virtual Page Number; identifies the virtual page, not a physical location |
| `PFN` | Physical Frame Number; identifies the physical frame |
| `offset` | Displacement from the beginning of a page or frame, in bytes |
| `PTE` | Page Table Entry, mapping/status/protection metadata |
| `R/W/X` | Read, write, execute permissions; `—` denotes no access/result as appropriate |

`floor(x)` means the largest integer no greater than x; for our nonnegative addresses this is the integer quotient. `a mod b` is the remainder after integer division of a by positive b. `2^k` means 2 raised to power k. `log2(P)` asks which power of 2 equals P. `×` means multiplication. `0x` indicates hexadecimal. B is byte, KiB = 1024 B, MiB = 1024 KiB, GiB = 1024 MiB. Decimal GB is 10^9 B, not a synonym for GiB.

### 3.2 General mathematical rules

For a fully usable byte-addressed teaching model with power-of-two pages, `P = 2^b B`, and `b ≤ n` and `b ≤ m`:

```text
Virtual address count             = 2^n
Physical address count            = 2^m
Number of possible virtual pages  = 2^n / P = 2^(n-b)
Number of possible frame labels   = 2^m / P = 2^(m-b)
Offset bits                       = log2(P) = b
VPN bits                          = n - b
PFN bits                          = m - b
VPN                               = floor(V / P)
offset                            = V mod P
PA                                = PFN × P + offset  (permitted, resident only)
```

The numerical capacities use P as the number of bytes per page. Number of virtual pages and physical frames are counts, not bytes. The frame-count formula refers to a numerical full-range model; actual usable RAM frames depend on hardware, reservations and configuration. VPN is derived from V. PFN is obtained by lookup in the mapping associated with the address-space context, **not by arithmetic on VPN alone**.

For every successful example, independently verify these invariants:

1. `0 ≤ offset < P`.
2. Reconstruct `V = VPN × P + offset`.
3. Check the VPN and PFN fit their declared ranges and permissions permit the requested operation.
4. Verify `PA mod P = offset` and `floor(PA / P) = PFN`.
5. Check `PA` fits the physical address range.

On an unsuccessful attempt, calculate VPN and offset if V is in range, identify the failure class, and leave PA as `—`. A hypothetical frame number in a prohibited mapping does not authorize the memory access.

### 3.3 Worked example 1A — derive the model E geometry (CALC)

P = 256 B = 2^8 B, so b = 8. Virtual width n = 16; physical width m = 15.

```text
Virtual address count  = 2^16 = 65,536
Virtual pages          = 65,536 / 256 = 256 = 2^8
VPN width              = 16 - 8 = 8 bits

Physical address count = 2^15 = 32,768
Physical frames        = 32,768 / 256 = 128 = 2^7
PFN width              = 15 - 8 = 7 bits
```

The last possible VPN is 255 (`0xFF`) and its last virtual byte is `0xFFFF`. The last frame number is 127 (`0x7F`) and its last physical byte is `0x7FFF`.

```text
16-bit VA:  [ VPN: 8 bits ][ offset: 8 bits ]
15-bit PA:  [ PFN: 7 bits ][ offset: 8 bits ]
```

The offset is eight bits in both representations. The two fields have different upper widths because the virtual and physical address widths differ. Although we write PA using four hexadecimal digits for readability, the leading bit of the corresponding 16-bit binary display must be zero in E (the actual modeled PA is 15 bits).

## 4. Page tables and page-table entries

### 4.1 Why a page table is necessary

Computing VPN and offset tells the processor where an access lies within virtual memory. It does not tell the processor which physical frame currently backs the page. This association can change, and multiple processes may have different associations. The OS establishes and maintains page-table structures to describe these mappings and the associated permissions. Hardware uses those structures, or translation information derived from them, to enforce the relevant rules.

A PTE is **metadata about a mapping**, not the actual memory page. In E, a row in the abstract page table is indexed by VPN. It carries the logical permission, residency and PFN if resident. An unlisted VPN is unmapped. Real PTE formats, state encodings and nonresident mapping metadata depend on the architecture and OS.

### 4.2 Abstract page table example (MODEL)

Process A; model E; independent fixture used throughout sections 4–7. TLB state will be specified separately. All accesses are single-byte user-mode. No eviction or mapping changes except the explicit invalidation demonstration.

| VPN | Mapping status | Resident? | PFN | Logical permission |
|---|---|---|---|---|
| `0x12` | Mapped | Yes | `0x05` | R/W |
| `0x13` | Mapped | Yes | `0x17` | R/W |
| `0x20` | Mapped | Yes | `0x31` | R/W |
| `0x21` | Mapped | Yes | `0x02` | R/W |
| `0x23` | Mapped | Yes | `0x41` | R |
| `0x24` | Mapped | No | — | R/W |
| `0x40` | Mapped | Yes | `0x20` | R/X |
| All others (including `0x22`) | Unmapped | No | — | — |

This table deliberately includes both a legal nonresident page and an unmapped page. They are not the same. A legal nonresident page may eventually receive backing and permit the access; an unmapped address has no legal mapping under the fixture. A denied operation on an existing mapping also requires a different explanation. Model E does not resolve faults automatically in this lesson.

**R/W** permits reads and writes, not execution. **R/X** permits reads and instruction fetch, not writes. **R** permits reads only. These are logical permissions under E, not a universal guarantee that any particular combination is independently encodable on every architecture. Permission checks apply on a TLB hit as well as after page-table lookup.

### 4.3 A page table is not the TLB, a page, or an application cache

| Structure | Role | Contains application data bytes? |
|---|---|---|
| Virtual page | Unit of virtual addresses | Names a region, whose backing may hold data |
| Physical frame | Unit of physical memory | May hold data, code or other allocated contents |
| Page table | Mapping metadata for an address space | No, not the application's mapped contents |
| PTE | One mapping/next-level/status/protection entry in a translation structure | No |
| TLB | Fast cache of translation information | No |
| CPU data cache | Stores recently accessed data/cache lines | Yes, when holding application data |

Page tables themselves occupy memory, and accesses to their metadata can use caching mechanisms. That does not turn a TLB into a CPU data cache. A page-table walk is the process of resolving translation metadata, not reading the application byte from storage.

## 5. Worked translations: from virtual address to physical address

### 5.1 Worked example 1B — translate `0x1234` (CALC)

Use the section 4.2 table, process A, R access. Assume direct table lookup, before introducing TLB traces.

**Step 1 — convert the address.** Hexadecimal digits 1, 2, 3, 4 occupy positions with weights 4096, 256, 16 and 1.

```text
V = 0x1234
  = 1×4096 + 2×256 + 3×16 + 4
  = 4096 + 512 + 48 + 4
  = 4660
```

**Step 2 — divide by the page size.**

```text
4660 = 18×256 + 52
VPN = 18 = 0x12
offset = 52 = 0x34
```

**Step 3 — look up VPN 0x12 in A's page table.** It is resident, PFN 0x05, permission R/W. R is allowed.

**Step 4 — reconstruct PA.**

```text
PFN = 0x05 = 5
Frame base = 5×256 = 1280 = 0x0500
PA = 1280 + 52 = 1332 = 0x0534
```

**Step 5 — independently verify the result.**

```text
VA:  0001 0010 | 0011 0100    (16 bits)
VPN: 0001 0010 = 18
Off:             0011 0100 = 52
PFN: 0000101 = 5             (7 bits)
PA:  0000101 | 00110100       (15 bits)
     = 0x0534 (hex display) = 1332
```

The low eight bits are unchanged. Dividing 1332 by 256 gives quotient 5 and remainder 52. Both address ranges are valid. The result identifies the byte location, not its stored value. The value cannot be inferred from this table.

### 5.2 Worked example 1C — cross a page boundary using two separate accesses

| R access | V in decimal | Division by 256 | VPN | Offset | PFN | PA |
|---|---:|---|---|---|---|---|
| `0x12FF` | 4863 | 18×256 + 255 | `0x12` | `0xFF` | `0x05` | `0x05FF` |
| `0x1300` | 4864 | 19×256 + 0 | `0x13` | `0x00` | `0x17` | `0x1700` |

First PA: `5×256+255 = 1535`. Second PA: `23×256+0 = 5888`. At the boundary, the offset returns to zero and the VPN increments by one. The physical addresses are not adjacent; the new frame is selected from the next virtual page's mapping. These are two one-byte accesses, not one cross-page multi-byte access. A real multi-byte operation that spans pages may require translation and protection checks for both; its exact behavior is deferred.

### 5.3 Worked example 1D — why some lookups do not produce a PA

Use the same table, direct lookup.

| Request | VPN | Offset | Table observation | Outcome | PA |
|---|---|---|---|---|---|
| R `0x2200` | `0x22` | `0x00` | Unlisted VPN | UNMAPPED | — |
| W `0x2304` | `0x23` | `0x04` | Resident, read-only | PERM (permission fault) | — |
| R `0x2407` | `0x24` | `0x07` | Legal mapping, nonresident | NR (nonresident fault) | — |
| X `0x4008` | `0x40` | `0x08` | Resident, R/X | OK | `0x2008` |

For the last row, `0x20 = 32`, offset = 8, `32×256+8 = 8200 = 0x2008`. For the other rows, do not write a physical address even when a PFN appears in the page-table row. This is a trace of an access outcome, not a request to bypass permission.

A processor reports translation/protection exceptions using architecture-specific mechanisms. The three failure labels used here are logical exercise categories, not universal hardware exception names. A legal nonresident access can be resolved and retried by the OS in suitable circumstances; a true permission violation or unmapped address may cause a process-level error. Lesson 04 explains fault handling in detail.

## 6. Memory Management Unit (MMU)

### 6.1 What it is and how it cooperates with the OS

The MMU is processor-associated hardware that supports address translation and access protection. In the systems assumed here, a CPU-generated virtual address must be interpreted using the appropriate translation context. The OS selects and maintains the mapping structures and privilege policy. The MMU uses applicable translation information and enforces architectural rules on accesses. The OS handles relevant exceptions and mapping changes.

The following workflow is conceptual, not an exact microarchitectural pipeline. Modern processors may perform steps in parallel, and the precise mechanisms differ across architectures.

```text
                 OS-managed address-space context and mappings
                                  |
                                  v
CPU instruction generates VA + access kind (R/W/X) + privilege
                                  |
                                  v
                       MMU translation/protection
                     /                             \
        legal resident translation             cannot satisfy access
                    |                                    |
             authorized PA                        exception to OS
                    |                             (no PA result yet)
                    v
             cache/memory hierarchy
                    |
            requested read/write/fetch
```

The OS need not execute software instructions for every successful user-mode memory access. In a hardware-supported translation design, permitted resident accesses can be handled by processor hardware using already established mappings. On some architectures, software is involved in TLB refill; do not generalize one processor's approach to all processors.

### 6.2 Why direct arithmetic alone is insufficient

Consider Lesson 02's example: A and B both read VA `0x1234`. A maps VPN `0x12` to PFN `0x05`; B maps it to PFN `0x09`. The VPN and offset are identical, but the physical outcomes are `0x0534` and `0x0934`. The address-space identity is therefore a necessary part of translation. Moreover, knowing a PFN is not enough to authorize access. The relevant permissions and privilege must also be checked.

### 6.3 Page-table lookup and page-table walk

A flat teaching table uses VPN to select one row directly. In real multilevel structures, successive groups of address bits guide the lookup through tables until a suitable leaf entry or a failure is encountered. Each table can contain entries pointing to another table or, at permitted leaf levels, backing physical memory. The page-offset bits then locate the byte within the mapped extent.

A walk consults memory-resident translation metadata and may involve caches. It does **not** necessarily trigger storage I/O, and it is not by itself a page fault. A translation can succeed even when no cached TLB entry was initially found. The hardware or OS refill strategy is architecture-specific.

## 7. Translation Lookaside Buffer (TLB)

### 7.1 Why a translation cache matters

CPU instructions access memory frequently. Repeating a full page-table lookup for every instruction fetch, load or store adds work. A TLB is a fast hardware cache of translation information, including enough relevant context/protection information to support correct access checks. It may hold translations for recently or frequently accessed pages, depending on the implementation.

- A **TLB hit** means the relevant cached translation is found. It does not by itself prove the requested operation is permitted.
- A **TLB miss** means the relevant translation was not found in that cache. A page-table lookup can resolve it without a fault when the mapping is resident and permitted.
- A **page fault** is an architectural exception associated with translation/protection conditions; a legitimate nonresident access is one example. Not all translation exceptions have the same hardware name or outcome.
- A **CPU data-cache miss** concerns the requested data, not the address translation. A data-cache miss can occur when the TLB hits, and a TLB miss can occur even when data is cached.

### 7.2 Original roadmap translation diagram (conceptual)

```text
VA: [ virtual page number | offset ]
       │                   │
       ▼                   │
    TLB lookup             │
   hit │   miss → page-table walk/lookup → valid? → install translation
       │                              missing/prohibited → exception to OS
       ▼                   │
  PFN + permission check   │
       └──────────┬────────┘
                  ▼
     PA: [ physical frame number | same offset ] → memory hierarchy
```

Read the `valid?` branch as requiring a legal, permitted, resident translation in model E. A legal nonresident entry is not installed and also leads to an exception. The successful miss branch joins the same permitted PFN-plus-offset path as a successful hit; a prohibited hit leads to an exception rather than an authorized PA. The original roadmap diagram is preserved above; the explicit model flow below makes those branches unambiguous.

```text
Input: address-space context, V, requested R/W/X
          |
          v
Split V into VPN + offset (retain offset)
          |
          v
Look up (context, VPN) in TLB
    | hit                         | miss
    v                             v
Cached translation          Consult abstract page table
    |                             |
    |                        mapped? -- no --> UNMAPPED / no PA
    |                             | yes
    |                        permitted? -- no --> PERM / no PA
    |                             | yes
    |                        resident? -- no --> NR / no PA
    |                             | yes
    |                        cache translation
    |                             |
    +--------------+--------------+
                   v
           permission check
           |              |
       allowed          denied --> PERM / no PA
           |
           v
       PFN × P + offset --> PA --> requested access
```

The order of the explicit logical checks on a miss is a teaching convention for this file: first mapped, then permitted, then resident. Fixtures avoid ambiguous combinations unless specified. Real processors may check status and protection during the walk or in a hit path, and fault-priority rules differ. No failed lookup adds a TLB entry under E. On a permitted hit, use the cached translation with the current permissions; consistency with the mapping is maintained by the invalidation assumption below.

### 7.3 TLB trace: empty start, successful miss, hit, denied hit

MODEL: use the section 4.2 table for process A. Initial TLB empty. Key = `(address-space context, VPN)`. No replacement/eviction, no timing, no remapping and no handler resolving faults. H means hit, M means miss, and lookup classification refers to the first lookup of each listed access. A valid permitted resident miss fills the TLB; no extra retry is counted as a separate trace row. A permitted resident hit can reuse the entry. A permission fault on a hit does not remove the otherwise valid read-only cached mapping in this model.

| Step | Request | VPN | Offset | Lookup | Outcome | PA | TLB VPNs after step (A) |
|---:|---|---|---|---|---|---|---|
| 1 | R `0x1234` | `0x12` | `0x34` | M | OK, fill | `0x0534` | 12 |
| 2 | R `0x12FF` | `0x12` | `0xFF` | H | OK | `0x05FF` | 12 |
| 3 | R `0x1300` | `0x13` | `0x00` | M | OK, fill | `0x1700` | 12,13 |
| 4 | R `0x2304` | `0x23` | `0x04` | M | OK, fill | `0x4104` | 12,13,23 |
| 5 | W `0x2304` | `0x23` | `0x04` | H | PERM | — | 12,13,23 |
| 6 | R `0x2200` | `0x22` | `0x00` | M | UNMAPPED | — | 12,13,23 |
| 7 | R `0x2407` | `0x24` | `0x07` | M | NR | — | 12,13,23 |
| 8 | R `0x2305` | `0x23` | `0x05` | H | OK | `0x4105` | 12,13,23 |

The TLB VPN lists use hexadecimal shorthand (`12` = `0x12`, etc.). Each resident translation uses the section 4.2 mapping. In row 4, the PFN is `0x41 = 65`; PA = `65×256+4 = 16,644 = 0x4104`. Row 8 uses the same frame with offset 5, so PA = 16,645 = `0x4105`. The remaining successful addresses were derived in earlier examples.

Count all first lookups: three hits (steps 2, 5, 8) and five misses (1, 3, 4, 6, 7). There are five successful accesses and three faults. Three successful misses fill the TLB; the two failed misses do not. The denied hit proves a hit is not the same thing as success. The hit fraction is `3/8 = 37.5%` for this particular invented trace only. It is not a hardware measurement or a representative application hit rate.

### 7.4 Process context and TLB validity (A)

The same VPN must not accidentally use a translation from a different address space. A process/context switch may cause an architecture to retain translations with suitable tags or invalidate entries that should no longer be used. An **Address-Space Identifier (ASID)** is an architecture-specific example of a tag used to distinguish translations belonging to different address spaces. Real implementations may use other names and mechanisms. E abstracts these details by using context plus VPN as a key. It does not require ASID encoding or management.

**Context exercise (MODEL):** reuse Lesson 02's private mapping: A VPN `0x12` → PFN `0x05` R/W, B VPN `0x12` → PFN `0x09` R/W. Initially, only A's entry is cached. With no eviction, A reads `0x1234` → H, `0x0534`; B reads `0x1234` → M, `0x0934` and fills its own entry; A reads again → H, `0x0534`. B's lookup never uses A's cached translation.

### 7.5 Mapping changes and stale translations (A)

Suppose the OS changes A's VPN `0x12` from PFN `0x05` to PFN `0x19` with R/W permissions unchanged. In this independent paper example, the new frame is available for this mapping and there is no conflicting alias. A previously cached entry points to the old frame. Continuing to use it would contradict the new mapping. Before reuse the affected cached translation must be invalidated or otherwise made consistent under the architecture's rules.

```text
Before mapping change: cached (A, 0x12) -> PFN 0x05
OS changes mapping:   table  (A, 0x12) -> PFN 0x19
Consistency step:     affected old cached translation no longer usable
Next R 0x1234:        M, consult new mapping, fill, PA = 0x1934
```

`0x19 = 25`, so new PA = `25×256+52 = 6452 = 0x1934`. A subsequent read of the same page can hit the new entry. Permission changes also require consistency; an obsolete writable translation must not continue to authorize writes after the mapping becomes read-only. Real systems must coordinate such changes across relevant processors and obey architecture-specific ordering requirements. Implementation, privileged instructions, and shootdown protocols are out of scope.

## 8. Page-table hierarchy and size (A)

### 8.1 Worked example 2 — naive flat table in a separate 32-bit teaching model

MODEL: 32-bit fully usable byte-addressed virtual range, 4 KiB base pages, hypothetical full flat table with one 4 B entry per possible virtual page. This is **not** E, is not a real PTE-format claim, and assumes the entire table is allocated. No physical address width is needed because we are only counting virtual pages and table metadata.

```text
P = 4 KiB = 4096 B = 2^12 B
Offset bits = 12
VPN bits = 32 - 12 = 20
Possible virtual pages = 2^32 / 2^12 = 2^20 = 1,048,576
Table bytes = 1,048,576 entries × 4 B/entry
            = 4,194,304 B = 4 MiB
```

Verification: `4×1024×1024 = 4,194,304`. This counts only the assumed table storage, not application data, frame allocation, other OS metadata, TLB storage or allocator overhead. The size of a PTE (4 B in the hypothetical model) is not the page size (4096 B).

### 8.2 Why hierarchical tables help sparse address spaces

An address space may contain widely separated regions, leaving large holes. A naive fully allocated flat table has entries for every possible virtual page. A multilevel table can omit lower-level structures for large unmapped regions, trading less metadata in sparse situations for additional lookup steps on some misses.

```text
Virtual address: [ index A | index B | offset ]
                       |         |
                       v         |
                   root table    |
                     | entry     |
                     +--> lower table <--+
                              |
                           leaf entry
                              |
                           frame base + offset

Unused root entry: no lower table required for its unmapped range.
```

MODEL: this is a generic two-level conceptual illustration, not E or a particular architecture. A leaf may occur earlier for a supported larger mapping. Page-table hierarchy does not mean an application page has been split into smaller application pages. It organizes translation metadata. No requirement to build, edit or dump real page tables.

### 8.3 Real architecture awareness — RISC-V Sv39

RISC-V Sv39, a virtual-memory scheme for RV64, uses a 39-bit virtual address space with sign-extension constraints in the 64-bit address representation. For a 4 KiB base page, the virtual address fields are three 9-bit VPN components and a 12-bit offset (`9+9+9+12 = 39`). The 27 VPN bits guide a three-level translation. Each page table contains 512 entries (`2^9`), each 8 B, so one table is `512×8 = 4096 B = 4 KiB`. Larger aligned leaf mappings of 2 MiB and 1 GiB are supported under Sv39's rules.

```text
Sv39 low 39-bit field (base-page case):
[ VPN[2]: 9 ][ VPN[1]: 9 ][ VPN[0]: 9 ][ offset: 12 ]
       root        next          leaf       unchanged
```

The upper bits of a valid 64-bit Sv39 virtual address must follow the sign-extension rule; do not interpret the low-field sketch as permission to use arbitrary 64-bit addresses. This example is an awareness comparison, not an expansion of model E and not a claim about your machine's processor or installed RAM. Exact registers, bit encodings, translation algorithms, exceptions and page-table configuration are deferred.

## 9. Translation overhead and engineering trade-offs

### 9.1 Worked example 3 — illustrative serial translation cost (CALC)

MODEL: 100 translation lookups, 95 hits and 5 misses; each TLB lookup costs 1 ns; on a miss an additional 40 ns is spent on the walk; no faults, overlap, retry cost or data access included. ns = nanosecond = one billionth of a second. These are invented teaching values, not measured CPU latencies.

```text
Hit cost  = 1 ns
Miss cost = 1 + 40 = 41 ns
Total translation time = 95×1 + 5×41
                       = 95 + 205 = 300 ns
Average translation component = 300 / 100 = 3 ns/access
```

Independent check using hit fraction `h = 95/100 = 0.95`:

```text
Average = h × hit cost + (1-h) × miss cost
        = 0.95×1 + 0.05×41
        = 0.95 + 2.05 = 3 ns/access
```

Equivalently, pay 1 ns for every lookup and an average extra `0.05×40 = 2 ns`. This does not include ordinary memory access, data-cache lookup, stalls caused by unrelated activity, or page-fault handling. Real processors may overlap some work and contain multiple TLB levels and translation-related caches. Do not derive actual performance from this simplified serial model.

### 9.2 Page coverage illustration

If a hypothetical TLB holds 64 distinct entries for equal-size base pages, and every entry maps a different range, its nominal coverage is `64×page size`. At 4 KiB this is 256 KiB; at 16 KiB this is 1024 KiB = 1 MiB. These examples assume 64 usable entries for either size and no overlap, not that a real TLB supports both sizes with the same capacity. Larger mappings can improve nominal coverage, but actual hit rates depend on access patterns, capacity, organization, mapping types and other implementation choices.

### 9.3 Engineering considerations

| Mechanism | Benefit | Cost or limitation |
|---|---|---|
| Paging | Flexible virtual-to-physical mappings and protection | Metadata, fixed-size granularity, translation work |
| TLB | Avoid many repeated table lookups | Limited coverage, misses, invalidation complexity |
| Smaller pages | Finer mapping and protection granularity | More entries for large mapped ranges |
| Larger mappings | Greater translation coverage per entry | Alignment, physical allocation constraints, possible internal fragmentation |
| Hierarchical tables | Avoid lower-level metadata for holes | Extra levels on some walks, structure-management complexity |
| Context-aware translation | Isolation between address spaces | Context management and translation consistency requirements |

### 9.4 Locality and memory-intensive loops

Module 05 introduced locality as repeated use of the same data or nearby data. Paging creates another relevant notion: accessing multiple bytes within one page may reuse a single translation. In E, a sequential byte loop within `0x1200–0x12FF` can reuse VPN `0x12` after its first successful translation, if it remains cached. An access to `0x1300` needs a translation for a different VPN. A strided access pattern that visits many different pages may increase pressure on translation caches. This intuition alone is not proof of a TLB bottleneck; CPU data caches, memory bandwidth, computation, paging activity and other factors can also matter. Production performance analysis belongs in Module 17.

## 10. Real-world engineering relevance and downstream boundaries

| Discipline | Why this lesson matters |
|---|---|
| Software Engineering / Python & DSA | Understand virtual contiguity, memory layout, locality and why data structures can have different memory access patterns. Language-specific allocation is later. |
| Data Engineering & Architecture | Understand why scanning large arrays or mapped datasets touches many pages. Actual file-mapping and data-pipeline optimization are later. |
| Backend & Distributed Systems | Reason about independent process mappings, worker address spaces and memory isolation. Do not infer resource use from virtual address capacity. |
| DevOps, SRE & Platform Engineering | Distinguish translation mechanisms from memory pressure symptoms and avoid treating every miss as a storage incident. Actual observability and limits are downstream. |
| ML / Deep Learning | Large tensors and datasets may traverse many host memory pages; translation is one possible component of CPU-side performance. Device memory is a separate subject. |
| MLOps / ML Platform | Model-serving processes depend on correct address-space and memory management; diagnose using measured resource scopes, not toy timing. |
| Generative AI / LLM Engineering | Host-side tokenization, data loading and inference workers involve memory accesses. GPU translation, VRAM and model-runtime optimizations are deferred. |
| Agentic AI Engineering | Concurrent workers can have separate address spaces and translation contexts; orchestration and resource controls are learned later. |
| AI Infrastructure Engineering | Large working sets and virtualized environments make translation overhead and memory protection relevant. Hardware/guest translation and capacity planning require deeper later study. |
| Full-Stack AI Engineering | Backend and application processes rely on OS-provided mappings; profiling and deployment remain later subjects. |
| AI Solution Engineering & Architecture | Communicate memory bottleneck hypotheses, isolation requirements and limitations using accurate terms rather than unsupported causal claims. |

Module 10 extends file-backed memory/page-cache relationships. Module 12 develops runtime memory organization. Module 15 introduces virtual machines and container resource isolation; guest and host translation are not modeled in E. Module 16 covers GPU and accelerator memory, not assumed here. Module 17 develops measurement and troubleshooting. Do not configure huge pages, change OS policy, or make production cost/performance claims from this lesson alone.

## 11. Common mistakes and misconceptions

| Mistake | Correction |
|---|---|
| Page and frame mean the same address range | A page is virtual; a frame is physical; a mapping relates them. |
| Every virtual page already occupies RAM | Virtual page labels do not establish residency or even a legal mapping. |
| The page size is always 4 KiB | It depends on architecture, OS and mapping. E uses 256 B only for education. |
| PFN is the same as VPN | VPN is derived from V; PFN is obtained from the appropriate mapping. |
| Offset is translated into a new offset | In an aligned equal-size mapping, the within-page displacement remains unchanged. |
| A page table entry is a page | A PTE is metadata, not the data page it describes. |
| A TLB stores the bytes of the program | It stores translation information; data caches store data. |
| A TLB hit is proof of permission | Permission checks still apply. |
| A TLB miss is always a page fault | A permitted resident entry can resolve a miss. |
| A page-table walk means reading from disk | The walk consults translation metadata; ordinary successful translation need not read storage. |
| A fault always means the computer is out of memory | A fault can be a normal legal nonresident access or an invalid/prohibited operation. |
| A denied access can be recorded as a successful PA | E requires `—` for any unsuccessful access. |
| Adjacent virtual pages always occupy adjacent frames | The mappings determine the physical positions. |
| A cached translation can be used indefinitely after remapping | Relevant stale translation information must be made unusable before reuse. |
| The serial timing example is a benchmark | It is an explicitly invented model, not measured hardware behavior. |

## 12. Practical exercises — paper only

### 12.1 Safety and evidence contract

All activities below are manual calculations, diagrams and table traces. Use paper or the existing learning notes. No programming, admin/root access, installation or system configuration is required. Do not inspect actual PTEs, `/proc/pagemap`, real process addresses, physical memory or restricted mappings. Do not modify page sizes, cache policies, swap, kernel settings, protections or other processes. Do not deliberately allocate memory, induce faults or pressure on the computer, stress-test or reproduce OOM. Test payload allocation = 0 B, intentional swap activity = 0, test-file workload = 0. Ordinary use of an existing document viewer or calculator is not an enforceable hardware resource cap. If a tool asks for elevation, cancel. No live route is required for this lesson.

Label the exercise assumptions MODEL; invented data SAMPLE; your independently derived arithmetic CALC; conceptual explanations THEORY. LIVE is reserved for actual authorized observations in later activities, not these fixtures. UNKNOWN marks an unavailable fact or source. Do not record raw process IDs, confidential paths, memory contents or actual addresses. Source IDs and exact sections relevant to this lesson can be recorded in `learning-notes.md` using the existing roadmap reference register; no source need be invented or claimed read if it was inaccessible.

For each trace: state the model, context, access kind, starting TLB state if applicable, page size, quotient/remainder, permission/residency result, PA if authorized, and verification. For direct-lookup tasks do not report a TLB hit or miss unless the task specifies cache state. Attempt all exercises before viewing the solutions. Correct final numbers without reasoning are incomplete evidence.

### 12.2 Exercises

**E01 — Page geometry (M).** Derive the offset bits, VPN width, PFN width, virtual page count and physical frame count for model E. Verify the maximum VPN and PFN and their final byte addresses.

**E02 — Another page size (M).** Separate fully usable 32-bit virtual model, 4 KiB pages. Compute offset bits, VPN bits, total virtual pages and hypothetical fully allocated flat-table size for 4 B entries. In a separate 32-bit model with 16 KiB pages, compute offset bits and virtual page count. No physical width assumed.

**E03 — Four mandatory roadmap traces (M).** Use the section 4.2 table. Direct lookup: R `0x20FF`, R `0x2100`, R `0x2200`, W `0x2304`. For each give VPN, offset, status, PFN when appropriate and permitted PA. Explain the boundary between the first two addresses.

**E04 — Both model limits (M).** Independent E fixture: VPN `0x00` → PFN `0x00`, R; VPN `0xFF` → PFN `0x7F`, R; all else unmapped. Trace reads `0x0000`, `0x00FF`, `0xFF00`, `0xFFFF`. Verify the endpoints. Is `0x10000` representable in E? Do not wrap an out-of-range teaching address.

**E05 — TLB and permission trace (M).** Use section 4.2 but reset the TLB to empty. Access R `0x2300`, R `0x23FF`, W `0x2301`, R `0x2400`, R `0x2201`, R `0x2302`. No eviction, no mapping change, no fault resolution. Track hit/miss, VPN, offset, outcome, PA and cache entries after each step.

**E06 — Context isolation (M).** Independent E fixture, A VPN `0x12` → PFN `0x05` R/W, B VPN `0x12` → PFN `0x09` R/W; initial TLB empty, no eviction. Trace A:R `0x1234`, B:R `0x1234`, A:W `0x1235`, B:R `0x12FF`. Explain why same VPN does not imply a shared TLB entry.

**E07 — Draw and classify (M/A).** Draw the translation workflow from memory. Explain (a) permitted resident miss, (b) prohibited hit, (c) legal nonresident miss, (d) CPU data-cache miss after a permitted TLB hit. At awareness depth explain why remapping requires translation consistency. Use no real addresses.

**E08 — Hypothetical translation cost (M).** Separate invented serial model: 200 lookups, 180 hits, 20 misses, 2 ns per lookup plus 30 ns per miss; no faults, no overlap or other cost. Compute miss cost and average translation component. Calculate nominal coverage of 32 nonoverlapping 4 KiB translations. Explain why neither calculation predicts real application latency.

**E09 — Page-table storage and architecture (A/M arithmetic).** Explain why sparse mappings can benefit from hierarchical tables. For Sv39 base pages, recall the three 9-bit VPN fields and 12-bit offset. Compute bytes in a table of 512 entries of 8 B. Explain why this does not imply all architecture PTEs are 8 B.

**E10 — Teach-back (M).** Without reading this file, explain paging in five sentences to a beginner. Include the difference between page and frame, how a PTE relates them, what the MMU does, what a TLB caches, and why a TLB miss need not be a page fault. Give one memory-intensive engineering example and one trade-off. Record the unanswered question (or state none after review) in learning notes.

### 12.3 Worked solutions (CALC / MODEL, not LIVE)

**E01.** P=2^8 B, b=8; VPN=16−8=8 bits; PFN=15−8=7 bits. Virtual count=2^8=256 pages; physical count=2^7=128 frames. Max VPN `0xFF`: `255×256+255=65,535=0xFFFF`. Max PFN `0x7F`: `127×256+255=32,767=0x7FFF`.

**E02.** 4 KiB=2^12 B. b=12, VPN=20, pages=2^20=1,048,576, metadata=1,048,576×4=4,194,304 B=4 MiB. With 16 KiB=2^14 B, b=14, VPN=18 bits, page count=2^18=262,144. Larger pages cover the same numerical range with fewer possible page numbers; this does not establish actual resident memory.

**E03.**

| V / kind | VPN (decimal) | Offset (decimal) | Outcome | PFN for successful access | PA |
|---|---|---|---|---|---|
| `0x20FF` R | `0x20` (32) | `0xFF` (255) | OK | `0x31` (49) | `0x31FF` |
| `0x2100` R | `0x21` (33) | `0x00` (0) | OK | `0x02` (2) | `0x0200` |
| `0x2200` R | `0x22` (34) | `0x00` (0) | UNMAPPED | — | — |
| `0x2304` W | `0x23` (35) | `0x04` (4) | PERM | — | — |

Check first V=`32×256+255=8447`; PA=`49×256+255=12,799`. Second V=`33×256=8448`; PA=`2×256=512`. Third V=`34×256=8704`. Fourth V=`35×256+4=8964`. The resident read-only entry exists in the fourth row, but the operation is not authorized, so no usable PA is reported. The first and second V are consecutive, but their physical mappings are not; offset resets to zero.

**E04.**

| V | VPN | Offset | PFN | PA (hex / decimal) |
|---|---|---|---|---|
| `0x0000` | `0x00` | `0x00` | `0x00` | `0x0000` / 0 |
| `0x00FF` | `0x00` | `0xFF` | `0x00` | `0x00FF` / 255 |
| `0xFF00` | `0xFF` | `0x00` | `0x7F` | `0x7F00` / 32,512 |
| `0xFFFF` | `0xFF` | `0xFF` | `0x7F` | `0x7FFF` / 32,767 |

Last frame begins at 127×256=32,512; last byte =32,512+255=32,767. `0x10000`=65,536 is outside 16-bit E and is rejected as an invalid exercise input, not translated or wrapped.

**E05.**

| Step | VPN | Offset | TLB | Outcome | PA | Cache VPNs (hex) |
|---:|---|---|---|---|---|---|
| 1 | `0x23` | `0x00` | M | OK, fill | `0x4100` | 23 |
| 2 | `0x23` | `0xFF` | H | OK | `0x41FF` | 23 |
| 3 | `0x23` | `0x01` | H | PERM | — | 23 |
| 4 | `0x24` | `0x00` | M | NR | — | 23 |
| 5 | `0x22` | `0x01` | M | UNMAPPED | — | 23 |
| 6 | `0x23` | `0x02` | H | OK | `0x4102` | 23 |

Frame 0x41 base=65×256=16,640; authorized offsets 0, 255, 2 give 16,640, 16,895, 16,642 respectively. Failed accesses neither produce a PA nor add an entry; the existing read-only cache entry remains valid.

**E06.**

| Step | Context/VPN | Offset | TLB | Outcome | PA | Cache keys after step |
|---:|---|---|---|---|---|---|
| 1 | A/`0x12` | `0x34` | M | OK | `0x0534` | A/12 |
| 2 | B/`0x12` | `0x34` | M | OK | `0x0934` | A/12, B/12 |
| 3 | A/`0x12` | `0x35` | H | OK | `0x0535` | A/12, B/12 |
| 4 | B/`0x12` | `0xFF` | H | OK | `0x09FF` | A/12, B/12 |

Arithmetic: 5×256+52=1332; 9×256+52=2356; 5×256+53=1333; 9×256+255=2559. Context is part of the key, and both private mappings permit the requests. The model abstracts actual tag management.

**E07.** Compare your diagram to section 7.2 only after drawing it. (a) Miss finds permitted resident mapping, fills, succeeds; no page fault necessary. (b) Cached translation found but operation prohibited, fault/no PA. (c) Legal mapping nonresident, fault/no PA at this step; possible later resolution. (d) Valid translation does not imply data already in the data cache; a data miss can be served by the memory hierarchy. Remapping requires obsolete translations to be invalidated or otherwise made consistent before reuse.

**E08.** Miss cost =2+30=32 ns. Total=180×2+20×32=360+640=1000 ns. Average=1000/200=5 ns/access. Independent check=2+(20/200)×30=5 ns/access. Coverage=32×4096=131,072 B=128 KiB. Both assume stated artificial costs/capacity and exclude actual data access and real hardware behavior.

**E09.** Unmapped high-level entries avoid allocating many lower tables; more levels can add lookup work. Sv39: `9+9+9+12=39`, 512×8=4096 B. PTE size and hierarchy are architecture-specific; the earlier hypothetical 4 B flat-table entry is a different model.

**E10.** Check for five distinctions without copying a memorized paragraph. Example: a data-processing loop touching many pages may require many translations; a TLB reduces repeated lookups, but its finite coverage and metadata consistency are costs. Avoid implying that page faults, TLB misses or RAM capacity can be inferred from the example alone.

## 13. Independent mastery gate and remediation

Complete this gate closed notes, calculator allowed. Do not use the worked-solution section during the attempt. Record the actual attempt and your intermediate calculations in the Lesson 03 record of `learning-notes.md`. The roadmap requires all four traces, both boundary cases, two page-count calculations and the TLB explanation to be correct. Additional diagram and fault distinctions support the stated learning objectives. No averaging can override a failed core skill.

| Gate task | Required evidence |
|---|---|
| G03-1 | Calculate E virtual and physical page counts and field widths; show powers of two. |
| G03-2 | Complete the four mandatory E03 traces: VPN, offset, permission/residency status, permitted PA or no PA. All four correct. |
| G03-3 | Explain both adjacent page-boundary pairs (0x12FF→0x1300 and 0x20FF→0x2100), and E minimum/maximum valid addresses with no wrap. |
| G03-4 | Explain TLB hit, miss, and fault; show a repeated resident read hitting after initial miss and a denied write against a cached read-only mapping. |
| G03-5 | Draw the translation diagram with context, split, lookup, success path, permission check, and failure path; no wrong PA on unsuccessful access. |
| G03-6 | Distinguish pages/frames/PTEs, TLB/data cache, and architecture-independent model assumptions; explain one engineering trade-off. |

The G03 labels are lesson-local gate identifiers, not the module's guided laboratory G. Score each task using the existing mastery convention:

- **0:** cannot explain or perform correctly.
- **1:** partial success, a misconception, missing intermediate reasoning or reliance on hints.
- **2:** correct, independently explained and verified, with proper units/assumptions and no unsafe actions.

All six tasks must reach 2, including all required roadmap checks. Note safety/evidence integrity independently; an unsafe action or fabricated live result is a veto, not a point deduction to average away. Correct and independently retest any failed core skill before continuing.

### 13.1 Fresh independent retest fixture

Use a new E page table for process A (all unspecified VPNs unmapped):

| VPN | Resident? | PFN | Permission |
|---|---|---|---|
| `0x34` | Yes | `0x0A` | R/W |
| `0x35` | Yes | `0x6C` | R |
| `0x37` | No (legal region) | — | R/W |
| `0xFF` | Yes | `0x7F` | R |

Initial TLB empty, no eviction/remapping/fault resolution. Trace R `0x34FF`, R `0x3500`, W `0x3501`, R `0x3600`, R `0x3702`, R `0x3502`, R `0xFFFF`. Calculate VPN and offset for every row, H/M, outcome, permitted PA, and cache state. Recalculate virtual and physical counts for E and explain the 0x34FF→0x3500 boundary. Draw the model workflow independently. State how to verify a PA and why the NR and PERM rows have no PA.

**Retest key — open only after completing the attempt:**

| Step | VPN | Offset | H/M | Outcome | PA | Cached VPNs (hex) |
|---:|---|---|---|---|---|---|
| 1 | `0x34` | `0xFF` | M | OK | `0x0AFF` | 34 |
| 2 | `0x35` | `0x00` | M | OK | `0x6C00` | 34,35 |
| 3 | `0x35` | `0x01` | H | PERM | — | 34,35 |
| 4 | `0x36` | `0x00` | M | UNMAPPED | — | 34,35 |
| 5 | `0x37` | `0x02` | M | NR | — | 34,35 |
| 6 | `0x35` | `0x02` | H | OK | `0x6C02` | 34,35 |
| 7 | `0xFF` | `0xFF` | M | OK | `0x7FFF` | 34,35,FF |

Arithmetic checks: `10×256+255=2815`; `108×256+0=27,648`; `108×256+2=27,650`; `127×256+255=32,767`. Counts are 256 virtual pages and 128 modeled physical frames. At the page boundary the VA increases by one, VPN increases, offset resets, but physical position is determined by the new mapping. Each allowed PA reconstructs the same offset and stays in range. The denied and nonresident accesses cannot currently complete; cached state alone is insufficient. If a particular retest item was already memorized, construct a new fixture with distinct legal frames, a read-only entry, a nonresident entry and an unlisted VPN and have the reasoning independently checked.

### 13.2 Remediation map

| Gap | Revisit | Fresh independent evidence |
|---|---|---|
| Powers-of-two or units error | Module 02 and Lesson 01; §3 | Calculate counts and bit fields with a new page size and stated width |
| Confused VPN and PFN or boundary | §3–5 | Translate first/last bytes of two mapped pages with different frames |
| Wrong permission or context | Lesson 02; §4, §6–7 | Compare two context mappings and trace read/write permissions |
| TLB hit/miss/fault confusion | §7 | Trace a new empty-cache fixture including permitted miss, denied hit and NR |
| Page size or metadata-size confusion | §2, §8 | Explain difference; compute a new hypothetical flat-table size |
| Unsupported performance conclusion | §9 | State model assumptions and explain limits of the calculated result |

### 13.3 Learning-note handoff

In `learning-notes.md`, enter an independent explanation, an annotated diagram/formula, a hand-worked example with intermediate steps and units, your verification method, one boundary/error case, a downstream use and trade-off, source IDs/sections and actual access status where relevant, unresolved question, mistakes and correction, and the retest result with mastery score. Record study time without treating it as evidence of mastery. Revisit tomorrow and one week later; repeat closed-notes explanation and a fresh example. Do not fill in any field as LIVE based on these paper cases.

## 14. Summary and next step

Paging groups virtual addresses into pages and physical memory into frames. VPN selects the virtual page; offset selects a byte within it. A page table supplies the mapping, and the MMU enforces the translation/protection rules with the applicable address-space context. A TLB caches translations, not data; a miss can be resolved without a fault and a hit does not bypass permission. Preserve the offset, check the mapping and permissions, and only report a PA for a permitted resident access. Real page sizes, table formats, translation mechanisms and latencies differ from the simplified model.

Advance only after the Lesson 03 gate is independently passed. The next lesson is [04-page-faults-demand-paging-and-memory-mapping.md](04-page-faults-demand-paging-and-memory-mapping.md), which explains how an OS may resolve legal nonresident accesses, distinguishes different mapping types and connects residency to demand paging. Do not begin kernel implementation or real memory inspection in order to prepare for it.
