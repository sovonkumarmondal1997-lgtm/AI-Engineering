# 11 — Ports, Sockets and Listening Services

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `11-ports-sockets-and-listening-services.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** If several applications use the same computer and IP address, how does the operating system direct incoming transport data to the appropriate communication endpoint, and how can an engineer verify that a service is actually listening?

**Study method:** Predict → draw → calculate → inspect → explain → correct. Record your reasoning in entry L11 of `learning-notes.md`. Unless explicitly recorded by you during the guided activity, all addresses, port assignments, process IDs, socket tables and outcomes in this file are synthetic (S) or expected, not observed measurements. Use paper or an existing editor for all exercises. The optional live component uses only your own authorized IPv4 loopback fixture and existing tools; the live local skill remains pending if it cannot be performed safely.

## 1. Learning objectives and prerequisite readiness

After completing this lesson, you should be able to:

- Distinguish an IP address, transport protocol, port number, endpoint, socket and process.
- Explain the 16-bit port number space and interpret conventional service port assignments without confusing them with running services.
- Explain how a TCP server creates, binds and listens on a socket and accepts a connection, and how a TCP client connects.
- Explain why a listener and an accepted socket have different responsibilities even when their local ports match.
- Identify local and remote endpoints and construct the TCP connection tuple for both perspectives.
- Explain ephemeral ports and why operating-system allocation ranges vary.
- Distinguish TCP listening and established states, UDP bound sockets and a recently closed TCP connection.
- Explain loopback, specific-address and wildcard binding; recognize address-family and network-namespace boundaries.
- Interpret a local socket table and distinguish a bind conflict, connection failure, and HTTP error.
- Observe and clean up your own temporary loopback listener without changing network configuration.
- Apply these ideas to local API testing, database connections, model-serving backends and reverse proxies.

### 1.1 Readiness check

| Prior learning | Recall before continuing |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | A bit has two possible values; a byte has eight bits; powers of two and inclusive ranges. |
| Module 08 — Operating Systems and Process Management | A running program is a process; the OS manages resources and may expose a process identifier (PID). |
| Module 12 — software runtime and process execution foundations | A program runs through an execution environment, may receive command-line arguments and can exit with a status. |
| Lesson 04 | IP supplies network-layer addressing; the transport layer carries application communication. |
| Lessons 05–06 | IPv4, IPv6, address scope, numeric loopback and `localhost`; wildcard binding is different from a destination. |
| Lesson 10 | TCP provides a reliable ordered byte stream while UDP provides datagrams without built-in delivery or ordering guarantees. |

Check yourself: What is the difference between a process and a program? How many values can 8 bits represent? Does a DNS answer establish a connection? Why does `127.0.0.1` on computer A not refer to computer B? Answers: a process is an executing instance; 256; no; loopback identifies the local networking context. Review the corresponding upstream lesson if any answer is unclear.

**Scope boundary:** Learn the socket lifecycle conceptually; no socket program authoring, privileged binds, external port scans, firewall changes, container deployment or production tuning. HTTP semantics belong to lesson 12; TLS to lesson 13; timing to lesson 14; firewall and proxy depth to lesson 15; comprehensive commands to lesson 16; TCP handshake and control mechanisms to lesson 17.

## 2. The delivery problem: one host, many applications

Imagine a workstation running a browser, a local AI development server and a database client. A network-layer destination address can identify where an IP packet is intended to go, but it cannot by itself tell the receiving transport implementation which communication endpoint should receive the data.

TCP and UDP provide additional identifiers called **port numbers**. The receiving OS uses the applicable protocol, addresses, ports and socket state to associate data with a socket. The application interacts with that socket rather than receiving every packet that reaches the host.

```text
                 One computer / networking context
        +------------------------------------------------+
        | Browser process    AI server     Database client|
        |       |                |                |      |
        |    socket A         socket B         socket C  |
        |       +----------------+----------------+      |
        |                  OS networking stack          |
        |                 TCP and UDP handling          |
        |                         IP                    |
        +-------------------------+----------------------+
                                  |
                            network interface
```

The diagram describes logical responsibilities, not a guarantee that every application uses exactly one socket. A single process may create many sockets; a socket may be shared by processes under particular OS mechanisms. The same machine may have many addresses and interfaces. A packet can also be discarded before reaching a socket due to invalid headers, policy, resource limits or no matching endpoint.

### 2.1 A useful analogy, with limits

An IP address resembles a building address; a port resembles a numbered delivery desk; a socket resembles an active communication facility at a desk. A conversation has two ends, so both the sending and receiving addresses and desk numbers matter. The analogy breaks down if you imagine that every desk must correspond to one process forever. Port assignments are reusable, protocol-specific and dependent on actual socket state.

| Concept | Question answered | Example (synthetic) |
|---|---|---|
| IP address | Which network-layer address is involved? | `127.0.0.1` |
| Transport protocol | Which delivery mechanism? | TCP |
| Port number | Which numbered transport endpoint context? | `8765` |
| Socket | Which OS-managed communication object? | A TCP listener created by a server |
| Process | Which running program has access to the socket? | A local development server |
| Application protocol | What do the exchanged bytes or messages mean? | HTTP |

Do not confuse a transport port with a USB port, Ethernet connector or an electrical interface. The former is a numeric protocol field; the latter are physical hardware interfaces.

## 3. Port numbers: representation and service conventions

A TCP or UDP header includes source and destination port fields, each 16 bits wide. Each field can represent an integer from 0 to 65,535. Both the sender and receiver matter.

```text
Simplified transport header (not the complete wire format)
+------------------------+------------------------+
| Source port: 16 bits   | Destination: 16 bits   |
+------------------------+------------------------+
| Other protocol-specific control information    |
+-------------------------------------------------+
| Application data, when present                  |
+-------------------------------------------------+
```

The TCP and UDP port-number spaces are distinct. A TCP listener at port 8765 does not itself consume UDP port 8765. A process that accepts TCP cannot automatically receive UDP datagrams on its TCP socket. Other address-family, namespace, policy and binding restrictions may apply.

### 3.1 Worked example 1 — 16-bit capacity

Each bit has two choices. With 16 independent binary positions:

```text
Number of encodings = 2^16 = 65,536
Smallest encoding   = 0
Largest encoding    = 2^16 - 1 = 65,535
```

The maximum value is not the number of encodings because counting begins at zero. Port zero is reserved in the IANA registry, not an ordinary service destination. Many OS socket APIs interpret a local bind to port zero as a request to allocate an available port. The resulting actual port must be read from the socket. UDP also defines a special zero source-port case; do not infer from this that a server should normally advertise destination port zero.

For practice, convert port 8765 to hexadecimal:

```text
8765 = 2 × 4096 + 2 × 256 + 3 × 16 + 13
     = 0x223D
     = 0010 0010 0011 1101 (16 bits)
```

This is a numeric representation, not a second port. Port 8765 and hexadecimal `0x223D` refer to the same number. Application tools usually display decimal port numbers.

### 3.2 IANA port ranges

| Range (inclusive) | IANA category | Number of values |
|---|---|---:|
| 0–1023 | System / well-known ports | 1,024 |
| 1024–49151 | User / registered ports | 48,128 |
| 49152–65535 | Dynamic / private ports | 16,384 |

These are registry categories, not an OS's permission rules or a universal ephemeral allocation configuration. Some values within the assignable ranges are reserved or unassigned. Dynamic/private ports are not assigned by IANA to named services. Some operating systems restrict binding low-numbered ports to privileged processes or require an appropriate capability; the precise policy varies. Use only an approved, unused nonprivileged lab port here.

### 3.3 Worked example 2 — inclusive range arithmetic

For the dynamic/private range, the count is `65535 - 49152 + 1 = 16384`. Adding the three category sizes gives `1024 + 48128 + 16384 = 65536`.

If a hypothetical OS allocator used ports 51000 through 51099 inclusive, it would have 100 candidate numbers. This is a teaching pool, not a claim about a real OS configuration or a hard system-wide connection limit. Concurrent use depends on the full connection identity, local addresses, protocol, reserved values, allocation rules and socket states.

### 3.4 Conventional service ports

| Service/protocol | Common port | Transport context |
|---|---:|---|
| SSH | 22 | TCP |
| DNS | 53 | UDP and TCP |
| HTTP | 80 | Commonly TCP for HTTP/1.1 or HTTP/2 |
| HTTPS | 443 | Commonly TCP with TLS; HTTP/3 commonly uses QUIC over UDP |
| Local HTTP lesson fixture | 8765 | TCP, explicitly chosen for this module |

A convention helps clients and servers agree on a destination. A service can be configured for a different port, and another application can bind an available number. A listener at TCP port 443 does not establish that TLS is active, the certificate is valid, or the expected service is healthy. The number alone is not authentication, authorization or encryption. Do not contact arbitrary endpoints to identify their service.

## 4. Sockets: the application-to-OS communication boundary

A **socket** is a communication abstraction exposed by the OS through an API. A process can obtain a handle or descriptor referring to a socket, configure it, and request communication. The networking implementation maintains the corresponding resources: addressing information, protocol state, send/receive buffers, error information and applicable policies. Exact object layout and ownership vary by OS and runtime.

A socket is not necessarily an Internet socket. Local IPC sockets can use other address families and may have no IP address or transport port. This lesson concentrates on IPv4/IPv6 TCP and UDP sockets.

### 4.1 Three decisions when creating an Internet socket

| Decision | Meaning | Introductory example |
|---|---|---|
| Address family | Kind of addressing used | IPv4 (`AF_INET`) or IPv6 (`AF_INET6`) |
| Socket type | Communication interface requested | Stream (`SOCK_STREAM`) or datagram (`SOCK_DGRAM`) |
| Protocol | Specific transport implementation | TCP or UDP |

For typical Internet sockets, stream sockets use TCP and datagram sockets use UDP. Do not assume every stream socket in every address family uses TCP. Libraries may choose the appropriate protocol implicitly. You do not need to write API calls in this lesson.

### 4.2 Socket versus endpoint

An **endpoint** is an addressing description of one side of communication, such as `127.0.0.1:8765` in TCP context. An endpoint description is a set of values, not an allocated OS object. A socket can exist before it has a local address or before it connects. A listening socket has a local bind and no single connected remote peer. An established TCP socket has local and remote endpoint information.

For IPv6, use brackets when displaying an address together with a port, for example `[::1]:8765`. The address itself is `::1`; the brackets distinguish its colons from the port separator.

```text
TCP endpoint description: 127.0.0.1:8765
                         |         |
                      IP address  port

Socket: OS-managed object with protocol and state
Process: execution context with a handle to that object
```

A URL may include a scheme, host name, explicit port and path, such as `http://127.0.0.1:8765/index.html`. Only the address and port (with protocol context) describe the transport endpoint. The `/index.html` part belongs to the application-level request; the kernel does not create a TCP port for each URL path.

### 4.3 How incoming data reaches a socket

**Multiplexing** means multiple conversations share networking resources. **Demultiplexing** means incoming information is classified and delivered to its appropriate endpoint. In a simplified established TCP case, IP indicates the transport protocol and TCP supplies ports; the OS matches address and port information against connection state. In a new connection case, the OS may match a suitable listening socket instead. UDP lookup uses datagram socket bindings and, if applicable, peer restrictions; exact rules and sharing options depend on OS behavior.

This is not the same as a switch's MAC forwarding table or a router's destination-prefix table. Those decisions from lessons 03 and 07 concern delivering frames or packets toward a network location. Socket selection concerns which communication object at the receiving system is appropriate.

## 5. TCP server lifecycle: create, bind, listen and accept

A server is a program performing a service role. A listener is the OS-level communication endpoint that permits incoming TCP connection establishment under the applicable policy. Starting a process does not necessarily start a listener: initialization may fail, configuration may specify a different address, or the application may intentionally be a background worker without inbound TCP.

### 5.1 Conceptual sequence

```text
Server application                     OS networking stack
       |                                        |
       | socket() ----------------------------> | create object
       | <------------------------------------- | return handle
       | bind(127.0.0.1, 8765) ---------------> | associate local address/port
       | listen() ----------------------------> | prepare for incoming connections
       |                                        | LISTEN
       | accept() ----------------------------> | wait for/take queued connection
       |                   client connects ---> | TCP connection establishment
       | <------------------------------------- | return connected socket
       | read/write on connected socket ------> | exchange stream bytes
       | close connected socket --------------> | release application handle
       |                                        | listener can remain available
       | close listener at shutdown ----------> | stop accepting via that socket
```

This diagram describes a common blocking API model. Real programs may use asynchronous APIs, thread pools, multiple workers or event loops. `accept()` is not the TCP handshake itself: the OS can complete establishment and queue a connection before the application retrieves it. A listening socket is not used as the connected byte stream for all clients.

| Operation | What it does | What it does not prove |
|---|---|---|
| `socket()` | Obtains a socket object/handle. | That a service can be reached. |
| `bind()` | Associates the socket with a local address and port under applicable binding rules. | That the socket is already listening. |
| `listen()` | Prepares a suitable connection-oriented socket to accept incoming connections. | That the application is responsive or ready to complete requests. |
| `accept()` | Retrieves an incoming connection as a new connected socket. | That an HTTP or database request has succeeded. |
| `close()` | Releases the application reference; transport cleanup follows the implementation and connection state. | That all related kernel state immediately disappears. |

### 5.2 Binding conflicts

Two independent applications trying to bind overlapping local TCP addresses and the same port in the same networking context commonly encounter an address-in-use error. For example, an existing listener at `127.0.0.1:8765` can prevent another independent server from binding that same endpoint. A wildcard bind may also conflict with a specific bind that overlaps it.

Exact rules depend on protocol, address family, scope, socket state, reuse options and OS policy. Certain frameworks deliberately share a listener or distribute connections across cooperating sockets; that is an exception to the ordinary independent-server model. Do not change reuse options, kill a process, or elevate privileges to force an example to work.

A bind error occurs during local endpoint setup. It is different from a client-side failure to connect, and different from an application responding with an HTTP 404.

### 5.3 Backlog and service readiness

A listener can have a queue of connections awaiting application acceptance. Its backlog setting relates to pending connections; exact queue semantics and OS limits vary. A backlog value is not a universal limit on simultaneous active connections, requests per second or users. A program can accept connections but process requests slowly, or listen before a model or database dependency is ready.

Use the following reasoning stages:

```text
Process exists → local bind succeeds → TCP listener exists
             → TCP connection succeeds → application responds
             → response meets application requirements
```

Each stage supplies different evidence. Earlier stages do not guarantee later ones. A listening service is a necessary condition for a fresh direct TCP connection to an ordinary local server, but is not sufficient for application correctness.

## 6. TCP client lifecycle and ephemeral ports

A client normally creates a socket and asks the OS to connect to a specific remote endpoint. In the common case where it has not explicitly bound a local endpoint, the networking implementation selects an appropriate source address and local port under its rules. TCP then attempts connection establishment. After success, the application can exchange bytes over that socket. The client does not usually call `listen()` or `accept()` for this outbound connection.

```text
Client process                  OS                     Server listener
    | create socket              |                            |
    | connect(remote address,    |                            |
    |         remote port) ----> | choose local endpoint      |
    |                            | --- TCP establishment ---> |
    |                            | <--- peer response ------- |
    | <--- success or error ---- |                            |
    | exchange application data if connected                  |
```

An **ephemeral port** is a temporarily allocated local port, commonly used by outgoing connections. The same server address and port can be used repeatedly while client local ports vary. Allocation ranges, reservation rules and selection algorithms are OS-specific and configurable; a high number is not proof that it was assigned automatically. A server can also request automatic allocation when appropriate. Do not change any allocation settings in this module.

### 6.1 Worked example 3 — source and destination reversal

A synthetic client uses `127.0.0.1:51001` to connect to `127.0.0.1:8765`.

| Direction | Source IP | Source TCP port | Destination IP | Destination TCP port |
|---|---|---:|---|---:|
| Client → server | `127.0.0.1` | 51001 | `127.0.0.1` | 8765 |
| Server → client | `127.0.0.1` | 8765 | `127.0.0.1` | 51001 |

The server does not need to open a new listener at 51001 to reply. It uses its connected socket, and the client's socket is already part of the conversation. Both directions use the same logical TCP connection. The source and destination roles change with packet direction. The client may later close its connection and obtain a different port on a future attempt.

## 7. Connection tuples and simultaneous clients

For ordinary IP/TCP connections within one networking context, the local IP address, local port, remote IP address and remote port identify the connection relative to one endpoint. This is commonly called the **TCP four-tuple**. Include the transport protocol to obtain the common **five-tuple** used in flow descriptions. Networking context and address family also matter; these tuples are not global identifiers across every namespace, time period, NAT boundary or host.

### 7.1 Worked example 4 — one listener, two clients

Use the exact roadmap's synthetic example. All sockets are in one IPv4 loopback networking context.

```text
Client A                         Server process
127.0.0.1:51001 <---- TCP ----> accepted socket A
                                 local  127.0.0.1:8765
                                 remote 127.0.0.1:51001

Client B
127.0.0.1:51002 <---- TCP ----> accepted socket B
                                 local  127.0.0.1:8765
                                 remote 127.0.0.1:51002

                               Separate listener (new connections)
                                 127.0.0.1:8765 LISTEN
```

The arrows represent two separate established connections after setup, not a claim that TCP payload is delivered to the listener. Both accepted sockets originate from connections accepted through that listener.

| Server-side object | Local endpoint | Remote endpoint | TCP state (illustrative) |
|---|---|---|---|
| Listener L | `127.0.0.1:8765` | None selected | LISTEN |
| Connected socket A | `127.0.0.1:8765` | `127.0.0.1:51001` | ESTABLISHED |
| Connected socket B | `127.0.0.1:8765` | `127.0.0.1:51002` | ESTABLISHED |

Four-tuple A: `(127.0.0.1, 8765, 127.0.0.1, 51001)`.

Four-tuple B: `(127.0.0.1, 8765, 127.0.0.1, 51002)`.

Both have the same server IP and port; the remote ports differ, so the connections can coexist. The listener is not a third established connection; it is the local socket that accepts new ones. At the client A perspective, the tuple is reversed: `(127.0.0.1, 51001, 127.0.0.1, 8765)`.

### 7.2 Two different client hosts

Clients can use identical local port numbers if their addresses are different. Example: documentation-only clients `192.0.2.10:51001` and `192.0.2.11:51001` connect to documentation-only server `198.51.100.20:443`. The server sees distinct remote IPs in this simplified non-NAT example. NAT may rewrite the externally visible endpoints (lesson 07). Do not connect to these documentation addresses.

An application-level request count is not a TCP connection count. A single connection may carry many requests sequentially or, under appropriate protocols, concurrently. Some requests may use multiple connections. Closing a request need not close the connection. Later HTTP lessons develop this distinction.

### 7.3 Worked example 5 — count connections, not just port numbers

Assume one server IP and port, two distinct client IPs, and 25 simultaneous connections from each client, each using a distinct source port for that server. With no NAT and no collisions, the server has `2 × 25 = 50` established connections in the simplified model. It can still use one listening port. If every accepted socket is retained by the process, there are 50 accepted socket objects plus the original listener in this example; other process handles and internal kernel structures are excluded. This is an accounting exercise, not a capacity forecast. Memory, descriptors, CPU, queue limits and application scheduling can be bottlenecks.

## 8. Listening, established and other socket states

TCP maintains connection state. A status display is a snapshot that may change before the next observation. Use it as evidence for a specific time and networking context.

| TCP state | Foundational meaning |
|---|---|
| LISTEN | A local socket is prepared for incoming connection requests. |
| SYN-SENT | An active connection attempt has been initiated; completion is pending. |
| SYN-RECEIVED | Connection establishment is in progress after receiving a request. |
| ESTABLISHED | TCP connection establishment has completed; application data may be exchanged. |
| CLOSE-WAIT | The peer has initiated orderly closure; local application closure is pending. |
| TIME-WAIT | TCP retains state after certain closure sequences to handle delayed segments and closure reliability. |

The state names and intermediate transitions are a preview, not an exhaustive TCP state diagram. Lesson 17 studies establishment and control in more detail. ESTABLISHED does not mean data is actively flowing at this instant. TIME-WAIT is not a listening service and is not by itself a defect. Closing a listener prevents new connections through it but does not necessarily close independently retained connected sockets. A service shutdown procedure may close both.

### 8.1 Read a synthetic socket table

```text
SYNTHETIC teaching table (not literal OS output)
Protocol State        Local                 Remote
TCP      LISTEN       127.0.0.1:8765        —
TCP      ESTABLISHED  127.0.0.1:8765        127.0.0.1:51001
TCP      ESTABLISHED  127.0.0.1:8765        127.0.0.1:51002
TCP      TIME-WAIT    127.0.0.1:51000       127.0.0.1:8765
UDP      BOUND        127.0.0.1:8765        —
```

There is one TCP listener, two server-side established connections, a recently closed TCP flow on the client side, and one bound UDP socket. The UDP row uses a descriptive label, not a promise about the wording a real tool displays. A full same-host table might also show the two corresponding established client-side TCP sockets; they describe the other ends of the same two connections, not four independent connections. A dash or wildcard in a listener's remote column is not an active connection to that address.

## 9. UDP sockets: bound endpoints without TCP listening

UDP uses source and destination ports but does not establish a TCP-style connection or accept a separate stream socket for every remote peer. A typical UDP server binds a local address and port, receives datagrams through that socket and obtains sender information from the API. It may send a response to the sender. Datagram boundaries are preserved at the socket interface, subject to buffer truncation and other API behavior; UDP itself does not ensure delivery, ordering or duplicate protection.

```text
Client A sends UDP datagram ----+
                               +--> UDP socket bound to local port
Client B sends UDP datagram ----+      receives individual messages
                                      with sender information
```

Some APIs allow `connect()` on a UDP socket. This generally sets a default peer and affects which datagrams the socket receives; it does not perform the TCP handshake, create TCP reliability, or verify the remote application is listening. A successful UDP send is not proof of remote receipt.

| Property | TCP server | Typical UDP receiver |
|---|---|---|
| Local bind | Yes, explicit or API-managed | Yes, explicit or API-managed |
| TCP-style listen and accept | Yes | No |
| Per-connection accepted stream socket | Yes | No, not inherent to UDP |
| Data interface | Ordered byte stream | Datagram messages |
| Observing an endpoint proves | Local socket state at observation time | Local socket binding at observation time |

The same number can be used for both protocols because their endpoint spaces are distinct. For example, `TCP 8765` and `UDP 8765` are different transport contexts. This is a conceptual example only; no UDP traffic is required.

## 10. Binding scope, address families and networking contexts

A local bind selects the address scope on which a socket can receive applicable traffic. It is not a routing instruction, and it is not a firewall or an authentication policy. A server's listening address must be interpreted together with its address family, transport and network context.

### 10.1 Compare binding choices

| Bind description (synthetic) | Meaning for an ordinary TCP listener |
|---|---|
| `127.0.0.1:8765` | IPv4 loopback only, within the same networking context. |
| `[::1]:8765` | IPv6 loopback only, within the same networking context. |
| `192.0.2.10:8765` | Specific IPv4 address, assuming the host owns it in the hypothetical network. |
| `0.0.0.0:8765` | IPv4 wildcard: accepts applicable connections addressed to local IPv4 addresses, subject to OS and network policy. |
| `[::]:8765` | IPv6 wildcard; IPv4-mapped connection handling depends on OS and socket configuration. |

The documentation address in the table is not for assignment to your machine. Wildcards are shown only for comparison. **Never use wildcard, LAN, public, or forwarded binding for this lesson.** A wildcard is not a suitable destination URL for this exercise; a client must use the intended concrete address. Firewall restrictions may still prevent external access to a wildcard listener. Likewise a loopback listener is not authentication: other processes in the same context may contact it. An authorized local proxy, tunnel or forwarding component could relay access to a loopback service; the bind alone is not a complete security guarantee.

```text
Host A                                    Host B
+------------------------------+          +-------------------------+
| process A                    |          | process B               |
|    | 127.0.0.1:8765          |          |    | 127.0.0.1:8765     |
|    v                         |          |    v                    |
| listener on A's loopback     |          | B's own loopback stack  |
+------------------------------+          +-------------------------+
         | LAN interface A                         | LAN interface B
         +------------------- network -------------+

B cannot reach A's loopback listener by addressing B's own 127.0.0.1.
A direct request to A's LAN address does not match A's loopback-only bind.
```

The server and client in the practical must run inside the same host networking context. IPv4 and IPv6 are different address families: a client choosing `::1` may not reach a listener bound to `127.0.0.1`. A hostname such as `localhost` can resolve to either or both, and application address-selection behavior varies. Use explicit IPv4 loopback in this lesson to eliminate that ambiguity. Do not modify hosts files, DNS or IPv6 settings to fix a mismatch.

### 10.2 Network namespaces and virtual environments

A networking context can contain its own interfaces, routes, addresses and socket bindings. Linux network namespaces, for example, isolate many of these resources. Two independent containers or a host and virtual machine may each have a loopback endpoint at the same numeric address and port, without referring to the same service. Some environments share a network namespace or provide explicit port-forwarding features; those change the relationship. Do not assume every container or WSL setup behaves identically.

```text
Context A                          Context B
127.0.0.1:8765 -> Service A        127.0.0.1:8765 -> Service B
     separate local resources           separate local resources

Same text endpoint, different networking contexts.
```

Keep both terminals in the same environment during the lab. No container, VM, remote machine or port forwarding is required. If you are unsure which context you are in, use paper practice instead until a mentor can help establish the environment.

## 11. Engineering relevance and evidence-based diagnosis

### 11.1 Applications and trade-offs

| Engineering situation | What socket reasoning contributes |
|---|---|
| FastAPI development | Check that the intended local service actually listens on the chosen address and port before investigating the application path. |
| Database connectivity | Separate hostname lookup, database listener, transport, authentication and query execution. |
| Model-serving health checks | Distinguish process existence, listener readiness and meaningful inference readiness. |
| Reverse proxy and backend | Separate the proxy's client-facing listener from its connection to the upstream service. |
| Distributed training or worker coordination | Understand multiple concurrent peer connections and address/context configuration; defer implementation. |
| Local development with containers | Avoid treating host loopback and container loopback as interchangeable. |

A reverse proxy can accept a client connection at its own service port and create a separate outbound connection to a backend listener. The backend's port may differ from the client-facing port. A proxy response is not automatic proof that the backend was reached. This is a conceptual architecture, not a setup instruction.

```text
Client ---- TCP connection 1 ----> Reverse proxy
                                    client-facing listener
                                           |
                                  TCP connection 2
                                           v
                                    Model API backend
                                    internal listener
```

Key trade-offs: loopback-only binding narrows direct exposure but cannot serve a remote client directly; a persistent connection can avoid repeated connection setup but consumes resources; a large number of sockets may increase memory and scheduling demands; a listener may accept connections before a model has loaded. An application-level readiness check should verify the intended service contract, not merely the presence of a port. Defer production architecture, resource sizing, and tuning to later curriculum.

### 11.2 Symptoms versus verified causes

| Observation | Plausible explanations | Safe next step | Not established |
|---|---|---|---|
| Your server reports address already in use | Conflicting bind or retained socket state | Inspect the intended local endpoint; leave existing processes alone; choose approved unused alternative | That an unrelated process is malicious |
| No matching listener is visible | Server stopped, wrong context, wrong address or limited tool visibility | Verify your own process output and context | That no listener exists anywhere |
| Loopback connection refused | No matching listener or active rejection | Check the exact local address, protocol, port and listener state | That the Internet is down |
| Connection times out | Policy, path, resource pressure or service delay | Record the phase and check local evidence; avoid repeated attempts | That a firewall is certainly responsible |
| TCP established but no application response | Application busy, protocol mismatch, dependency delay or incomplete request | Review only your own fixture or authorized application evidence | That the application is healthy |
| HTTP 404 | Responding HTTP component reports the resource was not found or is not disclosed | Check the intended path and responding component | That the port was closed or the origin necessarily received the request |
| UDP endpoint visible but no response | Wrong peer, datagram loss, policy, protocol mismatch or app behavior | Inspect supplied evidence or your own authorized configuration only | That a TCP handshake failed |

Use an observation → hypothesis → bounded next check → conclusion workflow. An error string is evidence for a particular operation, not always a unique root cause. If evidence conflicts, record both and identify what is missing. Do not run arbitrary port scans, try alternative hosts, kill unrelated processes, disable firewall protection or bypass a required proxy.

## 12. Guided practical activity — observe a local listener

**Purpose:** Match an actual local listener's address, port and state to the conceptual diagram. Distinguish a successfully transferred HTTP response from a port-level failure, and verify cleanup. This is a lesson-level activity, not the later full guided lab or project. No programming knowledge is required. The two-client connection table in section 7 remains a paper exercise; short HTTP requests may finish before an ESTABLISHED snapshot can be taken.

### 12.1 Admission and safety

Use only your own authorized machine and an existing trusted Python 3 interpreter, an existing curl executable (or an approved browser for the positive and missing-path cases), two ordinary terminals in the same networking context, and existing OS socket inspection tools. No new installation, elevated privilege, paid account, network administration, external target, packet capture or cloud service. If permission, tools, or visibility are missing, use section 12.7; keep the corresponding live requirement pending.

Use a private workspace and create a **new empty directory** named `net11-fixture` (or a different new name). Use an existing editor to create only `index.html` containing the synthetic marker `network-lab-ok`. Confirm the exact filename, no unrelated files, no symlinks and no secrets. Do not serve your home directory, Downloads, source repository, or a shared folder. Do not use a wildcard address. The built-in HTTP fixture is for local teaching only, not production or untrusted clients.

Inspect installed tool versions: `python3 --version` or the available Windows `py --version` / `python --version`; `curl --version` on Unix, `curl.exe --version` in Windows PowerShell. Confirm that the installed version supports the documented options. If the command is unavailable, record missing tooling, not a network failure. Never install a tool just to complete this lesson.

### 12.2 Choose the platform inspection command

| Platform | Read-only inspection | Interpretation |
|---|---|---|
| Windows PowerShell | `netstat -ano -p tcp` | Examine the exact local IPv4 address, numeric port, LISTENING state and PID if shown. |
| Linux | `ss -ltn` | TCP listeners only; numeric endpoints; identify exact local bind. |
| macOS | `lsof -nP -iTCP:8765 -sTCP:LISTEN` | Show visible TCP listeners matching the selected port; confirm syntax with installed `man lsof`. |

`-ltn` selects listening TCP sockets with numeric output in `ss`. Windows `-a`, `-n`, `-o` request connections/listeners, numeric addresses and owning process IDs; `-p tcp` filters the protocol. macOS `-nP` avoids host-name and port-name conversion. Tool output and access permissions differ. Linux's `ss -ltn` does not request process ownership; the foreground server output and matching endpoint support attribution, not a definitive ownership audit. Do not elevate permissions to see other processes. If the tool cannot establish a safe bind scope, stop the fixture and mark that observation unavailable.

Before launching the server, use the applicable command and look for the exact chosen port 8765. This is an advisory check: absence in the visible output is not a guarantee the bind will succeed. If occupied or uncertain, do not connect to that service or stop it. Choose another approved unused high port (e.g. 8766), replace every occurrence of the port in the practical commands, and recheck. If unsure, defer. Do not publish full socket tables, process IDs, unrelated endpoints, hostnames, IP addresses or user paths.

### 12.3 Start and verify the listener

1. Open terminal A in the new fixture directory. Confirm current location using `pwd` (POSIX) or `Get-Location` (PowerShell), and visually check it is the intended synthetic-only directory.
2. Use one installed interpreter command. On Linux or macOS:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

On Windows PowerShell, use one of the following, according to installed tooling:

```powershell
py -3 -m http.server 8765 --bind 127.0.0.1
```

or:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

3. Keep terminal A foregrounded. If startup fails, record the sanitized error and stop; never grant elevated privileges, allow a new firewall exception or terminate another process to make it succeed. If an address is unexpected, stop your own fixture with Ctrl+C immediately.
4. In terminal B, use the relevant inspection command. Verify the exact address `127.0.0.1` and selected TCP port in a listening state. If you cannot verify the explicit loopback scope or if an unexpected wildcard listener appears for your fixture, stop and do not issue the request.

Illustrative output patterns — not actual results:

```text
Linux (schematic):     LISTEN ... 127.0.0.1:8765 ...
Windows (schematic):   TCP 127.0.0.1:8765 ... LISTENING ...
macOS (schematic):     ... TCP 127.0.0.1:8765 (LISTEN)
```

The row describes a local endpoint at the instant of observation. It does not establish that any request has completed. Compare this row to the listener in section 7; the remote field does not represent a selected connected peer.

### 12.4 Issue two bounded loopback requests

Use terminal B, not the server terminal. The following uses curl's `--disable` as the first option to skip personal curl configuration for this reproducible local fixture, `--noproxy '*'` to keep this strictly local test from being sent to a proxy, and bounded connection/transfer times. This is permitted only for the explicit authorized loopback fixture. If organizational policy prohibits bypassing a proxy even for loopback, do not run this command; use supplied evidence instead. Do not apply this policy exception to any external request.

POSIX shell (Linux/macOS):

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/index.html
```

Windows PowerShell:

```powershell
curl.exe --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/index.html
```

Expected, assuming the fixture and filename are correct: HTTP status 200 and body containing `network-lab-ok`. Record what actually happened. For POSIX, record `echo $?` immediately after the curl command; for PowerShell, record `$LASTEXITCODE` immediately after `curl.exe`. Note the request in terminal A only if visible. Do not record unrelated logs. There is no TLS in this local plain-HTTP synthetic demonstration; do not send secrets.

Now request the missing file (do not create it). This is the second and final request while the fixture is running:

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/missing.txt
```

Windows: use `curl.exe` with the same arguments. Expected: an HTTP 404 response and ordinarily curl exit 0 without `--fail`, if the transfer completed normally. An HTTP error status and a curl transfer failure are different. No status, different status, or nonzero exit must be recorded as observed, not rewritten to fit the expected result. If the expected marker or responding component does not match your fixture, stop the exercise and investigate the scope locally.

If curl is missing and a browser is already available, you may use the two exact loopback URLs only, if policy permits and the browser does not forward the requests elsewhere. Record the content and visible errors; HTTP status is unverified unless the browser exposes it through existing familiar tools. Do not use private browser internals or install developer tools. Curl exit codes remain unavailable.

### 12.5 Stop and verify cleanup

1. Return to terminal A and stop **only your own foreground server** with Ctrl+C.
2. Recheck the exact chosen listening endpoint. The expected result is no matching listener for your fixture. Some recently closed TCP entries may remain; TIME-WAIT is not LISTEN. If you cannot verify cleanup, record the limitation and seek authorized assistance. Do not kill any unrelated processes.
3. If the chosen listener is confirmed absent, and no other process has taken that port, optionally repeat the original GET exactly once with the same bounds. Expected: connection failure, often curl exit 7, no HTTP response. If there is uncertainty about a replacement listener, omit this optional request. A different observed error is not a reason to repeatedly retry.
4. Remove only the synthetic file and directory you created, if desired, after the server is stopped. Preserve your minimal redacted learning notes. No settings should have been changed; state which checks you actually performed.

The HTTP 404 required a responding HTTP component; a bind conflict concerns server startup; the post-stop failure concerns connection establishment or access policy. These are distinct. Do not infer packet-level handshake details or timing from a socket table alone.

### 12.6 Evidence record

Use entry L11 in `learning-notes.md`. Record time/timezone, OS and tool version, approved scope, prediction, command or action, expected result, actual result, sanitized error/exit code, evidence category, inference, limitation and next safe step. Keep private data private; share only the explicit fixture loopback address/port and sanitized relevant state. No full diagnostic dumps or unrelated process data.

| Activity | Expected (not measured) | Your actual result | Evidence label |
|---|---|---|---|
| Preflight | No visible conflicting listener | Fill in | O or U |
| Start own fixture | Loopback-only TCP listener | Fill in | O or U |
| Inspect listener | Exact local address, port and state | Fill in | O or U |
| GET existing path | HTTP 200, expected marker | Fill in | O or U |
| GET missing path | HTTP 404; transfer may succeed | Fill in | O or U |
| Stop and recheck | Own listener absent | Fill in | O or U |
| Optional post-stop attempt | No HTTP response; connection error | Fill in or not attempted | O or U |

O = observed directly, I = inferred from evidence, S = synthetic, U = unavailable/unperformed. An inferred explanation may accompany an O result, but must not be mislabeled as a directly observed mechanism. Expected results do not count as observed. If you used a paper fallback, write S for its rows and U for missing live evidence.

### 12.7 Paper alternative (synthetic, not measured)

| Case | Fixture status | HTTP status | curl exit | Interpretation |
|---|---|---|---:|---|
| A | Listening on explicit loopback | 200 | 0 | Hypothetical successful fixture response |
| B | Listening on explicit loopback | 404 | 0 | Hypothetical HTTP error with completed transfer |
| C | Own listener absent | None | 7 | Hypothetical connection failure |
| D | Startup bind conflict | Not attempted | N/A | Server setup failure, not an HTTP result |

Draw the server socket, two client connections, and listener state before and after cleanup. Explain which layer each outcome belongs to. This satisfies conceptual practice only, not live execution. Complete the authorized observation when available and before full module mastery.

## 13. Independent practice

Attempt all eight tasks before reading the answer guide. Use paper or your notes; no additional live traffic is required. All values below are synthetic.

### 13.1 Tasks

1. **Port representation:** Calculate the maximum unsigned 16-bit value and total encodings. Convert port 443 to four hexadecimal digits and count how many integers are in the IANA dynamic/private range. Explain why that range is not necessarily your OS's actual ephemeral range.
2. **Lifecycle:** Put `accept()`, `listen()`, `bind()`, `socket()` and connected data exchange in a valid ordinary server sequence. Identify which object is used for data exchange, and which can accept more clients.
3. **Connection tuples:** A server listens at `127.0.0.1:8765`. Clients connect from `127.0.0.1:52001` and `127.0.0.1:52002`. Write the server-side four-tuples and client-side tuple for the first connection. Which fields differ?
4. **Capacity reasoning:** A hypothetical fixed-source-address client has 120 available candidate source ports for one remote TCP endpoint, with 30 distinct ports unavailable in this simplified model. Compute the remaining candidates and explain why this is not a general system-wide connection count. If two clients on different IPs each make 40 simultaneous connections to a server, how many accepted connections are there?
5. **Binding:** Explain whether a client on another machine can normally directly reach a server bound only to `127.0.0.1:8765`. Compare `[::1]:8765`, `0.0.0.0:8765` and `[::]:8765` conceptually. Identify the only permitted binding for the live lesson.
6. **Socket state:** Interpret the table below. Count the listener and distinct established TCP connections, and distinguish the UDP and TIME-WAIT rows. Assume the first two established rows represent opposite ends of the same connection.

```text
TCP LISTEN      127.0.0.1:8765  —
TCP ESTABLISHED 127.0.0.1:8765  127.0.0.1:52001
TCP ESTABLISHED 127.0.0.1:52001 127.0.0.1:8765
TCP TIME-WAIT   127.0.0.1:52002 127.0.0.1:8765
UDP BOUND       127.0.0.1:8765  —
```

7. **Failure diagnosis:** Case A: server startup reports address in use. Case B: client gets connection refused. Case C: client receives HTTP 404 with curl exit 0. Give a plausible hypothesis, a safe next check and one conclusion that cannot be drawn for each.
8. **AI engineering case:** A model API process is running and has an established TCP client connection, but no inference result arrives. Describe at least three independent explanations and how a service readiness check differs from checking a listener. A separate container reports it cannot reach the API using its own `127.0.0.1`; explain why without suggesting configuration changes.

### 13.2 Answer guide

1. Maximum = 65,535; encodings = 65,536. `443 = 1 × 256 + 11 × 16 + 11 = 0x01BB`. `65535 − 49152 + 1 = 16384`. IANA registry categories and OS allocation settings are different concepts. Port zero is reserved and is often used as a local bind request for automatic allocation, not a normal destination.
2. `socket()` → `bind()` → `listen()` → `accept()` → connected data exchange. The accepted connected socket carries stream bytes; the listener can continue accepting connections. The kernel handshake can complete before the app calls or returns from accept.
3. Server-side A `(127.0.0.1, 8765, 127.0.0.1, 52001)`; B `(127.0.0.1, 8765, 127.0.0.1, 52002)`. Client-side A `(127.0.0.1, 52001, 127.0.0.1, 8765)`. The server-side remote port differs; the tuple orientation reverses at the client.
4. `120 − 30 = 90` remaining candidates under the stated assumptions. Other destinations and addresses, protocol, kernel state, reservations, namespace and resource limits alter actual capacity. `2 × 40 = 80` accepted connections if all were accepted and retained; one server listening port can serve them.
5. The remote client's loopback refers to its own context; a request to the server's ordinary interface does not match an explicit IPv4 loopback-only listener. `::1` is IPv6 loopback; `0.0.0.0` is IPv4 wildcard; `::` is IPv6 wildcard with OS/configuration-dependent dual-stack behavior. Only explicit `127.0.0.1` binding is permitted here, in the same context. Forwarding and proxies could change exposure but are not part of this exercise.
6. One TCP listener, one established TCP connection represented by two endpoint rows, one recently closed flow, and one bound UDP endpoint. UDP is a distinct protocol and does not use TCP LISTEN/accept. No row proves application correctness.
7. A: competing or overlapping local bind; inspect your own intended local port and choose approved unused alternative if necessary; not proof of an attack. B: no matching listener or active rejection; check exact local address/protocol/port and own server state; not proof of Internet outage. C: HTTP component returned a resource-related error; verify path and responding component; not proof of a closed port or successful origin reach. Do not terminate others or retry aggressively.
8. The application could still be loading the model, waiting on a dependency, overloaded, waiting for complete request framing, or encountering an application-level error. A readiness check should assess appropriate application behavior with authorized evidence, not only a TCP state. A separate networking context may have its own loopback, so the numeric address is not automatically the host or another container. Verify context with a mentor before any changes; configuration is deferred.

## 14. Common misconceptions and corrections

| Misconception | Correct model |
|---|---|
| A network port is a physical connector. | TCP/UDP ports are numerical protocol fields. |
| A 16-bit field has 65,535 encodings. | There are 65,536 values, from zero to 65,535. |
| Port zero is an ordinary public service port. | It is reserved; local bind-zero commonly requests allocation. |
| All OS ephemeral ports must be 49152–65535. | Registry ranges and OS allocation settings differ. |
| A port identifies one program worldwide. | Protocol, addresses, namespace, socket state and actual ownership matter. |
| A port assigned to HTTPS proves encryption. | Assignment is a convention; actual protocol and verification must be established. |
| A process can have only one socket. | It can create many, and socket references can sometimes be shared. |
| Binding and listening are identical operations. | Bind establishes local association; listen prepares suitable sockets for incoming connections. |
| The listener carries all client application bytes. | Accepted TCP sockets carry connected streams. |
| Each client requires a different server port. | Many distinct connection tuples can share a server listening port. |
| Two endpoint rows always mean two connections. | A same-host table can show both ends of one connection. |
| A TCP connection proves the application is healthy. | Transport establishment and application readiness differ. |
| UDP connect performs a TCP handshake. | It can select a peer without TCP establishment. |
| A TCP listener automatically accepts UDP. | TCP and UDP contexts are separate. |
| Localhost on my computer means any nearby computer. | Loopback belongs to the local networking context. |
| IPv6 wildcard always accepts IPv4 connections. | Dual-stack behavior depends on OS/socket settings. |
| Wildcard binding guarantees Internet access. | Actual reachability also depends on routing and policy. |
| TIME-WAIT means a listening process is stuck. | It is TCP closure state, not a listener. |
| HTTP 404 means a port is closed. | It indicates a responding HTTP component. |

## 15. Knowledge assessment and mastery verification

Answer closed-notes first, then check the cues. For each question, explain the mechanism and one limitation, rather than memorizing a definition. Use the learning journal for missed answers.

| # | Assessment question | Answer cue |
|---:|---|---|
| 1 | Distinguish IP address, port, endpoint, socket and process. | Network address, transport identifier, address/protocol context, OS object, executing program. |
| 2 | How many port-field values exist, and why is port zero special? | 65,536; reserved, often local allocation request. |
| 3 | Does TCP port 53 prevent UDP port 53 from being used? | Not inherently; different transport spaces. |
| 4 | Explain `socket`, `bind`, `listen`, `accept` and `connect`. | Creation, local association, readiness for incoming connections, retrieve connected socket, initiate client connection. |
| 5 | Why can two TCP clients share the same server port? | Distinct local/remote endpoint tuples; separate connected sockets. |
| 6 | Is the IANA dynamic port range the actual ephemeral allocation range everywhere? | No, OS configuration and allocation behavior vary. |
| 7 | What does LISTEN establish versus ESTABLISHED? | Local readiness to accept versus completed TCP establishment; neither guarantees application success. |
| 8 | Why does UDP not require TCP listen/accept? | Datagram delivery without TCP connection establishment. |
| 9 | Compare loopback and wildcard bind scopes. | Local-context-only versus applicable local addresses; policy still governs reachability. |
| 10 | Why can a container have the same numeric local endpoint as its host? | Separate networking contexts may isolate sockets and loopback. |
| 11 | Explain address-in-use versus connection refusal versus HTTP 404. | Local bind setup, connection attempt failure, application response. |
| 12 | What should be recorded when the fixture stops? | Own listener cleanup evidence; any remaining uncertainty; TIME-WAIT is distinct; no unrelated changes. |

### 15.1 Mastery checklist

- [ ] Independently define port, socket, endpoint and process, with an example of each.
- [ ] Calculate 16-bit capacity and explain IANA categories versus ephemeral allocation.
- [ ] Draw a server lifecycle including the distinct listener and accepted sockets.
- [ ] Construct both endpoint perspectives of two simultaneous TCP connections.
- [ ] Interpret TCP LISTEN, ESTABLISHED and TIME-WAIT and a bound UDP endpoint.
- [ ] Explain loopback, wildcard, family and namespace distinctions without assuming reachability.
- [ ] Distinguish a local bind error, failed connection and HTTP-level error with limited evidence.
- [ ] Complete safe live loopback listener verification and own-process cleanup, or explicitly mark the live skill pending.
- [ ] Solve all independent exercises and correct errors through new examples.
- [ ] Update L11 with evidence classification, limitations, misconceptions and a closed-notes teach-back.

If any concept is unclear, revisit lessons 04–06 for layers/address scope, lesson 10 for transport, sections 5–8 here for socket state and tuples, or section 12 for safety and evidence. A synthetic answer is not a live result; mastery requires actual authorized local observation as specified in the roadmap. Do not bypass an unavailable tool or environment restriction to obtain it.

## 16. Summary and next learning boundary

TCP and UDP use 16-bit port numbers to distinguish transport endpoint contexts. The OS exposes sockets to applications, and socket state and endpoint information are essential to understanding communication. A TCP server binds and listens, then accepts connected sockets; a client connects from its local endpoint, commonly with an ephemeral port. Several distinct connections can share a server port. UDP uses datagram sockets rather than TCP-style listening and accepting. Address scope, family and networking context constrain what can be reached. Port assignments are conventions, and transport success does not establish application success.

The next theoretical lesson, `12-http-requests-responses-and-status-codes.md`, builds on this foundation by explaining what applications exchange after transport communication is available: requests, methods, headers, bodies and HTTP response codes. Do not advance until you have addressed the current lesson's readiness gaps and recorded your remaining practical limitations in L11.
