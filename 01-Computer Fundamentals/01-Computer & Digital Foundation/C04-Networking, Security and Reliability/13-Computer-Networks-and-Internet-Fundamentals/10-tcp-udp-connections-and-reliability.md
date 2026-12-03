# 10 — TCP, UDP, Connections and Reliability

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `10-tcp-udp-connections-and-reliability.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** Once an application knows where to send data, what communication guarantees does the transport protocol supply, and what must the application still do to make its operation reliable?

**Study method:** Predict → draw → calculate → explain → verify → correct. Record your work in entry L10 of `learning-notes.md`. All addresses, ports, timelines, byte sequences and results in this lesson are synthetic (S). They are not packet captures or measured network behavior. The activities require only paper or an existing text editor; no public requests, code execution, new installations, packet capture, socket creation, network configuration or privileged operations are required.

## 1. Learning objectives and prerequisite readiness

By completion, you should be able to:

- Explain the transport layer's responsibilities and its relationship with IP and applications.
- Identify transport endpoints and distinguish TCP and UDP port contexts.
- Contrast connection-oriented TCP with connectionless UDP.
- Explain TCP's ordered byte stream and UDP's message-preserving datagram interface.
- Draw an introductory TCP connection establishment and data-delivery sequence.
- Explain sequence numbers, cumulative acknowledgments, checksums, retransmission, buffering and basic flow-control intuition.
- Reason about lost, reordered and duplicated data without treating illustrative timelines as implementation guarantees.
- Explain why a TCP receiver must reconstruct application messages and why a UDP datagram can be truncated.
- Distinguish transport reliability from application correctness, durable completion and security.
- Select a transport or higher-level protocol based on requirements instead of assuming UDP is faster or TCP is always appropriate.
- Explain why QUIC can offer reliable streams over UDP and classify failures using evidence.

### 1.1 Readiness check

| Prior learning | What to recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | A byte contains eight bits; arithmetic with bytes, seconds and percentages. |
| Lesson 04 | Application, transport, Internet and link layers; encapsulation; a message need not equal one packet. |
| Lesson 05 | IP addresses identify network-layer endpoints; IPv4 and IPv6 address representation. |
| Lessons 06–07 | Loopback, address scope, routing and next-hop selection. |
| Lesson 09 | Name resolution supplies candidate addresses but does not establish a transport connection. |

Before proceeding, answer: (1) What does IP forwarding use to select a route? (2) Does resolving an A record prove a service is reachable? (3) What does encapsulation mean? (4) How many bits are in four bytes? Answers: destination IP and routing information, subject to policy; no; carrying higher-layer data in lower-layer protocol units with control information; 32 bits. Revisit the corresponding lesson if needed.

**Scope boundary:** This lesson previews ports and connection state, application framing, timing, TLS, and TCP control mechanisms. Detailed socket programming and listeners belong to lesson 11; HTTP to lesson 12; TLS to lesson 13; latency and timeouts to lesson 14; diagnostics to lesson 16; detailed introductory handshake, flow control and congestion control to lesson 17. Advanced transport algorithms, kernel tuning, packet analysis and distributed transaction implementation are deferred.

## 2. Why the transport layer exists

Imagine a computer with a browser, a file-sync client and an AI application running at the same time. Each may contact remote services. Delivering an IP packet to the computer does not by itself identify which application should receive its data. The receiving system also needs a way to distinguish different conversations and to interpret the service contract those conversations use.

The **transport layer** supplies communication services to applications across an IP network. TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are two widely used transport protocols. Both use port numbers; their behavior is different.

```text
Host A                                             Host B
+----------------------+                           +----------------------+
| Application process  |                           | Application process  |
+----------+-----------+                           +-----------+----------+
           | requests transport service                         ^
+----------v-----------+                           +-----------+----------+
| TCP or UDP           |     logical peer service  | TCP or UDP           |
+----------+-----------+                           +-----------+----------+
           |                                                    ^
+----------v-----------+       routed IP path      +-----------+----------+
| IP                   |-------------------------->| IP                   |
+----------+-----------+                           +-----------+----------+
           | link framing at each hop                           ^
           +------ network interfaces and intermediate links ---+
```

This diagram shows logical responsibilities, not a literal hardware layout. Actual data passes through operating-system networking components, buffers and interfaces. The two transport endpoints interpret each other's protocol information; intermediate routers normally forward using IP information. Firewalls, NAT devices and proxies may inspect or alter transport information, so do not assume every path is transparent.

### 2.1 Endpoints and multiplexing

A **port** is a 16-bit transport identifier. There are 2^16 = 65,536 numeric values, from 0 to 65,535, but not every value is an ordinary usable service port. TCP and UDP have distinct port contexts. An application uses operating-system communication objects called sockets; the OS associates incoming traffic with appropriate sockets according to protocol, addresses, ports and other relevant state.

A simplified transport endpoint is an IP address plus port in a specified protocol context. A TCP connection can be described by the pair of endpoints (source IP, source port, destination IP, destination port), together with the transport protocol and network context. This is an introductory model; detailed binding and socket matching are taught next.

```text
Synthetic TCP example:
Client 192.0.2.10:51000  <-------->  Server 198.51.100.20:8080
Client 192.0.2.10:51001  <-------->  Server 198.51.100.20:8080
```

These are two distinguishable TCP conversations in the stated network context, even though the server address and port are identical. The addresses belong to documentation ranges; never contact them for this exercise. A port is not itself a process, a physical connector or a guarantee that the named application is present.

### 2.2 IP delivery versus transport service

IP provides packet delivery across interconnected networks without a universal guarantee of arrival, order, or a fixed delay. Packets may be dropped, delayed, reordered or duplicated. TCP builds an ordered stream service on top of that substrate. UDP provides a comparatively small datagram service without implementing those reliability mechanisms itself.

An analogy: IP is a delivery network that attempts to carry individual envelopes to an address. UDP gives the application separate envelopes. TCP provides a numbered sequence of bytes and manages recovery so the receiving application can read the sequence in order. This analogy is limited: TCP numbers bytes rather than application envelopes, and neither protocol promises that a recipient completed a business action.

## 3. Two transport delivery contracts

A **delivery contract** describes the behavior an application can expect from the transport service. It does not promise that every physical transmission succeeds.

| Property | TCP | UDP |
|---|---|---|
| Basic application abstraction | Ordered byte stream | Individual datagrams |
| Connection establishment | Normally establishes shared endpoint state before ordinary data exchange | No UDP protocol handshake required |
| Application message boundaries | Not preserved | Preserved for received datagrams, subject to API buffer handling |
| Loss recovery | Transport detects missing data and attempts recovery | No built-in retransmission in base UDP |
| Order | In-order delivery of stream bytes | Arrival order may differ from sending order |
| Duplicate handling | Duplicate stream bytes suppressed by transport | Duplicate datagrams possible |
| Error detection | TCP checksum | UDP checksum, with protocol-specific exceptions |
| Receiver protection | Built-in flow control | No TCP-style receiver-advertised window in base UDP |
| Network congestion | Built-in congestion control | Higher-layer protocol/application must use suitable controls |
| Header baseline | 20 bytes without options | 8-byte base header |
| Encryption and authentication | Not supplied merely by choosing TCP | Not supplied merely by choosing UDP |
| Failure | Connection may fail, leaving data or application outcome uncertain | Datagram may disappear without explicit delivery feedback |

**Connection-oriented** means the protocol maintains state for a conversation, including information that coordinates delivery. It does not mean a dedicated physical circuit has been created. **Connectionless** means sending a UDP datagram does not require a UDP connection-establishment exchange. A UDP socket may still be locally associated with a peer by an operating-system API; that is not a TCP-style network handshake.

A useful rule: select a protocol by the guarantees required at the application boundary, then evaluate latency, throughput, implementation complexity, security and deployment constraints. A protocol name alone cannot determine which design is best.

## 4. TCP — the ordered byte stream

### 4.1 What TCP supplies and why it matters

TCP gives two endpoints a bidirectional stream abstraction. Within each direction, data successfully delivered to the receiving application is ordered according to the original stream and is not repeated as a result of network retransmissions. The application sees a sequence of bytes rather than a sequence of network packets.

This service is valuable for transferring text, API messages, database protocol exchanges and files whose correct interpretation depends on receiving the intended bytes in order. TCP does not ensure that a connection survives every failure or that a remote program consumes, stores or acts on all data. Applications must handle incomplete transfers and errors.

### 4.2 Connection establishment preview

In an ordinary TCP connection establishment, one endpoint initiates and the other responds. The three-way handshake synchronizes initial sequence-number spaces and establishes communication state. It is shown here only at introductory depth.

```text
Client TCP                                   Server TCP
    |                                             |
    |--------------- SYN ------------------------>|
    |<-------------- SYN + ACK ------------------|
    |--------------- ACK ------------------------>|
    |                                             |
    |<========== bidirectional byte stream ======>|
```

SYN indicates sequence synchronization; ACK acknowledges sequence progress. The connection does not reserve bandwidth or verify application authorization. A successful handshake with a TCP endpoint does not prove that the server has a healthy model, a working database, a valid TLS identity or a successful API operation. The complete sequence-number example and control details are in lesson 17.

A failed connection establishment may reflect an absent listener, incorrect address, filtering, route failure, delayed traffic or another condition. A symptom alone rarely establishes the cause.

### 4.3 From application writes to network segments

A sending application hands bytes to a socket. The transport implementation manages queued data, splits or combines bytes into suitable TCP segments and passes them to IP. A TCP segment has a header with control information, including ports and sequence/acknowledgment information, and may have data.

At the destination, IP passes appropriate data to TCP. The receiver checks the segment, associates it with the connection, manages sequence state and queues bytes for the receiving application. The two directions have independent sequence spaces.

```text
Application writes             Transport representation (one possibility)
    "AB"      "CD"         -->  segment containing ABCD

                              or segment AB followed by segment CD
                              or other valid segmentation

Receiving application         One possible sequence of reads
    "A"       "BCD"        <--  ordered stream ABCD
```

The application's write boundaries are not part of TCP's byte-stream contract. Neither the number of sends, number of segments nor number of receives necessarily matches. A receiving application may read only some currently available bytes. It must continue reading and interpret the bytes using its own message format.

A successful local write usually means that some data was accepted for transmission by the local system according to the API's semantics. It is not a delivery receipt from the remote application. Exact return values and blocking behavior depend on the operating system and programming API.

### 4.4 Application framing — reconstructing messages

**Framing** at the application layer means defining how a receiver determines where each meaningful message begins and ends. It is different from Ethernet link-layer framing.

Three introductory approaches:

| Approach | Example | Limitation or consideration |
|---|---|---|
| Fixed length | Every record is exactly four bytes | Only suitable when message length is fixed or otherwise defined |
| Delimiter | Each text record ends in a newline | Delimiter must be unambiguous; escaping or another rule may be necessary |
| Length prefix | Length field followed by that many payload bytes | Receiver must validate length and handle partial fields and bodies |

Worked delimiter example (ASCII bytes): two logical messages `AB\n` and `CD\n` form the stream `AB\nCD\n`, where `\n` denotes a single newline byte. The receiver might get `A`, then `B\nC`, then `D\n`. A parser keeps unfinished bytes in a buffer until a complete delimited record is available. It emits `AB` and `CD` in order. Without the delimiters or a different agreed framing scheme, the four bytes `ABCD` do not tell the receiver whether there were one, two or four original messages.

Length prefixes also require limits: blindly allocating memory according to an untrusted claimed size is unsafe. Production parsers validate sizes and handle incomplete or malformed records. No parser implementation is required in this lesson.

## 5. How TCP handles loss, reordering and duplication

### 5.1 Sequence numbers and acknowledgments

TCP tracks positions in each byte stream using sequence numbers. A cumulative acknowledgment identifies the next sequence number expected for contiguous data. Acknowledgment of a position therefore indicates progress at the receiving TCP endpoint, not execution of an application operation.

Use simplified sequence numbers beginning at 1000 after a connection has already been established. Ignore wraparound, options, delayed ACK timing and handshake sequence consumption for this exercise.

| Segment label | Data | Sequence range | Next expected if all earlier data arrived |
|---|---|---|---:|
| S1 | `AB` | 1000–1001 | 1002 |
| S2 | `CD` | 1002–1003 | 1004 |
| S3 | `EF` | 1004–1005 | 1006 |

Suppose S1 arrives, S2 is lost and S3 arrives. A receiver that buffers S3 can acknowledge the contiguous prefix ending before the gap (ACK 1002). TCP may use additional acknowledgment information to report non-contiguous data, but the cumulative acknowledgment cannot advance past the missing bytes until the gap is filled.

```text
Sender                                  Receiver TCP
  |--- S1: AB, seq 1000 ------------------>| contiguous AB
  |<-------------------------- ACK 1002 --|
  |--- S2: CD, seq 1002 ---X                | missing CD
  |--- S3: EF, seq 1004 ------------------>| buffers EF in this example
  |<-------------------------- ACK 1002 --| gap remains
  |          ... loss recovery ...         |
  |--- retransmitted CD, seq 1002 -------->| fills gap
  |<-------------------------- ACK 1006 --| contiguous ABCDEF
```

The application may read `AB` before recovery, but it cannot receive `EF` ahead of `CD` as part of the same ordered TCP stream. After recovery it can read the remaining contiguous bytes, potentially in multiple reads. Actual acknowledgment frequency, recovery triggers, segment sizes and buffer behavior vary. This trace is one valid teaching scenario, not a fixed timing rule.

### 5.2 Retransmission and duplicate suppression

When a sender determines that data has probably been lost, it can retransmit missing byte ranges. Detection may use acknowledgment feedback and retransmission timers. An acknowledgment itself can be lost or delayed, so retransmission does not always mean the original data segment was lost. TCP can identify already received stream positions and avoid exposing duplicate bytes solely because of retransmission.

For example, if `CD` arrived but its acknowledgment was lost, a later retransmission of the same bytes should not insert another `CD` into the receiving stream. A new application request, however, is new stream data; TCP does not know whether it duplicates a business request.

### 5.3 Checksums and corruption

TCP uses a checksum to help detect corruption. Its calculation covers transport information, data and selected IP context through a pseudo-header. The pseudo-header is conceptual checksum input, not an additional transmitted TCP header. If a segment fails the applicable validation, it is not accepted as valid stream data. Recovery mechanisms may subsequently supply the missing bytes.

A checksum is not encryption, a cryptographic authenticity guarantee or perfect error detection. A valid checksum does not identify an authorized sender or prove that the application data is meaningful. TLS and application-level integrity checks address different requirements.

### 5.4 Flow control versus congestion control — preview

A receiver can consume data more slowly than the sender produces it. TCP uses a receiver-advertised window to constrain the amount of outstanding data in relation to receiver buffering. This is **flow control**. The sender also manages its sending behavior in response to network conditions; this is **congestion control**.

```text
Fast sender --> network path --> slow receiver
                ^                 ^
                |                 |
       congestion control      flow control
       protects shared path    protects receiver capacity
```

Both can limit sending; neither makes delay disappear. Application-level backpressure (limiting how quickly work is accepted or produced) is yet another mechanism. Lesson 17 develops the windows, handshake and recovery intuition in detail.

## 6. UDP — independent datagrams

### 6.1 What a datagram is

UDP offers an application a message-oriented transport service. A datagram contains a UDP header and a payload. The base header has source port, destination port, length and checksum fields, each 16 bits long. A sender can submit a datagram without first establishing TCP-like shared connection state.

```text
Application message A --> [UDP header | A] --> IP --> network
Application message B --> [UDP header | B] --> IP --> network
Application message C --> [UDP header | C] --> IP --> network
```

A successfully received datagram retains its own boundary at the ordinary UDP socket interface. Unlike TCP, the receiving application is not presented with a merged, ordered byte stream of all datagrams. A datagram may still be lost, duplicated, reordered or truncated by an insufficient receive buffer. Actual APIs report truncation differently; some discard excess bytes and some expose a flag or error. A later read does not ordinarily retrieve the remainder as if UDP were a stream.

The UDP length includes the base header and data in ordinary UDP operation. Large datagrams may be fragmented at the IP layer or fail to traverse a path. Do not assume every UDP datagram fits one physical frame or use maximum theoretical message sizes as practical targets. Modern UDP extensions and special cases are outside this foundational model.

### 6.2 Loss and reordering comparison

Use the same three pieces as in section 5, now as three independent UDP datagrams. Suppose the application includes its own labels 1, 2 and 3 in its message format.

```text
Sender                                        Receiver application
  |--- datagram 1: AB -------------------------->| message 1: AB
  |--- datagram 2: CD -------X                    | no message 2
  |--- datagram 3: EF -------------------------->| message 3: EF
```

The receiver can process message 3 even when message 2 is absent, if its application logic allows. UDP itself does not detect the missing application label, request retransmission or reorder messages. The application can notice the gap only if its design provides information such as sequence labels, expected counts or a completion protocol. A gap can also be temporary because a datagram may arrive later.

If datagrams arrive in the order 3, 1, 2, a UDP application may receive them in that order. It must decide whether to reorder, discard old data, wait, request replacement or process arrivals immediately. For live telemetry, receiving the newest update may be more useful than waiting for a stale one. For a file, silently discarding a missing piece would be unacceptable.

### 6.3 Checksums, flow and congestion

UDP includes a checksum field. Ordinary IPv4 UDP can omit checksum protection using the defined zero value; IPv6 UDP generally requires the checksum, with narrowly specified exceptions. Applications should not interpret a checksum as a security guarantee. UDP does not itself retry failed datagrams, provide ordered delivery or implement TCP-style flow and congestion control. Higher-layer protocols and applications using UDP must handle network load responsibly and implement appropriate controls for their traffic.

UDP is not necessarily faster. It can avoid a TCP-style initial handshake and has a smaller base header, but actual performance depends on the path, application protocol, security handshake, congestion behavior, message sizes, losses and recovery strategy. A poorly designed UDP application may perform worse than TCP and damage shared network performance.

## 7. Worked transport calculations

The following calculations are synthetic teaching models. They are not speed benchmarks or packet captures. Use decimal bytes and seconds unless explicitly stated otherwise. Header sizes are base sizes without options or extensions. Real transports may split data differently, and acknowledgments, IP headers, link overhead, security and retransmissions add further traffic.

### 7.1 Example 1 — Compare base transport overhead

Assume 100 bytes of application data are carried in one TCP segment or one ordinary UDP datagram. TCP has a 20-byte base header; UDP has an 8-byte base header.

```text
TCP: [20 bytes header | 100 bytes data] = 120 bytes
UDP: [ 8 bytes header | 100 bytes data] = 108 bytes
```

Define transport-header overhead as header bytes divided by total transport-unit bytes, multiplied by 100.

- TCP: 20 / 120 × 100 = 16.67% (approximately).
- UDP: 8 / 108 × 100 = 7.41% (approximately).
- Difference in base header size = 20 − 8 = 12 bytes.

This calculation does not show that UDP is 12 bytes faster: bytes measure size, not time. The transport units may also have different application and security overheads. TCP acknowledgments and handshake traffic are not included.

### 7.2 Example 2 — Sequence progress

Assume a TCP stream begins a particular data range at sequence number 5000 and sends three contiguous chunks of 100 bytes each. Ignore wraparound and control flags.

| Chunk | Inclusive sequence range | Cumulative ACK when all bytes through that chunk are present |
|---|---|---:|
| A | 5000–5099 | 5100 |
| B | 5100–5199 | 5200 |
| C | 5200–5299 | 5300 |

If A and C arrive but B is missing, the receiver can acknowledge 5100, not 5300, even if it buffers C. Once B arrives and all 300 bytes are contiguous, the cumulative acknowledgment can advance to 5300.

Check: 5300 − 5000 = 300 bytes. Sequence progress counts stream bytes, not the number of application calls or packets.

### 7.3 Example 3 — Datagram delivery ratio

In a hypothetical trace, an application sends 100 uniquely numbered datagrams. By a defined observation deadline, the receiver has 92 distinct labels, with three additional duplicate arrivals.

- Unique delivered messages = 92.
- Unique messages not observed by deadline = 100 − 92 = 8.
- Unique delivery ratio = 92 / 100 × 100 = 92%.
- Missing-by-deadline ratio = 8 / 100 × 100 = 8%.
- Total received datagram events = 92 + 3 = 95.

Do not calculate delivery ratio as 95%, because that counts duplicates. The missing-by-deadline ratio is not necessarily permanent network packet loss: late arrival or local receive-buffer drops may be involved. A real experiment would need a defined counting method and observation boundary.

### 7.4 Example 4 — Useful data versus retransmitted bytes

Assume a TCP transfer of 3000 distinct application bytes divided, for this example only, into three 1000-byte segments. One segment's payload is retransmitted exactly once. Assume all bytes eventually arrive correctly.

- Unique delivered application bytes = 3000.
- Transmitted TCP payload bytes = 3000 + 1000 = 4000.
- Extra payload relative to original data = 1000 / 3000 × 100 = 33.33%.
- Retransmitted share of transmitted payload = 1000 / 4000 × 100 = 25%.

Both percentages are correct but answer different questions. They exclude headers, control traffic and all lower-layer costs. If this hypothetical transfer finishes in two seconds, application goodput is 3000 / 2 = 1500 B/s = 12,000 bit/s, or 12 kbit/s. It is not 2000 B/s, because the additional retransmitted payload does not deliver new useful bytes. Lesson 14 develops performance measurements.

## 8. Transport reliability versus application reliability

### 8.1 Four separate questions

Suppose a client submits a synthetic inference job to a remote service. The client wants one job to execute, one result to be associated with it, and one billable operation to be counted. Reliable transport alone cannot establish those conditions.

| Layer or stage | Question | Example evidence | What it does not prove |
|---|---|---|---|
| Local socket | Did my local API accept data for sending? | Local send return value | Remote receipt |
| Peer transport | Did the peer TCP receive contiguous bytes? | Relevant acknowledgment | Application parsed or committed work |
| Application | Did the responding service accept or process the request? | Protocol-level response, interpreted according to its contract | Durable completion unless that contract establishes it |
| Business outcome | Was the intended effect completed exactly as required? | Authoritative job status, durable operation record or reconciliation | Every other service is healthy |

An application must define what success means. A transport acknowledgment is not the same as an application receipt; an application receipt is not necessarily a completed inference or a durable database commit. Even a response may be generated by a proxy or intermediate service.

### 8.2 The ambiguous-outcome problem

```text
Client                         Service                   Job store
  |--- request: create job J ---->|                         |
  |                               |--- records J ---------->|
  |                               |<-- success --------------|
  |<-- response ----------------X|  connection fails
  |                               |                         |
  | timeout; outcome unknown      |  J may already exist     |
```

This is a synthetic scenario. If the client receives no response, it cannot determine solely from the timeout whether the request was lost, rejected, still running, completed but not reported, or completed with a response that was lost. Sending the same request again without safeguards may create a second job and incur additional computation or cost.

Useful application-level strategies include stable operation identifiers, server-side duplicate handling, operation-status queries, deadlines, bounded retries with backoff, and reconciliation of uncertain outcomes. An **idempotent** operation has the same intended effect when repeated as when applied once, according to its contract. An idempotency key is a value a supporting service can use to recognize repeated attempts at the same logical operation. Merely attaching such a key does not create idempotency; server support, persistence, scope and retention matter.

For HTTP, retry rules depend on method semantics and the particular API contract. Do not automatically retry a non-idempotent request unless the client has a sound basis that repeating it is safe or knows the first request was not applied. Detailed HTTP methods are in lesson 12.

### 8.3 Reliability has a cost

Retransmission requires additional traffic and can delay later data in an ordered stream. Waiting for every missing item can increase latency. Retrying at several layers can multiply load if each layer independently makes repeated attempts. Some real-time applications accept bounded loss or discard outdated updates to meet a deadline, whereas correctness-sensitive operations require complete and validated data. Reliability is a design requirement, not a single yes/no feature.

An ACK does not prove encryption, identity or authorization. An application using either TCP or UDP needs appropriate security mechanisms and access controls. TLS and HTTPS are taught in lesson 13. Do not send real API keys or private data in exercises.

## 9. Choosing transport and recognizing QUIC

### 9.1 Selection by requirements

Start with questions rather than protocol labels:

- Must all bytes arrive in order, or can the application process independent updates?
- Is stale data worse than missing data? What is the deadline?
- Can the application tolerate duplicates or uncertain completion?
- Does an existing application protocol already specify its transport and security?
- Are the network path and deployment policy compatible with that protocol?
- Does the implementation have appropriate congestion, flow and error-handling behavior?

| Scenario | Reasonable starting design | Reasoning and limitations |
|---|---|---|
| Model artifact download | Existing HTTPS transfer protocol | Needs complete, ordered data and security; separately verify artifact integrity and completion. |
| Conventional API request | HTTP/1.1 or HTTP/2 over a suitable TCP-based connection, normally protected by TLS | Mature request/response semantics; retry and business completion remain application concerns. |
| Live audio or video conversation | Established real-time media protocol and its transport mechanisms | Late data may be less useful than a missing update; use appropriate congestion and recovery controls. Not all media uses UDP. |
| Periodic synthetic telemetry | Existing protocol chosen for delivery requirements | Some updates tolerate loss; important alerts may require durable delivery. UDP is not a default recommendation for all telemetry. |
| Modern HTTP/3 | QUIC over UDP | Reliable streams, congestion control and integrated security; path and endpoint support still matter. |
| DNS lookup | DNS implementation and configured resolver policy | DNS can use UDP, TCP or encrypted transports; do not hardcode assumptions about the actual path. |

These are design examples, not rules requiring a particular protocol for every implementation. For most engineering work, use established protocol libraries and supported service contracts rather than implementing a new transport from scratch.

### 9.2 QUIC awareness

QUIC is a secure, connection-oriented transport protocol carried in UDP datagrams. QUIC itself implements connection state, loss recovery, congestion control and stream-level ordered delivery. The reliability of a QUIC stream comes from QUIC, not from UDP. HTTP/3 maps HTTP semantics onto QUIC streams.

```text
Conventional HTTPS over HTTP/1.1 or HTTP/2  |  HTTPS over HTTP/3
+---------------------------------------+  |  +------------------------+
| HTTP application protocol             |  |  | HTTP/3                 |
+---------------------------------------+  |  +------------------------+
| TLS                                   |  |  | QUIC (integrated TLS   |
+---------------------------------------+  |  |       security)        |
| TCP                                   |  |  +------------------------+
+---------------------------------------+  |  | UDP                    |
| IP                                    |  |  +------------------------+
+---------------------------------------+  |  | IP                     |
| Link                                  |  |  +------------------------+
+---------------------------------------+  |  | Link                   |
                                           |  +------------------------+
```

QUIC supports multiple streams with independent byte ordering. A missing piece of one stream does not intrinsically require unrelated streams to wait for that same stream's missing bytes, although packet loss, shared congestion control, packet contents and application dependencies can still affect multiple streams. QUIC also has optional extensions with different delivery properties; the main stream abstraction is the focus here. Do not infer that every UDP-based application is reliable or that HTTP/3 is always faster. Full QUIC handshake, stream scheduling and packet formats are beyond this lesson.

## 10. Evidence-based troubleshooting

Separate what you know from what you suspect. Never assume a particular root cause from a single symptom.

| Synthetic observation | Plausible interpretation | What remains unknown | Next appropriate reasoning step |
|---|---|---|---|
| DNS returns an address but TCP connection fails | Name lookup produced an answer; connection failed afterward | Listener, route, policy and other causes | Examine authorized connection and service evidence in later labs |
| TCP connection established but application returns an error | Some endpoint accepted transport connection; application exchange encountered an error | Which component generated the error and why | Interpret application response according to protocol contract |
| TCP receiver reads fewer bytes than expected in one read | Partial stream delivery to the API is possible | Whether more data will arrive or connection ended | Consult framing, connection status and deadline |
| TCP connection resets during a transfer | Connection aborted | How many bytes remote application consumed; business outcome | Report uncertain outcome; reconcile before retrying |
| UDP receiver sees labels 1, 3, 2 | Out-of-order arrival in this synthetic application | Why order changed | Apply intended reordering or freshness policy |
| UDP receiver sees no response before timeout | No response observed in the stated interval | Request loss, reply loss, service policy, delay or other cause | Do not claim host is down; check authorized evidence |
| An application's result is wrong despite successful transfer | Transport delivery and application correctness differ | Input validity, model, service logic or downstream dependency | Validate application data and operation status |

A symptom may have more than one layer involved. For instance, an application could report a generic timeout while waiting for a connection, while reading data or while waiting for a job to finish. The timeout name, context and measured interval matter. Lesson 16 introduces bounded diagnostic tools. In this lesson, reason only from the supplied synthetic evidence.

## 11. Engineering applications and trade-offs

### 11.1 AI inference and streaming

A streaming inference client might receive fragments of a response at arbitrary byte boundaries. A token produced by a model is not necessarily a transport segment, a UDP datagram or a socket read. The client uses the application protocol to reconstruct messages; it also needs to handle cancellation, partial outputs and connection failures. A successful TCP transfer cannot validate the factual accuracy of a model response. Do not equate model token rate with transport throughput.

### 11.2 Dataset and model transfer

Training datasets and model artifacts must arrive with the expected contents. A mature transfer protocol built on reliable transport helps, but file-size checks, hashes where appropriate, trusted manifests and application completion checks are separate concerns. An interrupted transfer may leave a partial file. Do not assume it is complete because some data arrived or the connection once worked.

### 11.3 Distributed workers and backend systems

A worker may accept a task from a coordinator, perform work and report completion. TCP ordering cannot prevent duplicate tasks when the coordinator retries after an ambiguous failure. The application needs a task identity, completion semantics, appropriate deduplication or reconciliation, and workload-aware backpressure. These are conceptual handoffs to backend, distributed systems and MLOps modules, not implementation requirements here.

### 11.4 Performance and cost

Persistent connections can reduce repeated setup work, but connection reuse depends on the application protocol and service design. Retries may consume network resources and AI inference capacity; poorly coordinated retry policies can amplify an outage. Real-time workloads may trade completeness for freshness; file transfer workloads generally cannot. Measure actual end-to-end latency, useful throughput and error behavior before drawing conclusions. No live benchmarks or paid services are required.

## 12. Guided practical activity — compare numbered chunks on paper

**Purpose:** Demonstrate delivery contracts, TCP stream recovery, UDP datagram boundaries, and application framing. This lesson activity is separate from the later guided network lab and project.

**Tools:** Paper, pen or an existing plain-text editor in an authorized private workspace. No commands, sockets, network access, external accounts or software installation. All input is synthetic. Use labels rather than real IP addresses, hostnames or service credentials.

**Evidence:** Mark the supplied scenario and your paper simulation S. You may record that you actually completed a paper worksheet, but that observation is evidence of your learning activity, not observation of TCP packets. If a task is unfinished, record U for the unavailable result. Do not mark simulated outputs as measured network behavior.

### 12.1 Part A — TCP recovery model

1. On paper, draw six byte boxes: A, B, C, D, E, F. Label them 1000 through 1005.
2. Group them into S1=AB, S2=CD and S3=EF. Predict the receiver's contiguous prefix if S2 is lost and S3 is buffered.
3. Move S1 and S3 to the receiver column. Record the contiguous bytes, buffered later bytes and cumulative acknowledgment.
4. Simulate recovery by moving a new copy of S2 to the receiver. Calculate the new ACK. Keep the byte positions in order.
5. Simulate an unnecessary duplicate of S2 after recovery. Explain why it does not add another `CD` to the stream.

| Step | Contiguous stream prefix | Later data buffered (in this model) | Cumulative ACK |
|---|---|---|---:|
| Initial | empty | none | 1000 |
| S1 arrives | AB | none | 1002 |
| S3 arrives while S2 is missing | AB | EF | 1002 |
| S2 recovered | ABCDEF | none | 1006 |
| Duplicate S2 arrives | ABCDEF | none | 1006 |

The initial row represents the expected position, not a claim that an ACK is always sent before data. ACK rows represent cumulative acknowledgment values, not exact wire timing.

### 12.2 Part B — UDP missing datagram

Draw three separate message cards labeled 1:AB, 2:CD, 3:EF. Deliver 1 and 3, but withhold 2. The receiver has two complete datagrams in this model. If the application knows the expected numbering, it can identify that 2 is not yet observed. UDP has not supplied a recovery request. Now deliver 2 later; describe how a freshness-oriented application could discard it while a completeness-oriented application could keep it and reorder the messages.

Repeat with arrival order 3, 1, 2. Compare with the TCP stream: the UDP application can see 3 first, whereas TCP does not expose later bytes ahead of missing earlier bytes in the same ordered stream.

### 12.3 Part C — stream framing

Write the characters `ABCD` as four bytes. Pretend a TCP receiver reads `A` first and `BCD` second. Explain why it cannot infer the original writes of `AB` and `CD`. Now add a newline after each two-byte message and simulate reads `A`, `B\nC`, `D\n`. Maintain a paper buffer and remove one complete line whenever a newline arrives. Check that the two messages reconstructed are `AB` and `CD`.

For UDP, model one five-byte datagram `HELLO` received by a three-byte receive buffer. The conceptual result may be three copied bytes with truncation or an API-specific indication; do not assume the remaining two bytes can be read next. No API was executed. Record why this is distinct from a partial TCP read.

### 12.4 Part D — compare transport and business completion

Using the synthetic job scenario in section 8, write one sentence explaining each of these events: local write success, transport acknowledgment, application acceptance, job completion, and response timeout. Identify which evidence would be needed to establish that one job completed exactly as intended. Explain why an unqualified retry could duplicate work.

### 12.5 Required learning evidence

Record in L10 of `learning-notes.md`:

| Item | Your entry |
|---|---|
| Prediction | Before comparing with the model, state the expected TCP and UDP outcomes. |
| Diagram | Draw both missing-chunk paths and label the gap. |
| Calculation | Show ACK values 1002 and 1006 and justify them using byte counts. |
| Framing | Reconstruct the two newline-delimited messages. |
| Interpretation | Explain what the transport supplies and what application logic supplies. |
| Evidence type | S for all simulated transport outcomes; U for any missing task. |
| Misconception and correction | Correct one assumption, such as "a TCP ACK means the job is done". |
| Mastery prompt | Which guarantees are supplied by transport and which remain the application's responsibility? |

**Activity success:** Correctly predict the contiguous TCP stream, identify UDP's missing message without assuming automatic recovery, recover the framed application messages on paper, and explain the business completion ambiguity. No live networking verification is claimed or required here.

## 13. Independent practice

Attempt all tasks before opening the solutions. Use synthetic data only.

1. **Protocol roles:** A machine has a TCP service at port 8080 and a UDP service at port 8080. Explain why the numeric port alone is insufficient to identify the transport endpoint. Does the existence of a TCP listener prove UDP is working?
2. **Sequence progress:** TCP sends chunks of 50 bytes each at sequence numbers 2000, 2050 and 2100. The first and third arrive, and the receiver buffers the third. Calculate the cumulative ACK before and after recovery of the second chunk.
3. **Framing:** The application sends two newline-delimited messages `OK\n` and `YES\n`. Receives are `O`, `K\nY`, `ES\n`. Show each parser-buffer state and extracted message. Can the receiver infer original write boundaries without an agreed message format?
4. **Datagram order and duplicates:** Four distinct datagrams are expected, numbered 1–4. Arrivals before the deadline are 3, 1, 3, 4. Calculate unique delivery ratio, missing-by-deadline ratio, and duplicate count. Explain one reason not to label message 2 permanently lost.
5. **Header overhead:** Compare 200 bytes of application data in one baseline TCP segment and one ordinary UDP datagram. Calculate total transport bytes and header shares. Exclude all other overhead and explain why the calculation does not predict latency.
6. **Truncation:** A TCP application reads 3 bytes of `HELLO`, and a UDP application receives a five-byte `HELLO` datagram using a three-byte buffer. Compare what might happen on a later read. Explain the API-specific caveat.
7. **Application reliability:** An AI task request was acknowledged by TCP; the client later times out. List three plausible outcomes. Suggest a design approach to avoid unintentionally creating duplicate jobs. Explain why TCP cannot provide exactly-once business execution.
8. **Protocol selection:** Compare an integrity-sensitive model artifact transfer, a live freshness-oriented update stream, and HTTP/3. Identify the relevant delivery properties and why the phrase "UDP is unreliable" does not imply QUIC streams lack reliable delivery.

### 13.1 Solutions and reasoning

1. Transport protocol is part of the communication context. TCP and UDP have separate port contexts. A TCP listener does not establish that a UDP endpoint exists or is reachable. Address, namespace, state and policy may also matter.
2. First range 2000–2049, second 2050–2099, third 2100–2149. After the first and buffered third, ACK=2050. After recovery, ACK=2150, assuming contiguous data and no other gap. The final difference 2150−2000=150 bytes.
3. After `O`, buffer=`O`, no output. After `K\nY`, emit `OK`, buffer=`Y`. After `ES\n`, emit `YES`, buffer empty. TCP does not preserve writes; the newline framing defines the records.
4. Unique labels {1,3,4}; unique count 3; unique delivery=3/4×100=75%; missing-by-deadline=25%; duplicate count=1. Label 2 might be delayed beyond the observation boundary, or the receive side might drop it. The supplied evidence does not establish a permanent path loss.
5. TCP=220 B, header share 20/220×100≈9.09%; UDP=208 B, share 8/208×100≈3.85%. Connection establishment, processing, security, other headers, congestion and recovery can change the actual latency.
6. A subsequent TCP read may return remaining bytes `LO` if the stream continues and they arrive; it may instead encounter a connection error or end-of-stream depending on the actual state. A conventional UDP receive may copy `HEL` and discard the remainder or report truncation differently; do not treat the remaining `LO` as the next message. Consult the installed API for exact behavior.
7. The job could be queued but not run, completed with a lost response, or rejected/failed after transport receipt. There are other possibilities. Use a stable operation identity supported by the service, a status/reconciliation mechanism and retry rules based on the API contract. TCP sequence numbers concern stream bytes, not job identity or durable side effects.
8. Artifact transfer requires complete correct bytes and separate integrity/completion validation; an established secure reliable transfer protocol is a suitable starting point. Live updates may prefer bounded latency over recovery of stale data; use a suitable established real-time protocol with congestion control. HTTP/3 uses QUIC, which implements reliable ordered streams on top of UDP. UDP's base service does not itself guarantee delivery, but protocols carried over it can implement their own guarantees.

## 14. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| TCP and IP are the same protocol. | TCP provides a transport service using IP packet delivery. |
| A port is a physical connector. | It is a numeric transport identifier in this context. |
| TCP and UDP port 8080 are necessarily the same service. | They are separate protocol contexts. |
| TCP creates a reserved network circuit. | It establishes endpoint state, not a dedicated physical path. |
| One TCP write equals one TCP segment and one read. | The byte stream does not preserve write or segment boundaries. |
| TCP sequence numbers count messages. | They track stream byte positions, with special control-flag rules. |
| An ACK proves the peer application processed the data. | It acknowledges transport progress; application completion needs separate evidence. |
| TCP always delivers everything eventually. | Connections can fail and transfers may be incomplete. |
| TCP retransmission necessarily repeats a business operation. | Retransmitted stream bytes are suppressed as duplicates; application retries are separate. |
| UDP has no checksum. | It has a checksum field with defined protocol-specific rules. |
| UDP guarantees datagrams arrive in sending order. | Datagrams can be lost, duplicated or reordered. |
| A short UDP read is just like a short TCP read. | UDP datagram truncation can discard excess bytes; stream reads have different semantics. |
| UDP cannot support reliable higher-layer protocols. | QUIC and other protocols can implement reliability above UDP. |
| UDP is always faster than TCP. | Performance depends on the complete design, path and workload. |
| Flow control and congestion control are identical. | They constrain sending for different reasons: receiver capacity versus network conditions. |
| A valid checksum proves a secure connection. | Error detection is not cryptographic authentication or encryption. |
| A timeout proves no operation occurred. | The outcome may be uncertain, including successful work with a missing response. |
| TCP success proves an AI prediction is correct. | Application and model correctness require separate validation. |

## 15. Knowledge assessment and mastery verification

Answer closed-notes. For each question, aim to supply a definition, a mechanism or example, and one limitation where relevant.

1. Why does an application need a transport endpoint in addition to an IP address?
2. Explain connection-oriented and connectionless communication using TCP and UDP.
3. Draw the normal three-way TCP handshake and state its limited purpose.
4. Why can writes `AB`, `CD` be read as `A`, `BCD`?
5. What does an application framing rule supply that TCP does not?
6. If bytes 100–109 and 120–129 arrive but 110–119 are missing, what is the cumulative ACK? What can it become after recovery?
7. How do checksums, sequence information and retransmission contribute to TCP reliability?
8. How can UDP deliver a later message before an earlier one? Who must implement reordering if needed?
9. Distinguish flow control from congestion control.
10. Why does a successful TCP acknowledgment not prove that a remote job was committed?
11. Why is UDP not automatically faster, and how does QUIC illustrate the difference between base transport and higher-layer reliability?
12. A client times out after sending a costly request. Explain an evidence-based approach before any retry.

### 15.1 Answer cues

1. IP identifies network-layer addressing; transport protocol and endpoint information help select communication context and receiving socket.
2. TCP maintains synchronized connection state; UDP requires no TCP-like protocol handshake for each conversation. Local UDP peer association is possible.
3. SYN, SYN+ACK, ACK; establish state and synchronize sequence spaces, not reserve a path or authorize the application.
4. TCP preserves ordered bytes, not application write boundaries; segmentation and buffering change read sizes.
5. It defines message boundaries using length, delimiter or another agreed protocol format.
6. ACK 110 while the gap remains; ACK 130 after all bytes through 129 become contiguous, assuming the receiver retained later data.
7. Checksums detect many errors, sequence/ACK state tracks progress, and recovery attempts retransmission. None ensures survival of every failure or application commit.
8. Independent datagrams have no built-in ordered delivery contract. The application or a suitable higher protocol handles ordering and missing messages if needed.
9. Flow control protects receiver capacity; congestion control regulates sending in response to shared network conditions.
10. Transport acknowledgment does not report application consumption, processing, persistence or business completion.
11. Base header and handshake differences alone do not determine end-to-end performance. QUIC supplies reliable streams, recovery and congestion control over UDP.
12. Treat the result as uncertain, check operation identity/status and API retry semantics, and avoid unsafe repetition. Use approved bounded retry and reconciliation mechanisms where supported.

### 15.2 Mastery checklist

- [ ] I can distinguish IP forwarding from TCP/UDP endpoint delivery.
- [ ] I can explain connection-oriented and connectionless communication without inventing a reserved path.
- [ ] I can draw TCP byte-stream and UDP datagram traces with a missing piece.
- [ ] I can calculate cumulative TCP ACK positions in simple examples.
- [ ] I can reconstruct application messages across partial stream reads and explain UDP truncation.
- [ ] I can distinguish checksum, recovery, flow control, congestion control and security.
- [ ] I can calculate basic header overhead and unique delivery ratios with clearly defined denominators.
- [ ] I can select a suitable transport or higher-level protocol for a stated workload, including QUIC awareness.
- [ ] I can explain why successful transport does not prove business completion and why a timeout does not prove no action occurred.
- [ ] I have completed the independent exercises and recorded L10 evidence, corrections and remaining gaps honestly.

Suggested lesson-level self-check: score each assessment answer from 0 to 2 (0 incorrect or missing, 1 partly correct, 2 correct explanation). Aim for at least 20/24 and all ten mastery items, especially stream boundaries, transport versus application guarantees and safe retry reasoning. This is a formative checkpoint, not the module's final assessment contract. If a core concept is missed, revisit the corresponding section and answer a new example before moving on. Do not mark live network evidence complete based on a paper simulation.

## 16. Summary and next learning boundary

TCP and UDP supply different services above IP. TCP maintains state and provides ordered stream delivery with loss recovery and control mechanisms; UDP supplies independent datagrams without base-protocol delivery or ordering guarantees. Neither transport independently guarantees security or successful business operations. Application framing, operation identity, completion semantics, deadlines and safe retries remain essential. QUIC illustrates how a protocol can implement reliability and security while being carried in UDP.

You are ready for lesson 11 when you can explain the L10 mastery prompt without notes, draw both missing-chunk examples, and explain why `ABCD` alone cannot reveal the sender's write boundaries.

**Next file:** `11-ports-sockets-and-listening-services.md` will deepen port identifiers, sockets, bind/listen/accept/connect roles, local and remote endpoints, and listening versus established connections. Do not configure services or attempt unrelated network tests before the appropriate lesson and authorized lab.
