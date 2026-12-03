# 01 — Networks, LAN, WAN and Internet

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `01-networks-lan-wan-and-internet.md` |

**Lesson level:** Beginner to integrated foundational reasoning.

**Central question:** How can computers exchange data locally and across the world, and why can a computer be connected to Wi-Fi while a remote application remains unavailable?

**Study method:** Read, predict, draw, explain, practise independently, and record corrections in entry L01 of `learning-notes.md`. All diagrams and numerical examples in this lesson are synthetic teaching models, not observations of a real network.

## 1. Learning objectives and prerequisite readiness

By the end of this lesson, you should be able to:

- Define a computer network, node, endpoint, link, interface and protocol.
- Distinguish the roles of a client, server and intermediate network device.
- Explain physical versus logical connectivity, wired versus wireless access, and why Wi-Fi is not the Internet.
- Distinguish a Local Area Network (LAN), Wide Area Network (WAN), Internet Service Provider (ISP), the Internet and the World Wide Web.
- Trace a local file or printer request and a remote web request in a simple topology.
- Explain the purpose and basic operation of packet switching, including shared capacity, queues and possible loss or reordering.
- Separate a network symptom from a diagnostic hypothesis and identify safe evidence that would narrow a failure.
- Explain how these concepts support cloud services, internal microservices, model-serving endpoints and dataset movement.

### 1.1 Prerequisites

Recall the following concepts from the earlier modules:

| Upstream module | Knowledge needed here |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | Computer, software, data, client, server and local versus remote execution. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes and basic data units. |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Device interfaces and the role of a network adapter. |

Before proceeding, answer these three questions:

1. What is the difference between an application and the computer on which it runs?
2. How many bits are in one byte?
3. What does a network adapter allow a computer to do?

**Readiness answers:** An application is software that executes using computing resources; the computer is the system providing those resources. One byte contains eight bits. A network adapter provides an interface for communication over a network. Revisit the corresponding upstream topic if you cannot explain an answer in your own words.

No programming, network administration, terminal commands, new software or public network access is required for this lesson.

## 2. What is a computer network?

A **computer network** is a collection of interconnected devices or systems that can exchange data using communication links and agreed rules. A network can be as small as two connected computers or can form part of a global infrastructure.

Consider two laptops, A and B. Each can process and store data independently. If A needs to send a file to B, it needs a communication path and both systems must support a compatible method of exchanging the file.

```text
Laptop A                                      Laptop B
+----------------+                            +----------------+
| Application    |                            | Application    |
| OS + interface | ===== communication ===== | OS + interface |
+----------------+            link            +----------------+
          sender ---------------------------> receiver
          receiver <------------------------- sender
```

The arrows show possible directions of data exchange, not simultaneous transmission guarantees. A suitable direct link and compatible configuration are assumed.

A network makes it possible to share data, applications, devices and computing resources without physically carrying storage media between every pair of machines. It does not automatically grant access to those resources. A receiving service must exist, accept the request and satisfy applicable permissions.

### 2.1 Basic networking vocabulary

| Term | Meaning | Example |
|---|---|---|
| Node | A participating device or logical system in a network model. | Laptop, router, virtual machine. |
| Endpoint | A source or destination of the communication being considered. | An application sending a request and a service receiving it. |
| Host | A system capable of running networked applications or services. | A laptop or server VM. |
| Link | A communication connection between neighboring participants at the level being modeled. | An Ethernet cable connection or a Wi-Fi radio link. |
| Interface | A boundary through which a system sends or receives network data. | A physical network adapter or a software-defined interface. |
| Intermediate system | A device or system that helps transfer data toward its destination. | A switch or router in a forwarding path. |
| Path | The sequence of links and intermediate systems traversed by data. | Laptop → router → service network → server. |
| Topology | The arrangement of nodes and their connections. | Three computers connected through a shared switch. |
| Protocol | Rules that specify how communicating systems format, interpret and exchange information. | IP or HTTP. |
| Service | A capability that a system or application makes available to another participant. | File sharing, printing or an API. |

These terms describe roles relative to a particular communication. For example, a router is an intermediate system when forwarding a client's packet, but it can itself be an endpoint for an authorized management request. Do not confuse a physical box with the role it performs.

### 2.2 Why networking matters

Imagine an application that requires customer records stored on another machine. Rather than copying the entire database manually, the application can request the records it is permitted to access. This allows different computers to specialize in different tasks: storing data, processing it, running models or presenting a user interface.

The trade-off is dependency. The application now depends on a communication path and on the remote service. Even when the client's own CPU and memory work correctly, a remote request may fail.

## 3. Physical and logical connectivity

### 3.1 Physical communication

Digital information is represented by bits. During communication, networking hardware represents information using signals appropriate to the medium. For example, electrical signals can travel through copper cables, light through optical fiber, and electromagnetic radio signals through air.

```text
Data in memory → network software → interface → signals over medium
                                                        |
Data in memory ← network software ← interface ← received signals
```

This is a conceptual data path. Hardware and software cooperate to encode, transmit, receive and interpret information; exact implementation details depend on the technology.

A physical medium provides a means of transmission. It does not, by itself, establish valid addresses, compatible protocols, permission or an available service.

### 3.2 Logical communication

Logical connectivity describes how systems can communicate according to network configuration, forwarding rules and applicable controls. Two systems can be physically attached to a common device yet be logically separated by configuration or policy. Conversely, two logical systems such as virtual machines can exchange data through software networking without a physical cable between them.

| Scenario | Physical situation | Logical situation |
|---|---|---|
| Two authorized computers connected to the same working local network | Links are available. | Communication may be possible if configuration and permissions allow it. |
| Two computers connected to the same switch but isolated by policy | Both cables are connected. | Communication between them may be blocked. |
| Two virtual machines connected through a software network | No separate physical cable joins the VMs. | Their virtual interfaces may communicate. |
| Laptop connected to Wi-Fi while the upstream Internet path is unavailable | Local wireless association exists. | Some local services may work; remote access may fail. |

**Important distinction:** physical connectivity, logical reachability and application availability are different conditions. One does not prove the others.

### 3.3 Wired versus wireless access

Ethernet is commonly used for wired local networks. Wi-Fi provides wireless local network access. A laptop using Wi-Fi can exchange information with an access point without a cable from the laptop to that access point. The access point may itself connect by cable to other network devices.

Wired and wireless links both carry data, but their physical media, access methods and practical limitations differ. A wireless link can be affected by interference and signal conditions; a wired link can be affected by cable or port faults. Neither guarantees remote service access.

The detailed operation of Ethernet, Wi-Fi, network interfaces and MAC addresses belongs to lesson 02. Here, recognize them as access mechanisms, not the whole communication system.

## 4. Protocols and client-server communication

### 4.1 Why protocols are required

Connecting two devices is not enough. The sender and receiver must agree on what information means and how the exchange proceeds.

Imagine a simple fictional printing protocol: a client sends `PRINT` followed by a document identifier, and the printer service returns `ACCEPTED` or `REJECTED`. Without agreement about those messages, the receiver may not understand the request. These words are invented for this illustration; they are not a real printer protocol.

A real protocol can specify message structure, addressing information, valid actions, timing, response handling and error behavior. Different protocols solve different parts of the communication problem.

| Technology or protocol | Introductory responsibility |
|---|---|
| Ethernet and Wi-Fi | Communication over their respective local link technologies. |
| Internet Protocol (IP) | Addressing and packet delivery across interconnected networks. |
| TCP and UDP | Different transport services for applications. |
| HTTP | Request and response semantics used by web applications and many APIs. |

These names are previews. Detailed protocol layers, addressing, transport and application behavior are developed in later lessons.

### 4.2 Client and server

A **client** is an application or component that uses a service. A **server** is an application or component that provides a service. The word server can also refer to the machine hosting that software; identify the intended meaning from context.

```text
Client application                         Server application
       |                                         |
       | ------- request for resource ---------> |
       |                                         | process request
       | <------ response or error ------------- |
       |                                         |
```

Example: A browser requests a page from a web service. The server may return the page, an error or some other response. The browser then processes the response. A server does not need to be an unusually powerful computer, and a single computer may run both a client and a server. Communication between two processes on the same machine is possible too; later lessons examine loopback networking.

Client-server is a common design, not the only networking model. Applications can also communicate as peers. A backend service can act as a server to its frontend and as a client of a database or model API in the same operation.

## 5. From two computers to a Local Area Network (LAN)

A direct connection is adequate for a simple two-computer example, but larger groups need convenient ways to interconnect devices. A shared local network can allow multiple hosts to exchange traffic without a separate dedicated cable between every pair.

```text
                [Desktop A]
                     |
[Laptop B] ------ [Switch] ------ [Local file server]
                     |
                [Printer C]
```

Each line represents a modeled connection. The switch provides local forwarding between connected devices. Laptop B may use a cable in this example. All devices are assumed to be on a compatible local network, with required services and permissions.

A **Local Area Network (LAN)** usually serves a limited area such as a home, office, laboratory or campus building. It often operates under one local administrative authority. LANs can include wired and wireless devices; they can be subdivided into multiple logical networks. There is no universal distance cutoff that alone determines whether a network is a LAN.

A **wireless LAN (WLAN)** uses wireless local access. In a typical small network, an access point bridges wireless devices into the appropriate local network. A switch forwards local traffic, while a router connects IP networks. A consumer device can combine switch, router and access-point roles. Lesson 03 explains these roles in detail.

### 5.1 Local resource example: printing a document

```text
+----------------------- Local LAN -----------------------+
|                                                          |
| Laptop A ~~ Wi-Fi ~~ Access point / switch --- Printer B |
|                                                          |
+----------------------------------------------------------+
```

Assume the printer supports direct local printing, the laptop already has a usable local configuration, and local policy permits the exchange.

1. The printing application prepares a request using a supported printing mechanism.
2. Network software sends the necessary information through the laptop's wireless interface.
3. The access point and local forwarding infrastructure carry the traffic toward the printer.
4. The printer service processes the request and may respond with a status.

In this design, the document does not need to cross an ISP network. The local LAN is sufficient. An Internet outage therefore need not prevent the print operation.

**Boundary:** Some printers, file-sharing applications or authentication systems depend on remote services. In those designs, even a local device can require Internet access for a particular operation. Always identify the actual service dependency rather than assuming every local task works offline.

### 5.2 Local file transfer

Suppose Laptop A and a local file server are connected to the same LAN. A requests a file from the server. If compatible file-sharing software, credentials and access permissions are available, the file can travel through the local network. The Internet is not inherently required for that transfer.

The important idea is not that local communication is always fast or reliable, but that its required path can be confined to the local infrastructure. Local congestion, device faults, permission errors and service failures can still prevent completion.

## 6. Wide Area Networks (WANs)

A **Wide Area Network (WAN)** connects users or networks across a wider geographical area. An organization may use a WAN to connect its offices, data centers or remote sites. Such connectivity can use carrier services, dedicated links or other technologies. The exact network ownership and service model vary.

```text
 Office A LAN                                        Office B LAN
+-------------+                                     +-------------+
| PC A        |                                     | File server |
| Switch A    |                                     | Switch B    |
+------+------+                                     +------+------+
       |                                                   |
   Router A ----------- WAN / transit network -------- Router B
```

A router forwards traffic between networks. If a service in Office B is reachable and authorized from Office A, the request can cross the WAN and enter the destination LAN. A WAN can be privately operated or provided as a service; it is not necessarily the public Internet.

### 6.1 LAN and WAN compared

| Dimension | LAN | WAN |
|---|---|---|
| Main purpose | Local communication and resource sharing. | Communication among separated sites or networks. |
| Typical extent | Home, office or another limited area. | Regional, national or international connectivity. |
| Administration | Often one local organization. | May involve an organization and multiple providers. |
| Common infrastructure | Local switches, access points and wired or wireless links. | Routers, carrier networks, fiber and other long-distance connections. |
| Dependencies | Local configuration, devices and services. | Local dependencies plus inter-site links, transit and remote infrastructure. |
| Example | Laptop accessing a local printer. | Branch office accessing a service in a remote data center. |

These are typical characteristics, not rigid performance rules. A WAN can be fast and a LAN can be slow. The distinction concerns the network's role and extent, not a guaranteed speed, latency, ownership model or security level.

## 7. The ISP, the Internet and the Web

### 7.1 What is an Internet Service Provider (ISP)?

An ISP supplies Internet connectivity to customers or other networks. A household or business can access an ISP through fiber, cable, mobile broadband or another access technology. The provider's network connects to other networks through interconnection arrangements.

An ISP is not the Internet itself. It provides part of the path through which a customer reaches other networks. Not every Internet-connected organization uses a residential ISP model: some operate their own networks and interconnect directly with other operators.

### 7.2 What is the Internet?

The **Internet** is a global system of interconnected networks that communicate using common Internet protocols. Different network operators administer their own infrastructure and cooperate to exchange traffic. No single household router, ISP or web company operates the entire Internet.

```text
                    [Other connected networks]
                               |
[Home LAN] -- [ISP A network] --+-- [ISP B / transit network]
                               |                |
                       [Another network]  [Service network]
                                                 |
                                            [Remote service]
```

This schematic shows possible interconnection relationships, not a measured physical topology. Networks can connect in many ways; a real path may traverse multiple providers, or a service may be hosted close to the user. A response can take a different path from the request.

Internet communication depends on working links, compatible protocols, suitable addressing and forwarding, and applicable access policies. Connectivity to the global Internet does not mean every endpoint is directly reachable or publicly accessible.

### 7.3 What is the World Wide Web?

The **World Wide Web (Web or WWW)** is a system of interrelated information and resources accessed using web technologies. Browsers and web servers use HTTP or HTTPS to exchange resources. The Web generally uses the Internet as its communication infrastructure, but web technology can also be used within a private network, such as an organization's internal portal.

The Internet can carry other types of communication as well: email delivery, remote administration, database traffic and many non-web application protocols. A webmail interface is a web application, while the underlying delivery of email can use separate protocols.

| Concept | What it provides | Example |
|---|---|---|
| Wi-Fi | Wireless local access. | Laptop connecting to an access point. |
| LAN | Local networking infrastructure. | Home or office devices communicating. |
| WAN | Wider-area communication. | Private connectivity between offices. |
| ISP | Access to or interconnection with Internet networks. | A home broadband provider. |
| Internet | Global interconnected network infrastructure. | Traffic between separately operated networks. |
| Web | An application system using web resources and protocols. | Browser accessing a website. |

**Analogy:** Think of interconnected roads as the communication infrastructure and a delivery service as one activity using those roads. The same roads support other activities. The analogy helps separate infrastructure from application; unlike vehicles, network packets contain structured digital information and are forwarded under protocol rules.

## 8. How packet switching works

### 8.1 Why send data in smaller units?

A file or application message may be much larger than a single unit of network transmission. Instead of reserving an entire end-to-end path exclusively for one large transfer, packet-switched networks allow many independent transfers to share communication resources.

A **packet** is a structured unit of data carried through a network. At the IP level, a packet includes a header carrying information used by the protocol, such as the destination IP address, and a payload carrying information from higher layers. Other layers use their own units and headers. The precise distinctions between frames, IP packets, TCP segments and UDP datagrams are covered in lesson 04.

```text
Simplified packet representation (not an actual header format)
+----------------------+-----------------------+
| Protocol information | Payload               |
| e.g. destination     | Data being carried    |
+----------------------+-----------------------+
```

The sender's application and protocol stack prepare data for transmission. The mapping between an application message and packets is not fixed: one message may span many packets, and multiple application writes may be carried together. Not every packet carries application content; some convey control information.

### 8.2 Forwarding from one hop to another

A **hop** is a step along a modeled network path from one participant to the next. In IP routing, it commonly refers to progression between routers or toward a destination.

```text
Sender A ---- Router R1 ---- Router R2 ---- Receiver B
                  |
                  +--------- Other network
```

For a simple routed IP exchange:

1. The source host prepares data using the relevant protocols.
2. Its networking software determines where to send the IP packet next.
3. An intermediate router examines the destination IP address and uses forwarding information to select an outgoing path.
4. The router transmits the packet onward when possible.
5. Further routers repeat the process until the packet reaches the destination network, or delivery fails.
6. The receiving system processes the packet and passes relevant data to the appropriate higher-level software.

Routers generally make local forwarding decisions rather than requiring every packet to carry a complete list of all devices it must traverse. The detailed rules depend on the network and forwarding technology. A packet can be dropped if there is no usable path, a policy denies it, or other limits are reached. IP does not guarantee successful or ordered delivery by itself; reliability mechanisms, when required, are provided by other protocols or applications.

### 8.3 Shared links and queues

Suppose two senders share the same outgoing connection from a router. If packets arrive more quickly than the outgoing link can transmit them, they may accumulate in a queue. The router's scheduling policy determines which eligible traffic goes next. Queues are finite; congestion can cause additional delay or packet drops.

```text
Sender A packets: A1, A2, A3 ----\
                                  > [Queue] ---> Shared outgoing link
Sender B packets: B1, B2 -------/

One illustrative transmission order: A1 B1 A2 B2 A3
```

This sequence is a synthetic example, not a guarantee of fairness or a description of a particular router's scheduling algorithm. A packet-switched network does not necessarily reserve an entire path for each sender, but individual transfers can still compete for capacity.

### 8.4 Worked packet-count example

Assume an invented application message contains 3,000 bytes of useful data. For this paper exercise only, suppose each transmission unit carries at most 1,000 bytes of that data. Ignore all protocol overhead and other constraints.

```text
Message: 3,000 bytes

P1: bytes 1–1,000
P2: bytes 1,001–2,000
P3: bytes 2,001–3,000
```

Number of units = ceiling(total data bytes ÷ data bytes per unit).

For this example:

```text
3,000 bytes ÷ 1,000 bytes per unit = 3 units
3,000 bytes × 8 bits per byte = 24,000 bits of useful data
```

If the message had 3,100 bytes under the same assumptions, it would require four units: three carrying 1,000 bytes each and one carrying 100 bytes. The sum of their useful payloads is 3,100 bytes.

The 1,000-byte limit is invented, not an Ethernet limit, TCP segment size or Internet standard. Actual packet counts depend on protocol headers, segmentation, path limits, application behavior and retransmission. Total transmitted bytes can exceed application data bytes.

### 8.5 Different arrival order and missing data

Packets need not all follow different routes; many successive packets follow the same route under stable forwarding. Under some conditions, delivery can be reordered, delayed or lost. Imagine that teaching units P1 and P3 arrive but P2 has not arrived yet. The receiver cannot assume it has the full original message merely because some data arrived.

An upper-layer protocol that provides reliable, ordered delivery can detect missing data and recover when possible. Other protocols may expose missing data or leave recovery to the application. Packet switching alone does not guarantee reconstruction of the original message, and the P1/P2/P3 labels are teaching identifiers, not universal IP sequence numbers.

### 8.6 Engineering trade-offs

| Benefit | Related limitation or cost |
|---|---|
| Shared network capacity supports concurrent communication. | Contention may increase delay or loss. |
| Traffic can be forwarded through interconnected networks. | Delivery depends on usable routes and policies. |
| Smaller units allow incremental forwarding. | Headers and processing introduce overhead. |
| Alternative paths may be available in some networks. | Redundancy and successful recovery are not guaranteed. |

These trade-offs explain why later lessons study transport reliability, timeouts and network performance.

## 9. Compare a local request with a remote web request

Use one fictional household network containing a laptop, a local file server and a combined home router/access point/switch. The upstream connection reaches an ISP and a remote service. Assume the diagram represents the required paths for the two particular operations.

```text
                      LOCAL LAN
+------------------------------------------------+
|                                                |
| [Laptop] ~~ Wi-Fi ~~ [Home network device]      |
|                              |                 |
|                       [Local file server]      |
|                                                |
+------------------------------|-----------------+
                               | upstream link
                          [ISP network]
                               |
                      [Other network(s)]
                               |
                       [Remote web service]
```

### 9.1 Path A — local file request

```text
Laptop → Wi-Fi → local forwarding device → file server
Laptop ← Wi-Fi ← local forwarding device ← file server
```

The file server responds locally if its application, network configuration and permissions allow the exchange. This design does not require the upstream link.

### 9.2 Path B — remote web request

```text
Laptop → Wi-Fi → home router → ISP → other network(s) → web service
Laptop ← Wi-Fi ← home router ← ISP ← other network(s) ← web service
```

The return path is drawn symmetrically for readability; an actual Internet route may be asymmetric.

When the laptop requests a remote website by name, its software ordinarily needs to obtain destination information (possibly from a cache), establish or reuse the appropriate communication context, send the web request and process the response. HTTPS also involves secure communication and service identity verification. A proxy or intermediary can participate in the exchange. Later lessons examine each step individually; this is a high-level model, not a universal fixed sequence or a packet capture.

### 9.3 What happens if a link or service fails?

| Synthetic change | Local file request | Remote web request |
|---|---|---|
| All required paths and services work. | Can succeed. | Can succeed. |
| Laptop loses its only usable network link. | Cannot use this path. | Cannot use this path. |
| Home device's upstream link fails; local forwarding and local configuration remain usable. | Can still succeed. | Cannot use the illustrated upstream path. |
| Local file service stops; all other components are healthy. | Fails at the local service boundary. | Can still succeed. |
| Remote web service stops; all other components are healthy. | Can still succeed. | The requested service fails or becomes unavailable. |

The outcomes apply under the assumptions of this model. An alternate route, cached result, cloud-dependent local service or intermediary can change what a user experiences.

## 10. Evidence-based troubleshooting foundations

A Wi-Fi indicator or a website error is a **symptom**. An explanation of why it happened is a **hypothesis**. A verified cause requires appropriate evidence that distinguishes the hypothesis from alternatives.

Suppose the laptop is associated with Wi-Fi but a remote AI application does not respond. Possible explanations include invalid network configuration, a problem on the upstream path, name-resolution failure, access policy, service failure or an application problem. At this point, do not claim that the ISP is down or that the AI model is broken.

Use this reasoning sequence:

1. Identify the affected operation and its intended destination.
2. Identify the required communication path and service dependencies.
3. Determine what is actually known about the local link and configuration.
4. Compare evidence for a permitted local operation with evidence for a permitted remote operation.
5. Consider multiple explanations and identify the next least-invasive observation.
6. Stop if authorization or evidence is insufficient; preserve uncertainty.

| Supplied observation (synthetic) | What it supports | What it does not establish |
|---|---|---|
| Wi-Fi shows connected. | The device reports wireless association. | A valid IP configuration, remote connectivity or service health. |
| A direct local file request succeeds. | The tested local path and service operated for that request. | Every local service is working or the Internet is accessible. |
| A remote web request fails. | That particular operation did not complete as expected. | The exact failing component. |
| A different permitted remote service responds. | At least one remote application path worked at that time. | The original service, every Internet route or all protocols work. |

Useful observations to distinguish local from remote failure include the status of the local interface, whether an authorized local operation succeeds, and whether a separately authorized remote operation succeeds. The module's later lessons provide bounded diagnostic commands. For now, use only the supplied scenario cards and conceptual reasoning; do not test public hosts, change settings or scan your network.

## 11. Industry applications and engineering relevance

| Application | Network relationship | Engineering question |
|---|---|---|
| Cloud service client | A client reaches a managed service over an approved network path. | Which communication boundary failed: local access, transit or service? |
| Internal microservices | A service requests a capability from another service, possibly within one data center or across sites. | Does the dependency require wider-area connectivity, and can it fail independently? |
| Database-backed application | Backend software exchanges queries and results with a database service when deployed remotely. | Is the database reachable and authorized, and did the operation itself succeed? |
| Model-serving endpoint | An AI client sends inference inputs and receives outputs from a model-serving application. | Is the model endpoint available, or is a failure occurring before inference begins? |
| Distributed ML training | Workers may exchange model-related data or read datasets over network links. | Can communication become a bottleneck or a dependency across workers? |
| Data engineering | Data pipelines ingest information from other systems or transfer datasets between storage services and sites. | Which transfer path, policy and service constraints affect the operation? |
| DevOps and SRE | Deployment and monitoring systems communicate with services and infrastructure. | What independent observations distinguish a failed deployment from a connectivity problem? |

Not every database operation or AI inference call crosses a physical network: an embedded database or in-process model can execute locally. The architecture determines the communication boundary. This is why identifying the deployment model comes before diagnosing a network path.

For production engineering, consider dependency boundaries, least privilege, reliability, measurement and cost. This lesson establishes the vocabulary and mental model; detailed system design, authentication, capacity planning, infrastructure configuration and resilience patterns belong to later modules.

## 12. Guided practical activity — Draw and reason about a network

**Purpose:** Practise constructing a network topology, identifying communication roles and comparing local and remote dependencies.

**Tools:** Paper or an existing plain-text editor in your authorized private workspace. No real network investigation, terminal, installation, administrator access, paid service or cloud account is required. Use invented device labels only. Do not record real addresses, hostnames, credentials or household topology.

### Part A — Build a topology progressively

1. Draw two computers named A and B. Draw a communication link between them. Label endpoints, sender and receiver for a hypothetical request from A to B.
2. Replace the direct link with a shared switch connecting A, B and a fictional printer. Draw the local request path from A to the printer.
3. Add a router, an ISP network, an interconnected remote network and a fictional web service. Draw the remote request path from A to that service.
4. Mark the links shared by the two paths. Mark the parts used only by the remote path.
5. Cross out the upstream link on paper. Predict which request can still complete, assuming the local network and printer have no remote dependency.

**Expected reasoning:** The local request can remain possible through the switch; the remote request cannot use the disconnected upstream path. This is a prediction about a diagram, not a test of a real network.

### Part B — Simulate shared-link packet forwarding

Create five paper slips or text labels: A1, A2, A3, B1, B2. Imagine two senders, one shared router output and a queue that serves one unit at a time.

- Put the slips into the queue in this invented arrival order: A1, B1, A2, B2, A3.
- Remove them in order, one per round, assuming a simple first-in-first-out queue and no competing policy.
- Now imagine A2 is lost after transmission. Explain why the receiver cannot infer that all of A's data arrived and why recovery depends on the higher-level protocol.

This models shared capacity and loss, not actual router timing, packet formats or network captures.

### Part C — Interpret a failure scenario

You are given this synthetic scenario: Wi-Fi association is reported as working, the local file server returns the requested file, and a remote web request fails.

Write three distinct possible explanations for the remote failure. Identify at least two observations that could help narrow the cause (for example, local configuration or a separately authorized remote service result). State which facts are still unknown. Do not execute any tests for this exercise.

**Evidence to record in `learning-notes.md`:** Your topology, path comparison, packet simulation, prediction, reasoning and limitations. Label the fictional scenario and packet exercise **S (synthetic)**. Label your deductions about the modeled scenario **I (inferred)**, if recorded separately. Only directly seen or measured facts may be marked **O (observed)**; missing evidence is **U (unavailable)**. Drawing the diagram does not establish real network reachability.

## 13. Independent practice

Attempt these tasks without copying the guided diagrams. Check the answers only after completing them.

1. **Topology:** Draw two offices connected through a private WAN. Include one laptop, one switch and one router in each office, and a server in Office B. Mark the source and destination of a request from Office A. Explain whether a public Internet connection is inherently required by your model.
2. **Classification:** Classify a Wi-Fi radio link, an office network, an inter-city corporate network, a home broadband provider, the global network of networks and a browser-accessed website.
3. **Path comparison:** A laptop, local printer and remote web service are accessible through a combined home networking device. Draw both request paths and mark their shared link. Explain what can remain usable if the upstream connection fails.
4. **Packet arithmetic:** Under a synthetic payload limit of 600 bytes per unit, divide 2,500 bytes of application data into units. Calculate the number of units, useful bytes in the final unit and total useful bits. Ignore headers.
5. **Failure reasoning:** A remote service returns no usable response, but another permitted remote service responds. Give two plausible explanations and describe what the second observation does not prove.
6. **Architecture:** Describe a model-serving application that uses a remote database. Identify the client and server roles for both the end-user request and the database request. Explain why the model-serving application can have both roles.

### Independent practice answer guide

1. A valid path is laptop A → switch A → router A → private WAN → router B → switch B → server B. A private WAN can provide the required path without using the public Internet, if the network and service are properly configured and authorized.
2. Respectively: local wireless link technology; LAN; WAN; ISP; Internet; Web resource/application.
3. Both paths use the laptop's local link to the home device. A local direct printer request can still work if the local network and printer service are healthy and independent of remote services. The remote path cannot use the failed upstream link.
4. 2,500 = (4 × 600) + 100 bytes; five units are required and the last carries 100 useful bytes. Total useful data = 2,500 × 8 = 20,000 bits. Actual network overhead is excluded.
5. The original destination service may be unavailable or its path or policy may differ. The second success establishes that some remote communication worked; it does not establish that the original destination is reachable or healthy.
6. The end-user application is a client and the model-serving application is its server. When the model-serving application requests information from the database, it becomes a client of the database service. Roles depend on the communication being considered.

## 14. Common misconceptions and corrections

| Misconception | Correct mental model |
|---|---|
| Wi-Fi is the Internet. | Wi-Fi is a wireless local access technology. Internet connectivity requires additional functioning infrastructure and configuration. |
| A LAN needs an ISP to work. | Local services can operate without Internet access when their dependencies are local. |
| A WAN is always the Internet. | WANs can also connect private organizational networks. |
| The Web and Internet are the same. | The Web is an application system using network infrastructure; the Internet carries other protocols and applications too. |
| A connected cable proves the application works. | Physical connectivity, logical reachability and service availability are distinct. |
| All devices connected to a switch can access each other. | Configuration, logical separation, service availability and access controls may restrict communication. |
| A server must be a large physical computer. | A server is a service-providing role; software on a laptop or VM can serve requests. |
| All packets must travel by different routes. | Packets may share a route or take different paths depending on forwarding conditions. |
| Packet switching guarantees that nothing is lost. | Packets may be dropped or reordered; reliability depends on additional mechanisms. |
| One failed website means the entire Internet is down. | A specific service or communication path may fail while other paths remain functional. |
| A successful network response proves the business task succeeded. | The application result and its meaning must be checked independently. |

Record any misconception you personally held, your corrected explanation and a new example in the journal. Do not mark the misconception resolved until you can explain the correction without relying on the answer table.

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes questions

1. Define a computer network and explain why both links and protocols are needed.
2. In `A → switch → router → B`, identify the endpoints, intermediate systems and links for a request from A to B.
3. Explain physical versus logical connectivity using a different example from the lesson.
4. What distinguishes a LAN from a WAN? Can a WAN be private?
5. What is an ISP, and why is an ISP not the Internet itself?
6. Explain the distinction between the Internet and the Web. Name one non-web communication use.
7. Explain why a functioning Wi-Fi association does not prove Internet or application availability.
8. Explain how shared links and queues arise in packet switching. Does IP guarantee delivery and ordering?
9. Draw a local printer request and a remote web request. Identify what can remain usable when the upstream path fails.
10. Name two safe observations that could distinguish a local problem from a remote problem, and state why they may not identify a unique root cause.

### 15.2 Answer cues

1. Interconnected systems exchange information over communication links using compatible rules; links provide transmission while protocols provide interpretable communication.
2. A and B are the endpoints in the stated exchange; switch and router are intermediate systems; each adjacency is a modeled link.
3. A valid example distinguishes a physical transmission path from actual configured or permitted communication (such as two virtual systems communicating through software).
4. A LAN typically covers a limited local area; a WAN connects across larger areas or separated sites. A WAN may be private.
5. An ISP provides connectivity or interconnection. The Internet consists of many cooperating networks, not a single provider.
6. The Internet is network infrastructure; the Web provides interrelated resources using web technologies. Email delivery or a non-web remote database protocol is another possible use.
7. Association indicates local wireless attachment; usable configuration, upstream paths, policies and services are separate dependencies.
8. Competing traffic shares links; when incoming traffic exceeds outgoing service capacity, packets may queue or be dropped. IP alone does not guarantee delivery or order.
9. A local direct printer path can remain functional if the required LAN components, configuration and service are available without remote dependencies.
10. Examples: authorized local operation succeeds or fails; local interface/configuration status; separately authorized remote service result. These narrow possibilities but do not establish every dependency or a unique failure cause.

### 15.3 Lesson mastery gate

Use this checklist as a formative self-assessment, not the final module project acceptance rubric:

- [ ] I can define network, node, endpoint, link, interface, protocol and client/server roles.
- [ ] I can distinguish LAN, WAN, ISP, Internet, Web and Wi-Fi without relying on memorized examples.
- [ ] I can distinguish physical connectivity, logical reachability and application availability.
- [ ] I can draw an unfamiliar topology containing a LAN, router, ISP and remote service and label the communication paths.
- [ ] I can explain packet switching, shared capacity, queues and the limits of packet delivery guarantees.
- [ ] I can complete the packet-count exercise and verify the byte-to-bit conversion.
- [ ] I can identify what may remain available after an upstream failure and state the assumptions.
- [ ] I can give two relevant observations for distinguishing local from remote failure without inventing a cause.
- [ ] I have completed the guided and independent reasoning activities, labelled synthetic evidence and corrected my misunderstandings in L01.

If any item remains unclear, revisit the relevant section and answer using a new example. The goal is accurate explanation and independent reasoning, not ticking boxes after reading. No live networking test is required to pass this lesson-level conceptual gate; the module's live laboratory and project requirements remain separate.

## 16. Summary and next learning boundary

A computer network enables systems to exchange information through links and compatible protocols. A LAN supports local connectivity; a WAN connects separated networks or users. The Internet interconnects independently operated networks, while the Web is one application system using that infrastructure. Wi-Fi provides local wireless access and does not guarantee Internet reachability.

Packet switching allows communication to share links and forwarding infrastructure, with possible queues, loss and reordering. A local resource can work even if an upstream Internet path fails, provided its dependencies remain local and available. A successful or failed operation provides evidence about that operation, not proof of the state of every network component.

**Next lesson:** `02-ethernet-wifi-network-interface-and-mac-address.md` develops the local link and interface mechanisms introduced here. Detailed switching and routing, protocol encapsulation, IP addresses, DNS, sockets, HTTP, TLS and diagnostic commands remain in their scheduled lessons. Proceed after independently completing the mastery gate for lesson 01.
