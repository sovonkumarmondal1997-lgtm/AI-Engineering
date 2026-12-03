# Lesson 13 — Accelerators: TPU, NPU and AI ASICs Overview

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**File:** `13-accelerators-tpu-npu-and-ai-asics-overview.md`

---

## 1. Purpose, prerequisites and learning outcomes

So far, you have studied how a GPU executes parallel work, moves tensors through its memory hierarchy, performs matrix multiplication, uses different numerical formats and receives instructions from software. Lesson 12 explained how logical threads and blocks map onto finite execution resources. This lesson extends that reasoning beyond GPUs: **why would an engineer choose a different accelerator even when a GPU is available?**

An application needs correct results, not a particular brand of processor. A small speech recognition model on a battery-powered laptop may need modest latency and low energy consumption. A data-center training job may need large memory capacity, high sustained matrix throughput and communication between accelerators. A CPU may be the best place to perform a small irregular operation in either application. The task is to choose a compatible and efficient *system*, rather than the chip with the largest advertised number.

### 1.1 Prerequisite recall

| Earlier material | What to recall |
|---|---|
| Module 07: motherboard, buses and devices | SoC integration, device interfaces, memory controllers and power constraints |
| Lesson 01: CPU versus GPU | Latency, throughput, parallel work and end-to-end speedup |
| Lessons 02, 05–07 | Shared RAM, dedicated memory, local storage, bandwidth and transfer overhead |
| Lesson 08: matrix multiplication | Row-column products, MACs and the conventional `2MKN` FLOP count |
| Lesson 09: matrix units | General arithmetic versus specialized matrix data paths |
| Lesson 10: precision | FP32, FP16, BF16, INT8, accumulation and numerical-quality verification |
| Lesson 11: runtime layers | Framework, library, compiler, driver and device compatibility |
| Lesson 12: execution hierarchy | Logical work is different from physical hardware resources |

Before continuing, explain how two 2×2 matrices are multiplied, why 8 GB differs from 8 GB/s, and why detecting a device does not prove a model can run on it. Revisit the corresponding earlier lesson if necessary. No programming, calculus or formal machine learning course is required.

### 1.2 Learning outcomes

By the end of this lesson, you should be able to:

1. Distinguish CPU, GPU, TPU, NPU and AI ASIC terminology without treating the categories as mutually exclusive.
2. Explain how specialized matrix hardware can reuse operands and why scalar/vector resources remain useful.
3. Draw and trace a conceptual 2×2 systolic MAC array and verify its output with ordinary matrix multiplication.
4. Explain typical on-device NPU architecture and why its internal organization, supported data types and operators depend on the implementation.
5. Draw the software path from host/model through compiler or runtime to supported accelerator operators, including possible fallback or rejection.
6. Interpret device-specific memory, throughput, latency, precision, power and cost information without making unsupported cross-device comparisons.
7. Propose provisional accelerator choices for low-power offline speech inference and large dense training, with explicit unknowns and verification criteria.
8. Explain why a specialized accelerator is not universally faster, more efficient, cheaper or more private than a GPU or CPU.

### 1.3 Scope, safety and evidence

All calculations, graph assignments, diagrams and practical tasks can be completed using paper, an existing calculator or an existing plain-text editor in your authorized private workspace. No accelerator hardware, new software, cloud account, remote session, privileged access, purchase or paid resources are required. Do not install drivers, change firmware or power settings, compile or run models, allocate accelerator memory, perform stress tests or trigger resource exhaustion for this lesson. Do not collect device identifiers, credentials, personal recordings or unrelated process information. The speech examples use imaginary requests, not actual audio.

Use the module's evidence labels: **SPEC** = a documented specification or capability; **EST** = an estimate derived from stated assumptions; **SIM** = an invented configuration, data record or demonstration and arithmetic based entirely on it; **OBS** = an actual authorized observation; **UNKNOWN** = a fact not established. All worked timing, energy, workload and allocation scenarios below are SIM unless explicitly marked SPEC. A manufacturer specification is not an observation of your machine; an arithmetic estimate based on it is not a benchmark. Record any required but unavailable facts as UNKNOWN, not zero or unsupported by default.

The scope is foundational architecture and workload selection. Detailed XLA compilation, custom silicon implementation, cycle-accurate systolic timing, accelerator programming, training algorithms and distributed model training are deferred. The toy array trace uses abstract steps only, with no implied actual TPU clock frequency or physical dimensions.

---

## 2. What is an accelerator?

### 2.1 Start with the problem, not the processor

An accelerator is a hardware resource designed to perform some class of computation more efficiently than a chosen general-purpose implementation under suitable conditions. It can be a separate device, a unit integrated into a processor package, or a specialized part inside another processor. Acceleration is relative to a baseline and an objective: lower latency, greater throughput, lower energy per useful result or some combination.

Think of a general workshop versus a production line. A workshop can repair many kinds of objects using different tools; a production line can repeatedly perform a narrower sequence of operations efficiently. Changing the product might require reconfiguring the line or using the workshop. This analogy captures specialization, but real processors also have programmable control, memory limits, scheduling and software support.

A workload is the computation and data movement demanded by an application. A model is a mathematical mapping from inputs to outputs with learned parameters. A parameter (weight) is a numerical value used by the model. An operator is one computational operation in the model, such as multiplying matrices, adding a bias, reshaping a tensor or applying an activation (a mathematical transformation of intermediate values). An accelerator can execute only work for which it has a valid implementation. A full model is usually a combination of operators, not just one large matrix multiplication.

### 2.2 The terms describe different dimensions

| Term | Expansion | What the label tells you | What it does not tell you |
|---|---|---|---|
| CPU | Central Processing Unit | General-purpose instruction processing and system control | That it can never accelerate tensor operations |
| GPU | Graphics Processing Unit | Highly parallel programmable computation, originally oriented toward graphics | That every GPU supports training, CUDA or dedicated VRAM |
| TPU | Tensor Processing Unit | Google's family of purpose-built ML ASICs | A universal instruction interface, array dimension or precision support across generations |
| NPU | Neural Processing Unit | A vendor-dependent name for neural-network acceleration hardware | A standardized architecture, TOPS convention, power level or ability to train |
| ASIC | Application-Specific Integrated Circuit | Integrated circuit designed for a particular application/domain | One software API, a fixed level of programmability, a speed guarantee or one physical form factor |
| SoC | System on Chip | Integration of multiple functional blocks into a chip | Which processors share memory, support coherent access or meet a workload's requirements |

These are not five mutually exclusive alternatives. A TPU is an example of an AI ASIC. An NPU may be an ASIC-style functional block inside an SoC, or part of a separate accelerator. A GPU is itself specialized silicon with programmable execution resources; a CPU can include matrix or vector acceleration. In this lesson, **AI ASIC** refers to purpose-built domain-specific acceleration designs, not a claim that the other processor types cannot be implemented as application-specific integrated circuits. A Tensor Core inside an NVIDIA GPU is not the same device as a Google TPU, despite the similar names. Google's TPU documentation also uses the name TensorCore for an architectural processing unit within a TPU; always identify the vendor and context.

### 2.3 Three independent design decisions

When comparing systems, separate these dimensions:

- **Computation:** general instructions, programmable parallel workers, or specialized matrix/dataflow operations.
- **Integration:** accelerator on the same SoC/package as the CPU, discrete card/module, or an accelerator accessible through a data-center host.
- **Software interface:** native instruction set, runtime API, precompiled library, model graph compiler or a combination.

A laptop may contain CPU, integrated GPU and NPU; a server may contain CPU and discrete GPU or TPU devices. Different execution resources can be present simultaneously. The same model might be supported on several of them, but its execution plan and numeric behavior need not be identical.

```text
A heterogeneous system (conceptual; not one product)

 Application / model
          |
 Framework and device selection
          |
  +-------+--------------+----------------+
  |                      |                |
 CPU backend         GPU backend      NPU backend
  |                      |                |
 CPU resources       GPU resources    Neural accelerator
  |                      |                |
  +--------- memory and data paths -------+

 Alternative deployment: host CPU + TPU backend + TPU device memory
```

The paths in this diagram describe choices, not simultaneous execution or guaranteed sharing. A runtime may use one device or partition a workload across multiple devices. Physical memory arrangements must be established separately.

---

## 3. Why specialization can improve efficiency

### 3.1 From individual operations to a regular dataflow

Recall a dot product: `2 × 5 + 3 × 7 = 31`. A matrix multiplication contains many dot products. On a general processor, instructions load operands, perform arithmetic and update results. Caches, vector instructions and out-of-order execution can make this efficient. A GPU adds many parallel workers and can use matrix units for supported operations. A purpose-built accelerator can dedicate a greater fraction of its design to particular dataflows, reuse and formats.

Specialization can reduce the overhead of fetching and decoding instructions, moving intermediate data long distances, or repeatedly loading the same values from external memory. It can increase the number of useful arithmetic operations per unit of area or energy. It is not an automatic improvement: narrow operator coverage, irregular memory accesses, idle processing elements, precision conversion or host communication can erase the benefit.

A multiply-accumulate (MAC) computes a running sum `S_new = S_old + a × b`. An array of MAC processing elements (PEs) provides many places for such updates. Data may flow between neighboring elements instead of being repeatedly fetched independently by each one. Different array designs retain different operands or partial sums locally; these are design choices, not universal rules.

### 3.2 Components and responsibilities

| Conceptual component | Responsibility | Why it matters |
|---|---|---|
| Matrix arithmetic array | Performs many multiply-accumulate contributions | Regular dense numerical work can expose parallelism |
| Scalar control resources | Address generation, loop/control decisions, housekeeping | An application cannot be reduced to matrix arithmetic alone |
| Vector arithmetic resources | Elementwise transformations, activation and reduction-related work | Non-matrix operations also contribute to total execution time |
| Local registers or accumulators | Hold intermediate operands and sums | Reduce unnecessary movement of intermediate values |
| Local SRAM / buffers | Stage tiles or intermediate tensors close to arithmetic | Reuse data and reduce external memory traffic |
| External memory and controllers | Store larger weights, inputs, outputs and workspace | Capacity and bandwidth can limit supported workload size and rate |
| Interconnect / host interface | Moves commands and data, connects resources | Transfers and synchronization can dominate short workloads |
| Firmware / runtime / compiler support | Coordinates supported computation on hardware | A physical unit cannot be used effectively without a valid software path |

SRAM means static random-access memory, a memory technology often used for on-chip buffers and caches. DRAM means dynamic random-access memory, often used for larger capacity. HBM is stacked DRAM connected with wide package-level interfaces, as discussed in lesson 06. On-chip storage is limited; even a very efficient array must eventually receive data and produce results.

### 3.3 A simple reuse argument (SIM)

Suppose two different output cells each need the same four input values, with different weights. Fetching four inputs separately for each cell creates eight logical input reads. Staging the four shared values once and reusing them reduces the modeled external input reads to four. This is a 2× read-count ratio, or a 50% reduction in this portion of logical reads. Weight reads, output stores, staging operations and cache behavior are not included. This is not a claim of twice the application speed or half the total energy.

The lesson 05 distinction still applies: logical accesses, actual memory transactions and achieved bandwidth are different. Both GPUs and specialized AI accelerators can exploit reuse. The question is how the architecture and implementation deliver operands for the particular workload.

---

## 4. Google TPU architecture

### 4.1 What a TPU is

Google's Tensor Processing Unit is a family of custom-designed ASICs for machine learning. Early TPUs targeted neural-network inference; later Cloud TPU generations support training as well as inference. The capabilities are not identical across generations. This historical development illustrates that specialization is a design direction rather than a single unchanging circuit.

A TPU system includes the host and device environment, supported software and device memory. The host still handles application orchestration and parts of the overall pipeline. Model computations are lowered into hardware-supported instructions by a compiler/runtime path. Cloud TPU workflows commonly use XLA (Accelerated Linear Algebra) through supported framework integrations. XLA is a compiler technology, not a physical arithmetic unit or a substitute for a device driver.

### 4.2 Major TPU components (vendor-specific)

Google describes TPU TensorCores containing one or more matrix multiply units (MXUs), vector resources and scalar resources. The exact number and design depend on the generation. Selected generations include SparseCores for suitable sparse or embedding-related operations. An embedding is a numerical vector representing an item, such as a word or category; its lookup and movement can be quite different from dense multiplication.

```text
Host CPU / system RAM
        |
  supported runtime and compiled instructions
        |
  +---------------- TPU chip -------------------+
  |                                              |
  |  TensorCore (conceptual)                      |
  |  +----------------------------------------+  |
  |  | Scalar: control, addresses             |  |
  |  | Vector: activations, general arithmetic|  |
  |  | MXU: matrix multiply-accumulate array  |  |
  |  | Local buffers / accumulators           |  |
  |  +----------------------------------------+  |
  |      memory interfaces / data paths          |
  |  Optional generation-specific resources     |
  +-------------------+--------------------------+
                      |
             Attached device memory (HBM)

  Other accelerator chips may connect through specialized links.
```

This diagram is functional, not a literal floorplan. It does not show the number of processing units, their physical arrangement, all execution paths or the supported instructions of a particular TPU generation. HBM and optional SparseCores refer to applicable Cloud TPU designs; do not generalize them to every ASIC.

### 4.3 Why vector and scalar resources are needed

Consider a simplified neural model layer:

1. Multiply a matrix of input values by a matrix of weights.
2. Add an offset (bias) to each result.
3. Apply an activation, for example replace negative results with zero.
4. Move the output to the next layer.

The matrix operation is a natural candidate for matrix hardware. The addition and activation may use vector resources or be incorporated into a supported fused implementation. Scalar resources can help compute addresses or control execution. The exact mapping is determined by the compiler and hardware. It would be inaccurate to say the MXU performs every operation of every model.

### 4.4 Precision and memory

Cloud TPU documentation describes BF16 matrix inputs with FP32 accumulation for supported operations. Other types and instructions vary across generations. A BF16 storage format does not necessarily define the accumulator or output type. The same caution from lessons 09–10 applies to all accelerators: verify supported operand/accumulator formats, quality, and the particular backend.

TPU device memory holds weights, activations (intermediate numerical results), and other runtime data. Training also needs additional state to update weights. An accelerator's local memory is not the host RAM, and capacities across chips must not be added as though they were one automatically usable allocation. Lesson 14 extends this topic to communication; lesson 15 formalizes training versus inference resource profiles.

---

## 5. Systolic arrays — follow the data through the MAC cells

### 5.1 A beginner-friendly model

A systolic array is a regular arrangement of processing elements that exchange data in a coordinated pattern. Values can be passed from one cell to its neighbor, allowing reuse through short, repeated data paths. Think of a row of workers passing material along while each performs a small operation. The term does not prescribe one unique dataflow, accumulator placement, array size or instruction schedule.

We use a **synthetic output-stationary 2×2 array**: each cell retains its own partial output sum, A operands travel right and B operands travel down. In this simplified model an operand advances one cell per abstract step. A cell updates its sum only when the matching A and B values for the same inner-dimension index arrive together. The input streams are staggered to make that happen. This is an illustrative trace of a valid matrix dataflow, not an implementation specification for a TPU or any other chip.

### 5.2 Problem and expected output (SIM)

```text
A = [ 1  2 ]       B = [ 5  6 ]
    [ 3  4 ]           [ 7  8 ]

C = A × B
C00 = 1×5 + 2×7 = 19
C01 = 1×6 + 2×8 = 22
C10 = 3×5 + 4×7 = 43
C11 = 3×6 + 4×8 = 50

C = [ 19  22 ]
    [ 43  50 ]
```

The zero-based output subscripts indicate row and column. Each cell corresponds to one output element, rather than one of the input matrices. There are eight multiplication contributions and four textbook additions. Using the conventional zero-initialized MAC model, eight MAC updates correspond to 16 nominal FLOPs for floating-point arithmetic. These two arithmetic-count conventions differ, as explained in lesson 08.

### 5.3 Array layout and input staggering

```text
                   B column 0       B column 1
                    5, 7           -, 6, 8
                      |                |
                      v                v
A row 0: 1, 2 ---> [ PE00 ] ------> [ PE01 ] --->
                      |                |
                      v                v
A row 1: -,3,4 --> [ PE10 ] ------> [ PE11 ] --->
                      |                |
                      v                v

Each PE: retain S, update S <- S + A_operand × B_operand
All sums begin at 0. '-' is an empty slot, not a data value.
A moves right; B moves down. Each neighbor hop takes one abstract step.
```

Why stagger the inputs? The first A value for row 1 takes an additional step to meet the corresponding B value that must travel down from row 0. Likewise, the first B value for column 1 is delayed to meet the A value that travels right from column 0. Without appropriate ordering, a cell could multiply mismatched values.

### 5.4 Trace each abstract step

| Step | PE00 update | PE01 update | PE10 update | PE11 update | Accumulators after step: 00, 01, 10, 11 |
|---:|---|---|---|---|---|
| 0 | 1×5 = 5 | — | — | — | 5, 0, 0, 0 |
| 1 | +2×7 = 14 | 1×6 = 6 | 3×5 = 15 | — | 19, 6, 15, 0 |
| 2 | — | +2×8 = 16 | +4×7 = 28 | 3×6 = 18 | 19, 22, 43, 18 |
| 3 | — | — | — | +4×8 = 32 | 19, 22, 43, 50 |

Check one value's route: A00 = 1 enters PE00 at step 0, where it meets B00 = 5. At step 1, the same A value reaches PE01 and meets B01 = 6. B00 = 5 also travels down to PE10 at step 1 and meets A10 = 3. The single injection of each of these values into the toy array supplies two products.

The active MAC update counts per step are 1, 3, 3 and 1. Their sum is 8. The toy schedule has 4 cells × 4 steps = 16 possible update slots; 8/16 = 50% of those slots are used. This is a synthetic *finite trace* slot fraction, not actual TPU utilization, achieved throughput or a bound for long streamed workloads. Fill and drain effects are visible when the computation is small. A real implementation may use different dataflow, overlap tiles, vectorized MACs, buffering and pipelining. No actual clock cycle count follows from this example.

### 5.5 Why the array can be useful

Without reuse in the simple direct model, eight products would each need two operand values, or 16 logical operand demands. Here four A values and four B values enter the array, for eight input injections, with reuse via forwarding. This reduces the modeled injection count by 50% compared with independently supplying each product. It does not establish eight physical DRAM accesses: fetching, caching, broadcasting, packing and memory transaction granularity affect real traffic. Final output writes and partial sum storage also matter.

In a larger model, matrix dimensions may not fit one array-sized tile. The compiler divides work into pieces and combines results. Partial tiles can leave execution capacity unused or require padding, as discussed in lesson 09. The size of the working tiles and data formats determine how effectively local buffers are used. A specialized array remains limited by the surrounding system.

---

## 6. NPU architecture and on-device AI

### 6.1 What is a neural processing unit?

NPU is a broad name for hardware designed to accelerate neural-network operations. Many client and embedded NPUs emphasize low-energy inference, but the label alone does not establish inference-only operation, the exact internal architecture or supported numeric types. Some accelerators described as NPUs target different power and workload envelopes. A product's documentation, rather than the acronym, determines capabilities.

A common client setting is a heterogeneous laptop processor containing CPU, integrated GPU and NPU resources. Intel's AI PC ecosystem is an example: the NPU is intended for efficient local AI tasks, while the CPU and GPU remain available for other work. An NPU may be integrated with the host's memory system, yet still use dedicated local buffers and have specific allocation limits. Shared physical memory does not guarantee free copying, identical addressing, unrestricted coherence or access to every byte of RAM.

### 6.2 Conceptual NPU design

```text
SoC / client platform (illustrative, not a vendor floorplan)

 +---------+    +----------+       +-------------------------+
 | CPU     |    | iGPU     |       | NPU                     |
 | Control |    | Parallel |       | Command/control logic   |
 | and OS  |    | compute  |       |     |                   |
 +----+----+    +----+-----+       | Tensor/compute engines  |
      |              |             |     |                   |
      |              |             | Local buffers / SRAM    |
      |              |             |     |                   |
      |              |             | Data-movement interface |
      |              |             +----------+--------------+
      |              |                        |
      +--------------+------------------------+
                System fabric / memory controller(s)
                               |
                        Shared system RAM
```

The NPU box describes possible functional roles, not a required universal design. Some implementations include matrix arrays, vector units, specialized convolution operations or other compute engines; others organize them differently. Local storage can retain temporary values and limit traffic to shared memory. The host and the accelerator coordinate through the supported operating system, driver and runtime. Concurrent CPU, GPU and NPU activity can contend for shared memory bandwidth, thermal budget or platform power.

### 6.3 Example: offline speech recognition

Imagine a laptop application transcribes a short spoken command without contacting a server. A simplified flow is:

```text
Local audio buffer (imaginary input)
  -> CPU or supported preprocessing: form numerical features
  -> NPU, GPU or CPU: supported neural-network operations
  -> CPU or supported decoding: interpret model outputs
  -> Display text or local action
```

A numerical feature is a value derived from raw data to help a model process that data. Preprocessing could turn audio samples into a suitable input representation. Decoding converts the numerical output into useful text or symbols. These operations are not universally assigned to CPU or NPU; the supported model and runtime determine placement.

An NPU may reduce sustained power for supported inference, allowing the CPU to perform other tasks. A CPU can still be preferable for a small irregular workload or an unsupported operator. An integrated GPU may offer a suitable alternative with more flexible computation. A discrete GPU may be useful for heavier models, but may not fit the desired battery or thermal envelope.

Local execution can reduce the need to transmit private data, improve offline availability and remove network round trips. It does **not** by itself guarantee privacy: the application may still log, synchronize or send telemetry, store sensitive data, or rely on network-dependent services. Verify the entire application data flow and permission policy. A locally running model can also be incorrect; offline availability is separate from model quality.

### 6.4 Concrete vendor example (SPEC)

Intel's Core Ultra 7 258V product specification lists an Intel AI Boost NPU rated at 47 peak INT8 TOPS. The same product sheet lists 115 overall peak INT8 TOPS, a different scope. Its integrated GPU is listed at 64 peak INT8 TOPS. These are vendor-published theoretical figures, not observed application throughput. Do not assign the 115 figure to the NPU, or assume that all processors can be combined at their peaks to run a single graph. The published peak line does not establish all details of a model's usable dense or sparse arithmetic convention. The supported runtime, operator, shapes and actual memory availability remain separate questions.

For Intel NPU inference, OpenVINO offers a device backend on supported configurations. Its documented feature availability and shape support depend on the release, platform and driver. For example, the OpenVINO 2026 NPU documentation describes dynamic-shape support as experimental and heterogeneous execution as limited to certain models. That is an example of version-specific restrictions, not a timeless rule that every NPU requires static shapes or always falls back to CPU. A dynamic shape is a dimension that may vary between inputs or at execution time.

---

## 7. AI ASICs, programmability and accelerator classes

### 7.1 ASIC does not mean fixed-function only

An ASIC is designed for a particular application or class of applications. Some blocks perform a fixed function; others execute programmable instructions over many workloads within a domain. A purpose-built AI ASIC can use a compiler to map different neural models to its arithmetic resources. Its silicon may be fixed at manufacture, but software can often change which operations and dataflows are executed within supported limits.

Compare a fixed video-decoding block with a programmable AI matrix engine: both can be specialized silicon, but the latter may implement many combinations of numerical operations. The degree of flexibility varies. An FPGA (Field-Programmable Gate Array) is different: it provides configurable logic and interconnect that can be configured after manufacture. It is mentioned here to clarify terminology, not as a new hardware-design curriculum. Do not confuse FPGA configuration with loading a model onto an ASIC.

### 7.2 Other data-center AI ASIC examples

AWS Trainium and Inferentia are examples of purpose-built AI accelerators available through supported AWS infrastructure. The Neuron software ecosystem provides compiler, runtime and framework integration for eligible workloads. Trainium is oriented toward training and can also serve supported inference workloads; Inferentia is oriented toward inference. Capabilities, supported models and exact software combinations depend on the device generation and Neuron release. A general model file or CUDA binary cannot simply be assumed to execute on these devices.

No account setup, provisioning or use of these services is needed to understand the architecture. Cloud names describe deployment environments, not the algorithm or the precise hardware inside every host. Costs, regions and available instances are outside this lesson's specification examples.

### 7.3 Comparison of the main device classes

| Dimension | CPU | GPU | Google TPU | Client/edge NPU (typical) | Other AI ASIC |
|---|---|---|---|---|---|
| Design emphasis | Flexible control and instruction streams | Programmable parallel arithmetic, often matrix units | ML matrix/dataflow acceleration with auxiliary compute | Efficient supported neural operations in a constrained platform | Domain-specific workloads |
| Work example | Parsing, preprocessing, small inference | Dense training, inference, simulation | Supported training and inference | Speech, vision, always-on tasks | Supported training or inference by product |
| Software path | Native instructions and CPU libraries | CUDA/ROCm or other supported backend | XLA and supported framework/runtime | Vendor runtime, graph compiler or provider | Vendor-specific compiler and runtime |
| Data types | Architecture and instructions determine support | Hardware and kernels determine support | Generation and operation specific | Implementation and operator specific | Design and software specific |
| Memory | System RAM, caches, registers | Shared RAM or dedicated memory plus local storage | Device memory and local buffers in documented systems | May use shared RAM plus local storage | Product-specific physical arrangement |
| Power constraints | Device/platform and workload specific | Mobile to server; wide range | Data-center system envelope in Cloud TPU | Often battery or thermal constrained | Product-specific |
| Flexibility | Broad general computation | Broad parallel programmable work | Strong in supported ML operations | Often narrower operator/shape coverage | Varies by design |

This table states tendencies and examples, not exclusive rules. It is not a ranking. All classes can be appropriate if the workload and implementation match. CPU and GPU resources often remain useful alongside a dedicated accelerator.

---
## 8. Model graphs, compiler ecosystems and operator support

### 8.1 What is a model graph?

A model graph is a representation of computational operations and the dependencies between them. Think of a flowchart whose boxes represent numerical operations and whose arrows carry tensors. The same model may be expressed in a framework's native representation or an interchange format such as ONNX (Open Neural Network Exchange). An interchange format describes operations and data; it does not guarantee that all devices implement them.

Consider this synthetic graph:

```text
Input X -> [A: matrix multiplication] -> [B: activation]
        -> [C: custom numerical transform] -> [D: matrix multiplication]
        -> Output Y
```

The diagram represents a single chain: each arrow consumes the result of the previous box. In a general graph, operations may branch, merge, or require multiple inputs. For this example, define C as a transform that the hypothetical NPU backend cannot implement. A and D have supported matrix shapes and formats; B is supported. These are stipulated SIM facts, not claims about particular real operators or products.

### 8.2 From graph to execution plan

A compiler transforms a representation into instructions or another executable form for a target device. A runtime manages execution, device access, memory and result delivery. Some systems compile ahead of time; others compile or specialize at runtime, use prebuilt operators, or combine these approaches. An execution provider (EP) or device backend is software connecting a framework/runtime to hardware-specific implementations. It is not the accelerator itself.

```text
Model + input shape + requested numeric format
                        |
              Framework / model graph
                        |
              Backend / compiler/runtime
                        |
       Check supported operators and constraints
               /                 |                  \
   All supported          Partial support       No valid plan
          |                      |                   |
   Device executable     Partition / fallback   Reject or use a
          |              if allowed and valid    different backend
          |                      |
     Driver + hardware     CPU/GPU/NPU paths
               \                 /
             Correct result + completion
                        |
             Quality / performance checks
```

Conceptual flow, not a guarantee of automatic fallback. A compiler can lower an apparently unsupported operator into supported primitives, combine operators, or reject a graph. Some systems can partition into device-specific subgraphs; others require a whole supported graph or reject the selected path. Even a graph containing individually supported operators may have unsupported combinations, layouts, shapes or memory requirements.

Examples of ecosystems include CUDA and ROCm for supported GPUs, XLA-based TPU execution, OpenVINO on supported Intel devices and AWS Neuron on supported Trainium/Inferentia. ONNX Runtime can assign graph nodes or subgraphs to registered execution providers based on their declared capabilities. A supported provider and its dependencies must actually be present. These examples are not interchangeable runtimes. An ONNX model accepted by one provider may need conversion, compilation or another provider on a different platform.

### 8.3 Graph partitioning and fallback (SIM)

Suppose A, B and D are supported on an NPU, C is only supported on the CPU, and the runtime permits this exact partition. The resulting graph has two NPU segments and one CPU segment:

```text
 CPU input
     |
     v
 NPU segment 1: A -> B
     |
     | intermediate tensor crosses execution boundary
     v
 CPU segment: C
     |
     | next intermediate tensor crosses execution boundary
     v
 NPU segment 2: D
     |
     v
 CPU consumes output
```

There are two internal device transitions (NPU→CPU and CPU→NPU), plus the initial handoff and final result boundary if counted in the full application. These transitions do not necessarily imply physical copies on a shared-memory platform. They may entail synchronization, layout conversion, cache management, copies or runtime dispatch. Verify which operations actually occur. A device can appear to be available while almost all expensive work executes elsewhere.

A fallback policy determines whether execution may use another backend. If all-NPU execution is mandatory and C has no valid NPU implementation, this route is rejected. If CPU fallback is allowed but the CPU cannot implement C either, the plan also fails. If an allowed alternative implements the transform but changes task quality beyond tolerance, it is unacceptable. Support, permission and correctness are separate conditions.

### 8.4 Calculate the hidden cost of fallback (SIM)

Use a sequential single-request model; all timings include the specifically named phases and no overlaps. All candidate paths produce the same acceptable result for this exercise.

| Phase | CPU-only | Partitioned NPU + CPU |
|---|---:|---:|
| A | 14 ms | 3 ms |
| B | 4 ms | 1 ms |
| C | 8 ms | 8 ms |
| D | 14 ms | 3 ms |
| Two internal transitions | 0 ms | 2 × 4 ms |
| Additional initial/final handoff and dispatch | 0 ms | 2 ms |
| Total | 40 ms | 25 ms |

The partition's arithmetic time is `3 + 1 + 8 + 3 = 15 ms`. The transition and other handoff overhead is `8 + 2 = 10 ms`. Total = `25 ms`; speedup = `40/25 = 1.6×`. The three supported operators take 32 ms on the CPU and 7 ms on the NPU, a local speedup of approximately 4.57×. The application speedup is smaller. The supported fraction by operator count is 3/4 = 75%; that is not the fraction of elapsed time or arithmetic work.

If each internal transition instead takes 12 ms, total becomes `15 + 24 + 2 = 41 ms`. The hybrid path is slower than CPU-only even though its individual accelerated operators remain faster. For symmetric transition cost `d` in ms, `T_hybrid = 17 + 2d`. Equality with 40 ms occurs at `d = 11.5 ms`. To be strictly faster under these assumptions, `d < 11.5 ms`. This is a simple break-even model, not a timing prediction.

### 8.5 Compatibility record for a real design

Before selecting a deployment target, collect only necessary, permitted facts from documentation. Record the exact model/version, operator set, representative input shapes, precision and quality requirements; the exact accelerator generation, OS, driver, framework build, backend/compiler/runtime versions; allowed device assignment and fallback policy; per-device memory requirements and available budget; and whether local/offline operation is supported. Mark unknowns explicitly. Compatibility tables are release-specific. A model format, a device marketing name or an installed driver cannot substitute for a complete combination check.

A build-time compilation success is useful evidence, but not proof of performance, correctness on all representative inputs, or runtime availability on another machine. A model may need a compiled artifact specific to a target. Compiled artifact portability across releases or different devices is not guaranteed. Later practical studies will cover these processes; for now, do not compile or run the model.

---

## 9. Interpreting specifications, memory and performance

### 9.1 Rate units and comparison rules

A FLOP is a floating-point operation; FLOP/s is a rate. TFLOP/s denotes `10^12` floating-point operations per second. TOPS denotes `10^12` operations per second, with the operation type and convention supplied by the measurement. Integer operations are not floating-point operations. A MAC is often counted as two arithmetic operations, but verify the convention for each published figure. A dense matrix peak and a structured-sparse peak are not equivalent rates unless the conditions and counting definitions are aligned.

A theoretical peak is a maximum rate under specified hardware assumptions. It is not a measured model rate. If the same floating-point computation requires `F` nominal FLOPs and the relevant ideal peak is `P` FLOP/s, the ideal compute-only time is `F/P` seconds. This is meaningful only if the numerator's operation convention and the peak's precision, density and operation class are compatible. It ignores memory, shape padding, kernel launch, queueing, synchronization, data preparation and other operators.

**SIM worked example:** A dense BF16 matrix phase has 60 trillion nominal FLOPs, and an imaginary accelerator supports 120 TFLOP/s for that same convention. Ideal compute-only time = `60/120 = 0.5 s`. If we assume 40% of that peak is achieved, the rate is 48 TFLOP/s and computation time is `60/48 = 1.25 s`. If additional sequential work takes 0.25 s, the modeled total is 1.50 s. Neither rate nor latency has been measured. Do not multiply such ratios from different devices to claim a real workload speedup.

### 9.2 Read published device-specific specifications (SPEC)

The following are selected documented examples, not an exhaustive inventory, a ranking or purchase advice. Preserve published capacity unit labels. Use the exact product variant, not a family-wide generalization.

| Exact device or component | Memory capacity and peak local memory bandwidth, as published | Selected advertised computation rate | Important qualification |
|---|---|---|---|
| NVIDIA H100 SXM GPU | 80 GB; 3.35 TB/s | 1,979 TFLOP/s BF16 Tensor Core | With structured sparsity; not a dense BF16 number |
| AMD Instinct MI300X GPU | 192 GB HBM3; 5.3 TB/s | 1.3 PFLOP/s BF16; 2.61 PFLOP/s BF16 with structured sparsity | Separate rounded dense and sparse figures; not interchangeable |
| Google Cloud TPU v6e (Trillium), per chip | 32 GiB HBM; 1,638 GB/s | 918 TFLOP/s BF16 peak | Per-chip figure; no assertion here of a matching sparsity convention |
| Intel AI Boost NPU in Core Ultra 7 258V | NPU-specific usable memory/bandwidth UNKNOWN from the selected peak line | 47 peak INT8 TOPS | NPU-specific rate, not the 115 overall processor peak TOPS; exact workload conditions not established here |

A PFLOP/s is `10^15` FLOP/s, so 1.3 PFLOP/s = approximately 1,300 TFLOP/s. The rounding of the original number is retained. A capacity of 32 GiB is `32 × 2^30 = 34,359,738,368 bytes`, or about 34.36 decimal GB. Published GPU capacities in GB above are reported as printed; do not assume their exact byte capacity from labels alone. A published bandwidth in TB/s is converted using decimal prefixes unless the specification declares otherwise. For example, 3.35 TB/s = 3,350 GB/s using decimal units. This does not mean the host-device link can transfer data at 3,350 GB/s.

Do not divide 1,979 BF16 sparse TFLOP/s by 47 INT8 TOPS to estimate the speedup of a model. The data types, operation conventions, device roles, power envelopes and workloads differ. Do not divide a chip's peak rate by the entire processor's advertised power and call the result measured inference efficiency. The NPU memory capacity is not inferred from the processor's maximum system RAM. Do not compare a whole TPU slice against one GPU without identifying device count and memory distribution.

### 9.3 Memory budgeting before performance (SIM)

Weights are not the only memory consumers. Suppose an imaginary offline model has 400 million weights, stored as INT8, with 20 MB of quantization metadata, 180 MB of intermediate buffers, 100 MB of runtime workspace and a separate 100 MB planning reserve. All quantities use decimal units. The weights alone require `400,000,000 × 1 = 400 MB`. Total committed planning budget = `400 + 20 + 180 + 100 + 100 = 800 MB`. If the independently established synthetic device allocation budget is 900 MB before these items, the remaining headroom is 100 MB. The plan fits conditionally. With only 700 MB of budget, it exceeds the budget by 100 MB. Actual memory layout, fragmentation, lifetime overlap, backend limitations and shared-system contention may alter allocation success. The budget assumes simultaneous coexistence of all listed items; a real memory planner may reuse buffers.

If the same number of weights were stored as BF16, weights alone would require 800 MB, but a separate full budget is needed. Do not reuse INT8 metadata, workspace or intermediate-buffer assumptions without evidence. A smaller format is not automatically acceptable; verify operator support, accuracy and conversion overhead. Training will require its own resource ledger, covered in lesson 15.

### 9.4 Latency and throughput are independent objectives (SIM)

An accelerator completes a batch of 16 requests in 80 ms, measured from batch dispatch to batch completion in our synthetic example. Batch throughput is `16/0.080 = 200 requests/s`. Batch service latency is 80 ms; it is not automatically 5 ms per request. If each request enters at the start and completes only at batch completion, each experiences 80 ms of service time. Real request latency also includes arrival, waiting and pre/postprocessing. A competing route handling a single request in 20 ms may be preferable for a strict interactive deadline even if its serial throughput is only 50 requests/s.

---

## 10. Power, energy, quality and cost

### 10.1 Power is not energy

Power is a rate of energy use. One watt (W) is one joule per second. Energy is measured in joules (J), watt-hours (Wh) or kilowatt-hours (kWh). If average power `P_avg` is known over a time interval `t` in seconds, energy is `E = P_avg × t`. If power varies, the average must correspond to the same interval. Do not confuse thermal design power, a power limit, maximum turbo power or a rated supply with measured average electrical power.

**SIM comparison:** Suppose two complete local execution routes have equal accepted task quality and use the same input and measurement boundary. Route N has average system power of 2 W over 40 ms; route G uses 6 W over 20 ms. Energy N = `2 × 0.040 = 0.08 J`; energy G = `6 × 0.020 = 0.12 J`. G has half the latency; N uses one-third less energy per request (`(0.12−0.08)/0.12 = 33.33%`). If the required deadline is 30 ms, N fails the deadline and cannot be chosen merely because it uses less energy. If the deadline is 50 ms and all other gates pass, N may be preferable for an energy-sensitive application. These powers and timings are invented teaching data, not realistic guarantees for any product.

For 1,000 sequential completed requests under the same assumptions, N uses 80 J and G uses 120 J over the modeled active intervals, excluding idle and background energy not already counted. If the workload is continuous, measured total energy must include the relevant idle and transition periods too. If measuring only accelerator chip power rather than full system power, label the boundary; these are not directly comparable measurements.

### 10.2 Throughput per watt and quality-qualified results

For a sustained workload completing `Q` accepted results per second at average system power `P`, `Q/P` is results per joule (equivalently throughput per watt). For example, 50 requests/s at 10 W gives 5 requests/J and 0.2 J/request if all requests meet the acceptance criterion and the window is consistent. With failures or incorrect outputs, report them separately and calculate per accepted result if that is the decision metric. A benchmark must specify its model, inputs, batch/arrival scenario, numerical quality criterion, software, device count, time boundary and power boundary.

Use the same quality threshold before comparing rates. Suppose a synthetic test contains 200 labeled speech examples. CPU gets 194 correct and NPU gets 188 correct. Accuracy = 97% and 94% respectively. If the stipulated minimum is 96%, the NPU route fails; 94% cannot be treated as equivalent to 97% because its throughput is higher. Real speech evaluation may instead require word error rate or a more appropriate metric. This invented classification-style accuracy example teaches acceptance logic, not a speech benchmark methodology.

### 10.3 Hypothetical infrastructure cost (SIM)

Suppose a data-center accelerator route costs 2.40 currency units per billed hour and completes 60 quality-qualified requests per second continuously throughout that hour. It completes `60 × 3600 = 216,000` accepted requests. Compute cost per 1,000 accepted requests = `2.40/216,000 × 1000 ≈ 0.01111` currency units. If effective productive time drops to half the billed hour while active throughput remains the same, accepted requests become 108,000; cost per 1,000 becomes approximately 0.02222. This excludes other billing components (host, storage, network, software, idle costs not represented in the hour, and operational overhead). These are invented rates, not current cloud prices or spending instructions.

Local hardware also has cost: acquisition, electricity, maintenance, staff time and replacement. An existing NPU may avoid renting another device, but the porting and validation effort can be expensive. A theoretically cheaper accelerator can be economically worse when software changes, fallback or reliability reduce productive throughput. Never acquire hardware or cloud capacity merely to complete this conceptual exercise.

### 10.4 How to read a benchmark record

A useful externally published benchmark specifies the tested hardware, software, model and workload scenario, and whether numerical quality met the benchmark requirement. Standardized benchmark suites such as MLPerf provide scenario-specific metrics and distinguish full-system wall power measurements from unmeasured TDP ratings. Benchmark results apply to their tested conditions, not every workload. Record published results as externally reported benchmark evidence with their conditions; do not label them OBS from your own device. Detailed profiling and controlled benchmark design are deferred to module 17.

---

## 11. Workload placement, trade-offs and safe troubleshooting

### 11.1 A decision framework

Start with hard requirements, then compare eligible routes. Do not rank devices solely by peak compute.

| Decision gate | Evidence required | What to do if absent or failed |
|---|---|---|
| Intended task | Inference or training, input shape, output, expected model quality | Define task; UNKNOWN if missing |
| Platform and software | Exact device, OS, backend, driver, version and permissions | Reject known incompatibility; otherwise record pending |
| Operator and format support | Whole graph or allowed valid partition, input shapes, precision | Reject unsupported required operator unless allowed alternative is established |
| Memory | Allocation budget, simultaneous model/workspace buffers and reserve | Reject definite non-fit; unknown capacity remains pending |
| Data governance | Offline/network requirement, data handling, permitted fallback target | Reject disallowed data path |
| Correctness | Task-specific quality and result tolerance on representative inputs | Reject if below threshold; do not trade required quality for speed |
| Performance | End-to-end latency, throughput and energy using matched conditions | Require measurements later; use SIM/EST only for preliminary reasoning |
| Operational feasibility | Reliability, software maintenance, acquisition or service cost | Compare eligible options; include integration cost |

A necessary condition is not a weighted preference. An unsupported model or a prohibited data path is not made acceptable by higher TOPS. A documented candidate has not yet passed execution or performance acceptance merely because all documentation checks look favorable.

### 11.2 Scenario A — offline low-power speech inference (roadmap)

The application must work without network access, process short speech requests within a deadline, meet task-quality requirements and limit energy usage. A client NPU is a plausible provisional candidate if it implements the model's operators and shapes and the local backend works offline. An integrated GPU or CPU is a viable alternative. The CPU can handle pre/postprocessing or the full model if small enough. Do not assume the NPU is present or its memory available, and do not send audio to an external service just because the model is unsupported locally.

Before deciding, obtain exact model and operator requirements, target OS/driver/runtime support, allocation budget, actual application data-flow policy, representative quality results and end-to-end latency/energy under comparable input and system conditions. Confirm the model can be loaded and used offline without required cloud calls. Consider sustained battery usage and thermal effects. No actual recording or network request is required for the worksheet. If any required evidence is missing, the choice remains provisional.

### 11.3 Scenario B — large dense training (roadmap)

Training adjusts model parameters from data. It includes computations beyond prediction, such as producing update information and storing intermediate state. A training-capable GPU or Cloud TPU is a plausible provisional candidate for large dense matrix work. Other training-oriented AI ASICs can be candidates if the software and model are supported. A typical inference-focused client NPU should not be assumed capable of this training workload. A CPU can orchestrate the job and prepare data, and may also execute smaller training workloads.

Before deciding, establish supported training framework, operations, precision and convergence/quality requirements; memory capacity including weights, intermediate values and training state; workload size, sustained throughput, communication needs and data supply; time to reach the target quality; full-system energy and billed cost; and operational reproducibility and recovery constraints. A training job that reaches a quality target in less time may be cheaper even with a higher hourly rate. Do not infer training efficiency from inference TOPS or from a single matrix peak. Detailed training resource calculations and multi-device strategies belong to later lessons.

### 11.4 Other practical applications

- Edge vision: A local camera model may need low latency, sustained energy efficiency and an approved data-retention policy; a supported NPU or GPU can help. Input decoding and postprocessing may remain on the CPU.
- Data-center inference: A GPU, TPU or inference-oriented ASIC may provide high throughput for a compatible model; queue delay, batch shape and memory bandwidth matter as much as the arithmetic peak.
- Generative AI: Dense matrix work may map to matrix accelerators, but sequential token generation also involves memory traffic and other operators. A fast prefill phase does not prove fast token-by-token responses.
- Scientific computing: Programmable GPU resources or CPUs may be appropriate where precision requirements and irregular algorithms differ from common neural-network operations. A narrow accelerator cannot be selected merely because it excels at low-precision inference.

### 11.5 Troubleshoot symptoms with evidence, not guesswork

| Symptom (illustrative) | Plausible hypotheses | Safe evidence to request or inspect in a later authorized investigation |
|---|---|---|
| Device exists, model will not load | Unsupported backend, operator, shape, version or unavailable memory | Model requirements, supported-device and version matrix, sanitized error category |
| Model runs but accelerator activity seems low | CPU fallback, small workload, data starvation, unsuitable metric window | Device-assignment report, timing boundaries, supported metric definition |
| NPU route slower than CPU | Partition transitions, conversion, tiny workload, queueing | Matched end-to-end phase timings and graph assignments |
| Precision change harms quality | Rounding, saturation, unsupported accumulation or sensitive operators | Format and operator support, reference-output comparison on approved synthetic inputs |
| Memory reported free but allocation fails | Backend budget, fragmentation, simultaneous buffers, unsupported allocation | Allocation constraints and ledger; distinguish reported capacity from available budget |
| Local model unexpectedly requires network | Remote backend, model download, authentication or telemetry dependency | Application documentation and authorized data-flow review; do not bypass controls |
| Lower chip power but poor battery life | Host work, other components, idle energy, workload duration | Matching whole-system power/energy window and application completion times |

A symptom is not a diagnosis. A hypothesis is an explanation to investigate; it becomes a verified cause only with appropriate evidence. In this lesson, no live commands or model runs are required. Do not disable safety controls, alter driver versions, force clocks, terminate unrelated processes or reproduce failure by exhausting resources. Use supplied documentation and hypothetical records. If an authorized environment cannot expose required evidence safely, record UNKNOWN and use the specification route.

---
## 12. Guided practical activity — Draw, compare and select an accelerator

**Objective:** Translate a workload description into an architecture diagram, a compatibility decision and a quantitative comparison. This is a lesson-level activity, not the module's later guided lab or assessed project.

**Tools:** Paper and optionally an existing calculator or plain-text editor. Use the supplied SPEC and SIM examples. Do not install software, connect to cloud services, change settings, run a model or acquire hardware. Path B (paper/specification route) is sufficient. If you already have authorized documentation about a device, Path A may use its minimal non-sensitive descriptive facts, but no additional live device inspection is required. Mark absent observations UNKNOWN. Never record personal speech, actual customer data, serial numbers, UUIDs or credentials.

### 12.1 Step 1 — Draw the architecture

Draw a host CPU connected to an accelerator runtime, a command/control resource, a matrix array, local storage and device-accessible memory. Add scalar/vector resources where relevant. Draw an alternative CPU execution path. Label which components are software and which are hardware. Indicate whether the physical memory pool is shared or separate in your chosen conceptual architecture; do not combine both without explanation.

**Expected result:** A graph resembling the functional diagrams in sections 2, 4 and 6, with no assertion that all devices use the same memory or execution hierarchy. Your diagram should distinguish host RAM, device-local storage and the relevant communication boundary.

### 12.2 Step 2 — Trace a new 2×2 array (SIM)

Use the same output-stationary model as section 5, but with different values:

```text
A = [ 2  1 ]       B = [ 3  4 ]
    [ 0  3 ]           [ 5  2 ]
```

1. Compute each of the four output values independently using row-column multiplication.
2. Write staggered input sequences for the two rows and two columns.
3. Draw arrows for A moving right and B moving down. Fill a table of four abstract steps, listing every MAC update and each accumulator's value after each step.
4. Count nominal MAC updates, including the update involving the zero input at each applicable cell. Do not assume zero skipping in this dense model.

**Worked check (after attempting):** C00 = 6 + 5 = 11; C01 = 8 + 2 = 10; C10 = 0 + 15 = 15; C11 = 0 + 6 = 6. A row streams are `2,1` and `-,0,3`. B column streams are `3,5` and `-,4,2`. Accumulator vectors in order 00, 01, 10, 11 after steps 0–3 are `(6,0,0,0)`, `(11,8,0,0)`, `(11,10,15,0)`, `(11,10,15,6)`. The nominal dense schedule still issues eight updates, giving 16 conventional FLOPs if the operands are floating-point. A cell receiving the numerical value zero is not the same as a cell receiving no operand.

### 12.3 Step 3 — Compare two local inference routes (SIM)

An imaginary offline voice-command model has a deadline of 45 ms, minimum accepted classification-style test accuracy of 96%, an allocation budget of 900 MB for the candidate accelerator, and a policy forbidding remote fallback. The local CPU route has separately established sufficient memory in this scenario. Both quality scores below are from a supplied fictional 100-example test, not your observations.

| Field | CPU route | Local NPU route |
|---|---:|---:|
| Full graph or permitted partition | Supported | Supported partition with CPU fallback |
| End-to-end latency | 38 ms | 32 ms |
| Average full-system power during the same request | 8 W | 4 W |
| Correct test examples / 100 | 98 | 97 |
| Accelerator memory requirement including reserve | Not applicable | 820 MB |
| Offline path permitted and established in fixture | Yes | Yes |

Calculate each route's energy per request, NPU allocation headroom, quality and deadline decisions. Then propose an eligible route. Next, change NPU latency to 50 ms and explain why your decision changes even if its power remains low. Finally, set operator compatibility to UNKNOWN and describe how the status changes.

**Expected result:** CPU energy = `8 × 0.038 = 0.304 J`; NPU route energy = `4 × 0.032 = 0.128 J`. NPU budget headroom = `900−820 = 80 MB`. Quality = 98% and 97%, both above the threshold. Both meet 45 ms in the first fixture. If other requirements remain equal, the NPU route is an attractive provisional choice: it uses approximately 57.89% less energy under the stated assumptions. At 50 ms it fails the deadline, even though its new modeled energy is only 0.2 J. If compatibility becomes UNKNOWN, the NPU route is not established as eligible, even if its numerical budget fits. If the CPU route still satisfies all hard gates, retain it as the established candidate in the fixture. In a real system, all performance and quality figures need validation.

### 12.4 Step 4 — Complete a specification worksheet

Using section 9.2, prepare one record each for Google TPU v6e and Intel AI Boost NPU in Core Ultra 7 258V. Record exact product/configuration, published precision, rate and scope (per chip or component), published memory or UNKNOWN, intended workloads, example software path and information still required for a concrete model. Do not convert BF16 TFLOP/s into INT8 TOPS or combine a processor-wide rate with a component-specific rate. No access to a real TPU or NPU is required. In a later authorized investigation, consult the exact dated vendor documentation and record its identity in your private evidence journal, not in this lesson file.

### 12.5 Step 5 — Record the learning evidence

In `learning-notes.md`, use the lesson 13 section and suggested evidence identifier `L13-E01`. Record your own host-to-accelerator-to-result diagram and an alternative fallback/rejection path. Record the offline speech versus large dense training decision, evidence required, assumptions, a corrected misconception and the result of your independent mastery attempt. Label the practical numbers SIM and the supplied product specifications SPEC; real compatibility and performance remain UNKNOWN unless established. Use the journal's defined status vocabulary. Do not mark a lesson as mastered merely because you copied the expected results.

---

## 13. Independent practice, worked solutions and formula reference

Try the questions without referring to the answers. Use simple arithmetic or paper. All invented configurations and timing values are SIM. Use the supplied SPEC table for product-specific questions. No programming or hardware is needed.

### 13.1 Independent practice questions

1. Explain the difference between a GPU, TPU, NPU and ASIC. Why can the categories overlap? Give a reason that a Tensor Core is not a TPU.
2. Draw a heterogeneous system containing a CPU, integrated GPU and NPU. Identify which parts might share system RAM and what remains device-specific. Why is shared physical memory not the same as universal addressability?
3. Name four accelerator components and explain their purposes. Which resources might handle matrix operations, activations and control?
4. Multiply A = `[[1,3],[2,4]]` by B = `[[2,1],[5,3]]`. Calculate all four output elements, textbook additions and conventional MAC/FLOP counts.
5. For question 4, write the staggered row and column input streams for the output-stationary 2×2 array. List accumulator vectors after each abstract step.
6. A toy array has 16 PEs over six steps, with 60 total update slots used. What is the used-slot fraction? Can this be called GPU utilization?
7. Six outputs each consume four identical input values. Each value is loaded independently in one model and staged once in the other. Compare the modeled input-read counts and percentage reduction. State a limitation.
8. Explain why a TPU MXU, a scalar unit and a vector unit are not interchangeable. Does a TPU's BF16 matrix capability imply every operator runs in BF16?
9. A processor sheet reports an NPU peak of 47 INT8 TOPS and total platform peak of 115 INT8 TOPS. Which value describes the NPU? Can you infer NPU-only memory or energy efficiency?
10. A sequential graph has six nodes; five are supported by an accelerator, and the unsupported sixth is allowed on CPU. What is the supported node fraction? Is this the accelerated execution-time fraction? Explain how placement affects the answer.
11. CPU-only execution takes 72 ms. A partitioned path has 18 ms device arithmetic, 12 ms CPU fallback and three transitions at 5 ms each plus 3 ms extra dispatch. Calculate total and speedup. What is the maximum equal transition cost for a strictly faster route?
12. A model is compiled for a backend with a supported operator set, but the target version and device are UNKNOWN. Can you claim deployment compatibility? List at least four additional checks.
13. A dense floating-point phase requires 90 trillion nominal FLOPs, with an imaginary relevant peak of 180 TFLOP/s. Find ideal time, time at an assumed 50% of peak, and total including 0.4 s sequential overhead.
14. A model has 250 million FP16 weights, 160 MB simultaneous buffers, 80 MB runtime workspace and 60 MB reserve. Find total decimal MB and headroom within a 900 MB budget. Does changing to INT8 guarantee successful allocation?
15. Compare route A (3 W, 60 ms) with route B (8 W, 25 ms), same system boundary and accepted quality. Calculate energy, which uses less energy, and which meets a 40 ms deadline.
16. A device completes a batch of 32 requests in 160 ms. Find batch throughput and batch service latency. Explain why neither proves its single-request response latency is 5 ms.
17. A fictional service costs 3 currency units per billed hour and completes 40 accepted results/s throughout the hour. Find cost per 1,000 results. Recalculate if only 75% of the billed hour is productive at the same active rate.
18. Explain why H100 SXM sparse BF16, MI300X dense BF16, TPU v6e BF16 and the 258V NPU INT8 peak figures cannot be used to rank actual application speed. Include scope and power considerations.
19. For a low-power offline speech model and large dense training, propose separate provisional device classes. For each, name at least four pieces of evidence required before selecting a real product.
20. A local application appears to run slowly after enabling an NPU backend. Its device is detected, but the graph assignment, memory budget and fallback policy are unknown. Write a safe evidence-driven diagnostic sequence and explain what cannot be concluded yet.

### 13.2 Detailed solutions

**1. Categories and overlap.** GPU is a programmable parallel processing class; TPU is Google's ML accelerator family; NPU is a vendor-dependent neural acceleration label; ASIC describes application-specific silicon design. A TPU is an AI ASIC, and an NPU can be integrated ASIC-style logic. Tensor Cores are specialized matrix resources within supported NVIDIA GPUs, not Google's TPU devices. Google's name TensorCore for a TPU subunit is also vendor-specific.

**2. Memory and integration.** Draw the CPU, iGPU and NPU connected to a system fabric and RAM, with each block having appropriate local storage. Label this as one possible shared-memory platform. Different address spaces, ownership rules, memory permissions, data layouts, synchronization and local capacity limits can remain. Do not claim all three automatically access all memory.

**3. Roles.** Matrix array performs MAC contributions; local buffers stage operands or intermediate tensors; controllers move data and generate addresses; scalar/vector resources handle appropriate control and non-matrix operations. An exact product can organize these roles differently. The runtime and compiler determine a supported mapping.

**4. Matrix arithmetic.** C00 = 1×2 + 3×5 = 17; C01 = 1×1 + 3×3 = 10; C10 = 2×2 + 4×5 = 24; C11 = 2×1 + 4×3 = 14. Eight products, four textbook additions, 12 textbook arithmetic operations. The nominal zero-initialized accumulator model uses eight MACs, or 16 conventional FLOPs for floating-point operands. None of these counts establishes the number of device instructions.

**5. Array trace.** A row 0: `1,3`; row 1: `-,2,4`. B col 0: `2,5`; col 1: `-,1,3`. After step 0: `(2,0,0,0)`. After step 1: `(17,1,4,0)`. After step 2: `(17,10,24,2)`. After step 3: `(17,10,24,14)`. Every cell receives both matching inner-index pairs, and the final matrix equals the independent row-column result.

**6. Slot fraction.** Capacity = `16 × 6 = 96` possible slots. Used fraction = `60/96 = 0.625 = 62.5%`. It is a modeled update-slot ratio, not measured GPU utilization or occupancy. It says nothing about timing outside the assumed steps.

**7. Reuse.** Naive logical reads = `6 × 4 = 24`. Ideal staged reads = 4. Read-count ratio = 6×; reduction = `(24−4)/24 × 100 = 83.33%`. This excludes weight reads, staging costs, stores, cache and actual DRAM transactions.

**8. TPU components.** MXU handles supported matrix dataflow; scalar handles control/address calculations and vector handles other numerical operations. A model can combine several resource types or fused operators. BF16 support is not proof that every operator, accumulator or output uses BF16. Generation, operation and compiler support must be checked.

**9. Rate scope.** 47 peak INT8 TOPS refers to the specified NPU; 115 refers to overall processor peak. Neither determines NPU allocation budget, real throughput or energy per result. An NPU-specific power measurement and workload rate with matched boundaries would be needed for energy efficiency.

**10. Operator fraction.** `5/6 ≈ 83.33%` by node count. Some nodes may consume much more time than others; support does not guarantee placement or successful subgraph compilation. Transitions and fallback may alter the elapsed-time fraction. A final assignment report and phase timing are needed.

**11. Partition cost.** `18 + 12 + 3×5 + 3 = 48 ms`. Speedup = `72/48 = 1.5×`. With equal transition cost d, total = `33 + 3d`. Equality occurs at `d = (72−33)/3 = 13 ms`; strict speedup requires `d < 13 ms`. These are synthetic timings.

**12. Compatibility.** Pending, not supported or rejected automatically. Check exact device architecture, OS, driver, runtime/compiler version, framework build, device permissions, shape and dtype support, operator combinations and memory budget. An existing compiled artifact may not be portable across versions or devices. Actual correctness and performance still need evidence.

**13. Compute time.** Ideal = `90/180 = 0.5 s`; assumed achieved rate = `0.5×180 = 90 TFLOP/s`; phase time = `90/90 = 1 s`; total = `1 + 0.4 = 1.4 s`. Neither rate is an observation; all terms assume matched arithmetic convention and sequential phases.

**14. Budget.** Weights = `250 million × 2 bytes = 500 MB`; total = `500 + 160 + 80 + 60 = 800 MB`; headroom = `900−800 = 100 MB`. INT8 weights alone would require 250 MB, but metadata, buffers, support, numerical quality and actual available capacity must be re-established. No automatic fit guarantee.

**15. Energy and latency.** A = `3 × 0.060 = 0.18 J`; B = `8 × 0.025 = 0.20 J`. A uses 10% less energy relative to B. Only B meets the 40 ms deadline. This is why minimum energy is not the only decision criterion.

**16. Batch metrics.** `32/0.160 = 200 requests/s`. Batch service latency = 160 ms. The quotient `160/32 = 5 ms` is amortized time per result for that batch, not the elapsed latency of one request. Arrival, waiting and result delivery matter.

**17. Cost.** Full billed hour: `40 × 3600 = 144,000` results; `3/144,000 × 1000 ≈ 0.02083` units/1,000 results. At 75% productive time: `108,000` results; approximately `0.02778` units/1,000 results. These costs omit other service charges and use imaginary values.

**18. Peak comparison.** The H100 SXM quoted rate includes structured sparsity; MI300X provides a separate dense figure; TPU scope is per chip; Intel NPU uses INT8 rather than floating-point BF16. Operation conventions, supported formats, model/operator coverage, memory and software differ. Compare matched workload, quality, batch/arrival pattern, device count and end-to-end timing. Compare full-system energy using the same measurement scope, not peak/TDP ratios across unlike devices.

**19. Device selection.** For offline speech, a supported client NPU is a candidate, with CPU/iGPU alternatives. Need operator/shape and backend compatibility, offline data path, allocation budget, representative quality, latency and energy. For large dense training, a training-capable GPU or TPU (or suitable training ASIC) is a candidate. Need training framework/model support, precision and convergence, memory including training state, sustained throughput and data supply, communication, energy/cost and recovery constraints. Neither choice is unconditional.

**20. Troubleshooting.** Establish the target graph and approved backend, then check documented device/OS/driver compatibility and operator/shape support. Ask for a permitted sanitized assignment record, allocation budget, fallback policy and matched phase timing/quality records. Identify hypotheses such as CPU fallback or conversions; do not claim an underlying cause until evidence distinguishes them. Do not change settings, bypass restrictions, run stress tests or send logs with sensitive identifiers. Without evidence, runtime placement and speed remain UNKNOWN.

### 13.3 Mathematical reference

| Quantity | Formula under stated assumptions | Units / conditions |
|---|---|---|
| Dense matmul nominal MACs | `M × K × N` | Classical dense multiplication; zero-initialized accumulation |
| Dense matmul conventional FLOPs | `2 × M × K × N` | Floating-point arithmetic; two operations per MAC convention |
| Toy used-slot fraction | `used slots / modeled possible slots` | Dimensionless; not utilization |
| Logical read reduction | `(old−new)/old × 100` | Percent; old > 0 |
| Supported node fraction | `supported nodes / total nodes` | Count fraction, not time |
| Sequential hybrid time | `device work + host work + transitions + other overhead` | Same time units; no overlap or double-counting |
| Speedup | `baseline time / alternative time` | Same workload, timing boundary and accepted quality |
| Ideal compute time | `nominal operations / compatible peak rate` | Seconds when rate is operations/s |
| Raw weight payload | `number of values × bytes/value` | Bytes; excludes metadata and other allocations |
| Planning headroom | `available budget − simultaneous requirements − reserve` | Do not subtract the reserve twice |
| Throughput | `accepted results / elapsed time` | Results/s |
| Energy | `average power × elapsed seconds` | Joules, matched measurement boundary |
| Energy efficiency | `accepted results / joules` | Equivalently results/s divided by average W |
| Compute cost per 1,000 results | `billed cost / accepted results × 1000` | Currency units; accepted results > 0 |

### 13.4 Common misconceptions

| Incorrect assumption | Correct reasoning |
|---|---|
| ASIC means a single fixed-function operation | Application-specific circuits can include programmable resources and domain-specific instruction sets |
| TPU and NPU are standardized interchangeable devices | TPU names a Google family; NPU is vendor-dependent |
| A Tensor Core is a complete TPU | It is a specialized matrix execution resource in supported NVIDIA GPUs; the names refer to different architectures |
| Every NPU is an inference-only systolic array | Internal design and training capability must be verified per product |
| High TOPS guarantees lower latency | Precision, sparsity, memory, graph coverage and timing boundaries matter |
| Hardware discovery guarantees operator support | Software compatibility and graph eligibility are separate gates |
| CPU fallback always succeeds and has no cost | Availability, policy, operator support, transitions and quality must be checked |
| Shared memory eliminates all handoff costs | Synchronization, format changes and contention may remain |
| Lower power means less energy for a result | Energy also depends on duration and measurement scope |
| Local inference is always private | Application logs, network use and retention must be verified |
| More accelerator memory guarantees model fit | Actual allocation budgets and complete simultaneous workload requirements matter |

---

## 14. Lesson summary, mastery verification and curriculum progression

### 14.1 Core mental model

A CPU, GPU and AI ASIC are complementary resources. Specialization makes supported work efficient by organizing arithmetic and data paths around recurring computations. A TPU exposes a documented matrix-oriented architecture with additional scalar/vector resources; NPUs vary in design and often target energy-efficient inference on local devices. An ASIC label identifies a design approach, not a common instruction set or a performance guarantee. The surrounding software stack determines which operators actually execute on the accelerator. Physical memory and data movement determine whether the arithmetic resources can be fed efficiently. The winning deployment route is the one that meets the hard constraints and performs well on matched end-to-end workload evidence, not the one with the largest peak number.

### 14.2 Closed-book mastery exercise

Use a fresh sheet. All hardware and performance data in this assessment are synthetic. This lesson-level self-check is an instructional aid; it does not replace the module's project rubric, formative assessment or final mastery gates.

| Task | Points |
|---|---:|
| A. Explain CPU/GPU/TPU/NPU/ASIC overlap and compare memory/software roles | 4 |
| B. Trace the new 2×2 MAC array below and explain data forwarding | 5 |
| C. Calculate the partitioned graph time and interpret the decision | 4 |
| D. Calculate energy, capacity and quality gates for the offline inference case | 4 |
| E. Choose provisional classes for offline speech versus large dense training and identify missing evidence | 3 |
| Total | 20 |

**A:** In your own words, explain why a GPU can include specialized matrix units, why TPU is an example of an AI ASIC, why NPU does not determine one universal internal design, and why an accelerator runtime is still necessary for a typical host-controlled model.

**B:** Multiply A = `[[2,3],[1,2]]` and B = `[[4,1],[2,5]]`. Draw a 2×2 output-stationary MAC array; show staggered inputs and all four accumulator vectors after each abstract step. Count conventional MACs and FLOPs for floating-point inputs. Explain why the number of steps is not an actual device clock measurement.

**C:** A CPU-only graph takes 60 ms. A partitioned path takes 20 ms on the NPU and 9 ms on the CPU, with two internal handoffs of 6 ms each plus 3 ms other overhead. Calculate the total, speedup and the outcome if CPU fallback is prohibited and the CPU operator has no valid alternative.

**D:** Offline case: route A consumes 5 W over 24 ms and obtains 98 correct out of 100; route B consumes 3 W over 36 ms and obtains 97 correct out of 100. Deadline 30 ms, required quality 96%. Route B's separate accelerator memory budget is 1,000 MB and its simultaneous requirements including reserve total 930 MB; route A's memory requirements are stipulated supported. Which route is eligible if all other conditions pass? Explain what happens if the deadline becomes 40 ms.

**E:** Choose a candidate class for a low-power speech inference task and another for large dense training; name model/backend/operator support, latency/energy or training throughput/quality, memory and operational constraints. Explain why an NPU is not universally faster than a GPU.

### 14.3 Answer and scoring guide (read after the attempt)

A: Award one point each for complementary CPU/GPU roles and matrix specialization; TPU as AI ASIC; variable NPU design; and software/memory compatibility beyond the chip name.

B: Correct product = `[[14,17],[8,11]]` (one point). Staggered streams A rows `2,3` and `-,1,2`; B columns `4,2` and `-,1,5` (one point). Accumulators in order 00, 01, 10, 11: step 0 `(8,0,0,0)`; step 1 `(14,2,4,0)`; step 2 `(14,17,8,1)`; step 3 `(14,17,8,11)` (one point). Eight MACs and 16 conventional FLOPs (one point). Correct operand forwarding and explicit abstract-step limitation (one point).

C: Total = `20+9+12+3 = 44 ms` (one point); speedup = `60/44 ≈ 1.36×` (one point); explanation of boundary costs (one point); rejected all-NPU route if fallback prohibited and no valid alternative (one point).

D: Energy A = `5×0.024 = 0.12 J`; B = `3×0.036 = 0.108 J` (one point for both). B has `1000−930 = 70 MB` headroom (one point). Both pass 96% quality, only A meets 30 ms (one point). If deadline becomes 40 ms, both are eligible under the synthetic assumptions and B may be preferred on energy, with other criteria still to be checked in reality (one point).

E: A supported client NPU/CPU/iGPU for offline inference and training-capable GPU/TPU/appropriate training ASIC for dense training (one point). Explicit evidence needed for both workloads, including compatible model/backend, memory, quality, end-to-end performance and power or cost (one point). Correct explanation of specialization and workload dependence (one point).

**Suggested lesson-level gate:** At least 16/20, correct array outputs and fallback decision, and no unresolved critical misconception about peak versus measured performance, model support, memory sharing, evidence classification or safety. This is a local practice threshold, not a new module requirement. If any critical misconception remains, revisit the corresponding section and use different synthetic inputs for a new attempt. Do not advance merely on the basis of the score if a core outcome is missing.

### 14.4 Remediation and journal checklist

- If accelerator labels are unclear, revisit sections 2, 4, 6 and 7; explain design category versus product family versus execution resource.
- If the array trace is incorrect, revisit lesson 08 and section 5; trace one A and B operand at a time and verify the final matrix by hand.
- If supported node counts are confused with execution time, revisit section 8; mark device transitions and time boundaries separately.
- If TOPS or precision comparisons are misleading, revisit lessons 09–10 and section 9; label every rate by operation type and scope.
- If the energy or cost decision is wrong, revisit section 10; convert milliseconds to seconds, and apply hard gates before comparing preferences.
- If your practical record lacks evidence labels, privacy protection or unknowns, revise it before treating it as complete.

Record your result and remaining gaps under lesson 13 of `learning-notes.md`. For independent reasoning, preserve your own initial attempt and correction rather than replacing it with copied answers. Continue to use the module's existing mastery and project rules.

### 14.5 Next lesson

`14-multi-gpu-interconnects-nvlink-and-distributed-compute-awareness.md`

The next lesson studies how multiple accelerators communicate, why separate memory pools do not automatically merge, and how communication overhead can affect useful speedup. The current lesson establishes the device categories, memory and software boundaries that will be needed there. Do not attempt distributed model training or multi-device experiments yet.
