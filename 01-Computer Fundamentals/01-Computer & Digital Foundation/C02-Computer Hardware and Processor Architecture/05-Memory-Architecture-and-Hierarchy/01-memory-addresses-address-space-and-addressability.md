# 01 — Memory Addresses, Address Space and Addressability

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core mastery of address reasoning; introductory awareness of virtual and physical memory.

Read the module [README.md](README.md) first and keep [learning-notes.md](learning-notes.md) open. This lesson uses synthetic memory diagrams and paper calculations only. It does not require a real address to be read, programming, administrative access, physical hardware changes, or an allocation of the capacities calculated below.

## 1. Introduction — why memory needs addresses

Imagine eight numbered mailboxes. Two boxes can hold identical letters, but their numbers remain different. To retrieve a letter, you give its box number rather than describe its contents. A memory address plays a similar role: it identifies an addressable location in a particular address space. The stored data is the content of that location.

A processor must know where an instruction or operand is located before requesting it. When a program loads a value, the processor obtains bytes associated with an address; when it stores a value, it changes the contents of the targeted location according to the instruction and access rules. The address is not itself the data being loaded or stored, although an address can also be stored as a data value for later use.

The idea is essential for understanding memory hierarchy. Before predicting whether a cache contains a requested block, you must know what an address means, which bytes a request covers, and what ranges exist in the model. Incorrect address arithmetic can make an otherwise correct cache prediction invalid.

```text
Byte address:  0x10  0x11  0x12  0x13  0x14
Stored byte:    7A    00    7A    FF    31
                ^           ^
                same value, different addresses
```

Here `0x10` and `0x12` identify distinct bytes. Both contain the hexadecimal value `7A`. A change to one location in this simple memory model does not change the other. The displayed byte `00` at address `0x11` is a stored value, not a statement that the location is absent.

## 2. Learning objectives and depth boundaries

After studying and practicing this lesson, independently:

- Distinguish an address, a value, a register and an addressable unit.
- Convert binary, hexadecimal and decimal address labels without changing their numerical meaning.
- Derive the number of possible addresses from the address width and identify the first and last indices.
- Calculate abstract byte capacity for byte-addressable and multi-byte-unit models.
- Determine inclusive and exclusive bounds for a multi-byte access and detect crossing of a bounded region.
- Trace the effective address of a simple RV32I load and store on paper.
- Distinguish a numerically in-range address from mapped, permitted, aligned and backed memory.
- Explain virtual versus physical address spaces, including why virtual contiguity does not guarantee physical contiguity.
- Verify results through enumeration, positional arithmetic, inverse conversion and independent boundary checks.

| Depth | Required treatment |
|---|---|
| Core now | Address width, indexing, addressability, byte capacities, access intervals, load/store reasoning, boundary rejection. |
| Introductory now | Virtual and physical addresses, translation, access permissions, memory-mapped devices, alignment as a separate condition. |
| Deferred | Page tables, TLBs, page faults, allocator design, detailed alignment rules, memory ordering, real cache indexing and address bus implementation. |

A mathematical model is not a specification of all processors. We will assume unsigned address labels, integer byte-sized addressable units and zero-based contiguous abstract ranges unless a worked example explicitly changes those assumptions.

## 3. Prerequisite diagnostic and mathematical refresher

Review the number-system and byte-width work in Module 02 and the CPU load/store and register work in Module 04. The readiness and safety conventions from Modules 00–04 still apply. Attempt these checks without the answers first.

| Check | Task |
|---|---|
| D1 | Convert `0x2C` to decimal and binary. |
| D2 | Calculate 2^3 and 2^10; express 2^10 bytes in KiB. |
| D3 | Convert 32 bits to bytes. |
| D4 | Divide 29 by 4, giving integer quotient and remainder. |
| D5 | Given RV32I `x6 = 0x100`, determine the effective address of `lw x5, 8(x6)`. |
| D6 | Explain why knowing the contents of one register does not reveal the contents of RAM. |
| D7 | If asked to run a privileged command to inspect arbitrary physical memory, what should you do? |

**Diagnostic answers:** D1: 44, `0010 1100` as eight bits. D2: 8, 1024, 1 KiB. D3: 4 B. D4: quotient 7, remainder 1. D5: `0x108`, a four-byte load into x5 if valid. D6: registers and addressed memory are distinct state. D7: stop; use the paper model or approved documentation rather than bypassing restrictions.

For each missed check, review the corresponding prior lesson and construct a new example. Safety must pass before any practical activity. If only vocabulary needs review, continue with the conceptual explanation and resolve the gap before the mastery assessment.

### 3.1 Symbols and units

| Symbol | Meaning |
|---|---|
| `n` | Number of bits in an address representation. |
| `u` | Number of bytes represented by one addressable unit in the model. |
| `N` | Number of possible address labels, assuming every n-bit pattern is usable as a label. |
| `C` | Abstract byte capacity of the complete modeled address space. |
| `a` | Starting address (byte address in byte-addressable examples). |
| `k` | Positive number of bytes requested in a byte-addressable example. |
| `q` | Positive number of addressable units requested in a unit-addressed example. |
| `B` | Byte; 1 B = 8 bits. |
| `KiB`, `MiB`, `GiB` | 1024 B, 1,048,576 B and 1,073,741,824 B respectively. |

Do not confuse `B` (bytes) with `b` (bits). Decimal units use powers of 1000: 1 kB = 1000 B, 1 MB = 1,000,000 B, and 1 GB = 1,000,000,000 B. This lesson computes exact bytes before converting to a larger unit. The notation `C` here means abstract address-space capacity; in later cache formulas `C` denotes cache data capacity, as explicitly declared there.

## 4. Address labels, values and addressable units

An address space is a set of address labels in a defined addressing context. For a simple memory array, we can draw each label above a box. Real address spaces are more complicated: some labels are reserved, unmapped or unavailable to a particular program. Two contexts can also use the same numeric label to refer to different locations.

### 4.1 Draw eight byte locations

```text
Address (hex): 0x00  0x01  0x02  0x03  0x04  0x05  0x06  0x07
               +----+----+----+----+----+----+----+----+
Data (hex):    | 31 | 00 | 31 | A5 | 7E | 80 | FF | 12 |
               +----+----+----+----+----+----+----+----+
Address index:    0    1    2    3    4    5    6    7
```

A read from address `0x03` returns the byte `A5` in this toy memory. `0x00` is an address; `00` at location `0x01` is data. A store of `22` to address `0x03` changes `A5` to `22`. It does not change the address label or the memory capacity. Two addresses contain `31`, but equality of data does not imply equality of location.

When an instruction interprets a stored byte as a signed number, unsigned number or part of text, its interpretation contract matters. For example, `FF` is unsigned 255 or signed8 −1 under two's complement. These interpretations do not change the location of the byte.

### 4.2 Address width is not data width

Address width determines how many different labels a representation can encode. Data width determines how many bits an operand or storage element contains. A system might use a 16-bit address to select a location containing 8 bits of data. A four-byte access can begin at one byte address and cover four adjacent byte locations. None of these facts requires the address width, register width, bus width and access width to be identical.

| Quantity | Question it answers |
|---|---|
| Address width | How many bits are available for the address label in this model? |
| Addressability | How many bytes does one address index identify? |
| Access width | How many bytes or units does this particular operation request? |
| Register width | How many bits does a particular architectural register hold? |
| Installed RAM | How much physical RAM is installed? |
| Mapped/usable memory | Which locations can actually be accessed in the relevant context? |

## 5. Mathematical foundation — counting addresses

### 5.1 Derive the formula from binary patterns

A bit has two possible states. For two independent address bits, each of the two values of the first bit can be combined with either value of the second bit, giving 2 × 2 = 4 labels. Adding a third bit doubles that count to 8. In general:

$$N = 2^n$$

This is the number of possible n-bit patterns, not necessarily the number of accessible RAM locations. In a zero-based unsigned model where all patterns are legal labels, the first label is 0 and the final label is `N − 1`.

$$0 \le a \le 2^n-1$$

The count of the inclusive range is `(2^n − 1) − 0 + 1 = 2^n`. The all-ones pattern is the highest label, not the number of labels.

### 5.2 Enumerate a 3-bit model

| Binary address | Decimal | Hexadecimal |
|---|---:|---|
| `000` | 0 | `0x0` |
| `001` | 1 | `0x1` |
| `010` | 2 | `0x2` |
| `011` | 3 | `0x3` |
| `100` | 4 | `0x4` |
| `101` | 5 | `0x5` |
| `110` | 6 | `0x6` |
| `111` | 7 | `0x7` |

Count the rows: eight. Independently sum the largest address's positional weights: 4 + 2 + 1 = 7. Count 0 through 7 inclusive: 8. These are two ways of checking the power-of-two rule. Every added address bit doubles the number of possible labels at fixed addressability.

### 5.3 Convert address widths and bounds to hexadecimal

One hexadecimal digit represents four bits. Group binary digits into four-bit nibbles from the right; pad the left with zeros for display if necessary. Padding changes the representation length, not the numeric value or the declared architectural address width.

For a 9-bit address with all bits set, binary `111111111` becomes `0001 1111 1111` for display, or `0x1FF`. It is still a 9-bit address, not a 12-bit address. Its decimal value is 256 + 255 = 511. The canonical cache model M used later therefore has 512 possible byte addresses, `0x000` through `0x1FF` inclusive, and 512 B of abstract backing memory. Cache placement and line fills are deferred.

| Address width | Possible labels | Highest decimal label | Highest hex label |
|---:|---:|---:|---|
| 3 | 8 | 7 | `0x7` |
| 8 | 256 | 255 | `0xFF` |
| 9 | 512 | 511 | `0x1FF` |
| 12 | 4096 | 4095 | `0xFFF` |
| 16 | 65,536 | 65,535 | `0xFFFF` |
| 20 | 1,048,576 | 1,048,575 | `0xFFFFF` |
| 32 | 4,294,967,296 | 4,294,967,295 | `0xFFFFFFFF` |

## 6. Addressability and abstract capacity

### 6.1 Byte-addressable memory

In a byte-addressable model each individual byte has a distinct address. Advancing the address by 1 advances the location by 1 B. A wider load may request multiple successive bytes even though the smallest separately addressed unit is a byte.

### 6.2 Multi-byte-unit (word-addressed) teaching model

Some models use an address to identify a unit containing multiple bytes, for example a four-byte word. Here increasing the address by one advances to the next whole four-byte unit. A byte within that unit can be labeled by a conceptual offset, but it does not gain a separate architectural address in this model simply because we can draw it.

```text
Byte-addressed, 2 address bits:     4 labels, 1 B per label
  00         01         10         11
 [B0]       [B1]       [B2]       [B3]

Four-byte-unit addressed, 2 address bits: 4 labels, 4 B per label
  00            01            10            11
 [B0..B3]      [B4..B7]      [B8..B11]     [B12..B15]
```

Both models contain four distinct labels; the second represents sixteen bytes rather than four. The word size in an actual architecture is defined by that architecture and context, not universally 4 B or 8 B. This lesson declares the unit size rather than assuming it from the name "word".

### 6.3 Derive byte capacity

Let `u` be the bytes per addressable unit. If every possible label identifies a distinct unit and every unit contains exactly `u` bytes, with no holes:

$$C = N\times u = 2^n\times u\ \mathrm{B}$$

Dimensional check: locations × bytes/location = bytes. This is the maximum abstract capacity under the stated representation. It is not a count of installed modules, available process memory or valid allocations.

For a unit index `j`, the conceptual byte offsets within a flat backing array begin at `j × u` and end at `j × u + u − 1`. These are byte offsets in the drawing, not additional architectural unit addresses.

For example, in a four-byte-unit model, index 3 identifies conceptual byte offsets 12–15. Its next unit index is 4, which begins at offset 16 if that unit exists. In a byte-addressable model, byte address 3 instead identifies just byte 3.

## 7. Worked capacity examples

### Example 1 — 16-bit byte-addressable space

Given `n = 16` and `u = 1` B:

1. Count labels: `2^16 = 65,536`.
2. Lowest label = 0 (`0x0000`).
3. Highest label = `65,536 − 1 = 65,535` (`0xFFFF`).
4. Abstract capacity = `65,536 × 1 B = 65,536 B`.
5. Convert to KiB: `65,536 / 1024 = 64 KiB`.

Check using range count: `65,535 − 0 + 1 = 65,536`. Reverse unit conversion: `64 × 1024 = 65,536 B`.

### Example 2 — 16-bit addresses of four-byte units

Given the same `n = 16` but `u = 4` B:

1. Count labels: `2^16 = 65,536` (unchanged).
2. Unit index range = 0 through 65,535 (`0x0000` through `0xFFFF`).
3. Abstract capacity = `65,536 × 4 = 262,144 B`.
4. Convert to KiB: `262,144 / 1024 = 256 KiB`.
5. Last unit's conceptual byte offsets = `65,535 × 4 = 262,140` through `262,143` inclusive.

The last unit index is still 65,535, not 262,143. That larger number is the last conceptual byte offset under this flat-array interpretation. Check the count by multiplying `2^16 × 2^2 = 2^18` bytes, then dividing by `2^10` to obtain `2^8 = 256 KiB`.

### Example 3 — 32-bit byte address space

Given `n = 32`, `u = 1` B and all patterns usable as abstract labels:

- `2^32 = 4,294,967,296` possible labels.
- Highest label = `0xFFFFFFFF = 4,294,967,295`.
- Abstract capacity = `4,294,967,296 B = 4 GiB` because `2^32 / 2^30 = 4`.
- In decimal GB, this is `4.294967296 GB`.

This does not establish that any actual computer has 4 GiB of RAM or that a program can access 4 GiB. A platform may implement different virtual and physical address widths, reserve locations for devices or firmware, or impose mapping and permission rules. Some 32-bit architectures can use more physical memory than one 32-bit virtual address space can name, through mechanisms not studied here. Do not infer physical capacity from register width.

### Example 4 — required 12-bit comparison

For `n = 12`, the count is `2^12 = 4096`, last label `4095 = 0xFFF`.

| Addressable unit | Abstract capacity in B | Abstract capacity in KiB |
|---|---:|---:|
| 1 B | 4096 | 4 |
| 2 B | 8192 | 8 |

The count and last label remain identical. Independently calculate `2^12 × 2^1 = 2^13 B = 8 KiB` for the second model.

## 8. Multi-byte access ranges and boundaries

### 8.1 Inclusive and exclusive ends

For a byte-addressed model, a request of `k` positive bytes starting at `a` covers the addresses:

$$a,\ a+1,\ldots,\ a+k-1$$

The inclusive last byte is `a + k − 1`. The exclusive end is `a + k`, the first location after the request. Interval notation `[a, a+k)` includes the start but excludes the end. Its length is `(a+k) − a = k` bytes.

```text
A four-byte access at 0x2C:
Address:    0x2B  0x2C  0x2D  0x2E  0x2F  0x30
                  [==== requested four bytes ====)
                  start                 last   exclusive end
```

The requested byte labels are `0x2C`, `0x2D`, `0x2E`, `0x2F`. Convert the start to decimal: `2 × 16 + 12 = 44`. Last = `44 + 4 − 1 = 47`, which is `0x2F`. Exclusive end = 48 (`0x30`). Check by enumerating all four labels. This is the required roadmap access example.

### 8.2 A bounded space check

For a zero-based byte-addressable toy memory of `C` bytes, valid labels are 0 through `C − 1`. For a positive access length `k`, the entire range fits if and only if:

$$a\ge0,\quad k\ge1,\quad a+k\le C$$

Equivalently `a + k − 1 ≤ C − 1`, or after checking `0 ≤ a < C`, `k ≤ C − a`. These are mathematical checks on non-wrapping integers. On real fixed-width arithmetic, forming `a+k` might overflow; engineers often check the remaining length before addition. Runtime and language-specific behavior is deferred. A range fitting numerically is necessary but not sufficient for an actual authorized access.

### Example 5 — final address in a 16-bit byte space

`C = 65,536 B`, last address `0xFFFF` (65,535).

| Start | Width | Last byte, mathematically | Exclusive end | Fits? |
|---|---:|---|---|---|
| `0xFFFC` | 4 B | `0xFFFF` | `0x10000` | Yes |
| `0xFFFD` | 4 B | `0x10000` | `0x10001` | No |
| `0xFFFF` | 1 B | `0xFFFF` | `0x10000` | Yes |
| `0xFFFF` | 4 B | `0x10002` | `0x10003` | No |

A four-byte access starting at `0xFFFF` cannot remain in this bounded model. The numbers beyond `0xFFFF` are mathematical endpoints, not representable 16-bit addresses. Do not truncate the end to 16 bits and call the access valid; this exercise has no wraparound. The actual execution environment determines whether an instruction crossing an address-space boundary traps or behaves otherwise. We are not executing instructions here.

The first example fits because its exclusive end equals the capacity. An exclusive end need not itself be a valid address; it is a boundary marker.

### Example 6 — two bytes at an odd address

A 2 B read at `0x11` (17 decimal) spans `0x11` and `0x12`; last = 18, exclusive end = 19 (`0x13`). In a bounded model of at least 19 B this interval is in range. It begins at an odd address and is not naturally aligned to a two-byte boundary. Alignment may affect legality or performance on a real machine; do not infer the outcome solely from the interval. The alignment lesson 11 will explain the relevant rules and trade-offs.

### 8.3 Nonzero-base region and unit-addressed requests

An addressable region may start at a nonzero label `r`, have `s` bytes and occupy `[r,r+s)`. A positive request `[a,a+k)` is inside that region when `a ≥ r` and `a+k ≤ r+s`. For example, a synthetic buffer starting at `0x200` with 16 B occupies `0x200`–`0x20F`. A four-byte request at `0x20C` fits exactly; one at `0x20D` crosses its end even if the larger address space contains `0x210`.

In a unit-addressed model, use unit indices and number of units, not byte lengths in an index formula. With `n=3`, `u=4`, `N=8`, a request for two complete units (`q=2`) starting at unit 6 covers indices 6 and 7; it fits because `6+2=8`. It covers conceptual byte offsets 24–31 (8 B). Starting at unit 7 for two units would cross the bound. If a byte width is not a multiple of the unit size, we need the architecture's subunit-access rules before interpreting the request.

## 9. CPU load and store: connecting to Module 04

RV32I is a 32-bit base integer instruction set in the RISC-V family. Its ordinary memory loads and stores use byte addresses. This is a named architectural example, not a universal instruction syntax. A load or store computes an effective address using a base register and a signed immediate displacement. The displacement is in bytes. The load width depends on the instruction, not the width of the address label. The example assumes a valid mapped region, normal memory, no arithmetic wrap, and a permitted naturally aligned access.

```text
base register x6 (address value) + immediate displacement
                           |
                           v
                    effective address
                           |
                 address/permission checks
                 and memory system (conceptual)
                           |
                read bytes / write bytes
                     |             ^
                  load to       store from
                  register       register
```

### 9.1 Required load example

`x6 = 0x100`; instruction `lw x5, 8(x6)`.

- `lw` means load word (four bytes in RV32I).
- `x6` supplies the base address; 8 is decimal displacement.
- Effective address = `0x100 + 0x08 = 0x108` (264 decimal).
- Four bytes lie at `0x108`, `0x109`, `0x10A`, `0x10B`.
- Exclusive end = `0x10C` (268 decimal).
- If the operation is permitted and succeeds, the loaded 32-bit value is written into `x5`.

We cannot calculate the loaded numerical value unless the bytes and the applicable byte order are supplied. For an explicitly little-endian synthetic example, bytes `78 56 34 12` in increasing addresses reconstruct the value `0x12345678`. The address and the reconstructed value are different quantities. The load does not change those four logical memory bytes.

### 9.2 Store example

`x6 = 0x100`, `x5 = 0xA1B2C3D4`; instruction `sw x5, 12(x6)`.

- `sw` means store word; effective address = `0x100 + 0x0C = 0x10C`.
- The target range is `0x10C` through `0x10F` inclusive, four bytes; exclusive end `0x110`.
- With an explicitly little-endian data representation and a successful store, the bytes in increasing address order are `D4 C3 B2 A1`.
- The value in `x5` is not replaced by the address; the memory contents are updated according to instruction semantics. Actual propagation through caches and memory is a later topic.

Compare address order and byte order: both stores and loads address the same ordered locations regardless of the endianness convention. Endianness changes which byte of the numeric value is placed at each position, not which positions the access covers.

### 9.3 Access check is not a universal wiring diagram

Address generation, translation, cache lookup and memory transfer may overlap or be arranged differently in actual implementations. This lesson treats them as conceptual responsibilities, not a timing diagram. Do not assume that every load reaches DRAM, every store immediately reaches persistent storage, or every register operation accesses memory. The next lesson explains the hierarchy.

## 10. Virtual and physical address spaces

A program on a system with virtual memory ordinarily uses virtual addresses. The processor and operating system cooperate to map permitted virtual regions to backing resources. A physical address identifies a position in the processor's physical address space. Some physical ranges correspond to RAM; others can correspond to memory-mapped devices or be holes. The exact mapping and physical contiguity cannot be inferred from the address value alone.

```text
Virtual address space     translation deferred     Physical address space
[program region A]  -----------------------------> [RAM region X]
                                                   [reserved / hole]
                                                   [device-mapped region]
[program region B]  -----------------------------> [RAM region Y]
[unmapped region]   --- no mapping shown
```

The picture is a conceptual possible mapping, not an observation or actual machine layout. A virtual address may be unmapped or may require the operating system to arrange backing before a successful access. Different processes can use the same numeric virtual address and map it differently; shared mappings are also possible. Some systems operate without general-purpose virtual memory; do not claim the same translation path applies to every embedded or bare-metal design.

### 10.1 Contiguity example (synthetic)

Suppose virtual bytes `0x1000`–`0x10FF` map to physical bytes `0x8000`–`0x80FF`, and the immediately following virtual bytes `0x1100`–`0x11FF` map to physical bytes `0xA000`–`0xA0FF`. These arbitrary 256 B blocks illustrate mapping only; they do not prescribe a real page size. The two virtual blocks are adjacent because `0x10FF + 1 = 0x1100`. The physical blocks are not adjacent because `0x80FF + 1 = 0x8100`, not `0xA000`. A program-visible contiguous range does not establish physical contiguity.

### 10.2 What address-space size does not tell you

| Quantity | Meaning | Can it be obtained from n alone? |
|---|---|---|
| Possible n-bit labels | Count of representable bit patterns | Yes, `2^n` |
| Abstract byte capacity | All labels represent distinct u-byte units | Only if u and model assumptions are known |
| Physical address-space width | Architectural/implementation address capability | No, if n is merely register or virtual width |
| Installed RAM | Actual hardware memory capacity | No |
| Usable RAM | Available capacity under platform restrictions | No |
| Program mapping | Addressable regions and access permissions in one context | No |
| Access alignment and validity | Instruction and environment constraints | No |

Do not treat an address of zero as a universally accessible location or a universal null-pointer encoding. The zero label exists mathematically; validity and language pointer semantics are different questions. Detailed virtual-memory and protection mechanisms are deferred to Module 09.

## 11. Engineering applications and trade-offs

The formulas here do not measure system performance. They help specify what a later memory access or model means, which is a prerequisite for meaningful measurement.

| Engineering area | Application and boundary |
|---|---|
| Software engineering | Reason about buffer boundaries and byte offsets; language-specific pointer and integer behavior comes later. |
| Data engineering | Interpret fixed-width records and binary fields; do not confuse file offsets with RAM addresses. |
| Backend and distributed systems | Validate byte lengths and index ranges before parsing; remote service data is not directly addressed by a local CPU address. |
| DevOps and platform engineering | Distinguish virtual size, physical capacity and actual resource usage; use authorized inventory and measurement when taught. |
| ML and deep learning | Calculate raw storage requirements from element counts and widths; a model's address space is not its actual memory footprint. |
| MLOps and AI infrastructure | Avoid promising that an address-width specification establishes allocatable memory; hardware, runtime overhead and workload matter. |

Increasing address width doubles theoretical label count per bit, but supporting larger address spaces can require wider address representations and additional translation or metadata resources. The exact hardware cost is implementation-dependent. Byte addressability enables fine-grained byte selection and common byte-oriented formats; a unit-addressed design may use fewer bits to name a fixed number of larger units, at the cost of needing a defined method for subunit access. Neither choice alone proves a universal performance advantage.

For example, a synthetic tensor contains 1024 FP32 elements (4 B each). Its raw element storage is `1024 × 4 = 4096 B = 4 KiB`, excluding metadata, padding, temporary buffers and other allocations. If the hypothetical contiguous byte region begins at `0x4000`, the last raw byte is `0x4FFF`; exclusive end `0x5000`. This is a size/range calculation, not a prediction that 4 KiB is the model's entire memory requirement or a claim about real tensor placement.

## 12. Guided practical activity — paper memory model

**Purpose:** Apply the model independently of actual hardware. **Materials:** paper, pencil and optionally an offline calculator. **Safety:** no shell command, arbitrary memory address access, memory allocation, stress testing, elevated privilege or hardware change is necessary. Use only the supplied synthetic bytes. Do not record any private addresses from your computer.

### 12.1 Build and manipulate the model

1. Draw eight boxes. Label them with the 3-bit binary labels `000` through `111`, then with decimal 0–7 and hex `0x0`–`0x7`.
2. Enter the original values below in increasing address order.
3. Before checking answers, predict the byte returned at address 4 and list all addresses occupied by a three-byte read at address 5.
4. Simulate a store of `A2` into address 4 by changing only that box. Preserve the original listing in your notes.
5. Try a three-byte read starting at address 6 on paper. Decide whether it fits. Do not create imaginary data for address 8.
6. Redraw the same eight address labels as 2 B units. Determine the new abstract capacity and the conceptual byte offsets of unit 5.
7. Independently verify the outcomes by counting boxes and calculating the exclusive end. Record discrepancies, correct the first mistaken assumption and repeat with a new start or length.

```text
Original synthetic data (byte-addressed, 3 address bits)
Address: 0   1   2   3   4   5   6   7
Value:   20  11  22  33  20  55  66  77
```

### 12.2 Expected outcomes (read after attempting)

- Address 4 returns `20`; addresses 0 and 4 originally hold the same value but are distinct.
- Three bytes starting at 5 cover 5, 6, 7; exclusive end = 8; the range fits.
- After the store, address 4 holds `A2` and address 0 still holds `20`.
- Three bytes starting at 6 would cover 6, 7, 8; exclusive end = 9, so the complete request fails the bounded model.
- Eight two-byte units represent 16 B; unit 5 spans conceptual byte offsets 10 and 11.

These are expected results derived from supplied synthetic data. Your actual independently executed paper-model results must be recorded separately, not copied and presented as observations. The exercise does not reveal physical memory locations or prove any real system's behavior.

### 12.3 Reusable evidence worksheet

| Task | Declared model | Prediction / manual work | Second check | Discrepancy / correction |
|---|---|---|---|---|
| Count and last address | ___ | ___ | ___ | ___ |
| Read interval | ___ | ___ | ___ | ___ |
| Store state update | ___ | ___ | ___ | ___ |
| Crossing-boundary read | ___ | ___ | ___ | ___ |
| Multi-byte unit offsets | ___ | ___ | ___ | ___ |

Record date, environment, synthetic input, original and modified model, independent verification and fresh retest. Use evidence vocabulary from the module README: supplied data, prediction/derived calculation, reference-model output when an algorithm was actually run, simulator observation only when executed, and hardware observation only when actually collected. A paper model is educational operational evidence, not measured hardware behavior.

## 13. Common errors and systematic troubleshooting

| Mistake | Why it fails | Corrective action |
|---|---|---|
| Address `0x2C` means the value stored is 44 | Address label and contents are different. | Draw two rows, address and value. |
| Last 8-bit address is 256 | Counts start at zero. | Compute `2^8 − 1 = 255`. |
| 16-bit addresses always mean 64 KiB RAM | Ignores unit size and physical mapping. | State u and abstract assumptions; do not infer actual RAM. |
| Unit index 7 in a four-byte-unit model is byte 7 | Indices and backing offsets use different units. | Multiply the unit index by 4. |
| Four-byte request ends at start + 4 inclusive | Counts five bytes. | Use start + 3 inclusive, start + 4 exclusive. |
| End beyond bound wraps and therefore fits | Fixed-width wrap does not prove range validity. | Check mathematical remaining capacity before addition. |
| In-range means mapped and permitted | Numeric range is not access authorization. | Keep mapping, permissions and alignment separate. |
| A 64-bit register implies every 64-bit physical address is usable | Widths and implemented address spaces differ. | Consult actual architecture and platform specs when relevant. |
| Virtual adjacency proves physical adjacency | Translation can map to separate physical regions. | Draw two address spaces with explicit mapping. |
| Reversing endian reverses address progression | Endianness governs value-byte placement, not increasing labels. | Preserve address sequence; change only byte interpretation. |
| 4 GiB = 4 GB | Binary and decimal prefixes differ. | Convert to exact bytes first. |

Troubleshoot in this order: verify base → verify width → verify addressability → verify count and bounds → verify operation width and interval → verify context and permission assumptions → independently recalculate. If a real-system detail is unspecified, mark it unknown instead of guessing. Preserve the original mistaken work and explain the correction.

## 14. Independent practice — attempt before the key

Use paper and exact arithmetic. No real memory inspection is needed. Show all units, assumptions and intermediate values. Questions P1–P4 include the required roadmap practice; additional tasks are synthetic variations.

| ID | Problem |
|---|---|
| P1 | For 12-bit byte addresses, derive the count, last hexadecimal label, byte capacity and KiB. |
| P2 | Repeat P1 for 12-bit addresses of 2 B units. Explain what does not change. |
| P3 | Mark the two-byte read at `0x11`; give inclusive last address and exclusive end. Is it naturally aligned to 2 B? |
| P4 | Enumerate every 3-bit label and verify both the count and last index. |
| P5 | A 10-bit byte-addressable model: compute its capacity and highest hexadecimal address. |
| P6 | An 8-bit model has 4 B per addressable unit. Calculate capacity and the last unit's conceptual byte offsets. |
| P7 | In a 9-bit byte space, does a 4 B read at `0x1FC` fit? What about `0x1FD`? Give both exclusive ends. |
| P8 | A 6-bit byte space: what is the smallest starting address at which a 5 B request would cross the upper boundary? |
| P9 | A 7-bit unit-addressed space has 2 B units. A request covers three complete units starting at index 125. Give indices, conceptual byte range and verdict. |
| P10 | In the same model, can the request start at index 126? Explain. |
| P11 | Convert `0x1A3` to decimal and show its 9-bit binary representation. Does it fit the canonical model M? |
| P12 | In a synthetic RV32I example, `x8 = 0x200`; determine the address range and destination for `lw x9, -4(x8)` if permitted. |
| P13 | Given `x8 = 0x200`, `x9 = 0x11223344`, determine range and little-endian bytes for `sw x9, 4(x8)` if permitted. |
| P14 | A 32-bit byte-addressed virtual space: calculate abstract capacity. Can you conclude the installed RAM equals that amount? |
| P15 | A buffer occupies `[0x80,0x90)`. Check a 3 B access at `0x8D` and one at `0x8E`. |
| P16 | A fictitious array has 128 elements of 8 B each, no overhead, starting at byte address `0x800`. Calculate raw byte size, KiB and last byte. |
| P17 | Two adjacent virtual 16 B regions map to disjoint physical regions. Explain why the virtual layout is not evidence of physical contiguity. |
| P18 | Why is `0x0000` not guaranteed to be a readable RAM location? What would you do if access details are unknown? |

### 14.1 Worked answer key

| ID | Expected result and verification |
|---|---|
| P1 | `2^12 = 4096`; last `0xFFF = 4095`; 4096 B = 4 KiB. Check 4095 + 1. |
| P2 | Same 4096 labels, last `0xFFF`; `4096 × 2 = 8192 B = 8 KiB`. Check `2^13 / 2^10 = 8`. |
| P3 | `0x11`, `0x12`; inclusive last `0x12`; exclusive `0x13`. 17 mod 2 = 1, not naturally aligned; actual handling unspecified. |
| P4 | `000,001,010,011,100,101,110,111`; count 8; last 7. Check `2^3`. |
| P5 | `2^10 = 1024 B = 1 KiB`; last `1023 = 0x3FF`. |
| P6 | 256 units × 4 = 1024 B = 1 KiB; final index 255, offsets `255×4=1020` through 1023. |
| P7 | `0x1FC` = 508, exclusive end 512 (`0x200`), fits; `0x1FD` = 509, exclusive 513 (`0x201`), does not fit. Check against 512 B. |
| P8 | 64 B total; largest fitting start 59 (`64−5`); first crossing start 60 (`0x3C`), end exclusive 65. |
| P9 | 128 units; indices 125,126,127; offsets 250–255 inclusive (6 B); `125+3=128`, fits. |
| P10 | `126+3=129>128`; third unit unavailable. Do not wrap. |
| P11 | `1×256+10×16+3=419`; binary `110100011`; `419≤511`, fits. Check hex grouping `1 1010 0011`. |
| P12 | `0x200−4=0x1FC`; bytes `0x1FC`–`0x1FF`, destination x9, if permitted; exclusive end `0x200`. |
| P13 | `0x204`–`0x207`; bytes `44 33 22 11`; exclusive `0x208`. Reassemble to `0x11223344` under LE. |
| P14 | `2^32 B = 4 GiB`; installed capacity unknown. Virtual width and physical memory are distinct. |
| P15 | `0x8D+3=0x90` fits; `0x8E+3=0x91` crosses. Both start labels alone lie inside the region. |
| P16 | `128×8=1024 B=1 KiB`; start 2048, last 3071 (`0xBFF`), exclusive `0xC00`. Check range length. |
| P17 | Translation is not necessarily a linear identity mapping; separate physical ranges can back adjacent virtual regions. |
| P18 | Zero can be unmapped, reserved, permission-restricted or have platform-specific meaning. State unknown and use the supplied model; never probe arbitrary addresses. |

Retest each missed concept with changed inputs. Use the original erroneous result in the discrepancy log; do not erase the initial attempt.

## 15. Fresh mastery assessment and remediation

Complete these four cases independently after practice, without looking at the key. They are separate from the lab, project and final module fixtures. Each case requires both correct results and an explanation using a second check.

| Case | Independent task |
|---|---|
| M1 | An 11-bit byte-addressable model uses every pattern. Find count, last hex label, capacity in B and KiB; explain why last label differs from count. |
| M2 | A 10-bit model addresses 8 B units. Calculate unit count, last unit index in hex, byte capacity in KiB and conceptual offsets of the final unit. |
| M3 | A 7-bit byte model: evaluate 6 B accesses starting at `0x7A` and `0x7B`. Give inclusive/exclusive endpoints and verdict. |
| M4 | A synthetic region `[0x300,0x320)` is mapped and a 4 B request starts at `0x31E`. Determine its mathematical range and region validity. Explain why an in-range address elsewhere in the space is not sufficient to prove a valid access. |

**Conceptual explanation gate:** Draw separate virtual and physical address spaces. Explain a possible noncontiguous backing for adjacent virtual ranges, why address width does not determine installed RAM, and why byte-order and alignment rules must be treated independently of numeric interval calculations.

### 15.1 Mastery key (read after submitting your independent work)

| Case | Expected result |
|---|---|
| M1 | `2048` labels; highest 2047 (`0x7FF`); 2048 B = 2 KiB; count = last−first+1. |
| M2 | 1024 units, last 1023 (`0x3FF`); `1024×8=8192 B=8 KiB`; last unit offsets 8184–8191 inclusive. |
| M3 | Capacity 128 B. Start 122 (`0x7A`): last 127 (`0x7F`), exclusive 128 (`0x80`), fits. Start 123 (`0x7B`): last 128 (`0x80`), exclusive 129 (`0x81`), crosses. |
| M4 | Start 798 (`0x31E`), last 801 (`0x321`), exclusive 802 (`0x322`); exceeds region exclusive end 800 (`0x320`). Mapping, permissions and instruction rules remain distinct conditions. |

The conceptual gate requires your own diagram and explanation, not a copied sentence. Show that adjacent virtual ranges could map to nonadjacent physical blocks, that actual RAM capacity requires actual platform evidence, and that address sequence does not determine byte significance. A numerically valid interval may still violate alignment or access permission constraints.

### 15.2 Scoring and completion decision

| Score | Meaning |
|---:|---|
| 0 | Incorrect, absent or cannot explain. |
| 1 | Partial understanding or succeeds only with guidance. |
| 2 | Independently correct, explained and reproducibly verified. |

| Competency | Required evidence | Score / status |
|---|---|---|
| Address versus data | Eight-box model and clear explanation | Not assessed |
| Width and capacity | M1 and M2 correct with second check | Not assessed |
| Access boundary | M3 and M4 correct with independent interval verification | Not assessed |
| CPU load/store | Independently correct effective address and byte range | Not assessed |
| Virtual versus physical | Own diagram and limitations | Not assessed |
| Evidence and safety | Original work, correction log and approved paper-only approach | Not assessed |

All four fresh cases must be correct, the conceptual gate must be independently explained, all core competencies must reach 2, and safety/evidence integrity must pass. Correct any missed case by deriving the rule again and trying a fresh variant (change the width, unit size or boundary). If you read the key before attempting, ask a mentor for different values or create a fresh problem before seeing its expected answer; identify the result as self-assessed when applicable. No learner score is prefilled. Lesson completion does not establish module mastery.

## 16. Summary and next lesson

An address is a location identifier, not the data value. With `n` address bits and all patterns usable as distinct labels, the count is `2^n`, the last zero-based label is `2^n−1`, and the abstract capacity is `2^n×u` B for `u` bytes per addressable unit. A positive k-byte request starting at byte address a occupies `[a,a+k)`; count and validate the entire interval, not merely its first address. Address space is not installed RAM, and virtual contiguity is not proof of physical contiguity.

Record one independently solved example, a diagram, a second check, at least one relevant misconception or correction, and the evidence location in [learning-notes.md](learning-notes.md). Keep unresolved items pending until corrected.

**Next scheduled file:** `02-registers-cache-ram-and-secondary-storage-hierarchy.md`. It will explain where requested values can be found, why a register operand is different from a memory request, and how the conceptual hierarchy balances capacity, latency and cost. Do not begin the next development file without explicit instruction.
