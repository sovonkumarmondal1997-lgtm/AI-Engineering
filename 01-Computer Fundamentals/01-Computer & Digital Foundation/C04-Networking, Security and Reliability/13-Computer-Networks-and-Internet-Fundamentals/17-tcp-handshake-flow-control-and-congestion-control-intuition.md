# 17 — TCP Handshake, Flow Control and Congestion Control Intuition

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `17-tcp-handshake-flow-control-and-congestion-control-intuition.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** How does TCP establish a connection, keep track of delivered bytes, protect a receiving application from excessive incoming data, and adapt its sending behavior to a changing network path?

**Study method:** Predict → draw → calculate → explain → observe a bounded local example → document → correct. Maintain entry L17 in `learning-notes.md`. All packet timelines, sequence values, window values and sample measurements in this lesson are synthetic (S) unless you independently observe a result during the optional local activity. No packet capture, programming, additional software, administrator access or cloud account is required.

## 1. Learning objectives and prerequisite readiness

By completion, independently:

- Explain the purpose and normal sequence of SYN, SYN-ACK and ACK in TCP connection establishment.
- Distinguish a listening socket from a connection in progress and an established connection.
- Calculate the next sequence and cumulative acknowledgment numbers for simple byte ranges, including the sequence-space cost of SYN and FIN.
- Explain why missing or reordered bytes affect a TCP stream, and how retransmission can repair a gap.
- Describe the receive window (`rwnd`), the sender-side congestion window (`cwnd`), outstanding data and a sliding window.
- Compare a receiver-limited transfer with a congestion-window-limited transfer using the smaller window as an idealized bound.
- Explain slow start, congestion avoidance and loss recovery as feedback mechanisms rather than fixed transmission schedules.
- Distinguish normal directional closure, a reset, a transport retransmission timeout and an application deadline.
- Interpret local connect timing without claiming to have observed the handshake packets or actual window sizes.
- Apply the concepts to persistent API connections, model serving, streaming and distributed data transfers.

### 1.1 Prerequisite check

| Earlier lesson | What you should recall |
|---|---|
| 04 — TCP/IP model | Transport segments are carried by IP and lower-layer delivery mechanisms. |
| 10 — TCP and UDP | TCP presents an ordered byte stream, whereas UDP exposes datagrams without TCP's built-in delivery guarantees. |
| 11 — Ports and sockets | A TCP listener and each accepted connection are distinct; endpoints include an IP address and a port. |
| 12–13 — HTTP and TLS | Transport establishment is separate from TLS negotiation, HTTP response status and business success. |
| 14 — Network performance | Bits vs bytes, RTT, capacity, throughput, queueing, packet loss and timeouts. |
| 15–16 — Controls and diagnostics | Policy can block or reject traffic; tools observe only particular boundaries. |

Before reading further, explain these four statements aloud: two clients can use the same server port; TCP may return data in different read sizes from the sender's writes; a slow request does not prove packet loss; an HTTP 404 is not TCP connection refusal. Revisit the relevant lesson if you cannot explain why.

### 1.2 Scope and study plan

Allow approximately 90–150 minutes for the core concepts and guided work, plus independent practice; progress by understanding rather than elapsed time. Learn the normal connection lifecycle first, then byte accounting, flow control, congestion feedback and recovery. The final practical activity integrates those concepts with the diagnostic methods from lesson 16.

This lesson does not teach raw socket programming, kernel TCP tuning, packet capture, deliberate traffic loss, congestion algorithm implementation or benchmark design. The mathematical models are intentionally small and transparent; actual operating systems use more elaborate state and algorithms.

## 2. Why TCP needs connection state and feedback

Imagine a client sending a large document to a remote service. IP supplies addressing and packet forwarding, but packets can be lost, delayed, duplicated or reordered. Neither the sender nor the receiver can assume that every packet arrives promptly or that the other application can process incoming data at the desired rate.

TCP maintains information at each endpoint so the endpoints can agree on byte ordering, detect missing progress, regulate transmission and close communication. A **connection** is logical state maintained by the transport implementations, not a dedicated physical cable or a permanently reserved route through the network. Many TCP connections can share a link, and the path may change while a connection is active.

```text
Sending application                  Receiving application
        |                                      ^
        v                                      |
  TCP send buffer                        TCP receive buffer
        |                                      ^
  sender TCP state ------ IP network -----> receiver TCP state
        ^                                      |
        +----------- acknowledgments ----------+
                     and window information
```

The reverse direction has its own byte sequence and sender/receiver roles. An endpoint can be sending and receiving simultaneously (full-duplex communication). The application usually uses a socket interface; the OS TCP implementation handles the transport protocol. This is a conceptual model: exact buffer ownership, copies, hardware offloads and implementation boundaries vary.

Three distinct control problems arise:

| Problem | TCP mechanism | Purpose |
|---|---|---|
| How do peers begin with compatible state? | Connection handshake and initial sequence numbers | Synchronize byte tracking. |
| How do peers track delivered bytes? | Sequence numbers, acknowledgments and recovery | Preserve the ordered stream despite loss or reordering. |
| How much data should be outstanding? | Flow control and congestion control | Respect receiving capacity and adapt to the network path. |

A fourth problem belongs to the application: did the server actually complete the intended work? TCP cannot answer this by itself. An AI inference request might reach the service's TCP receive buffer while the model has not yet started processing it. The service must communicate the application outcome separately.

## 3. TCP connection establishment — the three-way handshake

### 3.1 What SYN, ACK and sequence numbers mean

A TCP segment contains a header and may contain application bytes. The header carries control flags and sequence information. Here, focus on the normal active-open client and passive-open server case, with no data carried during the handshake.

- `SYN` synchronizes initial sequence numbers. It occupies one position in sequence space even when it carries no application data.
- `ACK` indicates that the acknowledgment field is valid. Its value normally identifies the next sequence number expected from the peer, accounting for contiguous received bytes and sequence-consuming control flags.
- `SYN-ACK` is convenient shorthand for one segment with both SYN and ACK flags set.
- An **initial sequence number (ISN)** starts one direction's sequence space. Each peer selects its own ISN. Small values in this lesson are invented for teaching; real implementations select initial numbers using security and protocol requirements.

Sequence and acknowledgment fields are 32-bit quantities. Sequence arithmetic wraps modulo `2^32`; all exercises use small ranges without wraparound. Sequence numbers count byte positions, not packets. The ACK flag is present on most normal established-connection segments, including many segments that also carry data.

### 3.2 The required worked handshake

Use the same client/server idea as lesson 11. A client initiates a connection to a server that already listens on `127.0.0.1:8765`. For this diagram only, client ISN = 100 and server ISN = 900. Assume ordinary establishment, no lost messages, and no handshake data.

```text
Client TCP                                      Server TCP
CLOSED                                          LISTEN
   |                                               |
   | SYN, seq=100                                  |
   |---------------------------------------------->|
SYN-SENT                                       SYN-RECEIVED
   |                                               |
   | SYN + ACK, seq=900, ack=101                    |
   |<----------------------------------------------|
   |                                               |
   | ACK, seq=101, ack=901                          |
   |---------------------------------------------->|
ESTABLISHED                                    ESTABLISHED
   |                                               |
   | client data may begin at seq=101              |
   | server data may begin at seq=901              |
```

The states in the diagram are conceptual milestones: the client reaches ESTABLISHED while processing the SYN-ACK and sending its ACK; the server reaches ESTABLISHED upon processing the acceptable final ACK. There is no requirement that both transitions happen simultaneously.

| Step | Sender | Meaning | Why this value? |
|---|---|---|---|
| 1 | Client | Start client sequence space at 100. | Client selects ISN 100. |
| 2 | Server | Start server sequence space at 900 and acknowledge client SYN. | `100 + 1 = 101`. |
| 3 | Client | Acknowledge server SYN. | `900 + 1 = 901`; the client's next sequence is already 101. |

The final pure ACK does not consume an additional sequence position. If the client subsequently sends 20 bytes beginning at 101, those occupy 101–120, and the next client data position is 121.

### 3.3 Why three messages rather than two?

Each endpoint needs to communicate its own initial sequence position and receive confirmation of the other's. The middle segment combines two actions: announcing the server's number and acknowledging the client's number. The final acknowledgment confirms the server's initial sequence space. Simply sending two messages would leave the server without that final confirmation in the ordinary exchange.

The handshake also supports negotiation of certain TCP options, such as maximum segment size and, where offered, window scaling and selective acknowledgment capability. These are transport parameters, not application credentials or a TLS certificate. The handshake is not encryption, server identity verification, or application authorization.

The normal model is useful, but it is not the only possible message pattern. Lost handshake segments can be retransmitted; simultaneous open is supported; some extensions permit early data. Do not interpret the three arrows as proof of exactly three packets for every real connection.

### 3.4 State and failure awareness

| State or symptom | Meaning in the ordinary scenario | Limitation |
|---|---|---|
| LISTEN | A local server socket is prepared to accept TCP connection requests. | It does not prove a remote client can reach it. |
| SYN-SENT | An active opener has sent a connection request and is awaiting progress. | It does not prove a packet reached the destination. |
| SYN-RECEIVED | A passive opener has received a SYN and is awaiting confirmation of its SYN. | The final ACK may not yet have arrived. |
| ESTABLISHED | A local TCP endpoint considers the connection established. | Application readiness, authorization and health are separate. |
| Connection refused | A connection attempt was rejected or no acceptable listener was available in a typical scenario. | The exact rejecting component needs evidence. |
| Connect timeout | The attempt did not complete within the applicable waiting limit. | Could involve path, policy, endpoint load or other conditions. |

In the common loss-free case a client can complete the TCP setup after approximately one network RTT, excluding local processing and other setup. This is an intuition, not a timing guarantee. Name resolution may precede TCP, TLS may follow TCP, and server application work follows the appropriate protocol exchange. A curl timing observation includes local effects as well as communication time.

## 4. Sequence numbers, cumulative ACKs and loss recovery

### 4.1 Count bytes, not segments

Assume the connection above is established. Client sends 100 application bytes starting at sequence 101. The segment's data range is 101–200 inclusive. If the server receives those bytes contiguously, its next expected byte is 201.

For an ordinary data segment carrying `L` bytes beginning at sequence `S` (no SYN or FIN and no wraparound):

```text
First byte position = S
Last byte position  = S + L - 1   (for L > 0)
Next position       = S + L
```

The acknowledgment of 201 means the receiving TCP has accepted the contiguous stream through position 200, in the context of this connection. It does not mean the receiving application has read, interpreted, written to disk or committed those bytes. A pure ACK does not consume a byte position; SYN and FIN each consume one position. A data-bearing FIN consumes its data length plus one for FIN.

The receiver can acknowledge several segments together. Delayed ACK policies, piggybacked ACKs on returning data and network conditions mean there is not necessarily one ACK for each data segment.

### 4.2 Worked example — a missing middle segment

Assume four 100-byte chunks, a sufficiently large receive window, out-of-order buffering and a simplified receiver that sends the illustrated acknowledgments promptly. The second chunk is lost; all other original chunks arrive. A recovery mechanism eventually retransmits the missing data. This timeline is synthetic, not a capture.

```text
Sender                                  Receiver (next expected = 101)
 seq=101 len=100 ---------------------> receives bytes 101..200
                  <-------------------- ACK=201
 seq=201 len=100 -------- X             missing bytes 201..300
 seq=301 len=100 ---------------------> buffers bytes 301..400
                  <-------------------- ACK=201 (gap still present)
 seq=401 len=100 ---------------------> buffers bytes 401..500
                  <-------------------- ACK=201 (gap still present)

 [loss recovery, timing not specified]
 seq=201 len=100 ---------------------> fills gap 201..300
                  <-------------------- ACK=501
```

| Event | Newly available contiguous prefix ends at | Cumulative ACK |
|---|---:|---:|
| First chunk received | 200 | 201 |
| Third arrives before second | 200 | 201 |
| Fourth arrives before second | 200 | 201 |
| Missing second arrives | 500 | 501 |

The receiver cannot extend the cumulative ACK past a gap just because it has later bytes. It may retain out-of-order data and, if selective acknowledgment (SACK) is enabled, report blocks that arrived beyond the gap. The cumulative ACK still identifies the next missing sequence position. The application receives the ordered stream; later data cannot simply skip the missing bytes.

A duplicate arriving after successful recovery does not cause the same stream bytes to be delivered twice. This is distinct from an application submitting the same job twice through two separate requests. TCP does not deduplicate business operations.

### 4.3 How the sender detects possible loss

TCP uses feedback and timers. A repeated ACK can indicate a gap, but reordering can create similar signals. The sender infers loss from the evidence its algorithm uses; it does not necessarily know whether a packet was dropped, corrupted, excessively delayed or whether the acknowledgment was lost.

- A **retransmission timeout (RTO)** is a transport timer derived from timing estimates and protocol rules. If progress does not arrive, the sender can retransmit and back off its timer.
- **Fast retransmit** in the classic Reno-style model can trigger after three qualifying duplicate ACKs, without waiting for the timeout. The two repeated ACKs in the diagram alone are not a claim that this particular trigger occurred.
- SACK and time-based detection mechanisms such as RACK can improve recovery from multiple losses or reordering. Their detailed algorithms are outside this lesson.

Retransmission is a recovery attempt, not a guarantee of infinite retries or eventual success. Persistent failure can terminate a connection. Repeated loss and recovery can increase response time and reduce useful throughput.

### 4.4 Worked example — useful bytes versus retransmitted bytes

Using the missing-middle scenario, original data = `4 × 100 = 400 B`. One 100-byte retransmission is needed. Data bytes emitted by the sender = `400 + 100 = 500 B` (excluding all protocol headers and ACK traffic). Unique stream bytes eventually delivered = 400 B.

```text
Payload efficiency = 400 / 500 × 100 = 80%
Additional transmitted data relative to original = 100 / 400 × 100 = 25%
```

These percentages are not packet loss measured from the network and are not link efficiency. They describe the specified synthetic data accounting only. A real path may also incur headers, acknowledgments, duplicate transmissions and other traffic.

## 5. Flow control — protecting the receiver

### 5.1 The receiving-buffer problem

A fast sender might deliver bytes faster than the receiving application can consume them. TCP commonly buffers incoming data in the receiving system. If an application reads slowly, available receiving space can decrease. The receiver needs a mechanism to communicate how much further data it is prepared to accept.

The **receiver-advertised window** (`rwnd`) represents the receive window communicated to the sender. The advertised range begins at the next expected sequence number. It is related to available receiving capacity, but do not assume it always equals a raw OS buffer size or exact free byte count; window management, scaling, buffering policies and implementation decisions affect the value.

```text
Fast sender             TCP path            Receiving system
   [data] --------------------------------> [receive buffer]
                                              | | | | [free]
                                              v
                                           application
                                              (reads slowly)
   [ACK + receive-window information] <------- receiver TCP
```

The receiver advertises window information in TCP headers; this feedback limits what the peer may send in that direction. There are independent receive windows for the two directions. An ACK can communicate both byte progress and a receive-window update; they are different pieces of information.

### 5.2 A sliding window on a byte-number line

Consider a toy example in which next expected byte = 1000, and advertised window = 600 bytes. Ignore congestion, scaling, delayed ACKs and previous transmissions. The permitted sequence range is 1000–1599 (right edge 1600, exclusive).

```text
Before receiving any new bytes:
  acknowledged prefix | 1000 ............ 1599 | 1600 ...
                      |<---- 600 bytes ------>| beyond window

After 200 bytes arrive, but the app reads none:
  acknowledged prefix to 1199 | 1200 .. 1599 | 1600 ...
                              |<- 400 B --->|

After application frees 200 bytes and receiver advertises it:
  acknowledged prefix to 1199 | 1200 ........ 1799 | 1800 ...
                              |<---- 600 B ------>|
```

The window is described by an advancing left edge and an advertised range. Receiving 200 bytes can advance the cumulative ACK while the advertised size decreases. When the application frees space, a later window advertisement can allow the sender to transmit more. The example is a deliberately simple receiver model, not an exact description of all TCP receive-window algorithms.

### 5.3 Zero window and backpressure

If the receiver advertises a zero window, ordinary new data transmission in that direction must wait for available window space. TCP supports zero-window probing so lost window-update messages do not leave the connection stuck indefinitely solely for that reason. A zero window is not a connection reset and does not necessarily stop the reverse-direction stream. Applications or operating systems may impose their own deadlines and resource limits.

**Backpressure** is the general principle that a downstream component slows upstream work when it cannot keep up. TCP flow control is a transport-level example. The application may experience blocked or partial writes, or increased pending data, depending on socket behavior and its own buffering. It must also manage queues and request concurrency at the application level; TCP alone does not ensure bounded business workloads.

### 5.4 Window size and scaling awareness

The TCP header has a 16-bit window field; the maximum unscaled numerical field value is `2^16 − 1 = 65,535` bytes. A negotiated Window Scale option permits larger effective advertised windows. The scaling factors apply in the appropriate direction to subsequent window advertisements; SYN-window fields themselves are not scaled. A socket buffer setting, the header's raw window field and the effective advertised window are not interchangeable.

For now, use effective byte windows in every calculation. No OS tuning or window-scaling bit arithmetic is required.

## 6. Congestion control — protecting the network path

### 6.1 Congestion is not the same as a slow receiver

A network can be congested when offered traffic exceeds the capacity available at some shared resource, such as an outgoing link or forwarding queue. Packets may wait longer, be dropped, or be marked with a congestion indication. Multiple senders may compete for the same path even if their receivers have abundant free memory.

```text
Sender A -----\
Sender B ------> [shared forwarding queue] ---> slower outgoing link
Sender C -----/            ^
                           |
                 queue grows if arrivals
                 exceed service capacity
```

Increasing receive buffers cannot increase the capacity of that shared outgoing link. It might help a genuinely receiver-limited flow, but it cannot remove path congestion by itself. Larger queues can also increase waiting time under some conditions.

### 6.2 Congestion window (`cwnd`)

The **congestion window** is sender-side state used by TCP's congestion controller to regulate outstanding data. It is not the receiver's advertised window, not a router queue size and not an application queue length. In an ordinary TCP flow, the sender maintains its own congestion-control state for its sending direction.

The sender uses ACK progress, loss indications and, when supported, explicit congestion signals; algorithms may also use timing and delivery-rate estimates. A network device does not directly set the TCP sender's `cwnd` field; there is no ordinary TCP header field carrying that window. The algorithm updates sender state based on its feedback and rules.

**Explicit Congestion Notification (ECN)** awareness: when supported and negotiated as appropriate, network devices can mark eligible packets to signal congestion, and endpoints can communicate that signal to the sender. This allows feedback without requiring every congestion indication to be a dropped packet. Loss may also occur for non-congestion reasons. No ECN configuration or capture is required here.

### 6.3 Why congestion control matters

Without restraint, repeated retransmission and simultaneous bursts could consume network resources, grow queues and reduce useful delivery. Congestion control seeks useful throughput while responding to path conditions and competing traffic. It does not guarantee equal shares for all flows, a fixed latency or the fastest possible transfer in every environment.

The word **window** means a quantity of outstanding data, measured in bytes in our examples, not a rate in bytes per second. Sending rate depends on timing, ACK feedback, pacing and other limits. This is why a 64 KiB window does not mean 64 KiB/s.

## 7. Slow start and congestion avoidance intuition

### 7.1 Learn the baseline, not one universal algorithm

The classical TCP congestion-control model uses a congestion window (`cwnd`) and a slow-start threshold (`ssthresh`). It gives a useful mental picture of cautious probing, faster initial growth, slower growth later and adjustment after congestion indications. Actual algorithms such as CUBIC use different growth functions and may have more sophisticated recovery or pacing. Initial windows and state transitions depend on standards, negotiated options, implementation and connection history. Do not assume that every connection begins at one segment or that every loss halves every window.

An **MSS (maximum segment size)** is a TCP data-size limit, not the Ethernet frame size or the IP packet size. A peer can advertise its receive MSS in its SYN during ordinary establishment; the effective sending segment size also depends on path and implementation constraints. For the following teaching model, let the sender's illustrative full data segment size be 1,000 bytes. This number is not an Internet-wide default.

### 7.2 Slow start

Slow start increases the congestion window as new data is acknowledged. Under a simplified loss-free model with a continuously backlogged sender, prompt individual ACKs and no other limits, the window can approximately double per RTT while in slow start. The name does not mean the window grows slowly: it means starting with a limited flight instead of immediately sending at an unknown maximum rate.

| Completed feedback rounds | Illustrative cwnd in MSS units | Illustrative cwnd in bytes |
|---:|---:|---:|
| 0 | 2 | 2,000 |
| 1 | 4 | 4,000 |
| 2 | 8 | 8,000 |
| 3 | 16 | 16,000 |

Assume `ssthresh = 16 MSS`, the receiver window is at least 32 MSS, and the path sustains these flights. Each row is the window available for a subsequent idealized round, not a measured result. ACK behavior and actual implementations can change the growth.

### 7.3 Congestion avoidance

At the threshold, our illustrative controller switches to a more cautious growth phase. In the classic Reno-style approximation, this can be about one MSS per RTT, rather than doubling the window each round.

```text
Feedback round:  0     1     2      3      4      5      6
cwnd (MSS):      2 --> 4 --> 8 --> 16 --> 17 --> 18 --> 19
                 |--- slow start ---|-- congestion avoidance --|
```

The intended exact sequence in this simplified model is `2, 4, 8, 16, 17, 18, 19`. The sketch is conceptual, not a scaled measurement. Actual TCP may use delayed ACKs, pacing, different threshold logic and different congestion algorithms. At `cwnd = ssthresh`, the classic specification permits either slow start or congestion avoidance; we choose the latter for this worked example.

### 7.4 Response to loss or congestion feedback

When feedback indicates congestion, a controller can reduce its sending allowance and later probe for capacity again. Classic Reno's reaction to a retransmission timeout differs from its fast-recovery reaction. For example, in the classic timeout case the congestion window is reduced to a small loss window (one full-sized segment in that baseline), and the slow-start threshold is adjusted based on outstanding data. Fast recovery avoids unnecessarily returning to that same initial behavior in some loss cases.

For foundational learning, the takeaway is the feedback loop:

```text
Limited flight -> successful feedback -> cautiously increase allowance
      ^                                          |
      |                                          v
      +---- reduce / recover <---- congestion or loss indication
```

Do not use this illustration to predict an exact window reduction on your OS. RTO, fast retransmit, recovery, ECN and modern algorithm-specific decisions are related but not identical. Congestion avoidance is a particular growth phase in the classic model; congestion control is the broader set of mechanisms that manage sending behavior.

## 8. How the two windows work together

### 8.1 The smaller window limits outstanding data

In a simple established TCP connection without special recovery behavior, the sender's outstanding data allowance is constrained by both the peer's receive window and the sender's congestion window.

```text
Idealized outstanding-data bound = min(rwnd, cwnd)
Idealized additional new-data allowance = max(0, min(rwnd, cwnd) - F)
```

Here `F` is the number of bytes already sent but not cumulatively acknowledged in the simplified example. All quantities are effective bytes. The second expression assumes a consistent current window advertisement, a normal send phase and no special loss-recovery accounting. Actual implementations track sequence ranges, window edges, selectively acknowledged data, pacing, local buffer constraints and other details. If a window decreases below existing outstanding data, the sender does not recall bytes already sent; it restricts subsequent transmission as appropriate. These formulas are reasoning tools, not full TCP implementation contracts.

### 8.2 Worked example — the roadmap's 8 KiB and 4 KiB case

Receiver window = 8 KiB; congestion window = 4 KiB.

```text
rwnd = 8 × 1,024 = 8,192 B
cwnd = 4 × 1,024 = 4,096 B
Idealized bound = min(8,192, 4,096) = 4,096 B = 4 KiB
```

The congestion window is the smaller idealized bound. Suppose 1 KiB is already outstanding. The simplified additional allowance is `4 − 1 = 3 KiB = 3,072 B`. Increasing `rwnd` to 16 KiB alone leaves the bound at 4 KiB. It does not establish that the path is currently congested: a small `cwnd` might also reflect normal connection startup or earlier feedback.

### 8.3 Worked example — distinguish three limiting scenarios

| Scenario | rwnd | cwnd | Outstanding F | Idealized bound | Additional allowance | Smaller window |
|---|---:|---:|---:|---:|---:|---|
| A | 4 KiB | 16 KiB | 1 KiB | 4 KiB | 3 KiB | Receiver |
| B | 32 KiB | 8 KiB | 6 KiB | 8 KiB | 2 KiB | Congestion |
| C | 8 KiB | 8 KiB | 8 KiB | 8 KiB | 0 KiB | Both |
| D | 0 KiB | 12 KiB | 0 KiB | 0 KiB | 0 KiB | Receiver |

For A, a slow-reading application could be responsible for a small receive window, but the numerical snapshot alone does not establish that cause. For B, changing receive capacity alone does not increase the simplified bound; assess path and sender conditions rather than assuming a root cause. For C, both windows constrain the model and ACK progress or window updates may permit later sending. For D, ordinary new-data transmission waits, while the zero-window probing mechanism is an exception to the simple new-data model.

### 8.4 Worked example — connect windows to rate without confusing them

Suppose an idealized sender can deliver and receive acknowledgment for 64 KiB of unique data in each 50 ms round, with a sustained window, no loss, no other bottleneck, and a continuously supplied sender.

```text
64 KiB = 65,536 B
50 ms = 0.050 s
Illustrative window-limited rate = 65,536 / 0.050
                                 = 1,310,720 B/s
                                 = 1.31072 MB/s (decimal)
                                 = 10.48576 Mbit/s (decimal)
```

This is an approximate window/RTT model, not a measured throughput or a guarantee. A 5 Mbit/s bottleneck, application stalls, retransmissions, header overhead or variable RTT can reduce the achievable useful rate. A flow need not operate in discrete stop-and-wait rounds; it may continuously send as acknowledgments advance the window.

Recall lesson 14's bandwidth-delay product (BDP). A path with 100 Mbit/s capacity and 40 ms RTT has an illustrative BDP of `100,000,000 × 0.040 / 8 = 500,000 B` (500 kB decimal, approximately 488.28 KiB). This is the amount of data corresponding to the capacity over one RTT in that model, not a mandatory setting or a buffer recommendation. Windows smaller than that may limit a single sustained flow under the given assumptions. Real throughput also depends on path and application behavior.

## 9. Closing connections, resets and timeouts

### 9.1 Graceful directional closure

TCP carries data independently in both directions. When one peer has no more data to send, it can signal the end of its stream with FIN. FIN is sequenced after preceding data and occupies one sequence-space position. The other peer can acknowledge FIN and still send remaining data in the reverse direction. This is called half-close awareness: the end of one sending direction need not immediately end the other.

```text
Peer A                                           Peer B
   | FIN, seq=501                                   |
   |----------------------------------------------->|
   | ACK, ack=502                                   |
   |<-----------------------------------------------|
   |          B may still have data to send         |
   |                                                |
   | FIN, seq=901                                   |
   |<-----------------------------------------------|
   | ACK, ack=902                                   |
   |----------------------------------------------->|
```

Assume all A data up to sequence 500 has arrived and B's next sequence position is 901, with no additional data in this illustrated close. The two peers have independent sequence spaces. In real exchanges, a FIN can accompany data and an ACK; FIN and ACK may be combined. The diagram is not a requirement for exactly four separate packets.

A normal active closer in this example commonly passes through FIN-WAIT states and TIME-WAIT. The peer may enter CLOSE-WAIT while its application has not yet closed its sending direction, then LAST-ACK when it sends its FIN. TIME-WAIT supports handling late segments and retransmitted FINs in relevant close scenarios. A TIME-WAIT entry is not a listening socket. Do not terminate unrelated processes or alter timers because a socket table shows TIME-WAIT.

### 9.2 Reset versus orderly close

A TCP reset (`RST`) can abort a connection or reject an unacceptable segment in appropriate protocol circumstances. The receiving application may see an error rather than a normal end-of-stream. Not every unexpected RST is accepted; validity checks and connection state matter. A reset does not prove that a particular business operation was rolled back. A server could have completed work before the connection failed.

A FIN is an orderly transport-level end of one direction, not confirmation that all application-level operations succeeded. Transport errors and application outcomes must be evaluated separately.

### 9.3 Separate the waiting limits

| Mechanism | What it governs | What it cannot prove |
|---|---|---|
| TCP retransmission timer | Transport recovery when ACK progress is missing | That the application has exceeded its business deadline |
| Client connection timeout | Time allowed for connection setup by the client/tool | That the remote server is definitely down |
| Application request deadline | How long the application is willing to wait for the operation | That remote work stopped when the client stopped waiting |
| HTTP 408 or 504 | A response status sent by an HTTP component | That TCP itself failed or a particular packet was lost |

A client can time out while a TCP connection remains usable or while the remote operation continues. Applications need explicit cancellation and retry semantics when supported; a client timeout is not universal remote cancellation. For example, repeating a model-training submission after a timeout may create a duplicate training job if the original request was accepted. TCP retransmission repeats byte positions in the same stream; an application retry may submit a new operation. Do not confuse them.

## 10. Evidence-based troubleshooting

### 10.1 Match evidence to a boundary

The following table uses hypothetical, independent cases. In real investigation, preserve the exact observation, separate a proposed explanation from a demonstrated cause, and choose the smallest authorized next check.

| Observation | Plausible explanation(s) | Appropriate next check | Do not conclude |
|---|---|---|---|
| Connect fails immediately | No listener or an active rejection, among other possibilities | Inspect your own listener address, family and port | The entire network is unavailable |
| Connect takes longer than expected | Setup delay, path policy, local scheduling or retransmission | Compare a bounded client observation with baseline and known service state | SYN loss was observed |
| Small advertised receive window in supplied evidence | Limited receive capacity or receiver-side window policy | Check application consumption and queue behavior using supplied evidence | A router is congested |
| Small congestion window in supplied evidence | Startup, previous loss or other feedback | Review context, RTT and authorized transport metrics later | The receiver buffer is full |
| Increasing RTT under load in supplied evidence | Queue growth or other delays | Compare authorized measurements and path/service context | A specific router is proven faulty |
| Retransmission shown in supplied evidence | Inferred loss or delayed/reordered traffic | Correlate timing and other allowed observations | Every retransmission corresponds to one dropped packet |
| HTTP response received after long delay | Network delay, service queueing, compute or intermediary effects | Compare cumulative timings and application metrics | TCP congestion is the root cause |
| Client timeout after request sent | Deadline exceeded; outcome may be unknown | Check application-supported job status or request identifier | The operation definitely did not run |

### 10.2 A disciplined diagnostic sequence

1. Specify the intended endpoint, transport and networking context. Confirm authorization before any active check.
2. Establish the exact symptom: connection failure, a stalled established transfer, slow response or application error.
3. Use lesson 16's least-invasive tool selection. Local configuration, DNS, listeners and HTTP observations answer different questions.
4. Interpret a reported connection timing only in context. Direct numeric-loopback HTTP uses no ordinary external DNS resolution or TLS phase. Proxying, connection reuse and alternate protocols complicate timing interpretation.
5. If transport window or loss evidence is not supplied or observed, leave it unknown. Do not infer exact `cwnd`, `rwnd`, ACK counts or retransmission events from a single curl duration.
6. Record alternative explanations and the next authorized check. Never change buffer sizes, firewall policies or congestion-control settings to force a desired result in this module.

### 10.3 What a successful connect can establish

In a normal direct, fresh TCP connection, a successful connect is consistent with the local TCP implementation establishing the connection. If an HTTP response follows, an HTTP component also responded. The tool's cumulative `time_connect` is a client-side elapsed duration until connection completion, not a packet timestamp. The tool does not expose the actual SYN, SYN-ACK and ACK contents through that field.

A connection measurement is not a measurement of physical link speed, actual WAN RTT, TLS security or remote application processing. This distinction is especially important on loopback, where no physical network link is needed for the local communication.

## 11. Engineering applications and trade-offs

### 11.1 Persistent API connections

Repeatedly creating TCP connections adds setup work. HTTPS over TCP may also require TLS negotiation. Persistent connections and connection pooling can avoid some repeated setup when the existing connection remains usable and protocol behavior permits reuse. They also require correct lifetime management, idle timeouts and recovery from stale connections. A persistent connection is not necessarily an indefinitely valid connection, and congestion state may change after idle periods.

Consider five sequential requests to the same service with a hypothetical 40 ms RTT. Assume each newly established TCP connection costs approximately one RTT of additional setup, no overlap, and the same service/transfer time in both cases. Five fresh TCP connections would contribute approximately `5 × 40 = 200 ms` of TCP setup. One reused connection would contribute approximately `40 ms` in total, saving about 160 ms under these assumptions. TLS setup, DNS caching, HTTP versions, concurrency and real network conditions can change the result. This is not a universal API latency prediction.

### 11.2 Model serving and streaming

An AI inference API can stream output while the model generates tokens. If a client consumes the stream slowly, application buffers can fill; transport flow control may eventually constrain transmission. If the network path is congested, sender congestion control can limit delivery despite a fast-reading client. If the model itself generates tokens slowly, neither TCP window may be the main constraint.

```text
Model generation -> application output queue -> TCP sender -> network
                                                               |
                                                               v
Client display <- client application <- TCP receive buffer <---+
```

Separate model generation rate, server queueing, network delivery and client consumption in your reasoning. An HTTP response or stream can still fail at application level. A received TCP ACK does not prove the user saw a token, and an increased token rate does not prove a higher network bandwidth.

### 11.3 Distributed workers and artifact transfer

Model artifacts, checkpoints, datasets and distributed worker messages may compete for shared capacity. Large receiver buffers alone will not solve congestion. More parallel transfers may increase utilization in some circumstances, but excessive concurrency can worsen queueing, loss or fairness. Later engineering work evaluates bounded concurrency, application backpressure, checkpointing, retries and transport metrics under controlled conditions.

| Engineering consideration | Benefit | Trade-off or limitation |
|---|---|---|
| Reuse healthy connections | Avoid some repeated setup | Idle expiration, resource ownership, stale connections |
| Bound application queues | Limit unbounded memory growth | Requires admission and backpressure policy |
| Limit parallel work | Reduce pressure on shared resources | May leave some available capacity unused |
| Observe separate timing phases | Narrow diagnostic hypotheses | Measurements do not automatically establish cause |
| Retry only with appropriate semantics | Improve resilience to transient failure | Can duplicate non-idempotent work or worsen overload |

These are architectural considerations, not tuning instructions. The later Linux networking, backend, distributed systems, DevOps and AI infrastructure curricula deepen practical implementation.

## 12. Guided practical activity — model TCP feedback and correlate a local connection

**Purpose:** Reproduce the normal handshake, explain cumulative acknowledgments after a gap, compare flow-control and congestion-control constraints, and relate a bounded connect observation to the conceptual model. This is lesson-level practice, not the later assessed module laboratory or project.

**Tools:** Paper or an existing text editor, ordinary calculator, and optionally an existing trusted Python 3 interpreter, curl and local socket inspection utility. Use a normal user account and a private authorized workspace. No public endpoint, packet capture, packet injection, artificial loss, traffic shaping, load generation, settings changes or installations are required. All paper data below are synthetic (S).

### 12.1 Part A — draw the handshake and a missing segment

1. Draw a client and a listening server with ISNs 100 and 900. Write SYN, SYN-ACK and ACK in the correct direction. Predict the first data sequence position for each direction before checking section 3.
2. Suppose the client sends three 50-byte chunks after establishment: positions 101–150, 151–200 and 201–250. The middle chunk does not arrive initially; assume the third is buffered and ACKs are generated as shown in the paper model.
3. Write the cumulative ACK after the first chunk, the out-of-order third chunk and the retransmitted middle chunk. Explain which bytes remain missing at each stage.
4. Explain why the repeated acknowledgment is evidence of a gap in this supplied model, not proof of a specific loss-detection algorithm or a particular faulty router.

**Expected paper result:** first client/server data positions 101 and 901; ACKs 151, 151 and 251. The third chunk alone cannot extend the contiguous prefix. The retransmission fills the gap so the ACK advances over all three chunks. No real packet was sent or captured.

### 12.2 Part B — compare receiver and network constraints

Predict the smaller window, total bound and additional allowance before viewing the expected answers.

| Scenario | rwnd | cwnd | Already outstanding |
|---|---:|---:|---:|
| Receiver-limited | 2 KiB | 10 KiB | 1 KiB |
| Congestion-window-limited | 16 KiB | 6 KiB | 2 KiB |
| Both equally limiting | 4 KiB | 4 KiB | 3 KiB |

**Expected paper result:** bounds 2, 6 and 4 KiB; additional allowances 1, 4 and 1 KiB respectively. In the second case, increasing `rwnd` to 32 KiB does not change the 6 KiB bound. In the first case, increasing receiver capacity might help if the small advertisement reflects a capacity constraint, but further evidence is necessary.

Draw a feedback arrow from the receiver to the sender labelled receive-window advertisement. Draw a separate path-congestion feedback loop to sender state. Explain why the advertised receiver window is communicated in TCP headers but the congestion window is local sender state.

### 12.3 Part C — optional bounded local connect-timing observation

If you already have suitable, redacted, personally observed direct-loopback curl evidence from lesson 14 or 16, reuse it and mark it as reused. Do not represent it as a new test. Otherwise, if the environment is authorized, perform one fresh GET using the established fixture pattern. If local access, tools or policy are unavailable, use Part D's synthetic example and mark live observation pending. No need to install anything or attempt to bypass restrictions.

**Preflight:** Both terminals must be in the same authorized OS/networking context. Check the installed Python and curl versions using the version commands from earlier lessons. In your private workspace create a new empty fixture folder and place only `index.html` in it with the synthetic text `network-lab-ok`. Verify the exact filename, absence of symlinks and absence of unrelated files. Do not serve a home, repository, Downloads or shared directory. Use the same server/client namespace; do not create a VM or bridge to complete this step.

Check the chosen high port using an available local inspection command. These are read-only displays; only inspect the chosen local port and do not save unrelated entries.

| Platform | Listener inspection |
|---|---|
| Windows PowerShell | `netstat -ano -p tcp` (inspect only exact local port 8765) |
| Linux | `ss -ltn` |
| macOS | `lsof -nP -iTCP:8765 -sTCP:LISTEN` (if available) |

If the port belongs to another process, do not stop or probe it. Choose another allowed unused high port, e.g. 8766, and consistently substitute it in all commands and checks. If you cannot determine ownership or verify the new listener scope, do not proceed. The initial port check is advisory, as availability can change before binding.

In terminal A, verify you are inside the synthetic fixture folder (`pwd` in a POSIX shell, `Get-Location` in PowerShell). Start only your own temporary server, using whichever trusted installed interpreter is available:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

On Windows PowerShell, use `py -3 -m http.server 8765 --bind 127.0.0.1` or `python -m http.server 8765 --bind 127.0.0.1` instead. Keep it in the foreground. Do not use wildcard, LAN or forwarded addresses. If binding fails, record the actual error; stop on unexpected scope or policy problems. Python's development HTTP server is not production infrastructure.

In terminal B, verify the expected `127.0.0.1:8765` TCP listener using the appropriate inspection command. If the listener cannot be verified, stop your own fixture and mark the activity blocked. From a private notes directory outside the served folder, run one small GET. On Windows replace `curl` with `curl.exe` to avoid alias ambiguity.

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --silent --show-error --write-out '\nstatus=%{http_code} dns=%{time_namelookup} connect=%{time_connect} first_byte=%{time_starttransfer} total=%{time_total}\n' http://127.0.0.1:8765/index.html
```

`--disable` is first to avoid automatic loading of personal curl configuration for this synthetic local request. `--noproxy '*'` is limited to this explicit loopback fixture, never to bypass required public or organizational proxy policy. If the local bypass is prohibited, use the synthetic fallback. `--connect-timeout 3` limits the connection phase and `--max-time 10` limits the operation. The command displays only the synthetic body and selected cumulative timing fields. Do not add verbose logs, credentials, other targets or automatic retries.

Expected on a functioning fixture: body marker `network-lab-ok`, HTTP 200, and curl exit 0. Record the actual result, not the expected result. Immediately record the native exit status (`$LASTEXITCODE` in PowerShell, `echo $?` in a POSIX shell). If it fails, record the error and stop rather than repeatedly probing the port. If a tool is missing, mark the relevant observation unavailable.

Then stop your own server in terminal A with Ctrl+C and verify its listening socket is absent. TIME-WAIT entries are not listeners. If a new owner appears on the port, do not contact or terminate it. Remove only your own synthetic fixture files if desired. Keep minimal redacted notes. No settings changes are necessary.

### 12.4 Part D — synthetic timing fallback and interpretation

The following data are invented for analysis. They are not a packet capture or actual curl output.

```text
status=200 dns=0.000020 connect=0.000200 first_byte=0.001000 total=0.001400
exit status: 0
response body: network-lab-ok
```

All timing fields are cumulative seconds from the operation start. Under the stated fresh direct TCP loopback assumptions:

```text
connect timing = 0.000200 s = 0.200 ms
approximate interval after name-lookup phase to connect =
  0.000200 - 0.000020 = 0.000180 s = 0.180 ms
interval after connect to first response byte =
  0.001000 - 0.000200 = 0.000800 s = 0.800 ms
interval after first byte until completion =
  0.001400 - 0.001000 = 0.000400 s = 0.400 ms
```

There was no ordinary external DNS lookup required for the numeric-loopback target; a small nonzero name-lookup field can reflect local processing. These differences are not wire-level handshake timing, not pure server execution time, and not window measurements. TLS is absent in this plain HTTP example. Do not generalize the timing to remote paths, proxied connections or reused sessions. If you collected actual timings in Part C, apply the same reasoning only when the assumptions match your observation. A single duration cannot establish path congestion or receiver limitation.

### 12.5 Record evidence and verify understanding

In L17 of `learning-notes.md`, record the handshake sketch, loss timeline, window comparison, timing arithmetic and limitations. Use O for actual observed tool results, I for a mechanism inferred from observations, S for synthetic examples, U for unavailable observations. Do not label the predicted packet fields, receive window or congestion window as observed: this exercise does not inspect them.

| Entry | Evidence to retain | Classification |
|---|---|---|
| Handshake sequence | Invented ISNs and arrows | S |
| Missing-segment exercise | Calculated cumulative ACKs | S |
| Window scenarios | Input and computed bound/allowance | S |
| Connect timing | Actual redacted output if performed; otherwise fallback | O or S, as appropriate |
| Transport mechanism | Explanation consistent with the observed context | I if inferred from actual evidence |
| Actual SYN fields, rwnd and cwnd | Not inspected | U |
| Cleanup | Actual state of own fixture; not applicable for paper-only work | O or U/not applicable |

Do not publish assigned interface addresses, full socket listings, process details or unrelated local paths. Include tool versions, date, expected versus actual result and any environment restriction in your private record. A paper-only exercise can verify conceptual reasoning, not live execution or learner completion of the later mandatory project.

## 13. Independent practice

Attempt each exercise without reading the solution. Draw the timelines by hand, write the assumptions beside each calculation and explain the result in your own words. These are synthetic exercises, not observed network behavior.

### Exercise 1 — establish a new connection

A client chooses ISN 700 and a server chooses ISN 2400. Assume the ordinary loss-free handshake with no data.

1. Write the three segments with flags, direction, sequence and applicable ACK fields.
2. State the next data sequence position in each direction.
3. If the client sends 80 bytes immediately afterward, calculate the server's next cumulative ACK after receiving them.
4. Explain whether the handshake establishes the server's HTTPS identity.

### Exercise 2 — locate and repair a gap

The receiver expects byte 1001. Three 200-byte data segments are sent at sequence positions 1001, 1201 and 1401. The second is delayed and the third arrives before it. Assume the first and third are accepted, the third is buffered, and ACKs are sent as described in the simple model.

Draw the sequence and calculate the cumulative ACK after each arrival, including the delayed second segment. What can be inferred about loss before the delayed segment arrives? What is the number of unique bytes received once the gap is filled?

### Exercise 3 — sliding window and slow consumption

The receiver expects byte 5000 and advertises 1000 B. It receives 300 contiguous bytes, and the application consumes none. In the simplified fixed-right-edge buffer model, determine the ACK, advertised window size and exclusive right edge. Then the application frees 400 B and the receiver advertises the additional capacity; compute the updated window and right edge. Assume sufficient previously buffered bytes for that consumption.

### Exercise 4 — compare `rwnd` and `cwnd`

For each synthetic snapshot, determine the idealized outstanding-data bound, additional allowance and smaller window.

| Case | rwnd | cwnd | F |
|---|---:|---:|---:|
| A | 12 KiB | 20 KiB | 5 KiB |
| B | 48 KiB | 16 KiB | 10 KiB |
| C | 8 KiB | 4 KiB | 5 KiB |

Case C models existing outstanding bytes exceeding a newly reduced congestion allowance; already transmitted data cannot be recalled. Assume the receiver-window value is a consistent advertisement for this simplified example. Which change to `rwnd` alone would raise the bound in A? Would doubling `rwnd` help B under the model?

### Exercise 5 — congestion growth and feedback

A toy Reno-like controller begins with `cwnd = 3 MSS`, `ssthresh = 12 MSS` and an ample receive window. The segment size is 1200 B. Assume each loss-free slow-start round doubles the window and each congestion-avoidance round increases it by one MSS. Switch phases at the threshold.

Calculate `cwnd` in MSS and bytes after each of four successful feedback rounds. Then explain qualitatively why congestion feedback may reduce the allowance and why you cannot assume the exact numerical reduction for a real operating system.

### Exercise 6 — rates and reuse

A sustained flow has a simplified outstanding-data bound of 32 KiB and RTT 40 ms. Calculate the illustrative window-limited rate in decimal MB/s and Mbit/s. If the bottleneck capacity is 4 Mbit/s, can the useful rate reach the calculated window-based value solely by enlarging receiver buffers?

A second scenario has four sequential requests, a hypothetical TCP setup cost of 25 ms per fresh connection and no overlapping setup. Compare the total setup contribution for four fresh connections with one reused connection. State two caveats.

### Exercise 7 — graceful close and reset

Peer A has no more data; its next sequence is 7001. Peer B's next sequence is 3001. Assume an orderly close with no additional data, no lost segments and separate ACKs. Draw the FIN/ACK exchange in both directions and state the next sequence positions after FIN. Explain why B may still send data after A's FIN in a different real scenario. Compare the meaning of a reset with the meaning of a successful application transaction.

### Exercise 8 — interpret incomplete evidence

A synthetic direct-loopback curl transfer reports:

```text
status=200 dns=0.000030 connect=0.000250 first_byte=0.002000 total=0.002500
exit status: 0
```

Calculate the approximate interval after the name-lookup phase to connection completion, then from connection completion to first response byte, then from first response byte to transfer completion. A teammate claims the 1.75 ms interval proves exactly 1.75 ms of model inference, that three TCP packets were captured and that the congestion window was 16 KiB. Evaluate each claim. What useful evidence does the transfer supply instead?

### Solution guide — consult only after attempting

**1.** Client → server SYN seq=700; server → client SYN-ACK seq=2400 ack=701; client → server ACK seq=701 ack=2401. First data positions are 701 and 2401. The 80 bytes occupy 701–780, so ACK=781. The handshake does not authenticate HTTPS identity; that is a separate TLS identity-validation responsibility.

**2.** First arrival covers 1001–1200; ACK=1201. Third covers 1401–1600 and is buffered; ACK remains 1201. Delayed second fills 1201–1400, so cumulative ACK=1601. Before the gap is filled, the missing data might be delayed or lost; the observations do not establish permanent loss. Unique data = `3 × 200 = 600 B`.

**3.** Initial exclusive right edge `5000 + 1000 = 6000`. After receiving 300 bytes, ACK=5300 and window=700 B; right edge stays 6000. After freeing and advertising 400 additional bytes, window=1100 B and exclusive right edge `5300 + 1100 = 6400`. ACK stays 5300 because reading buffered bytes does not itself change contiguous reception. This is a toy capacity model, not an exact OS window-update rule.

**4.** A: bound 12 KiB, allowance 7 KiB, receiver window smaller. Raising `rwnd` above 12 KiB toward 20 KiB increases the bound, up to 20 KiB if `cwnd` stays unchanged. B: bound 16 KiB, allowance 6 KiB, congestion window smaller; doubling the receive window does not change the bound. C: bound 4 KiB, allowance 0, congestion window smaller; the 5 KiB already outstanding is not recalled.

**5.** Initial 3 MSS = 3600 B. After rounds 1–4: 6 MSS = 7200 B; 12 MSS = 14,400 B; 13 MSS = 15,600 B; 14 MSS = 16,800 B. A congestion controller adapts to congestion signals or loss evidence and may reduce the window; the real response depends on the algorithm and recovery event. The exercise does not predict actual congestion state.

**6.** `32 × 1024 / 0.040 = 819,200 B/s = 0.8192 MB/s = 6.5536 Mbit/s`. A 4 Mbit/s bottleneck is below that value, so increasing receive capacity alone cannot make the useful rate reach 6.5536 Mbit/s through that bottleneck. Four setups contribute `4 × 25 = 100 ms`; one contributes 25 ms; difference 75 ms. Caveats include TLS, DNS, concurrency, connection failure, idle expiration and application timing. The stated assumptions are necessary for the calculation.

**7.** A → B FIN seq=7001; B → A ACK=7002; B → A FIN seq=3001; A → B ACK=3002. A's next position after FIN is 7002; B's is 3002. One-direction FIN allows the other direction to continue until it also closes. Neither a FIN nor a reset establishes whether application work was committed; a reset can abort a transport connection despite previously completed work.

**8.** `0.000250 − 0.000030 = 0.000220 s = 0.220 ms`; `0.002000 − 0.000250 = 0.001750 s = 1.750 ms`; `0.002500 − 0.002000 = 0.000500 s = 0.500 ms`. The first-byte interval includes request/response handling and other local and communication work; it is not pure model inference. No packet capture occurred and no window size was observed. The synthetic record depicts a completed HTTP transfer and client-side cumulative timings consistent with an established direct TCP connection. It does not prove an actual live result.

## 14. Common misconceptions and corrections

| Misconception | Correct engineering reasoning |
|---|---|
| A TCP connection reserves a physical path. | A connection is logical endpoint state; many flows share network resources and routes may change. |
| SYN and FIN contain one byte of application data. | They each consume a sequence-space position even without application payload. |
| An ACK number identifies a packet number. | It represents cumulative progress in the peer's byte sequence space. |
| A pure ACK advances the sender's byte sequence. | It does not consume sequence space. |
| Every data segment produces exactly one ACK. | ACKs can be delayed, cumulative or piggybacked. |
| Later received bytes can always be delivered past a gap. | TCP exposes an ordered byte stream; out-of-order bytes may be buffered while waiting for the gap. |
| A duplicate ACK always proves a packet was dropped. | Reordering and other circumstances may produce duplicate ACKs; loss is inferred using recovery rules. |
| TCP guarantees a transfer eventually succeeds. | Connections can fail and applications must handle failures. |
| A TCP ACK proves the receiving application completed its task. | It is transport progress, not application completion or durable storage. |
| `rwnd` and `cwnd` are the same window. | The receiver advertises one; the sender maintains the other for congestion control. |
| `cwnd` is the actual free space in a router queue. | It is sender-side algorithm state, not a router measurement. |
| A zero receive window means the connection is closed. | Ordinary new data waits in that direction; window probes and updates can allow progress. |
| Increasing the receive buffer always fixes slow downloads. | Other constraints include congestion window, path capacity, RTT and application supply. |
| TCP always starts at one MSS and doubles exactly each RTT. | Initial windows and growth depend on algorithm, ACK behavior, limits and history. |
| Every loss always halves the congestion window. | Timeout and recovery behaviors differ by algorithm and event. |
| A small `cwnd` proves the network is currently congested. | It can also reflect startup, historical feedback or other algorithm state. |
| The window size is a transmission rate. | Windows count bytes; rate also depends on time and other constraints. |
| A TCP FIN proves an operation succeeded. | FIN ends one sending direction in an orderly way, not a business transaction. |
| A timeout proves the server did no work. | Remote processing may continue or have completed without the client receiving confirmation. |
| A successful curl connect measurement captures SYN and ACK fields. | It reports elapsed client-side connection completion; the actual segment fields are unobserved. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes assessment

Answer all questions independently, then compare with the answer cues. Each is worth four suggested points: one for the main concept, one for the mechanism or calculation, one for an example or distinction, and one for an appropriate limitation. This is a formative self-check, not the module's official assessment contract.

| # | Question |
|---|---|
| 1 | Why does TCP use connection state instead of treating each arriving segment as unrelated? |
| 2 | Draw SYN, SYN-ACK and ACK for client ISN 100 and server ISN 900. What are the next data positions? |
| 3 | A segment carries 75 bytes starting at sequence 300. What is the next cumulative ACK if received contiguously? Does a pure ACK consume sequence space? |
| 4 | Why can a cumulative ACK stay unchanged when later bytes arrive? How can SACK help? |
| 5 | Contrast RTO-based recovery and the classic fast-retransmit idea. What does a repeated ACK not prove? |
| 6 | What is `rwnd`, how is it communicated, and what can happen if it reaches zero? |
| 7 | What is `cwnd`, where is it maintained, and why does a receiver-buffer increase not solve all path congestion? |
| 8 | If `rwnd=8 KiB`, `cwnd=4 KiB`, and 2 KiB is outstanding, compute the simplified bound and additional allowance. |
| 9 | Compare slow start with classic congestion avoidance, and explain why the idealized growth is not a universal algorithm. |
| 10 | Contrast FIN, RST and a client request deadline. Does any alone prove business success or rollback? |
| 11 | Explain what a successful direct-loopback connect timing establishes and what it cannot show. |
| 12 | Describe how connection reuse and backpressure affect an AI streaming or inference service. Why does an ACK not prove model processing? |

### 15.2 Answer cues

| # | Expected core reasoning |
|---|---|
| 1 | Independent byte sequence spaces, peer progress and connection-specific state support ordered delivery and recovery. Connection state does not reserve a physical path. |
| 2 | SYN seq100; SYN-ACK seq900 ack101; ACK seq101 ack901. Next data positions 101 and 901. Assumes no handshake payload. |
| 3 | `300 + 75 = 375`; ACK=375 if the range extends the contiguous prefix. A pure ACK consumes no sequence position. |
| 4 | Later bytes do not fill the missing earlier range. SACK can report out-of-order received blocks without advancing the cumulative ACK across the gap. |
| 5 | RTO reacts to missing progress after the transport timer; classic fast retransmit can use three qualifying duplicate ACKs. Repeated ACKs do not establish exact loss cause. |
| 6 | Receiver-advertised acceptance range, communicated through TCP window information. Zero limits ordinary new data; probing and later window updates can support progress. |
| 7 | Sender-side congestion allowance responding to feedback; path capacity or congestion can constrain the sender independently of receiver capacity. |
| 8 | Bound 4 KiB; additional allowance 2 KiB, under the simplified normal-send assumptions. |
| 9 | Slow start can grow rapidly; classic avoidance grows more cautiously, roughly one MSS per RTT in the stated model. Algorithms, feedback and limits vary. |
| 10 | FIN orderly directional closure, RST abort/rejection, deadline an application's waiting constraint. None alone determines business outcome. |
| 11 | Local client elapsed timing to connection completion in the stated context; not a packet trace, actual `rwnd`/`cwnd`, WAN RTT or server execution measurement. |
| 12 | Reuse can avoid repeated connection setup; slow consumption can create backpressure; ACK only confirms TCP progress, not inference or display completion. |

Suggested checkpoint: at least 40/48 points and no critical misconception about ACK meaning, window roles, or diagnostic evidence. If below this, revisit the corresponding sections and answer with fresh synthetic examples. Do not mark a learning objective as mastered merely because you read its solution. The module's project and overall assessment remain separate.

### 15.3 Mastery checklist

- [ ] I can draw the normal three-way handshake without notes and calculate both first data positions.
- [ ] I can calculate byte ranges and cumulative ACKs, including a missing segment.
- [ ] I can explain why TCP retransmission is not an application retry and why ACKs do not prove task completion.
- [ ] I can explain the receive buffer, advertised window, sliding window and zero-window intuition.
- [ ] I can explain the congestion window, path queues and congestion feedback independently of the receive window.
- [ ] I can compute the smaller window and remaining idealized allowance, including an already-outstanding-data case.
- [ ] I can compare slow start, congestion avoidance and loss recovery without assuming universal numerical behavior.
- [ ] I can explain normal FIN closure, reset and timeout distinctions.
- [ ] I can interpret a local timing result or clearly labelled fallback without claiming a packet capture or unmeasured window values.
- [ ] I can connect the concepts to persistent API connections, streaming and distributed worker traffic and record remaining gaps in L17.

### 15.4 Remediation guide

If handshake or ACK arithmetic is incorrect, revisit sections 3–4 and draw a new sequence beginning at client ISN 50 and server ISN 400. If window reasoning is incorrect, revisit sections 5–8 with a new receiver-limited and congestion-window-limited scenario. If latency or unit conversion is incorrect, revisit lesson 14. If local-tool evidence is misinterpreted, revisit lessons 11 and 16 and classify observations using the O/I/S/U convention. If authorization or cleanup requirements cannot be met, use the synthetic fallback and leave live practical evidence pending. Do not perform additional network tests just to obtain a desired outcome.

## 16. Summary and next learning boundary

TCP connection establishment synchronizes two independent sequence spaces. SYN and FIN each occupy one sequence position; ordinary data consumes one per byte, and a pure ACK does not consume sequence space. Cumulative acknowledgments track contiguous receive progress, not application processing. Recovery can fill gaps, while the sender and receiver use feedback to regulate data flow.

The receiver-advertised window protects receiving capacity; the congestion window limits outstanding data according to sender-side congestion-control state. In the simple normal-send model, the smaller window bounds outstanding data. Slow start, congestion avoidance and recovery describe a feedback process, not a fixed formula applicable to every implementation. Reliable communication can still fail, and application retries require their own correctness and safety semantics.

The final theoretical lesson connects the earlier network layers, addressing, routing, name resolution, transport, sockets, HTTP, TLS, performance, security and diagnostics. Its optional local observation is deliberately narrow; the later guided laboratory integrates the authorized local and public request traces, evidence recording, independent practice and project evaluation. No advanced congestion algorithm implementation, packet capture, traffic shaping or production tuning is required at this stage.

**Next scheduled file — laboratory phase:** `Labs/README.md`. Before beginning it, record your L17 mastery results and any remaining conceptual or practical gaps. Finishing the theoretical lessons does not by itself establish module mastery or completion of the laboratory/project requirements.
