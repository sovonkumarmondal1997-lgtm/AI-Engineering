# 14 — Latency, Bandwidth, Throughput, Packet Loss and Timeouts

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `14-latency-bandwidth-throughput-packet-loss-and-timeouts.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** Why can an application take several seconds to respond even when the network connection advertises a high speed, and how can we investigate the delay without confusing a symptom with its cause?

**Study method:** Predict → calculate → draw → observe → interpret → correct. Maintain entry L14 in `learning-notes.md`. All numerical scenarios, diagrams and sample diagnostic records in this lesson are synthetic (S). Label your own measured evidence O (observed), conclusions inferred from evidence I, and unavailable measurements U. Do not record expected output as observed. Only section 12 permits a bounded local practical demonstration. No load testing, network configuration changes, public probes, packet capture, new software or paid services are required.

## 1. Learning objectives and prerequisite readiness

By the end, independently:

- Explain latency, one-way delay, round-trip time (RTT), bandwidth, throughput, goodput, packet loss, delay variation and timeouts.
- Identify propagation, serialization, processing and queueing delay in a network path.
- Convert bits, bytes, decimal and binary storage units, seconds and milliseconds consistently.
- Calculate ideal transfer times and achieved rates, including the roadmap's required examples.
- Explain why a nominal link rate does not determine application performance and why RTT is not necessarily twice one-way delay.
- Interpret cumulative curl time fields and distinguish observed timing from inferred network or server delay.
- Explain how loss, retransmissions, competing traffic and feedback can affect throughput without inferring loss from delay alone.
- Distinguish connection timeouts, transfer limits, idle/read timeouts and end-to-end deadlines.
- Investigate performance using bounded measurements and cautious hypotheses, without changing the network.
- Relate performance metrics to model downloads, data pipelines, distributed services and AI inference.

### 1.1 Prerequisites

| Earlier learning | What to recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Eight bits form one byte; decimal and binary prefixes differ. |
| Module 05 — Memory foundations | Buffers hold data temporarily; full buffers constrain progress. |
| Module 06 — Storage foundations | Reading and writing data can have independent rate and delay limits. |
| Lesson 04 | Layers, encapsulation, headers, payloads and packet boundaries. |
| Lesson 10 | TCP reliability, retransmission, ordered streams and UDP datagrams. |
| Lesson 12 | HTTP requests, status codes and application-level outcomes. |
| Lesson 13 | HTTPS, TLS setup, encryption endpoints and connection reuse. |
| Lessons 07, 09 and 11 (refresher) | Routing, DNS, listeners and endpoints help locate a failing stage. |

Readiness gate: explain the difference between an IP packet and application data, calculate how many bits are in 1,000 bytes, and distinguish an HTTP 404 response from failure to connect. If you cannot, revisit the relevant lesson before continuing. No programming skill is needed.

## 2. The performance problem: different questions, different metrics

Imagine a workstation downloading a machine learning model. Its Ethernet interface advertises 1 Gbit/s, but the file takes much longer than file size divided by that rate. At the same time, a small API call feels slow even though it transfers only a few kilobytes. Neither observation is contradictory.

A nominal connection rate describes a capability of a link under a specified definition. A file transfer measures delivered data during an interval. A request measures time from a starting event to a finishing event. A single number cannot answer all three questions.

| Metric | Question answered | Typical units |
|---|---|---|
| Latency / delay | How long does a specified event or delivery take? | s, ms, µs |
| RTT | How long does a probe-and-response round trip take? | ms |
| Bandwidth / capacity | How much data can a link or path carry per unit time at a defined layer? | bit/s, Mbit/s, Gbit/s |
| Throughput | How much data actually crosses a defined measurement boundary per unit time? | bit/s, byte/s |
| Goodput | How much useful application data is delivered per unit time? | byte/s, Mbit/s |
| Packet loss | What fraction of sent test packets fail to arrive as defined within the measurement window? | fraction, % |
| Jitter / delay variation | How much does delivery delay vary between observations? | ms |
| Timeout | What waiting limit has a component imposed? | s, ms |

Bandwidth is also used in radio engineering to describe a range of frequencies in hertz. In this lesson we use the common networking rate sense, not radio spectrum width. Capacity, throughput and goodput require a declared layer, direction, measurement interval and data-counting method. Do not compare a physical signaling rate directly with application payload rate as if both count the same bytes.

### 2.1 Analogy: a road and a delivery service

A road can carry many vehicles per minute (capacity). A vehicle takes time to reach its destination (delay). The number actually arriving each minute is achieved throughput. The amount of useful cargo delivered is comparable to goodput. A vehicle that fails to arrive before a stated observation limit resembles a lost probe. This analogy is useful, but packets are not cars: packet scheduling, transmission, retransmission and endpoint processing follow specific mechanisms.

### 2.2 A complete request has more than network travel time

```text
Client application
  | prepare request / wait for local scheduling
  | resolve hostname (if needed)
  | establish transport and TLS (if needed)
  v
Network path: links, intermediate queues, routers
  v
Server or intermediary: admission, queue, processing, response creation
  |
  v
Network return path + client receive / decode / render
  v
Useful application result
```

Different requests may reuse connections, resolve names from cache, pass through proxies, or stream responses before processing is complete. The diagram is a conceptual dependency chain, not a claim that all phases are always sequential or separately measurable. Application end-to-end latency can include work outside the network stack.

## 3. Measurement units — the foundation for correct calculations

### 3.1 Bits and bytes

A bit is a binary digit. A byte contains eight bits. Network capacity is commonly quoted in bits per second, while file sizes and download tools commonly count bytes. Capitalization matters: `b` usually denotes bit and `B` denotes byte. Prefer explicit units such as Mbit/s and MB/s rather than ambiguous abbreviations.

| Quantity | Exact meaning |
|---|---:|
| 1 byte | 8 bits |
| 1 kbit | 1,000 bits |
| 1 Mbit | 1,000,000 bits |
| 1 Gbit | 1,000,000,000 bits |
| 1 kB | 1,000 bytes |
| 1 MB | 1,000,000 bytes |
| 1 GB | 1,000,000,000 bytes |
| 1 KiB | 1,024 bytes |
| 1 MiB | 1,048,576 bytes |
| 1 GiB | 1,073,741,824 bytes |

For a rate measured in decimal units:

- Mbit/s = MB/s × 8.
- MB/s = Mbit/s ÷ 8.
- A nominal 100 Mbit/s corresponds to 12.5 MB/s of raw counted bits if every bit were available to the data being counted. It is not a promise of 12.5 MB/s file downloads.

For binary file sizes, convert bytes first. Do not assume 1 MiB equals 1 MB.

### 3.2 Time units

| Unit | Relationship |
|---|---:|
| 1 s | 1,000 ms |
| 1 ms | 1,000 µs |
| 1 µs | 1,000 ns |
| 1 ms | 0.001 s |

A common mistake is dividing bytes by milliseconds and labeling the result bytes per second without multiplying by 1,000.

**Example:** 750 ms = 750 ÷ 1,000 = 0.75 s. If 15 MB is transferred during that interval, the average payload rate is 15 ÷ 0.75 = 20 MB/s = 160 Mbit/s. The arithmetic does not establish whether the bytes crossed a physical network or came from a cache.

### 3.3 A repeatable calculation procedure

1. Identify what is being counted (file bytes, IP bytes, frame bytes or useful payload).
2. Convert the numerator to bits or bytes explicitly.
3. Convert the denominator to seconds.
4. Perform the calculation and write the unit beside the result.
5. Check the result by reversing the calculation.
6. Record assumptions: ideal or measured, layer, direction, interval, and whether setup time is included.

## 4. Latency — how long communication takes

Latency is a time interval between defined events. In everyday engineering the term may refer to one-way packet delay, round-trip probe delay or an entire application request. Always state which one.

### 4.1 Propagation delay

Once a signal begins traveling through a medium, it takes time to cover the distance. This delay depends on the physical path length and signal propagation speed, not directly on the number of bytes in the packet.

```text
First bit leaves A  ----------------------------------> first bit arrives B
                   distance d; propagation speed v
                   propagation delay = d / v
```

For a simplified optical fiber path, assume speed 200,000 km/s (approximately 2 × 10^8 m/s). A path of 1,000 km has an ideal one-way propagation delay of 1,000 / 200,000 = 0.005 s = 5 ms. Real fiber routes can be longer than geographic straight-line distance, and equipment adds delay. This is an illustrative speed, not a measured path.

### 4.2 Transmission (serialization) delay

A transmitter must put all the bits of a counted unit onto a link. At a constant link rate R bit/s, transmitting L bits takes:

```text
d_serialization = L / R
```

For 1,500 bytes counted at the specified link boundary, L = 12,000 bits. At 100 Mbit/s, serialization takes 12,000 / 100,000,000 = 0.00012 s = 0.12 ms. At 10 Mbit/s it takes 1.2 ms. These values exclude any bits or gaps not included in L. If 1,500 bytes denotes an IP packet instead of a complete link-level transmission, extra framing must be counted separately for an exact wire-time calculation.

```text
Time --> (conceptual, not to scale)
Sender:    first bit ---------------- last bit
             |<--- serialization --->|
Receiver:             first bit ---------------- last bit
           Each bit arrives after its own propagation interval.
```

On one idle link with fixed rate and propagation speed, the interval from beginning transmission to reception of the last bit is serialization plus propagation. For a train of packets over multiple links, transmissions can overlap. Do not multiply the entire file's serialization time by the number of hops to estimate a pipelined transfer.

### 4.3 Processing delay

Devices and hosts need time to interpret incoming data, verify relevant fields, choose the next hop, update protocol state or hand data to software. Processing may depend on hardware, software, packet size, policy and system load. Application processing (for example, running a model) is a separate contribution to request latency; it is not identical to router processing delay.

### 4.4 Queueing delay

When packets or work arrive faster than the next resource can serve them, they may wait in a buffer or queue. Queueing varies over time. Buffers can absorb bursts but can also increase delay; a finite queue may drop arriving packets when full. Packet drops can have other causes as well.

```text
Arriving packets --> [ P4 ][ P3 ][ P2 ] --> [ P1 being serialized ] --> link
                         waiting queue            service
```

Suppose 5 complete 1,000-byte packets are ahead of a new packet at a 10 Mbit/s output. Under a simplified first-in-first-out model, with no additional work ahead and assuming transmission starts now, waiting time is 5 × 8,000 / 10,000,000 = 0.004 s = 4 ms. The new packet's own serialization (0.8 ms if the same size) is separate. An already partially transmitted packet or different scheduling changes the calculation.

### 4.5 Putting the components together

For one packet in a simplified store-and-forward path:

```text
One-way packet delay ≈ sum of propagation, serialization,
                      queueing and processing contributions
```

In a specific example, suppose total propagation is 5 ms, serialization 0.12 ms, processing 0.30 ms, queueing 4 ms. The total is 9.42 ms. This is a modeled sum, not a measurement. For a multi-hop path, count relevant contributions at each hop; account for overlap where appropriate. DNS, TCP/TLS setup and server computation may add additional time to an application request, not to this one packet's modeled delay.

| Factor | Main influence | Common engineering question |
|---|---|---|
| Propagation | Distance and medium | Is compute geographically close to the caller? |
| Serialization | Data length and link rate | Is the payload unnecessarily large? |
| Processing | Work at each device or host | Is the endpoint overloaded or doing expensive work? |
| Queueing | Demand, scheduling and service rate | Is delay rising under load? |

## 5. One-way delay, round-trip time and variation

### 5.1 One-way delay and RTT

One-way delay measures delivery from a defined event at a sender to a defined reception event at a receiver. Direct measurement across hosts needs compatible measurement boundaries and sufficiently synchronized clocks (or other suitable measurement techniques). RTT measures the interval from sending a probe to receiving the corresponding response at the same measuring endpoint; it generally includes responder turnaround time according to the method.

```text
Client A                          Responder B
  | ----- forward path 12 ms -----> |
  |                                 | turnaround 1 ms
  | <---- reverse path 17 ms ------ |
  | RTT = 12 + 1 + 17 = 30 ms       |
```

Dividing 30 ms by 2 gives 15 ms, which is neither the forward nor reverse delay in this example. Path length, queueing, capacity and routing can differ by direction. Even symmetric routes do not guarantee symmetric delay. The RTT/2 shortcut is only an approximation under explicit symmetry and negligible-turnaround assumptions.

A ping typically sends ICMP Echo requests and measures received Echo replies. A ping RTT of **30 ms does not mean an HTTP response takes 30 ms**. HTTP may require name resolution, transport setup, TLS, request transmission, server work and body transfer. ICMP and application traffic can also receive different treatment. A successful echo reply does not prove a TCP port is listening; a missing echo reply does not prove the web service is unavailable.

### 5.2 Delay variation (often called jitter)

Network delays can fluctuate. Different standards and applications define jitter or packet delay variation differently. In this lesson use the simple sample range as a descriptive statistic, not as a standardized IPDV or RTP jitter metric.

| Synthetic probe | RTT |
|---|---:|
| 1 | 20 ms |
| 2 | 22 ms |
| 3 | 21 ms |
| 4 | 80 ms |
| 5 | 27 ms |

- Mean = (20 + 22 + 21 + 80 + 27) / 5 = 34 ms.
- Sorted values = 20, 21, 22, 27, 80; median = 22 ms.
- Observed range = 80 − 20 = 60 ms.

The mean hides the fact that most samples were close to 20 ms and one was much higher. The range describes this sample only. It does not identify whether the variation came from the forward path, reverse path, local scheduling or the responder. Five samples are not a defensible production percentile estimate.

Voice and interactive streaming care about variation because irregular arrival can interrupt smooth playback. A playback buffer can absorb some variation at the cost of extra delay. For a batch model download, completion rate may matter more than individual packet delay variation. Both matter for interactive AI applications with streaming outputs.

## 6. Bandwidth, path capacity and throughput

### 6.1 Capacity is a potential rate, not an achieved rate

A path may cross several links with different capacities. At a chosen layer and direction, under a simplified unshared steady-state model, the slowest link is an upper bound on sustained end-to-end data rate.

```text
Client -- 1,000 Mbit/s -- Router -- 100 Mbit/s -- Router -- 500 Mbit/s -- Service
                                      ^
                              nominal bottleneck
```

The ideal path-rate bound is min(1,000, 100, 500) = 100 Mbit/s. A real flow could achieve much less because other traffic consumes capacity, headers use bits, congestion control limits the sending rate, or endpoint CPU/storage/application behavior limits production or consumption of data. A nominal slowest link is not necessarily the current performance bottleneck. For example, a disk delivering only 4 MB/s can constrain an otherwise fast download.

### 6.2 Throughput is measured over a defined interval

```text
Average throughput = counted data delivered / elapsed time
```

Suppose a measurement at an IP receiving interface counts 8,000,000 bits of relevant received packets in 2 s. Its average observed IP receive rate is 4 Mbit/s. If another tool measures only file content, its number may differ legitimately. Document whether retransmitted bytes, headers, duplicates or unrelated traffic are included. A rate reported by an OS interface counter is not necessarily the rate of a single application.

For a continuous transfer, startup, buffering and completion can affect short measurement intervals. A one-second average may differ from a one-minute average, even for the same connection. Use identical start and end definitions when comparing results.

### 6.3 Goodput counts useful data

Goodput describes useful delivered payload under a stated definition, commonly application bytes received successfully divided by time. It excludes repeated copies of the same useful bytes and lower-layer overhead under that definition. If compression is used, distinguish transmitted compressed bytes from useful decompressed bytes; comparing those rates without labeling them is misleading.

Synthetic example over 4 s at an explicitly defined link counting boundary:

| Counted item | Bytes |
|---|---:|
| Unique useful application content delivered | 3,000,000 |
| Duplicate/retransmitted content counted on the link | 300,000 |
| Other protocol overhead counted on that same link | 200,000 |
| Total link bytes counted | 3,500,000 |

- Counted link throughput = 3.5 MB / 4 s = 0.875 MB/s = 7 Mbit/s.
- Application goodput = 3 MB / 4 s = 0.75 MB/s = 6 Mbit/s.
- Useful fraction of counted bytes = 3 / 3.5 × 100 ≈ 85.71%.

The counts are deliberately simplified, non-overlapping categories over the same interval/direction. Actual wire accounting requires an appropriate measurement method. Do not assume curl reports the total bytes transmitted by the NIC.

### 6.4 Bandwidth and latency are independent dimensions

A high-rate long-distance path may have greater propagation delay than a slower nearby path. A 1 MB transfer with negligible setup would ideally serialize in 8 ms at 1 Gbit/s or 800 ms at 10 Mbit/s. A 100 ms round-trip startup delay can dominate very small transfers even on the faster link. Conversely, sustained rate can dominate long bulk transfers. Connection reuse may reduce repeated startup overhead but does not raise the physical link rate.

**Optional intuition — data in flight:** At 100 Mbit/s and 40 ms RTT, rate × RTT = 4,000,000 bits = 500,000 bytes (0.5 MB). This is the bandwidth-delay product for these assumptions, useful for reasoning about how much data may need to be outstanding to keep a path busy. It is not a recommended buffer size or guaranteed TCP window. Lesson 17 explains the distinct receiver and congestion windows.

## 7. Worked transfer-rate and delay calculations

### Example 1 — Required ideal transfer calculation

**Problem:** Transfer a 10 MB decimal file over an ideal 100 Mbit/s link. Ignore overhead, startup, queueing and endpoint limitations. What is the minimum serialization time attributable to those file bits at that rate?

1. 10 MB = 10,000,000 bytes.
2. Bits = 10,000,000 × 8 = 80,000,000 bits = 80 Mbit.
3. Time = 80 Mbit / 100 Mbit/s = **0.8 s**.
4. Check: 100 × 0.8 = 80 Mbit.

This is an ideal lower bound under the stated uncompressed transfer and counted-bit assumptions, not a predicted wall-clock duration. If content is compressed, cached or generated locally, the original file size is not necessarily the number of transmitted bits.

### Example 2 — Required measured rate calculation

**Problem:** 3 MB of useful file content is received in 2 s. What average application rate was achieved?

1. 3 MB / 2 s = 1.5 MB/s.
2. Convert to bits: 1.5 × 8 = **12 Mbit/s**.
3. If the nominal path limit is 100 Mbit/s, the numeric ratio is 12/100 = 12%. This is payload rate divided by nominal capacity, not a measured physical link utilization percentage.

### Example 3 — Binary file size versus decimal link rate

**Problem:** A 5 MiB file crosses an ideal 20 Mbit/s link, without overhead or compression.

1. 5 × 1,048,576 = 5,242,880 bytes.
2. × 8 = 41,943,040 bits.
3. ÷ 20,000,000 bit/s = **2.097152 s**.

For 5 MB decimal, the corresponding ideal time is 2 s. The difference is caused by the file-size definition, not by a network fault.

### Example 4 — Required mastery calculation

**Problem:** 5 MB of useful content arrives in 0.5 s.

- Rate = 5 / 0.5 = **10 MB/s**.
- In bits = 10 × 8 = **80 Mbit/s**.
- Check: 80 Mbit/s × 0.5 s = 40 Mbit = 5 MB.

### Example 5 — Estimate a model artifact transfer

A model artifact is 2 GB decimal. At a sustained measured file goodput of 40 MB/s, the estimated duration of the same-size payload at that constant rate is 2,000 MB / 40 MB/s = **50 s**. If there are an additional 3 seconds of setup not already included in the measured rate window, the simple estimate is 53 s. If the 40 MB/s metric already includes setup, do not add it again. Actual model readiness also may require decompression, checksum validation, deserialization, disk writes and device-memory loading; downloading the artifact is not the same as the model being ready to serve.

## 8. Packet loss, retransmission and congestion

### 8.1 What packet loss measures

A packet-loss metric depends on which packets are sent, what qualifies as their arrival, where they are measured and how long the observer waits. In a simple one-way experiment with uniquely identified packets and a stated receive window:

```text
Loss count = number sent − number of distinct sent packets received in time
Loss percentage = loss count / number sent × 100
```

This calculation assumes at least one packet was sent, that the measurement can match sent and received packets and that duplicates do not inflate the received count. If none were sent, loss percentage is undefined, not zero. A very late arrival may be classified as lost under the specified observation limit; this does not prove permanent disappearance. Round-trip probe loss is a different metric from one-way loss.

**Worked example:** 200 distinct test packets are sent; 194 arrive within the agreed window. Six are missing, so the measured sample loss is 6 / 200 × 100 = **3%**. If four duplicates are also received, the distinct arrival count is still 194. Do not count 198 as the successful packet count. This is synthetic data, not an instruction to send 200 probes.

### 8.2 Why packets may be lost

| Possible cause | Mechanism or context |
|---|---|
| Congestion and finite buffers | An overloaded output queue cannot hold or serve all arriving packets; a queue policy may drop some. |
| Link errors | Damage or interference can corrupt frames; integrity checks may cause discarded data. |
| Policy | A firewall or traffic-control rule may drop certain packets intentionally. |
| Path or equipment problems | A route change, unavailable interface or device failure can prevent delivery. |
| Endpoint constraints | A receiver may lack processing or buffer capacity at the relevant boundary. |
| Measurement limitations | A probe can arrive after the waiting limit, or the return response can be filtered. |

One missing reply is a symptom; it does not identify which link, device, direction or mechanism caused it. A successful TCP transfer does not prove all underlying packets arrived on their first attempt. A failed ping does not prove application traffic is lost in the same way.

### 8.3 How loss affects different transport protocols

Recall lesson 10: TCP tracks byte progress and can retransmit missing data. Receiving applications normally see the reconstructed ordered stream, or an eventual connection failure; they do not automatically see a missing network packet as a gap in the byte stream. Loss recovery can add waiting time and repeated transmission work. Congestion control may reduce the amount of data sent in response to loss or other congestion signals, depending on the algorithm and conditions. Do not assume every retransmission proves congestion: reordering, timing and other events can also affect recovery behavior.

```text
Sender                        Receiver (synthetic TCP trace)
  |---- data range A ----------->|
  |---- data range B --X         |  B does not arrive in this illustration
  |---- data range C ----------->|  C may be held pending missing B
  |<--- acknowledgment evidence--|
  |---- retransmitted B -------->|
  |<--- progress acknowledgment--|
                                  ordered bytes can advance
```

The figure omits exact acknowledgment behavior, loss-detection timers and sender-window state. Lesson 17 covers handshake and feedback mechanisms in more detail. TCP can recover many losses, but it cannot promise indefinite success or completion before an application deadline.

UDP does not itself retransmit missing datagrams or guarantee ordered delivery. An application or higher-layer protocol may implement loss recovery, forward error correction or a policy that accepts missing data. QUIC is an example of a reliable stream transport built over UDP. A time-sensitive application may prefer dropping obsolete media data to waiting for it. A model artifact downloader, by contrast, needs every required byte and an integrity check.

### 8.4 Queueing, load and feedback intuition

When the offered traffic exceeds the available service rate for a sustained interval, queued work grows until some constraint changes. In a very simple fluid model, if 15 Mbit/s arrives at a queue whose output serves 10 Mbit/s, the queue grows by 5 Mbit/s while that excess persists, provided the buffer has space and the arrival/service rates stay constant. After 0.2 s, it has accumulated 1 Mbit = 125,000 bytes of extra work. At 10 Mbit/s, that amount alone represents 100 ms of output service. This is a modeled queue, not a recommendation to generate congestion.

Larger queues can reduce some burst-related drops while increasing waiting time. Lower loss does not necessarily mean better interactive latency. A system can have very little measured loss and still perform poorly because of deep queues. Good engineering considers delay, throughput and loss together. TCP feedback, pacing and scheduling are revisited later; changing buffer sizes or congestion-control settings is outside this lesson.

## 9. Timeouts, deadlines and retry behavior

### 9.1 A timeout is a policy, not proof of a network fault

A timeout occurs when a defined waiting limit is reached without the required progress or completion. The connection might be working, but too slowly for the limit. The underlying operation may even continue after the client stops waiting. A deadline is an absolute completion boundary or a remaining end-to-end time budget. Different libraries use different names and semantics, so inspect the actual tool behavior rather than assuming a universal timeout definition.

| Limit type | What it generally bounds | Example interpretation |
|---|---|---|
| Name-resolution timeout | Waiting for a resolver or resolution attempt | No usable DNS answer received by the specified limit. |
| Connection timeout | Establishing a usable connection, as defined by the tool | May include DNS and security handshake, not just TCP. |
| Read/idle timeout | Waiting for response data or progress | Some libraries reset the timer when data arrives; others differ. |
| Total transfer timeout | Duration of the overall transfer operation | Setup and data transfer share the total limit. |
| Application deadline | Time budget for the useful business operation | May include queues, retries, decoding, and downstream calls. |

For curl, `--connect-timeout 3` bounds its connection phase, including applicable name resolution and TCP or QUIC/TLS handshakes. `--max-time 10` limits the transfer as a whole; the connection-phase limit does not grant 3 additional seconds on top of the 10-second total. A connection that succeeds quickly can still exceed the overall limit while waiting for the response or receiving the body. Neither option should be interpreted as a generic idle/read timeout.

### 9.2 Worked deadline budget

Suppose an application's end-to-end deadline is 2,000 ms. The first attempt consumes 600 ms, a planned pause consumes 200 ms, and post-processing needs 300 ms. In a sequential simplified budget, the time left for a possible second attempt is:

```text
2,000 − 600 − 200 − 300 = 900 ms
```

This arithmetic reserves a budget; it does not authorize a retry. Whether retrying is safe depends on the operation's semantics, remaining time and service policy. A POST may already have triggered a paid inference or created a job even if the client received no response. Recall lesson 12: a client timeout does not prove the server failed to process the request. Do not automatically duplicate a side-effecting action. Production cancellation, idempotency and bounded retry policies belong to later engineering modules.

### 9.3 Distinguish a timeout from an HTTP error

- A curl exit code 28 indicates a timeout in its operation. The error text, available timings and context help identify which phase was reached.
- Exit code 7 indicates a connection could not be established; it is not a universal proof of a missing listener.
- An HTTP 408 indicates that the responding server did not receive the complete request within its allowed waiting period; it is not identical to the local client reaching its timer.
- HTTP 504 is an HTTP gateway timeout response, indicating that a gateway or proxy did not receive a timely required upstream response. It does not locate the upstream cause by itself.
- Without `--fail`, a completely received HTTP 404 or 504 response can be associated with curl exit code 0. Conversely, an HTTP status can already have been received before a later transfer failure occurs.
- Curl's `http_code=000` is a tool representation when no HTTP response status was received; it is not an HTTP status sent by a server.

Separate the tool exit status, HTTP status and application outcome. Record all that is available. A successful HTTP transfer can still contain an unexpected business result. A partial file from a timed-out transfer is not a verified complete artifact.

## 10. Measuring request timing with curl

### 10.1 What is actually observed

Curl is an application-level transfer tool. Its timing fields are measured from the start of the operation and describe events visible to curl, not each intermediate router or a remote server's internal processing timeline. For a single fresh direct HTTPS transfer over TCP with no redirects, cache interference or proxy, the following fields provide a useful simplified view:

| Field | Cumulative event time (seconds) |
|---|---|
| `time_namelookup` | Name resolution completed. |
| `time_connect` | TCP connection to the remote host or proxy completed (in the TCP scenario). |
| `time_appconnect` | Applicable secure handshake completed, such as TLS. |
| `time_pretransfer` | Transfer is about to begin after relevant protocol-specific setup. |
| `time_starttransfer` | First response byte received; includes earlier phases and waiting for response. |
| `time_total` | Full operation duration. |
| `size_download` | Response body bytes downloaded, excluding response headers. |
| `speed_download` | Average download speed reported by curl in bytes per second; not the link's physical rate. |
| `http_code` | Received HTTP response code, or no-code representation where appropriate. |

Not every phase exists for every transfer. Numeric loopback has no ordinary DNS lookup. Plain HTTP has no TLS handshake. A zero field may indicate an absent or unfinished phase, rounding, or a very fast operation. A connection reused from an earlier transfer may not have comparable setup timings. Proxies, redirects, cached results, parallel connection attempts, protocol versions and tool versions affect interpretation. A failed operation may report an incomplete set of milestones. Never blindly subtract a field with no meaningful completed event.

### 10.2 Worked cumulative timing trace (synthetic)

Assumptions: one fresh direct successful HTTPS request over TCP, no proxy, no redirect, no retries, complete small response. The following is not an observed network trace.

| Field | Cumulative value | In milliseconds |
|---|---:|---:|
| `time_namelookup` | 0.020 s | 20 ms |
| `time_connect` | 0.070 s | 70 ms |
| `time_appconnect` | 0.120 s | 120 ms |
| `time_pretransfer` | 0.125 s | 125 ms |
| `time_starttransfer` | 0.325 s | 325 ms |
| `time_total` | 0.425 s | 425 ms |
| `size_download` | 50,000 B | — |

```text
0      20       70       120 125               325        425 ms
| DNS  | connect | TLS    |   | request/response | remainder |
                             ^                  ^
                         pretransfer          first byte
```

Subtract adjacent *applicable* cumulative milestones under the stated assumptions:

| Interval | Calculation | Approximate duration |
|---|---|---:|
| Name resolution | 20 − 0 | 20 ms |
| Connection interval | 70 − 20 | 50 ms |
| TLS interval | 120 − 70 | 50 ms |
| Other preparation | 125 − 120 | 5 ms |
| Preparation-to-first-byte interval | 325 − 125 | 200 ms |
| First-byte-to-completion interval | 425 − 325 | 100 ms |
| Sum | 20 + 50 + 50 + 5 + 200 + 100 | 425 ms |

The 200 ms interval is **not pure server computation time**. It may include request transmission, propagation, response scheduling, queuing, service processing and intermediate components. First-byte arrival is not necessarily first body-byte arrival: response headers can precede the body. Similarly, the 100 ms interval includes whatever remains until completion, not exclusively transmission of payload. Server-side measurement is needed to establish server processing time with a defined boundary.

Using the whole-operation denominator, 50,000 / 0.425 ≈ 117,647 B/s = 0.117647 MB/s ≈ 0.941176 Mbit/s. This explicitly calculated payload-per-operation rate includes startup. Do not equate it with curl's reported `speed_download` unless the actual denominator and counting semantics match. Dividing by 0.100 s would produce 500,000 B/s, but assigning all 50,000 bytes to that interval requires extra assumptions about when the body was received. No physical link utilization is established by either calculation.

### 10.3 Comparing two requests responsibly

| Synthetic observation | Request A | Request B |
|---|---:|---:|
| Name lookup completed | 20 ms | 20 ms |
| Connection completed | 70 ms | 70 ms |
| TLS completed | 120 ms | 120 ms |
| Pretransfer | 125 ms | 125 ms |
| First response byte | 325 ms | 925 ms |
| Total | 425 ms | 1,025 ms |
| HTTP response | 200 | 200 |
| Downloaded body | 50,000 B | 50,000 B |

With the simplified assumptions of the previous example, B has an additional 600 ms before first byte while the final interval remains 100 ms. This directs attention toward the preparation-to-first-byte portion, not a proven server cause. Potential explanations include server queues, downstream dependencies, request transmission delays, network congestion or intermediary behavior. A suitable next investigation could compare approved service-side timing with client measurements or ask a service owner about queue and execution metrics. Do not infer packet loss solely from the slower result.

## 11. Evidence-based troubleshooting and engineering applications

### 11.1 A bounded diagnostic workflow

First define the reported symptom and measurement scope. A user who says “the Internet is slow” might mean long page startup, a slow file download, intermittent timeouts or unstable streaming. Each needs different evidence. Use the least-invasive observation first.

| Symptom | Plausible explanations (not verified causes) | Safe next step |
|---|---|---|
| High nominal interface rate, slow file download | Shared bottleneck, service rate limit, storage or CPU, overhead, retransmission | Check how the file rate was measured; compare an approved, similarly scoped result. |
| Fast ping but slow HTTP | DNS, setup, TLS, application work, response size, different traffic treatment | Compare cumulative request milestones; use service evidence if authorized. |
| Large name lookup interval | Resolver/cache behavior, local configuration, network path | Review existing authorized DNS evidence from lesson 09; do not change resolver. |
| Large connection interval | Endpoint reachability, path delay, proxy, transport setup | Inspect existing listener/route evidence and time fields; do not scan ports. |
| Large TLS interval | Security negotiation, network delay, endpoint work | Inspect sanitized verification outcome; never disable certificate checks. |
| Large first-byte wait | Server queue, compute, dependencies, intermediary, request path | Ask for matching service-side timings; do not conclude network failure. |
| Long completion after first byte | Large content, slow generation, client receive rate, path throughput | Compare payload sizes and explicit rate denominators. |
| Missing ICMP replies | Filtering, delay, responder behavior, actual loss | Treat as probe-specific; compare existing authorized application evidence. |
| Timeout | Deadline too short, slow progress, failed path, busy endpoint | Record limit, exit status, completed phases and application semantics. |

A diagnostic hypothesis is a possible explanation. A verified cause needs evidence that distinguishes it from credible alternatives. Do not change multiple settings to make a test “pass.” This lesson is about investigation, not network administration or performance tuning. Preserve the timestamp, environment, request type, tool version and relevant differences in each comparison.

### 11.2 Measurement quality

Compare like with like: same data count, same direction, same phase boundaries, same protocol and similar conditions. Record if the connection is new or reused, if a proxy is in use, if caching may be involved and if the endpoints or workload differ. If a measurement is unavailable, state that explicitly. An isolated loopback experiment measures local software and scheduling, not WAN capacity. Two or three safe samples demonstrate variability, not a statistically robust performance benchmark. A reported sample mean can hide outliers; report the sample size and individual values where practical. Later system-performance lessons address controlled experiments and stronger statistical reasoning.

### 11.3 Real-world engineering scenarios

| Engineering discipline | Why these metrics matter | Relevant trade-off |
|---|---|---|
| Data engineering | Dataset ingestion and file transfer windows | Compression may save transmitted bytes but consume CPU and add processing delay. |
| Backend/distributed systems | Remote service calls and dependency latency | Connection reuse and fewer round trips may improve small requests; failures and retries need clear budgets. |
| DevOps/SRE | Deployment time, user-facing latency and service health | A fast network alone does not imply healthy service processing; correlate observations. |
| MLOps | Model artifact download, validation, load and readiness | A fast download may be followed by slow disk reads or accelerator-memory loading. |
| Generative AI engineering | Time to first useful token and streamed output | First HTTP byte can be headers rather than a token; token rate is not network bit rate. |
| AI infrastructure | Traffic between services, workers and model-serving systems | Cross-region paths, shared capacity and endpoint bottlenecks can limit throughput; colocating compute and data can reduce some costs and delays. |

**AI inference example (synthetic):** a request has 120 ms of client-observed setup, first HTTP byte at 350 ms, first useful model token at 500 ms, and the final token at 1,500 ms. Time to first useful token is 500 ms under the specified start boundary, not 350 ms. If 20 additional tokens arrive after the first over the remaining 1 s, that explicitly defined post-first-token rate is 20 tokens/s. It does not describe network link capacity. A model may be limited by its own computation rather than the network. Without server evidence, client measurements cannot establish model compute time.

## 12. Guided practical activity — inspect and interpret bounded localhost timings

**Purpose:** calculate transfer rates and inspect cumulative curl timings for a small, known local response. This is a lesson-level activity, not the full later guided lab. The local server is a disposable fixture, not a production service or benchmark. No public test request is required.

### 12.1 Admission and preparation

Use only an authorized workstation and its own IPv4 loopback interface, in the same OS/network namespace for both server and client. Use an existing trusted Python 3 interpreter and curl executable. No administrator privileges, new installation, packet capture, public requests, firewall or proxy changes, traffic shaping, load testing, large files or background services. If tooling or policy does not permit the activity, use the synthetic table in section 12.5 and mark live observation U. Never bypass mandatory security or egress policy. The loopback-only curl proxy exclusion below is restricted to the local fixture; skip if not permitted.

Create a new empty private folder such as `net13-lesson14-fixture` using your existing file manager or editor. Create exactly one regular file `index.html` containing the ASCII text `network-lab-ok`. Do not add HTML, extra content, private data or symlinks. The marker is 14 bytes without a trailing newline; an editor may add a newline or encoding marker, so record the actual size rather than forcing the expected count. Do not serve your home directory, repository, downloads or unrelated files. Create a separate private notes folder outside the served directory for any outputs. Use a new output filename to avoid overwriting existing evidence.

Check existing tools and choose the matching environment:

| Task | Windows PowerShell | Linux | macOS |
|---|---|---|---|
| Current directory | `Get-Location` | `pwd` | `pwd` |
| Python version (choose installed command) | `py -3 --version` or `python --version` | `python3 --version` | `python3 --version` |
| curl version | `curl.exe --version` | `curl --version` | `curl --version` |
| Listener inspection | `netstat -ano -p tcp` | `ss -ltn` | `lsof -nP -iTCP:8765 -sTCP:LISTEN` |
| Optional loopback ICMP | `ping -n 2 127.0.0.1` | `ping -c 2 127.0.0.1` | `ping -c 2 127.0.0.1` |
| Last native exit status | `$LASTEXITCODE` | `echo $?` | `echo $?` |

These are read-only observations except for the temporary local server and creation of your own synthetic files. Check local help if versions or command availability differ. Do not publish full socket tables or unrelated host details. If your environment cannot verify that the port is free or the server is bound only to loopback, stop and mark live work pending. On macOS, lsof may show no listener and return nonzero when there is no match; interpret according to the installed tool rather than calling it a network failure. Do not stop another process occupying the port.

### 12.2 Start the local fixture

In terminal A, navigate to the verified empty synthetic folder containing only the marker file. Check your working directory. Inspect the TCP listener table for port 8765. If occupied, choose another authorized available high port, such as 8766, and change all subsequent commands and the macOS inspection filter consistently. If uncertainty remains, stop. The check is advisory; the bind can still fail.

Linux/macOS (if this Python executable is installed):

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Windows PowerShell (choose one installed Python command):

```powershell
py -3 -m http.server 8765 --bind 127.0.0.1
```

Or `python -m http.server 8765 --bind 127.0.0.1` if that is the installed interpreter. Keep it in the foreground so you can stop it with Ctrl+C. Do not allow a firewall exception or bind to a wildcard/LAN address. Stop your own process if the bind is unexpected, the directory is wrong, or permissions are unclear. In terminal B, inspect the actual listener and verify the address is `127.0.0.1` and the chosen port is listening. If you cannot verify it, stop the fixture and use the fallback. Do not contact a listener that is not yours.

### 12.3 Perform one small HTTP measurement

In terminal B, from the private notes directory (outside the served folder), run this single-line command with a new output filename. The first `--disable` option ignores personal curl configuration only for this reproducible same-host fixture. The `--noproxy '*'` option prevents the numeric local URL from being sent through a proxy; it is not permission to bypass organizational policy for any other target. If local policy does not permit either, skip. Use the existing curl binary, not a shell alias.

Linux/macOS:

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --silent --show-error --output local-body.txt --write-out 'status=%{http_code} bytes=%{size_download} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} pretransfer=%{time_pretransfer} first_byte=%{time_starttransfer} total=%{time_total} speed_Bps=%{speed_download}\n' http://127.0.0.1:8765/index.html
```

Windows PowerShell: use the identical command with `curl.exe` in place of `curl`. The quoted format uses curl's newline escape; the timing fields are in seconds, size in bytes and reported speed in bytes/s. Immediately record the native exit status before issuing another native command. Then inspect only your own downloaded marker file using your existing editor. Expected successful fixture result: HTTP 200, marker content matches, and exit status 0. No exact timing is expected. An HTTP success code alone does not verify marker content. If it fails, stop and record the actual result, including any partial file, rather than retrying repeatedly. If a tool option is unavailable, use the fallback.

If the first operation succeeds and an additional measurement is permitted, repeat the same single GET once with a different new output filename (e.g. `local-body-2.txt`). Do not use a loop or benchmark. No automatic retries. Optional: send the two bounded loopback ICMP probes from the table once, if permitted. Stop promptly if unexpected output or policy blocks the operation. Do not ping the gateway, public hosts or arbitrary addresses. The two GETs are enough to illustrate variation but not to estimate a reliable percentile or capacity.

### 12.4 Interpret and clean up

1. Write a prediction before execution: numeric loopback needs no ordinary DNS query, plain HTTP has no TLS phase, and local HTTP includes software processing. Predicted timing values are not observations.
2. For a successful transfer, convert total seconds to milliseconds. Calculate `size_download / time_total` in B/s if the total is positive and the size is known, then convert to Mbit/s. Mark undefined if rounded total is zero. Use the observed body size, not the assumed marker size. Label the result **payload per whole operation**, not bandwidth.
3. Compare applicable milestones. If a fresh direct HTTP connection succeeds, `time_starttransfer − time_pretransfer` approximates the waiting interval after preparation; it includes more than server computation. Do not subtract the absent TLS value to claim a TLS measurement.
4. Compare the optional ICMP RTT with the HTTP operation time, if both exist. Explain why a difference is expected. If only one GET is available, state that variation cannot be assessed from a single observation.
5. Stop your own foreground server with Ctrl+C. Verify the chosen listener is absent; remaining TIME_WAIT entries are not a listening service. If another process now owns the port, leave it alone. Do not probe the stopped port for this timing lesson. Preserve minimal redacted notes and remove only your own temporary synthetic files if you choose. Do not modify system configuration.

Record command, date/timezone, OS and tool version, expected result, actual status, exit code, body-match result, applicable times, calculated rate, evidence category and limitations. Use labels instead of real hostnames, addresses (except the designated loopback), MACs, account paths, credentials or unrelated process information. Do not copy complete logs to public notes. Record cleanup separately. A failed or blocked test is valid evidence of that limitation, not evidence that the intended experiment passed.

### 12.5 Synthetic fallback and worked interpretation

The table is supplied data for paper reasoning only (S), not an author-side or learner-side measurement.

| Field | Example A | Example B |
|---|---:|---:|
| HTTP status | 200 | 200 |
| Exit | 0 | 0 |
| Body bytes | 14 | 14 |
| Name lookup | 0.000 s | 0.000 s |
| Connect | 0.001 s | 0.001 s |
| TLS | 0.000 s | 0.000 s |
| Pretransfer | 0.002 s | 0.002 s |
| First byte | 0.007 s | 0.012 s |
| Total | 0.008 s | 0.014 s |

- A: 8 ms total, 14/0.008 = 1,750 B/s = 0.014 Mbit/s. Preparation-to-first-byte interval is 5 ms.
- B: 14 ms total, 14/0.014 = 1,000 B/s = 0.008 Mbit/s. Preparation-to-first-byte interval is 10 ms.
- The two samples differ by 6 ms in total. Local scheduling, response work and measurement noise could contribute; there is no evidence of physical-link congestion or packet loss. The small marker divided by total request time is not a throughput capacity test.

If live activity was unavailable, complete the calculations, diagram and interpretation using this table, and leave live observation and cleanup (not applicable if no fixture started) clearly labeled. Do not claim the live exercise was completed.

**Required journal evidence (L14):** two new rate/time calculations using explicit units; a delay diagram; one timing table with O or S labels; an explanation of what the measurements do and do not establish; a misconception correction; a safe next step; cleanup status where applicable.

## 13. Independent practice

Attempt all tasks without reading the solutions. All inputs are synthetic. No additional live network activity is required. State the unit, measurement boundary and assumptions for each answer.

### 13.1 Exercises

**Exercise 1 — Decimal units.** An uncompressed 24 MB file must cross a 60 Mbit/s link. Compute the ideal serialization time. If it actually arrives in 6 s, calculate its achieved whole-operation payload rate in MB/s and Mbit/s. Is the ratio of that payload rate to link capacity a measured link utilization?

**Exercise 2 — Binary units.** A 16 MiB model configuration archive arrives in 4 s. Find the total bytes, rate in MiB/s, decimal MB/s and Mbit/s. Explain why the MiB/s number differs from the MB/s number.

**Exercise 3 — Delay components.** A synthetic one-way packet has 6 ms propagation, 0.8 ms serialization, 0.2 ms processing and 3 ms queueing. The return packet takes 15 ms, and responder turnaround is 1 ms. Find the one-way sum and the round-trip interval. Does RTT/2 give the forward value?

**Exercise 4 — Loss and variation.** Of 250 distinct one-way test packets, 245 arrive within a specified waiting window; two additional copies duplicate already counted arrivals. Calculate loss percentage. In a separate synthetic ping sample, the successful RTT values are 10, 12, 15 and 39 ms. Find the mean and range. Can the two measurements identify the same failing link?

**Exercise 5 — Goodput.** During a 5 s observation, the selected link-level counter counts 6 MB, including 0.5 MB of duplicate content and 0.5 MB of protocol overhead. Assume the other 5 MB are unique useful application content delivered in the same interval. Calculate link throughput, application goodput (both in MB/s and Mbit/s), and useful fraction.

**Exercise 6 — Interpret cumulative time.** A fresh direct successful HTTPS/TCP request has the following times in seconds: name lookup 0.010, connect 0.060, TLS 0.110, pretransfer 0.115, first byte 0.415, total 0.615. The complete body is 120,000 bytes. Compute the successive intervals in ms, the whole-operation payload rate and the interval most worth further investigation. Explain why that interval is not necessarily server compute time.

**Exercise 7 — Deadlines and evidence.** An API has a 1,500 ms end-to-end deadline. An initial attempt consumes 700 ms and returns no response. A subsequent permitted pause would consume 100 ms and local final processing needs 200 ms. How much time remains for a second attempt? Does the absence of a response justify automatically retrying an inference-job POST? Separately explain the difference between a curl exit 28 with `http_code=000` and a received HTTP 504 response with exit 0.

**Exercise 8 — Diagnose a slow AI application.** A client reports successful 20 ms ping RTT, 1 Gbit/s nominal local interface rate, 200 ms to HTTP first byte and 1,100 ms until a complete response. It receives 45,000 body bytes. Identify three legitimate observations, calculate a whole-operation payload rate, name three plausible explanations for the delay, and state two claims that cannot be established from the evidence. Draw the distinction between first HTTP byte and first useful token for a streaming model. Propose one additional authorized evidence source that could help.

### 13.2 Solutions and reasoning

1. 24 MB = 192 Mbit. Ideal 192/60 = 3.2 s. Actual 24/6 = 4 MB/s = 32 Mbit/s. Payload/capacity ratio is 32/60 ≈ 53.33%; it is not measured link utilization because it excludes other traffic and overhead and may use a different scope.
2. 16 × 1,048,576 = 16,777,216 B. Rate = 4 MiB/s = 4,194,304 B/s = 4.194304 MB/s = 33.554432 Mbit/s. Decimal and binary unit denominators differ.
3. Forward = 6 + 0.8 + 0.2 + 3 = 10 ms. RTT = 10 + 1 + 15 = 26 ms. RTT/2 = 13 ms, not 10 ms. The paths and turnaround differ.
4. Missing = 250 − 245 = 5; loss = 2%. Duplicates do not reduce loss. Ping sample mean = (10 + 12 + 15 + 39)/4 = 19 ms; range = 39 − 10 = 29 ms. Those are separate sample metrics and cannot locate a common failing link without further evidence.
5. Link throughput = 6/5 = 1.2 MB/s = 9.6 Mbit/s. Goodput = 5/5 = 1 MB/s = 8 Mbit/s. Useful fraction = 5/6 × 100 ≈ 83.33%. Categories must be non-overlapping and counted over the same scope.
6. Name lookup 10 ms; connection 50 ms; TLS 50 ms; other preparation 5 ms; pretransfer to first byte 300 ms; remainder 200 ms. Sum = 615 ms. Whole-operation rate = 120,000/0.615 ≈ 195,122 B/s ≈ 1.561 Mbit/s. The 300 ms waiting interval is largest; it includes request and response travel, scheduling and intermediaries as well as service work, so a server-only diagnosis is unsupported.
7. Remaining budget = 1,500 − 700 − 100 − 200 = 500 ms. Retry safety is a separate question; a job may already exist or be billable. Use service-supported reconciliation/idempotency and an appropriate policy, not an automatic duplicate. Exit 28 with no HTTP status indicates a local operation timed out before a status was obtained; HTTP 504 with exit 0 means a gateway reported a timeout and the HTTP transfer itself completed successfully under normal curl behavior. Neither establishes the specific root cause.
8. Examples of observations: probe-specific 20 ms RTT, 200 ms first-byte time, 1,100 ms total, body count 45,000 B. The local interface rate is a reported capability, not measured path capacity. Rate = 45,000/1.1 ≈ 40,909 B/s ≈ 0.327 Mbit/s. Possible explanations: incremental model generation, server queue, intermediary buffering, receiver processing or path congestion. Cannot conclude that the network is losing packets or that the 900 ms after first byte is pure server computation. In streaming, headers may be received before token data; measure first useful token independently. Ask for authorized service-side queue/execution timings correlated with the request, or use existing redacted service metrics. Do not generate additional live traffic to prove a theory.

## 14. Common misconceptions and corrections

| Misconception | Correct reasoning |
|---|---|
| A faster link always reduces RTT by the same factor. | Rate affects serialization; propagation, processing and queueing may dominate. |
| MB/s and Mbit/s are equivalent. | At the same decimal scale, multiply MB/s by eight to obtain Mbit/s. |
| MiB and MB are interchangeable. | MiB is 1,048,576 bytes; MB is 1,000,000 bytes. |
| A 100 Mbit/s link guarantees 12.5 MB/s downloads. | That is a raw ideal conversion; application rate depends on overhead, path and endpoints. |
| Bandwidth and throughput describe the same thing. | Capacity is a potential rate under a definition; throughput is a measured rate. |
| All received bytes are useful content. | Headers, duplicate data and other traffic may count in a lower-layer metric. |
| A high-speed local adapter proves a high-speed WAN path. | Other links, sharing and service constraints may limit the rate. |
| RTT is always twice one-way delay. | Directional delays and responder turnaround can differ. |
| Ping RTT equals HTTP request latency. | Different protocol, event boundaries and processing. |
| A failed ping proves the web server is down. | ICMP treatment and application availability can differ. |
| Any slow transfer proves packet loss. | Delay has many possible causes; measure loss separately. |
| Packet loss means a packet never arrives. | A specified measurement may classify late packets as lost. |
| TCP guarantees successful business operations. | Transport recovery and business correctness are different. |
| UDP is always faster than TCP. | Application requirements, network conditions and protocol behavior determine performance. |
| A larger queue always improves performance. | It can reduce some drops while increasing latency. |
| A timeout proves the network disconnected. | It indicates a waiting limit was reached, not a particular cause. |
| A timeout proves a POST had no effect. | The server may already have processed it. |
| Curl timing fields should be added. | Most phase times are cumulative; applicable differences describe intervals. |
| First-byte wait is pure model computation time. | It includes multiple client, network and service contributions. |
| Loopback transfer rate measures Ethernet or Wi-Fi capacity. | Loopback does not traverse those physical media. |
| One successful request proves sustained performance. | Small samples are not reliable capacity or production reliability tests. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes assessment

Answer the following before reading the cues. For a suggested self-check, award 0–2 points per question: 2 for a correct answer with units/assumptions or an accurate explanation and limitation, 1 for partly correct, 0 for missing or incorrect. A suggested readiness threshold is 20/24 with every critical misunderstanding corrected. This is lesson-level practice, not the official module project rubric.

1. Define latency, bandwidth, throughput and goodput, using one example to distinguish all four.
2. Name four delay components and explain which is most directly affected by packet size at a fixed link rate.
3. Calculate ideal time to serialize 12 MB over 48 Mbit/s, excluding overhead.
4. Convert 5 MB in 0.5 s into MB/s and Mbit/s. Verify by reversing the calculation.
5. Explain why 30 ms ping RTT is neither a guaranteed 15 ms one-way delay nor a 30 ms HTTP response time.
6. Calculate the sample loss when 96 of 100 distinct packets arrive within the waiting limit. Explain why the result does not locate the cause.
7. Explain one way loss can affect TCP throughput and why a slow request alone is insufficient evidence of loss.
8. Distinguish curl's connection timeout and whole-transfer timeout. With 3 s and 10 s configured, is the total 13 s?
9. For a fresh direct HTTPS request, `time_connect=0.060` and `time_appconnect=0.110`. What is the approximate TLS interval in ms? Why might the subtraction be invalid on a reused or failed connection?
10. Explain why a received HTTP 504 differs from a client operation timeout and why the latter cannot automatically justify repeating a POST.
11. Give two reasons a first-byte interval cannot establish server computation time and two reasons a small loopback GET cannot establish WAN throughput.
12. Describe an evidence-based, safe investigation for a slow model artifact download and a slow streaming inference request, including the distinct rate/time metrics needed.

### 15.2 Answer cues

1. Time interval, potential rate, counted achieved rate, useful delivered rate; specify boundaries.
2. Propagation, serialization, processing, queueing; serialization = bits/rate. Size can affect other components too.
3. 12 × 8 / 48 = 2 s under stated assumptions.
4. 10 MB/s = 80 Mbit/s; 80 × 0.5 = 40 Mbit = 5 MB.
5. Directional asymmetry, responder time, protocol and additional application phases.
6. 4/100 × 100 = 4%; measurement threshold and multiple possible path/endpoint causes.
7. Retransmissions can consume capacity and time; congestion feedback may reduce sending rate. Slow requests may instead reflect server work, queues or other delays.
8. The connect phase includes relevant resolution/handshakes; the 10 s transfer limit includes setup, so not 13 s.
9. (0.110 − 0.060) × 1,000 = 50 ms with both phases valid and comparable; missing or reused milestones cannot be treated as newly completed work.
10. Gateway reports an HTTP-level upstream timeout versus local tool timer; uncertain side effects require safe semantics.
11. Request/response travel and intermediary work; loopback lacks physical WAN transmission and a tiny payload/whole-operation denominator does not measure capacity.
12. Define scope, units and deadline; compare approved transfer size/rate and phases for artifact delivery, distinguish first useful token and output token rate for streaming; use authorized service metrics and avoid unsupported loss claims or unapproved tests.

### 15.3 Mastery checklist

- [ ] Explain all five principal lesson-title metrics and distinguish RTT, goodput and delay variation.
- [ ] Convert decimal/binary data units and seconds/milliseconds correctly without notes.
- [ ] Solve the roadmap's three required rate/time examples and at least two new examples.
- [ ] Draw a path diagram and identify propagation, serialization, processing and queueing.
- [ ] Calculate one-way and round-trip delay under stated assumptions without treating RTT/2 as universal.
- [ ] Calculate sample loss and explain duplicate handling, observation limits and the limits of ICMP evidence.
- [ ] Interpret cumulative curl timing milestones and separate first-byte wait from pure server computation.
- [ ] Distinguish timeout types, status codes, exit codes and uncertain side effects.
- [ ] Complete the bounded local activity if authorized, or the synthetic fallback with honest evidence labels; record cleanup if applicable.
- [ ] Explain model artifact goodput versus inference latency/token rate and record remaining gaps in L14.

A paper-only completion can establish conceptual mastery but leaves live measurement pending if the environment was unavailable. Correct unsafe proposals or critical misconceptions before marking the lesson mastered. Review section 3 for unit errors, sections 4–5 for delay confusion, sections 6–8 for rate/loss mistakes, sections 9–10 for timing or timeout errors, and section 12 for evidence handling. Reattempt a different example rather than memorizing the answer. Record the result in `learning-notes.md`.

## 16. Summary and next learning boundary

A network's capacity, its achieved transfer rate and the time taken to complete a request answer different questions. Specify the measurement layer, data count, time boundary, direction and assumptions. Delay includes propagation, serialization, processing and queueing. RTT measures round-trip behavior, not necessarily twice one-way delay. Goodput counts useful delivered application data. Loss and variation need their own measurements. A timeout represents an imposed waiting limit, not a diagnosis. Cumulative curl timings are useful for narrowing an investigation, but they cannot reveal every hidden cause or isolate server execution time without additional evidence.

The next lesson, `15-firewalls-proxies-and-vpn-awareness.md`, will distinguish traffic filtering, intermediary services and tunnels as separate network and security functions. Keep configuration changes, packet capture, bandwidth stress tests, advanced congestion algorithms and production performance engineering deferred to their designated later lessons and modules. Do not proceed until instructed.
