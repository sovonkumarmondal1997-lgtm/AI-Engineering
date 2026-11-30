# 01 — Stored-Program Concept and Von Neumann and Harvard Architectures

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Lesson:** `01-stored-program-concept-and-von-neumann-harvard-architectures.md`  
**Depth:** Master now — stored programs and classic memory organizations; introductory — modified Harvard organization and cache paths.  
**Instructional version:** 1.0

## 1. Introduction: how does a computer know what to do?

Imagine a calculator with two inputs and an addition circuit. You enter 7 and 2, select addition, and obtain 9. To perform a different operation, you must select it yourself. A general-purpose computer needs a mechanism that selects operations automatically, remembers intermediate results and proceeds through a sequence of operations.

The **stored-program concept** solves this problem by representing instructions as encoded values and holding them in memory accessible to the processor. The CPU (Central Processing Unit) fetches instructions, interprets them, performs the specified actions and determines which instruction to execute next.

The same hardware can therefore run different compatible programs without being physically rewired for every task. This is fundamental to running a Python interpreter, a database server or an AI application on a general-purpose computer. The CPU still has a defined set of supported operations; storing an arbitrary sequence of bits does not create a new hardware instruction.

This lesson builds the bridge between the manually controlled digital datapath in module 03 and the instruction-controlled processor studied throughout module 04.

## 2. Prerequisites and readiness

| Upstream module | Knowledge to retrieve |
|---|---|
| `00-Stage-0-Overview/` | Safe practical work, independent practice and evidence integrity. |
| `01-Computer-Systems-and-Digital-Literacy/` | CPU, RAM, persistent storage, and input–processing–output–storage. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes, hexadecimal notation and byte addresses. |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Multiplexer, ALU, register, control signal and clocked state update. |

Complete the readiness diagnostic in [README.md](README.md) before relevant work. In particular, do not proceed with instruction tracing if you cannot distinguish a combinational ALU result from a stored register value.

### 2.1 Retrieval practice

Answer from memory before reading the short checks below:

1. What is the difference between a CPU, ordinary RAM and an SSD?
2. What is the decimal value of `0x08`? How many bits make one byte?
3. What does an ALU do? What does a register do?
4. If the write enable of a clocked register is disabled, what happens at the active clock edge, assuming no reset?
5. Why is a predicted result not evidence of a simulator run?

**Checks:** CPU executes instructions; ordinary RAM holds working information and is volatile; an SSD retains information without normal operating power. `0x08` is 8; one byte is eight bits. The ALU computes; a register retains state. With write enable disabled the register holds its prior value. A prediction needs a separate actual run before it can be compared with an observation.

Record gaps in [learning-notes.md](learning-notes.md) and revisit the relevant upstream lesson before continuing. No assembly programming, calculus, hardware construction, privileged system access or paid compute is needed here.

## 3. Learning objectives

By the end of this lesson, you should independently be able to:

- Explain why stored instructions enable a CPU to execute different programs.
- Distinguish instructions, operands, memory addresses and stored values.
- Identify the program counter, decoder, register file, ALU and next-PC mechanism in a simple CPU.
- Explain how a CPU fetches and performs a sequence of instructions at a functional level.
- Draw classic Von Neumann and classic Harvard organizations and label instruction-fetch and data-load paths.
- Explain contention in a classic shared-path model and the conditional benefits of separate paths.
- Explain why separate instruction and data caches do not, by themselves, imply distinct architectural address spaces.
- Predict the register and program-counter changes of a short RV32I instruction sequence and solve a fresh variant.

## 4. From a manually selected operation to a stored program

### 4.1 The manually controlled datapath

A **datapath** is a collection of components that move, store and transform values. A simple educational datapath contains input registers, an ALU (Arithmetic Logic Unit), a multiplexer (a circuit selecting one of several inputs), and an output register. Control signals tell these components what to do.

```text
Manual operation selection
          |
          v
     Control signals
          |
          v
Inputs -> Datapath (registers, mux, ALU) -> Result
```

The hardware can perform several defined operations, but it still needs a sequence of control decisions. If someone manually selects ADD, then changes the input, then selects another operation, the human is supplying that sequence.

### 4.2 Representing the operation as an instruction

An **instruction** is an encoded request for an operation supported by the processor. Its encoding may identify the operation, the locations of input values and the destination of a result. The actual layout depends on the instruction set.

For example, the readable instruction `addi x6,x0,7` requests an integer addition of the contents of register `x0` and the constant 7, with the result placed in register `x6`. This notation is assembly language, not the binary pattern stored for execution. Detailed encoding is covered in lesson 05.

A **program** is an organized collection of instructions and associated information intended to perform a task. Not every stored instruction necessarily executes: control flow may skip instructions, repeat them or select another path.

### 4.3 Adding instruction memory and sequencing

To move from manual operation selection to stored-program execution, introduce:

| Component | Role in the teaching model |
|---|---|
| Instruction storage | Holds encoded instructions that can be fetched. |
| Program counter (PC) | Holds the address of the current instruction in the functional RV32I model. |
| Instruction decoder | Interprets instruction fields and produces appropriate control information. |
| Register file | Holds a collection of CPU registers, including values used as operands and destinations. |
| ALU | Carries out supported arithmetic and logical operations. |
| Data-memory interface | Provides access to stored data when an instruction requires it. |
| Next-PC logic | Selects the address of the next instruction. |

```text
                       encoded instruction
 PC -- address --> Instruction storage --------> Decoder/control
 ^                                                  |
 |                                                  | control
 |                                                  v
 |                                      Registers <-> ALU
 |                                           |
 |                                           v
 |                                     Data interface
 |                                           |
 |                                           v
 |                                       Data storage
 |
 +-------------- Next-PC logic
```

This is a functional component diagram. The instruction and data storage labels identify roles, not necessarily separate physical devices or address spaces. The lines do not specify real electrical wiring or the number of clock cycles. Lesson 02 will expand the datapath and control connections.

A fixed decoder interprets supported instruction encodings. Different stored instruction sequences cause different control decisions and thus different computations using the same hardware.

## 5. Instructions, data and memory addresses

### 5.1 What is stored in memory?

Both machine instructions and ordinary digital data are represented as bits. What they mean depends on how the system uses them.

| Term | Meaning | Example |
|---|---|---|
| Instruction | Encoded processor operation. | Machine-code representation of an integer addition. |
| Data | A value used or produced by computation. | The number 7, text bytes or a model weight. |
| Operand | A value or source of a value on which an instruction operates. | Register value 7, constant 2. |
| Address | Identifier of a location in an address space. | `0x10000000`. |
| Stored value | Contents at a location. | `0x00000007`. |

Consider the eight bits `01000001`. As an unsigned integer they represent 65; as a single ASCII character they represent `A`. The bits do not change. Their interpretation changes. Similarly, a processor interpreting appropriately sized and valid instruction bits uses instruction-set rules instead of treating the bits merely as a number.

Not all byte patterns are valid instructions. Not all memory locations are executable. In a general-purpose operating system, memory permissions and other architectural checks may restrict instruction fetching. These mechanisms are deferred to the relevant operating-system modules.

### 5.2 Memory addresses are not values

The address is like a numbered slot, whereas the stored value is the information in that slot. An address and a stored value can be written using identical hexadecimal notation, but their roles remain different.

In this module's RV32I examples, memory is byte-addressed: successive byte locations differ in address by 1. Four consecutive bytes hold one base RV32I instruction. An instruction starting at byte address `0x00000000` occupies addresses 0, 1, 2 and 3. The next sequential four-byte instruction starts at `0x00000004`.

A unified address space may contain separate regions for code and data. The following is an illustrative layout, not a mandatory simulator or operating-system memory map:

```text
One illustrative address space

Address range                 Content
0x00000000 - 0x00000003       Instruction A
0x00000004 - 0x00000007       Instruction B
          ...                 Other mapped or unmapped regions
0x10000000 - 0x10000003       Data word (example value: 7)
```

Separate regions in one address space do not imply separate instruction and data address spaces. An address space is the set of address identifiers and their interpretation, not a count of physical memory chips.

### 5.3 Memory is not necessarily disk

In a typical general-purpose computer, executable information originates from persistent storage and becomes available to the CPU through its memory system when a program runs. The CPU ordinarily fetches instructions through that memory system, not by treating an SSD file as a CPU register. Some embedded processors execute instructions directly from appropriately mapped nonvolatile program memory. Therefore, neither 'all instructions must be copied into RAM' nor 'the CPU always executes directly from disk' is a universal rule.

Detailed boot, program loading, virtual memory and storage behavior belong to later modules.

## 6. The functional instruction-execution loop

Use the following simplified sequence:

```text
  Current PC
      |
      v
  Fetch encoded instruction
      |
      v
  Decode instruction
      |
      v
  Obtain operands and perform action
      |
      v
  Update relevant architectural state
      |
      v
  Select/update next PC
      |
      +------------------> Repeat for next instruction
```

1. **Fetch:** use the current PC to request the encoded instruction.
2. **Decode:** determine what operation and operands the encoding specifies.
3. **Perform action:** compute a result, access data memory or determine a control-flow decision as required.
4. **Update state:** write the appropriate register or memory result, if any. Not all instructions write both; some write neither.
5. **Next PC:** choose the next sequential address or an alternative address according to the instruction.

These steps describe functional responsibilities. They are not necessarily separate cycles or a universal pipeline. Modern processors can overlap work internally while still producing the architectural effects required by their instruction set.

In a sequential RV32I-only example with no compressed instructions or control transfer:

`next PC = current PC + 4 bytes`

The PC contains a byte address, not an instruction number. Adding four advances by four byte addresses. A branch or jump can select a different address; later lessons develop that mechanism.

## 7. Classic Von Neumann architecture

### 7.1 Definition and organization

A classic Von Neumann organization uses a common memory for program instructions and data. In the simplest textbook implementation, instruction fetches and data accesses share a memory-access path. The stored-program idea and this particular shared organization are related but not synonymous: other memory organizations can also support stored programs.

The diagram below reproduces the classic unified model in the module roadmap.

```text
Classic unified model
 [CPU: PC, control, ALU, registers]
                ^
                |
                v
 [Memory: instructions + data]
```

The bidirectional connection represents the shared access interface at a high level, not the direction of every address or control wire. The CPU sends an address and request; the memory returns an instruction or data for a read. For a data write, the CPU provides the data and appropriate controls.

### 7.2 Instruction fetch versus data load

```text
Instruction fetch:
 CPU (PC/address) -- request --> Shared memory
 CPU (instruction) <-- bits ---- Shared memory

Data load:
 CPU (data address) -- request --> Shared memory
 CPU (loaded value) <-- bits ---- Shared memory
```

The same memory interface serves both transactions in this simplified model. The CPU uses different internal destinations for the results: fetched instructions go toward instruction interpretation; loaded data can go into a register as specified by the instruction.

### 7.3 The shared-path bottleneck

A bottleneck is a resource that limits the rate at which work can progress. Suppose a shared path supports only one memory transfer at a time. If an instruction fetch and a data load are ready at the same instant, one must wait for that path to become available.

```text
Pending requests:   fetch I     load D
                       \         /
                        Shared interface
                         (one at a time)
```

This is the classic structural contention often associated with the Von Neumann bottleneck. Real limitations also depend on memory latency, bandwidth, caches, interconnects and workload. A unified address space alone does not require all accesses to be serialized.

**Benefits:** one logical memory organization can flexibly accommodate code and data; the basic design is conceptually straightforward.

**Limitations:** a single shared path can become contested; access to slow or bandwidth-constrained memory can delay computation. These are conditional implementation limitations rather than a universal performance ranking.

## 8. Classic Harvard architecture

### 8.1 Definition and organization

A classic Harvard organization separates instruction memory and data memory, with separate address spaces and access paths. The processor still runs stored instructions, but it obtains them through a different interface from ordinary data accesses.

The diagram below reproduces the separated model in the module roadmap.

```text
Classic separated model
 [Instruction memory]
       ^  |  instruction path
       |  v
 [CPU: PC, control, ALU, registers]
       ^  |  data path
       |  v
 [Data memory]
```

There is **one CPU**, not two. The PC is used for instruction fetching; a data access uses a data address through the data interface. In a strict separate-space model, an instruction address and a data address with the same numerical value can identify different locations. A particular implementation may restrict or provide special means to access program storage as data; do not assume these features exist in the pure teaching model.

### 8.2 Independent paths

```text
 CPU (instruction request) <----> Instruction memory
 CPU (data request)        <----> Data memory
```

Independent interfaces may allow instruction and data transfers to overlap if the processor and memory resources support them. Separate buses can have different widths, memory technologies and access characteristics. For example, embedded controllers may use nonvolatile program storage and writable data RAM with distinct interfaces.

**Benefits:** potential concurrent instruction/data access, reduced contention between these access classes and independent design choices for each memory path.

**Limitations:** additional interfaces and control complexity; in a strict separate-memory design, unused capacity in one space is not automatically available to the other. Code-as-data operations may require special mechanisms or may be restricted.

Separate paths do not guarantee that every operation overlaps or that a Harvard processor is always faster than a unified-memory processor.

## 9. Modified Harvard organization and modern processors

### 9.1 Why combine the ideas?

Modern processors often need fast instruction delivery and fast data access while retaining a convenient unified software-visible address space. A common arrangement uses distinct first-level instruction and data caches with shared lower-level memory resources.

A **cache** is relatively small, fast storage holding copies of information to reduce the need to access slower levels. `L1` means the first cache level near the processor. An instruction cache (I-cache) serves instruction fetches; a data cache (D-cache) serves data accesses.

```text
             CPU core
             /      \
   Instruction      Data
      path           path
        |              |
   [L1 I-cache]   [L1 D-cache]
        |              |
        +-------+------+
                |
       Shared lower-level memory
                |
            Main memory

Illustrative organization; one unified software-visible address space
```

This is one common form of modified Harvard organization, not a universal layout. The term also covers other hybrids, including some embedded devices with distinct program and data paths and limited access between spaces.

### 9.2 Separate the architectural and physical questions

Ask two independent questions when classifying a system:

1. Do instruction and data addresses belong to one software-visible address space or to separate spaces?
2. Which physical resources or interfaces serve instruction fetches and data accesses, and where are resources shared?

A processor may expose one address space while using separate L1 caches and access paths. A cache diagram alone cannot answer the first question. Conversely, one address space does not prove the presence of a single bus or a single memory chip.

Caching, cache misses, coherence, permissions and memory hierarchy are introduced only for orientation here. Their mechanisms and performance analysis are deferred to modules 05, 09 and 17 as appropriate.

## 10. Comparison and a small reasoning experiment

| Property | Classic Von Neumann (simple model) | Classic Harvard (strict model) | Common modified Harvard example |
|---|---|---|---|
| Instruction/data address organization | Unified | Separate | Unified |
| Access paths near CPU | Shared | Separate | Separate L1 paths |
| Instruction/data storage | Common memory | Distinct memories | Distinct caches, shared backing memory |
| Concurrent instruction/data transfers | Contend if only one transfer is supported | Possible with independent resources | Possible at split levels; lower resources may contend |
| Flexibility | Shared logical storage | Capacity allocated separately | Unified software view with split access resources |
| Design trade-off | Shared-resource contention | Additional interfaces and constraints | More complex hierarchy and coordination |

### 10.1 Illustrative transfer scheduling

Assume two requests are ready at the start of a hypothetical interval: one instruction fetch and one data read. Assume each transfer takes exactly one abstract slot, there are no other dependencies or requests, and both memories are ready. These are made-up teaching assumptions, not a physical CPU benchmark.

```text
Abstract slot         1         2
Shared single path    Fetch     Load

Instruction path      Fetch     --
Separate data path    Load      --
```

In the shared-path example two slots are needed because only one request fits per slot. With two independent paths and the stated assumptions, both can fit in one slot. This demonstrates *potential* overlap, not a guarantee that a specific processor doubles its speed. Actual instruction execution includes other work; paths may share resources elsewhere.

**Check:** If the data request depends on decoding an instruction that has not been fetched, can the two transfers always occur together? No. Independent paths do not eliminate causal dependencies.

## 11. Worked RV32I example: a stored program in action

### 11.1 Technical assumptions and notation

Use RV32I base integer ISA (Instruction Set Architecture) version 2.1. An ISA defines the supported instructions and their software-visible behavior; lesson 04 will distinguish it from microarchitecture.

- `XLEN = 32`: integer registers are 32 bits wide.
- `x0` always reads zero; `x6` and `x7` are ordinary integer registers.
- `P` is the illustrative program entry address; set `P = 0` for this example.
- Each instruction in this base-only example is four bytes. No compressed instructions, branches, exceptions or external events occur in the sequence.
- `addi destination, source, constant` adds the source register value and an encoded immediate constant, placing the low 32 bits of the result into the destination register (except `x0`, which discards writes).
- `0x` indicates hexadecimal; unprefixed example arithmetic uses decimal.
- RV32I does not have a general integer condition-code register. Flags are N/A for this example.

All values below are manually derived expectations (D), not observed simulation outputs. This is a functional trace, not a claim about real cycles.

### 11.2 Initial state and instruction listing

For readability, assume initial `x6 = 0`, `x7 = 0` and `PC = P`. The sequence overwrites `x6` before using it and `x7` before its final observation, so their initial values do not affect the final result. No ordinary data-memory word is read or written by these two instructions.

| Address | Assembly representation | Intended operation |
|---|---|---|
| `0x00000000` | `addi x6,x0,7` | x6 becomes 0 + 7. |
| `0x00000004` | `addi x7,x6,2` | x7 becomes the current x6 + 2. |

The readable text represents machine instructions. The actual memory contains their encoded bytes, not these text characters as executable instructions.

### 11.3 Instruction A, step by step

1. Current PC = `0x00000000`.
2. Fetch the instruction at address 0.
3. Interpret it as `addi x6,x0,7`.
4. Read `x0 = 0`; obtain immediate constant 7 from the instruction.
5. Compute `0 + 7 = 7`.
6. Update `x6` to 7. `x0` remains zero; `x7` retains its previous value.
7. Next PC = `0x00000000 + 0x4 = 0x00000004`.

### 11.4 Instruction B, step by step

1. Current PC = `0x00000004`.
2. Fetch and interpret `addi x7,x6,2`.
3. Read the current `x6 = 7` and immediate constant 2.
4. Compute `7 + 2 = 9`.
5. Update `x7` to 9; `x6` remains 7 and `x0` remains zero.
6. Next PC = `0x00000004 + 0x4 = 0x00000008`.

Stop the teaching trace at this boundary; no instruction at address 8 is specified.

### 11.5 Complete expected state trace

| Step | PC before | Executed instruction | x0 after | x6 after | x7 after | PC after | Data-memory change |
|---|---|---|---:|---:|---:|---|---|
| Initial | N/A | None | 0 | 0 | 0 | `0x00000000` | None |
| 1 | `0x00000000` | `addi x6,x0,7` | 0 | 7 | 0 | `0x00000004` | None |
| 2 | `0x00000004` | `addi x7,x6,2` | 0 | 7 | 9 | `0x00000008` | None |

Final `x6 = 7`, `x7 = 9`, `PC = 8` (decimal), and flags N/A. The second instruction depends on the result of the first. The order of architectural effects matters even if a more complex CPU overlaps internal work.

The program does not need to be stored in the same memory as ordinary data to produce this result. Both classic organizations can execute the same functional sequence if they implement the required instruction behavior and the instructions are available at the specified addresses in the relevant instruction space.

## 12. Guided practice and independent verification

### 12.1 Paper exercise: change the stored program

Change only the first immediate from 7 to 11, keeping the other instruction and assumptions the same.

```text
P+0: addi x6,x0,11
P+4: addi x7,x6,2
```

Before checking the solution, predict both register updates, both PC updates and the final state. Explain why the CPU hardware does not need to be rewired. Write the complete trace on paper or in the learning notebook.

**Verification after attempting:** x6 becomes 11 at the first instruction; x7 becomes 13 at the second. PC advances to P+4 and then P+8; x0 remains zero, no ordinary data-memory location changes, and flags are N/A. The instruction encoding changes, so the same decoder and datapath perform different arithmetic using a different constant.

### 12.2 Diagram exercise

Without copying the diagrams, draw both classic models. In each, label the CPU, instruction storage, data storage, instruction-fetch request/return and data-load request/return. Mark the shared interface in the unified model and the two independent interfaces in the separated model. Explain which resource could contend in the shared single-transfer model.

Then sketch the modified Harvard example with separate L1 caches and shared lower memory. State the assumed unified address space and explain why the cache diagram alone does not prove that assumption.

### 12.3 Independent fresh trace

Use entry address `P = 0x20`, initial `x6 = 19`, `x7 = 4`, and the same RV32I assumptions. The stored instructions are:

```text
P+0: addi x6,x0,5
P+4: addi x7,x6,8
```

Fill in this table before reading the answer key:

| Step | PC before | x6 after | x7 after | PC after | Explanation |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |

Why is the initial x6 value of 19 irrelevant to the final x7 value? Are any ordinary data-memory words accessed? Does the instruction sequence establish the physical cache organization?

### 12.4 Evidence and safety

This lesson requires paper-based prediction and diagramming, not simulator setup or assembly program authoring. The module's guided lab will introduce the Ripes RV32 single-cycle model with optional extensions disabled. Until then, do not install unapproved tools, modify firmware or run unknown executables to inspect instruction behavior.

Use the notebook's evidence classes: S for source-supported information, D for derived or predicted results, O for actual observations with evidence, and U for unknown or unverified items with a reason. Record paper traces as D, not O. If no simulator was run, mark the observation field U — not performed. Keep any learner's original attempt and subsequent correction separately.

## 13. Engineering relevance and downstream handoffs

| Engineering area | Why this foundation matters |
|---|---|
| Software engineering | Distinguishes program source, encoded instructions and runtime data. |
| Backend and distributed systems | Helps distinguish a CPU execution bottleneck from memory or external I/O bottlenecks. |
| Data engineering | Provides a foundation for reasoning about access to large working datasets and instruction/data locality. |
| DevOps and platform engineering | Helps explain why deployed executable software must target compatible architectures and environments. |
| ML, deep learning and AI infrastructure | Separates the native instructions running a framework from its model weights, tensors and other data. |

For example, a CPU-based inference service executes native instructions belonging to its runtime and libraries while reading input features and model parameters as data. The fact that model weights are stored in a file does not make them native CPU machine instructions. An accelerator may use a different execution mechanism; that topic belongs to module 16.

Module 05 (`05-Memory-Architecture-and-Hierarchy/`) develops locality, caches and memory organization. Module 17 revisits quantitative system performance measurement and troubleshooting. This lesson introduces reasoning vocabulary, not actual performance diagnosis or optimization. Never choose hardware on the basis of these three architecture labels alone.

## 14. Common mistakes and corrections

| Misconception | Correct reasoning |
|---|---|
| A stored program must use a Von Neumann architecture. | Both classic unified and classic separated organizations can implement stored-program execution. |
| All bytes in memory are executable instructions. | Interpretation, valid encodings and access permissions matter. |
| RAM and persistent storage are the same. | They serve different roles; ordinary RAM loses contents without power. |
| Code and data occupy different regions, so the CPU is Harvard. | Different regions can exist within one address space. |
| Separate L1 caches prove distinct ISA address spaces. | Physical cache paths and architectural address organization are different questions. |
| A Harvard CPU must be twice as fast. | Overlap depends on dependencies, memory behavior and implementation. |
| The PC is an instruction count. | In the RV32I examples it is a byte address. |
| Every instruction advances PC by exactly four bytes. | Only the stated sequential, base-only RV32I example has that rule; control transfers and other encodings differ. |
| Every functional stage consumes one clock cycle. | Functional stages are not a universal timing model. |
| A hand-computed trace is an observed simulator result. | It is a derived prediction until independently observed. |

## 15. Knowledge assessment

Attempt these without the lesson text. Explain your reasoning, not just the final answer.

1. What changes when you replace manual control selection with stored instructions?
2. Why can one CPU execute multiple different compatible programs without rewiring?
3. Distinguish the PC, decoder, ALU and register file.
4. Explain the difference between an instruction and data even though both are bits.
5. Draw the two classic models with both instruction-fetch and data-load arrows.
6. Under what assumption does a shared memory path serialize two requests? Why might separate paths help?
7. A CPU has separate I- and D-caches and shared main memory. What additional fact is needed before asserting one or two architectural address spaces?
8. Starting at PC `0x40`, execute two sequential four-byte instructions. What are the PC values before each and after the second? State the assumptions.
9. Complete the independent fresh trace in §12.3.
10. Explain the difference between a predicted trace and observed evidence; why are no real CPU cycles claimed here?

### 15.1 Answer key (open only after attempting)

1. A memory stores encoded operations; PC and next-PC logic sequence them; decoder generates controls automatically.
2. The stored instruction sequence changes while the compatible execution hardware stays the same.
3. PC identifies instruction address; decoder interprets encoding; ALU computes; register file retains CPU values.
4. Context and instruction-set rules determine meaning; bits do not intrinsically carry a universal code/data label.
5. Check your drawings against §§7–8, including request and return arrows, shared path versus independent interfaces, and one CPU per model.
6. If the shared path permits only one transfer at a time, simultaneous pending requests contend. Independent resources may permit overlap if requests and dependencies allow.
7. Establish whether instruction and data addresses are interpreted within a common software-visible address space or distinct spaces; cache topology alone is insufficient.
8. `0x40`, `0x44`, `0x48`. Assume sequential RV32I base-only instructions with no control transfers or intervening exceptions.
9. Step 1: PC before `0x20`, x6=5, x7=4, PC after `0x24`. Step 2: PC before `0x24`, x6=5, x7=13, PC after `0x28`. The first instruction overwrites x6 before the second reads it. No ordinary data-memory word is accessed. The trace does not specify cache topology.
10. A derived trace uses the stated model and arithmetic; an observed trace requires an actual run and recorded evidence. No physical timing model or measured clock data was used.

## 16. Mastery gate and remediation

Use the module's 0/1/2 scale: 0 = cannot explain or perform; 1 = requires guidance; 2 = independently correct with reasoning. Pending means not yet assessed. A score of 2 is earned by demonstrated performance, not by reading the key.

| Required competency | Independent evidence for score 2 | Remediation if not met |
|---|---|---|
| Stored-program explanation | Explain manual versus automatic control and why compatible programs can change without rewiring. | Redraw §4 and explain each component. |
| Classic architecture diagrams | Draw both correctly with instruction fetch and load arrows, one CPU and correct memory paths. | Repeat §12.2 from a blank sheet. |
| Contention reasoning | Identify the shared resource and explain the conditions for potential overlap without universal speed claims. | Reattempt the two-request example with a dependency. |
| RV32I trace | Correct original and 11-immediate variant traces; independently solve the fresh trace with all PC/register updates correct. | Revisit byte addresses, register retention and §11; retest with new values. |
| Modified Harvard reasoning | Explain why split L1 caches alone cannot establish separate ISA address spaces. | Separate the two questions in §9.2 and provide a counterexample. |
| Evidence integrity | Distinguish D from O and record unknowns and corrections honestly. | Correct the evidence label; repeat the exercise independently. |

Complete all required competencies at 2 before treating the lesson as mastered. Do not compensate for a failed competency with an average score. Safety and evidence-integrity vetoes remain in force. If remediation is needed, have a mentor or another independent check supply new examples with changed constants and entry addresses; do not simply repeat memorized answers.

### 16.1 Notebook completion checklist

- [ ] Definition of stored-program execution in my own words.
- [ ] Both classic architecture drawings and modified Harvard sketch with labelled paths.
- [ ] Original and variant trace calculations with PC in hexadecimal and register values clearly labelled.
- [ ] Independent fresh problem attempted before checking the answer.
- [ ] One counterexample to a misleading architecture classification or speed claim.
- [ ] Correction and fresh retest recorded for each error.
- [ ] Evidence class and source identification fields completed as applicable in the learning notebook; no invented observations.
- [ ] One downstream engineering application and one deferred topic recorded.
- [ ] Mastery result recorded only after independent verification.

## 17. Summary and next lesson

Stored-program execution means encoded instructions are held in memory and interpreted by the CPU to direct computation. The PC provides sequencing, the decoder selects operations and the datapath acts on values. Classic Von Neumann uses common instruction/data memory; classic Harvard separates instruction and data memories and paths. Modified Harvard designs can combine independent instruction/data access resources with a unified address space. Physical access organization and software-visible address organization must not be confused.

The key practical result is the ability to explain and draw these models and independently trace a tiny sequence of instructions under explicitly stated assumptions.

Update [learning-notes.md](learning-notes.md) with your own explanation and evidence. After meeting the gate, the next scheduled lesson is [02-cpu-datapath-control-unit-and-alu.md](02-cpu-datapath-control-unit-and-alu.md), which develops the component connections and control decisions that turn stored instruction encodings into computations. Continue only on explicit instruction.
