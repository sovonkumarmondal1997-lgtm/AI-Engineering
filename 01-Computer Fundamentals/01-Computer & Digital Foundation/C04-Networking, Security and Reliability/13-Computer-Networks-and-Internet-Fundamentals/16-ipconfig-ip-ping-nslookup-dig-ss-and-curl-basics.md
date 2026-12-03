# 16 — ipconfig, ip, ping, nslookup, dig, ss and curl Basics

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `16-ipconfig-ip-ping-nslookup-dig-ss-and-curl-basics.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** When a networked application fails, how can I use the least-invasive diagnostic tool to narrow the problem to configuration, reachability, name resolution, transport endpoints, TLS or HTTP, without confusing a symptom with a verified cause?

**Study method:** Predict → inspect → interpret → compare → document → correct. Maintain entry L16 in `learning-notes.md`. All sample outputs and numerical scenarios in this file are synthetic (S), not captured from your machine. Live observations are obtained by you only within the admitted practical scope. No programming, new software, administrator access or cloud account is required.

## 1. Learning objectives and prerequisite readiness

By completion, independently:

- Select and interpret `ipconfig`, `ip`, `ping`, `nslookup`, `dig`, `ss` and `curl` for their intended observations.
- Recognize Windows PowerShell, Linux and macOS command differences; select an installed alternative rather than assuming commands are portable.
- Inspect local configuration and routes without changing them.
- Explain ICMP echo, a DNS query, a local socket-table inspection and an HTTP transfer as distinct operations.
- Interpret flags, addresses, prefixes, route entries, DNS record types, DNS response codes, socket states, HTTP statuses, curl timings and command exit status.
- Distinguish missing software, permission failure, incorrect syntax, protocol error responses and failed communication.
- Perform bounded, authorized loopback and optional public diagnostics; recognize the constraints of each observation.
- Correlate evidence into a defensible diagnosis and preserve a redacted learning record.

### 1.1 Prerequisites

| Earlier learning | Recall before proceeding |
|---|---|
| Modules 11–12 (terminal, shell and runtime) | Terminal versus shell, command arguments, current directory, native exit status, foreground process and Ctrl+C. |
| Lessons 01–04 | LAN/WAN, interfaces, switches, routers, TCP/IP layers and encapsulation. |
| Lessons 05–08 | Addresses, prefixes, loopback, routes, gateways, NAT and DHCP configuration. |
| Lesson 09 | Hostname resolution, A/AAAA/CNAME, TTL, NXDOMAIN and timeout. |
| Lessons 10–11 | TCP/UDP, ports, listeners and established connections. |
| Lessons 12–15 | HTTP statuses, TLS identity, latency and timeouts, firewall and proxy boundaries. |

Readiness check: explain why `127.0.0.1` does not require an Internet connection; what `:8765` identifies in a TCP endpoint; why a DNS answer does not prove an application is reachable; why HTTP 404 is not equivalent to TCP connection refusal. If unsure, revisit the earlier lesson before practical work.

### 1.2 Study scope

Allow approximately 90–150 minutes for theory and guided practice, plus independent work. This is a planning suggestion, not an assessment requirement. The lesson is about observing, not administering, networks. Packet capture, scans, traceroute, remote administration, traffic generation, firewall changes, routing changes and server deployment belong to later learning. Use only a normal authorized user account. Do not install a missing utility, attempt privileged access or change settings to force a passing result.

## 2. The diagnostic problem — a tool answers a particular question

Imagine a local AI development client cannot obtain a response from a service. The message “request failed” does not establish the underlying cause. A missing interface address, unavailable resolver, incorrect port, TLS verification error or rejected application request may all appear to a user as a failure. Changing several settings at once destroys evidence and may introduce a new fault.

Instead, ask a narrow question and choose the observation that answers it. A **diagnostic utility** is a program that exposes information about a component or performs a limited test. Some utilities only read local state; others actually send traffic. An ordinary read-only display is not the same as a network query.

```text
Application process / URL / HTTP / TLS      curl
                    |
Name lookup (when needed)                    nslookup, dig
                    |
Transport endpoints in the local OS         ss, netstat, lsof
                    |
IP reachability / ICMP echo                 ping
                    |
Local interface and route configuration     ipconfig, ip, route, ifconfig
                    |
Link and physical or virtual medium
```

This is a diagnostic map, not a strict protocol stack or universal chronological trace. DNS is an application protocol, ICMP is carried by IP, and curl can involve several layers at once. A proxy, local cache, reused connection or different network namespace can change the real path. A listening socket is local state, not a remote probe.

| Question | Appropriate tool | What it does not prove |
|---|---|---|
| Does the OS show a configured address? | `ipconfig`, `ip addr show`, `ifconfig` | That traffic reaches a remote service. |
| Is there a visible default route? | `route print`, `ip route show`, `netstat -rn` | That the gateway responds or that every destination uses that route. |
| Did an ICMP echo receive a reply? | `ping` | That TCP port 443, DNS or HTTP works. |
| What answer did a DNS resolver provide? | `nslookup`, `dig` | That the application uses the same resolution path or that the address is reachable. |
| Is my TCP service listening locally? | `ss`, `netstat`, `lsof` | That an external client is authorized or that application logic is correct. |
| Did the application transfer complete? | `curl` | That every intermediary and backend is healthy, or that a business transaction succeeded. |

A symptom is something observed; a hypothesis is a proposed explanation; a verified cause requires enough additional evidence to support that explanation. Write them in separate columns. A successful diagnostic is not a universal health certificate.

## 3. Command-line foundations, compatibility and safe boundaries

### 3.1 Anatomy of a command

A command usually consists of an executable name, options and arguments. For example, `ping -c 2 127.0.0.1` means: run the Unix-style ping utility, send a count of two requests, use the numeric IPv4 loopback destination. On Windows use `-n 2` for the count. The same flag may mean something else on a different operating system. Do not copy command prompts, displayed output or a command intended for another shell.

In this lesson, Windows means native PowerShell (not WSL); Linux means a normal POSIX-style shell such as Bash; macOS means Terminal with a POSIX-style shell such as zsh. A WSL terminal follows Linux tool syntax, but its network context may differ from the Windows host. Run the local fixture and client in the same context.

### 3.2 Check availability before investigating

Use `Get-Command` in PowerShell or `command -v` in a POSIX shell. These locate commands without deliberately contacting a remote endpoint. Read the result privately; executable paths can contain personal information.

```powershell
Get-Command ipconfig, ping, nslookup, netstat, route, curl.exe -ErrorAction SilentlyContinue
curl.exe --version
ipconfig /?
ping /?
```

```bash
command -v ip ping nslookup dig ss curl python3
ip -V
ss -V
ping -V
curl --version
```

On macOS use `command -v ifconfig netstat ping nslookup dig lsof curl python3`, `curl --version`, and installed manual pages such as `man ping` and `man lsof` (press `q` to leave the pager). Linux `ping -V` is an iputils example, not a universal macOS flag. For BIND's installed `dig`, `dig -v` reports the version and `dig -h` shows help. Use only commands that are present and approved; help syntax is tool-specific. Do not invoke `nslookup` alone merely to check its version: it may enter an interactive session.

Windows PowerShell has historically provided a `curl` alias on some versions. Use `curl.exe` explicitly to call the native curl executable. A similarly named PowerShell command may return different objects and accept different options.

### 3.3 Exit status is not the same as a protocol result

An operating-system process supplies a termination code to its caller. The exact meaning belongs to the program. Capture it immediately after the command before another native program changes it.

```powershell
ping -n 2 127.0.0.1
$LASTEXITCODE
```

```bash
ping -c 2 127.0.0.1
echo $?
```

In PowerShell, `$LASTEXITCODE` reports the last native program's exit code; it can be stale if a new executable never started. In a POSIX shell, `$?` refers to the previous command or pipeline. Do not pipe the diagnostic into another process and assume the displayed pipeline exit code is the first program's result. Record command-not-found or permission errors as such, not as a network result. The convention of zero for success applies to the utility's own success criteria. For instance, an HTTP 404 can arrive in a successful curl transfer and an NXDOMAIN can arrive in a successful DNS exchange. Read protocol status and exit code separately.

### 3.4 Authorized boundaries

Use your own authorized workstation and private workspace. All local traffic in this lesson targets only `127.0.0.1` and your own confirmed fixture. Public activity, if separately allowed by policy, consists of an ordinary DNS A query for `example.com` using the existing resolver and one small HTTPS GET to `https://example.com/`. Choose one DNS tool, not both, for that live query. These are optional public observations, not a requirement to force success. Do not ping a public host, query arbitrary hosts, use external resolver overrides, scan ports, capture packets, follow arbitrary redirects or perform load tests. Do not release DHCP leases, flush caches, edit routes, modify interfaces, change firewall/VPN/proxy settings, weaken TLS validation or use administrative privileges. If a tool is unavailable, use the supplied synthetic examples and label live evidence unavailable (U). Do not treat a successful synthetic exercise as live verification.

Keep actual identifiers, addresses, DNS domains, proxy settings, process lists and paths private. Record only the necessary redacted observations. Never share API keys, authentication headers, cookies, full interface listings or verbose diagnostic logs. The only exceptions for addresses in shared notes are explicit loopback and deliberately synthetic examples. See the module `README.md` for boundaries and later laboratory instructions.

## 4. ipconfig — inspect local Windows configuration

### 4.1 What it observes and how it works

The Windows IP configuration utility requests information about network adapters and their IP configuration from the local operating system. Its display mode does not require testing Internet connectivity. An interface can hold an IPv4 address, several IPv6 addresses, or no usable address. It may be physical, virtual or disconnected.

```powershell
ipconfig
```

A more detailed display, `ipconfig /all`, may show DHCP status, lease information, DNS server addresses, physical address, host identifiers and other sensitive fields. Use it only if needed and authorized, review privately, and never publish the full output. It is a local read-only display; the slash flags that release or renew a lease or flush DNS are different operations and are outside scope.

### 4.2 Read a simplified sample

**Synthetic excerpt (S), simplified rather than a complete Windows output:**

```text
Ethernet adapter lab-interface:
   IPv4 Address. . . . . . . . . . . : 192.168.10.25
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.10.1
```

| Field | Interpretation |
|---|---|
| Adapter heading | The interface whose configuration is being shown. |
| IPv4 address | The address assigned to that interface in this example. |
| Subnet mask | `255.255.255.0` corresponds to `/24`; the example's prefix is `192.168.10.0/24`. |
| Default gateway | A configured candidate for off-link traffic. The actual routing table determines route selection. |
| Media disconnected (if shown) | The named adapter reports a disconnected condition, not necessarily the entire computer. |
| IPv6 address (if shown) | A separate address family; an address may be link-local, temporary or global in scope. |

An empty gateway field does not establish total loss of networking. Another interface may supply a route, or the device may communicate only on-link. A private address is normal on many networks. A `169.254.x.x` link-local address may indicate an automatic fallback in some configurations; the address alone does not prove a particular DHCP server is broken. Cross-check with the earlier DHCP and routing lessons.

### 4.3 Route information

`route print` displays Windows routing tables. Read only; do not use flags or subcommands that add, remove or flush routes. A simplified route row might show destination `0.0.0.0`, netmask `0.0.0.0`, gateway `192.168.10.1`, interface `192.168.10.25`, metric `25` (all synthetic). The all-zero mask identifies the IPv4 default route. A more specific applicable route can take precedence. Multiple interfaces, policy and metrics affect selection. A route is evidence of local forwarding information, not proof the next hop is alive.

## 5. ip — inspect Linux addresses, links and routes

### 5.1 Mechanism and syntax

The Linux iproute2 `ip` utility interfaces with kernel networking state (commonly through netlink). It can inspect and configure network objects. We use only display subcommands. The same tool also supports state-changing operations, so use the exact command rather than experimenting with verbs.

```bash
ip addr show
ip route show
```

Optional display refinements if the installed tool supports them: `ip -br addr show` provides a compact address summary; `ip link show` displays link state; `ip -6 route show` displays IPv6 routes in the selected table. Do not assume names such as `eth0` or `wlan0` are present. The default routing display is not an exhaustive dump of all policy routing tables or network namespaces.

### 5.2 Read a simplified sample

**Synthetic excerpt (S):**

```text
2: lab0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP
    inet 192.168.10.25/24 scope global lab0
    inet6 fe80::1234/64 scope link
```

`UP` in the interface flags indicates administrative enablement; `LOWER_UP` is a lower-layer readiness indication for applicable interfaces; operational state is separately shown as `state UP`. Virtual devices and drivers can report states differently. `mtu 1500` is an example interface maximum transmission unit in bytes, not a measured path MTU or speed. `inet` and `inet6` identify address families. `scope global` in Linux address display does **not** mean the address is publicly reachable; the example IPv4 address is private. `scope link` limits address use to a link. Do not infer end-to-end success from any of these labels.

```text
default via 192.168.10.1 dev lab0 metric 100
192.168.10.0/24 dev lab0 proto kernel scope link src 192.168.10.25
```

This synthetic route excerpt shows one default and one connected prefix. For destination `192.168.10.90`, the connected `/24` matches; for documentation destination `203.0.113.10`, the default matches if no other applicable route exists. These are paper decisions, not permission to contact those addresses. `dev` names the interface; `via` identifies a next hop; `src` suggests a preferred source address for the route. An observed default route does not guarantee working ARP, Neighbor Discovery, policy, NAT or return routing.

### 5.3 macOS is different

On macOS the corresponding read-only display examples are `ifconfig` and `netstat -rn`, not Linux `ip` commands. `ifconfig` commonly displays IPv4 `inet`, IPv6 `inet6` and link state; netmasks may be hexadecimal. For example, `0xffffff00` is the 32-bit mask `255.255.255.0`, equivalent to `/24`. `netstat -rn` displays numeric routing entries; a `default` entry is a candidate route in the displayed context. Use the installed `man ifconfig` and `man netstat` to confirm the precise format. Alternatively view TCP/IP and DNS details in System Settings → Network → selected service → Details, without applying any changes. macOS also has a differently designed `ipconfig` utility; do not use Windows flags with it.

## 6. ping — limited ICMP echo observations

### 6.1 What happens internally

An ordinary ping sends an Internet Control Message Protocol echo request and waits for a matching reply. IPv4 and IPv6 use the corresponding ICMP versions. The request and reply have correlation fields such as an identifier and sequence number. The utility measures the elapsed round-trip interval; it does not require an HTTP server or use a TCP/UDP destination port.

```text
ping process -> local IP/ICMP stack -> destination IP/ICMP handler
             <- matching echo reply <-
                       RTT
```

For explicit IPv4 loopback, the destination is the local networking stack. No physical cable, access point or Internet routing is necessary. A loopback success establishes that the test received a local echo response under the current conditions. It does not demonstrate physical NIC performance or external reachability.

### 6.2 Bounded command syntax

Windows PowerShell:

```powershell
ping -n 2 127.0.0.1
```

Linux and macOS:

```bash
ping -c 2 127.0.0.1
```

The count flags are platform-specific. Avoid an unbounded ping, flood flags and arbitrary remote destinations. Use Ctrl+C to stop your own command if it does not finish promptly. Windows timeout flags and units differ from Linux and macOS; this lesson deliberately uses only the bounded count and numeric loopback. If ICMP is disallowed or permission is missing, record U or the actual failure and do not elevate privileges.

### 6.3 Interpretation and calculations

**Synthetic summary (S):**

```text
2 packets transmitted, 2 received, 0% packet loss
round-trip samples: 0.4 ms, 0.6 ms
```

For two completed samples, arithmetic mean RTT = `(0.4 + 0.6) / 2 = 0.5 ms`. Missing replies = sent − received, if counting unique valid replies for the test. Observed nonreply rate = `missing / sent × 100%`. If four requests yielded three distinct valid replies, the observed nonreply rate is `1/4 × 100 = 25%`. Do not infer that 25% of all IP packets on a real path are lost: ICMP policy, a delayed reply, endpoint behavior and limited sample size affect this metric. Windows and Unix output formats differ, including time precision and TTL/hop-limit fields. A TTL in a reply is not a direct count of route hops without knowing the initial value and path.

A successful ping says nothing directly about whether a particular port listens. A missing echo reply may result from ICMP filtering, loss, configuration or endpoint behavior; it does not prove the host is down. A hostname-based ping may itself require resolution. Numeric loopback deliberately avoids that dependency. The lab does not require public ping: any remote ICMP scenario below is supplied synthetic evidence only.

## 7. nslookup — query DNS and interpret a response

### 7.1 What it does

`nslookup` is a DNS query utility, not a complete reproduction of every application's host-resolution path. It sends a question to a selected DNS server, typically the configured resolver when no explicit server is supplied. The resolver can answer from cache or obtain information elsewhere. An application's resolution may instead consult a local hosts file, a system service, a cache or its own resolution policy. A proxy may even resolve the destination on behalf of the client.

When the public-query activity is admitted, Windows may use:

```powershell
nslookup example.com
```

This may also be available on Linux/macOS. Choose this or the `dig` command in section 8; do not run both merely to collect more output. The command can make supporting lookups or ask more than one record type depending on implementation. If exact A-only behavior is desired and the installed syntax supports it, use `nslookup -type=A example.com` as the single selected query invocation. The Windows command without a target opens interactive mode; it is unnecessary here. If a command takes longer than approximately 15 seconds, interrupt it with Ctrl+C and record incomplete/timeout rather than repeating it. Do not specify a third-party resolver, alter the configured resolver, or query unrelated internal names.

### 7.2 Read a simplified sample

**Synthetic excerpt (S), not a live answer for example.com:**

```text
Server:  resolver.example
Address: 192.0.2.53

Non-authoritative answer:
Name:    example.com
Address: 192.0.2.20
```

The first `Address` identifies the responding/selected DNS server in this display, not the destination web server. The final address is the example answer for the queried name. The documentation-only addresses in this example are placeholders and must never be used as live targets. A non-authoritative answer is normal for a recursive resolver and does not itself mean incorrect or insecure. If `Server: Unknown` appears, a resolver's reverse-name lookup may have failed; inspect whether the actual forward query produced a useful response instead of assuming DNS is broken. Exact output depends on tool version and resolver behavior.

### 7.3 Different kinds of DNS outcome

| Outcome | Interpretation | Safe next action |
|---|---|---|
| A or AAAA answer | The resolver provided an address record for the query or alias chain. | Record type and outcome, not a fixed IP expectation. |
| NXDOMAIN | A response indicating the queried name does not exist in that DNS view. | Check spelling, suffix and DNS context on paper. |
| NOERROR with no requested records | May be no matching data (NODATA); examine answer/referral/alias context. | Do not infer the entire domain is nonexistent. |
| SERVFAIL | Resolver reports inability to complete the query successfully. | Record result; do not claim a root cause. |
| REFUSED | DNS server declined the requested operation. | Respect the boundary and escalate if authorized. |
| Timeout/no answer | No usable response arrived within the wait; this is not NXDOMAIN. | Stop at the limit; distinguish missing response from a negative response. |

Do not intentionally generate public failure queries. All failure-class examples here are synthetic. DNS response success does not establish application connection success.

## 8. dig — inspect DNS message details

### 8.1 Why use another DNS tool?

`dig`, commonly provided with ISC BIND utilities, exposes DNS message fields useful for precise analysis. It is optional and may not be installed. It uses the configured DNS server by default (implementation-specific fallback if no usable configuration is found); use the command only when you know the existing resolver is approved. Do not install BIND for this lesson. Use `nslookup` or the paper exercise if `dig` is unavailable.

For a single authorized A query on Linux/macOS, the roadmap's syntax is:

```bash
dig +time=2 +tries=1 example.com A
```

`+time=2` sets the per-query timeout to two seconds, and `+tries=1` limits tries per server. It is not an absolute wall-clock cap or a guarantee of exactly one packet: resolver lists, UDP-to-TCP fallback and tool options can affect the exchange. In a normal installed BIND dig, `-r` before these options ignores personal `.digrc` settings; this is an optional reproducibility flag only if compatible with approved policy. Inspect configured options privately; if they would cause extra queries, an unapproved destination or other policy conflicts, stop instead of bypassing policy. Interrupt after approximately 15 seconds if necessary. Do not use trace mode, explicit external server selection, zone transfers or broad queries in this module.

### 8.2 Read the message

**Synthetic excerpt (S), deliberately simplified:**

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4100
;; flags: qr rd ra; QUERY: 1, ANSWER: 1
;; QUESTION SECTION:
;example.com.       IN A
;; ANSWER SECTION:
example.com.  120   IN A  192.0.2.20
;; Query time: 18 msec
;; SERVER: 192.0.2.53#53
```

| Field | Meaning in this example |
|---|---|
| `status: NOERROR` | DNS response code, not a guarantee of an address answer in every response. |
| `qr` | The message is marked as a response. |
| `rd` / `ra` | Recursion desired by the client / recursion available as indicated by the responding server. |
| Question | Name, class and requested type. `IN` is the Internet class. |
| Answer | Owner name, TTL in seconds, class, type and record data. |
| `Query time` | Tool-reported query interval, not an isolated measure of propagation or upstream authoritative time. |
| `SERVER` | Server endpoint used by the query, not the service being investigated. |

An example CNAME chain could contain `api.example. 60 IN CNAME service.example.` followed by `service.example. 120 IN A 192.0.2.20`. This is a paper-only example. The records may be cached independently. The query type A requests IPv4 address records; AAAA requests IPv6 address records. Do not use the sample addresses for any network tests.

### 8.3 TTL and exit status

If an ordinary cached record has remaining TTL 120 seconds when inspected at 10:00:00, its simplified remaining lifetime after 35 seconds is `120 − 35 = 85 seconds` if not refreshed and if no special cache behavior applies. This does not establish the precise time at which all clients will observe a changed record. Multiple caches, per-record TTL and resolver policies matter.

A BIND `dig` exit code of zero indicates receipt of a DNS response under its documented exit convention, including a response with NXDOMAIN. Therefore inspect DNS status and answer sections, not just the process exit code. In common BIND releases, exit code 9 indicates no reply from the server; verify installed documentation. `nslookup` implementations may use different exit semantics. Avoid treating curl, ping and DNS exit codes as interchangeable.

## 9. ss and platform alternatives — inspect local sockets

### 9.1 What the tool observes

The Linux `ss` utility obtains socket information from the local kernel, typically using socket diagnostic interfaces. A socket is an operating-system communication endpoint. `ss` reports local state and does not attempt to connect to every listed port. Its results are specific to the current network namespace, permissions and instant of observation.

```bash
ss -ltn
```

`-l` selects listening sockets, `-t` selects TCP, and `-n` requests numeric addresses/ports rather than name resolution. Optional read-only `ss -tn` shows non-listening TCP sockets; `ss -lun` displays UDP sockets selected as listening/unconnected by the tool, not TCP-style LISTEN state. `ss -p` can report process information when permitted, but it is unnecessary for the required Linux exercise. Do not use socket-destruction options, and do not elevate privileges to obtain other users' process data.

**Synthetic excerpt (S) — simplified Linux display:**

```text
State   Recv-Q Send-Q Local Address:Port  Peer Address:Port
LISTEN  0      128    127.0.0.1:8765      0.0.0.0:*
```

- `LISTEN`: a TCP socket is ready to accept incoming connections at its bound endpoint, subject to operating-system behavior and policy.
- `127.0.0.1:8765`: numeric IPv4 loopback address and local port. This is the endpoint that matters for this exercise.
- `0.0.0.0:*` in the peer column is an unspecified peer in this listener display; it does not mean the server is bound to every local interface. Inspect the **local** column.
- `Recv-Q` and `Send-Q`: queue-related quantities whose interpretation depends on socket state and tool implementation. For Linux TCP listeners they describe current queued connections and a backlog limit in typical displays, not application request latency. For established sockets they concern queued data. Do not compare the columns across states as if they represented one universal measure.

An accepted TCP connection might appear as the following synthetic row in a non-listener inspection:

```text
ESTAB   0      0      127.0.0.1:8765      127.0.0.1:51001
```

A different client can use `51002`; both can share the server's local port with distinct endpoint tuples. The listening socket and accepted connections are separate socket objects. A very short request may complete before a second terminal can observe `ESTAB`. This is not evidence of a failed connection. After closing, `TIME-WAIT` may remain; it is not a listener.

### 9.2 Windows and macOS alternatives

| Platform | Command | How to read the relevant row |
|---|---|---|
| Linux | `ss -ltn` | TCP `LISTEN`; inspect local address and port. |
| Windows PowerShell | `netstat -ano -p tcp` | TCP `LISTENING`; inspect local address, port and PID. This TCP selection is sufficient for the IPv4 fixture. |
| macOS | `lsof -nP -iTCP:8765 -sTCP:LISTEN` | Select TCP port 8765 and LISTEN state; inspect address and process privately. |

`netstat -ano` in Windows displays active connections/listeners (`-a`), numeric endpoints (`-n`), and process identifiers (`-o`); the additional `-p tcp` selects the protocol. The Windows option syntax does not transfer directly to macOS or Linux. A synthetic Windows row is `TCP 127.0.0.1:8765 0.0.0.0:0 LISTENING 4100`. The last field is a hypothetical PID. A macOS synthetic lsof name field might be `127.0.0.1:8765 (LISTEN)`; `-n` and `-P` suppress hostname and service-name conversions. If a macOS command shows no matching entries, distinguish no visible match from incomplete permissions/tool errors; do not interpret a nonzero exit code alone as proof of absence.

For the fixture verify its own exact bound address and port, not merely the presence of a matching number. Inspect both IPv4 and IPv6 if assessing whether a chosen port is occupied; the platform's read-only socket displays and permissions may be incomplete. For example, use Windows `netstat -ano` to review both families privately. The actual bind result is decisive for whether the fixture can start. Do not stop another process if a collision occurs. If the bind scope or ownership cannot be confirmed, stop your own fixture and mark the live test unavailable. A local listener cannot prove that a remote client can reach it: binding, route, firewall and application permissions are separate boundaries.

## 10. curl — inspect an application transfer

### 10.1 What curl does internally

curl is a command-line client built on a transfer library. For a typical fresh direct HTTPS request it resolves a name (if needed), establishes a connection, performs TLS negotiation with service-identity validation, sends an HTTP request and receives a response. HTTP/3, proxying, connection reuse, cached DNS and other implementation details can change the sequence. For a numeric loopback plain HTTP request the ordinary destination name lookup and TLS negotiation are not needed.

```text
curl -> destination selection -> transport connection
     -> TLS (for HTTPS) -> HTTP request -> response headers/body
     -> transfer result, exit status and optional timing summary
```

The URL specifies the scheme, hostname/address, optional port and resource path. By default an ordinary HTTP invocation with no data or method override makes a GET. Use the exact URLs below. The fixture deliberately serves only a synthetic file and is not a production service.

### 10.2 Core flags and why they matter

| Option | Purpose in this lesson |
|---|---|
| `--version` | Identify installed executable and supported features. |
| `--disable` | As first option, skip default curl configuration file; used only for the approved direct loopback exercise. |
| `--noproxy '*'` | Do not use a proxy for this exact numeric loopback test; never apply to public egress here. |
| `--connect-timeout 3` | Bound the connection phase, including applicable resolution and handshakes. |
| `--max-time 10` | Bound the operation time; not the same as the connection-phase limit. |
| `--include` | Include response headers in displayed output along with body. |
| `--silent --show-error` | Suppress progress display while retaining error messages. |
| `--output local-body.txt` | Save response body to a named file; use a new file in a private notes folder. |
| `--write-out` | Print selected transfer metadata after the operation. |
| `--max-filesize 65536` | Limit the public transfer where supported; enforcement varies by curl version and whether size is known. |

The exact shell matters: single quotes protect `*` and the timing format in POSIX shells and PowerShell. Do not copy these examples directly into Windows Command Prompt, whose quoting and percent handling differ. Windows uses `curl.exe` in place of `curl`. Check `curl --help all` or the installed manual when available; do not silently drop the required timeout or verification controls if the installed version differs.

For the **approved running loopback fixture only**, use:

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/index.html
```

The `--disable` and `--noproxy` flags are restricted to the direct same-host exercise and must be consistent with your policy. If not permitted, do not use them and do not improvise an alternate path; mark the live exercise pending. Do not use verbose diagnostics here because headers, proxy credentials and other metadata can be sensitive. Do not disable TLS checks or automatically follow redirects on public requests.

### 10.3 Read protocol status and tool exit separately

**Synthetic response (S), selected fields:**

```text
HTTP/1.0 200 OK
Content-Type: text/html
Content-Length: 14

network-lab-ok
```

The 14-byte marker assumes exactly the ASCII string with no newline. An editor may append a newline or use a different encoding, which changes body size; verify the actual marker rather than requiring exactly 14 bytes in every environment. The server's HTTP version and headers can vary. A 200 status is evidence of an HTTP success response, not proof of every business requirement. A missing file in the fixture should produce HTTP 404. Because we do not use curl's fail-on-HTTP-error option, a completed 404 can have exit 0. If the fixture is stopped, the connection may fail before any HTTP status exists.

| curl exit code | Typical documented meaning | What to check rather than assume |
|---:|---|---|
| 0 | Transfer completed according to curl's success conditions. | Read HTTP status and content separately. |
| 5 | Proxy hostname could not be resolved. | Approved proxy context, not necessarily origin DNS. |
| 6 | Hostname resolution failed. | Name and resolution path; do not change resolvers. |
| 7 | Connection could not be made. | Correct address/port, own listener, policy and exact error. |
| 22 | HTTP error detected with fail-on-error behavior enabled. | HTTP status and curl options; not expected in the plain local GET example. |
| 23 | Local write failure. | Output path/permissions; not necessarily a network fault. |
| 28 | Operation timeout. | Limit and timing fields; distinguish phase without assigning cause prematurely. |
| 35 | TLS connection/handshake failure. | Stop; examine sanitized error and approved support path. |
| 60 | Peer certificate verification failure. | Stop; identity, trust, clock or policy may matter. Never bypass. |
| 63 | File-size limit exceeded. | Record the enforced transfer boundary; do not raise it merely to force completion. |

These are selected curl codes, not a universal exit-code registry. The write-out field `http_code=000` (or `status=000` using our chosen label) represents no received HTTP response code in that report; 000 is not a server HTTP status. A nonzero exit code can coexist with an HTTP status, for example when response headers arrive but body transfer fails. Always record the exact output and exit code.

### 10.4 Cumulative time fields

For an approved fresh loopback request, from the private notes directory (not the served directory):

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --silent --show-error --output local-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total}\n' http://127.0.0.1:8765/index.html
```

The values are cumulative elapsed seconds from the beginning of the transfer, not independent durations to add together. `time_namelookup` marks completion of name lookup or associated setup; `time_connect` marks connection completion to the remote host or proxy; `time_appconnect` marks completion of applicable secure negotiation; `time_starttransfer` marks first-byte arrival; `time_total` marks completion of the operation. Plain HTTP has no TLS phase. A zero value can mean an absent or incomplete phase, not that a remote handshake succeeded instantaneously.

**Worked example — synthetic direct HTTPS timings (S):**

| Field | Seconds |
|---|---:|
| Name lookup | 0.020 |
| Connection | 0.070 |
| TLS | 0.120 |
| First byte | 0.200 |
| Total | 0.240 |

Under the stated assumptions of a fresh direct TCP/TLS connection and ordinary sequential phases, approximate connect interval = `0.070 − 0.020 = 0.050 s = 50 ms`; TLS interval = `0.120 − 0.070 = 0.050 s = 50 ms`; subsequent wait to first byte = `0.200 − 0.120 = 0.080 s = 80 ms`; remaining transfer = `0.240 − 0.200 = 0.040 s = 40 ms`. Total = 240 ms, not the sum of the five cumulative fields. The 80 ms includes network and client/server processing; it is not a direct measurement of inference time. The remaining transfer is not pure physical link capacity. Reuse, proxies, redirects and failed phases invalidate simple subtraction assumptions. See lesson 14 for broader measurement interpretation.

## 11. Evidence-based troubleshooting and engineering applications

### 11.1 A diagnostic decision table

| Symptom or observation | Plausible explanation | Next least-invasive action | Unsupported conclusion to avoid |
|---|---|---|---|
| `dig` not found | Optional software missing or path issue | Check availability; choose installed `nslookup` or synthetic case | DNS server is down |
| One interface disconnected | That interface lacks link | Inspect configuration of relevant authorized interface | Entire workstation offline |
| No displayed default route | No default in the displayed table/context | Consider on-link destinations and other contexts; record | Every remote route is absent |
| Loopback ping replies | Local ICMP worked | Inspect own listener for a service question | Internet and HTTP are working |
| DNS NXDOMAIN | Negative answer in resolver view | Review spelling and DNS context on paper | No network packets could be delivered |
| DNS timeout | No usable DNS reply in time | Record local configuration and exact outcome; stop at limit | Name does not exist |
| TCP listener bound to loopback | Local-only listening endpoint | Use exact numeric loopback for own fixture | Anyone can connect remotely |
| curl exit 7, no HTTP status | Connect failure | Check own service and address/port | Remote machine certainly down |
| curl exit 28 | Operation exceeded limit | Compare applicable time fields, record elapsed phase | Firewall definitely dropped packets |
| TLS verification failure | Identity/trust problem possible | Stop and escalate through approved process | Disable verification to repair |
| HTTP 404, exit 0 | HTTP component returned not-found response | Check fixture path or authorized application evidence | DNS or TCP failed |
| HTTP 200, wrong body | HTTP success but application result differs | Compare expected contract and response content | All business logic correct |

The order is adapted to the symptom. For numeric loopback, do not investigate public DNS. For an HTTP 404, first confirm the expected request path and responding component; repeated ping or route changes would not address the observed error. For a remote HTTPS failure, a policy-compliant client request may yield stronger service evidence than a separate ICMP test, particularly if echo is not allowed. Do not test every layer blindly. The safest next action can be to stop and hand off to an authorized owner.

### 11.2 Required integrated reasoning case

**Synthetic supplied evidence (S):** An approved DNS query for a named service has an address answer, a supplied ICMP diagnostic records no echo replies, and a verified HTTPS request to that same service name returns HTTP 200 with the expected response. No actual remote ping is required or permitted in this lesson.

Interpretation: DNS answered in the query's resolver context. The HTTPS request succeeded under its client configuration, including its applicable certificate verification. The lack of ICMP reply is compatible with this result because echo and HTTPS exercise different protocols and possibly different paths/intermediaries. ICMP filtering is one hypothesis, not a demonstrated cause. We cannot infer that every service, route, address family or origin backend is healthy, or that the application used the same DNS answer. The evidence supports the specific HTTPS transaction, not a claim about the entire host.

### 11.3 Industry relevance

| Engineering setting | Example use | Trade-off or limitation |
|---|---|---|
| Local AI development | Verify that an inference API listens at its intended loopback endpoint before debugging client code. | Listener does not prove model readiness or authorization. |
| Data engineering | Distinguish DNS lookup failure from HTTP response failure when a pipeline calls a service. | A cached or proxied lookup may differ from a separate DNS tool. |
| DevOps and SRE | Build an incident timeline with local state, exact status and transfer timings. | Diagnostic snapshots can become stale; avoid collecting unrelated private data. |
| Cloud and distributed systems | Identify the scope of a client, a service port and a gateway response. | Local socket tools cannot reveal another host's state without authorized evidence. |
| AI cost and performance engineering | Separate connection setup, wait to first byte and response transfer when reasoning about API latency. | Client-side timing is not model compute time, token usage or billing by itself. |
| Customer solution delivery | Report an observed problem and a bounded next action instead of changing customer infrastructure. | Permission and evidence limitations may prevent immediate causal confirmation. |

## 12. Guided practical activity — a minimal layered investigation

**Purpose:** connect the seven utilities to actual observation categories; reproduce known local outcomes; classify an authorized public attempt if permitted. This is lesson-level practice, not the formal laboratory or project. Do not count it as independent lab evidence later. Use synthetic fallback if execution is unavailable.

### 12.1 Preflight and platform matrix

Confirm permission, existing tools, a normal user account, private workspace and same networking context for both terminals. Read the applicable local help first. If a command is missing, do not install it. Use the following matrix; each cell is an alternative for one task, not a requirement to run every command on multiple operating systems.

| Task | Windows PowerShell | Linux | macOS |
|---|---|---|---|
| Local addresses | `ipconfig` | `ip addr show` | `ifconfig` |
| Local routes | `route print` | `ip route show` | `netstat -rn` |
| Loopback echo | `ping -n 2 127.0.0.1` | `ping -c 2 127.0.0.1` | `ping -c 2 127.0.0.1` |
| Optional permitted DNS query | `nslookup example.com` | `dig +time=2 +tries=1 example.com A` or `nslookup example.com` | Same as Linux if installed |
| Own TCP listener | `netstat -ano -p tcp` | `ss -ltn` | `lsof -nP -iTCP:8765 -sTCP:LISTEN` |
| HTTP client | `curl.exe` | `curl` | `curl` |
| Last native exit status | `$LASTEXITCODE` | `echo $?` | `echo $?` |

macOS alternatives are conditional on availability and local help. Windows `netstat -ano` can be used for broader preflight inspection if needed; do not publish the listing. If public DNS access is forbidden, mark that activity U and continue with the local fixture; public HTTPS admission is a separate decision. If a shell command hangs beyond the stated limit, stop only your own foreground process.

### 12.2 Phase A — inspect, predict, optionally resolve

1. Inspect local addresses and routes using the selected matrix cells. Privately identify loopback (if displayed), one relevant ordinary interface, its address family/prefix and whether a default route is displayed. A Windows `ipconfig` display may not show loopback; record not displayed rather than claiming it is absent. Do not publish real addresses.
2. Predict what the two numeric loopback pings should establish; run the bounded command if authorized. Record the actual reply count and times if available, and the exit code immediately. If no replies arrive or the tool is blocked, do not change permissions or configuration.
3. If policy permits ordinary public DNS, choose one approved lookup for `example.com` from the matrix, using the already configured resolver. Record answer type and status or exact error, not a fixed IP. Stop after approximately 15 seconds if needed; no retries to force success. If blocked, analyze the synthetic DNS example from section 8 instead. A successful query need not be followed by a public connection; the later HTTPS step is conditional on its own admission.

### 12.3 Phase B — start and observe only your own fixture

1. In your private workspace create a new empty folder, for example `net13-fixture-16`, with a single file named `index.html` containing `network-lab-ok`. Use the existing editor and file manager. Ensure there are no other files (including hidden secrets), symlinks or unrelated content. Never serve a home directory, Downloads or an existing repository. The private notes folder must be separate from the served folder.
2. Use the selected read-only socket display to check port 8765. If occupied, choose an approved unused high port such as 8766 and consistently substitute it throughout all commands and checks. Do not contact or stop an unrelated listener. If unsure, do not start. A preflight check is advisory; the bind can still fail.
3. Open terminal A inside the fixture directory. Verify the working directory (`Get-Location` in PowerShell or `pwd` in a POSIX shell). Use one installed interpreter command only:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Windows PowerShell alternatives: `py -3 -m http.server 8765 --bind 127.0.0.1` or `python -m http.server 8765 --bind 127.0.0.1`. Use an existing trusted Python 3 installation only. Keep your server foregrounded. This is a temporary, non-production fixture. If binding fails, stop; do not alter security settings or kill another process. If you cannot confirm explicit loopback binding, stop your own server immediately. Never bind to a LAN address, wildcard address or forwarded tunnel.

4. In terminal B, within the same networking context and outside the served folder, inspect the exact listener with the matrix. Expected: your TCP listener on `127.0.0.1:8765`, or the approved substituted port. If an unexpected wildcard or ownership ambiguity exists, stop your fixture; no HTTP test is needed. Record only your listener's relevant evidence.
5. If Python is unavailable, use a mentor-provided equivalent local fixture only if its exposure and content are confirmed. Otherwise mark the live exercise U. If curl is missing, a browser on the exact loopback URL may illustrate 200 and 404 (status observable only through available response tools); curl timing and exit-code evidence remain unavailable. Do not install software or bypass policy.

### 12.4 Phase C — compare HTTP success, HTTP error and connection failure

In terminal B, after verifying ownership and bound scope, make these bounded GETs (PowerShell: replace `curl` with `curl.exe`). Local proxy bypass must be expressly permitted; otherwise use the synthetic case only.

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/index.html
```

Record status, marker body match and exit code immediately. Expected: 200, marker present, exit 0. Verify actual result rather than copying expected text. Then request one deliberately missing file on your own fixture:

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/missing.txt
```

Expected: HTTP 404 if missing, exit 0 if the transfer completes. Do not add `--fail`. A completed error response is different from no HTTP response. Record why this numerical destination needs no ordinary DNS resolution.

From the separate private notes directory, choose a new `local-body.txt` output name; do not overwrite unrelated files. Run the timing command from section 10.4 once. Record cumulative times, code, marker and actual byte count if checked privately. No TLS phase is expected. A single tiny loopback transfer cannot benchmark NIC or Internet capacity.

Stop your own foreground server with Ctrl+C in terminal A. In terminal B confirm the selected listener is gone; do not mistake TIME_WAIT for LISTEN. If another process now owns that port or ownership is unclear, do not send a request. Otherwise make the original GET once more. Expected: no HTTP status and nonzero exit (often 7). Record actual result, including any timeout instead. Do not repeat the failure to force a particular code. The port check is a snapshot, not a guarantee against races, so use a private controlled environment and stop if circumstances change.

### 12.5 Phase D — conditional public HTTPS

Only if public egress and the normal trusted client/proxy configuration are authorized, attempt one ordinary HTTPS GET to the documentation domain. The domain is maintained for examples; its web service is best effort and may be unavailable. This activity is not a monitoring benchmark. Privately confirm the existing curl configuration does not add credentials, extra URLs, redirects, retries or other disallowed behavior. If unable to verify the approved configuration, mark the activity blocked. Do not override a required proxy or trust policy. From the separate private notes directory, use a new output filename:

```bash
curl --connect-timeout 5 --max-time 15 --max-filesize 65536 --silent --show-error --output public-body.txt --write-out 'status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total}\n' https://example.com/
```

For Windows use `curl.exe`. No local-only flags, TLS bypass, credential arguments, redirects, or resolver overrides are permitted for this request. If required flags are unavailable, do not weaken them; defer. The maximum size and time limit help bound the operation but are not an assurance of an identical byte cap across older versions, unknown lengths and every network condition. A verified response of any legitimate HTTP status is useful evidence; a failed attempt is also evidence. Record status/exit/phase and stop. Do not follow a 3xx, repeat requests or try another host. If TLS fails, stop without bypass. A proxy may change which connection or name the timing describes. Treat public evidence as pending if the request is not attempted.

### 12.6 Phase E — evidence, cleanup and synthetic fallback

Confirm your own server is stopped and the selected listener is absent. Remove only your own synthetic temporary files if desired; keep a minimal private redacted journal entry. Do not delete unrelated files. No system/network settings should have been changed. Distinguish your own actions from claims about the entire workstation.

Use O for directly observed, I for inferred, S for synthetic and U for unavailable or unperformed. A paper-based inference from supplied synthetic evidence stays synthetic; do not mark it O. In `learning-notes.md` L16 record the following for each selected command:

| Field | Learner entry |
|---|---|
| Date/timezone, OS, tool version | Redacted environment description |
| Prediction and command | Exact approved command, redact real values |
| Actual result and exit code | Minimal relevant observation, or reason U |
| Evidence class | O / I / S / U |
| Interpretation | What this establishes and what it does not |
| Alternative explanation | At least one plausible alternative when diagnosing a failure |
| Next step | Safe bounded test, handoff or stop |

**Synthetic fallback dataset (S) — use for reasoning only:**

| Observation | Example outcome | Interpretation prompt |
|---|---|---|
| Local configuration | Loopback and one ordinary interface shown | Does this prove Internet access? |
| Loopback ping | 2 of 2 replies, mean 0.5 ms | What boundary was tested? |
| DNS lookup | NOERROR, one A answer | Does this prove HTTP service availability? |
| Own listener | `127.0.0.1:8765` LISTEN | Can a different host normally connect directly? |
| Existing GET | HTTP 200, exit 0, marker matches | What is actually verified? |
| Missing GET | HTTP 404, exit 0 | Why are status and exit different? |
| After own server stop | Status 000, exit 7 | What changed relative to 404? |
| Public HTTPS | DNS 0.020 s, connect 0.070 s, TLS 0.120 s, first byte 0.200 s, total 0.240 s; HTTP 200, exit 0 | Compute intervals; do not infer server-only timing. |

Expected reasoning: local state and echo establish limited local observations; the DNS answer establishes a resolver response; the listener's scope is loopback; the GET verifies that the fixture served expected content; the 404 establishes an HTTP response despite resource failure; the stopped-service case indicates a connection problem under the stated synthetic conditions; timings have the interpretation derived in section 10.4. Live observations must be collected independently and never invented to match this table.

## 13. Independent practice

Complete these eight tasks without copying the guided interpretations. All supplied observations are synthetic. Do not reproduce the failure scenarios on public infrastructure. Write predictions and reasoning first, then use the answer guide. If you need to repeat a local practical step for learning, do so only in an authorized new fixture; avoid unnecessary repeat public traffic. The independent lab later has its own evidence requirements.

### 13.1 Exercises

1. **Tool selection.** Select one Windows and one Linux command for each of these questions: assigned addresses, default route, local ICMP reply, DNS A lookup, TCP listener, HTTP response. Explain what each observation cannot establish. Identify which commands actually transmit test traffic.
2. **Configuration interpretation.** A synthetic Windows interface displays `192.168.10.70`, mask `255.255.255.192`, gateway `192.168.10.65`. Compute the prefix and address range. Is `192.168.10.100` within that prefix? Is `192.168.10.130`? Does the gateway address prove the gateway is available?
3. **ICMP reasoning.** A supplied diagnostic sent five echo requests and got four unique replies with RTTs of 20, 25, 35 and 40 ms. Calculate the observed nonreply percentage and mean RTT. Explain two reasons why neither metric establishes HTTP performance.
4. **DNS outcomes.** Four supplied results are (a) `NOERROR` and one A record, (b) `NXDOMAIN` with dig exit 0, (c) no response before timeout, (d) `NOERROR` with no AAAA answer and evidence of no requested data. Classify each. For (a), a cached record has remaining TTL 180 seconds; compute remaining TTL after 65 seconds under the ordinary no-refresh assumption. Explain why the resolver address is not the web server address.
5. **Socket scope.** A local socket table shows `127.0.0.1:8765` in LISTEN, two ESTAB rows on local port 8765 with different peers, and a TIME_WAIT row. How many listening sockets are represented? Which row establishes loopback binding? Can a remote laptop normally connect directly to that listener? Should you stop an unrelated listener to free a port?
6. **HTTP status and exit code.** Interpret four supplied curl outcomes: (a) HTTP 200/exit 0, wrong body; (b) HTTP 404/exit 0; (c) HTTP 000/exit 7; (d) HTTP 200/exit 28 after partial transfer. State what each establishes and what next observation is safe. Never turn off TLS verification or alter firewall settings.
7. **Timing worksheet.** A fresh direct HTTPS transfer reports name lookup 0.015 s, connect 0.045 s, TLS 0.090 s, first byte 0.150 s, total 0.190 s. Compute each approximate interval in milliseconds, including lookup and remaining transfer. Check their sum. Why is the first-byte interval not isolated server processing?
8. **Integrated incident and evidence.** A colleague reports DNS success, no ICMP replies and a verified HTTPS 200 with correct content, while another terminal reports `dig` not found. Explain how all four observations can coexist. Write one journal row for the supplied HTTPS result and one for the missing tool; use S for these supplied scenarios. Name a safe next step if the business client still fails and distinguish that proposed action from an observed root cause.

### 13.2 Answer guide

**1.** Windows: `ipconfig`, `route print`, `ping -n 2 127.0.0.1`, `nslookup example.com` (or installed A-only variant), `netstat -ano -p tcp`, `curl.exe` with the bounded approved request. Linux: `ip addr show`, `ip route show`, `ping -c 2 127.0.0.1`, `dig +time=2 +tries=1 example.com A` if installed, `ss -ltn`, `curl` with the bounded approved request. The first two and the socket listing read local state; ping and the DNS query send test traffic; curl performs an application transfer. A tool can additionally perform resolution if numeric display is not requested or local configuration differs. Limitations: assigned address does not prove routing, route does not prove forwarding, echo does not prove HTTP, DNS does not prove connection, listener does not prove remote access, and HTTP response does not prove business correctness. Public query and transfer require admission.

**2.** The mask has 26 leading one bits. The block size in the last octet is `256 − 192 = 64`. Address .70 lies within .64–.127, so the prefix is `192.168.10.64/26`. Ordinary subnet host range .65–.126; .100 is a member and .130 is not. The .65 gateway lies in the range, but its configured address is not evidence that it is operational. No actual packets were tested.

**3.** Nonreply rate `1/5 × 100 = 20%`. Mean of the four received RTTs `(20 + 25 + 35 + 40)/4 = 30 ms`. These are a small sample of ICMP outcomes. ICMP policy can differ from application traffic, and HTTP includes connection/application processing and possibly TLS. Missing replies are not included as zero RTT samples.

**4.** (a) Resolver returned requested data; (b) a negative name response was received, so process success is compatible with NXDOMAIN; (c) no usable DNS reply, not NXDOMAIN; (d) requested IPv6 data is absent in the supplied context, not necessarily the entire name. Remaining TTL = `180 − 65 = 115 seconds`. The resolver provides answers; the answer data names an address of the queried service or alias target, not inherently the resolver itself.

**5.** One represented listener, two established connections and a closing-state row. The LISTEN local column gives `127.0.0.1:8765`; another host's own loopback is a different network stack. The two ESTAB rows use different endpoint tuples. TIME_WAIT is not LISTEN. Do not stop another process; choose an approved unused port or defer.

**6.** (a) HTTP and transfer succeeded but the body fails the expected application contract; check the expected content and responding component. (b) Completed HTTP response indicating missing/not-disclosed target; check the exact path. (c) No received HTTP status and connection failure; inspect the own listener/address and exact error. (d) A 200 header/status arrived, but the operation timed out; verify the transfer limit, body completeness and timing. A successful status alone is insufficient. None of these outcomes uniquely identifies a firewall problem.

**7.** Lookup = 15 ms; connection interval = 45 − 15 = 30 ms; TLS = 90 − 45 = 45 ms; subsequent first-byte wait = 150 − 90 = 60 ms; remainder = 190 − 150 = 40 ms. Sum = 190 ms. The first-byte wait can contain request transmission, server/intermediary work, response travel and client processing. A proxy, reused connection or other changed assumption alters these interpretations.

**8.** The DNS resolver answered in one context, ICMP did not yield a reply under its policy, and the HTTPS transaction succeeded in its client context. The other terminal lacks a tool; its condition does not invalidate existing DNS evidence. Example journal entries: S — HTTPS 200 with expected content, specific transaction supported, other services unknown; S — command not found, utility availability failure, DNS health unknown. If the business client still fails, compare its authorized endpoint, proxy configuration and exact sanitized application error against the successful observation; escalate if permission is lacking. This is a proposed next action, not a verified cause. Do not reproduce public echo failures.

## 14. Common misconceptions and corrections

| Misconception | Correct reasoning |
|---|---|
| All command flags are portable. | The OS, installed program and shell determine syntax and behavior. |
| `ipconfig` is Windows `ip` with identical options. | They expose related configuration concepts through different utilities. macOS has its own conventions. |
| A configured interface proves Internet access. | Configuration is local state; route, policy, transport and application conditions still matter. |
| `scope global` means publicly reachable. | Linux scope is not a global Internet reachability guarantee. |
| A default route proves the gateway works. | It is routing information, not a successful packet exchange. |
| Ping tests port 443. | Echo tests ICMP, not TCP or UDP port availability. |
| Ping failure proves the server is down. | Filtering, loss, permissions, response behavior or other factors can explain no reply. |
| Ping success proves an API is healthy. | A local or remote echo reply is not an HTTP/application result. |
| No DNS response means NXDOMAIN. | A timeout differs from a negative DNS response. |
| A DNS A answer proves the application used it. | Application resolution, proxy and caching paths may differ. |
| Non-authoritative means incorrect. | A recursive resolver commonly returns non-authoritative data. |
| A DNS utility's exit 0 means a usable IP. | A received negative DNS response can satisfy the tool's own success convention. |
| `ss` scans a network. | It observes sockets in the local OS context. |
| A wildcard peer field proves wildcard local binding. | Inspect the local address column. |
| An established row is another listener. | It represents a different socket state and endpoint tuple. |
| `curl` and `curl.exe` always invoke the same thing in PowerShell. | An alias or function may shadow `curl`; use the native executable explicitly. |
| HTTP 404 always makes curl exit nonzero. | Default curl may successfully transfer an HTTP error response. |
| HTTP 000 is a server error code. | It indicates that curl's report has no received HTTP response code. |
| HTTP 200 guarantees body completeness and business correctness. | Verify exit status and the expected payload/operation separately. |
| A missing tool is a networking failure. | The utility may never have run. Use an approved installed alternative. |
| Add all curl timing fields together. | The fields are cumulative; subtract only under suitable phase assumptions. |
| A certificate error should be bypassed for troubleshooting. | Stop and diagnose through approved channels; never weaken validation. |
| Redacted sample output counts as actual evidence even if not run. | Label illustrative/synthetic and unavailable separately; only observed results are O. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes questions

1. Which tool would you select to inspect Windows IP configuration and which for Linux? What do their outputs not prove?
2. What is a default route and why does a displayed route not prove Internet reachability?
3. Explain Windows and Linux count flags for a two-request numeric loopback ping. What does a reply establish?
4. Why can an HTTPS request work while ICMP echo receives no reply?
5. Explain the difference between system name resolution and a direct `nslookup` or `dig` query.
6. How do NXDOMAIN, NOERROR with no requested data, SERVFAIL and timeout differ?
7. What do TTL, record type and resolver endpoint mean in a dig answer? Why inspect DNS status even when the exit code is zero?
8. Identify the Linux listener command and the Windows/macOS alternatives. What is the difference between a local listener and an established TCP connection?
9. What is the difference between a curl connection timeout and an overall transfer timeout? Why use a numeric loopback URL locally?
10. How can HTTP 404 have curl exit 0? How is that different from a connection failure with status 000?
11. Calculate the nonreply rate for three replies out of four probes. Given total time 0.125 s and first-byte time 0.100 s, calculate the remaining transfer interval in ms.
12. Describe the safety boundaries, cleanup and evidence labels for the guided activity. What should you do if a tool is unavailable or certificate verification fails?

### 15.2 Answer cues (consult only after attempting)

1. `ipconfig` and `ip addr show`; local addresses do not establish external reachability.
2. A fallback prefix such as IPv4 `/0`; more specific applicable routes and policy matter, and the actual path is not measured by displaying a route.
3. Windows `-n 2`, Linux `-c 2`; local ICMP reply, not HTTP or external connectivity.
4. Different protocols, policy, endpoints and possible intermediaries; no demonstrated cause from the symptom alone.
5. Application/system resolution may use local sources, different caches and policies; direct DNS tools query a DNS server.
6. Name-negative response; successful DNS status without requested data (inspect context); server failure response; no usable reply in time, respectively.
7. Cache lifetime in seconds; e.g. A/AAAA record type; queried DNS server rather than destination service. Exit 0 can mean a response was received, including NXDOMAIN.
8. `ss -ltn`, `netstat -ano -p tcp`, `lsof -nP -iTCP:8765 -sTCP:LISTEN`; listener awaits incoming TCP connections, established socket represents a particular connected endpoint pair.
9. Connection phase limit versus entire operation limit; explicit numeric address avoids ordinary hostname resolution and IPv6 ambiguity for this local fixture.
10. HTTP error status can be transferred successfully; no received HTTP code plus connection error is a different boundary.
11. `1/4 × 100 = 25%`; `(0.125 − 0.100) × 1000 = 25 ms`.
12. Authorized context; loopback-only synthetic fixture; bounded optional example-domain query/GET; no config changes or bypass; stop own process and verify cleanup; O/I/S/U; use fallback and label unavailable, or stop and escalate TLS error.

### 15.3 Mastery checklist

- [ ] I can choose the correct diagnostic utility for each observation category and explain its mechanism and limitations.
- [ ] I can use the matching platform command syntax and capture native exit status correctly.
- [ ] I can interpret address, prefix and route observations without assuming reachability.
- [ ] I can distinguish an ICMP echo result from DNS, TCP and HTTP results.
- [ ] I can interpret DNS answer, negative response and timeout, including exit-code limitations.
- [ ] I can identify my own loopback TCP listener and distinguish it from established/closing connections.
- [ ] I can explain HTTP response code, curl exit status, cumulative timings and content verification separately.
- [ ] I can complete the non-invasive local activity safely or explicitly identify the unavailable live steps; I never claim a synthetic activity was observed.
- [ ] I can explain the supplied DNS-success / ICMP-no-reply / HTTPS-success case with alternatives and no unsupported cause claims.
- [ ] I have a redacted L16 entry, independently answered questions, corrected misconceptions and recorded my own fixture cleanup if run.

Suggested formative target: at least 10 of the 12 questions answered independently and accurately, every missed answer corrected and reassessed with a fresh example, and all applicable safety gates met. This is a lesson-level checkpoint, not the official module/project acceptance contract. Mark live practical requirements pending when blocked; a paper explanation does not substitute for later required live lab evidence. If a tool is missing or the environment is restricted, keep that limitation in the journal and continue conceptual remediation without weakening controls. A safety violation, fabricated evidence or incorrect binding requires stopping and remediation before another run.

## 16. Summary and next learning boundary

`ipconfig` and `ip` expose local IP configuration, `ping` measures a specific ICMP exchange, `nslookup` and `dig` expose DNS responses, `ss` and its platform alternatives expose local socket state, and `curl` exercises application transfers and reports results. These tools are complementary, not interchangeable. Read-only state is not the same as active probing. A command result has an explicit scope, timing, platform, policy and evidence class. Distinguish a tool's exit status from a protocol status and from the business outcome. Choose the least-invasive relevant observation before drawing a conclusion or escalating.

The next theoretical lesson is `17-tcp-handshake-flow-control-and-congestion-control-intuition.md`. It deepens the transport mechanisms already introduced in lessons 10, 11 and 14; it is not necessary to capture packets to learn the model. Keep detailed packet capture, remote network diagnosis, network reconfiguration, advanced Linux networking, production tuning and security administration for the appropriate later curriculum. The formal guided laboratory and independent lab follow after the theory sequence. Complete the present learning record before advancing.
