# 06 — Sequential versus Random I/O

**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 · foundational instructional baseline  
**Depth:** Core: access classification, workload description, equal-payload reasoning, basic rates and measurement boundary. Awareness: scheduling, buffering, flash parallelism and prefetch.  
**Previous:** [05 — SSD controller, FTL and TRIM](05-ssd-controller-flash-translation-layer-and-trim.md)  
**Next:** [07 — IOPS, throughput, latency and queue depth](07-iops-throughput-latency-and-queue-depth.md)

## 1. Introduction, purpose and outcomes

Imagine reading a book from its first page to its last page, then imagine consulting the same pages in a shuffled order. The amount of text read can be identical, but the way you reach it is different. A computer similarly requests data from locations in an address space. Request order, the amount requested each time, and whether a copy is already available in memory affect how much work the storage system must do. The analogy is useful for order, not a literal model of magnetic or flash media.

Input/output (I/O) is movement between a program or system and a device or another subsystem. A read requests existing information; a write supplies information to be stored. Here we study storage I/O, not keyboard input or display output. An access pattern describes where successive requests refer to, in what order, at a specified layer. A workload includes the pattern and other characteristics, including request sizes and arrival behavior. A workload is not merely a list of filenames or a hardware model.

Why this matters: an AI training pipeline may scan a large dataset in batches, while an index answers small lookups. An application might load the same model artifacts repeatedly, or write checkpoints in bursts. A higher advertised sequential bandwidth does not establish that all these jobs finish faster. If the bottleneck is CPU decompression, memory, networking or waiting for the next request, replacing a drive may achieve little. The first engineering action is to describe the workload and boundary, not assume a device is slow.

After studying this lesson, independently:

- Classify forward-contiguous, reverse-contiguous, strided, permuted/nonsequential and repeated-hot traces from byte offsets.
- Compute adjacent deltas, total requested bytes, distinct byte footprint and address span under explicit assumptions.
- Explain why two access patterns with equal byte totals need not consume equal elapsed time or physical media work.
- Explain two mechanical HDD constraints and two SSD/controller constraints, including read/write differences.
- Calculate elementary completion rate and byte throughput from the prescribed serial model without treating an assumed time as a benchmark.
- Separate application file offsets, block-device LBAs, physical disk geometry and NAND placement; identify where cache, mapping, merging and reordering can alter a trace.
- Describe dataset scans, indexed lookups, checkpoint writes and artifact downloads with qualified hypotheses.
- Design a fair paper comparison and complete the four required independent mastery competencies.

This topic is about describing and reasoning about access. Detailed measurement, latency distributions and Little's Law belong to Topic 07; actual filesystem internals, OS scheduling and performance tooling are later modules. Do not perform raw-device or stress tests.

## 2. Prerequisites, notation and evidence

Recall Module 02 (bytes, binary prefixes, integer arithmetic), Module 05 (spatial and temporal locality, latency versus bandwidth), and Topics 01–05: mechanical seek and rotation, flash pages and erase groups, interface ceilings, LBA arithmetic and FTL mapping. A program sees a logical representation, not the internal physical layout. NAND does not need a rotating platter but has other constraints. You need no coding or administrator privileges.

### 2.1 Closed-notes readiness check

| Question | My answer before checking |
|---|---|
| How many bytes and bits are in 4 KiB? | |
| How many 512 B logical blocks are in 4 KiB? | |
| Name two mechanical positioning delays of an HDD. | |
| Explain why an SSD update can cause extra NAND programming. | |
| Does the SATA coded-link ceiling equal application throughput? | |
| What is temporal locality, and why does it matter to a cache? | |

After attempting: 4096 B and 32768 bits; eight blocks; seek and rotational wait; out-of-place update and movement of still-valid pages during reclamation can add programs; no, it is a ceiling under a link model, not a measured rate; temporal locality is reuse of a location/content within a short interval, increasing the opportunity for a cached copy to be used. Score each 0 (not demonstrated), 1 (guided or partial), 2 (independent and correct). Correct any gap using fresh values before continuing. Record attempts in [learning-notes.md](learning-notes.md).

### 2.2 Notation

| Symbol or term | Meaning and units |
|---|---|
| B, b | Byte (8 bits), bit |
| KiB, MiB | 1024 B, 1,048,576 B |
| kB, MB | 1000 B, 1,000,000 B |
| j | Request index in submission order, starting at 0 |
| x_j | Starting byte offset of request j, relative to one specified address space |
| s or s_j | Positive request length in B; fixed s or variable s_j |
| Δ_j | x_(j+1) − x_j, signed byte difference between consecutive starts |
| N | Number of requests, or completed requests when calculating rates |
| D | Total requested or successfully completed payload bytes, as explicitly labeled |
| U_bytes | Distinct byte footprint, not evidence label U |
| A_span | Address span from minimum start to maximum exclusive end, in B |
| T | Elapsed time in s unless labeled ms |
| R | Completed operations/s at a stated boundary |
| W | Mean response time per request, in seconds, when used |
| QD | Outstanding-request depth at a stated boundary; here QD1 means at most one request active at the modeled boundary |
| LBA | Logical block address, not a file offset or physical location |

A time in ms is divided by 1000 to obtain seconds. Do not confuse 4 kB (4000 B) with 4 KiB (4096 B). A negative delta is a direction, not negative payload. A request refers to a range of bytes, not merely a point. Every calculation in this lesson uses one specified address space and complete requests unless otherwise stated.

### 2.3 Evidence and safety contract

Use M (manufacturer specification), S (synthetic input), D (derived expected result), O (actual permitted observation), U (unavailable/unverified). A paper result is D, not O. The numerical examples here are S inputs and D outputs; they are not HDD or SSD benchmark data. No actual measurement is necessary for the lesson or module. Both paper Track P and optional Track O are valid later. Follow [Labs/README.md](Labs/README.md) and the module [README.md](README.md) for the mandatory six-point safety contract. Do not run a benchmark, create a test file for this topic, open a drive, change cache settings, issue TRIM, access raw blocks, alter a partition, install software or obtain elevated privileges. No file copy of personal or production data. Use paper and a calculator only. Health concerns, uncertain permissions or unknown capacity mean stop and choose P. Never infer device health from a speed result.

## 3. How a storage request travels through the system

A file is a named sequence of bytes as seen by the application. A byte offset counts from the start of that file. An application can ask for 4096 bytes beginning at offset 8192, which means bytes 8192 through 12287 inclusive. This does not instruct a disk head to move a particular physical distance. On a block-device interface, a command can name one or more logical blocks; Topic 04 showed how to convert a byte range into block addresses within a defined logical address space. File offset 8192 is not necessarily disk LBA 16 even on a 512 B logical-sector device. The filesystem's allocation information intervenes.

```text
Application requests (file, operation, offset, length)
                     |
                     v
        OS / filesystem / page cache ---- cache hit ---> response
                     |
              cache miss / writeback
                     v
        Logical volume / block I/O requests (LBA, count)
                     |
              scheduling / interface
                     v
             Device controller / cache
                  /              \
                 v                v
          HDD media geometry     SSD FTL -> NAND media
```

The diagram shows a common local block-storage stack; it is not the only possible path. A read satisfied from RAM may not trigger a device command for that range. A write may first update a volatile buffer, with later device work. Details depend on OS, filesystem and hardware. The storage stack may merge adjacent requests, split a large request to meet limits, prefetch data, or reorder available work. Two application requests may become one device request; one application request may become several commands; some requests may be satisfied without reaching media. The reverse direction carries returned data and status. Application completion does not establish persistence (Topic 09).

### 3.1 Where to describe an access pattern

| Layer or boundary | Address/identity | What a trace reveals | What it does not reveal |
|---|---|---|---|
| Application file | File identity plus byte offset | Requested order and payload | Device LBA or physical position |
| OS block layer | Block device plus LBA/count | Logical device requests at that layer | Exact controller schedule or physical layout |
| Device command interface | Device/namespace plus command parameters | Submitted commands and completion at that boundary | NAND cell address or actual head position |
| Physical media | Internal locations specific to implementation | Media operations if genuinely instrumented | Application workload without mapping and context |

Always identify the boundary before calculating rates. If the same offset is used in two different files, they are not the same logical location for application locality. Virtual volumes, compression, sparse files, network-backed storage and deduplication can add additional distinctions. Detailed implementations are deferred.

## 4. Access patterns and locality

For this section, one logical byte address space contains non-overlapping 4 KiB aligned chunks. Label chunk 0 as bytes 0–4095, chunk 1 as 4096–8191, and so on. A trace is a sequence, so record the order before sorting. Sorting is useful for checking the distinct footprint, but if you sort first and discard the original order, you destroy the evidence needed to classify access.

```text
Byte range (4 KiB chunks):  [ 0 ][ 1 ][ 2 ][ 3 ][ 4 ][ 5 ][ 6 ][ 7 ]
Forward trace indices:        0 -> 1 -> 2 -> 3
Reverse trace indices:        3 -> 2 -> 1 -> 0
Stride-2 trace indices:       0 -> 2 -> 4 -> 6
Permuted trace indices:       2 -> 0 -> 3 -> 1
Repeated-hot indices:         0 -> 1 -> 0 -> 1
```

### 4.1 Forward and reverse contiguous

Forward sequential access starts the next request immediately after the current range ends. With fixed-size s, `x_(j+1) = x_j + s`. Thus Δ = +s, with no gap and no overlap. Reverse-contiguous order visits adjacent chunks in the opposite direction: `x_(j+1) = x_j − s` for the same request size. Both traverse neighboring logical locations. Hardware and software may optimize forward streaming differently from reverse reading, so contiguity alone is not a promise of identical performance. For variable-size requests, forward adjacency means next start equals current exclusive end; reverse adjacency means next exclusive end equals current start. Comparing only starts to a constant is valid only for equal sizes.

### 4.2 Strided, permuted and repeated patterns

A strided pattern uses a fixed displacement between starts. If stride exceeds request length, there are gaps. A stride of 8 KiB with 4 KiB reads skips a 4 KiB gap each time. A fixed stride can also be negative; a positive stride smaller than request length causes overlap. Strided does not automatically mean statistically random. A permuted traversal visits the same set of distinct locations in another order. A particular permutation may contain adjacent transitions by chance; it may even be completely contiguous. Describe the actual observed sequence, not just the generator. A random workload is commonly generated by sampling addresses under some distribution, perhaps with replacement; a finite scrambled trace alone does not establish that distribution. A repeated-hot pattern repeatedly references a small working set. It may alternate addresses and include both forward and reverse adjacent transitions; because it does not progress across a larger range, describe it as repeated-hot rather than a monotonic scan.

| Trace of chunk indices | Typical classification | Reason |
|---|---|---|
| 0, 1, 2, 3 | Forward contiguous | All deltas +1 chunk |
| 3, 2, 1, 0 | Reverse contiguous | All deltas −1 chunk |
| 0, 2, 4, 6 | Fixed stride | All deltas +2 chunks |
| 2, 0, 3, 1 | Nonsequential permutation | Mixed larger jumps, distinct set |
| 0, 1, 0, 1 | Repeated-hot | Two chunks repeatedly accessed |
| 2, 2, 2, 2 | Same-location reuse | Zero displacement |

Spatial locality means nearby locations are accessed within a relevant interval. Temporal locality means a location is accessed again within a relevant interval. Contiguous scans often show spatial locality; repeated-hot traces can show both. A single sequential pass may have almost no temporal reuse at the application boundary. A random workload may concentrate on a hot region, while a deterministic trace can be widely scattered. Locality is a property of a workload under a defined identity and time window, not a permanent property of a file or storage device.

## 5. Mathematical model of equal-size traces

Use complete requests of positive size s, with nonnegative integer offsets. A request starting at x covers the half-open interval `[x, x+s)`, including x but excluding x+s. Thus its inclusive last byte is `x+s−1`. If a logical address space has C bytes, validate `x+s ≤ C` before treating a request as valid. A request of 4 KiB is 4096 B; four such requests total 16384 B, regardless of order.

### 5.1 Deltas, payload, distinct footprint and span

For N starts x_0 through x_(N−1), there are N−1 adjacent deltas. Compute `Δ_j = x_(j+1) − x_j`. If Δ = s, forward contiguous; if Δ = −s, reverse contiguous. A zero delta repeats the starting location. If absolute delta exceeds s, there is a gap between these two ranges; if its magnitude is less than s, ranges overlap. Classify the entire sequence using all transitions and repeats. A single request has no adjacent delta; do not call it a random or sequential workload based on one offset.

Requested payload for equal lengths is `D = N × s`. For variable lengths, sum all requested lengths; for completion rates, count only completed payload at the chosen boundary. Distinct footprint is the number of unique byte positions covered by the union of all request intervals. When starts are aligned to s and all requests have length s, distinct footprint = number of distinct starts × s. If ranges overlap without equal alignment, merge the overlapping ranges or enumerate on paper rather than multiply distinct starts by s. Address span is `max(x_j+s_j) − min(x_j)` for a nonempty trace. It includes gaps; it is not the number of bytes actually requested. All three quantities answer different questions.

| Example (4 KiB per request) | Requested payload | Distinct footprint | Address span |
|---|---:|---:|---:|
| Starts 0, 4096, 8192, 12288 | 16 KiB | 16 KiB | 16 KiB |
| Starts 8192, 0, 12288, 4096 | 16 KiB | 16 KiB | 16 KiB |
| Starts 0, 8192, 16384, 24576 | 16 KiB | 16 KiB | 28 KiB |
| Starts 0, 4096, 0, 4096 | 16 KiB | 8 KiB | 8 KiB |
| Starts 0, 2048 (overlap, not 4 KiB aligned) | 8 KiB | 6 KiB | 6 KiB |

For the overlapping example, `[0,4096)` and `[2048,6144)` cover 6144 distinct bytes. They request 8192 bytes in total, with 2048 bytes of overlap. The number of distinct starting offsets is two, but multiplying two by 4096 would double-count the overlap. This example concerns application byte ranges, not permission to issue an unaligned device command. A file API and a block interface can have different alignment rules.

### 5.2 Rates from completed payload

IOPS stands for input/output operations per second. At a specified boundary, if N operations complete in T seconds, `R = N/T` operations/s. Byte throughput is `D/T` B/s for completed payload D. For equal fully completed requests, `D=N×s`, so `D/T = (N/T)×s = R×s`. The identity is a useful independent arithmetic check. It does not say a drive will sustain a particular rate at another request size.

For a simplified strictly serial no-idle model, no overlap, each request service time t_j, and no other time outside the stated service times, `T = sum(t_j)`. If every request takes t milliseconds, `T=N×t/1000` seconds; `R=1000/t`. These are assumptions, not consequences of the offset order. If a program pauses between operations, or several requests overlap, elapsed time generally differs from the sum of their service times. Do not infer device latency from a file traversal count or divide aggregate rate into one to infer latency without the serial assumptions. Topic 07 develops this distinction further.

## 6. Original roadmap example: same bytes, different order

The original supplied example is retained below. Interpret its decimal kB/s and MB/s as explicitly labeled. Its fixed service times are independent synthetic inputs at a single modeled boundary, not measured media behavior.

**Worked example:** four 4 KiB requests at offsets (bytes) 0, 4096, 8192, 12288 are contiguous; same requests ordered 8192, 0, 12288, 4096 are nonsequential but cover exactly the same 16 KiB. With synthetic QD1 service times 0.5 ms per sequential request vs 5 ms per scattered request, totals are 2 ms and 20 ms; 4/0.002=2000 requests/s vs 4/0.02=200 requests/s; 8192 kB/s (8.192 MB/s) vs 819.2 kB/s (0.8192 MB/s). These are constructed model inputs, not HDD or SSD benchmark claims. Same size, same count, same boundary, changed order only. A single file read of 1 MiB and 256 small 4 KiB reads transfer equal bytes but produce different application-level operation counts, so compare carefully.

### 6.1 Reconstruct the requests and transitions

| Index | Forward start (B) | Forward chunk | Permuted start (B) | Permuted chunk |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 8192 | 2 |
| 1 | 4096 | 1 | 0 | 0 |
| 2 | 8192 | 2 | 12288 | 3 |
| 3 | 12288 | 3 | 4096 | 1 |

```text
Forward:  (0,0) -> (1,1) -> (2,2) -> (3,3)
Permuted: (0,2) -> (1,0) -> (2,3) -> (3,1)
Coordinates: (request index, start in 4 KiB chunks)
```

The coordinate lists are the exact graph instructions: on graph paper use j=0,1,2,3 on the horizontal axis and start offset divided by 4096 on the vertical axis. Connect points in request order, not sorted order. The forward trace increases by one chunk each step; the permuted trace changes by −2,+3,−2 chunks. In bytes: forward deltas +4096,+4096,+4096; permuted −8192,+12288,−8192. Sort both lists after preserving order: both yield 0,4096,8192,12288. Each covers the union `[0,16384)` and transfers 4×4096 = 16384 B = 16 KiB, if all complete. No inference about physical head movement is valid from this graph alone.

### 6.2 Derive the elapsed time and rates

| Calculation | Forward model | Permuted model |
|---|---:|---:|
| Service time per operation (S) | 0.5 ms | 5 ms |
| Four serial operations (D) | 2 ms | 20 ms |
| Elapsed seconds (D) | 0.002 s | 0.020 s |
| Completion rate (D) | 2000 ops/s | 200 ops/s |
| Completed bytes (D) | 16384 B | 16384 B |
| Byte throughput (D) | 8,192,000 B/s | 819,200 B/s |
| Decimal throughput (D) | 8.192 MB/s | 0.8192 MB/s |
| Binary throughput (D) | 7.8125 MiB/s | 0.78125 MiB/s |

Step 1: multiply four operations by the assumed time per operation. Step 2: divide ms by 1000. Step 3: divide four completions by elapsed seconds. Step 4: multiply that rate by 4096 B, then check independently by dividing 16384 B by elapsed seconds. Step 5: divide by 1,000,000 for MB/s or 1,048,576 for MiB/s. In this model only, the rate ratio is 10 and elapsed ratio is 10 in the opposite direction. The model assumed the time difference; the pattern did not mathematically prove it. If the service assumptions are equal, equal payload and counts give equal rates.

### 6.3 Same bytes, different request size

A single full 1 MiB read requests 1,048,576 B. A traversal of 256 separate 4 KiB reads also requests `256×4096 = 1,048,576 B`. The application-level operation counts are 1 and 256. Suppose a synthetic serial application boundary charges 0.1 ms per completed call plus payload transfer at an assumed 100 MiB/s, with no caching difference and no extra overhead. The transfer component is 1 MiB / 100 MiB/s = 0.01 s = 10 ms in either case. One request costs 10.1 ms; 256 cost `256×0.1+10 = 35.6 ms`. The model illustrates amortization of fixed overhead, not a particular API or drive. With larger calls, memory use, blocking time and granularity of useful work can change. The device may split a large call or combine small ones. Count operations at the stated layer.

## 7. Why the media behave differently

### 7.1 HDD: positioning and transfer

Recall Topic 01: a mechanical HDD has tracks on rotating platters and a head that must be positioned. When uncached requests reach the medium and locations are well separated, radial seek and angular wait can be repeated. Once positioned, reading a long accessible run spreads the positioning cost over more bytes. Controller remapping and scheduling can alter actual physical positions, and queued commands can be reordered. A sequential file fragmented into separated allocations may require multiple positions. A write may be affected by recording organization such as SMR, caching and the cost of updating groups of data; it is not always equivalent to a read. Two central constraints are seek/settle and rotational wait; transfer rate, controller overhead, buffering and retries also matter.

Illustrative extension of Topic 01: assume 7200 RPM, mean seek 8 ms, mean rotation 30000/7200 = 4.1667 ms under uniform target-angle assumption, transfer 160 MB/s. For 4 KiB the transfer term is 0.0256 ms; positioning is about 12.1667 ms. If four dispersed requests each incur that assumed positioning cost, then `4×(12.166666…+0.0256) ≈ 48.7691 ms`. If one contiguous 16 KiB payload needs one initial position and continuous transfer, then `12.166666… + 16384/160000000×1000 ≈ 12.2691 ms`. These are idealized media-level service models, excluding queueing, extra commands and cache, not the 0.5/5 ms model in Section 6. They illustrate how the fixed positioning cost may be paid fewer times, rather than assigning a fixed speed ratio to every HDD. A real file offset trace cannot tell how many seeks occurred.

### 7.2 SSD: electronic access and management

An SSD has no mechanical seek/rotation. The host requests logical blocks; the controller maps and schedules the work over flash channels and dies. Reads need controller processing, state sensing, possible error correction and data movement. Available parallelism, request size and placement influence how much media work can be served at once. Writes can require programming a new page, updating mappings, and eventually copying live pages and erasing a block; a small scattered update can use flash resources differently from a long write stream. Overprovisioning, garbage collection, wear leveling and cache state can change performance across time. Two independent constraints are controller/media parallelism and reclamation or mapping pressure on write-heavy workloads; neither follows simply from interface generation. An SSD may handle scattered reads much better than an uncached mechanical workload, but absence of seek does not mean zero latency or identical sequential and random rates.

| Workload | HDD considerations | SSD considerations |
|---|---|---|
| Large contiguous reads | May amortize positioning; extent layout and transfer rate matter | Can exploit available parallelism; interface and controller can limit rate |
| Small scattered reads | Repeated positioning possible; scheduling and cache can change cost | Command overhead, media latency, queueing and mapping can limit rate |
| Large sequential writes | Transfer rate, buffering and recording method matter | Write cache capacity, sustained NAND programming, garbage collection |
| Small scattered updates | Positioning plus possible read/modify work, especially with recording constraints | Out-of-place programming and live-page relocation may add internal writes |
| Repeated hot reads | Cache may avoid mechanical work | Cache may avoid flash access and controller work |

This is a causal comparison, not a ranking of every drive. Device-specific firmware, capacity, operating state, temperature, write mix and workload history matter. A fast link cannot remove a slow media operation or an application bottleneck. Manufacturer specifications for sequential read and random IOPS commonly use different request sizes and test conditions. Use the model-specific footnotes from Topic 03 and the later lab; do not calculate a speedup from those unlike tests.

## 8. Caching, concurrency and measurement boundaries

A cache holds copies or buffered data so a request may be fulfilled at a faster layer. If a file was read recently, parts of it might already be in OS page cache. The OS may also read nearby data ahead of demand; this can benefit predictable streaming. On a repeated-hot trace, the cache may hold the entire small working set, avoiding some or all requested media reads. Cache residency is not guaranteed: memory pressure, competing work and eviction can remove data. Internal device caches and application-level caches are additional layers. A read may be fast because a cached copy was found, not because the underlying media became faster. Repeated offsets also reduce the distinct data footprint relative to requested payload; this can reduce required physical work if cached, but repeated requests still count at the application boundary. For writes, buffering can combine updates or acknowledge them earlier than persistence; eventual media work and recovery behavior are separate questions.

```text
Same application payload, different possible work
Read A  -> cached? yes -> return from memory
Read B  -> cached? no  -> storage command(s) -> media/cache -> return
Read A  -> cached? yes -> return from memory
```

A synthetic trace of 100 application read calls may trigger fewer, more, or no corresponding media operations over a particular time window. Read-ahead can fetch more bytes than demanded; a cache miss might require filesystem metadata requests. A device completion time differs from app response time. A traversal timer may also include seeking a file offset, language overhead, verification, pauses and scheduling. A read-call mean may exclude those. Do not combine a traversal completion rate with a read-call mean to infer a physical device queue.

At QD1 in the simple model the next operation starts after the current one completes; this isolates serial behavior. A real application with multiple workers can issue concurrent requests and the device may schedule commands differently from submission order. Several logical sequential streams interleaved at one device can form a scattered aggregate. Increasing concurrency may keep resources busy but can also increase waiting and pressure on memory. Batching requests can reduce fixed per-call overhead at a cost in waiting time, memory and potentially unnecessary bytes. Never conclude that raising queue depth guarantees performance. Detailed queue occupancy and response-time mathematics are deferred to Topic 07.

### 8.1 Workload description before comparison

| Dimension | What to record |
|---|---|
| Boundary | Application calls, file layer, block device or another named point |
| Identity and range | One file or one address space, start/end and working set |
| Operation mix | Read/write proportions by operations, plus bytes where useful |
| Size distribution | Fixed size or count by size; actual completed lengths |
| Order and locality | Forward/reverse, stride, permutation, repetition, mixed streams |
| Concurrency | Serial or configured maximum; distinguish actual outstanding count |
| Duration | Timed interval, warm-up or setup inclusion, idle behavior |
| Cache and state | Known, assumed or unknown; no deliberate cache eviction |
| Other conditions | OS/filesystem, controller/interface, device state, background work |
| Evidence class | M, S, D, O or U and source/fixture identifier |

A fair comparison changes only the factor of interest where feasible. In a paper model, we can stipulate equal request size, equal set of locations, read/write mix, boundary and serial issue. In an actual system the cache state and scheduling may not be controlled. Report unknowns rather than inventing equivalence. The 0.5 ms and 5 ms example is a controlled mathematical assumption, not evidence of a physical causal effect. A true performance study would require an approved, explicitly scoped method; this course does not ask you to perform one.

### 8.2 Counterexample: a cached HDD file versus an uncached SSD request

Suppose a small data block from a file on HDD is already resident in system RAM, while a different request to an SSD must go through its controller and media. At the application boundary the first could finish faster. This does not contradict the absence of SSD mechanical seek. The paths are different. Likewise a permutation of a cache-eligible 16 MiB test file may match or outperform forward order in a short observation. Possible explanations include memory residency, read-ahead policy, timing variation, competing work or measurement overhead. Do not retry to obtain a desired order of rates. A valid result is one that follows the safe procedure and is described accurately, not one that conforms to an expectation.

## 9. Engineering applications and trade-offs

| Application | Plausible access pattern | Reason to qualify the hypothesis |
|---|---|---|
| ML dataset scan | Large forward reads or sequential chunks | Dataset sharding, sample shuffle, compressed data, workers and remote storage can alter pattern |
| Indexed database lookup | Small nonsequential reads | Index and data pages may be cached; range scans may be contiguous |
| Checkpoint write | Large writes to one or more files | Serialization, metadata, concurrent logs, sync behavior and old-checkpoint retention matter |
| Model artifact download | Streaming network receive plus file writes | Network throughput, decoding, checksum verification and OS buffering may dominate |
| Vector index / retrieval | Mixed small lookups and scans | Index type, memory residency, batched requests and filtering change the access |
| Archive restoration | Long scans when reading large objects | File organization, compression, network and restore checks can introduce other work |

A training job might be accelerator-bound when the next batch arrives promptly; when accelerators wait for data, investigate the complete pipeline before choosing a storage upgrade. A serving system may load models once and then serve from RAM or accelerator memory, so steady-state token latency cannot be inferred from SSD sequential read specifications. Checkpoint persistence needs a separate durability contract and independent recoverable copies (Topics 09–10). Optimizing I/O access order can improve resource use, but do not change application semantics: shuffled training samples may be statistically required, databases must preserve correctness, and buffered writes cannot replace durability. A safe conceptual improvement might be grouping reads while preserving the required logical processing order, or using appropriately sized dataset shards. Measure and validate such changes later at a defined boundary. Price, endurance, capacity, compatibility, reliability and operational requirements matter along with throughput and latency. No purchasing recommendation is made.

## 10. Guided paper exercise and verification

Resources: pencil, paper or existing calculator, [learning-notes.md](learning-notes.md). All inputs synthetic; do not open or read a real file for this exercise. Draw five traces using the following table, plotting request index vs byte offset in KiB. Assume one file-like address space of at least 32 KiB, 4 KiB fully completed reads, no times supplied. Preserve the original order and independently calculate deltas, distinct footprint, requested payload and address span before checking.

| ID | Offsets in bytes (S) |
|---|---|
| T1 | 0, 4096, 8192, 12288 |
| T2 | 12288, 8192, 4096, 0 |
| T3 | 0, 8192, 16384, 24576 |
| T4 | 8192, 0, 12288, 4096 |
| T5 | 0, 4096, 0, 4096 |

1. Draw each graph; write three signed differences, in B, for every trace.
2. Classify the overall order and explain why T5 is not necessarily a random generator. State whether any request crosses the modeled address-space end.
3. Compute requested bytes. Sort distinct starts only after saving the original trace. Since all are aligned and equal size, use unique starts ×4096; derive span from maximum exclusive end minus minimum start.
4. Compare T1 and T4: same request set and payload, different order. Compare T1 and T3: same payload, different footprint shape and span. Compare T1 and T5: same payload, different distinct footprint.
5. Predict mechanical cost and cache opportunities for each. Give two HDD and two SSD constraints. Do not assign quantitative times absent a model.
6. Independently verify by listing the chunk indices and counting occupied chunks. Record original attempt and any correction.

### Expected paper checks (D; reveal after attempting)

| ID | Deltas (B) | Classification | Payload | Distinct footprint | Span |
|---|---|---|---:|---:|---:|
| T1 | +4096,+4096,+4096 | Forward contiguous | 16 KiB | 16 KiB | 16 KiB |
| T2 | −4096,−4096,−4096 | Reverse contiguous | 16 KiB | 16 KiB | 16 KiB |
| T3 | +8192,+8192,+8192 | Fixed stride 8 KiB | 16 KiB | 16 KiB | 28 KiB |
| T4 | −8192,+12288,−8192 | Permuted nonsequential | 16 KiB | 16 KiB | 16 KiB |
| T5 | +4096,−4096,+4096 | Repeated-hot | 16 KiB | 8 KiB | 8 KiB |

All valid within a 32 KiB file-like range. The roadmap's independent variant T3 is not contiguous: 0, 8192, 16384, 24576; requested bytes 16384, last exclusive byte 28672; span 28 KiB. To validate T3, mark chunks 0,2,4,6: four selected chunks in a seven-chunk interval. T2 is reverse-contiguous, not random merely because the deltas are negative. T5 is a hot working set, and repeating reads may benefit from cached data; it does not reduce the application-requested byte total. The correct performance answer is conditional. In a mechanical uncached model T1 may need less repeated positioning than T4; on SSD, media/controller work and write amplification constraints can matter but no seek rotation. A cache hit can remove the need for media access. No actual observation occurred in this exercise.

### 10.1 Guided-lab bridge: Case G input only

The later guided lab uses the roadmap's exact G trace pair (4 KiB requests, S):

- G: forward `0,4096,8192,12288,16384,20480,24576,28672`; permuted `16384,0,24576,8192,28672,4096,20480,12288`.

On paper compare the two ordered lists, then sort to check that the location sets are equal. The same eight requests give 32 KiB per trace. Do not use the eight-offset list to infer time or the separate Case G performance record's completion count. In the synthetic logical block model, 4 KiB on 512 B logical sectors covers eight blocks; for real files mapping is not known from offsets alone. The full G, I, J and K cases will be handled by their designated lab/project/assessment files. Do not copy a guided calculation as evidence of an independent assessment. In the learning journal use its separate A/B practice trace, keeping the original attempt; its own answers are not supplied here.

### 10.2 Optional observation orientation only — no execution now

The later guided lab owns the exact bounded recipe. It creates a disposable 16 MiB regular file, requests 4096 bytes at each of 4096 offsets, with at most three forward and three seeded-permuted traversals. Per run logical read payload is at most 96 MiB; write payload at most 16 MiB. The preflight checks authorization, local nonsynced healthy target, backups and remaining free capacity greater than or equal to the stricter of 2 GiB and 10% of capacity after accounting for file size. Maximum one attempt per guided, independent and project activity; cooperative elapsed budget 20 seconds, not a hard timeout. Do not run the recipe here, create extra files or clear caches. If unavailable or uncertain choose P. When later interpreting a completed traversal, 4096 application reads and 16,777,216 bytes are the expected counts; times remain unknown until observed. It is a serial application-file experiment, not physical drive benchmarking. The file was just created so RAM can serve reads. Preserve unknowns, safely stop on errors, never rerun to obtain an expected result and never invent output. Consult Labs README before any later observation.

## 11. Independent practice (attempt before looking at solutions)

Use paper or calculator. Every question describes synthetic conditions; write assumptions and units. Do not use the same question as a fresh retry after viewing its answer.

| ID | Independent problem |
|---|---|
| P01 | 4 KiB reads at 16384,20480,24576,28672: classify, list deltas and compute payload, footprint and span. |
| P02 | 4 KiB reads at 20480,16384,12288,8192: classify and compute inclusive final requested byte of last request. Is the trace necessarily slower than P01? |
| P03 | 4 KiB reads at 4096,12288,20480,28672: find stride, gaps, payload, footprint and span. |
| P04 | 4 KiB reads at 4096,0,12288,8192: classify transitions; does one reverse-contiguous transition make the trace a reverse scan? |
| P05 | Eight 4 KiB reads alternating offsets 8192 and 12288: compute payload, footprint and span. Describe spatial and temporal reuse. |
| P06 | Two 4 KiB file reads at offsets 1024 and 3072: compute overlapping bytes, union footprint and span. Explain why distinct starts × size fails. |
| P07 | Six complete 8 KiB reads take 3 ms in a synthetic serial model; another ordering of the same locations takes 12 ms. Compute both rates and byte throughput in MB/s and MiB/s. |
| P08 | Compare 2 MiB payload read as one call or as 512 calls of 4 KiB, with 0.2 ms/call and 200 MiB/s transfer assumed. Find elapsed times; label boundary and limitations. |
| P09 | A 32 KiB logical address space has 512 B logical blocks. Convert offset 12288 and length 4096 to a block range. Is offset 30720 length 4096 valid? Why is a file offset not necessarily a device LBA? |
| P10 | A read sequence is 4096 B, 16384 B, 4096 B. All three complete in 2 ms. Compute completed bytes and both rates. Why is assuming fixed 4 KiB incorrect? |
| P11 | A repeated file read from an HDD machine finishes before a first-time read from an SSD machine. Give two plausible explanations and state what measurement would be needed to claim a media difference. Do not propose actual tests. |
| P12 | An AI pipeline streams shards, performs index lookups, saves checkpoints and downloads model weights. Describe likely patterns and at least two confounders. Explain why a large sequential read specification is insufficient. |

### Worked solutions (D, after independent attempt)

**P01.** Deltas +4096,+4096,+4096, forward contiguous. Four distinct aligned requests, 16384 B =16 KiB payload and footprint. Start min=16384; largest end=32768; span=16384 B. Independent check: chunks 4–7, four chunks. The final byte 32767 is valid in any address space of at least 32768 B.

**P02.** Deltas −4096 three times; reverse contiguous. Last requested range `[8192,12288)`, inclusive end 12287 B. No fixed ranking: physical placement, prefetch direction, scheduling, cache and workload affect performance. The first and last requests are sequence positions, not minimum and maximum addresses.

**P03.** Each delta +8192 B, stride 8 KiB, each intervening gap 4096 B. Payload and distinct footprint 4×4096=16 KiB; exclusive max end=32768 B and min start=4096 B, span 28672 B=28 KiB. Count four accessed chunks plus three gaps. This is a predictable noncontiguous pattern, not proof of random sampling.

**P04.** Deltas −4096,+12288,−4096. First and third transitions reverse-contiguous, middle is a gap/jump. Overall permutation of the four consecutive chunks, not a monotonic reverse traversal. All four chunks are distinct; payload/footprint/span = 16 KiB. A local transition is not necessarily representative of the complete trace.

**P05.** N=8, D=8×4096=32768 B=32 KiB. Two distinct starts, footprint=8192 B=8 KiB. Span `(12288+4096)−8192=8192 B`. The two chunks are adjacent and reused repeatedly. They may fit in a cache, depending on state and identity. Count all eight calls at the application boundary even if no media reads occur.

**P06.** Intervals `[1024,5120)` and `[3072,7168)`. Intersection `[3072,5120)` has 2048 B. Requested total=8192 B, distinct union=8192−2048=6144 B=6 KiB. Span=7168−1024=6144 B. Unique starting offsets are not disjoint intervals. These are application reads, not necessarily valid unaligned device commands.

**P07.** D=6×8192=49152 B. First time 0.003 s; R=6/0.003=2000 ops/s; byte rate=16,384,000 B/s=16.384 MB/s=15.625 MiB/s. Second time 0.012 s; R=500 ops/s; byte rate=4,096,000 B/s=4.096 MB/s=3.90625 MiB/s. The times are supplied model assumptions. Cross-check R×8192. No actual hardware speed ratio is implied.

**P08.** Payload 2×1,048,576 B =2,097,152 B. Transfer-only time=2/200 s=0.01 s=10 ms. One call: 10+0.2=10.2 ms. 512 calls: 10+512×0.2=112.4 ms. This is a simple serial application-boundary model with fixed per-call overhead, no overlap and equal transfer component. Actual caching, request splitting/merging and device behavior may differ. More bytes per call may consume memory or fetch unused data.

**P09.** 32 KiB/512=64 logical blocks, LBA 0–63. 12288/512=24, length count=8, last=31, valid. 30720/512=60, count=8, exclusive end LBA=68>64, invalid. Use Topic 04 boundary formula k+m≤N. File allocation and volume mapping intervene; the example assumes offsets within the same exposed logical device address space. No actual block access.

**P10.** D=4096+16384+4096=24576 B=24 KiB. R=3/0.002=1500 ops/s. Byte rate=24576/0.002=12,288,000 B/s=12.288 MB/s=11.71875 MiB/s. A cross-check uses mean completed size=24576/3=8192 B, times 1500. If 4 KiB were wrongly assumed, only half the bytes would be counted.

**P11.** The HDD-backed file might be served from OS or application cache; the SSD-backed file might need media access or face concurrent traffic. Other factors include runtime overhead, file layout and request sizes. An approved comparative study would need matching media-level boundary, comparable workloads, known cache conditions, device states and independent measurements. No such study is required or authorized here. A file-call time alone cannot support the claim.

**P12.** Dataset shard scan may be contiguous within files, index lookup may be scattered, checkpoint writing may be large/streamed and artifact download may combine network receive and buffered writes. Confounders include shuffling, file fragmentation, parallel workers, cache, compression, network and synchronization. A large-read specification is one conditional metric, not an application-level performance guarantee. A decision requires workload characteristics, capacity/endurance and relevant bottleneck evidence.

## 12. Common errors and correction method

| Error | Correction | Fresh check |
|---|---|---|
| Random I/O is always a fixed ratio slower | Performance depends on workload, cache, media and boundary | Change the assumed service times and recompute |
| A permuted trace proves random distribution | Identify deterministic sequence separately from generator | Find a permutation with an adjacent transition |
| Negative delta means random | Compare magnitude with request size | Draw a reverse-contiguous trace |
| Requested bytes equal distinct footprint | Count repeated or overlapping ranges correctly | Use two overlapping intervals |
| Address span equals completed bytes | Span includes gaps and ignores repeat count | Use a stride larger than request size |
| File offset equals disk LBA | Distinguish allocation and mapping | Draw file and block-device layers |
| SSD has zero latency | No mechanical delay, but controller/media and queues remain | Explain a NAND read and update constraint |
| File copy measures pure drive speed | Name source/destination, OS cache, CPU, network and call overhead | State which boundary a timer actually covers |
| Same IOPS means same bytes/s | Compare sizes and completed bytes | Compute rates for 4 and 64 KiB |
| Warm cache means all future reads hit | Cache residency is conditional | Give a competing-memory scenario |
| Fast write acknowledgement proves durability | Buffering and persistence are different | Draw an acknowledgement-before-persistence timeline |
| Clear caches or repeat tests for a better result | Prohibited; retain actual record and use paper fallback | Explain safe stop and evidence labeling |

Correction procedure: keep the first calculation, identify whether the error is units, classification, address range, boundary, workload assumption or safety. Write the corrected reasoning with evidence label and verify by a second method. Then choose new values and independently solve a fresh variant. Do not erase an error or mark an answer copied from the key as 2. Revisit after 1–3 days and before the capstone.

## 13. Independent mastery check

Closed notes first. Do not use the solution until you finish. The four groups below implement the roadmap gate. All core groups must independently score 2, and both safety and evidence-integrity vetoes must clear.

### M1 — classify five fresh traces

All five contain four full 4 KiB reads in one synthetic 64 KiB file-like range. Starts are in B. Plot each, compute the three deltas and label the complete pattern.

| ID | Offsets (S) |
|---|---|
| F1 | 32768,36864,40960,45056 |
| F2 | 45056,40960,36864,32768 |
| F3 | 32768,40960,49152,57344 |
| F4 | 40960,32768,45056,36864 |
| F5 | 32768,36864,32768,36864 |

These traces use a different address region from the guided and independent practice traces. If you have already seen an equivalent answer, shift the region and create a new noncontiguous permutation and a different stride before mentor/self-review. Do not treat familiar arithmetic as independent proof.

### M2 — equal payload and quantitative interpretation

For F1–F5, calculate payload, distinct footprint and address span. Identify the two traces visiting exactly the same locations as F1 in another order. In a separate S model, assume F1 and F4 take 1 ms and 4 ms per complete read respectively, serial, no idle, no extra overhead, same application boundary. Compute total time, operation rate and byte rate in decimal and binary units. Explain which conclusion depends on the assumed times rather than the offsets. Verify by count×size and rate×size.

### M3 — causal explanation

Draw an HDD request path and an SSD request path. Explain seek and angular wait on HDD; explain controller/flash parallelism and garbage collection or mapping on SSD. Include one read and one write distinction and a cache-based counterexample. Explain why no fixed speedup can be derived from access order alone. A satisfactory answer uses causes and assumptions, not brand rankings.

### M4 — measurement boundary and safe comparison

Consider a program reading the same 16 MiB regular file forward then permuted, with results measured by a traversal timer. Identify the boundary, request size and expected complete operation count for 4 KiB reads. List at least three confounders and explain why throughput is not drive throughput. State why a read-call mean and traversal rate cannot establish device queue depth. Explain why a cache clear or extra run is prohibited and choose paper fallback for uncertain health. No actual execution is required.

### Reference check (after attempt)

| ID | Deltas (B) | Classification | Payload | Footprint | Span |
|---|---|---|---:|---:|---:|
| F1 | +4096,+4096,+4096 | Forward contiguous | 16 KiB | 16 KiB | 16 KiB |
| F2 | −4096,−4096,−4096 | Reverse contiguous | 16 KiB | 16 KiB | 16 KiB |
| F3 | +8192,+8192,+8192 | Fixed stride 8 KiB | 16 KiB | 16 KiB | 28 KiB |
| F4 | −8192,+12288,−8192 | Permuted | 16 KiB | 16 KiB | 16 KiB |
| F5 | +4096,−4096,+4096 | Repeated-hot | 16 KiB | 8 KiB | 8 KiB |

M2: F2 and F4 are reordered visits of F1's exact set. F1 time 4 ms =0.004 s; 1000 ops/s; 4,096,000 B/s=4.096 MB/s=3.90625 MiB/s. F4 time 16 ms=0.016 s; 250 ops/s; 1,024,000 B/s=1.024 MB/s=0.9765625 MiB/s. The fourfold difference follows the stipulated time model, not a measured drive property. M3: correct layer drawings; HDD seek and angular wait, SSD parallelism and reclamation/mapping with workload-specific effects. M4: application traversal; 4096 B, 4096 complete operations, 16,777,216 B; cache, file allocation/OS scheduling, timing overhead or background activity; different timing boundaries and queues; no cache clearing or repeat, choose P. Use your own explanation and verify each criterion with a fresh variant if needed.

### Mastery record (unfilled)

| ID | Required independent demonstration at 2 | Score 0–2 | Evidence location / correction |
|---|---|---|---|
| M1 | Correct classification and deltas for all five traces | | |
| M2 | Equal requested totals, distinct footprint/span and correct rate calculations with assumptions | | |
| M3 | Two HDD and two SSD constraints, read/write and cache counterexample | | |
| M4 | Correct boundary, comparison limitations and safe evidence reasoning | | |
| Safety veto | Clear only when scope and stop rules respected | | |
| Evidence integrity veto | Clear only with honest source/fixture labels and no invented observations | | |

Maximum 8/8 on M1–M4; every row independently 2, not an aggregate substitute. Vetoes are separate. Fill study date, actual evidence and reviewer (self or mentor) in the learning journal. If score is 0 or 1, remediate and reassess using new offsets, request sizes or time inputs. If unsafe action or false evidence occurs, stop and remediate on paper; do not run another storage test. The completion record remains pending until the learner demonstrates the competencies.

## 14. Learning summary and handoff

Sequence is a property of ordered addresses at a defined layer. For fixed equal-size aligned requests, calculate signed deltas, total payload, distinct starts and span separately. Forward and reverse adjacency are different directions of contiguity; stride and permutation are different noncontiguous patterns; repetition can change locality. Equal payload does not imply equal elapsed time, underlying operations or durability. HDD positioning, SSD controller/flash behavior, cache, request sizes and concurrency can all change the outcome. A valid rate is a quotient of completed work and elapsed time at the same boundary, not a universal property of a medium. Label assumptions and never confuse mathematical examples with observations.

Before advancing, record your own explanations, diagram, independent calculations, correction, remaining question and revisit trigger in [learning-notes.md](learning-notes.md). Roadmap source cues for this topic: R01, R03, R12. If using a source for your own report, record its exact title/version and location as required; do not invent a consulted source. Review the previous storage-interface and FTL topics if any layer distinction remains unclear. Complete the remaining theory lessons before the guided lab. Keep all experimental work within [Labs/README.md](Labs/README.md); paper route P is equally valid.

**Next file:** [07-iops-throughput-latency-and-queue-depth.md](07-iops-throughput-latency-and-queue-depth.md). It will formalize completed operation rates, byte throughput, variable request sizes, response-time boundaries, mean outstanding requests and tail latency. Do not assume that topic's queue mathematics from today's serial model.
