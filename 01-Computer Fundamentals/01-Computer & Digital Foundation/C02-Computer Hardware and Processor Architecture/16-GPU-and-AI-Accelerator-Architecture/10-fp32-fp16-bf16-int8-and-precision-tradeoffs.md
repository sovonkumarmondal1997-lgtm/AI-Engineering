# 10 — FP32, FP16, BF16, INT8 and Precision Trade-offs

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**Level:** Foundational computer architecture  
**Suggested study time:** 2–3 hours, with extra time for independent arithmetic and remediation

## 1. Purpose, prerequisites and learning outcomes

In lesson 08, you multiplied matrices and accumulated products. In lesson 09, you learned why accelerators contain specialized matrix hardware and why its operation rates depend on numerical formats. This lesson examines what those formats actually represent, how information is lost during conversion and why the smallest representation is not automatically the best engineering choice.

A computer must encode a number in a finite number of bits. An AI system might store millions or billions of numbers, repeatedly transfer them through memory and perform arithmetic on them. Changing their representation can change memory usage, computational eligibility, numerical behavior and total operational cost. The objective is to reason about these changes, not to configure or train a real model.

### 1.1 Prerequisite recall

| Earlier learning | Required knowledge |
|---|---|
| Module 02 — numerical representation | Binary place values, bits and bytes, signed integers, fixed- and floating-point intuition |
| L05 — GPU memory hierarchy | Registers, global memory, data reuse and finite memory resources |
| L06–07 — memory bandwidth and transfers | Decimal/binary units, data quantity versus rate, and transfer time |
| L08 — matrix multiplication | Products, running sums, MACs and FMA intuition |
| L09 — specialized matrix units | Operand formats, accumulator formats, dense versus sparse peak rates |

Before starting, answer: How many bits are in two bytes? What does binary `101.1` represent? What is a running sum? How many bytes do 1,000 four-byte values occupy? Does a memory bandwidth specification establish actual application throughput?

Self-check: 16 bits; 5.5; a partial result updated as contributions arrive; 4,000 bytes; no. Revisit the relevant lesson if you cannot explain an answer.

No programming, statistics, calculus, GPU purchase or machine learning training experience is required. Use integer arithmetic, fractions, powers of two and a calculator. A parameter is simply a stored numerical value in a model; a weight is a parameter used in a computation. An activation is an intermediate value generated during execution. Training adjusts parameters; inference uses parameters to produce an output. Those definitions are sufficient here.

### 1.2 Expected outcomes

By the end, you should be able to:

- Draw the bit fields of FP32, FP16 and BF16; explain signed INT8 separately.
- Decode a simple normal floating-point value and an INT8 bit pattern.
- Distinguish numerical range, precision, representational error and task accuracy.
- Explain rounding, overflow, subnormal values, underflow and exceptional results.
- Calculate payload sizes and conditional memory/transfer budgets.
- Quantize and reconstruct small real-valued examples using a declared scale and zero point.
- Trace an integer dot product with a wider accumulator and distinguish it from floating-point computation.
- Explain mixed precision and the motivation for loss scaling conceptually.
- Propose a quality-matched, resource-aware validation procedure before adopting a different format.

### 1.3 Learning route and evidence boundaries

Learn bit fields first, then compare format ranges and spacing. Work through memory and quantization arithmetic, trace accumulation, and finish with a quality-versus-cost decision. This lesson does not implement quantization calibration, quantization-aware training, FP8 algorithms, numerical analysis or GPU kernels; those belong in later study.

All worked workload values, timing assumptions, quality results and cost figures in this lesson are synthetic (`SIM`). Mathematical format properties are analytical definitions, not measurements. A real manufacturer specification is `SPEC`; a derived estimate from published or observed inputs is `EST` with its assumptions; an actual authorized observation is `OBS`; unavailable information is `UNKNOWN`. Calculations based entirely on a synthetic fixture remain `SIM`. No GPU execution is required and no benchmark or training result is claimed.

## 2. Numbers, representation, range and precision

### 2.1 The difference between a value and its representation

The mathematical number five is independent of the way it is stored. Decimal `5`, binary `101` and an appropriately encoded floating-point number can denote the same value. A type specifies which bit patterns mean which values and how operations interpret them.

One bit has two states; eight bits have 256 possible patterns. Sixteen bits have 65,536 patterns, and 32 bits have 4,294,967,296 patterns. A floating-point format does not use every pattern for a distinct finite real number: some represent zeros, infinities and NaNs. Therefore counting patterns alone does not tell us the range or spacing of a type.

A finite representation cannot encode every real number. Even a seemingly simple decimal such as 0.1 has an infinite repeating expansion in binary. A stored approximation can be extremely useful despite not being exact. A computer's numerical result may differ from a mathematically exact result without indicating a defective processor.

### 2.2 Three separate ideas

| Term | Meaning | Example |
|---|---|---|
| Range | The magnitudes representable in a format | Can a type store a finite number near one million? |
| Precision | How finely a type can distinguish nearby values | Can it distinguish 1 from 1.001? |
| Numerical accuracy | Closeness of a represented or computed value to a reference | Approximation 1.2 differs from 1.24 by 0.04 |
| Task quality | Whether the result meets the application's requirements | Does a model still classify a document correctly? |

These are connected but not identical. A format with a wide range can have coarse precision. A small numerical error can change a decision near a threshold, while a larger error elsewhere may not affect the task at all. Conversely, exact arithmetic on an incorrect model does not guarantee accurate predictions.

Consider a synthetic measuring system that records distances only in steps of one centimetre, from zero to one kilometre. Another records in millimetres but stops at one metre. The first has a larger range; the second distinguishes finer differences inside its range. Floating-point spacing is more complicated because it grows with magnitude, but the analogy separates the two design goals.

## 3. Floating-point bit fields and internal interpretation

### 3.1 Binary scientific notation

Decimal scientific notation expresses 625 as 6.25 × 10². Binary scientific notation uses powers of two. Binary `101.1` is `1.011 × 2²` because `1.011` in base two means 1 + 0/2 + 1/4 + 1/8 = 1.375; multiplying by four gives 5.5.

A normal finite binary floating-point representation contains a sign, a biased exponent and a fraction. The sign determines positive or negative; the exponent scales the magnitude; the fraction supplies detail in the significand. The fraction is not simply a decimal point stored separately. The value of a normal number can be written as:

$$x=(-1)^s\times 2^{E-B}\times\left(1+\frac{F}{2^p}\right)$$

Here `s` is the sign bit, `E` the unsigned integer encoded by the exponent bits, `B` the bias, `F` the unsigned integer encoded by the fraction bits, and `p` the number of explicitly stored fraction bits. This formula applies only to normal finite values. The leading 1 is implicit for normal numbers, which increases useful significand precision without requiring another stored bit.

### 3.2 FP32, FP16 and BF16 layout

```text
FP32   [ S ][ EEEEEEEE ][ FFFFFFFFFFFFFFFFFFFFFFF ]
          1       8                 23             = 32 bits
FP16   [ S ][ EEEEE ][ FFFFFFFFFF ]
          1      5          10                     = 16 bits
BF16   [ S ][ EEEEEEEE ][ FFFFFFF ]
          1       8          7                     = 16 bits
INT8   [ b7 b6 b5 b4 b3 b2 b1 b0 ]
                       8 integer bits; no floating exponent
```

The order shows the logical most-to-least-significant bit fields; it does not prescribe byte order in memory.

| Property | FP32 (binary32) | FP16 (binary16) | BF16 (bfloat16) |
|---|---:|---:|---:|
| Total bits | 32 | 16 | 16 |
| Sign bits | 1 | 1 | 1 |
| Exponent bits | 8 | 5 | 8 |
| Explicit fraction bits | 23 | 10 | 7 |
| Normal significand precision (including implicit bit) | 24 | 11 | 8 |
| Exponent bias | 127 | 15 | 127 |
| Normal unbiased exponent range | −126 to +127 | −14 to +15 | −126 to +127 |
| Bytes per ordinary stored element | 4 | 2 | 2 |

FP32 and FP16 here mean IEEE 754 binary32 and binary16. BF16 is a separate floating-point format used in machine learning, not the IEEE binary16 format. Its exponent field resembles FP32's, but it stores much less fraction information. A term such as "16-bit precision" can be misleading unless it identifies the specific type.

### 3.3 Worked decoding: 5.5 in FP16

Step 1: express 5.5 as binary `101.1`.

Step 2: normalize to `1.011 × 2²`.

Step 3: the value is positive, so sign = 0. FP16 bias is 15. Stored exponent = 2 + 15 = 17 = binary `10001`.

Step 4: remove the implicit leading 1 and pad the fraction `011` to ten bits: `0110000000`.

```text
sign     exponent      fraction
 0        10001        0110000000
```

The fraction integer is 384 (256 + 128), so the formula produces 2² × (1 + 384/1024) = 4 × 1.375 = 5.5 exactly.

The same value is representable exactly in BF16: sign `0`, exponent `10000001` (129), fraction `0110000` (48). It is also exact in FP32, with the eight-bit exponent `10000001` and the fraction `01100000000000000000000`. The fact that 5.5 is exact in all three does not imply that every value is exact in all three.

To represent −5.5, set the sign bit to 1 and keep the other fields. For 1.0 the fraction is all zeros and the stored exponent equals the bias. This is a useful way to verify your drawings.

### 3.4 Special encodings and subnormal numbers

For these layouts, the exponent's all-zero and all-one patterns are reserved for cases other than normal numbers. In the usual encoding:

| Exponent field | Fraction field | Interpretation |
|---|---|---|
| Neither all-zero nor all-one | Any | Normal finite number |
| All-zero | Zero | Signed zero |
| All-zero | Nonzero | Subnormal finite number |
| All-one | Zero | Signed infinity |
| All-one | Nonzero | NaN (not a number) |

Subnormal values do not have the implicit leading 1. They allow a gradual transition from the smallest positive normal number toward zero, in formats and execution paths that retain them. Their mathematical magnitude is $2^{1-B}\times F/2^p$. For FP16, the smallest positive normal value is $2^{-14}$, and the smallest positive subnormal value is $2^{-24}$.

Encoding capability and execution behavior are distinct. Some hardware operations and modes flush subnormal values to zero; one documented example is BF16 conversion on Cloud TPU. Do not assume the same behavior on all GPUs, or across all operations on one accelerator. Infinity and NaN are special values rather than very large ordinary real numbers. A NaN can arise from an invalid operation such as zero divided by zero in IEEE-style arithmetic; special-value handling depends on the operation and environment.

## 4. Numerical range, spacing and rounding

### 4.1 Why the exponent affects range

The bias shifts the stored exponent to include both negative and positive powers of two. Normal exponent values span from stored 1 to the all-one value minus one. For FP16, those codes are 1 through 30, yielding exponents −14 through 15. FP32 and BF16 have stored normal exponents 1 through 254, yielding −126 through 127.

The largest finite positive number occurs at the largest normal exponent and the largest fraction. The fraction then equals $1-2^{-p}$, giving:

$$x_{max}=(2-2^{-p})2^{e_{max}}$$

For FP16:

$$ (2-2^{-10})2^{15}=2\times32768-32768/1024=65536-32=65504 $$

This is the maximum finite magnitude, not the maximum value of its exponent field. Its negative counterpart is −65,504.

| Mathematical property | FP32 | FP16 | BF16 |
|---|---:|---:|---:|
| Largest positive finite | ≈3.4028235 × 10³⁸ | 65,504 | ≈3.3895314 × 10³⁸ |
| Smallest positive normal | 2⁻¹²⁶ | 2⁻¹⁴ ≈ 0.0000610352 | 2⁻¹²⁶ |
| Smallest positive subnormal, where retained | 2⁻¹⁴⁹ | 2⁻²⁴ ≈ 0.0000000596046 | 2⁻¹³³ |
| Step from 1 to next larger value | 2⁻²³ | 2⁻¹⁰ | 2⁻⁷ |

FP32 and BF16 share normal exponent bounds, not identical finite extrema, subnormal ranges or representable sets. This is why saying "BF16 has exactly the same range as FP32" without qualification is inaccurate.

### 4.2 Why the fraction affects precision

For normal positive numbers in the interval `[2^e, 2^(e+1))`, consecutive representable numbers are separated by $2^{e-p}$. At 1.0, this step is $2^{-p}$. This interval-specific spacing is a simple way to understand ULP (unit in the last place) without a numerical analysis course. Do not apply the formula to subnormal values or across an interval boundary without checking the appropriate spacing.

| Format | Step above 1 | Step above 1024 (2¹⁰) |
|---|---:|---:|
| FP32 | 0.00000011920928955 | 0.0001220703125 |
| FP16 | 0.0009765625 | 1 |
| BF16 | 0.0078125 | 8 |

Thus, BF16's spacing is eight times FP16's for a shared normal exponent interval. At 1024, a BF16 value can step to 1032; FP16 can step to 1025. This does not mean that BF16 model error is eight times FP16 model error; it concerns local representational spacing, not an application's total result.

```text
Values near 1 (conceptual; marks not a hardware timeline)
FP16 : 1.000000 | 1.0009765625 | 1.001953125 | ... | 1.0078125
BF16 : 1.000000 |                                 1.0078125
        finer detail on FP16 within this shared exponent interval
```

FP16 has finer significand resolution than BF16, while BF16 accommodates much larger and smaller normal magnitudes. Neither 16-bit type is uniformly preferable. FP32 retains substantially more detail than both.

### 4.3 Rounding to nearest, ties to even

A rounding rule chooses a representable value when the exact input lies between two allowed values. In round-to-nearest, ties-to-even (RNE), choose the closest; at the exact midpoint choose the one whose least significant retained bit is even (zero). For a simple integer demonstration, 2.5 rounds to 2, 3.5 to 4, and −2.5 to −2. Other rounding modes exist. All rounding examples in this lesson explicitly use RNE unless stated otherwise.

Worked comparison: use the exact binary value 1.001953125 = 1 + 2⁻⁹.

- FP32: exact.
- FP16: exactly two steps above 1, so exact.
- BF16: closest allowed values are 1 and 1.0078125. Distances are 0.001953125 and 0.005859375. Round to 1, absolute error 0.001953125.

Worked tie: 1 + 2⁻⁸ = 1.00390625 lies halfway between 1 and 1.0078125 in BF16. With RNE it rounds to 1; the retained fraction code zero is even. The next midpoint, 1.01171875, rounds to 1.015625 (fraction code two is even). Ties-to-even does not always round down.

At a shared normal magnitude, the largest error for a correctly rounded value between adjacent finite representable numbers is at most half their spacing. This statement does not cover overflow or a flush-to-zero execution mode. Do not confuse spacing at 1 with a universal absolute error bound.

### 4.4 Overflow, underflow and accumulated error

An FP16 calculation producing 100,000 cannot be stored as a finite FP16 result. Under ordinary RNE conversion it overflows to infinity. A result just beyond the maximum finite value may still round to that finite value, depending on the distance and rounding mode; the example uses a magnitude clearly outside the finite range. BF16 and FP32 can represent finite values near 100,000, although the exact integer need not be representable in BF16.

FP16 also has limited ability to retain very small magnitudes. For example, $2^{-26}$ is one quarter of its smallest positive subnormal step. With RNE it rounds to zero. The same value is an exactly representable normal power of two in BF16 and FP32. A positive result below the smallest positive normal value may round to a subnormal rather than zero (or to the smallest normal near the boundary). Hardware may flush subnormals depending on format and operation, so do not infer actual behavior solely from the format's mathematical table.

Small errors can accumulate across many arithmetic steps or alter a comparison. For an illustrative BF16 running sum rounded after each addition, start at 256. The spacing in the interval [256,512) is 2. Adding 1 gives the exact value 257, a midpoint; RNE selects 256. Repeating the same rounded update can leave the sum unchanged. This example assumes BF16 rounding at every addition, not a specialized GPU instruction's actual accumulator behavior. An FP32 accumulator can retain the additions. Wider arithmetic still does not make all values and results exact.

### 4.5 Measuring error without confusing it with quality

For a reference value x and an approximation x-hat:

$$E_{abs}=|\hat{x}-x|$$

$$E_{rel}=\frac{|\hat{x}-x|}{|x|},\quad x\ne0$$

Multiply relative error by 100 to report percent. For 1.24 reconstructed as 1.2, absolute error is 0.04, relative error is 0.04/1.24 ≈ 3.23%. At reference zero, relative error is undefined; use absolute error or a deliberately specified alternative metric. A good error report states its reference, tolerance and aggregation rule. Neither metric alone establishes a model's task quality.

## 5. Signed INT8 representation

INT8 is an eight-bit signed integer type, not an eight-bit floating-point format. It has 256 integer codes. In two's complement its value is calculated as:

$$q=-128b_7+64b_6+32b_5+16b_4+8b_3+4b_2+2b_1+b_0$$

Each bit is either 0 or 1. In contrast to a float's sign field, the most significant bit carries a negative place value; the remaining bits do not encode a separate unsigned magnitude for negative numbers.

| Bit pattern | Signed decimal |
|---|---:|
| `00000000` | 0 |
| `00000001` | 1 |
| `01111111` | 127 |
| `10000000` | −128 |
| `11111111` | −1 |
| `11111011` | −5 |

For `11111011`, compute −128 + 64 + 32 + 16 + 8 + 0 + 2 + 1 = −5. Its smallest integer is −128 and largest 127. An unsigned eight-bit type has a different interpretation (0 to 255). Some quantization schemes intentionally restrict the signed code range to −127…127 for symmetry; that is a scheme decision, not a change in the underlying INT8 type.

A raw INT8 cannot represent 1.24 exactly. Instead, quantized computation associates integer codes with approximate real numbers using additional parameters. A code of 12 can represent 12 as a plain integer, or 1.2 in a quantization scheme with scale 0.1 and zero point 0. The same bits have different meaning depending on the interpretation.

## 6. Linear quantization and reconstruction

### 6.1 Scale, zero point, rounding and clipping

Quantization maps a large set of potential numerical values into a limited set of codes. This lesson uses a simple signed eight-bit affine quantization scheme, with positive real scale `s`, integer zero point `z` in the code range, nearest-even rounding of the scaled value, and saturation to [−128,127]. Other implementations may use different constraints, rounding or formats; check the exact scheme before applying a formula.

$$q=\operatorname{clip}(\operatorname{RNE}(x/s)+z,-128,127)$$

$$\hat{x}=s(q-z)$$

The clip function replaces any smaller code by −128 and any larger code by 127. Scale determines the distance between neighboring reconstructed real values. Zero point is the integer code that reconstructs real zero. These are not extra bits inside each INT8 value; they are separately known metadata, potentially shared across many values. The examples treat decimal input values and scales as exact mathematical numbers to make rounding unambiguous. Actual binary floating-point computations may differ near a rounding boundary.

```text
Reference value x
       |
       v
Divide by positive scale s
       |
       v
Round to nearest integer (ties to even)
       |
       v
Add zero point z
       |
       v
Clip to signed INT8 range --> integer code q (stored)
                                  |
                                  v
                          subtract zero point
                                  |
                                  v
                           multiply by scale
                                  |
                                  v
                       reconstructed approximation
```

### 6.2 Roadmap example: scale 0.1, zero point 0

The representable real grid runs from −12.8 to 12.7 in steps of 0.1.

For x = 1.24:

1. Divide: 1.24/0.1 = 12.4.
2. Round: nearest integer is 12.
3. Add zero point: 12 + 0 = 12, inside the code range.
4. Store q = 12. Reconstruct: 0.1 × (12 − 0) = 1.2.
5. Absolute error = |1.2 − 1.24| = 0.04.

For x = 20:

1. Divide: 20/0.1 = 200.
2. Round: 200. Add zero point: 200.
3. Saturate: 200 is greater than 127, so store 127.
4. Reconstruct: 0.1 × 127 = 12.7.
5. Absolute error = |12.7 − 20| = 7.3.

For x = −0.26, scaled value −2.6 rounds to −3, giving reconstruction −0.3 and absolute error 0.04. Negative rounding is to the closest integer, not simply truncation toward zero.

| Original x | Scaled x/s | Rounded integer | Stored q | Reconstruction | Absolute error |
|---:|---:|---:|---:|---:|---:|
| −20 | −200 | −200 | −128 | −12.8 | 7.2 |
| −0.26 | −2.6 | −3 | −3 | −0.3 | 0.04 |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0.25 | 2.5 | 2 | 2 | 0.2 | 0.05 |
| 0.35 | 3.5 | 4 | 4 | 0.4 | 0.05 |
| 0.86 | 8.6 | 9 | 9 | 0.9 | 0.04 |
| 1.24 | 12.4 | 12 | 12 | 1.2 | 0.04 |
| 20 | 200 | 200 | 127 | 12.7 | 7.3 |

All rows are paper calculations (`SIM`). The two large errors demonstrate clipping rather than merely ordinary rounding.

### 6.3 Nonzero zero point

Take s = 0.25 and z = −4. Real zero maps to integer −4, not to integer 0. The reconstructed range is [0.25 × (−128 + 4), 0.25 × (127 + 4)] = [−31,32.75].

For x = 1.6, x/s = 6.4. RNE gives 6, then add −4 to get q = 2. Reconstruction is 0.25 × (2 + 4) = 1.5; error 0.1. If you accidentally forget the zero point during reconstruction, you get 0.5, which is a different and incorrect value.

For x = 0.625, x/s = 2.5; RNE gives 2, q = −2, reconstruction 0.5. The scale rule must be applied before adding the zero point under this lesson's declared rounding convention. Do not silently exchange different rounding-order conventions in implementations, particularly for midpoint ties.

### 6.4 Range versus resolution when choosing a scale

A larger scale extends the covered real interval for a fixed zero point but makes neighboring reconstructed values farther apart. A smaller scale distinguishes more detail in a narrow range but may clip more outliers. Consider three synthetic values and two choices with z=0:

| Input | Reconstruction at s=0.1 | Error | Reconstruction at s=0.25 | Error |
|---:|---:|---:|---:|---:|
| 0.12 | 0.1 | 0.02 | 0 | 0.12 |
| 1.24 | 1.2 | 0.04 | 1.25 | 0.01 |
| 20 | 12.7 | 7.3 | 20 | 0 |

Mean absolute error for these three values is (0.02+0.04+7.3)/3 ≈ 2.4533 at scale 0.1 and (0.12+0.01+0)/3 ≈ 0.0433 at scale 0.25. This shows a trade-off for this tiny fixture, not an optimal scale for an actual model. The smaller scale has finer grid spacing even though the second scale produces less aggregate error on this specific sample. Calibration uses representative values and a chosen objective to set parameters; full calibration pipelines are deferred.

For nearest rounding without clipping, absolute reconstruction error is at most s/2 in the ideal mathematical model. With clipping, the bound no longer applies. The zero point shifts the grid's coverage. Using separate scales for channels or groups can accommodate different value distributions, but introduces metadata, format support constraints and implementation complexity. Learn the idea here, not an implementation.

## 7. Storage payload, bandwidth and resource implications

### 7.1 Calculate payload size

A value stored in FP32 occupies four bytes; FP16 and BF16 occupy two; signed INT8 occupies one. These are ordinary element payloads, not necessarily a file's full size or a runtime's memory footprint.

$$\text{payload bytes}=\text{number of values}\times\text{bytes per value}$$

Use decimal MB = 1,000,000 bytes and GB = 1,000,000,000 bytes unless stated otherwise. Binary MiB = 1,048,576 bytes and GiB = 1,073,741,824 bytes.

| Values | FP32 | FP16 | BF16 | INT8 |
|---:|---:|---:|---:|---:|
| 1,000,000 | 4 MB | 2 MB | 2 MB | 1 MB |
| 2,500,000 | 10 MB | 5 MB | 5 MB | 2.5 MB |
| 4,000,000 (journal exercise) | 16 MB | 8 MB | 8 MB | 4 MB |
| 1,000,000,000 | 4 GB | 2 GB | 2 GB | 1 GB |

The FP32-to-FP16 payload reduction is 50%; FP32-to-INT8 is 75%. The payload ratios are two and four, respectively. These ratios do not mean a model runs twice or four times faster. They do not establish a memory ratio for the entire workload. A stored value's width does not identify the arithmetic instruction used to process it.

### 7.2 Metadata and other allocations

A simplified scheme stores 1,024 INT8 values, divided into eight groups of 128. Each group has one four-byte scale and one one-byte zero point. Assume no padding, alignment or other metadata.

INT8 payload = 1,024 bytes. Metadata = 8 × (4+1) = 40 bytes. Total modeled representation = 1,064 bytes. An ordinary FP32 representation of the same count is 4,096 bytes. Reduction = (4,096−1,064)/4,096 ×100 ≈ 74.02%. It is not exactly 75% because the quantized representation includes metadata. A real format may store metadata differently, add headers, align groups or retain extra copies.

A model also has intermediate values, temporary workspace, caches, allocator overhead, framework allocations and other resources. Some inference implementations keep quantized weights but expand them into wider working values. Training may retain parameters and state in additional formats. Lesson 15 develops the full resource profile. Do not estimate total memory using parameter count alone.

### 7.3 Separate planning ledgers

Consider a synthetic model with one billion weights. An authorized accelerator has a conservative workload planning limit of 5 GB. The limit is already a budget for this workload, not an advertised physical capacity. Assume the following artificial non-weight requirements (not actual framework memory estimates):

| Component | FP32 plan | BF16 plan | INT8 plan |
|---|---:|---:|---:|
| Weight payload | 4 GB | 2 GB | 1 GB |
| Metadata | 0 GB | 0 GB | 0.1 GB |
| Other workload allocations | 2 GB | 2 GB | 2.5 GB |
| Additional planning margin | 0.5 GB | 0.5 GB | 0.5 GB |
| Total | 6.5 GB | 4.5 GB | 4.1 GB |
| Difference from 5 GB budget | 1.5 GB over | 0.5 GB remaining | 0.9 GB remaining |

Reject the FP32 plan on paper. The other plans are only conditionally within this simplified budget; supported operators, actual free memory, transient peaks, data placement and model quality remain unknown. Do not deliberately run a failing allocation to demonstrate the rejection. Do not deduct the margin again from the same ledger. If a planning limit already excludes that exact margin, avoid double counting.

### 7.4 Bandwidth and transfer time

Assume one billion values are read exactly once from a named device-memory boundary, at an assumed achieved rate of 250 GB/s, with no conversion, metadata or other traffic. FP32 payload 4 GB gives 16 ms. FP16 or BF16 payload 2 GB gives 8 ms. INT8 payload 1 GB gives 4 ms. The assumptions are intentionally optimistic and identical for the calculation.

These figures are not hardware benchmarks. Actual traffic can include rereads, outputs, quantization metadata, padding, cache effects and wider intermediates. A backend may use different instructions for different formats. If compute or preprocessing dominates, a faster read may hardly change total elapsed time. Lesson 06's peak versus achieved bandwidth distinction still applies, and the host-device link from lesson 07 is a separate boundary.

## 8. Compute precision, accumulation and mixed precision

### 8.1 Four format roles in a computation

A numerical operator need not use the same format everywhere.

```text
Stored tensor        Operand conversion       Arithmetic
  e.g. BF16  ------>  e.g. BF16 values ------> products / partial results
                                                   |
                                                   v
                                        e.g. FP32 accumulator
                                                   |
                                                   v
                                        output conversion / storage
                                              e.g. BF16 or FP32
```

Storage format determines the representation in memory. Operand format determines how inputs are interpreted at the compute interface. Accumulation format governs how partial results are represented and combined. Output format determines what is stored or passed onward. The implementation may fuse several steps, use an intermediate internal precision, or select a different path based on operation and architecture. The diagram is a conceptual contract, not a claim about an exact GPU pipeline.

For example, hardware with supported BF16 matrix operations may accumulate into FP32. This is a documented pattern in TPU matrix units and is common in supported GPU matrix paths. INT8 dot products often use a wider integer accumulator, such as INT32. Actual support and accumulation semantics must be checked for the specific instructions and library; do not assume that every BF16 or INT8 operation behaves the same way.

### 8.2 Wider integer accumulation: a worked example

Take two quantized input vectors with zero points 0. Let A codes `[12, −3]` have scale 0.1; let B codes `[4, 8]` have scale 0.25. Their reconstructed real vectors are `[1.2, −0.3]` and `[1, 2]`.

Compute the integer dot product: 12 × 4 + (−3) × 8 = 48 − 24 = 24. Then apply both scales: 0.1 × 0.25 × 24 = 0.6. The reconstructed real dot product is 1.2×1 + (−0.3)×2 = 0.6. This identity uses the declared common scale for each vector, zero points zero and exact arithmetic; it demonstrates arithmetic on the reconstructed inputs rather than the original unquantized inputs.

With nonzero zero points, the centered codes must be used: the equivalent real dot product for common scales is

$$s_A s_B\sum_i(q_{A,i}-z_A)(q_{B,i}-z_B)$$

For example, let qA=[2,4], zA=−1, sA=0.5; qB=[5,1], zB=1, sB=0.25. Centered vectors [3,5] and [4,0] give dot product 12. Real reconstruction gives 12×0.5×0.25=1.5. Ignoring the offsets would compute a different answer. Actual kernels may apply mathematically equivalent correction terms instead of subtracting each value separately.

Why use wider accumulation? Even one product 127 × 127 = 16,129 is outside the INT8 range. Summing four such products gives 64,516. A signed 32-bit integer can hold this result, but it also has finite bounds. Do not infer that INT32 is sufficient for all possible lengths, inputs and offsets. Nor should you assume an INT8 operation wraps, saturates or promotes without knowing its defined arithmetic semantics.

### 8.3 Wider accumulation cannot recover lost inputs

If the original value 1.24 becomes 1.2, a wider accumulator can represent and sum the rounded operands more accurately, but cannot infer the missing 0.04. Wider output storage similarly does not restore discarded input detail. Casting a BF16 number to FP32 is exact for representable finite BF16 values in a conversion retaining the encoded value; the reverse generally requires rounding. Specific execution paths can handle exceptional and subnormal values differently.

Multiplication and addition are also distinct from FMA: an FMA performs a product-plus-add with a single rounding of the combined exact expression according to its supported semantics. Specialized matrix instructions may have different accumulation order and numerical rules. The lesson 08 convention of two FLOPs per floating MAC counts mathematical work, not two separate instructions or a guarantee of bit-identical sums.

### 8.4 Mixed precision in AI systems

Mixed precision uses more than one numerical format within a workload to balance representation, performance and numerical stability. It does not mean that every operation is executed in the smallest available type. A conceptual training design may keep higher-precision parameter updates or sensitive reductions while using supported lower-precision arithmetic for matrix-heavy operations. In inference, a backend may store quantized weights, use a supported dot-product path and return a wider output. The particular model and execution software determine the real format choices.

```text
Illustrative mixed-precision path (not a runtime recipe)
input --> lower-precision supported matrix operator
       --> wider partial accumulation
       --> sensitive computation in suitable higher precision
       --> output conversion if needed
       --> numerical and task-quality comparison to a reference
```

Training commonly computes gradients, which are numerical signals used to adjust parameters. Very small gradients can be lost in FP16 arithmetic. Loss scaling is a technique that scales a training loss by a factor so resulting gradients are larger during suitable computations, then reverses that scaling before the intended update. It can reduce underflow risk; too large a factor may create overflow. Conceptually, a gradient of $2^{-26}$ would round to zero in FP16 under RNE. Scaling by 4096 (2¹²) gives $2^{-14}$, a normal FP16 value. If scaling and unscaling are done correctly in a suitable wider representation, the mathematical signal can be recovered. This is a simplified numerical illustration, not a complete training algorithm or guarantee. If you immediately cast the unscaled value back to FP16, it may disappear again.

BF16's broad exponent range often reduces the need for loss scaling relative to FP16. That does not eliminate all numerical risks or establish that all BF16 training is stable. Automated mixed-precision features in frameworks choose operation-specific formats; supported devices, versions and actual selected operations matter. No framework installation or gradient computation is required here.

## 9. Accelerator support and performance interpretation

### 9.1 A format's existence does not imply acceleration

There are several questions to ask about numerical support. Can the format be stored? Can it be converted? Can the target operator execute natively in that format? Can specialized matrix hardware be used? What accumulation and output formats apply? Does the installed software actually select that implementation? A yes to one question does not answer the others.

| Layer | What to establish | Insufficient evidence |
|---|---|---|
| Model representation | Exact weight, activation and metadata types | File extension or advertised parameter count |
| Hardware | Supported arithmetic formats for the exact device and operator | GPU brand or memory capacity alone |
| Software | OS, driver, runtime, framework, library and selected implementation compatibility | Device inventory alone |
| Workload | Shapes, layout, operation mix, data movement and quality targets | Theoretical matrix peak alone |
| Validation | Matched numerical checks, task evaluation and authorized resource observations | A successful conversion or one correct prediction |

For NVIDIA, the supported Tensor Core modes depend on architecture, instruction and library. For AMD, MFMA and other matrix instructions depend on architecture and selected operand formats. Google TPU matrix hardware also has generation-specific behavior. A floating-point format name does not certify support on every device bearing any of these brands. The GPU software stack is the next lesson, and detailed operator and deployment testing is deferred to later modules.

TF32 is another example of why storage and compute must not be conflated: on supported NVIDIA matrix paths it can be used as a reduced-precision computation mode with FP32 operands supplied by software. It is not simply an ordinary replacement two-byte storage type. The precise instruction semantics, FP8 and other newer formats are outside this lesson's scope.

### 9.2 Peak rate versus actual performance

Recall lesson 09: a theoretical peak is tied to a specific numerical mode and operation-count convention. A published dense FP32 rate and a structured-sparse INT8 TOPS rate do not describe the same arithmetic. In general, TOPS expresses trillions of operations per second, while TFLOP/s expresses trillions of floating-point operations per second. Check whether a rate counts a multiply and add separately, includes sparsity or denotes aggregate capacity across multiple devices. This lesson does not assign unsupported peak figures to any product.

Synthetic example: baseline execution 100 ms, consisting of 60 ms eligible matrix computation, 20 ms data movement and 20 ms other work. Assume a compatible reduced-precision path halves matrix time and reduces the specified movement phase from 20 to 10 ms, while adding 5 ms conversion overhead. Assume all phases are sequential and quality is unchanged.

$$T_{new}=60/2+10+20+5=65\text{ ms}$$

$$S=100/65\approx 1.54\times$$

Compute-only speedup is 2×. End-to-end speedup is about 1.54×, not two and not four. If a second backend cannot use a suitable implementation and conversion dominates, the reduced-precision path may even be slower. No actual performance is established by this arithmetic.

### 9.3 Latency, power and cost

A format change can reduce payload, device-hours or memory pressure; it can also require extra conversion, calibration, evaluation or software maintenance. For a synthetic fixed batch of work, assume an unchanged hourly rate of ₹100 per device-hour and 10 device-hours in the baseline versus 6.5 device-hours in a quality-matched candidate. Compute-only charges would be ₹1,000 versus ₹650, a difference of ₹350, excluding other costs. If a one-time evaluation costs ₹400 in the same artificial scenario, the first run would cost ₹1,050 including evaluation, not ₹650 all-inclusive. The evaluation cost and hourly rate are fictional; actual cloud billing, power, utilization and repeat frequency can change the economics. No paid execution is authorized by the lesson.

Energy is average power multiplied by elapsed hours. At an assumed average 0.25 kW and 10 hours, the baseline uses 2.5 kWh; at 0.30 kW and 6.5 hours the candidate uses 1.95 kWh. A faster path need not draw lower instantaneous power. These numbers are synthetic and exclude other system components; they are not derived from device TDP and are not measurements.

## 10. Engineering applications, accuracy verification and troubleshooting

### 10.1 Real-world contexts and trade-offs

| Use case | Why a format change might help | What could invalidate the choice |
|---|---|---|
| Dense neural-network training | Lower-precision matrix operands may reduce memory traffic and improve eligible compute throughput | Gradient underflow, overflow, unstable convergence, unavailable kernel or extra state |
| Transformer inference | Smaller weight representations can ease weight-storage pressure and movement | Quantization metadata, cache and activation sizes, conversion, operator compatibility, output quality |
| Image classification | A supported INT8 path can be a candidate for efficient inference | Changed predictions on difficult classes or images, or unsupported operations |
| Document extraction | Reduced precision may improve throughput for a repeated pipeline | Small numeric or text errors in important extracted fields |
| Scientific computation | Higher precision may preserve needed numeric differences | FP32 itself may be insufficient for some workloads; requirements are problem-specific |
| Edge inference | Smaller memory payload and supported specialized hardware may reduce resource demands | CPU fallback, operator coverage, battery/thermal behavior and task quality |

These are workload classes, not recommendations to choose one particular format. A safety-critical or business-critical result may require strict numerical and task tolerances even when an accelerator supports faster formats.

### 10.2 How to conduct a fair validation

Before any authorized operational change, write down the reference and candidate. A reference may be an established FP32 implementation or another independently validated path. FP32 is a useful baseline, not mathematical ground truth for every model. Define identical input, model/version, preprocessing, output evaluation, timing boundary, execution conditions and acceptable task quality. Note any purposeful differences required by the precision method. Use representative validation cases, including edge cases and large/small magnitudes; preserve an independent evaluation set and do not repeatedly optimize against it. Actual evaluation methods belong in later ML modules.

A basic review procedure:

1. Establish scope and authorization. Identify the task, reference, exact device and software, and whether actual measurements exist. At this stage use supplied synthetic records only.
2. Define acceptance criteria before comparing the candidate. Include numerical tolerance where relevant, task metric threshold, critical-case constraints and resource budget.
3. Compare on the same validation input. Check absolute differences, invalid values (NaN/Inf when relevant), and changes near decision thresholds. For outputs where numeric differences are not meaningful, use appropriate task-level checks.
4. Check representative subsets. An overall score can hide failure on rare but important cases.
5. Examine matched resource and performance results if available. Label observed quantities and estimates separately, specify workload boundary, sample count and units. An unknown result cannot be reported as a pass.
6. Accept conditionally only if the required checks are satisfied; otherwise investigate the affected precision or implementation, retain the previous validated configuration, and plan a controlled re-test later. Never treat an unsupported conversion as deployment approval.

### 10.3 Worked quality gate: synthetic classification example

Imagine a system that marks a document as requiring review if its output score is at least 0.50. The reference is an established fictional FP32 result for the same four inputs. Apply the same decision rule to all formats. The actual labels in the last column are given as part of the fixture; they are not inferred from the reference scores.

| Case | Reference score | Candidate A score | Candidate B score | Expected decision |
|---|---:|---:|---:|---|
| A | 0.90 | 0.89 | 0.86 | Review |
| B (critical) | 0.51 | 0.50 | 0.49 | Review |
| C | 0.49 | 0.48 | 0.47 | No review |
| D | 0.10 | 0.11 | 0.12 | No review |

Suppose the predeclared acceptance rules are: all four decisions correct, critical B must remain Review, maximum score error ≤0.04 compared to the reference, and no invalid numbers. Candidate A errors = [0.01,0.01,0.01,0.01]; max error 0.01; all four decisions correct. Candidate B errors = [0.04,0.02,0.02,0.02]; max error 0.04; three decisions correct (75%). B fails both the all-decisions and critical-case gates despite passing the numeric error tolerance. A satisfies these specific synthetic checks; it is not certified for production or identified with any particular real precision type. Four examples are not enough to establish generalization.

Add a separate synthetic resource constraint: maximum planned memory 5 GB including margin. Suppose A has a 4.5 GB plan and B has a 4.1 GB plan from section 7.3. B is smaller, but its quality failure prevents selection. A is a provisional candidate in this fictional decision because it meets both budgets; actual compatibility and measured performance are UNKNOWN. This is a decision exercise, not a recommendation for a real model.

### 10.4 Diagnose symptoms, not presumed causes

| Symptom | Plausible explanations | Safe next evidence |
|---|---|---|
| NaN or infinity after a precision change | Intermediate overflow, invalid arithmetic, unstable inputs, unsuitable operation format | Compare saved reference/candidate examples and relevant existing numerical traces; establish actual operand and output formats |
| Very small outputs become zero | Ordinary rounding, subnormal flushing, quantization grid too coarse | Compare magnitude with format range or scale, identify documented execution behavior |
| FP16 and BF16 differ | Different exponent range and fraction resolution, operation selection or accumulation | Check exact input, format, rounding assumptions and actual implementation if known |
| INT8 outputs are inaccurate | Poor scale coverage, clipping, sensitive operators, incorrect zero point, incompatible metadata | Inspect supplied quantization parameters and compare a small known vector to reference |
| Lower precision does not reduce runtime memory | Extra copies, scales, workspace, wider accumulators or unchanged allocations | Compare matched allocation ledgers; request existing read-only evidence only if authorized |
| Reduced precision is not faster | Unsupported path, conversion overhead, memory/CPU bottleneck or small workload | Check known hardware and software support, selected implementation and existing matched timings |
| Device is visible but candidate does not execute | Driver/runtime/framework build or operator incompatibility | Record exact version and support information; do not alter drivers or install software merely for this lesson |

A hypothesis is not an established root cause. Several symptoms can have several causes. Keep `UNKNOWN` fields explicit, and do not conclude that hardware is defective from one numerical discrepancy. If the situation involves a shared or managed system, ask its authorized owner before any further operational investigation. Do not terminate workloads, provoke memory exhaustion, change settings, install drivers, allocate GPU buffers or use paid services for this exercise.

## 11. Guided practical activity — Trace precision on paper

**Purpose:** Connect the bit layout, quantization error, memory ledger and quality checks. This is a lesson-level exercise, not the later module laboratory or practical project.

**Resources:** Paper, calculator or an already available trusted plain-text editor; a private learning workspace if saving notes. No administrator privileges, GPU, external service, shell, downloads, installation or purchase are needed. Use only the supplied synthetic values. If saving the record, keep only necessary calculations; do not collect private model weights, system identifiers or unrelated logs. Stop if a proposed step would change system settings or require unauthorized access.

### 11.1 Draw and decode

Draw the three float layouts and an INT8 layout from memory. Decode FP16 `0 | 10000 | 1000000000`: unbiased exponent = 16−15=1, significand = 1+512/1024=1.5, value = 3. Repeat for a negative sign. Encode BF16 value 3 by using exponent 128 (`10000000`) and fraction `1000000`. Explain why equal-sized FP16 and BF16 have different step sizes. Record this as an analytical format exercise, not device output.

### 11.2 Compare precision and quantization

Calculate nearest-even rounding for the exact value 1.00390625 in FP16 and BF16. Write the two nearest BF16 points and the tie rule. Expected FP16 exact (four increments above 1), BF16 rounds to 1. Next quantize [−0.26,0.86,1.24,20] using s=0.1,z=0. Record original, scaled, rounded, stored, reconstructed, absolute error and clipped/not clipped. The expected codes are [−3,9,12,127]; reconstructed values [−0.3,0.9,1.2,12.7]; errors [0.04,0.04,0.04,7.3]. Revisit section 6 if any step is wrong.

Repeat the last value with scale 0.25 and zero point 0; 20 maps to 80 and reconstructs exactly. Explain why this does not prove that the larger scale is always better. It has coarser resolution across its covered interval.

### 11.3 Plan a memory budget and quality check

For four million values, compute all four payload sizes, then add a synthetic 3 MB of other allocations and 1 MB margin to each. Suppose the permitted workload planning budget is 13 MB, including the margin. Ignore metadata only for this toy exercise.

| Format | Payload | Other | Margin | Total | Planning decision |
|---|---:|---:|---:|---:|---|
| FP32 | 16 MB | 3 MB | 1 MB | 20 MB | Reject |
| FP16 | 8 MB | 3 MB | 1 MB | 12 MB | Conditional fit |
| BF16 | 8 MB | 3 MB | 1 MB | 12 MB | Conditional fit |
| INT8 | 4 MB | 3 MB | 1 MB | 8 MB | Conditional fit under assumptions |

State the remaining headroom for each viable candidate. Name two omitted conditions (e.g. quantization metadata and runtime compatibility). Reproduce the quality gate in section 10.3 and explain why the smallest memory estimate need not be the selected candidate. Do not attempt to run any rejected plan.

### 11.4 Record your learning evidence

Keep your first attempt before reading solutions. Then create a corrected version with a short explanation of each mistake. Record a date, lesson path, fixture identifier, evidence class (`SIM` for the supplied scenarios), bit-field diagram, computations, decision and unknowns. Where a learner independently studies a manufacturer specification later, record its exact device/version/date in the private learning journal; do not confuse a spec with observation. This lesson collects no raw device evidence. Mark hardware performance and runtime memory as `UNKNOWN`, not zero or failed.

## 12. Independent practice questions

Complete these questions without consulting the key. Use a calculator for powers of two or error percentages if needed. Show units, assumptions and intermediate steps. The supplied workloads and numerical scenarios are synthetic.

1. Draw FP32, FP16 and BF16 bit layouts and give each normal significand precision including the implicit bit. Why is BF16 not IEEE binary16?
2. Decode FP16 `1 | 10001 | 0100000000`. Show bias, exponent, significand and result.
3. Derive the maximum finite FP16 value using its exponent and fraction. Is 100,000 a finite FP16 value?
4. Compare FP16 and BF16's exponent range and precision. Why does equal storage width not imply equal behavior?
5. Compute the spacing immediately above 1 in FP16 and BF16, and the ratio of the two spacings. Repeat at 1024.
6. Round 1.001953125 to FP16 and BF16 using RNE. Find both absolute errors.
7. What is the smallest positive FP16 subnormal encoding's value? What happens to $2^{-26}$ in RNE FP16 conversion? Why must you check subnormal handling before predicting live behavior?
8. Explain the difference between a subnormal, infinity and NaN. Does a NaN prove the device is broken?
9. Decode signed INT8 `11110000`. Give the signed range and explain why INT8 cannot directly store arbitrary real fractions.
10. Quantize 1.24, −0.26 and 20 using s=0.1,z=0. Show rounding, saturation, reconstruction and absolute errors.
11. With s=0.25,z=−4, quantize 1.6 and real zero; reconstruct both. What reconstruction and absolute error relative to the original input result from forgetting z for the first reconstruction?
12. With exact decimal input 0.35, s=0.1,z=0, apply nearest-even rounding. What is the unclipped error bound for this scale? Why can clipping exceed that bound?
13. Compare scales 0.1 and 0.25 at z=0 for inputs 0.12 and 20. Which choice preserves each better? Why is a representative dataset needed?
14. Compute the payload for 2.5 million values in all four formats in decimal MB. What are the FP32-to-INT8 payload ratio and percentage reduction?
15. For 2,048 INT8 values grouped into 16 groups of 128, each group has a 4-byte scale and 1-byte zero point. Ignoring padding, calculate metadata, total and reduction compared with FP32.
16. Two vectors have codes `[10,−5]` and `[4,2]`, scales 0.2 and 0.5, zero points 0. Calculate the integer dot product and reconstructed dot product. Explain why a wider accumulator can be useful.
17. A running BF16 sum is 256. Under RNE rounding at every addition, add 1 twice. What is the result? What is the exact sum? Explain why widening the accumulator is not enough to restore already rounded input information.
18. A synthetic plan reads 2 GB at an assumed achieved 200 GB/s. What is the ideal read time? If a different format cuts the data to 1 GB at the same rate but adds 8 ms conversion, is its sequential read-plus-conversion time lower?
19. A service uses 80 ms of eligible computation and 20 ms other work; a new path speeds the eligible part by 4× and adds 10 ms overhead. Calculate new time and end-to-end speedup. What conditions would you verify before accepting it?
20. Two reduced-precision candidates have synthetic maximum score errors of 0.02 and 0.01, respectively. The first passes all critical cases, the second fails one. Both satisfy the same resource budget and a max-error limit of 0.03. Which candidate satisfies the stated quality requirements if all critical cases must pass? What remains unknown without representative validation and measured resource evidence?

## 13. Detailed solutions, mathematical reference and misconception correction

### 13.1 Independent practice answer key

1. FP32 1/8/23, 24 significant bits; FP16 1/5/10, 11 significant bits; BF16 1/8/7, 8 significant bits. BF16 is a distinct format, with a different exponent/fraction split from IEEE binary16.
2. Sign negative; E=17, bias 15, e=2; F=256, significand 1.25; −4×1.25=−5.
3. $(2-2^{-10})2^{15}=65504$. 100,000 exceeds the finite range; normal RNE conversion overflows to infinity.
4. BF16 normal exponents −126…127 versus FP16 −14…15; FP16 11 normal significand bits versus BF16 8. BF16 has broader range; FP16 retains finer detail in shared normal intervals.
5. At 1: FP16 2⁻¹⁰=0.0009765625; BF16 2⁻⁷=0.0078125; ratio 8. At 1024: 1 and 8 respectively, ratio 8.
6. FP16 exact, absolute error 0; BF16 rounds to 1, error 0.001953125.
7. $2^{-24}$. $2^{-26}$ rounds to zero (one quarter of the minimum step). A device may flush subnormals, and supported conversion/operation rules vary.
8. A subnormal is a finite small magnitude without an implicit leading 1; infinity is a signed special result; NaN encodes a not-a-number result. NaN is a symptom that may arise from invalid or unstable arithmetic, not proof of hardware failure.
9. −128+64+32+16=−16. Range −128…127. Raw integer codes do not encode arbitrary fractions; scale and zero point supply a real-valued interpretation in quantization.
10. 1.24 → 12.4 → 12 → 12 → 1.2, error 0.04; −0.26 → −2.6 → −3 → −3 → −0.3, error 0.04; 20 → 200 → 200 → 127 → 12.7, error 7.3 (clipped).
11. 1.6/0.25=6.4 → 6, q=2, reconstruction 1.5; absolute error 0.1. Zero maps to −4 and reconstructs zero. Forgetting z gives 0.5, absolute error 1.1 relative to original 1.6 (a further 1.0 error compared with the correct reconstruction of 1.5).
12. 3.5 → 4 → 0.4; absolute error 0.05. Without clipping the nearest-rounding error bound is 0.05. A clipped input may lie well outside the grid.
13. At scale 0.1: 0.12 → 0.1 (0.02 error); 20 → 12.7 (7.3 error). At scale 0.25: 0.12 → 0 (0.12 error); 20 → 20 (0 error). The smaller scale better preserves the first; the larger better preserves the second. Actual selection depends on the distribution, objective and supported method.
14. 10 MB, 5 MB, 5 MB, 2.5 MB; ratio 4; 75% reduction in raw payload only.
15. Metadata 16×5=80 bytes; total 2,128 bytes; FP32 8,192 bytes; reduction (8,192−2,128)/8,192 ≈74.02%.
16. 10×4−5×2=30; scaled result 30×0.2×0.5=3. The reconstructed real vectors are [2,−1] and [2,1], giving 4−1=3. Products and sums may exceed the INT8 range even when individual operands fit.
17. Both additions are halfway from 256 to 258, and RNE selects 256 at each step; exact sum 258. Wider accumulation can reduce rounding of sums but does not reconstruct precision lost during earlier conversion of operands.
18. 2/200=0.01 s=10 ms. New sequential time 1/200 s+8 ms=5+8=13 ms. It is 3 ms slower under the stated assumptions; the model does not include other phases or claim observed times.
19. 80/4+20+10=50 ms; 100/50=2× end-to-end. Verify actual operator/format support, chosen implementation, conversion and memory overhead, quality on matched inputs and valid timing boundary. SIM, not OBS.
20. The first satisfies the stated numeric and critical-case checks; the second fails the critical-case requirement despite lower max error. Actual deployment readiness, generalization, compatibility, latency and resource use remain unknown; the synthetic scenario is not an actual benchmark or validation result.

### 13.2 Formula sheet

| Quantity | Formula or rule | Important qualification |
|---|---|---|
| Normal finite float | $(-1)^s2^{E-B}(1+F/2^p)$ | Reserved exponent encodings excluded |
| Smallest positive normal | $2^{1-B}$ | Format's normal encoding |
| Smallest positive subnormal | $2^{1-B-p}$ | May be flushed by specific operations |
| Max finite positive | $(2-2^{-p})2^{e_{max}}$ | Not overflow threshold for every rounding mode |
| Normal spacing | $2^{e-p}$ | Within a positive normal exponent interval |
| Payload | count × bytes per value | Excludes metadata and other allocations |
| Quantization | q=clip(RNE(x/s)+z,−128,127) | This lesson's affine signed INT8 convention |
| Reconstruction | x-hat=s(q−z) | Scale positive; correct zero point required |
| Unclipped RNE error bound | s/2 | Exact mathematical grid, no clipping |
| Absolute error | abs(x-hat−x) | Same reference and units |
| Relative error | abs(x-hat−x)/abs(x) | Reference must not be zero |
| Mean absolute error | sum of absolute errors / count | For a nonempty set with consistent units |
| Payload reduction | (baseline−candidate)/baseline ×100% | Positive baseline, same element count |
| Ideal transfer time | bytes / matching rate | State boundary, rate source and units |
| Speedup | baseline time / candidate time | Matched work, quality and timing boundaries |
| Energy | average kW × hours | Not inferred directly from rated power |

### 13.3 Common misconceptions

| Incorrect belief | Correct reasoning |
|---|---|
| FP16 and BF16 are interchangeable because both use two bytes. | Their bit allocation, ranges and spacing differ. Hardware/software support and behavior may differ as well. |
| BF16 is more precise than FP16 because its range is larger. | Range and precision are different; FP16 has more significand bits. |
| BF16 has exactly the same representable values as FP32. | It has FP32-like normal exponent range, fewer fraction bits and different finite/subnormal bounds. |
| Every small FP16 value below its smallest normal becomes zero. | Subnormals can represent smaller magnitudes if retained; rounding and execution mode matter. |
| A wide accumulator recovers lost input precision. | It can reduce subsequent rounding but cannot recover discarded input information. |
| INT8 is a miniature float. | It is an integer representation, with optional external interpretation through a quantization scheme. |
| All INT8 schemes use −128…127 in the same way. | The raw type has that range; actual schemes may use different subsets, metadata and rounding constraints. |
| Quantization always preserves numerical accuracy. | It rounds and may clip; evaluate reconstruction and task impact. |
| A 4× smaller weight payload guarantees 4× lower total memory or faster inference. | Metadata, intermediate states, kernels, overhead and other phases change actual usage and time. |
| A supported accelerator precision guarantees a suitable model result. | Hardware capability, runtime compatibility, selected implementation and validated quality are separate checks. |
| Successful conversion proves safe production deployment. | A representative quality and operational evaluation remains necessary. |

## 14. Closed-book mastery verification and curriculum progression

### 14.1 Independent assessment

Complete five tasks with four points each (20 total). This is a suggested lesson-level self-check; it does not replace the module's project rubric, formative assessment or final mastery gate. Use new values and retain your initial work before consulting the key.

1. Draw and label the three floating-point layouts and signed INT8. Compare range and precision, and decode FP16 `0 | 01110 | 1000000000`. Explain how normal and subnormal representations differ.
2. For x=1.01171875, calculate BF16 RNE rounding and absolute error, and determine whether FP16 represents it exactly. Explain why wider accumulation cannot fix prior operand rounding.
3. Compute signed INT8 q and reconstruction for x values −1.26, 0.86 and 15 at s=0.1,z=0. Identify clipping and calculate absolute errors. Explain what a nonzero zero point means.
4. For 3 million values, compute all four raw payloads. Add 2 MB of other allocations and 1 MB margin to each, and compare with a 10 MB planning budget (no metadata for the toy exercise). Identify rejected and conditional plans; give two missing facts needed before actual execution.
5. A synthetic baseline takes 120 ms (80 ms eligible matrix compute, 40 ms other work). A lower-precision candidate accelerates compute by 4× and introduces 5 ms conversion. Compute new time and end-to-end speedup. If it fails a required critical task-quality check, what is the decision? State the evidence class and what would be needed for later real validation.

### 14.2 Self-check key

1. 1/8/23, 1/5/10, 1/8/7; INT8 two's-complement range −128…127. FP16 E=14,e=−1, significand 1.5, value 0.75. BF16 broader normal exponent range, FP16 finer normal spacing. A subnormal has zero exponent code and nonzero fraction, without the normal implicit leading 1.
2. BF16 midpoint between 1.0078125 and 1.015625; RNE selects 1.015625, error 0.00390625. FP16 exact (12 increments above 1). Wider accumulation cannot restore discarded bits of the inputs.
3. −1.26 → −12.6 → −13 → −1.3, error 0.04; 0.86 → 8.6 → 9 → 0.9, error 0.04; 15 → 150 → 127 → 12.7, error 2.3 (clipped). Zero point is the code for real zero in the specified affine map.
4. FP32 12 MB, FP16 6 MB, BF16 6 MB, INT8 3 MB. Totals 15,9,9,6 MB. Reject FP32 (5 MB over); others conditionally fit (1,1,4 MB remaining). Actual availability, metadata, additional transient allocations, compatibility and numerical quality may change the result. Do not execute a rejected allocation.
5. 80/4+40+5=65 ms; 120/65≈1.85×. Reject candidate under the required quality gate regardless of theoretical speedup. SIM. Later obtain authorized matched workload measurements, supported execution path evidence and representative quality evaluation against a reference.

### 14.3 Readiness and remediation

Suggested readiness: at least 16/20, with correct core bit-field distinctions, quantization and clipping arithmetic, evidence interpretation and safety/quality decision. Correct any claim that INT8 is floating point, that all BF16 values equal FP32 values, that clipping is ordinary in-grid rounding, that estimated payload proves allocatable memory or that speed alone overrides required task quality, regardless of score. If format decoding is weak, revisit sections 2–4 and module 02. If quantization is wrong, repeat sections 5–6 using different scales and values. If resource arithmetic is wrong, revisit section 7 and lessons 06–07. If accumulation is unclear, revisit lesson 08 and section 8. Repeat the affected assessment with new inputs. Reading this lesson is not evidence of mastery.

### 14.4 Learning journal and next step

Update `learning-notes.md` lesson 10 with your own bit-field diagram, the four-million-value payload exercise (16/8/8/4 MB), the 0.86 quantization trace (q=9, reconstruction 0.9, absolute error 0.04), first independent attempt, correction, evidence identifiers and mastery result. Record one precision-versus-range trade-off, one storage-versus-computation distinction and a conditional quality validation plan. Record device execution and measured performance as UNKNOWN if not observed. Do not manufacture source records or observations.

The next lesson is `11-gpu-drivers-cuda-rocm-and-compute-runtime-layers.md`. It will connect the hardware and numerical capability concepts to the software stack that makes supported computation possible. Do not assume a format is usable just because a GPU is present. Advance only after completing the current lesson's independent verification.
