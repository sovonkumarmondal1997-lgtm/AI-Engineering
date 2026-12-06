# 30 — Network Capture with tcpdump on Authorized Lab Interfaces

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC07-Network-Capture-Performance-and-Container-Networking/`  
**Original lesson:** 30 | **Scheduled file:** 32/57  
**Learning level:** beginner to advanced foundational diagnostic awareness  
**Suggested study time:** 2–3 hours, excluding VM setup and remediation.

## 1. Purpose and learning outcomes

So far you have inspected interfaces, routes, listening sockets, HTTP requests, SSH sessions and firewall policies. Each tool answers a different question. A packet capture adds a time-ordered observation of selected network traffic at a particular observation point. It helps you investigate what happened between endpoints rather than simply reporting that a command succeeded or failed.

Imagine that an engineering workstation cannot reach a private model inference service. The service owner says that the process is running. The client reports a timeout. These facts do not establish where communication failed. An authorized, narrowly filtered packet capture can help distinguish a missing connection attempt, unanswered connection attempt, transport rejection and a successful transport exchange followed by an application problem. It cannot establish the cause of every failure on its own.

By the end of this lesson you should independently be able to:

- Explain the purpose, architecture and limitations of tcpdump and libpcap.
- Select the correct interface, address family, protocol, host, direction and port for a specific authorized diagnostic question.
- Explain packet headers, payloads, captured lengths, timestamps, TCP flags and basic sequence/acknowledgment relationships.
- Execute count-limited, time-limited captures of synthetic traffic in a disposable laboratory; stop safely and interpret the result.
- Save a tiny capture privately when needed, read it offline without elevated privileges, and handle it as sensitive data.
- Distinguish capture loss, apparent retransmission, network packet loss, application correctness and diagnostic uncertainty.
- Correlate a capture with socket, route and HTTP evidence without unnecessarily changing network configuration.
- Identify the limits of capture placement, encryption, fragmentation, hardware offloading and platform compatibility.

Scope: packet capture for foundational Linux operations, not network forensics, intrusion detection, traffic decryption, unauthorized interception, high-volume monitoring or advanced protocol analysis. The next lesson owns quantitative network-performance analysis; later lessons own iperf3 and container-network configuration.

## 2. Prerequisites and study method

| Prior learning | Required transfer to this lesson |
|---|---|
| Computer and Digital Foundation, networking and security | Explain encapsulation, interface, IP address, TCP/UDP, port, confidentiality and authorization. |
| Linux stage overview | Establish an admitted lab, limits, command safety, evidence and escalation. |
| Module 01, command-line fundamentals | Quote shell arguments, use redirection and exit status, understand Ctrl-C and foreground commands. |
| Module 02, system administration | Understand permissions, least privilege, process ownership and isolation. |
| Module 03, text/data processing | Minimize logs, protect private files, distinguish evidence from interpretation. |
| SC01 lessons 01–07 and 29 | Identify the relevant interface and route; distinguish IPv4/IPv6 and name resolution. |
| SC02 lessons 08–10 | Identify listeners, TCP state and UDP limitations. |
| SC03 lessons 11–16 | Distinguish TCP connectivity, HTTP behavior and TLS protection. |
| SC06 lessons 28, 36, 37 | Understand filtering and management-access preservation; do not change firewall policy for capture. |

Admission questions: Why is `127.0.0.1` different from a server's private NIC address? What is the difference between a TCP listening socket and a successful HTTP response? Does owning a VM necessarily authorize capture of traffic belonging to another person? Can an HTTPS response be validated by seeing a TCP ACK alone? If you cannot answer, revise the relevant lesson before executing commands.

Use this rhythm: understand → identify the question → predict matching traffic → consult installed manual → execute a bounded guided exercise → compare observations with independent evidence → attempt an independent variant → clean up → review. The examples below are documented behavior or illustrative/expected results unless you record your own observation. Do not copy expected output into an actual-results record.

## 3. What a packet capture observes

A network application writes data to a socket. For typical HTTP over TCP over IPv4 on Ethernet, the network stack represents that data at several layers:

```text
Application message (HTTP request or response)
         ↓
TCP segment: TCP header + application bytes
         ↓
IPv4 packet: IP header + TCP segment
         ↓
Ethernet frame: link header + IP packet (+ link trailer on wire)
         ↓
Network medium
```

This is a teaching model. Actual link formats vary; loopback has no physical Ethernet transmission, VLAN tags can add headers, IP options and IPv6 extension headers change offsets, and a single application message may span several segments. Conversely, one segment may contain multiple logical application pieces. Capture tools need the link type to interpret packet bytes correctly. Physical-layer symbols, hardware-generated checksums/trailers and preambles are not necessarily recorded.

A **header** contains protocol-control fields: IP addresses, protocol identifiers, TCP ports, flags, sequence numbers, and so forth. **Payload** is data carried by a particular protocol. What is payload at the IP layer includes TCP headers; the TCP payload contains bytes from a higher layer. A packet's total size is not synonymous with the number of application bytes.

A **capture** is a copy of bytes and timing metadata made available at an observation point. tcpdump is not a proxy and does not need to accept connections to the observed service. Merely capturing packets does not normally block them or change firewall policy. Capture does, however, consume resources and may expose information. Treat it as a sensitive privileged observation, not a harmless ordinary command.

## 4. How tcpdump and libpcap work

```text
Controlled client/server communication
              ↓ (selected interface, capture point)
Linux network stack / driver / packet-capture mechanism
              ↓
libpcap: capture interface, filtering, buffered packet delivery
              ↓
tcpdump: packet decoding and formatting OR binary savefile
              ↓
Sanitized observations + independent service evidence
```

libpcap provides a portable packet capture API, filter language and savefile support. On Linux, capture commonly uses packet sockets and kernel-supported filtering/buffering; details depend on the implementation and device. A capture filter is compiled to an appropriate packet-matching program (commonly classic BPF for this API). Filtering is typically applied as early as the capture mechanism allows, often in the kernel, to reduce copies and work in user space. tcpdump interprets the retained bytes according to protocol and link type.

Do not confuse a capture filter with a firewall rule: a capture filter selects observations, whereas a firewall rule controls whether traffic is allowed, dropped or rejected. Nor is tcpdump a complete record of all packets on the network. Packet copies may be lost because of capture-buffer exhaustion or incomplete visibility.

**Capture vs offline filtering.** A live filter restricts which packets are delivered to the capture or written to the file. An offline filter selects packets from bytes that already exist in a savefile; it cannot remove data from the original file or restore packets excluded during recording. A text filter such as `grep` applied after tcpdump is even later: it selects printed lines and does not protect the underlying captured content. Start narrow rather than collecting broadly and trying to redact afterward.

## 5. Interfaces and capture vantage points

```text
Same isolated VM:
  client process ── lo (127.0.0.1) ── service process
                        ↑ capture A

Private two-VM network (illustrative addresses):
  client VM .10 ─ private NIC ─ isolated virtual switch ─ private NIC ─ server VM .20
                         ↑ capture B                        ↑ capture C
                                                            ↓
                                                   server network stack
                                                            ↓
                                                       application
```

For loopback-to-loopback traffic, capture `lo` in the same network namespace as the client and service. Capturing the VM's external NIC may show nothing. For a peer-to-peer test, select the actual private interface obtained from verified inventory and route selection, not an assumed name such as `eth0` or `lab0`. A peer VM and a host may see different traffic because they have different interfaces, namespaces, routes and NAT boundaries.

A switch normally forwards unicast frames to the appropriate port. Promiscuous mode can make additional frames visible to an interface if those frames reach it, but it does not automatically make all switch traffic available. Use `-p` (do not request promiscuous mode) in this lesson. It is not a guarantee that no other process has enabled promiscuous mode or that no unrelated packets can arrive. Never use a shared network or wireless monitor mode for these exercises.

A packet observed at an interface may still be dropped by a later firewall or by the protocol stack. Conversely, a packet may be absent at your observation point even if it exists elsewhere. Compare interface placement, directions, address family and routes before drawing conclusions. Packet capture is not proof of what an application received.

Read-only inventory in the admitted guest, as the ordinary learner account:

```bash
ip -br link show dev lo
ip -br addr show dev lo
ip route get 127.0.0.1
readlink /proc/self/ns/net
```

`ip` queries kernel state; the route lookup does not itself send a test packet. `readlink` identifies the current namespace handle; it does not enumerate every namespace. Compare it in both lab terminals. Record the relevant values privately. If working with an approved peer later, perform the equivalent route lookup for its exact inventoried private IP and verify the actual outgoing interface. Do not change an interface or route.

## 6. Safety, lab admission and prerequisites for execution

All live capture exercises in this file take place **only in an isolated disposable Linux VM** controlled by you or your instructor. Use a local hypervisor console, not a production SSH session. Disconnect unnecessary virtual adapters and do not bridge to the real LAN. The VM must have only synthetic activity on the selected interface. A shared container, primary computer, corporate machine, public network, real API service or other person's communications are outside the authorized scope. Even loopback on your daily workstation may carry private traffic.

Before starting, record explicit authorization for the source, destination, interface, namespace, protocol, port, capture purpose, storage location and deletion time. Confirm no other background process uses the test endpoint. If there is any doubt about unrelated traffic, stop and use the simulated exercise in §13. No live captures against paid APIs, real prompts, credentials, real datasets, customer systems or model traffic.

| Resource or constraint | This lesson's proposed lab limit |
|---|---|
| Network | One isolated guest; optional private peer only after separately approved scope |
| Live traffic | One synthetic request per capture, no redirects, no retries or concurrent tests |
| Interface | `lo` only for the executable guided workflow |
| Match | IPv4 loopback, TCP, verified port 8080 |
| Packet limit | 12 matching packets |
| Snapshot length | 96 bytes per packet |
| Capture deadline | 10 seconds; 2-second emergency termination grace |
| Fixture lifetime | 60 seconds with 2-second termination grace |
| Raw capture storage | One new classic pcap file per optional exercise; theoretical limit 1,368 bytes with these options; verify actual format and size |
| Cost | No paid API, public VM, additional hardware or GPU |

A suitable Ubuntu LTS or Fedora/Debian Linux guest with a terminal, `iproute2`, `tcpdump`/libpcap, GNU coreutils, curl and Python 3 (fixture only) is sufficient. Check your exact distro and packages using the previous administration module. Package installation, if approved, happens via trusted distro repositories before isolating the guest. Do not install drivers or security tooling from unknown scripts. Python is not a programming prerequisite; the tiny standard-library fixture is supplied solely to produce controlled traffic.

```bash
cat /etc/os-release
uname -r
for tool in tcpdump ip ss curl timeout python3; do
    command -v "$tool" || printf '%s unavailable\n' "$tool"
done
tcpdump --version
timeout --version
```

If missing, stop the corresponding live step. Review `man tcpdump`, `man pcap-filter`, `man pcap-savefile`, and `man timeout` on the admitted system. Use installed documentation for version-specific details. Do not grant file capabilities, add groups, run a privileged container, disable security policies or change ownership of system binaries merely to make capture work. Linux packet sockets generally require CAP_NET_RAW in the governing user namespace; some operations and environments impose additional restrictions. Use only an administrator-approved narrow sudo policy or instructor-provided capture environment. Ordinary offline reading of an owned file needs no capture capability.

**Operational classifications:** `ip`, `ss`, version checks and offline reading are observational; starting a fixture creates a local listener; curl generates one active request; live tcpdump is privileged sensitive observation; file creation stores potentially private bytes. No firewall, SSH, network-manager, routing or offload changes are necessary. A VM snapshot and console recovery are sensible preparation, but the exercises make no persistent network changes. If the VM becomes unstable, terminate only the lab processes and restore the disposable guest through the console if necessary. Do not repair the primary machine to satisfy this lesson.

## 7. Command syntax and essential options

General form (syntax reference, not an executable command):

```text
tcpdump [options] 'capture-filter expression'
```

| Option | Meaning and limitation |
|---|---|
| `-i lo` | Choose loopback interface explicitly. Never omit interface selection for this exercise. |
| `-D` | List available capture devices; listing may be restricted and does not authorize capture. |
| `-nn` | Display numeric host/port identifiers rather than resolving names; avoids ordinary address/service-name lookups in summaries. |
| `-p` | Do not request promiscuous mode. |
| `-c 12` | Stop after processing up to twelve matching packets; a quiet capture may never reach the count. |
| `-s 96` | Limit recorded bytes per packet; does not guarantee headers-only. Avoid `-s 0` here (large/default full-packet snapshot depending on version). |
| `-l` | Line-buffer printed summaries for interactive reading. |
| `-tttt` | Print date and time in a human-readable form; timezone depends on process environment. |
| `-tt` | Print numeric epoch-based timestamp with fractional seconds; useful for comparisons. |
| `-w FILE` | Write a binary capture rather than ordinary decoded summaries. Use `-w -` for stdout. |
| `-r FILE` | Read a saved capture offline. This is not live traffic interception. |
| `-d` | Print compiled filter instructions and exit, useful for syntax validation; device/link-type resolution may require privileges. |
| `-Q in` or `-Q out` | Request capture direction where supported; not guaranteed across interfaces/platforms. |

Do not use `-A`, `-X`, `-XX` or unrestricted capture of all interfaces. Do not use verbose protocol/payload decoding unnecessarily. Even default summary output can expose protocol data; numeric output is not anonymization. Treat terminal scrollback as sensitive until reviewed.

In the isolated VM you may inspect the device list, using only the permissions already approved. A filter can be syntactically correct and nevertheless match the wrong traffic; syntax validation does not establish diagnostic correctness. Quote filter expressions so the shell does not interpret parentheses or operators. The following filter examples are text for reasoning; only the exact guided loopback scope is authorized for live execution.

## 8. Capture filter grammar and examples

A primitive describes a match condition. Common qualifiers specify protocol (`ip`, `ip6`, `tcp`, `udp`, `icmp`, `icmp6`), type (`host`, `net`, `port`) and direction (`src`, `dst`). `and`, `or` and `not` combine predicates. Use explicit parentheses: pcap filter operator precedence is not identical to every programming language.

| Filter expression | Meaning |
|---|---|
| `ip and tcp and host 127.0.0.1 and port 8080` | IPv4 TCP, either endpoint has loopback address and either transport port is 8080. |
| `ip and tcp and dst host 127.0.0.1 and dst port 8080` | Requests or other segments directed to this listening endpoint. |
| `ip and tcp and src host 127.0.0.1 and src port 8080` | Segments from this endpoint toward the client. |
| `ip6 and tcp and host ::1 and port 8080` | IPv6 loopback TCP; not an IPv4 match. |
| `ip and udp and host 127.0.0.1 and port 8081` | UDP datagrams for a hypothetical approved loopback UDP fixture. |
| `ip and icmp and host 127.0.0.1` | IPv4 ICMP involving loopback. |
| `ip6 and icmp6 and host ::1` | IPv6 ICMP involving loopback. |
| `ip and tcp and ((src host 192.168.56.10 and dst host 192.168.56.20 and dst port 8080) or (src host 192.168.56.20 and dst host 192.168.56.10 and src port 8080))` | Both directions between two illustrative private peers, only at the selected service port. Paper example; replace with explicitly inventoried authorized endpoints before any later lab. |

`host` and `port` without a direction normally match either source or destination. `port` alone is not TCP-specific. On loopback both IP endpoints can be identical, so direction by source/destination port is useful. For a remote peer filter, two unqualified host conditions can match both endpoints, but explicit direction clauses make the intent clearer and avoid accidental association. A numeric address avoids the ambiguity and possible resolution traffic of hostnames.

**Worked logical example (illustrative):** consider a private server `.20:8080` and client `.10:49152`. Which rows match the last filter above?

| Source | Destination | Protocol | Match? |
|---|---|---|---|
| .10:49152 | .20:8080 | TCP | Yes: first clause |
| .20:8080 | .10:49152 | TCP | Yes: return clause |
| .10:49152 | .20:8081 | TCP | No: wrong port |
| .10:49152 | .20:8080 | UDP | No: wrong protocol |
| .30:49152 | .20:8080 | TCP | No: wrong source |

The port match is limited by what the capture mechanism can decode, including link encapsulation, fragmentation and IPv6 extension-header handling. Noninitial IP fragments may lack the transport header; a port filter can miss those fragments. Some filter primitives and extensions vary by libpcap version. Do not attempt to broaden a filter to all traffic just because expected traffic is missing. Instead validate your fixture, actual family, route, namespace and filter.

## 9. Guided exercise A — observe a single TCP/HTTP exchange

### 9.1 Prepare a private synthetic fixture

Use three local VM console terminals under the same ordinary test account. Terminal A runs the server, B captures and C generates a request. The directory and service are newly created for this lesson. Do not use an existing project directory; Python's simple HTTP server exposes the contents of its serving directory to clients that can reach it. Bind only to loopback, with no remote tunneling or port publishing. Use no real data. Do not run the server as root.

Terminal A (new Bash shell):

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-capture.XXXXXXXX") && cd "$LAB_DIR" && mkdir -m 700 www
printf 'Workspace: %s\n' "$LAB_DIR"
```

Stop if setup fails. Confirm the workspace is newly created, owned by your user and under your home; it must contain only this lesson's files. In this directory create the fixture (new file only):

```bash
printf 'id,value\n1,5\n' > www/artifact.csv
wc -c < www/artifact.csv
ss -ltn 'sport = :8080'
```

Expected fixture length: 13 bytes. The port check should show no listener on port 8080. Also ensure no other lab process is using it, and no background test is scheduled on the same port. Do not stop an existing listener. If occupied, stop the exercise and have the instructor choose a fresh nonprivileged port; update every command/filter consistently. Port availability can change, so verify the actual listener after startup.

Start the server in terminal A:

```bash
timeout --kill-after=2s 60s python3 -m http.server 8080 --bind 127.0.0.1 --directory "$LAB_DIR/www"
```

The server has a bounded lifetime and serves only synthetic data from the fresh directory. If it fails to bind or reports an error, do not run capture or send requests. A simple demonstration server is not suitable for public or untrusted traffic. Have terminal B/C ready to avoid unnecessary restarts.

In terminal C verify the listener without contacting it:

```bash
ss -ltnp 'sport = :8080'
```

Expected: a TCP listener explicitly bound to `127.0.0.1:8080`, owned by your fixture process. Process details may be hidden by permissions; correlate with your own terminal A. If you cannot establish that it is the intended listener, stop. An IPv6 listener or wildcard listener is not the expected result. Recheck the namespace in all terminals with `readlink /proc/self/ns/net`.

### 9.2 Start a bounded capture before the request

Terminal B: use the actual authorized console and approved sudo policy. Authenticate if the approved policy requires it, before the capture window, and never put a password in a command or recording. If the policy does not allow the exact command, stop. `sudo -n` below prevents an unexpected interactive password prompt; it is not an attempt to bypass policy. An instructor may run the same command using their own approved privileges. Check that the installed timeout supports the GNU options.

```bash
sudo -n timeout --signal=INT --kill-after=2s 10s tcpdump \
    -i lo -p -nn -l -tttt -c 12 -s 96 \
    'ip and tcp and host 127.0.0.1 and port 8080'
rc=$?
printf 'capture wrapper status=%s\n' "$rc"
```

`timeout` sends SIGINT at the deadline to allow tcpdump to finish normally and report capture statistics; if it does not exit, the kill-after grace limits lingering execution. The overall process may take up to roughly 12 seconds plus setup/scheduling overhead. Ctrl-C can also stop a foreground capture. This command is sensitive observational work, not a firewall operation. Do not capture without explicit permission. Do not leave a capture running in the background.

Wait for the capture-ready message in terminal B, then immediately issue exactly one bounded request in terminal C (do not retry if the window expires):

```bash
curl -q --noproxy '*' --connect-timeout 2 --max-time 4 -fsS \
    -o /dev/null -w 'HTTP=%{http_code}\n' http://127.0.0.1:8080/artifact.csv
rc=$?
printf 'curl status=%s\n' "$rc"
```

Here `-q` first suppresses user curl configuration, and `--noproxy '*'` is only for this owned loopback mock; never generalize it to bypass organizational proxy policy. No redirect following, authentication, retries or external traffic. Expected HTTP 200 and curl status 0 if the fixture is working; this checks the fixture response status, not independently its content. Capture may have fewer than 12 packets, so a deadline exit is normal if nothing else matches. If the service stops before the request, record that and do not mislabel a failed request as packet loss.

### 9.3 Observe and interpret

Record only sanitized summary fields: relative timestamp, direction, numeric test port, flags, sequence/acknowledgment awareness, and TCP payload length where printed. The actual number and order of displayed lines can vary due to buffering, scheduling, protocol implementation, offload and capture truncation. A capture limit can stop before the FIN exchange; missing FIN is not evidence of a broken connection.

Expected observations: SYN from a temporary client port to 8080, SYN-ACK from 8080 to the client, ACK, then application traffic and possibly close-related flags. Curl status and the server's synthetic request log provide separate application evidence. No observation is guaranteed if the capture began late or the filter/namespace is wrong.

| Wrapper status | Interpretation (GNU timeout / sudo context) |
|---|---|
| 0 | Child exited successfully, perhaps count reached; inspect output and count. |
| 124 | Time limit triggered; useful partial capture is possible. |
| 125 | timeout itself failed. |
| 126 / 127 | Command could not be invoked / not found (when emitted by timeout). |
| 137 | SIGKILL-related termination; verify process stopped and treat file as potentially incomplete. |
| Other nonzero | Inspect scoped diagnostics; sudo denial, tcpdump error, signal or another failure can be involved. |

Do not interpret exit codes without knowing which layer emitted them. If sudo rejects the command, no capture is established. If tcpdump reports a permission problem, do not seek extra privileges. Stop when unexpected packets, unapproved traffic, sensitive information, high resource use or process failure appears.

## 10. Reading TCP, UDP and timestamp summaries

### 10.1 TCP handshake and flags

The three-way handshake synchronizes sequence spaces between peers. The following simplified trace is **invented for teaching**, not recorded from a VM. Client port 49152 is illustrative; real ephemeral ports vary. Absolute sequence numbers are shown consistently here for learning; tcpdump normally uses relative numbers after initial observations unless absolute display is requested. Actual TCP options, windows and other fields are omitted.

```text
12:00:00.100000 IP 127.0.0.1.49152 > 127.0.0.1.8080: Flags [S], seq 1000, length 0
12:00:00.100200 IP 127.0.0.1.8080 > 127.0.0.1.49152: Flags [S.], seq 5000, ack 1001, length 0
12:00:00.100300 IP 127.0.0.1.49152 > 127.0.0.1.8080: Flags [.], ack 5001, length 0
12:00:00.100500 IP 127.0.0.1.49152 > 127.0.0.1.8080: Flags [P.], seq 1001:1041, ack 5001, length 40
12:00:00.100700 IP 127.0.0.1.8080 > 127.0.0.1.49152: Flags [.], ack 1041, length 0
```

The timestamp refers to the capture observation, not necessarily the precise instant the packet left a physical NIC. `IP` indicates IPv4; `IP6` indicates IPv6 in typical summaries. `>` points from source endpoint to destination. A dot before the last numeric field separates the displayed address and port in these examples. The `length` on a TCP summary refers to TCP data length, not full Ethernet frame length or capture-file size.

| Symbol | Meaning |
|---|---|
| `[S]` | SYN: connection synchronization request. |
| `[S.]` | SYN plus ACK. |
| `[.]` | ACK flag; acknowledgement information is meaningful. |
| `[P.]` | PSH plus ACK; does not define an HTTP-message boundary. |
| `[F.]` | FIN plus ACK; sender signals no further data in its direction. |
| `[R]` / `[R.]` | Reset, with or without ACK; can indicate rejection or aborted connection. |

TCP sequence numbers describe positions in a byte stream, not a simple packet counter. SYN and FIN each consume one sequence number. ACK generally identifies the next expected sequence number cumulatively. In the invented trace, SYN sequence 1000 means the peer acknowledges 1001; 40 bytes beginning at 1001 occupy positions 1001 through 1040, so ACK 1041 is consistent. A TCP ACK does not show that the application parsed the request or returned correct data. PSH flags and segment boundaries do not correspond reliably to entire application messages. More detailed retransmission and performance interpretation belongs in lesson 31.

### 10.2 UDP and ICMP

UDP uses datagrams and does not have TCP's SYN/ACK handshake or its ordered byte-stream delivery guarantee. An illustrative summary might be `IP 127.0.0.1.49153 > 127.0.0.1.8081: UDP, length 8`. This shows an observed datagram with eight bytes of UDP payload, not evidence that the destination application received or acted on it. A matching reply may be evidence of the intended exchange if the application-level content is independently checked. ICMP reports control and error information; a port-unreachable response may be observed for UDP to a closed endpoint, subject to policy and implementation. No reply alone does not identify the cause.

No live UDP listener is required for this lesson. If a separately authorized instructor-provided isolated echo fixture exists, design the same 12-packet/10-second/96-byte capture using only the verified UDP port and one synthetic datagram, verify the echoed value, then clean up. Otherwise use the paper variant. Do not send to arbitrary endpoints or claim that UDP zero-I/O success proves delivery.

### 10.3 Time and size calculations

All calculations in this subsection are theoretical examples, not measured performance.

- First two invented timestamps above differ by 0.000200 seconds = 0.2 milliseconds = 200 microseconds. This is an interval at one observation point, not a universal network RTT and not one-way latency. Clock alignment is essential for cross-host comparisons; clock resolution and precision do not imply accuracy. `-tttt` includes a date and time, while `-tt` permits epoch-based comparison. Record time zone and clock context; for a local offline read use `TZ=UTC` if supported by the environment.
- For a hypothetical Ethernet II frame with no VLAN, IPv4 header 20 bytes and TCP header 20 bytes, the first 54 bytes are headers (14 + 20 + 20). A 96-byte snapshot could include 42 payload bytes. If headers are longer, less or no payload may be captured; if smaller/different link format, the amount differs. Do not describe 96 as header-only. Snaplen also can truncate headers, leaving a protocol decoder unable to interpret fields.
- A classic pcap file uses a 24-byte global header and 16-byte per-record header. With at most 12 records, each with at most 96 captured bytes, an upper bound is `24 + 12 × (16 + 96) = 1,368 bytes`, approximately 1.336 KiB. Actual file size can be smaller; other savefile formats have different overhead. This does not bound capture-buffer memory, process CPU, total network bytes or stdout text size. Check format and actual size separately.
- If a capture summary says 12 packets captured and 2 dropped by kernel, do not compute network loss as 2/14. Capture drops are omissions in the observation mechanism; the denominator and statistics semantics vary across platforms. Network loss measurement requires a defined packet population and suitable independent observations.

## 11. Guided exercise B — optional bounded capture file and offline reading

Only do this if the approved lesson genuinely requires a capture file. Otherwise retain sanitized hand-written summaries and avoid the extra collection. Repeat the same single synthetic request with a fresh 10-second capture window and an active owned fixture (restart only after confirming the previous one stopped, if necessary). Use a new file, never overwrite a previous capture. A raw pcap can contain addresses, timings and payload; it is sensitive even when the snaplen is short.

In terminal B, set `LAB_DIR` to the exact new workspace printed by terminal A, using the same account. Verify ownership and path; the following check assumes that variable has been set from actual inventory, not a guessed path. Do not continue on failure.

```bash
if [ -n "${LAB_DIR:-}" ] && [ -d "$LAB_DIR/www" ] && [ -O "$LAB_DIR" ]; then
    cd -- "$LAB_DIR" && stat -c '%a %U %n' .
else
    printf 'Stop: verify the owned lesson workspace first\n' >&2
fi
```

Confirm the current working directory is the exact private workspace with mode 700. The ordinary shell opens the output file, avoiding root-owned artifacts and respecting private permissions. Use a new file name `loopback-01.pcap` only if it is absent. `set -C` enables Bash noclobber for ordinary redirection inside this subshell. No pipes to privileged file writers; no binary output on screen. If the policy does not permit this capture, stop rather than alter permissions.

```bash
(
    umask 077
    set -C
    sudo -n timeout --signal=INT --kill-after=2s 10s tcpdump \
        -i lo -p -nn -c 12 -s 96 -w - \
        'ip and tcp and host 127.0.0.1 and port 8080' > loopback-01.pcap
)
rc=$?
printf 'capture wrapper status=%s\n' "$rc"
```

Repeat the one request from §9.2 in terminal C after the ready message. tcpdump writes binary data to stdout and diagnostic status to stderr. A permission error or failed launch can leave an empty output file because redirection occurs first. A forced termination can leave incomplete data. A successful `-w` command does not establish that useful packets were recorded. Never append two pcap streams to one file.

After the capture stops, inspect the file with your ordinary account:

```bash
stat -c 'mode=%a bytes=%s owner=%U' loopback-01.pcap
wc -c < loopback-01.pcap
```

Expected mode 600 or more restrictive. Compare size with the calculated classic pcap bound. If unexpectedly large, unreadable or empty, stop and investigate with the instructor; do not distribute it. A header-only file may represent zero packets. If `file` is installed, use it on this owned synthetic file to identify the format. Only parse known-provenance, controlled lab files; offline parsers also have security risks with untrusted inputs. Do not open captures from unknown parties.

Offline reading (no sudo needed, no live interface):

```bash
TZ=UTC timeout --kill-after=2s 5s tcpdump -nn -tttt -c 12 -r loopback-01.pcap \
    'ip and tcp and host 127.0.0.1 and port 8080'
rc=$?
printf 'offline read status=%s\n' "$rc"
```

Compare with a narrower offline selection (only server-originated packets):

```bash
timeout --kill-after=2s 5s tcpdump -nn -c 12 -r loopback-01.pcap \
    'ip and tcp and src host 127.0.0.1 and src port 8080'
```

A matching subset need not contain all TCP flags or the entire connection. The original file remains unchanged and sensitive. Do not confuse filtered output with sanitization. `-r` does not need network access when using numeric filters/output as above. If useful, compute a SHA-256 digest of the local lab file for temporary integrity checking; the digest does not authorize publication, anonymize content or establish that all packets were captured. A malformed or truncated savefile may yield some records before an error; retain the error and mark the observation incomplete. No raw capture should be committed to Git, uploaded to an AI assistant, sent by email or transferred outside the approved lab.

## 12. Interpreting missing, incomplete and misleading captures

### 12.1 Capture statistics

On termination tcpdump often reports packets captured, packets received by filter and packets dropped by kernel. The exact definition of received-by-filter varies by OS and capture implementation; it can count packets not yet processed by tcpdump. Kernel drops usually reflect capture buffer limitations when supported by the platform, not all network drops. Zero reported drops does not prove that every packet on the wire was captured. Packets may be excluded by the filter, another interface, an earlier/later capture window or the device's own limitations.

Capture processing can compete with the workload for CPU and memory. Writing files introduces I/O overhead; resolving names can introduce additional traffic; printing verbose output increases processing time. A narrow match, small snapshot, low count, numeric addresses and short window reduce overhead. Do not increase buffer sizes or capture scope indiscriminately to fix a missing observation. Stop if the workload is affected. Compare capture and noncapture baselines only in a later admitted performance lab.

### 12.2 Encryption and metadata

HTTPS/TLS and SSH protect application data in transit when correctly configured. A capture of the encrypted transport generally cannot read plaintext application messages. It may still expose endpoint addresses, port numbers, timings, packet sizes, handshake metadata and traffic patterns. Some metadata itself may be encrypted depending on protocol and version. A successful TLS or SSH application session requires its own identity/authentication checks; packet capture alone does not verify server identity, certificate validation, authorization or application semantics. Do not disable TLS/SSH security, export session keys, collect real credentials or try to decrypt unrelated sessions for this exercise. Use the synthetic plaintext loopback fixture for protocol basics and revisit lesson 15 for authorized TLS inspection.

### 12.3 Offloading and virtualization

Modern networking stacks and NICs can perform checksum calculation and segmentation later in the transmit path, or combine received packets earlier in the receive path. TCP segmentation offload (TSO), generic segmentation offload (GSO) and generic receive offload (GRO) are examples. A host capture can therefore show a large software packet that becomes several wire packets, or a checksum that appears incorrect before the NIC has finalized it. Capture position, driver, virtual NIC and link type determine whether these effects are visible. Loopback also has software networking optimizations. Do not conclude that a large segment or apparent checksum error proves a defective NIC or corrupt network. Corroborate with approved endpoint evidence and, when required, an independently authorized observation point. Do not turn off offloads merely to make a trace look like a textbook example.

### 12.4 Diagnostic decision sequence

```text
Define authorized flow and expected protocol behavior
  |
  +-- Verify actual route, namespace, interface, listener, family and port
  |      Wrong or unknown? Stop and correct the diagnostic plan.
  |
  +-- Capture started and ready before the single controlled request?
  |      No? Timing/permission/tool problem; do not infer network loss.
  |
  +-- Expected TCP SYN seen?
         No  -> Check request execution, proxy path, family, filter, capture point.
         Yes -> SYN-ACK seen at same capture point?
                  No  -> Compare route, policy and server-side evidence.
                  Yes -> ACK and application traffic observed?
                           No  -> Check timing, capture cutoff and client state.
                           Yes -> Compare HTTP status/body and service logs.
```

| Observation (illustrative) | Possible explanations | Next safe corroboration |
|---|---|---|
| No matching packets | Wrong interface/namespace, wrong port/family, late capture, no request generated | Verify owned listener, route, command status and actual request target. |
| SYN repeatedly visible, no SYN-ACK | Filtering, server/path unavailable, return traffic missing from view, capture cutoff | Check authorized server listener, selected policy and peer evidence; do not automatically open firewall. |
| SYN followed by RST/ACK | Commonly closed TCP port or active rejection | Compare known listener and approved policy; confirm endpoint. |
| SYN/SYN-ACK/ACK observed | Handshake evidence at the capture point | Check client transport result, HTTP status and response contract. |
| Connection established but curl reports HTTP 404 or 500 | Application endpoint error or service issue | Review mock request path, status and relevant scoped logs. |
| Repeated data sequence range | Possible retransmission, reordering or duplicate observation | Check endpoint TCP information and capture placement; defer quantitative reasoning to lesson 31. |
| Apparent invalid checksum | Offload artifact or genuine corruption | Confirm observation point and applicable NIC behavior; escalate rather than mutate settings. |
| Zero records in savefile | No matching observations or capture error | Check capture-ready state, command status, filter, file format and controlled request. |

### 12.5 Compatibility notes

| Environment | Implication and safe learning path |
|---|---|
| Native Linux | Interfaces may carry unrelated production/personal traffic. Do not capture on the primary host; use a dedicated guest. |
| Local disposable Linux VM | Preferred lab; verify private switch, console and selected interface. Hypervisor and guest captures may differ. |
| WSL2 | NAT or mirrored mode and Windows/Hyper-V controls can alter visibility; Linux guest capture is not a Windows-host trace. Do not elevate or change WSL networking for this lesson. |
| Containers | Network namespace and capability boundaries can prevent capture or expose only container-local traffic. Do not grant extra capabilities or use privileged mode as a workaround. |
| Cloud VM | External controls, virtual NIC and service-provider authorization matter. Not required; no public or customer traffic. |
| Different tcpdump/libpcap releases | Link types, timestamp precision, direction support, decode output and capture privileges may differ; consult installed help. |

If no suitable VM/tool/authorization is available, complete only the paper exercise below. That is valid conceptual learning, not a completed live-capture competency.

## 13. Guided fallback — synthetic diagnostic reasoning

These are invented scenarios, not recorded measurements or captured files. Work through the reasoning before reviewing each guided explanation.

**Scenario A — refusal:** A single approved client attempt to the known synthetic endpoint is accompanied by the following simplified trace:

```text
0.000000 IP 127.0.0.1.49152 > 127.0.0.1.8080: Flags [S], seq 1000, length 0
0.000100 IP 127.0.0.1.8080 > 127.0.0.1.49152: Flags [R.], ack 1001, length 0
```

The response is consistent with a connection refusal. It supports a transport-level rejection hypothesis, not a proven firewall diagnosis. If the verified owned listener was stopped, that corroborates a closed-port explanation; if a listener exists, examine binding, address family, namespace and approved policy. Do not remove rules or start an unrelated service to make the trace look successful.

**Scenario B — wrong observation point:** A loopback service responds with HTTP 200, but the capture was on an external NIC. There are no matching records. The two observations can coexist: local loopback traffic need not traverse the external NIC. Correct the selected interface in the admitted lab, not the route table. If the capture was on loopback but began after the request, correct timing instead.

**Scenario C — application failure:** A complete transport handshake appears, and curl receives HTTP 404 for a missing synthetic path. The connection is not the primary failure in this example; examine the expected URL and service routing. A packet capture cannot certify the semantics of the application response, particularly when encrypted.

**Optional practical negative case:** In the disposable VM, stop only the owned fixture in terminal A with Ctrl-C (or allow its deadline to expire). Confirm that `ss -ltn 'sport = :8080'` shows no listener, no other lab process has claimed the port, and the approved endpoint is still reserved. Predict refusal or another bounded failure depending on policy. Only then repeat the same narrow capture and one bounded curl request from §9.2. A RST may be observed but is not guaranteed. Do not restart the server until the negative test is finished. Record the actual outcome and distinguish it from the prediction. This is an active test of one known owned closed endpoint, not a port scan. If the service cannot be safely stopped, skip and use Scenario A.

## 14. Cleanup, recovery and handling capture evidence

1. Ensure the capture command returned and no owned capture process remains. If still active, use its foreground terminal Ctrl-C; if necessary use the approved console to identify the exact owned process and stop it. Never kill all tcpdump processes or modify network configuration. A SIGKILL-related result requires explicit termination and file-integrity checks.
2. Stop the owned synthetic server in terminal A or verify its bounded lifetime expired. Check its actual listener is gone using the same filtered `ss` command. If an unrelated service appears on that port, do not stop it; escalate to the lab owner.
3. Verify that no test tunnel, external bind, firewall change or background test was introduced. Compare relevant baseline interface and route inventory; no persistent network changes were requested. If isolation or state changed unexpectedly, stop and recover via the authorized VM console/snapshot.
4. Keep only a minimal sanitized written summary of approved observations. Remove raw capture files promptly after assessment or according to the approved shorter retention period. If unexpected real sensitive traffic appears, stop the exercise, restrict access and notify the authorized data owner according to the incident policy; do not copy, inspect further or publish it, and follow that policy for retention/disposal.
5. Delete only the exact lab-created files after verifying the private workspace and ownership. Do not use broad recursive deletion, glob patterns, or sudo to clean up unrelated files. Ordinary unlink is not a guarantee of secure erasure from storage, snapshots or backups; follow approved disposal policy. Do not snapshot a VM containing raw capture artifacts unless specifically approved.

For a normal synthetic run, after closing all owned processes, navigate to the exact verified private workspace from terminal A. Review the listed file names before executing the matching cleanup lines. Skip the capture-file removal if no file was created. `rmdir` removes only empty directories and will fail safely if other content remains; do not force removal.

```bash
pwd
ls -la
# Only after verifying this is the private, lesson-created workspace:
rm -i -- loopback-01.pcap    # optional; only if this exact file was created here
rm -i -- www/artifact.csv
rmdir -- www
# LAB_DIR must still identify the exact owned workspace, not an empty variable.
cd -- "$HOME" && rmdir -- "$LAB_DIR"
```

If a deletion fails or extra files remain, inspect their provenance privately; leave them intact until reviewed. Do not copy captures into home backups or synced folders. Protect console scrollback and shell history; avoid recording any unrelated system identifiers. No raw capture is required in a shared portfolio.

## 15. Engineering applications and trade-offs

| Engineering context | Useful capture question | Separate verification / boundary |
|---|---|---|
| Software/backend engineering | Does an owned test client establish a connection to its local API? | HTTP status and response validation; a handshake alone is insufficient. |
| Data engineering | Is a lab artifact-transfer connection established or repeatedly interrupted? | Source/destination checksum and transfer logs; never inspect real dataset payload. |
| DevOps/SRE/platform | Do approved test packets reach the selected service interface? | Compare service status, route, sockets, approved policy and request logs. |
| ML/MLOps | Can a private synthetic client reach a model-serving endpoint? | Readiness/functional checks; no model weights, prompts, training hardware or paid calls required. |
| Generative AI/agent engineering | Which layer of a mocked tool/API request fails? | Validate mock schema, request ID and application result; never capture actual tokens or prompts. |
| AI infrastructure/cloud | Which authorized virtual observation point sees a test connection? | Correlate with permitted cloud controls and metrics; advanced fleet instrumentation is deferred. |

Capture is useful when packet-level evidence can discriminate hypotheses that less sensitive tools cannot. Begin with `ip`, `ss`, bounded curl and scoped application logs because they are often sufficient and cheaper to interpret. Prefer minimal observation to full capture; a full trace can add cost, data exposure and operational complexity without resolving a question. Narrow capture may omit needed context, so negotiate a new explicit scope if genuinely required instead of silently widening it. Offline reading is reproducible but increases storage/retention risk. Text summaries are easier to share after redaction but lose detail. A capture is one data source, not the entire incident diagnosis.

## 16. Independent exercises — attempt without supplied solutions

Complete the following after the guided sections. Do not use live traffic for paper-only exercises. Use a different approved fixture or modified scope only under the same lab admission requirements. Keep expected and actual evidence separate.

1. Draw a client-to-server TCP data path and label the link, IP, transport and application layers. Explain two fields that belong to each relevant header and where the payload starts.
2. Given two approved lab peers `192.168.56.11` and `192.168.56.21`, design a bidirectional IPv4 TCP capture filter for port 9090. State why a third peer, UDP datagrams and port 9091 must not match. Do not execute this paper filter.
3. Design a bounded loopback capture plan for a separately approved IPv6 mock at `::1:8080`. Identify the address family, capture point, permissions, snapshot, deadline, packet limit and required independent service evidence. Do not create IPv6 routes or enable IPv6 on a host to satisfy it.
4. On paper, calculate the maximum classic pcap size for 8 records with snapshot length 80 and the possible payload bytes in a simple Ethernet/IPv4/TCP frame with no options. Explain why neither calculation proves what was on a real wire.
5. Interpret the invented trace below. Describe the evidence for each hypothesis, what cannot be concluded, and two corroborating tests. Do not infer an attack or firewall fault solely from missing replies.

   ```text
   0.000000 IP 127.0.0.1.49200 > 127.0.0.1.8080: Flags [S], seq 700, length 0
   1.000000 IP 127.0.0.1.49200 > 127.0.0.1.8080: Flags [S], seq 700, length 0
   capture ended at 2.000000 (invented)
   ```

6. An approved UDP echo fixture receives a synthetic datagram, but the capture has only a client-originated line. Explain what evidence is missing, what endpoint observation you need, and why a TCP handshake interpretation is wrong.
7. In an admitted isolated VM, independently repeat a count/time-limited TCP capture with one authorized synthetic request. Predict the flags, verify interface and listener, record actual status and compare with HTTP evidence. If authorized, use the known stopped-fixture negative case from §13. Do not broaden capture or retry continuously.
8. In the same admitted lab, create a new bounded pcap only if permitted, demonstrate an offline direction filter and explain what information is still in the original file. Verify permissions, file size, cleanup and process termination. No raw file leaves the VM.
9. A trace shows a very large TCP segment and apparent checksum error. Explain two possible observation artifacts and how to seek corroboration without disabling offloads or changing firewall rules. Separately explain why zero kernel capture drops is not proof of zero network packet loss.
10. Write a short incident note for a synthetic API returning HTTP 200 while the response contract is wrong. Explain why packet capture alone cannot establish readiness, and specify when to stop capturing and move to application diagnosis.

## 17. Evidence record and mastery gate

Use one private record per run. Record timestamps in UTC where possible; record clock/timezone context if using local timestamp output. Avoid copying full packet contents or unrelated addresses. Label paper-only work as simulated. Use the actual installed command versions; do not treat a published manual as proof that a binary is present.

```text
Run ID / UTC / learner / approved lab owner:
Authorization, purpose, exact endpoints/interface/namespace and permitted storage:
OS/kernel/tool versions / ordinary account and approved capture privilege:
Expected protocol and filter / count, snaplen, time and storage caps:
Baseline listener and route / fixture identity:
Predicted output and exact controlled request:
Actual command status and capture readiness (or pending):
Sanitized observation sequence and timestamp units:
Capture statistics and limitations (not network-loss measurements):
Independent curl status / scoped fixture evidence:
If pcap used: format, size, permissions, offline observation and cleanup:
Negative case / competing hypotheses / corroboration:
Termination and baseline restoration evidence:
Unresolved question, escalation owner, practical competency status:
```

Proposed lesson acceptance gate (not an original numerical grading requirement):

- Explain encapsulation, capture vantage point, libpcap/tcpdump roles, header/payload distinction and filter versus firewall behavior without notes.
- Construct and justify host, port, protocol, family and direction filters for a new paper scenario. Correctly compute a snapshot payload example and classic pcap bound.
- Interpret TCP handshake flags, sequence/ACK awareness, UDP summaries and capture timestamps; distinguish capture drops from network loss and encrypted payload from visible metadata.
- In an admitted lab, demonstrate one actual bounded live capture and an independently verified single controlled request; explain observed variations, stop safely and record evidence. Demonstrate a meaningful negative case or record its unresolved status. Show that no unauthorized traffic or persistent network mutation was introduced.
- If capture-file handling is authorized, demonstrate private file creation, bounded size, offline read/filter, permissions and appropriate disposal. If prohibited, document the policy and demonstrate conceptual file-handling knowledge; live save/read competency remains pending.
- Independently solve the reasoning exercises, communicate limitations and preserve security controls. If the tool, privilege, VM or authorized fixture is unavailable, complete the conceptual fallback and explicitly mark affected practical gates pending. Reading this file or a successful HTTP request without a capture does not demonstrate capture mastery.

## 18. Next learning steps

Next study [31 — TCP retransmissions, latency, throughput and packet loss](31-tcp-retransmissions-latency-throughput-and-packet-loss.md). It develops quantitative performance reasoning without equating observed retransmissions with a proven cause. Then study lesson 32 on iperf3 and lesson 33 on network namespaces. Reuse the bounded capture procedure in [Lab 08 — Controlled network latency and packet capture lab](../Labs/08-controlled-network-latency-and-packet-capture-lab.md) and the layered diagnostic reasoning in [Project 03 — AI API connectivity and remote service diagnostics runbook](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md). Future files may not yet be available. Do not attempt network-impairment or namespace changes until the relevant lessons and safety prerequisites are supplied.

**Core takeaway:** Capture the minimum necessary synthetic traffic at the correct authorized observation point, with explicit time, packet and data limits. Interpret packet evidence alongside independent service evidence, protect the resulting data, and report uncertainty instead of guessing at root causes.
