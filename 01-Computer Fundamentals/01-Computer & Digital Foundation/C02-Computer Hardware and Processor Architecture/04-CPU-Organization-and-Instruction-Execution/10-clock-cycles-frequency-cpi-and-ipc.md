# 10 — Clock Cycles, Frequency, CPI and IPC

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Depth:** Master processor-performance arithmetic and measurement boundaries; introductory implementation and engineering trade-offs. Detailed benchmarking is deferred.

## 1. Introduction

In the previous lessons, you learned how a processor fetches instructions, identifies operands, computes results, accesses data memory when necessary, and updates architectural state. You also learned how to count the instructions actually executed along a program's control-flow path. The next question is: **how much time does that work take?**

A processor's clock provides a timing reference for synchronous circuits. Clock frequency tells you how frequently clock periods occur, not how much useful work is completed during each period. One processor may need many cycles to complete a workload; another may complete the same workload using fewer cycles. A processor that operates at a lower frequency can therefore finish earlier.

This lesson separates three factors: the number of instructions completed, the average cycles consumed per completed instruction, and the duration of a clock cycle. Together, these factors provide a mathematical model for CPU execution time. The model is extremely useful, but it does not automatically describe the total time of an application, a network request or an AI inference pipeline.

### 1.1 Why it matters

An engineer must be able to distinguish a real performance improvement from a misleading measurement. A high clock frequency does not prove that a processor is fast for a specific workload. A high instruction completion rate does not prove that an application completes more useful tasks per second. A faster processor might not improve a service waiting primarily for a network or a storage device.

The concepts in this lesson form a foundation for later studies of pipelining, branch prediction, instruction-level parallelism, CPU utilization, memory bottlenecks and AI infrastructure performance. At this stage, the objective is correct reasoning with small, transparent models, not benchmarking a physical computer.

### 1.2 Learning objectives

By the end of this lesson, you should independently be able to:

- Explain a clock cycle, rising edge, clock period and clock frequency.
- Convert between Hz, MHz, GHz, seconds, milliseconds, microseconds and nanoseconds.
- Distinguish static instruction count from dynamic retired instruction count.
- Define and calculate cycles per instruction (CPI) and instructions per cycle (IPC).
- Derive the processor execution-time equation and verify its units.
- Calculate aggregate CPI and IPC from unequal execution phases.
- Compare processors by execution time, speedup and latency reduction rather than frequency alone.
- Distinguish latency, instruction throughput and useful workload throughput.
- Recognize invalid or undefined ratios and identify inconsistent measurement boundaries.
- Explain the limits of simulator timing, core-count comparisons and constant-frequency assumptions.

### 1.3 Prerequisites and readiness check

Recall the clocked registers and clock edges from `03-Digital-Logic-and-Computer-Building-Blocks/`, the powers of ten and numerical conversions from `00-Stage-0-Overview/` and `02-Number-Systems-and-Digital-Data-Representation/`, and the functional execution and dynamic instruction paths from lessons 06–09 of this module.

Attempt these questions without reading the answers first.

| Question | Expected answer / remediation |
|---|---|
| What happens to an enabled rising-edge register? | It captures its selected input at the active edge, subject to timing requirements. Revisit module 03. |
| How many seconds are in 1 millisecond? | 0.001 s; revisit powers of ten. |
| What is 3 × 10⁹? | 3,000,000,000. |
| What is 12 divided by 8? | 1.5. |
| A branch skips one of eight listed instructions, and all others execute once. How many instructions execute? | Seven, including the executed branch. Revisit lessons 06 and 09. |
| Is the five-part execution model necessarily five cycles? | No; revisit lesson 08. |

All six concepts should be independently understood before working on the calculations. If necessary, repeat a similar question using different numbers. Do not move directly to performance comparisons if division, unit conversions or dynamic counts remain uncertain.

### 1.4 Technical scope and assumptions

- **Master now (M):** period and frequency, counts, CPI, IPC, execution time, weighting, speedup, latency versus throughput, zero cases, evidence boundaries.
- **Introductory (I):** critical paths, stalls, overlap, instruction-level parallelism, frequency variation, power and thermal considerations, multicore measurement boundaries.
- **Defer (D):** pipeline scheduling and hazard arithmetic to lesson 11; branch prediction to lesson 12; superscalar and out-of-order details to lesson 13; cores and hardware threads to lesson 14; detailed memory mechanisms to module 05; host performance measurement and reproducibility to module 17.

The arithmetic is applicable across instruction sets when counts and time intervals are defined consistently. Instruction examples retain the module's RV32I base integer ISA v2.1 conventions: 32-bit integer registers, four-byte instructions in our base-only fixtures, `x0` fixed at zero, no general integer condition-code register, and aligned synthetic data accesses. Where used, the educational implementation is the Ripes RV32 single-cycle processor with optional extensions disabled. Unless explicitly recorded as an observation by the learner, all counts and timings in this lesson are illustrative assumptions or derived predictions, not hardware measurements.

## 2. The clock: a timing reference for computation

### 2.1 From clock edges to cycles

A synchronous digital circuit uses a repeating signal to coordinate updates to its stored state. A typical diagram shows a signal alternating between low and high. A rising edge is a transition from low to high; a falling edge is the opposite transition. An edge is an event, not a complete period.

A **clock cycle** is one full period of that signal, measured between equivalent points, such as one rising edge and the next rising edge. Between active edges, combinational circuitry has time to propagate inputs through gates, multiplexers and arithmetic units. Clocked state elements capture new values at the appropriate edges in a properly designed circuit.

In the simple single-cycle datapath from lesson 02, the time between edges must allow the required instruction logic to settle. A load may pass through instruction fetch, decode, register reads, address generation, data-memory access and result selection before the destination register is updated. Those functional responsibilities need not each occupy their own cycle. An implementation with a different internal organization can distribute or overlap these responsibilities.

The module's original conceptual clock illustration is:

```text
Clock:      _|‾|_|‾|_|‾|_|‾|_
             ^   ^   ^   ^     rising edges
             |<T>|             one period
CPU time:    [ N × CPI cycles ] / f
```

The drawing is schematic, not an electrical measurement. The period `T` is measured between equivalent edges. Four rising edges delimit three complete intervals if the measurement starts at the first and ends at the fourth. Always specify boundaries; simply counting marks on a drawing can introduce an off-by-one error.

```text
Boundary:      E0        E1        E2        E3
                |---------|---------|---------|
Cycle interval:     1         2         3
Elapsed time:                  3T
```

The second diagram is a separate counting example. The intervals have equal duration only under the constant-period assumption.

### 2.2 Clock frequency

**Frequency** is the number of clock periods per second, expressed in hertz (Hz). If `f = 1 Hz`, one period occurs per second. If `f = 1 GHz`, one billion periods occur per second.

The clock frequency is not the frequency of instruction completion. During a particular period a processor might complete no architectural instruction, one instruction or several instructions, depending on its organization and current workload. Do not multiply frequency by core count and call the result the frequency of a single processor core.

### 2.3 Clock period

The **period**, denoted by `T`, is the time required for one clock cycle. If `f` is expressed in cycles per second:

$$T = \frac{1}{f}$$

The unit of `T` is seconds per cycle. Conversely, `f = 1/T` for a positive constant period. Frequency and period are inversely related: doubling the frequency halves the period. This fact alone does not imply that total program execution time halves, because the total number of required cycles may differ.

### 2.4 SI unit conversions

| Quantity | Unit | Meaning in base units |
|---|---|---|
| Frequency | Hz | 1 cycle per second |
| Frequency | kHz | 10³ Hz |
| Frequency | MHz | 10⁶ Hz |
| Frequency | GHz | 10⁹ Hz |
| Time | s | 1 second |
| Time | ms | 10⁻³ s |
| Time | μs | 10⁻⁶ s |
| Time | ns | 10⁻⁹ s |
| Time | ps | 10⁻¹² s |

These are decimal SI prefixes, not binary storage prefixes. A gigahertz is one billion cycles per second, not 2³⁰ cycles per second. To convert seconds into nanoseconds, multiply by 10⁹. To convert nanoseconds into seconds, multiply by 10⁻⁹.

#### Worked unit conversion A: 2 GHz

1. Convert frequency: `2 GHz = 2 × 10⁹ Hz`.
2. Take the reciprocal: `T = 1/(2 × 10⁹) s`.
3. Rewrite: `T = 0.5 × 10⁻⁹ s`.
4. Convert to nanoseconds: `T = 0.5 ns`.

#### Worked unit conversion B: 500 MHz

1. `500 MHz = 500 × 10⁶ Hz = 0.5 × 10⁹ Hz`.
2. `T = 1/(0.5 × 10⁹) s = 2 × 10⁻⁹ s`.
3. Therefore, `T = 2 ns`.

#### Worked unit conversion C: period of 250 ps

1. `250 ps = 250 × 10⁻¹² s = 0.25 ns`.
2. `f = 1/(250 × 10⁻¹²) Hz = 4 × 10⁹ Hz`.
3. Therefore, `f = 4 GHz`.

A convenient shortcut for positive frequencies is `T(ns) = 1 / f(GHz)`. The numbers in parentheses indicate the units required by the shortcut. The reciprocal of 500 MHz is **not** 0.002 ns; either convert to GHz first or use `T(ns) = 1000 / f(MHz)`.

| Frequency | Clock period |
|---|---:|
| 250 MHz | 4 ns |
| 500 MHz | 2 ns |
| 1 GHz | 1 ns |
| 2 GHz | 0.5 ns |
| 2.5 GHz | 0.4 ns |
| 4 GHz | 0.25 ns |

## 3. Measuring the amount of work: instruction count and cycle count

### 3.1 Static versus dynamic instruction count

The static instruction count describes the encoded instructions in a specified listing or code region. The dynamic instruction count describes executions along the actual control-flow path; the same static instruction can contribute repeatedly when encountered in a loop. Assembly directives and labels are not executed instructions. A branch that executes and chooses not to redirect control still contributes to the dynamic count.

For performance calculations in this lesson, use **retired architectural instructions**, meaning instructions that have reached the implementation's architectural completion point. A processor may internally fetch, decode or execute instructions speculatively that are later discarded. These wrong-path operations do not contribute to the retired instruction count, although their processing can consume resources and cycles. Also, internal micro-operations are not automatically counted as distinct architectural instructions.

Recall the two variants from lesson 06:

| Input data words | Branch outcome | Dynamic instructions retired in the defined successful fixture | Final output word |
|---|---|---:|---:|
| 7 and 3 | Not taken | 8 | 10 |
| 4 and 4 | Taken | 7 | 8 |

The branch skips the decrement in the second variant. These are the predicted counts for the fixture when stopped before the next instruction after the defined sequence; no start-up or stop-marker instruction is counted. They are not measured hardware counter results. The two variants also use different inputs, so this is an example of path-dependent work, not a speed comparison of two processors solving an identical task.

### 3.2 Cycle count

Let `C` be the number of cycles counted in a specified interval and processor context. Let `N` be the number of retired architectural instructions counted over that same interval and compatible context.

A processor can consume cycles even when no new instruction retires. It may be waiting for data or filling an execution pipeline. A clock cycle can also include the completion of more than one instruction. Therefore, `C` is not generally equal to `N`.

Consider this artificial retirement schedule, for which the measurement begins at E0 and ends at E4:

| Counted cycle | Number of instructions retired during the interval | Cumulative retired instructions |
|---:|---:|---:|
| 1 | 0 | 0 |
| 2 | 1 | 1 |
| 3 | 2 | 3 |
| 4 | 1 | 4 |

Total `C = 4`; total `N = 4`. There is no requirement that each individual cycle completed one instruction. This example represents a hypothetical organization capable of retiring more than one instruction per cycle, not the required single-cycle Ripes model. The internal mechanisms permitting overlap and multiple completion are addressed later.

### 3.3 Measurement contract

Before dividing counts, write down what they represent:

| Field | Question to resolve |
|---|---|
| Workload | Which program, input and output condition define the work? |
| Start boundary | Which event starts counting? |
| End boundary | Which event stops counting? Are initialization and termination included? |
| Instruction event | Are these retired architectural instructions, not fetched instructions or micro-operations? |
| Cycle event | Are these actual core cycles, reference cycles, simulator cycles or another event? |
| Context | Does the instruction count refer to the same core/thread scope as the cycles? |
| Frequency | Is the frequency constant, a consistently computed effective rate, or unknown? |
| Evidence | Is each value supplied, derived or actually observed? |

Real processors provide different counter events. A count of reference-clock ticks is not necessarily a count of core clock cycles; the core clock may change independently. Some performance tools count unhalted cycles, and some counter events depend on the processor model or active threads. Do not combine a per-thread instruction count with an unrelated system-wide cycle count and present the ratio as that thread's CPI. Detailed event selection belongs to module 17.

## 4. CPI: Cycles Per Instruction

### 4.1 Definition

**Cycles Per Instruction (CPI)** is the average number of counted cycles per retired instruction over a defined interval:

$$\mathrm{CPI} = \frac{C}{N}, \qquad N > 0$$

Its unit is cycles per instruction. CPI is an aggregate ratio, not necessarily the latency of any individual instruction. A fractional result is perfectly meaningful because it is an average.

Example: if 12 instructions retire during 18 counted cycles, CPI = 18/12 = 1.5 cycles/instruction. It does not imply that each individual instruction occupied exactly 1.5 cycles.

### 4.2 Interpreting CPI

| Retired instructions N | Counted cycles C | CPI | Interpretation within the interval |
|---:|---:|---:|---|
| 8 | 8 | 1 | One cycle per instruction on average |
| 8 | 16 | 2 | Two cycles per instruction on average |
| 8 | 4 | 0.5 | Two instructions per cycle on average |

A CPI below 1 does not mean that a clock cycle has been split into partial cycles. It means that multiple completions are possible in some counted cycles. A CPI of 1 does not guarantee that every instruction retired in one cycle; consider the schedule in §3.2.

CPI depends on the implementation and workload. Longer waits for operands or memory, instruction dependencies, or a disrupted instruction stream can increase the observed CPI. Overlap and parallel execution can reduce it. These are conceptual explanations; later lessons describe their mechanisms.

## 5. IPC: Instructions Per Cycle

**Instructions Per Cycle (IPC)** is the average number of architectural instructions retired per counted cycle:

$$\mathrm{IPC} = \frac{N}{C}, \qquad C > 0$$

Its unit is instructions per cycle. For 12 retired instructions and 18 cycles, IPC = 12/18 = 2/3 ≈ 0.6667 instructions/cycle.

For the same strictly positive counts `N` and `C`, CPI and IPC are reciprocals:

$$\mathrm{CPI}\times\mathrm{IPC} = \frac{C}{N}\times\frac{N}{C}=1$$

$$\mathrm{IPC} = \frac{1}{\mathrm{CPI}}$$

The identity does not permit mixing ratios measured on different intervals, workloads, counter events, or core/thread scopes. Nor does it permit averaging arbitrary ratios before inverting them.

| CPI | Equivalent IPC for matching nonzero counts |
|---:|---:|
| 4 | 0.25 |
| 2 | 0.5 |
| 1.5 | 2/3 |
| 1 | 1 |
| 0.5 | 2 |

### 5.1 Boundary and zero cases

| N | C | CPI | IPC | Interpretation |
|---:|---:|---|---|---|
| 10 | 20 | 2 | 0.5 | Ordinary valid interval |
| 0 | 20 | Undefined | 0 | Counted cycles but no completed instructions |
| 0 | 0 | Undefined | Undefined | Empty interval |
| 10 | 0 | Algebraically 0 | Undefined | Investigate inconsistent scope, counter resolution or boundaries; do not infer infinite throughput |

A positive instruction count with zero cycles is not a meaningful positive-duration execution of those instructions in the intended teaching model. Negative counts are invalid for this lesson. A nonpositive frequency cannot be used in the constant-frequency timing equation. Do not substitute zero for an undefined ratio merely to complete a table.

## 6. The CPU execution-time equation

### 6.1 Derive the formula rather than memorize it

Define `t` as the elapsed time of the counted CPU-cycle interval under our constant-frequency model. We know:

- `C = N × CPI`, for `N > 0`.
- `T = 1/f`, for `f > 0`.
- `t = C × T`, if all counted cycles have the stated duration and account for that interval.

Substituting these relations gives:

$$t = C\times T = \frac{C}{f} = N\times\mathrm{CPI}\times T = \frac{N\times\mathrm{CPI}}{f}$$

The last two forms assume a defined CPI. If no instructions retire, but a positive number of cycles is counted, calculate time directly from `C/f` rather than multiplying zero by undefined CPI.

The dimensional check is important:

```text
instructions × (cycles / instruction) × (seconds / cycle)
             = seconds
```

Or use `cycles ÷ (cycles / second) = seconds`. Units cancel. If you calculate cycles multiplied by frequency, the resulting units do not represent a duration. This is one way to identify an incorrect formula before using it.

### 6.2 Formula reference

| Required quantity | Formula | Conditions / interpretation |
|---|---|---|
| Period T | 1/f | f > 0 |
| Cycle count C | N × CPI | CPI defined for same N |
| CPI | C/N | N > 0 |
| IPC | N/C | C > 0 |
| Execution time t | C/f | f > 0; matching cycle interval |
| Execution time t | N × CPI/f | N > 0; constant or consistent effective f |
| Instruction throughput Q | N/t = IPC × f | t > 0; compatible interval and positive C |

These formulas can be rearranged to determine unknown quantities. For example, if `t = 0.2 s` at `f = 2 GHz`, the counted cycles under the model are `C = t × f = 0.2 × 2 × 10⁹ = 400 million cycles`.

### 6.3 Worked example 1 — derive all performance quantities

The supplied workload retires 600 million instructions in 900 million cycles at a constant 3 GHz.

**Step 1 — write the quantities with units.**

- `N = 600 × 10⁶ instructions`.
- `C = 900 × 10⁶ cycles`.
- `f = 3 × 10⁹ cycles/s`.

**Step 2 — calculate CPI.**

`CPI = (900 × 10⁶)/(600 × 10⁶) = 900/600 = 1.5 cycles/instruction`.

**Step 3 — calculate IPC.**

`IPC = 600/900 = 2/3 ≈ 0.6667 instructions/cycle`.

**Step 4 — calculate period.**

`T = 1/(3 × 10⁹) s = (1/3) ns ≈ 0.3333 ns`.

**Step 5 — calculate time.**

`t = (900 × 10⁶)/(3 × 10⁹) = 300 × 10⁻³ s = 0.3 s`.

**Step 6 — verify independently.**

`N × CPI = 600 million × 1.5 = 900 million cycles`.

Then `N × CPI/f = 0.3 s`, matching the direct calculation. Instruction throughput is `600 million / 0.3 s = 2 billion instructions/s`, also equal to `(2/3) × 3 GHz`.

Keep exact fractions in intermediate calculations when practical; round only the reported result.

## 7. Comparing processors fairly

### 7.1 Worked example 2 — a lower frequency can finish sooner

Two hypothetical processors execute the same workload with the same dynamic count of one billion instructions. Processor A operates at 4 GHz with CPI=2. Processor B operates at 3 GHz with CPI=1.2. All values refer to matching intervals and constant frequencies. The result of the workload is the same on both processors.

| Quantity | Processor A | Processor B |
|---|---:|---:|
| Retired instructions N | 1,000,000,000 | 1,000,000,000 |
| Frequency f | 4 GHz | 3 GHz |
| Clock period T | 0.25 ns | 1/3 ns |
| CPI | 2 | 1.2 |
| IPC | 0.5 | 5/6 |
| Total cycles C | 2,000,000,000 | 1,200,000,000 |
| Execution time t | 0.5 s | 0.4 s |

**Processor A:** `C = 10⁹ × 2 = 2 × 10⁹`; `t = (2 × 10⁹)/(4 × 10⁹) = 0.5 s`.

**Processor B:** `C = 10⁹ × 1.2 = 1.2 × 10⁹`; `t = (1.2 × 10⁹)/(3 × 10⁹) = 0.4 s`.

```text
Illustrative CPU time for the same workload
A  |=========================|  0.50 s
B  |====================|       0.40 s
    0                         0.50 s
```

B has a longer clock period, but it needs fewer counted cycles. It finishes first. The bar lengths encode duration, not frequency.

### 7.2 Speedup versus latency reduction

For the same completed work, define the speedup relative to the baseline as:

$$\mathrm{Speedup} = \frac{t_{\mathrm{baseline}}}{t_{\mathrm{new}}}$$

In the example, `0.5/0.4 = 1.25`. B is 1.25 times as fast as A in terms of reciprocal execution time for this workload. Its relative performance increase is `(1.25 − 1) × 100% = 25%`.

The reduction in execution time uses the baseline **time** in the denominator:

$$\mathrm{Time\ reduction}(\%) = \frac{t_{\mathrm{baseline}}-t_{\mathrm{new}}}{t_{\mathrm{baseline}}}\times 100$$

`(0.5 − 0.4)/0.5 × 100 = 20%`.

These statements are both correct: 25% greater reciprocal-time performance and 20% less execution time. They describe different ratios. A speedup of 2× corresponds to half the time (50% reduction), not a 100% reduction. Speedup comparisons require positive times and equivalent completed work.

### 7.3 Instruction count may differ across implementations or builds

The previous example fixes `N` to isolate CPI and frequency. In a real workload, different compilers, libraries, ISA extensions and algorithms can lead to different dynamic counts. Compare completion of the same useful workload rather than insist that `N` always be the same.

For a hypothetical equal-result calculation:

| Quantity | Build A | Build B |
|---|---:|---:|
| Retired instructions | 100 million | 150 million |
| CPI | 2 | 1 |
| Frequency | 2 GHz | 2 GHz |
| Cycles | 200 million | 150 million |
| Time | 0.1 s | 0.075 s |

Build B retires more instructions but completes the work in less time under these assumptions. The speedup is `0.1/0.075 = 4/3`, and execution time falls by 25%. This is a counterexample to the claim that fewer instructions always imply faster execution.

## 8. Aggregate CPI and IPC: combining phases correctly

### 8.1 Worked example 3 — weighted CPI

A program has two sequential, nonoverlapping phases measured with compatible counters:

| Phase | Instructions N | CPI | Cycles C = N × CPI |
|---|---:|---:|---:|
| 1 | 100 | 1 | 100 |
| 2 | 50 | 4 | 200 |
| Combined | 150 | To calculate | 300 |

First sum the raw counts: `N_total = 100 + 50 = 150` and `C_total = 100 + 200 = 300`. Then divide:

`CPI_total = 300/150 = 2 cycles/instruction`.

`IPC_total = 150/300 = 0.5 instructions/cycle`.

The arithmetic mean of the two phase CPIs is `(1 + 4)/2 = 2.5`, which is incorrect here because the phases retire different numbers of instructions. Each instruction, not each phase, contributes the appropriate weight.

For phases indexed by `i`, with positive total instruction count:

$$\mathrm{CPI}_{\mathrm{total}} = \frac{\sum_i C_i}{\sum_i N_i}$$

If each included phase has positive instruction count, this is also:

$$\mathrm{CPI}_{\mathrm{total}} = \frac{\sum_i N_i\times\mathrm{CPI}_i}{\sum_i N_i}$$

The symbol `Σ` means add the values over all included phases. The subscript `i` identifies a particular phase. The weights in this second formula are instruction counts. If a phase has zero retired instructions but consumes cycles, keep its cycles in the first formula; do not discard them or multiply zero by undefined CPI.

### 8.2 Why the unweighted mean IPC is also wrong

The phase IPCs are `100/100 = 1` and `50/200 = 0.25`. Their arithmetic mean is `0.625`, not the correct aggregate IPC of `0.5`. IPC is weighted by cycle counts, when each phase IPC is defined:

$$\mathrm{IPC}_{\mathrm{total}} = \frac{\sum_i N_i}{\sum_i C_i} = \frac{\sum_i C_i\times\mathrm{IPC}_i}{\sum_i C_i}$$

For the example: `(100 × 1 + 200 × 0.25)/300 = 150/300 = 0.5`. The reciprocal of aggregate CPI is again the aggregate IPC because both use identical totals. The reciprocal of the unweighted mean CPI would not provide the correct result.

Prefer summing raw counts first. This method does not require every phase to have a defined CPI or IPC; only the relevant total denominator must be positive. Only aggregate nonoverlapping intervals with compatible counter scope. Do not add simultaneous thread cycle counts and call them elapsed core cycles without an explicit metric definition.

## 9. Worked example 4 — the single-cycle teaching model

Suppose eight instructions complete in exactly eight counted active cycles of the simple RV32I single-cycle model, with no additional initialization, termination or stall cycles in the selected interval.

| Quantity | Derived value |
|---|---|
| N | 8 retired instructions |
| C | 8 counted active cycles |
| CPI | 8/8 = 1 |
| IPC | 8/8 = 1 |
| Hardware frequency | Unknown / not assigned by the model |
| Physical CPU time | Cannot be derived without a justified period |

If a separate hypothetical model explicitly specifies a period of 10 ns, then the predicted interval would be `8 × 10 ns = 80 ns`. This is a calculation using an assumed period, not a property measured in Ripes.

The clock button and animation speed in an educational simulator govern simulation progress. They do not tell you the physical clock rate of an implementation of that processor, and the host computer's time spent rendering the simulation is not the simulated processor's physical execution time. Reset and stop behavior may also influence the simulator counters. Verify the boundaries before interpreting the displayed CPI.

## 10. Latency and throughput

### 10.1 Two different performance questions

**Latency** is the time from the defined start of an operation to its completion. **Throughput** is the amount of completed work per unit time. Always specify the unit of work: instructions, jobs, records, requests or tokens, for example.

Imagine a three-step abstract work process. One task takes three equal time units to traverse all steps. With overlap, a second task may begin before the first finishes. After the initial filling period, one task can complete each time unit even though each task still takes three units to traverse the process.

```text
Time unit          1     2     3     4     5
Task A            step1 step2 step3
Task B                  step1 step2 step3
Task C                        step1 step2 step3
Completed tasks              A     B     C
```

This is an abstract analogy, not a CPU pipeline specification. For the shown three tasks, the total time is five units and average throughput is 3/5 tasks per unit. After filling, the shown completion rate is one per unit. Each individual task has latency of three units. Throughput over a finite interval includes the initial fill and final drain if those are within the chosen boundaries. This distinction prepares you for lesson 11.

### 10.2 Instruction throughput

At constant `f`, with matching positive counted cycles and positive elapsed time:

$$Q_{\mathrm{instructions}} = \frac{N}{t} = \frac{N}{C}\times f = \mathrm{IPC}\times f$$

Unit check: `(instructions/cycle) × (cycles/second) = instructions/second`.

For `IPC = 1.5` and `f = 2 GHz`, the instruction throughput is `3 × 10⁹ instructions/s` within the model. That result is not equivalent to three billion application tasks per second. Instructions accomplish different amounts of useful work, and a task can require many instructions, accelerators, external services or waiting.

### 10.3 Application example: useful work versus raw instruction rate

Suppose two systems finish the same type of job, with the same required output quality, using the following illustrative counts over one second. Both counts refer to their complete respective intervals.

| Metric | System A | System B |
|---|---:|---:|
| Retired instructions per second | 2 billion | 1.5 billion |
| Successfully completed jobs per second | 100 | 150 |
| Average retired instructions per successful job (aggregate ratio) | 20 million | 10 million |

B completes more useful jobs despite having lower instruction throughput. The aggregate instructions/job ratio includes all counted activity in the specified interval, not a direct measurement of the latency of an individual job. In a concurrent system, dividing one second by 150 jobs does not automatically give each job's latency. Track the workload's actual outcome and time boundaries.

## 11. Frequency variation, CPU time and wall-clock time

### 11.1 Variable frequency: an introductory model

Real processors may adjust frequency in response to workload, power limits, temperature and policy. The simple formula `t = C/f` requires a constant frequency or a consistently calculated effective frequency for the same elapsed cycle interval. A nominal advertised frequency or the frequency displayed at a single moment may not be appropriate.

For two consecutive phases with constant frequency in each, sum their individual times:

$$t_{\mathrm{total}} = \frac{C_1}{f_1} + \frac{C_2}{f_2}$$

Illustrative example:

| Phase | Cycles | Frequency | Time |
|---|---:|---:|---:|
| 1 | 100 million | 2 GHz | 0.05 s |
| 2 | 100 million | 1 GHz | 0.10 s |
| Total | 200 million | Effective rate to calculate | 0.15 s |

The consistently defined effective frequency for this entire cycle interval is `200 million / 0.15 s = 4/3 GHz`. The unweighted average of 2 GHz and 1 GHz is 1.5 GHz; using it here would incorrectly predict about 0.1333 s. If the frequency or measurement scope is unknown, report the unknown instead of inserting an assumed value and presenting it as observed.

### 11.2 CPU time is not automatically application response time

Wall-clock time is elapsed real time from a chosen external start to end. The CPU may perform some of the work, while other portions are spent waiting for I/O (input/output), network responses, storage, scheduling or another processor. A cycle count that excludes halted or unscheduled time cannot by itself measure the entire application response time. Aggregated CPU time across multiple concurrently active threads may also exceed the wall-clock time.

Consider a simplified, sequential request with 40 ms of local CPU processing, 150 ms of external-service waiting, and 10 ms of other nonoverlapping overhead. The illustrative end-to-end latency is `40 + 150 + 10 = 200 ms`. If local CPU processing becomes twice as fast while the other quantities remain unchanged, latency becomes `20 + 150 + 10 = 180 ms`: a 10% end-to-end reduction, even though CPU processing time fell by 50%. Actual concurrent systems can have overlapping phases; do not add every component duration blindly.

### 11.3 More cores do not automatically reduce one task's latency

A core is a processor execution resource capable of running instructions. Increasing core count can improve throughput for independent workloads or a task that can exploit parallelism. It does not guarantee that a single sequential instruction stream finishes proportionally faster. Shared resources, synchronization, communication and serial portions of a workload can limit gains. The details of cores and hardware threads are covered in lesson 14. At this stage, distinguish per-core measurements from whole-system measurements.

## 12. Engineering trade-offs and downstream relevance

| Design or workload change | Potential effect | Important limitation |
|---|---|---|
| Increase clock frequency | Shorter period | Power, temperature, timing constraints and changing CPI may limit improvements |
| Improve instruction overlap or multiple issue | Lower aggregate CPI for suitable work | Dependencies, resource limits and extra hardware complexity |
| Reduce memory stalls | Fewer wasted cycles in affected workloads | Depends on access patterns, memory hierarchy and costs |
| Use a different algorithm or compiler optimization | Different instruction count and possibly CPI | Must preserve required results, accuracy and constraints |
| Increase core count | Higher potential throughput | Parallel work must exist; sharing and coordination may limit scaling |

These are not universal prescriptions. For example, clock frequency and power are related, but no fixed power or temperature change can be inferred from frequency alone without information about voltage, activity, architecture and cooling. A single-cycle implementation is simple to reason about, but its clock period must accommodate its slowest required path. A design that subdivides the path may achieve a shorter period at the expense of additional stages, control and other overheads.

### 12.1 Connections to later engineering disciplines

- **Software and backend engineering:** distinguish computational work from response time; compare changes using equivalent workload results.
- **Data engineering:** reason about CPU processing versus storage and network waits when transforming records.
- **DevOps, SRE and distributed systems:** relate per-resource utilization and throughput to service-level latency and capacity without treating them as identical metrics.
- **Machine learning and deep learning:** compare preprocessing or CPU inference paths using the same model requirements and output quality, not raw instruction counts alone.
- **MLOps and AI infrastructure engineering:** separate CPU-side orchestration, model execution, accelerator activity and external API latency. Later metrics such as requests/s, tokens/s, latency distributions and cost per successful task require their own well-defined measurement contracts.

No physical performance measurement or tuning is required here. Module 05 will examine memory hierarchy; module 17 will cover measurement, bottleneck analysis and repeatability.

## 13. Guided practical work — calculation worksheet

**Tools:** paper, pencil and an ordinary calculator (after the manual derivation). No installation, privileged command, physical benchmark or paid service is needed.

**Objective:** reproduce the roadmap's practice calculation and explain why the comparison is fair under its assumptions.

Processor A retires 240 million instructions over 360 million cycles at 2.4 GHz. Processor B completes the same workload with the same instruction count, CPI=1, and frequency=2 GHz. Fill the following table independently before reading the solution.

| Quantity | Processor A (given / derive) | Processor B (given / derive) |
|---|---|---|
| N | 240 million | 240 million |
| C | 360 million | ___ |
| f | 2.4 GHz | 2 GHz |
| CPI | ___ | 1 |
| IPC | ___ | ___ |
| T | ___ | ___ |
| t | ___ | ___ |
| Measurement assumptions | Same completed work; matching counts; constant frequency | Same as A |

**Solution:**

1. A: CPI = 360/240 = 1.5; IPC = 240/360 = 2/3.
2. A: T = 1/2.4 ns = 5/12 ns ≈ 0.4167 ns.
3. A: t = 360 × 10⁶ / (2.4 × 10⁹) = 0.15 s.
4. B: C = 240 million × 1 = 240 million; IPC = 1/1 = 1.
5. B: T = 1/2 ns = 0.5 ns; t = 240 × 10⁶/(2 × 10⁹) = 0.12 s.
6. B relative to A: speedup = 0.15/0.12 = 1.25; time reduction = (0.15 − 0.12)/0.15 × 100% = 20%.

Copy the completed worksheet into `learning-notes.md` and mark all computed results as derived (D). Explain in your own words why B finishes earlier even though its clock period is longer. Draw the units of the execution-time equation and cancel them explicitly.

### 13.1 Optional observation using the existing Ripes fixture

This activity is optional preparation for the guided laboratory; it is not the assessed lab or project. Use only an already available, authorized Ripes environment and the supplied lesson 06 instruction sequence. Follow the setup boundaries in the module README and existing lesson. If the simulator is unavailable, retain the manual worksheet and record the observation as unknown (U), with the reason. Do not install untrusted software or run host-native assembly.

1. Select the RV32 single-cycle model with optional extensions disabled. Record the displayed version and configuration. Use the existing synthetic data fixture, not host memory.
2. Use the initial data words 7, 3 and 0, and ensure the base register and the actual text entry address match the supplied fixture. Follow the fixture's existing initialization directions; do not include unrelated setup instructions in the measured window.
3. Predict the dynamic path (eight instructions) and, conditional on the ideal one-active-cycle-per-instruction model and matching boundary, predict eight counted cycles.
4. Reset the fixture. Note the starting cycle and retired-instruction statistics at the first instruction, before executing it. If the UI does not expose a value, mark it unavailable rather than assume zero.
5. Advance using the simulator's clock-step control and inspect the next PC and relevant state. Stop when the eight required instructions have completed, before executing the next instruction or stop marker. Record the final counters and state.
6. Calculate `C = final cycles − initial cycles` and `N = final retired − initial retired` if both counter pairs are available and compatible. Derive CPI and IPC from the differences. Compare observed results with your prediction.
7. If counts differ, check reset, initialization, stop boundary, model choice and the meaning of the displayed counters. Preserve the original prediction and observation; record the first divergence and a retest. Do not force the observed ratio to equal 1.

| Evidence field | Learner entry |
|---|---|
| Simulator version and model | Pending |
| Start and end PC / boundary | Pending |
| Initial and final cycles | Pending |
| Initial and final retired instructions | Pending |
| Count differences C and N | Pending |
| CPI and IPC calculated from observations | Pending |
| Expected versus actual state/count discrepancy | Pending |
| Evidence reference and retest if needed | Pending |
| Physical clock frequency | Unknown unless independently justified; not inferred from GUI speed |

No observation is supplied here. Label the actual recorded statistics O (observed) only after performing the activity. Keep derived ratios D and their input evidence references. For full lab execution and evidence requirements, use the dedicated `Labs/` and `Projects/` files when scheduled.

## 14. Common mistakes and systematic troubleshooting

| Mistake | Why it fails | Correct approach |
|---|---|---|
| Treating GHz as instructions/s | Cycles do not necessarily correspond to one completed instruction | Use IPC × f for instruction throughput under the stated model |
| Treating rising edges as completed cycles without boundaries | Edges delimit intervals | Define start and end edges and count full intervals |
| Multiplying cycles by frequency to find time | Units do not yield seconds | Divide cycles by frequency |
| Using static code size as N | Branches and loops change dynamic execution | Count retired architectural instructions |
| Treating CPI as individual-instruction latency | It is an aggregate ratio | Measure the individual interval separately if needed |
| Assuming CPI cannot be below 1 | Several instructions can complete in one cycle | Interpret aggregate CPI together with the model |
| Averaging phase CPI or IPC unweighted | Ratios have different denominators | Sum raw counts first |
| Dividing by zero | The ratio is undefined | State undefined and examine the boundary |
| Saying 1.25× speedup means 25% less time | Different denominators | Compute time reduction relative to baseline time |
| Comparing unrelated counter events | Different scopes produce misleading ratios | Record event definitions, core/thread and interval |
| Inferring GHz from simulator animation | GUI speed is not physical circuit timing | Leave physical frequency unknown |
| Claiming a faster CPU guarantees faster requests | I/O, waiting and other components can dominate | Compare full workload outcomes and actual end-to-end intervals |

When a result looks incorrect, apply this order: check the workload and measurement contract, convert all quantities to consistent units, rederive the formula, recompute using raw counts, check alternate forms where valid, and record any unresolved uncertainty. Check dimensional consistency before rounding.

## 15. Independent practice

Attempt all questions without looking at §16. Use exact values when practical and identify whether the result is a supplied assumption, derived value or observation. These are educational problems; none requires a hardware benchmark.

1. Convert 800 MHz into Hz and calculate its period in ns. Convert 0.2 ns into GHz.
2. The interval has 90 retired instructions and 120 counted cycles. Find CPI and IPC; explain the meaning of the decimal CPI.
3. Use the learning-notes prompt: 120 million retired instructions, CPI=1.25 and frequency=2.5 GHz. Find C, IPC, T, time and instruction throughput.
4. Workload A uses 180 million cycles at 3 GHz. Workload B completes equivalent work using 120 million cycles at 2.5 GHz. Find both times, B's speedup and the percentage time reduction.
5. Phase A retires 40 instructions in 80 cycles. Phase B retires 60 in 60 cycles. Find each phase's CPI and IPC, and aggregate CPI and IPC. Explain why the unweighted means are incorrect.
6. An interval includes 25 cycles in which no instruction retires, followed by 75 cycles in which 50 instructions retire. Find aggregate CPI and IPC. Why is it wrong to discard the first interval?
7. A workload retires 400 million instructions in 200 million cycles at 1.5 GHz. Find CPI, IPC, time and instruction throughput. Does this imply that each instruction executes in half a physical cycle?
8. An interval contains 0 retired instructions, 12 counted cycles and a specified constant frequency of 2 GHz. Find CPI, IPC and time. What changes if both counts are zero?
9. A program has three static instructions A, B and C in a loop body. A and B execute three times each; C executes once on the final iteration. Count the dynamic instructions from this region only. Does this information determine CPU time?
10. A hypothetical processor counts 50 million cycles at 1 GHz followed by 100 million cycles at 2 GHz. Determine total time and effective frequency for the combined interval. Explain why using the arithmetic mean of the two GHz values is not justified merely because there are two phases.
11. A service takes 300 ms end to end, comprising 60 ms of local CPU work and 240 ms of nonoverlapping external waiting. If the local CPU work is halved, find the new latency and reduction. State the assumptions.
12. Draw a diagram containing five rising edges. Mark four complete intervals and, if T=0.5 ns, compute elapsed time. Explain why five edges alone are not five elapsed cycles.
13. Explain why comparing a thread's retired instructions to the sum of cycles from two unrelated cores is not an interpretable per-thread CPI. State the minimum fields of a valid measurement contract.
14. Give one counterexample to each claim: higher frequency guarantees lower latency; more cores guarantee faster single-task completion; higher instruction throughput guarantees higher useful task throughput.

## 16. Independent practice answer key

Read this section after completing your initial attempts. A correct answer includes the reasoning, not only the final number.

1. `800 MHz = 800 × 10⁶ Hz`; `T = 1/0.8 = 1.25 ns`. `0.2 ns = 0.2 × 10⁻⁹ s`; `f = 5 GHz`.
2. CPI = 120/90 = 4/3; IPC = 90/120 = 3/4. CPI is an average over all counted cycles and retired instructions, not a literal fractional duration of each instruction.
3. C = 120 million × 1.25 = 150 million; IPC = 0.8; T = 0.4 ns; t = 150 million / 2.5 billion = 0.06 s. Throughput = 0.8 × 2.5 billion = 2 billion instructions/s.
4. A: 180 million / 3 billion = 0.06 s. B: 120 million / 2.5 billion = 0.048 s. Speedup = 0.06/0.048 = 1.25; reduction = 20%.
5. A: CPI=2, IPC=0.5. B: CPI=1, IPC=1. Totals C=140, N=100. Aggregate CPI=1.4, IPC=5/7 ≈ 0.7143. The phase CPIs require instruction weighting; phase IPCs require cycle weighting. Unweighted CPI=1.5, IPC=0.75, neither correct.
6. C=100, N=50. CPI=2, IPC=0.5. The first phase contributes time and cycles despite zero retirements. It has undefined local CPI, which is why combining raw counts is safer.
7. CPI=0.5; IPC=2; t=200 million / 1.5 billion = 2/15 s ≈ 0.1333 s. Throughput=3 billion instructions/s. These aggregate quantities do not prove a half-cycle individual latency.
8. CPI undefined, IPC=0, t=12/(2 × 10⁹) s = 6 ns. For N=C=0, both ratios are undefined, and the stipulated zero-cycle interval corresponds to zero modeled time.
9. `3 + 3 + 1 = 7` dynamic instructions. C and frequency (or CPI and period under the appropriate assumptions) are still needed for time.
10. Time = 50 million / 1 billion + 100 million / 2 billion = 0.05 + 0.05 = 0.10 s. Effective frequency=150 million/0.10 = 1.5 GHz. In this particular example the unweighted frequency mean happens to agree because the two phases have equal duration; that equality cannot be assumed merely from there being two phases.
11. New latency = 30 + 240 = 270 ms. Reduction = 30/300 × 100% = 10%. Assumes other phases remain unchanged, nonoverlapping and the same request is completed.
12. Label edges E0–E4 and intervals E0–E1 through E3–E4; total `4 × 0.5 ns = 2 ns`. Counting only edges does not define the measurement start and end.
13. The denominator represents unrelated activity. Identify workload, completion condition, start/end, instruction event, cycle event, compatible core/thread scope, frequency assumption and evidence class.
14. Example answers: processor B in §7 has lower frequency and lower time; a purely sequential task may not use the added cores; system B in §10.3 has lower instruction throughput but higher successful jobs/s. Produce your own examples if these were copied from the lesson.

## 17. Fresh mastery assessment — mandatory gate

Complete the following four new problems independently, without the answer key, then explain the conceptual checks. Do not treat prior guided work as an independent attempt.

| Problem | Task |
|---|---|
| M1 — units and boundaries | A clock runs at 1.6 GHz. Calculate its period in ns and elapsed time across six complete periods. Draw the edge boundaries. |
| M2 — execution and comparison | Processor A retires 200 million instructions, CPI=1.8, f=3 GHz. B completes equivalent work with the same N, CPI=1.2, f=2.4 GHz. Find C, IPC, T and t for each, B's speedup and time reduction. |
| M3 — unequal phase weights | Phase 1 retires 90 instructions in 90 cycles; phase 2 retires 30 instructions in 90 cycles. Calculate aggregate CPI and IPC, and explain why an unweighted CPI average fails. |
| M4 — zero and evidence case | A 2 GHz hypothetical clock advances 16 counted cycles with no retired instructions. Calculate time, CPI and IPC; explain why the reciprocal relation cannot be used and why GUI animation speed cannot establish the frequency. |

### 17.1 Mastery answer key

- **M1:** `T = 1/1.6 ns = 0.625 ns`; `6T = 3.75 ns`; seven equivalent edges delimit six complete intervals when the first and last are included.
- **M2:** A: C=360 million, IPC=5/9, T=1/3 ns, t=0.12 s. B: C=240 million, IPC=5/6, T=5/12 ns, t=0.10 s. Speedup=1.2; time reduction=(0.12−0.10)/0.12=1/6≈16.67%. A higher clock frequency alone did not determine the winner.
- **M3:** total N=120, C=180. CPI=1.5; IPC=2/3. Unweighted CPI=(1+3)/2=2, which is wrong because phase instruction counts are unequal.
- **M4:** time=16/(2×10⁹) s=8 ns; CPI undefined; IPC=0. Both ratios are not simultaneously defined with positive counts. The 2 GHz assumption is supplied, not measured by a simulator GUI.

### 17.2 Completion and remediation standard

Use the module's 0/1/2 mastery convention: 0 = unable to explain or perform; 1 = correct with guidance; 2 = independently correct with reasoning. This lesson is complete only when all of the following are scored 2; an average score does not compensate for a missing competency.

| Competency | Evidence required |
|---|---|
| Clock and units | M1 correct, labeled intervals, Hz/ns conversion justified |
| Performance equation | M2 correct, units checked, counts and times consistent |
| Comparison | Speedup and time reduction differentiated with correct denominators |
| Aggregate ratios | M3 correct, weighting explained |
| Boundary handling | M4 correct, undefined CPI and evidence limitations stated |
| Latency and throughput | Independently explain the difference using a fresh example |
| Engineering judgment | Explain why frequency, core count and simulated clock alone cannot determine workload latency; identify matching measurement scope |
| Notebook and evidence integrity | Record independent attempt, correction, fresh retest and evidence class in `learning-notes.md`; no fabricated observations |

If a competency scores 0 or 1, review the corresponding section and complete a new question with different inputs before re-evaluating. Suggested remediation variants: 1.25 GHz and seven periods (5.6 ns); 60 instructions in 120 cycles plus 40 instructions in 40 cycles (aggregate CPI=1.6, IPC=0.625); no retirements over 24 cycles at 3 GHz (8 ns, undefined CPI, IPC=0). Use these variants only after correcting the first mistake; create another fresh variant if you have already read the solution.

Do not advance to lesson 11 while any required skill remains guided-only, a calculation or evidence discrepancy is unresolved, or a safety/evidence-integrity veto applies. The optional Ripes activity is not itself a prerequisite for this theory gate; actual simulation evidence is required at the designated module lab/project gates. No learner score or mastery result is prefilled.

## 18. Lesson summary and handoff

A clock period is a duration; clock frequency is cycles per second. Dynamic retired instruction count measures completed architectural work, while cycle count measures the chosen processor cycle interval. CPI and IPC are aggregate ratios with matching scope, not individual instruction latencies. The processor execution-time model combines instruction count, average cycles per instruction and clock period. For multiple phases, sum raw counts before dividing. When comparing equivalent completed work, calculate speedup and time reduction separately. A useful outcome metric such as successful requests/s is distinct from instruction throughput. A simulator's animation speed does not establish physical hardware frequency.

Record a definition in your own words, the edge diagram, one independent calculation, a counterexample to frequency-only comparison, the correction/retest record, and your mastery evidence in [learning-notes.md](learning-notes.md). Use [README.md](README.md) for the module sequence. After this lesson's gate is satisfied, continue with [11-instruction-pipelining-and-hazards.md](11-instruction-pipelining-and-hazards.md), where you will use these quantities to reason about overlapping instructions, pipeline fill/drain and hazards. Do not assume that the existence of a future lesson link means its file has already been authored.
