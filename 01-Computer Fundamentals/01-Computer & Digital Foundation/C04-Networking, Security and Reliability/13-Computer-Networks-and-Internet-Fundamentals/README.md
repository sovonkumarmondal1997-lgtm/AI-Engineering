# 13 — Computer Networks and Internet Fundamentals

## 1. Module orientation

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| Current file | `README.md` |

**Level:** Beginner to integrated foundational networking.

**Suggested study time:** 20–30 focused hours, adjusted according to understanding and practical readiness, not a deadline.

**Central question:** How does a request travel from an application on your computer to a local or remote service and back, and how can you distinguish the causes when it fails?

This is the entry point to the module. It explains what you will learn, how to study the lessons, how to work safely, and what evidence is required for mastery. It does not replace the individual technical lessons, laboratory instructions or project assessment files.

## 2. Why this module matters

A computer can execute programs independently, but many useful applications need to communicate with other programs or computers. A browser requests a web page, a data pipeline reads from a remote database, and an AI application sends an inference request to a model-serving endpoint.

When one of those operations fails, the underlying cause may be unrelated to the application itself. A connected network interface does not prove that a remote service can be reached. A reachable service does not prove that a request is authorized or that the application's result is correct.

The engineering skill developed here is **layered, evidence-based reasoning**: identify which communication step is being attempted, observe what actually happened, and narrow the possible causes without making unsafe changes or claiming more than the evidence supports.

### A first mental model

A local request can travel between two processes through the same operating system's network stack:

```text
Client process ----> OS loopback networking ----> Local server process
               <----                        <----
                  (no physical network hop)
```

A remote request may cross multiple networks:

```text
Client application
        |
Operating system and network interface
        |
Local network / next-hop gateway
        |
Interconnected networks
        |
Remote HTTP service or intermediary
        |
Response travels back toward the client
```

These are conceptual diagrams, not measurements of a real network. The local example assumes an explicit loopback destination in the same network namespace. The remote diagram omits many details, and return traffic need not follow precisely the same route as outgoing traffic.

You will learn how naming, addressing, forwarding, transport and application protocols fit into this picture. You will also learn why a single diagnostic result does not establish every part of the path.

## 3. Learning objectives

By the end of the module, you should be able to:

1. Explain networks, LANs, WANs, the Internet and the distinction between the Internet and the Web.
2. Describe physical and logical interfaces, Ethernet, Wi-Fi, MAC addresses, switches, routers and access points.
3. Explain the responsibilities of the link, Internet, transport and application layers, including encapsulation.
4. Interpret basic IPv4 and IPv6 addresses, prefixes, private and special-purpose addresses, loopback and `localhost`.
5. Explain default gateways, routing, NAT, DHCP and DNS, without confusing their responsibilities.
6. Compare TCP and UDP; explain sockets, ports, listening services, TCP connection establishment, flow control and congestion control.
7. Interpret HTTP requests, responses and status codes, and explain the purpose of TLS, certificate validation and encryption in transit.
8. Distinguish latency, bandwidth, throughput, packet loss and timeouts; perform simple unit and transfer-rate calculations.
9. Explain the roles of firewalls, proxies and VPNs without altering their configurations.
10. Select and interpret appropriate read-only networking diagnostic tools for your operating system.
11. Trace an authorized localhost request and, where permitted, a bounded public HTTPS request; distinguish at least three failure classes.
12. Produce reproducible, privacy-safe evidence and explain what is observed, inferred, simulated or unavailable.

## 4. Prerequisites and readiness

You do not need prior network administration experience, a networking certification, programming proficiency, a paid AI API or a cloud account.

The following earlier concepts support this module. This is a practical readiness map; it does not replace the stage's actual prerequisite and study-order documents.

| Upstream module or foundation | Knowledge to bring forward |
|---|---|
| `00-Stage-0-Overview/` | Safe lab environment, private workspace, learning method and study order. |
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware, software, data, local and remote computers, client and server. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Binary and hexadecimal notation, bits, bytes and units. |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Interfaces, peripheral devices and network adapters. |
| `08-Operating-Systems-and-Process-Management/` | Processes, kernel responsibilities and resource ownership. |
| `10-Filesystems-Files-and-Data-Formats/` | Safe file handling and storing learning evidence. |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Read-only command execution and safe terminal use. |
| `12-Programs-Languages-and-Runtime-Foundations/` | Starting and stopping a program, arguments and exit status. |

Related concepts from modules 03–06 (digital logic, CPU execution, memory and storage) provide useful context, but advanced mastery of those subjects is not required for this module.

### 4.1 Before starting theory

Try answering these questions without looking up the answers:

| Readiness question | Expected understanding |
|---|---|
| What is a client and what is a server? | A client requests a service; a server provides it. These describe roles, not necessarily different physical computers. |
| What is an OS process? | An executing program instance managed by the operating system. |
| How many bits are in a byte? | Eight. |
| What is binary `1010` in decimal? | 10. |
| What is an interface? | A boundary through which components interact; a network interface connects a system to a network or provides a logical networking endpoint. |

If you cannot explain an answer, revisit the relevant upstream module before continuing. Do not merely memorize the answer.

### 4.2 Before performing command-based labs

Confirm that you can:

- Open a normal terminal without administrator privileges.
- Identify your current working directory.
- Run an existing, read-only command and recognize its output.
- Stop your own foreground process, normally with Ctrl+C in a terminal.
- Save a redacted observation in a private workspace.

If any capability is missing, use the appropriate upstream orientation, terminal or runtime material. Paper-based theory can continue while practical readiness is pending.

## 5. Original module project tree

The names and hierarchy below identify the files belonging to this module. The order in a directory listing is not necessarily the study order.

```text
13-Computer-Networks-and-Internet-Fundamentals/
├── 01-networks-lan-wan-and-internet.md
├── 02-ethernet-wifi-network-interface-and-mac-address.md
├── 03-switches-routers-and-access-points.md
├── 04-tcp-ip-layer-model-and-data-encapsulation.md
├── 05-ip-addresses-ipv4-ipv6-and-subnet-prefixes.md
├── 06-private-public-ip-addresses-loopback-and-localhost.md
├── 07-default-gateway-routing-and-nat.md
├── 08-dhcp-and-network-configuration.md
├── 09-dns-resolution-and-hostnames.md
├── 10-tcp-udp-connections-and-reliability.md
├── 11-ports-sockets-and-listening-services.md
├── 12-http-requests-responses-and-status-codes.md
├── 13-https-tls-certificates-and-encryption-in-transit.md
├── 14-latency-bandwidth-throughput-packet-loss-and-timeouts.md
├── 15-firewalls-proxies-and-vpn-awareness.md
├── 16-ipconfig-ip-ping-nslookup-dig-ss-and-curl-basics.md
├── 17-tcp-handshake-flow-control-and-congestion-control-intuition.md
├── Labs/
│   ├── 01-trace-a-localhost-and-public-test-request-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-trace-a-localhost-and-public-test-request.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

The module contains **17 theoretical lessons and 10 supporting, laboratory, project and assessment files** (27 files in total), with two nested directories. The root README, the laboratory README and the project README serve distinct purposes.

## 6. Topic sequence

Follow the theory files in their original numerical order. The following table identifies the purpose of each lesson without attempting to teach its full technical content here.

| Lesson | Topic | Main learning target |
|---:|---|---|
| 01 | Networks, LAN, WAN and Internet | Distinguish network types and trace a basic topology. |
| 02 | Ethernet, Wi-Fi, network interface and MAC address | Distinguish local link communication from network-layer addressing. |
| 03 | Switches, routers and access points | Explain different forwarding and access roles. |
| 04 | TCP/IP layer model and data encapsulation | Trace data through protocol layers and identify boundaries. |
| 05 | IP addresses, IPv4, IPv6 and subnet prefixes | Interpret address notation and calculate simple prefix membership. |
| 06 | Private/public IP addresses, loopback and localhost | Classify address scope and understand local-only communication. |
| 07 | Default gateway, routing and NAT | Explain next-hop selection and distinguish forwarding from address translation. |
| 08 | DHCP and network configuration | Understand automatic configuration and the roles of configuration fields. |
| 09 | DNS resolution and hostnames | Explain name resolution, caching and failure categories. |
| 10 | TCP, UDP, connections and reliability | Compare delivery contracts and distinguish transport from application success. |
| 11 | Ports, sockets and listening services | Interpret local endpoints and connection states. |
| 12 | HTTP requests, responses and status codes | Read a basic HTTP exchange and distinguish HTTP errors from connection failures. |
| 13 | HTTPS, TLS, certificates and encryption in transit | Understand transport protection and service identity validation. |
| 14 | Latency, bandwidth, throughput, packet loss and timeouts | Calculate rates and interpret measured delay cautiously. |
| 15 | Firewalls, proxies and VPN awareness | Identify network controls, intermediaries and trust boundaries. |
| 16 | ipconfig, ip, ping, nslookup, dig, ss and curl basics | Choose the least-invasive diagnostic tool and interpret evidence. |
| 17 | TCP handshake, flow control and congestion control intuition | Explain connection establishment and separate receiver limits from network sending constraints. |

Lesson 10 introduces TCP mechanisms; lesson 17 returns to them after the intervening lessons establish sockets, application communication and performance. This is deliberate progressive learning, not redundant coverage.

### 6.1 Recommended study and development sequence

| Phase | Files or activity |
|---|---|
| Orientation | `README.md`, then initialize `learning-notes.md`. |
| Sessions 1–3 | Lessons 01–04: network model and layers. |
| Sessions 4–6 | Lessons 05–09: addressing, routing, configuration and naming. |
| Sessions 7–9 | Lessons 10–13: transport, sockets, HTTP and TLS. |
| Sessions 10–12 | Lessons 14–17: performance, controls, tools and TCP mechanisms. |
| Practical preparation | `Labs/README.md`, `Projects/README.md`, and `Projects/project-acceptance-criteria.md`; review these before the formal activities. |
| Sessions 13–15 | Guided laboratory, independent laboratory, final project, `practice-questions.md`, and `module-review-and-mastery-check.md`, in that order. |

The project README and acceptance criteria are preparation documents; reading them before the labs does not mean starting the project before the labs. Update learning notes throughout. Each file is developed separately; do not move on to an unavailable file by inventing its contents.

### 6.2 How to study each lesson

Use this repeatable cycle:

```text
Readiness → Predict → Learn → Explain → Apply
     ↑                                  |
     └── Remediate ← Verify ← Practise ─┘
```

1. Identify the prerequisite and lesson objective.
2. Predict the outcome of a small scenario before reading the explanation.
3. Learn definitions, mechanisms and relationships.
4. Explain the concept in your own words and draw a diagram or work through an example.
5. Complete the applicable guided activity within its safety limits.
6. Solve an independent problem without copying the worked solution.
7. Check the answer, record a misconception and correct it.
8. Continue only when you can explain both the mechanism and its limitations.

## 7. Practical environment and safety

Use an authorized personal or training workstation, a private writable workspace, and already installed tools. Windows, Linux and macOS are acceptable. Tool names, flags and output formats vary across operating systems and versions; use the applicable laboratory instructions rather than copying another platform's command.

| Item | Requirement |
|---|---|
| Local workspace | A new private folder for synthetic fixtures and a separate notes area. |
| Terminal | Existing PowerShell, Linux shell or macOS Terminal, as applicable. |
| Local server | An existing trusted Python 3 interpreter may be used for the temporary fixture, or an authorized mentor-provided equivalent. No Python coding is required. |
| HTTP client | Existing curl (`curl.exe` where appropriate on Windows); an existing browser is a conditional alternative for limited status observations. |
| Public network | Only if authorized; the public exercise uses the documentation domain `example.com`. |
| Privileges and cost | No administrator privileges, purchases, paid resources or new installations. |

### 7.1 Non-negotiable boundaries

- Do not scan ports, probe IP ranges, investigate third-party systems, capture traffic, conduct load tests or access router administration pages.
- Do not alter DNS, DHCP, routes, network adapters, firewalls, proxies, VPNs or certificate trust. Never bypass TLS verification or mandatory egress policy.
- Bind the temporary local fixture only to explicit IPv4 loopback (`127.0.0.1`) using an available permitted high port. Never expose it via wildcard addresses, LAN interfaces or tunnels.
- Serve only a new empty fixture folder containing a synthetic file; never serve personal files, repositories, credentials or symlinks. The temporary server is not a production service.
- Verify the listening address before sending requests. Stop only your own process and confirm cleanup. Do not kill unrelated processes or change firewall settings to make a test pass.
- For the public exercise, use only the approved configured resolver and a single small ordinary HTTPS GET in the guided run, with normal verification and bounded time/size as specified in the lab. Do not follow arbitrary redirects, repeatedly retry or send credentials. The independent lab reuses evidence unless a fresh run is separately authorized.
- If public traffic is prohibited, the endpoint is unavailable, or the necessary tool is missing, record the actual limitation. Use the provided synthetic scenario for reasoning; never call it a live observation.

The public documentation site is a best-effort example, not a benchmark target or guaranteed service. Do not design a system that depends on it.

### 7.2 Evidence and privacy

Classify every important observation:

| Label | Meaning | Example |
|---|---|---|
| O — Observed | Directly recorded in your authorized environment. | A listener listing for your own fixture. |
| I — Inferred | Reasoned from observations and the protocol model. | A plausible cause of a failed connection. |
| S — Synthetic | Created solely to illustrate or practise. | A hypothetical DNS timing worksheet. |
| U — Unavailable | Not obtained or not applicable in the current environment. | Public request blocked by policy. |

Record date/timezone, OS, relevant tool version, command or activity, expected result, actual result, exit code where applicable, evidence class, interpretation and next safe step. Keep notes private. Redact actual assigned public/private addresses (except explicit loopback and synthetic examples), MAC addresses, hostnames, internal domains, user paths, credentials, cookie/header values and unrelated process details before sharing. Do not publish full diagnostic dumps or screenshots of unrelated information.

## 8. An introductory reasoning exercise

**No network activity is required.** Consider the following synthetic scenario: an AI application cannot return an answer from its remote API.

| Observation | What you can reasonably conclude |
|---|---|
| Wi-Fi reports connected | A wireless association exists; Internet reachability still needs separate evidence. |
| The configured resolver returns an IP address | A name lookup returned an address; the service may still be unreachable. |
| A client cannot establish a connection | A transport or path problem is possible; it does not establish a unique root cause. |
| A certificate identity check fails | Stop and investigate trust or identity; do not disable verification. |
| The client receives HTTP 404 | An HTTP component responded; this is not proof that the origin server was reached or that the desired resource exists. |
| The client receives HTTP 200 | An HTTP success response was received; application output still needs validation. |

For each row, explain what remains unknown. A later lesson will teach the relevant mechanism and diagnostic method.

### A simple measurement preview

Suppose a synthetic transfer contains 10 MB (decimal) of useful data and takes 2 seconds.

```text
Average useful-data rate = 10 MB / 2 s = 5 MB/s
                         = 40 Mbit/s
```

Because one byte contains eight bits, multiply the byte rate by eight to express the corresponding bit rate. This is an illustrative average useful-data rate, not a measured link capacity. Protocol overhead and timing boundaries matter. Lesson 14 develops these distinctions.

## 9. Laboratory and project deliverables

The guided laboratory introduces a temporary loopback service, its listening endpoint, a successful request, a missing-resource response, a stopped-listener failure and a conditional public DNS/HTTPS investigation. The independent laboratory repeats the local reasoning with a different fixture and predictions; reused public evidence must be identified as reused.

The final project is a **network request investigation dossier**, not a production network deployment. It should contain:

- Scope and authorization, environment and topology diagrams.
- Address/prefix reasoning and a redacted command/result table.
- Local success, HTTP error and stopped-listener evidence.
- Public DNS/HTTPS evidence or an explicit pending reason.
- Rate calculations, timing interpretation and at least three distinct failure interpretations.
- Safety, privacy, cleanup, limitations and self-assessment.

The project acceptance file will define the detailed rubric based on the roadmap. Do not treat expected results as already observed.

## 10. Completion and mastery

Use `practice-questions.md` for formative assessment and `module-review-and-mastery-check.md` for the final assessment.

The roadmap's proposed project and module assessment target is **85/100**, with mandatory gates irrespective of score. This is the learning target for the companion roadmap, not an independently supplied official acceptance contract. Numerical scores cannot override safety failures or missing required practical evidence.

Before marking the module complete, confirm that you can:

- [ ] Explain all 17 lesson outcomes independently.
- [ ] Draw and explain local and remote request paths and protocol boundaries.
- [ ] Classify addresses and solve basic prefix and rate problems correctly.
- [ ] Distinguish DNS, transport, TLS and HTTP failure evidence.
- [ ] Explain TCP handshake, receiver flow control and congestion control.
- [ ] Complete authorized local testing and verify cleanup.
- [ ] Complete independent practice and produce the project dossier.
- [ ] Provide an authorized live public DNS/HTTPS attempt for full practical verification, or leave that requirement pending. A genuine, correctly interpreted external failure can satisfy the diagnostic objective; an unattempted test cannot be called live evidence.
- [ ] Pass safety and privacy gates and correct critical misunderstandings.

If a gate is unmet, revisit the relevant lesson or upstream prerequisite, then solve a new example or safely repeat the relevant exercise. Do not repeat public requests merely to force a desired outcome. A synthetic-only checkpoint demonstrates reasoning, not live execution. Completion requires the mandatory gates and sufficient assessment evidence; reading this README alone does not establish mastery.

## 11. Curriculum boundaries and handoff

This module builds foundations for `14-Computer-Security-Privacy-and-Reliability/`, `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`, `17-System-Performance-Measurement-and-Troubleshooting/` and the integrated assessment. It also prepares you for the networking and remote-server-management portion of `02-Linux_Fundamentals/`.

Later disciplines apply these ideas to Python API clients, database connectivity and data pipelines, DevOps infrastructure, ML model serving, backend/distributed systems, full-stack AI applications and enterprise cloud services.

Do not expand this module into network administration, detailed routing protocols, VLAN configuration, packet capture, SSH key setup, traffic shaping, penetration testing, TLS cryptographic mathematics, production server configuration or distributed systems implementation. Those topics require later prerequisites and dedicated safety boundaries.

## 12. Your next step

Initialize the learning journal in `learning-notes.md`, complete the theory readiness check and record any prerequisites that need revisiting. Then study `01-networks-lan-wan-and-internet.md` as the first theoretical lesson when its educational content is available.

Keep this README as the module's orientation and navigation reference throughout your study.
