# Lab 08 — Controlled Network Latency and Packet Capture Lab

> Parent discipline: `01-Computer Fundamentals/`  
> Stage: `02-Linux_Fundamentals/`  
> Module: `04-Linux-Networking-and-Remote-Server-Management/`  
> Laboratory: 08 · scheduled file 45/57  
> Suggested study time: 120–180 minutes after environment preparation.

## 1. Purpose and engineering problem

An engineering team reports that moving a small synthetic artifact to a private workstation is slower than expected. One engineer sees a TCP retransmission, another sees an elevated ping RTT, and a third reports that the HTTP service responds correctly. These observations can all coexist. None, on its own, identifies the root cause. Your job is to establish a controlled baseline, observe a narrowly scoped packet exchange, compare matched performance samples and make a defensible recommendation without interfering with other users or changing the primary machine.

This is the culminating practical lab for SC07. Apply previously learned concepts rather than redesigning the network. You will:

- Identify the interface, address, route, namespace and direction used by an authorized test.
- Establish a small baseline with explicit tool versions, units, time intervals and resource constraints.
- Capture a single synthetic HTTP exchange with packet-count, snapshot-length and time limits; interpret TCP flags without exposing payload.
- Observe a single UDP exchange or an explicitly labeled synthetic trace, distinguishing datagram receipt from absence of a connection error.
- Run an optional bounded private iperf3 baseline, record sender and receiver metrics and compare matched trials.
- Calculate RTT summaries, throughput, sample loss, transfer-volume estimates and relative change.
- Reason about retransmission, capture loss, application delay and controlled network impairment without treating them as equivalent.
- Describe how an instructor would isolate and restore a traffic-control experiment; no learner-executed traffic-control mutation is required or supplied.
- Produce independently verified sanitized evidence, document limitations and prove cleanup.

Do not aim for the largest possible throughput number. The objective is reliable, reproducible diagnosis under an approved resource budget.

## 2. Prerequisites and associated lessons

| Reuse | What to bring into this lab |
|---|---|
| [Interface and route lab](01-interface-route-and-dns-diagnosis.md) | Verified address, route, neighbor and namespace inspection; bounded ping |
| [Localhost port lab](02-localhost-port-and-http-endpoint-testing.md) | Socket ownership, original HTTP mock, one-shot UDP echo fixture |
| [HTTP timing lab](03-http-status-headers-timing-and-tls-inspection.md) | Cumulative timing fields, exact transfer and application verification |
| [Firewall basics](../SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md) | Authorized traffic and capture versus enforcement |
| [Firewall configuration](../SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md) | Console, backup, one-change review and independent rollback validation |
| [Packet capture](../SC07-Network-Capture-Performance-and-Container-Networking/30-network-capture-with-tcpdump-on-authorized-lab-interfaces.md) | Filters, flags, snaplen, privacy, capture statistics |
| [TCP performance](../SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md) | Units, RTT, loss, retransmissions, BDP and competing hypotheses |
| [iperf3](../SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md) | One-off server, TCP/UDP rate caps, sender/receiver reporting |
| [Namespaces](../SC07-Network-Capture-Performance-and-Container-Networking/33-network-namespaces-and-container-networking-awareness.md) | Observation context and isolation limits |
| [API health](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | Exact HTTP status and body contract |

Before proceeding, explain why a TCP listener is not proof of HTTP health; what 127.0.0.1 means in two different namespaces; why `-b` and `-P` both matter in iperf3; and why an authorized capture is sensitive even if its snaplen is small. Review the linked lessons for gaps. This lab does not teach Python programming, kernel tuning, CNI, production load testing or distributed training networks.

## 3. Environment, software and admission

Use a dedicated Bash shell on an authorized Linux guest. Ordinary local inspection and the mock run under a non-root account. Live capture and private performance tests require an instructor-admitted disposable environment; do not grant new capabilities to a restricted runner. An instructor may execute an explicitly approved capture command under a narrow privilege policy. The mere presence of a tool, a root UID or a private IP is not authorization.

| Tool | Function | If unavailable |
|---|---|---|
| `ip`, `ss`, `tc` (iproute2) | Interface, route, socket, read-only qdisc inspection | Record missing capability; use supplied observations |
| `ping` (iputils) | Bounded ICMP RTT baseline | Mark live ICMP pending if blocked |
| `tcpdump` / libpcap | Approved filtered capture and offline decoding | Use the supplied synthetic trace, not an invented actual result |
| `iperf3` | Capped TCP or UDP stream baseline | Use explicitly simulated comparison |
| `curl`, `jq`, Python 3 | Shared loopback HTTP fixture and independent response check | Use lesson 34 review or instructor fixture |
| GNU `timeout`, `stat`, `wc`, `cmp`, `sha256sum`, `date`, `mktemp` | Bounds, evidence and integrity | Review installed alternatives; do not omit safety bounds |
| `ps` | Scoped resource inspection | Record inability to inspect, not zero usage |

Package names vary by distribution. Verify installed manuals and tool versions; use trusted distribution packages provisioned by an authorized instructor before isolating the VM. Do not install or enable services merely to satisfy a lab gate on your workstation. WSL, rootless containers, hosted notebooks and cloud VMs may restrict capture, raw sockets, qdiscs, routing or namespaces; use fallback rather than circumventing their restrictions.

```bash
id -u
uname -r
for tool in ip ss tc ping tcpdump iperf3 curl jq python3 timeout stat wc cmp sha256sum date mktemp ps; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s available\n' "$tool"
    else
        printf '%s missing\n' "$tool"
    fi
done
ip -V
curl --version | head -n 1
jq --version
```

If installed, record `tcpdump --version`, `iperf3 --version`, `ping -V`, `tc -V`, `timeout --version` and the active kernel. Confirm the installed iperf3 supports rate control for TCP as well as UDP. If a required option is not available, skip that live path. Never omit a safety cap to make a command run.

## 4. Topology and trust boundaries

Choose the relevant path, not all possible environments. Document the exact approved endpoint, interface, network namespace, expected route, test service, permitted time window and owner. Illustrative private addresses below are not defaults to copy without verification.

```text
Path A: single authorized disposable Linux VM (loopback)
  ordinary client -> 127.0.0.1:actual ephemeral HTTP port -> mock_api.py
                    \-> capture only lo, approved port, synthetic traffic
  separate UDP phase: client -> 127.0.0.1:actual UDP echo port -> one-shot echo
  No external egress, no physical NIC capture, no qdisc change.

Path B: two isolated disposable VMs (private internal switch)
  client 192.168.56.10/24 -> approved private NIC -> isolated virtual switch
                                                   -> server 192.168.56.20/24
  client iperf3 (single stream, capped) -> server private address:5201
  verified consoles; no public route/port mapping or shared workloads.
  TCP control connection exists for both TCP and UDP iperf3 tests.

Path C: offline or limited environment
  supplied synthetic trace + synthetic metrics -> calculations and hypotheses
  optional ordinary local HTTP test; no live capture or bandwidth claim.
```

Path A ordinary local fixture is a Tier A activity. Any actual packet capture is an instructor-authorized activity on a disposable VM with explicit capture approval; it is not permitted on a primary or shared system just because it uses loopback. Path B follows Tier C disposable environment and console admission for this lab. Avoid a bridged real LAN, forwarded host ports or a shared host-only switch unless an instructor has verified the required isolation; an internal virtual switch is preferable. No public iperf service. No traffic to real model APIs. Path C can satisfy conceptual reasoning, but not missing live practical gates.

## 5. Safety, execution budget and workspace

Before starting, complete the following admission checklist in your own notes: actual target and service owner; private isolation and absence of other workloads; explicit permission for each active test/capture; authorized account and interface; independent console access and VM snapshot for any instructor-controlled change; enough CPU, RAM, disk and link capacity; clear stop criteria and restoration owner. If any field is unknown, do not run the affected phase.

| Operation | Limit for this lab |
|---|---|
| HTTP fixture | 180 s lifetime + 2 s grace, one client request at a time |
| HTTP requests | 2 s connect, 4 s transfer, 4 KiB response limit; <=10 attempts per scenario including failures |
| ICMP | 3 requests, 1 s reply wait, 6 s outer deadline, no flood |
| Capture | One interface and exact flow filter, 12 packets, 96-byte snaplen, 10 s + 2 s termination grace |
| UDP echo | One known 8-byte datagram, 4 s client deadline; fresh one-shot fixture |
| iperf3 TCP | 5 Mbit/s target, 5 s, one stream, one-off server |
| iperf3 UDP | 2 Mbit/s target, 5 s, one stream, one-off server |
| iperf3 repetition | Choose one protocol; 2–3 sequential trials; optional other protocol separately approved with its own budget |
| iperf3 deadlines | 30 s server, 12 s client, each with 2 s kill grace |
| Raw data | Private, no sharing; delete raw capture after assessment; use sanitized summary |
| Impairment | No learner traffic-control mutation; simulated variation or instructor-supplied approved recorded result |

Rate limits are target application-stream rates, not guaranteed instantaneous wire caps. Account for protocol headers, retransmissions and control traffic. The link must comfortably exceed the target rate and be dedicated to this experiment. Stop on unexpected traffic, resource stress, clock problems, lost management access, unexplained endpoint change or failure of cleanup. Do not add a retry loop, parallel streams, unlimited rates or multiple captures to compensate for missing data.

Create a fresh workspace on each admitted VM, once per lab. Use the same actual path in its other terminals. Never use a copied path from a different machine or run repeated output commands over existing evidence.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") && cd "$LAB_DIR" && export LAB_DIR
stat -c 'mode=%a uid=%u' "$LAB_DIR"
mkdir -m 700 evidence
printf 'workspace=%s\n' "$LAB_DIR"
```

Verify the preceding command succeeded, directory owner is your UID, and group/other access is absent (a set-group-ID inherited bit is possible; inspect it). Keep the workspace on a private local filesystem. In another terminal enter the exact path manually, check ownership, `cd` to it, `export LAB_DIR` and run `umask 077` again. Store raw files only inside the workspace, not inside `evidence/`. Use fresh names and Bash `set -C` (noclobber) in redirection subshells. Evidence files contain synthetic values or sanitized labels only. Avoid copying environment variables, raw journals, raw pcaps or genuine infrastructure identifiers into evidence.

## 6. Guided activity A — inventory and baseline route

Local path, ordinary user:

```bash
readlink /proc/self/ns/net
ip -br link show dev lo
ip -br addr show dev lo
ip -4 route get 127.0.0.1
ss -H -ltn 'src 127.0.0.1'
tc -s qdisc show dev lo
```

The expected interface is `lo`; the route is local and the source is normally 127.0.0.1. Actual output depends on namespace and kernel. A listener inventory can contain unrelated sockets even on a lab machine; do not probe them or include them in evidence. If isolation is unclear, stop. The qdisc query is observational. A queueing discipline (qdisc) schedules packets on an interface; `tc -s qdisc show` reads configuration and counters. Do not run `tc add`, `replace`, `change` or `del` here.

For the private path, manually enter the authorized local IPv4 address and exact dedicated interface, plus the verified peer address. On each VM separately, set the variables to its own local address and peer. Verify each value against the approved inventory and console; reject a default-route or management NIC. The example `.10`/`.20` addresses are only illustrative. Use one fixed peer, not a range.

```bash
read -r -p 'Approved dedicated interface: ' LAB_IF
read -r -p 'Approved local IPv4: ' LAB_LOCAL
read -r -p 'Approved peer IPv4: ' LAB_PEER
python3 - "$LAB_LOCAL" "$LAB_PEER" <<'PY'
import ipaddress, sys
try:
    a,b = map(ipaddress.IPv4Address,sys.argv[1:])
    private=[ipaddress.IPv4Network(n) for n in ('10.0.0.0/8','172.16.0.0/12','192.168.0.0/16')]
    if a==b or not any(a in n and b in n for n in private):
        raise ValueError('expected distinct RFC1918 peers')
except ValueError as e:
    raise SystemExit(str(e))
print('address syntax accepted; authorization must be separately verified')
PY
```

Proceed only if validation returned zero and the exact addresses and interface are authorized. A syntax helper cannot validate actual isolation. Do not set or change addresses. The route inspection must show the approved device and source; if it does not, stop rather than repair routing. Use the console to verify both VMs.

```bash
ip -br addr show dev "$LAB_IF"
ip -4 route get "$LAB_PEER" from "$LAB_LOCAL"
ip -4 neigh show to "$LAB_PEER" dev "$LAB_IF"
tc -s qdisc show dev "$LAB_IF"
```

Record the qdisc kind, parent/root, handle and configured parameters separately from dynamic counters. Capture only the approved interface, not `any`. Compare before/after configuration, not byte-for-byte statistics. Verify host CPU and available space using scoped observations such as `df -Pk "$LAB_DIR"`, `getconf _NPROCESSORS_ONLN`, and `ps -p OWNED_PID -o pid,pcpu,rss,etime` (substitute an independently verified owned numeric PID). `%CPU` may describe lifetime average, RSS is not unique memory, and a single snapshot is not a precise benchmark. Do not run a continuous monitor. Record whether other workloads were present, VM CPU scheduling and the measured interval.

## 7. Guided activity B — bounded latency and application baseline

For local path use `TARGET=127.0.0.1`; for admitted private path use `TARGET=$LAB_PEER`. Verify the variable before the test. Use only an allowed ICMP target. A private route can exist despite an unavailable peer.

```bash
TARGET=127.0.0.1  # Local path only; private path uses the independently verified LAB_PEER.
timeout -k 1s 6s ping -n -c 3 -W 1 "$TARGET"
ping_rc=$?
printf 'ping exit=%s\n' "$ping_rc"
```

The three probes are a small RTT sample, not a rigorous loss estimate. An exit code of 2 (iputils error) can indicate raw/dgram socket permissions; no packets transmitted means no loss or RTT measurement. Timeout wrapper status 124 indicates its deadline, not a numeric packet-loss percentage. Record the actual transmitted and received count, minimum/mean/maximum RTT, and reported time units if available. A successful ping does not prove HTTP availability. Do not retry a permission error with sudo.

### Start the original loopback fixture

Reuse `mock_api.py` from Lab 02 or save the exact supplied roadmap code below in a fresh file in terminal A. It is a teaching fixture, not a production service. It binds only loopback with an ephemeral port and provides deterministic synthetic endpoints. Do not edit it to bind a private NIC or wildcard; the private iperf branch uses a separately approved server. The optional TLS mode is reused from previous lessons but not needed here.

```python
import http.server
import json
import ssl
import sys
from urllib.parse import urlsplit, parse_qs

class Mock(http.server.BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def respond(self, send_body=True):
        url = urlsplit(self.path)
        status = 200
        data = {"status": "ok", "request_id": "lab-01"}
        if url.path == "/unready":
            data = {"status": "degraded", "request_id": "lab-02"}
        elif url.path == "/limited":
            status, data = 429, {"error": "rate_limited"}
        elif url.path == "/unauthorized":
            status, data = 401, {"error": "unauthorized"}
        elif url.path == "/error":
            status, data = 500, {"error": "synthetic_failure"}
        elif url.path == "/echo":
            data = {"q": parse_qs(url.query).get("q", [""])[0]}
        elif url.path not in ("/health", "/artifact", "/broken"):
            status, data = 404, {"error": "missing"}
        if url.path == "/artifact":
            body, kind = b"id,value\n1,5\n", "application/octet-stream"
        elif url.path == "/broken":
            body, kind = b"not JSON", "application/json"
        else:
            body, kind = json.dumps(data).encode(), "application/json"
        self.send_response(status)
        self.send_header("Content-Type", kind)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        if send_body:
            self.wfile.write(body)

    def do_GET(self):
        self.respond()

    def do_HEAD(self):
        self.respond(False)

    def do_POST(self):
        try:
            n = int(self.headers.get("Content-Length", "0"))
        except ValueError:
            self.send_error(400)
            return
        if self.path != "/echo" or not 0 <= n <= 4096:
            self.send_error(400)
            return
        try:
            self.connection.settimeout(3)
            value = json.loads(self.rfile.read(n))
        except (ValueError, OSError):
            self.send_error(400)
            return
        body = json.dumps(value).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

with http.server.HTTPServer(("127.0.0.1", 0), Mock) as server:
    if sys.argv[1:] == ["--tls"]:
        context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
        context.load_cert_chain("cert.pem", "key.pem")
        server.socket = context.wrap_socket(server.socket, server_side=True)
    elif sys.argv[1:]:
        raise SystemExit("Usage: mock_api.py [--tls]")
    server.socket.settimeout(3)
    print(server.server_port, flush=True)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass
```

```bash
timeout -k 2s 180s python3 mock_api.py
```

Record the printed port, confirm the owned Python process and binding via `ss -ltnp` in terminal B. Verify no unrelated listener can be mistaken for this fixture. Enter the real value, then execute only if validation succeeds. Use a new mock phase if the deadline expires; never assume the old port is still yours.

```bash
read -r -p 'Actual owned mock port: ' PORT
if ! [[ $PORT =~ ^[0-9]{1,5}$ ]] || (( 10#$PORT < 1024 || 10#$PORT > 65535 )); then
    printf 'Invalid port; stop\n' >&2
    exit 1
fi
PORT=$((10#$PORT))
ss -ltnp "sport = :$PORT"
```

Use exactly one request for the baseline. `-q` first disables curl's default configuration; `--noproxy '*'` is appropriate only for this verified owned loopback fixture. `--max-filesize` has limitations for unknown-length responses on older curl versions; here the controlled mock sends a small known-length body, and a post-transfer size check is also required. No redirects or retries. Write output into a fresh directory. The timing fields are cumulative seconds from request start, not separate additive stages.

```bash
CASE=$(mktemp -d "$LAB_DIR/http-baseline.XXXXXXXX") || exit 1
(
    set -C
    curl -q --noproxy '*' --connect-timeout 2 --max-time 4 --max-filesize 4096 \
        -sS -o "$CASE/body.json" \
        -w '%{http_code}\t%{time_connect}\t%{time_starttransfer}\t%{time_total}\n' \
        "http://127.0.0.1:$PORT/health" > "$CASE/timing.tsv"
)
curl_rc=$?
printf 'curl exit=%s\n' "$curl_rc"
```

Do not parse a failed transfer as success. If `curl_rc` is nonzero or either file is absent, mark the baseline failed or blocked and review the scoped failure. If zero, independently check exact status, body size and semantic equality. Only a healthy verified response is comparable with another healthy response.

```bash
IFS=$'\t' read -r http connect first total < "$CASE/timing.tsv"
if [[ $curl_rc == 0 && $http == 200 ]] &&
   [[ $(wc -c < "$CASE/body.json") -le 4096 ]] &&
   jq -es 'length == 1 and .[0] == {status:"ok",request_id:"lab-01"}' "$CASE/body.json" >/dev/null; then
    printf 'verified healthy mock\n'
    printf 'connect_s=%s first_byte_s=%s total_s=%s\n' "$connect" "$first" "$total"
else
    printf 'baseline not verified\n' >&2
fi
```

The known body provides a separate application oracle; the check uses slurp (`-s`) to reject multiple JSON documents. Compare TCP connection time, time to first byte and total time, converting seconds to milliseconds by multiplying by 1,000. Time to first byte includes server work, transport and other factors; it is not a direct one-way latency measurement. A loopback sample cannot establish private switch throughput. Keep the fixture running only for the next capture phase, or stop and start a fresh one after reviewing the time budget.

## 8. Guided activity C — authorized TCP capture

Only on an admitted disposable VM with explicit authorization to capture the selected synthetic flow. No capture of shared loopback services, physical NICs, all interfaces or unrelated sessions. Stop if an approved privilege policy is absent. Do not grant CAP_NET_RAW or run a privileged container to make it work. Use the instructor console or the approved narrow sudo command; `sudo -n` avoids interactive prompts and fails if unauthorized. Never change a sudo policy in this lab.

Three terminals: A owns the HTTP mock; B performs the bounded foreground capture; C sends one request after capture readiness. Each must independently use the same verified actual `PORT`, namespace and private workspace. Before capture, confirm the server socket is still owned. Capture the approved local TCP port on IPv4 loopback only. `-p` avoids requesting promiscuous mode; `-nn` prevents name resolution; `-c` caps packet count; `-s` caps captured bytes per packet; the BPF filter restricts the flow. Snaplen 96 may still include payload. The `-w -` stream is a binary classic pcap savefile; never send it to the terminal or share it. The ordinary shell opens the file with restrictive permissions, not the privileged program.

Terminal B, only when approved:

```bash
(
    umask 077
    set -C
    sudo -n timeout --signal=INT --kill-after=2s 10s tcpdump \
        -i lo -p -nn -c 12 -s 96 -w - \
        "ip and tcp and host 127.0.0.1 and port $PORT" > "$LAB_DIR/tcp-01.pcap"
)
cap_rc=$?
printf 'capture wrapper exit=%s\n' "$cap_rc"
```

Start C only after B reports capture readiness and A is verified still alive. No extra TCP readiness request that could pollute this trace. Capture and request must overlap; if readiness or timing is missed, record the attempt as incomplete rather than increasing bounds. One repeat is allowed only after reviewing and stopping the original capture, with a fresh filename and budget. Terminal C sends one application request (same exact procedure as B baseline above with fresh `CASE`, or the compact equivalent below). Preserve HTTP code and body verification separately from the capture status.

```bash
CASE=$(mktemp -d "$LAB_DIR/http-capture.XXXXXXXX") || exit 1
curl -q --noproxy '*' --connect-timeout 2 --max-time 4 --max-filesize 4096 \
    -sS -o "$CASE/body.json" -w '%{http_code}\n' \
    "http://127.0.0.1:$PORT/health" > "$CASE/status.txt"
rc=$?
if [[ $rc == 0 && $(cat "$CASE/status.txt") == 200 ]] &&
   [[ $(wc -c < "$CASE/body.json") -le 4096 ]] &&
   jq -es 'length == 1 and .[0] == {status:"ok",request_id:"lab-01"}' "$CASE/body.json" >/dev/null; then
    printf 'capture traffic verified\n'
else
    printf 'capture traffic not verified\n' >&2
fi
```

Wait for B to return; if packet limit reached it may return 0, deadline may yield 124, other status needs review. A deadline is not packet loss. If no ready message or a permission error, do not assume any capture occurred. SIGKILL may leave an incomplete savefile. Inspect permissions and length before decoding; for classic pcap, 24-byte global header + at most 12 × (16-byte per-record header + 96 bytes) = 1,368 bytes. This is a calculated format bound, not a guarantee for other file formats or every possible tool behavior. Verify the actual file format; unexpected format, size or ownership requires stopping and instructor review. A header-only file has no useful packet record.

```bash
stat -c 'mode=%a uid=%u bytes=%s' "$LAB_DIR/tcp-01.pcap"
wc -c < "$LAB_DIR/tcp-01.pcap"
```

Offline read only a known-provenance, private, approved capture, without elevation. No `-A`, `-X`, `-XX`, or raw hex output. The ordinary default summary is still sensitive; view privately. `TZ=UTC` standardizes displayed timezone but cannot correct clock skew.

```bash
TZ=UTC timeout -k 2s 5s tcpdump -nn -tttt -c 12 -r "$LAB_DIR/tcp-01.pcap" \
    "ip and tcp and host 127.0.0.1 and port $PORT"
```

Identify direction using endpoints, SYN (`[S]`), SYN-ACK (`[S.]`), ACK (`[.]`), payload-bearing segments via reported lengths, and FIN/RST if visible. TCP sequence numbers may be relative in the printed output. Note whether the handshake was complete within the bounded capture. Do not require FIN to be present when the count cap stops recording early. Capture is observation, not an application proof. A repeated sequence range can suggest retransmission but may also reflect capture duplication, offload, reordering or spurious retransmission; use sender metrics and additional approved evidence. Captured/kernel-dropped counts describe the capture subsystem; they are not end-to-end packet-loss counts. `-p` and a filter reduce scope, not eliminate sensitive information.

Write a sanitized table with relative timestamps, labels C/S, flags, relative sequence ranges if useful, and payload lengths only. Do not copy literal payload, full headers, real ports/address pairs, interface identifiers or raw packet bytes into published work. Note capture status, number of records, snaplen and capture limitations. Stop A with Ctrl-C or let the bounded command end; confirm only the owned listener disappeared. Do not kill any unrelated process if the port has been reused.

## 9. Guided activity D — UDP observation

Use the existing one-shot echo fixture from Lab 02, section H. Reuse its exact `udp_echo.py` and `udp_client.py` rather than creating another protocol. A single exchange is not a measurement of statistically representative loss. The 8-byte synthetic payload is `lab-udp` followed by LF. No UDP probe against arbitrary ports.

Start a fresh fixture in A using the already reviewed Lab 02 command:

```bash
timeout -k 2s 30s python3 udp_echo.py
```

In B and C independently enter the printed port and verify the owned UDP socket. Do not send a readiness datagram; the fixture accepts one datagram and closes. If the port or owning process cannot be confirmed, stop. In B use the same capture admission requirements as activity C. If unavailable, run the ordinary echo test only and use the synthetic UDP trace in section 13.

```bash
read -r -p 'Actual owned UDP echo port: ' UDP_PORT
if ! [[ $UDP_PORT =~ ^[0-9]{1,5}$ ]] || (( 10#$UDP_PORT < 1024 || 10#$UDP_PORT > 65535 )); then
    exit 1
fi
UDP_PORT=$((10#$UDP_PORT))
ss -lunp "sport = :$UDP_PORT"
```

```bash
(
    umask 077
    set -C
    sudo -n timeout --signal=INT --kill-after=2s 10s tcpdump \
        -i lo -p -nn -c 12 -s 96 -w - \
        "ip and udp and host 127.0.0.1 and port $UDP_PORT" > "$LAB_DIR/udp-01.pcap"
)
udp_cap_rc=$?
printf 'UDP capture wrapper exit=%s\n' "$udp_cap_rc"
```

After capture readiness, terminal C uses Lab 02's alternate Python client with independently verified actual port. It validates the source endpoint and payload and has a two-second receive deadline. Use only one datagram per attempt.

```bash
UDP_CASE=$(mktemp -d "$LAB_DIR/udp-observe.XXXXXXXX") || exit 1
printf 'lab-udp\n' > "$UDP_CASE/expected.bin"
timeout -k 1s 4s python3 udp_client.py "$UDP_PORT" > "$UDP_CASE/received.bin"
udp_rc=$?
cmp -s "$UDP_CASE/expected.bin" "$UDP_CASE/received.bin"
cmp_rc=$?
printf 'client_exit=%s compare_exit=%s bytes=%s\n' "$udp_rc" "$cmp_rc" "$(wc -c < "$UDP_CASE/received.bin")"
```

Both exits must be zero and the byte count eight. A failed client or comparison remains a failed/incomplete exchange even if a capture has UDP records. After A and B return, inspect the capture's private permissions and bound as in section 8; then decode locally if authorized.

```bash
TZ=UTC timeout -k 2s 5s tcpdump -nn -tttt -c 12 -r "$LAB_DIR/udp-01.pcap" \
    "ip and udp and host 127.0.0.1 and port $UDP_PORT"
ss -H -lunp "sport = :$UDP_PORT"
```

Expected metadata: one client-to-server datagram and one server-to-client echo, no TCP three-way handshake. The 8 bytes are UDP payload; the UDP header adds 8 bytes. IP and link-layer headers add more. Actual captured records can differ due to observation windows, offload, link type or duplication. An echoed application payload verifies one exchange, not global delivery guarantees. If no capture, report UDP exchange actual if measured, capture pending. Never infer UDP success from `nc -z` TCP mode.

## 10. Guided activity E — capped private performance baseline

Use Path B only if both disposable VMs, actual addresses, console and private link are admitted, iperf3 is installed on both and the exact installed options are reviewed. Do not use a public server, real LAN or general Internet test. Ensure port 5201 is specifically approved on the private server for TCP control and the selected protocol's data. UDP needs TCP control as well as UDP traffic. Do not open a firewall, alter routes or add a forwarding rule here. If existing policy does not permit the experiment, stop. No simultaneous captures during the baseline trials: capture can itself affect the measurement. Prefer measuring a separate matched capture experiment, not comparing a captured baseline with an uncaptured later trial.

Choose TCP for two or three sequential repetitions, or UDP for two or three. Optional second protocol is separately approved, not combined into one unbounded session. Document exact client/server private addresses and NICs in private notes; in published evidence use labels. On server set `LAB_SERVER` to the verified local address from activity A. On client set `LAB_SERVER` to the verified peer and `LAB_CLIENT` to the verified local address. On each host verify its own route/address and permissions first. Use `TEST_PORT=5201` only if the port is confirmed unused and approved; if occupied, stop and consult instructor rather than terminating the owner. Before each repetition on server, inspect both TCP and UDP socket inventories for that port. Do not use a connection probe against a one-off server.

```bash
TEST_PORT=5201
ss -H -ltnp "sport = :$TEST_PORT"
ss -H -lunp "sport = :$TEST_PORT"
```

In a fresh server terminal, with `LAB_SERVER` independently verified as the server's own dedicated private NIC address, run a one-off server for each trial. Inspect local socket readiness in another server terminal; no network readiness probe. If the socket binds wildcard or another address, stop before starting client. Record process identity and actual server exit status.

```bash
timeout -k 2s 30s iperf3 -s -B "$LAB_SERVER" -p "$TEST_PORT" -1
server_rc=$?
printf 'server exit=%s\n' "$server_rc"
```

On the client, after the instructor confirms server readiness, use the same protocol, five-second duration, direction and cap for each repetition. Check that the client route uses its approved local address. Specify `-P 1` because `-b` applies per stream. These two blocks are alternatives; choose one for the admitted protocol. `-B` binds the local source IP; it does not independently guarantee route or interface selection. No `-b 0`, `-P` greater than one, `--bidir`, omit/warmup extensions or extra concurrent workloads. Optional reverse mode in lesson 32 is outside this baseline unless separately authorized; do not mix forward and reverse trial results.

TCP:

```bash
timeout -k 2s 12s iperf3 -c "$LAB_SERVER" -B "$LAB_CLIENT" -p "$TEST_PORT" \
    -t 5 -b 5M -P 1
client_rc=$?
printf 'client exit=%s\n' "$client_rc"
```

UDP (fresh server, separate approved protocol):

```bash
timeout -k 2s 12s iperf3 -c "$LAB_SERVER" -B "$LAB_CLIENT" -p "$TEST_PORT" \
    -u -t 5 -b 2M -P 1
client_rc=$?
printf 'client exit=%s\n' "$client_rc"
```

Use ordinary output and record sender/receiver rows, actual intervals, rate units, transfer bytes (if available; displayed MBytes may be rounded), TCP retransmissions if reported, UDP receiver loss count/denominator and jitter, client and server exits. If the installed version omits a field, record `not reported`, not zero. Preserve the exact version and protocol/direction. Do not combine UDP jitter with RTT mean. Do not treat iperf3 test-stream throughput as real disk throughput or model-serving performance. If a run failed, record it separately, not as zero or as a successful baseline. A successful control connection alone does not establish a complete data test.

After each trial confirm both terminal commands have returned, inspect server port, and check only the owned process state if necessary. Ensure no lingering server or client before the next one-off trial. If another process reused the port, stop. If tool timeout or client failure leaves uncertainty, use the verified console to inspect the exact owned PID, command, account and start time; stop only that process with instructor oversight. Do not run `killall`, broad `pkill` or kill an unknown listener. Record resource and setup differences between trials. A stable rate near the target suggests the selected offered load was supported, not that maximum bandwidth has been found. For UDP, compare receiver rate, loss and jitter; for TCP, compare receiver bitrate and sender retransmissions only in comparable intervals. Two or three repetitions are descriptive samples, not statistical confidence.

## 11. Guided activity F — mathematical interpretation and measurement overhead

Use decimal network rate units (1 Mbit/s = 1,000,000 bit/s), binary file units only when explicitly labeled. For actual receiver bytes B and interval t seconds:

`receiver bitrate (Mbit/s) = 8 × B / (t × 1,000,000)`.

Worked theoretical targets:

- TCP: 5,000,000 bit/s × 5 s / 8 = 3,125,000 bytes = 3.125 MB ≈ 2.980 MiB.
- UDP: 2,000,000 bit/s × 5 s / 8 = 1,250,000 bytes = 1.25 MB ≈ 1.192 MiB.
- Three TCP trials target 9.375 MB of test-stream bytes; three UDP trials target 3.75 MB. These are not hard network byte ceilings; actual pacing, overhead, retransmission, startup/control and termination differ.
- 100 packets sent and 97 received in a defined sample: `(100 − 97) / 100 × 100 = 3%`. No denominator means no valid percentage; zero transmissions is not zero loss.
- RTT sample 10, 12, 14 ms has mean 12 ms and range 4 ms; range is not a standard jitter estimator. Three values cannot support a tail-latency SLA.
- A hypothetical 2,900,000 receiver bytes over 5 seconds gives 4.64 Mbit/s. With baseline 4.90 Mbit/s, relative change `(4.64−4.90)/4.90 ×100 ≈ −5.31%`.
- For a hypothetical 5 Mbit/s stream and 40 ms RTT, bandwidth-delay product is 200,000 bits or 25,000 bytes. This is explanatory, not a TCP buffer tuning prescription.

For a classic pcap maximum of 12 records at snaplen 96, the calculated storage bound is 1,368 bytes per file, 2,736 bytes for two files (not including filesystem allocation and private logs). A small file can still expose sensitive content. A capture may consume CPU, memory and disk independently of file size. Offloads (GRO/GSO/TSO) can coalesce or segment traffic at different layers; apparent checksums and packet lengths may differ from wire traffic. A VM's scheduling, shared CPU, time sources, NIC emulation and process overhead can affect results. Do not disable offload or change buffers to make the trace look like a textbook. Record differences instead. Compare same interface, observation point, tool version, direction, protocol, payload, cap, duration, load and capture state. Use `ss -tin` scoped to the owned connection if available (for example, `ss -tin state established "( sport = :$PORT or dport = :$PORT )"` on the isolated loopback fixture, after independently confirming its port); a short connection may be gone before inspection. `ss` TCP info fields depend on kernel/version. Never interpret missing retransmission fields as zero or derive network packet loss from capture kernel-drop counts.

## 12. Guided activity G — controlled impairment and restoration planning

The roadmap deliberately chooses instructor-provided simulated latency/retransmission variation rather than learner-executed traffic-control changes. You will compare the baseline and modified dataset in section 13. No `tc` mutation command is required. `netem` is a Linux qdisc mechanism for emulating characteristics such as delay, loss, reordering and duplication on a chosen egress queue. A configured delay is not an exact measured RTT; timers, queue limits, offload and traffic direction matter. Delay applied to one outgoing path may increase a round trip by approximately that one delay; delay on both directions may add both. For example, with baseline 12 ms and ideal 20 ms delay in one traversed direction, expected RTT about 32 ms; if 20 ms applied in both traversed directions, about 52 ms. Real observations need not equal these predictions. Random loss configured in a qdisc does not guarantee that exactly that percentage is lost in a small trial.

Design an instructor-only change plan on paper. If the instructor supplies actual recorded results from their own separately approved Tier C experiment, record provenance, exact scope, tool versions, changed setting, measured baseline and post-restoration evidence. Do not label the supplied record as personally executed. The following table is the required plan, not authorization to change a network:

| Phase | Required review and evidence |
|---|---|
| Admit | Disposable isolated guests, dedicated test-only NIC/namespace, no primary or management path, independent console, approved owner and snapshot |
| Establish original state | Read-only qdisc hierarchy, interface and address, routes, security state, baseline workload, existing management access |
| Plan one change | One small delay scenario, explicit direction and queue scope, duration, resource budget, expected measurable difference and restoration steps |
| Approve | Instructor separately validates exact installed mechanism, backup or snapshot, no effect on unrelated traffic; rejects unsupported environment |
| Observe | Same matched test conditions, bounded samples, timestamps and resource notes; no expanding the scope to force loss |
| Restore | Instructor restores reviewed original qdisc/configuration or verified snapshot through console; do not blindly delete root qdisc because it may have existed before |
| Verify | Compare qdisc kind/handles/hierarchy/settings and interface/address/route/security with before state, not dynamic counters; verify baseline management and repeat an approved small application or connectivity test |
| Escalate | Stop if original state is not established; preserve sanitized evidence and have the owner recover through console |

Do not introduce impairment on host, WSL, shared container, physical interface, default route, management interface or shared virtual switch. Even inside a VM, an administrative command can cut off SSH or affect other traffic. A snapshot is not a substitute for an independent console or correct restoration. Do not make an unapproved privilege escalation. If the instructor cannot provide independently validated restoration, retain the simulated path. In your actual no-change path, verify the initial and final read-only configuration and explicitly record `no impairment applied`. This is legitimate cleanup evidence, not proof that a real change was rolled back.

## 13. Guided activity H — synthetic trace and matched comparison

All observations in this section are **invented for learning**. They are not captured packets, not iperf3 native JSON, not recorded performance and not a test of netem. Use this path for missing tools, unavailable permissions or absent VM isolation. Do not create a fake pcap; no binary capture is supplied.

### 13.1 Simplified TCP metadata

Relative times and sequence numbers are intentionally simplified; SYN consumes one sequence number. `C` and `S` are client/server labels, not actual endpoints. Rows depict one illustrative sender observation point; packet loss is not directly established.

| Time (ms) | Direction | Flags | Seq / ACK | Payload bytes |
|---:|---|---|---|---:|
| 0 | C → S | SYN | seq 100 | 0 |
| 5 | S → C | SYN, ACK | seq 900 ack 101 | 0 |
| 10 | C → S | ACK | seq 101 ack 901 | 0 |
| 11 | C → S | ACK, PSH | seq 101..141 ack 901 | 40 |
| 220 | C → S | ACK, PSH | seq 101..141 ack 901 | 40 |
| 231 | S → C | ACK | seq 901 ack 141 | 0 |

The first three rows resemble a TCP handshake. The repeated data sequence range `[101,141)` is consistent with retransmission; this trace does not distinguish loss of the original data, lost/delayed ACK, reordering, capture duplication or other mechanisms. A later ACK is evidence of acknowledgment, not proof of application correctness. Time between the two transmissions is 209 ms; this interval alone does not prove which retransmission algorithm or timer fired. Do not infer that the RTT was 209 ms. This example is not a claim that any actual packet was lost.

Simplified UDP metadata, separate synthetic exchange:

| Time (ms) | Direction | Protocol | Payload bytes |
|---:|---|---|---:|
| 0 | C → S | UDP | 8 |
| 3 | S → C | UDP | 8 |

There is no TCP handshake in this echo exchange. The table does not establish byte equality; the actual Lab 02 client requires exact response bytes and source verification. Do not confuse a standalone UDP echo with iperf3 UDP, which uses a TCP control channel.

### 13.2 Matched synthetic baseline dataset

All TCP rows below assume a forward single-stream test at 5 Mbit/s target, five seconds, same path, tool and load. They are constructed values, not native iperf3 output. The altered scenario is illustrative, not an actual injected delay. The RTT probe samples are separate from the throughput runs. The 100-packet delivery sample is a separate hypothetical observation with a known denominator; it is not a count of packets in a 12-record capture or a permitted instruction to send 100 probes.

| Condition | Receiver bytes (three trials) | Sender retransmissions (three trials) | RTT samples (ms) | Sample sent / received |
|---|---|---|---|---|
| Baseline | 3,062,500; 3,025,000; 3,100,000 | 0; 1; 0 | 10; 12; 14 | 100 / 100 |
| Modified | 2,900,000; 2,750,000; 2,850,000 | 3; 4; 2 | 30; 32; 34 | 100 / 97 |

The calculated synthetic rates are baseline 4.90, 4.84, 4.96 Mbit/s; modified 4.64, 4.40, 4.56 Mbit/s. Mean baseline 4.90; modified 4.5333…; relative change approximately −7.48%. RTT means 12 and 32 ms, both ranges 4 ms. Sample loss 0% and 3%, not a network-wide claim. Retransmission counts are not loss percentages. A plausible explanation is impairment on the test path, but CPU scheduling or a changed receiver bottleneck could also contribute. In the simulated comparison the scenario is defined by its author, not identified causally through measurements. Real diagnosis needs controlled comparisons and competing hypotheses.

### 13.3 Verify the calculations with a small supplied helper

The following helper reads only the fixed teaching data embedded in it. It has no network access and is not an iperf3 JSON parser. Save as `compare_simulated.py` in a new file. Its output must always remain labeled simulated. Independently recalculate at least one rate, mean, loss and relative change by hand. No real benchmark can be inferred from executing the arithmetic.

```python
from fractions import Fraction
from statistics import mean

D = {
    'baseline': {'bytes': [3062500,3025000,3100000], 'rtt': [10,12,14], 'sent':100,'received':100},
    'modified': {'bytes': [2900000,2750000,2850000], 'rtt': [30,32,34], 'sent':100,'received':97},
}

def metrics(row):
    if not row['bytes'] or any(type(x) is not int or x < 0 for x in row['bytes']):
        raise ValueError('invalid byte samples')
    if not row['rtt'] or any(type(x) is not int or x < 0 for x in row['rtt']):
        raise ValueError('invalid RTT samples')
    n,k = row['sent'],row['received']
    if type(n) is not int or type(k) is not int or n <= 0 or not 0 <= k <= n:
        raise ValueError('invalid delivery counts')
    rates = [Fraction(8*x,5*1_000_000) for x in row['bytes']]
    return rates,mean(rates),mean(row['rtt']),max(row['rtt'])-min(row['rtt']),Fraction(100*(n-k),n)

if __name__ == '__main__':
    results = {name: metrics(row) for name,row in D.items()}
    print('evidence_kind=simulated')
    for name,(rates,avg,rtt,span,loss) in results.items():
        print(f'{name}: rates_Mbit_s={",".join(f"{float(x):.2f}" for x in rates)} '
              f'mean_Mbit_s={float(avg):.4f} mean_RTT_ms={rtt:.2f} '
              f'RTT_range_ms={span} loss_percent={float(loss):.2f}')
    baseline,modified=results['baseline'][1],results['modified'][1]
    if baseline <= 0:
        raise SystemExit('relative change undefined for zero baseline')
    print(f'relative_rate_change_percent={float(100*(modified-baseline)/baseline):.2f}')
```

```bash
timeout -k 1s 4s python3 compare_simulated.py
```

The exact values above are expected arithmetic outputs, not independently measured traffic. The helper is limited to five-second, integer-byte and integer-RTT examples. For real measurements use the reported actual interval and precision, not the fixed five-second assumption. Do not substitute unavailable metrics with these numbers in an actual evidence record.

## 14. Troubleshooting and resource considerations

| Symptom | Possible explanations | Next safe discriminating observation |
|---|---|---|
| Ping permission error | Raw sockets restricted, tool capability missing | Record exit and diagnostic; skip ICMP |
| Ping no reply | Policy, endpoint, path, ICMP handling | Verify route and authorized application test; do not assume host down |
| No capture records | Wrong port/context, missed interval, filter, denied capture | Confirm actual socket and capture readiness; use one bounded repeat only if approved |
| Capture dropped-by-kernel nonzero | Capture buffer or processing limits | Record capture subsystem limitation, not peer packet loss |
| Repeated TCP sequence range | Retransmit, duplicate observation, reordering | Compare scoped TCP stats and matched sender metrics if available |
| UDP send exits zero but echo missing | Delivery/receive issue, wrong fixture, timing | Check owned server state and exact byte oracle; no port scans |
| iperf3 cannot connect | No one-off server, wrong endpoint, policy or route | Read-only server socket and route check; do not change firewall |
| TCP near rate cap | Offered load achieved | Do not infer link maximum; compare only matched conditions |
| UDP loss reported | Offered traffic, queues, receiving host, accounting | Compare receiver denominator and resource state; do not increase load |
| Higher HTTP TTFB but similar RTT | Server processing, queueing, client runtime | Separate application timing from network probes |
| Changed qdisc config or access lost | Unapproved/unexpected state | Stop and use instructor console; no global reset |

Capture filtering, socket monitoring, logging and benchmark traffic themselves consume resources. Keep capture separate from baseline unless the comparison explicitly controls the observation overhead. Record whether hardware/virtual offload, CPU contention, virtualization, timestamp resolution, sampling windows or different clock sources limit inference. Never extrapolate from a short low-rate sample to production network capacity. Do not raise test rate or add parallel clients to diagnose a failure.

## 15. Independent activities — do not use a supplied solution

Complete these after guided work. Explain the evidence behind each result; an unavailable environment means pending practical gate, not a fabricated success. No full solutions are supplied.

1. Draw your admitted topology with exact private observation contexts; provide a sanitized version and explain why two loopbacks are not automatically the same endpoint.
2. Independently choose an approved synthetic TCP service port, design the narrow filter and justify every option and stop criterion. Perform only in the admitted capture environment; otherwise specify what remains pending.
3. Explain a fresh synthetic UDP echo result and independently verify source endpoint and exact received bytes; explain why one echo cannot establish network-wide packet loss.
4. Recalculate the source-required sample `100 sent / 97 delivered`, RTT `10 / 12 / 14 ms` and the mean/relative change for a different provided throughput pair: baseline 4.72 and later 4.18 Mbit/s. Show units and do not copy the guided comparison's result.
5. Given the following independent synthetic observation (not the guided trace): one SYN, a later SYN with identical sequence number, then SYN-ACK and ACK, propose at least two plausible explanations and a discriminating test. Avoid asserting root cause.
6. Plan two or three same-direction, same-protocol capped iperf3 trials, including server readiness, resource budget and verification of shutdown. If admitted, execute them and record actual sender/receiver rows; otherwise label planned execution pending.
7. Design an instructor-only impairment/restoration checklist for a dedicated VM link with a preexisting qdisc; explain why deleting the root qdisc may not restore the original state. Do not execute changes.
8. Independently review your sanitized evidence and test that an altered copy fails digest validation. Explain what the digest does not establish and provide a cleanup record.

Reasoning questions: Why may an ACK be absent in a short capture? How does the same number of lost packets but a different transmitted-packet denominator affect the loss percentage? Why does rate cap near 5 Mbit/s not measure the full link capacity? Why is one-way delay not generally RTT/2? What changes between a packet capture time and an application clock? Answer in your own words. Request review after attempting these, not before.

## 16. Deliverables and independent verification

The roadmap requires `network-baseline.md` and sanitized observations. Use a private `evidence/` directory; suggested additional filenames below are evidence organization, not additions to the curriculum tree. Create each once after the corresponding assessment. No raw pcap, keys, real hostnames, literal infrastructure addresses or raw packet dumps are submitted. Only learner-authored summaries with necessary sanitized information. Do not present expected outputs as actual; use status labels `actual-local`, `actual-private-vm`, `supplied-recorded`, `simulated`, `theoretical`, `pending`, `blocked`, `not-applicable`. For supplied recordings note owner, consent and provenance; do not claim personally measured values.

```text
evidence/
  network-baseline.md
  capture-summary.tsv
  trial-summary.tsv
  cleanup.md
  evidence.sha256
```

`network-baseline.md` should contain UTC date/time, approved scope and topology, actual environment and tool versions, protocol/direction, before/after configuration summary, comparison conditions, measured or simulated source labels, commands (sanitized), explicit status/units/intervals, expected and actual observations, calculations, competing hypotheses, independent checks, unresolved gaps and conclusion. Include `pending` rows rather than deleting absent gates. `capture-summary.tsv` suggested columns: evidence_kind, phase, protocol, relative_ms, direction, flags_or_type, payload_bytes, note. `trial-summary.tsv`: evidence_kind, condition, trial, protocol, direction, duration_s, target_mbit_s, sender_mbit_s, receiver_mbit_s, retransmissions, udp_lost, udp_total, udp_jitter_ms, client_exit, server_exit, notes. Missing fields use `NA` or `not_reported`, not fabricated zeros. `cleanup.md` records actual owned process exit, listener absence or reuse, capture disposition, unchanged configuration or verified instructor restoration, and unresolved issues. The files may contain headings only plus explicit pending rows where activity was blocked; do not certify a live gate from such rows.

Verify exact artifact bytes independently; file digests protect byte consistency, not truth or authenticity of claims. Use only the four reviewed filenames, not a wildcard or raw capture. Check all four are regular, non-symlink, owned private files, and inspect contents for sensitive details before computing a manifest. After writing and reviewing evidence, use the following in the private workspace.

```bash
(
    cd "$LAB_DIR/evidence" || exit 1
    umask 077
    set -C
    sha256sum -- network-baseline.md capture-summary.tsv trial-summary.tsv cleanup.md > evidence.sha256
)
manifest_rc=$?
printf 'manifest exit=%s\n' "$manifest_rc"
```

If any file is absent or the command fails, do not reuse a partial manifest. Keep the failed attempt private, diagnose the reason and use a fresh evidence attempt; do not overwrite a valid manifest. Check the manifest contents are exactly the four fixed expected basenames, without path traversal or extra entries. Only verify an owned, locally generated trusted manifest, not arbitrary supplied path lists.

```bash
(
    cd "$LAB_DIR/evidence" || exit 1
    sha256sum -c -- evidence.sha256
)
```

Use an independent check of a chosen digest (for example Python standard-library `hashlib.sha256` on the approved exact file). Copy evidence to a fresh private test directory for a negative integrity test; modify only the copy, not the accepted original. Verify the altered copy fails and remove the test directory according to the cleanup procedure. This negative exercise is for you to implement independently.

## 17. Cleanup, rollback and recovery

1. Stop owned mock/echo processes in their own foreground terminals, and wait for capture and iperf3 commands to exit; record each actual exit. If a command is still active beyond bounds, stop the exact owned process with console assistance after checking PID, account, command and start time. Do not signal unrelated processes. Verify the expected TCP and UDP listener absence at the recorded ports with `ss` after termination; if reused, record that the original process ended and do not touch the new owner.
2. Check that no owned capture/iperf3/fixture process remains. Inspect only known PIDs and paths; no broad process killing. An absent listener alone does not establish all processes ended. Any lingering owned process requires resolution or escalation before completion.
3. In the no-change path repeat the approved interface/address/route and read-only qdisc inspections from activity A. Compare structural fields, not dynamic counters. Record actual before/after and `no impairment applied` if true. If the instructor independently performed a controlled change, require their actual restoration evidence, recovered access, baseline test and reviewed original configuration. If not verifiable, restoration is pending, not passed.
4. Keep raw captures private until authorized assessment completes. Thereafter remove only the exact two owned capture files if created; do not delete other evidence. Removing files does not guarantee physical erasure from snapshots, backups or SSDs; follow the lab owner's retention policy. Do not copy raw captures outside the workspace or into a repo. Use no raw pcap screenshots or sharing. If cleanup cannot be confirmed, record pending and escalate.
5. Retain only approved sanitized evidence. Remove disposable fixture scripts/body copies only when no longer needed and after review. No `rm -rf` of unchecked variables, broad glob deletion, global network resets, firewall changes or forced deletion of unrelated namespaces. Retire disposable VM snapshots per instructor policy. Record whether cleanup is actual, blocked, or pending. The learner may retain the curriculum file itself and the sanitized evidence only.

Illustrative final read-only checks for a completed local HTTP phase: use verified variables from this session, not stale values; repeat for UDP and private port only in the corresponding context.

```bash
ss -H -ltnp "sport = :$PORT"
ip -br addr show dev lo
ip -4 route get 127.0.0.1
tc -s qdisc show dev lo
```

After assessment, verify the exact owned directory and filenames, then remove only the raw files actually created there. Skip absent files. Never use sudo for deleting these ordinary-user-owned files. An example for an owned TCP capture:

```bash
if [[ -n ${LAB_DIR:-} && -d $LAB_DIR && -O $LAB_DIR && -f $LAB_DIR/tcp-01.pcap && ! -L $LAB_DIR/tcp-01.pcap ]]; then
    rm -- "$LAB_DIR/tcp-01.pcap"
    test ! -e "$LAB_DIR/tcp-01.pcap"
fi
```

Manually verify the exact workspace path and capture provenance before this command; the condition is a guard, not proof of provenance. Apply the same reviewed single-file procedure for the owned UDP capture only if one was created. Check absence and record the result. Never recreate a capture to meet cleanup evidence.

## 18. Laboratory acceptance criteria and mastery gate

A lab can be completed conceptually with Path C but cannot be marked full practical mastery without mandatory live evidence. The actual practical gate remains pending if capture or benchmarking capability is unavailable. Do not require real impairment as a prerequisite; the controlled variation is explicitly simulated or instructor-provided. No score compensates for an authorization or privacy violation. A reviewer should independently rerun or verify the relevant bounded activities in a fresh admitted environment.

| Gate | Acceptance evidence | If environment is unavailable |
|---|---|---|
| G1 | Approved target/interface, isolation, owner, resource limits and recovery plan | No active tests; pending |
| G2 | Actual read-only inventory and route evidence; bounded ICMP or documented permission failure | Mark blocked fields accurately |
| G3 | Actual healthy local HTTP response and timing with exact status/body check | Pending live fixture |
| G4 | Actual scoped TCP capture, count/time/snaplen, sanitized handshake interpretation | Synthetic trace supports theory only |
| G5 | UDP echo verified and scoped capture or labeled interpretation | Missing live UDP capture pending |
| G6 | 2–3 approved comparable capped iperf3 trials for one protocol, one-off shutdown | Pending live benchmark |
| G7 | Correct independent loss, RTT, rate, volume and change calculations | May pass offline |
| G8 | Cautious evidence-based retransmission and resource interpretation | May pass using labeled synthetic samples |
| G9 | Instructor-only change/rollback reasoning, matched simulation or supplied record | No live mutation required |
| G10 | Actual safe cleanup and unchanged configuration or verified instructor restoration | Mark actual missing cleanup pending |
| G11 | Independent activities, sanitized deliverables and digest verification | No fabricated evidence; independent review required |

Reject the lab regardless of other scores if unauthorized traffic/capture, unapproved configuration changes, secret disclosure, rate-cap violation, unsafe cleanup or fabricated evidence occurs. Stop and remediate with the instructor before any new attempt. Distinguish independent learner competence from instructor examples, and a passing arithmetic helper from a live measurement. Retain a pending status for any mandatory missing live test. Require explanation of two competing hypotheses and at least one safe discriminating observation before accepting diagnostic reasoning.

## 19. Downstream handoff

This is the eighth and final practical lab in this module. Next read the laboratory navigation and mastery guide (`Labs/README.md` when available). Reuse the authorized topology, verified service response, sanitized baseline and diagnostic methodology in the projects, especially `03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md`. Carry the same evidence taxonomy into the later Linux performance module. Do not treat local synthetic performance observations as production service benchmarks. Keep all unresolved freeze or practical gates visible until independently verified. Stop here until instructed to continue.
