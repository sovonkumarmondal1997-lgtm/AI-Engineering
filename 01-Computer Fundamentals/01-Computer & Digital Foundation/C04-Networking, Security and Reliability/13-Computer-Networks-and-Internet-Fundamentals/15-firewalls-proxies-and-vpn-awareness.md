# 15 — Firewalls, Proxies and VPN Awareness

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `15-firewalls-proxies-and-vpn-awareness.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** When an application sends a request across a network boundary, which component decides whether it may pass, which component acts as an intermediary, and which portion of the path is actually protected?

**Study method:** Predict → draw → evaluate → explain → correct. Maintain entry L15 in `learning-notes.md`. Every topology, policy, address, timing and diagnostic record in this lesson is synthetic (S). The practical activity is a paper-based investigation, not a configuration exercise. No network connection, package installation, administrator access, cloud account, VPN subscription or security setting change is needed.

## 1. Learning objectives and prerequisite readiness

By the end of this lesson, independently:

- Distinguish network and host firewalls, ingress and egress, stateless and stateful filtering, and default-deny policy.
- Evaluate an explicitly defined sample traffic policy and explain what a permitted connection does and does not prove.
- Draw forward and reverse proxies separately, identifying the connection initiator, intermediary and destination.
- Explain VPN tunnel endpoints, encapsulation, protected segments, and full- versus split-tunnel routing awareness.
- Distinguish filtering, routing, NAT, proxying, tunneling, TLS encryption, authentication and authorization.
- Mark trust boundaries, connection termination points and possible plaintext access on a network diagram.
- Explain why a firewall denial might appear as a timeout or an explicit rejection, without claiming the symptom alone proves the cause.
- Relate these concepts to enterprise AI API egress, model-serving gateways, private inference and zero-trust awareness.
- Complete a safe paper investigation and record an independently reasoned mastery answer in L15.

### 1.1 Prerequisites

| Earlier learning | Recall before proceeding |
|---|---|
| Lesson 06 | Private/public addresses, loopback, wildcard binding and reachability. |
| Lesson 07 | Route selection, next hops, NAT and return paths. |
| Lesson 11 | Ports, listening sockets and separate TCP connections. |
| Lesson 12 | HTTP requests, responses, intermediaries and status codes. |
| Lesson 13 | TLS endpoints, certificate validation, confidentiality and integrity. |
| Lessons 04, 10 and 14 (refresher) | Protocol layers, TCP/UDP delivery, timeouts and measurement limits. |

Readiness check: explain why `127.0.0.1:8765` is not normally accessible from another computer; distinguish a TCP connection from an HTTP response; explain why two separate TLS connections do not constitute one continuous cryptographic channel. If any answer is unclear, revisit the corresponding lesson first. No programming knowledge is necessary.

### 1.2 Scope and study plan

Allow approximately 75–110 minutes for the main lesson and guided exercise, with additional time for independent practice. This is a suggested allocation, not a completion requirement. The emphasis is recognition and reasoning: do not install, enable, disable, configure or bypass firewalls, proxies, VPNs or certificate controls. Advanced administration, packet capture, network attack testing, detailed VPN cryptography and production deployment belong to later modules.

## 2. The security problem — reachability is not permission

In lessons 01–14, you learned to trace a request through network links, IP routes, transport endpoints and application protocols. A working route tells a system where to send traffic. It does not establish that sending it is permitted or that the receiving application should fulfill it.

Imagine an AI inference server with a listening process. Three users can technically send requests toward its address. Only one has permission to access a particular customer's data. These are different questions:

| Question | Relevant mechanism |
|---|---|
| Where should this packet go? | IP routing |
| May this network traffic cross this boundary? | Firewall or other network policy |
| Should a request pass through an intermediary? | Proxy or gateway |
| Is traffic protected between specific endpoints? | TLS or a protected VPN tunnel |
| Who is requesting the operation? | Authentication |
| May that identity perform this operation on this resource? | Authorization |
| Did the requested AI task produce the correct result? | Application validation and evaluation |

A **trust boundary** is a point at which assumptions about identity, control, access or data protection change. A boundary can be physical (two independently administered networks) or logical (a public-facing process talking to a private service). A network diagram should show not only where the traffic goes but also where trust decisions occur.

```text
External client       Public-facing boundary       Private application
    [C]  ------------> [Policy / gateway] ----------> [Model service]
        network access        request policy            resource permission
```

This is a conceptual drawing, not a physical topology. The policy and gateway roles may be separate components. Each must be considered independently even when one product provides several functions.

**Analogy:** A building entrance guard checks whether a visitor may enter. A reception desk directs visitors to a department. A locked corridor protects travel between two rooms. The department still checks whether the visitor may access confidential records. In networking, each of these responsibilities can belong to a different control. No analogy captures every protocol detail; use the actual mechanisms below.

## 3. Firewalls — controlling traffic at a boundary

A firewall is a software or hardware enforcement mechanism that applies network traffic policy. It may run on the computer that owns a service, on a network device, or in virtual infrastructure. It is not inherently a separate physical box.

### 3.1 Network firewall versus host firewall

```text
                       network firewall
External network  ---------[ F1 ]--------- Internal network
                                            |           |
                                      [Host A]       [Host B]
                                      [ F2 ]         [ F3 ]
                                      [ App ]        [ App ]
```

F1 controls traffic that passes through its enforcement point. F2 and F3 protect their respective hosts according to local policy. If A and B communicate directly within their shared segment, their traffic might not traverse F1. A host firewall or other internal control could therefore remain important.

| Characteristic | Network firewall | Host firewall |
|---|---|---|
| Typical location | Boundary between networks or virtual segments | Operating system or workload host |
| Scope | Traffic visible at that enforcement point | Traffic handled by that host's enforcement mechanisms |
| Common inputs | Addresses, protocol, ports, interfaces, connection state | Similar inputs; some implementations also use process/application identity |
| Advantages | Centralized policy across many systems | Protection close to individual workloads |
| Limitations | May not see traffic that takes other paths | Policy consistency and host administration require care |

A network firewall cannot guarantee that every path traverses it. A host firewall cannot establish whether a remote AI response is correct. Both may be used together.

### 3.2 Ingress and egress

Direction is relative to a named boundary. **Ingress** enters that boundary; **egress** leaves it. A client request leaving the client host is its egress, while the same request arriving at the server host is that host's ingress.

```text
 Client host                            Server host
 [application] -- egress ---> path ---> ingress -- [application]
 [application] <-- ingress -- path <--- egress  -- [application]
```

A response may be egress at one boundary and ingress at another. Always specify the reference boundary before interpreting a rule or log. The terms do not automatically mean Internet traffic: a request between two internal services also enters and leaves their respective boundaries.

### 3.3 Policy inputs and actions

An introductory packet-filtering rule may examine:

- Source and destination IP prefixes (who the packet claims to be from and where it is addressed).
- Transport protocol and, where present and applicable, source and destination ports.
- Direction, ingress or egress interface, and relevant connection state.

More specialized systems can incorporate application or identity context. Encrypted application content is not automatically readable just because a firewall sees its packets. Certain traffic has no TCP/UDP ports; ICMP, for example, is not classified by TCP port number.

Policy outcomes may include allow, silent discard (drop), explicit rejection, and logging. Logging is a separate action or feature, not proof that traffic was delivered. An allow decision authorizes passage at that point under the evaluated policy. It does not create a route, start a server, validate a certificate or grant application permissions.

### 3.4 Default-deny awareness

A default-deny policy requires an explicit permitted category before traffic can cross the boundary. It reduces unintended exposure but requires accurate knowledge of legitimate dependencies. An overly narrow policy can interrupt DNS, backend connections, software updates or other approved functions. A default-allow policy permits traffic not otherwise forbidden; it may reduce initial friction but can admit traffic that was never deliberately reviewed.

Do not assume every firewall defaults to deny in both directions. Defaults depend on deployment and direction. A common host firewall setup allows outbound traffic by default while restricting unsolicited inbound traffic, but administrators can select different policies.

Least privilege means permitting what is necessary for the intended operation, not indiscriminately opening every port. Implementing policy is outside today's scope.

## 4. Stateless and stateful filtering

### 4.1 Stateless filtering

A stateless filter evaluates packets independently against rules. It does not decide that a packet is legitimate solely because it belongs to a previously permitted connection. For a two-way TCP exchange, the policy must account for traffic in both directions.

Suppose a client sends from temporary TCP port 51000 to service port 443. A response normally travels from server port 443 to client port 51000. A rule permitting only outbound destination port 443 does not, by itself, describe the reverse-direction packet.

```text
Client:51000  --- TCP request ---> Server:443
Client:51000  <-- TCP response --- Server:443
```

The return packet's destination port is 51000, not 443. A stateless policy needs an appropriate return-direction rule. Real systems may combine several rule types; do not interpret this as a universal recipe.

### 4.2 Stateful filtering

A stateful firewall maintains information about relevant flows and uses it as part of decisions about subsequent packets. For TCP, it may track connection progress, addresses, ports and protocol. Many policies permit legitimate return traffic for an allowed connection without a separately broad inbound allow rule.

For UDP, there is no TCP handshake. A stateful device can nevertheless remember recently permitted UDP exchanges and associate possible response datagrams with them under its own rules and expiration limits. This is firewall tracking, not a new UDP connection protocol or a guarantee of delivery.

```text
1. Client initiates permitted flow ----> firewall evaluates policy
2. Firewall records relevant flow state
3. Server replies --------------------> firewall checks return state
4. Return packet is admitted if the applicable rules and state permit it
5. State eventually expires or is removed
```

State is finite and may expire. Asymmetric routing (return packets taking a different path) can complicate inspection when the return path reaches a different stateful device. This does not imply every asymmetric path fails; behavior depends on topology, policy and state sharing.

Stateful inspection is not application authentication. A tracked connection can still carry unauthorized requests or malicious data. A valid TCP connection tells us something about transport, not about the identity of the human user or the validity of an AI operation.

### 4.3 Worked policy example — evaluate one rule at a time

Use the following **invented paper policy** at boundary F. It uses first applicable rule in the listed order; real products may combine rules differently. Assume ordinary TCP traffic, valid packet structure, available routes, no NAT, and initially empty flow state. No real traffic is sent.

```text
Client network: 10.20.0.0/24
Approved proxy: 192.0.2.10
Other remote host: 203.0.113.20
                  F
Client network ------- external side (documentation addresses)
```

| Order | Match | Action |
|---:|---|---|
| 1 | Ingress, valid tracked return of a permitted TCP flow | Allow |
| 2 | Egress, new TCP from `10.20.0.0/24` to `192.0.2.10`, destination port 443 | Allow and track |
| 3 | Everything else | Deny |

Evaluate these five events in order:

| Event | Traffic | Decision and reason |
|---|---|---|
| A | `10.20.0.8:51000` → `192.0.2.10:443`, new TCP flow | Allow, rule 2; track flow if valid. |
| B | `192.0.2.10:443` → `10.20.0.8:51000`, valid response to A | Allow, rule 1. |
| C | `10.20.0.8:51001` → `203.0.113.20:443`, new flow | Deny, rule 3; wrong destination. |
| D | `192.0.2.10:443` → `10.20.0.8:51002`, unsolicited new flow | Deny, rule 3; no matching return state. |
| E | `10.20.0.8:51003` → `192.0.2.10:80`, new flow | Deny, rule 3; wrong destination port. |

Two of the five events pass the paper policy; three do not. This counts events, not unique connections, users or security incidents. For B, the exercise assumes the response matches the tracked flow and state. A packet merely claiming the same source address and port is not automatically a valid response.

The example intentionally omits supporting protocols and exception handling. It is not a usable enterprise firewall configuration. Do not convert the table into actual rules.

## 5. Forward proxies — intermediaries for clients

A forward proxy is an intermediary that makes or relays requests on behalf of clients. In an organization, approved applications may be required to use a proxy to access external services. The proxy can enforce its own destination and request policy, produce approved audit records, and sometimes cache suitable content.

### 5.1 Architecture and connection boundaries

```text
                  Client-side organization       External service
 [Client C] ---------> [Forward proxy P] ---------> [Server S]
             leg 1                        leg 2
 [Client C] <--------- [Forward proxy P] <--------- [Server S]
```

In a typical HTTP proxy arrangement, C communicates with P and P communicates with S. These are separate transport relationships; the proxy may pool or reuse connections, so there is not necessarily a one-to-one mapping between client requests and upstream TCP connections. The server often sees the proxy's network address as its immediate peer. Other application metadata can still identify the original client or user.

A forward proxy is not merely NAT: it actively intermediates communication rather than only translating addressing information. Nor is it necessarily a firewall, although proxy policy may perform traffic enforcement.

### 5.2 Plain HTTP and HTTPS tunneling

For ordinary unencrypted HTTP sent through an HTTP proxy, the proxy can process the request and response content. If it logs that content, sensitive information may be recorded. The client still needs authorization and correct request handling.

In a common HTTPS arrangement, the client asks an HTTP proxy to establish a tunnel toward the intended server (the HTTP CONNECT method). If the proxy permits it, it relays bytes between the two sides. The client and origin server then negotiate TLS through that tunnel, assuming no TLS interception.

```text
        transport leg 1        transport leg 2
 C =================== P ===================== S
 C <---------- one C-to-S TLS channel ----------> S
                         |
                 relays protected bytes
```

The two transport legs and one TLS channel are different concepts. Under the stated assumption, P can observe tunnel destination information, timing and traffic sizes, but does not normally possess the keys needed to decrypt the origin TLS application data. The proxy may know more depending on DNS and protocol arrangements. If the organization deliberately terminates and re-establishes TLS using an authorized inspection architecture, the TLS boundary is different and P can handle decrypted content. Never change trust settings, install certificates or circumvent a required proxy in this course.

A tunnel request can fail because the proxy denies access, requires authentication, or cannot reach the target. A successful tunnel setup does not by itself establish that TLS verification or the eventual application operation will succeed.

### 5.3 Industry use and trade-offs

A software build system or AI worker may use a centrally managed egress proxy for approved API requests. This supports policy and auditing but introduces a dependency: the proxy must be available, correctly configured and adequately provisioned. Request caching requires appropriate semantics and privacy controls; private prompts, credentials and tenant-specific responses must not be indiscriminately cached or logged. A proxy does not guarantee anonymity. The destination can still know account identity, cookies, API credentials and other request information.

## 6. Reverse proxies — intermediaries for services

A reverse proxy receives requests directed at a service and forwards them to backend systems. To the client, the reverse proxy can be the visible application endpoint. The backend may reside in a private network and listen only on an intended interface.

```text
                       service-side boundary
 Browser / AI client ----> [Reverse proxy R] ----> [Backend B1]
                                   |--------------> [Backend B2]
```

A reverse proxy can provide a common endpoint, direct requests to suitable backends, enforce selected HTTP policies, terminate TLS, or distribute load. Those are possible capabilities, not guaranteed features of all proxies. A backend need not be private in every deployment, and a proxy does not automatically prevent direct backend access. Separate network and application policy must establish the intended access boundary.

### 6.1 Request journey through a reverse proxy

Assume a hypothetical AI service with a public endpoint and two private workers. The client resolves the service hostname to the frontend. It connects to R, verifies R's service certificate if HTTPS terminates there, and sends an HTTP request. R decides whether and where to forward it, opens or reuses a backend connection, receives a response, and sends a response to the client. It may generate its own response instead if a policy check fails or a backend is unavailable.

A `502 Bad Gateway` can mean a gateway received an invalid upstream response; a `504 Gateway Timeout` indicates a gateway did not receive a timely upstream response needed to complete its request. These codes do not by themselves identify which network device or backend component caused the condition. A `503 Service Unavailable` is another possible application-level response; an origin or intermediary may generate it depending on circumstances.

A web application firewall (WAF) is a specialized application-focused control for HTTP traffic. It can be implemented alongside or within a reverse proxy. It is not a substitute for user authorization, input validation, secure application design or all other network controls.

### 6.2 Forward versus reverse proxy

| Dimension | Forward proxy | Reverse proxy |
|---|---|---|
| Primary role | Represents clients toward destinations | Represents service endpoints toward clients |
| Typical administration | Client organization or network | Service operator |
| Typical use | Controlled outbound access | Service entry point and backend routing |
| Client awareness | May be explicitly configured or subject to interception policy | Often addressed as the service itself |
| TLS behavior | May tunnel or terminate depending on arrangement | May terminate TLS, create upstream TLS, or pass through at a lower layer |
| Common failure | Proxy authentication or destination policy | Backend connection or upstream response failure |

The names are about roles, not the physical direction in which a packet travels. An intermediary processes responses as well as requests. A single software product may support both roles in different deployments.

## 7. Virtual private networks (VPNs) — protected paths between endpoints

A virtual private network provides logical network connectivity over an underlying network. The word virtual indicates that a separate physical cable or private physical circuit need not exist between the participants. A secure VPN typically uses authenticated cryptography to protect traffic across the configured tunnel. Not every service described as a VPN uses encryption, so protection must be established from the actual protocol and configuration rather than the label alone.

### 7.1 Remote-access VPN

A remote-access VPN commonly connects an authorized user's device to a gateway that provides access to selected organizational networks. The device first needs connectivity to reach that gateway. Tunnel establishment then requires suitable configuration, credentials or cryptographic authentication, and agreement on the relevant parameters. Once established, eligible packets are carried through the tunnel according to the configured routing and policy.

```text
 Remote workstation         Underlying network         Organization
 [VPN client V] ========== protected tunnel ========= [VPN gateway G]
 [Application ]                                       [routing / policy]
                                                              |
                                                     [Private service S]
```

The protected tunnel is between V and G. G-to-S is another network segment. The VPN does not automatically protect that segment with the same tunnel encryption. If the application itself uses verified HTTPS from V to S, the application data can remain TLS-protected after the VPN gateway removes tunnel protection, until it reaches the actual TLS endpoint.

### 7.2 Site-to-site VPN

A site-to-site VPN commonly connects networks rather than a single remote user. For example, two office gateways can carry permitted private network traffic through a protected connection across an underlying network.

```text
 Site A                         Transit network                        Site B
 [Host A] -- [Gateway A] ====== protected tunnel ====== [Gateway B] -- [Host B]
```

The hosts may not run individual VPN clients in this arrangement. The gateway-to-gateway tunnel can protect the traffic on the transit segment, but the host-to-gateway segments have separate protection requirements. Each site still needs valid routes, network access controls, and application permissions. Overlapping private address space can complicate route selection; this lesson does not cover how to redesign or translate overlapping networks.

### 7.3 How tunneling works internally

Recall encapsulation from lesson 04. In a conceptual IP tunnel, the original IP packet becomes an inner packet carried within a new outer packet. A secure tunnel mode can protect the inner packet using authenticated encryption while leaving enough outer addressing information for the underlying network to deliver it to the tunnel endpoint.

```text
Original packet:   [ Inner IP header ][ Original transport data ]
                              |
                              v
Conceptual protected tunnel packet:
[ Outer IP header ][ Tunnel metadata ][ Protected inner packet ][ Integrity data ]
                              |
                  underlying network forwards it
                              |
                              v
Tunnel endpoint: verify protection, recover inner packet,
                 then apply routing and applicable access policy
```

This is not an exact IPsec or other VPN wire format. Specific protocols place fields differently and use different key establishment, authentication and encapsulation mechanisms. IPsec tunnel mode is one important network-layer example. Other VPN technologies can carry traffic using different transports. Some tunnels are not cryptographic at all.

The underlying network typically routes using the outer addressing information. It may still see packet sizes, timing and the VPN endpoints. It need not see the protected inner application content. At the VPN endpoint, the outer tunnel protection is removed; the original traffic may still contain separately protected TLS data. Encryption does not stop an endpoint from reading data that it is legitimately able to decrypt, or from mishandling that data afterwards.

### 7.4 Full-tunnel and split-tunnel awareness

A full-tunnel arrangement is intended to send the relevant client traffic through the VPN gateway. A split-tunnel arrangement sends only selected traffic through the tunnel while other traffic follows another route. Actual coverage depends on routing, policy, DNS handling, address families and client behavior. Even a full-tunnel design may have underlying connectivity exceptions needed to reach the VPN gateway itself.

```text
                       +---- VPN ---- private service
 Client route decision |
                       +---- ordinary approved path ---- external service
```

Use this drawing as an example of split tunneling, not as advice to enable it. An enterprise may deliberately use split routing for efficiency, or require more comprehensive traffic coverage for compliance and risk management. Neither arrangement automatically guarantees that all DNS requests follow the intended path. Do not modify routing, DNS, proxy settings or VPN policy to test this behavior.

### 7.5 What a VPN does not guarantee

- It does not grant permission to access every internal application. The application may require independent identity and resource authorization.
- It does not guarantee protection beyond the tunnel endpoints, nor replace end-to-end application TLS.
- It does not make an unsafe device or malicious application trustworthy.
- It does not guarantee anonymity: accounts, application identifiers, gateway operators and other observations may still associate traffic with a user.
- It does not guarantee faster service access. A different path, gateway processing, extra encapsulation or congestion can affect latency and throughput.
- It does not prove that all traffic uses the tunnel, that the destination is reachable or that the remote service is operational.

## 8. TLS termination and plaintext visibility

Lesson 13 introduced the important principle that TLS protects application data between the endpoints of that particular TLS connection. The network operator must identify those endpoints rather than treating HTTPS as a single guarantee about the entire distributed application.

### 8.1 Case A — TLS terminates at a reverse proxy; backend HTTP

```text
     Client C               Reverse proxy R            Private inference B
        | ===== TLS 1 =====> | ---- ordinary HTTP ----> |
        | <==== TLS 1 ====== | <--- ordinary HTTP ----- |
                            [decrypt / process]
```

Assume C verifies the public service certificate, R terminates TLS, and R forwards ordinary HTTP without any additional tunnel or application encryption. The prompt is protected in transit on C-to-R. R handles plaintext. The R-to-B network leg carries unencrypted HTTP, and B processes the prompt in plaintext in this simplified model. A party with the ability to observe that leg may be able to read the content. Private IP addressing alone does not change this conclusion.

### 8.2 Case B — TLS terminates at the proxy and is re-established upstream

```text
       C                    R                    B
       | ===== TLS 1 =====> | ===== TLS 2 =====> |
       | <==== TLS 1 ====== | <==== TLS 2 ====== |
                            [plaintext handling]
```

The two legs can each be encrypted with independent TLS connections. The client checks the intended public endpoint; the proxy acting as an upstream client must independently verify the backend identity according to the architecture. R still has access to the plaintext when it handles the request. The two protected connections are not one continuous TLS connection from C to B. This is an important distinction for data handling and trust decisions.

### 8.3 Case C — TLS pass-through at a transport intermediary

```text
       C                  Relay R                  B
       | --- byte relay --- | --- byte relay ----> |
       | <=========== one C-to-B TLS ============> |
```

Assume R only relays protected bytes and does not terminate TLS. B is the TLS endpoint. R does not normally decrypt the application content under this assumption. Such a relay can make transport-level forwarding decisions, but it cannot perform normal plaintext HTTP request inspection unless some other authorized mechanism supplies that information. Do not confuse this Layer-4 relay role with an HTTP-level reverse proxy that parses the request.

### 8.4 Visibility comparison

Assume correctly negotiated cryptography, uncompromised endpoints and no additional interception, encryption or application-layer protection beyond what is stated.

| Arrangement | Intermediary's potential access | Content protection beyond intermediary |
|---|---|---|
| Plain HTTP forward proxy | HTTP headers/body may be readable | Depends on the next leg |
| CONNECT relay with origin TLS | Tunnel destination metadata and traffic patterns; not normally TLS plaintext | TLS remains protected until origin |
| Reverse proxy terminates TLS then uses HTTP | Handles plaintext | None from TLS on backend HTTP leg |
| Reverse proxy terminates TLS then uses verified TLS upstream | Handles plaintext | Separate protected backend connection |
| Transport relay with TLS pass-through | Traffic metadata; not normally TLS plaintext | Same TLS channel continues to backend |
| Secure VPN gateway with nested application HTTPS | Recovered inner IP information and encrypted application data | Application TLS can continue beyond gateway |

Visibility is capability, not evidence of collection. An intermediary capable of seeing content does not necessarily store it. Logging decisions require separate policy and privacy controls. Similarly, a statement about protected network traffic does not describe how content is stored in memory, logs or databases at an endpoint.

## 9. Distinguishing controls that often appear together

A home router, cloud gateway or enterprise appliance can combine routing, NAT, firewall filtering and other features. A single box on a diagram is not a single function. Name each role before making a security claim.

| Mechanism | Primary responsibility | Not sufficient to establish |
|---|---|---|
| Routing | Select next hop / output path | Permission to cross a boundary |
| NAT/NAPT | Translate IP addresses and possibly transport identifiers | User identity, encryption or application authorization |
| Firewall | Decide whether traffic is allowed at an enforcement point | Application correctness or confidentiality of allowed traffic |
| Forward proxy | Intermediate client requests | Anonymity, end-to-end encryption or access to every destination |
| Reverse proxy | Intermediate requests for services | Backend privacy or secure application logic by itself |
| VPN | Carry traffic over a logical tunnel, often securely | Universal encryption outside tunnel, authorization or anonymity |
| TLS | Protect and authenticate communication between configured endpoints | Resource-level authorization or correctness of the response |
| Application authentication/authorization | Establish identity and enforce allowed actions | Link availability or transport encryption |

### 9.1 NAT versus firewall

Consider the NAPT mapping from lesson 07: an internal source address and port are translated to an external address and port. That mapping lets associated return traffic be translated back. A NAT device may also enforce filtering rules, and some mappings are created only after particular traffic. However, translating an address and deciding which traffic is permitted are logically separate responsibilities. Static mappings and different filtering policies can lead to different exposure characteristics. Do not use NAT as the sole justification for a security boundary.

### 9.2 Firewall versus TLS

A firewall may allow TCP traffic to destination port 443. This does not prove the payload is HTTPS, that the correct certificate was presented, or that an authorized user sent the request. Port conventions are not protocol proof. TLS validation is a separate endpoint responsibility. Conversely, verified TLS does not mean firewall policy was unnecessary or that the request was authorized by the application.

### 9.3 Proxy versus VPN

A typical application proxy intermediates selected application traffic. A VPN can carry network-layer traffic from multiple applications, subject to routing and policy. Real products may combine proxying and tunneling or offer different coverage, so the contrast is a useful starting model, not an exhaustive classification. Neither mechanism is inherently a substitute for the other. Compare actual endpoints, protected segments, decisions and visibility rather than relying on product names.

## 10. Worked calculations and policy reasoning

These calculations are original synthetic examples. They model only the stated assumptions, not standards-mandated limits or measurements from real equipment.

### 10.1 Prefix membership and firewall decision

A paper policy permits new TCP traffic from `10.20.0.0/26` to a specified proxy on port 443. The /26 mask is `255.255.255.192`. The block size in the last octet is 64, so the first block is .0–.63.

- `10.20.0.42` belongs to the prefix.
- `10.20.0.70` belongs to the next /26 block (.64–.127), so it does not match this source rule.

Membership does not establish that the address is assigned, the source identity is authentic, the connection is valid, or any other rule allows the traffic. The network/broadcast addresses of an ordinary /26 are not ordinary client assignments.

### 10.2 Firewall policy event counts

A synthetic audit summary contains 120 events: 90 allowed and 30 denied. Treat each event as one evaluated policy event and assume the two categories are exhaustive in this example.

- Allow fraction = 90 / 120 = 0.75 = 75%.
- Deny fraction = 30 / 120 = 0.25 = 25%.

A deny fraction is not a threat-detection rate. The same client can generate multiple events; legitimate misconfiguration can trigger denials; allowed traffic can still be unsafe. This is a traffic-policy count, not a measure of security effectiveness.

### 10.3 Hypothetical tunnel overhead

Suppose an inner IP packet is 1,200 bytes and an illustrative tunnel adds 80 bytes of total overhead. Ignore any variable padding, fragmentation, extra encapsulation and lower-link framing.

- Outer packet size = 1,200 + 80 = 1,280 bytes.
- Inner-packet fraction = 1,200 / 1,280 × 100 = 93.75%.
- Overhead fraction of the outer packet = 80 / 1,280 × 100 = 6.25%.

If the path accepts outer IP packets up to 1,500 bytes and the illustrative overhead stays fixed at 80 bytes, the largest inner IP packet that fits under these assumptions is 1,420 bytes. This is not a universal VPN MTU, TCP MSS or application payload capacity. Actual tunnel overhead depends on protocol, address family, encapsulation and other factors. Do not change MTU settings to match this example.

### 10.4 Request path timing

In an invented serialized request model with no overlap, a proxy adds 3 ms of processing to a 40 ms client/proxy exchange contribution and a 20 ms upstream exchange contribution. The model's sum is:

40 + 3 + 20 = 63 ms.

The corresponding sum without the 3 ms processing term is 60 ms. The modeled increment is 3 ms, or 3 / 60 × 100 = 5%. This is not the latency difference between real direct and proxied paths, which can have different routes, caches, connection reuse and concurrency. Real measurements require defined boundaries and comparable observations (lesson 14).

## 11. Evidence-based troubleshooting and industry relevance

### 11.1 Diagnostic matrix

A symptom is something observed; a hypothesis is a possible explanation; a verified cause requires evidence that distinguishes the hypothesis from alternatives. Do not treat any row as a universal rule. All rows below are synthetic scenarios. No live troubleshooting commands are required in this lesson.

| Observation supplied | Plausible hypotheses | Next safe reasoning or evidence request | Not proven |
|---|---|---|---|
| Connection attempt times out | Silent filtering, missing route, packet loss, overloaded service or return-path problem | Identify failure phase; ask authorized owner for relevant policy/health evidence | Firewall definitely dropped it |
| Connection explicitly refused | Missing listener, active rejection by host or intermediary | Compare with supplied listener and policy records | Firewall definitely blocked it |
| HTTP 407 from proxy | Proxy authentication required | Confirm approved proxy context and authentication policy with owner | Origin service rejected credentials |
| HTTP 403 from a responding component | Request policy, application authorization or gateway decision | Identify responding component and approved request context | A packet firewall denied the TCP connection |
| HTTP 502 or 504 from a gateway | Invalid upstream response or upstream delay respectively | Ask for correlated gateway/backend health and sanitized request identifier | Which link or process caused the failure |
| TLS identity check fails | Wrong endpoint name, certificate/trust issue or approved interception misconfiguration | Stop and report sanitized error to responsible owner | Permission to bypass certificate checking |
| VPN reports connected, private application fails | Missing route, DNS context, firewall policy, listener or application authorization issue | Ask for authorized routing and service evidence | Entire VPN is broken or application is down |
| Direct local service works, remote request fails | Binding scope, route, intermediate policy or different remote endpoint | Compare stated bind scope and intended request path | Any one specific remote policy is responsible |

A firewall may silently discard a disallowed packet, leaving the sender waiting for an expected response, or explicitly reject it using a protocol-appropriate response. The exact symptom depends on protocol, configuration and client behavior. A host or another device can produce a similar result. A timeout or reset alone cannot distinguish the cause.

### 11.2 AI infrastructure example — a private inference backend

```text
 User / client
       |  verified HTTPS
       v
 [Public-facing reverse proxy / API gateway]
       |  independently verified upstream TLS (design assumption)
       v
 [Private model service] ---- permitted outbound path ---- [Approved egress proxy]
       |                                                       |
       | authorized resource access                             | permitted request
       v                                                       v
 [Private data service]                                 [External API provider]
```

An engineer reasoning about this architecture asks several different questions. Which traffic should be admitted to the public entry point? Which service identities are allowed to request inference? Which data resources may the model service access? Which approved external destinations may receive customer data? Where do prompts become plaintext? Which service accounts and credentials are used, and what is logged?

A network policy can restrict destinations, but an approved destination might still receive data that a customer agreement prohibits sharing. Application-level authorization, data governance and redaction must address those separate concerns. A private backend should not be assumed trustworthy solely because it has a private address. Zero-trust awareness means that network location alone is not sufficient evidence of authorization; identity, resource and relevant policy context still matter.

### 11.3 Engineering trade-offs

| Control | Typical benefit | Trade-off or operational concern |
|---|---|---|
| Default-deny filtering | Limits unreviewed paths | Legitimate dependencies need explicit understanding and approval |
| Stateful inspection | Easier reasoning about valid return traffic | State capacity, expiry and path asymmetry |
| Forward proxy | Centralized egress policy and approved visibility | Availability, performance and privacy of the intermediary |
| Reverse proxy | Stable service entry and backend selection | Another dependency and potentially sensitive TLS termination point |
| VPN | Connectivity over an underlying network with scoped protection | Route/policy complexity, gateway availability and encapsulation overhead |
| Multiple controls together | Distinct mechanisms can address distinct risks | More boundaries to observe, maintain and diagnose |

The goal is not to select a particular vendor or configure an architecture here. It is to understand each role, ask precise questions and avoid false guarantees. For real changes, use the organization's authorized change and security process.

## 12. Guided practical activity — map controls and evaluate a synthetic policy

**Purpose:** Demonstrate that you can distinguish enforcement, forwarding, intermediary and encryption boundaries. This lesson-level activity does not replace the later guided laboratory or module project.

**Tools:** Paper, pencil and optional calculator, or an existing local plain-text editor in your private authorized workspace. All addresses, rules and evidence supplied here are fictional. No live network inspection is required. Do not test these addresses, access a router administration page, change firewall rules, start a VPN, install a certificate, run a proxy, scan ports or contact an external service. If a drawing tool is unavailable, use paper or plain text. Do not include any actual organizational topology, credentials, prompts or identifying network details.

### 12.1 Part A — draw four separate network models

Draw each model from memory before comparing with the lesson diagrams. Label both directions of request and response where applicable. For each, explicitly write what is permitted, which component handles the data, whether it terminates a connection, which endpoints protect data, and what remains unknown.

| Diagram | Required elements | Expected explanation |
|---|---|---|
| Firewall | Client, boundary F, server | F evaluates network policy; ordinary packet filtering need not terminate the application connection. |
| Forward proxy | Client C, proxy P, origin S | P represents the client; two transport legs may carry one tunneled TLS channel. |
| Reverse proxy | Client C, gateway R, inference B | R represents a service; if it terminates TLS, R handles plaintext and upstream protection must be specified. |
| VPN | Device V, gateway G, private server S | Secure tunnel ends at G; application TLS can independently continue to S. |

For the firewall drawing, mark ingress and egress relative to F's protected side. For the proxy drawings, circle all TLS endpoints in each scenario. For the VPN drawing, draw the tunnel as a bounded segment rather than coloring the entire path as encrypted. Write one limitation for each control.

### 12.2 Part B — evaluate a new paper firewall policy

Assume one stateful enforcement point and a completely specified toy model: first applicable rule wins, state is initially empty, the rules refer to the addresses as shown with no translation, and only valid packets belonging to the tracked permitted flow qualify as returns. There are no other exceptions in this model. The order of events matters.

| Rule | Match | Decision |
|---|---|---|
| F1 | Ingress TCP, valid return traffic belonging to an existing permitted flow | Allow |
| F2 | Egress new TCP from `10.30.0.0/26` to `192.0.2.25:443` | Allow and track |
| F3 | All remaining traffic | Deny |

Predict each action and rule before reading the answer.

| Event | Direction | Source | Destination | Protocol and context |
|---|---|---|---|---|
| 1 | Egress | `10.30.0.18:51010` | `192.0.2.25:443` | TCP new |
| 2 | Ingress | `192.0.2.25:443` | `10.30.0.18:51010` | TCP valid return to event 1 |
| 3 | Egress | `10.30.0.80:51011` | `192.0.2.25:443` | TCP new |
| 4 | Ingress | `192.0.2.25:443` | `10.30.0.18:51012` | TCP unsolicited new |
| 5 | Egress | `10.30.0.18:51013` | `192.0.2.25:443` | UDP |
| 6 | Egress | `10.30.0.18:51014` | `192.0.2.25:80` | TCP new |

**Answer and interpretation:** Events 1 and 2 are allowed by F2 and F1 respectively. Event 3 fails prefix membership because .80 is outside .0–.63. Event 4 has no corresponding permitted flow state. Event 5 uses a different transport protocol. Event 6 does not match the approved destination port. Events 3–6 are denied by F3. Two of six events pass (approximately 33.33%); four are denied (approximately 66.67%). This says nothing about the rate of malicious traffic. Explain why allowing event 1 does not prove that HTTPS was successfully negotiated or the proxy is reachable.

### 12.3 Part C — evaluate two hypothetical VPN paths

Assume an already established secure tunnel, a route table with only the listed alternatives for the two tested destinations, no translation, no competing policy routes, and longest-prefix matching. The routes are conceptual choices, not commands or proposed settings. The outer tunnel connection is assumed reachable separately.

| Destination prefix | Next logical path |
|---|---|
| `10.40.0.0/16` | VPN tunnel |
| `0.0.0.0/0` | Ordinary approved network path |

1. For destination `10.40.7.8`, identify the matching route and tunnel endpoints.
2. For documentation destination `203.0.113.7`, identify the matching route.
3. Explain whether either route establishes application authorization.
4. Suppose the private application uses verified TLS terminating at the private server. Identify which protection ends at the VPN gateway and which can continue beyond it.

**Expected reasoning:** The /16 matches `10.40.7.8` and is more specific than the default, so the model selects the tunnel. The second destination matches only the default and uses the ordinary path. This is split-tunnel behavior under the stated assumptions. Neither decision establishes permission or service health. VPN protection ends at the gateway; independently established application TLS can continue to the private server. This is a synthetic route-selection exercise, not observed VPN behavior. Do not send requests to either address.

### 12.4 Part D — diagnose supplied evidence without guessing

Read these three invented records. They do not represent real output or logs.

| Record | Supplied observation | Your task |
|---|---|---|
| S15-A | Client waits until its connect deadline; no HTTP response is received. | Give two plausible explanations and a safe evidence request. |
| S15-B | The reverse proxy returns HTTP 504 to the client. | Identify what responded and what remains uncertain. |
| S15-C | Client uses verified HTTPS to a reverse proxy; the supplied architecture states that upstream transport is ordinary HTTP with no additional encryption. | Mark both legs and plaintext boundaries. |

**Answer guide:** A could be silent policy drop, routing failure, loss or a nonresponsive endpoint. Request authorized policy and route/health evidence correlated with the attempt; do not retry indefinitely or change security controls. B establishes that an HTTP component responded with a gateway timeout indication; upstream delay may involve a network, service, queue or dependency, and its precise cause is not established. C protects only the client-to-proxy TLS leg under the supplied assumptions; the reverse proxy processes plaintext and the backend HTTP leg is not protected by TLS.

### 12.5 Record and review

In L15 of `learning-notes.md`, write your own explanation rather than copying the answer table. Use this minimum record:

```text
Evidence ID: S15-...
Task and stated assumptions:
My predicted decision / diagram:
Supplied synthetic outcome (S):
My conclusion and whether it follows from the model:
Alternative explanation or limitation:
Correction after checking the answer:
My remaining gap and reassessment task:
```

All supplied records, calculations and diagrams are S (synthetic). A conclusion you draw from actual evidence in later lessons may be I (inferred); a real observation is O (observed); unavailable evidence is U. Here, no live security controls were examined. A correct paper simulation is valid evidence of conceptual practice, not proof of real network configuration, network security or practical administration competency. No cleanup beyond your own study materials is needed. If you used a private notes file, retain only synthetic information and do not overwrite unrelated files.

## 13. Independent practice

Work without consulting the answer guide. State assumptions and units. All exercises use synthetic values and require no commands. Redraw diagrams using your own labels. If an exercise is unclear, review the relevant section before attempting a different example.

### Exercise 1 — identify roles and directions

An application on host A sends traffic through a firewall F and a forward proxy P to a remote API S. Host S also has a host firewall H. Draw this path and its response. Label ingress and egress at A and S. Identify the distinct roles of F, P and H. Does passing F prove H will permit the request?

### Exercise 2 — stateless versus stateful

In a synthetic TCP exchange, `10.50.0.9:52000` initiates a connection to `192.0.2.30:443`. Write the return endpoint pair. A stateless paper filter permits only the initiating egress packet pattern. Explain whether that alone admits the response. Explain how a suitable stateful rule can differ. Does either establish that the request contains valid credentials?

### Exercise 3 — evaluate a prefix rule

A paper rule allows new TCP from `10.50.1.64/26` to a designated server at port 443, and denies all other new traffic. Consider `.65`, `.126`, `.129` as final octets within `10.50.1.x`. All packets have destination port 443 and the correct destination IP. Which sources match? Repeat for UDP traffic. State the inclusive prefix range and ordinary host range.

### Exercise 4 — compare three proxy designs

Draw the following designs separately: (a) forward proxy relaying a client-to-origin TLS channel; (b) reverse proxy terminating public TLS and forwarding ordinary HTTP; (c) reverse proxy terminating public TLS and using independently verified TLS upstream. Mark plaintext-capable endpoints and protected network legs. Does (c) remove the proxy from the application's trust boundary?

### Exercise 5 — VPN route selection

The synthetic route choices are `10.60.0.0/16` via a secure tunnel and `0.0.0.0/0` via an ordinary path. Assume the tunnel is established, no competing route policy and no translation. Classify destinations `10.60.100.2` and `198.51.100.9`. If the first application uses no TLS and the gateway forwards ordinary IP traffic beyond the tunnel, what can be said about protection on that remaining leg? Why does connected status not establish application reachability?

### Exercise 6 — calculate hypothetical tunnel overhead

An inner packet is 1,100 bytes; the invented tunnel overhead is 100 bytes. Calculate the outer packet size and overhead as a percentage of outer size. For an assumed 1,500-byte outer IP limit and constant overhead, calculate the maximum inner packet size. Explain why this is not necessarily the largest possible application message.

### Exercise 7 — policy and timing metrics

A supplied synthetic event summary shows 240 evaluated events, of which 180 are allowed and 60 denied. Calculate allow and deny percentages. A separate simplified, serialized request model has contributions of 35 ms for client-side exchange, 5 ms for proxy processing and 25 ms for upstream exchange. Calculate the total and the percentage increase attributable to adding the processing term relative to the model without it. Explain why these measurements would not establish the quality of the firewall or actual direct-path performance.

### Exercise 8 — AI service failure and trust boundaries

A fictional team reports that an AI API request succeeds from a private inference server but fails from a remote workstation. The workstation has an established VPN. A gateway response contains HTTP 403 in one attempt; in a separate attempt the client reports a connection timeout. List at least three possible relevant differences between the two paths. Explain why the two observations must not be interpreted identically. Propose a safe escalation record that distinguishes supplied observations from hypotheses and contains no credentials, internal topology or customer prompt data.

### Independent practice — answer guide

| Exercise | Expected reasoning |
|---|---|
| 1 | A egress on request, ingress on reply; S ingress on request, egress on reply. F is a boundary filter, P is a client-side intermediary, H enforces policy at S. Allow at F proves no decision by H. |
| 2 | Return pair: `192.0.2.30:443` to `10.50.0.9:52000` over TCP. An egress-only stateless rule does not itself admit ingress; a stateful policy may admit a valid tracked return. Neither verifies application credentials. |
| 3 | Range .64–.127, ordinary hosts .65–.126. .65 and .126 match the source prefix; .129 does not. UDP does not match the TCP rule regardless of address. |
| 4 | (a) Client and origin are TLS endpoints; proxy relays encrypted bytes. (b) Client and proxy are TLS endpoints; proxy and backend can read data, upstream network leg carries HTTP. (c) two TLS connections, proxy handles plaintext; it remains in the trust boundary. |
| 5 | `10.60.100.2` matches /16; `198.51.100.9` matches default only. VPN cryptography ends at its gateway; absent other protection, the remaining leg is not protected by that VPN. Routes, policy, listener, DNS and application access remain separate questions. |
| 6 | 1,200 bytes outer; 100/1,200 × 100 ≈ 8.33%; maximum inner IP packet = 1,400 bytes. Transport and application headers reduce available payload, and applications may span packets. |
| 7 | 75% allow, 25% deny. Total = 65 ms; processing increment relative to 60 ms = 5/60 × 100 ≈ 8.33%. Counts are not threat metrics; direct paths can differ in many ways. |
| 8 | Plausible differences: route, DNS context, proxy policy, firewall, TLS endpoint, binding, application identity/authorization. 403 indicates an HTTP response, not necessarily its origin; timeout lacks timely completion and does not prove policy denial. Record environment label, time, approved action, exact sanitized error, evidence class, uncertainty and authorized owner for next check. |

If your numerical answer differs, recalculate from the given assumptions rather than changing those assumptions to fit the answer. If an explanation differs, identify the endpoints and the named enforcement point first. Record one corrected misconception in L15 and solve another example without notes.

## 14. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| A firewall always resides in a separate physical device. | Host software and virtual controls can enforce traffic policy too. |
| Ingress always means Internet traffic. | It means entering a specified boundary. |
| All firewalls deny all traffic by default. | Defaults and rules vary by direction, policy and implementation. |
| A firewall allow rule starts the service. | Reachability and listening state are independent. |
| Stateful filtering makes UDP connection-oriented. | It tracks related activity without introducing a TCP-style UDP handshake. |
| A denied request always times out. | Silent drop and explicit rejection are different possible outcomes. |
| A timeout proves a firewall is blocking traffic. | Routing, loss, service and return-path problems can cause similar symptoms. |
| NAT and a firewall are identical. | Translation and policy enforcement are different functions. |
| Port 443 proves the request is HTTPS. | Port numbers are conventions; protocol and certificate checks remain necessary. |
| A forward proxy always decrypts HTTPS. | A tunneling proxy may relay protected bytes without terminating origin TLS. |
| A reverse proxy and forward proxy differ only by direction of packets. | They represent different participants and responsibilities. |
| A reverse proxy automatically makes every backend private. | Network exposure and backend authorization must be enforced separately. |
| HTTPS to a reverse proxy means every subsequent link is encrypted. | Protection applies to the TLS endpoints of that connection. |
| Re-encryption means the reverse proxy cannot read the prompt. | A terminating HTTP proxy handles plaintext between separate connections. |
| VPN connected means every application can access every private service. | Routing, policy, identity and application health still matter. |
| A VPN always encrypts all traffic on every network segment. | Protection depends on tunnel mode, protocol, selected traffic and endpoints. |
| A VPN guarantees anonymity. | Accounts, operators, application identifiers and metadata can identify activity. |
| Private IP addressing implies a trusted application. | Address scope is not authorization or cryptographic protection. |
| A 403 is necessarily a firewall-level packet denial. | It is an HTTP response that can be generated by an application or intermediary. |
| Disabling a security control is a required diagnostic step. | Use approved observations and escalation; never weaken controls in this module. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes questions

Answer in your own words, using a diagram where requested. Each answer should name the relevant mechanism and one limitation.

1. What is a firewall, and how does a network firewall differ from a host firewall?
2. Why can the same packet be egress at one boundary and ingress at another?
3. Explain default deny. What is a possible operational trade-off?
4. Draw a client request and valid return packet; explain stateless versus stateful filtering.
5. Draw a forward proxy and a reverse proxy. Which participant does each primarily represent?
6. In a forward-proxy HTTPS tunnel with no TLS interception, does the proxy normally read origin TLS plaintext? What can it observe?
7. Draw a reverse proxy terminating HTTPS then forwarding ordinary HTTP to a private model service. Where does the public TLS protection end?
8. Explain why independently verified upstream TLS does not remove the terminating reverse proxy from the trust boundary.
9. What is a secure VPN tunnel? Contrast full- and split-tunnel awareness and name one protection a VPN does not provide.
10. Distinguish NAT, firewall and TLS. Why does private network membership not prove permission to read customer data?
11. Explain why a firewall denial could cause either a timeout or explicit rejection, and why a timeout cannot prove that cause.
12. An inner packet is 1,000 bytes, with a hypothetical 50 bytes of total tunnel overhead. What is outer size? What percentage of outer size is overhead? Under a fixed 1,500-byte outer limit, what is the largest inner packet in this model?

### 15.2 Answer cues

1. Policy enforcement on traffic; network boundary versus individual host enforcement.
2. Direction depends on the selected reference boundary.
3. Require applicable permission; legitimate dependencies may be unintentionally interrupted if omitted.
4. Stateless independent evaluation; stateful inspection uses relevant flow state and applicable rules. Return endpoints reverse the initiating pair in the no-NAT example.
5. Forward acts for clients, reverse represents services; show intermediary between them.
6. No, under the stated assumptions; destination information and traffic metadata may be visible.
7. At the reverse proxy; ordinary HTTP beyond it is not protected by that TLS channel.
8. It decrypts and processes data; upstream encryption is a separate connection and identity verification decision.
9. Logical path with protection between specified tunnel endpoints; full selects relevant traffic comprehensively, split selects a subset. Not anonymity, universal application permission or protection past the endpoints.
10. Translation, policy enforcement, protected endpoint communication; authorization is distinct from address location.
11. Silent discard can cause waiting; explicit rejection can return an error. Many other causes have similar symptoms.
12. 1,050 bytes; 50/1,050 × 100 ≈ 4.76%; 1,450 bytes maximum inner IP size under the assumptions.

### 15.3 Mastery checklist

Do not mark an item merely because you read it. Mark it only after an independent correct explanation, drawing or calculation. The following is a lesson-level formative checkpoint, not a replacement for the module's final assessment contract.

- [ ] Explain network and host firewall responsibilities and traffic direction.
- [ ] Evaluate a new default-deny policy with correct source/destination/protocol/port reasoning.
- [ ] Distinguish stateless from stateful return-traffic evaluation and explain the UDP caveat.
- [ ] Draw forward and reverse proxies independently and label their roles.
- [ ] Identify TLS endpoints and possible plaintext access in termination, re-encryption and pass-through scenarios.
- [ ] Draw a secure VPN tunnel, explain split versus full awareness, and name its limitations.
- [ ] Distinguish routing, NAT, filtering, proxying, tunneling, TLS and application authorization.
- [ ] Calculate prefix membership, policy fractions and illustrative tunnel overhead accurately.
- [ ] Diagnose timeout, refusal and HTTP response scenarios without inventing a root cause or weakening security.
- [ ] Complete the guided and independent paper activities, and record corrected misconceptions in L15 without fabricating observations.

Suggested lesson readiness: independently answer at least 10 of 12 questions correctly, correct all remaining errors, complete all ten checklist items, and make no critical safety or trust-boundary errors. Critical errors include assuming a VPN protects all subsequent legs, confusing authentication with reachability, treating simulated results as live evidence, or proposing an unauthorized bypass. Revisit the relevant section, then reattempt a different scenario if a gate is unmet. Record mastery as pending until the gaps are corrected. This threshold is instructional guidance, not an official new project acceptance criterion.

## 16. Summary and next learning boundary

A firewall enforces traffic policy at a specified point. Stateless filtering considers packets separately; stateful filtering additionally uses relevant tracked flow context. A forward proxy intermediates client communication; a reverse proxy represents a service and may route or terminate requests. A secure VPN carries eligible traffic through a protected tunnel, but tunnel coverage is limited to its endpoints and configured scope. TLS protects application data between particular TLS endpoints. NAT changes addressing; it does not establish identity or permission. These mechanisms may coexist but should never be treated as interchangeable.

When investigating an AI service, first draw the path and name the boundary. Then distinguish network reachability, transport success, verified encryption, request policy, application authorization and the actual business outcome. Record the specific observation and its limits. Use approved evidence and authorized escalation instead of changing policy to force a result.

**Learning journal:** Update L15 with four role diagrams, a policy decision trace, a VPN route example, the trust-boundary explanation, a corrected misconception, your independent mastery answer and any pending remediation.

**Next lesson:** `16-ipconfig-ip-ping-nslookup-dig-ss-and-curl-basics.md` consolidates read-only diagnostic tools and their different observation scopes. It introduces bounded commands within authorized environments; firewall administration, proxy deployment, VPN setup, security-policy changes and advanced network inspection remain deferred to later curriculum work. Do not advance until you can explain the current lesson's mechanisms and limitations independently.
