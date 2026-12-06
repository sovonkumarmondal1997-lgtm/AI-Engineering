# 31 — TCP Retransmissions, Latency, Throughput and Packet Loss

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC07-Network-Capture-Performance-and-Container-Networking/`  
**Original lesson:** 31 | **Scheduled file:** 33/57  
**Learning level:** beginner to advanced foundational performance reasoning  
**Suggested study time:** 2–3 hours, excluding lab setup and remediation.

## 1. Purpose and learning outcomes

A connection can be secure, correctly routed, and functionally healthy while still being too slow for the engineering task. A remote workstation may take seconds to respond to each command, an artifact transfer may take hours, or a private inference endpoint may return a correct response after an unacceptable delay. These are performance questions, not simply connectivity questions.

You have already learned to inspect interfaces and routes, test connectivity, inspect TCP sockets, time HTTP requests, transfer files, and observe packets at an authorized capture point. This lesson connects those skills with quantitative reasoning. You will learn why a TCP sender retransmits data, how delays and loss affect useful work, how to calculate a theoretical transfer time, and how to distinguish observations from a verified cause.

After this lesson you should be able to:

- Explain TCP sequence numbers, acknowledgments, retransmission, flow control and congestion control at a foundational level.
- Distinguish capacity, measured throughput, application goodput, latency, round-trip time (RTT), delay variation and packet loss.
- Convert bits, bytes, decimal network rates and binary file sizes without confusing their units.
- Calculate mean RTT, a defined variation statistic, loss percentage, transfer rate, ideal transfer duration and the bandwidth-delay product (BDP).
- Explain why loss, retransmission, high RTT and poor throughput are related but not interchangeable.
- Inspect one owned TCP connection with filtered `ss` commands and interpret available kernel information in the correct direction.
- Design a repeatable, bounded measurement and compare two runs using independent endpoint and application evidence.
- Identify competing hypotheses, preserve security controls and explain what evidence is still required before remediation.

This is not a TCP implementation course, an enterprise network capacity benchmark, a congestion-control tuning guide or a lesson on distributed training. Do not change kernel TCP parameters, traffic-control queues, firewall rules, interfaces or offload settings in this lesson. Actual bounded bandwidth testing belongs to lesson 32; controlled network impairment belongs to the later authorized lab.

## 2. Prerequisites and study sequence

| Previous learning | Reuse here |
|---|---|
| Computer and Digital Foundation: number systems, networking, OS, hardware and performance | Bits/bytes, protocol layers, NICs, queues, processes, scheduling and measurement limitations. |
| Linux stage overview | Authorized environment, safe execution, version records, private evidence and mastery gates. |
| Linux modules 01–03 | Shell quoting and exit status, process ownership, filesystem permissions, artifact verification and reproducible evidence. |
| Lessons 01, 02 and 05 | Address families, interface inventory, routing and namespace context. |
| Lessons 04 and 06 | ICMP echo, RTT, path probes, filtering and limits of intermediate-hop observations. |
| Lessons 08–10 | TCP/UDP distinction, endpoint tuple, sockets, listening and established state. |
| Lessons 13–14 and 23 | Cumulative HTTP timings, transfer duration, timeout, retry, resume and integrity. |
| Lessons 28, 36 and 37 | Firewall/access constraints and safe diagnostic boundaries. |
| [Lesson 30 — Network capture](30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) | Packet timestamps, sequence/ACK awareness, capture filters, capture drops and offload artifacts. |

Admission self-check: explain why a successful ping is not proof of service health; calculate 1 MB in bits and 1 MiB in bytes; describe both ends of an established TCP socket; explain why a capture may omit packets. If one answer is unclear, revise only the relevant upstream topic.

Study in this order: read the mechanisms → predict the result of a worked example → reproduce the arithmetic without notes → run the small local exercise if admitted → interpret the synthetic two-run case → attempt independent exercises → collect evidence. Do not run an unrestricted speed test merely to obtain a number.

## 3. TCP reliability: from application bytes to acknowledgments

TCP offers applications a reliable, ordered byte stream while a connection is operating successfully. Reliability means the transport detects certain errors and attempts recovery; it does not mean that the network never loses packets or that a connection cannot fail. If delivery cannot be completed, the application must handle the failure. TCP also does not preserve application message boundaries: one application write can be split into segments or combined with other writes, and a receiving application can read the bytes in different-sized chunks.

```text
Sender application                          Receiver application
       | writes bytes                             ^ reads bytes
       v                                          |
 TCP send buffer                              TCP receive buffer
       | sequence ranges                         ^ ordered stream
       v                                          |
 IP packets -> link(s) -> routers/queues -> IP packets
       ^                                          |
       +-------------- ACK feedback --------------+
```

The sender tracks bytes not yet acknowledged. The receiver can buffer out-of-order bytes and sends acknowledgment information. A cumulative acknowledgment identifies the next expected byte in sequence space; it indicates contiguous receipt at the TCP layer, not that the receiving application has parsed, stored or acted on those bytes. Sequence numbers are 32-bit values that wrap; the examples below use simplified numbers without wraparound. SYN and FIN each consume one sequence number even though neither is an application data byte. TCP ACKs with no data do not consume additional sequence space by themselves.

### 3.1 Worked byte-range example

Assume a TCP connection is already established. Use half-open byte ranges: `1000:1500` contains bytes 1000 through 1499 (500 bytes). The ACK value 1500 indicates the next expected byte is 1500.

| Sender action | Receiver observation | Cumulative ACK |
|---|---|---:|
| Send bytes 1000:1500 | First 500 bytes received | 1500 |
| Send bytes 1500:2000 | Not received yet in this scenario | — |
| Send bytes 2000:2500 | Later bytes received out of order | 1500 |
| Retransmit bytes 1500:2000 | Missing range arrives; assume later range buffered | 2500 |

The cumulative ACK remains 1500 until the gap is filled. After receipt of the missing range, the acknowledgment can advance to 2500. If selective acknowledgment (SACK) was negotiated, the receiver can additionally report received ranges beyond a gap. The sender can use that information to avoid retransmitting every later range unnecessarily. ACK timing varies: delayed ACKs, cumulative ACKs and implementation-specific recovery mean that there is not necessarily one ACK per segment.

### 3.2 What a retransmission actually represents

A retransmission occurs when TCP sends previously transmitted sequence-space data again (or retries a control segment such as a SYN). It is a recovery action by the sender. It may be needed because data was lost, an acknowledgment did not arrive, or loss was inferred too early. The second transmission can have different segmentation boundaries from the first. Counting identical-looking packet lines is therefore not a reliable definition of unique retransmissions.

```text
Illustrative timeline (not actual capture)
Sender                                           Receiver
  |---- bytes 1000:1500 --------------------------->|
  |<------------------------------ ACK 1500 --------|
  |---- bytes 1500:2000 --------- X                  |
  |---- bytes 2000:2500 --------------------------->|
  |<---------------- ACK 1500 (gap remains) --------|
  |       recovery decision based on feedback/time  |
  |---- bytes 1500:2000 again --------------------->|
  |<------------------------------ ACK 2500 --------|
```

The `X` is assumed for teaching this particular scenario. An actual capture at one endpoint might show only a missing acknowledgment and repeated sequence range. It cannot by itself locate the missing packet or determine whether it was lost, delayed, reordered or omitted by the capture mechanism.

TCP generally hides successful loss recovery from the receiving application. The application receives the ordered bytes, but may wait longer. For a streamed AI response, the user may observe a pause even though the application ultimately produces a correct result. A retransmission is not the same as a new HTTP request: transport recovery retransmits bytes within a connection; an application retry can issue a new operation, with different side effects or billing implications.

## 4. How TCP detects and recovers from suspected loss

### 4.1 Retransmission timeout (RTO)

A TCP implementation maintains timing information about acknowledgments. If suitable feedback fails to arrive, a retransmission timer can expire and initiate recovery. The timer is not simply the last ping value: TCP estimates round-trip timing and variability, and applies its implementation's timer rules and bounds. Timeout-based retransmissions may incur backoff, increasing the time between subsequent attempts. This prevents aggressive repeated transmission during persistent failures.

For learning, imagine a sender expects an acknowledgment after about 40 ms but its current retransmission timer is 250 ms. If the timer expires at 250 ms, recovery can begin; those example numbers are hypothetical, not Linux defaults. Do not equate a request's curl timeout with the TCP retransmission timer. A curl deadline may terminate an operation while the transport could otherwise continue attempting recovery.

### 4.2 ACK-based and time-based recovery

Classic TCP fast retransmit uses repeated duplicate acknowledgment feedback (commonly three duplicate ACKs under the classic algorithm) to infer a gap and retransmit before an RTO expires. Modern implementations can use SACK information and time-based recovery, such as RACK, with mechanisms to help detect losses near the end of a data flight. Exact behavior depends on kernel, negotiated features, congestion algorithm and recovery implementation. A fixed count of duplicate ACKs in a capture is not a universal rule for when Linux must retransmit.

### 4.3 Why retransmissions can be misleading

| Possible explanation | Mechanism | Supporting evidence to seek |
|---|---|---|
| Data packet loss | A packet is discarded before TCP at the receiver processes it. | Correlated authorized sender/receiver observations, relevant interface/queue counters, repeatable pattern. |
| ACK loss or delay | Data arrives but timely feedback does not. Later cumulative ACK may cover the earlier data. | Receiver-side receipt and ACK generation, return-path evidence. |
| Packet reordering | A later sequence range arrives first; an earlier range may arrive after recovery starts. | Ordered endpoint observations, negotiated SACK information and recovery evidence. |
| Delay spike or scheduling stall | Feedback is delayed beyond recovery assumptions; retransmission can be spurious. | Endpoint CPU/scheduling evidence and timing distributions. |
| Observation artifact | Capture duplication, missed records or offloads distort apparent packet boundaries. | Socket telemetry, known capture point, independent restricted observations. |

A sender-side retransmission counter is stronger evidence that the local transport attempted recovery than a visual guess based on packet lines. It still does not prove physical link loss or congestion. Even a repeated ACK alone can have other explanations. Avoid attributing fault to a particular router, firewall, provider or NIC without independent evidence.

### 4.4 Flow control versus congestion control

TCP must avoid overwhelming both the receiver and the network path. The receive window (`rwnd`) describes how much additional data the receiver advertises it can accept. The congestion window (`cwnd`) limits outstanding data according to the sender's congestion-control state. In a simplified model the smaller window constrains the amount of unacknowledged data in flight; existing outstanding data, buffer availability, pacing and application behavior also matter.

```text
Application produces data
           |
           v
    Send buffer -> TCP sender -> path queues -> TCP receiver -> application
                     ^                               |
                     |  ACKs and advertised rwnd     |
                     +-------------------------------+
        cwnd: sender's network-congestion constraint
        rwnd: receiver's flow-control constraint
```

If the receiving application reads slowly, its receive buffer can fill and the advertised window shrink. This can reduce transfer rate even on an uncongested path. A zero advertised window is a flow-control condition; it is not automatically packet loss. If many senders compete for a bottleneck, queues can grow, increasing latency and potentially dropping packets. TCP congestion control can reduce sending after loss or other congestion signals and later adjust again. The precise response varies among algorithms and implementations. Explicit Congestion Notification (ECN), when supported and negotiated, can signal congestion without discarding the marked packet. A sender may also be application-limited: it has no more data to send even though both windows permit more.

Do not prescribe increasing socket buffers, changing congestion algorithms or disabling recovery based on this lesson. Such tuning affects other workloads, and requires later benchmarking and authorized change control.

## 5. Latency: how long communication takes

Latency describes elapsed delay for a defined event or path. Always name the start and end events. Network one-way delay is different from round-trip delay, TCP connection establishment time and application response time.

Four intuitive contributors to network delay are:

| Contributor | Meaning | Example |
|---|---|---|
| Propagation | Time for the signal to travel through a medium. | Long geographical distance. |
| Serialization/transmission | Time to put a specified number of bits onto a link at its rate. | 12,000 bits at 100 Mbit/s requires 120 microseconds. |
| Queueing | Time waiting before transmission or processing. | Multiple flows share an egress queue. |
| Processing | Time spent handling packets or protocol work. | Virtual NIC or router processing, endpoint scheduling. |

The end-to-end delay can include these contributions at multiple hops. An application may additionally wait for DNS, TLS, remote processing, storage or model generation. A fast link does not eliminate propagation or application processing delay.

### 5.1 RTT and one-way delay

RTT measures the elapsed time from a defined outgoing event to its corresponding returning event, such as an ICMP echo request/reply or TCP send/ACK observation. It can include return-path delay and endpoint handling. TCP RTT estimates and ping RTT samples come from different protocols and measurement mechanisms; they need not agree exactly.

One-way delay requires a defined send and receive timestamp, compatible time bases and sufficiently accurate clock synchronization. Clock offset and drift can dominate small differences. If one-way delay is 12 ms outbound and 28 ms inbound, the path component of RTT is 40 ms; RTT/2 = 20 ms is not either actual one-way value. Use half of RTT only as a stated symmetry assumption, not a measurement.

### 5.2 Worked examples

**Serialization:** Assume exactly 1,500 bytes being serialized at 100,000,000 bits/s, excluding any additional link framing or gaps. Convert to 12,000 bits. Divide 12,000 by 100,000,000 = 0.00012 s = 0.12 ms = 120 microseconds. This is just serialization, not total network latency.

**Mean RTT:** Three illustrative observations are 10 ms, 12 ms, 14 ms. Sum = 36 ms; divide by 3 = 12 ms. Minimum = 10 ms, maximum = 14 ms. Averages hide extremes. For example, 10, 10, 100 ms has mean 40 ms even though two samples were much faster. Do not infer population percentiles or stable performance from three observations.

## 6. Delay variation and jitter

Packets do not necessarily experience the same delay. Changes in queue occupancy, endpoint scheduling, wireless conditions and route selection can cause variation. Applications such as interactive audio, video, remote terminals and streaming inference may be affected by inconsistency even if the average appears acceptable.

The term jitter is used for several estimators. You must name the metric before interpreting a number. An RTT sample range is a simple descriptive variation measure, not a standardized one-way jitter measurement and not necessarily the value reported by iperf3 UDP or an RTP receiver.

Using the three illustrative RTTs 10, 12 and 14 ms:

- Range = maximum − minimum = 14 − 10 = 4 ms.
- Successive absolute differences = |12 − 10| = 2 ms and |14 − 12| = 2 ms.
- Mean absolute successive RTT difference = (2 + 2) / 2 = 2 ms.

Two legitimate descriptive statistics produce different results from the same samples. Label them explicitly. A tool's `rttvar`, ping `mdev`, and an application's interarrival jitter are not interchangeable. Ping's `mdev` is a population standard deviation of RTT samples in iputils; TCP RTT variation is an internal smoothed estimate. Neither alone specifies one-way delay variation.

For a streaming API, distinguish time to first byte, time between chunks, and total response time. Chunk timing may be governed by model token generation, buffering or client processing rather than network jitter. Measure the metric that corresponds to the user-visible requirement.

## 7. Packet loss: counts, denominators and uncertainty

For a specified packet population and observation window, loss means a sent packet is not received under the defined measurement conditions. A sufficiently delayed packet may be classified as lost by a test's deadline. Use matching unique packet or probe identifiers to avoid counting duplicate responses as distinct successes.

```text
Observed loss percentage = (N_sent − N_received_unique) / N_sent × 100
```

This expression assumes a matching population, a defined receive deadline and N_sent > 0. For zero sent probes the percentage is undefined, not 0%. A received count greater than the sent count suggests duplicates or inconsistent accounting, not negative physical packet loss.

### 7.1 Worked loss example

100 probes are sent and 97 unique corresponding replies arrive before the measurement deadline.

1. Unanswered probes = 100 − 97 = 3.
2. Unanswered fraction = 3 / 100 = 0.03.
3. Observed unanswered percentage = 0.03 × 100 = 3%.

If these are ICMP echo requests, this is observed echo-exchange loss, not a measurement of forward-path packet loss alone. A request or reply may be lost, rate-limited or delayed. If they are identified one-way test datagrams, using a defined receiver deadline and correct accounting gives a one-way sample loss statistic.

A sample of 3 ping requests with one unanswered gives approximately 33.33% unanswered for that sample. It is not enough to estimate a stable loss probability for a large network. Similarly 0 losses in 3 samples does not establish zero long-term loss. No replies because raw sockets were denied is not 100% network packet loss: the tool could not execute the measurement at all.

### 7.2 Retransmission counts are not packet-loss percentages

Suppose one TCP socket's reported cumulative retransmissions increase from 5 to 9 between two snapshots. Delta = 4 reported retransmitted segments over that interval, subject to version-specific semantics and the same connection identity. Even if 200 outbound segments are reported in the interval, `4 / 200 × 100 = 2%` is only a particular retransmission-to-segment ratio under those counter definitions. It is not a verified 2% network loss rate. The denominator may include ACKs and retransmissions, segment boundaries may change, and a single original sequence range can be retried multiple times. Use matched test packets for packet-loss estimates; use TCP counters for transport recovery evidence.

Likewise, interface `RX dropped` counters, application message loss and tcpdump capture drops are different populations. Record which device, direction, namespace, counter definition, time window and unit each value refers to. A host-wide total cannot establish that a particular connection suffered a particular loss.

## 8. Bandwidth, throughput and application goodput

These quantities answer three different questions. In network engineering, bandwidth often means capacity in bits per second, although in signal processing the term may refer to a frequency range. Here we use the network-capacity meaning.

| Quantity | Question | Example (illustrative) |
|---|---|---|
| Link capacity | What maximum bit rate can a link carry under specified conditions? | 1 Gbit/s Ethernet link rate. |
| Path bottleneck capacity | Which link or constrained resource limits the path? | 100 Mbit/s segment along a faster path. |
| Available capacity | What portion is currently usable given competing traffic and policy? | Variable and not inferred solely from interface speed. |
| Achieved throughput | How much specified-layer data was transferred per elapsed interval? | 70 Mbit/s of measured transport data. |
| Application goodput | How much unique useful application payload was successfully delivered per elapsed interval? | 60 Mbit/s of validated artifact bytes. |

When reporting throughput, specify layer, measurement endpoints, direction, inclusion/exclusion of headers and retransmissions, and time window. Two tools may legitimately report different values because they count different bytes or intervals. A TCP transfer tool may count application-generated test bytes, a NIC counter may count link-level bytes, and a file-transfer tool may count completed file bytes. A measured rate is not automatically the physical maximum or a guarantee for future workloads.

```text
Illustrative byte accounting over the SAME interval and direction:
  100 Mbit/s link capacity
      80 Mbit/s measured transmitted traffic (specified wire accounting)
          60 Mbit/s unique useful verified application data
```

The remaining traffic may include headers, repeated transmissions and other specified overhead. The example numbers are invented and are not a universal efficiency ratio. If compression is involved, the logical uncompressed application data rate can exceed the network byte rate; define useful-byte accounting before comparing them.

A 1 Gbit/s link does not imply that a single TCP flow or file download will achieve 1 Gbit/s. Path bottlenecks, competing traffic, transport windows, packet overhead, retransmissions, CPU encryption/compression, storage and the receiving application's pace can all limit achieved rate. The slowest component may be outside the network.

## 9. Units and transfer-time calculations

### 9.1 Keep rate and size units explicit

| Unit | Exact meaning |
|---|---:|
| 1 B | 8 bits |
| 1 kbit/s | 1,000 bit/s |
| 1 Mbit/s | 1,000,000 bit/s |
| 1 Gbit/s | 1,000,000,000 bit/s |
| 1 MB | 1,000,000 B |
| 1 GB | 1,000,000,000 B |
| 1 KiB | 1,024 B |
| 1 MiB | 1,048,576 B |
| 1 GiB | 1,073,741,824 B |

Lowercase `b` means bits and uppercase `B` means bytes in these conventions. Some utilities use ambiguous labels; consult documentation and record exact units. Convert before comparing. Convert milliseconds to seconds by dividing by 1,000.

### 9.2 Core formulas

```text
rate_bit_per_second = 8 × transferred_bytes / elapsed_seconds
rate_Mbit_per_second = rate_bit_per_second / 1,000,000
rate_MB_per_second = rate_bit_per_second / 8 / 1,000,000
ideal_seconds = 8 × file_bytes / assumed_useful_bit_per_second
```

The last formula estimates time when the assumed useful payload rate remains constant. If you substitute link capacity rather than application goodput, it gives an optimistic theoretical lower bound under the assumed path and no compression. It is not an operational promise. Setup time, verification and storage can increase elapsed completion time. If useful throughput varies, use actual measured completed bytes and elapsed time or an explicitly justified model. A zero useful rate cannot provide a finite transfer time.

### 9.3 Worked example A — converting a network rate

80 Mbit/s = 80,000,000 bit/s. Divide by 8 = 10,000,000 B/s. Divide by 1,000,000 = 10 MB/s (approximately 9.54 MiB/s). This is a unit conversion of a rate, not a guarantee of application goodput.

### 9.4 Worked example B — ideal transfer duration

A decimal 100 MB artifact has 100,000,000 bytes, or 800,000,000 bits. At an assumed useful rate of 40,000,000 bit/s:

```text
800,000,000 bits / 40,000,000 bit/s = 20 seconds
```

If 40 Mbit/s instead describes raw link capacity, the 20 seconds is an idealized bound; actual useful throughput is generally lower. If the actual validated payload rate is 32 Mbit/s, the estimated transfer phase lasts 25 seconds instead. Add any separate integrity-check and connection setup time if they are not already in the measured interval.

### 9.5 Worked example C — achieved throughput

Suppose 125,000,000 bytes of defined test payload were transferred over 10 seconds. Convert to 1,000,000,000 bits; divide by 10 s = 100,000,000 bit/s = 100 Mbit/s. If the byte count is unique validated application data, the same calculation represents goodput for that interval. If the byte count is interface traffic, it represents that interface's counted rate rather than verified file delivery.

### 9.6 Worked example D — binary file size

A file of 256 MiB contains 256 × 1,048,576 = 268,435,456 bytes. At an assumed useful rate of 80 Mbit/s:

```text
268,435,456 × 8 = 2,147,483,648 bits
2,147,483,648 / 80,000,000 = 26.8435456 seconds
```

A learner who incorrectly treats 256 MiB as 256 MB obtains 25.6 s. The difference is a unit error, not network overhead. Record the exact bytes from the source artifact inventory for a real transfer, rather than guessing from a rounded file-manager display.

### 9.7 Worked example E — goodput and planning

A synthetic 100 MB artifact is copied in 25 s and independently verified after an additional 5 s. Transfer-phase goodput = 800 Mbit / 25 s = 32 Mbit/s. Complete-workflow goodput = 800 Mbit / 30 s ≈ 26.67 Mbit/s. Both are valid when their interval boundaries are stated. For delivery planning, the second number may be more relevant because unverified data cannot be accepted as completed work. For transport diagnosis, keep transfer-phase timing separate from verification.

## 10. Bandwidth-delay product and TCP window constraints

Imagine a conveyor belt carrying parcels. A short belt can be filled with a few parcels; a long belt requires many parcels in transit to use the full rate. TCP similarly needs enough outstanding data to keep a high-capacity, long-RTT path busy. Waiting for each small group to be acknowledged before sending another can leave the path underutilized.

For TCP throughput reasoning, calculate an RTT-based bandwidth-delay product (BDP):

```text
BDP_bits = assumed bottleneck capacity (bit/s) × RTT (s)
BDP_bytes = BDP_bits / 8
```

This is an idealized amount of in-flight data associated with using the assumed rate over a round trip. The generic physical one-way link BDP may instead use one-way delay; state which convention you use. For TCP window reasoning here use RTT.

**Worked example:** 100 Mbit/s bottleneck, RTT 40 ms = 0.04 s. BDP = 100,000,000 × 0.04 = 4,000,000 bits. Divide by 8 = 500,000 bytes = 500 kB decimal ≈ 488.28 KiB. This does not mean set a Linux buffer to exactly 500 kB. Protocol overhead, window scaling, buffering, kernel autotuning, traffic sharing, varying RTT, and the congestion algorithm affect actual behavior.

A simple upper-envelope model for a continuous flow with effective in-flight window W bytes and RTT T seconds is:

```text
window-limited useful rate ≈ W × 8 / T bit/s
ideal rate ceiling ≈ min(path capacity, W × 8 / T)
```

Assume a 100 Mbit/s bottleneck, 40 ms RTT and an effective in-flight data limit of 65,536 bytes. The window-based rate is 65,536 × 8 / 0.04 = 13,107,200 bit/s ≈ 13.11 Mbit/s. The simplified ceiling is about 13.11 Mbit/s, not 100 Mbit/s. With an effective window of 500,000 bytes, the simplified window-based ceiling reaches 100 Mbit/s. These are idealized bounds, not predictions of actual TCP throughput, not recommendations to change settings. This model assumes steady data supply, stable RTT and adequate ACK feedback; it omits loss recovery and other constraints.

TCP's congestion window can start small and grow as the sender obtains feedback, with slow start and congestion avoidance behavior depending on the algorithm. A brief request may finish before a steady-state transfer rate is reached. A long-lived transfer can be affected by sustained bottlenecks or recovery events. Do not compare a short HTTP request's `speed_download` directly with a sustained throughput benchmark as though they represent identical workloads.

## 11. How network conditions affect engineering workloads

| Workload | Dominant concern may be | Why |
|---|---|---|
| Interactive SSH command | RTT and delay variation | Small requests and human interaction often wait on feedback rather than fill the path. |
| Dataset or model artifact transfer | Sustained goodput, recovery, storage | Large byte volume and integrity checks determine completion time. |
| AI API request | Setup, first-byte delay, server work, tail response time | Small network payloads can still wait for model inference or service queues. |
| Streaming inference/voice | Interarrival timing, application buffering, delay | A usable stream needs timely delivery; network or generation stalls can cause pauses. |
| Distributed training awareness | Collective communication latency and bandwidth | Workers may wait for data or synchronization; actual collective benchmarking is later curriculum. |

Loss can reduce goodput in two ways: retransmitted data consumes capacity and recovery can delay delivery or change sending rate. A lost segment may delay later ordered stream bytes even when those later bytes have arrived (transport-level head-of-line waiting). Congestion can grow queues and elevate RTT before drops occur. A slow receiving process can constrain flow without congestion. Therefore high RTT, low throughput and loss can co-occur, but no one metric uniquely identifies another.

For a request that takes 1.2 s, the improvement from reducing network RTT by 5 ms may be small if the dominant cost is application compute. Conversely a pipeline with many serial request/response round trips may suffer even if each individual delay is small. For 20 sequential round trips each with an assumed RTT of 50 ms, the idealized accumulated waiting contribution is 20 × 0.05 = 1 s, before other work. This is not a universal protocol request count. Parallelism, reuse and application architecture affect timing; those designs belong to later disciplines.

## 12. Measurement methodology and safe lab admission

Before measuring, define the engineering question. Are you estimating an artifact delivery deadline, examining an interactive delay, or investigating transport recovery? Choose a measurement that can answer that question and document its limits.

Use the following minimal laboratory plan. All active tests are restricted to owned, explicitly authorized local fixtures or private isolated virtual machines. No public endpoints, shared internet, real API credentials, customer workloads, packet interception or production benchmarks are needed. Do not escalate privileges to work around a blocked command.

| Item | Requirement |
|---|---|
| Environment | Tier A: authorized Linux VM or restricted local lab, ordinary user, own loopback test process. Tier B private peer measurement only if separately admitted. |
| Scope | Exact endpoint, port and namespace; verify ownership before collecting socket data. |
| Traffic | One local connection, 13 synthetic bytes for the socket fixture; optional single small HTTP request; at most three local echo probes per run. No load or impairment tests. |
| Duration | Fixture hard deadline 45 s (2 s kill grace); hold 15 s; at most two snapshots of the held socket. Curl maximum 5 s, optional ping bounded by count and external deadline. |
| Storage | New private directory, minimal evidence, no confidential data or full raw captures. |
| Recovery | Stop only your own fixture via Ctrl-C or bounded termination; confirm listener gone; no persistent changes. |

Use a dedicated Bash shell. These are read-only preparation steps, apart from creating a new private workspace. If a tool is missing, record that and use the conceptual fallback. Do not install packages or change capabilities on a shared host just to satisfy a lesson.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-perf-lab.XXXXXXXX") && cd "$LAB_DIR"
printf 'workspace=%s\n' "$PWD"
command -v ss ip curl python3 timeout
ss -V
uname -r
ip -br addr show dev lo
ip route get 127.0.0.1
```

Stop if workspace creation or `cd` fails; verify you are inside the new directory before writing any file. `command -v` checks executable availability, not privileges or behavior. Record only approved relevant version/environment details. `ss` is normally observational, but access to other users' socket information or namespaces may be restricted. Use no elevated permissions here.

For repeatability, hold constant the test object, source and destination, address family, direction, connection reuse, timeouts, software versions, interval definition and other relevant conditions. Record clock context in UTC for correlation. Use elapsed monotonic timing where possible for duration; wall-clock corrections can distort duration calculations. For one-way comparisons across hosts, clock synchronization uncertainty must be accounted for. A short local run is not representative of an Internet or production path.

## 13. Guided practical A — inspect an owned established TCP connection

### 13.1 Purpose

A tiny HTTP request may close before you can inspect it. This fixture creates both ends of one TCP connection in the same authorized network namespace, sends a fixed 13-byte payload, verifies the received bytes, and holds the connection for 15 seconds. It intentionally does not create loss or congestion. Python is only a supplied demonstration harness; understanding its syntax is not a prerequisite.

```text
Ordinary user, same isolated Linux VM and namespace
  client socket (ephemeral port C) <-- TCP loopback --> accepted server socket (port S)
  one fixed payload, verified by receiver
                         |
                     ss -tin
                filter source or destination S
```

**Terminal A:** in the fresh lab workspace, save the following as `held_tcp.py`. Do not overwrite existing files. The bind address is fixed to loopback; the operating system selects a free port. There are no external connections or shell commands in the fixture.

```python
import socket
import time

PAYLOAD = b"id,value\n1,5\n"

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as listener:
    listener.bind(("127.0.0.1", 0))
    listener.listen(1)
    listener.settimeout(3)
    port = listener.getsockname()[1]
    with socket.create_connection(("127.0.0.1", port), timeout=3) as client:
        with listener.accept()[0] as server:
            server.settimeout(3)
            client.sendall(PAYLOAD)
            received = bytearray()
            while len(received) < len(PAYLOAD):
                chunk = server.recv(len(PAYLOAD) - len(received))
                if not chunk:
                    raise RuntimeError("Unexpected end of stream")
                received.extend(chunk)
            if received != PAYLOAD:
                raise RuntimeError("Payload mismatch")
            print(f"SERVER_PORT={port} CLIENT_PORT={client.getsockname()[1]} "
                  f"VERIFIED_BYTES={len(received)}", flush=True)
            time.sleep(15)
print("Fixture closed", flush=True)
```

```bash
timeout -k 2s 45s python3 held_tcp.py
rc=$?
printf 'fixture_exit=%s\n' "$rc"
```

The fixture prints both ports only after validating the received bytes. Example (illustrative, values differ in your run): `SERVER_PORT=41017 CLIENT_PORT=49120 VERIFIED_BYTES=13`. The two `with` scopes close the sockets on normal exit or Python exceptions. `timeout` adds a process lifetime bound; exit 124 normally means timeout, not network loss. An interrupted run may have a different exit status. Do not restart repeatedly if an unexpected problem occurs.

**Terminal B:** prepare this terminal in advance. Use the printed actual server port, not the example. The `read` below accepts the number interactively; the validation rejects empty or nonnumeric input and numbers outside the port range. Only enter the port belonging to your fixture.

```bash
read -r -p 'Actual fixture SERVER_PORT: ' PORT
if [[ $PORT =~ ^[0-9]{1,5}$ ]] && (( 10#$PORT >= 1 && 10#$PORT <= 65535 )); then
    PORT=$((10#$PORT))
    date -u +'%Y-%m-%dT%H:%M:%SZ'
    ss -4 -tin state established "( src 127.0.0.1 and dst 127.0.0.1 and ( sport = :$PORT or dport = :$PORT ) )"
    rc=$?
    printf 'ss_exit=%s\n' "$rc"
else
    printf 'Invalid port; stop\n' >&2
fi
```

`-4` selects IPv4, `-t` selects TCP, `-i` requests internal TCP information, and `-n` avoids converting addresses/ports to names. `state established` selects established sockets. Some `ss` versions omit the State column when a single state is explicitly selected; a matching row without the word ESTAB is not evidence that the connection is unestablished. The quoted filter selects loopback endpoints with the fixture's server port as source or destination. `sport` and `dport` are evaluated from each local socket's perspective. Because both endpoints are in the same namespace, two rows can appear for the same connection; do not count them as two independent end-to-end flows. To select only the server-side row, use the same filter with just `sport = :$PORT`. If time permits, take one additional timestamped snapshot with the same filter before the fixture ends. The socket may close before a snapshot; distinguish empty output from a command failure, and repeat the fixture once if authorized.

Check `ss_exit` immediately. Zero means the command completed successfully; it does not guarantee matching rows. No `sudo`, no socket termination options and no broad socket enumeration are required. If the filter is unsupported, consult installed `man ss`; do not substitute an unrestricted dump on a shared system.

### 13.2 Reading representative socket information

The following is an abbreviated **synthetic** excerpt from a hypothetical private peer connection; it is not the output of the loopback fixture and its values must not be treated as actual observations.

```text
0 0 192.168.56.10:49120 192.168.56.20:8080
    cubic rto:240 rtt:40/5 mss:1448 cwnd:10 bytes_acked:14500 retrans:0/2
```

| Field | Interpretation and limit |
|---|---|
| State filter / ESTAB (if displayed) | Transport connection is established. A single-state filter may suppress the state column. Does not prove application correctness. |
| Recv-Q / Send-Q | For established TCP, pending received bytes awaiting reading and queued/unacknowledged send data as reported by the tool. These are snapshots, not wire-rate measurements. |
| Local / peer endpoint | Address and port, relative to the inspected socket. Match both endpoints and protocol. |
| cubic | Example congestion algorithm name; your kernel may report a different algorithm or omit the name. |
| rto:240 | Example retransmission timeout in milliseconds under the documented iproute2 convention. Confirm local rendering and units if they differ; do not interpret an unfamiliar fractional value by guesswork. This is not an application timeout. |
| rtt:40/5 | Approximate smoothed TCP RTT 40 ms and RTT variation estimate 5 ms; not the last ping RTT or application jitter. |
| mss:1448 | Example maximum segment size in bytes. Loopback can report much larger values. Not IP MTU or actual size of every segment. |
| cwnd:10 | Example congestion window in segments in common Linux reporting. Approximate bytes = 10 × 1448 = 14,480, subject to implementation and actual segment sizing. Not necessarily actual bytes in flight. |
| bytes_acked:14500 | Cumulative acknowledged-byte counter; check semantics and connection age before computing differences. Not a checksum or proof of file delivery. |
| retrans:0/2 | In common iproute2 versions, a current/outstanding retransmission count and a cumulative count. Confirm installed implementation; missing field can mean zero or unavailable. Not a physical loss percentage. |

Other possible fields include `segs_out`, `segs_in`, `bytes_received`, `unacked`, `delivery_rate`, `pacing_rate`, `send` and `snd_wnd`. Some are estimates, internal states or cumulative counters, not observed application throughput. Their availability and exact definitions depend on kernel and iproute2 version. For example, the `send` rate in common implementations can be derived from congestion-window and RTT information; it is not necessarily the measured rate of user data. A large loopback estimate reflects the particular kernel model and short path, not physical link capacity.

If you compare counters, use the same local endpoint/peer endpoint, socket identity if available, namespace, direction and interval. A reopened connection can reset counters even when the same server port is used. If a count decreases, do not automatically report negative retransmissions; consider socket replacement, counter rollover or incompatible samples. An empty result after the connection closes does not mean the counter value is zero.

### 13.3 Independently verify and clean up

Check Terminal A for `VERIFIED_BYTES=13`, the completion marker and exit status. This verifies the fixture's small application-level byte transfer, not a link benchmark. When it has exited, use the verified port value in Terminal B and confirm its listener is gone:

```bash
ss -4 -ltn "( src 127.0.0.1 and sport = :$PORT )"
```

A header-only result is expected after normal completion, assuming no new unrelated listener has reused the port. If any entry appears, confirm ownership; do not kill an unknown process. The fixture's listener stays open during the 15-second hold; TIME-WAIT entries may remain temporarily after closure and are not a failure to close the listener. Record elapsed/snapshot times, the actual fields, fixture result, limitations and cleanup. Keep only redacted evidence and your own source file in the private workspace. Stop a running fixture with Ctrl-C in Terminal A if needed; do not use a global process termination command.

**Success criteria:** one actual established connection observed, correct direction interpretation, exact payload verification, documented counter availability, bounded lifetime and confirmed cleanup. Zero retransmissions on loopback is a plausible observation, not proof of zero loss on another path. A missing field or missed snapshot is a limitation, not a fabricated zero measurement.

## 14. Guided practical B — compare ICMP and HTTP timing

### 14.1 Optional bounded ping

Only on an authorized local lab, if iputils ping is installed and permitted:

```bash
timeout -k 2s 6s ping -c 3 -W 1 127.0.0.1
rc=$?
printf 'ping_exit=%s\n' "$rc"
```

`-c 3` bounds probe count, `-W 1` sets the response timeout according to iputils behavior, and the outer timeout bounds the run. Verify flags on other implementations. In iputils, exit 0 means the success condition is met, 1 generally means no replies (or insufficient replies under a specified deadline), 2 indicates another error; timeout can return 124. Do not treat privilege errors as loss measurements. If permitted, record sent/received counts, reported RTTs, min/mean/max/mdev and units; independently compute observed unanswered percentage. Three probes are only a short demonstration. Do not target external hosts or try to alter raw-socket privileges.

### 14.2 Optional bounded HTTP timing using a supplied local mock

Use a new private directory within your workspace. This small standard-library fixture handles one request on a dynamically chosen loopback port, returns exactly the known 13-byte artifact for `/artifact`, and exits. It is not a production server and is not exposed to untrusted clients. The intentional 200 ms pause demonstrates application-side delay without changing any network configuration. No real AI inference occurs.

**Terminal A:** save as `timed_mock.py` in the fresh directory.

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import time

BODY = b"id,value\n1,5\n"

class Handler(BaseHTTPRequestHandler):
    def setup(self):
        self.request.settimeout(3)
        super().setup()

    def do_GET(self):
        if self.path != "/artifact":
            self.send_error(404)
            return
        time.sleep(0.2)  # Deliberate application-side wait, not network delay.
        self.send_response(200)
        self.send_header("Content-Type", "text/csv")
        self.send_header("Content-Length", str(len(BODY)))
        self.end_headers()
        self.wfile.write(BODY)

    def log_message(self, *args):
        pass

with HTTPServer(("127.0.0.1", 0), Handler) as server:
    server.timeout = 15
    print(server.server_port, flush=True)
    server.handle_request()
```

```bash
timeout -k 2s 25s python3 timed_mock.py
```

The printed port confirms that the HTTPServer constructor has bound and begun listening. In Terminal B, move into the same approved directory and use the actual printed port. Create a new run directory if files with the following names already exist. Do not use this request against external endpoints. `--noproxy '*'` is limited to this explicitly authorized loopback fixture; it is not permission to bypass corporate proxy policy. `-q` as the first curl option suppresses user curl configuration, so unexpected proxy/redirect/credential options are less likely to influence this controlled test.

```bash
read -r -p 'Actual mock port: ' HTTP_PORT
if [[ $HTTP_PORT =~ ^[0-9]{1,5}$ ]] && (( 10#$HTTP_PORT >= 1 && 10#$HTTP_PORT <= 65535 )); then
    HTTP_PORT=$((10#$HTTP_PORT))
    if [[ -e expected.csv || -L expected.csv || -e received.part || -L received.part ]]; then
        printf 'Use a fresh private directory; stop\n' >&2
    else
        printf 'id,value\n1,5\n' > expected.csv
        metrics=$(curl -q --noproxy '*' -sS --connect-timeout 2 --max-time 5 \
            --output received.part \
            --write-out '%{http_code} %{time_namelookup} %{time_connect} %{time_starttransfer} %{time_total} %{size_download} %{speed_download}' \
            "http://127.0.0.1:$HTTP_PORT/artifact")
        curl_rc=$?
        read -r code lookup connect first total bytes speed <<< "$metrics"
        printf 'curl_exit=%s http=%s lookup_s=%s connect_s=%s first_s=%s total_s=%s bytes=%s speed_Bps=%s\n' \
            "$curl_rc" "$code" "$lookup" "$connect" "$first" "$total" "$bytes" "$speed"
        if [[ $curl_rc -eq 0 && $code == 200 && $bytes == 13 ]] && cmp -s expected.csv received.part; then
            printf 'Exact fixture payload verified\n'
        else
            printf 'Request or integrity check failed; do not report a successful transfer\n' >&2
        fi
    fi
else
    printf 'Invalid port; stop\n' >&2
fi
```

This interactive teaching block reports its checks in text; its final shell status is not a reliable automated acceptance result. Use the recorded curl status and the explicit validation result, not the status of the final `printf`. A later automation exercise should return an explicit failure code on every failed validation. The response body is staged in `received.part`; compare it with independently created expected bytes. `cmp -s` exits 0 for equality, 1 for difference and greater than 1 for an error on GNU cmp. Curl status 0 is not alone sufficient because HTTP errors may still return 0 without fail options; require exact HTTP 200 and body equality here. On failure retain only permitted minimal evidence, do not publish the partial file, stop the fixture and investigate before retrying. No credentials are passed or logged. The one-request server exits after the request or its accept deadline; verify listener disappearance with `ss -4 -ltn "sport = :$HTTP_PORT"` after confirming the port belongs to the fixture. Remove only your own lab artifacts if retention is not required, using reviewed exact paths.

### 14.3 Interpret cumulative curl metrics

| Field | Meaning in this controlled direct HTTP test |
|---|---|
| `time_namelookup` | Elapsed seconds through name-resolution phase; numeric loopback address requires no ordinary external DNS lookup. |
| `time_connect` | Elapsed seconds from start until transport connection established. |
| `time_starttransfer` | Elapsed seconds from start until first response byte is about to be transferred to curl; includes prior stages and server response preparation. |
| `time_total` | Elapsed total operation time. |
| `size_download` | Downloaded body bytes as reported by curl for this simple uncompressed test. |
| `speed_download` | Curl's average download speed in bytes per second; not the physical link speed. |

Values are cumulative, not separate stage durations to sum. Illustrative timing: `connect=0.001 s`, `first=0.202 s`, `total=0.203 s`. The interval after connect until first byte is 0.201 s, and after first byte until completion is 0.001 s. The first interval includes more than server processing alone; the fixture's explicit 0.2 s wait is known because you supplied it. In a real service that difference cannot uniquely establish inference latency. If the 13 verified bytes arrive in 0.203 s total, end-to-end useful rate = 13 × 8 / 0.203 ≈ 512.32 bit/s. That tiny request rate is not a measurement of the network's available capacity. It includes application waiting. Do not generate large traffic to fix this comparison.

If ping is allowed and returns a short RTT while curl takes about 200 ms, the results are consistent with an application-side delay. If ping is blocked, record that the comparison lacks ICMP evidence. Even if both are slow, more evidence would be needed. This fixture demonstrates delay separation, not an injected network condition. It does not measure packet-loss or force TCP retransmission.

## 15. Guided fallback — compare two synthetic performance runs

The following values are invented for reasoning only. No network impairment or sustained traffic test has been executed to produce them. Both hypothetical runs use the same 100 MB artifact, same endpoints and direction, same 100 Mbit/s nominal bottleneck, same fresh single TCP connection, same payload integrity check and same measurement definitions. The short ICMP probes are separate from the artifact transfer. The TCP counters are illustrative and belong to their respective connection intervals. The HTTP timing comes from a separate small health request, not the artifact transfer. Assume the same authorized environment and no known changes to service behavior; that assumption must be verified in real work.

| Metric | Run A | Run B |
|---|---:|---:|
| Artifact bytes verified | 100,000,000 | 100,000,000 |
| Transfer duration (excluding later verification) | 20 s | 40 s |
| Observed ping replies / sent (hypothetical) | 3/3 | 2/3 |
| Illustrative TCP RTT estimate at sample | 20 ms | 60 ms |
| Cumulative retransmission counter at start → end | 0 → 2 | 0 → 14 |
| HTTP connect time | 0.021 s | 0.061 s |
| HTTP first-byte time | 0.121 s | 0.161 s |
| HTTP total time | 0.123 s | 0.164 s |

### 15.1 Calculate before interpreting

Run A goodput = 800 Mbit / 20 s = 40 Mbit/s. Run B = 800 / 40 = 20 Mbit/s. Rate reduction = (40 − 20) / 40 × 100 = 50%. Transfer duration increased by (40 − 20) / 20 × 100 = 100%. Distinguish the different denominators.

Run A observed unanswered echo percentage = 0%. Run B = (3 − 2) / 3 × 100 ≈ 33.33%, a tiny ICMP sample, not long-term packet loss. Retransmission deltas are 2 and 14; they are not counts of distinct lost packets. RTT estimate increased by 40 ms. In the same idealized TCP BDP model, 100 Mbit/s × 0.020 s = 2 Mbit = 250,000 B for A; for B, 100 Mbit/s × 0.060 s = 6 Mbit = 750,000 B. These are theoretical amounts, not actual windows or tuning instructions.

HTTP first-byte minus connect time is 0.100 s in both examples; the observed difference in first-byte time is consistent with a longer connection stage, but other changes could still compensate for one another. The artifact and health-request metrics cannot be causally tied without time alignment and workload evidence.

### 15.2 Competing hypotheses and next evidence

| Hypothesis | Why consistent with the observations | What would help discriminate it |
|---|---|---|
| Shared path queueing and occasional drops | RTT increased, goodput fell, and recovery events increased. | Same-direction approved endpoint metrics and interval-aligned interface/queue evidence; later bounded throughput test, not a saturation test now. |
| Endpoint processing or receiver limitation plus independent ICMP behavior | Endpoint scheduling or slow receiver reads can reduce goodput; ICMP rate-limiting or delayed feedback could affect other metrics. | Receiver queue/window observations, process/resource measurements and service timing; revisit system-performance module. |
| Changed path, encapsulation or observation conditions | Different path or environment can affect RTT and capacity. | Compare approved route/interface and namespace inventory, versions, connection identity and test definitions. |

None of these is confirmed by the table alone. Report the observed degradation, plausible alternatives, scope of evidence and next authorized test. Do not label Run B a verified congestion incident or a 33% network-loss condition. Do not increase buffers, disable firewalls or change routing to make numbers improve.

### 15.3 Baseline versus measurement quality

A baseline is a documented reference under specified conditions, not a universal target. A fair comparison requires the same metric and interval definitions. For a live baseline, repeat a small number of approved bounded trials (the later iperf3 lesson provides the controlled traffic rate and duration). Record all valid runs, not only the fastest. Note invalid attempts and why they were excluded, such as missing permissions, an incorrect endpoint or a failed integrity check. Distinguish warm and cold connections; note virtualization, background load, CPU, storage, congestion algorithm, address family and proxy behavior where relevant. Never generalize loopback measurements to a cloud path.

## 16. Troubleshooting and safe operational decisions

Use a diagnostic ladder rather than a list of random commands.

```text
Define the symptom and affected metric
  -> verify scope, endpoint, route and listener
  -> check application correctness and timing boundaries
  -> inspect owned TCP socket and compare matched snapshots
  -> check bounded ICMP/path observations only if authorized
  -> use narrow packet evidence only if justified and permitted
  -> compare with endpoint resources and known baseline
  -> test competing hypotheses / escalate / verify result
```

| Symptom | Possible explanations | Safe next step |
|---|---|---|
| High HTTP response time, low TCP RTT | Service queue, inference, storage, TLS/setup or response buffering. | Compare timing stages, server-side permitted logs and known mock behavior. |
| High RTT with few retransmissions | Distance, queueing, path change, delayed ACK or endpoint scheduling. | Compare matched baseline and route; avoid declaring congestion solely from delay. |
| Increased retransmissions with stable ping | TCP-specific flow conditions, ACK delay/reordering, or different ICMP treatment. | Observe correct socket direction and interval; use authorized narrow capture only if justified. |
| Low goodput with a small receive window | Receiver consumption or buffering constraints. | Compare receiver application and queue evidence; do not prescribe buffer changes. |
| Low goodput with good RTT and large windows | Application limited, storage/CPU, competing traffic, policy rate limit. | Verify useful-byte accounting and workload; later profile resources and test path. |
| Empty `ss` output | Short-lived connection, wrong port, wrong namespace or no matching state. | Verify fixture and exact endpoint, retry once if approved. |
| `ping` permission error | Raw/ping socket access restricted. | Record blocked measurement; use synthetic data or approved VM, no privilege workaround. |
| App reports success but checksum differs | Data/version/path mismatch or application error. | Fail the transfer acceptance; investigate integrity independently. |

Where lesson 30's tcpdump is available, a narrowly filtered, time- and count-limited capture of owned synthetic traffic can supplement socket evidence. Use its admission, privacy and cleanup requirements: the capture may include payload even with a short snaplen. Do not repeat captures continuously or enable captures on other interfaces. Check offload effects and capture drops before interpreting apparent retransmission lines. If the capture is missing a segment, that can be a capture limitation, not necessarily a missing network packet. Do not compare a host-wide `ip -s link` counter to one flow without understanding scope and concurrent activity. The current lesson requires no packet capture or privileged network modification.

If evidence cannot differentiate network from compute/storage limitations, state that explicitly. Escalate to the appropriate lab owner or service operator with a minimal evidence summary. Any later authorized remediation must have a baseline, bounded change, rollback and independent post-change verification. For a failed transfer, preserve the original verified artifact and follow the previous resume/integrity procedure; never blindly retry an operation with uncertain effects.

## 17. Compatibility and engineering trade-offs

Native Linux and a full Linux VM provide the most direct setting for Linux socket diagnostics. A loopback path has no ordinary physical Ethernet link, so its performance cannot establish NIC or external network capacity. VM virtual switches, host scheduling and resource contention can add variability. WSL2 can use NAT or mirrored networking with Windows/Hyper-V policy and host integration; do not assume a guest's loopback represents a dedicated physical server. Containers can have different network namespaces and capabilities; `ss` observes sockets in the current namespace, not all host sockets by default. A rootless container may block ping or expose limited kernel telemetry. Do not use privileged mode to bypass restrictions. A cloud VM can have provider-specific bandwidth and packet-rate limits, billing and external policy; no cloud account is required here.

Use version-aware commands and record `ss -V`, kernel release and tool help. `ss` is part of iproute2; the package name may be `iproute2` on Debian/Ubuntu and `iproute` on Fedora/RHEL. `ping` implementation and flags vary. GNU `timeout` options differ from some minimal environments; verify `-k` before use. Python 3 is an optional supplied fixture dependency, not a programming requirement. If the host lacks the required tools, use paper exercises and an instructor-approved VM later. Do not change security controls or install conflicting packages to satisfy a demonstration.

The engineering trade-off is between measurement fidelity and operational cost. More samples may reveal variability, but active probes and captures consume resources and can disturb the measurement. Small bounded observations are appropriate for diagnosis; sustained benchmarks are appropriate only under agreed budgets and topology. Per-flow telemetry is more specific than interface totals but may disappear when a flow closes. Packet evidence adds detail but increases data-handling cost and privacy risk. Application goodput is closer to delivery outcomes, but cannot alone identify the limiting layer. Select the least invasive measurement that can discriminate the hypothesis. Use evidence before optimization.

## 18. Independent exercises — attempt before requesting solutions

These activities deliberately omit complete solutions. Work the numerical and conceptual tasks on paper first; execute the practical tasks only within the admitted environment. Do not use live production traffic, paid APIs or network impairments.

1. Draw a TCP byte stream with segments 3000:3500, 3500:4000 and 4000:4500. The middle range is delayed while the last arrives. Predict cumulative ACKs and explain the effect of selective acknowledgment and eventual gap recovery. Name two reasons why a later retransmission might be spurious.
2. Convert 250 Mbit/s to MB/s and MiB/s. Calculate ideal transfer duration for a 512 MiB file at that assumed useful rate. State how real workflow duration could differ.
3. An approved synthetic transfer moves 72,000,000 verified bytes in 12 seconds; integrity verification takes another 3 seconds. Calculate transfer-phase and complete-workflow goodput in Mbit/s. Explain which metric a delivery deadline should use.
4. Calculate observed unanswered echo percentage for 20 sent probes and 18 unique replies. Explain why a duplicate reply should not change the number of unique successful exchanges and why ICMP loss is not automatically one-way TCP packet loss.
5. For RTT samples 18, 22, 18 and 30 ms, calculate min, max, mean, range and mean absolute successive difference. Label the estimator and explain why it is not necessarily an iperf3 jitter measurement.
6. A 200 Mbit/s assumed bottleneck has RTT 25 ms. Compute RTT-based BDP in bits, bytes and KiB. Estimate the simplified rate ceiling for an effective 128 KiB outstanding-data limit. Explain at least three reasons actual throughput may differ; do not change any kernel setting.
7. A hypothetical same-connection retransmission counter changes from 3 to 11 while another segment counter changes from 1000 to 1400. Compute both deltas. Discuss the limits of any ratio and name an appropriate independent packet-loss measurement definition.
8. In an admitted lab independently run the held-socket fixture with a fresh directory and record both endpoints. Obtain one or two filtered snapshots, interpret the available fields, verify exact payload and cleanup. If fields are missing or execution is blocked, write a precise limitation and mark the practical requirement pending.
9. Independently run the one-request HTTP fixture and optional bounded ping if permitted. Compare timing stage boundaries and verified body. Explain why the fixed application delay is not a network delay measurement. In a paper-only variant, use clearly labeled example data instead of inventing results.
10. A private inference endpoint has higher time to first byte, unchanged TCP RTT, unchanged retransmission count and correct JSON. Propose two competing non-network explanations and two authorized tests. Identify evidence that would change your hypothesis.
11. A teammate claims a 1 Gbit/s interface and zero ping loss guarantee a 1 Gbit/s dataset transfer. Write a concise technical rebuttal and a proposed measurement plan with units, direction, baseline, useful-byte verification, limits and cleanup.
12. Write a short incident note for the synthetic Run A/B comparison in §15. Separate observed (simulated) values, calculations, assumptions, possible causes, missing evidence and next safe action. Do not present a hypothesis as confirmed.

## 19. Evidence record and mastery gate

Create a private record for each actual or simulated run. Never mix expected output with actual output. Do not retain unrelated addresses, account names, real customer data, tokens or packet payloads. Keep raw capture files out of public evidence; this lesson does not require them.

```text
Run ID / UTC / authorization / exact scope:
Status: actual | illustrative | theoretical calculation | pending
OS / kernel / tool versions / namespace / address family:
Endpoint tuple(s) / direction / connection identity:
Purpose, baseline, duration definition and traffic cap:
Expected observation and actual exit status:
Actual sent/received or unique payload byte counts (if applicable):
TCP snapshot times and available fields / counter definitions:
RTT samples or estimate / variation estimator and units:
HTTP phase timing / integrity verification:
Calculated rate or loss / denominator / assumptions:
Interpretation / at least two competing hypotheses:
Independent corroboration / measurement limitations:
Fixture termination / listener check / cleanup:
Practical gate status / next safe test or escalation:
```

Proposed lesson acceptance gate (not an original numerical grading requirement):

- Explain TCP byte sequence and cumulative acknowledgment behavior, retransmission inference, receiver flow control and network congestion control without conflating them.
- Independently reproduce all core roadmap calculations: 100 MB at 40 Mbit/s; 125,000,000 bytes in 10 seconds; 80 Mbit/s in MB/s; 100 sent/97 received; mean and range of 10/12/14 ms; 100 Mbit/s with 40 ms RTT BDP. Also correctly solve a new binary-size example and explain why a theoretical result is not a measurement.
- Define bandwidth, throughput, goodput, RTT, one-way delay, variation estimator and packet-loss population; explain why an observed retransmission count and echo loss do not establish physical link loss.
- Complete one actual bounded held-socket observation in an authorized environment, verify the payload and cleanup, interpret reported RTT and retransmission fields or explicitly note their absence. Complete the HTTP timing comparison and record optional ping availability. A blocked capability requires a conceptual fallback plus pending practical evidence, not a fabricated pass.
- Compare two simulated runs correctly, identify at least two plausible competing hypotheses and specify safe corroborating tests without assuming a root cause. Record limitations, units, direction and interval. Independently attempt the exercises and remediate gaps before the downstream practical assessment.

Do not require an actual nonzero retransmission counter, induced loss, packet capture or sustained network benchmark to finish this conceptual lesson. Those capabilities are tested only in later authorized labs. Merely reading the content does not demonstrate practical mastery. If the environment lacks an approved fixture or socket inspection, complete the numerical and diagnostic reasoning work and mark the associated live gate pending.

## 20. Next learning steps

Next study [32 — iperf3 bandwidth testing on authorized lab hosts](32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md). That lesson introduces bounded client/server throughput measurements, TCP/UDP results and reverse-direction testing. Then study lesson 33 on network namespaces and container networking. Apply the evidence model in [Lab 08 — Controlled network latency and packet capture lab](../Labs/08-controlled-network-latency-and-packet-capture-lab.md), and reuse layered reasoning in [Project 03 — AI API connectivity and remote service diagnostics runbook](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md). These future files may not yet be available. The next Linux performance-monitoring module expands resource measurement and bottleneck diagnosis; later engineering disciplines own production capacity planning, advanced TCP tuning, distributed model communication and inference optimization.

**Core takeaway:** Measure the right quantity, define its scope and units, compare matched observations, and verify useful application outcomes. TCP recovery, network delay and throughput are related, but none alone proves a particular root cause. Safe evidence-driven diagnosis comes before optimization.
