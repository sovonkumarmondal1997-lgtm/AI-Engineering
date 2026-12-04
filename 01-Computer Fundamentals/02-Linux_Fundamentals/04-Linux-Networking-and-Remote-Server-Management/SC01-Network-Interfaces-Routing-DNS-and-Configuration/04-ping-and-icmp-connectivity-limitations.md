# Ping and ICMP Connectivity Limitations

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC01-Network-Interfaces-Routing-DNS-and-Configuration/`  
**Lesson:** 04 of the numbered lessons; scheduled file 04/57  
**Audience:** Beginner progressing toward independent Linux engineering

## 1. Purpose, prerequisites and learning outcomes

Imagine that an AI engineer cannot connect to a remote training workstation. A colleague says, "It responds to ping, so the server is fine." Another colleague says, "It doesn't respond to ping, so it must be offline." Neither statement is justified. Ping tests a particular kind of network communication, not the entire chain of dependencies needed by an application.

This lesson teaches how to use a small, bounded ICMP Echo experiment to gather evidence, measure round-trip time, interpret failures and decide what evidence to collect next. It is not a network scanning, firewall administration or performance benchmarking lesson.

### 1.1 Prerequisite checkpoint

Before proceeding, independently explain:

- [Lesson 01](01-network-interfaces-ip-addresses-subnets-and-loopback.md): what an interface, IP address, prefix and loopback address represent; why `127.0.0.1` and `::1` are local to the current network namespace.
- [Lesson 02](02-ip-addr-link-route-and-neighbor.md): how to inspect interfaces, assigned addresses, routes and neighbor state without changing them; why a configured address is not proof of reachability.
- [Lesson 03](03-hostname-hosts-resolv-conf-and-nss-resolution.md): how a hostname becomes one or more candidate addresses; why name resolution is not service availability.
- Earlier command-line and system administration skills: quote operands, read exit status, use installed help, recognize user identity and permissions, stop your own foreground command, and document scope and observations.

If you cannot explain one of these, revisit only the corresponding section. Reading an earlier lesson does not establish practical mastery. Follow the Stage 1 safe-command policy and lab admission requirements before active testing.

### 1.2 Outcomes and study rhythm

By the end, you should be able to describe ICMPv4 and ICMPv6 Echo exchange; choose an appropriate bounded `ping` invocation; calculate observed loss and RTT statistics; interpret resolution, routing, permission and timeout symptoms; and explain why ICMP success does not establish application health. You should be able to produce a reproducible, redacted diagnostic record and stop rather than weaken security controls when blocked.

Suggested study time: 2–3 active hours, a proposed planning estimate within SC01. Progress by understanding → predicting → guided observation → independent interpretation → evidence → mastery. The optional private-VM exercise is conditional on an admitted environment, not a requirement to buy hardware or cloud access.

## 2. The mental model: which question does ping answer?

Network diagnosis works best as a series of distinct questions. A single command is rarely enough to answer all of them.

```text
Application name (if used)
        |
        v
Name resolution -> destination IP address
        |
        v
Local IP stack -> routing decision -> interface/next hop
        |
        v
Forward path -> destination IP stack -> return path
        |
        +-- ICMP Echo: did a matching reply return in time?
        |
        +-- TCP: did a connection to a particular port succeed?
        |
        +-- UDP: did the intended application respond to a datagram?
        |
        +-- TLS/HTTP/application: was the identity and response valid?
```

The branches represent different experiments, not successive stages of a ping packet. Ping does not open a TCP connection first. A TCP connection can succeed even if an ICMP Echo Request is filtered. A UDP application may be healthy without returning anything to an arbitrary datagram. An HTTPS endpoint can return a valid transport response but reject authentication or fail to perform inference correctly.

| Question | Appropriate evidence | What it cannot prove by itself |
|---|---|---|
| Which address corresponds to a name? | Application-context lookup, such as `getent` | Route or reachability |
| Which route would the kernel choose? | `ip route get` for a verified address | Actual packet delivery |
| Can a specific ICMP exchange complete? | Bounded `ping` and reply details | TCP/UDP ports, identity or health |
| Is the required service listening? | Authorized server-side socket inspection (Lesson 08) | External accessibility |
| Can a particular TCP port be reached? | Scoped TCP connect test (Lesson 10) | Valid application response |
| Is the API ready and correct? | Authorized request with status, body and semantic checks (Lessons 11, 34) | All future requests or production capacity |

Treat each observation as evidence for its own question. A strong diagnosis uses independent observations from appropriate layers, not a long list of unrelated commands.

## 3. ICMP fundamentals

### 3.1 What ICMP is and why it exists

The Internet Control Message Protocol communicates control information associated with IP packet processing. IP delivers datagrams on a best-effort basis: packets can be delayed, dropped or rejected. ICMP provides information about some such conditions and supports diagnostic queries. It is part of IP networking, not an application protocol comparable to HTTP.

For IPv4, ICMP is carried directly by IP using protocol number 1. For IPv6, ICMPv6 uses Next Header value 58 (possibly following extension headers). These are protocol identifiers, **not port numbers**. Echo messages do not have TCP or UDP source/destination ports. The Echo identifier helps match replies to requests, but it is not a transport port or cryptographic credential.

ICMP messages may be produced by an endpoint or a router. They are themselves packets subject to routing and filtering. There is no guarantee that every packet failure will generate an error report, or that such a report will reach the sender.

### 3.2 Echo Request and Echo Reply

Consider two explicitly authorized peers on an isolated virtual network. The following addresses are illustrative only; do not probe them unless the lab owner has actually assigned and authorized them.

```text
Client A: 192.168.56.10                 Server B: 192.168.56.20
+-------------------+                  +-------------------+
| ping / local stack|                  | IP / ICMP stack   |
+---------+---------+                  +---------+---------+
          |                                      |
          |--- Echo Request, id X, seq 1 ------->|
          |                                      | process Echo
          |<-- Echo Reply,   id X, seq 1 --------|
          |                                      |
          | t1 - t0 = observed RTT               |
```

1. The sending program asks the local kernel to send an Echo Request to the selected address.
2. The kernel selects the route and source address; for a nonlocal on-link destination or gateway, link-layer resolution may be necessary.
3. If delivered and permitted, the destination's IP stack responds with an Echo Reply carrying the matching identifier, sequence number and echoed data.
4. The reply travels back to the client. The return path need not be identical to the forward path.
5. The sender matches the response and measures elapsed time. It repeats only within the specified experiment limits.

The destination may reply even when no application process is listening. Conversely, a firewall, device policy, rate limit or routing issue may prevent the reply while an application is still accessible.

### 3.3 Packet structure awareness

```text
IPv4 packet:  [IPv4 header] [ICMP header] [Echo data]
IPv6 packet:  [IPv6 header] [optional extension headers] [ICMPv6 header] [Echo data]

Echo header (8 bytes):
+--------------+--------------+--------------------------+
| Type (8 bits)| Code (8 bits)| Checksum (16 bits)       |
+--------------+--------------+--------------------------+
| Identifier (16 bits)       | Sequence (16 bits)      |
+--------------------------------------------------------+
| Echo data (length varies)                              |
+--------------------------------------------------------+
```

Type identifies the message category, code refines it, checksum helps detect corruption, identifier and sequence help correlate requests, and data can carry a sender-side timestamp and padding. ICMPv6 checksum calculation also covers an IPv6 pseudo-header. None of these fields authenticates the peer. Ping is not a secure identity-verification mechanism.

### 3.4 ICMPv4 and ICMPv6

| Message purpose | ICMPv4 type | ICMPv6 type |
|---|---:|---:|
| Echo Request | 8 | 128 |
| Echo Reply | 0 | 129 |
| Destination Unreachable | 3 | 1 |
| Time Exceeded | 11 | 3 |
| Packet too large for forwarding | Type 3, code 4 (fragmentation needed with DF set) | 2 (Packet Too Big) |
| Parameter Problem | 12 | 4 |

Echo messages use code 0 in both families. Other messages are not merely alternative ping replies: they report network conditions, and some concern other traffic. Time Exceeded is important to path tracing (Lesson 06). Packet Too Big is important to path MTU discovery. IPv6 Neighbor Discovery uses additional ICMPv6 message types; it is not the same operation as an Echo test (reuse Lesson 02). Do not assume all ICMP traffic is unnecessary or that blocking it wholesale is harmless, especially in IPv6 networks. Do not alter firewall policy in this lesson.

### 3.5 TTL and Hop Limit

Each forwarding router reduces the IPv4 TTL or IPv6 Hop Limit. When it is exhausted, a router may send a Time Exceeded error. The value shown beside a reply describes the remaining lifetime field of that **received reply**, not the forward path length. A reply displaying `ttl=64` does not independently reveal the number of routers traversed; you do not know the initial value or path symmetry. Do not convert TTL to a time in milliseconds. Lesson 06 covers path probes.

## 4. Using Linux ping correctly

The examples use the Linux **iputils** implementation. Other implementations (BusyBox, inetutils, BSD/macOS and Windows) may use different option names, units, supported features and exit codes. Verify your installed utility before applying examples.

General form (notation, not a command to paste):

```text
ping [options] destination
```

The destination is one explicit authorized numerical IP or verified lab hostname. A URL, path and port are not valid ping endpoint specifications. `https://example.test/health` belongs to an HTTP client; port reachability belongs to a transport-level tool.

| Option (iputils) | Purpose and boundary |
|---|---|
| `-4`, `-6` | Select one IP address family. |
| `-n` | Avoid reverse-name lookups in displayed output; a hostname operand still needs resolution. |
| `-c 3` | Limit to three requests when used without ping’s `-w` deadline in the checked iputils implementation. Replies may be fewer. |
| `-i 1` | Use a one-second interval between probes; default is normally one second. Do not shorten the interval for this lesson. |
| `-W 1` | Response-wait parameter in seconds; behavior is not a uniform hard per-packet deadline after replies have been seen. |
| `-w 5` | Internal five-second deadline (explanation only). In iputils 20240905, combining it with `-c` can keep sending beyond the count until sufficient replies, deadline or error. Do not combine them for the strict three-request lab. |
| `-q` | Print summary rather than individual replies; omit during first observation. |
| `-V` | Report implementation/version in iputils. |

Use `-c` without the internal `-w` deadline to cap requests on the checked iputils implementation. Add an outer GNU `timeout` for a separate execution-time safeguard, including startup or name lookup. Use `-k 1s` to request a forced stop one second after the initial timeout signal if needed. This is a process termination safeguard, not a precise wall-clock real-time guarantee. Do not use zero (infinite) response wait, flood mode, adaptive rapid probing, broadcast/multicast destinations, ranges, sweeps or parallel probing. No interface/packet-size experimentation is required.

### 4.1 Status codes versus measurement results

| iputils exit code | Interpretation |
|---|---|
| 0 | The invocation met its success condition. Without both count and deadline, partial replies may still produce success. |
| 1 | No matching replies, or insufficient replies by the deadline when both count and deadline are specified. |
| 2 | Other error, such as invalid input, name resolution or socket creation failure. Read stderr and the summary. |
| 124 | GNU `timeout` normally reports its deadline, rather than a ping status (without preserve-status). |
| 125–127, 137 | Wrapper/invocation problems or signal termination may occur; consult local `timeout` behavior. A forced KILL can result in 137. |

An exit code is not a direct packet-loss measurement. For example, a permission error can occur before any request is sent. Do not assign that error a loss percentage of 100%. If shell `errexit` is enabled, use an `if` branch to capture a nonzero status safely. Record `$?` immediately, before running another command.

### 4.2 Time budget reasoning (theoretical)

With three planned probes at a one-second interval, the nominal sending times relative to the first transmission are 0, 1 and 2 seconds. If the first transmission is at time 0 and the third reply arrives 20 ms after the third send, the last reply arrives near 2.020 s. This omits startup, scheduling and final reporting overhead. If replies never arrive, the command's waiting behavior after its last probe matters. The outer seven-second guard is a separate process boundary; no internal `-w` deadline is used in the lab. Do not add three independent `-W` values and claim an exact runtime.

## 5. Understanding command output

The following is an **illustrative, invented** summary for three successful loopback requests, not a recorded measurement. The output layout varies by release and locale.

```text
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.040 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.060 ms
64 bytes from 127.0.0.1: icmp_seq=3 ttl=64 time=0.080 ms

--- 127.0.0.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
rtt min/avg/max/mdev = 0.040/0.060/0.080/0.016 ms
```

- Destination: the numerical address used for this experiment.
- `56(84)`: a 56-byte Echo data area, plus 8-byte Echo header and ordinary 20-byte IPv4 header = 84 bytes at the IP layer in this example. The per-reply 64 bytes include the ICMP header and data, not Ethernet framing. IPv6 without extension headers would use a 40-byte base header: 56 + 8 + 40 = 104 bytes. Do not generalize these sizes to every packet or link.
- `icmp_seq`: identifies the probe within the sequence; a gap is not proof that the next line cannot be delayed or reordered.
- `ttl`: remaining IPv4 lifetime of the received packet.
- `time`: observed round-trip duration in milliseconds, not one-way latency.
- Summary: sent and received counts, observed nonreply fraction, and statistics over measured replies. Duplicates can be noted separately and may affect timing statistics even though they are not counted as extra successes for loss.

`mdev` in iputils describes population standard deviation of measured RTTs. It expresses variation, not the source of that variation. Different tools use different definitions of jitter. Rounded printed per-reply values may not exactly reproduce the summary calculated from internal samples.

## 6. Round-trip time, packet loss and worked calculations

### 6.1 Round-trip time (RTT)

RTT is the measured elapsed duration from sending a request to receiving the matching reply. It can include local software scheduling, transmit/receive processing, propagation, serialization, queueing and destination response processing.

```text
RTT ≈ forward delay + destination response processing
      + return delay + relevant local measurement overhead
```

The forward and reverse paths may have different loads or routes. Dividing RTT by two gives only an approximate one-way estimate under restrictive symmetry assumptions, not a measured one-way delay. It also does not represent an HTTP request's total time, which may include resolution, connection, TLS, server execution and response transfer.

**Worked example A (theoretical):** Send at 100.000 s, receive at 100.024 s. Subtract: 0.024 s. Multiply by 1,000 ms/s: 24 ms RTT. You cannot conclude that forward delay was 12 ms.

**Worked example B (theoretical):** Three RTTs of 10, 12 and 14 ms. Minimum = 10 ms. Maximum = 14 ms. Mean = (10 + 12 + 14) / 3 = 12 ms. Range = 14 − 10 = 4 ms. Population standard deviation = sqrt(((10−12)^2 + (12−12)^2 + (14−12)^2)/3) = sqrt(8/3) ≈ 1.633 ms. This variation calculation is not a universal jitter definition.

### 6.2 Observed packet loss

For an ordinary unicast experiment, let N be requests actually transmitted and R be distinct corresponding replies received within the observation window. If N > 0:

```text
observed loss (%) = ((N - R) / N) × 100
```

**Worked example C (theoretical):** 10 sent, 9 received. 1 missing / 10 × 100 = 10% observed loss. This is an arithmetic illustration, not a suggested ten-packet run. It is not a measurement of the forward-path loss rate: the request or reply might have been lost, delayed, filtered or not generated.

**Worked example D (theoretical):** 3 sent, 2 replies: one missing, so 1/3 × 100 ≈ 33.33%. If two measured RTTs were 8 and 12 ms, the mean of those two is 10 ms. Do not insert a zero or timeout value for the missing reply; there is no RTT sample for that reply. If no replies were received, RTT summary is unavailable. If zero packets were transmitted, loss percentage is undefined.

**Worked example E (theoretical):** Suppose four equal-duration, authorized three-probe sessions (hypothetical only) produce distinct reply counts of 3, 2, 3, 3. Total 12 sent, 11 received: 1/12 × 100 ≈ 8.33%. If sample counts differ, combine counts before computing a pooled percentage; an unweighted average of per-run percentages is generally inappropriate. Do not pool different paths or policies without stating why. A small sample is not an SLA, long-term availability estimate or proof of a persistent fault.

### 6.3 Comparing measurements responsibly

Use the same address family, endpoint, interval, count, namespace and authorized network conditions for like-for-like comparisons. Record timestamps, environment, tool version and scope. One outlying RTT could arise from queueing, CPU contention, virtualization scheduling or other factors. A low RTT does not imply high bandwidth. Throughput is useful data transferred per unit time; Echo RTT is a duration. Detailed network-performance work belongs to Lessons 31–32 and the next module.

## 7. Numeric addresses, hostnames and DNS effects

A numerical destination avoids the initial hostname-to-address lookup. The `-n` option suppresses reverse lookups for iputils output; it does not make a hostname operand numerical. For a hostname, an application may obtain IPv4 and IPv6 candidates from `/etc/hosts`, NSS, a DNS resolver or another supported source. Select `-4` or `-6` when comparing address families; verify the resolved target is within the authorized scope before probing it.

```text
ping numerical IP -> route/ICMP experiment
ping hostname     -> name lookup -> selected IP -> route/ICMP experiment
```

If the approved name fails but the independently verified numerical address succeeds, a lookup or address-selection problem is a plausible hypothesis. Verify the actual address mapping, NSS order, search domain and family; do not immediately edit resolver configuration. If the name resolves to a different or unapproved address, stop without sending probes. A working name lookup can return an address with no usable route. A ping reply from a named target is not proof that DNS was used (a local mapping could have supplied the answer).

For `localhost`, a traditional local mapping supplies loopback addresses, but do not assume every environment is configured correctly. Inspect the files-only mapping using the earlier lesson. Use a hostname-based active test only if the owner has verified effective resolver behavior and allowed address candidates. Do not query unfamiliar names to manufacture failure cases. Lesson 07 introduces direct DNS tooling.

## 8. Privileges, capabilities, filtering and compatibility

### 8.1 Why a ping can fail before it sends a packet

Linux can provide ICMP Echo datagram sockets to permitted groups, and raw sockets for operations requiring broader authority. Access depends on kernel support, the namespace's group policy, executable credentials/capabilities and sandbox rules. `CAP_NET_RAW` can authorize raw network sockets but is not a general troubleshooting remedy. A utility being installed does not prove that it can create its sockets.

`/proc/sys/net/ipv4/ping_group_range` exposes the group-range policy where available. A lower bound greater than its upper bound (such as `1 0`) indicates no permitted group under that setting. It is only one input to the diagnosis, not a complete privilege audit. Inspect, do not change. Container restrictions may still block allowed operations. Never add capabilities, use `sudo`, change sysctls, install a setuid executable, run a privileged container or disable isolation just to make ping work. Ask the lab owner for an approved ordinary-user environment or record the live exercise as pending.

### 8.2 Filtering and rate limits

Echo Requests or Replies can be dropped by endpoint or network policy; a device can prioritize forwarding application traffic over generating diagnostic replies. Control-message rate limiting can be specific to message types and configuration. No replies cannot identify which device or direction failed. Even apparent loss with ICMP can coexist with successful TCP communication. Conversely an explicit Destination Unreachable message provides additional evidence from its reporting node, but still requires context to identify the underlying cause.

Do not increase probe rates to overcome rate limiting. Do not modify filtering rules. ICMPv6 supports important IPv6 functions beyond Echo; blanket filtering may disrupt valid networking. Firewall rule design and verification are covered later, in controlled VMs only.

### 8.3 Environments and practical implications

| Environment | What may differ | Safe approach |
|---|---|---|
| Native Linux | Distribution packages, kernel policy, interface configuration | Check local documentation and permitted user. |
| Linux VM | Virtual NIC, isolated switch, NAT or host-only visibility | Confirm topology and authorized peer; no bridged/public testing. |
| WSL | WSL generation, host/guest network mode, Windows/Hyper-V policies | Treat observed network context separately; avoid modifying host or WSL settings. |
| Container | Namespace-specific loopback, limited capabilities, minimal utilities | Record missing tool or socket denial; use an admitted VM if needed. |
| Cloud VM | Guest firewall plus provider network controls, policy and cost | No cloud required; use only an already authorized isolated lab. |

A loopback result in one network namespace says nothing about a different namespace's service. No expectation of identical RTT across these environments. Do not install tools automatically or change permissions; consult the earlier command reference and lab admission policy.

## 9. Safe lab admission and command classification

Before running anything, confirm that you are working in a lab you are authorized to use, with a normal account, and that the selected IP family and target are correct. Only loopback exercises are required for the local portion. An isolated peer experiment is optional and must have separate explicit authorization, verified addressing and an approved private switch without public routing. All addresses shown in topology examples are hypothetical.

Use at most three Echo requests per invocation, one invocation at a time, at one-second intervals. The guided sequence permits at most three active local invocations (IPv4, IPv6 and the optional IPv4 hostname variant); the optional peer exercise adds one three-probe invocation only when separately admitted. Stop after a permission failure rather than repeatedly retrying. Do not test arbitrary gateways, domains, public servers, broadcast or multicast destinations. Use finite deadlines. Avoid screenshots/logs containing real topology, addresses, hostnames, usernames or unrelated processes. Retain only redacted evidence in the existing private learning workspace.

| Class | Examples in this lesson | Preconditions |
|---|---|---|
| Observational | `ip`, `id`, version/help, read-only group policy | Authorized local environment; inspect only needed information |
| Local name lookup | files-only `getent` | Verified local mapping; no arbitrary DNS probes |
| Bounded active | `ping` | Explicit single target/family authorization and time/count limits |
| Configuration-changing | firewall, routes, sysctls, capabilities | Out of scope; do not execute |

Use a dedicated Bash terminal. No commands here create a listener, install a package, change a route, edit a resolver or require paid services. If a utility is unavailable, mark that activity pending rather than installing software on a shared host. Consult `man ping`, `man timeout` and local implementation help if present; all examples assume compatible GNU timeout and iputils. Do not paste a block until you understand its scope.

## 10. Guided practical activities

For each activity predict the output and interpretation first; then run the permitted block, record actual output or blockage, and compare. If your shell uses different behavior or the indicated tools are missing, stop and consult the approved reference. Commands shown in `bash` fences are learner-run examples. All displayed output elsewhere is explicitly illustrative. A successful authoring check is not your own practical evidence.

### Activity A — Check tools and context (read-only)

```bash
id -u
command -v ping
command -v timeout
command -v ip
```

Check the displayed identity against your admitted ordinary account. A prompt ending in `$` is not proof. Confirm paths are the trusted installed tools, then inspect versions if available.

```bash
ping -V
timeout --version | head -n 1
ip -V
```

If `ping -V` is unsupported, consult installed help rather than assuming flags. Confirm the selected `-c`, `-W`, `-i`, `-n` and family options; understand why `-w` is omitted. Check whether IPv6 loopback exists before attempting IPv6.

### Activity B — Inspect local addressing and route (read-only)

```bash
ip -br link show dev lo
ip -br addr show dev lo
ip -4 route get 127.0.0.1
ip -6 route get ::1
```

Expected on a typical dual-stack Linux lab: loopback is present; IPv4 and IPv6 addresses are visible; kernel lookups identify local routes. If IPv6 is disabled, the IPv6 query may fail; record its actual status separately. This does not send an Echo probe or prove that a socket can be created. Route inspection is expanded in Lesson 05.

```bash
if [[ -r /proc/sys/net/ipv4/ping_group_range ]]; then
    cat /proc/sys/net/ipv4/ping_group_range
else
    printf 'Group policy file unavailable; record as unknown.\n'
fi
```

Interpret the range and your effective group context only as permission-policy evidence. Do not modify the file or escalate privileges. If you already know the environment denies Echo sockets, mark the live tests blocked and move to Activity E and the supplied cases.

### Activity C — IPv4 loopback experiment

Only execute this block in an admitted environment with compatible tools and no known policy prohibition. It sends at most three Echo Requests to IPv4 loopback. Numeric output avoids reverse lookup, and the wrapper limits execution.

```bash
if timeout -k 1s 7s ping -4 -n -c 3 -i 1 -W 1 127.0.0.1; then
    rc=0
else
    rc=$?
fi
printf 'ping/wrapper status=%s\n' "$rc"
```

In a compatible permitted environment, expect replies and normally zero loss on loopback, but inspect actual output. The final `printf` reports the saved status; the entire block can finish successfully even if ping failed. Do not confuse the block's exit code with the captured ping/wrapper status. A permission failure means stop active tests; an unsupported option means check the version; an explicit local address or route error means inspect local configuration without mutation. Record the observation as blocked or pending, not a failed remote path.

### Activity D — IPv6 loopback experiment (conditional)

Proceed only if IPv6 loopback was independently observed, the environment supports IPv6 and Activity C did not indicate a policy restriction. This is a separate experiment, not a fallback that bypasses authorization.

```bash
if timeout -k 1s 7s ping -6 -n -c 3 -i 1 -W 1 ::1; then
    rc=0
else
    rc=$?
fi
printf 'ping/wrapper status=%s\n' "$rc"
```

Compare family, address, reply count and RTT units. IPv6 output may report a hop limit or TTL-style label depending on implementation. Do not expect identical timings or infer a faulty physical link from a difference. If IPv6 is unavailable, mark the IPv6-specific exercise pending; do not enable it to pass the lesson.

### Activity E — Name mapping comparison (local inspection)

```bash
if getent -s files ahostsv4 localhost; then
    printf 'Files-only IPv4 lookup returned a result.\n'
else
    rc=$?
    printf 'Files-only lookup status=%s\n' "$rc"
fi
```

This uses glibc `getent`'s service selection, not the normal application policy. Repeated rows for different socket types are not necessarily multiple unique IP addresses. Check whether the result is loopback; review the actual NSS hosts policy using Lesson 03. If `-s` is unavailable, consult local help and the earlier read-only `/etc/hosts` procedure. Do not run a normal lookup or hostname ping until the lab owner has confirmed that the name is resolved locally to the authorized loopback address and that no unapproved DNS query or address selection will occur.

Optional, only after that verification and successful IPv4 experiment: compare the exact resolved destination and summary with Activity C. The operand is a name even though numeric output is requested.

```bash
if timeout -k 1s 7s ping -4 -n -c 3 -i 1 -W 1 localhost; then
    rc=0
else
    rc=$?
fi
printf 'ping/wrapper status=%s\n' "$rc"
```

Do not attribute differences in timing to DNS latency from the RTT field. Initial lookup is distinct from an Echo exchange. If the mapping or policy is uncertain, use the synthetic scenario in §11 instead.

### Activity F — Authorized private peer (optional)

Use the roadmap's Tier B isolated VM topology. The lab owner must supply the exact peer address and approved family; both peers must be owned or explicitly authorized, with no public routing or bridged production network. Confirm ordinary account, console access, local route, permitted traffic, target policy and resource limits. Use the already-learned `ip route get` with the verified numerical destination; if the route points to a different network than planned, stop. Do not copy the example address in §3.

Command template (not executable until the placeholder is replaced and reviewed):

```text
timeout -k 1s 7s ping -4 -n -c 3 -i 1 -W 1 VERIFIED_PEER_IPV4
```

Use `-6` only for an independently verified IPv6 peer. For a link-local IPv6 destination use the approved interface zone (e.g. `address%interface`), not a guessed interface name. Review local implementation support. Capture one result and status as in Activity C. Do not test any other peer, arbitrary gateway or public name. No requirement to deliberately change the peer's firewall, disconnect its interface, capture packets or manufacture network impairment. Use supplied scenarios if no peer is available.

### Activity G — Completion and evidence

No listener or persistent network configuration was created. Confirm the foreground commands have returned; if necessary interrupt your own command using Ctrl+C and record incomplete evidence. Do not kill unrelated processes. Record only sanitized results, tool versions, date/time UTC, exact commands with lab labels, observed exit codes, actual sent/received counts (if available), RTT statistics (if available), hypotheses and limitations. If there was no eligible live run, use `pending` rather than entering invented metrics. No cleanup requiring administrator privileges is needed. Close the dedicated lab terminal after preserving your own evidence.

## 11. Troubleshooting with representative failure cases

The cases below are synthetic examples, not executed observations. They teach interpretation without creating failures on a real network.

| Symptom | What is established | Next safe check |
|---|---|---|
| `socket: Operation not permitted` | Local socket creation was denied; no remote reply test established | Check tool, account and admitted policy; stop active testing; request authorized lab |
| `Name or service not known` / temporary resolution failure | Lookup failed in that invocation, before a usable destination | Reuse Lesson 03; verify local mapping and approved resolver, compare known numerical IP only if authorized |
| `Network is unreachable` | Local send/route selection reported a network error | Inspect family, interface state and `ip route get`; no route changes |
| `Destination Host Unreachable` | An error was reported by a node; read the reporting address | Check intended local route, neighbor state and authorized peer evidence; do not assume the remote host is down |
| 3 sent, 0 received, no other error | No matching replies in the observation window | Verify exact IP/family/scope, route and approved peer policy; use later service-layer tests |
| Some replies missing | Observed partial nonreply fraction | Record counts, timestamps, conditions and uncertainty; compare approved baseline, not increased probe rate |
| `Time to live exceeded` | Lifetime expired along some path or error was reported | Examine route/path evidence in Lesson 06; no assumption of a specific router fault |
| Message too long / Packet Too Big | Size/MTU constraint reported or local send size rejected | Inspect appropriate MTU evidence; defer controlled path-MTU diagnostics |
| Echo replies successful, SSH/HTTPS fails | ICMP succeeded; separate service experiment failed | Inspect authorized port/service and authentication/TLS layers in later lessons |
| Echo no reply, valid HTTPS response | ICMP nonreply coexists with functioning HTTPS in that test | Keep security policy unchanged; do not declare network outage from ping alone |

### 11.1 Diagnostic decision tree

```text
Is the target and scope independently verified?
  no -> stop; obtain authorized inventory
  yes
   |-- tool unavailable or privilege denied? -> blocked local test; no loss estimate
   |-- hostname involved and lookup failed? -> verify NSS/address selection
   |-- route error? -> inspect local address/family/route/neighbor evidence
   |-- ICMP error report? -> identify reporting node; corroborate
   |-- matching Echo replies?
          yes -> record counts and RTT; check actual required service separately
          no  -> record nonreply; do not infer a specific cause
                 use independently authorized service and peer-side checks
```

A result may have multiple relevant symptoms. Do not blindly follow a tree when observations conflict; state the conflicting evidence and what remains unknown. Permission to observe a service does not grant permission to change it. Escalate to the appropriate owner if the required test is outside your boundary.

### 11.2 Worked diagnostic reasoning

**Scenario A:** A controlled workstation experiment shows three Echo Replies from a lab server. An independently supplied service test reports TCP connection refused. Observation: Echo worked; the TCP connection was refused. Hypotheses: intended listener absent, listener bound to a different address, an explicit reject policy, or wrong port. Evidence needed: actual server socket binding, service status and matching authorized policy. Do not restart or kill processes based on this evidence alone.

**Scenario B:** A lab hostname fails lookup, but the known numerical IPv4 peer replies. Observation: a name-based test could not select an address; the numerical test reached an ICMP responder. Hypotheses: wrong local mapping, resolver configuration, different requested family or name policy. Verify using Lesson 03; do not infer that a DNS server is down or that the intended service is healthy.

**Scenario C:** The command returns a raw-socket error. Observation: the environment disallowed the socket. No RTT and no valid loss fraction exist. Proceed with theoretical calculations and inspect permitted local metadata. The live skill remains pending until a suitable lab is available.

## 12. Engineering applications, trade-offs and misconceptions

| Engineering context | Appropriate use of ICMP evidence | Necessary follow-up |
|---|---|---|
| Software/backend engineering | Separate basic IP response from API failures | Required transport and application response |
| Data engineering | Preliminary reachability observation before an authorized transfer | SSH/SFTP/rsync behavior, integrity, throughput and storage |
| DevOps/SRE/platform | Small diagnostic signal during incident triage | Service-specific health, logs, ownership, time correlation |
| ML/MLOps | Observe a training workstation or serving host's authorized network context | Verified SSH, resource/workload status, model/service correctness |
| GenAI/agentic engineering | Distinguish an endpoint path symptom from API-level problems | DNS/TLS/auth, response semantics, latency and cost controls |
| Cloud/AI infrastructure | Distinguish guest network observations from actual application exposure | Provider policy, guest listener, identity and service verification |

ICMP's advantages are low overhead for a few bounded packets, quick feedback and simple statistics. Limitations include network-policy differences, absence of application information, lack of identity verification and measurement variability. More probes cost time and traffic and may distort results; this course deliberately uses small samples rather than production benchmarking. Do not select ICMP as the sole readiness check for an AI API or scheduler.

Common misconceptions to reject:

- "Ping succeeded, so Internet access and every port work." Only a matching Echo exchange was observed from the current context.
- "Ping failed, so the server is offline." Nonreply has multiple causes, including policy and delay.
- "Ping localhost tests the physical network." It normally tests the local stack in the current namespace.
- "`-n` skips all name resolution." It controls reverse display lookup, not resolution of a hostname operand.
- "`-W 1` guarantees the whole command lasts one second." Count, interval, deadline, startup and other factors matter.
- "A permission error is packet loss." It can occur before transmission; no packet-loss denominator exists.
- "RTT/2 is exact one-way latency." Path symmetry and processing assumptions are not established.
- "High RTT proves congestion." Endpoint scheduling, path changes and many other mechanisms can contribute.
- "A zero exit code means zero packet loss." Check the invocation's options and actual statistics.
- "ICMP uses port 7 or port 0." Echo does not use TCP/UDP port semantics; protocol type and identifier are different concepts.
- "A reply proves server identity." ICMP does not cryptographically authenticate the host; SSH/TLS verification remains separate.

## 13. Independent exercises (attempt before requesting solutions)

Use the supplied examples for reasoning; no additional network targets are required. Do not repeat active probes beyond the approved cap. Answers are intentionally not provided here. Use arithmetic, diagrams and independently justified next steps.

1. Draw Echo Request and Echo Reply flows for two isolated peers. Include direction, type, identifier and sequence; contrast the IPv4 and IPv6 variants.
2. Explain the difference between ICMP protocol number, message type and TCP port using your own words.
3. Write a bounded iputils IPv4 loopback command with three requests, numeric display, one-second interval and an outer process time limit. Explain each limit and why the outer process guard is preferred to combining `-c` and `-w`. Do not run until admitted.
4. Design an IPv6 loopback test; specify an observation that must precede execution and what to do if IPv6 is disabled.
5. Compute observed loss for a hypothetical 7 transmitted and 5 received. Explain why it is not necessarily forward-path loss.
6. Given RTTs 6, 8, 10 and 12 ms, compute minimum, maximum, mean, range and population standard deviation. Show units and work.
7. Given a send timestamp of 8.500 s and reply timestamp of 8.537 s, compute RTT in ms. Explain why one-way latency cannot be inferred exactly.
8. A test returns no replies and exit status 1. List three plausible hypotheses, one independent check for each, and explain why no RTT is available.
9. A test returns exit status 2 and a permission error before transmission. Explain what evidence exists and how you would record loss and timing fields.
10. A name-based test fails but a verified numerical address works. Draw the lookup and packet paths; distinguish NSS from DNS; propose a read-only check before remediation.
11. A host replies to ping but the required API returns an unexpected JSON response in a supplied scenario. Explain what each result proves and which later module capability can assess service health.
12. Compare two hypothetical three-probe runs, first 3/3 replies and second 2/3 replies. Explain why this is insufficient to establish a production availability trend.
13. You are in a container and the lab instructions suggest modifying capabilities to permit ping. State your safe course of action and the remaining competency status.
14. Design a private peer experiment on paper: identify authorization, topology, scope, family, limits, expected output, failure interpretation, stop condition and evidence template. Do not execute an unapproved test.

Optional independent practical variant: in a newly admitted learning session, independently choose a single authorized target and family, design the same three-probe limit, execute once, and defend your result without following the guided command verbatim. If restricted, use the conceptual variant and leave execution pending. Do not treat instructor-supplied logs or simulated output as your own measurement.

## 14. Evidence and mastery gate

### 14.1 Evidence record

Use a new entry for each experiment. This template is deliberately blank; populate only from actual evidence or clearly labeled synthetic reasoning.

| Field | Learner entry |
|---|---|
| Evidence ID / UTC time | |
| Environment, namespace context, OS/kernel/tool version | |
| Authorized scope, address family, redacted target | |
| Prerequisite check and safety classification | |
| Prediction and exact bounded command | |
| Actual exit status, wrapper status and relevant stderr | |
| Requests actually sent / distinct replies received | |
| Observed loss, RTT min/avg/max/mdev and units if available | |
| Status (actual / illustrative / blocked / pending) | |
| What is established, what is not established | |
| Hypotheses and next permitted independent check | |
| Cleanup and remaining limitations | |

Never substitute a guessed value for an absent statistic. Preserve no private addresses or unrelated infrastructure records in shared evidence; use consistent labels instead. If your original records contain authorized sensitive values, keep them private according to the lab policy.

### 14.2 File-level readiness (proposed learning checklist)

- [ ] Explain ICMP, Echo, error messages, IPv4/IPv6 distinctions and the relationship to the IP stack without relying on command memorization.
- [ ] Select a bounded compatible command, explain each option, distinguish response wait from deadline and identify wrapper status.
- [ ] Independently calculate sample loss and RTT statistics with correct units and handle a zero-transmission case.
- [ ] Interpret success, no reply, partial reply, name resolution failure, route error and permission denial without asserting unsupported causes.
- [ ] Explain why ICMP is not TCP connectivity, TLS identity, HTTP response validation or application health.
- [ ] Demonstrate a live authorized loopback experiment, capture actual evidence and stop safely. If sockets are blocked, record practical gate pending; conceptual completion does not pass it.
- [ ] Demonstrate or document the IPv6 and private-peer limitations, and retain pending evidence wherever applicable; follow actual lab and stage acceptance rules when available.
- [ ] Complete independent reasoning tasks without full solutions; revisit specific gaps before progressing to dependent practical work.

The checklist is a learning aid, not a replacement for `mastery-assessment.md`, Lab 01 or the Stage 1 mastery contract. No numerical pass threshold is invented here. Learner mastery requires your own evidence, not authoring or reading the file.

## 15. Curriculum handoff

Reuse this lesson's observations in [Lesson 05 — routing diagnosis](05-ip-route-get-default-gateway-and-routing-diagnosis.md), where the kernel's route selection and next-hop evidence are examined more deeply. [Lesson 06](06-traceroute-tracepath-and-mtr.md) introduces path probes and TTL/Hop Limit reasoning; [Lesson 07](07-getent-hosts-dig-host-and-nslookup.md) develops direct DNS diagnosis. Socket and service verification are introduced in SC02 and SC03; compare your authorized ICMP observation with a controlled HTTP test after Lesson 11, rather than prematurely running unfamiliar tools. Later performance lessons distinguish latency, retransmissions, bandwidth and throughput in more depth.

The next scheduled theoretical file is `05-ip-route-get-default-gateway-and-routing-diagnosis.md`. Retain your evidence for `Labs/01-interface-route-and-dns-diagnosis.md`, later service diagnostics and the integrated capstone. If the practical gate is pending, arrange a suitable authorized lab before claiming mastery. No later file or new project structure is introduced by this lesson.
