# 16 — 32-bit, 64-bit and Instruction Set Compatibility

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Depth:** Master width distinctions, address-capacity mathematics and preliminary compatibility reasoning. Understand execution modes, translation and deployment at introductory depth.

## 1. Introduction and learning objectives

Suppose you download a program labelled “64-bit” for a computer whose specifications also say “64-bit.” Does the program necessarily run? No. The first label might describe the program's target execution mode and binary interface; the second might describe a processor's integer registers. Neither alone identifies the instruction set, operating system, libraries or optional hardware features. A 64-bit Linux executable intended for x86-64 cannot execute directly as native A64 machine instructions merely because an Arm processor also uses 64-bit registers.

Width describes the number of bits in a specified representation. Compatibility describes whether all relevant architectural and software contracts are satisfied. In this lesson, learn to reason about each contract separately rather than treating a processor's width as a universal capability indicator.

By the end of this lesson, you should independently be able to:

- Distinguish integer register width, instruction width, operand width, address width, pointer width and numerical precision.
- Derive the number of possible addresses and the largest unsigned integer for an n-bit representation.
- Convert theoretical byte-addressed capacities into KiB, MiB, GiB and EiB.
- Explain why installed RAM, usable memory and virtual address space are different quantities.
- Compare RV32I and RV64I while retaining the RV32I-only conventions used throughout the module's required labs.
- Explain how the ISA, execution mode, extensions, OS, ABI, executable format and libraries jointly affect native execution.
- Distinguish native execution, compatible rebuilding, translation and emulation.
- Classify the five required compatibility scenarios without inventing missing platform capabilities.
- Apply compatibility reasoning to deployment artifacts, native Python packages and AI inference runtimes.

### 1.1 Prerequisite retrieval

Attempt these without notes; consult the right column after answering.

| Question | Expected answer / revisit |
|---|---|
| How many different patterns can 8 bits represent? | 256, from 0 to 255 if unsigned. Module 02. |
| How many bytes form 32 bits? | Four. Module 02. |
| What is the difference between an address and its contents? | The address identifies a location; contents are the bits stored there. Lesson 07. |
| What is an ISA? | The software-visible instruction and state contract. Lesson 04. |
| What is an ABI? | Binary-level conventions such as data layout and calls between compiled components. Lesson 04. |
| Are RV32I instructions four bytes in our fixtures? | Yes, with optional extensions disabled. Lesson 05. |
| Do identical assembly spellings ensure identical machine instructions? | No. Lesson 15. |
| Can a larger address space prove that more physical RAM is installed? | No. The space describes possible addresses, not populated memory. |

Use the module's mastery scale: 0 = cannot perform or explain; 1 = guided or incomplete; 2 = independently correct with reasoning. Resolve gaps in powers of two, addressing, ISA and ABI before continuing. No programming, compiler installation or system configuration is required.

### 1.2 Model and scope

Our required practical ISA remains RV32I v2.1, with Ripes RV32 single-cycle and optional extensions disabled. XLEN is 32, x0 is constant zero, instructions are four bytes and the ordinary next PC is PC+4. Naturally aligned 32-bit words are stored little-endian in synthetic data memory. No general integer NZCV/RFLAGS register exists in this base ISA. All hypothetical calculations and traces in this lesson are derived (D), not observed (O).

RV64I v2.1, x86-64 and AArch64 are introduced only for comparison. Do not change the required simulator configuration to RV64, run cross-ISA machine code on your host, install emulators or attempt to enable compatibility modes. Later modules cover operating systems, paging, executable formats, compilers, runtimes and containers in depth.

Suggested sequence: prerequisite retrieval → sections 2–5 → sections 6–9 → guided practice → independent questions → mastery gate. Use two focused study sessions if needed. Record your own notes in [learning-notes.md](learning-notes.md).

## 2. What does “32-bit” or “64-bit” mean?

A bit is one binary digit; a byte contains eight bits in our machine models. An n-bit quantity has n positions available to encode information. A processor may manipulate quantities of several widths within one execution mode. When describing an architecture as 32-bit or 64-bit, we usually refer to its principal integer register width and/or execution mode. The exact meaning depends on the architecture and context.

The label is not a statement that all values, instructions, memory transfers, addresses or numerical operations have that width.

| Width | What it measures | Example |
|---|---|---|
| Architectural integer register width | Bits in a principal general-purpose register | RV32I XLEN=32; RV64I XLEN=64 |
| Instruction width | Bits in an encoded instruction | Base RV32I and RV64I: 32 bits |
| Operand width | Bits participating in an operation | A 32-bit load in RV64I |
| Address width | Bits representing an address under a stated addressing model | A hypothetical 48-bit byte address |
| Pointer width | Bits occupied by a software pointer under its ABI | 4 bytes or 8 bytes in common ABIs |
| Floating-point format width | Bits encoding a floating-point value | IEEE binary32 or binary64 |
| Memory transfer width | Number of bits moved by a specific transfer | A four-byte word load in RV32I |

A useful way to avoid confusion is to complete the sentence “64 bits of **what**?” For example, a 64-bit integer register may hold a value that fits within eight bits. It can be used by an instruction that is only 32 bits long. A software program may use 32-bit integer elements and 64-bit pointers on the same processor.

```text
Instruction encoding              Architectural operand/state
[ 32-bit ADD instruction ] -----> [ 64-bit integer register ]
        4 bytes                          8 bytes of bits

Software representation           Addressing implementation
[ 64-bit pointer object ] ------> [ supported virtual address space ]
        ABI-defined                   hardware/OS rules apply

Numerical format
[ 32-bit floating-point value ]  is not an ISA width label
```

This is a conceptual separation of properties, not a wiring layout. It does not imply that a pointer directly accesses physical memory. Address translation is deferred to module 09.

### 2.1 RV32I versus RV64I

| Property | RV32I | RV64I |
|---|---|---|
| XLEN | 32 | 64 |
| Integer registers x0–x31 | 32 bits each | 64 bits each |
| Constant-zero register | x0 | x0 |
| Base I instruction length | 32 bits | 32 bits |
| ADD result width | Low 32 bits | Low 64 bits |
| LW data read | 32 bits | 32 bits, sign-extended into destination |
| General integer condition flags | None | None |
| Direct compatibility with every binary of the other width | Not guaranteed | Not guaranteed |

The term XLEN identifies the width of integer registers in the selected RISC-V base execution environment. The integer operation ADD follows the width of that environment. The base instruction formats remain 32 bits. Additional ISA instructions and optional extensions can change the available operations or instruction lengths. RV64I also has word-oriented operations such as ADDW that compute a 32-bit result and sign-extend it into the 64-bit destination; this is awareness only, not a new lab instruction requirement.

### 2.2 Worked example: same encoding, different result

Consider the already familiar instruction `add x8,x6,x7` (machine word `0x00730433` in both RV32I and RV64I). Assume x6 holds the unsigned value 4,294,967,295 (`0xFFFFFFFF`) and x7 holds 1. In RV64I the initial x6 is specifically `0x00000000FFFFFFFF`, not a sign-extended negative value. PC starts at `0x00000020` in this illustrative model; no other state is relevant.

1. Compute the mathematical sum: 4,294,967,295 + 1 = 4,294,967,296 = 2^32.
2. In RV32I, only the low 32 bits are retained: 2^32 mod 2^32 = 0.
3. In RV64I, the sum fits: 2^32 mod 2^64 = 2^32.
4. Both instructions occupy four bytes, so the sequential next PC is `0x24` in these models.

| State | RV32I | RV64I |
|---|---|---|
| x6 before and after | `0xFFFFFFFF` | `0x00000000FFFFFFFF` |
| x7 before and after | `0x00000001` | `0x0000000000000001` |
| x8 after | `0x00000000` | `0x0000000100000000` |
| PC before → after | `0x20` → `0x24` | `0x20` → `0x24` |
| Integer status flags | N/A | N/A |

The example demonstrates why decoding one common instruction does not prove full binary compatibility. The meaning of arithmetic, address generation and loads depends on the execution environment. It is not a demonstration of either processor's physical speed.

Another example: if an aligned word contains `0xFFFFFFFF`, RV32I `lw` loads that exact 32-bit pattern; RV64I `lw` sign-extends it to `0xFFFFFFFFFFFFFFFF`. RV64I `lwu` would zero-extend it to `0x00000000FFFFFFFF`. These are architectural outcomes, not simulator measurements. Keep RV64-specific instructions out of the required RV32I fixtures.

## 3. Integer ranges and address-space mathematics

### 3.1 Deriving 2^n patterns

Each bit can independently be 0 or 1. Two bits yield four patterns (00, 01, 10, 11); three yield eight. Adding one bit doubles the possible patterns. Repeating this n times gives:

$$
\text{Number of bit patterns} = 2^n
$$

If interpreted as an unsigned integer, the smallest value is zero and the largest is 2^n − 1. The subtraction of one occurs because zero is included in the range. If interpreted as signed two's complement, the range is −2^(n−1) through 2^(n−1) − 1. The same n bits may represent either signed or unsigned values depending on interpretation.

| Bits | Distinct patterns | Unsigned maximum | Signed two's complement range |
|---:|---:|---:|---|
| 8 | 256 | 255 | −128 to 127 |
| 16 | 65,536 | 65,535 | −32,768 to 32,767 |
| 32 | 4,294,967,296 | 4,294,967,295 | −2,147,483,648 to 2,147,483,647 |
| 64 | 18,446,744,073,709,551,616 | 18,446,744,073,709,551,615 | −9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |

An unsigned maximum is not itself a count of representable values. For 32 bits, the maximum is `0xFFFFFFFF`, whereas there are `0x100000000` possible patterns when the count is expressed as a larger mathematical integer.

### 3.2 Byte-addressed capacity

A hypothetical flat, fully usable byte-addressed space with n address bits can identify 2^n distinct byte locations. Under exactly these assumptions:

$$
\text{Capacity in bytes} = 2^n\;\text{bytes}
$$

The lowest address is zero and the highest is 2^n − 1. If each address instead represented a larger unit, the capacity calculation would need to account for that unit; our examples use byte addressing exclusively.

```text
4-bit byte addresses (illustrative)
address:   0x0  0x1  0x2  0x3  ...  0xC  0xD  0xE  0xF
location: [ B ][ B ][ B ][ B ] ... [ B ][ B ][ B ][ B ]
           ^                                         ^
       first address                           last address
       0                                            15

Number of byte locations = 16 (not 15)
B represents one byte, not an address-width-sized word.
```

The binary prefix units are:

| Unit | Exact size in bytes |
|---|---:|
| KiB | 2^10 = 1,024 |
| MiB | 2^20 = 1,048,576 |
| GiB | 2^30 = 1,073,741,824 |
| TiB | 2^40 |
| PiB | 2^50 |
| EiB | 2^60 |

Decimal kB, MB, GB and EB are powers of 1,000; do not silently substitute them for binary prefixes. In this lesson GiB and EiB are exact binary quantities.

### 3.3 Required worked calculations

**16-bit address space.** 2^16 = 65,536 byte locations; 2^16 / 2^10 = 2^6 = 64 KiB. Last address = `0xFFFF` (65,535). This does not establish that the system has 64 KiB of RAM.

**32-bit address space.** 2^32 = 4,294,967,296 bytes; divide by 2^30 bytes/GiB to obtain 2^2 = 4 GiB. Last address = `0xFFFFFFFF`. This is a full-space mathematical capacity, not a universal limit on installed RAM in every 32-bit system. Hardware may use different physical address widths or other mapping mechanisms; the OS may reserve part of the address space.

**64-bit address space.** 2^64 = 18,446,744,073,709,551,616 bytes; divide by 2^60 bytes/EiB to obtain 2^4 = 16 EiB. Last address = `0xFFFFFFFFFFFFFFFF`. No assertion is made that a particular processor or OS exposes all of those addresses or can attach that amount of physical memory.

**Learning-notes prompt.** Before reading the answer, compute the full theoretical capacity of a 20-bit byte-addressed space in MiB. Answer: 2^20 / 2^20 = 1 MiB, or 1,048,576 byte locations. A system could map only some of them to RAM, reserve some for devices or leave gaps. A 20-bit mathematical space is not a RAM inventory.

| Address bits | Theoretical byte count | Binary capacity | Last address |
|---:|---:|---|---|
| 16 | 65,536 | 64 KiB | `0xFFFF` |
| 20 | 1,048,576 | 1 MiB | `0xFFFFF` |
| 24 | 16,777,216 | 16 MiB | `0xFFFFFF` |
| 32 | 4,294,967,296 | 4 GiB | `0xFFFFFFFF` |
| 40 | 1,099,511,627,776 | 1 TiB | `0xFFFFFFFFFF` |
| 48 | 281,474,976,710,656 | 256 TiB | `0xFFFFFFFFFFFF` |
| 64 | 18,446,744,073,709,551,616 | 16 EiB | `0xFFFFFFFFFFFFFFFF` |

All rows are for idealized full byte-address spaces, not claims about specific products. When performing a range calculation, explicitly state the addressable unit, number of distinct locations, highest address and chosen unit conversion.

## 4. Virtual addresses, physical addresses and installed memory

A program needs a way to identify memory locations. Modern operating systems commonly provide processes with virtual addresses, which the hardware and OS map to physical memory or other resources. A physical address identifies a location in the system's physical address map. Actual memory devices populate only some of that map. Access may be denied, unmapped or reserved even when a bit pattern is representable.

```text
Program's pointer / virtual address
                  |
                  v
   Hardware + OS mapping and permission rules
                  |
                  v
          Physical address map
       /             |            \
      RAM       device regions    reserved / holes
```

This is a conceptual diagram. A real mapping mechanism includes page tables, permission checks and other details that belong to later modules. Do not infer that all virtual addresses translate successfully.

| Quantity | Meaning | Why it can differ |
|---|---|---|
| Virtual address space | Address range available under a process/system mapping model | Supported address bits, OS layout and permissions |
| Physical address space | Address range representable by the physical-address mechanism | Processor/platform limits and device mapping |
| Installed RAM | Capacity of actual RAM devices | Hardware configuration |
| Usable RAM | RAM available for specified system purposes | Firmware, devices, OS reservations and allocation policies |
| Program's accessible memory | Memory that a particular process may currently use | Mappings, permissions, quotas and resources |

For example, a processor with 64-bit general registers may implement a smaller virtual address width. x86-64 systems commonly use 48-bit virtual-address rules or, on supported hardware and software, 57-bit rules. These do not mean the entire mathematical range is available to one user process: address-format rules and OS layout still apply. Do not infer a particular host's configured address width without evidence.

Suppose a hypothetical system implements a 32-bit virtual address representation but has only 512 MiB of installed RAM. The mathematical virtual-address capacity is 4 GiB, whereas the installed RAM is 512 MiB. The two quantities answer different questions. You cannot subtract RAM from virtual-address capacity to infer available memory. Nor does switching an application to a 64-bit build add physical RAM to the machine.

## 5. Pointers, ABI and representation costs

A pointer is a software value used to refer to a location or object. Its representation is determined by the target ABI and language implementation. Lesson 04 introduced the ABI as the binary-level software contract. Two applications can target the same ISA but use different data models, and libraries must follow compatible calling and layout conventions to interoperate correctly.

| Common C data model | `int` | `long` | Pointer | Example context (not universal) |
|---|---:|---:|---:|---|
| ILP32 | 32 bits | 32 bits | 32 bits | Common 32-bit ABIs, including RISC-V ILP32 |
| LP64 | 32 bits | 64 bits | 64 bits | Common 64-bit Unix-like ABIs, including RISC-V LP64 |
| LLP64 | 32 bits | 32 bits | 64 bits | 64-bit Windows |

This table is about data models, not a universal language rule. In particular, 64-bit Windows does not make C `long` 64 bits. A 64-bit processor can have software environments with narrower pointer representations; supported ABI and execution mode must be checked. A pointer's storage size does not prove that all its bit patterns are valid addresses.

### 5.1 Worked representation-cost example

A hypothetical array contains 1,000,000 pointer entries. Ignore object headers, allocator overhead, padding between elements beyond their stated size, referenced objects and metadata. Compare pointer payload sizes:

| Representation | Bytes per pointer | Total payload |
|---|---:|---:|
| 32-bit pointers | 4 | 4,000,000 bytes (about 3.815 MiB) |
| 64-bit pointers | 8 | 8,000,000 bytes (about 7.629 MiB) |

Additional payload = 4,000,000 bytes. Payload ratio = 2. The example does not mean every application consumes twice as much RAM on a 64-bit platform. Real applications mix types, buffers, object representations and library allocations; their actual footprint must be measured. Wider pointers or integer fields can increase cache and memory traffic for particular workloads, while wider representations can enable larger ranges. This is an engineering trade-off, not a performance ranking.

A model tensor containing 1,000,000 FP32 elements would still have a raw payload of 4,000,000 bytes if stored in the same FP32 representation on either host. Host register width does not automatically change tensor dtype. FP64 is a floating-point numerical format, not a synonym for 64-bit CPU architecture. Accelerator support, tensor layout and numerical accuracy are downstream topics.

## 6. Instruction set compatibility: the layered contract

Machine code is not interchangeable just because it represents similar operations. Recall lesson 15: RV32I and A64 use different instruction encodings even when their ADD mnemonic and register names look identical. Native execution requires the target ISA and execution mode to be supported by the processor. It also requires the surrounding software environment to support the binary.

**Native execution** here means the application's target instructions execute in a compatible hardware ISA/mode without requiring cross-ISA translation or emulation. OS-mediated loading and runtime services can still be needed. A **compatibility mode** is a supported architectural execution environment for another mode of a family; the OS must also provide applicable support. A **compatible rebuild** creates a new artifact targeting the intended platform, rather than making the old binary natively portable. **Translation or emulation** provides a supported execution mechanism for otherwise incompatible machine code. The precise strategy, feature coverage and performance are implementation-specific.

```text
Application artifact / executable
          |
          v
  Identify target ISA, mode, extensions
          |
          v
  Host supports required ISA and mode? ---- no ----> compatible rebuild
          |                                        or supported translation
         yes                                        / emulation; verify support
          v
  OS / ABI / executable format compatible?
          |
         yes (if known)
          v
  Required loader, libraries, runtime and features available?
          |
         yes (if known)
          v
  Candidate for native execution
          |
          v
  Authorized application-specific verification

If any required check is unknown: mark unknown and investigate.
If a necessary check fails: do not assert compatibility.
```

The diagram is a decision checklist, not a physical CPU datapath. The order is deliberate: checking an application library is not enough to overcome an ISA mismatch. A supported translation environment itself also needs suitable OS and runtime support.

### 6.1 Five-step compatibility decision sequence

1. **Identify the artifact:** its ISA family, bitness/execution mode and required extensions or minimum CPU features. Determine these from trusted release metadata or approved inspection of a known artifact.
2. **Check the target hardware:** confirm the actual CPU family, supported execution modes and available features. Do not assume support from core count or register width.
3. **Check the software platform:** OS family and version, ABI, executable format, loader, dependencies and libraries. An executable format describes the layout of a compiled file; knowing the format is not the same as knowing its ISA. For example, Linux ELF and Windows PE have different platform contracts.
4. **Choose a supported alternative if necessary:** obtain an approved target-native build, rebuild from authorized source for the correct target, or use documented translation/emulation if it covers the required application. This lesson does not require doing any of these operations.
5. **Verify the application in an authorized environment:** distinguish a plausible compatibility decision from a successful, recorded application test. The actual test is deferred for this lesson. Missing information remains unknown.

| Check | Failure or uncertainty example |
|---|---|
| ISA family | Linux x86-64 binary on an Arm64 CPU |
| Execution mode | 32-bit app on hardware/OS that exposes only 64-bit execution |
| Optional extensions | Binary uses an instruction extension absent on the target |
| OS / executable format | Windows x64 executable on Linux x86-64 without a supported compatibility environment |
| ABI | Library expects different calling or data-layout conventions |
| Dependencies | Compatible ISA and OS, but required shared library unavailable |
| Application behavior | Binary loads but uses a required device or service that is absent |

### 6.2 Required roadmap compatibility matrix

| Candidate | What must be checked | Provisional decision |
|---|---|---|
| Linux x86-64 executable, Linux x86-64 host | ABI, extensions, dependencies | potentially native, not automatically runnable |
| Linux x86-64 executable, Linux arm64 host | supported translation or compatible rebuild | not native |
| 32-bit x86 executable, x86-64 host | compatibility mode, OS and libraries | conditional |
| RV32I teaching instructions, RV64I real platform | architecture mode, ISA features and environment | do not infer compatibility from width |
| Linux arm64 container on x86-64 | manifest/platform selection, native build or emulation support | conditional with compatible platform/emulation |

Reasoning behind the rows:

- **Same family and width:** the ISA might match, but the executable can still require extensions, an OS ABI version or libraries the host does not supply. Treat it as a candidate, not proven runnable.
- **Different families at equal width:** an x86-64 instruction stream is not a native A64 instruction stream. A suitable supported translator or a separate Arm64 build changes the situation, but neither should be assumed present.
- **32-bit within x86:** hardware support for a 32-bit execution mode and an OS that loads the corresponding ABI are both required. Some 64-bit systems offer 32-bit application support; some configurations omit it. Libraries must also be compatible. For example, suitable 64-bit Windows systems support many 32-bit Windows user applications through WOW64. This does not extend automatically to every driver or older program type.
- **RISC-V base variants:** RV32I and RV64I share many encodings but are distinct base ISA variants. An RV64I-only declaration does not guarantee the mode or software environment needed for an RV32I executable. The ADD example in section 2 demonstrates width-dependent behavior even for a shared encoding.
- **Containers:** a native Arm64-only image cannot become an x86-64 native instruction stream simply by being unpacked. A multi-platform image index may provide an x86-64 variant; alternatively a supported emulation environment may be configured. Check the actual selected artifact and platform rather than assuming an image name is sufficient.

### 6.3 Arm compatibility and extension checks

AArch64 is the 64-bit execution state of the Arm architecture, using A64 instructions. Support for 32-bit Arm applications depends on the actual CPU, execution state support, OS and runtime. Some Arm64 systems lack suitable 32-bit execution support. Do not generalize from a different device or vendor product. Similarly, a RISC-V base ISA name does not promise optional multiplication, compressed, floating-point or vector extensions. A CPU label is a starting point for feature checks, not a substitute for them.

## 7. Why containers and native packages are platform-specific

A container provides an isolated application environment including user-space software and dependencies; it ordinarily relies on a suitable kernel environment and CPU instructions. Container packaging alone is not cross-ISA translation. Platform-specific builds can be published under one multi-platform image reference, which lets compatible tooling select an appropriate variant.

```text
Application source (potentially portable)
          |
     separate builds
       /           \
      v             v
linux/amd64      linux/arm64
image variant    image variant
       \           /
        image index / manifest list
                 |
         selected platform variant
```

The source may also contain architecture-dependent assumptions and require changes. The diagram does not guarantee the two builds have been tested or perform identically. A single-platform image with no appropriate host variant may need a supported emulation environment or a rebuild. No Docker installation or command execution is required in this module.

Python offers a useful analogy. Pure Python packages can often be portable, subject to Python versions and dependencies. Compiled native extensions and wheels can target specific interpreter versions, ABIs and platform architectures. A wheel filename contains Python, ABI and platform compatibility tags. A hypothetical `example-1.0-cp311-cp311-manylinux_2_28_x86_64.whl` is labelled for a particular CPython/ABI and Linux x86-64 platform convention, not a general Arm64 wheel. A corresponding `aarch64` platform artifact would need to be built or supplied separately; check the full tag and dependencies. These names are synthetic teaching examples, not downloadable packages.

### 7.1 AI engineering deployment scenario

Assume a model-serving service was packaged on an x86-64 development host. Its application code calls a compiled native inference library. You plan to deploy to an Arm64 cloud instance.

| Layer | Question to answer | Initial result |
|---|---|---|
| CPU ISA | Does the existing native library target A64? | Unknown until release metadata checked |
| Container platform | Is a tested `linux/arm64` image variant available? | Unknown |
| Runtime ABI | Does the native library match the target interpreter/OS ABI? | Unknown |
| Dependencies | Are all required libraries available for the target? | Unknown |
| Accelerator | Are the device, driver and inference backend supported? | Unknown |
| Performance | Will the target meet latency and throughput requirements? | Not established by architecture label |

A sensible engineering response is to obtain a compatible target artifact or supported execution path and validate it in an approved environment. Check the CPU and accelerator software stacks separately. For performance and cost comparisons use the same application workload, output-quality requirement and measurement boundaries; do not assume Arm64 is always faster, cheaper or more efficient, or x86-64 is always more compatible.

## 8. Engineering trade-offs and common misconceptions

| Misconception | Correct explanation |
|---|---|
| “64-bit means every instruction is 64 bits.” | RV64I uses 32-bit base encodings. Instruction width and integer register width are distinct. |
| “A 64-bit CPU supports 16 EiB of installed RAM.” | That is a theoretical complete byte-address space, not a hardware inventory or OS mapping promise. |
| “32-bit systems can never have more than 4 GiB of physical RAM.” | A full 32-bit byte-address space contains 4 GiB; actual physical addressing and mapping can differ. |
| “A 64-bit OS runs all 64-bit apps.” | The ISA, ABI, format, dependencies and features must match. |
| “A 64-bit CPU automatically runs every 32-bit app.” | Hardware execution modes and OS/runtime support are conditional. |
| “RV64I is just RV32I with wider registers, so all RV32I binaries work.” | Width-dependent semantics and environment requirements prevent that inference. |
| “A 64-bit machine uses FP64 by default.” | Numerical formats depend on software data types and supported operations. |
| “64-bit applications always use twice as much RAM.” | Only quantities whose representations double necessarily have twice the raw payload in a like-for-like count. |
| “Containers make architecture irrelevant.” | Platform variants or supported translation are needed for incompatible native code. |
| “The CPU architecture label proves GPU compatibility.” | Device, drivers and runtime support need independent verification. |

Choosing a wider address or integer representation can improve capacity and avoid certain range limitations, but may increase memory footprint and bandwidth use. Additional compatibility mechanisms can broaden deployment options at the cost of engineering, testing, dependencies and possibly performance. Source-level portability often requires building and testing multiple targets. Do not select hardware solely on bitness; consider workload requirements, supported software, measured performance, reliability and total deployment cost.

## 9. Guided practice: calculate, classify and inspect

### 9.1 Paper exercise — address range and storage size

Use a hypothetical 28-bit, fully usable byte-address space. Calculate the number of locations, highest address and size in MiB. Then compare this with a separate supplied value of 128 MiB installed RAM. Do not infer process-available memory.

**Worked solution:**

1. Number of locations = 2^28 = 268,435,456 bytes.
2. Last address = 2^28 − 1 = 268,435,455 (`0xFFFFFFF`).
3. Capacity = 2^28 / 2^20 = 256 MiB.
4. Installed RAM is separately supplied as 128 MiB. The full mathematical address range does not establish the RAM mapping or available memory.

Record the supplied assumptions as S and your calculated values as D. There is no observed hardware result in this exercise.

### 9.2 Paper exercise — width-dependent arithmetic

Given x6 = 2^31 and x7 = 2^31 as unsigned values, trace `add x8,x6,x7` in RV32I and RV64I. Both initial values are zero-extended to the respective register widths. Assume PC=`0x40`, no compressed instructions, and x0=0.

| State | RV32I | RV64I |
|---|---|---|
| x6 and x7 | `0x80000000` each | `0x0000000080000000` each |
| Mathematical sum | 2^32 | 2^32 |
| x8 after | `0x00000000` | `0x0000000100000000` |
| PC after | `0x44` | `0x44` |

Only the destination and PC update in this example. There are no data-memory writes or general integer flag updates. The examples are intentionally compared using unsigned inputs; a signed interpretation of the same 32-bit patterns would be different mathematically, but the low 32-bit result is unchanged. No need to write assembly or run an RV64 model.

### 9.3 Read-only compatibility worksheet

**Purpose:** connect the earlier system-specifications exercise to an actual compatibility decision without installing or running a new program.

Use your own or an authorized computer. Reuse the read-only system information method from module 01 or a previously saved observation. For example, Windows Settings → System → About may show system type; Linux `uname -m` reports a machine architecture label; macOS About This Mac identifies the processor/chip family. These indicators have limitations: a translated process, virtual machine or OS-reported label may not reveal every physical feature or supported execution mode. Do not bypass restrictions or change settings.

1. Record the date, OS, reported platform label, and how you obtained it. Record only relevant non-sensitive information, not serial numbers, account identifiers or private system paths.
2. Interpret the supplied hypothetical application requirement: Linux, x86-64, 64-bit user-space ABI, extension requirements unspecified, dependency versions unspecified. No software needs to be downloaded.
3. Compare the requirements with your observation. If the platform differs, classify the direct native path as incompatible; if it appears to match, classify it as potentially compatible, not proven runnable. An architecture label alone cannot resolve ABI or library checks.
4. Record missing requirements and the next verification step. Do not attempt to launch an unknown executable or enable translation.
5. If you cannot inspect your machine, use the supplied fallback below; label the topology as S and the classification as D. Mark your live observation U with the reason.

**Fallback:** Linux arm64 host; application requires Linux x86-64. Direct native execution is not supported. Translation/emulation and compatible rebuild remain conditional options; their availability is unknown. No actual execution took place.

| Evidence field | Your entry |
|---|---|
| Date and authorized inspection method | ___ |
| Reported OS and processor/platform label | ___ |
| Observation O with evidence path, or U + reason | ___ |
| Supplied application target and known requirements S | ___ |
| ISA and execution-mode decision D | ___ |
| OS, ABI and executable-format decision D | ___ |
| Feature and library unknowns U | ___ |
| Candidate solution and next verification step | ___ |
| Actual application test | Not performed in this lesson |

**Success condition:** explain each layer independently, identify uncertainty honestly and keep evidence provenance clear. Do not mark an application as tested merely because the host and artifact have matching architecture labels.

## 10. Independent practice

Attempt each question on paper before viewing the key. Use powers of two and units explicitly. These are additional practice tasks, not the module's summative assessment.

1. What are the unsigned maximum and number of distinct bit patterns for 16 bits? Explain why these differ by one.
2. Find the full theoretical byte capacity and last address of a 12-bit byte-address space. Express capacity in KiB and the last address in hexadecimal.
3. Find the full capacity of a 36-bit byte-address space in GiB. A machine has 8 GiB of RAM installed. What is established about the mapping from this information alone?
4. What is the full capacity of a 52-bit byte-address space in PiB? Find its last address in hexadecimal.
5. A code fragment has nine consecutive base RV64I instructions with no compressed extension or embedded data. What is its encoded instruction payload? Does its 64-bit architecture change this answer?
6. `add x8,x6,x7` uses x6 = `0xFFFFFFFF` (unsigned), x7 = 2. Find x8 on RV32I and RV64I, with zero-extended inputs on RV64I. Explain the difference.
7. A 32-bit memory word contains `0x80000000`. What is the RV64I destination pattern after `lw`? What about `lwu`? Why are the instructions different even though they read the same word?
8. Compare ILP32 and LP64 pointer payloads for 262,144 entries. Calculate both in MiB and the difference. Why might an application's total memory use differ from this calculation?
9. A Linux x86-64 executable requires an optional instruction extension. Its target is a Linux x86-64 machine of unknown feature support. Classify its compatibility status and list further checks.
10. A program targets 32-bit Arm; a particular Arm64 CPU's 32-bit execution support and OS libraries have not been established. Can the program be declared runnable? Why?
11. A hypothetical model inference wheel carries the tags `cp311-cp311-manylinux_2_28_x86_64`. Your target is Linux AArch64 with CPython 3.11. Does the interpreter version alone resolve compatibility? What must change or be verified?
12. A team deploys a Linux arm64-only container to an x86-64 host. A colleague proposes changing the platform label without rebuilding or configuring a supported execution environment. Explain why this does not solve native code compatibility. Give two legitimate alternatives at conceptual level.

### 10.1 Answer key and remediation

| # | Reasoned answer | Revisit if incorrect |
|---:|---|---|
| 1 | 65,535 maximum and 65,536 patterns. Counting includes zero. | Section 3.1 |
| 2 | 2^12 = 4,096 bytes = 4 KiB. Last address `0xFFF`. | Sections 3.2–3.3 |
| 3 | 2^(36−30) = 64 GiB. The RAM inventory is 8 GiB, but mappings, usable space and access permissions are unknown. | Section 4 |
| 4 | 2^(52−50) = 4 PiB. Last address `0xFFFFFFFFFFFFF` (13 hex digits). | Section 3 |
| 5 | Nine × four = 36 bytes. Register width does not change base instruction width. | Section 2 |
| 6 | Sum = 2^32 + 1. RV32I x8 = `0x00000001`; RV64I x8 = `0x0000000100000001`. The arithmetic is modulo the register width. | Section 2.2 |
| 7 | `lw`: `0xFFFFFFFF80000000`; `lwu`: `0x0000000080000000`. Both read 32 bits but extend differently. | Section 2.2 |
| 8 | 2^18 × 4 = 2^20 bytes = 1 MiB; 2^18 × 8 = 2^21 bytes = 2 MiB. Difference 1 MiB. Object overhead, other data and allocator behavior are excluded. | Section 5 |
| 9 | Potentially native but not established. Check required CPU features, ABI, executable format, loader and libraries, then actual authorized application behavior. | Section 6 |
| 10 | No. Hardware support for the execution state, OS/ABI and runtime/libraries are necessary; these are unknown. | Section 6.3 |
| 11 | No. Obtain an appropriate target platform wheel or authorized compatible rebuild; check the Python and ABI tags, platform policy, dependencies and supported features. | Section 7 |
| 12 | Renaming metadata does not translate the embedded instructions. Obtain/build an x86-64 variant or use documented supported emulation covering the workload. | Section 7 |

For mistakes, record your original answer and the reason for the mismatch in the learning notebook. Reattempt with fresh numbers or a changed compatibility requirement; do not merely copy the answer key.

## 11. Lesson mastery gate

Complete the following four tasks with the answer key closed. This gate is for lesson 16 only; the later module review requires separate practical evidence and summative assessment. A correct average cannot compensate for a failed required competency.

**Task A — two fresh address ranges.** In a complete byte-address model, calculate the capacity and final address of (a) an 18-bit space, expressing capacity in KiB, and (b) a 44-bit space, expressing capacity in TiB. Explain why neither calculation determines installed RAM.

**Task B — separate widths.** A supplied RV64I platform uses a 64-bit integer register and the LP64 ABI. A particular base ADD instruction is 32 bits. A program stores a 32-bit integer and a pointer. Identify the register, instruction, integer object and pointer widths. Explain why the virtual-address range and floating-point precision cannot be inferred from those four numbers alone.

**Task C — compatibility matrix.** Without consulting section 6, classify all five required cases below. For each, give the provisional decision and at least one important requirement to verify:

| Case | Candidate | Your decision and checks |
|---|---|---|
| C1 | Linux x86-64 executable → Linux x86-64 host, dependencies unknown | ___ |
| C2 | Linux x86-64 executable → Linux arm64 host | ___ |
| C3 | 32-bit x86 executable → x86-64 host | ___ |
| C4 | RV32I teaching instructions → RV64I real platform | ___ |
| C5 | Linux arm64 container → x86-64 host | ___ |

**Task D — explain the engineering decision.** Draw the layered compatibility sequence from memory. Given a 64-bit Arm cloud machine and a native x86-64 inference dependency, explain why width alone is insufficient, name a compatible rebuild or supported translation path, and describe which additional software and accelerator checks would remain. Distinguish a derived compatibility assessment from an actual observation.

### 11.1 Mastery key

- A: 2^18 = 262,144 bytes = 256 KiB, final address `0x3FFFF`; 2^44 = 17,592,186,044,416 bytes = 16 TiB, final address `0xFFFFFFFFFFF`. Address bits describe representable locations; installed memory requires separate evidence.
- B: 64-bit register; 32-bit base instruction; 32-bit integer object; 64-bit pointer in LP64. Virtual-address implementation and mappings require hardware/OS facts; floating-point representation is determined independently.
- C1: potentially native, not guaranteed; verify dependencies, extensions and ABI. C2: not native; supported translation or compatible rebuild required. C3: conditional on execution mode, OS and libraries. C4: no direct compatibility inference from width; verify supported modes, features and environment. C5: conditional on appropriate image variant or supported emulation; check platform selection and dependencies.
- D: ISA/mode/extensions → hardware → OS/ABI/format/dependencies → compatible alternative if needed → authorized verification. Native A64 library/build or supported translation may be considered, but interpreter ABI, OS, required libraries, device/driver/runtime and workload validation still matter. Any missing requirement must be marked U, and no execution can be claimed without evidence.

| Competency | Score 2 requires | Your score (0/1/2) |
|---|---|---|
| Address mathematics | Both fresh capacities and last addresses correct, with units and RAM limitation | ___ |
| Width distinctions | All four widths correct and address/precision explanation correct | ___ |
| Compatibility reasoning | All five decisions and required checks independently correct | ___ |
| Engineering explanation | Correct layered diagram, proposed supported path, explicit unknowns and evidence distinction | ___ |

Proceed to laboratory preparation only when every row is 2, the required notebook entry is complete, and safety/evidence integrity are intact. If a row is 0 or 1, review the linked concept, use different numbers or scenarios, and retest. No learner score is pre-filled. The optional read-only inspection may be marked U if unavailable; it does not replace mandatory simulator evidence in later files.

## 12. Learning notebook and downstream handoff

In [learning-notes.md](learning-notes.md), complete the lesson 16 entry with your own definition of width and compatibility, an annotated decision diagram, the 20-bit capacity calculation, a counterexample to equal-width native compatibility, your independent work, and corrections with retest results. Keep supplied values (S), derived calculations (D), actual observations (O) and unknowns (U with reason) distinguishable. A source fact and a hypothetical model assumption are different kinds of information. Do not paste the key as independent evidence.

The final theory lesson ties together the module's preceding work: integer and address representations, ISA versus microarchitecture, instruction encodings, and architecture family distinctions. Subsequent modules develop address translation, OS processes and runtime behavior; later infrastructure and DevOps studies cover containers and architecture-aware deployment. This knowledge supports selecting cloud instances, native dependencies and model-serving artifacts but does not replace application benchmarking, security review or deployment testing.

**Next study step:** [Labs/README.md](Labs/README.md). It introduces the approved simulator environment and practical evidence requirements. The lab file is a planned curriculum entry; a link does not establish that it has already been developed. Complete the lab readiness checks before attempting the guided instruction trace. Do not advance to the next module solely because all theory lessons have been read.
