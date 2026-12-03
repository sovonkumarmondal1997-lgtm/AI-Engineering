# Lesson 15 — Training versus inference resource profiles (intuition)

## 1. Purpose, prerequisites and learning outcomes

**Curriculum position:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C02-Computer Hardware and Processor Architecture/` → `16-GPU-and-AI-Accelerator-Architecture/`.

This lesson explains why the same AI model may require substantially different computing resources when learning from data and when producing predictions. You will reason about memory, compute, data movement, latency, throughput, energy and cost before deciding whether a workload is a plausible fit for an accelerator. This is a computer architecture lesson, not a course in model training or LLM deployment.

### 1.1 Prerequisite recall

| Earlier lesson | Recall before continuing |
|---|---|
| L06 — GDDR, HBM and bandwidth | Capacity versus rate; GB versus GiB |
| L08 — Matrix multiplication | Matrix shapes, MACs and conventional FLOP counts |
| L09 — Matrix units | Supported operations and theoretical peak rates |
| L10 — Numerical precision | FP32 uses four bytes, FP16/BF16 two, INT8 one per stored value |
| L12 — Kernels | Logical work, execution dependencies and completion boundaries |
| L14 — Multiple GPUs | Local memory pools, replication, partitioning and communication |

Recall L01 latency/throughput, L02 memory domains, L05 storage scopes, L07 transfer overhead and L11 compatibility as needed. No calculus, programming, probability or formal machine learning knowledge is required.

Check yourself: If 500 million values each occupy two bytes, what is their raw payload? Answer: 1,000,000,000 bytes = 1 GB (decimal), before other allocations. If a GPU has 8 GB, can it certainly execute a workload whose weights occupy 7 GB? No: the total live allocation and compatibility are not known.

### 1.2 Learning outcomes

By the end, you should be able to:

- Describe a model, its parameters and the difference between forward computation, loss, backward computation and an optimizer update.
- Draw the training and inference flows and label their persistent, temporary and request-specific memory requirements.
- Calculate raw weight payload and create separate, assumption-based memory ledgers for training and inference.
- Explain why KV cache depends on sequence length, concurrency, architecture and storage precision.
- Compare batch service throughput and per-request latency, and compute a simple time, energy and cost estimate.
- Explain memory-saving trade-offs and identify unknowns and compatibility conditions before selecting hardware or authorizing a job.

**Study route:** Path B (hardware-free) is sufficient for all required activities. Use paper, calculator or an existing plain-text editor in your authorized private workspace. All invented inputs, resource ledgers and their derived answers are `SIM` evidence; none are measurements. Use `SPEC` for published specifications, `EST` for estimates from established inputs, `OBS` for actual authorized observations, and `UNKNOWN` for facts not established. Do not run a model, install tools, change drivers or settings, allocate cloud resources, deliberately exhaust memory, or obtain private data for this lesson. Path A may use existing, authorized read-only inventory if relevant, but does not require it. No actual performance or capability is established by completing these exercises.

## 2. The same model can learn or predict

### 2.1 What is a model?

A model is a defined computational structure plus numerical state that determines how it processes inputs. For example, a small classifier receives numerical features describing an item and produces a score. The structure specifies the operations and their arrangement; learned parameters determine the behavior of those operations. A weight is one kind of parameter; biases and other trainable values can also be parameters. Here, the phrase **weight payload** means the raw payload of the stated number of stored parameters, not just matrix weights excluding biases.

An AI model is not just a large file. At execution time, software must represent the model, its input, its intermediate calculations and its output in suitable numerical formats, dispatch operations to appropriate devices, and manage allocations until the results are ready. Matrix multiplication from L08 is one common building block, not the only operation in a neural network.

**Training** is the process of adjusting selected model parameters according to a learning objective and data. **Inference** is the process of using a model's current parameters to compute a result for input. Ordinary inference does not update the learned parameters through an optimizer. An application may update conversation state, retrieve documents or maintain a cache without training the model. Fine-tuning is still training, even if only some parameters change. Some systems deliberately adapt online; that is an additional learning procedure, not a property of inference itself.

### 2.2 A numerical intuition (SIM)

Imagine a model whose entire calculation is `prediction = weight × input`.

- Current weight = 2; input = 3; prediction = 6.
- A training example supplies a desired result of 9. A simple squared discrepancy is `(6 − 9)² = 9`.
- Suppose a learning procedure proposes a new weight of 2.5. The same input gives 7.5, and the squared discrepancy becomes `(7.5 − 9)² = 2.25`.
- A later inference with weight 2.5 and input 4 gives 10. The weight remains 2.5.

The proposed change is supplied for intuition; we have not derived an optimizer or proved that this adjustment generalizes. A lower loss on one example does not guarantee better predictions on new examples. Learning needs a meaningful objective and independent evaluation. In real models, many numerical values interact across layers. We will learn the mathematics of training later.

### 2.3 What changes?

| State or activity | Conventional gradient-based training | Ordinary inference |
|---|---|---|
| Parameters | Selected parameters may change | Normally unchanged during prediction |
| Forward computation | Yes | Yes, potentially repeatedly for generation |
| Learning objective/loss | Usually calculated | Not required for normal prediction; evaluation can calculate loss |
| Backward gradients | Computed for required derivatives | Normally unnecessary |
| Optimizer state | May be present | Normally absent |
| Activations | Some retained for backward; others transient | Needed to compute results; commonly released when no longer required |
| Request-specific cache | Depends on algorithm | Often useful for sequential generation |
| Output | Updated model state and training metrics | Predictions, scores, generated tokens, etc. |

There is no universal training-to-inference memory or time ratio. The comparison must specify model, algorithm, batch size, input length, precision, device placement, numerical quality and timing boundary.

## 3. Training: what happens inside the system?

### 3.1 The training flow

A **forward pass** computes outputs from the current parameters and inputs. Each layer may produce an intermediate numerical array called an activation. A **loss** is a numerical measure of the training objective, often a discrepancy between prediction and target. A **gradient** represents local sensitivity of that objective to a parameter. It is not itself the parameter update. **Backward computation** calculates required gradients through the dependencies of the forward computation. An **optimizer** applies an update rule using the gradients and possibly stored history. The resulting parameter values become the starting point for subsequent steps. In a conventional one-batch-per-update loop, previous gradient accumulation is cleared or initialized as needed before the next backward computation; deliberate multi-microbatch accumulation follows a different schedule.

```text
                   TRAINING STEP (conceptual)

 Host: dataset -> read / prepare / form batch
                          |
                          v
 Device: current parameters + input batch
                          |
                          v
                     Forward pass -------> retained intermediates
                          |                        |
                          v                        |
                       prediction                  |
                          |                        |
                          v                        v
       target/objective -> Loss ---------> Backward computation
                                                   |
                                                   v
                                               Gradients
                                                   |
                        previous optimizer state -> Optimizer
                                                   |
                                                   v
                                      updated parameters + state
                                                   |
                                        next training step
```

This is a conceptual dependency graph, not a literal sequence of GPU kernels or a guarantee of where every value resides. A framework may combine operations, recompute intermediates, overlap data loading or distribute state across devices. Training algorithms other than conventional backpropagation exist; the memory models below apply to the explicitly stated gradient-based examples.

### 3.2 Why training often needs extra memory

A forward computation may produce a value that will be needed again to calculate a derivative. Releasing every intermediate immediately could prevent a later backward operation from obtaining its inputs. A framework can retain selected values or recompute them later. The backward computation itself needs temporary values and may allocate gradient arrays. An optimizer may maintain information from prior steps; for example, a conventional Adam-like optimizer maintains two running statistical arrays for each trainable parameter. It may also require counters or temporary update buffers.

The device executes many matrix and non-matrix operations in both forward and backward passes. It also reads and writes gradients and optimizer data. These are different demands from merely storing a final trained model. The storage and compute precision of each component can differ. Do not assume all frameworks keep two copies of weights, or that all gradients always use FP32, or that every optimizer maintains two FP32 state arrays.

### 3.3 Batch, step and epoch

A batch is a group of examples processed together. In the simple training schedule used here, one batch produces one optimizer step. One epoch is one traversal of the specified training examples under the stated sampling policy. Real training may repeat, drop, pad or resample data, and may accumulate gradients over multiple smaller microbatches before making one update. A microbatch is a smaller group processed at one time; the number of examples contributing to one update can be larger than the simultaneous microbatch size.

Example (SIM): 1,024 examples, batch size 32, one step per batch, no dropped or repeated examples. Each epoch has 32 steps. Three epochs have 96 steps. If each step takes 50 ms and all step times include the same work, the step-only elapsed time is `96 × 0.05 = 4.8 s`. Data loading, initialization, checkpointing and evaluation can add to this time. The 4.8 seconds is not a measured training duration or a claim about convergence.

### 3.4 Where data lives

A dataset or a training checkpoint can occupy persistent storage; the entire dataset need not be loaded into VRAM. CPU-side preprocessing and buffers may reside in system RAM; device inputs and state may reside in GPU-local memory. On an integrated device, the pools can share physical RAM (L02). Checkpoints saved for later recovery may contain weights, optimizer state and progress metadata; their file size is not equivalent to the peak live device allocation. Transfers and storage I/O can constrain step time even when arithmetic resources are available. An activation checkpoint (recompute selected intermediate values) is not the same as a persistent checkpoint file.

## 4. Inference: what happens inside the system?

### 4.1 A conventional prediction path

```text
                         INFERENCE (conceptual)

 Request -> queue -> CPU preprocessing -> input buffers
                                             |
                                             v
                                trained parameters + input
                                             |
                                             v
                                      Forward computation
                                      /    |          \
                               temporary   |      optional retained
                                 buffers   |      request state
                                           v
                                         output
                                           |
                                  postprocessing / transfer
                                           |
                                        response
```

A trained vision model might receive image features and return scores for different categories. A language model might repeatedly compute a distribution over possible next tokens, select one token, add it to the sequence and repeat. The second example is still inference: the state of the request evolves, not necessarily the model's learned parameters.

The framework should execute the appropriate inference/evaluation path. For example, in PyTorch, evaluation mode can change the behavior of certain layers, whereas disabling gradient tracking controls whether derivative computation is recorded. These are distinct mechanisms. Merely selecting evaluation behavior does not universally disable gradients. No PyTorch code is required here.

### 4.2 Persistent and transient memory

A long-running inference service may keep parameters resident between requests to avoid reloading the model. It may reuse allocated buffers across requests. Temporary activations, operator workspace, output buffers, and any retained sequence state still occupy memory. Some runtimes reserve memory in advance, and some memory remains held by an allocator even when no live tensor currently uses it. A cold start (model loading and setup) differs from steady-state serving. Report which timing boundary you are using.

**Workspace** means temporary storage required by an implementation of an operation or algorithm, for example a scratch buffer for matrix computations. **Overhead** is a separately defined accounting bucket such as runtime bookkeeping or allocator overhead not already counted elsewhere. **Headroom** is extra planned slack, not an actual allocation. These terms must not be combined twice. The memory demanded by a service can change over the course of one request or with the number of simultaneous requests.

### 4.3 Why inference is not always small or cheap

A large model serving many long requests can consume more memory than a much smaller model being trained. The same model can have different costs for different output lengths or quality levels. An offline job may optimize aggregate throughput; interactive speech or chat may have strict response deadlines. Deployment on a phone may be constrained by shared RAM, battery life and supported operators. Data-center serving may be constrained by cost per accepted result, availability, queueing and privacy. Hardware specialization alone does not guarantee any of these requirements are met.

## 5. Weight payload and numerical precision

### 5.1 The raw payload calculation

For `P` stored numerical parameters of uniform width `b` bytes each:

```text
W_bytes = P × b
W_GB    = W_bytes / 1,000,000,000
W_GiB   = W_bytes / 1,073,741,824
```

Here `B` in 1B means one billion, not bytes or batch size. GB is decimal; GiB is binary. One GB is 1,000,000,000 bytes, or 100 crore bytes. Use consistent units for every term of a ledger. L06 and L10 provide the unit and precision foundations.

**Roadmap example (SIM):** A hypothetical model contains 1,000,000,000 stored parameters. Assume all parameters occupy one value of the selected format, no padding, compression metadata or duplicates.

| Storage format | Bytes/value | Raw weight bytes | Decimal GB | Approximate GiB |
|---|---:|---:|---:|---:|
| FP32 | 4 | 4,000,000,000 | 4 | 3.725 |
| FP16 | 2 | 2,000,000,000 | 2 | 1.863 |
| BF16 | 2 | 2,000,000,000 | 2 | 1.863 |
| INT8 | 1 | 1,000,000,000 | 1 | 0.931 |

FP16 and BF16 have identical raw storage size but different range and precision (L10). INT8 here is a weights-only storage assumption, not a guarantee that a model can run with integer arithmetic throughout or that quality is preserved. A quantized representation can require scales, zero points, packing metadata and higher-precision components.

### 5.2 Mixed formats and metadata (SIM)

A model with 800 million parameters stored in INT8 and 200 million in FP16 has `0.8 GB + 0.4 GB = 1.2 GB` of raw numerical payload. If separate quantization metadata occupies 0.06 GB, the stored parameter representation occupies 1.26 GB under the supplied assumptions. Neither figure accounts for runtime allocations. A 4-byte master copy of all one billion parameters, if retained additionally, would add 4 GB, making 5.26 GB for these listed components.

Do not add both the original FP32 weight array and the converted array unless both remain live on the device. Conversely, do not omit a copy that actually coexists with the representation used for compute. Compression of a checkpoint file does not necessarily imply an identical compression ratio in runtime memory.

## 6. Build a training memory ledger

### 6.1 Accounting rules

A memory ledger lists components in the same units and memory domain. The most useful budget approximates the highest simultaneous demand, not a sum of allocations from unrelated phases. Persistent arrays may coexist with temporary arrays, but temporary arrays can be reused or released. For a conservative first approximation, sum upper bounds for components that could coexist; document where the result may overestimate or omit demand.

```text
Training planning requirement =
  resident parameter representations
+ resident gradients
+ resident optimizer state
+ retained activations and temporary workspace (peak assumption)
+ other uncounted device allocations
+ planning headroom
```

This is an accounting structure, not a universal memory law. The optimizer state belongs to trainable parameters, while frozen parameters may still occupy memory and participate in forward/backward computation. Headroom must have a defined meaning: a reserved planning margin or unallocated slack. Do not subtract it from the budget and add it to demand again.

### 6.2 Original roadmap training ledger (SIM)

Assume all 1B parameters are trainable; one FP32 weight array, one FP32 gradient array, two FP32 optimizer arrays, no additional parameter copies, and 3 GB combined activations/workspace at the modeled peak. All arrays reside in one device's memory. Other costs are excluded in this simplified example and are unknown for real execution.

| Component | Calculation | Payload (GB) |
|---|---|---:|
| Weights | 1B × 4 bytes | 4 |
| Gradients | 1B × 4 bytes | 4 |
| Optimizer array 1 | 1B × 4 bytes | 4 |
| Optimizer array 2 | 1B × 4 bytes | 4 |
| Combined activations/workspace | Assumed | 3 |
| Total before headroom | 4 + 4 + 4 + 4 + 3 | **19** |

If the illustrative planning reserve is 2 GB, the total planned requirement is 21 GB. Against a synthetic 20 GB planning limit this is a 1 GB shortfall; against a 24 GB planning limit it leaves 3 GB remaining after margin. Neither result verifies a real GPU allocation. Before margin, the 19 GB total is about 17.70 GiB.

```text
19 GB modeled live demand (one character = one GB)
[WWWW][GGGG][OOOOOOOO][AAA]
 W = weights; G = gradients; O = optimizer state
 A = activation/workspace assumption
```

Why 8 GB for the optimizer? Each of the two arrays has one four-byte value per trainable parameter. An optimizer with no such arrays, a different precision, fewer trainable parameters, sharded placement or extra scratch buffers would change the ledger.

### 6.3 Mixed precision is not simply halving training memory (SIM)

Consider a separate hypothetical implementation of the same 1B-parameter model with FP16 compute weights (2 GB), an additional FP32 master array (4 GB), FP32 gradients (4 GB), two FP32 optimizer arrays (8 GB) and 2 GB activation/workspace. The listed simultaneous demand is 20 GB. It is larger than the previous 19 GB toy ledger despite smaller compute weights. This deliberately illustrates accounting, not an assertion that mixed precision usually increases memory. Other implementations retain different copies or save substantially more intermediate memory. Exact operation eligibility, accumulation precision and numerical validation matter.

### 6.4 Frozen parameters and trainable subsets (SIM)

Suppose a separate hypothetical model has 1B FP16 parameters, of which 100 million are trainable. All weights (2 GB) remain resident. Assume FP32 gradient and two FP32 optimizer arrays only for the trainable subset: 0.4 GB gradients and 0.8 GB optimizer state. Also assume a separate FP32 master copy of that subset (0.4 GB) and 2.5 GB activation/workspace. Total: `2 + 0.4 + 0.8 + 0.4 + 2.5 = 6.1 GB` before margin. It is not safe to infer that activation memory is one tenth of full training; retained intermediates depend on where derivatives must propagate, the architecture and the implementation.

### 6.5 Peak versus sum across phases

Consider a synthetic execution with 12 GB of persistent state. During forward execution, an additional 4 GB is live; during backward, 6 GB is live; during optimizer update, 2 GB is live. Assume these are non-overlapping phase-specific maxima and each includes all nonpersistent memory for that phase. Peak is `12 + max(4,6,2) = 18 GB`, not `12 + 4 + 6 + 2 = 24 GB`. If buffers overlap or the phase boundaries differ, the peak could change. The amount reserved by an allocator may also exceed the live payload; driver or other-process allocations can lie outside the allocator's accounting. L16 will teach telemetry and OOM reasoning in greater depth.

## 7. Build an inference memory ledger

### 7.1 Original roadmap inference ledger (SIM)

Consider the same hypothetical 1B parameters stored in FP16 for inference. No backward or optimizer state is present; cache/workspace and overhead are explicitly assumed for this workload.

| Component | Calculation | Payload (GB) |
|---|---|---:|
| Weights | 1B × 2 bytes | 2 |
| Cache/workspace | Assumed combined peak | 1.5 |
| Other overhead | Assumed, not already counted | 0.5 |
| Modeled total | 2 + 1.5 + 0.5 | **4** |

```text
Training example:  [WWWW][GGGG][OOOOOOOO][AAA] 19 GB
Inference example: [WW][cache/workspace 1.5][other 0.5] 4 GB
```

The training example uses FP32 weights and the inference example uses FP16. Consequently, the difference is not an isolated measurement of training versus inference, nor is `19/4 = 4.75` a general multiplier. It reflects both precision and different assumed components. An additional 1 GB planning reserve would bring the inference requirement to 5 GB. A synthetic 6 GB budget leaves 1 GB after margin.

### 7.2 A model of concurrency-dependent memory (SIM)

Assume a model requires 2 GB of shared resident weights, 0.5 GB fixed overhead, 0.5 GB temporary workspace for each concurrently active request, and 0.25 GB request state per request. Assume all of those per-request allocations coexist, with no sharing or reuse. For `c` concurrent requests:

```text
Demand_GB = 2 + 0.5 + c × (0.5 + 0.25)
          = 2.5 + 0.75c
```

For four concurrent requests the modeled demand is 5.5 GB. With 1 GB headroom it is 6.5 GB. In an 8 GB synthetic budget, at most `floor((8 − 1 − 2.5)/0.75) = 6` requests fit under these assumptions. Six require exactly 8 GB including margin; seven require 8.75 GB. This is a capacity upper bound for the model, not a safe live admission-control setting. Actual temporary workspace might depend nonlinearly on shapes and batch formation; service-level latency or compatibility may force a lower limit.

### 7.3 Multi-device accounting

Suppose a model has 12 GB weights. Two devices each with a synthetic 8 GB budget cannot each hold a full replica, even though aggregate capacity is 16 GB. If a supported partition distributes 6 GB per GPU, and each requires 1 GB extra live buffers and 0.5 GB margin, each requires 7.5 GB, a conditional fit. If one shard is 8 GB and the other 4 GB, the first GPU requires 9.5 GB and fails. Consider local memory limits and communication; never treat an aggregate as one contiguous ordinary allocation (L14). The model must support the chosen partition, and measured workload behavior and numerical correctness remain unknown.

## 8. Autoregressive inference and KV cache intuition

### 8.1 Tokens, sequence length and the two phases

A token is an element of a model's input or output representation. In text models it can correspond to a word fragment, character or other encoded unit; words and tokens are not interchangeable. Sequence length counts the number of token positions. A prompt of 100 tokens plus 20 generated tokens represents a sequence of 120 tokens, although the exact cached positions depend on when the last generated token is consumed and the implementation. Concurrency is the number of active requests or sequences, not necessarily the same as one batch size.

For a conventional autoregressive transformer using a key-value cache, **prefill** processes prompt context and prepares the internal state used for generation. **Decode** repeatedly uses prior context to produce subsequent output tokens. Attention is the model mechanism that combines contextual information; you do not need its equations for this lesson. At each applicable attention layer, key (K) and value (V) representations of earlier positions can be retained so they do not have to be recomputed from scratch during every later step. The model still has to compute new representations and use relevant cached values. Cached keys and values are not model weights, and a KV cache is not a cache of completed answers.

```text
Prompt tokens -> prefill -> initial per-layer K/V state
                                |
                                v
                     decode step with current context
                          |                 |
                       next token     append/reuse K/V
                          |                 |
                          +---- next step <-+
                                |
                           stop condition -> output

Weights: ordinarily unchanged and reused throughout.
KV cache: request-specific state; grows or is managed as context changes.
```

Large prompts may increase time to first token. Decode frequently has limited parallelism within an individual sequence because later tokens depend on earlier ones, and reads of weights/cache can be a substantial bandwidth demand. The balance of compute, memory traffic and latency depends on implementation, shapes and concurrency. Do not assume every prefill is compute-bound or every decode is memory-bound.

### 8.2 Optional simple cache-size model

For a conventional attention architecture with uniform layers, identical key and value dimensions and storage widths, no sharing/compression, no eviction and fully resident cache entries:

```text
KVC_bytes = 2 × L × Hkv × D × b × sum(S_i)

2     = key and value arrays
L     = number of cached attention layers
Hkv   = key/value heads per layer (not necessarily query heads)
D     = stored values per head per token, equal for K and V here
b     = storage bytes per value
S_i   = number of stored positions in active sequence i
```

A head is one group of attention features; a layer is one repeated computational stage. These definitions are sufficient for the accounting model. For equal lengths `S` and `c` separate sequences, `sum(S_i) = c × S`. Use the number of KV heads, not the number of query heads; architectures may share key/value information among query heads. If layer shapes differ, sum the individual layer contributions rather than using one constant. The formula counts logical payload only. Sliding-window attention, prefix reuse, static allocations, paged storage, cache compression, recurrent state and offloading can change actual resident demand. No universal cache size follows from parameter count alone.

**Worked example (SIM):** 16 layers, 4 KV heads, 64 values per head, FP16 (2 bytes), 512 stored positions per sequence.

```text
Per token across layers = 2 × 16 × 4 × 64 × 2 = 16,384 bytes = 16 KiB
One sequence = 16,384 × 512 = 8,388,608 bytes = 8 MiB
Four sequences = 4 × 8 MiB = 32 MiB
```

If four sequences instead store 256, 512, 768 and 1,024 positions, the total is 2,560 positions, or `2,560 × 16,384 = 41,943,040 bytes = 40 MiB`. If all four are provisioned with a separate static allocation for 1,024 positions, that allocation holds 64 MiB before bookkeeping, regardless of the current logical 40 MiB. Doubling stored positions doubles the logical payload in this model, not necessarily total device memory. If an otherwise identical implementation stores KV values at one byte instead of two, the logical payload halves, but actual support, numerical quality and metadata must be checked.

### 8.3 Cache trade-offs and privacy

Keeping state avoids repeated computation but consumes capacity. Shortening a context, limiting concurrent sequences or using supported cache representations can reduce memory. Offloading cache to system RAM trades local capacity for transfer latency and host pressure. Some implementations can reuse a compatible common prefix; this requires the correct model and context semantics and isolation policy. KV data can contain representations derived from private user inputs. Do not collect or share real prompts, cache contents or request identifiers as learning evidence. Cache reuse across users requires appropriate authorization and security design; this lesson does not implement it.

## 9. Batching, latency and throughput

### 9.1 Distinguish the quantities

A batch groups work for execution. If eight requests are processed together in 40 ms, each may have to wait for the batch result; 40/8 = 5 ms is the amortized service time per item in a throughput calculation, not the individual response latency. Throughput is the number of completed items per time interval, not the reciprocal of an arbitrary request's latency when multiple requests execute concurrently.

Batching can improve reuse of weights and matrix utilization, but may increase temporary storage, cache demand and waiting to form a batch. Additional concurrency can also introduce contention. These effects must be assessed against the workload, not assumed from hardware core counts.

### 9.2 Synthetic timing table (SIM)

Assume sequential full batches of independent, equivalent-quality requests, no idle time between batches for the service-throughput column. The queue, preprocessing and postprocessing/network figures are illustrative for one request that completes with its batch. Add phases only because this model assumes they are nonoverlapping on that request's critical path.

| Batch items | Batch service time (ms) | Service throughput (items/s) | Queue (ms) | Preprocess (ms) | Post/network (ms) | Example request E2E (ms) |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 12 | 83.33 | 0 | 3 | 5 | 20 |
| 4 | 24 | 166.67 | 6 | 3 | 5 | 38 |
| 8 | 40 | 200 | 12 | 3 | 5 | 60 |
| 16 | 96 | 166.67 | 24 | 3 | 5 | 128 |

The roadmap's eight-item batch has `8/0.04 = 200 items/s`. Its example end-to-end latency here is `12 + 3 + 40 + 5 = 60 ms`. With a 50 ms per-request requirement, batch four is the highest service-throughput option among the rows whose *illustrative* request meets that deadline. This does not establish that a real service satisfies the deadline for every request or at any particular offered load. Under actual conditions, compare latency distributions, error rates, throughput and arrival patterns together. A queue can grow when offered work exceeds sustained service capacity.

```text
Example request, batch 8 (not to scale)
| queue 12 | pre 3 |------- batch service 40 -------| post 5 |
0          12     15                                55      60 ms
```

If 800 items finish in a 5-second complete observation window including idle and scheduling gaps, observed-window throughput would be 160 items/s for that synthetic trace, even though the full-batch service rate was 200 items/s. Distinguish completion counts from offered or queued counts. A request may include several items; label the counting unit.

### 9.3 LLM response metrics

For streaming generation, specify a timing boundary and tool definitions. **Time to first token (TTFT)** measures request submission to first received token. **Inter-token latency (ITL)** describes the gap between successive output tokens; an average may hide stalls. **End-to-end latency** here ends on receipt of the final output token. **Output token throughput** across the system counts generated tokens per wall-clock time. Input and output token rates must be kept separate.

Example (SIM): first token arrives 200 ms after request submission, last of 21 tokens arrives at 1,200 ms. There are 20 gaps, so mean ITL is `(1,200 − 200)/20 = 50 ms`. End-to-end latency is 1.2 s; after-first-token generation rate for this single request is `20/1 = 20 tokens/s`. Counting all 21 tokens over its full 1.2 s gives 17.5 tokens/s, a different boundary. For a one-token response the mean gap is undefined, not zero. System-wide output throughput across 100 requests and 5,000 generated tokens over 10 seconds is 500 tokens/s and request throughput is 10 requests/s, assuming all counted completions are within that window. Do not divide system token throughput by an arbitrary request's latency to derive another meaningful rate.

### 9.4 Bottleneck reasoning

For a simple sequential phase, the ideal time to move `D` bytes at a specified rate `R` is `D/R`. For a specified floating-point operation count `F` and assumed achieved arithmetic rate `C`, compute time is `F/C`. These are separate modeling terms. A pipeline can overlap them; adding both is appropriate only for nonoverlapping sequential phases. If they describe independent ceilings on the same phase, a lower-bound intuition is `max(F/C, D/R)` under consistent assumptions. Actual execution can be slower due to overhead, scheduling, memory traffic, dependencies and operator support. The full performance model belongs to the following performance-oriented studies.

Example (SIM): an operation requires 40 GFLOPs and 2 GB device-memory traffic, with assumed achieved rates 20 TFLOP/s and 500 GB/s. Compute term = `40/20,000 = 0.002 s = 2 ms`; memory term = `2/500 = 0.004 s = 4 ms`. If sequential, the two terms sum to 6 ms; if perfectly overlapped with no other costs, the modeled time is 4 ms. Neither establishes a real measured bottleneck. In particular, weight payload is not automatically the traffic per request, because weights may be reused or accessed repeatedly.

## 10. Resource time, cost, energy and quality

### 10.1 Training time and accelerator hours

A training job can have a fixed number of steps, or it can stop based on a validated learning criterion. Time per step includes the work inside the declared boundary. Model time to complete is not necessarily time to reach an acceptable quality threshold. A faster step schedule may require a different number of steps to reach that threshold.

For a job using `g` identical devices reserved for `t` hours at an illustrative per-device rate `r` in currency units per GPU-hour:

```text
Allocated GPU-hours = g × t
Illustrative device cost = g × t × r
```

If device allocation durations differ, sum each device's reserved hours separately. Use the billing unit and actual provisioned resource boundary: a provider may charge per instance, host, second, hour or other unit rather than per GPU. A device cost estimate is not an invoice or a current price quotation.

Example (SIM): 12,000 optimizer steps at a constant assumed 0.6 seconds per step on two GPUs take `12,000 × 0.6 = 7,200 s = 2 hours`. Add 0.5 hours of initialization/evaluation/checkpoint work while both GPUs remain reserved. Elapsed time = 2.5 hours, allocated device time = 5 GPU-hours. At an invented ₹100 per GPU-hour, compute rental is ₹500. The estimate excludes storage, data transfer, host charges, tax, failed runs and human operations. Do not assume any vendor offers this price.

If a four-GPU route takes 1.5 hours instead, it consumes 6 GPU-hours and costs ₹600 at the same illustrative rate. It reduces elapsed time by 40% but increases modeled GPU rental cost by 20%. A shorter time to result can be worthwhile, but compare quality and cost together. This calculation does not establish a real scaling result (L14).

### 10.2 Serving cost per accepted request and token

Example (SIM): reserve one GPU for two hours at ₹120/hour. Complete 36,000 attempted requests; assume 34,200 are accepted as correct and on time, and each accepted request contains exactly 100 generated output tokens. Device rental = ₹240. Acceptance fraction = `34,200 / 36,000 = 95%`. Device rental per attempted request = `240 / 36,000 ≈ ₹0.00667`. Per accepted request = `240 / 34,200 ≈ ₹0.00702`, or about ₹7.02 per thousand accepted requests. Accepted output token count = 3,420,000; device rental per million accepted output tokens = `240 / 3.42 ≈ ₹70.18`. Include idle time, failed requests and rejected outputs in cost when the provisioned hardware remains billed. Do not count rejected outputs as accepted results. The quality acceptance rule here is synthetic, not a real model accuracy metric.

A provider's API token tariff is a different billing model from self-hosted accelerator rental. API input and output tokens may have different rates and caching policies. The hardware-based ledger cannot determine a provider's profit margin or replace its published billing terms. This module requires no API calls, subscriptions or price searches.

### 10.3 Energy and power

Power is a rate of energy use; energy is power integrated over time. For constant or time-averaged power over the declared interval:

```text
Energy_J = average power_W × time_s
Energy_kWh = average power_kW × time_h
Energy per accepted result = total energy / accepted result count
```

Example (SIM): route A uses 300 W full-system average for 2 hours; route B uses 500 W for 1 hour. A: 0.3 kW × 2 h = 0.6 kWh. B: 0.5 kW × 1 h = 0.5 kWh. If both deliver the same accepted work, B uses less energy despite higher average power. This does not establish either route's real energy or thermal profile. Compare full-system with full-system, or device-only with device-only; a GPU's TDP, TGP or power limit is not a measurement of actual average consumption. Cooling, facility and idle overhead may lie outside a selected boundary. Energy charges may already be included in rental rates; avoid double-counting them.

### 10.4 Quality is a constraint, not an optional afterthought

Suppose three synthetic routes process identical test items. A yields 98/100 accepted outputs at 100 ms, B yields 96/100 at 70 ms, and C yields 92/100 at 40 ms. Requirement: at least 95 accepted items out of 100 and no more than 80 ms for the specified illustrative latency statistic. Only B satisfies both. Route C's lower time is irrelevant to this acceptance decision. The test set is invented; 96/100 here is not proof of general model quality or real production reliability.

For training, compare validation results, numerical stability and work needed to reach the declared objective. For inference, compare task-specific correctness, acceptable latency (including tail behavior where relevant), input/output lengths, error rates and privacy requirements. Reducing precision or context can change the answer, not just the resource usage. A faster route is not equivalent if it silently changes the task or degrades quality below requirements.

## 11. Engineering trade-offs and evidence-based troubleshooting

### 11.1 Select a resource-saving approach by its mechanism

| Approach | What changes | Possible benefit | New constraint or trade-off |
|---|---|---|---|
| Smaller training microbatch | Fewer examples live together | Lower activation demand in many workloads | Lower utilization; effective update batch and optimization behavior must be considered |
| Activation recomputation | Retain fewer intermediates; regenerate needed values | Lower saved-activation memory | Additional computation; correctness of recomputation and random state matters |
| Mixed precision | Store/compute selected values using smaller formats | Less memory traffic and possibly faster supported arithmetic | Range, accuracy, copies, accumulation and software eligibility |
| Training selected parameters | Restrict which parameters receive updates | Less gradient/optimizer state in suitable implementations | Frozen weights still occupy memory; derivatives may still require intermediates |
| Offloading | Move selected state to host memory or storage | Lower device-local residency | Host memory/IO demand, transfers and latency |
| Sharding | Distribute selected arrays or operations across devices | Lower selected per-device state | Communication, temporary buffers, imbalance and support (L14) |
| Smaller inference context/concurrency | Limit live request positions or requests | Less KV cache and possibly less workspace | May reduce capacity, answer context or service throughput |
| Batching | Group compatible requests | More parallelism and possible weight reuse | Queue time, live memory and response-time constraints |
| Quantized weights/cache | Store selected values using narrower representations | Lower logical payload | Metadata, supported kernel paths, conversions and task quality |

These are design considerations, not instructions to change an existing environment. Exact effects vary by algorithm and implementation. Advanced training optimization, model architecture equations, serving engines, cluster scheduling and production capacity algorithms belong to later learning stages.

### 11.2 Troubleshooting by separating symptom, hypothesis and evidence

| Supplied symptom | Plausible explanations, not a diagnosis | Safe evidence to request or compare |
|---|---|---|
| Weight payload fits but a job fails | Total live demand too high; temporary peak; runtime incompatibility | Memory ledger, exact failure category, supported format/operator information, memory budget |
| Training fails only during update | Optimizer state or scratch allocations peak then | Phase-specific memory record supplied by an authorized operator; optimizer and precision details |
| Long prompts increase serving memory | Cache positions or workspace grow; runtime preallocates differently | Token lengths, concurrency, KV architecture, cache policy and memory boundary |
| Batch throughput improves but user latency worsens | More queueing; longer service or transfer phases | Arrival/completion timeline, queue and service latency distributions |
| Low accelerator utilization | CPU preprocessing, I/O, synchronization, insufficient parallel work or idle load | Matched timing boundaries, task readiness, workload volume and supplied telemetry |
| Reduced precision gives wrong answers | Rounding, clipping, overflow, altered kernel or calibration | Baseline numerical and task-quality comparisons on permitted synthetic or validation data |
| Two GPUs still cannot fit a model | Replica rather than shard, uneven allocation or temporary copies | Per-device memory ledgers, supported partitioning and exact device placement |

A symptom alone never establishes root cause. Distinguish the evidence source (SPEC, SIM, EST, OBS or UNKNOWN), exact workload boundary, platform and version, and confidence in the conclusion. Do not intentionally reproduce failures, create OOM conditions, modify drivers, disable security controls, use unauthorized process information or run live benchmarks for these activities. L16 will extend the diagnostic methodology.

### 11.3 Capacity decision gates

Before purchase or job authorization, ask for the following information. Use a provisional reject if a necessary condition fails, and a pending decision if necessary evidence is absent. All known planning checks passing gives a documented candidate, not a demonstrated deployment.

1. **Workload definition:** model identifier/version, task, training or inference, parameter count, trainable subset, numerical representation, batch/microbatch size, sequence lengths and concurrency, quality criteria and timing boundary.
2. **Resource ledger:** weight copies, gradients, optimizer state, activations, workspace, request cache, peak overlaps, runtime overhead, margin and other users' permitted share. Separate local VRAM and host memory, including shared physical RAM where relevant. Check per-device, not just aggregate, limits.
3. **Compatibility:** exact GPU architecture, OS, driver, runtime, framework build, supported numerical formats, kernels and model operators. A device being visible is not sufficient (L11, L13).
4. **Service and job criteria:** elapsed time, sustained throughput, request latency distribution, task quality, reliable error handling, data supply and energy boundary. Theoretical peak rates do not establish achieved performance.
5. **Operational constraints:** authorization, data protection, power/thermal constraints, storage and network capacity, billing boundary and explicit approved cost cap. Unknowns are not permissions to execute.

### 11.4 Applications in AI engineering

- A training engineer budgets device state for an experiment and checks whether activation recomputation or a smaller microbatch might be feasible, rather than selecting a device by checkpoint size alone.
- An LLM serving engineer distinguishes shared model state from per-request cache state to reason about concurrency and prompt limits, while measuring response time and accepted output quality at a later authorized stage.
- An infrastructure engineer compares GPU-hours and full job duration across supported routes; a faster multi-device route can cost more overall.
- An on-device AI engineer accounts for shared system RAM, battery and model/operator support, rather than comparing device TOPS alone.
- A platform engineer uses known peak allocation and compatibility constraints to propose an admission policy, marking any unverified assumptions before a workload is deployed.

## 12. Guided practical activity — Compare training and inference on paper

**Purpose:** Build and explain two resource ledgers, compute memory and throughput estimates, and make a provisional placement decision. This is a lesson-level activity, not the later module lab or assessed project.

**Requirements:** Paper or an existing calculator/plain-text editor. Use only the invented data below. Path B is sufficient; do not execute GPU code or perform real model loading. If using a private workspace, keep only your own synthetic calculation record. No administrator permissions, software installation, new remote sessions, subscriptions or purchases are needed.

### 12.1 Draw the execution flows

Without copying the diagrams above, draw the following two routes:

- Training: input batch, current parameters, forward computation, objective, retained activations, backward gradients, optimizer state and updated parameters.
- Inference: request, queue/preprocessing, trained parameters, forward computation, temporary buffers, optional cache and response.

Draw the device/host boundary and mark storage as persistent, temporary or per-request. Explain why the learned parameter array is ordinarily unchanged by the second route. Mark these drawings SIM conceptual traces.

### 12.2 Training and inference ledger exercise (SIM)

A fictional 1.5B-parameter model is considered for two routes. All units are decimal GB, all state is on one device, and all listed memory components are assumed to coexist at the modeled peak. Each route has an additional 1 GB planning reserve.

| Input assumption | Training route T | Inference route I |
|---|---|---|
| Parameter storage | FP32 | FP16 |
| Gradients | FP32, every parameter | None |
| Optimizer | Two FP32 arrays, every parameter | None |
| Activation/workspace | 4 GB | Included in 2 GB cache/workspace |
| Other device overhead | 1 GB | 0.5 GB |
| Planning limit | 32 GB | 8 GB |

Fill in every ledger row. Compute the total before and after margin, then compare to the appropriate limit.

**Expected reasoning after your own attempt:** Training weights = 6 GB, gradients = 6 GB, optimizer = 12 GB, activation/workspace = 4 GB, overhead = 1 GB; total = 29 GB, with reserve = 30 GB. Remaining after margin = 2 GB. Inference weights = 3 GB, cache/workspace = 2 GB, overhead = 0.5 GB; total = 5.5 GB, with reserve = 6.5 GB. Remaining = 1.5 GB. Both are conditional planning fits, not verified allocations. Identify compatibility, actual peak, other process demand and quality as unknowns. Different precision is part of this comparison; do not attribute the whole difference to backward computation.

### 12.3 Compare batch timing and service cost (SIM)

A fictional service on one device has two routes for the same accepted work type:

| Route | Batch | Service time | Queue | Other request time | Accepted output quality |
|---|---:|---:|---:|---:|---|
| A | 2 items | 20 ms | 5 ms | 5 ms | Meets stated requirement |
| B | 6 items | 36 ms | 20 ms | 5 ms | Meets stated requirement |

Assume sequential full batches without idle gaps for service throughput, and nonoverlapping phases for an illustrative request. Calculate throughput, example E2E latency and amortized service time per item. Require illustrative E2E latency at most 50 ms.

Expected: A = 100 items/s, 30 ms E2E, 10 ms amortized; B ≈ 166.67 items/s, 61 ms E2E, 6 ms amortized. A satisfies the declared latency constraint and B fails, despite the higher service throughput. For a separate synthetic full-job window of 1 hour at ₹90 device rental, with 18,000 accepted results, device rental = ₹0.005 per accepted result. Do not infer the full-job count from the full-batch rate: the complete time window can include other work or idle periods.

### 12.4 Journal exercise — do independently

Open the L15 entry in `learning-notes.md`. Use its distinct 2B FP16-parameter scenario, 3 GB cache/workspace, 1 GB margin and synthetic 7 GB planning limit. Record your own calculation before consulting the existing journal answer key. Explain which inputs could change the estimate and what evidence would be required to revise the provisional decision.

Suggested evidence ID: `L15-E01`; class `SIM`; fixture identifier `L15-paper-ledger-v1`. Record your own diagram, calculation, assumptions, decision and unknowns. Mark the actual learning status only after completing your own work. Do not mark OBS, actual GPU execution, or verified real-world hardware support based on this exercise.

### 12.5 Practical exit checks

- Both ledgers use consistent units, explicit formats and separate memory domains.
- All listed allocations are counted once, and margin is applied once.
- Timing calculations distinguish batch service, queueing and throughput.
- Decision is conditional, rejects known insufficiency and leaves missing evidence unknown.
- The record contains no private prompts, credentials, device identifiers, unrelated logs or actual paid resource use.

## 13. Independent practice, solutions and formula reference

Work without the solutions first. Unless stated otherwise, all numerical fixtures are synthetic (SIM), GB is decimal, all declared component sizes coexist at the specified peak and any margin is additional. The examples use simplified models, not measured execution results.

### 13.1 Questions

1. **Conceptual:** Explain the difference between model weights, activations, gradients and optimizer state. Which are normally absent from ordinary inference and which remain necessary?
2. **Learning versus prediction:** For the toy prediction `w × x`, with weight 3, input 4 and target 10, find prediction and squared discrepancy. A supplied update changes the weight to 2.5; recompute the values. Does this prove generalization?
3. **Uniform precision:** Calculate raw weight payload for 2.5B parameters in FP32, FP16, BF16 and INT8. Find the FP16 saving relative to FP32 in GB and percent.
4. **Mixed storage:** A model stores 600 million values in INT8, 400 million in FP16 and 0.08 GB metadata. Find raw value payload and total listed storage.
5. **Training ledger:** 2B trainable FP32 parameters, FP32 gradients, two FP32 optimizer arrays, 5 GB combined activation/workspace, 1 GB other overhead and 2 GB margin. Find demand before/after margin and compare to a 40 GB budget.
6. **Trainable subset:** 500M FP16 parameters, only 50M trainable, one FP32 gradient and two FP32 optimizer arrays for the trainable subset, no master copy, 1.2 GB activation/workspace and 0.3 GB overhead. Find total before margin. Explain why activation memory is not necessarily proportional to trainable parameter count.
7. **Peak overlap:** A system has 8 GB persistent state and distinct non-overlapping phases with 2, 5 and 3 GB additional peak allocations. Find peak and the incorrect sum-of-phases result. What if a 1 GB margin is required?
8. **Inference capacity:** Weights 3 GB, fixed overhead 0.5 GB, per-request state plus workspace 0.6 GB per active request and 1 GB margin. With an 8 GB budget find maximum integer concurrency and the demand at that limit and one more request.
9. **Unit distinction:** A fictional specification sheet states a capacity of exactly 8 GiB. Convert to bytes and decimal GB. Compare with a proposed 8.4 GB total planning requirement, assuming the entire capacity is available for the calculation. Does this establish successful allocation?
10. **Cache sizing:** For the simplified KV model, 12 layers, 8 KV heads, head dimension 64, 2 bytes/value, three sequences of 256 stored positions. Calculate bytes per position across layers and total cache in MiB. Double the stored sequence lengths.
11. **Unequal lengths:** With the same cache model as Q10, two sequences store 128 and 384 positions. Calculate logical cache payload in MiB, then payload provisioned if two separate static buffers each reserve 512 positions.
12. **Batches:** Batch 5 completes in 25 ms; batch 12 completes in 48 ms. Compute service throughput and amortized service time per item. With queues of 4 and 15 ms respectively and other request overhead of 6 ms each, compute illustrative E2E latency and select the route for a 60 ms maximum.
13. **Streaming metrics:** First output token arrives at 150 ms, last of 11 tokens at 650 ms. Compute TTFT, E2E latency, average ITL and after-first-token rate. Why is ITL undefined for one token?
14. **Training steps:** 2,400 examples, 60 per batch, two full epochs, one optimizer step per batch, 0.25 s per step. Calculate steps and step-only time; add 5 s setup.
15. **GPU-hours:** A job reserves four devices for 3 hours at a fictional ₹80 per GPU-hour. Another route reserves two for 5 hours at the same rate. Find device hours and rental costs; compare elapsed time and cost.
16. **Serving cost:** One route costs ₹360 in rental for 60,000 completed attempts, 57,000 accepted. Each accepted result contains 200 generated output tokens. Calculate cost per thousand accepted requests and per million accepted output tokens.
17. **Energy:** Route X averages 400 W for 30 minutes, Y 250 W for 60 minutes, matched full-system boundary and accepted work. Calculate kWh and identify the lower-energy route.
18. **Quality gate:** A synthetic comparison reports 99 accepted results out of 100 at 90 ms, 97 at 65 ms, and 93 at 40 ms. Require at least 96/100 and at most 70 ms for the specified latency statistic. Which is a candidate? What would a real evaluation need?
19. **Multi-device ledger:** Two devices each have 10 GB planning limit. A 16 GB model is split 9 GB/7 GB; each GPU additionally needs 1.5 GB live overhead and 0.5 GB margin. Check the plan; what about an equal split? What missing evidence remains?
20. **Diagnostic case:** A hypothetical service's weight file occupies 2 GB, advertised GPU memory is 8 GB, and a supplied long-context request reports an OOM. Name at least four missing facts, two possible memory mechanisms, and one safe next step. Explain why neither a larger GPU nor an immediate driver update is a verified solution.

### 13.2 Detailed solutions

1. Parameters store learned numerical state; activations are intermediate forward results; gradients represent sensitivity to the objective; optimizer state retains update-related information. Ordinary inference normally does not need backward gradients or optimizer state, but still requires parameters, live intermediates, temporary buffers and potentially cache state.
2. Before: `3 × 4 = 12`; `(12 − 10)² = 4`. After: `2.5 × 4 = 10`; squared discrepancy = 0. One example does not prove performance on unseen data; the update was supplied, not derived.
3. FP32 10 GB; FP16 5 GB; BF16 5 GB; INT8 2.5 GB. FP16 saving = 5 GB = 50% of the FP32 payload. Actual workload memory may not decrease by that fraction.
4. `0.6 + 0.8 = 1.4 GB` values; plus metadata = 1.48 GB. No runtime allocation included.
5. Weights 8 GB, gradients 8 GB, optimizer 16 GB, activation/workspace 5 GB, overhead 1 GB. Live total = 38 GB; planned = 40 GB; remaining = 0 GB after the specified margin. Conditional boundary fit only. Missing additional allocations would invalidate it.
6. Weights = 1 GB; gradients = 0.2 GB; optimizer = 0.4 GB; activation/workspace = 1.2 GB; overhead = 0.3 GB. Total = 3.1 GB. Forward execution and backward dependencies can still span substantial frozen parts of the model; trainable parameter fraction does not set activation size.
7. Peak = `8 + max(2,5,3) = 13 GB`; incorrect sum = 18 GB. With margin, 14 GB. This relies on the stated non-overlap and inclusive phase-specific accounting.
8. Available for request-specific components = `8 − 3 − 0.5 − 1 = 3.5 GB`. `floor(3.5/0.6) = 5`. Five need `3 + 0.5 + 3 + 1 = 7.5 GB`; six need 8.1 GB, too much. No verified admission policy follows.
9. `8 × 1,073,741,824 = 8,589,934,592 bytes ≈ 8.589934592 GB`. Difference ≈ 0.189934592 GB after the stated requirement. Conditional arithmetic fit, not a usable-memory or allocation guarantee.
10. Per position: `2 × 12 × 8 × 64 × 2 = 24,576 bytes = 24 KiB`. Total positions 768; cache = 18,874,368 bytes = 18 MiB. Doubling lengths gives 36 MiB under identical assumptions.
11. Current positions = 512, logical payload = 12 MiB. Static reserved positions = 1,024, provisioned payload = 24 MiB. Allocator or cache metadata is excluded.
12. Batch 5: `5/0.025 = 200 items/s`, `25/5 = 5 ms/item`, E2E `4 + 25 + 6 = 35 ms`. Batch 12: `12/0.048 = 250 items/s`, `48/12 = 4 ms/item`, E2E `15 + 48 + 6 = 69 ms`. Only batch 5 meets the illustrative deadline; real latency distributions are not known.
13. TTFT 150 ms; E2E 650 ms; remaining interval = 500 ms; 10 gaps; mean ITL = 50 ms; after-first-token rate = `10/0.5 = 20 tokens/s`. With one token there are zero inter-token gaps, so no average gap is defined.
14. Steps per epoch = 40; total = 80; step-only time = 20 s; plus setup = 25 s. This is not time to a particular model quality.
15. Four GPUs: 12 GPU-hours, ₹960, 3 hours elapsed. Two GPUs: 10 GPU-hours, ₹800, 5 hours elapsed. Four is faster but costs 20% more in this model. Check equivalent accepted work and billing conditions before comparing.
16. Cost per thousand accepted requests = `360/57,000 × 1,000 ≈ ₹6.32`. Accepted output tokens = 11,400,000. Cost per million = `360/11.4 ≈ ₹31.58`. The rental includes unsuccessful attempts; other costs excluded.
17. X = `0.4 kW × 0.5 h = 0.2 kWh`; Y = `0.25 × 1 = 0.25 kWh`. X consumes less energy despite higher power, assuming both deliver equivalent accepted work.
18. Only the second route (97/100, 65 ms) satisfies both synthetic constraints. Real evaluation needs representative tasks, a stated quality metric, suitable sample size, matched precision/workload, latency distribution, error rates and uncertainty.
19. Uneven split: A = `9 + 1.5 + 0.5 = 11 GB` (fails), B = 9 GB (fits). Equal split = 10 GB on each, conditional boundary fit. Need supported partitioning, real peak memory, communication and numerical quality evidence. Aggregate capacity does not rescue the first plan.
20. Examples of missing facts: stored versus loaded weight format, input/output length, number of active sequences, cache architecture/policy, usable VRAM, temporary peaks, exact error source, framework/driver compatibility. Plausible mechanisms include cache growth and workspace/temporary copies; other processes or allocator behavior may also contribute. Safely request a sanitized existing error category and an explicit memory ledger; do not rerun the failure. Neither hardware purchase nor changing drivers is justified by file size alone.

### 13.3 Formula reference

| Quantity | Formula and condition |
|---|---|
| Raw parameter payload | `P × bytes_per_value`; add each format group separately |
| Decimal GB | `bytes / 10^9` |
| Binary GiB | `bytes / 2^30` |
| Planning requirement | Modeled simultaneous live demand + margin |
| Headroom remaining | Declared planning limit − planning requirement |
| Per-request memory bound | `floor((limit − fixed demand − margin) / per-request demand)` for a positive constant per-request demand; no feasible route if fixed demand plus margin exceeds limit |
| Uniform KV payload | `2 × layers × KV_heads × head_dim × bytes_per_value × sum(stored_positions)` under the stated uniform cache assumptions |
| Full-batch service throughput | Batch items / service time in seconds, assuming continuous full sequential batches |
| End-to-end latency | Completion time − arrival time; sum nonoverlapping critical-path phases only |
| Mean ITL (defined here) | `(last token time − first token time) / (output token count − 1)` for more than one token |
| Step-only time | Steps × assumed step duration, or sum varying durations |
| Allocated GPU-hours | Device count × hours for equal-duration reservations |
| Rental cost | Allocated device hours × assumed device rate, if that billing model applies |
| Cost per accepted result | Total included cost / accepted result count (positive count) |
| Energy | Average W × seconds = J; average kW × hours = kWh |

### 13.4 Misconceptions to correct

- “Inference means the model does not compute.” It performs forward computation and may repeat it many times.
- “A conversation that remembers previous tokens trains its weights.” A request cache or externally stored history can change without a parameter update.
- “FP16 training takes two bytes per parameter total.” That counts one representation, not gradients, optimizer state, intermediates, extra copies and margin.
- “All training always needs 16 or 18 bytes per parameter.” These are possible accounting outcomes for specific choices, not laws.
- “KV cache equals the model checkpoint.” It contains request-dependent internal representations, not learned parameters.
- “Eight items in 40 ms means each response takes 5 ms.” That is an amortized service-time calculation; the individual response may take the batch time plus queueing and other phases.
- “Faster tokens/s always means a better interactive service.” Output quality, time to first token, gaps, end-to-end latency, errors and cost all matter.
- “Two 8 GB GPUs guarantee one 16 GB allocation.” Ordinary local memory pools remain separate; supported placement is required.
- “A conditional fit proves the job will run.” Compatibility, actual peaks, external consumption and quality remain to be established.
- “Lower wattage means lower energy or lower cost.” Duration, billing and the boundary matter.

## 14. Closed-book mastery verification and progression

This is a lesson-level self-check, separate from the module's formative assessment and final mastery criteria. Complete it without looking at section 13. Do not mark yourself complete merely because the answers are present. All inputs are SIM. Use decimal GB unless explicitly stated.

### 14.1 Assessment (20 points)

**A — Architecture and state (4 points).** Draw training and inference flows. Label forward, loss, retained activation, backward, gradients, optimizer update and request cache where relevant. Explain which parameter state changes and why ordinary inference needs temporary memory. Award one point for each: training dependency path, inference path, state distinction, memory explanation.

**B — Roadmap mastery memory case (5 points).** A 3B-parameter FP16 model needs 3 GB other live overhead and 1 GB headroom. Compute raw weights, modeled demand before margin, planning requirement and nominal difference against a 12 GB advertised capacity. Explain why the result is not an allocation guarantee. One point for each correct calculation and explanation.

**C — Cache (3 points).** Eight layers, two KV heads, 64 values per head, two bytes/value, two independent sequences of 1,024 stored positions. Find per-position bytes across layers and total MiB. Explain one implementation reason the actual allocated cache may differ. One point each.

**D — Latency/throughput (4 points).** Route A serves one item in 15 ms; B serves eight in 40 ms. Each route has 5 ms preprocessing/postprocessing combined; queueing is 0 and 20 ms respectively. Calculate both service rates and example E2E latencies. Identify the only route meeting a 50 ms deadline and explain why B's amortized 5 ms/item is not individual latency. One point for the pair of rates, one for the pair of latencies, one for decision, one for explanation.

**E — Engineering decision (4 points).** A hypothetical job uses three GPUs for 2 hours at ₹90/GPU-hour; compare with two GPUs for 2.5 hours at the same assumed rate. Calculate device hours and rental cost for both. Name two necessary missing facts before an actual run and explain one safety constraint. One point per route's correct pair of values, one for two relevant missing facts, one for a safety constraint.

### 14.2 Answer key and scoring

- A: Training forward produces outputs and retained intermediates, objective enables backward gradients, optimizer changes selected parameter state. Inference uses trained weights to compute an output, retaining temporary or request state as required but no normal optimizer update. Award using the four criteria in A.
- B: weights `3B × 2 = 6 GB`; before margin `6 + 3 = 9 GB`; planning requirement `9 + 1 = 10 GB`; nominal difference `12 − 10 = 2 GB`. Advertised capacity is not necessarily a process's usable budget; unknown allocator/driver/other process usage, peak allocations, format/operator compatibility and units must be checked. A calculation cannot establish successful allocation.
- C: per-position payload `2 × 8 × 2 × 64 × 2 = 4,096 bytes = 4 KiB`; total `4,096 × 2,048 = 8,388,608 bytes = 8 MiB`. Examples of implementation variation: static provisioning, block padding, sharing, compression, eviction or offloading.
- D: A ≈ 66.67 items/s; B = 200 items/s. A E2E 20 ms; B E2E 65 ms. A meets the modeled deadline; B does not. Batch throughput amortizes the service interval across items; one response's elapsed time is not the amortized interval.
- E: first route 6 GPU-hours and ₹540; second route 5 GPU-hours and ₹450. First is faster but costs more in the stated rental model. Missing facts might include measured/estimated time at matched accepted quality, compatible hardware/software, actual peak memory, real billing and data authorization. A safety constraint is no unapproved allocation, stress test, expense or private data access.

Suggested lesson readiness: at least 16/20 and all critical distinctions correct (weight payload versus peak demand; planning fit versus verified execution; throughput versus latency; no unsupported or unsafe execution). If a critical distinction is missed, remediate it and complete a fresh equivalent case regardless of score. This local self-check does not replace the module's formal gates, project assessment, or safety requirements.

### 14.3 Remediation and handoff

If you miss A, redraw the flows with state labels. If you miss B, revisit L06/L10 and sections 5–7; reconstruct the ledger using separate columns for value count, bytes/value and domain. If you miss C, revisit the definition of stored positions, KV heads and byte conversion. If you miss D, revisit L01 and distinguish completion count from elapsed time. If you miss E, revisit L14 and list costs per billing boundary and quality conditions.

Complete your L15 journal entry with your own answers and honest evidence class. A conceptual SIM result is sufficient for this lesson's arithmetic goals, not a demonstration of actual system capability.

**Next scheduled lesson:** `16-gpu-utilization-vram-oom-and-compatibility-diagnosis.md`.

Lesson 16 will build on the resource ledgers, memory-domain distinctions and software stack to interpret supplied GPU telemetry and distinguish possible memory exhaustion from other failure categories. Defer detailed telemetry commands and diagnosis until that lesson. Later ML and infrastructure studies will teach gradient mathematics, optimizers, training code, LLM serving runtimes, distributed implementation and systematic capacity validation.
