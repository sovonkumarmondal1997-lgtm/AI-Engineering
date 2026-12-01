# 01 — Physical versus Virtual Addresses

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `01-physical-versus-virtual-addresses.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Next lesson](02-process-address-spaces-and-isolation.md)

## 1. Introduction: a location is not its contents

Imagine a collection of numbered lockers. Locker 42 contains a notebook. The number 42 identifies the locker; it does not describe the notebook inside it. In a computer, a **memory address** is a numerical label used to identify an addressable location. The data at that location is a different thing.

A running application needs to read instructions and data and write results. On a modern general-purpose computer using virtual memory, ordinary application memory accesses use addresses in a **virtual address space**. The processor and operating system cooperate to translate permitted accesses into addresses in the physical address space. This lets the application work with a useful, consistent view of memory without knowing the placement of its data in RAM (Random Access Memory).

This lesson is about the distinction between those two kinds of addresses, how many locations an address representation can describe, and why the amount of installed RAM is a different quantity. It is not about the electrical construction of RAM, programming pointers, or configuring the kernel.

### 1.1 Why learn this?

If you build a backend service, a data-processing pipeline or an AI model-serving system, a memory-related failure may involve an address-space limit, a resource limit, or insufficient backing memory. These are different problems. Understanding addresses is the first step toward distinguishing them. Increasing installed RAM will not necessarily fix a shortage of suitable virtual addresses.

### 1.2 Required knowledge and scope

Before beginning, satisfy the module entry diagnostic in [README.md](README.md). Recall the following concepts from earlier modules; the exercise below checks recall rather than replacing their mastery assessments.

| Prerequisite | What to recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Binary and hexadecimal place value, powers of two, unsigned ranges, bytes and binary memory units |
| Module 04 — CPU Organization and Instruction Execution | CPU load/store instructions, registers, address operands |
| Module 05 — Memory Architecture and Hierarchy | Addressability, RAM, CPU data cache and storage |
| Module 08 — Operating Systems and Process Management | Process identity, process versus executable, user and kernel privilege |

**Quick recall (closed notes):** What is `2^8`? Convert `0x2A` to decimal. Convert 4 KiB to bytes. Explain what a load instruction does and how a process differs from a file containing a program. Check: 256; 42; 4096 B; a load reads from a memory location into processor state under the instruction's semantics; a process is a running program instance with execution state and resources. If uncertain, revisit the corresponding prerequisite before continuing.

| Depth | Required coverage |
|---|---|
| M — independently master | Addresses versus data; physical versus virtual address spaces; addressable units; theoretical address counts, ranges and capacities; distinction between implemented and usable widths; installed RAM versus address capacity |
| A — awareness | Sparse ranges, canonical address rules, ASLR, MMIO, virtualized translation |
| D — defer | Architecture-specific address-space layouts, translation-register programming, kernel implementation and detailed translation mechanisms |

### 1.3 Learning objectives

By the end, independently distinguish a location label from the value stored there; explain why an application uses virtual rather than fixed RAM locations; calculate address count, maximum label and theoretical coverage with explicit assumptions; distinguish pointer width, implemented virtual and physical widths, and usable process range; draw a permitted access from a process to physical backing; and identify gaps, reserved ranges and noncontiguous backing without inspecting real addresses.

## 2. From bits to address labels

### 2.1 Address and value

A bit is a binary digit (0 or 1). A byte is eight bits in the model and platforms discussed here. A memory system can use numbers to label its addressable units. Consider this invented byte-addressed memory fragment:

| Address (hexadecimal) | Address (decimal) | Stored byte (hexadecimal) | Stored byte (decimal) |
|---|---:|---|---:|
| `0x29` | 41 | `0x10` | 16 |
| `0x2A` | 42 | `0xFF` | 255 |
| `0x2B` | 43 | `0x00` | 0 |

**MODEL:** this is a paper example, not a snapshot from any device. If an instruction reads address `0x2A`, the illustrated stored byte is `0xFF`. Changing the byte to `0x07` changes the value to 7; the location label remains 42. A zero byte is data, not proof that the address is unmapped or free. A numerical value can itself be used to represent an address, but its role depends on context.

### 2.2 Binary and hexadecimal

The prefix `0x` denotes hexadecimal (base 16). Hexadecimal digits A through F represent 10 through 15. Each hex digit represents four bits, so hexadecimal is a convenient way to write addresses without long binary strings.

```text
Hexadecimal:      0x2A
Binary:          0010 1010
Decimal:         (2 × 16^1) + (10 × 16^0)
                 = 32 + 10 = 42
```

The `0x` prefix is notation, not part of the stored bits. Leading zeroes can make the chosen representation width visible: `0x002A` and `0x2A` denote the same number. A 16-bit number can be written using four hexadecimal digits; when showing a 15-bit address with four digits, the leading digit cannot exceed 7.

### 2.3 Addressability

**Addressability** specifies the unit identified by one address. In a byte-addressed model, consecutive addresses label consecutive bytes. Reading a multi-byte value may involve several byte locations, but the label still identifies a starting byte location. Do not confuse the number of bytes an instruction transfers with the addressable unit.

```text
MODEL: byte-addressed locations
Address     0       1       2       3
           [1 B]   [1 B]   [1 B]   [1 B]

MODEL: hypothetical 4-byte-unit-addressed locations
Address     0                       1
           [  4 bytes             ][  4 bytes             ]
```

In the second model, the label increases by one when moving to the next four-byte unit. This is an illustrative contrast, not a claim that the systems used later in this module are word-addressed. A CPU's word size does not automatically determine its addressable unit.

## 3. What is an address space?

An **address space** is a domain of address labels with defined interpretation. It can be described by its possible labels, their permitted ranges and the rules that determine what they refer to. An address need not correspond to existing or accessible memory merely because it can be represented by a number.

Think of a map whose coordinates can identify land, a lake or a region outside a property. Having a coordinate system does not mean every coordinate corresponds to usable land. Likewise, a representable memory address need not be backed by RAM or accessible to a particular process.

### 3.1 Physical addresses (PA)

A physical address identifies a location in the processor/system physical address space, after applicable CPU address translation. For ordinary RAM accesses, this is the address used by the memory subsystem to locate the relevant data. It is not necessarily a direct description of a DRAM chip, row or column. The system's memory controllers and interconnect handle those lower-level details.

The physical address space is not simply a list of all installed RAM bytes. Parts of it can be assigned to device registers, reserved for firmware or platform purposes, or left unimplemented. RAM may occupy several separated ranges. A system can implement physical address bits that allow more address labels than it has RAM installed.

```text
MODEL: illustrative physical address map (not model E)
Inclusive address range    Interpretation
0x0000–0x1FFF              RAM: 8 KiB
0x2000–0x2FFF              Reserved region: 4 KiB
0x3000–0x3FFF              Device address region: 4 KiB
0x4000–0x7FFF              RAM: 16 KiB
```

All ranges above are hypothetical and disjoint. The 15-bit physical label range describes 32 KiB of possible byte addresses. Only 24 KiB of this illustrative map is marked RAM (8 + 16 KiB). This is a separate example from E, which explicitly assumes 32 KiB of modeled RAM. Reserved and device addresses are not general-purpose RAM. The example also does not model firmware-reserved RAM within a region marked RAM.

### 3.2 Virtual addresses (VA)

A virtual address identifies a location in a virtual address space. Ordinary application instructions in the systems considered here generate virtual addresses when reading, writing or fetching instructions from memory. The operating system defines mappings and protections; processor translation hardware uses those mappings to resolve accesses and enforce permissions.

The **Memory Management Unit (MMU)** is processor hardware involved in address translation and access checks. It cooperates with operating-system-managed mapping structures. It does not independently decide which application should own memory. The detailed organization of the mapping structures (page tables) and the translation cache is reserved for Lesson 03.

Different processes normally have distinct private user address spaces, so the same virtual address number may refer to different physical locations in different processes. Intentional shared mappings are also possible. The exact user/kernel layout and isolation mechanisms vary by architecture and operating system. Lesson 02 explains the protection and sharing rules in detail.

### 3.3 Why not let every application use physical addresses directly?

Consider a system running an editor and a data-processing program. If both programs relied on fixed physical addresses, placement would be difficult and an unrestricted write could interfere with the other's memory. Virtual addressing lets the OS choose physical backing independently of the application's virtual labels, leave unused virtual ranges without RAM backing, and share selected backing safely under defined access rules. Hardware-assisted permissions reduce unintended cross-process access. The abstraction is not by itself a guarantee against every vulnerability.

Virtual memory includes the address-space abstraction, translation, protection, sharing and residency management. Storage-backed paging is one possible part of managing residency, not the definition of virtual memory. An OS can use virtual memory without configured swap.

### 3.4 Comparison

| Property | Virtual address | Physical address |
|---|---|---|
| Meaning | Location label in a virtual address space | Location label in the system physical address space |
| Ordinary application load/store | The address used by the program | The resulting system address after permitted translation |
| Interpretation | Depends on mapping context | Depends on system physical address map |
| Backing | May be resident, nonresident, or not mapped at all | May identify RAM, a device region, a reserved area or an unimplemented range |
| Capacity | Depends on representation, implemented rules and process restrictions | Depends on implemented physical address rules, not simply installed RAM |

## 4. How a memory access works at conceptual depth

Assume a general-purpose CPU with virtual address translation enabled. An instruction reads one byte from a fictional virtual address. A *mapping* is a relationship that associates part of the virtual address space with backing memory or another supported target. A **page** is a fixed-size virtual unit in a paging model; a **frame** is its physical counterpart of the same size. A mapping may describe a legal location even if its backing is not currently resident in RAM.

The following original schematic is deliberately conceptual. It does not imply a serial hardware timing model or a kernel call for each load.

```text
Program instruction: load from V=0x1234 (virtual)
       ↓ CPU + translation/protection (process context)
       ↓ physical address PA (if permitted)
       → cache/memory subsystem → stored byte value (not the address)
```

1. An executing instruction produces an address under the current address-space context. It may use an address already in a register or compute an address according to the instruction.
2. The CPU's translation and protection mechanisms resolve the virtual address using the active mappings. The kernel established those mappings and their permitted access types.
3. If the access has a valid resident mapping and the required permission, the processor can complete the access using the translated address. If the mapping or permission cannot satisfy the access, the processor signals an exception; the OS may resolve a legitimate access or report failure. A legal nonresident mapping may become resident and the access may be retried.
4. For an ordinary RAM-backed load, the cache/memory subsystem supplies the requested data. It may already be in a CPU cache. This does not mean every load requires a DRAM access or a storage read.
5. The CPU receives the data under the instruction's semantics. The virtual address, physical address and data value are distinct.

Read (R), write (W) and execute (X, instruction fetch) are conceptual access permissions. Permission combinations and exception details depend on the platform. For now, remember that having an address number is not permission to use it. The upcoming lessons explain process isolation, page tables and faults separately.

## 5. Mathematics of address widths and capacity

### 5.1 Counting binary combinations

An address width of `n` independent bits gives two possible values for each bit. If all combinations are allowed, the number of distinct labels is the product of `n` factors of 2.

```text
Number of address labels = 2^n
```

For three independent bits, list the possibilities:

```text
Binary     Decimal
000        0
001        1
010        2
011        3
100        4
101        5
110        6
111        7
```

There are eight labels, not seven. The maximum label is seven because counting starts at zero. A full unsigned range is therefore `0` through `2^n − 1`, inclusive. If only some bit combinations are valid, this simple range formula describes the unconstrained theoretical model, not necessarily the platform's actual valid addresses.

### 5.2 General formula

Let:

- `n` = number of independent address bits, a positive integer;
- `u` = bytes per addressable unit, a positive integer;
- `N` = number of labels;
- `C` = theoretical coverage, in bytes;
- `Amax` = largest label in the full unsigned, zero-based model.

```text
N = 2^n
Amax = N − 1 = 2^n − 1
C = N × u = 2^n × u bytes
```

For byte addressing, `u = 1`, so `C = 2^n B`. For the hypothetical four-byte-unit model, `u = 4`, so `C = 2^n × 4 B`. The maximum label is unchanged by `u`; it is a label in the chosen address domain, not a byte offset unless the system is byte-addressed. If you introduce a separate zero-based byte-offset representation for the entire coverage, its last byte offset would be `C − 1`; this is not the maximum unit address.

For an inclusive range from `a` through `b`, with all consecutive labels valid and `b ≥ a`, the number of labels is `b − a + 1`. In the half-open notation `[a, b)`, the endpoint `b` is excluded, and there are `b − a` labels. Multiply by `u` to obtain coverage. This avoids off-by-one errors.

### 5.3 Memory units

| Unit | Bytes |
|---|---:|
| B (byte) | 1 |
| KiB (kibibyte) | 2^10 = 1,024 |
| MiB (mebibyte) | 2^20 = 1,048,576 |
| GiB (gibibyte) | 2^30 = 1,073,741,824 |
| TiB (tebibyte) | 2^40 = 1,099,511,627,776 |
| PiB (pebibyte) | 2^50 |
| EiB (exbibyte) | 2^60 |

Decimal kB, MB and GB use powers of 1000. For example, 1 GB = 1,000,000,000 B, while 1 GiB = 1,073,741,824 B. Preserve the original units of a tool or hardware specification. In these calculations we deliberately use binary units.

To convert `2^n` bytes to a binary unit of `2^k` bytes, divide:

```text
2^n B / (2^k B per unit) = 2^(n−k) units
```

This works because dividing powers of the same base subtracts their exponents. The result can be fractional if `n < k`.

## 6. Common educational paging model E

The rest of Module 09 uses E unless an exercise explicitly states another model. E is a deliberately small paper model, not an actual x86, Arm or RISC-V configuration.

| Parameter | Model E |
|---|---|
| Addressable unit | 1 B |
| Virtual address width/range | 16 bits; `0x0000–0xFFFF` |
| Physical address width/range | 15 bits; `0x0000–0x7FFF` |
| Theoretical virtual capacity | 64 KiB |
| Modeled RAM | 32 KiB, occupying the full modeled physical range |
| Virtual page and physical frame size | 256 B = 2^8 B |
| Virtual pages / physical frames | 256 / 128; numbered 0–255 / 0–127 |
| Accesses | User-mode, one byte unless otherwise specified |
| Mapping rules | Single-level abstract table; unspecified pages unmapped; resident accesses must be permitted |

E excludes huge pages, ASLR, within-process aliases, kernel mappings, and accessed/dirty-bit accounting unless explicitly stated. It abstracts the OS bookkeeping needed for nonresident mappings. Only a legal, resident and permitted mapping gives a usable physical address at that step. Page-table arithmetic and TLB (Translation Lookaside Buffer) behavior are taught systematically in Lesson 03. In this lesson, mapping arrows and given offsets are sufficient.

### 6.1 Worked example A — virtual address capacity of E

**MODEL/CALC:** all sixteen independent bits are possible labels, byte-addressed.

```text
n = 16, u = 1 B
N = 2^16 = 65,536 labels
Amax = 65,536 − 1 = 65,535 = 0xFFFF
C = 65,536 × 1 B = 65,536 B
C = 65,536 / 1,024 KiB = 64 KiB
```

Independent check: four hexadecimal digits yield `16^4 = 65,536` combinations; `0xFFFF = 15×4096 + 15×256 + 15×16 + 15 = 65,535`. The range `0x0000–0xFFFF` therefore has 65,536 labels including zero.

### 6.2 Worked example B — physical address capacity of E

**MODEL/CALC:** fifteen independent bits, byte-addressed.

```text
n = 15, u = 1 B
N = 2^15 = 32,768 labels
Amax = 32,768 − 1 = 32,767 = 0x7FFF
C = 32,768 B / 1,024 B per KiB = 32 KiB
```

Check: `0x7FFF = 7×4096 + 15×256 + 15×16 + 15 = 32,767`. E deliberately assumes its whole physical address range is RAM. On a real platform this equality cannot be inferred from the physical address width alone.

E has a theoretical 64 KiB virtual range per address-space context, and only 32 KiB of modeled RAM. It does not follow that 64 KiB can always be mapped, committed or accessed by every process, or that the system must allocate 32 KiB of swap. Many virtual labels can be unmapped. The virtual range is not an inventory of occupied storage or RAM.

### 6.3 Worked example C — a 32-bit byte-addressed teaching model

This is a separate model from E. Suppose all 32 address bits are independent, all labels are representable, and each label addresses one byte.

```text
N = 2^32 = 4,294,967,296 labels
Amax = 4,294,967,295 = 0xFFFFFFFF
C = 2^32 B / (2^30 B per GiB)
  = 2^2 GiB = 4 GiB
```

Eight hexadecimal digits provide `16^8 = 2^32` combinations. A real 32-bit process can have a substantially smaller user-accessible range because the architecture, OS configuration and reserved mappings impose constraints. The calculation neither proves that 4 GiB of RAM is installed nor guarantees that a 4 GiB allocation succeeds.

### 6.4 Worked example D — change the addressable unit

**MODEL/CALC:** hypothetical 16-bit unit-addressed model, `u = 4 B` per label.

```text
N = 2^16 = 65,536 labels
Amax = 65,535 = 0xFFFF (unit address)
C = 65,536 × 4 B = 262,144 B
  = 2^18 B = 256 KiB
```

The label count matches E's virtual label count, but coverage is four times larger. Cross-check: a 64 KiB byte-addressed range multiplied by four equals 256 KiB. If a separate byte-offset domain were used to describe the coverage, its last offset would be 262,143 (`0x3FFFF`). That is not a valid unit label in the 16-bit example.

## 7. Virtual labels can map to scattered physical locations

### 7.1 Worked mapping example

Return to E. In this independent fictional scenario, two adjacent virtual pages in process A are mapped to separated physical frames. Both are resident and permit reads and writes. All other virtual pages are unspecified and therefore unmapped in this example. The page size is 256 B.

```text
Process A: virtual byte range       Physical byte range (E)
0x1200–0x12FF  [virtual page 0x12] ──→ 0x0500–0x05FF [frame 0x05]
0x1300–0x13FF  [virtual page 0x13] ──→ 0x0900–0x09FF [frame 0x09]

Virtual adjacency:  ... 0x12FF, 0x1300 ...
Physical mapping:   ... 0x05FF, 0x0900 ...   (not adjacent)
```

For the read at `0x1234`, the virtual location is 0x34 bytes after the start of its virtual page. The mapped physical frame starts at `0x0500`. The corresponding physical location has the same offset within that frame:

```text
Offset = 0x1234 − 0x1200 = 0x34 = 52 B
PA = 0x0500 + 0x34 = 0x0534
Decimal check: 1280 + 52 = 1332
Range check: 0x0500 ≤ 0x0534 ≤ 0x05FF ≤ 0x7FFF
```

If the byte at physical `0x0534` in this invented case contains `0xA7`, the load retrieves that byte (167 decimal), not `0x0534` or `0x1234`. Reading the next virtual page's first byte `0x1300` refers to `0x0900`. This is a simple mapping demonstration, not a prediction of the actual address of any program or a full page-table simulation.

This illustrates why a virtual region can appear contiguous even when its physical backing is scattered. The mapping structures, not the order of virtual labels, determine physical placement. For an access to `0x1400`, the example has no mapping, so no usable physical address is produced; do not assume a numerical continuation. An access prohibited by permissions is also not a successful memory access.

### 7.2 Same virtual address, different process context

A second fictional scenario, consistent with the next lesson's E example:

```text
Process A: V=0x1234 ──→ frame 0x05, offset 0x34 ──→ PA=0x0534
Process B: V=0x1234 ──→ frame 0x09, offset 0x34 ──→ PA=0x0934
```

Treat this as a separate fixture, not an addition to the previous diagram. The context matters. In this scenario A and B have distinct private backing. Conversely, authorized mappings can refer to the same frame in different processes, with appropriate access rules. You will study that mechanism next. Do not collect real virtual or physical addresses to demonstrate it.

## 8. Theoretical width, implemented width and usable space

### 8.1 Separate the quantities

| Quantity | Question answered |
|---|---|
| CPU word size | What natural data or register width is relevant to the architecture? (Exact meaning depends on context.) |
| Pointer width | How many bits represent a pointer in the relevant ABI or runtime? |
| Implemented virtual address width/rules | Which virtual address patterns does the configured architecture support? |
| Implemented physical address width/rules | Which physical address patterns can the system represent or use under hardware rules? |
| Usable process virtual range | What subset may this process use under the OS and configuration? |
| Installed RAM | How much physical RAM hardware is installed? |
| Currently resident memory | Which relevant mapped pages are currently in RAM under a specified accounting definition? |

ABI means Application Binary Interface, the platform conventions used by compiled software. A pointer is a value used by a programming environment to refer to a location; its detailed representation is deferred to later modules. A 64-bit CPU designation does not establish that its pointer representation, virtual address space, physical address width and installed RAM all have identical capacities.

### 8.2 A full 64-bit theoretical model

**MODEL/CALC:** assume 64 independent address bits and byte addressability, with every combination allowed. Then:

```text
N = 2^64 = 18,446,744,073,709,551,616 labels
Amax = 2^64 − 1 = 18,446,744,073,709,551,615
     = 0xFFFFFFFFFFFFFFFF
C = 2^64 B / (2^60 B per EiB) = 16 EiB
```

This is a theoretical count, not a guarantee about a modern CPU, a process or a RAM installation. In particular, some architectures require high bits of virtual addresses to follow a canonical pattern rather than vary independently. A supported pattern is still not proof of an accessible mapping.

### 8.3 Awareness example — RISC-V Sv39

RISC-V is an instruction set architecture (ISA). In its Sv39 virtual-memory translation mode on RV64, virtual instruction-fetch and data-access addresses are represented with 64 bits, but bits 63 through 39 must all equal bit 38. A pattern that violates that rule causes a page-fault exception in Sv39. This is a form of sign extension, where copies of one high bit fill the remaining high positions.

```text
64-bit representation (Sv39 conceptual view)
[ bits 63..39: copies of bit 38 ][ bits 38..0: 39 variable bits ]
              25 bits                       39 bits
```

The possible canonical patterns number `2^39`; in a byte-addressed model this corresponds to 512 GiB of total theoretical address coverage across the canonical regions. These regions need not be numerically contiguous as unsigned 64-bit addresses. This is not 512 GiB of usable user memory, installed RAM, or committed memory. A particular OS may restrict which addresses are available to an application; other architecture modes may use different rules. Detailed translation formats and registers remain outside this lesson.

### 8.4 Awareness concepts and boundaries

| Concept | Introductory meaning |
|---|---|
| Sparse address space | Large unused gaps can exist between mapped regions. Numerical extent is not the sum of resident bytes. |
| ASLR (Address Space Layout Randomization) | An OS security technique that varies placement of certain virtual regions to make addresses less predictable. It does not change the fundamental distinction between VA and PA or eliminate all attacks. |
| MMIO (Memory-Mapped Input/Output) | Selected addresses refer to device interfaces rather than ordinary RAM. Recall Module 07; do not access device addresses. |
| Virtualized translation | A virtual machine may have an additional translation layer between guest-physical and host/system-physical addresses. The meaning of physical depends on context. Detailed virtualization is deferred to Module 15. |

## 9. Engineering relevance and trade-offs

| Engineering setting | Why address-space reasoning matters |
|---|---|
| Software and backend engineering | Understand why a process can have a large virtual extent yet a smaller resident footprint, and why allocation failures need investigation rather than automatic RAM upgrades. |
| Data engineering | Understand that a large mapped dataset need not occupy all its bytes in RAM simultaneously; file mapping and residency are developed in Lesson 04. |
| Distributed systems, DevOps, SRE and platform engineering | Distinguish host capacity, process addressability and resource limits when designing workloads and investigating failures. SRE means Site Reliability Engineering. |
| ML, deep learning, MLOps and AI infrastructure | Distinguish the addressability of model-serving processes from the host RAM required to back active model data and buffers. Device memory is a separate concern; later Module 16 covers GPUs. |
| Generative AI and agentic systems | Reason about multiple worker processes and their memory requirements; avoid estimating physical RAM solely by adding virtual address-space sizes. Actual sharing and residency accounting are later lessons. |

The abstraction improves isolation, flexible placement and use of backing memory. It has costs: mapping metadata consumes resources, translation needs hardware and sometimes additional lookups, and faults can add delays. These costs vary by implementation and workload; this lesson makes no benchmark or latency claims. Flexibility is not unlimited capacity, and the existence of a virtual label alone establishes neither access permission nor physical backing.

## 10. Common mistakes and corrections

| Misconception | Correct reasoning |
|---|---|
| Address `0x2A` means the stored value is 42. | 42 is the label; the stored byte is independent. |
| An n-bit address has `2^n − 1` labels. | There are `2^n` labels in the full model; `2^n − 1` is the highest label. |
| A 32-bit CPU means exactly 4 GiB of installed RAM. | The 4 GiB result requires a full 32-bit byte-addressed range and does not determine installation. |
| A 64-bit pointer guarantees 16 EiB of usable space. | Hardware and OS restrictions can sharply reduce the usable range. |
| Consecutive virtual bytes on different pages must map to consecutive physical bytes. | Adjacent pages can map to nonadjacent frames. |
| Virtual memory is disk space added to RAM. | Virtual memory is an address and resource-management abstraction; storage backing is only one mechanism. |
| An address within the theoretical range must be valid and accessible. | It may be reserved, unmapped, nonresident or forbidden. |
| Identical virtual labels in two processes always identify identical data. | Mapping context matters; shared backing must be established intentionally. |
| GB and GiB are identical. | Decimal and binary units differ. |

## 11. Safe hands-on practice (paper only)

All examples in this lesson are MODEL or CALC, not LIVE evidence. Use a notebook or an ordinary calculator. No programming, installation, actual memory inspection, monitoring, elevated access, page-table reads, memory allocation experiment, system configuration change, or deliberate memory pressure is required. Never inspect another process's addresses or data, `/proc/pagemap`, device memory, or physical memory. Use only the supplied fictional labels. The practical workload requires no deliberate test payload allocation, swap activity, or test-file creation. Follow the module safety and privacy rules in README. Do not record actual addresses, identifiers, credentials or private data in your notes.

### 11.1 Exercises — solve before reading the key

| ID | Task |
|---|---|
| P01 | Convert `0x03FF` to decimal using hexadecimal place values. If it labels a location, does its value determine the byte stored there? |
| P02 | In a full 20-bit byte-addressed model, find the number of labels, maximum address in decimal and hex, and capacity in MiB. |
| P03 | In a full 48-bit byte-addressed model, calculate coverage in TiB and write the highest address in hex. |
| P04 | In a hypothetical 12-bit model addressing 4 B per unit, calculate the label count, maximum unit label and coverage in KiB. |
| P05 | Explain why a computer with 16 GiB of installed RAM does not necessarily give every process a 16 GiB virtual address space. Identify at least two separate constraints. |
| P06 | A CPU uses 64-bit address representations but a configured translation mode restricts valid address patterns. Why is `2^64 B` not a statement of its usable process space? |
| P07 | In E, given resident R/W mappings `0x20→0x31` and `0x21→0x02` (virtual page to frame), draw their full inclusive ranges and find the physical address for each of the virtual reads `0x20FF`, `0x2100`. All other pages are unspecified. |
| P08 | In P07, explain whether the two virtual bytes are adjacent and whether the physical bytes are adjacent. What can be concluded for a read at `0x2200`? |
| P09 | Use the physical address map in §3.1 to calculate total RAM, total physical label coverage and non-RAM coverage. Why do they differ? |
| P10 | Redraw the workflow from an executing load through translation/protection and the cache/memory subsystem to the returned byte. Mark which address is virtual, which is physical and where an unsuccessful access can stop. |

### 11.2 Worked answer key

Open only after completing your own attempts. These are expected results under the given assumptions, not claims of execution on a real system.

**P01:** `0x03FF = 0×4096 + 3×256 + 15×16 + 15 = 768 + 240 + 15 = 1023`. The label does not specify the stored byte. As a binary check, ten low bits are 1, so the value is `2^10 − 1`.

**P02:** `2^20 = 1,048,576` labels; maximum `1,048,575 = 0xFFFFF`; coverage `2^20 B = 1 MiB`. Check five hex digits: `16^5 = 2^20`.

**P03:** `2^48 B / (2^40 B per TiB) = 2^8 TiB = 256 TiB`; maximum `0xFFFFFFFFFFFF` (twelve F digits). Check `12×4 = 48` bits.

**P04:** `2^12 = 4096` labels; highest label `4095 = 0xFFF`; coverage `4096 × 4 B = 16,384 B = 16 KiB`. The highest unit label is not the last byte offset of the total coverage.

**P05:** Installed RAM measures physical hardware. Virtual range is determined by the architecture's address rules and the OS's process-space layout and restrictions. Mapped and resident subsets may be smaller. It may be possible to address more virtual space than installed RAM or less, depending on those constraints. No exact process limit can be inferred from 16 GiB alone.

**P06:** The 64-bit representation does not imply 64 independent usable address bits. Implemented rules may restrict valid patterns; the OS may further restrict user-accessible ranges and mappings. The 16 EiB number describes the unconstrained byte-addressed hypothetical model only.

**P07:** Page/frame size 256 B. Virtual `0x2000–0x20FF` maps to physical `0x3100–0x31FF`; virtual `0x2100–0x21FF` maps to physical `0x0200–0x02FF`. First read: `0x3100 + 0xFF = 0x31FF`. Second: `0x0200 + 0 = 0x0200`. Both are in the allowed modeled physical range. In each case the low-byte offset remains unchanged.

**P08:** `0x20FF + 1 = 0x2100`, so the virtual addresses are adjacent. `0x31FF + 1 = 0x3200`, not `0x0200`, so the physical byte addresses are not adjacent. `0x2200` lies in an unspecified page; it is unmapped in this fixture and produces no usable PA at that step.

**P09:** RAM ranges have sizes `0x2000 = 8192 B` and `0x4000 = 16384 B`, totaling `24576 B = 24 KiB`. The whole range contains `0x8000 = 32768 B = 32 KiB` possible byte labels. Non-RAM coverage is `8192 B = 8 KiB`, comprising reserved and device regions in the stated model. The classification is a model assumption.

**P10:** Your diagram must show a load with a virtual address in the process context, translation and permission enforcement, a resulting physical address only for a successful resident permitted access, and a cache/memory path returning the data. Show an unsuccessful access taking an exception path rather than continuing unconditionally to memory. No storage read is inherently required by every translation.

## 12. Independent mastery gate

Complete the four calculations P01–P04 and two explanations P05–P06 independently without hints, then draw P07's mappings and redraw P10's workflow from memory. Check P08–P09 as supporting boundary tests. Use a calculator if needed, but write the assumptions and intermediate steps. A final number alone is insufficient. Correct all required distinctions and calculations before advancing. If you have already seen the key, use the fresh retest below instead of treating recall of answers as mastery.

| Score | Evidence |
|---|---|
| 0 | Cannot demonstrate the skill, or fundamental reasoning is incorrect. |
| 1 | Partial reasoning, missing steps or assumptions, or required hints. |
| 2 | Independently correct, reproducible calculations and explanations; diagram and boundary conditions correct. |

All core tasks must reach level 2; an average cannot compensate for a core misconception. Observe the module's safety and evidence vetoes. If a learner needs remediation, revisit the corresponding section, write the mistake and correction in `learning-notes.md`, then try fresh inputs without copying the answer.

### 12.1 Fresh retest variant (close notes first)

Calculate (a) `0x07FF` in decimal; (b) a full 18-bit byte-addressed range and maximum label; (c) a full 40-bit byte-addressed capacity in TiB; (d) a full 10-bit model with 2 B per unit, including highest unit label. Then explain why 8 GiB installed RAM cannot establish usable VA capacity and why a 64-bit address representation cannot establish its implemented width. In E draw resident R/W mappings `0x30→0x06` and `0x31→0x0A` as inclusive ranges; trace reads at `0x30FF` and `0x3100`, and redraw the permitted-access workflow. All other pages unspecified.

**Retest key:** (a) `7×256+15×16+15 = 2047`; (b) `2^18 = 262144 B = 256 KiB`, 262144 labels, max `262143 = 0x3FFFF`; (c) `2^40 B = 1 TiB`; (d) `2^10 = 1024` labels, max `1023 = 0x3FF`, `2048 B = 2 KiB`. Explanations must identify separate architecture/OS constraints and installed physical hardware versus address labels. Mappings: `0x3000–0x30FF → 0x0600–0x06FF`; `0x3100–0x31FF → 0x0A00–0x0AFF`. PAs `0x06FF` and `0x0A00` preserve offsets 255 and 0; both fit E's physical range. Workflow rubric matches P10. If this key has also been read, choose new bit widths and distinct frame numbers within E, set permissions and independently check the resulting arithmetic before scoring.

### 12.2 Learning-notes entry and handoff

Record your own short explanation (not copied from this lesson), annotated diagram or formula, one hand-worked example with assumptions, units and an independent arithmetic check, a boundary or error case, a downstream engineering use, and a question to resolve. Include the date, study time, actual independent result, score, mistake/correction and retest evidence using the dedicated Lesson 01 section of [learning-notes.md](learning-notes.md). Record source information in the learning-notes register as required there, not as invented verification. Label fictional fixtures MODEL or SAMPLE, arithmetic CALC, mechanism THEORY and unavailable evidence UNKNOWN. Nothing in this lesson requires LIVE observations. Revisit after one day and one week using closed-notes recall.

### 12.3 Completion checklist

- [ ] Entry prerequisites satisfied.
- [ ] Can distinguish address from stored value, virtual address from physical address, and virtual address-space capacity from installed RAM.
- [ ] Four required calculations and two explanations independently correct with intermediate steps.
- [ ] Can explain a non-byte-addressed example and representation versus implemented width.
- [ ] Can draw the two noncontiguous mappings and the permitted-access workflow accurately.
- [ ] Can identify unsupported access and avoid inferring physical backing from address labels.
- [ ] Notes, evidence labels, safety and remediation complete; core mastery score 2.

**Next lesson:** [02-process-address-spaces-and-isolation.md](02-process-address-spaces-and-isolation.md). Proceed only after demonstrating this lesson's core mastery. Lesson 02 develops process-specific mapping contexts, memory isolation, permissions and intentional sharing; Lesson 03 then formalizes page-number and offset translation.
