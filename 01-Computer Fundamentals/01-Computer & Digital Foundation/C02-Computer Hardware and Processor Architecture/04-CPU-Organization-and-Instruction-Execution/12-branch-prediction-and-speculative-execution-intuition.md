# 12 — Branch Prediction and Speculative Execution Intuition

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Depth:** Introductory microarchitecture; master prediction-versus-truth reasoning, recovery and elementary performance arithmetic. Advanced predictor design and security experiments are outside scope.

## 1. Introduction and learning objectives

In lesson 11, you learned that pipelining overlaps the processing of multiple instructions. But when a conditional branch changes the program counter (PC), the processor may not immediately know which instruction should enter the pipeline next. Waiting for every branch to resolve can leave useful processing resources idle. Guessing the path and starting work early can reduce this delay, provided incorrect guesses are handled correctly.

**Branch prediction** is a microarchitectural technique for choosing a likely next instruction address before the actual control-flow decision is known. **Speculative execution** means beginning work before confirming that the work is required or otherwise valid. **Recovery** is the process of invalidating incorrect speculative work, restoring the necessary internal state and resuming from the correct path.

Think of a warehouse preparing the next order before a pending decision is confirmed. If the decision matches the preparation, the work can be used. If not, the incorrect preparation must not become a shipped order. Unlike the warehouse analogy, a CPU must obey its precise ISA-defined state transitions and may retain some internal effects of discarded work. Prediction does not give software permission to compute a different answer.

### 1.1 Outcomes

After this lesson, independently:

- Explain why a conditional branch creates a control hazard and how predicting the next PC can reduce waiting.
- Distinguish branch direction, branch target, actual outcome, predicted outcome, speculation, resolution, recovery and retirement.
- Draw the match and mismatch paths, marking which architectural effects may commit.
- Compare always-taken and always-not-taken strategies on a supplied finite trace; explain the idea of history-based dynamic prediction without implementing a predictor.
- Compute prediction accuracy, misses, additional cycles, CPI contribution and hypothetical execution time under stated assumptions.
- Explain why wrong-path register and memory results must not commit, and why this does not mean all microarchitectural changes disappear.
- Connect the concepts to CPU-bound software and AI infrastructure without assuming a particular predictor or measuring the host machine.

### 1.2 Readiness assessment

Attempt these questions before reading the answers. Review [lesson 06](06-load-store-arithmetic-logic-and-branch-instructions.md), [lesson 07](07-memory-addressing-and-addressing-modes.md), [lesson 08](08-fetch-decode-execute-and-writeback.md), [lesson 10](10-clock-cycles-frequency-cpi-and-ipc.md) and [lesson 11](11-instruction-pipelining-and-hazards.md) as needed. Recall the ISA/implementation boundary from [lesson 04](04-instruction-set-architecture-versus-microarchitecture.md).

| Question | Readiness answer / revisit |
|---|---|
| At PC=0x20, what is the sequential next PC? | 0x24; 06–08. |
| At PC=0x20, `beq x6,x0,target` with x6=0 and displacement +12: next PC? | 0x2C; 06–08. |
| What if x6=3? | 0x24, not taken; 06–08. |
| What is a control hazard? | The next required instruction is not yet known; 11. |
| What distinguishes a bubble from a retired instruction? | A bubble is invalid work, not a completed architectural instruction; 11. |
| 100 retired instructions take 125 cycles. CPI and IPC? | 1.25 and 0.8; 10. |
| Can a simulator prediction be marked observed before running it? | No; evidence integrity, module README. |

Correct every item independently before the related work. Score 0 = cannot explain or perform; 1 = guided or incomplete; 2 = independently correct with reasoning. Do not compensate for a missing critical skill with an average score.

### 1.3 Model, notation and safety boundary

The instruction examples use RV32I base integer ISA v2.1, XLEN=32, four-byte base instructions, no optional extensions, immutable x0, byte-addressed aligned little-endian synthetic words. `R[xn]` denotes a register bit pattern, `M32[a]` a word at byte address a. PC is the current architectural instruction's byte address; normal successor is PC+4. Conditional branches compare registers directly; general integer status flags are N/A. `T` means taken and `N` means not taken in outcome strings; use `Ninst` for retired instruction count to avoid confusion. `P` denotes a program base, `B` a data base. Hex addresses and decimal counts are explicitly distinguished.

The simplified pipeline is the five-stage in-order model from lesson 11: IF, ID, EX, MEM, WB, single issue, branch resolved in EX when explicitly stated, separate instruction/data access resources. All trace values and performance penalties below are supplied or derived, not measured. Advanced processors may use different stages, prediction structures and retirement mechanisms. The required module lab baseline remains the RV32 single-cycle Ripes model. This lesson uses a paper experiment; no need for a commercial CPU predictor or simulator-specific performance counters. Do not run native machine code, access host memory, probe side channels, attempt security exploits or infer host performance from a teaching model.

**Master now:** correct next-PC reasoning, direction and target distinction, recovery, accuracy and penalty arithmetic. **Introductory depth:** history-based prediction and speculative internal state. **Deferred:** predictor algorithms/tables, speculative memory ordering, physical register design, detailed security mitigations, hardware-counter analysis and actual benchmarking.

## 2. Why branches create uncertainty

A sequential instruction usually permits a predictable architectural successor. A conditional branch chooses between a fall-through address and a target depending on an actual runtime comparison. For example, at PC=0x20:

```asm
beq x6, x0, target     # target is at 0x30
```

The branch's displacement is 0x30−0x20=0x10=16 bytes. Its two candidate successors are 0x24 (fall-through) and 0x30 (target). The RV32I BEQ condition is equality of the two source register bit patterns. If x6=0, the actual outcome is T; if x6=7, it is N. Both targets are aligned. No delay-slot instruction is architecturally required.

| x6 before branch | Actual direction | Actual next PC | Register write by BEQ | Data-memory write by BEQ |
|---:|---|---|---|---|
| 0 | T | 0x30 | None | None |
| 7 | N | 0x24 | None | None |

The hardware may fetch a branch before its operands are ready. Even when the instruction bits are available, comparison and target selection can take time in a pipelined implementation. In lesson 11's teaching model the branch decision is obtained in EX. Meanwhile, IF and ID could have work belonging to younger instructions.

There are three broad options: wait until resolution (safe but potentially idle), fetch a likely path and discard it if wrong, or use other implementation-specific approaches. The ISA defines the branch's actual outcome, not which strategy the processor uses to prepare work.

### 2.1 Direction versus target

A direction prediction answers: will the conditional branch be taken? A target prediction answers: which instruction address is expected next? With a direct conditional branch such as BEQ, its encoded displacement identifies the target once the instruction and PC are available. Fetch logic may need that address earlier. For some other control transfers the destination depends on a register; target availability and prediction can be a separate issue. We do not study indirect-branch algorithms here.

| Term | Meaning in the example |
|---|---|
| Fall-through | 0x24, if not taken |
| Target | 0x30, if taken |
| Predicted next PC | Address chosen before resolution, e.g. 0x24 |
| Resolved next PC | Address required by actual operand comparison |
| Correct next-PC prediction | Predicted and resolved successor agree |
| Misprediction | Predicted successor is wrong and recovery is needed |

A correct direction is not necessarily sufficient in an implementation that can predict an incorrect destination. The numerical exercises below count direction predictions for conditional branches and assume target addresses are correct whenever a taken direction is predicted. Do not interpret these exercises as universal hardware-counter definitions.

## 3. Prediction strategies: intuition, not implementation

### 3.1 Static strategies

A static policy does not adapt its decision using observed execution outcomes. Always-not-taken chooses the sequential successor each time. Always-taken chooses the target each time (assume the target is available). These are deliberately simple teaching strategies; neither is always better.

If a branch is usually taken, always-taken may perform well on that particular branch trace. If it is usually not taken, always-not-taken may perform well. A balanced count can produce equal accuracy. The choice depends on actual outcomes and the cost of incorrect predictions. A static strategy can also use fixed properties of the instruction, but designing such a strategy is not required here.

### 3.2 Dynamic strategies

A dynamic predictor uses information accumulated during execution to inform a subsequent prediction. At a conceptual level, it may use prior behavior or patterns associated with branches. An implementation may maintain prediction state and update it when outcomes become known. This helps on repeatable patterns, but history is not proof of the next outcome. Unfamiliar inputs, changing patterns or finite hardware resources can reduce accuracy.

```text
prior branch behavior ---> internal prediction state
                                  |
branch identification ------------+--> predicted direction / next PC
                                  ^
                    resolved outcomes inform updates
```

This diagram does not specify when state is updated, a table indexing scheme, or a vendor algorithm. Real predictors may contain several structures and predict multiple kinds of control transfers. A CPU predictor is not an AI language model and is not an instruction that a programmer invokes for each branch.

| Property | Static | Dynamic |
|---|---|---|
| Adapts to execution history | No | Yes, in some form |
| Example in this lesson | Always N or always T | Conceptual use of earlier outcomes |
| Resource considerations | Often simpler; target still needed | Additional state, logic and energy |
| Limitation | Fixed rule may disagree with workload | Past behavior can fail to predict future behavior |

Prediction accuracy is a property of the specified policy, branch stream and measurement interval, not a constant associated with all CPUs.

## 4. Speculation, resolution and recovery

Prediction is the guess. Speculation is the work begun using that guess. A processor could predict an address and fetch from it without yet executing any dependent instruction; how far work progresses depends on the pipeline and available resources. Conversely, speculation can also arise for reasons other than branch prediction in advanced architectures, which are deferred.

The roadmap's conceptual control-flow diagram:

```text
branch fetched -> predicted PC -> younger work begins
        |                              |
        +---- actual branch resolves --+
                   |             |
                match          mismatch
                   |             +--> invalidate wrong-path work
                continue              restore/redirect to correct PC
```

### 4.1 Mechanism and the role of control logic

1. Fetch logic selects an instruction address, potentially using a prediction.
2. Younger instructions from the predicted path enter the implementation's processing resources.
3. Decode and execution logic obtain the branch operands and calculate/compare the actual direction and successor.
4. If the prediction matches the resolved successor, the path need not be discarded because of this branch. Other dependencies or unresolved conditions may still delay completion.
5. If it differs, younger wrong-path work is marked invalid (often called squashing or flushing). The front end is redirected to the correct successor. Necessary internal bookkeeping is recovered; older valid work and the branch itself are not discarded solely for being older than the wrong-path work.
6. Only valid instructions on the architectural path may complete architectural effects according to the ISA and implementation's ordering rules.

```text
                   +-------------------------------+
PC / fetch ------->| predicted next-PC selection   |----> younger fetch
                   +-------------------------------+           |
                               ^                               v
                               |                       decode / execute
                               |                               |
                   correct successor <--- branch resolution ---+
                               |
                      mismatch? --> invalidate younger wrong-path work
                                     and restore needed bookkeeping
```

This is a functional diagram, not literal wiring. A five-stage in-order pipeline can suppress invalid entries using control/validity information. More complex cores can have multiple outstanding branches and must recover additional internal state. Precise architectural behavior does not require every implementation to use a reorder buffer or the same recovery mechanism.

### 4.2 Architectural state versus internal effects

The ISA defines programmer-visible results, including register values, memory effects and control flow. A wrong-path store must not modify architectural memory as if it were an instruction on the actual program path; a wrong-path register result must not become an architectural register update. Correctly predicted work is still subject to normal completion rules. Store architectural commitment and eventual visibility to other processors are not identical events; memory ordering is deferred.

A discarded speculative instruction can nevertheless have affected internal structures. For example, an instruction or data cache may retain entries brought in during speculative activity. Predictor bookkeeping can also have changed. Recovery of architectural correctness does not imply restoration of every physical internal bit to its previous value. This distinction is relevant to processor security because observable internal effects can sometimes disclose information. Treat this as awareness only: do not attempt timing probes, exploitation or mitigation experiments in this module.

| Event | Architectural consequence | Possible microarchitectural consequence |
|---|---|---|
| Correct-path BEQ resolves | Defined next PC selected | Prediction state may be updated |
| Wrong-path ALU work | No architectural destination write from discarded instruction | Temporary internal result may have existed |
| Wrong-path store processing | No architectural memory write from discarded instruction | Internal address/control bookkeeping may have existed |
| Wrong-path fetch or load processing | No architectural result from discarded instruction | Some internal cache effects may persist |

A wrong prediction is therefore normally a performance event, not an architectural computation error, assuming a correct implementation. Correctness is not optional when prediction accuracy is low.

## 5. Worked architectural trace: a wrong-path store

The following is a supplied reading fixture, not an assembly-writing exercise. It is an isolated paper trace. Assume entry PC=0x20, x5=0x1000, x6=0, x7=7, x8=0, x0=0 and M32[0x1000]=3. All memory addresses shown are synthetic and aligned. Stop before the marker at 0x2C; it is a valid no-op, not a HALT instruction.

| Address | Listing | Meaning |
|---|---|---|
| 0x20 | `beq x6,x0,skip` | Target 0x28, displacement +8 |
| 0x24 | `sw x7,0(x5)` | Write 7 to 0x1000 if on actual path |
| 0x28 | `skip: addi x8,x0,9` | Write 9 to x8 |
| 0x2C | `addi x0,x0,0` | Stop before executing |

The predicted direction is N. Fetch may obtain the store at 0x24. In the assumed EX-resolution five-stage model, the branch resolves before that younger store reaches its memory write stage.

```text
cycle             1    2    3    4    5    6    7    8
BEQ (0x20)        IF   ID   EX   MEM  WB
SW  (0x24)             IF   ID!  --   --
ADDI(0x28)*                 IF!  --   --
ADDI(0x28)                       IF   ID   EX   MEM  WB
```

`!` marks younger entries invalidated at the end of cycle 3 by this deliberately conservative flush policy. The address fetched in cycle 3 happens to equal the actual target, but this policy discards all younger entries and refetches the target; implementations may avoid unnecessary refetch when safe. `--` denotes no valid work from the discarded entry. `*` is the old fetched instance, not a second retired ADDI. No additional marker instruction is included in this bounded batch. The schedule is hypothetical, and does not prescribe exact hardware recovery latency.

### 5.1 Actual architectural trace (x6=0)

| Pre-PC | Action | Register change | Word at 0x1000 after step | Next PC |
|---|---|---|---:|---|
| 0x20 | BEQ compares 0 and 0; T | None | 3 | 0x28 |
| 0x28 | ADDI uses x0 and 9 | x8=9 | 3 | 0x2C |

The store at 0x24 is not on the architectural path. Final x8=9, memory word=3, PC=0x2C, retired instruction count=2. The predicted N was incorrect, but the final result is correct. x5, x6, x7 and x0 are unchanged. Status flags N/A.

### 5.2 Change actual x6 to 1 (all other initial conditions reset)

| Pre-PC | Action | Register change | Word at 0x1000 after step | Next PC |
|---|---|---|---:|---|
| 0x20 | BEQ compares 1 and 0; N | None | 3 | 0x24 |
| 0x24 | SW computes 0x1000+0 | None | 7 | 0x28 |
| 0x28 | ADDI uses x0 and 9 | x8=9 | 7 | 0x2C |

Now the N prediction matches; the store is permitted because it lies on the actual path, not merely because a guess was correct. The three retired instructions and final memory differ from the first variant because x6 changed. For a given initial state, changing only the prediction strategy must not change the correct architectural result. In both cases the marker is not executed. These traces are D (derived), not O (observed).

## 6. Mathematical foundations

Use counts from the same interval, processor scope and branch population. Let `Ninst` = retired instructions, `b` = resolved conditional branches being assessed, `q` = correct predictions, `m` = misses, `p` = stipulated additional cycles per miss. All branch predictions in the simplified exercise have exactly one classified outcome. Counts are nonnegative integers; penalties are nonnegative. If b=0, no branch accuracy ratio exists; there are zero assessed misses.

| Metric | Formula | Condition |
|---|---|---|
| Correct + incorrect | q + m = b | Each branch classified once |
| Accuracy A | q/b | b > 0 |
| Miss rate | m/b = 1−A | b > 0 |
| Branch fraction F | b/Ninst | Ninst > 0; branches part of retired population in this model |
| Additional cycles | ΔC = m × p | Fixed, additive, non-overlapping penalty |
| CPI contribution | ΔC/Ninst | Ninst > 0 |
| Total cycles | C = Cbase + ΔC | Baseline excludes added penalties |
| CPI / IPC | C/Ninst; Ninst/C | Denominators positive |
| Time | C/f | Constant positive frequency f |

With b>0 and Ninst>0:

\[
\Delta CPI=\frac{m p}{N_{inst}}=\frac{b}{N_{inst}}\frac{m}{b}p=F(1-A)p
\]

Dimensions: branches/instruction × misses/branch × cycles/miss = cycles/instruction. Multiply percent values as fractions (90%=0.90). If penalties vary but are still non-overlapping, sum each specified penalty instead of multiplying by a constant. Do not simply sum penalties if their effects overlap or if the baseline already includes them. A real pipeline may recover some delay through parallel work; the simple expression is a constructed model, not a measured decomposition.

For an ideal initially empty five-stage single-issue batch, Cbase=Ninst+4 when Ninst>0. If the question explicitly ignores fill/drain and stipulates base CPI=1, Cbase=Ninst. These are different boundaries; do not mix them.

## 7. Mandatory worked examples

### 7.1 Ten-outcome trace

Actual outcomes: `T,T,N,T,N,N,T,T,N,T`.

| Branch # | Actual | Always N | Correct? | Always T | Correct? |
|---:|---|---|---|---|---|
| 1 | T | N | No | T | Yes |
| 2 | T | N | No | T | Yes |
| 3 | N | N | Yes | T | No |
| 4 | T | N | No | T | Yes |
| 5 | N | N | Yes | T | No |
| 6 | N | N | Yes | T | No |
| 7 | T | N | No | T | Yes |
| 8 | T | N | No | T | Yes |
| 9 | N | N | Yes | T | No |
| 10 | T | N | No | T | Yes |

Always N: 4 correct, 6 misses, A=4/10=40%. Always T: 6 correct, 4 misses, A=6/10=60%. At a stipulated three-cycle cost per miss, with no overlapping penalties:

| Strategy | Accuracy | Misses | Added cycles |
|---|---:|---:|---:|
| Always N | 40% | 6 | 18 |
| Always T | 60% | 4 | 12 |

Difference =18−12=6 cycles. Always T saves six added cycles on this trace under the given assumptions. Without baseline cycle count or clock period, we cannot infer whole-program speedup or time. The result is not a general claim that always T is superior.

### 7.2 Workload-level CPI

Given 200 retired instructions, 20 branches, 90% correct direction predictions, and 5 cycles per miss. Assume fixed non-overlapping penalties and base CPI=1 with fill/drain ignored.

1. Branch fraction =20/200=0.10.
2. Correct predictions =20×0.90=18; misses =20−18=2.
3. Added cycles =2×5=10.
4. Base cycles =200×1=200; total cycles=210.
5. CPI=210/200=1.05; IPC=200/210=20/21≈0.95238.
6. CPI contribution=0.10×0.10×5=0.05. Do not multiply by the branch fraction again after counting the two misses.

If the same hypothetical processor instead runs with zero misses and the same base 200 cycles, speedup relative to 210 cycles at equal frequency is 210/200=1.05×; time reduction is 10/210≈4.76%, not 5% (5% is the added cost relative to the baseline 200). At 2 GHz, the original 210-cycle interval is 105 ns. These are constructed quantities, not a benchmark.

### 7.3 Learning-notes starting prompt

The notebook specifies 100 retired instructions, 20 branches, 5 mispredictions, and 3 extra cycles per miss, no overlap. Before reading the answer, compute q, accuracy, misses, ΔC and ΔCPI.

Answer: q=15, A=15/20=75%, miss rate=25%, ΔC=5×3=15, ΔCPI=15/100=0.15. If baseline CPI is explicitly 1 ignoring fill/drain, total CPI=1.15. If initially empty five-stage ideal baseline is specified, C=104+15=119 and CPI=1.19. Without a given baseline, only the contribution is determined.

## 8. Guided paper experiment (no hardware required)

Use paper or a plain local text editor. Use only the synthetic listings and outcome streams in this lesson. No native execution, external accounts, privileged access or benchmarking. This experiment makes predictions testable as calculations without pretending to observe processor hardware.

1. Copy the fresh roadmap trace `N,N,T,N,T,T`. Create columns index, actual, predicted, match, cumulative misses.
2. Fill predicted=N for every row without looking at the key. Compare with actual and count each mismatch once.
3. Repeat with predicted=T. At two stipulated cycles per miss, calculate additional cycles for each policy.
4. Draw both paths for the branch fixture in section 5. Mark the wrong-path SW invalid for x6=0; identify its correct architectural behavior for x6=1.
5. Independently check against the answer below. Preserve the first attempt and any correction, then retest a fresh sequence.

**Expected key:** Actual sequence contains three N and three T. Always N has matches at 1,2,4; always T has matches at 3,5,6. Both have three correct, three misses, 50% accuracy and six added cycles. They need not tie on another sequence. Wrong-path store cannot commit because PC bypasses the store when x6=0. It may commit when x6=1 and execution reaches it. Architectural result is independent of which prediction policy was used for the same initial state.

Record the supplied inputs (S), your calculated results (D), and any unavailable processor observations (U with reason: paper experiment only). A written worksheet is evidence of your reasoning, but does not establish that a CPU performed these events. If you later run the module's authorized simulator labs, label only actually recorded tool outputs O with date, model and evidence path. Do not infer predictor internals from final state or assume Ripes implements a commercial dynamic predictor.

## 9. Engineering relevance, trade-offs and limitations

Branches occur in loops, parsing, validation, error handling and conditional processing. In CPU-bound code, repeated unpredictable decisions can reduce the amount of useful overlapping work. A workload with regular control flow may be easier to predict, but accuracy and cost depend on code, inputs and processor implementation. A CPU-intensive tokenizer or data-format decoder in an AI service may have substantial conditional processing. That does not establish branch prediction as its bottleneck: memory, I/O, scheduling, allocation and accelerator execution can dominate. AI model accuracy is not CPU branch prediction accuracy. Do not redesign code solely to reduce theoretical branch misses without measuring useful workload behavior in later modules.

| Trade-off | Benefit | Limitation |
|---|---|---|
| Speculate instead of always waiting | More useful work may overlap | Incorrect work consumes resources and requires recovery |
| More capable prediction logic | Can improve accuracy on suitable patterns | Area, energy, complexity and validation costs |
| Early target selection | May reduce front-end disruption | Depends on available information and implementation |
| Deeper execution overlap | More opportunities for throughput | Potentially more in-flight work to invalidate |
| Precise recovery | Preserves ISA correctness | Does not guarantee absence of internal side effects |

Do not equate the number of wrong-path instructions with exact lost cycles; front-end restart, memory latency and parallel work affect costs. Do not compare predictors using only overall accuracy if penalties differ. In module 17, investigate measurement boundaries, workload latency and throughput before diagnosing a hot path. The next lesson studies instruction-level parallelism and out-of-order scheduling. Detailed predictor algorithms, counters and security mitigation design are deferred.

## 10. Independent practice

Attempt all before consulting the key. These questions use synthetic data and stated mathematical assumptions.

1. Define prediction, speculation, resolution and recovery in one sentence each. Identify which determines architectural truth.
2. At PC=0x40, `bne x8,x0,target` with displacement −8. For x8=5 and x8=0, identify actual outcome, target, and next PC. If predicted N, identify the mismatch case.
3. For `T,N,T,T,N,T,N,N`, tally both static strategies and added cycles at p=4.
4. For `T,T,T,N,T`, do the same at p=2. Explain why the result does not imply universal superiority.
5. For 400 retired instructions, 80 branches, 85% accuracy, p=5 and base CPI=1 ignoring fill/drain, calculate q, m, ΔC, CPI and IPC.
6. For a five-stage ideal batch of 60 instructions, 12 branches, 3 misses and p=2, include fill/drain. Calculate total cycles, CPI and IPC.
7. For 150 instructions and no branches, give ΔC and accuracy. Is total CPI determined without baseline?
8. For 200 instructions, 40 branches and 4 misses with individual non-overlapping costs 2, 4, 3, 5 cycles, calculate accuracy and ΔCPI.
9. Why must a wrong-path store not commit? Can all internal effects necessarily be assumed to disappear?
10. If two processors have identical prediction accuracy but different frequencies, base CPI or miss penalties, can you infer equal service latency? Explain.
11. In section 5, change the prediction from N to T while preserving x6=0. Give final architectural memory, x8 and PC. What would change in the prediction comparison?
12. Explain why a wrong-path fetched instruction and an architectural NOP must not be counted in the same way when assessing retired instruction count.

### Answer key

1. Prediction chooses a likely path; speculation begins work before confirmation; resolution obtains actual outcome and successor; recovery invalidates incorrect work and redirects. Actual ISA semantics determine truth.
2. Target=0x38. x8=5: T, next PC=0x38, mismatch. x8=0: N, next PC=0x44, match.
3. Four T and four N: both 50%, four misses, 16 added cycles each.
4. Four T, one N. Always N: 20%, four misses, eight added cycles. Always T: 80%, one miss, two added cycles. This finite trace need not represent future branches.
5. q=68, m=12, ΔC=60, C=460, CPI=1.15, IPC=400/460=20/23≈0.86957.
6. Cbase=64, ΔC=6, C=70, CPI=70/60=7/6≈1.16667, IPC=60/70=6/7≈0.85714.
7. ΔC=0, accuracy undefined because denominator zero. Total CPI depends on baseline.
8. Accuracy=36/40=90%, ΔC=2+4+3+5=14, ΔCPI=14/200=0.07.
9. Store is not on correct architectural path; committing it would alter the specified program state. Internal effects can remain even though wrong-path architectural effects are prevented.
10. No; time depends on workload, total cycles, frequency and waiting outside CPU execution. Accuracy alone cannot determine these.
11. M32[0x1000]=3, x8=9, PC=0x2C. T prediction now matches. Final architectural state is unchanged relative to the original x6=0 case; the implementation's internal work may differ.
12. Invalidated wrong-path work does not retire; a valid executed NOP can retire despite no meaningful register update. Count completed architectural instructions for CPI.

## 11. Common misconceptions

| Misconception | Correction |
|---|---|
| A predictor decides the actual branch outcome. | Actual operand comparison and ISA rules decide it. |
| Prediction and speculative execution are identical. | Guessing and performing provisional work are distinct actions. |
| A correct guess immediately commits every younger instruction. | Normal dependencies, validity and retirement requirements remain. |
| Misprediction always rolls back the entire processor. | Necessary recovery invalidates wrong-path work; older valid effects are preserved. |
| No wrong-path architectural writes means no internal changes. | Internal effects may survive recovery. |
| Each miss costs exactly two cycles on every CPU. | Penalty depends on the model, implementation and workload. |
| 90% branch accuracy means 10% of all instructions are wrong. | Accuracy denominator is assessed branches, not all instructions. |
| High accuracy proves low latency. | Baseline, penalties, other stalls, frequency and workload matter. |
| All predictors are adaptive. | Fixed static strategies also exist. |
| Ripes animation measures commercial CPU latency. | Teaching model behavior is not a host hardware benchmark. |

## 12. Mastery assessment and remediation

Complete the following fresh gate without looking at answers. Preserve original work in [learning-notes.md](learning-notes.md). No assembly programming, live predictor inspection or security experiment is required.

**Gate A — tally:** Actual sequence `T,N,N,T,N,T,T,N,T`. Calculate both always-N and always-T accuracy and misses, then their added cycle costs with p=3. Explain which strategy is better on this trace and why it is not universally better.

**Gate B — workload:** A workload has 240 retired instructions, 36 conditional branches, 30 correct predictions, 4 cycles per miss, and a stipulated initially empty five-stage ideal baseline. Calculate branch accuracy, miss fraction among branches, ΔC, ΔCPI, total cycles, CPI and IPC. At 2 GHz, calculate interval time. All penalties are non-overlapping; no other stalls.

**Gate C — architectural recovery:** At PC=0x80, `beq x7,x0,skip` with target 0x88, x7=0. At 0x84 a younger `sw x6,0(x5)` would store 11 at 0x2000 (initial word 4, x5=0x2000, x6=11). At 0x88 `addi x8,x0,2`; stop before 0x8C. Draw both predicted and actual paths assuming predicted N. Mark which operations may retire and the corrected PC. Give final memory and x8, and explain why architectural correctness does not imply absence of microarchitectural effects. Repeat prediction T for the same initial state.

**Gate D — engineering reasoning:** Describe static versus dynamic prediction without naming a vendor algorithm. Explain the difference between prediction and speculative execution, why a higher prediction accuracy alone cannot establish service latency, and why a wrong-path store cannot commit. Identify which observations would be unknown in this paper activity.

### Mastery key (after attempt)

A: five T and four N. Always N q=4,m=5,A=4/9≈44.44%, ΔC=15. Always T q=5,m=4,A=5/9≈55.56%, ΔC=12. Always T has three fewer added cycles for this particular trace.

B: m=36−30=6, A=30/36=5/6≈83.33%, miss rate=1/6≈16.67%; ΔC=24, ΔCPI=24/240=0.10. Cbase=244; C=268; CPI=268/240=67/60≈1.11667; IPC=240/268=60/67≈0.89552. Time=268/(2×10^9)=134 ns.

C: Predicted path 0x80→0x84; actual 0x80→0x88→0x8C. Invalidate the speculative store and redirect to 0x88. Only BEQ and ADDI retire in this bounded batch; final memory word=4, x8=2, final PC=0x8C. A T prediction matches but does not change these results. Some internal effects of speculative work may remain, so architectural correctness is not a claim of complete internal rollback.

D: Static policy fixed, dynamic adapts using execution information. Prediction is a guess, speculation is work under an unconfirmed assumption; actual outcome remains authoritative. Other latency factors matter; wrong-path store cannot affect architectural memory. Live predictor state, actual penalty, real CPU timing and hardware observations are U, not measured here.

| Core competency | Evidence for score 2 | Remediation if incomplete |
|---|---|---|
| Prediction tally | Gate A correct with counts and denominator | Rebuild the table using a new trace |
| Penalty arithmetic | Gate B correct with fill/drain and time units | Revisit lesson 10 and sections 6–7 |
| Prediction versus truth | Gate C correct PC paths and final state | Revisit lessons 06–08 and draw both paths |
| Recovery and architectural correctness | Gate C and D explain invalidation and possible internal effects | Revisit sections 4–5; retell without notes |
| Engineering limits and evidence | Gate D distinguishes model, observations and workload variation | Revisit section 9 and notebook evidence rules |

Score 0/1/2 per competency. Score 2 for the lesson only when all core competencies are independently correct with reasoning. Do not average away a failure or treat a copied key as mastery. Fresh retest if needed: outcomes `N,T,T,N,T,N,N,T`, p=3 (both policies 4 misses, 12 added cycles); 120 instructions, 24 branches, 6 misses, p=2, baseline CPI=1 ignoring fill/drain (C=132, CPI=1.1); use section 5 with x6=2 (actual N, memory=7). Correct safety or evidence issues before proceeding.

## 13. Learning notes and completion checklist

Use [learning-notes.md](learning-notes.md), section 5.12. Record your own definition, one annotated match/mismatch diagram, the notebook's 100-instruction calculation, one independent attempt and correction, the distinction between architectural and internal state, and the downstream connection to module 17. Distinguish source facts, educational simplifications and engineering recommendations. Add an evidence path for the actual worksheet, not an invented simulator screenshot. Use the notebook's source register fields when required.

- [ ] I can distinguish prediction, speculation, actual resolution, recovery and retirement.
- [ ] I can identify fall-through and target addresses and compute actual RV32I next PC.
- [ ] I can compare both static strategies on a fresh trace and explain dynamic prediction intuition.
- [ ] I can compute accuracy, miss rate, added cycles, CPI contribution and total CPI with stated boundaries.
- [ ] I can explain wrong-path invalidation and why internal effects may persist.
- [ ] I can explain workload dependence, limitations and engineering relevance without claiming benchmarks.
- [ ] I have recorded independent reasoning, correction and retest where needed; evidence classifications and safety rules are satisfied.

No checklist item is pre-completed. Once each core competency reaches score 2, proceed to [13-superscalar-and-out-of-order-execution-intuition.md](13-superscalar-and-out-of-order-execution-intuition.md). That lesson extends overlap and speculation to multiple issue, independent operations, scheduling and retirement. Do not advance if the distinction between an actual branch outcome and a predicted path is unresolved.
