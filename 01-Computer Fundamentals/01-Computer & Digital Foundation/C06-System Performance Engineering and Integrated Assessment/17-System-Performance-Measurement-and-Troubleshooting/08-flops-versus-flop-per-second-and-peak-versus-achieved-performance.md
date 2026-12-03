# 08 — FLOPs versus FLOP per Second and Peak versus Achieved Performance

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `08-flops-versus-flop-per-second-and-peak-versus-achieved-performance.md`

## 1. Learning objectives and prerequisite readiness

Imagine that an accelerator is advertised as capable of 100 trillion floating-point operations per second. An application uses that accelerator, but it takes longer than expected to produce an answer. Is the advertisement wrong? Is the application inefficient? Is the GPU waiting for data? We cannot answer from the advertised number alone.

A floating-point operation count describes an amount of arithmetic work. A floating-point operation rate describes how quickly such work is performed. A theoretical peak describes an ideal arithmetic capability under stated conditions. An achieved rate describes arithmetic work per elapsed time for a defined workload and scope. A useful application outcome, such as a correct answer delivered within a latency target, is a separate measure.

This lesson connects these distinctions to the resource observations in Lessons 01–07. The aim is to count small computations, calculate arithmetic rates, interpret specifications, and reason responsibly about measured performance. You do not need to program a GPU, train a model, install a profiler, or perform advanced linear algebra.

By the end, you should be able to:

- Explain floating-point operations, FLOP counts, FLOP/s, GFLOP/s and TFLOP/s, using unambiguous units.
- Distinguish operations, instructions, cycles, multiply-accumulates (MACs), and application outputs.
- Count scalar arithmetic, dot products and small matrix multiplications under explicitly stated conventions.
- Explain how vector lanes, FMA instructions and specialized matrix execution units contribute to an ideal rate.
- Distinguish precision-specific, dense, sparse and effective dense-equivalent arithmetic specifications.
- Derive theoretical peak rates from explicitly supplied architectural assumptions.
- Calculate achieved rates and percentages of a matching peak, preserving the evidence status of the inputs.
- Explain why arithmetic throughput is neither GPU busy time nor tokens/s, nor proof of correctness or energy efficiency.
- Identify invalid timing boundaries and incompatible performance comparisons; propose safe checks rather than unsupported diagnoses.

### 1.1 Prerequisite checkpoint

Review Module 02 (number systems and digital data representation), Module 04 (CPU organization and instruction execution), and Module 16 (GPU and AI accelerator architecture, especially floating-point formats and multiply-accumulate intuition). Lessons 01–02 supply throughput and unit reasoning; Lessons 03–07 supply bottleneck, CPU, memory, storage, network and accelerator context.

| Readiness question | Expected understanding |
|---|---|
| What is a floating-point number? | A finite-precision representation of a real-number approximation, with significand and exponent information. |
| What is a clock cycle? | A period of the relevant clock signal; not automatically one instruction or one operation. |
| What is 30 ms in seconds? | 0.03 s. |
| What is 1 GHz? | 1 billion cycles/s. |
| What does throughput describe? | Defined completed work per unit of time. |
| What is the difference between GPU activity and memory occupancy? | Activity describes use over time under a tool-specific definition; occupancy here is memory bytes used relative to capacity. |
| What is a MAC? | A multiplication combined with accumulation into an existing value, conceptually `accumulator = accumulator + a × b`. |

If any answer is unfamiliar, revisit only the relevant prerequisite. These checks are a readiness aid, not proof that the original prerequisite lessons have been mastered.

### 1.2 Learning sequence and evidence convention

Study in this order: arithmetic representation → operation count → dot product and matrix multiplication → execution mechanism → peak rate → precision and sparsity → achieved rate → application interpretation → guided activity → independent practice → mastery verification.

All performance numbers, device specifications, prices and timelines in this lesson are fictional instructional values unless explicitly described otherwise. The evidence classes established in the module README apply:

| Label | Meaning in this lesson |
|---|---|
| SUPPLIED-SYNTHETIC | Fictional operation counts, device profiles, times and telemetry given in an exercise. |
| CALCULATED | Arithmetic derived from identified inputs and a declared counting convention. |
| ESTIMATED | A model-based work count, runtime or resource prediction; not a hardware observation. |
| SPECIFICATION | A published, identified hardware rating under its stated conditions; none of the fictional profiles is a real specification. |
| OBSERVED | A value actually collected by the learner on an authorized system with scope, interval, tool and units recorded. |
| UNKNOWN | Missing or unsupported information; not zero. |

The core lesson is offline. Paper, a calculator, or a private text editor is sufficient. Do not generate GPU workloads or collect privileged telemetry for this lesson. No new software, driver changes, cloud allocation, stress tests, real customer data or hardware purchase is required.

## 2. Fundamental concepts: an amount of work versus a rate

### 2.1 What is a floating-point operation?

A computer performs arithmetic on encoded values. If the operands are represented in a floating-point format, an arithmetic operation such as a floating-point addition or multiplication produces a floating-point result according to the operation's precision and rounding rules.

For example, suppose the following values are stored in an appropriate floating-point format:

```text
2.0 + 3.0 = 5.0        one floating-point addition
2.0 × 3.0 = 6.0        one floating-point multiplication
2.0 × 3.0 + 4.0 = 10.0 two arithmetic operations by our add/multiply convention
```

The expressions use exact small values for clarity. Real floating-point arithmetic may round a result because the chosen format cannot represent every mathematical real number exactly. Floating-point division and other arithmetic can also be counted when a metric defines their treatment. This lesson uses addition and multiplication as the standard counted operations. Other functions, such as exponential or square root, do not have a universal cost expressed as a fixed number of these operations; a specific performance methodology must say how they are treated.

A floating-point operation is not a bit, a byte, a parameter, a token, or necessarily a machine instruction. A whole neural network layer may involve many arithmetic operations, while a single instruction can operate on multiple values.

The notation used throughout this module is deliberately explicit:

| Term | Meaning | Example |
|---|---|---|
| FLOP | One floating-point operation under the stated convention | 1 multiply |
| FLOPs | Plural count of operations | 6 billion FLOPs |
| FLOP/s | Floating-point operations per second | 200 GFLOP/s |
| FLOPS | Common alternative spelling for the rate; ambiguous usage exists | Read the definition, not capitalization alone |
| MAC | One multiply-accumulate | Often counted as 2 FLOPs for FP arithmetic |
| OPS or TOPS | Operations or tera-operations per second, possibly integer or other operations | Not automatically FLOP/s |

This notation is a teaching convention, not a claim that all publications use the same spelling. In an engineering report write the quantity and units explicitly.

### 2.2 Decimal prefixes for operation counts and rates

The following prefixes scale arithmetic counts and rates by powers of ten, not by powers of two.

| Prefix | Multiplier | Rate notation |
|---|---:|---|
| kilo (k) | 1,000 | kFLOP/s |
| mega (M) | 1,000,000 | MFLOP/s |
| giga (G) | 1,000,000,000 | GFLOP/s |
| tera (T) | 1,000,000,000,000 | TFLOP/s |
| peta (P) | 1,000,000,000,000,000 | PFLOP/s |

A billion is 1,000,000,000 (100 crore). A trillion is 1,000 billion (100,000 crore). One TFLOP/s equals 1,000 GFLOP/s. These are decimal units even when a related memory size is stated in GiB.

```text
FLOP/s -- divide by 1,000 --> kFLOP/s -- divide by 1,000 --> MFLOP/s
       -- continue --> GFLOP/s --> TFLOP/s --> PFLOP/s
Reverse direction: multiply by 1,000 at each adjacent step.
```

**Worked example:** Convert 2.5 TFLOP/s to GFLOP/s.

1. Identify the quantity: rate, not total operations.
2. Use 1 TFLOP/s = 1,000 GFLOP/s.
3. Multiply 2.5 × 1,000 = 2,500 GFLOP/s.
4. Equivalently, 2.5 × 10¹² FLOP/s.

**Check:** 2,500 GFLOP/s ÷ 1,000 = 2.5 TFLOP/s. The elapsed time has not been specified; no total operation count can be inferred.

### 2.3 The relationship among work, time and rate

Define:

- `W`: counted floating-point work (FLOPs).
- `t`: elapsed duration in seconds, positive and measured or explicitly assumed.
- `P`: arithmetic rate (FLOP/s).

\[
P = \frac{W}{t}, \qquad W = P t, \qquad t = \frac{W}{P}.
\]

The last relationship requires a positive rate. Predicting time with an assumed rate also requires that the rate represent the relevant work and interval; a peak specification is not a measured sustained rate.

**Example:** A hypothetical workload performs 600 million counted FP32 operations in 0.2 s.

\[
P=\frac{600\times10^6\ \text{FLOP}}{0.2\ \text{s}}
=3\times10^9\ \text{FLOP/s}=3\ \text{GFLOP/s}.
\]

The rate is larger than the number of operations expressed in billions because the job lasted less than one second. If it could sustain the same rate for 2 s, the counted work would be 6 billion FLOPs. That is an extrapolation, not a second observation.

A faster rate for the same count implies a shorter duration, if both share the same work and time definitions. Different counts invalidate this shortcut. For example, 1 billion FLOPs in 0.1 s and 2 billion in 0.2 s both equal 10 GFLOP/s, but the jobs do different amounts of arithmetic and finish at different times.

## 3. How arithmetic operations relate to hardware execution

### 3.1 Scalar and vector operations

A scalar arithmetic operation works on an individual value. A vector instruction can apply an operation to multiple elements in parallel, depending on the instruction, vector width, format, available lanes and masking.

```text
Scalar add:  a0 + b0 -> c0                         1 FLOP
Vector add:  [a0 a1 a2 a3] + [b0 b1 b2 b3]
                       -> [c0 c1 c2 c3]            4 FLOPs if all lanes active
Vector FMA:  [a0 a1 a2 a3] × [b0 b1 b2 b3] + [d0 d1 d2 d3]
                       -> [c0 c1 c2 c3]            8 FLOPs if all lanes active
```

This diagram represents arithmetic semantics, not the internal wiring or a guaranteed instruction throughput of a particular processor. If only two lanes perform the intended arithmetic, a useful-work count can be smaller than an instruction's full-width nominal count. Hardware counters may use a different convention; inspect their definitions before converting them into operation counts.

A hypothetical 128-bit vector holds four FP32 values or eight FP16 values, assuming ordinary packed elements with no additional metadata. That storage relationship alone does not prove support for FP16 vector arithmetic, FMA or twice the rate. The implementation and issued instruction path must support it.

### 3.2 Multiply-accumulate and fused multiply-add

Many numerical workloads repeatedly multiply values and add the products to a running total.

```text
                 a -----+
                         × ---- product ----+
                 b -----+                    + ---- next accumulator
                 previous accumulator ------+
```

The mathematical expression is `a × b + c`, where `c` is the existing accumulator. A floating-point FMA computes the expression with a single rounding of the exact intermediate expression to the destination format. Separate floating-point multiply and add operations normally round at each operation. Fusing can change the numerical answer; mathematical equivalence does not guarantee identical floating-point bits.

In the usual add/multiply FLOP counting convention, a scalar FMA contributes two FLOPs: one multiplication and one addition. It may be implemented by one architectural instruction, with an internal pipeline spanning more than one cycle. Two FLOPs do not imply two instructions, two clock cycles or two distinct rounding operations. A non-fused MAC may also be counted as two operations, provided its arithmetic is floating-point and the counting convention includes both parts. Integer MACs must be labeled separately.

For a simple example, starting with accumulator 4.0, multiply 2.0 by 3.0 and add 4.0. The result is 10.0. Count two FLOPs; do not count the initial value assignment as a third arithmetic operation.

**Rounding intuition:** imagine a fictional decimal floating-point format that retains three significant digits. The exact expression `1.23 × 1.23 − 1.51` equals `0.0029`. Separately rounding the product `1.5129` to three significant digits gives `1.51`, so subtracting `1.51` produces zero. Rounding the entire expression only once gives `0.00290`. This example illustrates how a fused operation can preserve information lost through intermediate rounding. It is a decimal teaching model, not an IEEE binary-format test. FMA is not a guarantee that every subsequent computation is accurate.

### 3.3 Instruction throughput, latency and pipelines

From Module 04, an instruction is an architecture-defined command. Clock frequency describes cycles per second. Instruction throughput counts instructions issued or completed per interval at a specified boundary. Instruction latency describes the time until its result is available to a dependent operation. Neither is identical to arithmetic operation throughput.

Consider fictional execution hardware capable of accepting one independent vector FMA per cycle, with four active lanes per instruction. Each lane contributes two FLOPs. Its ideal arithmetic issue throughput is eight FLOPs per cycle. If the FMA result takes four cycles to become available to a dependent instruction, a chain of dependent operations may not achieve that issue rate, even though independent operations could keep the pipeline occupied.

```text
Ideal independent operations, schematic cycles (not a real CPU):
Cycle          1    2    3    4    5    6    7
Issue A        I
Issue B             I
Issue C                  I
Issue D                       I
Issue E                            I
Result A                      R
Result B                           R
Result C                                R

Dependency chain: B cannot use A's result before it is available.
Pipeline throughput and the latency of one operation are distinct.
```

The diagram uses four occupied cycle slots from issue to result (A issued in cycle 1, result available at the end of cycle 4). It is a conceptual schedule, not measured processor behavior. The clock, lane count, instruction issue capacity and dependency model must be stated before deriving an arithmetic rate.

### 3.4 CPU and accelerator data path

```text
Input values in host memory
          |
          v
CPU prepares input / submits work
          |
          v (transfer if required; shared-memory systems differ)
Device memory <--> cache / local storage <--> registers
                                            |
                                            v
                           Scalar, vector or matrix arithmetic units
                                            |
                                            v
                                      Output values
                                            |
                                            v
                  Completion / transfer / postprocessing / validation
```

A GPU may have many parallel arithmetic units and specialized matrix hardware. It still needs inputs, scheduled instructions, available memory and output handling. On a CPU, instruction dispatch and data access similarly constrain how much arithmetic executes. More arithmetic capacity cannot accelerate an unrelated waiting stage. Some of these stages can overlap; do not automatically add all stage durations unless the workload is explicitly sequential.

## 4. Counting dot products and matrix multiplications

### 4.1 Dot product: the basic calculation

A vector is an ordered list of values. A dot product multiplies corresponding elements and sums the products. No prior matrix algebra is required to follow this lesson.

For vectors `a = [2, 3, 4]` and `b = [5, 6, 7]`, interpreted as floating-point values:

```text
Position       1       2       3
A              2       3       4
B              5       6       7
Multiply      10      18      28
                  \    |    /
                   10+18+28 = 56
```

**Convention A — initialize from the first product:**

1. Compute 2 × 5 = 10. One multiply.
2. Compute 3 × 6 = 18. One multiply.
3. Add 10 + 18 = 28. One add.
4. Compute 4 × 7 = 28. One multiply.
5. Add 28 + 28 = 56. One add.

Total: 3 multiplications + 2 additions = **5 FLOPs**.

**Convention B — accumulate from zero with three FP MACs:**

| Step | Accumulator expression | Result | Count |
|---|---|---:|---:|
| Initial | Assign 0 | 0 | 0 |
| 1 | 0 + 2 × 5 | 10 | 2 |
| 2 | 10 + 3 × 6 | 28 | 2 |
| 3 | 28 + 4 × 7 | 56 | 2 |
| Total | | 56 | 6 |

If all three multiply-accumulate operations are counted, the total is **6 FLOPs**, even if the hardware/compiler eliminates the first addition or implements the operations differently. This is a declared algorithmic convention, not a hardware counter reading. Both conventions produce 56 here, but need not produce identical rounded results for arbitrary values or execution orders.

### 4.2 General dot product count

For a vector of length `n ≥ 1`:

\[
W_A=n+(n-1)=2n-1\ \text{FLOPs}.
\]

For zero-initialized MAC accounting:

\[
W_B=2n\ \text{FLOPs}.
\]

These formulae assume a straightforward dense dot product, no other arithmetic, and the stated counting convention. A zero-length dot product needs a separate definition; do not apply `2n−1` to it. Values stored as integers and processed by integer instructions are not FP work simply because their arithmetic result looks the same. For a length-1 vector, Convention A counts one multiply, Convention B counts one multiply plus an addition to zero.

Example: length 100 requires 100 multiplications and 99 additions = 199 FLOPs under A, or 200 under B. The one-operation difference is about 0.5% of the B count, but for tiny vectors the relative difference can be significant. For length 3, the difference is one operation out of six (about 16.7%). Always name the convention even when the difference is small.

### 4.3 Matrix multiplication from dot products

A matrix is a rectangular arrangement of values. Its shape is written rows × columns. Multiplying matrix A of shape `m × k` by matrix B of shape `k × n` produces matrix C of shape `m × n`. The inner dimension `k` must match. Every output cell is a dot product of one row of A and one column of B.

```text
A (2 × 3)        B (3 × 2)             C (2 × 2)
[ 1  2  3 ]      [ 7   8 ]             [ 58   64 ]
[ 4  5  6 ]  ×   [ 9  10 ]       =     [139  154 ]
                 [11  12 ]
```

Compute the four outputs independently:

- C11 = 1×7 + 2×9 + 3×11 = 7 + 18 + 33 = 58.
- C12 = 1×8 + 2×10 + 3×12 = 8 + 20 + 36 = 64.
- C21 = 4×7 + 5×9 + 6×11 = 28 + 45 + 66 = 139.
- C22 = 4×8 + 5×10 + 6×12 = 32 + 50 + 72 = 154.

Each output needs three multiplies and two adds under Convention A. Four outputs give 12 multiplies + 8 adds = 20 FLOPs. Under zero-accumulator MAC accounting, each output is 6 FLOPs, so 4 × 6 = 24 FLOPs.

### 4.4 General matrix multiplication formulas

For positive dimensions `m`, `k`, `n`, simple dense arithmetic and `C = AB`:

\[
\begin{aligned}
\text{output cells}&=mn,\\
\text{multiplications}&=mnk,\\
\text{additions (A)}&=mn(k-1),\\
W_A&=mn(2k-1),\\
W_B&=2mnk.
\end{aligned}
\]

`2mnk` is the common conventional count for dense matrix multiplication, exact for counting `k` MACs per output and an approximation to the first-product arithmetic count. Neither formula automatically covers an existing output matrix scaled and added, a bias, activation, data conversion, padding, data movement or a different multiplication algorithm. A library can use specialized algorithms; the analytical work count and physically executed arithmetic may differ.

**Worked example:** A 128 × 64 matrix multiplied by a 64 × 32 matrix produces a 128 × 32 matrix.

1. Output count = 128 × 32 = 4,096.
2. Each output has 64 multiplies and 63 adds under A.
3. A count = 4,096 × 127 = 520,192 FLOPs.
4. B count = 2 × 128 × 64 × 32 = 524,288 FLOPs.
5. Difference = 4,096 FLOPs, exactly one per output.

The numerical result is a **calculated model count**, not evidence that a particular CPU or GPU executed exactly that number. It can be used with a matching time measurement to estimate a conventional application arithmetic rate.

**Shape warning:** an `m × k` by `k × n` matrix multiplication is not element-by-element multiplication. Multiplying two equal-shaped arrays element by element counts one multiplication per output, not a dot product per output.

### 4.5 Why counting the correct scope matters

Suppose a simplified layer multiplies a 2 × 3 input by a 3 × 2 weight matrix and then adds one bias per output. Under B accounting the matrix operation contributes 24 FLOPs and the four bias additions contribute 4, for 28 modeled FLOPs. Under A accounting the result is 20 + 4 = 24 FLOPs. Bias arithmetic is additional to the simple product; loading the weights and storing the output are not FP additions or multiplications.

A complete neural network may contain many more operations and other stages. This lesson does not derive full-model counts, training FLOPs, attention complexity or parameter-to-FLOP rules. The small matrix is a conceptual foundation for those later topics.

## 5. Theoretical peak computational performance

### 5.1 What a peak means

A theoretical peak is a calculated or specified arithmetic throughput for a defined architecture, operation mix, precision, execution mode, device scope and clock basis. It assumes that the relevant units can be kept supplied with suitable independent work at their ideal issue throughput. It does not include every real application delay and is not a guarantee that a job will sustain that rate.

For identical independent processing units in a simplified architecture, define:

- `C`: number of contributing units (for this CPU example, physical cores).
- `f`: assumed clock frequency per unit in cycles/s.
- `q`: ideal FP operations issued per cycle per unit under the selected instruction and counting convention.
- `P_peak`: theoretical arithmetic rate in FLOP/s.

\[
P_{\mathrm{peak}}=C\,f\,q.
\]

Unit check: each core contributes `f × q` = cycles/s × FLOP/cycle = FLOP/s; summing over `C` identical cores gives the total rate. For different units or clocks, sum the relevant individual rates under justified simultaneous-operation assumptions; do not multiply unrelated resources together.

### 5.2 Roadmap example: four-core ideal CPU

Supplied assumptions: four independent physical cores, fixed 2 GHz clock for each, eight dense FP32 operations per cycle per core, all four able to sustain the assumed ideal issue rate concurrently.

1. Convert `2 GHz = 2 × 10⁹ cycles/s`.
2. Rate per core = `2 × 10⁹ × 8 = 16 × 10⁹ FLOP/s`.
3. Four cores: `4 × 16 × 10⁹ = 64 × 10⁹ FLOP/s`.
4. Convert to **64 GFLOP/s**.

This is the required hypothetical result, not the specification of a particular processor. A core count from an OS display might include hardware threads; multiplying a physical-core issue rate by logical CPU count can double-count shared execution resources. Frequency can change with thermal, power and instruction mix conditions. The assumed number of operations per cycle also depends on instruction support and architecture.

### 5.3 Deriving the operations-per-cycle assumption

For a fictional vector execution path, suppose each core can issue `r` relevant vector instructions per cycle, each operates on `v` active floating-point lanes, and each lane performs `a` counted operations per instruction. Under ideal compatible issue assumptions:

\[
q = rva.
\]

For a four-lane vector FMA, `r=1`, `v=4`, `a=2`, so `q=8 FLOP/cycle/core`. At 2 GHz the previous four-core result follows. If the architecture actually supports two independent such vector FMAs per cycle and can feed both, `q=2×4×2=16` and the ideal rate becomes 128 GFLOP/s. This second number is also only a model. Two instruction types that share execution resources cannot automatically reach their individual peaks at the same time.

| Fictional issue path per core | Active lanes | Issued instructions/cycle | FLOPs/lane | Ideal FLOP/cycle |
|---|---:|---:|---:|---:|
| Scalar add | 1 | 1 | 1 | 1 |
| Scalar FMA | 1 | 1 | 2 | 2 |
| Vector add | 4 | 1 | 1 | 4 |
| Vector FMA | 4 | 1 | 2 | 8 |
| Two independent vector FMAs | 4 | 2 | 2 | 16 |

The table illustrates alternative assumptions, not simultaneously available operations or a real instruction set. SIMD width alone cannot tell you the number of instructions accepted per cycle, the number of supported lanes, or actual rate. A matrix accelerator may publish a tile-level throughput instead; the same idea of work per interval applies, but use the correct architectural definition.

### 5.4 Peak-based ideal time is a bound, not a schedule

For a fixed conventional arithmetic count and a valid upper bound `P_peak` on that same count per second, ideal arithmetic duration satisfies `t ≥ W/P_peak`. This lower bound is conditional on matched scope and operation conventions. It does not include missing work, communication, initialization, memory access delays or output validation; it is not a realistic execution time estimate unless additional evidence justifies that approximation.

Example: 6 billion FP32 operations and a matching 500 GFLOP/s peak imply:

\[
t_{\mathrm{ideal}}=\frac{6\times10^9}{500\times10^9}=0.012\ \mathrm{s}=12\ \mathrm{ms}.
\]

If the supplied completed duration is 30 ms, the job exceeds the 12 ms ideal lower bound. The difference does not tell us which resource caused the extra time. More detailed bottleneck reasoning follows in Lesson 09.

## 6. Precision, specialized execution and sparsity

### 6.1 Floating-point formats and engineering implications

From digital representation, a floating-point format trades precision and range within a fixed number of bits. Precision concerns the ability to distinguish nearby values; range concerns the sizes of values representable. The following table describes common binary formats (normal values have an implicit leading significand bit; the fraction field is explicitly stored). It does not describe every specialized or configurable mode.

| Format | Total bits | Sign bits | Exponent bits | Fraction bits | Bytes/value in ordinary unpacked storage |
|---|---:|---:|---:|---:|---:|
| FP64 (binary64) | 64 | 1 | 11 | 52 | 8 |
| FP32 (binary32) | 32 | 1 | 8 | 23 | 4 |
| FP16 (binary16) | 16 | 1 | 5 | 10 | 2 |
| BF16 (bfloat16) | 16 | 1 | 8 | 7 | 2 |

BF16 and FP16 use the same number of bits but distribute exponent and fraction bits differently. BF16 has a similar normal exponent range to FP32, but fewer fraction bits; FP16 has more fraction bits than BF16 but a smaller exponent range. Exact subnormal behavior, rounding and special-value handling depend on the format and implementation. A smaller format can save value-storage bytes and, on suitable hardware, may enable faster arithmetic. It may also change numerical results or introduce overflow, underflow or rounding issues.

**Worked example:** an array of 1,000,000 values requires 4,000,000 bytes = 4 MB in unpacked FP32 storage, or 2 MB in FP16/BF16, ignoring metadata, padding, buffers and copies. The raw-value storage reduction is 50%. This is not a guarantee of 50% lower total memory usage or double application speed. An application may keep both formats, use wider accumulators or be limited by other stages.

### 6.2 Mixed precision and specialized matrix paths

An arithmetic execution mode can use one input format and another accumulator/output format. For example, a supported matrix instruction may multiply reduced-precision inputs and accumulate in FP32. A program storing FP32 arrays may select a specialized reduced-input-precision matrix path depending on library settings and hardware support. Merely reading a data type at the application interface does not establish which arithmetic path executed.

```text
Ordinary arithmetic path:  scalar/vector operands -> add/multiply/FMA -> result
Specialized matrix path:   small matrix tiles -> many products/accumulations -> tile result
Mixed precision example:   FP16 or BF16 input values -> compatible matrix path -> FP32 accumulation
```

This is a conceptual distinction, not a promise that all devices implement these paths or that all operations use the same internal formats. The hardware peak must describe the actual eligible operation mode. A matrix-engine peak does not apply automatically to a scalar loop, an unsupported matrix shape, or an arbitrary FP32 computation.

Validate numerical quality before accepting a lower-precision configuration. That can mean checking exact equality where required, comparing against a reference with a predeclared tolerance, or evaluating task-specific quality criteria. Tolerance must follow the problem requirements, not be chosen afterward to make a candidate pass.

### 6.3 Dense and sparse arithmetic conventions

A dense calculation processes an ordinary full array under the chosen algorithmic work convention. Sparse data contain zeros or absent entries; a sparse implementation may avoid work associated with those entries. Arbitrary zero values do not automatically trigger a speedup. Specialized structured-sparsity modes impose eligibility constraints such as a supported pattern, compatible operations, representation, device and software.

For illustration, consider `[3, 0, 5, 0]` dotted with `[2, 4, 6, 8]`.

```text
Dense zero-accumulator convention:  4 MACs -> 8 counted FLOPs
Zero-skipping model:               2 nonzero MACs -> 4 counted FLOPs
Numerical result:                   3×2 + 5×6 = 36
```

Both counts are models, not measured instruction counts. The sparse representation may have indexing/metadata, selection and other overheads. A vendor can report sparse performance in effective dense-equivalent operations per second: equivalent dense work divided by time, rather than the number of FP arithmetic operations actually executed. Confirm the vendor's convention rather than assuming all sparse ratings use it.

For example, if the above dot product takes 2 ns in a fictional repeated-work scenario with negligible boundary overhead, the effective dense-equivalent rate is 8 FLOPs / 2 ns = 4 GFLOP/s, while the modeled nonzero arithmetic rate is 4 FLOPs / 2 ns = 2 GFLOP/s. This idealized rate illustration is not a claim about achievable timing for an individual dot product. The numerator choice changes the reported rate by a factor of two.

A dense FP32 workload cannot be compared directly against a sparse FP16 matrix peak as its fraction of attainable arithmetic capacity. Precision, execution mode and counting convention are different. Integer TOPS also cannot be substituted for floating-point performance without a defined conversion for the actual workload; no universal one exists.

### 6.4 Reading a specification safely

Consider the following fictional device profile. Every entry is an invented rating for learning, not a product specification or current market recommendation.

| Profile | Arithmetic mode | Count convention | Assumed peak |
|---|---|---|---:|
| D32 | Dense FP32 vector FMA | Multiply and add count separately | 0.5 TFLOP/s |
| D16 | Dense FP16 matrix | Two operations per FP MAC | 4 TFLOP/s |
| S16 | Eligible structured-sparse FP16 matrix | Dense-equivalent work | 8 TFLOP/s |
| I8 | INT8 matrix arithmetic | Stated integer operations | 16 TOPS |

Do not add these alternative-mode peaks. They refer to different execution paths or conditions, potentially sharing resources. If a dense FP32 vector kernel achieves 200 GFLOP/s, the D32 rating is 500 GFLOP/s and is the only matching candidate in this table. D16, S16 and I8 are not valid denominators for that rate.

Specification reading checklist: identify exact device variant; number of devices or partitions; precision of input, computation and accumulator; vector versus matrix path; dense versus sparse eligibility; count convention; clock and power basis; whether the rating is theoretical or measured; and any relevant restrictions. If an item is missing, mark it UNKNOWN and limit the comparison.

## 7. Achieved computational performance

### 7.1 Deriving an achieved rate

An achieved arithmetic rate is a defined work count divided by the elapsed time taken to complete that work within a specified measurement boundary. The work count can come from an analytical convention or appropriately interpreted execution counters. These are different metrics when the counted arithmetic differs. A conventional model count divided by a real measured duration is an estimated conventional arithmetic rate, not automatically an observed count of physical FP operations.

Required roadmap example: a fictional dense FP32 kernel performs `6 × 10⁹` counted operations in `0.03 s`.

\[
P_{\mathrm{achieved}}=\frac{6\times10^9}{0.03}=200\times10^9\ \mathrm{FLOP/s}=200\ \mathrm{GFLOP/s}.
\]

The matching fictional theoretical peak is 500 GFLOP/s. Define the peak-relative rate percentage:

\[
\eta_{\mathrm{peak}}=\frac{P_{\mathrm{achieved}}}{P_{\mathrm{peak}}}\times100\%.
\]

Substitution: `200 ÷ 500 × 100 = 40%`.

Interpretation: the synthetic achieved arithmetic rate is 40% of the stated matching peak. It does not establish that 60% of the GPU's energy, time, or potential business value was wasted. Nor does it prove that 60% improvement is available. Other constraints can impose a much lower attainable ceiling.

```text
Arithmetic rate (GFLOP/s) — fictional, same dense FP32 convention
               0   100 200 300 400 500
               |---|---|---|---|---|
Achieved       |######## 200
Ideal peak     |#################### 500
Scale: each # = 25 GFLOP/s; bars start at zero.
```

The chart is a comparison of rates, not a GPU utilization history or a measured benchmark. The ideal arithmetic time from Section 5.4 is 12 ms; `12/30 = 0.4` equals the rate ratio for this same work under the matching bound.

### 7.2 Kernel versus end-to-end time

A kernel is a function or operation executed on a compute device in this context. A kernel's duration can exclude preparation, input/output transfer, scheduling waits and output processing. An end-to-end application duration includes the stages defined by the application measurement contract.

Supplied nonoverlapping timeline for the same 6 billion kernel FLOPs:

```text
Elapsed time (ms)     0     10    15                 45     50
Host preparation      [-----]
Input transfer              [--]
Kernel execution               [---------------------]
Postprocessing                                       [---]
Complete result                                             ^
```

The exact boundary values, rather than ASCII character widths, define this schematic timeline: prepare 0–10 ms, transfer 10–15 ms, kernel 15–45 ms, postprocessing 45–50 ms. Assume postprocessing has no additional counted FP work for this teaching example.

Kernel rate = 6 billion / 0.030 s = 200 GFLOP/s. Kernel-work-per-end-to-end-second = 6 billion / 0.050 s = 120 GFLOP/s. These describe different scopes. Their 40% and 24% ratios to the device's 500 GFLOP/s peak can be reported only with clear labels; the latter is an end-to-end normalization, not the kernel's fraction of peak. If extra application arithmetic exists, the full application count is not necessarily 6 billion. A faster kernel does not guarantee the same proportional end-to-end speedup.

### 7.3 Asynchronous execution: a timing trap

Accelerator submission may return before device work completes. A host timer around a launch can capture dispatch overhead instead of the elapsed work time. A valid measurement must use appropriate completion-aware timing for the intended scope, with correct stream or execution boundaries and appropriate synchronization. Do not simply insert synchronization into a production workload; it can change scheduling and overlap. No synchronization commands or GPU runtime code are required here.

```text
Fictional timeline
0 ms       2 ms                                  30 ms
|----------|--------------------------------------|
submit     host call returns                      work complete
|< 2 ms  >|  WRONG denominator for completed work
|<------------------ 30 ms --------------------->|  end-to-end completion
```

For six billion counted operations, dividing by 0.002 s produces 3 TFLOP/s; dividing by the completed 0.030 s produces 200 GFLOP/s. Against the matching 500 GFLOP/s peak the incorrect result appears as 600%, while the completed result is 40%. The 2 ms host-return observation may itself be valid for dispatch timing, but its use as the denominator for the completed arithmetic is invalid.

Kernel-only time may require additional device timestamps; do not infer it from submission and completion alone. In the preceding timing example, 30 ms is a submission-to-completion interval, not proof of exactly 30 ms of device computation.

### 7.4 Repeated measurements and multiple devices

Consider three sequential repetitions of the same 2 billion modeled FLOPs, with synthetic completed durations of 10, 20 and 30 ms. Per-run rates are 200, 100 and about 66.667 GFLOP/s. Their arithmetic mean is about 122.222 GFLOP/s. But total work divided by total duration is `6 billion / 0.060 s = 100 GFLOP/s`. Those answer different questions. Report your aggregation method; do not call the unweighted mean of rates the total-work-per-total-time rate.

For two devices performing independent work simultaneously in a common 0.1 s interval, suppose device A completes 20 billion FLOPs and B completes 30 billion FLOPs under the same convention. Their rates are 200 and 300 GFLOP/s, and the aggregate is 500 GFLOP/s over that shared wall-time interval. If two matching devices each have 400 GFLOP/s peak under simultaneous conditions, aggregate peak is 800 GFLOP/s and the aggregate rate is 62.5% of peak. Do not divide 500 by the peak of just one device and claim 125% performance. For sequential runs, mismatched windows, partitions or heterogeneous operation modes, compute the correct combined count and wall-time scope rather than blindly summing rates.

Lesson 11 will address benchmarking procedures, warmup and variation more fully. Here the focus is a consistent numerator, denominator and completion boundary.

## 8. Arithmetic throughput versus useful application performance

### 8.1 GPU busy percentage is not percentage of peak

A vendor's GPU activity metric can describe the fraction of a sample interval with one or more kernels executing. It does not directly count all floating-point work or establish use of every arithmetic lane. Other GPU utilization metrics can have other denominators. VRAM occupied is a capacity observation; memory access activity and bandwidth are separate. Revisit Lesson 07 before interpreting a vendor-specific field.

Suppose a supplied GPU profile records 90% kernel-busy time, 75% VRAM occupancy, an achieved FP32 rate of 200 GFLOP/s and a matching peak of 500 GFLOP/s. These numbers can coexist because they describe different quantities. The peak-relative rate is 40%, independent of the 90% busy observation. The busy interval can contain low-parallelism work, instructions that are not FP adds/multiplies, or waiting inside an executing kernel. No exact cause follows from these four numbers.

### 8.2 Higher FLOP/s does not guarantee a faster job

| Fictional variant | Counted work | Completed elapsed time | Conventional arithmetic rate | Correct output? |
|---|---:|---:|---:|---|
| A | 6 billion | 30 ms | 200 GFLOP/s | Meets supplied contract |
| B | 3 billion | 20 ms | 150 GFLOP/s | Meets supplied contract |

B does less counted work, finishes in less time, and has a lower arithmetic rate. Its speedup relative to A is 30/20 = 1.5×; latency decreases by `(30−20)/30 × 100 ≈ 33.3%`. If the workload and correctness are truly comparable, B is faster in this scenario, despite reporting fewer FLOP/s. A successful optimization can reduce unnecessary arithmetic rather than increase arithmetic throughput. The comparison does not establish the physical operation counts or a real algorithm's correctness; those are stipulated by the fixture.

### 8.3 Tokens, requests and quality

A generated token is an application-level output unit. Its computational cost depends on model architecture, sequence length, batching, execution phase, precision, sparsity and other implementation details. A parameter is a stored value, not a count of arithmetic operations. There is no universal conversion between FLOP/s and tokens/s, requests/s, samples/s or training time.

A fictional inference service produces 240 accepted output tokens in 4 s, so the application rate is 60 accepted tokens/s. During the same defined interval a known kernel region performs 800 billion modeled FLOPs, so the kernel-work-per-service-second is 200 GFLOP/s. The rates answer different questions. Even for this fixture, 800 billion / 240 ≈ 3.333 billion modeled FLOPs per accepted output token is specific to the chosen interval and partial work count, not a general model constant. If output quality is unverified, mark it UNKNOWN; token count alone does not prove useful work.

### 8.4 Cost and energy trade-offs

Compare fictional devices running the same correct workload (no actual prices or hardware measurements):

| Metric | Device A | Device B |
|---|---:|---:|
| Matching dense arithmetic peak | 1 TFLOP/s | 2 TFLOP/s |
| Completed time for 120 billion counted FLOPs | 0.4 s | 0.3 s |
| Achieved rate | 300 GFLOP/s | 400 GFLOP/s |
| Fraction of peak | 30% | 20% |
| Hypothetical cost per second | ₹0.02 | ₹0.04 |
| Cost at stated billing assumption | ₹0.008 | ₹0.012 |

B completes the work 0.4/0.3 ≈ 1.333× faster but at 50% greater modeled cost. A achieves a higher fraction of its own peak yet is slower. Neither is universally the better choice: latency targets, correctness, availability, cost per accepted result and billing granularity matter. The costs assume exact per-second prorating and no additional charges; real billing can differ.

Arithmetic efficiency relative to peak is not energy efficiency. If an illustrative device draws a constant 100 W for 0.4 s, energy = 40 J because 1 W = 1 J/s. If it completes 120 billion modeled FLOPs, the rate per unit energy is 3 GFLOP/J for that scope. A real system requires measured energy over the same interval and a defined boundary (device or entire system). No energy measurement is performed in this lesson.

## 9. Engineering trade-offs and the next performance model

### 9.1 Why achieved rates are below theoretical peaks

Arithmetic units need instructions and operands. They can be limited by the rate of memory transfers, data dependencies, inadequate parallelism, instruction mix, data preparation, scheduling, communication, clock restrictions and other resource constraints. Recall Lesson 03: the resource with the highest displayed percentage is not automatically the bottleneck.

```text
Potential constraints (not all present in every workload)
    input readiness -> memory transfer -> arithmetic issue -> result completion
                         |                    |
                   bandwidth / latency     parallelism / dependencies
```

A workload that reuses input values many times may be better able to benefit from additional arithmetic capacity than one that repeatedly fetches data with little arithmetic. Memory bandwidth (bytes per second) and arithmetic throughput (FLOP/s) measure different rates; compare them using work per byte at a defined boundary. Lesson 09 develops the Roofline model to relate these quantities. For now, understand that the compute peak is one possible ceiling and the achieved rate can lie below it for multiple reasons. Do not declare a memory bottleneck from a low arithmetic fraction of peak alone.

### 9.2 Practical applications in engineering

| Context | Appropriate use of arithmetic reasoning | Additional evidence required |
|---|---|---|
| Numerical CPU kernels | Count arithmetic and compare with a matching CPU peak | Clock, vector path, data movement, time and correctness |
| GPU inference | Compare equivalent kernel arithmetic modes | Input shape, batch, precision, output quality, end-to-end latency |
| Data engineering | Recognize a transform may be constrained by I/O rather than arithmetic | Records/s, storage/network observations, correct output |
| MLOps and AI infrastructure | Evaluate device capacity and performance-cost trade-offs | Matched workload benchmarks, resource scope, reliability and billing |
| Distributed systems | Separate arithmetic work from communication and queueing | Per-stage timing and actual useful application throughput |

The following topics are deferred: measuring hardware execution events, instruction disassembly, advanced SIMD and matrix programming, full-model or training FLOP accounting, kernel optimization, mixed-precision training, distributed training cost derivations and production hardware procurement. They are not prerequisites for this lesson.

## 10. Evidence-based interpretation and troubleshooting

### 10.1 When the rate appears to exceed a peak

Do not immediately conclude that hardware specifications are wrong or a processor has violated a physical limit. First investigate the measurement contract.

| Possible explanation | Safe discriminating check |
|---|---|
| MFLOP/s, GFLOP/s or TFLOP/s conversion error | Recompute in FLOP/s and seconds. |
| Milliseconds treated as seconds (or vice versa) | Trace raw timer unit and conversion. |
| Multiply-accumulate counted twice in addition to the FMA count | Reconstruct the counting formula and compare conventions. |
| Dense-equivalent rate compared to executed nonzero arithmetic | Identify numerator and sparse eligibility. |
| Matrix or reduced-precision path compared with a scalar/vector FP32 peak | Identify actual arithmetic mode and accumulator format. |
| Multiple devices compared with a one-device peak | Match device count, partition and wall-time scope. |
| Clock basis differs from the specification | Check supplied clock assumptions and whether the rating is a strict matching bound. |
| Host launch timed instead of completed work | Request completion-aware elapsed timing or an authorized device timing trace. |
| Analytical operation estimate differs from actual algorithm | Review the work definition, skipped operations, padding, transformations and counter semantics. |

If the numerator and denominator are genuinely consistent and the assumed bound is valid for those conditions, the arithmetic rate cannot exceed that bound. A published reference peak, however, may be based on a different clock, execution mode or methodology. If the information is missing, state that the comparison is unresolved rather than silently switching denominators.

### 10.2 When the achieved rate is low

Begin with the workload outcome: is output correct, and are latency/throughput targets met? A low fraction of a high peak may be entirely acceptable. If useful performance is poor, formulate competing hypotheses and predictions. For example:

| Hypothesis | Supporting observations might include | Evidence that would weaken it |
|---|---|---|
| Input starvation | Empty accelerator input queue and long CPU/transfer wait | Input consistently ready while compute region is slow |
| Memory bandwidth constraint | High matching memory traffic relative to a relevant measured bandwidth ceiling | Substantial bandwidth headroom at the correct boundary, while dependent execution dominates |
| Serial dependencies / low parallelism | Long dependent chains or small batches of independent work | Large independent work available and correctly scheduled |
| Clock or power constraint | Reduced observed clock under matched work and power/thermal indicators | Similar clock conditions in matched runs |
| Incorrect count or time | Inconsistent scope, precision, or incomplete execution | Verified consistent count and completed timing |

None of these observations alone proves an underlying cause. For example, high memory activity can coexist with a compute limitation, and low memory bandwidth does not rule out long memory access latency. The next step is a safe, discriminating evidence request, not a real stress test or arbitrary configuration change. Preserve original inputs and results; report uncertainty.

### 10.3 Evidence record template

Use this template for the activities below. A result is not verified merely because arithmetic was performed correctly.

```text
Case / workload:
Arithmetic format and accumulation mode:
Count convention: algorithmic / executed / dense-equivalent / UNKNOWN
Count and evidence label:
Time value, units, start/end boundary, completion evidence:
Device / partition scope and number of devices:
Peak reference, clock basis and evidence label:
Derived rate and peak-relative percentage (if comparison valid):
Application outcome / correctness evidence:
Metric definition and interval:
Hypothesis / alternative / falsifier:
Next authorized evidence request:
Uncertainty and limitations:
```

Do not enter passwords, usernames, customer inputs, real machine identifiers or raw private logs in shared notes. If real data are unavailable, use the supplied cases; do not invent measurements. If a real environment is unstable or outside your authorization, stop and contact its responsible owner. No hardware or software changes are appropriate for the core exercise.

## 11. Guided practical activities — supplied cases only

**Purpose:** practice count conventions, rate derivation, peak matching and diagnostic interpretation. These are lesson-level activities, not the later assessed module lab/project. All data are SUPPLIED-SYNTHETIC. Tools: paper or calculator; optional private text editor. No GPU, network activity, driver installation, profiler or new application is required. The following fixture provides all evidence needed for the core tasks.

### Case A — Arithmetic work and a matching peak

A fictional dense FP32 matrix kernel calculates a `1000 × 500` matrix times a `500 × 2000` matrix. Use the conventional two-FLOPs-per-MAC model. The supplied completed kernel time is 10 ms. A matching dense FP32 matrix peak is 500 GFLOP/s. Output correctness is stipulated for the exercise. The device busy percentage is 85% in an aligned synthetic sample.

Tasks:

1. Find the output dimensions and number of cells.
2. Calculate both A (first-product) and B (zero-accumulator MAC) counts.
3. Calculate the B-convention rate and fraction of peak.
4. Explain whether 85% busy equals the fraction of peak.
5. Name two potential explanations for a rate below peak and one evidence request for each.

**Worked solution:**

- Output shape = 1000 × 2000, or 2,000,000 cells.
- A count = 2,000,000 × (2×500−1) = 1,998,000,000 FLOPs.
- B count = 2 × 1000 × 500 × 2000 = 2,000,000,000 FLOPs.
- 10 ms = 0.010 s; B rate = 2×10⁹ / 0.010 = 200 GFLOP/s.
- Fraction of matching peak = 200/500 × 100 = 40%.
- 85% busy is a different sampled activity observation. The fixture does not identify the limiting mechanism. Request matching memory traffic and relevant bandwidth information to investigate data movement; request parallelism and dependency evidence to investigate arithmetic scheduling, through authorized owners if this were real. No device execution is needed.

### Case B — Wrong denominator and wrong timing boundary

Supplied count: 6 billion dense FP32 vector FLOPs. The host submit call returns after 2 ms; the result is complete after 30 ms (both from the same start). A fictional device profile lists dense FP32 vector peak 500 GFLOP/s, dense FP16 matrix peak 4 TFLOP/s and structured-sparse FP16 matrix peak 8 TFLOP/s. The actual kernel-only time is UNKNOWN. The output has not been independently validated.

Tasks: derive the apparent rate based on 2 ms, then derive the completed submission-to-result rate; find the matching peak-relative percentage for the latter and explain its scope; identify why the sparse rating cannot be substituted; state what remains unknown.

**Worked solution:**

- Invalid completed-work rate from 2 ms = 6×10⁹/0.002 = 3 TFLOP/s. Relative to 500 GFLOP/s that would be 600%.
- Completed-interval rate = 6×10⁹/0.030 = 200 GFLOP/s. Normalized to the stated dense FP32 vector peak this is 40%, but it is a submission-to-result normalization, not a device-kernel-only fraction.
- Dividing 200 GFLOP/s by 8,000 GFLOP/s gives the arithmetic ratio 2.5%, but it is not a meaningful matching peak fraction because the precision, matrix path and sparse counting basis differ. Do not report it as efficiency.
- Kernel-only elapsed time, actual executed operation count, exact device behavior and semantic correctness remain UNKNOWN. Request compatible timing and correctness evidence; do not claim a confirmed GPU fault or benchmark result.

### Case C — More useful output with less arithmetic

Two fictional configurations of a document inference service process the same 100 input documents and satisfy the same stipulated output quality and error contract. The following durations include all stages. Counted work is conventional modeled FP32 kernel work only, and the device's matching theoretical peak is 1 TFLOP/s for that arithmetic mode. The scenarios are alternative configurations on an identical fictional device.

| Metric | Reference | Candidate |
|---|---:|---:|
| Accepted documents | 100 | 100 |
| Counted kernel work | 600 billion FLOPs | 450 billion FLOPs |
| End-to-end elapsed time | 2.0 s | 1.8 s |
| Hypothetical billed cost per second | ₹0.05 | ₹0.05 |
| Kernel busy percentage | UNKNOWN | UNKNOWN |

Tasks: compute the work-per-end-to-end-second rate, accepted document rate, time speedup, time reduction, count reduction and cost for each configuration. Does a lower arithmetic rate imply worse application performance? What cannot be concluded?

**Worked solution:**

- Reference: 600/2 = 300 GFLOP/s; 100/2 = 50 accepted docs/s; cost = ₹0.10.
- Candidate: 450/1.8 = 250 GFLOP/s; 100/1.8 ≈ 55.56 accepted docs/s; cost = ₹0.09.
- Time speedup = 2/1.8 ≈ 1.111×; time reduction = 10%; modeled work reduction = (600−450)/600 = 25%.
- Accepted document rate improves by about 11.11%; modeled cost decreases by 10% under exact prorating.
- End-to-end peak-normalized ratios are 30% and 25%. They are not kernel-level fractions because kernel durations are missing. The candidate has lower modeled arithmetic rate but better accepted-document throughput under the supplied correctness and comparison assumptions. Actual energy, kernel occupancy, hardware bottleneck and production generalization remain UNKNOWN.

### Guided evidence and completion checkpoint

Complete each case without changing the given fixture. Record counts, conventions, units, timing scopes, compatible peak and uncertainty. Recalculate using inverse relations where appropriate (rate × time = work). For each case explain one interpretation error and one safe next evidence request. The core checkpoint is passed when all calculations and scope interpretations are correct and no synthetic value is misrepresented as an observation. This is not certification of practical GPU profiling capability.

## 12. Independent practice and common misconceptions

Attempt the exercises first using only a calculator and your notes; consult the answers afterward. State the work convention and evidence class for every numerical answer. All examples are fictional. Unless specified otherwise, operation rates and counts use decimal prefixes and the values are floating-point.

| # | Exercise |
|---:|---|
| 1 | Convert 3.2 TFLOP/s to GFLOP/s and FLOP/s. |
| 2 | A kernel performs 1.5 billion counted operations in 25 ms. Calculate its arithmetic rate. |
| 3 | At a sustained assumed rate of 80 GFLOP/s, how much work is completed in 0.25 s? |
| 4 | How long would 12 billion operations take if a matching rate of 240 GFLOP/s were sustained? |
| 5 | Count both arithmetic conventions for a dot product of length 7. |
| 6 | Calculate the dot product `[1,2,3,4] · [4,3,2,1]` and its two operation counts. |
| 7 | Multiply a `3 × 4` by a `4 × 5` matrix. Find output shape and both counts. |
| 8 | A simple `64 × 32` by `32 × 16` product is followed by one bias addition per output. Find A and B counts including bias. |
| 9 | Fictional 256-bit vectors contain FP32 lanes. One full vector FMA per cycle is assumed. Calculate lanes and counted FLOPs/cycle. |
| 10 | Six independent physical cores each at 2.5 GHz ideally issue 16 FP32 operations per cycle. Calculate peak. |
| 11 | A matching peak is 800 GFLOP/s and 12 billion operations complete in 60 ms. Calculate rate and peak fraction. |
| 12 | A 4 billion FLOP kernel has 8 ms completed kernel time and a 20 ms complete application duration; assume no other counted work. Compare the two rate scopes. |
| 13 | A host launch returns at 1 ms and completion occurs at 25 ms. Count = 5 billion. Calculate both apparent rates and identify the valid completion rate. |
| 14 | A modeled sparse calculation skips two of four MACs and takes 4 ns under hypothetical ideal timing. Compare effective dense-equivalent and nonzero arithmetic rates. |
| 15 | Compare raw storage for 2 million FP32 values and 2 million BF16 values, with no extra storage. Does this guarantee a throughput doubling? |
| 16 | Two devices complete 40 and 60 billion matching FLOPs in the same 0.2 s interval. Each has a matching 400 GFLOP/s peak. Calculate aggregate rate and percentage. |
| 17 | Same correct result: A performs 8 billion counted FLOPs in 40 ms; B performs 4 billion in 25 ms. Find both rates, speedup and time reduction. |
| 18 | A dense FP32 vector kernel reports 300 GFLOP/s; the only available rating is an 8 TFLOP/s sparse FP16 matrix peak. Is its valid peak fraction known? What evidence is missing? |

### Answer guidance

1. 3,200 GFLOP/s = 3.2 × 10¹² FLOP/s.
2. 25 ms = 0.025 s; 1.5×10⁹/0.025 = 60 GFLOP/s.
3. 80×10⁹ × 0.25 = 20 billion FLOPs, conditional on the assumed sustained rate.
4. 12×10⁹/(240×10⁹) = 0.05 s = 50 ms. This is a model estimate, not an observation.
5. A: 7+6=13 FLOPs; B: 2×7=14 FLOPs.
6. 4+6+6+4=20; A: 4+3=7 FLOPs; B: 8 FLOPs.
7. Output 3×5 = 15 cells; A: 15×7=105 FLOPs; B: 2×3×4×5=120 FLOPs.
8. 64×16=1,024 outputs. A: 1,024×63 + 1,024 = 65,536 FLOPs. B: 2×64×32×16 + 1,024 = 66,560 FLOPs. Bias additions are explicitly counted.
9. 256/32=8 lanes; 8×2=16 FLOPs/cycle, only under the given full-lane issue assumption.
10. 6×2.5×10⁹×16 = 240 GFLOP/s.
11. 60 ms = 0.06 s; 200 GFLOP/s; 25% of matching peak.
12. Kernel rate = 4×10⁹/0.008 = 500 GFLOP/s; work per application second = 4×10⁹/0.020 = 200 GFLOP/s. Name the scopes.
13. Invalid completion rate from launch return = 5 TFLOP/s; valid completion-interval rate = 200 GFLOP/s. The actual kernel-only time is unknown.
14. Dense-equivalent count 8 FLOPs; nonzero model count 4 FLOPs. Rates = 2 GFLOP/s and 1 GFLOP/s respectively. This is a modeled ideal timing example.
15. FP32 8,000,000 B = 8 MB; BF16 4,000,000 B = 4 MB; 50% raw-value reduction. No guaranteed throughput doubling; hardware path and numerical quality must be verified.
16. Combined count 100 billion; combined rate 500 GFLOP/s; peak 800 GFLOP/s; 62.5%, assuming simultaneous matching scopes.
17. A: 200 GFLOP/s; B: 160 GFLOP/s; 40/25 = 1.6× speedup; (40−25)/40 × 100 = 37.5% time reduction. B is faster despite the smaller rate.
18. UNKNOWN. Need compatible dense FP32 vector peak at matching device/clock/scope and count convention, as well as valid timing/count evidence. Do not substitute the sparse rating.

### Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| FLOPs and FLOP/s are identical. | One counts work; the other divides work by time. Check notation in the source. |
| A clock cycle is a FLOP. | Arithmetic operations per cycle depend on execution architecture and workload. |
| One FMA is one FLOP because it is one instruction. | The usual arithmetic convention counts multiplication and addition separately. |
| A MAC is always a floating-point operation. | MAC arithmetic may be integer or floating point; declare the type and convention. |
| All matrix products execute exactly 2mnk FLOPs. | It is a conventional dense count; initialization, algorithm, extra operations and physical execution matter. |
| All lower-precision workloads are faster. | Support, conversion, memory, quality and other constraints matter. |
| Zero values automatically activate sparse acceleration. | Eligibility and actual implementation must be established. |
| The highest vendor peak applies to every application. | Match precision, path, density, clocks, scope and convention. |
| 90% GPU busy means 90% of theoretical arithmetic throughput. | Busy time and counted work rate are distinct. |
| A calculated fraction over 100% proves impossible hardware behavior. | First verify whether the chosen peak really bounds that numerator and timing. |
| A higher arithmetic rate is always a better application. | Compare correct useful results, latency, throughput and cost. |
| Dividing a peak rating by model size predicts training or inference duration. | Count and achieved rate depend on workload and execution; full-model analysis is deferred. |

## 13. Learning outcomes, mastery verification and revision sheet

### 13.1 Closed-notes assessment

Complete without referring to the worked answers. A calculator is permitted for arithmetic. Suggested lesson-level mastery gate: all conceptual distinctions correct, at least 8 of 10 answers correct on the first attempt, then correct every missed answer on retry. All required timing, precision and evidence-integrity distinctions must be correct regardless of numerical score. This is a proposed lesson learning check, not a replacement for the module's formal exit criteria.

1. Define FLOP count, FLOP/s, MAC and FMA. Explain how one instruction can count as multiple FLOPs.
2. Calculate the dot product `[2,3,4] · [5,6,7]` and explain why the count can be 5 or 6.
3. A `2 × 3` by `3 × 2` multiplication has what output shape and counts under A and B?
4. A fictional four-core processor runs at 2 GHz per core and ideally issues 8 matching FP operations/cycle/core. Find its ideal peak and give two assumptions.
5. Compute the achieved rate for 12 billion FP32 operations in 0.06 s and the fraction of a matching 800 GFLOP/s peak.
6. Why must a sparse FP16 matrix peak not serve as the denominator for a dense FP32 vector workload? Describe what must match.
7. A launch returns in 1 ms but work finishes at 20 ms from the same start. Count = 2 billion. Compute the completion rate and explain the invalid launch-based result.
8. A GPU is busy 95% of a sample but a matched measured arithmetic rate is 20% of peak. Explain why the figures are compatible; give two possible hypotheses without asserting causality.
9. A fictional candidate completes the same correct job in 50 ms rather than 80 ms, with fewer counted FLOPs. Compute speedup and percentage time reduction. Must its arithmetic rate rise?
10. Explain the difference between an analytical count divided by a measured duration, a hardware specification, a supplied synthetic rate and an observed physical execution count. Describe one safe next check for an unexplained low rate.

### 13.2 Answer key and remediation

1. Count = arithmetic work; rate = count/time; MAC = multiply and accumulate; FP FMA computes a fused expression with one rounding and commonly counts as two operations. A vector instruction can operate on multiple lanes. Revisit Sections 2–3 if unclear.
2. 56; three multiplies and two additions (5), or three multiply-add accumulations from zero (6). Revisit 4.1–4.2.
3. 2 × 2 output; four cells × five = 20; four × six = 24. Revisit 4.3–4.4.
4. 4×2×10⁹×8=64 GFLOP/s. Assumptions include independent physical cores, fixed applicable clock, full compatible issue throughput, matched precision and sufficient independent work. Revisit Section 5.
5. 12×10⁹/0.06=200 GFLOP/s; 200/800×100=25%. Revisit Section 7.
6. Precision, accumulator mode, arithmetic path, density, count basis, clock and device scope must match. An effective sparse rating is not a dense vector bound. Revisit Section 6.
7. 2×10⁹/0.020=100 GFLOP/s. Launch-return-only rate would be 2 TFLOP/s; it uses the wrong boundary. The completion interval is not necessarily kernel-only time. Revisit 7.3.
8. Busy fraction describes activity, not the amount of useful FP work per second. Memory or dependency stalls, other instruction types or low parallelism could explain the gap; require matching diagnostic evidence. Revisit Sections 8–10.
9. 80/50=1.6×; (80−50)/80×100=37.5% time reduction. Arithmetic rate may rise, fall or stay the same, depending on the count. Revisit 8.2.
10. A model count/time yields a conventional modeled rate; specification is a published rating; synthetic values are supplied fictional inputs; an observed execution count comes from actual appropriately interpreted instrumentation. For a low rate, ask for aligned workload scope, completion timing, arithmetic mode, memory-traffic or dependency evidence through an authorized owner. Revisit 7.1 and Section 10. No live test is required.

### 13.3 Formula revision sheet

| Quantity | Formula | Important condition |
|---|---|---|
| Arithmetic rate | `P = W/t` | Time in s, completed work, same scope |
| Work at given rate | `W = P×t` | Rate represents that interval; otherwise an estimate |
| Time at given rate | `t = W/P` | Positive relevant rate; peak yields ideal bound only |
| Dot product A | `2n−1` | n ≥ 1, straightforward first-product sum |
| Dot product B | `2n` | n zero-initialized FP MACs counted as two each |
| Matrix product A | `mn(2k−1)` | Positive shapes, dense product only |
| Matrix product B | `2mnk` | Conventional dense MAC count |
| Vector ops per cycle | `q = r×v×a` | Compatible issue, active lanes and count convention |
| Identical-unit peak | `P_peak = C×f×q` | Independent units, same applicable clock and throughput |
| Fraction of peak | `P/P_peak×100%` | Match count, time interpretation, precision, path and device scope |
| Speedup | `t_old/t_new` | Comparable work objective and correctness |
| Time reduction | `(t_old−t_new)/t_old×100%` | Positive baseline and compatible boundaries |
| Decimal rate conversion | `1 TFLOP/s = 1000 GFLOP/s` | Decimal, not binary |

### 13.4 Final self-review and learning notes

In `learning-notes.md` or your private learning workspace, record one operation-count example, one matching peak calculation, one timing-scope example, one invalid comparison and its correction, and one remaining question. Include evidence labels, assumptions and units. Explain aloud why theoretical peak differs from achieved rate and why achieving more FLOP/s does not necessarily improve useful throughput. Rework incorrect calculations before moving forward.

The next lesson, `09-compute-versus-memory-bandwidth-limits-roofline-intuition.md`, relates arithmetic throughput to memory bandwidth through operational intensity and the Roofline model. Do not assume that the compute peak is the only relevant limit. You have established the arithmetic numerator and rate needed for that model; the next lesson introduces the memory-traffic denominator and its interpretation.
