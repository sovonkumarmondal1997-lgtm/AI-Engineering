# 08 — Matrix Multiplication and Multiply-Accumulate Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**Level:** Foundational computer architecture  
**Suggested study time:** 2–3 hours, plus independent practice  
**Previous lesson:** `07-host-device-data-transfer-pcie-and-transfer-overhead.md`  
**Next lesson:** `09-tensor-cores-and-specialized-matrix-units.md`

## 1. Purpose, prerequisites and learning outcomes

In lessons 01–04, you learned why CPUs and GPUs have different design priorities, how logical threads describe independent work and how hardware schedules that work. In lessons 05–07, you learned that moving data can cost time and that reusing nearby data can reduce repeated memory accesses. This lesson brings those ideas together using one important computation: **matrix multiplication**, often abbreviated as **matmul**.

A matrix is a rectangular arrangement of values. Multiplying matrices combines collections of values according to a precise arithmetic rule. Many neural network layers use this rule to transform inputs into outputs. A single calculation involves multiplication and addition; a large calculation can involve billions of such operations. Understanding the arithmetic first will help you understand why GPUs and specialized matrix hardware exist, without having to write GPU programs.

### 1.1 What you need to know first

Recall modules 02–04 of the parent stage (numerical representation, elementary digital logic and CPU instruction execution) and lessons 01, 03 and 05 of this module. Lessons 06 and 07 support the optional conceptual performance estimates later in this file. You do not need calculus, linear algebra theory, Python, machine learning knowledge, or access to an accelerator.

| Readiness question | Expected answer |
|---|---|
| What is 3 × 4 + 2 × 5? | 22. Multiply before adding. |
| What does an ALU do? | Arithmetic and logic operations; a processor may also have dedicated floating-point and other execution units. |
| What is the difference between one value and a vector of values? | A scalar represents one value; a vector is an ordered collection. |
| Can four independent calculations be performed in any order? | Yes, if they do not depend on each other's results or share conflicting state. |
| Why can keeping data near execution units help? | It can avoid some repeated accesses to slower memory levels. |
| Is a rate in operations per second the same as a count of operations? | No. A rate includes a time denominator. |

If you cannot explain these points, revisit the appropriate earlier lesson before continuing. These are proposed lesson-level readiness checks, not verified mandatory parent-stage admission rules.

### 1.2 Learning outcomes

By the end of this lesson, you should be able to:

- Read a matrix, locate a value using row and column indices, and identify its shape.
- Compute a dot product and multiply small matrices by hand, including rectangular matrices.
- Determine whether two matrices can be multiplied in a particular order and predict the output shape before doing arithmetic.
- Trace a running sum using multiply-accumulate operations and explain the distinction between MAC and floating-point FMA.
- Count exact textbook multiplications and additions and use the conventional dense-matmul FLOP estimate with explicit assumptions.
- Identify independent output cells and opportunities for parallel execution and data reuse.
- Estimate logical memory payload and explain why operation counts, logical reads and peak rates do not establish elapsed time.
- Relate matmul to neural layers, attention projections, recommendation systems and scientific computation.
- Diagnose basic shape, indexing, counting and interpretation mistakes safely.

### 1.3 Scope, study method and safety

Follow the examples on paper before looking at the answers. Draw shapes, predict the output, write individual products, accumulate the products and check the result independently. Explain the result aloud before moving on.

All numeric workload examples and timings in this lesson are **SIM**, meaning synthetic teaching inputs and calculations. They are not hardware measurements. Use paper, a calculator or an existing trusted text editor. Do not allocate large matrices, install drivers or numerical libraries, run GPU kernels, create cloud resources or attempt to exhaust memory to test a calculation. All examples are designed to be completed without a GPU. If saving work, use your private authorized learning workspace. Avoid collecting personal data, device identifiers or unrelated system information.

Use the module's evidence vocabulary: SPEC (published specification), EST (estimate from stated evidence and assumptions), SIM (synthetic exercise), OBS (directly observed result), UNKNOWN (not established). A hand calculation from synthetic inputs remains SIM even when independently checked with a calculator. Record the calculation and checking method, not a fabricated hardware observation.

The lesson stays at the level of classical dense multiplication, simple floating-point intuition and conceptual data movement. Formal matrix theory, gradients, GEMM library interfaces, kernel coding and detailed optimization belong to later studies.

## 2. Scalars, vectors, matrices and shapes

### 2.1 From one value to a rectangular collection

A **scalar** is one value, for example 5. A **vector** is an ordered collection of values, for example [2, 4, 6]. A **matrix** organizes values into rows (horizontal) and columns (vertical). For this lesson all entries are ordinary real numbers, represented by small integers for easy calculation.

Suppose two fictional products have three measurements each: number of units sold, returned and held in stock. A table could store these as a matrix:

```text
                 Sold  Returned  Stock
Product 1          5       1       8
Product 2          7       2       4
```

The numerical matrix is:

\[
A=\begin{bmatrix}5&1&8\\7&2&4\end{bmatrix}
\]

The words identifying the rows and columns are contextual labels, not numerical elements of A. A matrix has a fixed number of columns in every row. A list of rows with different lengths is not an ordinary rectangular matrix.

### 2.2 Shape and indexing

The **shape** of a matrix is its number of rows followed by its number of columns. A has shape 2 × 3. It has 2 × 3 = 6 elements. Its second row is [7, 2, 4]. Its third column, written vertically, contains 8 and 4.

```text
             Column 1   Column 2   Column 3
Row 1           5          1          8
Row 2           7          2          4
                          ↑
                       A[2,2]
```

In this lesson, mathematical indices start at 1. A[2,2] = 2. A[1,3] = 8. Many programming languages use indices starting at 0, in which case the same entries would be addressed by [1,1] and [0,2]. This is a difference in naming positions, not a difference in the matrix. No programming is necessary here.

| Shape | Meaning | Elements |
|---|---|---:|
| 1 × 1 | One-entry matrix | 1 |
| 1 × 4 | Row matrix | 4 |
| 4 × 1 | Column matrix | 4 |
| 2 × 3 | Two rows, three columns | 6 |
| 3 × 3 | Square matrix | 9 |

A 1 × 1 matrix contains one scalar value but retains matrix shape; a row and column matrix have different orientations even if they contain identical numbers. Shape alone does not determine values or what those values mean.

### 2.3 Tensors and memory representation: intuition only

In AI software, a tensor commonly represents a multidimensional numerical array. A scalar has zero axes, a vector has one, and a matrix has two. A three-axis tensor might organize 4 images, each with 2 rows and 3 columns, as shape (4, 2, 3), containing 24 values in total. Real image tensors often also have a channel axis. The exact order of axes depends on the software contract. Here, rank means number of axes, not the linear algebra concept of matrix rank.

A matrix drawn on paper is a logical structure. Memory stores numerical representations at addresses. Software associates the data with shape, element type and a layout that determines where an entry is stored. For example, a 2 × 3 matrix with entries 1 through 6 may be arranged in row-major order [1, 2, 3, 4, 5, 6] or column-major order [1, 4, 2, 5, 3, 6]. Both can represent the same matrix if interpreted correctly. Not every tensor is physically contiguous; views and padding may change the mapping. Do not confuse the arrangement of entries on paper with the layout of physical GPU lanes.

### 2.4 Basic operations that are not matrix multiplication

Addition between equal-shaped matrices combines corresponding entries. Multiplication by a scalar scales every entry. Elementwise multiplication multiplies corresponding entries. For ordinary matrix multiplication, the output is formed by sums of products across rows and columns instead.

For A = [[1,2],[3,4]] and B = [[5,6],[7,8]]:

- A + B = [[6,8],[10,12]].
- 2A = [[2,4],[6,8]].
- Elementwise A times B = [[5,12],[21,32]].
- Matrix product AB = [[19,22],[43,50]], as we will calculate in section 4.

The last operation is not a shortcut for multiplying values in matching positions. Learning to recognize this distinction prevents many later tensor-programming errors.

## 3. Dot products: one output from several pairs

### 3.1 Start with two numbers in each input

A dot product of two equal-length real vectors multiplies corresponding values and adds the products. Take [2, 3] and [4, 5].

| Position | First value | Second value | Product |
|---|---:|---:|---:|
| 1 | 2 | 4 | 8 |
| 2 | 3 | 5 | 15 |
| Sum | | | 23 |

\[
[2,3]\cdot[4,5]=2\times4+3\times5=8+15=23
\]

Two multiplications and one addition are sufficient for this textbook expression. The result is a scalar. A 1 × 2 row matrix multiplied by a 2 × 1 column matrix uses the same arithmetic but yields a 1 × 1 matrix.

### 3.2 Meaningful example: weighted combinations

Suppose a small fictional order contains 3 notebooks and 2 pens, at unit prices ₹20 and ₹5. The order total is:

\[
3\times20+2\times5=60+10=70\text{ rupees}
\]

The vector of quantities [3,2] and the vector of prices [20,5] produce one total. This is a useful intuition for weighted combinations of inputs, including neural-network computations. The numeric values are synthetic, not a real price list.

A second example includes a negative number:

\[
[2,-1,3]\cdot[4,5,2]=8-5+6=9
\]

Dot products need not be positive. Zero values contribute zero to the exact mathematical sum. A dense implementation may still execute arithmetic involving those zeros; counting nonzero terms is not automatically a description of hardware operations.

### 3.3 General dot-product notation

For two vectors each containing K entries, where K is a positive integer, write:

\[
s=\sum_{k=1}^{K}a_k b_k
\]

The symbol Σ (sigma) means add the terms listed by the index k. If K = 3, this is simply a₁b₁ + a₂b₂ + a₃b₃. The lowercase k identifies the current position; uppercase K is the total number of positions.

A dot product of vectors of different lengths is not defined by this rule. Padding, truncation and other transformations are separate decisions that must have a valid reason. Do not silently invent missing data to make shapes match.

### 3.4 The arithmetic data path

```text
Pair 1: a1, b1       Pair 2: a2, b2
       |                    |
       v                    v
   p1 = a1*b1           p2 = a2*b2
       |                    |
       +--------+-----------+
                v
          ADD (p1 + p2)
                |
              result
```

The products can be computed independently, then combined. A sum has dependencies: the final answer requires all contributing products. Hardware may use a running accumulator or a tree of partial sums. Different arrangements can matter for finite-precision arithmetic, even when the exact mathematical answer is unchanged.

## 4. Matrix multiplication, step by step

### 4.1 The central rule: row times column

To compute output entry C[i,j] of C = AB, select row i of A and column j of B. Multiply their corresponding values and sum them. Repeat for every output cell. The matrices need not be square, but the number of columns in A must equal the number of rows in B.

### 4.2 Roadmap worked example: two 2 × 2 matrices

\[
A=\begin{bmatrix}1&2\\3&4\end{bmatrix},\qquad
B=\begin{bmatrix}5&6\\7&8\end{bmatrix}
\]

Both have shape 2 × 2. The output also has two rows and two columns.

```text
A (rows)            B (columns)       C (output)
[ 1  2 ] row 1      [ 5  6 ]           [ c11 c12 ]
[ 3  4 ] row 2      [ 7  8 ]           [ c21 c22 ]
                      ↑  ↑
                    col1 col2

c11: row 1 × column 1
c12: row 1 × column 2
c21: row 2 × column 1
c22: row 2 × column 2
```

Calculate one cell at a time:

\[
\begin{aligned}
C_{11}&=1\times5+2\times7=5+14=19\\
C_{12}&=1\times6+2\times8=6+16=22\\
C_{21}&=3\times5+4\times7=15+28=43\\
C_{22}&=3\times6+4\times8=18+32=50
\end{aligned}
\]

Place the results in their corresponding locations:

\[
\boxed{C=\begin{bmatrix}19&22\\43&50\end{bmatrix}}
\]

| Output entry | Selected row | Selected column | Products | Sum |
|---|---|---|---|---:|
| C[1,1] | [1,2] | [5,7] | 5,14 | 19 |
| C[1,2] | [1,2] | [6,8] | 6,16 | 22 |
| C[2,1] | [3,4] | [5,7] | 15,28 | 43 |
| C[2,2] | [3,4] | [6,8] | 18,32 | 50 |

Notice two reuse opportunities. A's first row is needed for both C[1,1] and C[1,2]. B's first column is needed for C[1,1] and C[2,1]. The output cells do not need one another's completed results.

### 4.3 Rectangular matrices: 2 × 3 times 3 × 4

\[
A=\begin{bmatrix}1&2&0\\3&1&2\end{bmatrix},\qquad
B=\begin{bmatrix}1&2&3&4\\2&0&1&3\\1&1&0&2\end{bmatrix}
\]

The inner dimensions match (3 and 3). There are two rows from A and four columns from B, so C has shape 2 × 4. Each cell combines three pairs.

| Entry | Calculation | Result |
|---|---|---:|
| C[1,1] | 1×1 + 2×2 + 0×1 | 5 |
| C[1,2] | 1×2 + 2×0 + 0×1 | 2 |
| C[1,3] | 1×3 + 2×1 + 0×0 | 5 |
| C[1,4] | 1×4 + 2×3 + 0×2 | 10 |
| C[2,1] | 3×1 + 1×2 + 2×1 | 7 |
| C[2,2] | 3×2 + 1×0 + 2×1 | 8 |
| C[2,3] | 3×3 + 1×1 + 2×0 | 10 |
| C[2,4] | 3×4 + 1×3 + 2×2 | 19 |

\[
C=\begin{bmatrix}5&2&5&10\\7&8&10&19\end{bmatrix}
\]

There are eight output cells, each requiring three products and two additions in the textbook dense expression. That gives 24 multiplications and 16 additions. The dense count includes zero-valued products; a particular algorithm might exploit zeros, but this calculation makes no such assumption.

### 4.4 Why multiplication order matters

For the square matrices in section 4.2, reversing the order gives:

\[
BA=\begin{bmatrix}23&34\\31&46\end{bmatrix}\ne AB
\]

For rectangular matrices in section 4.3, BA is not even defined: B has four columns, but A has two rows. Always identify operand order and shape. Transposing a matrix swaps its rows and columns; that can be meaningful in some algorithms, but it changes the mathematical operation and must not be applied merely to suppress a shape error.

### 4.5 Check your answer without repeating everything

First check the output shape and trace one selected row-column pair. A second method is to combine scaled columns of A. For example, the first column of AB in section 4.2 is five times A's first column plus seven times A's second column:

\[
5\begin{bmatrix}1\\3\end{bmatrix}+7\begin{bmatrix}2\\4\end{bmatrix}=\begin{bmatrix}19\\43\end{bmatrix}
\]

This confirms two entries independently of writing separate row dot products. If all entries of both inputs are nonnegative, all entries of the exact product must be nonnegative. This is a useful sanity check, not proof of every entry's correctness.

## 5. Shape compatibility and computational structure

### 5.1 The M, K, N convention

For positive dimensions, use the following convention throughout the lesson:

\[
\underbrace{A}_{M\times K}\;\underbrace{B}_{K\times N}=\underbrace{C}_{M\times N}
\]

```text
A shape:       M × K
                   ↕  same inner dimension
B shape:       K × N
               ↓   ↓
Output shape:  M × N
```

M determines the number of output rows. N determines the number of output columns. K determines the number of pairs combined in each output cell. It is often called the reduction dimension because its K contributions are reduced to one result. There are MN output cells.

| A shape | B shape | Valid? | Output shape | K |
|---|---|---|---|---:|
| 2 × 3 | 3 × 4 | Yes | 2 × 4 | 3 |
| 3 × 2 | 2 × 1 | Yes | 3 × 1 | 2 |
| 1 × 4 | 4 × 1 | Yes | 1 × 1 | 4 |
| 4 × 1 | 1 × 4 | Yes | 4 × 4 | 1 |
| 2 × 3 | 2 × 3 | No | Undefined | — |
| 8 × 16 | 16 × 32 | Yes | 8 × 32 | 16 |

The first row of A must not be paired with the first row of B just because both are drawn horizontally. Select a row of the first operand and a column of the second.

### 5.2 General arithmetic formula

\[
C_{ij}=\sum_{k=1}^{K}A_{ik}B_{kj},\qquad 1\le i\le M,\quad 1\le j\le N
\]

Read this as: for every output row i and output column j, multiply the corresponding entries at each inner position k and add them together. The formula is a compact description of what you did manually. It does not specify an implementation, instruction schedule, or physical memory layout.

### 5.3 Special cases worth recognizing

If K = 1, each output entry is just one product. For A = [[2],[3]] and B = [[4,5]], C = [[8,10],[12,15]]. The result is a 2 × 2 matrix even though no additions are required in each textbook cell. If M = N = 1 and K = 3, C is a 1 × 1 matrix from three products and two additions. These cases show why the number of output cells and the number of contributions per cell are separate.

A matrix-vector calculation can be represented as matrix multiplication where one operand has one row or column. Batched matrix multiplication performs separate matrix products over one or more batch axes; the details of batch shape and broadcasting differ by software API and are deferred. Do not multiply the batch dimension into K unless that is the intended mathematical operation.

## 6. Multiply-accumulate (MAC) and fused multiply-add (FMA)

### 6.1 A running sum

A multiply-accumulate operation takes two values, multiplies them, and accumulates their product into a running total s:

\[
s_{new}=s_{old}+a\times b
\]

Think of a calculator that keeps a running total. Initialize the total to zero, process each pair and keep the updated value. For C[1,1] of section 4.2:

| Step | Input pair | Product | Old sum | New sum |
|---|---|---:|---:|---:|
| Initialization | — | — | — | 0 |
| 1 | 1,5 | 5 | 0 | 5 |
| 2 | 2,7 | 14 | 5 | 19 |

The zero-initialized MAC description contains two multiply-add updates. The textbook expression 5 + 14 needs just one addition after computing the products. Both yield the same exact arithmetic answer. The difference is in the operation-counting convention, not an extra mathematical contribution.

For another example, take [2,3,4] and [5,6,7]:

| k | Product | Accumulator after step |
|---|---:|---:|
| 1 | 10 | 10 |
| 2 | 18 | 28 |
| 3 | 28 | 56 |

The result is 56. If an existing accumulator started at 7 rather than zero, the result would be 63. That operation is an accumulation into a previous value, not a pure dot product of the inputs alone.

### 6.2 Conceptual hardware data path

```text
     operand a        operand b
         |                |
         +-------+--------+
                 v
          multiply product
                 |
                 v       old accumulator
             addition <----------+
                 |                |
                 v                |
          new accumulator --------+
                 |
           final output after K contributions
```

Registers can hold operands and intermediate accumulators when allocated by the implementation. Execution hardware performs the arithmetic and forwards the result. The diagram expresses the mathematical data dependency; it is not a literal pipeline layout. Some hardware has fused arithmetic circuits, some executes separate operations, and some specialized matrix units process many related contributions together.

### 6.3 MAC versus FMA

MAC is a broad description of multiplying and accumulating; it does not guarantee a particular instruction, number format or rounding behavior. Integer MACs, separate floating-point multiplication/addition and fused floating-point operations can all implement multiply-accumulate work.

A **floating-point fused multiply-add (FMA)** computes a × b + c with one final rounding of the exact product-plus-sum under its supported floating-point semantics, rather than rounding the product and then rounding the sum separately. For ordinary finite operands this can avoid loss of information caused by intermediate product rounding. It is not a guarantee of an exact final result or of error-free accumulation across many terms.

Use the following artificial decimal arithmetic model to understand the distinction. Suppose the arithmetic stores two significant decimal digits, rounds to nearest, and can represent the displayed exponents. All operands are exactly representable in this toy model. Choose a = 1.1, b = 1.1 and c = -1.2.

| Stage | Separate multiplication and addition | Fused calculation |
|---|---|---|
| Exact product | 1.21 | 1.21 internally |
| Intermediate rounded product | 1.2 | No separate rounding |
| Add c | 1.2 - 1.2 = 0 | 1.21 - 1.2 = 0.01 |
| Final rounded result | 0 | 0.01 |

The exact mathematical expression is 0.01. The artificial separate path loses the 0.01 before the addition; the fused path preserves it here. This example is not a prediction of any actual FP16, FP32 or GPU result. The detailed binary numerical formats and rounding behavior belong to lesson 10.

Actual floating-point results also depend on input representation, rounding mode, accumulation order, numerical type and hardware/software behavior. For example, if a value was rounded while being stored in memory, a later FMA cannot restore the information that was already lost. An FMA can be one floating-point instruction while accounting for two floating-point operations under the usual FLOP convention.

### 6.4 The importance of accumulation precision

A dot product may combine hundreds or thousands of terms. The accumulator may need more range or precision than the stored inputs. Narrow inputs can be useful for bandwidth and memory capacity, while wider accumulation can help preserve sums. For example, even if two unsigned input values 200 and 2 fit in an 8-bit unsigned field (0–255), their product 400 does not. This is an integer illustration of representation limits, not a description of a particular GPU instruction or quantization scheme.

Do not assume all arithmetic units use the same input and accumulator formats. Do not assume that a numerical format is suitable for every workload just because hardware supports it. The hardware and software precision contract, and the resulting numerical quality, matter.

## 7. Counting operations correctly

### 7.1 Count textbook arithmetic first

In a classical dense matrix product, using positive dimensions M, K and N and evaluating each cell as a sum of K products, one output cell needs K multiplications and K-1 additions. There are MN cells. Therefore:

\[
\begin{aligned}
\text{Multiplications}&=MKN\\
\text{Additions}&=MN(K-1)\\
\text{Total textbook arithmetic}&=MN(2K-1)
\end{aligned}
\]

These counts describe the direct mathematical evaluation with no initial addition to an existing output. They are not minimum counts for every possible algorithm and do not account for shortcuts, transformations, sparsity or additional operations. When the values are floating-point, the counts describe floating-point arithmetic operations; for hand-worked integer examples, they are arithmetic counts that illustrate the corresponding floating-point workload convention.

### 7.2 Conventional MAC-based workload count

A classical running-accumulator implementation initialized to zero describes K multiply-accumulate updates per output cell. Using one MAC per pair and counting multiply plus add as two operations:

\[
\begin{aligned}
\text{Conventional MAC count}&=MKN\\
\text{Conventional dense floating-point workload}&=2MKN\ \text{FLOPs}
\end{aligned}
\]

The 2MKN expression is the commonly used nominal work estimate for real dense matmul. It is exact for the stated arithmetic-accounting convention, and an approximation to the textbook pure-product count. It differs from the textbook count by MN (one initial add per output). For large K the relative difference compared with the convention is 1/(2K). For K = 1 the distinction is substantial: 2MKN counts two operations per cell, while the textbook pure product uses only one. Never claim that the 2MKN count is the exact number of machine instructions.

An algorithm that updates an existing result or scales an output can have additional work. This lesson assumes unscaled C = AB, no prior C contribution, real-valued dense entries, and positive dimensions. Complex-number operations, bias additions, activations, padding, and other implementation work require separate accounting.

### 7.3 Compare several examples

| Shapes A × B | M,K,N | Output cells | Textbook multiplies | Textbook adds | Textbook total | Nominal MACs | Nominal FLOPs |
|---|---|---:|---:|---:|---:|---:|---:|
| 1×2 · 2×1 | 1,2,1 | 1 | 2 | 1 | 3 | 2 | 4 |
| 2×2 · 2×2 | 2,2,2 | 4 | 8 | 4 | 12 | 8 | 16 |
| 2×3 · 3×4 | 2,3,4 | 8 | 24 | 16 | 40 | 24 | 48 |
| 3×1 · 1×4 | 3,1,4 | 12 | 12 | 0 | 12 | 12 | 24 |
| 4×8 · 8×2 | 4,8,2 | 8 | 64 | 56 | 120 | 64 | 128 |
| 32×32 · 32×32 | 32,32,32 | 1,024 | 32,768 | 31,744 | 64,512 | 32,768 | 65,536 |

Example: for 2 × 3 multiplied by 3 × 4, M = 2, K = 3, N = 4. Multiplications = 2 × 3 × 4 = 24. Additions = 2 × 4 × (3-1) = 16. Conventional count = 2 × 24 = 48 FLOPs. The exact textbook total is 40, not 48. Neither count contradicts the other because they use different conventions.

### 7.4 FLOP, FLOP/s, MAC and instruction are different quantities

| Term | Meaning | Example |
|---|---|---|
| FLOP | One floating-point arithmetic operation under a stated convention | One ordinary floating-point addition |
| FLOPs | Plural of floating-point operations, a quantity | 48 nominal FLOPs |
| FLOP/s (often written FLOPS) | Floating-point operations per second, a rate | 1 GFLOP/s = 10⁹ FLOP/s |
| MAC | Multiply-accumulate update | s ← s + ab |
| MAC/s | Multiply-accumulate updates per second | 10⁹ MAC/s corresponds to 2×10⁹ FLOP/s only when each is a floating-point MAC counted as two |
| Instruction | An operation encoded for a processor or execution model | A scalar, vector or matrix arithmetic instruction |
| Clock cycle | A hardware timing unit | Not generally one instruction or one FLOP |

One vector or matrix instruction may represent several arithmetic operations. A scalar FMA generally contributes two FLOPs under the convention. The number of instructions, scheduling events or cycles needed for a matrix product depends on the implementation and hardware. Integer operations may be counted in operations or TOPS, but are not floating-point FLOPs. Always check numerical format and counting rules before comparing rates.

### 7.5 Scaling dimensions

For square matrices with side length S, the nominal work is 2S³. Storage for the two inputs and one output is 3S² elements if each is stored once and has the same shape. Doubling S multiplies output cell count and simple payload by four, while nominal work grows eightfold. This is one reason large dense matmul exposes substantial arithmetic work relative to the amount of unique input data. The statement concerns the classical algorithm and simple payload model, not actual memory traffic or all matrix multiplication algorithms.

Example: S = 128 gives 2 × 128³ = 4,194,304 nominal FLOPs. S = 256 gives 33,554,432 nominal FLOPs, eight times as many. Hardware throughput may differ between these sizes, so execution time does not necessarily grow by exactly eight.

## 8. Why matrix multiplication is suitable for parallel hardware

### 8.1 Parallel output cells and dependent sums

Return to the original 2 × 2 example. You can assign four independent output cells to four workers. Each worker reads a row of A and a column of B, combines K pairs and writes its own distinct cell.

```text
A and B (read-only inputs)
          |
          +----------+----------+----------+
          v          v          v          v
       Worker 1   Worker 2   Worker 3   Worker 4
       C[1,1]     C[1,2]     C[2,1]     C[2,2]
       5+14       6+16       15+28      18+32
          |          |          |          |
          v          v          v          v
           C = [ 19  22 ]
               [ 43  50 ]
```

There is no requirement that C[1,1] finish before C[2,2]. For a straightforward running-sum algorithm, however, each cell has an accumulator dependency from one update to the next. Parallelizing portions of that sum is possible using partial sums and a reduction, but requires a correct combination step. Two workers updating the same output without coordination could produce an incorrect result. Parallelism is useful only when correctness is preserved.

### 8.2 A conceptual schedule (SIM)

Assume four output cells and two MAC updates per cell. Pretend one worker can perform one update per abstract time slot; four workers can perform four independent updates in the same slot. Ignore loads, stores, startup, clocks, synchronization and hardware limits.

| Abstract slot | One-worker model | Four-worker model |
|---|---|---|
| 1 | C11, k1 | C11, C12, C21, C22, each k1 |
| 2 | C11, k2 | C11, C12, C21, C22, each k2 |
| 3–4 | C12, k1–k2 | Finished |
| 5–6 | C21, k1–k2 | Finished |
| 7–8 | C22, k1–k2 | Finished |

The work remains eight MAC updates. This idealized schedule changes the number of abstract slots from eight to two, a modeled ratio of 4. It does not show actual GPU cycles or a fourfold measured speedup. For larger matrices, hardware may schedule many logical tasks in waves, and optimized implementations may assign multiple outputs to each worker or cooperate across workers. CPU cores and vector units can also exploit matmul parallelism.

### 8.3 Hardware mapping: from logical work to execution

```text
Application requests matrix operation
                  |
                  v
Compute software selects supported execution path
                  |
                  v
Inputs available in accessible memory
                  |
                  v
Logical work mapped to groups of GPU execution resources
                  |
                  v
Arithmetic operations + local accumulators + data reuse
                  |
                  v
Output stored and completion established before use
```

This is the conceptual path for a GPU-assisted operation, not the only possible implementation. Lessons 04–05 introduced SM/CU scheduling, registers and shared memory. Those resources support this kind of work. Lesson 09 will explain why specialized matrix units can be attractive for dense operations; lesson 12 will explain kernels and thread grids. There is no requirement for one physical core per output cell. Even if a model has millions of output cells, the processor can reuse a smaller set of physical resources over time.

### 8.4 Data reuse: the same inputs contribute to many outputs

A[i,k] contributes to N output columns in row i. B[k,j] contributes to M output rows in column j. This pattern creates reuse opportunities. Suppose all inputs in section 4.2 are represented by four-byte values. Count the number of logical scalar input references in an illustrative algorithm that fetches both operands anew for every product:

- Four output cells × two products × two operands = 16 input reads.
- Unique input entries: four in A + four in B = 8 values.
- Naive logical input payload: 16 × 4 = 64 bytes.
- Ideal one-time input staging for the whole example: 8 × 4 = 32 bytes read from the chosen source layer.
- Four output values written once: 16 bytes in either model.

The naive model totals 80 logical bytes including output writes. The ideal staged model totals 48 logical bytes at the chosen source-layer boundary, excluding any internal staging traffic. Both perform the same nominal 16 FLOPs. The ratio of input reads is 2×, not a guaranteed runtime speedup. Cache hits, broadcast, memory transactions, alignment, synchronization, local reads and stores may all affect actual traffic and time.

### 8.5 Tiling intuition: work on manageable pieces

For a large matrix, all data may not fit in registers or on-chip shared storage. A **tile** is a small rectangular portion. An implementation can load a useful portion of each input, perform many operations with those values, accumulate partial results, and move to the next portion along K.

For example, split K = 4 into two chunks of length two for one dot product:

\[
[1,2,3,4]\cdot[5,6,7,8]=(1\times5+2\times6)+(3\times7+4\times8)=17+53=70
\]

```text
K dimension:       k1 k2 | k3 k4
A row:              1  2 |  3  4
B column:           5  6 |  7  8
Partial sum:          17 |   53
                         v
                   final sum = 70
```

The same principle applies to a tile of output cells. For a 2 × 2 output tile and K-chunk size 2, four A values and four B values are needed for that chunk. Each can be reused across the output tile. When another chunk arrives, it contributes to the same output accumulators. On real hardware, data must be made visible before consumption; the final write must wait for all contributions. Tile dimensions, cache policies, padding, and scheduling depend on architecture and software. This is a dataflow illustration, not instructions to implement or tune a kernel.

### 8.6 Why reuse does not automatically mean speed

The benefit of staging is limited by capacity, data movement, dependencies and coordination costs. If a cache already serves most repeated accesses, explicit staging might add little benefit. If an input is used once, staging it could simply add overhead. If a tile consumes excessive register or shared memory resources, fewer groups may be resident (lesson 04). Regular dense work is often favorable, but it is not the only workload suitable for accelerators and does not guarantee a GPU is faster than a CPU for every size.

## 9. Memory payload, throughput and performance interpretation

### 9.1 Estimate storage without allocating memory

Let b be the number of bytes stored per numerical value, with the same type for both inputs and output. Assume all three dense matrices coexist, each stored once with no extra padding, metadata or workspace.

\[
P_A=MKb,\quad P_B=KNb,\quad P_C=MNb
\]

\[
P_{total}=b(MK+KN+MN)\ \text{bytes}
\]

For M=2, K=3, N=4, and b=4 bytes, A needs 24 bytes, B needs 48 bytes and C needs 32 bytes. The simple payload total is 104 bytes. This is not a measurement of an array object, GPU allocation or process. If element types differ, compute each payload with its own byte width. Actual memory use may include allocator overhead, layout padding, intermediate tensors, temporary workspace, duplicate buffers or other runtime state.

For M=128, K=256, N=64, b=4:

| Matrix | Elements | Payload |
|---|---:|---:|
| A | 32,768 | 131,072 bytes = 128 KiB |
| B | 16,384 | 65,536 bytes = 64 KiB |
| C | 8,192 | 32,768 bytes = 32 KiB |
| Total | 57,344 | 229,376 bytes = 224 KiB |

Here 1 KiB = 1,024 bytes. The corresponding decimal quantity is 0.229376 MB. Do not confuse a storage quantity with a bandwidth rate. Do not actually allocate memory to verify the formula.

### 9.2 Operation rate versus time

Given a defined workload count W and an elapsed time t in seconds, the convention-based operation rate is W/t. Conversely, if an assumed achievable rate R is applicable to that workload, estimated arithmetic duration is W/R. A theoretical peak rate gives an optimistic lower bound for the corresponding nominal work only under matching assumptions; it does not predict actual latency. Use the same arithmetic convention, numerical format, workload and timing boundary.

For the M=128, K=256, N=64 example, nominal W = 2 × 128 × 256 × 64 = 4,194,304 FLOPs. Assume an illustrative device computation time of 0.2 ms = 0.0002 s. The implied rate is 20,971,520,000 FLOP/s, approximately 20.97 GFLOP/s. If instead the entire operation takes 0.8 ms including transfers and submission, the end-to-end rate for the same nominal work is approximately 5.24 GFLOP/s. Both are SIM; neither is a device measurement.

If a device hypothetically sustains 100 GFLOP/s for this exact calculation, the arithmetic-only estimate is 0.04194304 ms. That calculation alone does not establish that the device can sustain the assumed rate, that all required memory fits or that additional overhead is zero.

### 9.3 Arithmetic per byte: reuse awareness

The ratio of arithmetic operations to bytes moved across a stated memory boundary is often called arithmetic intensity. At this stage, use it only to reason about data reuse. Do not attempt detailed performance modeling; module 17 will cover that.

For the 2 × 2 example of section 8.4, the nominal work is 16 FLOPs. The simplified naive source-layer payload is 80 bytes, giving 0.2 FLOP/byte. The ideal staged source-layer payload is 48 bytes, giving about 0.333 FLOP/byte. The arithmetic count is unchanged; the assumed traffic changes. Neither ratio establishes actual device-level intensity because traffic at that boundary has not been measured.

For square matrices of side length S and four-byte entries, the idealized one-read-per-input and one-write-per-output traffic across a selected boundary is 12S² bytes, yielding 2S³/(12S²) = S/6 nominal FLOP/byte. This is a simplified traffic scenario, not a promise that arbitrarily large matrices can be loaded once from DRAM. The actual memory hierarchy may require repeated loading of tiles.

### 9.4 End-to-end overhead and fair comparison

Consider a hypothetical workload on a discrete GPU. CPU-only execution takes 12 ms. GPU computation alone takes 2 ms, but dispatch and transfers take another 3 ms with no overlap. GPU-assisted total is 5 ms. Compute-only comparison 12/2 = 6× compares the entire CPU baseline with a narrower GPU timing boundary; label it explicitly. The matched end-to-end comparison is 12/5 = 2.4×. If the workload were smaller and CPU-only time 1 ms while GPU-assisted total 3 ms, the CPU would be faster in that different scenario.

Performance depends on matrix shape, storage layout, memory bandwidth, supported precision, software implementation, device occupancy, batching, input residency and communication. A large K gives more arithmetic per cell; a large M or N creates more output cells. Neither automatically implies the GPU is fully utilized. Compare like with like; peak numbers alone do not justify hardware selection.

## 10. Applications, engineering trade-offs and safe troubleshooting

### 10.1 Neural-network layers: weighted combinations

A neural layer can transform several numerical input features into several output values. A **weight** is a numerical coefficient that influences how an input contributes to an output. At this stage treat weights as supplied numbers. Learning the weights through training belongs to the ML curriculum.

Imagine two fictional records, each represented by three numerical features. Suppose the supplied weights form a 3 × 2 matrix:

\[
X=\begin{bmatrix}1&2&3\\2&0&1\end{bmatrix},\quad
W=\begin{bmatrix}2&1\\1&0\\0&3\end{bmatrix}
\]

\[
Y=XW=\begin{bmatrix}4&10\\4&5\end{bmatrix}
\]

The two input rows become two output rows, each with two values. Each output column uses a different weight column. This example represents the matrix multiplication component of a layer, not an entire trained neural network. Real layers may also include bias, nonlinear transformations, normalization and other operations. These additional operations need their own arithmetic and memory accounting.

If the number of records rises from 2 to 8 with the same weights, the input shape becomes 8 × 3, and the output becomes 8 × 2. The nominal multiplication workload increases from 24 to 96 FLOPs, while the weight matrix remains six entries. This explains the opportunity to reuse weights across a batch, not a guarantee that latency or cost scales in a particular way.

### 10.2 Attention and similarity: future intuition

A language model can represent tokens using vectors. Dot products can express how two vectors align, though the exact interpretation depends on how the vectors are constructed. Attention mechanisms include matrix products for projections and score calculations. Suppose two query vectors and three key vectors each have four features. A score table formed by taking every query-key dot product has shape 2 × 3. Conceptually, the query matrix has shape 2 × 4 and the transposed key matrix shape 4 × 3, giving K=4. There are six scores and 24 products, or 48 nominal FLOPs. This is only the score multiplication component, not the entire attention operation; scaling, masking, normalization and other calculations belong later.

Recommendation systems may similarly compare a user's representation with many item representations. A raw dot product is not always an appropriate similarity score; some methods normalize vectors or use other scoring functions. Scientific computing also uses matrix operations for numerical models and simulations. Not every tensor operation is matrix multiplication: elementwise activation, reduction, indexing and data movement are different kinds of work.

### 10.3 Engineering trade-offs

| Consideration | Why it matters | Evidence or question before a decision |
|---|---|---|
| Small versus large workload | Startup and copies may dominate small work; larger work may expose more parallelism. | Matched end-to-end timing at the relevant shapes. |
| Storage and accumulation precision | Smaller storage can reduce payload; error or unsupported formats may undermine results. | Exact software/hardware types and numerical quality checks. |
| Reuse versus staging cost | Repeated inputs can be retained closer to arithmetic units, but staging consumes resources. | Actual memory traffic and resource use in a later controlled test. |
| Batch size | Reuses weights and exposes parallel work, but can increase memory and waiting time. | Latency objective, capacity budget and throughput. |
| Layout | Shapes alone do not determine contiguity or access efficiency. | Actual layout, strides, implementation and hardware behavior. |
| Accelerator specialization | Matrix units may speed supported dense operations; other work may require different units. | Supported format, shape, operation and implementation. |
| Energy and cost | Shorter computation is not necessarily cheaper overall. | Measured end-to-end time, allocation duration, power and billing boundary. |

Do not make purchasing or cloud deployment decisions from a toy matrix product or theoretical FLOP count. The current module teaches how to ask meaningful questions and build transparent estimates. It does not certify accelerator selection or optimization expertise.

### 10.4 Evidence-based troubleshooting

Use a paper trace first; you do not need to produce a real failure. Separate the observed symptom (or synthetic given evidence) from a possible cause. Do not modify drivers, memory settings, or execute a large workload to validate an assumption.

| Symptom or given evidence (SIM) | Possible explanation | Safe next check |
|---|---|---|
| 2×3 input times 2×4 weights | Inner dimensions differ. | Write shapes and check intended feature count; do not silently transpose. |
| Correct output shape but wrong values | Row/column indexing, arithmetic or layout interpretation error. | Recalculate one cell by hand and compare against the expected operand pair. |
| Correct products but incorrect accumulated total | Missing term, wrong initial sum or wrong index. | Trace the accumulator step by step; verify reset per output. |
| Matrix product equals elementwise product in notes | Wrong operation selected. | Write the row-column rule and compare a small counterexample. |
| Small floating-point differences | Rounding, accumulation order or type difference may contribute. | Compare mathematical reference, expected tolerances and actual precision contract later. Do not infer hardware damage. |
| High nominal FLOP count but slow response | Memory, dispatch, layout or compute bottleneck are possible. | Separate timing boundaries and list missing measurements. |
| Planning payload exceeds allowed capacity | The proposed workload cannot fit the simplified budget. | Reject the plan without allocation; revise shape or design and account for quality needs. |

A plausible hypothesis is not a verified root cause. A valid shape proves only shape compatibility for the mathematical operation, not runtime support, valid input semantics, or available memory. Write down UNKNOWN wherever evidence is missing.

## 11. Guided practical activity — Matrix computation on paper

**Purpose:** Build a complete trace from mathematical shape to independent output cells, MAC updates, arithmetic counts and memory payload. This is a lesson-level activity, not the later guided laboratory or assessed project.

**Tools:** Paper or a trusted plain-text editor and ordinary calculator. No installation, shell commands, GPU access or paid services. Use only the supplied synthetic values. Stop if a calculation requires resources beyond the safe plan; the complete exercise is feasible on paper.

### Step 1 — Check readiness and predict the output

Use the following fixture, different from the roadmap's first worked product:

```text
A = [ 1  0  2 ]       B = [ 3  1 ]
    [ 2  1  1 ]           [ 2  4 ]
                           [ 1  2 ]
```

Write A shape 2 × 3 and B shape 3 × 2. M=2, K=3, N=2. The output shape is 2 × 2. Draw four blank output cells. If the shapes did not agree, stop the computation and record the reason.

### Step 2 — Compute all output cells by the row-column rule

| Cell | Products | Running sum after each step | Result |
|---|---|---|---:|
| C11 | 3,0,2 | 3,3,5 | 5 |
| C12 | 1,0,4 | 1,1,5 | 5 |
| C21 | 6,2,1 | 6,8,9 | 9 |
| C22 | 2,4,2 | 2,6,8 | 8 |

Expected C = [[5,5],[9,8]]. Independently verify the second column by multiplying A's first column by 1, second column by 4 and third column by 2, then summing: [1,2] + [0,4] + [4,2] = [5,8].

### Step 3 — Count the work using both conventions

Four cells × three products = 12 multiplications. Four cells × two additions = 8 textbook additions. Total textbook arithmetic = 20. Nominal MACs = 12; conventional workload for real floating-point values = 24 FLOPs. The inputs here are integer teaching values; the FLOP convention describes their hypothetical floating-point counterpart, not executed floating-point operations.

### Step 4 — Draw logical parallelism and dependency

Assign four paper workers, one per output cell. Each reads the needed row and column and advances through k=1,2,3. Explain why the worker for C11 does not depend on C22. Explain why its own running sum depends on the previous update. Do not infer four GPU cores or a three-clock-cycle runtime. Draw arrows from A's first row to the two consumers C11 and C12, and from B's first column to C11 and C21.

### Step 5 — Estimate memory payload and reuse

Assume four bytes per value. A contains 6 values and B contains 6 values; C contains 4. Combined simple payload = (6+6+4)×4 = 64 bytes. The naive input-reference model uses 2×12 = 24 input reads, 96 bytes of logical input payload; including four output stores yields 112 bytes. Ideal one-time staging at the selected source boundary uses 12 input reads, 48 bytes, plus 16 output bytes = 64 bytes. The ideal input-read ratio is 2×. Write at least three reasons that this ratio is not a measured speedup.

### Step 6 — Assess an incorrect proposal safely

A synthetic workload plan claims an input pair of shape 8×4 and 5×2 is valid because both contain even numbers of elements or rows. Reject the plan: inner dimensions 4 and 5 differ. Do not fill or transpose values without a semantic justification. A second claim says the previous 24 nominal FLOPs were 24 observed GPU instructions. Reject that claim; no GPU instructions or timings were observed.

### Step 7 — Save sanitized evidence

Record the date, lesson path, fixture identifier (for example L08-GUIDED), original calculation, independent check, diagram, assumptions, evidence class SIM, any corrections and mastery result in `learning-notes.md`. Use your own explanation rather than copying this section. Record no device measurement as UNKNOWN or not performed. No resource cleanup is necessary because no GPU or cloud resources were created.

**Guided exit check:** Explain output shape, correctly compute a different cell without notes, reproduce both counting conventions, and identify a reuse opportunity without claiming observed performance. Remediate errors before independent practice.

## 12. Independent practice — answer before viewing section 13

All numerical inputs and performance assumptions below are SIM. Use paper, calculator and your own diagrams. Keep the first attempt separate from corrected answers. Show calculations and units.

1. For A=[[3,5,7],[2,4,6]], give its shape, element count, A[2,3] and first column using 1-based indices.
2. Compute [3,2] · [4,7]. Give the number of multiplications and textbook additions.
3. Compute [2,-3,1] · [5,2,4] and trace a zero-initialized accumulator.
4. Give the shape of a tensor that stores 5 batches, each with 3 records and 2 values per record. Count its elements. State why shape is not the physical layout.
5. Multiply [[1,2],[3,4]] by [[5,6],[7,8]]. Give each row-column calculation and the output.
6. For the matrices in question 5, compute the elementwise product and explain the difference.
7. Multiply [[2,1],[0,3]] by [[1,4],[2,5]] (roadmap mastery fixture). Give both textbook and nominal workload counts.
8. Independently multiply [[1,3],[2,0]] by [[2,1],[4,5]] (learning-journal fixture). Give both counting conventions.
9. For each pair, determine whether multiplication is valid and give the output shape: (a) 5×3 and 3×2; (b) 2×4 and 3×2; (c) 1×5 and 5×1; (d) 5×1 and 1×5.
10. For M=3, K=4, N=2, find output cells, multiplications, additions, textbook total, nominal MACs and nominal FLOPs.
11. For M=4, K=1, N=3, calculate both textbook and nominal counts. Explain why they differ so much.
12. Start an accumulator at 10 and apply three multiply-accumulate updates with pairs (2,3), (4,5), (-1,2). Calculate each updated sum. Is the result a pure dot product?
13. Explain MAC versus FMA. Does one FMA instruction count as one or two FLOPs by the common convention? Can FMA restore input information lost during earlier rounding?
14. A hypothetical real dense multiplication has shapes 64×128 and 128×32. Compute nominal work and the simple combined payload at 4 bytes/value. Report bytes and KiB.
15. With the same workload in question 14, assume a device-only duration of 0.5 ms and a total duration of 2 ms. Compute both nominal rates in GFLOP/s. Are these measured rates?
16. A 3×2 matrix times 2×4 creates how many output cells? How many times does each A entry contribute? Each B entry? Draw a data-reuse diagram for one row and one column.
17. For M=3, K=2, N=4, assume four-byte values and a naive two-read-per-product model. Compute logical input reads and input bytes, ideal one-time input staging reads and bytes, and total including output writes for each model. State the boundary assumption.
18. In the ideal four-worker schedule of section 8, what happens to the arithmetic count when independent cells run in parallel? Explain the difference between a mathematical dependency and a physical hardware schedule.
19. A fictional neural layer consumes 16 records with 8 features and produces 4 outputs per record. Specify input, weight and output shapes. Calculate nominal FLOPs, and explain why increasing the batch may affect both throughput and latency.
20. A colleague claims a GPU with twice the advertised floating-point rate must finish every matrix multiplication twice as fast. Explain at least four missing conditions or evidence categories. Propose a non-disruptive next step, and distinguish SPEC, SIM, EST, OBS and UNKNOWN.

## 13. Solutions, formula reference and misconception review

### 13.1 Independent solutions

1. Shape 2×3, six elements, A[2,3]=6, first column [3,2] vertically. Indices refer to positions; they are not values.
2. 3×4 + 2×7 = 12+14=26. Two multiplications and one textbook addition.
3. Products 10,-6,4; accumulator starts at 0, then 10,4,8. Final answer 8.
4. Shape (5,3,2); 5×3×2=30 values. Axis order is a logical contract; physical strides and layout must also be known.
5. C11=5+14=19; C12=6+16=22; C21=15+28=43; C22=18+32=50. C=[[19,22],[43,50]].
6. [[5,12],[21,32]]. Elementwise multiplication combines matching entries, whereas matmul combines all corresponding pairs from one row and one column.
7. C11=2×1+1×2=4; C12=2×4+1×5=13; C21=0×1+3×2=6; C22=0×4+3×5=15. C=[[4,13],[6,15]]. Textbook: eight multiplications, four additions, 12 total. Nominal: eight MACs, 16 FLOPs for the corresponding real dense floating-point workload.
8. C11=1×2+3×4=14; C12=1×1+3×5=16; C21=2×2+0×4=4; C22=2×1+0×5=2. C=[[14,16],[4,2]]. Counts: eight products, four textbook adds, 12 total, eight nominal MACs and 16 nominal FLOPs. This is the journal fixture; retain your own first attempt.
9. (a) valid, 5×2; (b) invalid, inner dimensions 4 and 3; (c) valid, 1×1; (d) valid, 5×5. The last two have the same input element counts but different output shapes.
10. MN=6; MKN=24 multiplications; MN(K−1)=18 additions; total 42; 24 nominal MACs and 48 nominal FLOPs.
11. Twelve outputs; 12 multiplications, zero textbook additions, 12 total. Nominal MAC count 12, nominal FLOPs 24. The nominal convention includes an add to the zero-initialized accumulator per cell; the pure textbook expression has one product and no addition.
12. 10+2×3=16; 16+4×5=36; 36−1×2=34. Pure dot product is 24; the result 34 includes the initial value 10.
13. MAC denotes multiply-accumulate work; FMA is a fused floating-point operation with one final rounding under the supported semantics. One scalar FMA is counted as two FLOPs by the usual convention. It cannot restore information lost before its inputs were supplied, and repeated floating-point accumulation may still round.
14. W=2×64×128×32=524,288 nominal FLOPs. Elements: A=8,192; B=4,096; C=2,048. Total 14,336×4=57,344 bytes=56 KiB. This excludes all overhead.
15. Device: 524,288/0.0005=1,048,576,000 FLOP/s=1.048576 GFLOP/s. End-to-end: 524,288/0.002=262,144,000 FLOP/s=0.262144 GFLOP/s. Both are SIM, not measured.
16. Output 3×4, twelve cells. Each A entry contributes to four output columns; each B entry contributes to three output rows. Diagram should show one A row going to four consumers and one B column going to three consumers. Contribution count is not a measured load count.
17. Products=24; naive logical input reads=48, input bytes=192. Unique entries A=6, B=8, so ideal reads=14, input bytes=56. Output stores=12×4=48 bytes. Totals: naive 240 bytes; ideal staged 104 bytes. Assume one read per unique input and one output write at the selected boundary for the ideal case; exclude internal traffic, padding and cache effects. No actual DRAM traffic has been measured.
18. Eight MAC updates remain eight. In the toy schedule the updates are arranged in fewer abstract slots. Output independence allows concurrency, but the accumulator chain for each cell imposes ordering. Physical scheduling is constrained by resources, instruction behavior and memory dependencies.
19. Input 16×8, weights 8×4, output 16×4. Nominal 2×16×8×4=1,024 FLOPs. A larger batch may reuse weights and improve aggregate throughput; it may also require more memory and increase queueing or per-batch time. Actual performance is UNKNOWN without suitable evidence.
20. Relevant conditions include matching precision and dense/sparse accounting, matrix shape, software/kernel support, achievable arithmetic rate, memory traffic, dispatch, transfer and identical timing boundaries. SPEC is a published rate, SIM a teaching fixture, EST a reasoned estimate using stated evidence and assumptions, OBS an authorized direct observation, UNKNOWN an unestablished fact. Start by checking comparable workload definitions and existing permitted evidence; do not run a stress test or provision hardware. The claim is unsupported.

### 13.2 Compact formula reference

Assume real dense classical multiplication C=AB, positive M,K,N, and no prior output contribution unless noted. For memory examples, use the declared bytes per element and boundary.

| Quantity | Formula | Interpretation |
|---|---|---|
| Shape compatibility | (M×K)(K×N) → M×N | Inner dimensions must agree |
| Output entries | MN | Number of distinct cells |
| Entry | Σ from k=1 to K of A[i,k]B[k,j] | Row-column dot product |
| Running sum | s ← s + ab | Start at zero for pure dot product |
| Textbook products | MKN | Classical direct dense expression |
| Textbook additions | MN(K−1) | Sum K products per output |
| Textbook total | MN(2K−1) | Arithmetic operation count |
| Nominal MACs | MKN | One update per pair |
| Nominal floating-point work | 2MKN FLOPs | Two FLOPs per floating-point MAC |
| Payload, uniform b bytes/value | b(MK+KN+MN) bytes | Two inputs and one output, once each |
| Naive logical input references | 2MKN | Model fetching two operands per product |
| Ideal unique input reads | MK+KN | Model staging each input once at a defined boundary |
| Nominal operation rate | W/t | Time in seconds; matched scope |
| Estimated arithmetic duration | W/R | R is an assumed applicable rate in FLOP/s |
| Arithmetic intensity | W / traffic bytes | Traffic boundary must be specified |

### 13.3 Common misconceptions

| Misconception | Correction |
|---|---|
| Matmul is multiplying entries at the same positions. | It is row-column dot products. |
| All matrices must be square. | Rectangular matrices multiply when inner dimensions match. |
| Equal element counts imply compatible shapes. | Inner dimensions must agree in the intended order. |
| AB always equals BA. | The results can differ, and one order may be undefined. |
| K determines the number of output cells. | M and N determine output cells; K determines contributions per cell. |
| Every MAC is fused and always exact. | MAC describes work; FMA has particular rounding semantics and finite precision remains. |
| 2MKN equals the exact textbook additions plus multiplications. | It is the nominal two-operations-per-MAC convention. |
| 16 FLOPs means 16 processor instructions or cycles. | Instruction encoding, vector width and hardware scheduling are different. |
| Four output cells require four physical GPU cores. | Logical work may be assigned and scheduled in many ways. |
| Eight times fewer reads means eight times faster. | Reads, traffic, latency and execution time are separate quantities. |
| A data payload estimate proves the workload fits. | Runtime allocations, overhead, other users and limits are not included. |
| All neural-network work is matrix multiplication. | Many other operations and data movements are involved. |

## 14. Closed-book mastery verification and progression

### 14.1 Unseen assessment

Complete the following without reading the solutions or the earlier examples. Use paper and a calculator only. Explain every answer, including units and assumptions. This is a proposed lesson-level check, not the module's final project rubric.

| Task | Points |
|---|---:|
| A. Multiply [[2,0,1],[1,3,2]] by [[1,4],[2,0],[3,1]]. Predict the shape and show every cell. | 4 |
| B. For the same operation, give exact textbook products/additions, total, nominal MACs and FLOPs. | 4 |
| C. Trace C[2,1] from a zero accumulator; explain MAC versus FMA and finite precision. | 3 |
| D. Draw independent output cells and one input-reuse path. Explain one accumulator dependency and why a logical cell is not a physical core. | 3 |
| E. For four-byte values, calculate the simple payload and naive versus ideal logical input reads. Label the traffic boundary. | 3 |
| F. Evaluate the assertion that the nominal FLOP count proves GPU latency. Explain at least three additional factors, and classify the exercise evidence. | 3 |
| Total | 20 |

### 14.2 Assessment reference answers — review after attempting

- A: output 2×2. C11=2+0+3=5; C12=8+0+1=9; C21=1+6+6=13; C22=4+0+2=6. Result [[5,9],[13,6]]. Award one point for correct shape and three for correct cells with reasoning (three of four correct cells: two points; two correct: one; fewer: zero).
- B: M=2,K=3,N=2. Twelve products (one point), eight textbook additions (one), total 20 (one), 12 nominal MACs and 24 nominal FLOPs with convention explained (one).
- C: products 1,6,6; accumulator 0→1→7→13 (one). MAC vs FMA distinction (one), single final rounding does not guarantee exact overall accumulation (one).
- D: independent output diagram (one), one correct reuse path (one), dependency and logical/physical distinction (one).
- E: combined payload (6+6+4)×4=64 bytes (one). Naive logical input reads=24, ideal one-time staging reads=12 (one). Boundary and traffic caveat (one).
- F: at least three relevant factors, such as actual throughput, memory traffic, layout, dispatch and transfers (two points for three, one for one or two); class SIM and no measurement claim (one).

Suggested lesson progression gate: at least 16/20, correct output shape, correct counting distinction, and no unresolved evidence-integrity or safety mistake. If you fail any of those key checks, correct it and repeat with different values. The module's separate project, formative quiz and final mastery thresholds remain unchanged. Completing this lesson does not establish production GPU programming ability.

### 14.3 Remediation and record keeping

| Gap | Revisit | New attempt |
|---|---|---|
| Incorrect row or column selection | Sections 2–4 | Mark rows and columns in a new 2×3 and 3×2 pair. |
| Wrong output shape | Section 5 | Classify five dimension pairs, including invalid ones. |
| Accumulator confusion | Section 6 | Trace three products with zero and nonzero initial sums. |
| Incorrect FLOP accounting | Section 7 | Compare K=1 and K=5 for the same output shape. |
| Parallelism confused with physical resources | Section 8 and lessons 03–04 | Draw two different logical schedules without assigning real cycles. |
| Traffic or peak performance mistaken for measurement | Sections 8–10 and lessons 05–07 | Recalculate a toy payload, label boundary and list missing evidence. |

In `learning-notes.md`, complete the L08 record, including your own diagram, first independent attempt, calculation check, evidence identifier, corrected misconception and mastery outcome. Record the next revisit if necessary. Do not mark a live GPU observation when no live observation occurred. Preserve your independent work before reviewing the solution.

### 14.4 Lesson handoff

You should now understand how a seemingly simple multiply-plus-add operation becomes a large matrix computation. You can explain the role of shapes, independent outputs, accumulated sums and input reuse. These ideas are the immediate prerequisites for specialized matrix execution hardware.

The next scheduled file is `09-tensor-cores-and-specialized-matrix-units.md`. It will explain how particular accelerator architectures execute supported matrix operations and why precision, sparsity and workload eligibility matter. It will not require you to implement a GPU kernel. Progress only after completing the current lesson's mastery check and resolving the recorded gaps.
