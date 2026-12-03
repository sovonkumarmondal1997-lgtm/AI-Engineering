# 06 — Disk Capacity, I/O Latency and Throughput Interpretation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `06-disk-capacity-io-latency-and-throughput-interpretation.md`

## 1. Learning objectives and prerequisite readiness

A storage device can have hundreds of gigabytes of free space and still be too slow for an application's workload. Conversely, a nearly full filesystem can reject a write even when its storage device responds quickly. These are different engineering problems, and they require different evidence.

This lesson teaches you to interpret storage capacity and storage performance together without confusing them. You will learn to reason about how data travels from an application to persistent storage, why requests wait, how to calculate storage rates, and how to recognize possible constraints safely.

By the end, you should be able to:

- Distinguish device capacity, filesystem capacity, used space, available space and inode availability.
- Explain the path of a read or write through the operating system, filesystem cache, block layer and storage device.
- Calculate I/O operations per second (IOPS), throughput, mean operation size, mean latency and simple storage headroom estimates.
- Explain how sequential and random access, request size, read/write mix, parallelism and queue depth affect performance.
- Interpret average and tail latency, outstanding requests, `await`, `aqu-sz` and `%util` within their measurement boundaries.
- Distinguish application-visible completion, device I/O completion and durable persistence.
- Evaluate storage-related hypotheses using application, memory and device evidence; recognize when to stop and escalate.

### 1.1 Prerequisite checkpoint

Revisit Modules 05–07 (memory hierarchy, storage devices and device interfaces), 09–10 (OS memory management and filesystems), and 11 (terminal and shell foundations) as needed. Build on Lessons 01–05 in this module.

| Readiness question | Expected understanding |
|---|---|
| Why is RAM different from persistent storage? | Ordinary RAM is volatile; persistent storage is designed to retain data without continuous power, subject to its durability guarantees. |
| What is a filesystem? | An organization and management layer that exposes files and directories and tracks data and metadata on storage. |
| What is a page cache? | RAM used by the operating system to hold file-backed data and potentially defer storage transfers. |
| What is one KiB? | Exactly 1,024 bytes. |
| How many seconds are in 20 ms? | 0.020 s. |
| What is throughput? | Completed work divided by a defined elapsed interval. |
| Is high resource utilization sufficient evidence of a bottleneck? | No. It must be interpreted alongside demand, waiting, correctness and useful work. |

If any answer is unclear, revisit only the relevant concept before continuing. No programming, root privileges, administrator access, additional hardware, new software or paid cloud services are necessary.

### 1.2 Learning progression and evidence convention

Study capacity and units first; next follow the request path; then learn rates, latency, queueing and access patterns; finally interpret platform counters and perform the supplied investigations. Advanced storage benchmarking, direct I/O tuning, RAID configuration, filesystem repair and production storage administration belong to later modules.

All numeric examples, diagrams with values, telemetry and logs in this lesson are **SUPPLIED-SYNTHETIC** unless otherwise stated. Computations made from them are **CALCULATED**. Predictions based on assumptions are **ESTIMATED**. A manufacturer's stated rate is a **SPECIFICATION**, not an observed result. Only actually collected authorized observations are **OBSERVED**. Missing or incompatible evidence is **UNKNOWN**, never automatically zero. Nothing in the examples demonstrates the performance of your actual computer.

## 2. Storage capacity: how much data can fit?

### 2.1 Device, volume and filesystem

The word *disk* is often used informally for any storage device, including a solid-state drive (SSD). A physical device is not the same thing as a filesystem mounted by the operating system. One physical device can contain multiple partitions and filesystems; one logical volume can also span more than one device. A virtual disk can be backed by a host file or remote storage. A filesystem may use only part of the visible device capacity.

```text
Physical storage / virtual storage backing
                  |
         Partition or logical volume
                  |
              Filesystem
        +---------+---------+
        |                   |
     File data          Metadata
        |                   |
        +------ Files and directories ------> application
```

This is a simplified conceptual hierarchy, not a mandatory layout for every operating system. A storage number should always identify the object it describes. For example, a 1 TB device may contain a 500 GB volume, and the filesystem on that volume may expose less user-available space after metadata and reserved allocations.

### 2.2 Capacity, used space, free space and available space

| Quantity | Question it answers | Typical units |
|---|---|---|
| Device capacity | How much addressable storage does the device expose? | B, GB, TB |
| Filesystem total | What capacity does this filesystem report? | B, GiB |
| Used space | How much space is accounted for as occupied under the filesystem's rules? | B, GiB, % |
| Free space | How much storage is not allocated under the reported accounting? | B, GiB |
| Available space | How much can the relevant user or workload allocate according to the reported rules? | B, GiB |
| Quota | What allocation limit applies to a user, project or workload? | B, files, or other defined limits |

Free and available space can differ. Some filesystem space is reserved for metadata, system operation or privileged users; a quota can further constrain allocation. Snapshot retention, copy-on-write allocation, compression, sparse files and shared storage can make a logical file size differ from the space actually allocated. Do not assume that deleting a file would immediately release all its apparent space, or that unused space in another filesystem is available here. These mechanisms are awareness topics, not administration tasks for this lesson.

### 2.3 Decimal and binary units

Use the conventions from Lesson 02. Storage manufacturers commonly express device capacity using decimal units, while operating systems and tools may display binary quantities, decimal quantities or ambiguous labels. Read the actual unit definition.

| Unit | Exact bytes |
|---|---:|
| 1 kB | 1,000 |
| 1 KiB | 1,024 |
| 1 MB | 1,000,000 |
| 1 MiB | 1,048,576 |
| 1 GB | 1,000,000,000 |
| 1 GiB | 1,073,741,824 |
| 1 TB | 1,000,000,000,000 |
| 1 TiB | 1,099,511,627,776 |

**Worked example — the same capacity in two units.** A hypothetical device exposes 500,000,000,000 bytes. In decimal units it is 500 GB. In binary units, divide by 1,073,741,824 B/GiB:

\[
500,000,000,000 / 1,073,741,824 \approx 465.66\ \text{GiB}
\]

The physical byte count has not changed. A difference in displayed quantities alone does not mean storage has disappeared. Filesystem overhead or partitioning may cause additional differences, but that is a separate explanation.

### 2.4 Worked example — nominal capacity usage and headroom

Purpose: quantify space occupancy and estimate how much additional data could fit in a simple model.

Assume a fictional 500 GB volume, with 450 GB occupied. For the arithmetic only, assume no additional reservations, quotas, metadata growth or hidden shared allocations.

\[
U_{space}=\frac{S_{used}}{S_{total}}\times100\%
\]

Here $S_{used}$ is occupied storage and $S_{total}$ is total storage in the same units; $U_{space}$ is nominal occupancy.

1. Divide 450 GB by 500 GB: 0.9.
2. Multiply by 100: 90% occupied.
3. Subtract 450 GB from 500 GB: 50 GB nominal remaining.
4. If a proposed artifact requires 30 GB of additional allocation, the estimated remaining space is 20 GB before other growth or reservations.

```text
Nominal capacity: 500 GB (each # or . represents 25 GB)
[##################..]
 450 GB used   50 GB nominal free
```

The estimate is not a guarantee of successful allocation. For example, if 10 GB of the nominal remainder is reserved and not available to this workload, actual reported availability may be only 40 GB; adding 30 GB then leaves 10 GB of estimated usable headroom. Actual accounting may be more complex. Use the filesystem's reported available space and a documented workload limit, not just the arithmetic difference. A displayed filesystem percentage can also use a different denominator than used divided by nominal total.

A full filesystem is primarily a capacity or allocation problem. It does not require slow device I/O to cause application errors. There is no universal safe storage occupancy percentage; headroom depends on filesystem, workload, temporary allocation, retention, recovery and other requirements.

### 2.5 Inodes and file-count limits

In many Unix-like filesystems, an inode stores information about a filesystem object, such as permissions, ownership and pointers or references to its data. Directory entries associate names with filesystem objects. Some filesystems have a limited pool of inodes; other designs allocate metadata differently. Inode availability is not universally a fixed capacity.

Suppose a teaching filesystem supports 100,000 inodes, of which 99,900 are allocated. There are 100 remaining, or 0.1% of the nominal count. Even if the filesystem reports 20 GB available, a workload needing 200 new distinct files may encounter a metadata allocation limit. Do not equate the number of directory entries with the number of unique inodes; hard links can refer to the same object, and directories also need metadata.

**Engineering significance:** a dataset containing millions of small files may encounter a file-count or metadata-processing problem even though its total byte count looks modest. Capacity planning must consider both data and metadata. Do not create files to deliberately exhaust either resource.

## 3. Internal storage I/O mechanisms

### 3.1 What is an I/O operation?

I/O means input/output. In this lesson, storage I/O means operations involving reading or writing stored data and related device requests. A program can also perform network I/O, but the metrics here refer to a specified storage boundary. A read transfers data toward the requesting layer; a write transfers data toward storage. Filesystem metadata, flushes and discards can generate separate types of operations.

An application request, a filesystem operation, a block-device request and an internal flash operation are not necessarily one-to-one. A large application read may split into multiple device requests; adjacent smaller operations may merge; a cache hit may avoid a device read altogether. Therefore an application's operations/s must not be confused with device IOPS.

### 3.2 The request path

```text
Application: read data or write output
          |
          v
Runtime / OS file interface
          |
          v
Filesystem: map file offsets, manage metadata
          |
          +--> Page-cache hit --> copy/return data to application
          |
          v  miss or writeback
Block layer / driver / submission queues
          |
          v
Device controller / internal queues / device cache
          |
          v
Persistent media (HDD platters or SSD flash)
          |
          +--> completion reported back through layers
```

The illustration describes a common buffered local block-storage path, not a universal architecture. Remote filesystems, virtual devices, direct I/O and memory-mapped access can follow different routes. Storage can also perform work for the OS or another process without the application's direct involvement.

**Read example:** a program asks for a record. The filesystem locates the relevant file range. If the data is in the page cache, the read may complete without a new physical transfer. Otherwise, the system submits one or more requests to the storage device and may wait. Completion makes the requested data available to the caller, subject to the relevant interface.

**Write example:** a normal buffered write can copy new data into RAM and mark pages dirty. Writeback subsequently sends dirty data to the storage layer. The program may receive a successful return before that writeback completes. Some applications request synchronous persistence; exact guarantees depend on the interface, filesystem and storage stack. Section 7 explains durability separately.

### 3.3 HDD and SSD behavior

An HDD has moving components. Random access may require head positioning and waiting for the requested portion of the rotating platter. Sequential access can often amortize these mechanical delays over more data. HDD latency also depends on command scheduling, buffering and workload mix.

An SSD stores data in electronic nonvolatile memory, with a controller mapping logical addresses to physical flash locations. It has no moving read/write head. Internal channels and flash dies may serve requests concurrently, while controller management, error correction and flash housekeeping can affect timing. Writes can involve additional internal work, including erase and relocation operations. SSD random access is generally less mechanically constrained than HDD access, but its performance still depends on access pattern, operation size, read/write mix and device state.

These mechanisms explain why different access patterns may have different costs. They do not establish a universal latency or throughput value for a device class. Do not infer measured performance from interface labels such as SATA or NVMe alone. Published specifications are conditional on their stated test configuration.

### 3.4 Where time is spent

An operation can experience waiting before submission, waiting in a driver or device queue, actual service, and completion handling. An application may wait for several such operations and perform CPU work between them.

```text
Time (ms)       0       2             7       9       12
                |-------|-------------|-------|--------|
Application     starts  request submitted             returns
Device                  | queue wait  |service|
                         <---- device boundary ---->
Application     <------------ end-to-end 12 ms -------->
```

In this fictional example, the selected device boundary starts at 2 ms and ends at 9 ms. Waiting is 5 ms; service is 2 ms; device-boundary response is 7 ms. The application takes 12 ms, which includes other work before and after the device interval. Real instrumentation can use different boundaries and may not separately expose waiting and service.

Do not subtract unrelated averages to derive a queue delay. If device mean latency is 7 ms and application mean latency is 12 ms from different populations, their difference may not describe any real component. The above subtraction is valid only for the explicitly supplied single-operation timeline.

## 4. IOPS, throughput and operation size

### 4.1 IOPS: count of operations per second

IOPS is a rate of I/O operations at a declared layer. For this lesson's read/write fixtures, count completed read and write operations during an interval. State whether failures, discards or flushes are included in other metrics; do not mix populations.

\[
R_{io}=\frac{N_{io}}{T}
\]

- $N_{io}$: number of completed operations in the window.
- $T$: elapsed duration in seconds, positive.
- $R_{io}$: operations per second (IOPS).

**Worked example.** A supplied 5 s sample contains 1,200 completed reads and 300 completed writes, with no other operation classes in the fixture.

- Read IOPS = 1,200 / 5 = 240.
- Write IOPS = 300 / 5 = 60.
- Combined read/write IOPS = (1,200 + 300) / 5 = 300.
- Read fraction by operation count = 1,200 / 1,500 = 80%; write fraction = 20%.

A rate of 300 IOPS does not reveal the amount of data transferred or how quickly each operation finished. It also does not measure offered demand when arrivals exceed completions.

### 4.2 Throughput: data volume per unit time

\[
R_B=\frac{V}{T}
\]

$V$ is transferred bytes, $T$ is elapsed seconds, and $R_B$ is bytes per second. Convert into MB/s by dividing B/s by 1,000,000; convert into MiB/s by dividing by 1,048,576. Use the same interval and boundary for every quantity. If reading and writing share a device, report both directions and their sum only when the desired metric is combined transferred volume. That sum does not automatically equal useful application payload.

**Worked example.** A device completes 120 MiB of reads and 30 MiB of writes in 5 s.

- Read throughput = 120 / 5 = 24 MiB/s.
- Write throughput = 30 / 5 = 6 MiB/s.
- Combined throughput = 30 MiB/s = 31,457,280 B/s = 31.45728 MB/s.

In Section 4.1, 80% of operations were reads. In this example 80% of the transferred bytes were reads as well, but that equality need not hold. Read/write ratios should state whether they are operation-based or byte-based.

### 4.3 Mean operation size

\[
\overline{S}=\frac{V}{N_{io}}
\]

Here $\overline{S}$ is mean bytes/operation for a matching, nonempty population. Rearranging gives:

\[
R_B=R_{io}\times\overline{S}
\]

The units show why it works: operations/s × bytes/operation = bytes/s. The formula is an accounting identity when the input counts, byte totals, classes and interval match. It is not a guarantee that increasing request size leaves IOPS unchanged.

If 400 operations transfer 3,276,800 B, mean size is 8,192 B = 8 KiB/operation. Some operations may be smaller and others larger; an average does not imply a uniform workload.

### 4.4 Worked comparison — more IOPS does not mean more throughput

Both workloads are fictional device-level read workloads measured over one second. Assume each operation has the stated size and completes within the measured population.

| Workload | Completed operations | Mean size | IOPS | Throughput (MiB/s) |
|---|---:|---:|---:|---:|
| A: small reads | 1,000 | 4 KiB | 1,000 | 3.90625 |
| B: large reads | 100 | 1 MiB | 100 | 100 |

**Workload A:**

1. 4 KiB = 4 × 1,024 = 4,096 B/operation.
2. 1,000 operations/s × 4,096 B/operation = 4,096,000 B/s.
3. Divide by 1,000,000: 4.096 MB/s.
4. Divide by 1,048,576: 3.90625 MiB/s.

**Workload B:**

1. 1 MiB = 1,048,576 B/operation.
2. 100 operations/s × 1,048,576 B/operation = 104,857,600 B/s.
3. This is 104.8576 MB/s or 100 MiB/s.

```text
Completed operations/s (each # = 100 operations/s)
A | ##########  1000
B | #            100

Transferred MiB/s (each # ~ 10 MiB/s, rounded to nearest)
A |              3.90625  (below half a bar unit)
B | ##########  100
```

The charts use separate scales. B achieves 25.6 times the transferred-byte rate of A, even though A completes ten times as many operations each second. Neither is inherently better. A record lookup may need many small reads, whereas a sequential dataset scan may need high byte throughput. A fair performance comparison fixes the workload and correctness requirements.

### 4.5 Mixed read/write workloads

Suppose 200 read operations/s transfer 4 KiB each and 50 write operations/s transfer 64 KiB each. Both values refer to the same interval and device, with no additional classes.

- Reads: 200 × 4 = 800 KiB/s.
- Writes: 50 × 64 = 3,200 KiB/s.
- Combined: 4,000 KiB/s = 3.90625 MiB/s = 4.096 MB/s.
- Combined IOPS: 250.
- Mean size: 4,000 KiB/s / 250 operations/s = 16 KiB/operation.
- Reads account for 80% of the operations but only 20% of the bytes.

Do not average 4 KiB and 64 KiB directly: 34 KiB would give equal weight to two operation classes instead of weighting each operation equally. Likewise, read and write mean latencies must be weighted by completion count if combined into a matching mean.

### 4.6 Transfer-time estimate and competing ceilings

For a constant sustained rate, a simple transfer estimate is $T\approx V/R_B$. For example, transferring 2 GiB at a sustained 128 MiB/s gives 2,048 MiB / 128 MiB/s = 16 s. This assumes every byte crosses the measured boundary, rates are sustained, and startup, metadata, CPU work and errors are negligible. An actual model load may take longer because it also parses files, allocates memory and transfers weights to an accelerator. Cache hits can change the amount of physical I/O.

Consider an invented storage configuration with a ceiling of 2,000 IOPS and a separate ceiling of 100 MiB/s. These are synthetic specification inputs, not a product claim. At 4 KiB/request, the operation ceiling implies 7.8125 MiB/s. At 128 KiB/request, it implies 250 MiB/s, but the 100 MiB/s byte ceiling is tighter; at that size it corresponds to 800 IOPS. The smaller compatible ceiling limits the ideal estimate. Real rates may be lower due to workload and system constraints, and specification limits may depend on conditions. This is only a simple arithmetic planning model.

## 5. I/O latency, concurrency and queues

### 5.1 Latency and its population

I/O latency is time from an identified request start to its completion at an identified layer. Unit examples are microseconds (µs), milliseconds (ms) and seconds. It matters whether a number measures a filesystem call, a logical volume operation, a device request or application end-to-end time. A write acknowledgement also may not mean durable persistence.

For the simplified timing model in Section 3.4:

\[
W_{io}=W_{queue}+W_{service}
\]

$W_{queue}$ is the interval waiting for service, $W_{service}$ is the interval being serviced, and $W_{io}$ is total time inside that modeled boundary. Actual device telemetry may use a different measurement interval or not expose either component separately.

### 5.2 Mean and tail latency

\[
\overline{W}=\frac{\sum_{i=1}^{n} W_i}{n}
\]

In this equation $W_i$ is a measured duration of operation $i$ and $n$ is the number of operations in the same population. In the classroom, use the nearest-rank percentile convention introduced in Lesson 01: sort the values and choose rank $\lceil p\,n\rceil$, where $p$ is a fraction such as 0.95. Tools may use other estimators or histograms.

Synthetic read durations (ms): 2, 2, 3, 3, 40.

- Total individual request time = 50 ms.
- Mean = 50/5 = 10 ms.
- Median = 3 ms.
- Nearest-rank p95 = value at rank 5 = 40 ms.

```text
Individual response durations (each # represents 2 ms, half rounded up)
1 | #                     2 ms
2 | #                     2 ms
3 | ##                    3 ms
4 | ##                    3 ms
5 | #################### 40 ms
```

The long request is obscured by the mean. However, five observations do not establish a stable p95 for a real workload. Keep the sample count and raw data if available. Do not average percentiles from different windows to derive a combined percentile.

If 20 operations have mean latency 10 ms, their summed request time is 200 ms. Their wall-clock interval might be shorter because operations overlap. For example, four groups of five simultaneous operations that each take exactly 10 ms could finish in 40 ms, yielding 500 IOPS in that idealized interval. Twenty fully sequential operations of 10 ms each with no other delays would take 200 ms, giving 100 IOPS. The individual latency can be identical while throughput differs.

### 5.3 Outstanding requests and queue depth

A request is outstanding while it is inside a defined boundary and has not yet completed. Some queue counters include requests in service; others count only requests waiting for service. Confirm the definition before interpreting a number. Queue depth can describe a configured submission limit, an instantaneous count or a time-averaged outstanding population. These are different quantities.

```text
Request submission ----> Waiting requests ----> Active service ----> completion
                         [D] [C] [B]           [A]
                         3 waiting            1 in service
                       <------ 4 outstanding at this instant ------>
```

A parallel device may have multiple active requests. With more outstanding work, it may be able to use more internal resources. If demand becomes excessive, queueing can increase and useful throughput may plateau. Increasing concurrency can improve one performance objective while harming another.

### 5.4 Time-averaged outstanding count

In a fictional 10 ms interval, there are 2 outstanding requests for 4 ms and 5 for 6 ms. The time-weighted mean is:

\[
\overline{L}=\frac{2\times4+5\times6}{10}=3.8\ \text{requests}
\]

The numerator is 38 request-ms; divide by 10 ms. An average does not need to be an integer. Taking an unweighted average of 2 and 5 would incorrectly assume equal durations.

### 5.5 Little's Law intuition — connecting rate, latency and concurrency

For a stable system over a representative interval, using a consistent request population and measurement boundary, mean outstanding count is related to the long-run entry rate and mean time spent in that boundary:

\[
L=\lambda W
\]

- $L$: mean number of requests in the system (waiting plus service).
- $\lambda$: mean entry rate, approximately the completion rate in a stable window with negligible boundary effects, in requests/s.
- $W$: mean time in the same system, in seconds/request in dimensional accounting.

**Worked example from the lesson roadmap:** completion rate is 200 IOPS, mean time in the device measurement boundary is 20 ms, and the window is representative and stable.

1. Convert 20 ms to 0.020 s.
2. Multiply 200 requests/s by 0.020 s.
3. Mean outstanding count ≈ 4 requests.

This means about four requests are inside the chosen boundary on average. It does not mean exactly four requests are always waiting, or that four is an optimal queue setting. It is not a formula for maximum hardware throughput. Do not substitute p95 for mean, mix application throughput with device latency, or use the approximation blindly when backlog grows rapidly, errors are excluded inconsistently, or requests cross window boundaries in substantial numbers. Formal queueing theory is outside this lesson.

### 5.6 Why higher IOPS can accompany a worse user experience

Synthetic same-size read workloads at one device under three different demand levels. Assume locally stable measurement windows and matched completion and latency populations.

| Window | Completion rate | Mean I/O time | Approximate outstanding | p95 app latency |
|---|---:|---:|---:|---:|
| A | 200 IOPS | 2 ms | 0.4 | 60 ms |
| B | 500 IOPS | 8 ms | 4 | 90 ms |
| C | 500 IOPS | 40 ms | 20 | 300 ms |

A to B: device completion rate increases 2.5×. B to C: completion rate stays flat, mean I/O time grows 5×, and application p95 rises about 3.33×. This supports a queueing/constraint hypothesis if the increase in offered demand is verified. It does not prove a specific device defect or that the application itself generated all device I/O. The numbers are supplied independent summary windows, not a continuous trace or proof of hardware capacity.

## 6. Workload access patterns and engineering trade-offs

### 6.1 Sequential and random access

Sequential access refers to successive logical ranges that follow one another, while random access jumps among nonadjacent ranges. These descriptions refer to the chosen logical layer. Logical ordering may not match physical layout because filesystems and controllers can remap addresses.

```text
Logical blocks: [0][1][2][3][4][5][6][7][8][9]
Sequential:      0 -> 1 -> 2 -> 3 -> 4
Random example:  7 -> 1 -> 9 -> 3 -> 5
```

A sequential read of a large dataset may allow larger transfers or read-ahead. Small scattered database lookups may require more independent requests. On HDDs, mechanical positioning can make scattered access particularly costly. SSDs avoid that mechanical cost but may still behave differently with different patterns, request sizes and levels of concurrency. Never assume that sequential always means fast or random always means slow: cached random reads can outperform uncached sequential reads, and device limits vary.

### 6.2 Read/write mix and access granularity

A database might issue small random reads and synchronous writes; a dataset pipeline might scan large files and periodically write a checkpoint. An identical byte rate can represent very different IOPS, latency distributions and persistence requirements. Record at least:

| Workload dimension | Why it matters |
|---|---|
| Request size | Determines bytes transferred per operation; may affect service time. |
| Read/write fraction | Read and write costs and completion semantics can differ. |
| Access pattern | Locality, mechanical seek cost, read-ahead and merging may differ. |
| Outstanding count | Can expose parallelism or add waiting. |
| Working-set size and cache state | Changes the amount of actual storage work. |
| Persistence requirement | Synchronous persistence may add work and wait time. |
| Other workloads | Shared storage can introduce demand and contention unrelated to the application. |

### 6.3 Performance trade-offs

- Larger operations can improve byte throughput by amortizing per-operation overhead, but can also consume more memory and extend individual request latency.
- Higher concurrency can improve parallel-device throughput until another limit is encountered, but can increase mean and tail waiting time.
- Caching may reduce physical reads and lower latency, while using RAM and potentially displacing another workload's working set.
- Deferring writes can improve perceived response time, but acknowledgement semantics and recovery guarantees must remain correct.
- Increasing storage capacity does not necessarily increase available IOPS or throughput. A higher-capacity device may have similar, better or worse performance under a given workload.
- Faster storage cannot fix a CPU, memory or remote-service bottleneck unless storage is part of that mechanism.

**Cost-aware reasoning:** a hypothetical upgrade doubles the byte throughput of a read stage from 100 to 200 MiB/s, reducing a 4,000 MiB read from 40 to 20 seconds. If the job also has 60 seconds of serial CPU work, end-to-end time drops from 100 to 80 seconds (1.25× speedup, 20% time reduction) assuming all else stays equal and phases do not overlap. A twofold storage improvement is not a twofold job improvement. Do not buy resources based on this illustrative calculation. A real decision needs comparable measured work, reliability requirements and cost evidence.

## 7. Caches, writeback and durability

### 7.1 Cache versus physical reads

As introduced in Lesson 05, the page cache can satisfy file reads from RAM. The application may report a large read rate while the underlying device sees little new read traffic. Conversely, the device may be active due to read-ahead, filesystem metadata, paging or unrelated processes even when the application is not issuing many reads.

Suppose a supplied 4 s window contains 400 MiB of application read payload and 100 MiB of device reads. Application rate = 100 MiB/s; device rate = 25 MiB/s. The difference is consistent with caching in a simple isolated scenario, but alone does not prove a 75% cache hit ratio. Read-ahead, request sizes, compression, unrelated activity and different observation boundaries can change the relationship. A request-based hit ratio would require counts of hits and eligible requests at the cache itself.

A repeated scan may be faster because data is already cached. Comparing a cold run with a warm run and declaring a new SSD faster would be an invalid comparison unless the purpose was explicitly to measure those different conditions. Lesson 11 will develop benchmarking discipline in more detail. Do not flush caches or force cold states on your device here.

### 7.2 Buffered write and durable persistence

```text
Application produces bytes
        |
        v
OS accepts a buffered write --------> application may receive success
        |
        v
Dirty pages in RAM
        |
        v
Writeback / device request
        |
        v
Device completes request (may involve a volatile device cache)
        |
        v
Required persistence/flush contract satisfied, if correctly supported
```

These stages may overlap, be skipped or be combined depending on the interface. Ordinary write success is not sufficient proof that data can survive a crash or power loss. Durable persistence means data is protected under an explicitly defined failure model and an appropriate storage contract. A device may acknowledge a write held in a volatile cache, while other devices have protected caches. Filesystem metadata and directory changes may have their own persistence requirements.

On Linux, `fsync()` is a file synchronization interface intended to wait for the relevant file data and metadata to be committed to the storage device, with error reporting. A newly created directory entry can require separate synchronization of the containing directory. Actual end-to-end durability also depends on filesystem semantics, remote storage behavior and whether lower layers honor the required persistence operations. This is conceptual awareness: do not run sync commands, change caches or simulate failures for this lesson. Detailed crash-consistent software implementation belongs to later stages.

### 7.3 Performance versus correctness

A synthetic checkpoint contains 256 MiB. A buffered API returns after 0.5 s, while the supplied persistence contract finishes 3 s after the write began. The application acceptance rate is 512 MiB/s; the end-to-end checkpoint rate through the persistence boundary is approximately 85.33 MiB/s. The numbers describe different completion criteria, not contradictory measurements. They do not reveal exact physical write throughput, since caching, timing overlap and additional data can affect device traffic.

If a benchmark omits required durability, it is comparing a different engineering objective. Do not sacrifice persistence, integrity, backup procedures or error handling just to improve a chart. A successful command or API return is not necessarily proof that the overall objective has been fulfilled.

## 8. Interpreting device metrics and cumulative counters

### 8.1 Read/write completion and latency accounting

Many monitoring tools calculate rates from cumulative device counters. Given two compatible snapshots, subtract the earlier count from the later count and divide by the elapsed duration. For a cumulative sum of request durations, divide its change by the corresponding change in completed operation count only when the tool's semantics support that calculation. Concurrent request durations may sum to more than wall-clock time.

Synthetic device read/write population, 10 s interval, no resets, only completed read/write operations:

| Counter | Start | End | Delta |
|---|---:|---:|---:|
| Completed operations | 10,000 | 13,000 | 3,000 |
| Transferred bytes | 80,000,000 | 104,576,000 | 24,576,000 |
| Sum of completed request durations (ms) | 50,000 | 80,000 | 30,000 |

- IOPS = 3,000/10 = 300.
- Byte rate = 24,576,000/10 = 2,457,600 B/s = 2.4576 MB/s = 2.34375 MiB/s.
- Mean operation size = 24,576,000/3,000 = 8,192 B = 8 KiB.
- Mean latency = 30,000/3,000 = 10 ms.
- Under steady matched-window assumptions, mean outstanding ≈ 300 × 0.010 = 3 requests.

The 30,000 ms of individual duration is not 30,000 ms of wall-clock time; the observed interval is 10,000 ms and operations can overlap. If the device counter resets, wraps or changes scope, do not produce a negative rate. Mark it UNKNOWN until the semantics are established. If no operation completed, a mean completion latency cannot be calculated from a zero denominator; do not report zero latency simply because there are no samples.

### 8.2 Linux `iostat` metrics

Linux exposes block-device statistics that tools such as `iostat` (part of sysstat on many distributions) summarize. A block-device row is not a per-file or per-process report. Device mapping layers, partitions and their underlying devices can represent overlapping I/O. Do not sum all rows without understanding their relationships.

| Metric | Interpretation and unit | Limitation |
|---|---|---|
| `r/s`, `w/s` | Read/write request completion rates, operations/s | After block-layer merging; not necessarily application call counts. |
| `rkB/s`, `wkB/s` | Read/write transfer rate in the tool's displayed default binary-scaled units (check installed version/options) | Despite label conventions, the default kilobyte columns use 1,024-byte units in the documented tool; options and output modes can alter units. |
| `rareq-sz`, `wareq-sz` | Mean read/write request sizes, KiB in documented current versions | Earlier releases use different names or units. |
| `await` | Mean request response time including queueing and service, ms | Check version and included operation classes; not pure media service time or p95. |
| `r_await`, `w_await` | Mean read/write response time, ms | Each applies to its own request population. |
| `aqu-sz` | Average outstanding queue length at the device accounting boundary | Not a count of waiting-only requests; earlier output may call it `avgqu-sz`. |
| `%util` | Approximate fraction of elapsed time with device requests active, expressed as a percentage | Parallel devices may still have headroom at high busy time; kernel accounting and sampling have limitations. |

Some versions also expose discard and flush metrics. Their operations do not represent ordinary payload reads or writes. When calculating operation size or rates, explicitly match the populations. A command might not display a combined `await` column on a particular version; calculate a count-weighted read/write mean only if those are the intended and complete population. A CPU `%iowait` column is a CPU accounting metric, not an I/O latency measure or a per-task waiting-time counter.

### 8.3 How busy time differs from queue depth and throughput

Imagine a teaching device that has at least one request active for 9 s out of a 10 s window. Idealized busy time fraction is 90%. Device A serves one request at a time; device B can serve several in parallel. Both can have the same busy time fraction while completing very different numbers of requests. Busy time measures the presence of activity, not bytes/s divided by the device's sustainable bandwidth.

```text
Each column = one equal time slice, # = at least one active request
Time slice   1 2 3 4 5 6 7 8 9 10
Serial       # # # # # # # # # .
Parallel     # # # # # # # # # .
Busy time    90% in both simplified illustrations
```

On a serial device, nearly continuous activity together with growing waiting and degraded workload outcomes can indicate a constraint. On a modern parallel SSD, high `%util` alone is not a measure of maximum achievable throughput. Low busy time does not rule out a slow synchronous request, intermittent stalls, remote storage delay, throttling or a measurement boundary mismatch. Linux's underlying active-time accounting is approximate, especially with concurrent work; do not treat it as an exact media utilization measurement.

### 8.4 Read a supplied `iostat`-style extract

The following is a **SUPPLIED-SYNTHETIC** normalized teaching extract inspired by Linux extended device reporting. It is not actual command output and not a guarantee of column ordering or availability. `KiB/s` labels are made explicit; the device alias is fictional. Each row represents a separate locally steady window, with only reads and writes in the represented population.

| Window | r/s | w/s | Read KiB/s | Write KiB/s | r_await ms | w_await ms | aqu-sz | %util |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Reference | 200 | 50 | 1,600 | 400 | 2 | 4 | 0.6 | 40 |
| Incident | 200 | 100 | 1,600 | 800 | 25 | 40 | 9 | 95 |

Reference combined IOPS = 250; combined KiB/s = 2,000; mean size = 8 KiB; count-weighted mean response = (200×2 + 50×4)/250 = 2.4 ms. Approximate outstanding = 250 × 0.0024 = 0.6.

Incident combined IOPS = 300; combined KiB/s = 2,400; mean size = 8 KiB; mean response = (200×25 + 100×40)/300 = 30 ms. Approximate outstanding = 300 × 0.030 = 9.

Reference throughput = 1.953125 MiB/s; incident = 2.34375 MiB/s. Byte rate rises 20%, but the mean response rises 12.5×. The device is spending more time active and has more requests outstanding. This supports investigating storage contention. It does not tell us whether the extra writes originate from the application, another process, memory reclaim or another source. The write mix has changed, so this is not a controlled benchmark proving a decline in intrinsic device capability.

## 9. Platform-specific monitoring and safe interpretation

Platform tools can expose different quantities even when their labels sound similar. This section is for interpretation, not system administration. Always record tool/version if known, object, unit, interval, workload and evidence class. Only use tools that are already installed, authorized and accessible without privilege elevation.

| Objective | Linux (existing tools) | Windows (existing GUI) | macOS (existing GUI) |
|---|---|---|---|
| Filesystem capacity | `df -h .` in approved local workspace; `df -i .` for inode-aware filesystem | File Explorer storage/drive view for relevant local volume | Finder storage/volume information or System Settings storage view where supported |
| Device activity and rates | `iostat -x 1 3` if installed; interpret interval reports | Task Manager Performance Disk; Resource Monitor Disk if accessible | Activity Monitor Disk tab |
| Mean device latency and queues | `await`/read-write variants, `aqu-sz` where exposed | Resource Monitor response-time/queue displays if available; existing Performance Monitor physical/logical disk counters | Do not assume the Disk tab provides equivalent queue-depth or latency statistics; use supplied values if missing |
| Application attribution | Supplied stage timings; scope of device metrics is not process-specific | Resource Monitor process/file activity when authorized; avoid retaining names/paths | Activity Monitor process-related read/write totals when exposed; note accounting scope |

### 9.1 Linux optional read-only inspection

In an existing private local workspace on a healthy, owned or explicitly authorized Linux system, the following commands are optional. They are not instructions to access unknown mounts or managed systems. No new files are required. Use the synthetic route if the workspace resides on remote storage, the device is unstable or permissions are unclear.

```sh
df -h .
df -i .
```

`df -h .` asks about the filesystem containing the current directory, and formats reported capacity in human-readable units (GNU `-h` uses binary scaling; check implementation). `df -i .` requests inode information on supported implementations. Filesystem accounting, reservations and quotas can make the displayed available space and use percentage differ from simple nominal occupancy. Some filesystems cannot provide a meaningful inode count. Record that as UNKNOWN or not applicable rather than inventing a value. Do not infer capacity of a whole physical disk from this output.

If `iostat` is already installed and approved:

```sh
iostat -x 1 3
```

`-x` requests extended statistics; `1` specifies a one-second reporting interval; `3` requests three reports. With the usual default, the first device report summarizes activity since boot (or since its accounting origin), while subsequent reports cover the intervening intervals. Do not compare the first cumulative report to the two short intervals as though all cover the same period. Some versions support `-y` to omit the first cumulative report when interval mode is used, but the core lesson does not require additional options. Output format and field availability depend on version. If a command fails or no useful counters are visible, stop and use synthetic examples; do not install packages or elevate privileges.

### 9.2 Windows optional GUI interpretation

Use an existing File Explorer view to identify available space on the approved local volume. Task Manager's Performance tab may expose disk active time, response time and read/write speeds for a selected disk. Resource Monitor may show process/file activity and response-time/queue information. Availability and labels depend on OS release, driver, permissions and storage type. Existing Performance Monitor counters can distinguish physical and logical disk instances, and latency counters such as average seconds per read/write use seconds rather than milliseconds. For a value of 0.012 s, the corresponding duration is 12 ms. Do not assume these counters describe the identical device boundary as Linux `await`.

Only inspect existing displays. Do not create a persistent collector, run administrative troubleshooting scripts, install utilities, repair disks or copy raw file paths from the displays. If a display requires administrator access or exposes unrelated private data, close it and use the supplied case.

### 9.3 macOS optional GUI interpretation

Activity Monitor's Disk tab can show data read/written and disk activity, including read/write counts or rates depending on the displayed view. Use Finder or an existing storage view for volume availability where supported. Account for possible differences between logical available space, reclaimable/purgeable data and physical backing. Do not derive a Linux-style `await`, queue length or saturation estimate from bytes read/written alone. A cumulative per-process total is not an interval rate unless two comparable samples and their elapsed time are known.

### 9.4 Compatibility and safety contract

The supplied evidence route is sufficient. Optional observation is limited to ordinary idle or normal activity on a healthy device for at most 30 seconds at a time and at most three sessions. Do not intentionally generate disk activity, fill a volume, create large files, delete data, install benchmark tools, clear caches, run filesystem repair, change quotas, change firmware or security settings, run stress tests, change storage policies, or contact remote targets. No `fio`, raw-device writes or direct-I/O experiments are needed. Stop if the system is slow, hot, unstable, shared without permission, displaying data-integrity warnings or reporting write errors.

Record sanitized values only, not raw screenshots or private filesystem paths, volume identifiers, usernames, customer names, credentials or file contents. When no safe access exists, use the supplied tables in Sections 8 and 11. No learner is required to own multiple operating systems or a particular storage device.

## 10. Evidence-based storage diagnosis and industry applications

### 10.1 Begin with the symptom, not the resource label

Suppose an application that normally finishes a scan in 2 minutes now takes 5 minutes. The observed symptom is slower completion, not "the disk is broken." Define the workload, result correctness, affected operation, time window, environment and expected behavior. Ask whether the input, version, cache state and workload mix match the reference.

Use an investigation sequence:

```text
Define workload outcome and scope
           |
Compare capacity / allocation errors with reference
           |
Compare IOPS, bytes/s, operation size, latency, queue and read/write mix
           |
Align application timing, CPU progress, memory pressure and other demand
           |
Generate competing hypotheses and predictions
           |
Select minimal authorized evidence to distinguish them
           |
Report confidence, limitations and owner escalation; no unsafe intervention
```

### 10.2 Candidate explanations and falsifiers

| Observation pattern | Candidate explanation | Evidence that would weaken it or distinguish alternatives |
|---|---|---|
| Available space near zero; write rejects allocation; normal device latency | Filesystem capacity/quota/metadata constraint | Verified usable space and quota/inode headroom for the same target, with error attributed elsewhere. |
| Device response time and outstanding count rise; application read stages slow | Device or upstream storage queueing | Stage traces show the application primarily waits elsewhere; device activity belongs to unrelated workloads. |
| Paging increases alongside disk latency and low available RAM | Memory pressure generates extra I/O | No active paging/reclaim in aligned data, or process/device attribution shows another cause. |
| High device busy fraction; application latency and useful throughput stable | Productive device activity; spare capacity unknown | Matched evidence of growing queues, timeouts or unmet demand would require reassessment. |
| Device reads low; application read payload high | Cache hits or measurement-boundary difference | Cache or layer-specific data show uncached access or a different physical/remote backing. |
| Low local disk rate and slow application storage call | Remote backing, synchronization, lock or software wait | Aligned local storage evidence identifies actual device wait; scope-specific traces distinguish the cause. |

A candidate explanation must make a prediction. Correlated metrics support investigation but do not automatically prove causal direction. Storage queueing may be a mediator: memory pressure can cause paging traffic, which congests storage, which slows input, which reduces CPU or GPU useful work. Treat the initiating mechanism and resulting symptom as separate questions.

### 10.3 Compare layers and measurement windows

A device row can contain traffic from many processes. A filesystem capacity row can describe a logical volume across multiple devices. A virtual machine's device counters can exclude host-side contention. A network filesystem can be slow without high local-device activity. A process might block on an application lock before submitting an I/O request. These facts make attribution essential.

Use the same timestamps or overlapping explicitly identified windows, record interval length, check that direction and units match, and distinguish raw counts from rates. Where application latency is a tail percentile and device latency is a mean, compare trends but do not subtract or directly equate the values. A short burst can disappear in a long average. An idle-looking device does not rule out long waits for an individual operation.

### 10.4 Industry applications

| Engineering context | Storage question | Useful evidence |
|---|---|---|
| Developer workstation/build | Is compilation delayed by source reads, metadata or CPU execution? | Build stage timing, read/write activity and capacity of workspace. |
| Data engineering ingestion | Is the pipeline constrained by reading source data, writing output or another stage? | Matched data volume, records/s, device byte rate, queue and errors. |
| Database/backend | Do synchronous write requirements or small lookups raise response time? | Correct transaction rate, request sizes, latency distributions and persistence contract. |
| ML training | Does data loading starve accelerator compute? | Batch arrival timing, GPU activity, CPU preprocessing, storage and memory pressure. |
| MLOps checkpointing | Can a new checkpoint be written and retained safely? | Actual available allocation, expected checkpoint size, persistence duration and verification result. |
| Model startup | Is model weight loading slow, or is deserialization/host-device transfer dominant? | Separate stage timings, cache state, device rate and correct startup. |
| DevOps/SRE | Are logs and artifacts consuming available space or worsening I/O? | Filesystem availability, write errors, workload demand, latency and retention requirements. |

For a simple checkpoint planning exercise, suppose an authorized synthetic volume reports 90 GiB available. Each retained checkpoint requires 18 GiB of additional allocation; the design also needs 12 GiB of temporary working space and 10 GiB of reserved headroom. Ignoring all other growth, the maximum number of extra checkpoints satisfying this design is floor((90−12−10)/18) = 3, leaving 24 GiB nominal unused after checkpoint allocation and temporary work, of which 10 GiB is intentionally reserved. The estimate assumes simultaneous temporary and checkpoint allocation as stated, no deduplication or compression and no other consumers. It is not an actual retention policy. Do not delete existing checkpoints or backups to make space.

### 10.5 Escalation and recovery awareness

When real write errors, suspected corruption, a full filesystem affecting work, abnormal device behavior or potential data loss appear, stop optional activities. Do not delete, repair, remount, restart or reconfigure storage. Preserve only authorized, privacy-safe summaries and notify the responsible system owner. A storage error may require specialist diagnosis; successful read access does not prove all data is safe.

For a hypothetical authorized corrective change, verification would compare the same workload, correctness and persistence contract, available space, latency, goodput, errors and collateral resource pressure against agreed criteria. A faster response that loses data is not a successful recovery. In this lesson, recovery is discussed only using supplied evidence; real remediation is out of scope.

## 11. Guided practical activity — compare storage outcomes safely

**Purpose:** apply capacity arithmetic, IOPS, byte rates, mean latency and queue interpretation to three contrasting supplied cases. This is a lesson-level activity, not the later guided module lab or assessed project.

**Required materials:** paper, calculator or existing local text editor in an approved private workspace. All cases are fictional. No actual I/O workload, file creation beyond optional personal notes, installation or cloud service is required. Attempt the tasks before reading the worked guidance. Treat supplied error labels as fictional and avoid copying real logs.

### 11.1 Case A — allocation failure with normal device response

A fictional export service writes output to one local filesystem. The case provides a 500 GB nominal filesystem model with no overlapping reservations except the explicitly supplied 2 GB. An export needs an additional 8 GB of allocation; the report describes the same target throughout. Inode capacity is supported and quota is not a binding constraint in the supplied model.

| Evidence | Reference | Incident |
|---|---:|---:|
| Nominal capacity | 500 GB | 500 GB |
| Occupied | 450 GB | 495 GB |
| Free but reserved/unavailable | 2 GB | 2 GB |
| Inodes available | 100,000 | 90,000 |
| Device completed read/write IOPS | 100 | 100 |
| Mean operation size | 8 KiB | 8 KiB |
| Mean device response | 2 ms | 2 ms |
| Export outcome | Success | Write allocation error |

Tasks: calculate nominal occupancy and estimated available space; compare the export requirement; compute throughput and approximate outstanding count under stable matched-window assumptions; identify a leading hypothesis and an alternative; choose safe next evidence.

**Worked guidance:** reference occupancy = 450/500 = 90%; incident occupancy = 495/500 = 99%. Estimated usable space under the model = 48 GB and 3 GB. The 8 GB requirement fits in the reference but exceeds incident availability by 5 GB. Device throughput is unchanged at 800 KiB/s = 0.78125 MiB/s. Mean outstanding ≈ 100 × 0.002 = 0.2 in both windows. The leading hypothesis is an allocation constraint, not slow device response. The supplied inode and quota facts make those alternatives less supported in this fictional case. Real error attribution would require the exact authorized error class and filesystem availability for the service's credentials and target. Stop on real allocation/write errors and escalate; do not remove files.

### 11.2 Case B — storage queueing with possible upstream memory pressure

A synthetic local data-processing workload receives the same input shape and offered demand in two separate 20-second windows. Application output counts describe successful completions as supplied; semantic correctness is not independently verified. Device data describe a single host device shared with other work, read/write only. Assume locally stable device accounting within each window for the queue approximation; the application need not be stable. The application and device populations differ.

| Evidence | Reference | Incident |
|---|---:|---:|
| Successful application completions | 1,600 | 1,000 |
| Application successful p95 latency | 100 ms | 350 ms |
| Available filesystem space | 200 GB | 198 GB |
| Device completed operations | 4,000 | 12,000 |
| Device mean operation size | 16 KiB | 16 KiB |
| Device mean response (`await`-style) | 2 ms | 30 ms |
| Device average outstanding | 0.4 | 18 |
| Device busy fraction | 35% | 96% |
| Available memory (16 GiB total) | 6 GiB | 0.4 GiB |
| Swap-out window mean | 0 MiB/s | 12 MiB/s |
| Application stage summary | Reading normally | Read wait increased |

**Tasks:** calculate goodput, goodput change, latency ratio, IOPS, MiB/s, estimated outstanding and memory available fraction; identify plausible upstream cause and competing hypothesis; propose a safe discriminating check and explain what is unproven.

**Worked guidance:**

| Derived quantity | Reference | Incident |
|---|---:|---:|
| Successful completions/s | 80 | 50 |
| Device IOPS | 200 | 600 |
| Device throughput | 3.125 MiB/s | 9.375 MiB/s |
| Approximate mean outstanding | 0.4 | 18 |
| Available memory fraction | 37.5% | 2.5% |

Calculation details: completion rate declines (80−50)/80 = 37.5%. Application p95 rises 350/100 = 3.5×, or 250% higher. IOPS triples; 200×16/1,024 = 3.125 MiB/s; 600×16/1,024 = 9.375 MiB/s. Mean device response rises 15×. Estimated outstanding = 200×0.002 = 0.4 and 600×0.030 = 18. Incident swap-out volume = 12×20 = 240 MiB at the supplied mean rate. This is transferred volume, not current swap occupancy.

```text
Successful application completions/s (each # = 10/s)
Reference | ########  80
Incident  | #####     50

Mean outstanding requests (each # ~ 1 request)
Reference |            0.4  (less than half a bar unit)
Incident  | ################## 18
```

The matched workload has fewer successful completions despite more device transfers. A candidate mechanism is memory pressure leading to extra paging I/O and storage contention. A competing hypothesis is independent device or background workload contention; the available-memory change may have a separate cause. Request authorized aligned process fault/reclaim statistics and per-workload I/O attribution, with stage timing, to distinguish. There is no proof of a damaged disk, exact I/O attribution or a verified memory leak. Busy fraction alone would not support the conclusion.

### 11.3 Case C — high busy time without a demonstrated application slowdown

Two supplied stable windows describe the same fictional parallel SSD and identical request size. Input demand is higher in B. Both windows satisfy the supplied application correctness/error contract and performance requirement (p95 ≤120 ms). No actual device capability measurement is implied.

| Evidence | Window A | Window B |
|---|---:|---:|
| Read IOPS | 500 | 1,000 |
| Read mean size | 64 KiB | 64 KiB |
| Mean device response | 2 ms | 2 ms |
| Device busy fraction | 95% | 99% |
| Successful app p95 latency | 80 ms | 80 ms |
| Successful app completions/s | 40 | 80 |

Tasks: calculate MiB/s and approximate outstanding; explain why 95% busy time in A is not proof of the device's performance ceiling; state one remaining uncertainty.

**Worked guidance:** A = 500×64/1,024 = 31.25 MiB/s, B = 62.5 MiB/s. Estimated outstanding A = 1, B = 2. The supplied B window achieves twice the completion rate at similar mean device latency and identical application p95. Therefore the busy percentage in A did not establish a ceiling for this supplied workload. B still does not prove how much additional headroom remains, and mean latency alone does not establish tail stability. Never recreate these loads just to test this principle.

### 11.4 Evidence record and optional complementary observation

Complete one record for Case B's incident device latency and, only if safe, one separate optional observation using Section 9.

```text
Evidence label: SUPPLIED-SYNTHETIC
Case alias: B / incident
Time window: supplied independent 20 s window; wall-clock timestamp not supplied
Scope: one fictional host block device, read/write population
Metric: mean device response (await-style)
Raw value: 30 ms
Derived comparison: 30/2 = 15 times reference mean
Interpretation: higher mean device-boundary response; queueing hypothesis supported
Limitation: cannot isolate waiting from service or attribute to a particular process
Next evidence: owner-authorized workload I/O attribution and aligned memory metrics
```

For an optional local observation, record actual timestamp with timezone, OS and tool/version if known, scope, interval, unit, raw value, calculation, limits and privacy-safe interpretation. Label it OBSERVED only if you performed it. If the tool is inaccessible, record UNKNOWN and complete the synthetic path. Do not compare real idle-machine numbers with a fictional incident as if they were reference and incident data for the same machine.

**Completion gate:** explain why the three cases require different interpretations, calculate each case's values, distinguish device and application scopes, and state the safety stop conditions. No real troubleshooting is necessary.

## 12. Independent practice and common mistakes

Attempt each exercise before opening the answers. Use explicit units, denominators, assumptions and evidence labels. All values are supplied teaching inputs. Show calculation steps rather than memorizing answers.

### 12.1 Independent exercises

1. Convert 250,000,000,000 B to decimal GB and approximate GiB.
2. A fictional 800 GB filesystem has 600 GB occupied and 20 GB free but reserved. Under simple accounting, calculate nominal occupancy, free and estimated available. Can a 190 GB additional allocation fit within the estimate?
3. A filesystem has 50,000 nominal inodes and 49,950 allocated, plus 40 GiB available. Explain why creating 100 new distinct file objects may fail. What is the remaining inode fraction?
4. During 8 s, 2,400 reads and 800 writes complete. Calculate read, write and combined IOPS and read fraction by count.
5. A 6 s sample transfers 48 MiB reads and 24 MiB writes. Calculate directional and combined MiB/s, and combined MB/s.
6. At 500 IOPS with average request size 8 KiB, compute B/s, MB/s and MiB/s.
7. A device completes 2,000 operations transferring a total of 32,768,000 B. Compute mean operation size in B and KiB.
8. In one window, 300 read IOPS at 4 KiB and 100 write IOPS at 32 KiB occur. Find combined KiB/s, MiB/s, weighted mean size and read fraction by bytes.
9. The mean durations of 80 reads and 20 writes are 3 ms and 13 ms. Compute combined mean for those 100 operations. Why is an unweighted mean wrong?
10. Given read latencies [1, 2, 2, 5, 20] ms, find mean, median and nearest-rank p95. What is the sample-size limitation?
11. Forty operations each take 5 ms. Compare ideal elapsed time and IOPS for fully serial execution versus ten groups of four concurrent requests, no added gaps.
12. An outstanding counter is 1 for 3 s and 4 for 2 s. Compute its time average.
13. Under stable matching conditions, 250 IOPS and 12 ms mean response imply what mean outstanding count? Why would using 100 ms p95 instead be invalid?
14. A 10-second read/write-only sample reports a byte delta of 8,388,608 B, a completion delta of 1,024 and a cumulative completed-duration delta of 5,120 ms. Compute IOPS, MiB/s, mean size and mean duration. If counters reset, how would you treat the rate?
15. A hypothetical limit is 4,000 IOPS and 200 MiB/s. At 4 KiB and at 128 KiB per operation, find the ideal smaller byte-rate ceiling under both limits. No hardware is specified.
16. A buffered write returns after 0.25 s for a 64 MiB artifact; required persistence completes 2 s from start. Compare acceptance and durable-boundary rates. Which is appropriate for a crash-survival objective?
17. Device `await` increases from 2 to 30 ms, outstanding count rises, and application demand is matched. Develop two competing hypotheses, one involving memory reclaim, and a discriminating evidence request. Explain why high `%util` alone is insufficient.
18. A real filesystem is full and an existing application reports write errors. What is the appropriate safe action? Why should you not delete files, clear caches or run a stress test?

### 12.2 Answer guidance

1. 250 GB; 250,000,000,000 / 1,073,741,824 ≈ 232.83 GiB. Same bytes.
2. 75% nominal used, 200 GB nominal free, 180 GB estimated available; 190 GB exceeds the estimate by 10 GB. Actual availability can differ.
3. 50 inodes remain; 50/50,000×100 = 0.1%. A new file typically needs metadata allocation; this teaching filesystem may exhaust inode capacity before bytes.
4. 300 read IOPS, 100 write IOPS, 400 combined; 75% reads by count.
5. 8 MiB/s read, 4 MiB/s write, 12 MiB/s combined = 12.582912 MB/s.
6. 500×8×1,024 = 4,096,000 B/s = 4.096 MB/s = 3.90625 MiB/s.
7. 16,384 B = 16 KiB per operation on average.
8. Reads 1,200 KiB/s, writes 3,200 KiB/s; total 4,400 KiB/s = 4.296875 MiB/s. Mean size 4,400/400 = 11 KiB. Read byte fraction 1,200/4,400 ≈ 27.27%, not 75%.
9. (80×3 + 20×13)/100 = 5 ms. The classes have different operation counts.
10. Mean 30/5 = 6 ms; median 2 ms; nearest-rank p95 = 20 ms. A tiny sample does not establish a stable tail estimate.
11. Serial: 200 ms, 40/0.2 = 200 IOPS. Concurrent: 50 ms, 40/0.05 = 800 IOPS. The model assumes no overhead and all groups complete as given; individual latency remains 5 ms.
12. (1×3 + 4×2)/5 = 2.2 outstanding requests.
13. 250×0.012 = 3 requests on average. Little's Law uses mean time for the matching population, not a percentile.
14. 102.4 IOPS; 8 MiB/10 = 0.8 MiB/s; 8,388,608/1,024 = 8,192 B = 8 KiB; 5,120/1,024 = 5 ms. Reset invalidates the naive delta; mark UNKNOWN until the semantics are resolved.
15. 4 KiB: 4,000×4/1,024 = 15.625 MiB/s, smaller than 200. 128 KiB: 4,000×128/1,024 = 500 MiB/s, limited to 200 by byte-rate ceiling. These are upper estimates under stated assumptions.
16. 64/0.25 = 256 MiB/s acceptance; 64/2 = 32 MiB/s through persistence boundary. Use the latter for the specified durability objective, provided the actual persistence contract is verified. Neither number alone is physical device throughput.
17. Storage contention could directly slow requests; memory reclaim/paging could generate extra device traffic and cause the same queueing symptom. Request aligned per-workload device I/O attribution, memory available/pressure/paging and application stage timing from the authorized owner. The simultaneous changes do not prove device failure or initiating cause; parallel-device busy time is not a throughput limit.
18. Stop optional work, preserve only authorized redacted evidence, notify the responsible owner and await approved handling. Deletion can destroy data or evidence, clearing caches changes state, and stress can worsen the incident. Do not attempt recovery on a real system in this lesson.

### 12.3 Common misconceptions

| Incorrect assumption | Correct interpretation |
|---|---|
| A 500 GB device showing about 466 GiB has lost space. | Unit conversion alone explains that numerical difference. Filesystem overhead is a separate issue. |
| A disk with available bytes must allow new files. | Metadata, quotas, reservations or other allocation constraints can block writes. |
| More IOPS always means more throughput. | Mean request size matters. |
| More throughput means each I/O is faster. | Parallelism and demand may raise throughput while latency worsens. |
| Queue depth is always the number waiting. | Some counters include active requests; definitions vary. |
| `await` is physical media service time. | It includes waiting and service within the specified device accounting boundary. |
| SSD `%util` of 100% is proof of no headroom. | Device busy time is not a percentage of sustainable throughput on a parallel device. |
| Application bytes equal physical device bytes. | Caches, merging, metadata, compression and other activity can change them. |
| A completed buffered write is necessarily durable. | The persistence interface, lower layers and failure model determine the guarantee. |
| A bigger disk solves storage latency. | Capacity and performance are distinct. |
| Device queue growth proves the disk itself is defective. | Queueing can be caused by demand, memory pressure, software, throttling or other layers. |
| No IOPS during a short interval means storage is healthy. | There may be no requests, outstanding stalls, sampling gaps or a different bottleneck. |

## 13. Mastery verification and revision sheet

### 13.1 Closed-book mastery assessment

Answer these ten questions independently. Explain the reasoning aloud or in your own notes. A calculator is permitted for arithmetic. No actual system tests are required.

1. Differentiate storage device capacity, filesystem available space, used space and I/O performance. Explain a scenario where free bytes do not imply successful file creation.
2. A 500 GB teaching volume is 450 GB occupied. Calculate nominal occupancy and remaining capacity; explain why actual usable availability may differ.
3. Compare 1,000 IOPS of 4 KiB reads and 100 IOPS of 1 MiB reads. Calculate MB/s and MiB/s for both, and explain which is more appropriate for a large scan versus small lookups, without assuming universal device performance.
4. Draw a read request path including the page cache and the device queue. Explain why device IOPS can differ from application read counts.
5. Compute mean latency for 20 I/Os whose summed response time is 200 ms. Explain why wall-clock time is not necessarily 200 ms and why the mean hides tail latency.
6. A stable, matched device window shows 200 IOPS and 20 ms mean response. Calculate approximate outstanding count and state its assumptions and limitations.
7. Explain `await`, `aqu-sz` and `%util` in Linux extended storage reporting. Explain why a high `%util` reading does not prove an SSD is saturated.
8. Explain the difference between buffered write acknowledgement and durable persistence. Give one trade-off when comparing checkpoint performance.
9. At 500 IOPS and 8 KiB mean request size, calculate B/s and MiB/s. If mean response rises from 2 to 30 ms with queue growth under matched demand, state a leading hypothesis, an upstream alternative and required discriminating evidence.
10. A real system reports write errors while an optional observation is underway. Explain the safe stop-and-escalate procedure. Explain why Linux, Windows and macOS storage metrics cannot automatically be treated as equivalent.

### 13.2 Mastery answer key

1. Device capacity describes its addressable storage, filesystem accounting describes the relevant mounted allocation domain, available describes allocatable headroom under stated rules, and I/O performance describes how quickly and reliably operations proceed. Inode exhaustion or quota can block file creation with free bytes remaining.
2. 90%; nominal 50 GB. Reservations, metadata, quotas and other accounting can reduce effective availability. Use reported available space for the relevant scope.
3. A: 4.096 MB/s = 3.90625 MiB/s. B: 104.8576 MB/s = 100 MiB/s. B's byte rate favors the supplied large transfer scenario, while A's operation rate illustrates many small requests; real suitability also depends on latency, access pattern and workload requirements.
4. Application → file interface → filesystem/page cache; cache hit may avoid device read; miss → block layer/queue → device → completion. Requests can merge, split or be generated by other layers.
5. 10 ms mean. Concurrent operations overlap; summed durations and elapsed wall time are different. Tail delays require a distribution or relevant percentile, not the mean alone.
6. 200 × 0.020 = 4 outstanding on average. Need stable representative flow, matching population, mean response and entry/completion rate equivalence; not a fixed instantaneous queue or optimal setting.
7. `await` is mean queue-plus-service response within the device accounting boundary; `aqu-sz` is average outstanding queue length for the reported boundary; `%util` represents device active time approximately. A parallel SSD may still serve more work even if active almost continuously. Check version, latency, queue, throughput and outcomes.
8. Acknowledgement can mean data was accepted into volatile buffers; persistence requires an appropriate verified contract and error handling. Comparing checkpoints with different durability boundaries is unfair and may sacrifice correctness.
9. 4,096,000 B/s = 3.90625 MiB/s. Storage queueing is plausible; memory reclaim causing paging I/O is an alternative upstream mechanism. Obtain authorized aligned memory pressure/paging, per-workload I/O attribution and application stage timing; no confirmed cause without further evidence.
10. Stop optional checks, avoid deletion, repair, stress or configuration changes, preserve minimal authorized redacted evidence and escalate to the owner. Platforms and tools differ in scope, units, counters and sampling; read definitions, and mark missing data UNKNOWN.

### 13.3 Formula revision sheet

| Concept | Formula | Essential conditions |
|---|---|---|
| Nominal occupancy | used/total × 100% | Same capacity domain and units; not necessarily a tool's reported percentage. |
| Nominal remaining | total − used | Simple model; actual availability may differ. |
| Estimated allocation headroom | available − required additional allocation | Include temporary space, reserves and other growth; not a guarantee. |
| IOPS | completed operations / elapsed s | Consistent class and boundary. |
| Byte throughput | transferred B / elapsed s | Matched volume and window. |
| Mean size | transferred B / completed operations | Same nonempty population. |
| Throughput from size | IOPS × mean B/operation | Matched populations and units. |
| Mean latency | sum of operation durations / operation count | Same nonempty population; not elapsed wall time. |
| Weighted mean latency | sum(count × class mean) / total count | Compatible disjoint classes. |
| Time-weighted outstanding | sum(count × duration) / total duration | Defined boundary and intervals. |
| Approximate outstanding | completion rate × mean latency in s | Locally stable matched window; Little's Law intuition. |
| Idealized busy fraction | active time / elapsed time × 100% | Approximate tool accounting; not SSD throughput limit. |
| Transfer-time estimate | bytes / assumed sustained B/s | Simplified constant-rate model; other work excluded. |

**Unit reminders:** 1 s = 1,000 ms; 1 KiB = 1,024 B; 1 MiB = 1,024 KiB; 1 MB = 1,000,000 B. For a duration given in ms, divide by 1,000 before multiplying by IOPS. Do not confuse MB/s with MiB/s or Mb/s.

### 13.4 Completion and learning-notes checkpoint

A suggested lesson-level mastery target is at least 8/10 on the first attempt, followed by correction and successful re-explanation of every missed item. This is a learning checkpoint, not a replacement for the module's assessed lab/project criteria. You must also complete the guided cases and demonstrate correct unit conversion, request population and measurement scope, no utilization-only bottleneck conclusion, and the safe escalation response. Any evidence fabrication or unsafe action invalidates the practical attempt regardless of score.

Record in your learning notes: the difference between capacity and performance; one worked throughput calculation; one queue/latency calculation; a cache/durability distinction; one alternative hypothesis and its falsifier; your evidence class and any remaining question. Revisit the relevant subsection if you cannot explain a result without copying it. Do not mark actual measurement skills demonstrated if only the synthetic path was used; the synthetic diagnostic learning objective can still be fulfilled.

### 13.5 Connection to the next lesson

You have now studied CPU execution and scheduling, memory pressure and paging, and storage capacity and I/O behavior. A workload may also wait for network dependencies or accelerator input. The next scheduled lesson, `07-network-and-gpu-metric-interpretation.md`, extends this same discipline of units, scope, useful work and alternative hypotheses to network and GPU measurements. The later benchmark and troubleshooting lessons will integrate all of these resource perspectives.
