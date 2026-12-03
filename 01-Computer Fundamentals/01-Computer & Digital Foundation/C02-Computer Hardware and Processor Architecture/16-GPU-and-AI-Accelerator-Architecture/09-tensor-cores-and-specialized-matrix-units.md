# 09 — Tensor Cores and Specialized Matrix Units

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**Level:** Foundational computer architecture  
**Suggested study time:** 2–3 hours, plus additional practice as needed

## 1. Purpose, prerequisites and learning outcomes

In lesson 08, you learned to multiply matrices by computing dot products. You also learned that each output cell can be computed independently, that several output cells reuse the same input values, and that the conventional workload count for dense floating-point matrix multiplication is approximately $2MKN$ FLOPs. This lesson connects that mathematics to specialized hardware.

A GPU is not simply a collection of identical arithmetic units. Depending on its architecture, it may contain execution resources designed to perform many related multiply-accumulate operations together. NVIDIA calls its specialized matrix units **Tensor Cores**. AMD Instinct architectures include **Matrix Cores**, accessed through matrix instructions such as MFMA. Google TPUs include matrix-multiply units (MXUs). These names do not designate identical circuits or interchangeable performance units.

The objective is to understand why dedicated matrix hardware exists, how computation and data movement cooperate, and how to read its performance specifications responsibly. You will not write GPU kernels, install a framework, prune a real model, or optimize a production system in this lesson.

### 1.1 Prerequisite recall

| Previous learning | Required understanding |
|---|---|
| Module 02 — numerical representation | Bits, bytes and the basic distinction between integer and floating-point values |
| Module 03 — digital logic | Arithmetic circuits and the role of a multiplier and adder |
| L03 — scalar, vector, SIMD and SIMT | Logical lanes and cooperating threads |
| L04 — SMs, CUs and execution groups | Scheduling, finite resources and why threads are not physical cores |
| L05 — GPU memory hierarchy | Registers, group-local storage, caches, global memory and reuse |
| L06–07 — bandwidth and transfers | Bytes per second, time = quantity/rate, and end-to-end overhead |
| L08 — matrix multiplication and MAC | Row-column products, accumulation, output shapes and operation counting |

Before starting, answer these five questions:

1. What is the dot product of `[2, 3]` and `[4, 5]`?
2. What shape results from `(2 × 3)` multiplied by `(3 × 4)`?
3. How many products are needed in that multiplication?
4. What does an accumulator hold?
5. Why can a register or shared-memory tile reduce repeated slow-memory requests?

Self-check: 23; 2 × 4; 24 products; a running partial result; nearby reusable data can supply more than one operation. If any answer is unclear, revisit the corresponding earlier lesson before continuing.

### 1.2 Expected outcomes

By the end, you should be able to:

- Explain the distinction between general arithmetic resources and specialized matrix hardware.
- Draw the dataflow of a small matrix multiply-accumulate tile and trace its partial sums.
- Describe NVIDIA Tensor Cores, AMD Matrix Cores/MFMA and Google TPU MXUs without treating them as identical.
- Separate operand storage, compute, accumulation and output formats.
- Explain why operator type, shape, layout, hardware support and software selection matter.
- Distinguish dense and structured-sparse compute rates, FLOP counts and operation rates.
- Calculate conditional performance estimates and identify their assumptions.
- Explain why specialized hardware does not guarantee end-to-end speedup or acceptable numerical quality.
- Use a hardware-free capability worksheet to compare two claims and identify missing evidence.

### 1.3 Evidence and safety contract

Use the module's evidence classes throughout: **SPEC** for published specifications, **SIM** for synthetic examples and arithmetic derived entirely from them, **EST** for estimates derived from real specifications or observations with stated assumptions, **OBS** for direct observations, and **UNKNOWN** for absent evidence. No live performance is measured in this lesson. Numbers marked SPEC describe advertised capabilities, not independently benchmarked performance. No GPU, installation, cloud account, network access, administrator privilege or additional expense is needed for the core exercises. Use paper or a calculator and your existing private learning workspace. Do not alter drivers, clocks, runtime settings or model weights.

## 2. From general arithmetic to specialized computation

### 2.1 Why matrix computation appears repeatedly

Imagine an application that takes two input measurements and calculates two numerical scores for each record. Each score is a weighted sum. With several records, you can arrange all inputs in a matrix and all weights in a second matrix. Multiplication produces all scores together.

This pattern appears repeatedly in neural networks: input features are combined with learned weights, images are transformed through numerical filters, and language models compute projections and attention-related products. These are not the only operations in an AI system. Text processing, normalization, nonlinear functions, sampling, memory allocation and communication also matter. Accelerating a matrix product does not remove these tasks.

A single matrix cell can be evaluated using ordinary arithmetic. For example, $2\times4+3\times5=23$. If there are millions of such products, issuing individual scalar instructions and repeatedly moving operands can be expensive. Regular shapes and operand reuse create an opportunity for hardware that handles groups of related calculations efficiently.

### 2.2 Three levels of arithmetic abstraction

| Abstraction | What is expressed | Example |
|---|---|---|
| Scalar | Arithmetic on individual values | `s = s + a*b` |
| Vector or SIMT | Similar element operations across several lanes or threads | Four independent sums or products |
| Matrix instruction | Coordinated multiplication and accumulation over a matrix fragment | A small output tile updated using fragments of A and B |

These are levels of organization, not three mutually exclusive types of processor. A GPU may use both general vector execution and matrix units. A CPU can also have specialized matrix extensions. GPU hardware does not gain intelligence from the term Tensor Core; it gains an arithmetic mechanism suited to certain regular computations.

### 2.3 What a Tensor Core is — and is not

A Tensor Core is NVIDIA's name for hardware that accelerates supported matrix operations. The term **core** here should not be interpreted as an independent CPU core with its own general-purpose instruction stream. The operation is coordinated by the GPU execution machinery, which supplies operands, issues instructions and receives results. The exact instruction shapes, data formats and resource arrangements depend on the GPU generation.

A CUDA core is commonly associated with general arithmetic resources, whereas Tensor Cores provide specialized matrix arithmetic. A CUDA program may use both within a single application or even within the same kernel. Other hardware resources handle loads/stores, control, address generation and supported special functions. Not every GPU has Tensor Cores, and not every supported matrix computation is automatically routed to them.

**Key distinction:** A matrix unit is not an entire GPU, a neural network, or a separate memory pool. Counting the number of matrix units alone does not establish their combined throughput across different products.

## 3. Matrix multiply-accumulate dataflow

### 3.1 From a scalar MAC to a tile

A scalar multiply-accumulate (MAC) updates a running sum: $s_{new}=s_{old}+a\times b$. A matrix multiply-accumulate extends this idea to an entire output tile:

$$
D = A B + C
$$

If A has shape $M\times K$ and B has shape $K\times N$, C and D have shape $M\times N$. C represents previous accumulations or other initial values. Starting with C equal to zero yields an ordinary product. In this lesson, dimensions are positive integers, but matrix entries may be positive, negative or zero.

A **tile** is a rectangular subset of a larger matrix. A **fragment** is a portion of a tile represented in an instruction or distributed across cooperating threads. Software and hardware choose the actual fragment organization. A matrix instruction can update many output values together; one instruction is not one arithmetic operation, and one matrix unit does not necessarily compute a whole model or even a whole matrix in one cycle.

### 3.2 Worked example: a 2 × 2 output tile

Use the first matrix example from L08 (SIM):

$$
A=\begin{bmatrix}1&2\\3&4\end{bmatrix},\quad B=\begin{bmatrix}5&6\\7&8\end{bmatrix}
$$

Start the accumulator matrix at zero. At each step, take one column of A and one row of B and form their outer product. An outer product multiplies every entry of a column by every entry of a row to generate a small matrix of contributions.

```text
First contribution (k = 1):        Second contribution (k = 2):

       5     6                           7     8
       |     |                           |     |
 1 --> 5     6                      2 -->14    16
 3 -->15    18                      4 -->28    32
```

After the first step, the accumulator contains `[[5, 6], [15, 18]]`. After the second step, add `[[14, 16], [28, 32]]` to it.

$$
D=\begin{bmatrix}5&6\\15&18\end{bmatrix}+\begin{bmatrix}14&16\\28&32\end{bmatrix}=\begin{bmatrix}19&22\\43&50\end{bmatrix}
$$

Trace each output separately:

| Output cell | Initial | After k=1 | After k=2 |
|---|---:|---:|---:|
| D11 | 0 | 5 | 19 |
| D12 | 0 | 6 | 22 |
| D21 | 0 | 15 | 43 |
| D22 | 0 | 18 | 50 |

There are eight products. An accumulator explicitly initialized to zero and updated twice per cell models eight MACs or sixteen nominal floating-point operations. A textbook evaluation of AB alone needs eight multiplications and four additions. The different counts refer to different arithmetic conventions, not different answers.

### 3.3 Add an existing accumulator

Suppose the starting tile is `C = [[10, 0], [-3, 1]]`. The same product gives `D = [[29, 22], [40, 51]]`. Here adding the initial C is meaningful arithmetic. Matrix units can use this accumulate form to combine partial products across a larger reduction dimension K.

### 3.4 Conceptual arithmetic structure

```text
             A fragment                  B fragment
                  |                           |
                  +------------+--------------+
                               v
              +----------------------------------+
              | Specialized matrix arithmetic    |
              | Multiple products and partial    |
              | sums for a coordinated tile      |
              +----------------------------------+
                       ^              |
                       |              v
                 C / prior sum --> D / updated tile
                                      |
                                      v
                          Next reduction step or store
```

The diagram expresses dependencies, not a physical layout or cycle schedule. A hardware instruction may process several K terms internally and distribute the result across registers. The matrix dimensions supported per instruction and the way operands travel through the hardware are architecture-specific.

## 4. Tiling, parallelism and memory reuse

### 4.1 Why divide a large matrix into tiles?

The largest neural network matrices cannot all fit in registers or local storage at once. They may be divided into output tiles and slices along K. This lets the execution resources work on a bounded subset of the data, reuse operands and maintain partial sums close to arithmetic units. In GPU implementations, several blocks may compute distinct output tiles while each block iterates over the required K slices. Other implementations may partition K and later combine partial outputs; that introduces an additional reduction.

```text
               B (K x N)
                 columns
             +-------+-------+
      K slice| B00   | B01   |
             +-------+-------+
             | B10   | B11   |
             +-------+-------+
 A (M x K)                  D (M x N)
 +-------+-------+          +-------+-------+
 | A00   | A01   |          | D00   | D01   |
 +-------+-------+    --->  +-------+-------+
 | A10   | A11   |          | D10   | D11   |
 +-------+-------+          +-------+-------+

 D00 = A00 B00 + A01 B10  (plus C00 if supplied)
 D01 = A00 B01 + A01 B11  (plus C01 if supplied)
```

Each symbol such as A00 refers to a whole tile, not necessarily one number. A00 can contribute to both D00 and D01, and B00 can contribute to both D00 and D10. This illustrates reuse. It does not guarantee the tiles remain in a particular cache or are shared between different blocks.

### 4.2 Worked reuse calculation

Consider a synthetic single tile with M=4, N=4, K=2. A contains eight values, B contains eight values and D contains sixteen values. Each output needs two pairs of operands. The tile requires $4\times4\times2=32$ products. If every pair is fetched separately from a slower layer, there are 64 logical input reads. Ideal one-time staging of the 16 distinct inputs uses 16 reads from that layer. The ratio is 4:1. With two bytes per input value, the ideal staged input payload is 32 bytes, rather than 128 bytes for the naive logical request count.

These are logical read counts in a simplified model. Cache hits, register reuse, memory transactions, additional output traffic, synchronization and tile loading may change actual traffic. A 4:1 read-count ratio is not proof of a 4× speedup.

### 4.3 A memory path for matrix computation

```text
Device DRAM / global allocations
             |
             v
  Cache / interconnect / local staging (as applicable)
             |
             v
  Operand fragments near execution resources
             |
             v
  Matrix arithmetic --> partial accumulator fragments
             |                      |
             +<-- further K work --+
             |
             v
  Output conversion and storage (as required)
```

Not every implementation uses every stage. Local storage and registers are limited. A tile that demands more resources can reduce resident groups, and staging may introduce extra synchronization. Larger tiles may improve reuse but reduce parallelism when there are too few tiles to distribute across execution resources. The best organization depends on actual hardware and software, not only the mathematical shape.

### 4.4 Edge tiles and padding

A large matrix need not be a perfect multiple of a preferred tile size. Libraries may use smaller edge tiles, masks, zero padding, or a different implementation. Imagine a 5 × 5 output processed using conceptual 4 × 4 tiles. There are $\lceil5/4\rceil^2=4$ tiles, representing 64 positions; only 25 positions are useful output values. In this deliberately naive padded model the useful-position fraction is 25/64 = 39.0625%. A real library can handle edges differently. This number does not describe measured hardware utilization or a universal Tensor Core tile size.

When padding the reduction dimension K, zero contributions must not change the intended mathematical result for ordinary finite values. Never add arbitrary nonzero values simply to make a shape divisible by a tile size. Padding can add memory or work; a shape that is eligible can still be inefficient.

## 5. NVIDIA Tensor Cores and AMD Matrix Cores

### 5.1 NVIDIA architectural view

NVIDIA introduced Tensor Cores with the Volta generation. On supported GPUs, they reside within the GPU's execution architecture alongside general arithmetic resources. A matrix operation can be expressed through cooperative thread instructions. For example, the CUDA warp matrix functions documented for supported architectures distribute matrix fragments across the threads in a warp and compute the matrix accumulate operation collectively. The fragment-to-thread mapping is implementation-dependent. Other matrix instruction interfaces and group sizes exist on later architectures; do not assume that all Tensor Core instructions operate using exactly the same cooperative group.

```text
NVIDIA GPU (conceptual)
  |
  +-- SM 0                       +-- SM 1 ...
      |                              |
      +-- warp scheduling            +-- scheduling
      +-- general arithmetic lanes   +-- arithmetic
      +-- Tensor Cores, if present    +-- matrix units
      +-- register / local memory    +-- local resources
  |
  +-- shared cache / memory interfaces / device memory
```

The scheduler issues supported work to the execution resources. It does not create unlimited simultaneous matrix operations. Operand readiness, dependencies, register capacity, available issue bandwidth, memory movement and instruction eligibility all constrain execution.

### 5.2 AMD architectural view

AMD Instinct CDNA GPUs include Matrix Cores within their compute architecture. MFMA stands for **matrix fused multiply-add** and identifies a family of matrix instructions used to perform coordinated tile arithmetic. On documented CDNA architectures, matrix arithmetic resources coexist with general scalar and vector execution resources. Supported instruction forms, formats, tile sizes and group widths depend on the target architecture. For example, MI300X is a CDNA 3 accelerator; AMD reports matrix throughput for FP16, BF16 and other formats on that device.

```text
AMD Instinct GPU (conceptual)
  |
  +-- CU 0                       +-- CU 1 ...
      |                              |
      +-- wavefront scheduling       +-- scheduling
      +-- scalar/vector arithmetic   +-- arithmetic
      +-- Matrix Cores / MFMA work    +-- matrix units
      +-- registers and LDS          +-- local resources
  |
  +-- shared cache / memory interfaces / device memory
```

An MFMA instruction represents matrix arithmetic; an individual Matrix Core is a hardware execution resource. Do not confuse the instruction's tile size with the physical width of the arithmetic circuit or assume every AMD GPU supports the same instructions.

### 5.3 What is comparable?

| Question | NVIDIA example | AMD example |
|---|---|---|
| Execution organization | SM with warp-based scheduling | CU with wavefront-based scheduling |
| Specialized arithmetic | Tensor Cores | Matrix Cores on supported architectures |
| Example software ecosystem | CUDA, cuBLAS, cuDNN | ROCm, rocBLAS, hipBLASLt |
| Matrix instruction abstraction | Cooperative matrix operations | MFMA instructions on supported CDNA devices |
| Compatibility requirement | Exact device, runtime, data type and operation | Exact device, runtime, data type and operation |

SMs and CUs are only broadly analogous; neither core counts nor clock frequencies by themselves compare the devices. A supported matrix computation on both devices may be implemented in different ways and attain different performance, depending on the workload.

## 6. TPU matrix units and systolic-array intuition

### 6.1 TPU and MXU

A Google Tensor Processing Unit (TPU) is an accelerator designed for ML workloads. A TPU chip contains one or more processing structures Google calls TensorCores (not NVIDIA Tensor Cores). The documented TPU TensorCore structure contains matrix-multiply units (MXUs), plus scalar and vector resources. MXUs use a systolic-array design: processing cells exchange operands in a regular, coordinated flow and accumulate products. Scalar and vector resources help perform control and other numerical tasks.

Different TPU generations use different MXU designs and sizes. This lesson does not assign a real tile size to the following teaching diagram. A systolic array is one way to build matrix arithmetic; the term does not describe every accelerator implementation. Some GPU matrix implementations also use array-style mechanisms, but a vendor's programming interface alone does not reveal its exact data paths.

### 6.2 A two-by-two teaching array

Imagine four processing cells. A values enter from the left and B values from above. Each cell stores a partial sum and forwards the appropriate operands toward its neighbor, depending on the design.

```text
                     B column 1     B column 2
                          |              |
                          v              v
 A row 1 ---------> [ PE11: S11 ] -> [ PE12: S12 ]
                          |              |
                          v              v
 A row 2 ---------> [ PE21: S21 ] -> [ PE22: S22 ]
                          |              |
                          v              v
                     forwarded       forwarded
```

PE means processing element. For the matrix example in section 3, PE11 needs pairs (1,5) and (2,7); PE12 needs (1,6) and (2,8); PE21 needs (3,5) and (4,7); PE22 needs (3,6) and (4,8). A coordinated feeding schedule must ensure that matching K indices meet at each cell. The diagram is a spatial concept, not a clock-by-clock schedule. Starting all operands at the same time without considering path delay could pair the wrong terms. Real arrays can fill and drain over multiple cycles, use internal buffering, or follow different dataflow strategies.

The opportunity is to move an operand once into a local path and reuse it across several cells rather than repeatedly requesting it from a large memory. This reduces some movement and control overhead, not all memory traffic. Input preparation, output movement, edge handling and unsupported operations still require work.

### 6.3 Compare the hardware abstractions

| Resource | Typical role | What not to assume |
|---|---|---|
| General GPU arithmetic | Flexible arithmetic across threads and supported functions | That it cannot multiply matrices |
| NVIDIA Tensor Core | Supported matrix multiply-accumulate fragments | That one Tensor Core equals one CPU core or an entire TPU |
| AMD Matrix Core | Supported matrix instructions within AMD compute architecture | That the NVIDIA instruction mapping or rates apply |
| TPU MXU | Specialized matrix dataflow in a TPU | That all TPU generations have the same array dimensions or formats |

The name is less important than the supported operation, data format, data movement path and performance under the actual workload.

## 7. Precision, accumulation and numerical quality

### 7.1 Preview of numerical formats

A numerical format specifies how a value is encoded. The number of bytes affects storage but does not by itself specify the range, spacing of representable values, or numerical error. Lesson 10 will teach the bit-level distinctions in detail. Here, learn to identify the format at each stage of a matrix operation.

| Format | Typical payload per value | Role in this lesson |
|---|---:|---|
| FP32 | 4 bytes | Common floating-point reference or accumulator format |
| FP16 | 2 bytes | Reduced-width floating-point operands on supported units |
| BF16 | 2 bytes | Floating-point format with different range/precision from FP16 |
| INT8 | 1 byte | Integer operand encoding, sometimes used with quantization |
| TF32 | Not a separate ordinary 2-byte storage type | A compute mode for supported FP32-input matrix operations; reduced significand precision |
| FP8 | 1 byte | Family of floating-point formats supported on selected hardware; details deferred |

The presence of a format in this table does not imply universal device support. FP8, TF32, mixed precision and integer quantization are mentioned only to interpret specification labels. TF32 arithmetic must not be described as identical to full FP32 arithmetic. INT8 is an integer representation; it is not an 8-bit floating-point number.

### 7.2 Four different format choices

1. **Storage format:** how values occupy memory before computation.
2. **Operand/compute format:** how the execution unit receives and uses those values.
3. **Accumulation format:** how partial sums are represented during the reduction.
4. **Output format:** how the final value is stored or passed onward.

An example path supported by some matrix hardware uses FP16 or BF16 inputs with FP32 accumulation, then stores a supported output format. Certain integer matrix operations use INT8 operands with a wider integer accumulator such as INT32. Exact supported combinations depend on the instruction and library. A wider accumulator can reduce some error or overflow risk, but cannot recover detail lost when the inputs were converted to a narrower representation. It does not guarantee exact summation or correct model outputs.

```text
Stored values --> input conversion (if required) --> matrix products
                                                        |
                                                        v
                                         accumulator in chosen format
                                                        |
                                                        v
                                             output conversion / store
```

### 7.3 A simple precision demonstration

Use a deliberately artificial decimal rounding model, not a simulation of FP16 or BF16 hardware. Round input values to one decimal place before multiplying: 1.24 and 2.36 become 1.2 and 2.4. Exact decimal product: 2.9264. Product of rounded inputs: 2.88. Absolute difference: 0.0464. Even an exact accumulator receiving the rounded operands cannot recover the original product. Real floating-point systems have binary spacing, rounding modes, finite ranges and instruction-specific behavior; do not infer their exact errors from this decimal exercise.

For a model, a numerical difference may be acceptable or unacceptable depending on the task. Test quality against an agreed reference and tolerance using representative inputs. A tolerance for a small mathematical exercise is not automatically an acceptable production model-quality threshold. Higher throughput is useful only if the required correctness and quality constraints are satisfied.

### 7.4 Precision and memory arithmetic

For A and B each containing one million elements, storage payloads are 8 MB combined in FP32, 4 MB in FP16/BF16, and 2 MB in INT8, using decimal MB. These exclude metadata, output, accumulator storage, conversions, padding and runtime buffers. If the output has one million elements and is FP32, its additional payload is 4 MB regardless of the input format. Smaller operands need not mean proportionally smaller overall device-memory use or faster execution.

## 8. Dense and structured-sparse matrix computation

### 8.1 Dense, sparse and structured-sparse data

A dense representation normally includes all positions of a matrix, even when some values equal zero. A sparse representation may store only selected values plus location information. Sparsity describes the fraction of zero positions, but its arrangement matters. Unstructured zeros occur in arbitrary places; structured sparsity requires a specified pattern. Hardware acceleration is conditional on the actual supported pattern, axis, data format and compressed representation.

An example on supported NVIDIA Ampere/Hopper sparse Tensor Core paths is a 2:4 pattern: within each required consecutive group of four values along the relevant dimension of the designated sparse operand, at least two positions must be zero. The representation encodes selected positions and values; an arbitrary matrix with half its elements zero does not necessarily satisfy this rule.

| Toy groups along the required axis | Zero count | Satisfies the teaching 2:4 rule? |
|---|---:|---|
| `[3, 0, 5, 0]` | 2 of 4 | Yes |
| `[0, 7, 0, 9]` | 2 of 4 | Yes |
| `[1, 2, 3, 0]` | 1 of 4 | No |
| `[0, 0, 0, 0]` | 4 of 4 | Yes for the value-pattern rule; encoding still needs supported metadata |

Consider `[1, 2, 3, 4 | 0, 0, 0, 0]`. It contains four zeros among eight values (50%), but the first group fails the rule. Overall sparsity is insufficient. Actual instruction eligibility additionally depends on alignment, dimensions and representation. AMD also documents structured-sparse matrix capability for MI300X; NVIDIA's compression interfaces and axis rules should not be assumed to describe AMD's implementation.

### 8.2 How structured sparsity can help

For a teaching dot product, let weights be `[3,0,5,0]` and inputs `[2,4,6,8]`.

Dense evaluation: `3×2 + 0×4 + 5×6 + 0×8 = 36`.

A sparse representation can retain values 3 and 5 and positions 0 and 2 (zero-based), then select inputs 2 and 6. Only two nonzero products are needed in the ideal mathematical model. Actual hardware may have metadata costs, fixed processing slots and other work. In particular, skipping a mathematical zero product does not automatically preserve all floating-point behavior involving infinities or NaNs. The exercise uses ordinary finite values.

If each weight occupies two bytes, eight bytes of dense weight payload become four bytes of selected values plus metadata in this toy example. If the hypothetical metadata occupies one byte, the compressed payload is five bytes, a 37.5% reduction, not exactly 50%. This is an invented encoding for arithmetic illustration, not a real NVIDIA or AMD storage format.

### 8.3 Sparse peak is a conditional effective rate

Some vendor sparse peak figures count the dense-equivalent workload that a supported sparse operation could represent. This is useful for comparing eligible paths under the same convention. It does not establish that twice as many physical nonzero operations occurred, that every matrix is eligible, or that the whole model will run twice as fast. Do not count the dense-equivalent workload and then halve the operation count again while using that same sparse effective rate.

A sparse model may have been modified by pruning (setting selected weights to zero). That can affect predictions. Retraining or other model-quality recovery may be needed, which belongs to later study. Do not prune, fine-tune or benchmark any model as part of this exercise.

## 9. Reading compute specifications correctly

### 9.1 Count versus rate

A **FLOP** is a floating-point operation. A **FLOP/s** is a rate. One TFLOP/s is $10^{12}$ FLOPs/s and one PFLOP/s is $10^{15}$ FLOPs/s = 1,000 TFLOP/s. TOPS is $10^{12}$ operations per second and is commonly used for integer arithmetic. Read the format and counting convention; do not treat an INT8 TOPS rate as an FP32 TFLOP/s rate. The conventional MAC count for classical dense matrix multiplication is MKN; treating each floating multiply and add as one FLOP gives the nominal workload 2MKN FLOPs. For integer operations use a stated integer-operation convention, not floating-point terminology.

### 9.2 Roadmap comparison examples

Claim A (SIM): dense FP32, 50 TFLOP/s. Claim B (SIM): structured-sparse FP16, 400 TFLOP/s. The arithmetic ratio is 400/50 = 8. This is a ratio of different peak modes, not an eightfold application speedup. Precision, sparsity eligibility, operation type, hardware configuration, software path, workload shape, power/clock conditions, numerical quality and timing boundaries need to be matched or explicitly accounted for.

The learning journal uses the same idea with 40 and 320 TFLOP/s. Its ratio is also eight, and the same limitation applies. A useful comparison could be two devices' dense FP16 matrix peaks for the same operand and accumulator semantics, then actual measured elapsed time on the same workload at acceptable quality. The peak comparison is still only a theoretical capability comparison.

### 9.3 Manufacturer-published examples (SPEC)

These are selected published peak rates for specific data-center configurations, recorded on 2026-12-03. They are not latest-product rankings or purchasing advice. The units are normalized to TFLOP/s or TOPS where useful. The H100 column uses the SXM variant, not H100 NVL; the MI300X column uses a single OAM accelerator, not an eight-device platform.

| Metric | NVIDIA H100 SXM (Hopper) | AMD Instinct MI300X (CDNA 3) |
|---|---:|---:|
| Ordinary FP32 peak | 67 TFLOP/s | 163.4 TFLOP/s |
| Dense FP16 matrix peak | Not separately stated in the selected product table | 1.3 PFLOP/s (1,300 TFLOP/s, rounded) |
| Structured-sparse FP16 peak | 1,979 TFLOP/s | 2.61 PFLOP/s (2,610 TFLOP/s, rounded) |
| Structured-sparse BF16 peak | 1,979 TFLOP/s | 2.61 PFLOP/s (2,610 TFLOP/s, rounded) |
| Structured-sparse INT8 peak | 3,958 TOPS | 5.22 POPS (5,220 TOPS, rounded) |
| Advertised local memory | 80 GB HBM3 | 192 GB HBM3 |
| Advertised peak local bandwidth | 3.35 TB/s | 5.3 TB/s |

The MI300X architecture documentation separately reports a more precise dense FP16/BF16 matrix rate of 1,307.4 TFLOP/s. The rounded 1.3 PFLOP/s entry is not an inconsistency in underlying capability. Use the precision actually published when computing a ratio. The selected H100 product table uses an asterisk to mark its FP16, BF16, TF32, FP8 and INT8 Tensor Core rates as sparse; the ordinary FP32 row is not marked that way. Do not silently read 1,979 TFLOP/s as a dense FP16 rate. A dense value may be available in other variant-specific documents; it is intentionally not filled by guessing or dividing a rounded sparse value.

The sparse FP16 peak ratio using the rounded product table is 2,610/1,979 ≈ 1.32. This is a comparison of the stated theoretical rates under their respective qualifying conditions; it does not establish equivalent sparse encoding, quality, accumulator semantics, workload speed or cost. The ordinary FP32 peak ratio is 163.4/67 ≈ 2.44, a different metric. Neither is a hardware recommendation.

### 9.4 What a specification comparison needs

Record the exact SKU, architecture and form factor; whether the value is for a single device or a system; operation class; operand and accumulator formats if documented; dense or sparse mode; unit and counting convention; published rate; relevant footnote; memory capacity and bandwidth; compatible software configuration and quality criteria. Mark unknown fields UNKNOWN. Do not replace a missing field with a value from a similar product name.

## 10. From a theoretical rate to a workload decision

### 10.1 Optimistic compute-time calculation

For a synthetic dense workload with M=N=K=1,000, there are one billion products and two billion nominal FLOPs. At an assumed achieved rate of 10 TFLOP/s, compute time would be:

$$
T=\frac{2\times10^9}{10\times10^{12}}\text{ s}=0.0002\text{ s}=0.2\text{ ms}.
$$

If 10 TFLOP/s were a peak rather than an achieved rate, the same result would only be an optimistic compute bound for this model. Do not equate kernel time with the response time of an application. The example assumes matching operation conventions and a supported floating-point workload.

### 10.2 Data movement can dominate

Use a synthetic workload with 2 billion nominal FLOPs, 20 GB of local memory traffic, and an assumed achieved memory bandwidth of 500 GB/s. Compute at 10 TFLOP/s requires 0.2 ms, but the memory traffic alone requires 20/500 seconds = 40 ms. These are simplified resource-time estimates, not measured intervals. If the activities were perfectly overlapped, the longer of the two would still be a lower bound in this model. If they were entirely sequential, the sum would be 40.2 ms. Real kernels have dependencies, reuse, extra instructions and imperfect overlap. Do not automatically sum the two estimates or claim that all actual kernels fit between those two values; additional overhead may extend the time.

Arithmetic intensity is work per byte of traffic at a specified memory boundary. In this example it is $2\times10^9/(20\times10^9)=0.1$ FLOP/byte. The ratio depends on the chosen boundary and real traffic. Lesson 17 will formalize performance modeling. Here the point is that more arithmetic capacity is of limited benefit if operand movement is the main constraint.

### 10.3 End-to-end speedup example

A synthetic application has a 60 ms eligible matrix phase and 40 ms of other work. Its total is 100 ms. Assume a matrix implementation runs the eligible phase four times faster, unchanged quality, with no new overhead. The matrix phase becomes 15 ms. The new total is 55 ms; the end-to-end speedup is 100/55 ≈ 1.82×, not 4×. If input conversion adds 5 ms, the total becomes 60 ms and speedup becomes about 1.67×. An implementation that accelerates only 60% of elapsed time cannot remove the remaining 40% by increasing matrix arithmetic throughput alone.

### 10.4 Energy and cost awareness

Specialized arithmetic can reduce energy per supported operation by using regular data paths and less repeated instruction/control work. This is not a guarantee of lower total energy or cost: total power, runtime, memory transfers, cooling, software overhead and workload quality matter. In a synthetic equal-workload example, 0.4 kW averaged over 2 hours means 0.8 kWh; 0.6 kW averaged over 1 hour means 0.6 kWh. A board power rating is not an observed average. At a hypothetical ₹100/device-hour for 2 hours versus ₹150/device-hour for 1 hour, compute charges would be ₹200 versus ₹150, excluding other charges. These are SIM examples, not quotes or authorization to rent devices.

## 11. Software selection, industry applications and safe diagnosis

### 11.1 How an application reaches specialized arithmetic

A framework typically expresses a high-level operator such as matrix multiplication. Libraries or compilers select an implementation suited to the operator, target device and runtime configuration. That implementation organizes data and dispatches supported instructions. The general path is:

```text
Application / model
        |
        v
Framework operator (e.g., dense matrix multiplication)
        |
        v
Library or compiler chooses implementation
        |
        v
Runtime + driver submit device work
        |
        +--> general arithmetic / other device units
        |
        +--> specialized matrix instructions, if eligible and selected
        |
        v
Output, with applicable format and quality requirements
```

For example, cuBLAS can choose Tensor Core implementations for supported cases, and AMD libraries can use supported matrix instructions. TPU compiler stacks can map eligible computation to MXUs. These are illustrative ecosystem relationships, not a requirement to install or use these tools. Lesson 11 will explain the full runtime stack. The term **kernel** here means device computation, not the operating-system kernel.

### 11.2 Eligibility checklist

| Condition | Why it matters |
|---|---|
| Device supports the required operation and format | Unsupported operations may need another implementation or may fail |
| Operand and accumulator combination is supported | Storage width alone does not identify arithmetic semantics |
| Matrix shape and layout suit the selected implementation | Edge handling, strides, alignment and conversion affect efficiency |
| Compatible driver/runtime/library/framework build | Hardware availability does not guarantee a usable software path |
| Suitable sparse representation, if used | Random zeros do not guarantee a supported sparse mode |
| Enough memory and work to amortize setup | Small, irregular or transfer-heavy jobs may be slower |
| Required numerical quality is achieved | Faster incorrect output is not a successful optimization |

Alignment refers to a memory address or dimension meeting a required boundary; layout describes how elements are arranged in memory. Some instruction interfaces have strict shape/alignment rules; modern high-level libraries may support other shapes by using padding, alternative kernels or edge handling. Do not memorize a universal rule such as “every dimension must be divisible by 8.” The exact constraints depend on the architecture, precision and library version. A mathematically valid matrix product may still be ineligible for a particular specialized path.

### 11.3 Real-world engineering contexts

| Workload | Why matrix hardware may matter | What else must be considered |
|---|---|---|
| Neural network dense layers | Many weighted sums across batches | Activation memory, shape and numerical quality |
| Transformer projections and attention | Large matrix products | Non-matrix stages, masking, cache traffic, sequence lengths |
| Convolution | Some implementations express or lower work into matrix-like tiles | Layout conversion, algorithm selection and memory traffic |
| Training | Repeated matrix operations in forward and backward computations | Gradients, optimizer state, stability and communication |
| Inference | Repeated model computations may use eligible reduced formats | Request latency, small batches, cache memory and output quality |
| Scientific computing | Regular dense numerical operations | Required precision, error bounds and supported arithmetic modes |

Not every operation in these workloads maps to a matrix unit. Small matrix-vector operations, irregular indexing, sparse graph algorithms, reductions and control-heavy preprocessing can have quite different bottlenecks. A matrix-free workload has little reason to benefit directly from dedicated matrix multiply hardware.

### 11.4 Troubleshooting without changing a system

Suppose a synthetic application contains a GPU with matrix units, but its latency is unexpectedly high. Do not conclude that the units are defective or immediately reinstall a driver. Identify what is known and what is not. For a real future investigation, obtain authorization and use existing approved evidence only. No hardware inspection is required here.

| Symptom (SIM) | Plausible hypotheses, not verified causes | Safe next evidence to request |
|---|---|---|
| Matrix-capable GPU visible, application uses CPU | CPU-only framework build; device selection; compatibility issue | Sanitized configuration/build record and applicable support matrix |
| FP16 stored tensors but no verified matrix execution | Different compute mode; unsupported shape; library selected another path | Existing operator, compute mode and implementation evidence |
| Sparse peak advertised, no speed gain | Wrong pattern/representation; no selected sparse implementation; another bottleneck | Exact specification footnote, pattern and software configuration |
| High GPU activity, slow output | Data movement, queues, non-matrix operations, insufficient arithmetic throughput | Matched end-to-end stage timings and workload description if already authorized |
| Output differs from reference | Conversion, accumulation, reduction order, overflow or model modification | Reference outputs, agreed tolerance and documented formats |

An observation is not the same as a hypothesis. A hypothesis is not a verified root cause. Where evidence is missing, record UNKNOWN rather than guessing. Do not use utilization alone to infer Tensor Core use. Specialized execution requires appropriate evidence, such as existing authorized profiler results or documented selected kernels in a later module. Detailed profiling, installation and live experiments are deferred.

## 12. Guided practical activity — Compare matrix paths on paper

**Purpose:** connect mathematical tiles, hardware terminology, precision choices and performance evidence. This is lesson practice, not the later guided laboratory or assessed project.

**Tools:** paper, calculator or existing trusted text editor. Use only synthetic inputs and the supplied specification table. No GPU access, downloads, terminal commands, configuration changes, purchases or cloud services. If a device is unavailable, nothing changes in the procedure.

### 12.1 Trace a tile

Take A=`[[2,1],[0,3]]`, B=`[[1,4],[2,5]]`, C initially zero (SIM). Draw four accumulator cells and compute contributions for k=1 and k=2 separately. Add them, label the final shape, and record textbook counts and nominal MAC/FLOP counts. Verify your result against the solution below only after your first attempt.

### 12.2 Map the same mathematical tile to different hardware abstractions

Draw three sketches: an NVIDIA SM with general arithmetic plus Tensor Cores; an AMD CU with scalar/vector arithmetic plus Matrix Cores; and a TPU TensorCore with an MXU plus vector/scalar resources. Place the mathematical output tile next to each, not as a literal circuit. Annotate how operands, partial sums and results move. Explain why an exact instruction tile size cannot be inferred from your sketch.

### 12.3 Compare claims

Use the roadmap's 50 and 400 TFLOP/s synthetic claims, then the actual H100 SXM and MI300X product-table examples in section 9. For each comparison, record operation type, data format, dense/sparse status, unit, per-device scope, missing fields and what is safe to conclude. Write one sentence rejecting the unsupported application-speedup inference. Record the journal's 40/320 example separately in `learning-notes.md`.

### 12.4 Test a sparse pattern and accuracy risk

Examine `[1,0,4,0 | 0,2,0,3]` with input `[2,4,6,8 | 1,3,5,7]`. Check each group of four against the teaching 2:4 rule. Compute the dense dot product and the sparse mathematical dot product. Explain how metadata identifies corresponding inputs. Then change the first weight from 1 to 0; compute the new output. Explain why pruning changes model computation and why numerical quality must be tested.

### 12.5 Compute and interpret an end-to-end estimate

Assume 80 ms of matrix work and 20 ms of other work. A hypothetical specialized path improves the matrix work by 5× but adds 4 ms of conversion time. Calculate the new total and end-to-end speedup. Label the result SIM and explain why this is not an actual benchmark.

### 12.6 Expected results and evidence

- Tile contributions: `[[2,8],[0,0]]` and `[[2,5],[6,15]]`; result `[[4,13],[6,15]]`. Eight products, four textbook additions, eight nominal MACs, sixteen conventional FLOPs.
- Sketches: three distinct conceptual hardware organizations, each with appropriate vendor terminology and local memory/operand paths. No claim of identical physical implementation.
- Claim ratios: 8 for the synthetic examples, about 1.32 for the published sparse FP16 rates. All conclusions are conditional.
- Sparse dot product: 2+24+6+21=53. After the indicated weight change: 51. No real model was altered.
- New application time: 80/5+20+4=40 ms; speedup 100/40=2.5×.

Retain your first attempt, corrected work, diagrams, assumptions and evidence class in `learning-notes.md` (suggested ID `L09-E01`). If using published fields from the supplied table, identify the table and date in your private record; mark specification ratios EST, synthetic ratios SIM. Do not claim a measured performance result. No system cleanup is required.

## 13. Independent practice — attempt before reading solutions

Use a calculator if needed. Show units, assumptions and reasoning. All invented workloads below are SIM; question 16 uses published SPEC inputs and a derived EST ratio.

1. Define a Tensor Core in your own words. Explain why it is not a CPU core.
2. Distinguish a general arithmetic instruction, a vector instruction and a matrix instruction.
3. Compute AB for A=`[[1,3],[2,0]]` and B=`[[2,1],[4,5]]` using two outer-product steps.
4. For question 3, compute D=AB+C if C=`[[1,-1],[2,3]]`.
5. For M=3, K=4, N=2, find output dimensions, product count, textbook addition count and nominal FLOPs.
6. For a 4 × 4 output tile and K=3, find the number of distinct A/B inputs and naive logical input reads. Assume ideal one-time staging, then calculate the read-count ratio.
7. A 9 × 7 output uses hypothetical 4 × 4 tiles with complete padding. Find the number of tiles and useful-position percentage. Why is this not measured utilization?
8. Draw and label the conceptual relationship between a NVIDIA SM, its schedulers and Tensor Cores.
9. What is MFMA, and why is an AMD Matrix Core not interchangeable with a NVIDIA Tensor Core in a specification comparison?
10. Explain a systolic array using four cells. Why must corresponding K indices meet?
11. State the memory payload for 3 million FP32, FP16, BF16 and INT8 values separately. Does equal width imply equal numerical behavior?
12. Explain why FP32 accumulation does not reverse an error introduced when operands are rounded to FP16.
13. Which groups satisfy the teaching 2:4 zero-pattern rule: `[0,2,0,4]`, `[1,0,2,3]`, `[0,0,0,6]`? Does pattern validity alone establish instruction eligibility?
14. Dot product `[0,4,0,2]` with `[1,3,5,7]`. Calculate using all four terms and then selected nonzero terms. For two-byte weights and hypothetical one-byte metadata, find the compressed payload reduction.
15. Compare a 40 TFLOP/s dense FP32 peak and a 320 TFLOP/s sparse FP16 peak. What does the ratio mean, and what does it not mean?
16. Using the published rounded sparse FP16 peak rates in section 9, compute the MI300X/H100 SXM ratio. State at least four limitations.
17. A dense floating-point multiplication with M=200, K=500, N=400 has what nominal FLOP count? Estimate its compute time at an assumed achieved 2 TFLOP/s.
18. A workload moves 2 GB across a specified local-memory boundary at an assumed 250 GB/s. The compute phase would take 1 ms. Find the memory time and explain why faster arithmetic alone may not greatly improve execution.
19. A synthetic service spends 70 ms on eligible matrix work and 30 ms on other work. A 7× matrix speedup adds 5 ms of overhead. Find new latency and speedup.
20. A supported GPU is visible but a matrix-heavy model is slow and quality has changed. Propose at least three evidence requests and explain why changing the driver or assuming Tensor Core use is premature.

### 13.1 Solutions

1. A Tensor Core is NVIDIA specialized arithmetic hardware for supported matrix operations. It is not an independent general-purpose CPU instruction-processing core.
2. Individual arithmetic uses scalar operands; vector execution represents elementwise work across lanes; matrix instructions represent coordinated tile arithmetic and accumulation. Actual issue cycles depend on hardware.
3. First contribution `[[2,1],[4,2]]`; second `[[12,15],[0,0]]`; AB=`[[14,16],[4,2]]`.
4. D=`[[15,15],[6,5]]`.
5. Shape 3 × 2; 24 products; 18 textbook additions; 48 conventional FLOPs.
6. A has 12 and B has 12 inputs, 24 distinct positions; 48 products require 96 naive logical reads. Ideal staging reads 24 inputs, ratio 4. Actual lower-layer traffic is not measured.
7. ceil(9/4)=3 tile rows; ceil(7/4)=2 tile columns; 6 tiles, 96 positions, 63 useful outputs. 63/96=65.625%. Real implementations can handle edges differently and logical coverage is not a hardware metric.
8. SM scheduling resources issue eligible work to matrix or general arithmetic resources; registers and other memory resources provide operands. The diagram must be labeled conceptual.
9. Matrix fused multiply-add is a family of AMD matrix instructions. Matrix Cores are hardware resources; instruction forms, data types, throughput, groups and memory paths differ across architectures.
10. Cells receive matching operand pairs, update partial sums and forward values. A misaligned K pair would compute the wrong product; routing and timing are architecture dependent.
11. 12 MB, 6 MB, 6 MB, 3 MB (decimal payload only). FP16 and BF16 have different range and precision; INT8 is integer. Width does not establish quality.
12. The accumulator receives already approximated operands. More accurate accumulation cannot reconstruct discarded operand information.
13. First and third satisfy the teaching value rule; second does not. Hardware also needs the correct axis, encoding, formats, dimensions and software path.
14. 0+12+0+14=26; selected terms give 12+14=26. Dense payload 8 bytes; selected 4 + metadata 1 = 5 bytes; reduction 3/8=37.5%.
15. Ratio 8 of different synthetic peak modes, not a matched application comparison. Format, sparse eligibility, precision/quality, software and measurement differ.
16. 2,610/1,979≈1.31885 (about 1.32). Both figures are published peaks, not timings; the AMD figure is rounded; sparse representation, accumulator/compute semantics, actual software, shape, memory, power and quality remain relevant. Class EST, not OBS.
17. 2×200×500×400=80,000,000 FLOPs; divide by 2×10^12 = 0.00004 s = 0.04 ms. Assumed rate and compute-only boundary.
18. 2/250 s = 0.008 s = 8 ms. Memory alone exceeds compute time in the simplified model; the timing and overlap are not observed.
19. 70/7+30+5=45 ms. 100/45≈2.22× speedup at the assumed unchanged workload and quality.
20. Request exact device/software build support, operator and format/accumulator configuration, existing selected implementation evidence, matched stage timings, and reference-quality results. A visible device alone does not identify its execution path. Avoid destructive changes and keep missing facts UNKNOWN.

### 13.2 Formula and misconception reference

| Quantity | Formula / interpretation |
|---|---|
| Matrix accumulate | D=AB+C; output M × N |
| Classical products | MKN |
| Textbook AB additions | MN(K−1), for positive K and no prior C |
| Nominal dense floating-point work | 2MKN FLOPs, with two FLOPs per MAC |
| Padded output tile count | ceil(M/tile M) × ceil(N/tile N), for the assumed uniform grid |
| Ideal input staging count for one tile | MK+KN distinct input positions, under ideal one-time reuse |
| Payload | Element count × bytes per element, excluding other allocations |
| Arithmetic intensity | Operation count / traffic bytes at a named boundary |
| Compute time estimate | Work / matching achieved or assumed rate |
| End-to-end speedup | Baseline elapsed / new elapsed, matched boundary and quality |
| Sparse fraction | Zero positions / total positions; pattern eligibility is separate |

Common errors: treating a Tensor Core as a CPU core; treating one matrix instruction as one FLOP; assuming every matrix unit has a universal tile size; equating storage precision with accumulator precision; assuming 50% zeros implies supported structured sparsity; comparing sparse FP16 and dense FP32 peaks as matched performance; interpreting a peak as observed execution; assuming a supported format guarantees quality; assuming all model operators use matrix hardware. Correct these by identifying the exact operation, execution context and evidence.

## 14. Closed-book mastery verification and progression

### 14.1 Independent assessment

Complete these five tasks without consulting the solutions. Suggested scoring is four points per task (20 points total); this is a lesson-level self-check, not a replacement for the module's project or mastery rubric.

1. Draw three separate conceptual structures (SM/Tensor Core, CU/Matrix Core, TPU/MXU). Identify general arithmetic, specialized arithmetic, operand path and vendor-specific names.
2. For A=`[[3,2],[1,4]]`, B=`[[2,0],[5,3]]`, C zero, show both outer-product steps, final tile, exact textbook addition count and nominal FLOPs.
3. Explain the four numerical format roles. For the group `[2,0,5,0]`, state whether it satisfies the teaching pattern rule, what metadata represents and why modifying weights requires quality verification.
4. Compare a dense FP16 peak of 200 TFLOP/s and a structured-sparse FP16 peak of 400 TFLOP/s in a synthetic example. Calculate the ratio, identify the conditional nature of the sparse rate and list required matching conditions. Explain why this cannot prove 2× application speedup.
5. A synthetic service spends 90 ms on matrix work and 30 ms elsewhere. A 3× matrix improvement adds 6 ms. Compute end-to-end speedup and give two possible reasons that an actual system could differ. Label the evidence class and describe a safe follow-up without executing a workload.

### 14.2 Self-check key

1. Correct labels for all three structures, distinct roles and conceptual data paths; no claim of identical physical layout or universal array width.
2. Contributions `[[6,0],[2,0]]` and `[[10,6],[20,12]]`; result `[[16,6],[22,12]]`; four textbook additions and sixteen nominal FLOPs (eight products).
3. Storage, operand/compute, accumulation, output; the group satisfies the value rule, metadata locates retained positions; software/encoding constraints remain and quality must be checked against a reference.
4. Ratio two; sparse figure is conditional effective capacity, not matched achieved performance. Required comparison context includes exact operation/format, sparse representation, shape, implementation, timing scope and acceptable quality.
5. 90/3+30+6=66 ms; baseline 120 ms; 120/66≈1.82×. SIM. Actual data movement, selected implementation, numerical quality or other overhead could differ; request existing authorized evidence or retain UNKNOWN.

### 14.3 Readiness and remediation

Suggested lesson readiness: at least 16/20, with correct fundamental matrix arithmetic, vendor-specific distinctions, and correct dense/sparse evidence interpretation. Regardless of score, correct any claim that peak rates are measured results, that arbitrary zeros guarantee sparse acceleration, or that hardware support guarantees accuracy. If you cannot explain why the roadmap's 50/400 ratio is not application speedup, revisit sections 7–10. If the tile calculation is wrong, revisit L08 and section 3. If the execution diagrams are unclear, revisit L03–05 and sections 5–6. Repeat the affected task with different values, rather than copying the answer.

### 14.4 Learning journal and next step

Record your own explanation, three diagrams, first independent attempt, calculations, evidence classification, one misconception correction, engineering trade-off and mastery result in `learning-notes.md`. Keep SPEC, EST, SIM, OBS and UNKNOWN separate. The next lesson is `10-fp32-fp16-bf16-int8-and-precision-tradeoffs.md`, where you will learn the bit-level representation, range, precision and quantization concepts previewed here. Do not treat this lesson as evidence that a real GPU matrix implementation has been run or optimized. Progress only after you can explain the concepts and complete the required practice independently.
