# 13 — Superscalar and Out-of-Order Execution Intuition

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Depth:** Introductory microarchitecture; master dependency graphs, readiness, valid scheduling, retirement distinctions and basic performance arithmetic. Do not design an out-of-order core.

## 1. Introduction and learning objectives

A pipeline allows instructions to occupy different processing stages at the same time. However, if an older instruction is waiting for a value, a simple in-order processor may prevent independent younger instructions from using otherwise idle execution resources. Two important implementation techniques address different limitations: superscalar execution increases the number of operations that can be issued in a cycle, while out-of-order execution permits ready younger operations to execute before blocked older operations. Both must preserve the architectural behavior specified by the instruction set.

Imagine a kitchen with two cooks. If one dish is waiting for an ingredient, the other cook may prepare an unrelated dish instead of standing idle. But a dish that needs the missing ingredient cannot be completed correctly until it arrives. The analogy illustrates parallelism and dependencies, not CPU timing or retirement rules.

After this lesson, independently:

- Distinguish pipelining, superscalar issue, out-of-order (OoO) execution, execution completion and retirement.
- Explain instruction-level parallelism (ILP), identify true dependencies and draw a directed producer-to-consumer graph.
- Explain the roles of decode, renaming, scheduling queues, operand readiness, functional units and completion tracking.
- Distinguish RAW, WAR and WAW relationships and explain why register renaming can remove name conflicts but not true data dependencies.
- Trace the supplied load/add/xor example and explain how an independent operation can finish earlier without retiring out of program order in the teaching model.
- Calculate CPI, IPC and lower bounds on issue cycles under explicitly supplied assumptions; distinguish instruction width from micro-operation width.
- Explain why memory aliasing, control hazards, finite resources and retirement constraints limit actual performance.

### 1.1 Readiness assessment

Attempt each question without the answer column, then revisit the indicated material.

| Question | Expected answer / revisit |
|---|---|
| What does the ALU do? | Computes arithmetic, logic or related results; lesson 02 and module 03. |
| What distinguishes architectural state from implementation state? | The ISA defines observable state and behavior, not every internal storage location; lessons 03–04. |
| What is a RAW dependency? | A later operation requires a value produced by an earlier operation; lesson 11. |
| What is a pipeline stall? | Delayed progress when work cannot proceed; lesson 11. |
| What happens to invalid younger work after a branch misprediction? | It must not commit architectural results; lesson 12. |
| 120 retired instructions over 100 cycles: IPC and CPI? | 1.2 and 5/6 (about 0.8333); lesson 10. |

Correct every prerequisite relevant to the exercise before advancing. Score 0 = cannot explain/perform; 1 = guided or incomplete; 2 = independently correct with reasoning. No average compensates for a critical misconception.

### 1.2 Model, notation and boundaries

Use RV32I base integer ISA v2.1, XLEN=32, no optional extensions, four-byte instructions, immutable x0, x1–x31 integer registers and naturally aligned little-endian synthetic data words. `R[xn]` is a register bit pattern, `M32[a]` a word starting at byte address a, and PC the current architectural instruction's byte address. Normal next PC is PC+4. Arithmetic is modulo 2^32; general integer condition flags are N/A. Counts are decimal, addresses hexadecimal. No exceptions, I/O, syscalls, privileged operations or self-modifying code occur in the worked fixtures.

The issue schedules are paper models, **not** the module's Ripes single-cycle model and not measurements of real OoO hardware. Unless stated otherwise, operands become available at the beginning of the cycle after their producer completes, all instructions are already decoded and queued, and cycle 1 begins the selected execution interval. Front-end and retirement overhead are excluded from execution-only schedules. Explicitly stated retire schedules are separate illustrative extensions. No host benchmark or advanced simulator is necessary.

## 2. Instruction-level parallelism

ILP is the opportunity for operations from a single instruction stream to make progress concurrently, subject to data, control, memory-ordering and resource constraints. Program order means the order of instructions along the actual executed path. It is not necessarily the order in which internal computations begin or finish.

Consider these supplied instructions:

```asm
add x6,x1,x2
xor x7,x3,x4
sub x8,x6,x5
```

The first two have distinct destinations and no producer-consumer relationship. The third requires the new x6 from the first. Provided all initial operands and two suitable execution units are available, the first two can execute together. The third must wait for the first result; its dependence on x6 does not disappear when another ALU is added.

```text
I1 ADD ---- x6 ----> I3 SUB
I2 XOR (independent of I1 and I3)
```

An arrow identifies a value that must be produced before the consumer uses it. The independent operation might still wait for a shared ALU, unavailable queue entry or other resource. A missing dependency edge is an opportunity, not a guarantee of simultaneous execution.

### 2.1 Four different concepts

| Concept | Main question | Example |
|---|---|---|
| Pipelining | Can distinct stages overlap? | I1 in EX while I2 is in ID. |
| Superscalar | Can multiple operations issue in a cycle? | Two ready integer operations start together. |
| Out-of-order execution | Can younger ready work bypass older blocked work? | Independent XOR executes while older ADD waits for a load. |
| Retirement | When is architectural completion accepted? | Older load retires before younger instructions in the teaching model. |

An in-order superscalar implementation can issue multiple consecutive ready instructions but may stop at an older blocked instruction. An OoO implementation can choose a younger ready instruction from a queue, even if only one operation may issue in a particular cycle. Superscalar and OoO are often combined, but neither logically requires the other. Pipelining alone does not imply multiple issue. Retirement is a different lifecycle event, not another name for ALU computation.

### 2.2 Terminology contract

Architecture literature uses *issue* and *dispatch* differently. In this lesson, dispatch means placing decoded/renamed operations into tracking and scheduling structures; issue means selecting a ready operation to begin execution at a functional unit. Use the definition appropriate to a particular processor's documentation rather than assuming all manuals share this vocabulary.

A machine instruction belongs to the ISA. An internal micro-operation (micro-op) is an implementation-defined unit of work. A processor may break an instruction into several operations or combine some operations. The number of instructions decoded, operations issued, operations completed and architectural instructions retired need not match within a short interval. Widths must be named with their units and stage.

## 3. Internal mechanisms of an illustrative OoO core

### 3.1 Original functional architecture diagram

```text
fetch/decode -> rename / queue -> select ready operations
                                  |          |          |
                                 ALU A      ALU B      load/store
                                  |          |          |
                            results / completion tracking
                                          |
                                retire architectural effects
```

This conceptual diagram describes one family of implementations, not an ISA requirement or a complete wiring schematic. Fetch and decode may process several instructions. Renaming associates source operands with the correct versions of values. A scheduler tracks waiting operations. Functional units calculate results. Completion tracking records finished operations; retirement accepts valid architectural effects according to the specified behavior. Result values may be stored in a physical register file rather than in the completion-tracking entries themselves.

| Structure | Function | Why it matters |
|---|---|---|
| Front end | Fetch, predict and decode instructions | Supplies useful operations to the rest of the processor. |
| Rename logic | Maps architectural register names to internal value locations | Distinguishes successive definitions of a register. |
| Issue queue / reservation stations | Track operations, operands and readiness | Ready work can be selected even while older work waits. |
| Execution units | Arithmetic, logic or load/store operations | Different operations need different available resources. |
| Physical register storage / result paths | Hold and distribute intermediate values | Dependents may use completed results before retirement. |
| Reorder buffer (ROB) | Tracks in-flight operations in program order and their status | Supports ordered retirement and recovery in common designs. |
| Load/store tracking | Tracks memory addresses, data and ordering | Prevents invalid memory dependencies from being ignored. |

A reorder buffer is not an ISA-visible register or a mandatory structure in every CPU. These components may have different names and be organized differently. A register mapping is not a change to the program's instruction encoding.

### 3.2 Ready does not mean retired

A queued operation is eligible to issue when the required operands are ready, a suitable execution resource is available, and relevant scheduling restrictions permit it. It may complete execution after one or several cycles. The result can then be supplied to dependent operations. Retirement is the point at which the processor accepts the instruction as architecturally completed; in the common in-order retirement design used here, the oldest eligible instruction retires first. Completion can be out of order even when retirement is in order.

```text
Decoded / tracked -> waiting -> issued -> executing -> completed -> retired
                       ^                                 |
                       +----- producer value ready ------+

Completed but blocked by an older operation: wait for retirement.
Wrong-path operation: invalidate instead of retiring its result.
```

The feedback arrow represents delivery of a result to another waiting operation, not the same instruction executing again. Stores require particular care: address generation, availability of store data, retirement and visibility of the write to memory are different events. In a real implementation a retired store may remain buffered before becoming visible to other observers. A speculative store must not make an invalid architectural modification. Memory-ordering rules still apply; do not equate ordered retirement with a universally sequentially consistent memory system.

## 4. Dependencies and register renaming

### 4.1 RAW, WAR and WAW

| Relationship | Example in program order | Reason |
|---|---|---|
| RAW (read after write) | `add x6,x1,x2` then `sub x7,x6,x3` | The second needs the first result. True data dependency. |
| WAR (write after read) | `add x7,x6,x3` then `xor x6,x4,x5` | The first needs the old x6, not the later value. Anti-dependency. |
| WAW (write after write) | `add x6,x1,x2` then `xor x6,x4,x5` | The final architectural x6 must reflect the later instruction. Output dependency. |

RAW cannot be eliminated by simply renaming registers; the consumer needs the correct producer's value. WAR and WAW are name conflicts that can often be avoided internally by allocating different storage for different definitions. Architectural behavior must still be preserved. In the basic in-order five-stage pipeline of lesson 11, WAR/WAW hazards are not asserted to arise merely because those name relationships exist.

### 4.2 Worked renaming example

Suppose the initial architectural values are x1=7, x2=3, x3=2, x4=12, x5=5. Read the supplied listing; no assembly-writing exercise is required.

```asm
add x6,x1,x2       # I1
sub x7,x6,x3       # I2
xor x6,x4,x5       # I3
and x8,x6,x2       # I4
```

Suppose `p20`, `p21`, `p22`, `p23` are arbitrary internal destination tags. These are labels, not RV32I architectural registers. The initial x6 version is `p6old`. A common renaming policy processes instructions in program order, binds each source to the latest preceding definition, then assigns a fresh destination.

| Instruction | Source versions (relevant x6 only) | New destination tag | Derived result |
|---|---|---|---:|
| I1 | — | x6 → p20 | 10 |
| I2 | p20 | x7 → p21 | 8 |
| I3 | — | x6 → p22 | 9 |
| I4 | p22 | x8 → p23 | 1 |

I1 and I3 both write x6 (WAW), but they produce different internal versions. I2 reads the first version even if I3 computes earlier (WAR between I2 and I3). I4 reads the second version. The true dependencies I1→I2 and I3→I4 remain. If all other operands are ready, these two chains can overlap. At the end of correct retirement, architectural x6=9, x7=8 and x8=1. The old x6 and the first definition cannot simply be discarded while they are still needed for execution or recovery. Real cores use more elaborate lifetime bookkeeping; this is only version-tracking intuition.

### 4.3 Memory dependencies

Different destination register names do not prove memory operations independent. For example, consider `sw x6,0(x5)` followed by `lw x8,0(x7)`. If x5 and x7 both contain `0x1000`, the operations refer to the same aligned word. In our single-stream synthetic example the later load must obtain the value written by the preceding store, assuming no intervening writes. It may obtain it via a valid store-to-load forwarding mechanism. If the addresses differ, the operations may have fewer constraints, but the processor must still obey the memory model and resource limits. When an older store address is unresolved, a younger load may have to wait or be speculatively executed with appropriate checking and recovery. Do not attempt to infer a complete memory ordering model here.

## 5. Mandatory worked example: load, dependent add, independent XOR

The roadmap names the instructions A, B and C. Here B is an instruction label, not the module's usual data-base symbol. Use `base` for the data address in this example.

```asm
lw x8,0(x5)        # A
add x9,x8,x6       # B
xor x10,x11,x12    # C
```

Assume x5=`0x1000`, x6=3, x7=0 (ready but unused), x11=12 and x12=5, and `M32[0x1000]=7`. x8, x9 and x10 initially zero. These numeric values are additional synthetic inputs to make the original schedule concrete. No branches or exceptions. A uses a separate load unit with four-cycle latency. B and C each need one execution cycle, a suitable ALU is available, and results are available to dependent operations in the following cycle. All three instructions are already queued. Program entry P=`0x00000000` is illustrative.

```text
A: LW x8,0(x5) ---- x8 ----> B: ADD x9,x8,x6
C: XOR x10,x11,x12 (independent)
```

### 5.1 Sequential architectural prediction

| Current PC | Instruction | Derived effect | Next PC |
|---|---|---|---|
| 0x00 | A | x8 ← 7 | 0x04 |
| 0x04 | B | x9 ← 7 + 3 = 10 | 0x08 |
| 0x08 | C | x10 ← 12 XOR 5 = 9 | 0x0C |

The last computation is `1100 XOR 0101 = 1001` (low four bits shown). All other registers and memory remain unchanged, including x5 and x0. These rows describe architectural program-order effects, not physical execution timestamps.

### 5.2 Issue and execution schedule

A conservative in-order single-issue policy may block C behind B. In the following comparison, it allows one instruction to start per cycle and cannot bypass a blocked next instruction. The OoO policy likewise starts at most one per cycle but can choose ready younger work. The load unit and ALU are separate. Cycle numbers refer only to the simplified execution interval.

| Instruction | In-order issue/start | In-order completion | OoO issue/start | OoO completion |
|---|---:|---:|---:|---:|
| A: load | 1 | 4 | 1 | 4 |
| B: dependent add | 5 | 5 | 5 | 5 |
| C: independent XOR | 6 | 6 | 2 | 2 |

```text
In-order issue (execution slots only)
cycle       1   2   3   4   5   6
A load      L   L   L   L
B add                       E
C xor                           E

Out-of-order issue (execution slots only)
cycle       1   2   3   4   5   6
A load      L   L   L   L
B add                       E
C xor           E
```

L marks a cycle of the load's stipulated latency; E marks a one-cycle ALU operation. A completes at the end of cycle 4, so B cannot execute before cycle 5. C needs neither x8 nor x9, so it can execute in cycle 2 while A is outstanding. All three operations finish by cycle 5 in the OoO schedule rather than cycle 6 in the in-order example. The ratio 6/5=1.2 compares only these modeled execution intervals at equal cycle periods. It is not a measured program speedup or retired IPC calculation.

### 5.3 Completion versus retirement

For a separate illustration, suppose in-order retirement accepts at most one instruction per cycle, and a completed instruction can first retire on the cycle after it finishes. No additional stalls or recovery events occur.

| Instruction | OoO completion (end of cycle) | Earliest retirement cycle under these rules |
|---|---:|---:|
| A | 4 | 5 |
| B | 5 | 6 |
| C | 2 | 7 |

At the end of cycle 2, C has a valid computed result but is younger than A and B. It must wait behind them at retirement in this example. Both schedules yield identical architectural final results. This particular retirement policy could also allow the in-order execution schedule to retire A, B, C at cycles 5, 6, 7; an execution-stage saving does not necessarily shorten the entire interval. Never treat an early completion as proof of an early architectural commit.

## 6. Superscalar issue and processor performance

### 6.1 Issue width and a lower bound

Suppose six independent operations are ready and a teaching processor can start at most two of these operations per cycle. With enough compatible resources and no other constraint, three issue cycles suffice:

```text
cycle 1: operation 1, operation 2
cycle 2: operation 3, operation 4
cycle 3: operation 5, operation 6
```

In general, for Q operations and positive issue width W measured in operations/cycle, the issue-slot lower bound is ceil(Q/W) cycles. Round up because even one remaining operation needs a slot in another cycle. For zero operations the bound is zero, not a complete program execution-time statement. For Q=7 and W=2 the bound is 4 cycles. It assumes the same unit on both sides of the division. This is a lower bound on issue cycles, not necessarily on the total time from first fetch through retirement. Dependencies, queue capacity, functional-unit availability, memory waits, front-end bandwidth and retirement limits can make the total much larger.

Two independent one-cycle operations can issue together on a suitable two-issue processor; two dependent one-cycle operations cannot both start in the same cycle under the next-cycle readiness rule. A long chain of dependent operations limits ILP even with many execution units.

### 6.2 Mandatory IPC example

A hypothetical processor capable of issuing up to two instructions per cycle retires N=200 architectural instructions in C=125 measured cycles. Assume the counts share the same core/context and interval, with no ambiguity in the instruction counter.

- IPC = N/C = 200/125 = 1.6 instructions/cycle.
- CPI = C/N = 125/200 = 0.625 cycles/instruction.
- IPC × CPI = 1 for these matched positive counts.

If the specified retirement width is also two architectural instructions/cycle, the theoretical retirement-capacity lower bound for these 200 instructions is ceil(200/2)=100 cycles. The observed-by-assumption aggregate IPC is 80% of that stipulated maximum retirement rate. Without this extra retirement-width assumption, do not call IPC/issue width a measured issue utilization. If the constant frequency were 2 GHz for the entire counted interval, its modeled duration would be 125/(2×10^9)=62.5 ns. These are constructed numbers, not a processor benchmark.

### 6.3 Distinguish bottlenecks

| Potential bottleneck | Why additional issue capacity alone may not help |
|---|---|
| Long RAW chain | Consumers wait for actual producer results. |
| Memory latency or bandwidth | Too few independent ready operations, or exhausted load/store resources. |
| Branch misprediction | Wrong-path work may occupy resources before being discarded. |
| Front-end limit | Too few useful operations arrive to sustain the back end. |
| Resource conflict | Multiple ready operations need the same unavailable unit. |
| Retirement or queue capacity | Completed work may wait; tracking structures can fill. |

A wider machine is not automatically faster. Performance is workload-dependent, and the execution-time relationship from lesson 10 still matters: time = retired instructions × CPI / frequency for the stated constant-frequency interval. Dynamic instruction counts, instruction types and clock periods may differ between real comparisons.

## 7. Guided dependency graph practice

Read the roadmap's supplied four-instruction listing. Assume all initial sources are ready, except values created by earlier instructions in this listing; one-cycle ALUs, at most two issues/cycle, suitable units, next-cycle result readiness, all operations already queued.

```asm
add x6,x1,x2       # I1
sub x7,x6,x3       # I2
and x8,x4,x5       # I3
xor x9,x8,x7       # I4
```

First, on paper, write the sources and destination for each operation. Then connect each consumer to the latest earlier producer of its required value. Do not add an edge merely because instructions are adjacent.

| Instruction | Sources | Destination | Earlier producer(s) |
|---|---|---|---|
| I1 | x1, x2 | x6 | None |
| I2 | x6, x3 | x7 | I1 |
| I3 | x4, x5 | x8 | None |
| I4 | x8, x7 | x9 | I3, I2 |

```text
I1 ---- x6 ----> I2 ---- x7 ----+
                                +--> I4
I3 --------------------- x8 ----+
```

Required edges: 1→2, 2→4, 3→4. I3 is independent of I1 and I2, not of I4. Under the given assumptions one valid OoO schedule is cycle 1: I1 and I3; cycle 2: I2; cycle 3: I4. The longest chain I1→I2→I4 requires at least three cycles, so this schedule meets both dependency and width constraints. For the same assumptions with strict in-order issue, cycle 1 issues I1, cycle 2 can issue I2 and I3, and cycle 3 issues I4. This demonstrates that OoO does not always reduce total execution cycles even though the schedule differs.

Use synthetic inputs x1=7, x2=3, x3=2, x4=12, x5=5. Expected x6=10, x7=8, x8=4 and x9=12 (4 XOR 8). Both valid schedules must produce these results.

## 8. Control recovery and architectural correctness

Recall lesson 12. When a branch has not resolved, younger operations may be speculative. A core can track and execute ready operations along a predicted path, but an incorrect prediction requires invalidating younger wrong-path operations and restoring the necessary internal mappings and next-PC selection. A completed result on an invalid path must not become an architectural register update or committed store. Internal structures may retain some effects; recovery is not a claim that every cache or predictor change disappears. No security experiment is part of this lesson.

The goal is to obey ISA semantics, not to maintain literal execution order for every internal operation. True operand dependencies, architectural exceptions and memory ordering still constrain the permitted behavior. Precise exception handling is introductory awareness only: the implementation must present appropriate architectural state when handling a fault. Detailed trap handling and recovery mechanisms are deferred.

## 9. Trade-offs and engineering relevance

| Design choice | Potential benefit | Cost / limitation |
|---|---|---|
| Wider issue | More ready work per cycle | More execution resources, ports and scheduling complexity. |
| Larger scheduling window | More opportunities to find independent work | More tracking storage, energy and verification effort. |
| Register renaming | Reduces name conflicts | Physical storage and mapping/recovery bookkeeping. |
| More functional units | More compatible simultaneous work | Area, power and utilization constraints. |
| More speculation | Reduces waiting on some unresolved decisions | Recovery overhead and additional correctness/security considerations. |

For AI engineering, these concepts explain why CPU-bound preprocessing, parsing, feature construction and runtime orchestration have workload-dependent performance. A chain of dependent pointer accesses may expose less ILP than independent arithmetic on several values. This does not predict the speed of a neural network or an entire service. GPU execution, SIMD/vector processing, multithreading and memory bandwidth are different dimensions of performance. End-to-end requests may wait on I/O, network or accelerators. Use measured workload outcomes later in the performance module rather than marketed widths as a proxy for throughput or latency.

## 10. Independent practice — attempt before checking

1. Distinguish pipelining, superscalar execution, OoO execution and retirement in four separate sentences.
2. For 11 independent ready operations and a three-operation issue width, find the issue-slot lower bound. Explain one reason total runtime may exceed it.
3. A workload retires 180 instructions in 120 cycles. Calculate IPC and CPI. Does this establish the issue width?
4. In the mandatory A/B/C example, change the load latency to six cycles and keep other assumptions. When do A, B and C finish with OoO? When does C finish under the conservative in-order policy?
5. For `add x6,x1,x2`, `sub x7,x6,x3`, `xor x6,x4,x5`, identify RAW, WAR and WAW relationships.
6. Draw the producer graph for `add x8,x1,x2`, `xor x9,x3,x4`, `and x10,x8,x9`. Find a valid two-issue schedule with one-cycle ALUs and next-cycle readiness.
7. If `sw x6,0(x5)` precedes `lw x8,0(x7)` and both bases equal `0x2000`, what must the load obtain in the synthetic single-stream case? Why are register names insufficient to determine independence?
8. Under one-per-cycle in-order retirement, with retirement allowed the cycle after completion, older A completes in cycle 5, B in cycle 2, C in cycle 3. Find their earliest retirement cycles.
9. If a two-instruction issue model reports three micro-operations issued in a cycle, is this necessarily a contradiction? State the required distinction.
10. A younger speculative store has computed its address but the branch is mispredicted. Explain what may and may not be inferred about the store.
11. Explain why extra execution units cannot remove a true RAW dependency.
12. A six-operation chain has one-cycle operations and next-cycle readiness. What is the minimum execution span under unlimited compatible units if all operations are queued and the first operands are ready?

### 10.1 Answer key and reasoning

1. Pipelining overlaps stages of different instructions. Superscalar execution permits multiple operation issues per cycle. OoO execution permits ready younger operations to bypass blocked older operations subject to constraints. Retirement accepts architecturally valid completion (in program order in our example).
2. ceil(11/3)=4 cycles. Dependencies, latency, front-end delays or retirement may increase total time.
3. IPC=180/120=1.5; CPI=120/180=2/3. No: these are retirement-interval statistics, not an issue-width specification.
4. A completes end of cycle 6; B end of cycle 7; C end of cycle 2. In-order C completes end of cycle 8. B waits until cycle 7 in both.
5. I1→I2 RAW on x6; I2→I3 WAR on x6; I1→I3 WAW on x6. Renaming separates the two x6 versions but does not eliminate I2's true dependence on I1.
6. I1→I3 via x8; I2→I3 via x9. Cycle 1: I1 and I2. Cycle 2: I3.
7. The value supplied by the older store, assuming no other writes. Distinct base registers may contain identical addresses.
8. A retires cycle 6, B cycle 7, C cycle 8.
9. Not necessarily. Instruction and micro-operation counts are not interchangeable. The stage, unit and width definition must be specified; if the actual limit is two micro-operations/cycle then three at that stage would contradict it.
10. Address calculation does not prove an architectural memory write. The invalid store must not commit its result; microarchitectural effects are not necessarily all undone.
11. The consumer needs the actual producer value. More units can execute independent work but cannot supply an unavailable true operand.
12. Six cycles: every operation must wait for the preceding result, so the critical dependency chain is six one-cycle operations long.

## 11. Notebook activity and mastery assessment

Open [learning-notes.md](learning-notes.md), section 5.13. Record an own-words definition, an annotated graph, a derived calculation for six independent operations in a two-issue model, a counterexample and an engineering connection. Record the supplied assumptions as S, derived predictions as D, actual observations only as O with evidence and context, and U with reason if unknown. A paper exercise has no live hardware observations; note N/A where appropriate. Preserve your first answer and any correction. Do not paste the answer key as evidence of independent competence.

### 11.1 Fresh mastery tasks

Use these after completing independent practice; do not read the check until you have drawn and explained your own schedule.

**M1 — Graph and schedule.** Read `add x12,x1,x2`, `sub x13,x12,x3`, `xor x14,x4,x5`, `and x15,x13,x14`. Draw the direct RAW edges. Find a valid schedule with two suitable units, two issues per cycle, one-cycle operations and next-cycle result availability, all initial operands ready and operations queued.

**M2 — Name conflicts.** Given `add x8,x1,x2`, `xor x9,x8,x3`, `sub x8,x4,x5`, explain how two distinct internal x8 versions allow correct independent execution and which true dependency remains. Describe the final architectural x8 definition.

**M3 — Performance.** A hypothetical core retires 240 architectural instructions over 160 cycles at constant 2 GHz. Calculate CPI, IPC and counted interval duration. For nine independent ready operations on a two-operation issue model, calculate the issue lower bound and explain why it is not total runtime.

**M4 — Conceptual distinctions.** Explain the four concepts in four sentences: pipelining, superscalar, OoO and retirement. Add a counterexample showing that a completed younger operation need not be retired. Explain why a wrong-path store cannot commit and why computing its address proves no write.

### 11.2 Assessment check

- M1: edges 1→2 (x12), 2→4 (x13), 3→4 (x14); valid schedule 1+3 in cycle 1, 2 in cycle 2, 4 in cycle 3. No edge 1→3. The fourth waits for both producers.
- M2: the first and third write separate internal versions of x8. The second consumes the first version; RAW 1→2 remains. WAR 2→3 and WAW 1→3 can be handled through renaming. The third definition determines final x8, after valid retirement.
- M3: CPI=160/240=2/3, IPC=1.5, time=160/(2×10^9)=80 ns. ceil(9/2)=5 issue cycles minimum, excluding additional constraints and overhead.
- M4: compare the definitions in §2.1 and the completion/retirement table in §5.3; must correctly explain invalidation and no inference of memory visibility from address computation.

### 11.3 Mastery gate and remediation

| Competency | Required evidence for score 2 | If not yet independent |
|---|---|---|
| Dependency graph | Correct original practice and fresh M1 graphs; explain readiness and legal schedules | Revisit §§2, 4, 7; change register names and repeat. |
| Renaming | Correct M2 explanation including true RAW and final version | Revisit §4 and label old/new values before scheduling. |
| Performance | Correct M3 and notebook lower bound, units and assumptions | Revisit lesson 10 and §6; repeat with new counts. |
| Conceptual reasoning | Four distinct sentences and valid completion/retirement and store counterexamples | Revisit §§2, 3, 5, 8; explain without notes. |

Require every competency at 2 with independent reasoning. Complete a correction log for errors and retest with fresh examples. Safety and evidence integrity are separate vetoes. Do not advance merely because the average is high. This lesson does not claim that you have passed; record actual mastery in the notebook.

## 12. Summary and downstream handoff

- ILP is the availability of independent work; resources and dependencies determine what can run concurrently.
- Superscalar issue and OoO execution solve different problems. Neither changes ISA semantics.
- Renaming handles name dependencies, not true data dependencies; memory aliasing creates additional ordering constraints.
- Completion may be out of order while retirement remains ordered in the common teaching model.
- Issue width is a capacity, not a guaranteed architectural IPC or service throughput.

Next: [14-cores-hardware-threads-and-simultaneous-multithreading.md](14-cores-hardware-threads-and-simultaneous-multithreading.md). It moves from parallelism within one instruction stream to multiple hardware execution contexts and shared core resources. Detailed processor design, advanced scheduling policies, memory consistency, operating-system scheduling and quantitative hardware profiling remain deferred.
