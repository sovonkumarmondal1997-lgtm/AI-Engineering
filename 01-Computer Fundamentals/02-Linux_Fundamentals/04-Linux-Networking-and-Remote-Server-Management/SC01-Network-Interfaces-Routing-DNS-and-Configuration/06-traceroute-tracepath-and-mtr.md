# Traceroute, Tracepath and MTR — Linux Network-Path Diagnostics

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC01-Network-Interfaces-Routing-DNS-and-Configuration/`  
**Lesson:** 06; scheduled file 06/57  
**Audience:** Beginner progressing toward independent Linux engineering

## 1. Purpose, prerequisites and learning outcomes

Imagine that your engineering workstation can resolve the address of a remote model-serving machine, but requests sometimes time out. You have checked the local interface and the kernel's chosen route. You now want to know whether the network returns useful evidence from intermediate routers. Which device responded? At what hop limit? How long did the response take? Does a missing response demonstrate that forwarding stopped?

A **network-path diagnostic** is an active experiment that sends specially constructed packets and interprets the responses. It is not a complete topology discovery system. Traceroute, tracepath and MTR are related but distinct tools. They help form hypotheses about a network path. They do not independently establish that a service is healthy, that a router is faulty, or that every packet follows the displayed sequence.

### 1.1 Admission checkpoint

Before starting, independently explain:

- [Interfaces, addressing and subnetting](01-network-interfaces-ip-addresses-subnets-and-loopback.md): loopback, local versus remote addresses, prefixes, IPv4 and IPv6.
- [Linux interface and route inspection](02-ip-addr-link-route-and-neighbor.md): administrative and operational state, MTU, next-hop neighbor state, read-only `ip` commands.
- [Hostname resolution](03-hostname-hosts-resolv-conf-and-nss-resolution.md): system lookup, multiple addresses, and why a name need not identify a single server.
- [Ping and ICMP](04-ping-and-icmp-connectivity-limitations.md): Echo Request/Reply, RTT, loss percentage, bounded execution, permission errors, and the limits of successful ping.
- [Routing diagnosis](05-ip-route-get-default-gateway-and-routing-diagnosis.md): local versus connected routes, route lookup, source selection, gateway, and policy-routing awareness.

Reuse the Stage 1 laboratory admission guide, command-reference register and safe-execution policy. Verify the current shell, account, network namespace, authorized endpoint, available tools and resource limits. If a prerequisite is missing, revisit the owning lesson; do not assume practical mastery from reading. No cloud account, paid API, GPU, public server or advanced programming is required.

### 1.2 What you will be able to do

After studying the mechanism, practising under approved conditions and independently passing the mastery checks, you should be able to explain TTL and Hop Limit; predict where a probe can expire; distinguish ICMP, UDP and TCP probes; select a suitable diagnostic utility; interpret hop addresses, RTTs, missing replies, and repeated observations; explain ECMP and asymmetric paths; reason about PMTU; bound diagnostic traffic; and build a privacy-preserving evidence record. You should be able to defend your conclusion without confusing a hypothesis with proof.

Suggested active learning time: 2–3 hours including conceptual work and local practice. This is an estimate; prerequisite remediation and instructor-arranged routed exercises may take longer. Follow the rhythm: concept → predict → inspect help → execute bounded test → interpret → independent variation → record evidence.

## 2. From route decision to observed path

Lesson 05 answered a local question: where would this kernel send a packet? `ip route get` resolves a route without sending the hypothetical packet. Each forwarding router then makes its own decision using its configuration and packet attributes. The originating host does not possess the entire network's routing tables.

Consider this **illustrative topology**, not a discovered network. Addresses are from documentation ranges; never use them as live probe targets merely because they appear here.

```text
 Client C       Router R1       Router R2       Server S
 192.0.2.10 --- 192.0.2.1 ----- 198.51.100.1 --- 203.0.113.20
                forward          forward        destination

 C chooses a first hop; R1 and R2 choose their own next hops.
 A response may travel back through entirely different routers.
```

The intermediate addresses shown are illustrative response-interface addresses, not complete router interface inventories. The first response might come from a different address on the first router than the gateway address observed locally. Some hops are virtual functions, and some forwarding devices do not decrement the IP hop budget (e.g., ordinary Layer 2 switches). Tunnels and overlays can hide or reveal portions of a path. A hop line is not a device inventory, physical cable map, geographic position or contractual network boundary.

Three different tests answer three different questions:

| Test | Primary question | Does not prove |
|---|---|---|
| `ip route get` | What local route would be selected? | A packet was delivered |
| `ping` | Did an Echo exchange receive a response under these conditions? | An application is available |
| Path probe | Which responses arrived for probes with chosen hop limits? | Full topology or exact application path |

The transport and application tests later in this module answer more specific questions. Do not substitute repeated path traces for them.

## 3. IPv4 TTL, IPv6 Hop Limit and ICMP errors

### 3.1 Why a hop budget exists

A network can temporarily contain a forwarding loop. If a router forwarded a looping packet forever, it could consume link capacity and processing resources indefinitely. IPv4 has an 8-bit Time to Live (TTL) field. Although the original specification described lifetime in time units, ordinary IPv4 forwarding reduces it by at least one per router, so it behaves mainly as a hop-count limit. IPv6 has an explicitly named 8-bit Hop Limit field, decremented by forwarding nodes. Both have values representable from 0 to 255.

A forwarding router normally discards a packet whose budget expires instead of forwarding it onward. For the unicast teaching case it normally returns the appropriate ICMP Time Exceeded message, subject to protocol exceptions and local policy. Receiving a packet as its intended destination is not the same as forwarding it. An ordinary destination may accept a packet with a remaining hop budget of one. The sender sets the initial budget; a router does not reset it for each packet as it forwards.

### 3.2 Step-by-step mechanism

A tracing utility makes multiple observations by deliberately sending probes with different initial budgets. Each probe is a separate packet, not the original packet being retrieved and resent. Assume both routers decrement by exactly one, the forward path stays constant and every required reply arrives.

```text
Probe A: initial TTL=1
 C --1--> R1 [decrement to 0; discard]
 C <----- ICMP Time Exceeded from R1

Probe B: initial TTL=2
 C --2--> R1 --1--> R2 [decrement to 0; discard]
 C <--------------- ICMP Time Exceeded from R2

Probe C: initial TTL=3
 C --3--> R1 --2--> R2 --1--> S [receive locally]
 C <------------------------- destination-specific response
```

The utility matches a reply to the original probe and records the elapsed time. It can then display the responder under the budget used for that probe. Programs may pipeline multiple probes rather than waiting for each to finish; the diagram explains the mechanism, not a promise about send order.

Worked reasoning: two routers between client and server means that an initial TTL of 2 expires at the second router under the stated assumptions. An initial TTL of 3 can reach the destination with TTL 1. If three forwarding routers are present, the minimum initial budget in the same simplified model is 4. These are theoretical results, not measured hops.

### 3.3 Important ICMP messages

| Event | IPv4 ICMP type/code | IPv6 ICMP type/code |
|---|---|---|
| Hop budget exceeded in transit | 11/0 | 3/0 |
| UDP destination port unreachable | 3/3 | 1/4 |
| Packet too large for outgoing path | 3/4 (fragmentation needed, DF set) | 2/0 (Packet Too Big) |
| Echo Request | 8/0 | 128/0 |
| Echo Reply | 0/0 | 129/0 |

Time Exceeded also has a different code for fragment reassembly timeout; do not confuse that case with an exhausted hop limit. An ICMP error generally includes information from the packet that caused it so the originating stack/tool can associate the response with the relevant transmission. The error message is itself a separately routed IP packet. It has its own hop budget. It can be lost, filtered or delayed independently of the forward probe.

A router's generated error is not the same thing as forwarding ordinary traffic. For instance, it may limit the rate of locally generated diagnostic replies to protect its control plane. It may continue forwarding packets even if it generates no reply to an expired probe.

## 4. Probe methods: UDP, ICMP and TCP

Do not confuse the **probe protocol** with the **response protocol**. A UDP probe that expires at a router normally produces an ICMP error; the probe does not become an ICMP Echo Request.

| Method | Probe sent | Intermediate expiry response | Typical destination response |
|---|---|---|---|
| Traditional UDP traceroute | UDP datagram, usually to increasing high destination ports | ICMP Time Exceeded | ICMP Port Unreachable if the port is closed |
| ICMP traceroute | ICMP Echo Request | ICMP Time Exceeded | Echo Reply |
| TCP traceroute | TCP SYN to a specified port | ICMP Time Exceeded | SYN-ACK for an accepting TCP endpoint, or RST for a closed/rejected endpoint in ordinary cases |

These are typical protocol outcomes, not guaranteed responses. Firewalls, packet filtering, NAT, service state and tool implementation can alter the result. For traditional UDP, the method ordinarily assumes that the final destination will reject the unused destination port. A listening UDP application may consume a probe without responding, so a destination response can be absent. Do not send probes to a port that belongs to an unrelated application. A TCP SYN response concerns a transport endpoint; the Linux traceroute TCP method uses a half-open technique, not a complete HTTP or SSH exchange. A RST may be generated by a middlebox. A SYN-ACK does not authenticate a server or validate application functionality.

Linux traceroute normally uses the traditional UDP method by default; `-I` selects ICMP Echo and `-T` selects TCP SYN on the full Linux implementation. Other traceroute variants may default to ICMP or have different option names. MTR uses ICMP Echo by default in the common Linux implementation, with UDP/TCP alternatives. Linux iputils tracepath uses UDP. Check actual installed manuals, not the tool's name alone.

Different probe methods can encounter different permitted paths, filters, traffic classifications and ECMP choices. Choosing a method is a diagnostic decision within the authorized scope, never a technique for circumventing a network policy. Compare only explicitly approved traffic types and ports; no external probes, range scans or source-route tricks. If the only authorized method fails, stop and escalate or use supplied observations.

### 4.1 Linux internal mechanism awareness

The application requests sockets from the kernel; the kernel selects route, source address and egress interface, builds/transmits the packet, and processes matching errors. Linux supports asynchronous error queues on suitable sockets, allowing tools such as tracepath to retrieve network errors and associated information. Some traceroute methods require raw sockets or capabilities; traditional UDP implementations can use ordinary UDP sockets and kernel error reporting. MTR may rely on a separate packet helper with specific privileges. The installed binary, kernel configuration, namespace, capability sets and sandbox policy jointly determine whether execution is allowed.

Do not infer that every tool needs root or that running as root necessarily makes a restricted environment suitable. Never add capabilities, setuid bits or change container privilege solely to make a lesson work. A permission failure before any response is a local execution constraint, not a measurement of the path.

## 5. Round-trip time and missing responses

### 5.1 Interpreting RTT

A hop's displayed RTT is the elapsed time between sending a particular probe and receiving its associated response, as measured by the originating tool. It includes the outward probe journey, response generation, return journey, and local measurement overhead. It is not the one-way delay from the sender to the router, nor necessarily the delay experienced by forwarded application data.

Illustrative calculation: a probe takes 5 ms outward, 2 ms to generate the response and 7 ms back. Ignoring other overhead, the RTT is `5 + 2 + 7 = 14 ms`. Halving it would give 7 ms, not the actual 5 ms outbound delay. A synchronized measurement at both endpoints is needed for meaningful one-way-delay evidence.

Three replies from a hop take 8, 10 and 12 ms. The sample mean is `(8 + 10 + 12)/3 = 10 ms`. The minimum is 8 ms, maximum 12 ms, range 4 ms. For these three values the population standard deviation is `sqrt((4 + 0 + 4)/3) ≈ 1.633 ms`. Specify the estimator before comparing standard deviations; implementations may use different calculation and rounding conventions. A missing reply is not a 0 ms RTT. Compute the mean over received replies, and report the missing-response count separately.

The RTT of hop 2 minus the RTT of hop 1 is **not** a reliable measurement of the link between them. These are separate probes with potentially different return paths and processing delays. If hop 1 reports 25 ms and hop 2 reports 9 ms, the difference is −16 ms; no physical link has negative travel time. This illustrates why subtraction cannot identify a slow link by itself.

### 5.2 Stars and error annotations

In conventional traceroute output, an asterisk represents a probe for which no qualifying response was received before the tool's wait condition expired. It is not a confirmed discarded application packet. It does not necessarily mean a router is powered off. Causes include missing/filtered probe traffic, rate limiting, lost or filtered replies, an unresponsive destination, delay beyond the timeout and incomplete visibility. A router may even send a response the tool cannot match.

Some traceroute variants annotate replies with markers such as `!H` (host unreachable), `!N` (network unreachable), `!X` (administratively prohibited), or `!F` (fragmentation needed). Read the local manual for exact method, family and marker semantics. An explicit unreachable response is stronger evidence that a responder reported a problem than a mere star, but it does not establish the underlying cause, administrative owner or persistence of that problem. Check whether the response was from the destination, a router or a middlebox.

### 5.3 Illustrative traces — study before running commands

All outputs in this section are invented teaching fixtures; documentation-range addresses are labels, not live targets.

**A — missing intermediate response with final response**

```text
1  192.0.2.1       1.2 ms
2  *
3  203.0.113.20   12.4 ms
```

Observation: no matching reply at budget 2; the endpoint responded to a probe with budget 3. In a stable single-path topology, that is consistent with R2 forwarding traffic without replying to the expired probe. Other explanations include multipath or return-path differences. It is not valid to conclude that all packets are lost at hop 2. The final response is evidence of that diagnostic exchange only.

**B — missing final response**

```text
1  192.0.2.1       0.9 ms
2  198.51.100.1    5.0 ms
3  *
4  *
```

Observation: replies from early budgets, then no qualifying response. The destination was not observed within the chosen budget and time. Hypotheses: a filtered destination method, a longer path than allowed, forwarding or return-path problems, or a nonresponsive host. Check the intended destination and family, local route and approved endpoint/service tests. Do not assert that hop 2 is the root cause.

**C — apparently slow intermediate hop**

```text
1  192.0.2.1       2.0 ms
2  198.51.100.1   70.0 ms
3  203.0.113.20    8.0 ms
```

The second responder returned slowly; the final responder did not show that delay in this sample. Router response generation or reply path may differ. If the final endpoint consistently shows increased RTT as well, investigate the complete path and endpoint evidence; one trace is not enough to prove congestion.

## 6. Route changes, multipath and asymmetry

### 6.1 Equal-cost multipath (ECMP)

Multiple equally eligible next hops can be used to distribute traffic. A common implementation hashes fields identifying a flow, such as source/destination addresses, protocol and transport ports. The exact key and algorithm vary. Traditional UDP traceroute usually increments its destination port across probes, so successive probes can hash differently. Other methods can also vary packet fields. A trace can therefore combine observations from several forward paths into a sequence that no individual packet traversed.

```text
                      Router A ---- Router C
                     /                      \
Client ---- Router 1                         Server
                     \                      /
                      Router B ---- Router D
```

If a low-budget probe follows A, and a higher-budget probe follows D, listing A and D consecutively does not prove they are directly connected. Multiple addresses on the same hop line may mean varying paths or response interfaces; one address does not prove that only one path exists. A changed routing table during measurement also changes observations. Advanced flow-consistent probing, routing-protocol analysis and network tomography belong to later network engineering; do not attempt them here.

### 6.2 Asymmetric return paths

Forward and return routes are selected independently. For example, C → A → S may have replies S → B → C. The RTT includes both directions; the displayed hop responders do not enumerate the return path. Tracepath may report an inferred return hop count with `asymm` or `back`; it can be wrong because the initial return TTL is unknown, inferred or affected by tunnels. A trace run from the authorized server toward the client can provide a different forward-direction observation; it does not retroactively establish the precise return path of the first probe.

### 6.3 Diagnostic comparison discipline

Record source environment, namespace, destination IP, address family, method, port policy, packet length, time and bounds. Compare runs under like conditions. Do not compare a container's IPv4 UDP trace to a host's IPv6 TCP trace as if they measure the same route. A route that changes between runs may be normal load balancing. Collect independent endpoint telemetry before declaring a routing incident. Avoid repeating traces simply because output is surprising.

## 7. Path MTU fundamentals

The interface Maximum Transmission Unit (MTU) describes the largest network-layer packet that can normally be transmitted on that link without link-specific constraints requiring a smaller unit. The **Path MTU (PMTU)** is the limiting IP packet size across the path under the relevant conditions. An interface MTU is not necessarily the PMTU. Different directions or ECMP branches can have different limits; encapsulation adds overhead and can reduce the usable inner packet size.

```text
Client          Router 1           Router 2         Server
       MTU 1500          MTU 1400           MTU 1500
       ----------        ----------         ----------

Simplified forward-path limit = min(1500, 1400, 1500) = 1400 bytes
```

If an IPv4 packet is too large and fragmentation is prohibited with DF, the router normally discards it and returns ICMP Destination Unreachable / Fragmentation Needed. If fragmentation is allowed, IPv4 may fragment subject to implementation and policy. IPv6 routers do not fragment forwarded packets; they normally send ICMPv6 Packet Too Big when a forwarded packet exceeds the outgoing link MTU. The source can adjust packet size, or in appropriate cases perform source fragmentation. PMTU discovery uses feedback to adapt packet size; filtering important error messages may prevent adaptation and lead to stalls. Packetization-layer PMTU discovery is another approach, deferred here.

Worked examples for a simple 1400-byte path MTU, assuming no IP options, extension headers, tunnel overhead or additional TCP options:

| Packet kind | Headers subtracted | Max data in simplified packet |
|---|---|---:|
| IPv4 UDP | 20 + 8 bytes | 1372 bytes |
| IPv6 UDP | 40 + 8 bytes | 1352 bytes |
| IPv4 TCP | 20 + 20 bytes | 1360 bytes |
| IPv6 TCP | 40 + 20 bytes | 1340 bytes |

These are theoretical upper bounds under explicit assumptions. They are not measured TCP MSS, an application payload guarantee, or advice to change your NIC configuration. TCP segment sizing depends on further protocol details; application data can be divided among packets.

A simplified tunnel with exactly 60 bytes of additional IP-level overhead over an outer PMTU of 1500 bytes would leave 1440 bytes for the encapsulated inner IP packet. Actual encapsulation overhead depends on the tunnel and options. If tiny requests work but larger transfers stall, PMTU is one hypothesis; also consider server limits, congestion, storage, application timeouts and TLS behavior. A tracepath result alone is not proof of PMTU black-holing. Never lower the primary interface MTU, disable PMTU discovery or modify firewalls to force a test in this lesson.

## 8. Using Linux traceroute

### 8.1 Syntax and common options

For the full Linux traceroute implementation (not BusyBox or BSD variants), the general form is `traceroute [options] destination [packet_length]`. Use a single explicit numeric destination inside your authorized lab. The optional length describes a probe packet length, subject to implementation minimums; omit it here. The following options are useful:

| Option | Meaning | Operational considerations |
|---|---|---|
| `-4`, `-6` | Force IPv4 or IPv6 | Explicit family removes ambiguity |
| `-n` | Display numeric hop addresses | Avoids reverse name lookups; does not prevent initial name lookup if a hostname is supplied |
| `-m N` | Maximum hop budget to probe | Not a guarantee of N routers; stop early when destination response recognized |
| `-f N` | First hop budget | Start at 1 for comparable baseline |
| `-q N` | Probe queries per hop | More observations mean more traffic |
| `-N N` | Concurrent probe limit | Use 1 in the basic lab |
| `-w SECONDS` | Maximum per-probe wait (with implementation-specific adaptive logic) | Not a whole-process deadline |
| `-I` | ICMP Echo method | May require socket privileges |
| `-T` | TCP SYN method | May require raw socket privileges; must have explicit port authorization |
| `-p PORT` | Destination port for TCP; initial port for traditional UDP; sequence for ICMP | Meaning depends on method |
| `-V`, `--help` | Version or usage | Confirm local implementation |

Example for an isolated authorized loopback lab: `timeout -k 1s 8s traceroute -4 -n -m 3 -q 1 -N 1 -w 1 127.0.0.1`. This uses default UDP probes, at most three hop budgets and one probe per budget under ordinary operation, with one outstanding probe at a time. Confirm the default UDP destination port range (typically starting near 33434) is unused by other applications in the lab; approve the actual ports according to local help. A traceroute may stop earlier. It can send and receive control traffic, and neighbor resolution can add traffic in a private routed lab. This is a bound on scheduled diagnostic probes, not all packets on the wire. `timeout` is a separate process guard, not a precise real-time guarantee.

Loopback normally produces a single destination response without an intermediate forwarding router. A successful loopback trace is useful for learning syntax but not evidence of private gateway reachability or external connectivity. IPv6 loopback is `::1` if enabled. A loopback namespace can still contain other applications; perform tests only in an admitted isolated lab.

### 8.2 Exit statuses and output

Record the exit status immediately, then inspect output. Do not assume that exit 0 means the destination replied: tool completion and application connectivity are different outcomes. Nonzero can indicate invalid arguments, permissions or another local execution error; exact status conventions depend on the installed implementation. GNU `timeout` generally returns 124 when its deadline triggers (without preserve-status), 125 if timeout itself fails, 126/127 for invocation failures, and 137 when KILL termination occurs, with possible ambiguity. Otherwise it propagates the command status. Check whether the command reached the destination or only printed intermediate responders. If stdout/stderr is saved, ensure the private workspace is fresh and review only sanitized evidence.

## 9. Using iputils tracepath

Tracepath is useful for a low-privilege UDP path observation with PMTU information. It uses kernel feedback, including socket error queues, and ordinarily needs no superuser privileges. It still requires permission to create and send through UDP sockets. Its traditional IPv4 probing can vary UDP ports to track responses, so the same multipath caveats apply. It can attempt large initial probes: the Debian trixie iputils documentation describes default initial lengths of 65535 for IPv4 and 128000 for IPv6. Do not copy those defaults into a bounded novice exercise. Specify a small initial length and use an isolated authorized endpoint. This conservative choice may miss larger-packet PMTU changes; it is not a full PMTU discovery experiment.

| Option | Role |
|---|---|
| `-4`, `-6` | Explicit family |
| `-n` | Numeric output; use numeric destination as well |
| `-m 4` | Limit hop budget to four |
| `-l 1200` | Set initial packet length to 1200 bytes in this implementation |
| `-p PORT` | Initial UDP destination port; not necessarily a fixed port for all probes |
| `-V` | Version |

Example: `timeout -k 1s 8s tracepath -4 -n -m 4 -l 1200 127.0.0.1` in a lab whose relevant destination ports are authorized and unused. Tracepath has no equivalent to traceroute's `-q 1` in this interface; it can retry and change lengths as it processes errors. Hop budget and external time limit are not an exact packet-count cap. If the laboratory requires an exact count/byte cap that cannot be established for the installed version, skip live tracepath and interpret a supplied sample. Do not run a loop around it.

Illustrative output (invented format example; real versions vary):

```text
 1?: [LOCALHOST]                      pmtu 1500
 1:  192.0.2.1                           1.000ms
 2:  198.51.100.1                        4.000ms pmtu 1400
 3:  203.0.113.20                         8.000ms reached
     Resume: pmtu 1400 hops 3 back 3
```

This conceptual example illustrates a PMTU reduction, not the expected result of the small loopback command above. `pmtu` is the estimate learned during probing, `reached` indicates a recognized terminal response, and `hops` and `back` are inferred counts. A `?` can denote an uncertain hop number; `asymm` is an inferred return-path discrepancy. Local error reporting may appear as `[LOCALHOST]`. PMTU may reflect cached information, and a path without a usable feedback response may not reveal its true bottleneck. Treat the reported values as observations tied to that run, not configuration authority.

## 10. Using MTR — repeated path observations

MTR combines a path-oriented probe mechanism with repeated sampling. Unlike a single traceroute run, its report can summarize reply counts and timing distribution at each displayed hop. Interactive mode can run indefinitely; do not use it in the novice lab. The common Linux MTR uses ICMP Echo by default. The packet helper may need privileges not available in containers. The Debian `mtr-tiny` package is the text-oriented alternative to GUI-capable builds; executable name remains `mtr`.

| Option | Role |
|---|---|
| `-4`, `-6` | Explicit address family |
| `-n` | Numeric output |
| `-r` | Finite report mode with cycle count |
| `-c 3` | Three report cycles |
| `-m 3` | Limit maximum TTL |
| `-i 1` | One-second interval setting |
| `-G 1` | Grace period for final responses in supporting versions |
| `-s 64` | Requested size includes IP and ICMP headers for ICMP mode; ignored by TCP mode |
| `--udp`, `--tcp` | Alternate probe methods; authorization still required |
| `-P PORT` | Transport destination port for appropriate method; consult installed manual |
| `--version` | Version |

The bounded example is `env -u MTR_OPTIONS -u MTR_PACKET timeout -k 1s 12s mtr -4 -n -r -c 3 -m 3 -i 1 -G 1 -s 64 127.0.0.1`. A nominal three cycles over three budgets gives up to nine scheduled hop observations in a simplified model; discovery, grace periods and implementation behavior make this an estimate, not a guarantee of exact packet count. Report cycles are not a strict wall-clock limit. If a policy requires tighter guarantees, use a supplied fixture. Do not increase rates, cycle counts or concurrent runs to force a result. Use one authorized target at a time. Do not invoke IP/AS enrichment options that may cause external lookups. GNU `env -u` removes the two MTR-specific inherited variables for this invocation only: `MTR_OPTIONS` can supply extra flags and `MTR_PACKET` can select a different helper. Use a trusted PATH and verify the installed helper; clearing variables does not create a sandbox or grant permissions.

### 10.1 Reading an MTR report

The usual columns include Loss%, Snt, Last, Avg, Best, Wrst and StDev. `Loss%` is the fraction of sent probes without qualifying replies under the tool's accounting; `Snt` is sent probe count for that hop; `Last`, `Avg`, `Best` and `Wrst` are RTT statistics in milliseconds; `StDev` describes dispersion of recorded RTTs. Missing replies are not included as zero-latency observations. Do not assume all displayed hops have equal sample counts; compare actual counts and implementation behavior.

Illustrative report A (synthetic 10-probe-per-hop example for reasoning only, not the live practice cap):

| Hop | Snt | Received | Loss% | Last ms | Avg ms | Best ms | Wrst ms |
|---|---:|---:|---:|---:|---:|---:|---:|
| R1 | 10 | 10 | 0 | 2 | 2 | 1 | 3 |
| R2 | 10 | 3 | 70 | 10 | 10 | 8 | 12 |
| S | 10 | 10 | 0 | 8 | 8 | 7 | 9 |

R2 missing-response percentage = `(10 - 3)/10 × 100 = 70%`. Final destination missing-response percentage = 0%. It is incorrect to say that the network drops 70% of all application traffic at R2. In a stable path, R2 may selectively respond to expired probes while forwarding others. With multipath, observations may not even represent identical branches. The endpoint's diagnostic probes all received replies; an actual application health check remains necessary.

Illustrative report B: R1: 0% (10/10 received), R2: 30% (7/10 received), S: 30% (7/10 received). A persistent loss pattern beginning near R2 and also observed at the endpoint raises a forwarding-path hypothesis. It is not proof of the failed router or link: the returns may share another bottleneck, the probes may take different paths, and independent samples can coincide. Correlate with endpoint transport/application evidence, interface counters and known topology before escalation. Do not add 30% + 30% to get 60%; each row uses its own probe population.

Three sent and two received gives `100/3 ≈ 33.33%` missing replies. One missed reply changes a three-probe sample by 33.33 percentage points. In contrast, one missed reply in ten probes changes the fraction by 10 points. Small samples are excellent for safe training, weak for estimating a long-term loss rate. Do not call a three-probe report an SLA measurement. Larger authorized production samples require an explicit measurement plan and approval, deferred to later performance modules.

## 11. Selecting the right tool and diagnostic sequence

| Requirement | First choice | Reason and limitation |
|---|---|---|
| Determine intended egress and next hop | `ip route get` | Read-only local decision; no remote evidence |
| Check bounded Echo response | `ping` | Simple endpoint RTT; not a path map |
| Observe replies by hop budget | `traceroute` | Multiple methods; brief observation only |
| Investigate path packet-size feedback | `tracepath` | PMTU awareness; feedback may be incomplete |
| Compare repeated hop response statistics | `mtr -r` | Samples variation; costs more probes |
| Verify service connectivity | Subsequent socket and HTTP lessons | Protocol and functional checks; path tools insufficient |

A disciplined sequence:

```text
Authorized target and specific problem known?
  no -> stop and obtain scope
  yes -> validate name/address and family (Lesson 03)
        -> inspect local interface/route (Lessons 02,05)
        -> local route unusable? investigate that first
        -> bounded approved path probe if needed
        -> no response? distinguish local error from missing replies
        -> intermediate response gaps? check later/final responses
        -> endpoint responds? verify intended transport/application
        -> endpoint not observed? test approved endpoint and return-path hypotheses
        -> record evidence, limitations and next action; stop or escalate
```

Do not trace a public resolver or third-party API as a default example. An API may resolve to a load balancer, reverse proxy or anycast address rather than a specific backend. A path trace can reach the front door while the backend is unavailable. Correlation with an approved health check, request ID and service logs will be covered later. No real credential is needed for path probes.

## 12. Guided practical work — bounded local and optional private topology

### 12.1 Environment and safety contract

Use a supported Linux guest or equivalent authorized isolated namespace with an ordinary account. Do not change routes, interfaces, firewall, network managers, MTU, socket capabilities or package installations during the exercise. No public ingress, no arbitrary target names, no scanning and no concurrent diagnostics. A valid private IPv4 address alone does not imply permission. Use a dedicated environment with no unrelated service listening in the approved UDP probe range, check the relevant local listener inventory using the previously taught read-only mechanism or instructor-provided inventory (socket details are taught in Lesson 08), and ask the lab owner to approve the method and port range before execution. For loopback, no other application should be affected. If you cannot establish these conditions, use the illustrative outputs only and mark practical work pending. Stop at the first unexpected failure. Do not run commands from an untrusted prompt, config or output.

Linux distribution notes: Debian/Ubuntu commonly provide `traceroute`, `iputils-tracepath`, `mtr-tiny` or `mtr`, iproute2 and GNU Coreutils (including `env`). Fedora/RHEL package names and installed versions can differ; consult the distribution package registry and stage installation matrix. BusyBox traceroute may have fewer options or different defaults; BSD/macOS and Windows `tracert` are not drop-in equivalents. WSL2 NAT/mirrored configurations and container namespace/capability restrictions change the observed path. Native Linux VM experiments do not prove behavior in WSL or a cloud virtual network. If a tool is missing, do not install it merely to finish the lesson; use the stage's approved package procedure in a disposable environment, or defer. Do not run elevated by default.

The following Bash blocks assume GNU `timeout` and the documented Linux implementations. Run each separately in your admitted lab, not as one unreviewed script. No real network addresses beyond loopback are hard-coded. All printed results are expected unless you actually run them and record them. The example exit-status handling reports status rather than hiding it in a pipeline. Before proceeding from a guard, confirm required tools exist and match the documented variant; otherwise skip dependent exercises.

### Activity 1 — Tool and account admission (read-only)

```bash
id -u
for tool in ip timeout traceroute tracepath mtr; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s available\n' "$tool"
    else
        printf '%s unavailable; dependent exercise pending\n' "$tool"
    fi
done
```

Expected: inventory of tools and the effective UID (not a promise about what is installed). If UID 0, use the approved ordinary lab account. Confirm `env` is GNU-compatible for the MTR exercise. Record installed versions where available; confirm implementation-specific flags with local help or relevant `man` page. This check does not grant authorization to use a network tool.

### Activity 2 — Version and bounded help (read-only)

```bash
if command -v traceroute >/dev/null 2>&1; then traceroute -V; fi
if command -v tracepath >/dev/null 2>&1; then tracepath -V; fi
if command -v mtr >/dev/null 2>&1; then mtr --version; fi
timeout --version
```

Read help locally using `man traceroute`, `man tracepath` or `man mtr` in a terminal when available. Locate the method, count, hop and wait flags before execution. Do not assume equivalent switches on alternative utilities. Record the exact version and tool availability; if `timeout` is not GNU-compatible, use a separately verified equivalent or do not run active exercises.

### Activity 3 — Predict local route without probing (read-only)

```bash
ip -br addr show dev lo
ip -4 route get 127.0.0.1
ip -6 route get ::1
```

Expected: loopback addresses and local route decisions in an ordinary Linux namespace with both families enabled. If IPv6 is disabled or no route exists, document the reason and skip IPv6 probes. Predict one destination row, no forwarding router. No packets are transmitted by the route lookup itself.

### Activity 4 — IPv4 traditional UDP traceroute (active)

Proceed only after lab admission, tool/flag verification and confirmation of the approved unused loopback UDP probe range. The default method of the full Linux traceroute is assumed; do not run this unchanged on another variant.

```bash
if timeout -k 1s 8s traceroute -4 -n -m 3 -q 1 -N 1 -w 1 127.0.0.1; then
    rc=0
else
    rc=$?
fi
printf 'trace status=%s\n' "$rc"
```

Expected on an unrestricted compatible lab: one destination row for 127.0.0.1 and a small positive or rounded RTT. Actual RTT depends on environment. Check the destination address, printed hop budget, method, number of replies and status separately. If exit is nonzero or rows are missing, interpret the observed error first; never escalate privileges to get the expected output. Do not claim the server is healthy or the Internet reachable from this result.

### Activity 5 — IPv6 traditional UDP traceroute (active)

Only when IPv6 loopback was verified, the implementation supports `-6`, and the IPv6 UDP scope is authorized:

```bash
if timeout -k 1s 8s traceroute -6 -n -m 3 -q 1 -N 1 -w 1 ::1; then
    rc=0
else
    rc=$?
fi
printf 'trace status=%s\n' "$rc"
```

Compare with the IPv4 result without assuming the same packet sizes or RTT. No intermediate routed path is exercised by loopback. Failure of IPv6 alone is not proof that all IPv6 networks are broken. Do not run another method automatically on failure.

### Activity 6 — Tracepath and PMTU awareness (conditional active)

Only if `tracepath` is installed, its `-l` and `-m` semantics have been verified, and the lab explicitly permits its variable UDP probe sequence. This example limits initial size but does not impose an exact packet count. Skip if the tool or approved scope is missing.

```bash
if command -v tracepath >/dev/null 2>&1; then
    if timeout -k 1s 8s tracepath -4 -n -m 4 -l 1200 127.0.0.1; then
        rc=0
    else
        rc=$?
    fi
    printf 'tracepath status=%s\n' "$rc"
else
    printf 'tracepath practical evidence pending: tool absent\n'
fi
```

Read the reported PMTU, responder, `reached` indicator and summary if present. Compare to the loopback MTU from Lesson 02; do not assume they must match or represent a private Ethernet path. A 1200-byte starting probe is intentionally conservative and cannot establish that larger packets work. If absent, use Section 9's sample only and keep live evidence pending. In an authorized future two-VM lab, a preconfigured smaller-MTU path can support a meaningful experiment; do not create one in this exercise.

### Activity 7 — Finite MTR report (conditional active)

Only if installed, the documented flags match, and ICMP probes are authorized. Confirm ordinary account operation and permit the bounded cycles and grace interval; no changes to helper privileges.

```bash
if command -v mtr >/dev/null 2>&1; then
    if env -u MTR_OPTIONS -u MTR_PACKET timeout -k 1s 12s mtr -4 -n -r -c 3 -m 3 -i 1 -G 1 -s 64 127.0.0.1; then
        rc=0
    else
        rc=$?
    fi
    printf 'mtr status=%s\n' "$rc"
else
    printf 'mtr practical evidence pending: tool absent\n'
fi
```

Expected on a compatible admitted lab: finite report after bounded sampling. Inspect actual Snt and reply statistics. If missing, interpret the synthetic MTR reports in Section 10. A guard that prints pending is not proof that the missing tool ran. Do not enter interactive continuous mode, add a GUI, or grant raw sockets to complete the exercise.

### Activity 8 — Optional method comparison in a pre-admitted routed laboratory

This is an instructor-supervised activity, not permission to use an arbitrary network. The instructor prepares an isolated virtual switch with client, forwarding router(s), and destination, no bridge to a real LAN, no unintended external route, approved ordinary accounts, known addresses and a separately authorized test service/closed UDP probe range. Record the expected hop count, relevant route and source, allowed methods/ports, recovery console and duration. No network mutations are performed by the learner in this lesson. Use the actual approved numeric address, not documentation examples. Do not blindly copy it into a command; inspect it first and have the lab owner confirm.

| Planned invocation template (not a ready-to-run command) | Precondition |
|---|---|
| `timeout -k 1s 8s traceroute -4 -n -m 4 -q 1 -N 1 -w 1 APPROVED_IP` | Known isolated IPv4 destination; UDP probe range approved |
| Same options with `-I` | Approved ICMP and existing capability to execute |
| Same options with `-T -p APPROVED_PORT` | Explicit test TCP endpoint/port approval; compatible privileges already present |

Perform only the methods approved for that lab and at most one run per method. If a required method fails on socket permissions, stop; do not change settings. Verify the first route locally before the run. Predict and compare results; note whether the final response is recognized, which hops returned replies, timing, and what is not proven. Use the expected topology and instructor-supplied endpoint observations as an independent oracle. A multi-router path may exceed four hops; do not increase the limit without new approval. If an asymmetric or rate-limited topology is not available, use the synthetic observations in Sections 5, 6 and 10, marking live variants pending. Do not run a service scan or attempt to circumvent filtered methods. Stop at the approved cap and verify no lab tool processes remain.

## 13. Troubleshooting, trade-offs and industry relevance

### 13.1 Common symptoms and next safe action

| Symptom | Possible explanation | Next bounded observation |
|---|---|---|
| Command not found | Package absent or PATH mismatch | Confirm trusted local provider; defer if not approved |
| Operation not permitted | Socket/capability/sandbox restriction | Inspect local admission; no privilege escalation |
| Invalid option | Different implementation or version | Read installed help; adjust only verified syntax |
| Name cannot resolve | Resolver issue | Verify using Lesson 03 and numeric authorized IP |
| Network unreachable reported locally | No eligible route or policy rejection | Inspect exact local route and family |
| One intermediate `*`, final replies | Missing probe feedback, filtering, multipath | Record final and intermediate observations separately |
| All final hops missing | Budget insufficient, filtering, actual path problem, host not responding | Check approved endpoint, known route and method; escalate if unresolved |
| High intermediate RTT only | Control-plane response delay or return path | Compare endpoint samples; no congestion claim |
| Loss also present at endpoint | Possible end-to-end problem | Correlate independent transport/service evidence |
| Inconsistent addresses at one hop | ECMP, response interface changes, route change | Compare same method/time/source; no physical link inference |
| Small requests work, large transfers stall | Possible PMTU or application/transport issue | Review packet-size feedback and actual authorized service evidence |

### 13.2 Engineering use cases

- **Data engineering:** an artifact transfer stalls between private workers; inspect route and path feedback before considering storage throughput, transfer resumption and integrity verification. A path response alone says nothing about bytes persisted correctly.
- **DevOps and SRE:** a deployment endpoint appears slow from one admitted client; compare bounded observations from that client with service telemetry and change records. Distinguish route issues from deployment failures; avoid stressing a degraded network.
- **MLOps and AI infrastructure:** a GPU host's inference endpoint responds intermittently. Check authorized network path and compare with queueing, model runtime, CPU/GPU and I/O metrics (later module). A high RTT is not evidence of GPU saturation; a low RTT does not measure inference latency.
- **Backend and distributed systems:** different request flows may be routed through different paths or proxies. Track client viewpoint, protocol, destination address and actual service request evidence. One host's successful trace does not establish all replicas' reachability.
- **Cloud and platform engineering:** overlays, NAT, virtual network policies and load balancers obscure network topology. Use the approved provider's diagnostic tooling and observability contract at the appropriate later stage. Never probe cloud infrastructure without authorization or incur uncontrolled costs.

Trade-offs: numeric addresses reduce reverse lookup overhead but hide human-readable names; a brief trace is low overhead but sparse; repeated MTR reports improve sample coverage but increase probe volume; UDP, ICMP and TCP methods answer different questions and can receive different treatment. Extra privileges increase risk; use the least-privilege method and defer if not supported. A more detailed diagnostic is not always a better diagnostic. Collect the minimum evidence needed to distinguish the hypotheses.

### 13.3 Practical evidence and cleanup

Record a private evidence sheet for each run (actual or explicitly marked expected/synthetic/pending). Do not save unrestricted topology or other users' addresses in a public portfolio. Replace real host labels with consistent synthetic aliases in shared evidence. Keep raw output only in an approved private workspace; use minimum necessary records, no packet capture in this lesson. No API keys or SSH credentials are needed. No persistent network state is deliberately changed. Stop foreground tool with Ctrl-C if unexpected; the outer timeout is a safeguard. Verify only your own diagnostic process is gone; do not terminate other users' processes. If any approved lab configuration was changed by the instructor, leave recovery to that authorized owner and record the restoration evidence. Never flush a route or firewall to clean up a read-only trace.

| Evidence field | Record |
|---|---|
| Date/time UTC and run label | Actual timestamp and unique identifier |
| Authorization and target | Lab owner, allowed method/port, sanitized target label |
| Environment | OS, kernel, namespace context, tool version, UID |
| Intended observation | Predicted hop and expected terminal response |
| Actual invocation | Sanitized command, count and time bounds |
| Result | Exit status, hop/responder, RTT in ms, reply count, final response |
| Interpretation | Observations separate from hypotheses |
| Independent check | Route lookup, known topology, endpoint observation where authorized |
| Limitations | Missing tool, blocked method, unknown return path, insufficient sample |
| Cleanup | Own process stopped; no unintended state changes; follow-up status |

## 14. Independent exercises — attempt without solutions

Use only the authorized lab or the supplied synthetic fixtures. Do not run an external probe to answer a paper exercise. For each exercise explain your reasoning and what the evidence does not prove. Do not use AI assistance to complete the independent portion until you have made an attempt.

### Beginner

1. Draw a client, three forwarding routers and a destination. Trace hop budgets 1, 2, 3 and 4, labeling where each packet expires or arrives and the expected response family.
2. Explain why a Layer 2 switch need not appear as an IP hop. Distinguish the route entry of the client from a path observation.
3. Match UDP, ICMP Echo and TCP SYN probes to their usual intermediate and destination replies. Explain why a TCP response is not proof of HTTP health.
4. Describe the purpose of `-n`, `-m`, `-q`, `-N`, `-w` and external `timeout` for the documented traceroute implementation. Write a safe, bounded IPv4 loopback command from memory; have the lab owner approve it before any execution.
5. Calculate the mean, min, max and range of received RTTs 4, 7, 10 and 11 ms. Explain why an unanswered fifth probe must not be counted as 0 ms.

### Intermediate

6. Interpret an invented trace with R1 at 2 ms, R2 with `*`, R3 at 9 ms and the destination at 13 ms. Provide two plausible hypotheses and one unsupported conclusion to avoid.
7. A probe returns 24 ms, but independently supplied outward delay is 8 ms and response-generation time is 1 ms. Under a simplified model compute the return delay and explain why half-RTT is not the outward delay.
8. Compare synthetic MTR reply counts: R1 12/12, R2 4/12, S 11/12. Calculate missing-response percentages. Explain why they cannot be added or treated as a link-by-link loss budget.
9. Draw two ECMP branches and explain how changing UDP destination ports can produce observations from different branches. What facts are missing to assert adjacency?
10. For link MTUs 1500, 1480 and 1280 bytes, calculate the theoretical PMTU and maximum UDP payload for IPv4 and IPv6 without options/extension headers. Explain why this calculation does not prove actual discovered PMTU.
11. Choose a tool for each scenario: local route selection, brief hop observation, size-feedback investigation, repeated bounded statistics, actual HTTP readiness. Explain one limitation of each.

### Applied independent work

12. In an admitted lab, collect one bounded loopback trace with the chosen approved family, without copying Activity 4/5. Compare destination responder and route decision; record actual version, status and limitations. If unavailable, mark live exercise pending and interpret an instructor-provided trace.
13. In a hypothetical private client/router/server lab, propose a safe plan to compare traditional UDP and TCP path probes. Specify target, method, port scope, maximum budget, concurrency, timing, predicted outcomes and stop conditions. Do not execute until the instructor admits it.
14. You observe a large-transfer stall and tracepath reports a smaller PMTU than the local interface. Write two competing hypotheses and describe one authorized corroborating observation for each. Do not modify interfaces, firewall or transport settings.
15. Write a sanitized incident note for a remote service that times out while intermediate hops respond. Include evidence, confidence, unknowns, independent next test and escalation boundary. Distinguish a missing response from a confirmed service outage.

Hints if needed after attempting: revisit the hop-budget diagram for 1; use received samples only for 5; use `sent minus received` over sent for 8; take the smallest link MTU and subtract headers for 10; use Section 11 for 15. No full solutions are included for independent assessment.

## 15. Mastery and next learning step

Use the following proposed file-level gate in conjunction with the stage's original mastery tracker and module acceptance contract. This is not a replacement for those requirements. Do not mark practical competency complete on conceptual evidence alone.

- [ ] Explain TTL/Hop Limit decrement, Time Exceeded and terminal responses without notes.
- [ ] Distinguish UDP, ICMP and TCP methods and explain method-specific privileges and limitations.
- [ ] Correctly solve the independent hop-budget, RTT, missing-response and PMTU calculations; revisit any mistakes.
- [ ] Select appropriate tools and safe bounds from the problem, not from memorized defaults.
- [ ] Interpret the three illustrative traces and MTR reports without declaring unsupported intermediate-hop loss or exact return paths.
- [ ] Explain ECMP, asymmetric return paths, response rate limiting and PMTU feedback limitations.
- [ ] Produce actual bounded loopback traceroute evidence in an admitted environment, or mark that practical gate pending.
- [ ] Demonstrate tracepath and finite MTR in compatible authorized lab environments; if unavailable mark the corresponding evidence pending and arrange supervised verification later.
- [ ] Interpret actual routed private-lab observations when available; if topology is absent, retain conceptual evidence and pending routed-path gate.
- [ ] Provide sanitized evidence, verified stop conditions and an independent diagnostic plan that does not change network settings.

A wrong calculation, unsafe command, unsupported diagnosis or unverified mandatory practical gate requires targeted remediation before mastery can be recorded. Use alternate conceptual exercises when equipment is unavailable, but keep practical evidence separate. Reassess with a different scenario after revision. Do not present successful document reading or a passed command as proof of independent engineering capability.

Reuse the sanitized topology and route/trace evidence in [Lab 01 — Interface, route and DNS diagnosis](../Labs/01-interface-route-and-dns-diagnosis.md). Later [Lesson 31 — network performance](../SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) deepens measurement reasoning; the subsequent performance and troubleshooting module handles broader system bottlenecks. Do not jump ahead to those practical tasks until their prerequisites are met.

The next scheduled lesson is [07 — getent, dig, host and nslookup](07-getent-hosts-dig-host-and-nslookup.md), where system-level name resolution will be distinguished from direct DNS queries. Continue only in the original curriculum order and according to the applicable progress and mastery requirements.
