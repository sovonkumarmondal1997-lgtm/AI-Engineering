# 11 — Instruction Pipelining and Hazards

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Depth:** Master the introductory five-stage, in-order pipeline, timing arithmetic and hazard reasoning; defer advanced scheduling, predictor design and benchmarking.

## 1. Introduction and learning objectives

In lesson 08, you separated instruction execution into five functional responsibilities. In lesson 10, you learned that execution time depends on the number of completed instructions, the cycles they consume and the clock period. Now combine these ideas: a processor can overlap the execution of different instructions rather than waiting for each instruction to finish all of its work before starting the next.

**Instruction pipelining** is an implementation technique that divides instruction processing into stages, separated by storage elements, so that different instructions can occupy different stages during the same clock cycle. The goal is to increase the rate at which instructions complete, while preserving the architectural behavior specified by the ISA.

For a beginner, imagine a production line with five stations. A first item passes through all five stations. While it occupies station two, station one can begin the next item. Eventually, under ideal conditions, one item leaves the line per station interval. Each item still needs to pass through its stations. The analogy is limited: CPU instructions can depend on earlier instructions, use different hardware resources, or change which instruction should enter the pipeline next.

### 1.1 Outcomes

By the end of this lesson, independently:

- Explain stage overlap, pipeline registers, latency, throughput, fill and drain.
- Draw the five-stage IF–ID–EX–MEM–WB teaching pipeline and track an instruction's data and controls.
- Calculate ideal cycles, finite-window CPI, IPC, elapsed time and speedup under explicit assumptions.
- Distinguish a dependency from a hazard and classify structural, data and control hazards.
- Explain why forwarding can resolve many RAW hazards but cannot eliminate the assumed immediate load-use stall.
- Annotate stalls, bubbles, resource conflicts, forwarding and branch flushing in timing diagrams.
- Explain how an invalidated wrong-path instruction is prevented from changing architectural state.
- Compare predicted architectural results across correct single-cycle and pipelined implementations without inferring physical hardware timing from the simulator.

### 1.2 Prerequisites and readiness

Retrieve knowledge from module `03-Digital-Logic-and-Computer-Building-Blocks/` (combinational logic, registers, clock edges and enables), lessons 02–03 (datapath and state), 06–08 (operands, branches and functional stages), and 10 (clock period, CPI and IPC).

Attempt these retrieval questions first. Cover the answer column until finished.

| Question | Expected answer / remediation |
|---|---|
| What is a combinational ALU output? | A calculated signal, not necessarily a committed register value. Revisit 02. |
| What does a clocked register do with write enable disabled? | Holds its previous value, absent reset. Revisit module 03. |
| In RV32I, what does `lw x6,0(x5)` read? | A 32-bit word at the byte address in x5; it writes x6. Revisit 06–07. |
| If a `beq` at PC `0x20` is not taken, what is its next PC in this base-only fixture? | `0x24`. Revisit 06–08. |
| If 12 instructions complete over 18 cycles, what are CPI and IPC? | CPI=1.5; IPC=2/3. Revisit 10. |
| Is a functional instruction stage necessarily one cycle on every CPU? | No. Stage boundaries and clock timing are implementation choices. Revisit 08. |

Remediate each missed question with a different example before proceeding. In particular, distinguish signals from stored state and counts of instructions from counts of cycles.

### 1.3 Scope and model contract

- **M (master now):** five-stage schedules, ideal timing, structural/RAW/control hazards, forwarding, stall, bubble and flush, architectural correctness and measurement boundaries.
- **I (introductory):** clock period trade-offs, WAR/WAW name dependencies, prediction and recovery intuition, memory latency effects.
- **D (defer):** predictor algorithms and speculation details to 12; multiple issue, renaming and out-of-order execution to 13; cores and threads to 14; caches and memory hierarchy to module 05; quantitative profiling and benchmarks to module 17. No HDL, hardware modification, unsafe experiments or host-native assembly execution.

We use RV32I base integer ISA v2.1: XLEN=32, `x0` fixed at zero, base instructions four bytes, `PC` denotes the byte address of an architectural instruction, sequential successor `PC+4`, aligned little-endian synthetic data words. No general integer condition flags: record N/A. Ripes RV32 single-cycle is the required functional baseline elsewhere in this module; the full RV32 five-stage model with hazard handling is an optional comparison here. Disable optional extensions. All paper timing diagrams are hypothetical teaching schedules, not observations of Ripes or commercial silicon.

## 2. From serial processing to stage overlap

### 2.1 Compare three organizations

| Organization | What happens to successive instructions? | Timing caution |
|---|---|---|
| Single-cycle teaching processor | One instruction's required combinational work completes between successive state-update edges. | One long period must accommodate the worst supported path. |
| Sequential multicycle teaching processor | One instruction is split into several clocked steps; the next begins after completion. | Different instruction types may take different numbers of steps. |
| Pipelined teaching processor | Several instructions occupy different clocked stages concurrently. | Dependencies, resources and control flow can interrupt the ideal overlap. |

All three can implement the same ISA. The number of internal steps does not change what `add x8,x6,x7` means. A compatible implementation must produce the same permitted architectural effects given equivalent initial state and environment.

A **stage** is a region of work in the implementation. A **cycle** is one period of the clock. Here each of five stages has one cycle under the ideal model; this mapping is not an architectural rule. A five-stage pipeline is not five cores, nor does it imply five completed instructions each cycle. Our model starts at most one new instruction per cycle and completes at most one per cycle.

### 2.2 Stage functions and carried values

| Stage | Responsibility | Typical information produced or carried forward |
|---|---|---|
| IF — instruction fetch | Use fetch address to obtain instruction; form sequential candidate PC. | Instruction bits, its own PC and PC+4. |
| ID — decode/register read | Interpret instruction fields, read source registers and prepare immediate/control information. | Source values and register IDs, destination ID, immediate, instruction PC, controls. |
| EX — execute | ALU operation, effective address or branch comparison/target computation. | ALU result or address, selected store data, controls, branch decision. |
| MEM — data memory | Read or write a word if the instruction requires it; otherwise pass relevant information onward. | Loaded value or earlier ALU result, destination ID, register-write control. |
| WB — writeback | Select the result and update destination register if authorized. | Completion for our schedule; no destination update for a branch/store. |

These are responsibilities rather than universal physical blocks. In particular, a store can change memory in MEM, while we count its completion after its final scheduled stage for the paper timing model. An actual processor can account for retirement differently. WB is not an unconditional write and a MEM slot does not imply a data-memory request. Each instruction carries its own address; a single fetch PC displayed by a simulator need not identify the instruction currently in EX or WB.

### 2.3 Pipeline registers

A pipeline register is clocked storage between adjacent stages. Without it, a later stage would not have a stable copy of the preceding stage's output while that earlier stage starts processing another instruction.

```text
                 one instruction's forward direction
fetch PC -> [ IF ] -> |IF/ID| -> [ ID ] -> |ID/EX| -> [ EX ]
                                                         |
                                                         v
register file <- [ WB ] <- |MEM/WB| <- [ MEM ] <- |EX/MEM|

|IF/ID|, |ID/EX|, |EX/MEM|, |MEM/WB| = clocked boundary storage
Branch redirect and forwarding paths are added separately below.
```

At an active edge, enabled pipeline registers capture the preceding stage's settled outputs. Between edges, combinational logic works on these stable inputs. Different registers can hold data belonging to different instructions. The clock does not execute all the logic instantaneously; signals must settle within the relevant timing budget.

Example: when `lw x6,0(x5)` moves from ID into EX, it needs the value of x5, the immediate zero, its destination ID x6, and controls marking it as a load with register writeback. When it moves into MEM, its effective address and destination information must still be present. Its loaded value later reaches WB. If a younger `add` is now in ID, it must not overwrite those stored fields for the older load.

A convenient conceptual representation of a pipeline entry is:

```text
{ valid, instruction PC, source/destination IDs, operands,
  immediate, intermediate result, memory controls, RegWrite, ... }
```

Different boundaries require different subsets. This is a description of information, not a mandatory RTL record. A valid bit (or equivalent controls) distinguishes real work from empty or invalid work. A bubble must not authorize register writes, memory writes or an architectural completion. A physical implementation may represent invalid work in several ways.

### 2.4 What does each instruction do at each station?

| Instruction | IF/ID | EX | MEM | WB |
|---|---|---|---|---|
| `add x8,x6,x7` | Fetch, decode, read x6/x7 | Add operands | Pass ALU result | Write x8 |
| `addi x8,x6,4` | Fetch, decode, obtain immediate | Add x6 and 4 | Pass ALU result | Write x8 |
| `lw x6,0(x5)` | Fetch, decode, read base | Form address | Read data word | Write x6 |
| `sw x8,8(x5)` | Fetch, decode, read base/value | Form address | Write word | No register write |
| `beq x6,x7,target` | Fetch, decode, obtain operands/offset | Compare and form target | No data access | No register write |

The branch resolves in EX in our illustrative control-hazard example. A real pipeline can resolve it at a different stage. Store-data forwarding and precise exceptions depend on implementation; those details are not needed to master the table. An instruction's architectural state changes must be distinguished from internal register updates.

## 3. Timing diagrams: reading, drawing and calculating

### 3.1 Adopt one explicit timing model

Unless a particular example states otherwise, assume:

1. Five equal-duration stages IF, ID, EX, MEM, WB, separated by pipeline registers.
2. One new instruction at most per cycle; instructions advance in order.
3. Initially empty pipeline and count until the final specified instruction completes WB.
4. Separate instruction and data access resources, no interrupts, cache misses or hazards unless specifically introduced.
5. One-cycle memory stage with a loaded result ready at its end; EX result ready at its end. Forwarding is provided when stated.
6. Branch comparison and redirect resolve at end of EX when the branch example uses that model.
7. Count completion after the final stage for these abstract schedules. No real clock frequency or simulator counter semantics are implied.

A row represents one dynamic instruction, even if two rows correspond to repeated execution of the same static address. A column represents one clock cycle. An empty cell represents that this instruction is not occupying a stage in that cycle, not a hidden completed instruction.

### 3.2 Mandatory ideal four-instruction diagram

```text
Ideal, four independent instructions, no hazards
cycle       1   2   3   4   5   6   7   8
I1          IF  ID  EX  MEM WB
I2              IF  ID  EX  MEM WB
I3                  IF  ID  EX  MEM WB
I4                      IF  ID  EX  MEM WB
```

Read it from left to right and from top to bottom. Cycle 1 contains only I1's fetch. Cycle 4 contains I1 in MEM, I2 in EX, I3 in ID and I4 in IF. Cycle 5 is the first completion (I1 in WB). Cycle 6 completes I2, cycle 7 I3 and cycle 8 I4. The initial period before the first completion is the pipeline **fill**; after the last launch, remaining instructions advance as the pipeline **drains**. These descriptions overlap in short sequences; do not add fill and drain overhead twice.

The same schedule as a stage-occupancy table:

| Cycle | IF | ID | EX | MEM | WB |
|---:|---|---|---|---|---|
| 1 | I1 | — | — | — | — |
| 2 | I2 | I1 | — | — | — |
| 3 | I3 | I2 | I1 | — | — |
| 4 | I4 | I3 | I2 | I1 | — |
| 5 | — | I4 | I3 | I2 | I1 |
| 6 | — | — | I4 | I3 | I2 |
| 7 | — | — | — | I4 | I3 |
| 8 | — | — | — | — | I4 |

An ideal pipeline does not require all five stages to be occupied before the first item can finish. With only four instructions there is no cycle containing five distinct valid instructions. With a sufficiently long stream, a fully occupied pipeline is possible.

### 3.3 Derive the ideal cycle formula

Let `k` be the number of stages and `n` the number of dynamic instructions in the specified interval. Both are positive integers. The first instruction starts at cycle 1 and completes at cycle k. Every additional instruction starts one cycle later and completes one cycle later. The nth instruction starts at n and completes at `n+k−1`.

$$C_{ideal}=k+n-1$$

$$CPI=\frac{k+n-1}{n}=1+\frac{k-1}{n},\qquad IPC=\frac{n}{k+n-1}$$

For k=5, n=4: C=8; CPI=8/4=2; IPC=4/8=0.5. This does not contradict the ideal sustained completion rate of one per cycle once the pipeline is full. CPI here includes the finite run's startup and tail. For n=100, C=104, CPI=1.04 and IPC=100/104≈0.96154. As n grows, this ideal CPI approaches 1 from above. Do not apply the expression to an empty interval (n=0) or to an arbitrary already-filled pipeline window.

| Instructions n | Stages k | Ideal cycles C | CPI | IPC |
|---:|---:|---:|---:|---:|
| 1 | 5 | 5 | 5 | 0.2 |
| 3 | 5 | 7 | 7/3 | 3/7 |
| 4 | 5 | 8 | 2 | 0.5 |
| 10 | 5 | 14 | 1.4 | 5/7 |
| 100 | 5 | 104 | 1.04 | 25/26 |

The formula counts a finite batch from an empty start. If a long measured interval begins with work already in flight or ends before the last new instruction completes, use matched actual cycles and completions instead. Never add or subtract an assumed four cycles to real statistics without knowing their measurement boundaries.

### 3.4 Latency, throughput and speedup

Suppose a sequential multicycle baseline spends five equal-length cycles on each instruction and never overlaps them. Four instructions take 20 cycles. The ideal five-stage pipeline takes 8 cycles. If both periods are the same, speedup is 20/8=2.5×. This comparison is with a stipulated five-cycle sequential machine, not a one-cycle processor with the same period.

For a clock period T, time = C × T. If T=2 ns in both hypothetical machines, sequential time is 40 ns and pipeline time is 16 ns. A single instruction takes 5 × 2 ns=10 ns in either model. Thus the batch completes faster without reducing the first instruction's latency. A pipeline can even increase individual latency due to boundary-register overhead, yet increase throughput.

Now suppose sequential period is 2 ns and pipeline period is 2.5 ns. The same four-instruction example becomes 40 ns versus 20 ns, only 2× speedup. Pipeline latency for one instruction is now 12.5 ns. Cycles alone are insufficient when periods differ.

| Metric | Sequential at 2 ns | Pipeline at 2 ns | Pipeline at 2.5 ns |
|---|---:|---:|---:|
| Four-instruction cycles | 20 | 8 | 8 |
| Batch time | 40 ns | 16 ns | 20 ns |
| One-instruction latency | 10 ns | 10 ns | 12.5 ns |
| Batch instruction throughput | 0.1 instr/ns | 0.25 instr/ns | 0.2 instr/ns |
| Speedup versus sequential | 1× | 2.5× | 2× |

Pipeline depth is a trade-off. Under a simplified timing budget, period must cover the slowest combinational stage plus boundary storage and timing overhead. Five stages do not guarantee a fivefold clock-frequency increase: stage work is rarely perfectly balanced; forwarding muxes, clock distribution and control introduce delay. Deeper staging can increase overhead and the amount of in-flight work to recover after a wrong prediction. Power, area and workload behavior also matter.

## 4. Hazards: why ideal overlap fails

A **dependency** describes a relationship between instructions (or their named resources). A **hazard** is a situation in a particular implementation where starting or advancing work as planned would violate a resource or correctness constraint. Not every dependency causes a stall: a correct bypass path can provide the required value in time. The ISA defines required results; pipeline control chooses how to achieve them.

| Hazard class | Central question | Typical solution |
|---|---|---|
| Structural | Do two operations need an exclusive resource simultaneously? | Stall/arbitrate or provide sufficient separate/ported resources. |
| Data | Will a consumer receive the correct producer value by the time it needs it? | Forward, stall, or (in advanced designs) schedule independent work. |
| Control | Is the next instruction address known and correct? | Wait, predict and redirect/flush on mismatch. |

A correct processor handles hazards automatically. Do not assume software must insert manual delays after every dependent RV32I instruction. A deliberately incomplete educational implementation can omit hazard detection for demonstration, but it is not a correctness baseline.

### 4.1 Structural hazard: resource conflict

Assume a hypothetical unified **single-ported** memory that can serve exactly one instruction fetch or data access in a cycle. An older `lw` reaches MEM in cycle 4 while a younger instruction would like to fetch in IF during the same cycle.

```text
Cycle 4 requests (hypothetical shared single port)
older load, MEM ----> [ one memory access port ] <---- younger IF
                            conflict
```

If the load is granted the port, the fetch is deferred. With enough instruction/data access capacity, these operations can occur concurrently. In the main paper model, we assume separate access resources and therefore do not add this particular conflict. The physical resource may be shared at other memory levels; separate first-level ports or caches do not require separate architectural address spaces (lesson 01).

Example without other hazards: I1 is a load, I2–I4 are independent register arithmetic. Assume I1's MEM owns the shared port in cycle 4 and the only effect is that I4 starts IF one cycle later. I1–I3 complete in cycles 5, 6, 7; I4 completes in 9. The batch is 9 cycles instead of 8. If the structural conflict interacts with other stalls, count the actual schedule rather than double-counting penalties.

## 5. Data hazards and forwarding

### 5.1 Read after write (RAW)

Consider two adjacent instructions:

```asm
add x8,x6,x7
and x9,x8,x7
```

Suppose x6=7, x7=3 and old x8=0. The producer computes x8=10; the consumer must use 10, not the old 0. The correct result is `1010 AND 0011 = 0010`, so x9=2. An implementation that supplies the stale x8 would compute 0 and violate the instruction semantics. This is a true data dependency on x8, called **read after write**. It does not disappear simply because instructions overlap.

When the second instruction reaches ID in cycle 3, the first is in EX. The register file might still contain the old x8. Without a correction, the consumer's EX in cycle 4 would use that old operand. The key timing question is whether the correct value is ready where and when the consumer actually needs it.

### 5.2 Bypass the register-file round trip

Forwarding (also called bypassing) routes a recently computed value directly to a consuming stage before ordinary register writeback is complete. A forwarding mux can select either the operand carried from ID or a newer valid result from an older instruction. The architectural register-file update still occurs according to the implementation's writeback behavior.

```text
                          older ALU result at EX/MEM
                                     |
                                     v
ID/EX operand A -------------> [ select A ] ----+
                                                v
                                            [ ALU ] --> EX/MEM
ID/EX operand B -------------> [ select B ] ----^
                                     ^
                                     |
                           older result at MEM/WB

Conceptual sources: EX/MEM and MEM/WB can feed either operand mux.
Actual select controls depend on matching register IDs and validity.
```

A forwarding unit compares source IDs against older pending destinations and checks that the older instruction actually writes a register and has the required result available. It ignores destinations equal to x0 in this RV32I model, because an instruction targeting x0 cannot create a new x0 value. If more than one valid older instruction writes the same source register, the consumer needs the youngest applicable older writer's value, not simply any match. A load's address is not its loaded data; if the data is not available, the pipeline must wait or otherwise guarantee correctness.

### 5.3 Worked ALU-to-ALU timing (no stall with assumed forwarding)

```text
cycle       1   2   3   4   5   6
add         IF  ID  EX  MEM WB
and             IF  ID  EX  MEM WB
                        ^
                 forwarded ALU value
```

At the end of cycle 3, ADD's value 10 is ready in the EX/MEM boundary. In cycle 4, AND can use the forwarded 10 in its EX. Both instructions still complete normally. C=6, CPI=6/2=3, IPC=1/3 for this short, initially empty two-instruction batch. Forwarding has avoided an additional stall; CPI is not 1 because the measurement includes fill/drain.

Without forwarding, this example would need to wait until the register-file value is safely available. Exactly how many cycles depends on when the register file permits a same-cycle write and read. Do not invent a universal no-forwarding penalty. The requirement is correct operand availability, not a particular number of bubbles.

### 5.4 Load-use timing: a result that arrives too late

Use `lw x6,0(x5)` immediately followed by `add x8,x6,x7`. Assume x5=0x1000, M32[0x1000]=7, x7=3 and initial x6=0. The load computes the effective address in EX in cycle 3, but the loaded word is available only at the end of MEM in cycle 4. If ADD were allowed into EX during cycle 4, it would need that data before the assumed load result is ready. Forwarding the address instead of the loaded value would be wrong.

Mandatory roadmap diagram:

```text
Illustrative load-use hazard, forwarding available, data ready after MEM
cycle       1   2   3   4   5   6   7
lw x6,...   IF  ID  EX  MEM WB
add x8,...      IF  ID  ID* EX  MEM WB
                         ^   ^
                      stall  forwarded load result
```

`ID*` is the dependent instruction held in decode for an extra cycle. EX in cycle 4 contains a bubble. The older load is allowed to advance; freezing the entire pipeline would prevent the needed result from becoming ready. In cycle 5, the consumer enters EX with the forwarded loaded word 7, then computes 10. The result is written in WB, not merely when its ALU signal appears.

| Cycle | Load stage | Dependent ADD stage | Relevant value/control |
|---:|---|---|---|
| 1 | IF | — | Fetch producer. |
| 2 | ID | IF | Decode load, fetch consumer. |
| 3 | EX | ID | Form address; detect pending load-use dependency. |
| 4 | MEM | ID held | Hold younger work; EX bubble; read word 7. |
| 5 | WB | EX | Load result available for forwarding to ADD. |
| 6 | — | MEM | Pass ADD result 10. |
| 7 | — | WB | ADD writes x8=10. |

Without the hazard the two instructions would occupy 6 cycles. Here they occupy 7. C=7, CPI=3.5 and IPC=2/7≈0.285714. No extra architectural instruction has been executed to represent the bubble. For this specific teaching model the ALU-to-ALU case avoids a stall, whereas the immediate load-to-use case requires one. Longer memory latency or different forwarding paths can change the penalty.

### 5.5 Stall, bubble and instruction independence

| Term | Meaning | Key distinction |
|---|---|---|
| Stall | Delay progress of selected work. | A held instruction is not a new instruction each cycle. |
| Bubble | Empty or invalid stage slot. | Does not retire as a real instruction. |
| Forwarding | Deliver available producer result by an alternate datapath. | Does not create data earlier than the producing stage can supply it. |
| Encoded NOP | Real architectural instruction, e.g. `addi x0,x0,0`. | Counts if executed/retired; unlike a bubble. |

For a longer stream, a hazard unit typically holds the fetch PC and IF/ID storage when needed, inserts a bubble into ID/EX and allows older stages to advance. These are conceptual choices; some models implement different buffering and control signals. Do not infer that every stalled stage is empty or that every invalid slot is caused by a data hazard.

An independent operation between a load and its consumer can avoid the immediate load-use stall under the stipulated timing assumptions. Read these supplied sequences; no assembly authoring is required:

```asm
lw x6,0(x5)
addi x12,x0,9
add x8,x6,x7
```

The independent ADDI can use cycle 4 EX while the load is in MEM. The final ADD reaches EX in cycle 5, when the loaded result is available. There are three useful instructions and seven ideal cycles, rather than eight if the independent ADDI were after the load-dependent ADD and that order caused one stall. Both sequences must produce equivalent permitted results before a reordering is considered safe. Never arbitrarily reorder memory operations or control flow. Actual compiler scheduling depends on dependencies, memory ordering and target implementation; it is deferred.

### 5.6 RAW, WAR and WAW — distinguish names from timing

| Relationship | Example | Reasoning |
|---|---|---|
| RAW (true dependence) | `add x8,x6,x7` then `and x9,x8,x7` | Younger instruction needs older result. |
| WAR (anti-dependence) | `add x9,x8,x7` then `addi x8,x0,2` | Older instruction must read old x8 before younger overwrite. |
| WAW (output dependence) | `addi x8,x0,1` then `addi x8,x0,2` | Final x8 must reflect the younger write. |

WAR and WAW are introductory name-dependence concepts, not asserted to be actual hazards in the simple fixed-stage in-order register schedule. Reads and writes occur in program order in that model, so the examples do not require WAR/WAW stalls. Advanced execution that allows operations to complete at differing times needs additional mechanisms, including register renaming where applicable (lesson 13). True RAW relationships cannot be removed merely by renaming a register.

## 6. Control hazards: selecting the correct next instruction

A conditional branch decides between a target address and the fall-through address. If the pipeline continues fetching before this decision is available, some younger operations may not belong to the architectural path. This is a control hazard. Waiting for resolution is one correct option; predicting a path and invalidating wrong-path work when necessary is another.

Assume `beq x6,x7,target` is at P, with target P+12, x6=x7=4. The model predicts sequential fall-through, resolves the condition and target at the end of EX, and redirects the following cycle. The branch is taken, so instructions at P+4 and P+8 must not execute architecturally. The target is P+12, computed from the branch's own PC, not PC+4. No general integer flag register or delay slot is used in RV32I.

```text
cycle            1   2   3   4   5   6   7   8
branch (P)       IF  ID  EX  MEM WB
wrong P+4            IF  ID  X
wrong P+8                IF  X
target P+12                  IF  ID  EX  MEM WB
                         ^
                branch resolves taken at end of 3
```

`X` marks invalidation at the transition into cycle 4, not a further executed stage. The younger wrong-path entries must not reach a state-updating memory write or register write. The valid target starts at cycle 4. If the branch were not taken, sequential work could continue under the assumed model.

For the two correct dynamic instructions (branch and target only), the ideal no-penalty schedule would take 6 cycles; here completion at cycle 8 means two additional cycles. It is the specified recovery timing, not the RV32I ISA, that determines that cost. A store on the wrong path is not allowed to commit a wrong architectural memory value. This does not mean all speculative microarchitectural effects vanish; that distinction is introduced in lesson 12. No side-channel experiments are part of this module.

### 6.1 Count branch penalties without inventing observations

The roadmap stipulates a 100-instruction dynamic baseline in a five-stage model, three non-overlapping misses and a two-cycle cost per miss, with no other stalls. The correct-path dynamic count includes executed branches; it excludes invalidated wrong-path operations.

- Ideal cycles: 100 + 5 − 1 = 104.
- Added cycles: 3 × 2 = 6.
- Total cycles: 110.
- CPI: 110/100 = 1.10; IPC: 100/110 = 10/11.

Generalizing under the stipulated additive, non-overlapping penalty model:

$$C=n+k-1+S$$

Here S denotes the total extra cycles after accounting for overlaps and measurement scope. If separate given penalties are non-overlapping, S is their sum. If a load stall and branch recovery delay occur simultaneously, simply adding their maximum independent costs could be wrong. Draw the timeline or consult defined counter semantics. The formula is not a universal hardware-counter equation. Branch prediction accuracy, direction/target policies and speculative recovery are covered in lesson 12.

## 7. A systematic method for drawing and checking schedules

1. Write the architectural instruction sequence and initial values. Determine which instructions actually execute (especially branches) and which are wrong-path work in the teaching timeline.
2. Write the timing contract: stage count, launch width, clock period (if given), when each result is ready, when consumers require it, branch resolution and memory-port availability.
3. Draw the no-hazard diagonal as a candidate schedule.
4. For each consumer, find the most recent earlier producer of each source. Determine whether register read or forwarding provides the value when needed.
5. Insert only required stalls, represent held instructions explicitly, leave older producers progressing and mark the associated invalid slots.
6. Check shared resource constraints and redirect/flush wrong-path work if applicable. Do not count invalid work as completed architectural instructions.
7. Count from the defined first cycle to the completion of the final specified instruction. Calculate CPI/IPC with the matching dynamic count, and elapsed time only if period is supplied.
8. Independently verify architectural register/memory results. If a timing diagram suggests an incorrect state transition, it must be revised rather than accepted as a faster schedule.

### 7.1 Worked mixed timing example

Read the supplied sequence with x5=B, M32[B]=7, x7=3, x0=0 and other mentioned destinations initially zero:

```asm
lw x6,0(x5)
add x8,x6,x7
and x9,x8,x7
addi x12,x0,1
```

Assume the main teaching model with forwarding. The first pair requires one load-use stall; the ADD-to-AND pair can use EX forwarding without another stall. The ADDI is independent. A consistent schedule is:

```text
cycle     1   2   3   4   5   6   7   8   9
lw        IF  ID  EX  MEM WB
add           IF  ID  ID* EX  MEM WB
and               IF  IF* ID  EX  MEM WB
addi                      IF  ID  EX  MEM WB
```

The younger AND's fetch slot is represented as held/repeated while fetch and decode are blocked; this is not an additional architectural fetch requirement or instruction completion. EX cycle 4 is a bubble. The AND consumes x8 through forwarding in cycle 6. The final ADDI completes in cycle 9. C=9, CPI=9/4=2.25, IPC=4/9. Expected values x6=7, x8=10, x9=2, x12=1; data memory unchanged. At a stipulated 2 ns cycle, elapsed time=18 ns. No measured data or physical timing is implied.

## 8. Guided paper practice

Work on paper before reading solutions. Use the diagrams in sections 3 and 5 as examples, not as copied evidence.

**Task A:** Draw the ideal schedule for three independent instructions in a five-stage pipeline, including fill and drain. Annotate all three WB completion cycles. Calculate CPI and IPC.

**Task B:** Draw the load-use schedule for `lw x6,0(x5)` followed by `add x8,x6,x7`, with x5=0x2000, M32[0x2000]=12 and x7=5. Specify where the loaded value becomes ready and where it is needed. Compare ideal and actual teaching cycles and predict x8.

**Task C:** Classify these cases and give one mitigation each: `add x8,x6,x7` followed by `and x9,x8,x7`; simultaneous IF and MEM access to a single port; unresolved `beq`. Explain why the first pair need not stall under suitable forwarding.

**Task D:** Derive the cycle/time equation from lesson 10 and use it for 50 independent instructions, five stages, and a stipulated 1 ns period. Compare against a sequential five-cycle-per-instruction machine at the same period.

### Guided solutions

A:

```text
cycle   1   2   3   4   5   6   7
I1      IF  ID  EX  MEM WB
I2          IF  ID  EX  MEM WB
I3              IF  ID  EX  MEM WB
```

Completion cycles 5, 6, 7. C=7, CPI=7/3, IPC=3/7.

B: The shape is the roadmap load-use diagram. EA=0x2000; the load returns 12 at end of cycle 4, ADD receives it via forwarding in EX cycle 5, and writes x8=17 in WB cycle 7. Ideal C=6; actual model C=7, one extra cycle. Memory unchanged. No flag register.

C: RAW, mitigated with forwarding when the producer value is available; structural, arbitrate or separate ports; control, wait or predict/flush on mismatch. A dependency does not necessarily force a stall.

D: C=50+4=54 cycles, CPI=54/50=1.08, IPC=25/27≈0.925926; t=54 ns. Sequential C=250, t=250 ns, speedup=250/54=125/27≈4.63×. Both use an artificial common period; a real comparison requires actual periods and identical useful workload boundaries.

## 9. Optional Ripes comparison: same architectural result, different schedule

This activity is optional for the current theory lesson. It is not a replacement for the required single-cycle guided and independent labs or the project. Read the safe setup in [Labs/README.md](Labs/README.md) and [the guided lab](Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md) when developed. Use an authorized educational environment with synthetic data only; do not run RISC-V machine code natively on your host. Use the released Ripes v2.3.0 or later model with required capabilities. UI labels and counter behavior may differ by version. If the proper model or initialization/stop controls are unavailable, record U (unknown/not performed) with reason rather than attempting unsafe alternatives.

### 9.1 Supplied fixture G (unchanged)

```asm
.data
values: .word 7, 3, 0
.text
lw x6, 0(x5)
lw x7, 4(x5)
add x8, x6, x7
and x9, x8, x7
sw x8, 8(x5)
beq x9, x0, skip
addi x10, x8, -1
skip:
lw x11, 8(x5)
stop:
addi x0, x0, 0
```

The stop marker is an ordinary encoded instruction and is **not a halt**. Its presence makes a clear boundary in the supplied listing. In the single-cycle model stop before executing it when PC reaches P+32. A pipelined model has several instructions in flight: the fetch PC reaching the marker does not prove that earlier required instructions have completed.

### 9.2 Before the first run

- Select RV32 single-cycle and disable optional M/C and other offered extensions. Confirm assembly view and four-byte instruction addresses. Read the listing; do not create a new program.
- Find actual entry P and `values` address B from program/data views. Record those for each model; they are not necessarily equal between configurations. The data addresses B, B+4 and B+8 must be aligned synthetic words. Initialize x5=B, x6–x12=0 and verify the data words 7, 3, 0. Record any other initialized registers rather than assuming the whole register file is zero.
- Predict the eight executed offsets and final state before stepping. For the single-cycle baseline, use the guided lab's stop-before-marker rule and its maximum step limit. Capture evidence and reset before changing models.
- Select the full 32-bit five-stage processor with hazard detection and forwarding (not a demonstration lacking hazard handling). Keep extensions disabled, reload fixture, verify fresh initialization and P/B, and compare the actual assembled listing.

### 9.3 Pipeline observation and safe measurement boundary

Use manual **clock stepping**, not unrestricted auto-run. Observe where the second load and dependent ADD are in the stage view. The paper model predicts a load-use hazard because x7 is produced by the second load and consumed by ADD. The exact cycle labels, branch behavior, store-data path and counter definitions may differ. Record a held stage, bubble or equivalent hazard control only if actually visible; do not label a value observed from an expectation alone.

For comparison, identify the eight required correct-path instructions through the last load at P+28. Follow their stage-specific PCs or instruction identities. Stop the pipeline observation when that last required load has completed (x11 updated and corresponding completion confirmed if exposed), before the marker retires or any post-marker instruction has an architectural effect. The marker may already be fetched or present in an earlier stage; this is not the same as execution/retirement. Do not count it in the required eight. Do not use fetch-PC equality as the sole pipeline stop condition. If UI breakpoint behavior halts too early, or if the simulator cannot expose this boundary reliably, record the optional comparison as pending rather than claiming success. For this bounded acyclic fixture set a conservative maximum of 40 manual cycles for the optional observation; stop earlier at the defined boundary or at any unexpected control flow, memory access, configuration change or mismatch. The bound is an activity safety guard, not a predicted performance result.

Expected final architectural results for G (D, from supplied initialization):

| State | Single-cycle expected | Full pipeline expected at equivalent boundary |
|---|---|---|
| x0 | 0 | 0 |
| x5 | actual B | actual B |
| x6, x7 | 7, 3 | 7, 3 |
| x8, x9 | 10, 2 | 10, 2 |
| x10, x11, x12 | 9, 10, 0 | 9, 10, 0 |
| M32[B], M32[B+4], M32[B+8] | 7, 3, 10 | 7, 3, 10 |
| Required correct-path instruction count | 8 | 8 |
| Next architectural instruction after required sequence | P+32 | P+32 (not necessarily displayed fetch PC) |
| General integer flags | N/A | N/A |

Do not assume pipeline CPI=(8+4+1)/8. Other timing details may matter and the actual counter interval may differ. Record cycle and instruction-counter deltas only when they refer to the same defined interval; compute CPI only if the denominator is positive and meaningful. No actual frequency is inferred from animation speed. The goal here is one observed hazard and equivalent final architectural results, not agreement with a universal cycle count.

### 9.4 Evidence record (blank until actual work)

S = supplied input/specification; D = derived prediction; O = actual observation with date/context/evidence; U = unknown with reason. Record actual relative addresses and model separately for each run. Use your own approved evidence workspace, not new files in the curriculum tree.

| Field | Learner record |
|---|---|
| Version, model, enabled extensions, date | ___ |
| P, B, initial x5–x12 and data | ___ |
| Single-cycle final state and evidence reference | U until run |
| Pipeline stage/PC before suspected stall | U until run |
| Held stage, bubble or forwarding evidence | U until inspected |
| Pipeline last required instruction completion evidence | U until run |
| Final register/memory comparison | U until run |
| Counter interval, deltas, CPI/IPC if comparable | U until established |
| First discrepancy, likely cause, fresh test and result | ___ |

Troubleshoot in order: verify correct full model and RV32I configuration, assembled listing, starting data/registers, PC meanings, stage validity, observed write enables and stop boundaries. Compare the first divergent architectural effect, not merely a screenshot of a highlighted wire. If counters differ from the abstract diagram but final state is correct, investigate counting conventions rather than editing the prediction to match. A paper solution alone does not demonstrate simulator proficiency.

## 10. Independent practice questions

Close the preceding solutions. Use the lesson model unless stated otherwise. For each numerical answer, include assumptions, units, completion count, cycle interval and intermediate calculation. For each diagram, identify instructions by dynamic identity rather than just mnemonic. No program-writing task is required.

1. Describe the difference between a pipeline register and a programmer-visible register. Why do both need not hold values from the same instruction at the same moment?
2. Draw five independent instructions through five stages. Mark the first fully occupied cycle, the first and last completion cycles and calculate C, CPI, IPC.
3. A hypothetical six-stage single-issue pipeline processes 30 independent instructions from empty until drained. Calculate cycles and CPI. At 1.5 ns per cycle, what is total time?
4. A sequential model takes five cycles per instruction at 1 ns. A five-stage pipeline has a 1.25 ns period. For 20 independent instructions, find both batch times, speedup and single-instruction latencies. Explain the apparent contradiction.
5. `addi x8,x0,6` is followed by `sub x9,x8,x7`, with x7=2. Draw their timing with EX forwarding and explain which value the consumer must receive.
6. `lw x6,4(x5)` is followed by `xor x8,x6,x7`. With x5=0x2000, M32[0x2004]=12 and x7=5, draw the load-use timing; give EA, result, cycle count and CPI.
7. The first instruction in a four-instruction batch needs data memory in MEM. The instruction-fetch and data-memory interface share one exclusive port. Assume a single one-cycle fetch deferral, no other stalls. Classify the hazard and compute C and IPC.
8. Classify the register relationship in each ordered pair: `add x9,x8,x7` then `addi x8,x0,2`; `addi x8,x0,1` then `addi x8,x0,2`; `add x8,x6,x7` then `and x9,x8,x7`. Which relation is a true data dependence?
9. A branch predicted not taken resolves taken at end of EX. Two younger instructions on the wrong path are `sw` and `addi`. Explain why neither is allowed to commit its wrong-path state changes. What can be said about their possible internal activity?
10. A batch of 40 correct-path dynamic instructions on a five-stage model has two independent one-cycle load-use stalls and two branch misses at three cycles each, all non-overlapping. Calculate C, CPI and IPC. Why is the given branch penalty not a universal RISC-V fact?
11. An engineer observes a stage holding an ADD for two cycles, then claims two ADD instructions retired. Explain the error. Contrast a bubble with an encoded NOP.
12. Why is selecting a pipeline model without hazard detection inappropriate for a functional comparison of fixture G? Why is its fetch PC insufficient as a stop condition?

### Answer key — read after attempting

1. A pipeline register stores intermediate information for internal progress between stages. A programmer-visible register is architectural state defined by the ISA. Different instructions can be at different stages. For example, EX/MEM may carry a new value destined for x8 while the architectural x8 still contains an older value.
2. Start IF in cycles 1–5 for I1–I5; each row advances one stage per cycle. Cycle 5 has all five stages occupied. WB completions 5,6,7,8,9. C=9, CPI=9/5=1.8, IPC=5/9.
3. C=30+6−1=35; CPI=35/30=7/6; elapsed time=35×1.5=52.5 ns.
4. Sequential C=100, t=100 ns; pipeline C=24, t=30 ns; speedup=100/30=10/3≈3.33×. Single-instruction latencies 5 ns and 6.25 ns, respectively. Overlap increases throughput even when an individual instruction takes longer.
5. ADDI computes 6 at end of EX cycle 3, forwards to SUB EX cycle 4; x9=6−2=4. No stall under stated forwarding. IF starts cycles 1 and 2; WB completes cycles 5 and 6.
6. EA=0x2004; loaded value 12 (`1100`), XOR with 5 (`0101`) gives 9 (`1001`). Hold dependent XOR in ID during cycle 4, bubble in EX cycle 4, forward load data into EX cycle 5. C=7, CPI=3.5. Memory unchanged.
7. Structural hazard; one extra cycle above 8 yields C=9 and IPC=4/9. An additional suitable port or split access resources could eliminate the stated conflict.
8. WAR (older read before younger overwrite); WAW (ordered writes to the same name); RAW (younger consumer needs producer result). Only RAW is a true value dependence in these examples. WAR/WAW do not force a stall in the basic in-order schedule.
9. Wrong-path entries are invalidated; they must not cause architectural register or memory updates. They may already have occupied fetch/decode resources, and advanced implementations may leave microarchitectural effects. No speculation or side-channel experiment is needed.
10. C=40+4+2+6=52; CPI=52/40=1.3; IPC=40/52=10/13≈0.76923. Penalty depends on the implementation, resolution and recovery timing and workload.
11. Holding a dynamic instruction delays that same instruction; retirement/completion is counted once. A bubble is invalid work; an encoded NOP is a genuine instruction and counts if retired.
12. The fixture includes RAW dependencies; a model without the required controls may compute stale values. Fetch PC can point ahead of earlier in-flight instructions. Use stage identities and completion/architectural state to define the equivalent boundary, or record the comparison unavailable.

## 11. Industry relevance, limitations and design trade-offs

Pipelines are not only an academic construction. They explain why CPU throughput, dependency chains and memory latency matter in compiled workloads. They do not by themselves tell us which processor is fastest for an application. The following are qualitative links, not measured claims or optimization prescriptions.

| Engineering situation | Relevant lesson concept | What must be established before an optimization claim |
|---|---|---|
| Data preprocessing loops | Independent versus dependent operations, memory requests | Actual workload, compiled code, locality, timing and correctness. |
| CPU-side inference orchestration | Branches, parsing and dependency chains | Whether CPU computation, I/O or accelerator synchronization is the limiting component. |
| Numeric computation | Producer/consumer timing and independent work | Target execution resources, numerical equivalence, compiler transformations. |
| Backend request processing | Throughput versus latency | Request-level timing, concurrency, workload mix and bottleneck evidence. |
| Processor or cloud-instance selection | ISA contract versus implementation timing | Representative workload, service objectives, cost, utilization and measured performance. |

Adding forwarding hardware can improve some dependency timings, but it requires extra comparators, paths, multiplexers and control and may affect clock period or power. Increasing memory access capacity can avoid specific structural conflicts but consumes resources. Predicting a branch can reduce waiting, but a wrong prediction requires recovery. A more deeply staged design may support a shorter period but have higher per-instruction stage count and more in-flight work to manage. None of these choices is automatically beneficial for every workload.

These ideas are revisited in module 05 (memory hierarchy), module 17 (measured performance and repeatability), and lessons 12–14 of this module (prediction, wider/more flexible execution, cores and threads). Do not use this paper model to estimate AI model inference costs or real service latency directly. Do not assume a GPU execution model is identical to the five-stage CPU pipeline. Those require separate engineering study.

### 11.1 Misconception checklist

| Misconception | Correction |
|---|---|
| Five stages means five instructions finish each cycle. | At most one completes each cycle in this single-issue teaching model. |
| Pipelining reduces the latency of each instruction by five. | It primarily increases potential overlap/throughput; latency may stay similar or increase. |
| Ideal CPI is always 1, even for one instruction from an empty pipeline. | The one-instruction five-stage interval takes five cycles under the stated model. |
| All dependencies cause stalls. | Forwarding or sufficient distance may provide correct data in time. |
| Forwarding always fixes load-use. | The stipulated immediate consumer needs data before it is ready; a stall is required. |
| A stall freezes every instruction. | Older work often must progress to make the missing result available. |
| A bubble is a retired NOP. | A bubble is invalid work; a real NOP counts when retired. |
| All CPUs resolve branches in EX and lose two cycles. | Those are specific teaching assumptions. |
| Wrong-path instructions are counted as architectural completions. | Invalidated work must not commit the incorrect architectural path. |
| Ripes clock animation measures real hardware speed. | It visualizes a model; no physical frequency or host benchmark follows. |

## 12. Mastery assessment (fresh independent gate)

Complete without looking at earlier keys. Draw the two diagrams yourself. Preserve the first attempt in [learning-notes.md](learning-notes.md). The exercise tests understanding rather than memorization of a particular diagram or numbers.

**Gate A — ideal timing diagram.** Draw six independent instructions in a five-stage, initially empty single-issue pipeline with no hazards. Label the stage names, first and last completion, fill/drain boundary, and the number of completions in cycle 6. Calculate cycles, CPI and IPC. At 2 ns per cycle, calculate batch time. Explain why this does not prove every CPU has five stages.

**Gate B — data-hazard diagram.** Draw `lw x6,0(x5)` then `sub x8,x6,x7`. x5=0x3000, M32[0x3000]=20, x7=6. Under the stipulated forwarding model, show the held stage, bubble, value-ready boundary, consumer EX and WB. Give final x8, C and CPI. Contrast this with two adjacent dependent ALU instructions.

**Gate C — classify fresh cases and mitigate.** A younger XOR uses the register that an older ADDI has not yet written; a fetch and older SW request an exclusive single-ported memory; an unresolved taken branch has permitted younger sequential work to enter the pipeline. Name the three hazards, state a possible mitigation and explain why wrong-path writes must be suppressed. Distinguish an instruction being held from a completed instruction.

**Gate D — performance and limits.** A five-stage batch of 80 correct-path dynamic instructions has three non-overlapping one-cycle stalls and two non-overlapping branch misses at two cycles each. There are no other delays. Calculate total cycles, CPI and IPC. If period is 1 ns, give batch time. Explain one reason why real Ripes counters or physical processor timing need not match this prediction, and one reason that throughput can improve without lower single-instruction latency.

### Mastery key (open only after first submission)

A: IF begins in cycles 1–6, WB completes in cycles 5–10; cycle 6 has one completion and five occupied stages. After launch of I6, no new instruction enters the specified batch; I6 drains to WB in cycle 10. C=10, CPI=10/6=5/3, IPC=6/10=0.6, time=20 ns. The five-stage assumption describes the model, not an ISA requirement.

B: Load IF1 ID2 EX3 MEM4 WB5. SUB IF2 ID3 ID*4 EX5 MEM6 WB7. EX4 is a bubble. M32[0x3000]=20 is ready at end of cycle 4 and forwarded to SUB in cycle 5. Final x8=20−6=14; C=7, CPI=3.5. Adjacent ALU producer results can be ready after EX, permitting EX forwarding without the extra stall in the assumed model.

C: RAW data hazard (forward available data or stall); structural hazard (arbitrate/stall or separate access resources); control hazard (wait or invalidate/redirect on mismatch). Wrong-path writes cannot commit because they would violate the selected architectural path. Holding does not produce a new completion.

D: C=80+4+3+4=91, CPI=91/80=1.1375, IPC=80/91≈0.87912; time=91 ns. Different branch resolution, memory latency, counter scope or clock period can affect observed values. Overlap can increase completion rate without shortening one instruction's path.

### 12.1 Scoring and remediation

Use the module scale for each competency: 0 = cannot perform/explain; 1 = guided or partly correct; 2 = independently correct with reasoning. No average compensates for a failed core competency. Score 2 for this lesson only when both required fresh diagrams are correctly annotated, all calculations are correct and each hazard/mitigation is explained independently, including the stated limits. Keep the optional simulator task separate: theory mastery can be achieved through paper reasoning, but do not claim simulator proficiency unless you have performed and recorded actual work.

| Competency | Evidence for score 2 | If not achieved |
|---|---|---|
| Stage organization and overlap | Gate A correct, explain boundary registers. | Redraw stage-occupancy table in section 3. |
| Cycle arithmetic and timing limits | Gates A and D correct with units and scope. | Revisit lesson 10, solve a fresh batch with a different stage count. |
| Data-hazard diagram | Gate B correct, distinguish load address and loaded data. | Revisit 5.2–5.5; retest a new load→ALU pair. |
| Three hazard classes and mitigations | Gate C correct; explain invalid writes and stall/bubble. | Revisit sections 4–6; create three fresh classification cards. |
| Architectural correctness and evidence | No conflation of fetch/retirement, prediction/observation or bubble/NOP. | Revisit lessons 04, 08 and 10; correct notebook entry and retest. |

Suggested fresh retest if needed: ideal n=9, k=5 (C=13); load-use with loaded value 15 and x7=3, using SUB (12; 7 cycles); n=25, k=5, two non-overlapping one-cycle stalls and one two-cycle miss (C=33, CPI=33/25). First attempt before checking these results. If safety or evidence integrity fails, correct the process and repeat the work; never label a derived result observed.

## 13. Learning-notes entry and handoff

Use the topic-specific entry in [learning-notes.md](learning-notes.md), section 5.11. Record your own definition of pipelining, one diagram with stages and assumptions, the four-instruction ideal calculation and one load-use reasoning example, your independently attempted gate and corrected answer if needed. Add a counterexample to the claim that pipeline throughput implies lower single-instruction latency. Distinguish source facts from educational timing assumptions and actual observed evidence. Mark the optional simulation U with reason until run, or O only with dated supporting evidence.

**Completion checklist (learner to fill):**

- [ ] I can explain why pipeline registers preserve intermediate information.
- [ ] I can draw the ideal and load-use schedules without prompts and count completion cycles.
- [ ] I can classify structural, RAW and control hazards and explain a valid mitigation for each.
- [ ] I can distinguish WAR/WAW name dependencies from hazards in this simple in-order model.
- [ ] I can calculate CPI/IPC and time with matched boundaries, and distinguish latency and throughput.
- [ ] I can explain why wrong-path work must not commit and why a bubble is not a retired NOP.
- [ ] I have preserved an independent attempt, any correction and a fresh retest in my notebook.
- [ ] My evidence labels distinguish supplied, derived, observed and unknown; safety rules are satisfied.

No items are pre-completed. After achieving score 2 on each core competency, proceed to [12-branch-prediction-and-speculative-execution-intuition.md](12-branch-prediction-and-speculative-execution-intuition.md). That lesson expands the control-hazard discussion into prediction, speculative work and recovery. Do not skip remediation if you cannot yet explain the next-PC decision or wrong-path invalidation.
