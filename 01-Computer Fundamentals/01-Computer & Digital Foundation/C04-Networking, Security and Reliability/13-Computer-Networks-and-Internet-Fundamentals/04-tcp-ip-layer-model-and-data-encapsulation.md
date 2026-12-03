# 04 — TCP/IP Layer Model and Data Encapsulation

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `04-tcp-ip-layer-model-and-data-encapsulation.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** How can an application send information to another application across several networks without having to manage every cable, radio transmission, router and delivery detail itself?

**Study method:** Predict → draw → trace → calculate → explain → practise independently → correct misconceptions. Use entry L04 in `learning-notes.md`. All addresses, message contents, traces and diagnostic cases in this lesson are synthetic (S), not captured network traffic. The activities need only paper or an existing text editor and an optional calculator. Do not transmit the sample requests, capture traffic, change network configuration, install tools or contact external systems.

## 1. Learning objectives and prerequisite readiness

After this lesson, you should be able to:

- Explain why networking is divided into layers and distinguish a service, interface and protocol.
- Describe the link, Internet, transport and application layers of the four-layer TCP/IP teaching model.
- Distinguish application data, TCP segments, UDP datagrams, IP packets and link-layer frames.
- Identify headers, payloads and trailers relative to the protocol being discussed.
- Trace encapsulation at a sender, forwarding across a router and decapsulation at a receiver.
- Explain the difference between local next-hop identifiers and end-to-end delivery identifiers under stated assumptions.
- Explain why one application message is not necessarily one segment, packet or frame.
- Recognize HTTPS, HTTP/3, loopback and the limitations of a simple nested-packet illustration.
- Calculate simple protocol overhead with consistent byte and bit units.
- Use layer-specific evidence to distinguish link, IP, transport and application problems without inventing root causes.

### 1.1 Readiness check

| Upstream material | What you should recall |
|---|---|
| Module 01 — Computer Systems and Digital Literacy | An application executes on a computer; hardware and OS provide services; abstraction hides implementation details. |
| Module 02 — Number Systems and Digital Data Representation | A byte is eight bits; distinguish decimal and binary units; read simple hexadecimal identifiers. |
| Lesson 01 — Networks, LAN, WAN and Internet | Endpoints, links, protocols, local and remote services, packet switching. |
| Lesson 02 — Ethernet, Wi-Fi, Network Interface and MAC Address | Interfaces, local frames, MAC addresses, physical and virtual links. |
| Lesson 03 — Switches, Routers and Access Points | Switches forward local frames; routers forward IP packets between networks; next-hop addresses can differ from the final destination. |

Answer before reading further: If a client and server are separated by a router, does the client's first Ethernet frame need the remote server's MAC address? How many bits are in 50 bytes? What is a protocol? Expected reasoning: the first frame normally targets the local next hop; 400 bits; a protocol defines how communicating parties represent and exchange information and respond to events. Revisit the relevant lesson if you cannot explain these answers.

### 1.2 Scope and study boundary

This is a conceptual lesson, not a packet decoder or network administration lesson. IP prefix calculations, address scopes, routing/NAT, DHCP, DNS, TCP/UDP, sockets, HTTP, TLS, performance and diagnostic commands are expanded in lessons 05–17. Detailed bit-field layouts, routing protocol internals, packet captures, tunneling configuration and kernel networking implementation are deferred. You need not memorize every header or protocol number.

## 2. Why communication needs layers

### 2.1 Start with one problem

Imagine a program on a laptop needs to retrieve a document from a service on a remote computer. To complete the operation, several different problems must be solved:

1. The two applications need a shared way to express a request and a response.
2. Data must reach the correct communicating endpoint on the destination computer.
3. The destination computer must be reachable across interconnected networks.
4. Data must cross the particular local link toward the next device.
5. The hardware or virtual interface must represent and move the data using its supported mechanism.

If every program had to implement all these functions itself, it would need to understand each available network technology and duplicate large amounts of networking logic. Instead, cooperating components divide communication into responsibilities. A web client can generally use the same HTTP semantics over Ethernet or Wi-Fi because it uses lower-level communication services rather than constructing radio signals itself.

### 2.2 Layer, protocol, service and interface

A **layer** groups related communication responsibilities. A **protocol** specifies rules used by communicating entities: formats, meaning, permitted exchanges and behavior. A **service** is a capability offered to another component (for example, delivering a sequence of bytes). An **interface** is the boundary through which that capability is used (for example, a socket API exposed by an operating system).

Do not confuse the application-facing socket interface with the network protocol on the wire. A socket operation is a local software interaction; a TCP segment is a protocol data unit that can be exchanged between systems.

```text
Computer A                                  Computer B
+------------------+                       +------------------+
| Application      | . . peer protocol . . | Application      |
+------------------+                       +------------------+
         | uses service                             ^ uses service
+------------------+                       +------------------+
| Lower component  | . . peer protocol . . | Lower component  |
+------------------+                       +------------------+
         |                                          ^
         +------------- actual path ----------------+
```

The dotted lines mean logical communication under shared rules, not independent physical cables. The actual data follows a path through local processing and network devices.

### 2.3 Abstraction and trade-offs

Abstraction makes systems easier to build, test and replace. An application developer can focus on business messages, an OS developer on transport and IP behavior, and a hardware engineer on interface operation. A change in one layer can often be made without redesigning all the others, provided the interfaces and contracts remain compatible.

Layering also has costs: additional protocol information consumes bytes and processing; failures at one layer can surface indirectly at another; abstraction can hide important limits such as maximum packet size or queueing. Layers are a reasoning model, not a promise that software is implemented as four completely independent programs. Operating systems, hardware offloads, libraries, virtual networks and middleboxes can combine or distribute responsibilities.

**Checkpoint:** What is the difference between the service provided by TCP and the API a program uses to request that service? The former is a transport capability; the latter is a local programming boundary.

## 3. The four-layer TCP/IP model

TCP/IP names the Internet protocol suite, not a requirement to use TCP for every communication. IP can carry many upper-layer protocols, including UDP. Use the following four-layer model throughout this module, reading from application (top) to link (bottom).

```text
+------------------------------------------------------+
| 4. Application  | Meaning of requests and responses  |
+------------------------------------------------------+
| 3. Transport    | Communication between endpoints   |
+------------------------------------------------------+
| 2. Internet     | IP addressing and packet delivery  |
+------------------------------------------------------+
| 1. Link         | Communication over a local link    |
+------------------------------------------------------+
          Physical signals or virtual link mechanisms
```

The numbers in this diagram are local teaching labels, not OSI layer numbers. In common engineering speech, “Layer 2 switch” means the OSI data-link function and “Layer 3 router” means the OSI network function, even though our four-layer diagram places those functions at positions 1 and 2.

| Layer | Primary question | Examples | Typical unit in this lesson |
|---|---|---|---|
| Application | What information is being requested or delivered? | HTTP, DNS, application-specific protocols | Message or application bytes |
| Transport | Which communicating endpoint, and what delivery behavior? | TCP, UDP; QUIC as a transport over UDP | TCP segment, UDP datagram |
| Internet | Which IP destination, and how can the packet be forwarded toward it? | IPv4, IPv6, ICMP | IP packet / IP datagram |
| Link | How can this data reach the next device on this link? | Ethernet, Wi-Fi | Frame (where the technology uses frames) |

Terminology varies in practice: “packet” is often used generically, and “datagram” may refer to IP or UDP. Always qualify the unit when precision matters. The same bytes can be a payload at one layer and an entire protocol data unit at the layer above.

### 3.1 Application layer — the meaning of data

An application protocol provides rules for expressing information in a form the peer understands. HTTP defines the meaning of requests and responses; DNS exchanges name-resolution queries and results. A browser, API client or database client may use an application library to implement such rules.

For a deliberately simplified message, consider `STATUS?`. The question mark and letters are merely bytes until a program assigns meaning to them. A fictional service might interpret those bytes as a request for its state. The network does not automatically know what the requested operation means. An actual HTTP request has defined syntax and semantics; `STATUS?` is **not** an HTTP request.

HTTP status codes, such as 404, belong to the application layer. They indicate something about the HTTP response, not whether the local NIC was connected, the destination IP was reachable independently of a proxy, or a business task succeeded.

### 3.2 Transport layer — endpoint delivery

A host may run many programs simultaneously. Transport protocols provide ways to distinguish communication endpoints. In TCP and UDP, port numbers help identify the intended endpoint in conjunction with the protocol, addresses and other socket context. A port is a logical identifier, not a hardware connector or proof of a particular program's identity.

**TCP (Transmission Control Protocol)** provides a reliable, ordered byte-stream service when communication succeeds. It maintains connection state, tracks byte progress and can retransmit missing data. It does not preserve application write boundaries. A connection can still fail; successful transport delivery does not guarantee that the peer application processed or committed a business operation.

**UDP (User Datagram Protocol)** provides a datagram service. Individual datagrams have boundaries, but UDP itself does not provide TCP's reliable, ordered byte-stream contract. Higher-layer protocols can add recovery, security or other mechanisms. The receiver may lose or truncate a datagram depending on circumstances and buffer handling. The full comparison belongs to lesson 10.

```text
Application A -> transport endpoint A
                     |
                 IP delivery
                     |
Application B <- transport endpoint B
```

At this depth, remember the reason for a transport header: the receiver needs information to process the transport data, such as ports and, in TCP, sequencing/control information.

### 3.3 Internet layer — IP packet delivery across networks

The Internet layer provides a common network addressing and packet-forwarding mechanism across different kinds of links. IP addresses identify network-layer endpoints; routers consult destination addresses and forwarding information to choose the next hop. IP delivery is best effort: packets may be lost, duplicated, delayed or reordered. Reliability, when needed, is provided by other mechanisms.

IPv4 and IPv6 differ in address size and packet formats, but both enable packet forwarding across interconnected networks. A packet contains information such as source and destination IP addresses and an identifier for the protocol carried above IP. IPv4 uses a Protocol field; IPv6 uses Next Header fields, potentially through a chain of extension headers. Detailed encoding is not required now.

ICMP provides control and diagnostic messages at the Internet layer. It is not TCP or UDP and does not use TCP/UDP port numbers. Later diagnostic lessons explain why ICMP echo and application availability are different observations.

### 3.4 Link layer — movement across one local link

The link layer handles delivery over the current local network technology. Ethernet and Wi-Fi have their own framing and link-delivery rules. In a common Ethernet IP transmission, the frame contains a source MAC address, destination MAC address, a type field, carried data and a frame check sequence (FCS).

The MAC destination normally represents the intended next recipient within the local link, not necessarily the final IP destination. A switch forwards frames within its bridge domain; a router processes IP packets and creates the outgoing link representation appropriate to the next link. The link layer may detect transmission errors; link-specific recovery, such as wireless retries, does not imply end-to-end transport reliability.

A frame is represented by bits on a physical link or by data structures on a virtual link. The physical coding, electrical or radio behavior is below the abstraction needed here. Not every link uses Ethernet MAC addresses or Ethernet frame formats.

### 3.5 Where the OS and hardware participate

A typical host application calls a networking library and OS socket interface. The OS manages socket state, transport and IP processing and interface queues; the network driver and NIC help transmit or receive link data. Some protocols, including many QUIC implementations, can operate largely in user space over UDP. Some NICs perform segmentation or checksum work in hardware. This is why the layer model describes responsibilities rather than a rigid placement of code.

```text
User space:     application / protocol library
                          |
                    socket interface
                          |
Kernel:        transport and IP processing (typical)
                          |
                  interface / driver / queues
                          |
Device:             NIC and link medium
```

Actual memory copies, buffers and offload behavior vary. A software observation at one boundary may not show the exact final bits on the wire.

## 4. TCP/IP and OSI — vocabulary, not competing wiring diagrams

The OSI reference model has seven conceptual layers. It is useful vocabulary for communication responsibilities; do not treat it as a mandatory implementation of the Internet suite. The four-layer Internet teaching model groups functions differently.

| OSI layer | Approximate TCP/IP teaching correspondence |
|---|---|
| 7 Application | Application |
| 6 Presentation | Commonly handled by application/library functions |
| 5 Session | Commonly handled by application/library functions; some functions also involve transport |
| 4 Transport | Transport |
| 3 Network | Internet |
| 2 Data link | Link |
| 1 Physical | Link-related physical mechanisms, sometimes taught separately |

The correspondence is approximate. Five-layer educational models split the physical and link responsibilities into separate layers. TLS, QUIC, tunnels and modern application frameworks do not always fit a simple one-to-one mapping. In this module use the four-layer model, while recognizing conventional OSI labels such as L2, L3, L4 and L7.

## 5. Headers, payloads, trailers and encapsulation

### 5.1 What is a header?

A protocol header is control information associated with the data that the protocol processes. Think of a parcel label that supplies delivery information, except that real headers are encoded bytes interpreted under specific protocol rules. A **payload** is the data carried by that protocol unit. A **trailer** is control information placed after the payload in some formats, such as an Ethernet FCS. Not all protocols have trailers; some control packets carry no application payload.

```text
+----------------+-----------------------+----------------+
| Header         | Payload               | Trailer        |
| control fields | data being carried    | if applicable  |
+----------------+-----------------------+----------------+
```

A header is not necessarily text, not necessarily fixed-length and not always visible to an observer. For instance, some protected protocol information is encrypted. A frame checksum helps detect corruption; it is not equivalent to cryptographic authentication.

### 5.2 Encapsulation: data inside a protocol unit

**Encapsulation** is the process of packaging data with protocol information so the next layer can carry it. The receiver can interpret the associated fields and extract the relevant carried data. At the sender, higher-layer data is supplied to lower-layer processing; at the destination, the relevant layers interpret and deliver data upward.

Use this idealized case: one fictional application payload is carried in one TCP segment, one IPv4 packet and one untagged Ethernet frame. Assume the connection has already been established, the message fits, and no options, fragmentation, tunneling or encryption are involved.

```text
Application bytes
                          [ A ]
Transport (TCP segment)
                 [ TCP H | A ]
Internet (IPv4 packet)
         [ IP H | TCP H | A ]
Link (Ethernet frame)
[ ETH H | IP H | TCP H | A | FCS ]
```

`H` means header; `A` means the application bytes selected for this example. The TCP segment is the payload carried by IP in this case; the IP packet is the payload carried by Ethernet, subject to any link padding. These are nested conceptual representations, not a promise that the OS literally copies arrays into four new memory buffers.

### 5.3 Protocol selection on reception

The receiver must know which handler should interpret the next part of the data. In the example, Ethernet's type value identifies IPv4; the IPv4 Protocol field identifies TCP; TCP uses the connection/endpoint information to direct received bytes to the correct socket. Finally the application interprets the bytes according to its own protocol. Other link and Internet protocols have their own identification mechanisms.

```text
Ethernet frame -> IPv4 handler -> TCP handler -> socket -> application
    type            protocol       endpoint/       read      message
    selector        selector       connection                interpretation
```

This distribution among handlers is often called **demultiplexing**. The reverse direction, sharing a lower-layer service among multiple communications, is multiplexing. The transport connection and application state matter: the destination port alone does not uniquely describe every concurrent connection.

### 5.4 Decapsulation: interpreting the carried data

At a receiving host, the reverse conceptual operations take place:

1. The receiving link interface processes the frame and relevant link checks.
2. The IP handler validates and processes the packet and determines whether local delivery applies.
3. The transport handler processes its header, connection or datagram state and delivers available data to the appropriate endpoint.
4. The application consumes bytes or datagrams and reconstructs its own message where required.

```text
[ ETH H | IP H | TCP H | A | FCS ]
          [ IP H | TCP H | A ]
                 [ TCP H | A ]
                          [ A ]
```

These are conceptual steps. Invalid frames or packets can be dropped before application delivery. TCP may hold out-of-order bytes until earlier data is available. Application parsing can fail even after transport delivery. Actual decapsulation is therefore not simply deleting a fixed number of bytes from every received buffer.

## 6. Worked trace — from one application to another across a router

### 6.1 Scenario and assumptions

All addresses in this section are synthetic; the two IPv4 ranges shown are reserved for documentation. Do not use them as live destinations. Assume two separate Ethernet networks connected by one ordinary IPv4 router, with correct forwarding and neighbor information, an already-established TCP connection, and no NAT, filtering, proxy, fragmentation or packet loss. Prefix notation `/24` is used only to label the example networks; lesson 05 explains it.

```text
LAN A: 192.0.2.0/24                          LAN B: 198.51.100.0/24

Client C ---- Switch A ---- R-left | R-right ---- Switch B ---- Server S
192.0.2.10                 .2.1     198.51.100.1                198.51.100.20

            first local link         second local link
                           R = router
```

Here `.2.1` abbreviates `192.0.2.1` only in the diagram. The table gives complete values. MAC addresses are locally administered synthetic unicast examples.

| Interface | IPv4 address | MAC address | Short label |
|---|---|---|---|
| Client C | 192.0.2.10 | `02:00:00:00:00:10` | C |
| Router left | 192.0.2.1 | `02:00:00:00:00:01` | RL |
| Router right | 198.51.100.1 | `02:00:00:00:01:01` | RR |
| Server S | 198.51.100.20 | `02:00:00:00:01:20` | S |

Client TCP port 51000 communicates with server TCP port 8080. These are illustrative choices. Neither the port nor the documentation address guarantees a real service.

### 6.2 Sender processing

The client application passes the seven ASCII bytes `STATUS?` to its transport service. For the trace, assume exactly one TCP segment carries them. TCP supplies the delivery context (51000 → 8080); IP supplies the destination and source addresses. The route indicates that the destination is on another network, so the first Ethernet frame targets the router's left MAC. Assume IPv4 TTL starts at 64.

```text
Frame on LAN A (logical fields, not literal encoded bytes):
+----------------------------------------------------------+
| Ethernet: src=C, dst=RL                                  |
| IPv4: src=192.0.2.10, dst=198.51.100.20, TTL=64          |
| TCP: src port=51000, dst port=8080                       |
| Application: STATUS?                                    |
| Ethernet FCS (calculated for this frame)                 |
+----------------------------------------------------------+
```

Switch A uses the relevant frame destination to forward toward RL. It does not need to interpret the fictional request or choose the remote server's IP route. A conventional switch does not decrement IP TTL while merely bridging a frame.

### 6.3 Router processing

The router receives the frame on its left interface. In our ordinary routing model it processes the incoming link representation, examines the IP destination, selects the right-side route and outgoing interface, updates the IPv4 TTL (normally decrement by one in this example) and updates the IPv4 header checksum. It prepares a new outgoing Ethernet frame addressed to the server on LAN B. The outgoing FCS protects that frame, not the original frame.

```text
Frame on LAN B:
+----------------------------------------------------------+
| Ethernet: src=RR, dst=S                                  |
| IPv4: src=192.0.2.10, dst=198.51.100.20, TTL=63          |
| TCP: src port=51000, dst port=8080                       |
| Application: STATUS?                                    |
| Ethernet FCS (calculated for this frame)                 |
+----------------------------------------------------------+
```

The router need not deliver the TCP data to a local application to forward this transit packet. A router may also originate or receive its own application traffic, and other devices may inspect or transform higher-layer data. Those roles are outside this trace.

### 6.4 Compare the two transmissions

| Field | LAN A | LAN B | Reason |
|---|---|---|---|
| Ethernet source MAC | C | RR | Outgoing link sender differs |
| Ethernet destination MAC | RL | S | Local next recipient differs |
| IPv4 source | 192.0.2.10 | 192.0.2.10 | No address translation assumed |
| IPv4 destination | 198.51.100.20 | 198.51.100.20 | Same final IP endpoint |
| IPv4 TTL | 64 | 63 | Router forwarding updates lifetime |
| IPv4 header checksum | Original | Updated | Header changed |
| TCP source/destination ports | 51000 / 8080 | 51000 / 8080 | No transport translation or termination assumed |
| TCP payload | `STATUS?` | `STATUS?` | Ordinary forwarding, no modification assumed |

Do not say the entire IP packet is unchanged across the router. Even in this simple case some header fields change. IPv6 uses a Hop Limit and has no IPv6 base-header checksum; its forwarding details differ. NAT can change addresses and sometimes ports. A proxy can terminate a connection and create a different one. Tunnels can add outer headers. Keep those exceptions separate from the ordinary forwarding baseline.

### 6.5 Receiving and responding

Switch B forwards the new frame to S. Server S processes the link and IP data, then its TCP implementation makes the received stream bytes available to the server application under the assumed valid connection. The application interprets `STATUS?` and may reply with a fictional response such as `OK`.

For the response, the source/destination IP roles and TCP port roles are reversed; local frame addresses are selected for the response path. The path back is not guaranteed to be identical in a real network. In our simple topology the router is the only inter-network path.

**Checkpoint:** Explain why C's first Ethernet destination is RL, while C's destination IP is S. Explain which layer determines each. Then redraw the trace without looking at the table.

## 7. Why one message is not necessarily one packet

### 7.1 TCP byte streams and segmentation

Imagine an application writes `AB` and then `CD` to an established TCP connection. TCP treats the bytes as a stream. Depending on buffering, scheduling, segmentation, network conditions and receiving calls, the peer might read `ABCD`, or read `A` followed by `BCD`, or read `AB` followed by `CD`. These are possible **read boundaries**, not guaranteed segment layouts. If successful, the ordered stream content remains `ABCD`.

```text
Sender writes:    [AB] [CD]
Byte stream:      A B C D
Possible reads:   [A] [BCD]
Another case:     [ABCD]
```

The application must define how its receiver recognizes the end of a message, for example with a length field or delimiter under agreed encoding rules. A single read is not proof that a whole logical message has arrived.

### 7.2 Distinguish three operations

| Operation | Responsibility | Meaning |
|---|---|---|
| Application framing | Application | Define logical message boundaries within data |
| TCP segmentation | Transport | Divide outgoing stream bytes into segments for transmission |
| IP fragmentation | Internet | Divide an IP packet where supported and necessary, subject to protocol rules |

These are not synonyms. A transport segment may be retransmitted, and bytes may be retransmitted with different segmentation. IP fragmentation, when it occurs, is reassembled at the IP destination before transport delivery. IPv6 routers do not fragment packets in transit; source-side fragmentation uses an extension header when appropriate. A complete application message may require many transport units. Do not assume one NIC transmission equals one application write.

### 7.3 MTU awareness

The maximum transmission unit (MTU) of a link/interface is the maximum size of the network-layer packet that can be carried under its applicable framing rules without IP fragmentation on that link. A common Ethernet IP MTU is 1500 bytes; not every link or configured path supports that value. The path can contain smaller MTUs. TCP tries to choose segment sizes compatible with path and peer limits; the actual size is influenced by options and implementation behavior. Detailed MTU discovery and TCP maximum segment size belong to later networking work.

A packet can be lost, a TCP sender can send recovery traffic, and link-layer retries can occur independently. Therefore counting application messages is not enough to estimate packets, bandwidth or billing.

### 7.4 UDP contrast

For an application that submits two separate UDP datagrams, each datagram has its own boundary. Unlike TCP stream writes, UDP does not combine these into a single ordered stream as its delivery contract. The datagrams can be lost or arrive out of order. If one IP datagram containing UDP is fragmented, IP reassembly is needed before that UDP datagram can be delivered. A receiver buffer that is too small can truncate data or report a platform-specific error. A UDP datagram is not guaranteed to correspond to exactly one physical frame.

## 8. Worked size and overhead calculations

These exercises teach reasoning about units rather than real traffic prediction. Assume untagged Ethernet II with 14 bytes of header and 4 bytes of FCS, IPv4 with a 20-byte header and no options, TCP with a 20-byte header and no options, or UDP with an 8-byte header. An Ethernet data field normally has a minimum of 46 bytes in this model; padding is needed if the IP packet is smaller. We count the frame from destination MAC through FCS, excluding preamble, start delimiter, interframe gap, physical coding, and other link-specific overhead. We also exclude setup, ACK-only traffic, retransmissions, response traffic, application framing overhead beyond the stated payload, and encryption. These assumptions are for arithmetic, not universal sizes.

### 8.1 Example 1 — 100 application bytes over TCP

| Quantity | Calculation | Size |
|---|---|---:|
| Application bytes | Given | 100 B |
| TCP segment | 20 + 100 | 120 B |
| IPv4 packet | 20 + 120 | 140 B |
| Ethernet frame | 14 + 140 + 4 | 158 B |
| Non-application bytes | 158 − 100 | 58 B |

Application share of counted frame bytes = `100 / 158 × 100 ≈ 63.29%`.

Overhead share = `58 / 158 × 100 ≈ 36.71%`. The two shares sum to 100%. This is not measured network efficiency or throughput. The wire may carry additional physical overhead and other traffic.

### 8.2 Example 2 — same 100 bytes over UDP

`UDP datagram = 8 + 100 = 108 B`

`IPv4 packet = 20 + 108 = 128 B`

`Ethernet frame = 14 + 128 + 4 = 146 B`

Application share = `100 / 146 × 100 ≈ 68.49%`. The 12-byte difference from the TCP example reflects only the assumed header lengths, not the performance or reliability of a complete application. A UDP-based reliable protocol may add its own overhead.

### 8.3 Example 3 — idealized segmentation of 3,000 stream bytes

Assume an Ethernet IP MTU of 1500 B at every hop, IPv4/TCP headers of 20 B each, no options, and no smaller peer constraint. Then each maximum-sized data segment can carry `1500 − 20 − 20 = 1460 B` of TCP data in this simplified scenario.

```text
Application stream: 3000 B
Segment data:       1460 B + 1460 B + 80 B = 3000 B
IPv4 packets:       1500 B + 1500 B + 120 B
Ethernet frames:    1518 B + 1518 B + 138 B = 3174 B
```

Total counted overhead = `3174 − 3000 = 174 B` (three times 58 B). These three frames are one possible idealized layout, not a guarantee of how TCP packetizes 3,000 bytes. Real segmentation and ACK behavior differ.

### 8.4 Example 4 — small packet and padding

For a UDP payload of 10 B: UDP = 18 B; IPv4 = 38 B. Ethernet's minimum data field in the stated model is 46 B, so padding is 8 B. Frame = `14 + 38 + 8 + 4 = 64 B`. Padding is not part of the 38-byte IP packet and does not become UDP application data. The IP length allows the receiver to distinguish the packet from padding.

### 8.5 Example 5 — bytes versus bits and a lower-bound time

For the 158 B frame in example 1: `158 × 8 = 1264 bits`. If a hypothetical channel carries counted bits at 100,000,000 bits/s, serialization time for just those bits is `1264 / 100000000 = 0.00001264 s = 12.64 microseconds`. This excludes real link overhead, waiting, propagation and processing. It is not end-to-end API latency. Lesson 14 expands the performance model.

## 9. Variations that prevent an overly rigid mental model

### 9.1 Plain HTTP and HTTPS over TCP

For conceptual HTTP/1.1 over TCP, data delivered to TCP can contain the HTTP request bytes. With HTTPS using TLS over TCP, the application data is protected in TLS records and those bytes are carried in the TCP stream. Record boundaries are not TCP segment boundaries. A conceptual representation is:

```text
HTTP over TCP:         Ethernet | IP | TCP | HTTP bytes (portion)
HTTPS over TCP:        Ethernet | IP | TCP | protected TLS bytes (portion)
```

Trailers and other details are omitted here. TLS provides security between the relevant TLS endpoints when correctly established and verified; it does not hide every network identifier or prove authorization. Proxies may terminate TLS. Never infer that the complete path is encrypted merely because the client used HTTPS. Certificate and TLS behavior is covered in lesson 13.

### 9.2 HTTP/3 over QUIC over UDP

HTTP/3 maps HTTP semantics onto QUIC, which uses UDP as its underlying datagram service and integrates TLS-based security. QUIC provides reliable streams and other transport functions without using TCP. A conceptual nesting for a possible Ethernet transmission is:

```text
Ethernet | IP | UDP | QUIC packet(s) carrying protected HTTP/3-related data
```

This is a schematic, not an exact format for every packet. Some packets contain handshake or control information rather than HTTP data. QUIC has its own frames, packetization and security processing; a QUIC frame is not an Ethernet frame. The lesson's TCP-based example is a useful baseline, not the only way a web application communicates.

### 9.3 Loopback — communication without a physical link transmission

Two processes on the same system can communicate using the local IP stack via a loopback address. The OS handles local delivery without sending the data through the physical Ethernet cable or Wi-Fi radio. There may be a logical loopback interface and implementation-specific representations, but do not invent a physical Ethernet frame for this path.

```text
Client process -> TCP/IP local processing -> loopback delivery
                                               |
Server process <- TCP/IP local processing <----+
```

The explicit IPv4 loopback address `127.0.0.1` and IPv6 `::1` are covered in lesson 06. A successful loopback connection does not prove the LAN or Internet path works. Localhost can resolve differently depending on configuration; binding and namespaces matter later.

### 9.4 Middleboxes and virtual networks

A NAT device can alter addressing and transport identifiers; a proxy can terminate one conversation and start another; a tunnel can carry an inner packet inside additional outer protocol data. Virtual interfaces provide link abstractions without a dedicated physical NIC for every endpoint. These mechanisms explain why “only MAC addresses change” and “all communication is end-to-end unchanged” are unsafe generalizations. For this lesson, know the exceptions exist; configuration and implementation are deferred.

## 10. Layered troubleshooting — reason from evidence

A symptom is an observation; a hypothesis is a possible explanation; a verified cause requires evidence that discriminates among explanations. The layer model is a way to organize questions, not a rigid rule that all incidents must be investigated from the bottom up.

| Synthetic observation | Relevant boundary | Plausible interpretation | What is not established |
|---|---|---|---|
| Local interface shows no carrier | Link | Local physical link unavailable on that interface | Other interfaces or Internet are all down |
| Wi-Fi associated, no usable route visible | Link/Internet | Association succeeded; IP configuration or route may be missing | Exact DHCP cause |
| DNS query returns a name-resolution error | Application protocol / underlying connectivity | Name resolution failed in this context | Remote service is down; resolver network is necessarily broken |
| Client reports connection refused | Transport / intermediary | Destination or intermediary rejected a connection attempt, possibly no listener | Entire network is down |
| TLS verification fails | Security/protocol boundary | Expected identity/trust validation did not succeed | Permission to disable certificate checks |
| HTTP 404 returned | Application | An HTTP component produced a response indicating target not found or not disclosed | That the origin was reached directly, or every network path is healthy |
| HTTP 200 but wrong model result | Application/business | Response succeeded at HTTP level; result requires separate validation | Correct inference or successful business outcome |
| Localhost succeeds, remote request times out | Multiple possible layers | Local service can work while remote path or policy differs | A firewall is definitely the cause |

DNS is an application-layer protocol, but failures may result from lower-layer connectivity. A 404 is an HTTP response rather than a TCP connection failure; it may come from an intermediary or a local mock. A timeout can originate from many boundaries, including application processing. Do not claim packet loss simply because a request is slow.

### 10.1 Practical diagnostic reasoning sequence

1. Define the failing operation and its scope: which application, endpoint and environment?
2. Record the precise symptom, time and observed boundary; distinguish actual observation from expected behavior.
3. Identify which layer or mechanism is involved and what prior conditions the evidence supports.
4. Form at least two plausible hypotheses if the evidence is ambiguous.
5. Choose the least invasive authorized observation that could distinguish them.
6. Record what remains unknown; do not change settings or retry indefinitely to force a desired result.

For now use synthetic evidence cards only. The live interface, DNS, socket and HTTP diagnostic commands belong to lesson 16 and the module labs. No new software or special OS permissions are required.

## 11. Engineering applications and trade-offs

| Engineering context | How layered reasoning helps |
|---|---|
| Backend API | Separate name resolution, transport connection, TLS negotiation, HTTP status and application outcome; route errors to the correct team. |
| Data engineering | Understand why a file transfer can require many packets and why successful transfer is distinct from data integrity and schema validity. |
| Cloud networking | Recognize that virtual interfaces, routes and access policies provide different boundaries; avoid assuming a public address means a reachable service. |
| Load balancing | A transport-oriented balancer can make decisions using connection information; an HTTP-aware proxy can inspect application requests when it terminates the relevant protection. Product implementations vary. |
| DevOps and SRE | Measure link errors, transport retransmission indicators and application latency separately; correlate evidence before assigning a cause. |
| AI inference | An HTTP response is not proof of a correct prediction; separate network transport, authentication, model execution and response validation. |
| Distributed training | Understand that application tensors, transport data units and link frames have different boundaries; do not estimate communication overhead only from application tensor counts. |

A good engineer uses the simplest model that answers the question, then refines it when assumptions break. Layering helps assign responsibilities, but failures can cross boundaries. Application metrics can include network delay; network metrics cannot by themselves establish application correctness. Extra encapsulation can support isolation, routing or security while increasing processing and size overhead. Measure before optimizing, and compare workloads under equivalent conditions.

## 12. Guided practical activity — Build and unwrap a packet on paper

**Purpose:** reinforce encapsulation, forwarding, decapsulation and evidence classification. This is a lesson-level exercise, not the later guided laboratory or project.

**Materials:** paper, pencil or an existing private text editor; optional calculator. No networking commands or external traffic. All data and outcomes are synthetic. If saving notes, use your authorized learning workspace. No real IP addresses, MAC addresses, credentials or topology details are needed.

### Part A — build the four units

1. Write `HELLO` (five ASCII bytes) on a card named Application. Define a fictional receiver that recognizes exactly this marker; it is not HTTP.
2. Make another card labelled TCP with source port 52000 and destination port 9000. Assume an established connection and one segment carrying all five bytes. Place the Application card inside it.
3. Make an IPv4 card with source `192.0.2.10`, destination `198.51.100.20`, TTL 32 and upper protocol TCP. Place the TCP card inside it.
4. Make an Ethernet card with source C, destination RL (use the MAC table in section 6), type IPv4 and FCS placeholder. Place the IP card inside it. Do not calculate actual binary checksums; the placeholder is not a valid encoded packet.
5. Label the payload at each layer. Predict the next recipient and final destination separately.

### Part B — perform the router and receiver roles

1. Draw the two LANs from section 6. Move the frame to the router. Remove only the incoming link wrapper from the conceptual model.
2. Record that the router chooses the outgoing link toward S, changes TTL from 32 to 31 and updates the IPv4 header checksum. Keep IP source/destination and TCP ports unchanged under the assumptions.
3. Create a new Ethernet card with source RR, destination S, and new FCS placeholder. Move it to S.
4. At the destination, process the cards from outer to inner. Explain which identifiers guide each selection. Recover `HELLO` as application bytes. This is a paper result, not a network observation.
5. Reverse source and destination roles to sketch a response. Do not assume real-world paths are symmetric.

### Part C — calculate and challenge the model

For `HELLO` over IPv4/TCP with the size assumptions in section 8: TCP = 25 B; IPv4 = 45 B; Ethernet needs 1 B padding; frame = `14 + 45 + 1 + 4 = 64 B`. Explain why padding is not a sixth application byte. Now suppose the program writes `HEL` and `LO` separately; show two possible receive read boundaries while preserving byte order. Do not claim you measured real segmentation.

### Part D — record evidence and explain a failure

Use a synthetic incident card: “An HTTP client received 404 from its configured gateway.” Write what you know (an HTTP component produced a response), two possible explanations (wrong path or gateway routing/response behavior), and a safe next check (inspect supplied request path and response context). Do not conclude the network is down or that the origin was reached.

Record your results in L04 of `learning-notes.md`:

| Item | Expected paper result | Your result / evidence class |
|---|---|---|
| Nested units | Application → TCP → IPv4 → Ethernet | Fill in / S |
| Router trace | Link identifiers change; TTL 32 → 31 | Fill in / S |
| Recovered payload | `HELLO` | Fill in / S |
| Frame calculation | 64 B, including one byte padding | Fill in / S |
| Failure reasoning | HTTP response is not a connection failure | Fill in / S |

Use O only for actual direct observations, I for an inference from evidence, S for synthetic examples and U for unavailable information. Your handwritten diagram demonstrates your reasoning; it is not an observed network trace. Correct any errors, then repeat with new synthetic values.

## 13. Independent practice

Attempt every task without copying the worked examples. Use paper only. Give a reason for each answer, state assumptions and mark the evidence S. Check the answer guide only after completing your attempt.

### Task 1 — Classify information by layer

Classify each item: destination MAC, IPv6 destination, TCP destination port, HTTP status, UDP source port, Ethernet FCS, DNS query, IP Hop Limit. For each, state the main question the information helps answer. Explain why an IP address and a TCP port are not interchangeable.

### Task 2 — Construct a nested diagram

Assume an established TCP connection carries a fictional 80-byte application message in one segment over IPv4 and untagged Ethernet. Draw each nested protocol unit separately. Label the header, payload and trailer where applicable. Under section 8 assumptions calculate each unit's size and the number of non-application bytes in the frame.

### Task 3 — Trace a second routed path

Use the same synthetic topology as section 6, but let S send 80 bytes to C on the existing TCP connection. Assume initial TTL 50, no NAT and a single forwarding router. Write the source/destination MAC labels, IPs, TCP ports and TTL on each LAN. Indicate whether the router needs to interpret the fictional message.

### Task 4 — Stream boundaries

An application sends the ASCII bytes `CAT` and later `DOG` using two writes on an established TCP connection. Draw three possible sequences of receive reads that preserve the stream. Is `DOGCAT` valid as the ordered stream of this successful transmission? Explain why your read diagrams do not establish the TCP segment boundaries.

### Task 5 — UDP, Ethernet and padding

A fictional UDP message contains 12 bytes. Use the size assumptions in section 8. Calculate the UDP datagram, IPv4 packet, required Ethernet padding and total counted Ethernet frame size. Which of the bytes belong to application data? If the datagram is lost, what does UDP alone guarantee about its recovery?

### Task 6 — Multiple segments and link overhead

Assume 2,000 TCP application bytes, an idealized 1,500 B IP MTU and the IPv4/TCP/Ethernet assumptions in section 8. Fill maximum-sized data segments first, then the remainder. Calculate the data bytes in each segment, packet sizes, frame sizes and total counted overhead. State why this is not a traffic or bandwidth prediction.

### Task 7 — Choose a more accurate protocol stack

Sketch the conceptual nesting for (a) HTTP/1.1 over TCP, (b) HTTPS using TLS over TCP, (c) HTTP/3 over QUIC over UDP and (d) a TCP loopback connection. For each, identify whether a physical Ethernet transmission is required by the scenario. For (a)–(c), assume an external destination but note that the actual link can be Ethernet or another technology.

### Task 8 — Diagnose from limited evidence

Consider three independent synthetic observations:

- A: an interface is associated with Wi-Fi, but the application reports a name-resolution failure.
- B: an application receives HTTP 404 from a reverse proxy.
- C: two local processes communicate successfully using an explicit loopback address, but a remote client times out.

For each, identify the evidence boundary, two plausible hypotheses and a next safe observation using only supplied or authorized data. Explain which conclusions would be unsupported. No network tests are required for this exercise.

### 13.1 Answer guide

**Task 1.** Destination MAC and Ethernet FCS are link-layer information (local delivery and error detection). IPv6 destination and Hop Limit belong to the Internet layer (destination and forwarding lifetime). TCP destination port and UDP source port belong to transport (endpoint identification in context). HTTP status and DNS query belong to application protocols (response meaning and name-resolution request). An IP address identifies a network-layer endpoint; a port helps distinguish a transport endpoint within the relevant addressing and protocol context. Neither is a permanent user identity.

**Task 2.** Application = 80 B; TCP = 100 B; IPv4 = 120 B; Ethernet = 138 B (14 + 120 + 4). No padding is needed. Non-application bytes = 58 B. The application bytes are TCP payload, TCP segment is IP payload, and IP packet is Ethernet payload. Ethernet has an FCS trailer under the given model.

**Task 3.** On LAN B, MAC S → RR, IP `198.51.100.20` → `192.0.2.10`, ports 8080 → 51000, TTL 50. On LAN A, MAC RL → C, same IP endpoints and ports, TTL 49, updated IPv4 header checksum. Ordinary routing does not require the router to interpret the application payload. Under the assumptions the response uses the same connection with reversed sending direction.

**Task 4.** Possible successful reads: `CATDOG`; `CAT` then `DOG`; `C` then `ATD` then `OG`. `DOGCAT` is not the original ordered stream. The boundaries of calls that supply and consume bytes are not guaranteed to align with transport segmentation. Missing bytes must not be treated as successful complete delivery.

**Task 5.** UDP = 8 + 12 = 20 B. IPv4 = 20 + 20 = 40 B. Padding = 46 − 40 = 6 B. Ethernet = 14 + 40 + 6 + 4 = 64 B. Only the original 12 B are application bytes. UDP itself supplies no retransmission guarantee for a lost datagram.

**Task 6.** Data split = 1,460 + 540 B; IP packet sizes = 1,500 and 580 B; Ethernet sizes = 1,518 and 598 B. Total = 2,116 B; overhead = 116 B. It excludes setup, acknowledgments, losses, retries, response traffic, physical transmission overhead and other protocol fields. Actual segment sizes can differ.

**Task 7.** For an Ethernet example: (a) Ethernet/IP/TCP/HTTP bytes; (b) Ethernet/IP/TCP/TLS-protected bytes; (c) Ethernet/IP/UDP/QUIC with protected HTTP/3-related data. All are conceptual and can contain partial or control data. Physical Ethernet is not required for these protocols; they may use Wi-Fi, virtual links or other media. (d) application/transport/IP local processing with no physical network transmission. A real loopback implementation may still use logical interface structures.

**Task 8.** A: association supports the link observation; resolver configuration, resolver availability or underlying path issues are possible. Inspect supplied local IP/route and name-resolution evidence. Do not conclude the Internet is down. B: an HTTP response came from a configured component; wrong requested path or reverse-proxy route behavior may explain it. Inspect authorized request metadata and relevant redacted proxy evidence. Do not conclude the origin received the request. C: the same-host path works; loopback-only binding or remote path/policy delay are plausible. Review supplied local listener scope and authorized remote request context. Do not assume a specific firewall caused the timeout. Other defensible hypotheses are acceptable when grounded in the evidence.

## 14. Common misconceptions and corrections

| Incorrect assumption | Correct engineering understanding |
|---|---|
| TCP/IP always uses TCP. | The suite includes other transports and network-layer control protocols. |
| Each layer is a separate physical device. | Layers describe functions; hosts and devices can implement multiple roles. |
| OSI and TCP/IP numbering are identical. | Their groupings differ; use conventional OSI labels with care. |
| All protocols add a fixed header and trailer. | Formats vary; trailers, options, padding and control units differ. |
| Every packet carries a complete application message. | Message framing, transport units and IP packets are different boundaries. |
| One TCP write equals one received read. | TCP exposes an ordered stream, not application write boundaries. |
| Every UDP datagram equals one wire frame. | Fragmentation, encapsulation and link technology affect representations. |
| A router forwards using the final server's MAC everywhere. | A routed Ethernet hop uses local link identifiers for its next recipient. |
| IP packets never change in a router. | Ordinary forwarding updates lifetime fields; IPv4 updates its header checksum. Other mechanisms can change additional fields. |
| TLS is exactly OSI layer 6 in every implementation. | Security functions do not have a universal one-to-one placement in these teaching models. |
| HTTPS always runs over TCP. | HTTP/3 uses QUIC over UDP. |
| Every network request produces physical Ethernet frames. | Loopback and other link technologies provide different paths. |
| An FCS proves the sender is authentic. | An error-detection check is not cryptographic authentication. |
| DNS failure means the server is offline. | Name resolution may fail for several reasons without evidence of server health. |
| A 404 is evidence that the network connection failed. | An HTTP response was obtained from some component; it is not itself a connection failure. |
| A successful TCP transfer proves a business operation succeeded. | Transport and application-level acceptance are different contracts. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes questions

1. What problem does layering solve? Define layer, protocol, service and interface.
2. Draw the four-layer TCP/IP model and state one responsibility for each layer.
3. Classify a MAC address, destination IP, TCP port and HTTP status by layer.
4. What is the payload of an IPv4 packet carrying TCP? What is the payload of the enclosing Ethernet frame in the idealized no-padding case?
5. Explain the processing order at a sender and receiving host.
6. In the two-LAN trace, explain why the first frame targets the gateway MAC but the packet targets the server IP.
7. Which fields change during ordinary IPv4 routing in the worked example, and which remain the same? State the assumptions.
8. Why can a TCP read return fewer or more bytes than a single application write? How is this different from a UDP datagram?
9. Calculate the Ethernet frame size for 200 B of TCP application data under section 8 assumptions. Calculate its non-application byte count.
10. How do HTTPS over TCP and HTTP/3 over QUIC differ at this foundational level?
11. Does loopback require a physical Ethernet transmission? What does a successful loopback request fail to establish?
12. A client receives 404; another reports a connection timeout. Explain why the observations do not establish the same failure or an exact root cause.

### 15.2 Answer cues (consult after attempting)

| Question | Minimum accurate reasoning |
|---|---|
| 1 | Divide responsibilities, reuse lower services, separate shared protocol rules from local access boundaries. |
| 2 | Application meaning; transport endpoint delivery; Internet addressing/forwarding; link local delivery. |
| 3 | Link, Internet, transport, application, respectively. |
| 4 | TCP segment; IP packet. Payload is relative to the enclosing protocol. |
| 5 | Downward packaging and link delivery; upward validation/interpretation and data delivery. |
| 6 | Local next hop and final network-layer destination are different concepts. |
| 7 | Link addresses and FCS, TTL and IPv4 checksum change; IP endpoints, TCP ports and payload stay under ordinary no-NAT/no-proxy/no-fragmentation assumptions. |
| 8 | TCP provides a stream and applications define message boundaries; UDP preserves datagram boundaries subject to delivery/buffer constraints. |
| 9 | TCP 220 B, IP 240 B, Ethernet 258 B; overhead 58 B. |
| 10 | TLS-protected data over TCP versus secure QUIC transport over UDP; HTTP/3 is not TCP. |
| 11 | No physical link transmission needed; does not establish remote path reachability or service exposure. |
| 12 | 404 indicates an HTTP response; timeout describes a waiting limit reached, with several potential causes. |

### 15.3 Lesson-level mastery gate

Suggested self-check: award one point per question for complete correct reasoning, half a point for a substantially correct but incomplete explanation, and zero for incorrect or missing answers. Aim for at least 10/12, then correct every missed concept. This is a lesson-level practice target, not a replacement for the module's later acceptance criteria or official mastery assessment.

Regardless of score, do not mark L04 mastered if you cannot independently demonstrate these critical checkpoints:

- [ ] Draw and explain the four layers, including the approximate OSI correspondence.
- [ ] Correctly identify frames, IP packets, TCP segments and UDP datagrams.
- [ ] Classify MAC, IP, port and HTTP status without mixing their roles.
- [ ] Draw nested header/payload relationships and reverse the receiver processing.
- [ ] Trace two Ethernet links through a router with correct MAC/IP/port roles and TTL behavior.
- [ ] Explain why a message, transport unit and physical frame are not one-to-one.
- [ ] Correctly calculate frame size, overhead and padding under stated assumptions.
- [ ] Recognize TLS, QUIC, loopback and middlebox exceptions to the basic diagram.
- [ ] Explain why an HTTP 404 does not establish a network connection failure.
- [ ] Complete the guided and independent paper activities, including evidence labels and corrections.

If a checkpoint fails, revisit the corresponding section: 2–4 for responsibilities, 5–6 for encapsulation and routing, 7–8 for boundaries and calculations, 9 for protocol variations, 10 for diagnostic reasoning. Reattempt with different synthetic values. Keep the remaining gap and reassessment date in the learning journal. No live networking evidence is required for this lesson, and paper completion must not be recorded as a live module laboratory pass.

## 16. Summary and next learning boundary

The TCP/IP model separates application meaning, endpoint delivery, inter-network packet forwarding and local link transmission. Encapsulation associates higher-layer data with the protocol information needed by lower-layer delivery. The receiver interprets these units and makes the appropriate data available to the application. A router typically processes and replaces the link representation while forwarding IP and updating applicable network-layer fields; it need not consume the application message. Real traffic may involve many units, buffering, segmentation, retransmission, encryption, tunnels, virtual interfaces or proxies. Always state assumptions and distinguish expected structure from observed evidence.

Before moving on, draw from memory a client, a router and a server with two local links. Annotate the local MAC destination and final IP destination, the transport port, and the application payload. Explain how these differ and how a failed request might be investigated without guessing. Record the final result and any remaining misconception in L04 of `learning-notes.md`.

**Next theoretical lesson:** `05-ip-addresses-ipv4-ipv6-and-subnet-prefixes.md`. It expands the Internet-layer addressing model into IPv4, IPv6, prefix notation and simple subnet membership. No advanced routing configuration or packet capture is needed to begin it.
