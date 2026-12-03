# Lesson 03 — Scalar, Vector, SIMD and SIMT Execution Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**File:** `03-scalar-vector-simd-and-simt-execution-intuition.md`  
**Suggested study time:** 90–120 minutes, plus independent practice and remediation.  
**Required tools:** Paper, pencil and an ordinary calculator, or an existing trusted plain-text editor. No programming, dedicated GPU, new software, administrator privileges, or paid resources are required.

## 1. Purpose, learning objectives and prerequisites

Lesson 01 explained why a CPU often prioritizes low-latency execution while a GPU is designed to achieve high throughput on suitable parallel workloads. Lesson 02 explained where input and output data reside. We now examine **how instructions operate on multiple data elements** and how a GPU organizes logical threads to perform those operations.

Suppose you have four prices and four discounts. Each discounted price can be calculated independently. A processor could calculate each price separately, or it could use hardware capable of performing several similar calculations together. A GPU programming model may instead describe a separate worker for each price. These descriptions can express the same arithmetic, but they are not identical descriptions of the machine.

By the end of this lesson, you should be able to:

- Explain scalars, vectors, data elements, instructions, operands, results and data-level parallelism.
- Perform an elementwise vector addition manually and trace its scalar and grouped equivalents.
- Explain Single Instruction, Multiple Data (SIMD) and Single Instruction, Multiple Threads (SIMT), distinguishing the programmer's view from hardware execution resources.
- Draw a conceptual vector execution unit and a logical thread group; explain what a lane, thread identifier and active mask represent.
- Trace uniform control flow, divergent control flow, and a partially filled group using explicit lane ordering.
- Explain why synchronization and memory ordering cannot be inferred merely from belonging to the same group.
- Calculate idealized group counts, active lane fractions and instruction-slot utilization under explicitly stated assumptions, without mislabeling them as measured device performance.
- Identify the practical implications for elementwise tensor operations, image processing, batched inference and irregular graph computation.
- Evaluate the trade-offs of parallel execution and articulate what additional evidence would be needed to choose a CPU or GPU for a real workload.

### 1.1 Prerequisite recall

| Earlier topic | Recall for this lesson |
|---|---|
| Module 03 — digital logic and computer building blocks | Arithmetic and logic operations, Boolean conditions, the ALU |
| Module 04 — CPU organization and instruction execution | Instruction set, registers, instruction execution, cores and hardware threads |
| Lesson 01 of this module | Independent work, serial dependencies, latency, throughput and overhead |
| Lesson 02 of this module | Shared and separate memory pools; accessing inputs and storing outputs |
| Module 02 and Module 05, where already studied | Bits, bytes, elementary arithmetic, memory bandwidth and locality |

No Python, assembly language, GPU programming, linear algebra or machine learning course is required. Brackets such as `[1, 2, 3, 4]` denote an ordered list of numbers in this lesson, not a requirement to learn a particular programming language.

### 1.2 Readiness diagnostic

Answer these questions before continuing. Use the answers only to check your first attempt.

| Question | Expected understanding |
|---|---|
| What is an ALU? | A hardware unit that performs supported arithmetic and logic operations. |
| What is an instruction? | An encoded operation that the processor can execute according to its instruction set. |
| Are four independent additions necessarily dependent on one another? | No, provided they use independent inputs and outputs without interfering writes. |
| Is one CPU core limited to one arithmetic operation per clock cycle? | No. Instruction-level parallelism, pipelines and vector units can change this. |
| What does latency measure? | Time to complete a defined operation or task. |
| What does throughput measure? | Completed work per unit time. |
| Does an integrated GPU necessarily use the same execution organization as a CPU? | No. Sharing physical memory does not imply identical instruction or execution architecture. |

If the first three answers are unclear, revisit the earlier ALU and instruction-execution lessons. If the final three are unclear, revisit lessons 01–02 before moving on.

## 2. Fundamental concepts — From a number to a collection of numbers

### 2.1 Scalar values and scalar operations

A **scalar** is a single value. For example, `7`, `-2`, `3.5` and `0` are individual numerical values. A scalar arithmetic operation operates on scalar operands and produces a scalar result in the examples used here.

```text
Operand A = 7       Operand B = 5
      |                  |
      +--------+---------+
               v
            ADD operation
               |
               v
           Result = 12
```

For addition, the operation has two input values. A processor may load these values into registers, execute the arithmetic instruction using an appropriate execution unit, and make the result available in a register or other architecturally defined destination. A later instruction may store that result in memory. The detailed steps and timing depend on the instruction set and processor implementation.

An **operand** is an input to an operation. A **register** is a small storage location associated with processor execution. The ALU performs the operation; it does not replace the memory system that supplies and receives data.

Do not equate a scalar operation with a whole program. A program may perform many scalar operations, and a CPU can overlap or issue several independent scalar instructions using different execution resources. Scalar describes the data granularity of the operation, not an absolute limit on processor throughput.

### 2.2 Vectors and elements

A **vector**, in the introductory computational sense used here, is an ordered collection of values. For example:

```text
Vector A = [ 1,  2,  3,  4]
Vector B = [10, 20, 30, 40]
Index       0   1   2   3
```

An **element** is one value at a particular position. An **index** identifies a position. We use zero-based indices: index 0 is the first element and index 3 is the fourth element.

The **length** of each vector is 4. This is a property of the data, not the width of a CPU register or a GPU execution group. A million-element vector can be processed in smaller groups; a four-element vector can be processed using only scalar arithmetic.

For elementwise addition, match each position in A with the corresponding position in B:

```text
C = A + B
  = [1+10, 2+20, 3+30, 4+40]
  = [11, 22, 33, 44]
```

| Index i | A[i] | B[i] | C[i] = A[i] + B[i] |
|---:|---:|---:|---:|
| 0 | 1 | 10 | 11 |
| 1 | 2 | 20 | 22 |
| 2 | 3 | 30 | 33 |
| 3 | 4 | 40 | 44 |

This operation produces four results, not their sum. In this example the two input vectors must have matching lengths. Some later numerical libraries support rules for combining differently shaped data, but those rules are outside this lesson.

The notation `A + B` does not tell us whether a CPU uses scalar instructions, a CPU uses vector instructions, or a GPU runs multiple logical threads. It describes the computation. The software and hardware determine how it is executed.

### 2.3 Data-level parallelism

**Data-level parallelism** exists when similar operations can be performed on different data elements independently, or with dependencies that can be managed explicitly. In our example, the result at index 0 does not depend on the result at index 1. Four workers could compute the four results in any order and still obtain the same ordered output, as long as each worker reads the correct inputs and writes its own output position.

Compare:

```text
Independent additions:            Dependent additions:
C[0] = A[0] + B[0]                S1 = 0  + 2 = 2
C[1] = A[1] + B[1]                S2 = S1 + 4 = 6
C[2] = A[2] + B[2]                S3 = S2 + 6 = 12
C[3] = A[3] + B[3]                S4 = S3 + 8 = 20

Each result has its own inputs.   This particular running-sum procedure
                                  needs the preceding result.
```

The running sum is not directly equivalent to four independent elementwise additions. Alternative parallel algorithms may calculate sums and prefix sums, but they require a different dependency structure and, in some cases, cooperation. Those algorithms belong to later studies. At this point, inspect the dependencies before trying to parallelize a computation.

**Task-level parallelism** is a related but different idea: independent tasks may perform different operations, such as parsing text and resizing an unrelated image. Data-level parallelism emphasizes similar computation over multiple elements. A complete AI system may combine both.

## 3. Scalar execution and vector execution

### 3.1 A simple scalar execution trace

Assume a teaching processor that performs one elementwise addition per arithmetic instruction, in order. Ignore loads, stores, instruction decoding, pipelining and other overhead for the moment.

```text
Instruction 1: ADD  1, 10 -> 11
Instruction 2: ADD  2, 20 -> 22
Instruction 3: ADD  3, 30 -> 33
Instruction 4: ADD  4, 40 -> 44
```

Four scalar additions produce four outputs. This is a trace of the arithmetic only. In a real program, obtaining operands, selecting addresses, and writing outputs can involve additional instructions. A modern CPU may also overlap instructions, so four instructions do not necessarily imply four clock cycles.

### 3.2 A conceptual vector execution trace

Suppose a processor provides a vector addition instruction supporting four 32-bit integer elements per vector. It can express the same four additions as one vector arithmetic instruction.

```text
                   Vector ADD
                       |
          +------------+------------+
          |            |            |            |
Lane      0            1            2            3
A         1            2            3            4
B        10           20           30           40
          +            +            +            +
Result   11           22           33           44
```

Each lane performs the corresponding addition for its assigned data element. Conceptually, the vector instruction specifies one operation over multiple positions. Its four arithmetic results are mathematically the same as the scalar trace.

The term **lane** may refer to an element position in a vector, a logical position within an execution group, or a hardware data path. Context matters. In the diagrams in this lesson, numbered lanes are conceptual positions unless explicitly stated otherwise. We do not assume a permanent physical arithmetic circuit for each displayed position.

### 3.3 Data width versus vector length

A **data type** describes how a value is represented and what operations apply to it. Here we use illustrative integer widths rather than actual device specifications.

If a packed vector register has a width of 128 bits and stores equal-width 32-bit integer elements:

```text
Register width:       128 bits = 16 bytes
Each element:          32 bits =  4 bytes
Number of elements:   128 / 32 = 4

| 32-bit element 0 | 32-bit element 1 | 32-bit element 2 | 32-bit element 3 |
```

If the same register supports a suitable instruction operating on 16-bit elements, it can represent eight such elements. With 64-bit elements, it can represent two. The processor must actually support the required instruction, operand type and execution mode; fitting bits into a register does not establish operation support.

| Illustrative register width | Element width | Elements represented |
|---:|---:|---:|
| 128 bits | 32 bits | 4 |
| 128 bits | 16 bits | 8 |
| 128 bits | 64 bits | 2 |
| 256 bits | 32 bits | 8 |

These are packing calculations (SIM), not a declaration of any particular device's capabilities. Other vector architectures expose implementation-dependent or scalable vector lengths, so not all SIMD designs should be understood solely through a fixed-width register diagram.

The logical vector length may exceed the register capacity. Software can process successive chunks. The last chunk may be partially filled, which we examine in section 7.

## 4. SIMD — Single Instruction, Multiple Data

### 4.1 Definition and why it matters

SIMD is a form of parallel execution in which one instruction describes an operation applied to several data elements. It is common in CPU vector instruction sets, and related vector hardware techniques are also important in GPUs and other accelerators. The important idea is **shared operation, multiple data positions**.

Many numerical tasks repeatedly apply the same arithmetic to large collections. Rather than express each addition as a separate scalar instruction, a suitable vector instruction may represent several additions. This can reduce instruction overhead and exploit parallel arithmetic hardware. It does not remove the need to access data, and the actual performance depends on the machine and workload.

### 4.2 Conceptual architectural components

```text
            Instruction stream
                    |
            Decode vector ADD
                    |
      +-------------+-------------+
      |                           |
Vector register A          Vector register B
[ 1 |  2 |  3 |  4]        [10 | 20 | 30 | 40]
      |                           |
      +-------------+-------------+
                    |
         Conceptual SIMD execution
     +---------+---------+---------+---------+
     | Lane 0  | Lane 1  | Lane 2  | Lane 3  |
     |   ADD   |   ADD   |   ADD   |   ADD   |
     +---------+---------+---------+---------+
                    |
            Vector destination
             [11 | 22 | 33 | 44]
```

The instruction stream supplies operations. The instruction decoder interprets an instruction and directs execution resources. Operand registers or supported memory operands supply the values. Vector execution hardware carries out the arithmetic, and the destination receives the result. Memory access, scheduling, pipeline stages and writeback are simplified in the diagram.

Some instructions operate independently per lane, as in the example. Other supported vector operations exchange or combine elements. We focus on elementwise instructions because they make data-level parallelism clear. The diagram is not a literal CPU or GPU floor plan and does not guarantee that all lanes complete in one cycle.

### 4.3 How software reaches vector hardware

A programmer might describe an operation as a loop over numbers or call a numerical library. A compiler or library can choose suitable vector instructions when the operation and target support them. Some scalar expressions cannot be safely or profitably transformed because of dependencies, irregular memory access, or other constraints.

```text
Computation described by software
              |
   Compiler / numerical library
              |
   Supported scalar or vector instructions
              |
         Processor hardware
```

This is the relationship between the mathematical intent and instruction-level execution. We do not need to write a compiler, call vector intrinsics, or inspect machine code in this foundational lesson.

SIMD is not synonymous with multicore computing. One CPU core may contain vector execution resources, and several CPU cores can each execute vector instructions. SIMD and multicore parallelism can therefore be combined. Intel's SSE and AVX families are examples of CPU vector instruction-set extensions; support depends on the exact processor and software target. Do not infer support for any particular extension simply from a CPU brand.

### 4.4 Masks in vector execution

Some vector instruction sets support a **mask**, which describes the positions to which an operation applies. A mask can represent a predicate (a Boolean condition), a partial group, or a selection of lanes. Depending on the instruction and architecture, inactive destinations may preserve prior values, become zero, or have other specified semantics. We use a teaching rule that inactive lanes make no output update.

Consider vector `[2, 4, 6, 8]`. We wish to double elements at positions 0 and 2 while leaving the other two positions unchanged. Write the mask in left-to-right lane order 0, 1, 2, 3:

```text
Position       0    1    2    3
Input          2    4    6    8
Mask           1    0    1    0
Action         *2   --   *2   --
Output         4    4   12    8
```

The mask is written `1010` in our display convention. This is not a numeric bitmask encoding. Actual machine bit ordering, mask representations and inactive-lane behavior are instruction-specific. `0` means the displayed position does not participate in this modeled operation; it does not mean the data value is zero or the lane hardware has permanently shut down.

## 5. SIMT — Single Instruction, Multiple Threads

### 5.1 Logical threads and their purpose

A **thread** in the GPU programming context is a logical instance of execution, with its own identity and logical state. A program can describe what one thread should do, and many threads can apply that description to different data. This makes data-parallel computations relatively natural to express.

A thread is not a complete CPU core, a separate GPU, or a permanently dedicated physical arithmetic unit. Many logical threads can be scheduled on a smaller set of execution resources over time. An operating system CPU thread is also not the same abstraction as a GPU device thread. Their scheduling, lifetime and resource rules differ.

SIMT exposes this thread-level view while the hardware commonly issues a shared instruction for a compatible group of active threads. Individual threads can operate on different values and follow different logical control-flow paths. They need not execute identical paths for the entire computation.

### 5.2 Map four additions to four threads

Use the same vector addition again, but describe the work from one thread's viewpoint.

```text
For a logical thread with index i:
    read A[i]
    read B[i]
    add the two values
    store the result into C[i]
```

This is pseudocode: a human-readable specification of the computation, not runnable CUDA, HIP or Python. Each thread executes the same operation description, but its index determines which data it uses.

| Logical thread | Input positions | Local operands | Output |
|---|---|---|---|
| T0 | A[0], B[0] | 1, 10 | C[0] = 11 |
| T1 | A[1], B[1] | 2, 20 | C[1] = 22 |
| T2 | A[2], B[2] | 3, 30 | C[2] = 33 |
| T3 | A[3], B[3] | 4, 40 | C[3] = 44 |

```text
        One logical program description: C[i] = A[i] + B[i]
                              |
      +--------------+--------+-------+--------------+
      |              |                |              |
Thread T0         Thread T1        Thread T2       Thread T3
 i = 0             i = 1            i = 2           i = 3
 1 + 10            2 + 20           3 + 30          4 + 40
      |              |                |              |
    C[0]           C[1]             C[2]           C[3]
     11             22               33             44
```

Conceptually, each thread maintains its own index, operands, result and progress through the program. The actual physical representation of these states varies by architecture. The program provides a logical per-thread control flow; hardware may represent some common control state at a group level or maintain finer-grained state.

### 5.3 From logical threads to physical execution

The GPU organizes threads into groups and schedules eligible instructions on finite hardware resources. A simplified conceptual trace is:

```text
Logical thread descriptions
       T0 T1 T2 T3 T4 T5 T6 T7 ...
                    |
         Form execution groups
                    |
       +------------+------------+
       |                         |
 Toy group G0                 Toy group G1
 [T0 T1 T2 T3]                [T4 T5 T6 T7]
       |                         |
       +------------+------------+
                    |
      Scheduling / instruction issue
                    |
      Available physical execution resources
                    |
         Results written to destinations
```

The scheduler selects ready work according to the architecture's rules and available resources. Some groups may be resident (have execution state allocated) but not issuing arithmetic at a particular moment. Others may be waiting for operands or execution resources. Group issue is not a promise that the entire workload runs at once. A GPU can use ready work to make progress while other work is waiting, as introduced in lesson 01.

The teaching groups contain four positions for easy arithmetic. They are deliberately not a real GPU warp or wavefront size. In NVIDIA CUDA, a warp is a group of 32 threads. AMD uses the term wavefront in its architecture terminology; common widths include 32 and 64 depending on the architecture and execution mode. We will examine these terms and scheduling resources in lesson 04. A logical group width is not necessarily the number of physical arithmetic operations that complete in one clock cycle.

### 5.4 SIMD and SIMT compared

| Dimension | Scalar operation | SIMD | SIMT |
|---|---|---|---|
| How arithmetic is expressed | Individual values | Vector elements in a common operation | Per-thread operations using thread identities |
| Logical execution state | Scalar instruction context | Vector instruction context, with element data and masks as applicable | Each thread has logical data and control state |
| Control flow | Instruction stream | Shared vector control, with masks or other supported selection mechanisms | Per-thread control-flow semantics, grouped issue where possible |
| Example | `1 + 10` | `[1,2,3,4] + [10,20,30,40]` | Thread i calculates `A[i] + B[i]` |
| Common issue | Limited element parallelism in a single scalar instruction | Underfilled vectors, masking, memory access | Divergence, underfilled groups, resource limits |

SIMD and SIMT are related, not mutually exclusive hardware categories. A GPU can map SIMT-style thread computations to vector-like hardware execution. A CPU can also combine multiple instruction streams and SIMD within a core. The important distinction is how work is described and how control flow and data are represented, rather than assigning every CPU exclusively to SIMD or every GPU exclusively to SIMT.

## 6. Control flow, lane masks and branch divergence

### 6.1 Conditions and branches

A **condition** is an expression that evaluates to true or false. A **branch** selects a path of execution based on a condition. For example, if a value is below a threshold, apply one transformation; otherwise, apply another.

```text
                 Read x
                    |
              Is x even?
               /        \
             yes        no
              |          |
          Double x    Add 1 to x
               \        /
                Store result
```

An even integer is divisible by 2 without a remainder. Thus 2 and 4 are even, while 1 and 3 are odd. This rule is chosen only to demonstrate control flow. No particular GPU instruction sequence is implied.

### 6.2 Uniform execution

Suppose a four-lane toy group receives `[2, 4, 6, 8]`. All threads take the doubling path (A). The group can conceptually perform the same arithmetic instruction for all four positions.

```text
Lane             0    1    2    3
Input            2    4    6    8
Condition        T    T    T    T
Path A mask      1    1    1    1
Output           4    8   12   16
```

This is **uniform control flow** within the group for this condition. All positions follow the same path, so this conditional does not introduce divergence in the group. Other bottlenecks, including memory access, can still reduce performance. Uniform branching is not a guarantee of full GPU utilization.

### 6.3 Divergent execution — original roadmap example

Now consider `[2, 3, 4, 5]`. Lanes 0 and 2 have even inputs and double their values; lanes 1 and 3 have odd inputs and add one.

| Lane in toy group | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| Input x | 2 | 3 | 4 | 5 |
| Condition (even?) | True | False | True | False |
| Selected path | A | B | A | B |
| Expected result | 4 | 4 | 8 | 6 |

A common conceptual way to represent divergent execution is to issue the two paths separately while masking positions that do not belong to the current path.

```text
Lane order                 0      1      2      3
Input                      2      3      4      5

Path A: double value
Active mask                1      0      1      0   = 1010
Arithmetic                 2*2    --     4*2    --
Result update              4      --     8      --

Path B: add one
Active mask                0      1      0      1   = 0101
Arithmetic                 --     3+1    --     5+1
Result update              --     4      --     6

Combined final output      4      4      8      6
```

The dashes mean no update by that modeled instruction. They are not zeros and are not missing final results. The displayed mask order is always lane 0 to lane 3 from left to right. Each position contributes a valid final result through its own chosen path.

**Branch divergence** occurs when members of an execution group follow different paths of control flow. On typical grouped-execution hardware, this can require issuing different sets of instructions for different subsets of the group. Some positions may be inactive during a particular issued operation, reducing the proportion of useful element operations compared with a uniform group.

The diagram models path A followed by path B for clarity. It is not a claim about the exact order, timing, instruction selection or reconvergence strategy of any GPU. A compiler may replace a branch with predicated instructions or other equivalent operations. The hardware may schedule participating threads in ways that differ from this simple trace. Uniform or divergent behavior is a property of a particular control-flow situation, not a permanent property of a GPU or an entire program.

### 6.4 Reconvergence, predication and synchronization

**Reconvergence** describes the point or process by which threads following different paths can again execute common subsequent work. In the example, both paths eventually reach the result store. Actual reconvergence behavior depends on the architecture, instructions, compiler and execution state.

**Predication** is the conditional enabling of an instruction's effects based on a predicate. It can be used to represent some conditional operations without a conventional branch. A masked or predicated instruction is not necessarily free: issue slots, operands and execution resources can still matter. Do not assume that removing a branch always improves performance.

**Synchronization** is coordination that establishes a required relationship between operations, such as ensuring that producers have completed work before consumers use it. The relevant synchronization mechanism must have the correct participation scope and memory-ordering guarantees for the operation. Synchronization is not automatically supplied merely because two logical threads occupy adjacent lanes or the same execution group.

Consider two threads performing a toy producer-consumer operation:

```text
Thread T0: produce value 12; write it into shared data
Thread T1: read that shared data; use it in a calculation
```

If T1 reads before T0's write is available under the applicable memory model, the intended result is not established. Even if both threads use the same program, their logical progress and memory effects must be coordinated correctly. A correctly chosen synchronization mechanism or dependency design may be required. We are not implementing such communication in this lesson, and the independent elementwise example deliberately avoids it.

On NVIDIA GPUs supporting Independent Thread Scheduling (compute capability 7.0 and later), finer-grained execution state and scheduling allow threads of a warp to diverge or reconverge more flexibly than a simplistic permanent lockstep picture suggests. Code must not rely on implicit lockstep to establish correctness. Other architectures have their own control-flow and synchronization rules. Do not generalize this vendor-specific mechanism to all GPUs.

### 6.5 Divergence is local to execution groups

Suppose eight logical threads are grouped into two toy groups of width 4. Group 0 contains only even values and group 1 contains only odd values. Each group is internally uniform even though different groups select different paths.

```text
G0: [2, 4, 6, 8]    all A    mask 1111
G1: [1, 3, 5, 7]    all B    mask 1111
```

Contrast this with interleaved values:

```text
G0: [2, 1, 4, 3]    A B A B   A mask 1010, B mask 0101
G1: [6, 5, 8, 7]    A B A B   A mask 1010, B mask 0101
```

Both workloads contain four even and four odd inputs. Their grouping differs, so their within-group control-flow regularity differs. Reordering inputs can sometimes improve regularity, but it may add sorting, copying, memory-access or output-restoration costs. Do not assume reordering is profitable; preserve correctness and output identity first.

## 7. Uneven input sizes and quantitative reasoning

All numerical examples in this section are synthetic (SIM). They describe explicitly defined teaching models, not timing measurements, hardware specifications, or predicted benchmark results.

### 7.1 Why a final group may be incomplete

Suppose two input vectors each contain ten elements, and a teaching machine organizes work into groups of four positions. Two full groups can process eight elements. A third group is necessary for the final two elements.

```text
Logical element index:
G0      [ 0   1   2   3 ]     valid mask 1111
G1      [ 4   5   6   7 ]     valid mask 1111
G2      [ 8   9  --  -- ]     valid mask 1100
```

Positions 10 and 11 in the hypothetical rounded-up arrangement have no corresponding input elements. Reading or writing them as if they were valid would be incorrect. The software must handle the **tail** (the remainder after full groups), using an appropriate mechanism such as scalar cleanup, supported vector masking, or checking a logical thread's index before accessing data. These mechanisms are not interchangeable implementation details; the correct one depends on the execution model and available instructions.

For the SIMT teaching model, imagine a logical worker with index `i`. Its conceptual procedure is:

```text
If i is less than the number of valid elements:
    read A[i] and B[i]
    write C[i] = A[i] + B[i]
Otherwise:
    do not read or write an array element
```

This bounds check prevents the modeled extra workers from reading or writing positions outside the arrays. It is a correctness requirement, not merely a performance optimization. Actual thread launch geometry and synchronization rules are deferred to lesson 12.

### 7.2 Counting groups and positions

Define:

- N: number of independent elements to process, a nonnegative integer.
- W: width of one hypothetical execution group, a positive integer.
- G: number of groups in this simple one-element-per-position arrangement.

The number of groups is the result of dividing N by W and rounding upward to a whole number, including zero groups for zero elements.

```text
G = ceiling(N / W)
Total modeled positions = G × W
Unused positions = G × W − N
```

For N = 10 and W = 4:

```text
10 / 4 = 2.5
G = ceiling(2.5) = 3 groups
Total modeled positions = 3 × 4 = 12
Unused positions = 12 − 10 = 2
```

With equal group width, the **modeled valid-position fraction** is the number of valid elements divided by the total positions in those groups. For a nonempty workload:

```text
Valid-position fraction = N / (G × W)
Valid-position percentage = 100 × N / (G × W)
                         = 100 × 10 / 12
                         ≈ 83.33%
```

When N = 0, there are no groups, and this fraction is undefined (not 0% or 100%). The empty workload has no modeled position slots to evaluate.

The 83.33% figure is a geometric property of the grouping, not a measurement of hardware utilization or occupancy. Real workloads can distribute several elements to one thread, schedule work in different ways, use a scalar remainder, or use vector-length and mask features. Other reasons for inactive positions can arise beyond the last group.

### 7.3 Worked example — tail handling by hand

Add these two six-element vectors using a hypothetical width of four:

```text
A = [1, 3, 5, 7, 9, 11]
B = [2, 4, 6, 8, 10, 12]
```

| Group | Positions | Valid mask | Result updates |
|---|---|---|---|
| G0 | 0, 1, 2, 3 | 1111 | 3, 7, 11, 15 |
| G1 | 4, 5, unused, unused | 1100 | 19, 23, no update, no update |

The final vector is `[3, 7, 11, 15, 19, 23]`. There are six useful additions, two groups, eight modeled positions and two unused positions. The valid-position fraction is 6/8 = 75%. The extra positions do not represent additional output values.

### 7.4 Worked example — active-lane fraction for a single issued operation

For an issued toy operation with group width W and A active positions:

```text
Active-lane fraction = A / W
```

For W = 4:

| Mask (lane order 0–3) | Active positions | Active-lane fraction |
|---|---:|---:|
| 1111 | 4 | 100% |
| 1010 | 2 | 50% |
| 1000 | 1 | 25% |
| 0000 | 0 | 0% if such an operation is modeled as issued |

An empty mask need not correspond to an operation actually being issued. Do not use this table to conclude that hardware executes an empty group or spends a cycle on it. It shows how to count the positions in an explicitly supplied mask.

### 7.5 Worked example — divergent instruction-slot model

To reason about the possible arithmetic cost of divergence, assume the following simplified machine:

- Each group has four positions.
- One group arithmetic instruction at a time occupies one modeled issue slot containing four potential element-operation positions.
- Path A consists of exactly one arithmetic instruction (doubling); path B consists of exactly one arithmetic instruction (adding one).
- When both paths are selected, both are modeled as issued with complementary masks. If only one path is selected, the other is skipped.
- Ignore comparisons, branches, loads, stores, scheduling delays, instruction latencies, pipeline overlap and all other work.

The uniform example `[2, 4, 6, 8]` uses one modeled group arithmetic issue, with four useful element operations. The mixed example `[2, 3, 4, 5]` uses two modeled group arithmetic issues, each with two useful element operations.

| Teaching case | Modeled group arithmetic issues | Potential element-operation slots | Useful element operations | Useful-slot fraction |
|---|---:|---:|---:|---:|
| All four choose A | 1 | 4 | 4 | 4/4 = 100% |
| Two choose A, two choose B | 2 | 8 | 4 | 4/8 = 50% |

For I issued group arithmetic instructions of width W, let a(j) be the number of active positions of issue j. A simplified useful-slot fraction is:

```text
Useful element-operation count = sum of a(j) over the modeled issues
Potential element-operation slots = I × W
Useful-slot fraction = useful count / potential slots
```

Use this expression only for comparable, defined arithmetic operations in this teaching model with at least one issued instruction. When different instructions have different latencies, pipeline capacities, arithmetic counts or other costs, this fraction is not a reliable elapsed-time estimate.

The mixed case uses twice as many modeled arithmetic issues as the uniform case. That is a statement about this particular artificial instruction trace. It does **not** establish that a real GPU takes twice as long, that throughput is halved, that 50% of the whole GPU is idle, or that half of a device's peak FLOP/s has been achieved.

### 7.6 Unequal path lengths

Consider a different four-position toy group. Three positions select path A, which contains two arithmetic instructions. One position selects path B, which contains four arithmetic instructions. Each path's selected positions stay active throughout that path. Use the same simplified arithmetic-issue rules as section 7.5.

```text
A1: 1110    3 useful operations
A2: 1110    3 useful operations
B1: 0001    1 useful operation
B2: 0001    1 useful operation
B3: 0001    1 useful operation
B4: 0001    1 useful operation
```

There are six issued group arithmetic instructions and 24 potential element-operation slots. The useful operations total `3 × 2 + 1 × 4 = 10`. The fraction is `10 / 24 ≈ 41.67%`.

Do not average the two path fractions (75% and 25%) with equal weight: the paths have different instruction counts. Weight each modeled issue equally under the assumptions of this exercise. A real timing comparison would require a workload-specific measurement methodology.

### 7.7 Distinguish arithmetic issue count from speedup

A four-element vector addition contains four mathematical additions. A suitable four-element SIMD add can express them in one vector arithmetic instruction. In an illustrative model where one scalar addition takes one issue slot and one four-element vector addition also takes one issue slot, the arithmetic instruction count changes from four to one. The arithmetic result count remains four.

Do not report fourfold application speedup from instruction counts alone. The scalar CPU might execute more than one instruction per cycle, the vector instruction might use multiple micro-operations or cycles, and memory movement or setup might dominate. A GPU may have a different scheduling model, data-transfer path, and amount of work in flight.

For example, suppose a hypothetical scalar execution path completes a workload in 20 ms, and a vectorized path completes the same work in 8 ms, including its own setup costs. The speedup calculated from those **assumed** total times is `20 / 8 = 2.5×`, not necessarily the vector width. If the baseline processed 100 elements, the corresponding throughputs would be `100 / 0.020 = 5,000 elements/s` and `100 / 0.008 = 12,500 elements/s`. These are internally consistent synthetic figures, not observations.

## 8. Engineering trade-offs and practical applications

### 8.1 Regularity, memory and arithmetic are different constraints

A regular array computation often makes it easier to distribute independent work, but arithmetic regularity alone is not sufficient for high performance. The memory system must supply operands and accept results. Even if all threads execute a common instruction, they may wait for data, access widely separated addresses, contend for bandwidth or exhaust a limited resource.

For an illustrative addition of N 32-bit integer elements from each of two input arrays into a separate output array, a simple logical payload accounting is:

```text
Input A: N × 4 bytes
Input B: N × 4 bytes
Output C: N × 4 bytes
Total logical payload read and written: 12 × N bytes
```

For N = 1,000,000, this is 12,000,000 bytes = 12 MB in decimal units. This counts the stated input and output elements once, not measured DRAM traffic. Actual traffic depends on caches, data placement, intermediate buffers, memory transactions, write policy and other implementation details. It also does not establish the total memory allocation of an application.

Changing a workload mapping from fewer logical threads that each process several elements to more logical threads that each process fewer elements can change the amount of execution state, scheduling work and intermediate storage. The effect depends on the mapping and on how many threads are actually resident at a given time. Additional threads do not guarantee proportional throughput. Registers, memory capacity, bandwidth, issue resources and workload granularity impose finite constraints. Lesson 04 introduces scheduling and residency; lessons 05–07 address the memory and transfer mechanisms more closely.

### 8.2 Industry application examples

| Workload | Illustrative computation | Parallel structure and limitations |
|---|---|---|
| Elementwise tensor addition | Add two collections of numerical values | Many independent positions; data movement can dominate a simple add. |
| Image processing | Apply a brightness adjustment to each pixel | Independent pixels can be processed in parallel. Clipping rules and image layout affect implementation. |
| Dense neural network arithmetic | Multiply and combine many numerical values | Regular work offers reuse and parallelism; not every operation is elementwise or independent. Matrix operations and specialized units are introduced in lessons 08–09. |
| Batched inference | Process several prediction requests together | May increase available parallel work, but model shape, variable input length, memory and waiting time affect the result. |
| Sparse graph processing | Examine different nodes and their neighbors | Unequal neighbor counts and irregular accesses can introduce varying workloads and divergent paths. |
| Data preparation | Apply a numerical transform to each record | Regular numeric columns may suit vectorization; parsing and variable record structure may have more complex dependencies. |

A **tensor** is a structured collection of numerical values, often represented with one or more dimensions. This brief definition is sufficient for the examples. We do not need tensor libraries or formal tensor algebra in this lesson.

For an example of image processing, take pixel intensities `[20, 100, 240, 250]` and increase each by 20, limiting valid intensities to 255. First calculate `[40, 120, 260, 270]`; then clip the final two values to obtain `[40, 120, 255, 255]`. Conceptually, clipping selects different results for different values. An implementation might use a vector minimum operation, conditional selection, or another supported approach rather than divergent branches. The mathematical condition does not prove that a compiler emits a branch.

For a batched inference example, suppose four independent input records are ready for a common transformation. The same operation can be applied to all four, but actual inference may include tokenization, different-length inputs, attention, matrix arithmetic and other work. A whole inference request is not necessarily assigned to exactly one GPU thread. The one-element-per-thread model is an introductory mapping, not a universal model architecture.

### 8.3 Trade-off reference

| Engineering consideration | Potential benefit | Limitation or question to verify |
|---|---|---|
| Vector instructions | Represent several element operations in fewer arithmetic instructions | Is the instruction and element type supported? Are operands available efficiently? |
| SIMT thread abstraction | Express work independently for many data elements | Are there enough suitable independent tasks? Do threads interfere or require coordination? |
| Uniform group control flow | More positions may participate in the same issued operation | Are memory or other resources the actual bottleneck? |
| Masking and tail handling | Preserve correctness for selective or partial work | What are inactive-lane semantics, and what work is still performed? |
| Larger workload | May expose more parallelism | Does it increase memory pressure, latency, or setup costs? |
| Grouping similar inputs | May reduce divergent control flow | Do reordering costs, memory access changes or correctness requirements outweigh the benefit? |
| CPU vector execution | Can accelerate local numeric computation without accelerator transfer | Is the CPU implementation vectorized and is the workload suitable? |
| GPU execution | Can exploit substantial parallel work | Are the backend and data placement appropriate, and does end-to-end benefit justify cost and power? |

The correct engineering objective is not to maximize the number of logical threads or to eliminate every branch. It is to satisfy workload requirements such as correct output, acceptable latency, throughput, cost, energy and operational reliability. Some algorithms contain essential conditions. Their performance must be evaluated in context.

### 8.4 Evidence-first troubleshooting awareness

Do not try to diagnose hardware from a single simplified symptom. Start with the observed workload and consider multiple explanations.

| Hypothetical symptom | Possible explanations | Appropriate next reasoning step |
|---|---|---|
| Parallel version slower than scalar version | Small workload, dispatch overhead, memory traffic, poor mapping, implementation differences | Define identical inputs and output requirements; compare end-to-end time boundaries before attributing the result to divergence. |
| Many different branches in the algorithm | Some groups may diverge, or compiler may use conditional selection; groups may be uniform | Trace branch outcomes per group on a small representative input. Do not equate source-level branches with hardware branch instructions. |
| Incorrect final elements for an uneven length | Missing bounds check, wrong index mapping, wrong vector tail handling | Manually enumerate valid indices and check the output contract. Do not execute unsafe code or access outside arrays. |
| Incorrect output involving communication | Dependence on another thread's value, inadequate synchronization or memory-ordering assumptions | Draw the producer-consumer relationship; consult the applicable execution and memory model before implementation. |
| Large logical thread count but low achieved throughput | Limited readiness, resource contention, bandwidth, dependencies or overhead | Identify what is actually observed, then choose an appropriate later measurement. Thread count alone is insufficient evidence. |

All table entries are hypotheses, not verified causes. No hardware changes, workload launches, profiling tools, or driver updates are needed here.

## 9. Guided practical activity — Trace the same computation in three models

**Purpose:** Develop architectural reasoning by manually modeling scalar, SIMD and SIMT execution. This is a lesson-level activity, not the module's later guided laboratory or assessed project.

**Tools and safety:** Paper or the existing authorized private learning workspace established in the module orientation, plus a calculator if helpful. Use only the synthetic arrays below. Do not install software, execute GPU kernels, allocate accelerator buffers, or use cloud compute. The exercise applies equally to learners with or without dedicated GPUs, on any operating system.

### Step 1 — Trace four scalar additions

Use `A = [1, 2, 3, 4]` and `B = [10, 20, 30, 40]`.

Draw four separate arithmetic instruction boxes. In each, record its operands, result and destination index. The expected output is `[11, 22, 33, 44]`. Explain why the order of independent additions does not affect the final output as long as the destination indices are preserved.

### Step 2 — Draw the vector model

Draw two four-position operand vectors, one conceptual vector add, and one four-position result vector. Label lane indices 0–3. Under the diagram write: "One modeled vector arithmetic instruction, four additions, no measured time." Explain why the register width and element type must support the requested vector operation.

### Step 3 — Draw the logical thread model

Assign T0, T1, T2 and T3 to the four element positions. Write the logical description `C[i] = A[i] + B[i]` once, then fill out each thread's operands and output index. Draw one toy group holding those threads and a separate box representing finite physical execution resources. Explain why four logical threads do not prove four physically simultaneous arithmetic units.

### Step 4 — Trace two control-flow patterns

Use the condition from section 6: even values double, odd values increase by one.

| Input | Expected path labels | Expected path masks (A/B) | Expected output |
|---|---|---|---|
| `[2, 4, 6, 8]` | A A A A | 1111 / none issued | `[4, 8, 12, 16]` |
| `[2, 3, 4, 5]` | A B A B | 1010 / 0101 | `[4, 4, 8, 6]` |

Draw the active positions for each issued arithmetic instruction. Calculate the useful-slot fractions under the assumptions of section 7.5. Record 100% and 50%, then write two sentences explaining why they are not measured GPU performance.

### Step 5 — Handle an uneven workload

Use `A = [2, 4, 6, 8, 10, 12, 14]` and `B = [1, 1, 1, 1, 1, 1, 1]`. With hypothetical width 4, mark two groups: indices 0–3 and 4–6 with one unused position. The masks are `1111` and `1110`. Compute the expected output `[3, 5, 7, 9, 11, 13, 15]` and valid-position fraction `7/8 = 87.5%`.

Draw a boundary around the seven valid positions. Identify the extra position as outside the logical array. Explain how a bounds check or appropriate tail strategy prevents an invalid access.

### Step 6 — Record and verify evidence

In `learning-notes.md`, record a session entry for lesson 03. Save your original diagram and calculations before looking at the independent exercise solutions. Use the existing evidence scheme:

| Field | Example entry |
|---|---|
| Evidence ID | `L03-E01` |
| Evidence class | SIM |
| Fixture | Four-position toy model; seven-element tail exercise |
| Assumptions | Width 4; one arithmetic issue per selected path; no real device timing |
| Result | Correct vector outputs and 7/8 valid-position fraction |
| Limitations | Hardware width, actual timing, memory traffic and achieved utilization not observed |
| Misconception corrected | Logical position does not imply dedicated physical lane or guaranteed cycle count |

This is a sample record, not evidence that you have performed the exercise. Write your own date, first attempt, correction and mastery result. If you use a calculator, the computation is still based on synthetic inputs; it is not accelerator telemetry. Keep your notes free of machine identifiers, credentials and unrelated private data.

## 10. Independent practice questions

Complete these without the solutions. Use the defined left-to-right mask convention throughout. The numerical scenarios are SIM. Provide intermediate calculations and explain your assumptions.

1. Define scalar, vector, element and index. Identify the length and the value at index 2 of `[8, 6, 4, 2]`.
2. Add `[3, 5, 7, 9]` and `[1, 2, 3, 4]` in scalar, vector and logical-thread forms. This is also the independent vector exercise in the learning journal.
3. Explain why an instruction performing a vector addition can represent multiple arithmetic operations, yet does not necessarily complete them all in one clock cycle.
4. How many 32-bit values fit in a hypothetical 256-bit vector register? How many 16-bit values fit? What additional fact is required to claim a particular vector arithmetic operation is supported?
5. A four-lane masked doubling operation receives `[3, 5, 7, 9]` with mask `1001`. Under our no-update teaching rule, calculate the output when inactive elements retain their initial values.
6. Four logical threads use the rule "if lane index is 0 or 3, double the value; otherwise add one" on `[3, 5, 7, 9]`. Write both masks and the final result. Explain why the masks do not encode the arithmetic operands.
7. Compare the mathematical vector representation of the computation with its SIMT description. What distinguishes control-flow semantics and the logical thread abstraction?
8. A toy group has width 4, with 11 independent elements. Calculate the number of groups, number of modeled positions, unused positions, last valid mask and valid-position percentage.
9. Apply the even/odd rule to the five-element vector `[1, 2, 3, 4, 5]` with width 4. Give valid masks and path masks for each group, and the final output.
10. Under section 7.5's assumptions, a four-position group has three threads selecting A and one selecting B. Each path contains one arithmetic instruction. Calculate the useful-slot fraction. Does changing the split from two/two to three/one change that fraction in this specific model?
11. In a separate four-position group, two positions select a path containing three arithmetic instructions; two select a path containing one arithmetic instruction. Calculate useful operations, potential slots and useful-slot fraction under the stated teaching rules.
12. Compare these eight-input arrangements: `[2,4,6,8,1,3,5,7]` and `[2,1,4,3,6,5,8,7]`. Use the even/odd rule and width 4. Count the modeled group arithmetic issues for each arrangement. What must be checked before recommending actual input reordering?
13. A CPU implementation of a vector operation takes an assumed 80 ms end-to-end; a GPU version takes 15 ms for device computation and 25 ms for other required work. Calculate the ratio of CPU total time to GPU device-computation time, and the end-to-end speedup. Why should the first ratio not be called a matched compute-only benchmark?
14. Calculate the simple logical payload read and written for adding two 32-bit integer vectors of 250,000 elements into a separate output vector. Why is that not a measured DRAM traffic quantity?
15. Explain why two threads in the same execution group cannot simply assume that a shared-data producer has completed before a consumer reads. What is the role of synchronization?
16. A colleague says "CUDA uses 32-thread warps, so all GPUs execute exactly 32 arithmetic operations in every clock cycle." Identify the incorrect inferences.
17. Which workload is a more obvious candidate for the elementwise parallel model: independently increasing one million pixel values by a fixed amount, or a particular running-sum procedure where every output depends on its previous output? Explain what could change your assessment of their real implementation performance.
18. An engineer reports a toy branch-trace useful-slot fraction of 50% as actual hardware utilization. Correct the report, identify its evidence class, and specify one kind of additional evidence necessary to make a device-level performance claim.

## 11. Independent practice — answer checks and explanations

Do not use these solutions as your first attempt. Record corrections in your learning journal.

**1.** A scalar is one value. A vector is an ordered collection; each element is one value at an index. The vector has length 4 and the value at index 2 is 4.

**2.** Four scalar additions are `3+1=4`, `5+2=7`, `7+3=10`, `9+4=13`. The vector result is `[4, 7, 10, 13]`. In the logical thread model, T0–T3 each use their matching input positions and store to C[0]–C[3]. The same mathematical results are obtained.

**3.** A vector arithmetic instruction defines an operation across multiple elements, but the processor may pipeline it, split it across execution resources or wait for operands. Instruction count, arithmetic operation count and elapsed time are different quantities.

**4.** `256 / 32 = 8` elements; `256 / 16 = 16` elements. The actual instruction set, supported element type and execution environment must permit the intended operation. A register capacity calculation does not prove such support.

**5.** Active positions 0 and 3 produce `3×2=6` and `9×2=18`; positions 1 and 2 remain 5 and 7. Output: `[6, 5, 7, 18]`. The no-update rule is explicitly assumed for this teaching example.

**6.** Path A mask `1001`; path B mask `0110`. The output is `[6, 6, 8, 18]`. The masks encode participation positions under the display convention, not data values or arithmetic instructions.

**7.** A SIMD vector operation expresses a common instruction over a vector of element positions, with masking where supported. SIMT expresses work through logical threads with individual state and control-flow semantics, then groups compatible work for hardware issue. A mathematical vector expression by itself establishes neither implementation.

**8.** `ceiling(11/4) = 3` groups; `3×4 = 12` modeled positions; `12−11 = 1` unused position. The final group represents elements 8, 9 and 10, so the mask is `1110`. `11/12×100 ≈ 91.67%`, a modeled valid-position percentage.

**9.** G0 valid mask `1111`, even/A mask `0101`, odd/B mask `1010`. G1 valid mask `1000`; A has no participating positions and is not issued in this model; B mask `1000`. The final output is `[2, 4, 4, 8, 6]`. There is no output for the three unused positions in G1.

**10.** `3 + 1 = 4` useful arithmetic operations; `2×4 = 8` potential slots. Fraction `4/8 = 50%`. The two/two split also has four useful operations across two issues, so the fraction is unchanged under these narrow assumptions. This does not imply identical real timing for different branch patterns.

**11.** Useful operations: `2×3 + 2×1 = 8`. Four modeled issues, each with four potential positions, produce 16 potential slots. Fraction `8/16 = 50%`. Different path lengths do not change this result because each path has the same number of active positions here.

**12.** The first arrangement has two internally uniform groups, so there are two modeled arithmetic issues total. The second has two divergent groups, each with two issued arithmetic paths, so there are four issues total. Check correctness, restoration of output order, preprocessing overhead, memory-access behavior, actual implementation and end-to-end performance before recommending reordering.

**13.** The CPU-total/device-compute ratio is `80/15 ≈ 5.33×`. This compares different timing boundaries, so it is not a matched compute-only comparison. GPU end-to-end time is `15+25=40 ms`; the matched assumed end-to-end speedup is `80/40=2×`. Neither is observed performance.

**14.** Each vector contains `250,000×4=1,000,000 bytes`. Two inputs plus one output give `3,000,000 bytes = 3 MB` logical payload. Actual traffic may differ due to caches, transactions, intermediate storage and memory-system behavior.

**15.** Group membership does not necessarily establish ordering, visibility or completion of another thread's memory operations. A producer-consumer algorithm must use correct dependency design and suitable synchronization or ordering guarantees for the memory model and participation scope.

**16.** CUDA's warp width is not a universal width for all GPUs; AMD wavefront organization can differ. Logical group width is not an issue rate or a physical arithmetic-unit count. Instruction type, active masks, scheduling, pipeline characteristics and available resources all matter. Even for NVIDIA hardware, the asserted per-cycle operation count does not follow from warp size alone.

**17.** Independent pixel transformations directly expose data-level parallelism. The stated sequential running-sum procedure contains a dependency chain; parallel algorithms can reformulate it, but not by naively assigning each dependent step to an independent worker. Hardware, data layout, setup, memory behavior, workload size and algorithmic changes affect actual performance.

**18.** Correct report: "In a synthetic four-position group arithmetic trace, 4 of 8 potential element-operation slots were useful under the stated assumptions (50%). Actual GPU utilization and elapsed time are unknown." Class SIM. A real claim would require authorized measurements with a defined workload, tool metric, timing boundary, sampling window, hardware and software configuration. This module's paper exercise does not require such measurements.

## 12. Common misconceptions and lesson summary

| Misconception | Correct interpretation |
|---|---|
| Scalar means a CPU can never process multiple independent operations in parallel. | Scalar describes operation granularity; modern CPUs can overlap and issue independent scalar operations. |
| Vector length equals SIMD width. | The data length can be much larger than the number of elements a particular instruction operates on. |
| A vector expression guarantees SIMD hardware execution. | Mathematical notation describes a computation; software chooses a supported implementation. |
| SIMD is CPU-only and SIMT is an entirely unrelated GPU hardware category. | The concepts are related; SIMT thread-level semantics can map to vector-like grouped execution resources. |
| Each GPU logical thread is a physical core. | Logical threads are scheduled on finite shared hardware resources. |
| All threads in a group always follow exactly the same path at every instant. | Threads have logical control flow; issue, masking, divergence and reconvergence are implementation-dependent. |
| A mask of zero writes a zero to the corresponding output. | Mask semantics depend on the instruction; in this model inactive positions make no update. |
| Every conditional expression causes branch divergence. | Divergence depends on group outcomes and compiled execution; uniform paths and conditional selection are possible. |
| All partially filled groups are bugs. | Partial groups can be valid when the unused positions are handled safely. |
| 50% useful slots means 50% measured GPU utilization. | It is a synthetic arithmetic ratio, not a device telemetry metric or benchmark. |
| Group membership ensures correct communication between threads. | Appropriate synchronization and memory-ordering guarantees are required. |
| More threads always increase throughput. | Resource limits, dependencies, memory traffic, overhead and workload granularity constrain benefits. |

### Formula and interpretation reference

| Quantity | Formula | Interpretation boundary |
|---|---|---|
| Vector register packing | register bits / equal element bits | Whole elements if divisible; supported instructions must be verified separately. |
| Elementwise addition | C[i] = A[i] + B[i] | One independent result per valid input position in this example. |
| Toy group count | ceiling(N/W) | Assumes one element per position, positive width and rounded-up grouping. |
| Modeled unused positions | G×W−N | Tail positions only; not physical idle units. |
| Valid-position fraction | N/(G×W) | Requires nonzero total modeled positions. |
| Active-lane fraction | active positions / W | For a defined modeled group operation. |
| Useful-slot fraction | total active positions across issues / (I×W) | Equal-width simplified arithmetic-issue model, not actual GPU utilization. |
| Logical add payload | 3×N×bytes per element | Two full input reads and one output write counted once; not measured traffic. |
| Speedup | baseline elapsed time / new elapsed time | Requires comparable workload and timing boundaries. |
| Throughput | completed work / elapsed time | Define the work unit and measurement boundary. |

The core idea is that scalar and vector describe how values are represented and operated on, SIMD describes a shared instruction over multiple elements, and SIMT describes logical thread execution that can be grouped for instruction issue. Neither grouping width nor a count of logical threads establishes application speedup. Correct indexing, control flow, data movement, synchronization and actual architecture all influence execution.

## 13. Mastery verification and progression

### 13.1 Closed-book mastery demonstration

Before consulting your notes, complete a new four-position example:

1. Add `[4, 2, 8, 6]` and `[1, 3, 5, 7]` using scalar, vector and logical-thread traces.
2. For the rule "values of at least 10 double, other values increase by one," use the resulting vector as input. Mark the masks, list the final result, and compute the useful-slot fraction under the one-instruction-per-path toy model.
3. Draw the execution groups for nine independent elements at width 4. Mark the final mask and explain why the unused positions cannot access array elements.
4. In your own words, distinguish SIMD from SIMT and logical threads from physical lanes. Explain why equal-width groups are not necessarily equivalent hardware resources.
5. Explain one reason a divergent group may be less efficient, one reason a uniform group may still be slow, and one reason a paper trace cannot prove device utilization.
6. Explain the producer-consumer synchronization concern, without writing or executing GPU code.

**Check after completing the attempt:** the first vector sum is `[5, 5, 13, 13]`. A mask `0011` doubles the values at positions 2 and 3; B mask `1100` increments the first two. The result is `[6, 6, 26, 26]`, with 4 useful arithmetic operations across 8 potential slots (50% in the toy model). Nine elements require three groups, with final mask `1000`; three positions are unused. The remaining explanations should explicitly distinguish logical and physical quantities, explain evidence limits, and avoid assuming lockstep correctness.

### 13.2 Lesson readiness checklist

Mark each item only after producing the corresponding explanation or evidence.

- [ ] I can explain scalar and vector arithmetic, including independent and dependent computation.
- [ ] I can trace the original four additions in all three representations.
- [ ] I can explain SIMD and SIMT and identify why they are related but not identical concepts.
- [ ] I can identify lane order, thread index, active mask and destination index.
- [ ] I can calculate group counts, tail masks and useful-slot fractions from stated assumptions.
- [ ] I can trace uniform and divergent control flow and identify the limits of the simplified model.
- [ ] I can explain why synchronization is necessary in some cooperating-thread algorithms.
- [ ] I can distinguish synthetic arithmetic and estimated behavior from actual measured performance.
- [ ] I can explain at least two engineering trade-offs and two AI-related applications.
- [ ] I have recorded my own work, mistakes, corrections and learning status in `learning-notes.md`.

If an item fails, revisit the relevant section, solve a different example and record the correction. This lesson-level checklist supports progression; it does not replace the module's separately defined project and mastery thresholds. Do not declare that you have demonstrated actual GPU programming or profiling capability based on these conceptual exercises.

### 13.3 Handoff to the next lesson

The next lesson is `04-gpu-cores-streaming-multiprocessors-warps-and-wavefronts.md`. It will build on the distinctions between logical threads, execution groups and finite processing resources, introducing NVIDIA streaming multiprocessors, AMD compute units, scheduling, resident groups and occupancy awareness. Detailed GPU memory hierarchy follows in lesson 05. Actual kernel programming, vector intrinsics, compiler optimization and detailed GPU race analysis remain outside the scope of the current lesson.

Advance only after you can independently explain the four-element examples, masks, tail handling and the logical-versus-physical distinction. Preserve any unresolved gaps in your learning notes rather than treating completion of reading as mastery.
