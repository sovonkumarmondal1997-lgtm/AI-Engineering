# 07 — Network and GPU Metric Interpretation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `07-network-and-gpu-metric-interpretation.md`

## 1. Learning objectives and prerequisite readiness

An AI application can have a fast GPU and a high-speed network connection yet deliver slow responses. A network interface may be transferring very little data because a remote service is slow. A GPU may have most of its memory occupied while doing very little computation because it is waiting for inputs. Conversely, a GPU that is busy almost all the time may deliver excellent useful throughput, or it may spend time on work that does not help the user. These situations cannot be distinguished by one utilization percentage.

This lesson teaches you to connect network and accelerator observations to the work that an application is trying to complete. It builds on the measurement vocabulary and resource reasoning established in Lessons 01–06. The aim is to understand metrics and make evidence-supported diagnostic decisions, not to tune drivers, perform network tests, or optimize GPU kernels.

By the end of this lesson, you should be able to:

- Distinguish nominal network link rate, achieved byte transfer rate, application throughput and application goodput.
- Calculate receive (RX) and transmit (TX) rates from cumulative counter snapshots and handle missing or discontinuous observations correctly.
- Interpret round-trip time, packet loss, interface drops, errors, retransmissions and timeouts within their respective measurement boundaries.
- Explain the data path from an application through the operating system, network interface, network path and remote service.
- Explain the data path from a CPU-side workload through accelerator transfers, device memory and GPU execution to useful output.
- Distinguish GPU engine activity, memory occupancy, memory-access activity, bandwidth, achieved computation rate and useful workload throughput.
- Recognize sampling, clock, power, thermal, shared-memory, virtualization and partitioning limitations when interpreting GPU telemetry.
- Compare selected Linux, Windows, macOS, NVIDIA and AMD monitoring conventions without assuming that they measure identical quantities.
- Form a testable hypothesis for a potentially network-limited or input-starved accelerator workload, evaluate alternatives and identify the next safe check.

### 1.1 Prerequisite checkpoint

Revisit Modules 07 (device interfaces), 13 (network fundamentals), 15 (virtualization and containers), and 16 (GPU and AI accelerator architecture) as needed. Use Lessons 01–06 for throughput, units, resource constraints, CPU, RAM and storage interpretation.

| Readiness question | Expected understanding |
|---|---|
| What is the difference between a bit and a byte? | One byte is eight bits. |
| How many bytes are in one decimal MB? | 1,000,000 bytes. |
| How many bytes are in one GiB? | 1,073,741,824 bytes. |
| What is latency? | The elapsed duration of a defined operation. |
| What is goodput in our simplified request examples? | Successful completions per elapsed time, using the stated correctness contract. |
| What is the role of the CPU in a GPU workload? | It may prepare data, submit operations, handle I/O and process results; exact responsibility depends on the implementation. |
| What is a cumulative counter? | A running total of events or quantities, from which differences may be calculated if the counter remains comparable. |
| Does low CPU or GPU utilization establish that the system has spare useful capacity? | No. Waiting, limits, sampling and the workload's behavior must be considered. |

If a checkpoint is unclear, revisit the relevant earlier lesson rather than memorizing a new formula without its meaning. No programming, GPU ownership, paid cloud resources or new software is required.

### 1.2 Learning progression and evidence convention

Study network direction and rates first, then delay and packet metrics. Next follow the accelerator data path, learn GPU metric semantics, and combine the observations with useful-work measurements. Finish with the guided cases, independent exercises and mastery check.

All numerical examples, supplied counter snapshots, logs and illustrative diagrams with values in this lesson are **SUPPLIED-SYNTHETIC**. Their derived values are **CALCULATED**. Hypothetical predictions are **ESTIMATED**. A quoted device capacity or nominal link rate in a real system would be a **SPECIFICATION** or reported configuration, depending on provenance. A genuine authorized measurement is **OBSERVED** only if actually collected. Missing, unsupported or incomparable observations are **UNKNOWN**, not zero. The synthetic cases do not measure your device, nor do they establish a real incident's cause.

## 2. Network performance fundamentals and internal data flow

### 2.1 What does the network actually do?

A network allows computing systems to exchange information. A network interface controller (NIC), which may be physical or virtual, connects a system to a network. When an application requests information from a remote system, the local application does not control every step that occurs between sending the request and receiving a result.

```text
Client host                                         Remote host
+-----------------------+                           +-----------------------+
| Application           |                           | Remote application    |
| request / result      |                           | queue / CPU / storage |
+-----------+-----------+                           +-----------+-----------+
            | sockets / OS networking                          |
            v                                                  v
       Local NIC ---> switches / routers / links ---> Remote NIC
       Local NIC <--- switches / routers / links <--- Remote NIC
```

This is a conceptual map, not a packet trace. Some paths are asymmetric. Virtual interfaces, proxies, load balancers and tunnels can add observation boundaries. Remote processing can involve another network request, disk read or GPU workload. A local NIC measures traffic at one boundary; it does not describe the entire path or the remote application's work.

**Receive (RX)** means traffic received by the selected interface; **transmit (TX)** means traffic sent through it, according to that interface's accounting rules. At a different endpoint, the direction labels are reversed relative to the original host. Always specify which interface, host or guest, and interval a metric represents.

### 2.2 Bandwidth, throughput and goodput

| Quantity | Meaning | Typical unit |
|---|---|---|
| Nominal link rate | Stated or negotiated link transmission capability under defined conditions | Mb/s, Gb/s |
| Interface transfer rate | Counted bytes or bits crossing a specified interface boundary per elapsed time | MB/s, Mb/s |
| Application payload rate | Application-level data transferred per elapsed time, with a defined payload accounting rule | MB/s |
| Application goodput | Useful, correct work delivered per elapsed time, or useful payload bytes delivered, depending on the contract | successful requests/s, MB/s, tokens/s |
| End-to-end latency | Time from a specified operation start to its corresponding completion | ms, s |
| Sustainable service capacity | Rate of useful work the system can maintain while satisfying declared latency, correctness and error constraints | successful requests/s |

A network's nominal link rate is analogous to the rated capacity of a road. Traffic crossing a checkpoint is analogous to interface throughput. The number of correct deliveries arriving at their destinations is analogous to goodput. The analogy is limited: packets are not vehicles, and packet transmission, propagation and congestion have their own mechanisms.

The rate a link advertises is not a promise of application performance. Protocol headers, framing, acknowledgements, retransmissions, shared capacity, traffic shaping, endpoint processing and other overheads can affect payload delivery. Compression can also make the number of logical application bytes different from the bytes transferred on a link. An application-level measurement must say whether bytes are compressed, decompressed, unique, attempted or successfully delivered.

For a hypothetical 1 Gb/s full-duplex Ethernet link, the nominal rate is 1 Gb/s in each direction. Full duplex means sending and receiving can occur concurrently. It does **not** mean one download has a 2 Gb/s link. Shared wireless media, half-duplex links, virtual adapters and capped services may not obey this simple independent-direction model. Do not add RX and TX percentages and compare the sum to a single-direction capacity as though it were the same measurement.

### 2.3 Why a connection can be fast but an application slow

Suppose a small request travels over a large-capacity link to a service that spends 300 ms waiting for a database result. Increasing the local link rate does not eliminate that database wait. Conversely, transferring a large dataset over a slow sustained path may dominate a batch job even if each individual network round trip is short.

The relevant question is not just “How much network capacity is available?” It is “Which part of the actual request or data transfer delays useful completion?” Compare the application stage durations, demand, queueing, errors and throughput in matched observation windows.

## 3. Network data-rate calculations and cumulative counters

### 3.1 Rate formulas

For two snapshots of a cumulative byte counter on the same interface, let `C1` and `C2` be the first and second byte counts and `t1` and `t2` their elapsed-time reference values in seconds.

$$
\Delta B=C_2-C_1,\qquad \Delta t=t_2-t_1
$$

$$
R_{B/s}=\frac{\Delta B}{\Delta t},\qquad R_{bit/s}=8R_{B/s}
$$

- `ΔB`: bytes counted during the interval.
- `Δt`: positive elapsed duration, in seconds.
- `R`: mean counted transfer rate across the interval, not the instantaneous maximum.

The subtraction is valid only if both samples have the same scope and the counter did not reset or wrap unexpectedly. Calculate RX and TX independently. Convert bytes to decimal MB/s by dividing by 1,000,000; convert bits to decimal Mb/s by dividing by 1,000,000. If a tool uses binary units, divide by the corresponding power of two and label MiB/s correctly.

### 3.2 Worked example — roadmap counter snapshots

The following is an invented interface `nic-A`, reported as having a nominal 1 Gb/s full-duplex link. Both counters have the same scope, and no reset occurs in the four-second interval.

| Field | First snapshot, t = 0 s | Second snapshot, t = 4 s |
|---|---:|---:|
| RX bytes | 100,000,000 | 160,000,000 |
| TX bytes | 20,000,000 | 24,000,000 |

**Step 1 — calculate the volume transferred.**

- RX delta = 160,000,000 − 100,000,000 = 60,000,000 B = 60 MB.
- TX delta = 24,000,000 − 20,000,000 = 4,000,000 B = 4 MB.

**Step 2 — divide each volume by the same four seconds.**

- RX = 60 MB / 4 s = 15 MB/s.
- TX = 4 MB / 4 s = 1 MB/s.

**Step 3 — convert bytes per second to bits per second.**

- RX = 15 × 8 = 120 Mb/s.
- TX = 1 × 8 = 8 Mb/s.

**Step 4 — compare with the stated one-direction nominal rate.**

$$
F_{nominal}=\frac{R_{counted,bit/s}}{R_{nominal,bit/s}}\times100\%
$$

The denominator is 1 Gb/s = 1,000 Mb/s. RX nominal rate fraction = 120/1,000 × 100 = **12%**; TX nominal rate fraction = 8/1,000 × 100 = **0.8%**.

```text
Counted rate relative to nominal 1 Gb/s in each direction
Each # is approximately 5 percentage points; exact values at right.
RX  [##..................]  12.0%
TX  [....................]   0.8%
```

The rounded bars are illustrative, not additional data. The fractions are not verified percentages of physical wire time: byte accounting may omit overhead, and the reported link rate may differ from effective capacity. They say nothing about remote queues or the amount of correct application work completed. A short burst could have reached the link limit between these snapshots.

### 3.3 Worked example — transfer time and application payload

**Purpose:** estimate how long a transfer might take at a sustained payload rate.

A fictional input file is 600 MB. Assume that exactly 600 MB of unique useful payload must be delivered, with a constant useful payload rate of 30 MB/s. No startup, retry or postprocessing time is included.

$$
T=\frac{V}{R}=\frac{600\ \mathrm{MB}}{30\ \mathrm{MB/s}}=20\ \mathrm{s}
$$

The MB units cancel, leaving seconds. This is an estimated duration under the declared assumptions. If a matched transfer actually takes 25 seconds, its average useful payload rate is 600/25 = 24 MB/s, or 192 Mb/s. A nominal 1 Gb/s link does not make either result impossible. A hypothetical ideal transmission at 1 Gb/s = 125 MB/s would need 4.8 seconds for those bytes before overhead, but this is not a prediction of achieved application time. Compression or a different byte boundary could invalidate that comparison.

### 3.4 Handling invalid and discontinuous counter observations

A counter is not a live throughput reading. A large total may reflect hours of previous traffic. A difference can become invalid when an interface is recreated, a device is reset, a driver changes, the counter wraps, or the observer reads another interface.

| Observation | Interpretation |
|---|---|
| Counter rises from 1,000 to 1,400 over 2 s | 200 counted units/s if comparable. |
| Counter remains 1,400 over 2 s | Zero counted increase in that interval, if valid; not proof that all network work stopped. |
| Counter falls from 1,400 to 50 | UNKNOWN rate until discontinuity is understood. |
| Both timestamps identical | Invalid elapsed interval; do not divide by zero. |
| One value unavailable | UNKNOWN, not zero. |
| RX sample from host and second from VM | Not a valid same-counter difference. |

If the counter width and rollover behavior are documented, and a single wrap with no reset is established, a corrected delta can be calculated. For an explicitly hypothetical eight-bit counter that wraps after 255, 250 → 14 means (256 − 250) + 14 = 20 increments under those assumptions. Over two seconds this gives 10 increments/s. Real high-speed counters may wrap more than once between samples. Do not guess the number of wraps, add a modulus blindly, or treat a reset as a wrap. Counter discontinuity metadata and sampling intervals are part of measurement reliability.

Never sum traffic from a bridge, its physical port, and a virtual interface without understanding whether they count some of the same bytes. The correct total depends on the intended boundary.

## 4. Latency, round-trip time, packet loss and retransmissions

### 4.1 Components of network delay

A packet's delay can include the time required to put its bits on a link (serialization), the time signals take to travel (propagation), processing at intermediate devices, and waiting in queues. A response can include endpoint processing as well. Each component varies by path, packet type, load and measurement method.

```text
Time flows left to right (not to scale).
Client:  send request -------------------------------------- receive response
                  \                                         /
Network:           forward delay            return delay
                     \                      /
Remote:               receive -> handle -> send
```

Round-trip time (RTT) measures the elapsed time for a defined round-trip exchange. An ICMP echo RTT, a TCP RTT estimate and an application request-response duration have different start/end events. Do not call them identical metrics. An application timeout indicates that a configured deadline or waiting limit was reached; it does not by itself identify a failed link or remote host.

For a simplified packet transmission with 1,500 bytes at a constant 100 Mb/s, ignoring framing overhead:

$$
T_{serialization}=\frac{1500\times8\ \mathrm{bits}}{100,000,000\ \mathrm{bits/s}}=0.00012\ \mathrm{s}=0.12\ \mathrm{ms}
$$

This is only the ideal serialization component. It is not the packet's end-to-end latency. If a round trip is 40 ms, do not assert that each direction took 20 ms: forward and reverse paths, queueing and endpoint processing may differ. As an illustrative decomposition, 12 ms forward + 5 ms reply handling + 23 ms return = 40 ms. The actual components cannot be recovered uniquely from the RTT alone.

A series of five synthetic RTT observations is [10, 12, 11, 13, 60] ms. Their mean is 106/5 = 21.2 ms, median 12 ms and nearest-rank p95 60 ms. The large value is relevant, not something to silently delete. With five observations the tail estimate is unstable. The range is 60 − 10 = 50 ms; this is range, not a standardized packet-delay-variation metric.

### 4.2 Distinguishing missing replies, loss, drops and errors

| Metric or event | Meaning and scope | What it cannot establish alone |
|---|---|---|
| End-to-end one-way packet loss | Whether a defined packet was not received at the specified destination within the measurement's loss threshold | Which link or device caused the loss |
| Probe nonresponse | A sent probe produced no matching reply within its declared deadline | Whether the request, reply or responder was responsible |
| Interface RX drop count | Receive-side discards counted at a selected interface under its accounting rules | All packet losses along the path |
| Interface TX drop count | Transmit-side discards counted at that boundary | Remote delivery success |
| Interface error count | Device or driver-defined receive/transmit errors, potentially aggregated | A precise universal loss probability |
| TCP retransmission | Re-sending data because the sender's delivery-recovery logic requires it | One unique lost packet or one specific faulty link per retransmission |
| Application timeout | A deadline was reached at the application or client boundary | Packet loss as the cause |

On Linux, `rx_dropped`, `rx_missed_errors`, `rx_errors` and related counters have distinct meanings. Their exposure and aggregation can depend on the driver, interface and tool. For example, counters presented by different kernel interfaces can aggregate different underlying events. A local TX count may indicate handoff to the network device rather than verified delivery to the other host. Avoid summing fields whose accounting overlaps.

TCP uses acknowledgements and delivery-recovery mechanisms to help deliver a reliable ordered byte stream. A retransmission may follow apparent loss, delayed acknowledgements, reordering or timeout behavior. Successful TCP delivery may hide individual recovery events from an application while increasing latency. An application-level request retry is different: it may repeat a higher-level operation and may require safeguards against duplicate side effects. Detailed transport algorithms and retry design belong to later studies.

### 4.3 Worked example — probe nonresponse versus packet loss

A supplied fictional measurement describes 100 probes. Ninety-five produce a matching reply before a stated deadline; five do not.

$$
F_{nonresponse}=\frac{N_{unreturned}}{N_{sent}}\times100\%=\frac{5}{100}\times100\%=5\%
$$

This is a **5% probe nonresponse fraction**, not automatically 5% one-way packet loss. The remote system may ignore or rate-limit the probe, the return path may lose a reply, or the reply may be late. If a distinct one-way test recorded 980 uniquely matched destination receipts for 1,000 known transmitted packets by a defined loss deadline, its observed one-way loss fraction would be (1,000 − 980)/1,000 = 2% under that measurement contract. Such a test is supplied evidence here; you will not run one.

Similarly, if an interface's drop counter increases by 20 during 10 seconds, the rate is two counted drops/s. That is not a percentage until an appropriate, compatible denominator is established. Some packet counters overlap or exclude events. Do not assume that `drops / RX packets` gives a universal loss percentage.

### 4.4 Evidence for a network or remote-service constraint

If latency rises and the local NIC is lightly used, investigate aligned remote stage duration, queueing, connection establishment, transport recovery and application deadlines. If the interface is near its relevant effective rate and queues increase while useful transfer rate plateaus, a link-capacity hypothesis becomes more plausible. Other explanations, including receiver processing limits, a capped remote source and local resource contention, must remain in consideration.

Connectivity and performance are not the same thing. A service can be reachable but slow, or it may reject certain probes yet still accept authorized application requests. Do not send pings, active probes, packet captures, speed tests or traffic generators for this lesson. Use the supplied data and ask what an authorized owner would need to verify.

## 5. GPU architecture and the application execution path

### 5.1 From input to output

A GPU is an accelerator with execution resources designed for many concurrent operations. It may contain different kinds of engines for computation, graphics, copying data, encoding or decoding video. A **kernel** in GPU computing is a computation submitted for execution on the accelerator; this use of “kernel” is distinct from the operating system kernel. The GPU also needs access to instructions, input data, intermediate values and outputs. GPUs may use local device memory or shared system memory, depending on their architecture and software.

A simplified discrete-GPU inference pipeline looks like this:

```text
Storage or network input
         |
         v
CPU / host RAM: parse, decode, tokenize, prepare batches
         |                          ^
         v                          | output handling
Input-ready queue                    |
         |                          |
Host-to-device transfer         Device-to-host transfer
         |                          ^
         v                          |
+---------------------------------------------------+
| GPU: execution engines <--> cache <--> device RAM |
|      model operations        weights / activations|
+---------------------------------------------------+
         |
         v
Application completion, validated output, user response
```

The diagram is logical rather than a literal wiring diagram. In an actual program, results may be streamed, some operations overlap, and data may remain on the device. The output-handling path may not require an explicit copy in a shared-memory architecture. A GPU cannot complete work that has not become available to its execution pipeline.

### 5.2 Why feeding the GPU matters

A GPU can finish its computation quickly and then wait for CPU tokenization, a storage read, network input, a transfer, a synchronization event or another stage. This is often called **input starvation** when the necessary input is not supplied fast enough. A small or serial workload can also leave large amounts of parallel hardware unused. High memory occupancy does not imply that data is currently moving or arithmetic is occurring; model weights may remain allocated between requests.

The timing for an individual task may include both waiting and useful work. For the simplified case with no overlap:

| Stage | Time per task |
|---|---:|
| Read / fetch input | 20 ms |
| CPU preparation | 30 ms |
| Host-to-device transfer | 10 ms |
| GPU execution | 25 ms |
| Return and validate output | 15 ms |
| Total | 100 ms |

If only the GPU stage is halved, new total = 20 + 30 + 10 + 12.5 + 15 = 87.5 ms. Speedup = 100/87.5 ≈ 1.143×; time reduction = 12.5%. Even an ideal infinitely fast GPU stage leaves 75 ms of other work under this model. If stages overlap, their individual durations cannot simply be added as elapsed request time. This example previews the reasoning behind Lesson 10 without requiring parallel execution theory.

For a separate ideal pipeline with one visit per stage, CPU preparation capacity 40 items/s and GPU stage capacity 100 items/s, the sustainable rate cannot exceed 40 items/s if no other stage is tighter. That is a model ceiling, not an observed rate; buffering, batching, communication and variable task sizes can change actual behavior.

## 6. GPU utilization, memory occupancy and computation rate

### 6.1 What the principal metrics mean

| Metric | Measurement question | Typical unit |
|---|---|---|
| GPU kernel-busy activity (NVIDIA NVML example) | During what fraction of the sampling period was at least one kernel running? | % of sampled time |
| Engine-specific activity | How active was the named compute, graphics, copy or other engine under the tool's definition? | tool-specific %, time or rate |
| Device memory used | How much memory is accounted as occupied in a defined device or partition scope? | MiB, GiB |
| Device memory occupancy fraction | How much of the selected reported memory capacity is currently accounted as used? | % of bytes |
| Memory-access activity (NVIDIA NVML example) | During what fraction of the sampling period did access to global device memory occur? | % of sampled time |
| Memory bandwidth | How many bytes are transferred across a named memory boundary per unit time? | GB/s or GiB/s |
| Achieved computational rate | How many defined arithmetic operations complete per elapsed time? | FLOP/s |
| Useful workload rate | How many correct application units are completed per elapsed time? | requests/s, samples/s, tokens/s |
| Clock frequency | How many clock cycles occur per second in the named clock domain? | MHz, GHz |
| Power and temperature | What power draw and thermal readings are reported for the named device or sensor? | W, °C |

These quantities have different dimensions and different denominators. Do not add them to obtain an overall “GPU efficiency” score. In this lesson, memory occupancy always means a byte-capacity ratio, not the specialized GPU execution term *occupancy*, which concerns resident execution groups relative to hardware capacity. Detailed execution occupancy analysis is deferred.

### 6.2 NVIDIA NVML and `nvidia-smi` interpretation

NVML is an NVIDIA management library used to expose device information. The documented conventional utilization fields distinguish kernel activity from time during which global device memory is accessed. In the conventional NVML definitions, the GPU field is a sampled fraction of time with kernel activity, and the memory field is a sampled fraction of time with global-memory read/write activity. These definitions do not count arithmetic operations or measure byte-capacity occupancy. Sample windows vary by product, and supported metrics vary by device and configuration. A single `nvidia-smi` output is a snapshot of the tool's reported values, not a complete execution trace.

For instance, an illustrative sample shows GPU activity 25%, memory-access activity 40%, used memory 12 GiB, and total reported memory 16 GiB. It is plausible that some memory activity takes place while the reported kernel-busy field is low; these are different activity measurements, and the memory field is not a subset or complement to be added to the GPU field. To calculate byte occupancy:

$$
F_{memory}=\frac{M_{used}}{M_{total}}\times100\%=\frac{12\ \mathrm{GiB}}{16\ \mathrm{GiB}}\times100\%=75\%
$$

Nominal reported remaining capacity = 16 − 12 = 4 GiB. That does **not** guarantee that a new 4 GiB allocation will succeed. Reservations, runtime overhead, transient peaks, other clients, allocator behavior, partition boundaries and accounting differences can matter.

### 6.3 Time activity versus actual useful work

Consider a conceptual four-second observation divided into sixteen equal 0.25-second slots. Four slots contain kernel execution throughout; assume the remaining twelve contain none and that this activity record is complete. This illustrative record gives 1 s / 4 s × 100 = 25% kernel-busy time. It does not claim that a real NVML reading uses a four-second period.

```text
Each symbol represents one 0.25 s slot in this fictional record.
Kernel activity: ##......##......   4 / 16 active slots = 25%
```

The same fraction could arise from short bursts, an empty input queue, a serial workload or interruptions between tasks. It says nothing about how many execution units were active within the busy slots, how much memory bandwidth was sustained, or how many correct outputs were produced. Even 100% kernel-busy time can coexist with poor instruction throughput or device-side memory stalls. Likewise, low activity can be entirely appropriate for an infrequently used interactive service. Assess activity against demand, latency, throughput, reliability and cost.

### 6.4 AMD SMI, Windows and shared-memory architectures

AMD SMI exposes supported device and driver telemetry, including engine activity and VRAM information. It distinguishes fields such as graphics/compute activity and memory-related information; exact names, meaning, units, sampling and support depend on the product and tool version. Do not assume an AMD GFX activity percentage has exactly the same definition as an NVIDIA NVML kernel-busy field.

Windows Task Manager exposes engine-specific GPU activity and video-memory accounting on supported devices. Microsoft's documented Task Manager design represents overall GPU usage using the busiest engine, rather than an average over all engines. This is distinct from the conventional NVML kernel-time measure. The selected engine and scope matter: video decoding activity is not evidence of AI model compute throughput. Dedicated and shared memory are distinct accounting categories; some integrated devices do not have separate local VRAM. A shared-memory figure may refer to system RAM available for GPU use under OS policies, not an independent additional physical memory chip.

On macOS, GPU History in Activity Monitor can provide a high-level activity view where supported. A system with unified physical memory can share that memory among CPU and GPU components; do not assume it offers an independent GPU-memory total equivalent to a discrete card's framebuffer. Also distinguish architectural shared physical memory from software-managed unified virtual memory mechanisms on discrete GPUs: the latter may involve placement and migration across memory boundaries. Memory totals and availability depend on the tool's reporting scope.

A GPU can be shared between processes or partitioned into smaller logical devices. A partition may expose only its assigned memory and capabilities, and some device-level counters may be missing or refer to the parent device. A process view, a virtual accelerator, a partition and an entire physical card are not interchangeable. Missing telemetry is UNKNOWN, even when you know a device is present.

## 7. GPU bandwidth, arithmetic rate, clocks, power and temperature

### 7.1 Transfer bandwidth versus device memory bandwidth

The connection between host and device is not the same as the connection between device memory and compute units. For a discrete accelerator, host-device data transfers can use an interconnect such as PCI Express. A workload might copy input to the GPU, reuse it repeatedly in local device memory, and copy a small result back. Those three movements can have very different rates.

**Example:** a supplied host-to-device transfer moves 256 MB of counted payload in 0.032 s, including completion under the declared timing boundary.

$$
B_{transfer}=\frac{256\ \mathrm{MB}}{0.032\ \mathrm{s}}=8,000\ \mathrm{MB/s}=8\ \mathrm{GB/s}
$$

A separate fictional memory-boundary observation counts 2 GB of traffic to/from device DRAM over 0.01 s, giving 200 GB/s under that traffic-counting definition. This second rate is not PCIe bandwidth. Neither number is a GPU specification or a real measurement. If the 256 MB transfer was merely submitted asynchronously and the timer stopped before completion, the first computed rate would not be a completed-transfer measurement. The timer must match the operation you claim to measure.

Memory-access activity of 80% cannot be converted into 80% of a quoted maximum GB/s without independent evidence of transferred bytes and the measurement boundary. A busy memory subsystem can move small or large quantities of data per active instant.

### 7.2 Arithmetic performance and useful throughput

A floating-point operation (FLOP) is a defined unit of arithmetic work; FLOP/s is its rate. Lesson 08 develops operation counting and precision conventions in detail. At this stage, recognize why arithmetic rate and application results are distinct.

A synthetic workload performs an estimated 4 billion operations using an explicitly fixed counting convention and finishes in 0.02 s. Estimated arithmetic rate = 4 billion / 0.02 = 200 billion FLOP/s = 200 GFLOP/s. If a comparable hypothetical arithmetic ceiling is 500 GFLOP/s, the estimated fraction is 200/500 = 40%. This does not turn an estimate into measured performance. Comparisons require the same precision, operations, device scope and timing boundary. The GPU's busy percentage does not provide those inputs.

Useful throughput for an inference workload could be validated output tokens/s, correct requests/s or correct samples/s. Tokens/s must be defined: generated output tokens and total processed tokens are different populations; request sizes, input/output lengths, model and batch configuration affect the result. A higher token rate can coexist with worse individual latency if requests wait for larger batches.

### 7.3 Clock, power and temperature context

GPU compute and memory clocks may vary independently. Power limits, temperature, workload mix and firmware/driver management can influence operating frequency. The same displayed activity at two clocks need not represent the same effective computational capacity. Neither a high temperature reading nor a lower clock proves thermal throttling; use the relevant product's defined thermal sensors, limits and reason/status fields, and compare matched workloads and time windows. Do not assume a universal safe temperature or operating power across products.

Power measures energy per time, not arithmetic efficiency. A useful planning example: assume a fictional GPU consumes an average 150 W for 20 seconds, and 500 correct items complete in that same window. Energy at that GPU boundary is 150 × 20 = 3,000 J, or 3,000/3,600 ≈ 0.833 Wh. Useful output per device joule = 500/3,000 ≈ 0.167 items/J. This is not whole-system energy, facility energy, or a measured power result. Actual energy estimation needs representative power readings and coverage of the time interval. It is not appropriate to change power caps or clock settings for this lesson.

## 8. Connecting performance metrics to useful work and infrastructure cost

### 8.1 Match the workload before comparing configurations

| Comparison dimension | Keep consistent or document changes |
|---|---|
| Input workload | Model, request size, data format, input/output lengths and demand |
| Output requirements | Quality, correctness, timeout and error conditions |
| Execution scope | Host, container, GPU, partition, process, NIC and boundary |
| Timing | Equal or explicitly normalized windows; distinguish cold and warmed execution |
| Environment | Device allocation, clock/power state, concurrent traffic and background tasks |
| Metrics | Same units, sample semantics and denominators |

A change in workload can explain a change in observed throughput even if the hardware is operating normally. The following supplied figures compare different input lengths; they are not a fair same-work benchmark.

| Metric | Reference | Later workload |
|---|---:|---:|
| Input tokens per request | 128 | 256 |
| GPU kernel-busy activity | 90% | 90% |
| Reported device memory occupancy | 50% | 50% |
| Generated output token rate | 1,000/s | 700/s |

The output token rate fell by (1,000 − 700)/1,000 × 100 = 30%. However, input length doubled. The same busy time and memory occupancy do not establish inefficiency. The model may be doing more input-processing work per generated token. Other changes in batching, clocks or queueing may also contribute. Request matched input/output token distributions, batch settings, model and latency; examine stage durations before attributing a cause.

### 8.2 Useful output per device-second and cost

Suppose one hypothetical allocated GPU runs for 60 s and a validation contract confirms 1,200 correct items. Useful output per allocated device-second = 1,200 / (1 × 60) = 20 items per device-second. If a matched alternative uses two GPUs for 40 s and produces the same 1,200 correct items, its rate per allocated device-second is 1,200/80 = 15. It finishes sooner but consumes more allocated device-seconds.

Using a fictional price of ₹0.10 per allocated device-second for both choices, the first costs ₹6 and the second ₹8 for GPU allocation. The cost per correct item is ₹6/1,200 = ₹0.005 versus ₹8/1,200 ≈ ₹0.00667. These are classroom assumptions, not current provider prices. Host costs, idle reservations, minimum billing periods, network transfer, storage and other charges are excluded. Real decisions must satisfy latency and reliability requirements as well as total cost. If the faster configuration is necessary to meet a deadline, the increased resource cost may be justified.

### 8.3 Engineering trade-offs

| Potential change (conceptual only) | Possible benefit | Possible cost or limitation |
|---|---|---|
| Larger batch | More useful work per submission; potentially better accelerator throughput | Increased queue delay, temporary memory demand, or per-request latency |
| More input workers | Better supply of prepared work | CPU contention, RAM use or extra storage/network demand |
| More concurrent remote requests | More completed work when spare capacity exists | Congestion, retries, service overload and higher tail latency |
| Reusing device data | Less repeated host-device movement | Memory use and implementation complexity |
| Faster network or GPU | Higher relevant resource ceiling | No improvement if another stage limits useful output; additional cost |
| More frequent telemetry | Better visibility into some short changes | Monitoring overhead, privacy exposure, and sample aliasing still possible |

Never change batching, concurrency or device settings on a real system solely to make a metric larger. First define the user-visible engineering objective and the evidence that would justify a controlled change by an authorized owner.

## 9. Cross-platform monitoring and measurement boundaries

The following are optional observation paths on a healthy, authorized device. The supplied cases in Section 11 are sufficient for the required learning outcomes. Do not install a utility or driver to complete this lesson.

| Environment | Existing network observation | Existing GPU observation | Interpretation and compatibility |
|---|---|---|---|
| Windows | Task Manager Performance network view; Resource Monitor or existing Performance Monitor counters | Task Manager Performance GPU, selected engines, dedicated/shared memory if supported | Network interface bytes/s may differ from application payload; overall GPU activity may represent busiest engine. Record driver support, exact labels and selected scope. |
| Linux | `ip -s link` if available, or an existing monitor | `nvidia-smi` for a supported installed NVIDIA stack, `amd-smi metric` for a supported installed AMD stack | Interface and vendor-specific counters; available GPU fields depend on driver, device and partition. Record units and scope. |
| macOS | Activity Monitor Network view | Window > GPU History in Activity Monitor, if supported | Network summary and process views may differ from a single-NIC counter. GPU History does not automatically expose an NVML-equivalent metric or separate VRAM. |

Linux optional `ip -s link` displays interface statistics. It can expose identifiers; view locally only and record only sanitized values for an explicitly authorized interface. You may calculate a rate from two snapshots taken during normal activity using the actual elapsed interval. NVIDIA `nvidia-smi` and AMD `amd-smi metric` are observation commands when invoked without state-changing options, on compatible installed stacks. Read only the metric names, units and safe summary fields. Do not use power, clock, reset, configuration, partition or continuous-watch options. If a tool errors, do not elevate privileges or troubleshoot the installation; use synthetic evidence.

A single GPU display may cover a vendor-specific recent sample window rather than the full elapsed time between your observations. Do not subtract or integrate instantaneous percentages as if they were cumulative byte counters. A single sample cannot establish a trend, and averages across different-duration windows require proper weighting. A missing percentage must not be averaged as zero. Compare tools only after confirming definitions, scope, sampling and support.

## 10. Integrated diagnostic reasoning and practical applications

### 10.1 A disciplined investigation workflow

```text
Define useful-work symptom and measurement boundary
                         |
                         v
Compare baseline and incident at matched workload / interval
                         |
                         v
Map CPU, RAM, storage, network, transfer, GPU and output stages
                         |
                         v
List competing hypotheses and predicted observations
                         |
                         v
Select minimal safe evidence that could distinguish them
                         |
                         v
Report best-supported explanation, alternatives and unknowns
                         |
                         v
Escalate to authorized owner if real impact or risk remains
```

Always separate a direct observation from a hypothesis. Example: “The ready-input queue was empty in most sampled observations” is a supplied observation. “The GPU was starved by slow preprocessing” is a hypothesis. A controlled replay with matched work and an independently verified change to preprocessing can strengthen the hypothesis. The lesson's synthetic evidence supports reasoning, not live causal verification.

### 10.2 Candidate symptom patterns and falsifiers

| Symptom pattern | Plausible hypothesis | Evidence that would weaken it / next safe owner check |
|---|---|---|
| High application latency, low NIC rate, remote-stage wait | Remote dependency delay | Normal attributed remote latency with local connection/queue delays; request matched remote and transport timing. |
| Transfer rate plateaus near an independently established path cap and queue grows | Bandwidth or shaping limit | Rate well below cap while producer is idle or receiver blocked; request effective cap and stage traces. |
| RX discards rise, service slows | Receive-side resource pressure or interface issue | Drops belong to unrelated traffic or error scope; request per-interface definitions and aligned affected-flow evidence. |
| GPU busy fraction falls, input-ready queue often empty, CPU preparation backlog rises | Host preparation cannot feed GPU | Ready queue stays full and GPU waits despite available input; request stage timings and transfer completion evidence. |
| GPU busy fraction high, queue grows, useful output plateaus | Device-stage constraint | Different workload size, upstream timing bottleneck or incorrect metric scope; compare matched batch, clocks and device completion timing. |
| VRAM occupancy high, GPU busy low | Resident allocations with little activity; possible memory-related constraint only with extra evidence | No allocation failures, pressure or demand; distinguish cached weights from inability to allocate. |
| Lower clocks and higher latency | Power/thermal constraint or workload-dependent frequency | Documented status does not show limiting condition, or workload differs; request supported sensor/limit evidence. |

These are conditional patterns. A bottleneck may move after a change. A remote endpoint can itself be CPU-, memory-, storage- or GPU-limited. Diagnose the path, not merely the closest measurable device.

### 10.3 Industry relevance

- **Data engineering:** Network storage may delay ingestion; use per-stage fetch duration, payload delivery and preprocessing rate to distinguish transfer limitations from remote storage or local parsing.
- **Software and backend engineering:** A small local network rate with high request latency may reflect queueing in a remote dependency. Compare application timing and error populations rather than upgrading a NIC automatically.
- **DevOps and SRE:** Combine application latency, correct throughput and errors with local NIC/device metrics. Report uncertainty and escalate to the service or infrastructure owner instead of running unapproved diagnostics.
- **ML training and MLOps:** A data loader can leave an accelerator underfed; compare input supply and training-step timing at matched sample sizes. Do not infer kernel optimization opportunities from device activity alone.
- **Generative AI and AI infrastructure:** A model-serving system needs to balance request latency, generated tokens/s, resource cost, output quality and reliability. Network token streaming and accelerator execution are different measurement boundaries. Advanced distributed communication, GPU profiling and inference optimization are deferred.

## 11. Guided practical activity — three supplied diagnostic scenarios

### 11.1 Objective, tools and safety contract

**Purpose:** calculate network rates and GPU byte occupancy, distinguish metric scopes and develop evidence-supported hypotheses.

**Required:** paper or a private local text editor, ordinary calculator, the synthetic tables below. No coding or device access is necessary. Read the module README safety contract before any optional observation. Expected learning effort: 60–90 minutes for the guided activity, with additional independent practice as needed.

All three scenarios are fictional. Do not attempt to reproduce an incident on a real machine. No network endpoint contact, active probing, speed test, packet capture, stress test, large allocation, GPU workload generation, tool installation, administrator access, configuration change, clock change, process termination, hardware purchase or paid cloud use. Optional normal activity observation only on an owned or explicitly authorized healthy device, at most 30 seconds per session and at most three sessions. Stop for overheating, unexpected slowdown, data-loss risk, security concerns or lack of authorization; use the supplied route instead.

### 11.2 Case A — local network and remote wait

A fictional client has a reported 1 Gb/s full-duplex interface. In each independent four-second window, 100 requests are attempted and all complete, including failures. Input size and application version are declared matched. Nonfailed requests are a proxy for correct requests; semantic correctness has not been independently established. RX/TX are local interface byte deltas; remote-stage p95 is an application stage timing, not an ICMP RTT. Packet drop deltas are local interface counts. All numbers are synthetic.

| Metric | Baseline | Incident |
|---|---:|---:|
| RX delta | 60 MB | 40 MB |
| TX delta | 4 MB | 4 MB |
| Interface RX drop delta | 0 | 0 |
| Total completed requests | 100 | 100 |
| Failed completions | 2 | 10 |
| Application p95 successful latency | 80 ms | 380 ms |
| Remote-stage p95 among successful requests | 35 ms | 300 ms |
| Local CPU aggregate utilization | 30% | 32% |
| Available RAM | 7 GiB | 7 GiB |
| Local disk mean I/O latency | 3 ms | 3 ms |
| Attributed TCP retransmission count | UNKNOWN | UNKNOWN |
| Remote host resource metrics | UNKNOWN | UNKNOWN |

**Your tasks before reading the solution:**

1. Calculate RX and TX MB/s, Mb/s and nominal per-direction fractions in both windows.
2. Calculate successful throughput, failed-completion fraction and application p95 ratio.
3. Draw the client-to-remote-service path and label the source of each metric.
4. Form two competing hypotheses, each with a prediction and one possible falsifier.
5. Explain why zero counted local drops and low nominal fractions do not verify network health.
6. Specify two read-only evidence requests to authorized owners and state which hypothesis each would help distinguish.

**Worked solution:**

| Derived metric | Baseline | Incident |
|---|---:|---:|
| RX MB/s | 15 | 10 |
| RX Mb/s | 120 | 80 |
| RX nominal fraction | 12% | 8% |
| TX MB/s | 1 | 1 |
| TX Mb/s | 8 | 8 |
| TX nominal fraction | 0.8% | 0.8% |
| Successful throughput | 98/4 = 24.5/s | 90/4 = 22.5/s |
| Failed-completion fraction | 2% | 10% |

Application p95 ratio = 380/80 = 4.75×, or 375% increase. Successful throughput fell by (24.5 − 22.5)/24.5 × 100 ≈ 8.16%. Remote-stage p95 rose by 300/35 ≈ 8.57×. Do not subtract one p95 from another to derive a p95 for the remaining stages: these may be different requests in the distributions. The increased remote-stage timing supports investigating that stage but does not identify the remote host as the cause.

H1: remote service queueing or processing delays. Predict increased remote attributed service/queue durations; normal remote durations with increased transport or client-side wait weaken H1. H2: transport/path or connection delays. Predict increased connection/transport waits or recovery events in affected requests; normal matched path timing with increased remote processing weakens H2. Both can occur together. Local aggregate CPU and disk observations are insufficient to exclude all local problems.

Request aligned remote stage and service timing from the service owner, and connection/transport recovery summaries scoped to the affected workload from the authorized application/network owner. Do not contact the endpoint yourself. The best-supported conclusion is an increase in the remote interaction stage, with cause unresolved.

### 11.3 Case B — a GPU waiting for input

A fictional discrete GPU reports total memory 16 GiB. Each independent window lasts 20 seconds. Identical input shape, model and expected output contract are assumed. A normal CPU preprocessing stage supplies a GPU input-ready queue. The GPU activity value is a supplied aggregate of comparable nonoverlapping equal-duration kernel-activity samples covering the window; this is not a claim that a real utility reports a 20-second sample. CPU queue counts are sampled typical values, not cumulative totals. Ready-queue empty fraction refers to the declared sampled observations.

| Metric | Baseline | Incident |
|---|---:|---:|
| Validated completed items | 400 | 200 |
| GPU kernel-busy activity | 60% | 25% |
| Device memory used | 12 GiB | 12 GiB |
| GPU memory-access activity | 45% | 30% |
| Input-ready queue empty observations | 10 of 100 | 75 of 100 |
| CPU preprocessing queue typical length | 2 | 18 |
| Busy CPU preparation thread | 65% | 98% |
| Local storage mean latency | 3 ms | 3 ms |
| NIC RX delta | 100 MB | 50 MB |
| Host-device transfer duration per matched batch | UNKNOWN | UNKNOWN |
| GPU clocks / thermal-limit status | UNKNOWN | UNKNOWN |

**Tasks:** calculate useful items/s, device memory occupancy, nominal remaining memory, empty-ready-queue fraction, and RX rate. Explain which signals are consistent with starvation, and why upgrading the GPU or increasing the batch blindly is not justified. Give a safe discriminating check and an alternative hypothesis.

**Worked solution:** baseline throughput = 400/20 = 20 items/s; incident = 200/20 = 10 items/s, a 50% reduction. Device memory occupancy = 12/16 = 75% in both windows; nominal reported remaining capacity is 4 GiB. Empty-ready-queue sampled fraction grows from 10% to 75%. RX rate falls from 100/20 = 5 MB/s (40 Mb/s) to 50/20 = 2.5 MB/s (20 Mb/s). Nominal link capacity was not supplied for this case, so the nominal fraction is UNKNOWN. Under the complete equal-duration sample coverage assumptions only, the busy fractions correspond to 12 and 5 equivalent seconds of kernel activity; these are derived window summaries, not per-kernel execution times.

H1: CPU preprocessing is unable to supply prepared input fast enough. It predicts a growing preparation queue, high relevant thread activity and an often-empty ready queue. These observations support H1, but do not prove that arithmetic rather than synchronization or scheduling is the cause. H2: transfer or synchronization delay reduces GPU supply. It predicts long transfer completion or waiting intervals; the relevant timing is missing. Upstream network/source delay could also contribute; the lower RX rate is not independent proof of a network problem. If the ready queue remained populated throughout the idle periods, H1 would be weaker. Request matched per-stage timings, per-thread work/wait data, and transfer-completion timing through authorized owners. A faster GPU alone cannot necessarily address an input-supply constraint.

### 11.4 Case C — high GPU busy fraction and changed workload

A second fictional accelerator serves inference requests. Each observation window is 10 s. Values refer to the same physical device, but input lengths changed. All outputs counted below pass a simplified supplied validation contract; quality beyond that contract remains unknown.

| Metric | Reference | Later window |
|---|---:|---:|
| Input tokens per request | 128 | 256 |
| Generated validated output tokens | 10,000 | 7,000 |
| GPU kernel-busy activity | 90% | 90% |
| Device memory used / reported total | 8 / 16 GiB | 8 / 16 GiB |
| p95 successful request latency | 120 ms | 180 ms |
| Batch configuration | UNKNOWN | UNKNOWN |
| GPU compute clocks / power | UNKNOWN | UNKNOWN |
| Actual arithmetic count / memory traffic | UNKNOWN | UNKNOWN |

**Tasks:** calculate generated tokens/s, change in output token rate, memory occupancy and p95 ratio. Is the GPU 90% computationally efficient? Is the later workload a fair same-work benchmark? What evidence would you request before comparing devices or changing batch size?

**Worked solution:** generated tokens/s = 1,000 vs 700, a 30% drop. Memory occupancy = 50% in both. p95 ratio = 180/120 = 1.5×, a 50% increase. Kernel-busy percentage does not imply 90% of peak FLOP/s, 90% bandwidth or 90% useful-work efficiency. Input length changed; batching, clocks and arithmetic traffic are missing. Compare matched workload and quality constraints, input/output token distributions, batch configuration, device clock status, request-stage timings and useful throughput. The supplied evidence establishes a difference in user-visible performance across different workloads, not a verified accelerator regression.

### 11.5 Optional normal-activity observation

Select only one accessible network or GPU view from Section 9. If reading a cumulative NIC counter, take two snapshots within a single authorized short session and record actual elapsed time, or use a precomputed rate while labeling it as such. If observing GPU activity, note the exact metric name, engine, device/partition and available sample interval. Do not initiate a download, inference job or probe to create activity. No GPU or missing tool: complete Cases A–C only.

Record privately using this schema; do not share raw screenshots, IP addresses, MAC addresses, interface identifiers, device serials, usernames, process names tied to private work, request contents or customer data.

```text
Evidence label: OBSERVED / SUPPLIED-SYNTHETIC / CALCULATED / UNKNOWN
Case or device alias:
Timestamp with timezone, observation duration:
Platform / tool / version (if known):
Scope (host / guest / interface alias / GPU / partition / process):
Workload description and validation status:
Metric exact name and units:
Raw sanitized value(s):
Calculation, denominator and assumptions:
Interpretation and limitations:
Competing hypothesis / falsifier:
Safe next check or escalation decision:
```

If a live observation is not performed, mark it not performed; it does not prevent successful completion of the supplied activity. If a field is absent, use UNKNOWN. The outcome is a documented calculation and interpretation exercise, not proof of live GPU profiling or networking capability.

## 12. Independent practice and common misconceptions

Complete these exercises without reading the answer guidance first. State units, scope, evidence class, and assumptions. For interpretation problems give a competing explanation or falsifier.

### 12.1 Independent exercises

| # | Exercise |
|---:|---|
| 1 | RX increases by 120 MB and TX by 24 MB in 6 s. Compute MB/s and Mb/s in each direction. |
| 2 | For #1, compare rates with a hypothetical 1 Gb/s full-duplex nominal link. Calculate separate nominal fractions. |
| 3 | Convert 80 MiB transferred in 2 s to MiB/s, B/s and Mb/s. |
| 4 | A 750 MB payload transfers at a constant 25 MB/s. Estimate duration. Explain why startup and overhead may change it. |
| 5 | An interface byte counter goes from 9,000 to 300 over 5 s with no discontinuity metadata. Can you calculate a valid rate? |
| 6 | A fictional modulo-256 counter moves 245 → 9 in 2 s, with one verified wrap and no reset. Compute delta and rate. |
| 7 | Serialize 1,000 bytes at an ideal 20 Mb/s, ignoring overhead. Convert result to ms. |
| 8 | Five RTT values are [18, 20, 19, 22, 46] ms. Find mean, median, range and nearest-rank p95. Explain the limitation. |
| 9 | 12 of 200 probes receive no reply within a deadline. Compute nonresponse fraction. Explain why it is not one-way loss. |
| 10 | A local drop counter increases by 60 in 15 s. Calculate counted drops/s. What additional information is needed for a meaningful fraction? |
| 11 | A GPU reports 10 GiB used of 24 GiB total. Compute byte occupancy and nominal remaining capacity. Is a new 14 GiB allocation guaranteed? |
| 12 | A hypothetical complete 8 s activity record includes 6 s of kernel activity. Calculate busy fraction. Does it determine FLOP/s? |
| 13 | A completed host-device transfer of 180 MB takes 0.03 s. Find GB/s. Is it device DRAM bandwidth? |
| 14 | A serial request has CPU preparation 40 ms, transfer 10 ms, GPU execution 30 ms, output handling 20 ms. GPU time falls to 15 ms. Compute new latency, speedup and percent reduction. |
| 15 | An ideal pipeline has stage capacities 90, 30 and 120 items/s. What is its upper rate bound? Is that an observation? |
| 16 | One GPU finishes 900 correct items in 30 s; two GPUs finish the same work in 20 s. Compute correct items/device-second and cost at a fictional ₹0.20/device-second. |
| 17 | A local NIC is lightly loaded, application latency is high and remote-fetch timeouts increase. List two candidate causes and safe evidence requests. |
| 18 | GPU memory occupancy is 85%, kernel activity 20%, and ready-input observations are mostly empty. Give a plausible hypothesis and an observation that would weaken it. Explain why occupancy alone is not pressure. |

### 12.2 Answer guidance

1. RX = 120/6 = 20 MB/s = 160 Mb/s; TX = 24/6 = 4 MB/s = 32 Mb/s.
2. RX = 16%; TX = 3.2% of the nominal one-direction rate. Not measured wire utilization.
3. 40 MiB/s = 41,943,040 B/s = 335.54432 Mb/s. Do not label 40 MiB/s as 40 decimal MB/s.
4. 750/25 = 30 s under constant useful payload rate. Setup, retries, stalls, and application processing are excluded.
5. UNKNOWN. The decrease may be a reset, wrap or changed scope. Do not report a negative transfer rate.
6. Delta = (256 − 245) + 9 = 20 increments; 20/2 = 10 increments/s under the verified assumptions.
7. 1,000 × 8 / 20,000,000 = 0.0004 s = 0.4 ms; serialization only.
8. Sorted [18,19,20,22,46]; mean = 125/5 = 25 ms; median = 20 ms; range = 28 ms; nearest-rank p95 = 46 ms. A five-value sample gives weak tail evidence.
9. 12/200 × 100 = 6%; possible lost request, lost reply, late reply or responder policy; no localization follows.
10. 60/15 = 4 counted drops/s. Need a compatible packet population, direction, counter definition and same interval; end-to-end loss needs an endpoint measurement contract.
11. 10/24 × 100 ≈ 41.67%; nominal remainder 14 GiB. Allocation is not guaranteed due to overhead, competing use and memory-management constraints.
12. 6/8 × 100 = 75%; no operation count or achieved rate is established.
13. 180/0.03 = 6,000 MB/s = 6 GB/s; it describes the transfer boundary, not device-memory bandwidth.
14. Baseline 100 ms; new 85 ms; speedup 100/85 ≈ 1.176×; time reduction 15% under no overlap.
15. At most 30 items/s under ideal stated independent stage assumptions; this is a model bound.
16. First: 900/30 = 30 items/device-second, ₹6. Second: 900/40 = 22.5 items/device-second, ₹8. Wall time improves 1.5×; resource allocation cost rises. Other costs excluded.
17. Remote service processing/queueing or local/path transport delay. Request matched remote stage/processing timing and transport/connection recovery evidence through owners. Low NIC rate does not refute path latency.
18. Input starvation is plausible, e.g. CPU preparation or transfer waiting. A consistently full ready queue during GPU idle would weaken the hypothesis. Occupied memory may hold reusable model weights; check allocation failures, local capacity and workload requirements before declaring pressure.

### 12.3 Common misconceptions and corrections

| Misconception | Correct reasoning |
|---|---|
| A 1 Gb/s link always downloads at 125 MB/s. | That is an ideal decimal conversion of nominal bits/s, not a guarantee of useful payload rate. |
| Add RX and TX to get utilization of a 1 Gb/s full-duplex download. | Use separate direction fractions with relevant capacity and accounting boundaries. |
| A 40 ms RTT proves the packet took 20 ms each way. | Path delays and response processing can be asymmetric. |
| A timeout means the packet was lost. | Deadlines can expire for many reasons. |
| Zero RX drops means the network is healthy. | One interface counter cannot describe the complete path or application. |
| Every retransmission equals one permanently lost packet. | Recovery logic and accounting differ; original data may even arrive late. |
| GPU memory utilization and memory used mean the same thing. | Activity over time and byte-capacity occupancy are separate quantities. |
| GPU busy 90% means 90% of its peak FLOP/s. | Kernel or engine activity is not arithmetic throughput. |
| Two GPU tools showing 50% must agree. | They can use different engines, aggregations, sample windows and scopes. |
| A 75% occupied GPU is necessarily under memory pressure. | Occupancy does not establish allocation failure, bandwidth limitation or contention. |
| An idle GPU means the infrastructure is wasted. | Consider service demand, latency requirements, input starvation and cost before judging. |
| Missing telemetry is zero. | Use UNKNOWN. |

## 13. Learning outcomes, mastery verification and revision sheet

### 13.1 Closed-book mastery assessment

Complete these ten questions, using a calculator for arithmetic if needed. Explain the denominator and unit of every computed quantity. Do not copy the worked answers.

1. Draw a request path from local application to remote service and back. Mark the local NIC measurement boundary and explain why RTT and application response latency differ.
2. A NIC receives 60 MB and transmits 4 MB in four seconds, on a nominal 1 Gb/s full-duplex link. Calculate both rates in MB/s and Mb/s and both nominal fractions. Explain the limitation.
3. A cumulative counter drops between snapshots. What must be established before a corrected delta may be calculated? What should be recorded until then?
4. Five out of 100 synthetic probes are unreturned. What fraction is measured? Explain why it does not establish one-way link loss. Does 40 ms RTT imply 20 ms each way?
5. Explain the path from network/storage input through CPU preprocessing, host-device transfer, GPU computation and application output. Where could a GPU wait for work?
6. A GPU reports 12 GiB used of 16 GiB, kernel activity 25%, memory-access activity 40%. Compute byte occupancy and distinguish all three percentages. Can you infer memory bandwidth or achieved arithmetic rate?
7. A GPU has 90% busy activity, 50% memory occupancy, and generated tokens/s falls after input length doubles. Explain why this is not proof of GPU inefficiency. Name four matched-workload factors to check.
8. A pipeline's ready-input queue is often empty and its CPU preparation queue grows. Propose a candidate mechanism, alternative explanation, prediction and falsifier. Explain what additional authorized evidence is appropriate.
9. Contrast the conventional NVIDIA NVML activity field, AMD engine telemetry and the Windows Task Manager overall GPU display. Why must a partition or unified-memory device be interpreted in its own scope?
10. In a real managed environment, GPU telemetry is unavailable and a remote endpoint is slow. Describe the safe path for completing the lesson, the evidence label for absent metrics, and why you must not launch a network stress test or install a driver.

### 13.2 Assessment answer guidance

1. Correct diagram includes local application, OS/interface, network path and remote application with return path. NIC counters describe a local boundary; RTT is a defined round-trip exchange while application latency may include additional connection, queueing, computation and validation.
2. RX = 15 MB/s = 120 Mb/s = 12%; TX = 1 MB/s = 8 Mb/s = 0.8%. Nominal fractions are not exact physical link occupancy or application goodput.
3. Establish same scope, positive elapsed time, counter definition/width, known wrap behavior, number of wraps and absence of reset where applying a wrap correction. Otherwise UNKNOWN.
4. Nonresponse = 5%, not verified one-way loss because requests, replies, policies and deadlines can contribute. RTT does not establish directional symmetry.
5. Inputs arrive, CPU prepares them, ready queue supplies a transfer or memory-access stage, accelerator executes, output is handled and validated. Waiting may arise from CPU, storage/network, data transfer, synchronization, small demand or other dependencies.
6. Byte occupancy = 75%. Kernel-busy and memory-access activity refer to defined time fractions, occupancy to bytes. No valid bandwidth or achieved FLOP/s calculation follows without traffic or operation counts and elapsed time.
7. Input workload changed. Check model/precision, input/output lengths, batch/concurrency configuration, clocks/power and per-stage latency or validated output; any four relevant factors suffice.
8. Plausible host input starvation predicts input-ready queue emptiness and delayed CPU-stage completions. Transfer synchronization or upstream delays are alternatives. Full ready queue during idle would weaken starvation. Request matched stage timing, queue and transfer completion evidence from authorized owners.
9. NVIDIA conventional kernel-time field, AMD device/engine-specific definitions, Windows documented busiest-engine representative differ. Memory totals, sampling and supported counters may differ for partitions and shared-memory devices; record scope and UNKNOWN where necessary.
10. Use supplied synthetic cases, mark missing live metrics UNKNOWN, do not perform unauthorized traffic generation or state-changing actions, and escalate real impact to the owner. No hardware or software purchase is necessary.

### 13.3 Mastery gate and remediation

Suggested lesson-level first-attempt pass: at least 8/10 correct, including Questions 2, 4, 6, 8 and 10, which test required metric arithmetic, evidence integrity, diagnostic reasoning and safety. Correct every missed item and demonstrate understanding independently on retry before marking the lesson mastered. All safety and evidence-integrity requirements are mandatory regardless of score. Completion of the supplied cases demonstrates interpretation of supplied evidence; optional live observation, if completed, is separately documented and does not establish full practical profiling competence.

| Gap | Revisit | Retry task |
|---|---|---|
| Confusing bytes and bits, direction or rates | Sections 2–3 and Lesson 02 | Recalculate a changed RX/TX fixture. |
| Equating RTT, timeout and loss | Section 4 | Explain a probe that receives no reply and two possible causes. |
| Confusing GPU memory occupancy and activity | Sections 5–7 | Change the memory capacity and explain each percentage. |
| Assuming a busy GPU is efficient | Sections 6–8 | Compare matched-work versus changed-work token measurements. |
| Weak diagnosis or unsupported cause | Sections 10–11 | State competing hypotheses, falsifiers and safe evidence requests. |
| Unsafe or misleading evidence | Sections 1, 9, 11 | Repeat evidence labeling and authorization boundary checks. |

### 13.4 Formula revision sheet

| Calculation | Formula | Conditions and units |
|---|---|---|
| Counter rate | `(C2 − C1) / Δt` | Same valid counter and scope, positive seconds, no unresolved discontinuity. |
| Byte to bit rate | `bit/s = 8 × B/s` | Convert matching decimal or binary prefixes explicitly. |
| Nominal rate fraction | `100 × counted bit/s / nominal bit/s` | Per direction, stated reference; not automatically wire utilization. |
| Transfer duration estimate | `volume / sustained useful rate` | Compatible byte boundary, constant rate assumption, excludes stated overheads. |
| Serialization duration | `packet bits / link bit/s` | Ideal component only; not end-to-end latency. |
| Probe nonresponse | `100 × unmatched replies / sent probes` | Declared deadline and population; not automatically one-way loss. |
| Device memory occupancy | `100 × reported used bytes / reported total bytes` | Same memory scope and units. |
| Complete activity-time fraction | `100 × active time / elapsed time` | Applies to complete time record or documented sampled activity definition. |
| Bandwidth | `counted transferred bytes / elapsed seconds` | Named boundary, completion and scope. |
| Arithmetic rate | `defined floating-point operations / elapsed seconds` | Matching operation convention and completed work; Lesson 08 expands. |
| Goodput | `correct completions / elapsed seconds` | Declared correctness and useful-work population. |
| Allocated device-second rate | `correct units / total allocated device-seconds` | Same useful work and accounting contract. |
| Speedup | `old elapsed time / new elapsed time` | Matched workload and correctness. |
| Time reduction | `100 × (old − new) / old` | Positive reference duration. |

**Record in `learning-notes.md`:** one corrected misconception about network counters, one distinction between GPU activity and occupancy, your Case B hypothesis and falsifier, one numerical calculation with units, one missing metric and why it cannot be assumed, and the outcome of your mastery attempt.

The next theoretical lesson, `08-flops-versus-flop-per-second-and-peak-versus-achieved-performance.md`, develops arithmetic operation counts and precision-matched performance rates. Later lessons introduce the Roofline model, Amdahl's Law, benchmarking discipline and safe troubleshooting in greater depth. Do not treat this lesson as authorization to perform live network benchmarking, distributed accelerator profiling, or production remediation.
