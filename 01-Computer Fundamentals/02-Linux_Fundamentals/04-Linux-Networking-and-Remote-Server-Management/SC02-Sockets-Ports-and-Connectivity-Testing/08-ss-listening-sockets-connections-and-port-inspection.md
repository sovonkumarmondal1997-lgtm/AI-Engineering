# ss: listening sockets, connections and port inspection

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC02-Sockets-Ports-and-Connectivity-Testing/`  
**Original lesson number:** 08 · **Scheduled file:** 09/57  
**Status:** Review candidate; see separate review report.  
**Suggested study time:** 3–5 active hours, including local practice and revision (design estimate).

## 1. Purpose, prerequisites and learning outcomes

Imagine starting a local inference demonstration. The workstation has an IP address, DNS works, and the route to the expected host exists. Yet a client cannot connect to the demonstration service. Another application reports that its port is already in use. These symptoms require a different type of evidence from ping or a route lookup. We need to ask the kernel what communication endpoints exist, which addresses they use, what state they are in and, where permitted, which processes hold them.

`ss` is a Linux socket-inspection utility supplied by iproute2. You will use it to examine communication endpoints without changing the network configuration, terminating another process or exposing a new service to the Internet. This is a foundational lesson, not a course in TCP congestion control, application programming or advanced observability.

### 1.1 Prerequisite checkpoint

| Previous lesson | Knowledge to reuse |
|---|---|
| [01 — Interfaces and addressing](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md) | Address families, prefixes and loopback scope. |
| [02 — ip inspection](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md) | Device, address, route and neighbor state; read-only inspection. |
| [03 — NSS](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md) | A name is not necessarily an address; lookup may have several sources. |
| [04 — Ping](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md) | ICMP does not establish transport or application health. |
| [05 — Routing](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md) | Outgoing interface, source address and next hop. |
| [06 — Path diagnostics](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/06-traceroute-tracepath-and-mtr.md) | A path observation is not a service test. |
| [07 — DNS utilities](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md) | Direct DNS and application lookup can differ. |
| [29 — NetworkManager](../SC01-Network-Interfaces-Routing-DNS-and-Configuration/29-networkmanager-nmcli-and-network-configuration-awareness.md) | Saved configuration, runtime state and connectivity are separate. |
| Stage 0 OS and networking; Linux modules 00–03 | Process, PID, file descriptor, permission, namespace, command syntax, quoting, evidence and safe execution. |

Admission check: explain why a configured address does not imply a running application; describe what `127.0.0.1` refers to in the current network namespace; distinguish the exit status of a command from its output. If you cannot explain any of these, revise that prerequisite first. Completing an earlier file is not evidence that you mastered it.

### 1.2 Learning outcomes

After this lesson you should be able to:

- Explain the socket abstraction, its relationship to processes, file descriptors and kernel transport state.
- Distinguish TCP byte streams, UDP datagrams, listening sockets, connected sockets and local/peer endpoints.
- Interpret common TCP states and the important differences between TCP and UDP socket states.
- Explain port numbers, address-family and protocol scope, wildcard binds, dual-stack behavior and ephemeral ports.
- Select appropriate `ss` options and filters for family, protocol, address, port, state and process information.
- Interpret socket queues without confusing backlog, bytes, memory, application requests and throughput.
- Investigate a port conflict without terminating a process or modifying a security control.
- Demonstrate a controlled listener and connection, verify ownership where visible, and confirm cleanup independently.
- Distinguish a local listener from peer reachability, successful transport establishment and correct application behavior.

Study sequence: concept → predict → inspect → explain → vary one safe condition → verify independently → record evidence. The supplied Python harness is a learning fixture; Python programming is not a prerequisite for understanding the lesson.

## 2. The socket abstraction: application to kernel

A socket is an operating-system communication endpoint. In a typical Linux program, creating a socket returns a file descriptor: a small nonnegative integer indexing the process's open-file table. The descriptor refers to an underlying kernel object, through which the program can request network operations. A descriptor number is meaningful within a process, not globally. Two different processes can both have a descriptor numbered 3 without sharing anything.

```text
User space                                Kernel space
+------------------------+                +------------------------+
| Client process         |  system calls  | Socket + TCP/UDP state |
| fd 3 -> socket         | -------------> | queues, local/peer addr|
+------------------------+                +-----------+------------+
                                                      |
                                              IP route selection
                                                      |
                                               lo / virtual / NIC
```

The diagram is a simplified conceptual relationship, not a fixed call sequence for every protocol. The kernel handles transport state and delivers received data to the appropriate endpoint. A packet may never reach a socket if routing, filtering, address selection or another condition prevents delivery. The application may never read data that the kernel has already received.

A socket need not use IP. UNIX-domain sockets provide local interprocess communication without IP addressing or transport ports. This matters for later service management, but this lesson focuses on Internet-family sockets: `AF_INET` (IPv4) and `AF_INET6` (IPv6). Raw sockets and packet capture are outside this practical scope.

The usual server-side TCP lifecycle is `socket` → `bind` → `listen` → `accept`. The client normally creates a socket and uses `connect`. A successful server `accept` returns a new descriptor for that connection; the original listening descriptor remains available for other connections. The listener does not carry the same per-client byte stream as an accepted socket. The client typically receives a local ephemeral port automatically, unless it explicitly binds one. Both peers can exchange bytes on the established connection. Closing the application's descriptor initiates or participates in the transport shutdown process; some kernel state can remain afterward.

A process can hold many sockets, and a socket can have references in multiple processes because of descriptor duplication, inheritance or intentional sharing. A worker process may inherit a listener from a parent, or a service manager may own the listening socket and pass it to an application. Do not treat one PID displayed by `ss` as the entire service architecture. If the last reference is not closed, a socket may outlive the process you expected to own it. Conversely, a TCP state such as TIME-WAIT can exist with no user-space descriptor.

### 2.1 What `ss` actually observes

`ss` queries Linux socket statistics, commonly through the kernel's socket diagnostic interface over Netlink, with implementation-specific alternatives. It is not a packet capture utility and does not send a TCP or UDP probe just because you request a socket listing. It reads local kernel state from the network namespace in which it runs. Process association requires additional visibility into processes and descriptors. A socket listing is a time-sensitive snapshot; connections can appear or disappear while the inspection is taking place.

The earlier `ip` lessons answer which addresses, interfaces and routes the kernel has. `ss` answers a different question: which sockets are visible, and what are their endpoints and states? Neither utility alone demonstrates successful application behavior. Think of the tools as independent evidence sources at different layers, not competing solutions to the same problem.

## 3. Addresses, ports, endpoints and protocols

A port is a transport-layer number used to identify a communication endpoint. It is not a physical connector, a file descriptor, a process ID or a network interface. TCP and UDP port fields are 16 bits wide. The representable numerical range is 0 through 65,535 (65,536 possible values). Port zero in a local `bind` request is a special request for automatic allocation, not a normal service destination for this lab. Some ports are conventionally associated with applications (SSH often 22, HTTP often 80, HTTPS often 443), but seeing the number alone does not prove which protocol runs inside that connection or that a service is authentic.

A local endpoint consists of address and port for an IP transport socket. For a TCP connection, the local address, local port, remote address, remote port and transport protocol distinguish the flow within its network context. This is often called a five-tuple. Address family and network namespace must also be considered when comparing observations across environments. The endpoint that is local on one host is the peer endpoint from the other host's perspective. In a loopback lab both sides can appear in the same listing.

| Field | Illustrative example | Meaning |
|---|---|---|
| Protocol | TCP | Transport semantics, not HTTP or SSH by itself. |
| Client endpoint | `127.0.0.1:49152` | Client's local address and temporary port. |
| Server endpoint | `127.0.0.1:18080` | Server address and chosen listening port. |
| Server listener | `127.0.0.1:18080` → unspecified peer | A listener is not tied to one client. |
| Accepted connection | `127.0.0.1:18080` ↔ `127.0.0.1:49152` | The particular connected pair. |

All port values in this table are illustrative. Do not connect to them. In practice the kernel will allocate ports for our own fixture and the fixture will print those actual values.

### 3.1 Why a server can support more than one client on one port

Suppose a single TCP listener at `127.0.0.1:18080` accepts three clients with different local ports 49152, 49153 and 49154. The server can have one listening socket plus three accepted connection sockets using the same local port. The peer endpoints distinguish the connections. If both the client and server are in the same namespace, there can additionally be three client-side established sockets visible: seven socket rows in this simplified snapshot (1 + 3 + 3). If the clients are on another host, the server-side snapshot ordinarily contains only the listener and its three accepted endpoints (four rows). These counts assume all descriptors are still open, all connections established, no other sockets and the selected filters include all relevant states; they are not a capacity estimate or a promise about a live count.

TCP and UDP have separate port spaces: a TCP listener and a UDP socket may normally use the same numeric port on the same IP. Two ordinary TCP listeners attempting the same overlapping bind in the same namespace generally conflict, but exact behavior depends on address family, wildcard overlap, socket options, privilege and kernel rules. Distinct network namespaces have their own port spaces. Linux supports deliberate sharing using options such as `SO_REUSEPORT` under applicable rules; do not change such options simply to make a conflict disappear.

### 3.2 Temporary client ports and permissions

An ephemeral port is dynamically selected for a connection or binding. Its selection range depends on local kernel policy, reserved ports and available endpoints. A server can also request a kernel-selected port for a safe fixture. Do not assume that all port numbers above 1023 are free or that a particular default ephemeral range applies everywhere. Port exhaustion can be a cause of failed client connections even when the remote listener is healthy. Diagnose it with authorized evidence rather than modifying kernel limits.

Historically, binding low ports required elevated privilege on Linux. The actual unprivileged-port threshold and capabilities depend on the network namespace and policy; `CAP_NET_BIND_SERVICE` is relevant where privileged binding applies. Inspecting a socket does not grant permission to bind, connect to or control it. We avoid low-port requirements by using port zero for automatic allocation and only our own local socket objects. No `sudo` is needed for the exercises.

## 4. TCP and UDP: different transport contracts

| Characteristic | TCP | UDP |
|---|---|---|
| Basic data abstraction | Ordered byte stream | Individual datagrams |
| Establishment | Connection handshake in ordinary TCP | No transport-level handshake |
| Reliability | Retransmission and ordering within TCP semantics; connection can fail | No built-in delivery or ordering guarantee |
| Bound receiver | TCP listener accepts connections | Bound UDP socket can receive datagrams without listening/accepting in TCP's sense |
| Peer-specific use | Connected endpoint | May send to a specified peer or be associated with a default peer using `connect` |
| Typical examples | Many SSH, HTTP/1.1 and HTTP/2 connections | DNS transactions, real-time traffic; QUIC uses UDP with its own mechanisms |

TCP's reliable stream does not imply that the remote application has processed the request. A TCP acknowledgement can indicate transport receipt while application processing has not yet occurred. Stream boundaries are not preserved: one `send` may correspond to multiple `recv` calls, and adjacent sends may be combined. Applications implement their own framing and semantics. UDP preserves datagram boundaries; a receive buffer that is too small may truncate a datagram. Applications can implement their own reliability or security over UDP.

A UDP socket associated with a peer using `connect()` may be displayed as ESTAB by `ss`. That means the local socket has a peer association; it does not mean that a TCP-style handshake happened or that the peer exists. A UDP bound socket without a peer is commonly displayed as UNCONN. `ss -lun` can list such sockets even though UDP does not implement the TCP LISTEN state. `ss -uan` includes connected UDP sockets as well. Never report a UDP socket as proof of a successful datagram exchange without independent evidence of the exchange.

## 5. TCP connection states and lifecycle

### 5.1 Opening a connection

```text
Client socket                         Server listening socket
    | ---- SYN ----------------------> |
    | <--- SYN + ACK ----------------- |
    | ---- ACK ----------------------> |
    |                                  | accepted connection available
    | <==== application bytes =======> | connected socket
```

This is the usual three-way handshake, simplified; special TCP behaviors and extensions are deferred. The listener remains in LISTEN, while the handshake creates connection-specific state. Once the handshake is complete the kernel can queue the new connection for the application's `accept`. The server may not have accepted it yet. Therefore, seeing ESTAB does not prove the service has read a request. The lab will demonstrate this directly by observing the listener before and after accepting one connection.

### 5.2 Common state vocabulary

| `ss` display | TCP state / interpretation | Diagnostic limitation |
|---|---|---|
| `LISTEN` | Passive endpoint prepared to accept new connections | Not proof of peer access or application readiness. |
| `SYN-SENT` | Local endpoint initiated a connection and awaits a response | Could be normal in a brief snapshot; persistence requires evidence. |
| `SYN-RECV` | A handshake is in progress after receipt of a SYN | A count alone does not establish overload or an attack. |
| `ESTAB` | Established TCP connection | Does not establish request correctness or useful traffic. |
| `FIN-WAIT-1` | Local end initiated shutdown of its sending direction | Transient states can be normal. |
| `FIN-WAIT-2` | Its FIN was acknowledged, waiting for peer's FIN | May need investigation if unexpectedly persistent. |
| `CLOSE-WAIT` | Peer FIN received; local application still has a connection to close | A persistent growing count can suggest cleanup issues; one row is normal. |
| `LAST-ACK` | Local FIN sent after peer shutdown; awaiting final ACK | Not automatically a fault. |
| `CLOSING` | Both ends initiated shutdown before the local FIN was acknowledged | Often short-lived. |
| `TIME-WAIT` | Retained state after active close under the applicable closing sequence | Delayed duplicate protection; not a listening socket. |
| `CLOSED` (conceptual) | No connection state maintained in TCP's state model | Usually no ordinary open-socket row to inspect. |

The table gives state meanings, not rigid timing rules. Resets, simultaneous closing, application errors and implementation behavior may lead to other paths. `ss` filters use names such as `established` and `time-wait`, whereas the displayed state may be abbreviated (for example `ESTAB`). Use the installed manual rather than inventing a filter from the display label.

### 5.3 Closing and half-closing

TCP is full-duplex. One endpoint can finish sending while still receiving data. Receiving a FIN establishes that the peer has ended its sending direction, not that all local sending must cease immediately. If the peer closes its sending side and the local program has not closed its socket, the local side can be in CLOSE-WAIT. A properly implemented service normally handles EOF and closes when appropriate. A high persistent CLOSE-WAIT population could indicate an application failing to close descriptors, but only after checking workload, duration and application evidence. TIME-WAIT protects subsequent connections against delayed packets and supports proper closure; it is not a process that should be killed. Do not adjust kernel timers or reuse settings as a first troubleshooting step.

## 6. Bind addresses, family, exposure and namespaces

`bind` associates a socket with a local address. A service may bind only to loopback, one specific assigned address or all applicable addresses in its address family. Binding is independent of the route used by a peer to reach the machine.

| Local address display (illustrative) | Usual interpretation |
|---|---|
| `127.0.0.1:18080` | IPv4 loopback only, within that network namespace. |
| `[::1]:18080` | IPv6 loopback only. |
| `192.168.56.20:18080` | Specific IPv4 address, subject to actual local address and policy. |
| `0.0.0.0:18080` | IPv4 wildcard: all applicable local IPv4 addresses. |
| `[::]:18080` or `*:18080` | IPv6 wildcard or implementation-dependent display; inspect family and socket behavior. |
| `0.0.0.0:*`, `[::]:*` or `*:*` in peer column | Unspecified peer, not an established connection to every address. |

Linux IPv6 sockets can sometimes receive IPv4 connections as IPv4-mapped IPv6 addresses, depending on `IPV6_V6ONLY`, the application and kernel settings. When `IPV6_V6ONLY` is enabled, an IPv6 socket accepts only IPv6. IPv6 and IPv4 may share local port space under dual-stack behavior. Thus a wildcard IPv6 row may account for a conflict with an IPv4 bind, and the absence of a separate IPv4 row does not universally prove IPv4 connections are impossible. Check the address family, bind policy and an authorized application-level test for that service. The fixture's optional IPv6 branch explicitly enables IPv6-only and binds ::1; it does not change global dual-stack settings.

A wildcard listener does not automatically mean public Internet access. Reachability depends on routing, NAT, hypervisor policy, port publishing, host and external firewalls, address scope, application access control and possibly a proxy. Conversely, a loopback listener is not a privacy boundary against other processes in the same namespace. Do not send real credentials to a synthetic local service. Binding only to the necessary address reduces accidental exposure, but application authentication and other policy remain important.

```text
Remote client --> route / gateway --> external policy / NAT --> host firewall
                                                              |
                                              selected local address:port
                                                              |
                                                    listening socket
                                                              |
                                               accepted socket / application
```

Each arrow is conditional. An existing listener is evidence only at its local socket layer. A successful remote connection could also be to a proxy, load balancer or different process. Confirm the actual target independently.

Network namespaces isolate networking resources, including socket port spaces, routes and interfaces. `ss` in a normal container sees that container's namespace, not all host endpoints. A host-networked container shares the host network namespace, an important exception. PID namespaces and process access controls independently affect process association. Port publishing may forward from host to container using NAT or a proxy; host output need not show a conventional listener for every NAT-published port. In WSL2, the Linux and Windows networking views depend on configuration; Windows-host forwarding and firewall policy are separate. A VM guest sees guest sockets, not all host sockets. These are awareness boundaries, not instructions to enter another namespace or reconfigure a runtime.

## 7. Using `ss` — syntax, options and filters

The command structure is `ss [OPTIONS] [FILTER]`. Choose the scope before executing. Prefer numeric output, explicit family/protocol and a specific authorized endpoint. The following reference forms without fixture variables are for understanding; broad inventory is allowed only when the entire namespace is admitted and the evidence is kept private. In the executable exercise we filter to our own ephemeral ports. Do not run broad listings of unrelated services on a shared host simply to collect examples.

| Option | Purpose | Important detail |
|---|---|---|
| `-V` | Version | Record before comparing behavior. |
| `-h` | Help | Installed implementation may differ from upstream. |
| `-t`, `-u` | TCP or UDP | Combine only if you intend both protocols. |
| `-4`, `-6` | IPv4 or IPv6 family | IPv6-mapped IPv4 behavior may still matter. |
| `-l` | Listening selection | UDP unconnected receiving sockets can appear here. |
| `-a` | Both listening and non-listening selection | Scope with a filter; not just established TCP. |
| `-n` | Numeric output | Avoid service-name translation; do not add `-r` for this lab. |
| `-H` | Suppress header | Useful for counting selected rows, but zero rows is still a possible successful result. |
| `-p` | Process association where visible | No privilege escalation if missing. |
| `-e` | Extended details | May include UID/inode/socket identifiers; keep evidence scoped. |
| `-o` | Timer details | Timers are not proof of cause. |
| `-i` | Internal TCP information | Awareness only; performance interpretation later. |
| `-s` | Socket summary | Aggregate snapshot; not per-service evidence. |

Representative forms: `ss -ltn` selects TCP listeners, `ss -lun` selects UDP listening/unconnected sockets, `ss -tn` selects non-listening TCP sockets (not necessarily only established ones), and `ss -tan` selects both listening and non-listening TCP sockets. `ss -x` is UNIX-domain inspection and is not used in the practical exercise. Some bound-but-inactive TCP sockets are omitted from ordinary listings; `-B` selects these on versions supporting it. Do not assume that `-a` sees every possible kernel socket object.

### 7.1 Filtering by endpoint and state

In socket filters, `sport` and `src` describe the local endpoint; `dport` and `dst` describe the peer endpoint. They are not fixed labels for client and server roles. A client-side outgoing connection has its temporary local port as `sport`; the server's well-known port is its `dport`. On the server-side accepted socket those roles reverse. The shell quotes filter expressions so spaces and parentheses are passed as one argument rather than interpreted as shell syntax.

Assume `PORT` has been assigned from your own live fixture's printed port. The following are conditional syntax patterns, not a standalone sequence to paste; the supplied harness will generate the exact arguments for you. Use your own verified port, never a guessed or third-party port.

| Pattern | Question answered |
|---|---|
| `ss -4 -ltn "sport = :$PORT"` | Is a TCP IPv4 listener visible on my port? |
| `ss -4 -ltnp "( src 127.0.0.1 and sport = :$PORT )"` | Is my loopback listener visible and is its process associated? |
| `ss -4 -tn state established "( sport = :$PORT or dport = :$PORT )"` | Which established TCP endpoints use that port? |
| `ss -4 -tan "( sport = :$PORT or dport = :$PORT )"` | Which listener and connection states use the port? |
| `ss -4 -uan "sport = :$PORT"` | Which UDP endpoints have that local port? |
| `ss -6 -ltn "sport = :$PORT"` | Which IPv6 TCP listeners have that local port? |

For IPv6 address filters use brackets, such as `src [::1]`, to disambiguate the port separator. A state-specific filter may omit the state column when the selected state is implicit; compare headers rather than parsing a fixed column count across versions. Parenthesized expressions combine conditions; for instance `( sport = :PORT or dport = :PORT )` selects both directions. The fixture will use numeric local-loopback restrictions in addition to the port filters. Do not use untrusted strings to construct shell commands. `ss` filter grammar is its own language, not regular expressions and not shell evaluation. Check `ss --help` and the installed `man ss` when available. Prefer exact port comparison rather than piping unfiltered output into `grep 80`, which may match ports 8080 or 18080 and unrelated columns.

### 7.2 Exit status and no-match handling

A successful query means the command ran successfully according to its return status; it can legitimately return no matching rows. With headers enabled, a header alone is not a match. With `-H`, an empty stdout can mean no matching row at that moment if the command succeeded and its view was appropriate. A nonzero return or stderr diagnostic is different from an empty successful result. Syntax errors, tool absence, timeout and kernel-access errors must be recorded separately. Do not assume a stable nonzero code across all implementations. With GNU `timeout`, 124 ordinarily indicates a time limit; forced termination can yield another status. Check the status immediately and retain sanitized stderr. A shell pipeline's last command can mask earlier failure; use prior module error-handling techniques.

`ss -K` can forcibly close sockets. It is a state-changing administrative operation and is prohibited in this lesson. Do not use it to clear a port conflict. Also avoid unbounded `-E` event monitoring, unrestricted socket dumps, arbitrary namespace switching, root access, packet capture and unrelated process inspection. Querying a specific socket is sufficient for the learning objective.

## 8. Reading socket output: endpoints, state and queues

### 8.1 TCP listener and accepted connection

Illustrative (not measured) output for a filtered TCP listing:

```text
State   Recv-Q Send-Q Local Address:Port  Peer Address:Port
LISTEN  0      8      127.0.0.1:18080     0.0.0.0:*
ESTAB   0      0      127.0.0.1:18080     127.0.0.1:49152
ESTAB   0      0      127.0.0.1:49152     127.0.0.1:18080
```

Read each row from left to right. State is the transport's state for that socket; local and peer columns specify endpoint perspective. When both peers are in the same namespace, the two established rows describe opposite sides of the same connection. They are not two independent client requests. Header names, spacing, process fields and whether a Netid column appears depend on options and release. Never parse a screenshot by assuming a specific width or count; inspect the actual header.

For a Linux TCP listener, the receive queue in this display describes completed connection requests awaiting acceptance, while the send queue shows the listener's configured effective backlog limit as reported by the kernel. These are connection counts, not bytes or HTTP requests. The backlog can be capped by kernel settings (such as `somaxconn`); incomplete handshake state has other limits and behavior. It is not a maximum for all established connections or a measure of application worker capacity. The fixture requests backlog 8 and inspects the reported value, without changing kernel settings. In some restricted or emulated environments the reported limit may be unavailable or inconsistent with the request (for example zero despite a successful connection). Record that discrepancy and leave backlog-limit validation pending; do not divide by zero or infer a full queue from that observation.

For established TCP sockets, receive queue is data waiting for the application to consume, and send queue represents pending transmit data not yet acknowledged by the peer, according to TCP's kernel accounting. These quantities are generally in bytes, not number of connected clients, user requests or network speed. A growing receive queue may suggest that the application is not reading fast enough, but workload, timing and buffering must be examined. A send queue may grow because of receiver flow control, congestion, application production rate or other conditions. A single queue reading does not identify cause. TCP states at shutdown can have accounting details that differ from ordinary established data flow.

UDP queue accounting and socket-memory fields are different from TCP stream data counters. UDP queue columns can reflect kernel socket memory accounting, including overhead; do not infer exact application payload size or lost datagrams from a single value. `ss -m` displays additional memory information on supported builds, not a throughput measurement. Advanced TCP metrics, retransmissions and performance analysis are assigned to Lessons 31–32 and module 05.

### 8.2 Worked examples (theoretical)

1. **Listener backlog occupancy:** if `Recv-Q=3` and `Send-Q=8` for a TCP listener, 3 completed connections await acceptance and the displayed backlog limit is 8. The arithmetic ratio is 3/8 × 100 = 37.5%. It is a snapshot ratio, not a utilization or drop-rate guarantee. Queue accounting and overload behavior are kernel-specific.
2. **Established receive queue:** if `Recv-Q` is 4096 bytes, this is 4 KiB (4096 ÷ 1024) of queued data in the illustrative connected TCP case. You cannot infer that there are exactly four 1 KiB requests because TCP does not preserve application message boundaries.
3. **Two-snapshot difference:** if an established receive queue falls from 2048 to 512 bytes in a second, the net decrease is 1536 bytes. It is not a measurement of the application read rate: data may have arrived during the interval. No real performance measurements are implied.
4. **Port representation:** 2^16 = 65,536 distinct field values; 65,535 is the maximum. Do not equate this with the number of available simultaneous client connections.

## 9. Process association, privileges and safe port-conflict diagnosis

`ss -p` attempts to show process associations. Illustrative suffix: `users:(("python3",pid=1234,fd=3))`. The command name and PID identify a visible process, and the fd is its descriptor for the socket. Process names may be abbreviated or misleading; a PID can be reused; shared descriptors can produce multiple associations. Process access restrictions (such as differing UID, procfs policy, containers or capabilities) can hide process details. A socket row without a process suffix is not proof the process does not exist. Conversely, seeing a process name does not establish that it is safe to stop or that it is the intended service. For further process and descriptor correlation study the next `lsof` lesson.

### 9.1 Port conflict scenario

An owned test service fails to start with `Address already in use` (`EADDRINUSE`). First preserve the actual error and configuration. Determine transport, family, bind address and port. A TCP listener may already exist, a socket may be bound but inactive, a wildcard may overlap a specific address, an IPv6 socket may overlap IPv4, or closing/port-reuse rules may matter. An automatically allocated port can also fail if eligible ports are exhausted. A permission error (`EACCES`) or unavailable local address (`EADDRNOTAVAIL`) requires different investigation. Do not conflate every bind failure with an existing listener.

Inspect the exact intended endpoint using `ss`, then correlate the process if it is your own and the policy permits. Check whether another approved instance is running or a supervisor owns the socket. If the service belongs to someone else, stop and escalate to its owner; do not send it test traffic, change its config, kill its process or use `ss -K`. If it is your own lab fixture, close only the exact socket or foreground fixture, then independently inspect the resulting state. Prefer automatic port allocation for demonstrations. In production, changing a service port may affect clients, health checks, firewall policy and routing; it requires change approval, dependency review and rollback planning. The current lab performs no persistent configuration changes and creates a duplicate bind only against a socket it owns.

## 10. Environment admission, safety and evidence

Perform practical work only in a local, authorized isolated Linux lab (prefer a disposable VM or instructor-approved private container with its own networking). The supplied harness uses ordinary unprivileged Python standard-library sockets, numeric loopback addresses and kernel-allocated ports. It sends only two tiny synthetic application payloads over its own sockets and opens exactly one TCP client connection (transport control traffic is additional). It does not use public URLs, DNS, API keys, raw sockets or a paid service. It never binds a wildcard address. No network manager, firewall, kernel parameter or service configuration is modified. Other local users in the same namespace could connect to a loopback port; therefore do not run the fixture on a shared network namespace with untrusted processes. Do not run as root. A native Linux lab may be appropriate if explicitly authorized and isolated from unrelated work. Do not attach to a customer server or use Docker host networking for the exercise.

| Operation | Classification | Limits and verification |
|---|---|---|
| `ss` with exact filter; version/help | Observational | Numeric, scoped to owned endpoint, 3-second subprocess cap. |
| `ip` loopback inspection | Observational | Verify namespace and address scope; no route change. |
| Start supplied fixture | Local state-changing / active lab | Explicit admission, one run, max 30 s plus 1 s kill-after, ephemeral loopback ports, no external probes. |
| Local duplicate bind | Bounded negative test | Same owned socket's exact address/port; expect specific errno; close attempted socket. |
| Fixture cleanup | Own resources only | Context-managed closure; verify own listener/UDP row gone, not every TCP state. |
| Firewall, routing, sysctl or real service changes | Disruptive / potentially privileged | Not authorized by this lesson; defer. |

Required tools: Bash, iproute2 (`ip` and `ss`), GNU `timeout`, Python 3 standard library. Check exact installed versions; `ss` is typically supplied by Debian/Ubuntu `iproute2` and Fedora/RHEL `iproute`. Do not install packages on a managed host; consult stage command reference and distro package documentation before approved installation in a disposable lab. Minimal containers, WSL, BusyBox-based systems and older iproute2 may not provide the same commands. If tools are missing, interpret illustrative output and mark execution pending. Do not add capabilities or modify security restrictions to pass a practical test. No GPU, cloud account or additional hardware is required. A lightweight lab with an already installed OS suffices; no resource purchase is implied.

Before any experiment record authorization, lab ID, effective user, environment type, address scope, tool versions, resource limits, planned failure case and cleanup. Evidence must distinguish expected from actual, and process associations are optional where not visible; the practical ownership requirement remains pending if no independent evidence is obtainable. Only record relevant rows from own sockets; redact user identity, PID where unnecessary, unrelated addresses and operational names in published evidence. Do not dump all sockets, `/proc` or logs from shared systems. Use a private temporary directory; never write fixtures into existing project files. If an unexpected process connects, an assertion fails or the namespace cannot be confirmed, stop, close the fixture and record failure. Do not repeat blindly or broaden the scope.

## 11. Guided practical activities

### 11.1 Preflight (read-only)

Read the stage safe-command policy before running. This block only checks availability and loopback configuration. An absent tool or an unexpected identity means stop. The expected result is tool versions and loopback configuration; actual output depends on your lab. Run in a new ordinary-user Bash shell.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'STOP: use an ordinary authorized lab account' >&2
else
    command -v ss ip timeout python3 &&
    timeout -k 1s 3s ss -V &&
    timeout -k 1s 3s ip -br addr show dev lo &&
    python3 --version
fi
```

Confirm the shell is nonroot even if a preflight command returned zero. The loopback address must be available and you must explicitly know the current lab's isolation boundary. Check actual IPv4 127.0.0.1 and optionally IPv6 ::1. A container or guest may lack IPv6. The command does not prove that opening sockets is permitted. Missing capabilities for prior ping are not evidence that ordinary TCP sockets are blocked.

### 11.2 Prepare a private workspace

Only after admission, start a new disposable Bash shell. Create a unique directory under your authorized lab home. If `mktemp` or `cd` fails, stop; never redirect files into a fallback location. No existing file is overwritten. Save the Python block in §11.3 as `socket_fixture.py` inside the new directory using your already learned editor. Inspect it before running. Do not use an internet download.

```bash
umask 077
if LAB_DIR=$(mktemp -d "$HOME/ss-lab.XXXXXXXX") && cd "$LAB_DIR"; then
    printf 'Private lab directory prepared\n'
else
    printf 'STOP: lab setup failed\n' >&2
fi
```

The directory and file are learner-owned artifacts; keep them for assessment or remove exactly these known files and the empty directory later. Do not include personal files, private keys or unrelated logs.

### 11.3 Supplied socket observation fixture

The following is a complete runnable Python fixture. It is provided as a tool, not a programming exercise. It opens its own TCP server and client in the same process and namespace, observes the listener and connection before and after acceptance, checks an intentional duplicate bind, exchanges four bytes, observes UDP before and after local peer association and optionally checks IPv6 loopback. It prints the exact `ss` invocations, return statuses (success or exception), and scoped rows. Assertions are independent of blindly accepting command success: they verify state, local address, expected endpoints, queue changes, payload equality and cleanup. On any failure stop and review, do not bypass assertions. Python context managers close owned sockets on ordinary error/exit. GNU `timeout` bounds total lifetime even if a call unexpectedly stalls. The optional IPv6 branch can report a blocked/unavailable socket, not a pass. Use an isolated namespace with no untrusted peers. The small fixture is not a production server.

```python
import errno
import os
import shlex
import socket
import subprocess
import sys


def require(condition, description):
    if not condition:
        raise RuntimeError(description)
    print("PASS:", description, flush=True)


def inspect(*args):
    command = ["ss", "-H", *args]
    result = subprocess.run(command, capture_output=True, text=True,
                            timeout=3, check=False)
    print("$", shlex.join(command), "[status=%d]" % result.returncode,
          flush=True)
    if result.returncode != 0 or result.stderr:
        raise RuntimeError("ss query failed or emitted a diagnostic: "
                           + result.stderr.strip())
    print(result.stdout.strip() or "(no matching rows)", flush=True)
    return result.stdout.splitlines()


def local_filter(port):
    return f"( src 127.0.0.1 and sport = :{port} )"


def both_filter(port):
    return (f"( src 127.0.0.1 and ( sport = :{port} "
            f"or dport = :{port} ) )")


def one_state(rows, state, local, peer=None):
    # The fixture uses a single protocol, -H and no extended detail.
    # On the tested iproute2 build the first five fields are
    # State Recv-Q Send-Q Local Peer; fail rather than guess otherwise.
    matches = []
    for row in rows:
        fields = row.split()
        if (len(fields) >= 5 and fields[0] == state
                and fields[3] == local
                and (peer is None or fields[4] == peer)):
            matches.append(fields)
    if len(matches) != 1:
        raise RuntimeError("Expected exactly one matching state/endpoint: "
                           + state + " " + local)
    return matches[0]


def recv_exact(sock, size):
    data = bytearray()
    while len(data) < size:
        chunk = sock.recv(size - len(data))
        if not chunk:
            raise RuntimeError("Unexpected TCP EOF")
        data.extend(chunk)
    return bytes(data)


def tcp_demo():
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as listener:
        listener.settimeout(2)
        listener.bind(("127.0.0.1", 0))
        listener.listen(8)
        port = listener.getsockname()[1]
        endpoint = f"127.0.0.1:{port}"
        print("Own TCP listener port:", port, "PID:", os.getpid())
        initial = inspect("-4", "-ltnp", local_filter(port))
        fields = one_state(initial, "LISTEN", endpoint)
        require(int(fields[1]) == 0, "initial accept queue empty")
        print("Requested backlog=8; reported Send-Q=" + fields[2])
        if int(fields[2]) != 8:
            print("PENDING: effective backlog-limit reporting differs "
                  "from request; do not infer capacity")
        if any(f"pid={os.getpid()}," in row for row in initial):
            print("OWNERSHIP: own PID visible")
        else:
            print("PENDING: process association not visible; own socket "
                  "creation is known, ss association not verified")

        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as conflict:
            try:
                conflict.bind(("127.0.0.1", port))
            except OSError as exc:
                require(exc.errno == errno.EADDRINUSE,
                        "duplicate ordinary bind rejected with EADDRINUSE")
            else:
                raise RuntimeError("Unexpected duplicate bind success")

        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as client:
            client.settimeout(2)
            client.connect(("127.0.0.1", port))
            client_endpoint = f"127.0.0.1:{client.getsockname()[1]}"
            before = inspect("-4", "-ltn", local_filter(port))
            require(int(one_state(before, "LISTEN", endpoint)[1]) == 1,
                    "one completed connection waiting for accept")
            connection, peer = listener.accept()
            with connection:
                connection.settimeout(2)
                require(peer == client.getsockname(), "accepted own client")
                after = inspect("-4", "-ltn", local_filter(port))
                require(int(one_state(after, "LISTEN", endpoint)[1]) == 0,
                        "accept queue drained")
                rows = inspect("-4", "-tan", both_filter(port))
                one_state(rows, "LISTEN", endpoint)
                one_state(rows, "ESTAB", endpoint, client_endpoint)
                one_state(rows, "ESTAB", client_endpoint, endpoint)
                require(True, "listener and both established endpoints")
                filtered = inspect("-4", "-tn", "state", "established",
                                   both_filter(port))
                require(len(filtered) == 2,
                        "established-state filter selects both endpoints")
                client.sendall(b"LAB!")
                require(recv_exact(connection, 4) == b"LAB!",
                        "exact four-byte TCP payload received")
                client.shutdown(socket.SHUT_WR)
                require(connection.recv(1) == b"", "peer sending-side EOF")
                close_rows = inspect("-4", "-tan", both_filter(port))
                one_state(close_rows, "CLOSE-WAIT", endpoint, client_endpoint)
                require(True, "server connection in CLOSE-WAIT before close")
    remaining = inspect("-4", "-ltn", local_filter(port))
    require(not remaining, "own TCP listener absent after closure")
    # TIME-WAIT or another transient closing state is allowed here.
    inspect("-4", "-tan", both_filter(port))


def udp_demo():
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as receiver:
        receiver.settimeout(2)
        receiver.bind(("127.0.0.1", 0))
        port = receiver.getsockname()[1]
        endpoint = f"127.0.0.1:{port}"
        rows = inspect("-4", "-lun", local_filter(port))
        one_state(rows, "UNCONN", endpoint)
        require(True, "bound UDP receiver visible as UNCONN")
        with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sender:
            sender.settimeout(2)
            sender.bind(("127.0.0.1", 0))
            sender_port = sender.getsockname()[1]
            sender.connect(("127.0.0.1", port))
            sender_endpoint = f"127.0.0.1:{sender_port}"
            rows = inspect("-4", "-uan", local_filter(sender_port))
            one_state(rows, "ESTAB", sender_endpoint, endpoint)
            require(True, "UDP peer association before any payload sent")
            require(sender.send(b"UDP!") == 4, "one four-byte datagram sent")
            data, address = receiver.recvfrom(16)
            require(data == b"UDP!" and address == sender.getsockname(),
                    "exact UDP payload and source received")
        require(not inspect("-4", "-uan", local_filter(sender_port)),
                "own UDP sender absent after closure")
    require(not inspect("-4", "-uan", local_filter(port)),
            "own UDP receiver absent after closure")


def ipv6_demo():
    try:
        listener = socket.socket(socket.AF_INET6, socket.SOCK_STREAM)
    except OSError as exc:
        print("PENDING: IPv6 socket creation unavailable:", exc)
        return
    with listener:
        try:
            listener.setsockopt(socket.IPPROTO_IPV6, socket.IPV6_V6ONLY, 1)
            listener.bind(("::1", 0))
            listener.listen(2)
        except OSError as exc:
            print("PENDING: IPv6 loopback listener unavailable:", exc)
            return
        port = listener.getsockname()[1]
        filt = f"( src [::1] and sport = :{port} )"
        rows = inspect("-6", "-ltn", filt)
        one_state(rows, "LISTEN", f"[::1]:{port}")
        require(True, "IPv6-only loopback listener visible")
    require(not inspect("-6", "-ltn", filt),
            "own IPv6 listener absent after closure")


if __name__ == "__main__":
    if os.geteuid() == 0:
        sys.exit("STOP: use an ordinary authorized lab account")
    tcp_demo()
    udp_demo()
    ipv6_demo()
    print("Completed bounded fixture; inspect PASS and PENDING separately.")
```

### 11.4 Run and observe the listener

Before running, predict the sequence of states and expected accept queue (0 before connect, 1 after connect before accept, 0 after accept). Predict why both established endpoints appear in one namespace. The code uses ephemeral ports instead of selecting a fixed one. It prints all exact commands; use those for understanding how options and filters are composed. The command below assumes the current private directory is the one created in §11.2, your file is reviewed, and Python 3 is available. Do not run twice concurrently.

```bash
if [ "$(id -u)" -ne 0 ] && [ -f socket_fixture.py ] && [ ! -L socket_fixture.py ]; then
    timeout -k 1s 30s python3 -I -u socket_fixture.py
    rc=$?
    printf 'Fixture exit status=%s\n' "$rc"
    (exit "$rc")
else
    printf 'STOP: verify user and fixture file\n' >&2
fi
```

Record the printed status; the final subshell also propagates it without exiting your interactive shell. A nonzero fixture status is a failed or blocked experiment. A zero fixture status does not turn PENDING optional branches into successful tests. In particular, if process association or IPv6 is unavailable, mark it pending. Do not infer exact queue or port values before running. Numeric port and PID are actual dynamically selected values. Compare the filtered rows with the illustrative examples in §8. The `ss` result for an established-state filter may omit the State field; compare output semantics, not a rigid screen format.

### 11.5 Interpret the negative bind and establish connection evidence

Find the duplicate-bind `EADDRINUSE` assertion in the output. It tests an exact port still held by the same fixture, with no reuse options. It does not prove that every possible bind conflict behaves the same way. No other process was stopped. Then locate the two ESTAB endpoints and the LISTEN row. Draw arrows from the client local address to the server peer address and reverse. Identify which endpoint's local port equals the listener's port. Explain why the accept queue returns to zero while both connections remain established. Inspect the four-byte payload assertion independently from `ss`: the application fixture read and compared actual bytes, rather than merely finding a row. It is a synthetic byte exchange, not an HTTP or AI service test.

### 11.6 Interpret UDP and IPv6

The receiver is shown as UNCONN. The UDP sender's ESTAB state is observed before sending any datagram. This is evidence of local peer association, not peer response. The subsequent exact payload and source address assertion provides stronger evidence of actual local datagram delivery. No claim about general UDP reliability follows from this one exchange. Compare the local socket rows after closure. The optional IPv6 listener tests only a specific ::1 bind with IPv6-only enabled; it does not measure dual-stack wildcard behavior or reachability of an IPv6 peer. If IPv6 creation/binding is restricted, record the specific error and use the conceptual table. Never disable policy or enable IPv6 globally for the exercise.

### 11.7 Closure and controlled failure

After the peer's sending-side shutdown the fixture verifies EOF and CLOSE-WAIT on the accepted server socket. It then closes its own descriptors. The listener and UDP rows should no longer appear; residual TCP TIME-WAIT or other closing state may still appear. A successful no-match query proves only that the filtered listener was not visible at the observation time. Do not probe a released port: another process might have allocated it. Do not kill any other process to reproduce a missing-listener symptom. If the fixture exits early, context managers close descriptors on normal errors, and the operating system closes process descriptors on termination; retain the printed owned port and inspect only its scoped listener status if permitted. If a socket reappears, do not assume it belongs to you. Escalate unexpected behavior. Remove only your own fixture/evidence after assessment, using earlier safe file-management procedures. No privileged rollback is needed because no persistent network changes were made.

### 11.8 Optional manual practice in a supervised lab

For additional hands-on command recall, ask an instructor to provide a bounded, explicitly loopback-bound private service with a known actual port and PID (the roadmap's mock HTTP fixture is suitable when prepared). The service must run in the same namespace, be owned by the test account, have no real credentials and have a finite lifetime. While it is running, copy its actual numeric port into the `PORT` variable after checking the value is decimal and 1–65535. Verify the exact local bind address from the fixture inventory. Use the syntax patterns in §7.1 with an independent process timeout and scope to that exact address/port. Compare a listener query and a non-listening query; do not create an external connection or issue requests until the applicable controlled test is admitted. On a second terminal the instructor may run one bounded synthetic request to that service, and you can compare the accepted endpoints; short requests can finish before the snapshot. If no such service is available, the self-contained fixture above is enough for guided local practice; manual variant remains pending. Do not use arbitrary fixed ports or inspect someone else's service.

## 12. Evidence-based troubleshooting and engineering applications

Begin by defining the intended application protocol, address family, bind address, port, network namespace and service owner. Then examine only the layer relevant to the symptom. A layered sequence is more reliable than restarting software at random.

```text
Known service and authorized scope?
  no -> stop / establish authorization
  yes -> correct namespace, protocol and family?
          no / unknown -> check local inventory and intended topology
          yes -> exact listener visible?
                 no -> check expected service status, configuration,
                       bound-inactive state, process and error evidence
                 yes -> bind address matches intended access path?
                        no -> report mismatch; plan authorized correction
                        yes -> bounded authorized transport test (later)
                               -> application contract check (later)
                               -> corroborate with logs and ownership
```

| Symptom or observation | Competing explanations | Safe next evidence |
|---|---|---|
| No expected TCP listener row | Service not started, wrong port/family/namespace, socket bound but not listening, failed query | Check status, filter, intended configuration and service owner; do not assume process absent. |
| Listener on loopback; remote client cannot connect directly | Intentional private service, incorrect bind for requirement, separate namespace | Verify topology and authorized access design; do not widen to wildcard. |
| Listener on wildcard but peer times out | Firewall, route, NAT, peer policy or delay | Review approved route and firewall policy and perform scoped later transport test. |
| Client sees connection refused | No matching listener at target, rejection by policy, wrong endpoint | Verify correct host and service port; use server-side scoped evidence. |
| ESTAB but service response missing | Application blocked, protocol mismatch, slow backend, queueing | Check application-level health and scoped service logs later. |
| UDP socket UNCONN | Normal bound datagram endpoint | Verify intended app and controlled datagram response, not TCP state. |
| Process column empty | Visibility restrictions, transient state, no attached descriptor | Record scope and permissions; do not elevate. |
| Many TIME-WAIT rows | Normal closing traffic, workload pattern, possible capacity concern | Compare bounded samples and workload before attributing cause. |
| Sustained CLOSE-WAIT increase | Slow or missing descriptor cleanup, workload behavior | Correlate with application evidence; no blind termination. |
| `EADDRINUSE` at startup | Existing conflicting bind, dual-stack overlap, port-reuse rules or exhaustion | Correlate exact intended family/protocol/address and owner. |

### 12.1 Engineering applications

- Software/backend engineering: distinguish an application startup failure from a routing failure; detect accidental local-only binding; confirm which transport endpoint a worker owns before checking application logs.
- Data engineering: determine whether an approved local data-service endpoint exists before blaming an ETL client; avoid opening a database port to every interface simply to make a test work.
- DevOps/SRE/platform engineering: compare expected listener inventory with scoped runtime evidence, distinguish readiness from liveness and explain namespace visibility to the on-call owner. Changes require approval and independent validation.
- ML/MLOps and AI infrastructure: examine a private inference demonstration or notebook's bind address before establishing an approved tunnel in later lessons. A listening model server may still lack a loaded model, be out of memory or return incorrect inference results. No real model or credentials required here.
- Distributed systems and cloud: a locally listening service may be unreachable because of a security group, load balancer, NAT or virtual network. A proxy may own the external endpoint while the application has a private listener. Deeper cloud networking and orchestration are outside this lesson.

Engineering trade-offs: narrow binds reduce unintended exposure but may require approved tunnels or proxies; wildcard binds simplify some multi-interface designs while increasing the need for explicit access controls. Numeric filtered snapshots are low-overhead and more privacy-preserving than continuous broad monitoring, but can miss short-lived sockets. Process details aid diagnosis but can disclose identifying infrastructure information. Sampling is useful only with a stated scope and time. Do not optimize backlog, buffer sizes or connection reuse from isolated observations. Reuse the evidence in the subsequent performance and health-check lessons rather than overextending these conclusions.

## 13. Independent exercises — attempt before requesting feedback

Use your own authorized lab only. Do not execute an exercise whose prerequisites are unmet. For paper scenarios, label all outputs as illustrative. These are independent tasks; complete solutions are intentionally withheld.

### Foundation

1. Draw a process, descriptor, socket, IP route and interface. Explain which is an identifier and which is an OS object. Explain why two processes can both use fd 3.
2. A server has address `192.0.2.20` and port 18081; two clients have distinct peer endpoints. Write the hypothetical TCP connection tuples and expected listener/connection row count from server-only and same-namespace viewpoints. Do not contact those addresses.
3. Explain why TCP and UDP can use the same numeric port and why IPv6 wildcard behavior may complicate a TCP bind. Describe why port zero is useful for the supplied fixture.
4. Compare LISTEN, ESTAB and UDP UNCONN in your own words. Explain why UDP ESTAB is not a TCP handshake.
5. Calculate the number of possible 16-bit port field values; explain why that number is not a server's maximum concurrent connection count.

### Intermediate

6. Given an instructor-owned loopback TCP service with an explicitly allocated port, write the `ss` command for its exact IPv4 listener and process association. Explain the difference between local and peer filters. Do not run without admission.
7. Given an illustrative established client row `127.0.0.1:50001` → `127.0.0.1:18081`, identify what a server-side corresponding row should contain. Write a combined filter selecting both endpoints. Do not probe illustrative endpoints.
8. Interpret a listener with `Recv-Q=2, Send-Q=10`. Calculate the illustrative queue ratio. Contrast with an established row having `Recv-Q=2048`. State at least two limits of the interpretation.
9. Explain why an `ss -H` query returning no rows with exit 0 is different from a failed query. Describe how to preserve the actual status in a shell.
10. Consider a process association omitted from the output. Provide at least three hypotheses and an authorized, non-privileged evidence plan.

### Applied

11. Repeat the supplied fixture in your admitted lab using new automatically allocated ports, without relying on the exact previous numbers. Predict the order of queue and state observations before running. Capture redacted evidence and record optional PENDING branches separately.
12. Given a service that failed with `EADDRINUSE`, design a minimal read-only investigation including family, protocol, address, port, ownership and namespace. No process termination, socket kill or configuration modification.
13. A container listener is visible at `127.0.0.1:18081` inside its namespace but a host application cannot connect. Draw two possible topologies, identify the namespace boundary and write a safe next-evidence plan. No live runtime reconfiguration.
14. An AI service shows an established connection but returns a malformed response. Identify what `ss` establishes, what it does not establish and which later diagnostic evidence is needed.
15. In a hypothetical incident, CLOSE-WAIT grows over three snapshots while the service remains listening. Form two competing explanations, describe what further evidence would distinguish them, and explain why a restart alone cannot prove the underlying cause.

## 14. Evidence and mastery verification

Use a small private record for each practical task:

| Field | What to enter |
|---|---|
| Authorization and environment | Lab identifier, namespace/isolation, approved user and scope. |
| Versions and command | Actual utility versions, sanitized invocation, expected behavior. |
| Observation | Relevant actual rows, exit status, state, endpoint and queue semantics. |
| Independent verification | Exact own endpoint, matching peer or payload, duplicate-bind errno, cleanup result. |
| Interpretation and limitations | What the observation establishes; alternative explanations; pending branches. |
| Cleanup and status | Confirm own listener closed; no unrelated changes; pass/fail/blocked/pending. |

Proposed file-level mastery criteria (not a replacement for module acceptance criteria): independently explain the socket/descriptor relationship; identify listening and accepted sockets; distinguish TCP and UDP; correctly interpret a wildcard and family-specific bind; use an exact port and address filter without needing a walkthrough; distinguish listener and connected queue semantics; verify an owned listener, connection, duplicate-bind rejection and cleanup in an admitted environment; verify ownership where permitted; explain the difference between transport connectivity and application correctness. IPv6 and UDP demonstrations require actual corresponding evidence for practical mastery; conceptual fallback alone is not a pass. If your environment blocks a step, record it as pending and remediate in an authorized compatible lab. Do not change permissions or security policies to make a test succeed. A correct answer to a guided question does not substitute for independent performance.

## 15. Consolidation and curriculum handoff

Key principle: an address identifies where, a port identifies a transport endpoint, a socket represents kernel communication state, a process may hold that socket, and an application protocol determines whether useful work actually happens. Inspect each layer with the right tool. A local socket listing is not a remote reachability test; a connected transport is not a successful application transaction.

Continue to the original next lesson, `09-lsof-network-sockets-and-process-ownership.md`, only after the applicable learning gate. It expands descriptor and process correlation. Then `10-netcat-nc-tcp-udp-and-local-port-testing.md` adds bounded active transport checks. `Labs/02-localhost-port-and-http-endpoint-testing.md` will integrate socket evidence, active testing and HTTP once the relevant later lesson has been learned. Preserve the scoped socket evidence for future module 05 troubleshooting and the remote-service health-check lessons. Do not prematurely configure public listeners, real remote hosts, firewall rules, Jupyter servers or model-serving infrastructure.
