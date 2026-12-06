# Lab 02 — Localhost Port and HTTP Endpoint Testing

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Directory:** `Labs/`  
**Original file:** `02-localhost-port-and-http-endpoint-testing.md`  
**Scheduled file:** 39/57  
**Level:** Beginner → independent foundational service diagnosis  
**Suggested active study time:** 90–150 minutes, excluding setup and prerequisite revision.

> Execution boundary: only a personally controlled, explicitly authorized isolated Linux environment; ordinary user; IPv4 loopback `127.0.0.1`; synthetic payloads; no public listeners, scanning, third-party targets, privileged commands, firewall changes, real credentials or paid APIs. A loopback socket is accessible to other permitted local processes in its namespace; loopback is not an authentication mechanism. Use a disposable VM if the shared host or container boundary is uncertain. Every displayed sample result is expected or illustrative until you record your own observations.

## 1. Purpose and engineering problem

An engineer says a local inference API is down. The application might never have started, might have bound a different IP address or port, might be occupied by a different process, or might accept connections yet return the wrong data. A TCP test can succeed even when the API is not ready. A UDP send can succeed locally even when no application answers. A request that times out can have an entirely different cause from a connection that is immediately refused. Your job is not to fix everything at once: it is to collect evidence that distinguishes these situations without disrupting another workload.

This lab uses the roadmap's shared mock API, a single-message UDP echo fixture and a deliberately delayed local HTTP fixture. They need no ML knowledge or actual model. Python is supplied as a test harness, not a programming assignment. You will compare socket state with a known process, verify TCP connectivity, check HTTP status and JSON semantics, create an isolated bind-conflict observation, reproduce a refusal or failed connection after stopping the service, and distinguish a completed request from a bounded timeout. Finally you will verify cleanup and build a concise diagnostic record. Use this work as an input to Lab 03 and Project 03, not as a substitute for those activities.

### Learning objectives

After guided practice and independent work, you should be able to:

- Identify TCP listeners, UDP bound sockets, local addresses, port numbers, and the current network namespace; explain why a numeric port alone is not enough.
- Match a socket to a known process using its PID, UID and available socket-ownership evidence. Use `lsof` where installed and explain visibility limitations when it is absent.
- Use one bounded Netcat TCP connection test and record its exit status. Demonstrate a UDP echo by verifying received bytes rather than interpreting a UDP zero-I/O probe as delivery.
- Inspect HTTP status, headers, body and curl exit status separately; verify the expected mock response contract independently using jq.
- Diagnose a controlled address-in-use error without killing the existing process or changing another application's configuration.
- Observe a stopped-service negative case and a delayed-response timeout; explain what these observations establish and what remains uncertain.
- Preserve private diagnostic evidence, verify file integrity, stop only owned services, verify listeners disappear, and explain the limitations of local testing.

## 2. Prerequisites and associated lessons

| Reference | Capability reused |
|---|---|
| [Lab 01 — Interface, route and DNS diagnosis](01-interface-route-and-dns-diagnosis.md) | Loopback, interface and namespace context; evidence workspace |
| [08-ss-listening-sockets-connections-and-port-inspection.md](../SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md) | Socket states, binding, ss filtering |
| [09-lsof-network-sockets-and-process-ownership.md](../SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md) | Ownership, file descriptors, PID visibility |
| [10-netcat-nc-tcp-udp-and-local-port-testing.md](../SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md) | Bounded TCP connection and UDP message tests |
| [11-curl-http-methods-headers-and-response-codes.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md) | HTTP status, headers and curl behavior |
| [13-curl-timeouts-retries-timing-and-safe-credential-handling.md](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md) | Deadline interpretation and credentials |
| [34-api-endpoint-health-checks-with-curl-and-jq.md](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | Exact HTTP and response-contract checks |

Reuse stage-overview safe-execution policy, Module 01 quoting/streams/exit statuses, Module 02 permissions and process ownership, Module 03 JSON parsing/checksums. The original SC02 lessons and lesson 11 are the core admission prerequisites; lesson 13 and 34 are reinforcement references because the practical timeout and JSON checks below apply their already scheduled material. The scheduled `Labs/README.md` may not yet exist: use the roadmap's lab admission and evidence contract in the meantime.

**Admission questions (answer before executing):** What is the difference between a local and remote endpoint? What does `127.0.0.1` refer to in a container? How do you record a command's status without another command overwriting it? How can you stop your own foreground process? How do you identify the exact expected JSON field? If any answer is unclear, revisit the relevant lesson. Verify the practical prerequisites instead of assuming they were satisfied by reading.

## 3. Environment, authorization and tool inventory

### 3.1 Select the execution path

| Path | Requirements | Evidence possible |
|---|---|---|
| A (preferred) | One isolated Linux VM or otherwise explicitly authorized single-user Linux environment, ordinary account, two terminals, loopback | Full local TCP, HTTP, conflict, timeout, UDP and cleanup activity if tools support them |
| B (restricted local) | Same scope with missing lsof or nc implementation limitations | Available checks; alternative ownership and UDP fixture client; unavailable required tool-specific skills remain pending |
| C (reasoning fallback) | No approved environment, socket permissions unavailable, or missing fixture prerequisites | Interpret synthetic outputs and write test plan; no live practical pass |

No second VM, SSH connection, cloud resource, internet service, GPU or public address is needed. A supported Ubuntu LTS guest or Debian/Fedora equivalent is sufficient. A modest VM with approximately 1–2 vCPUs, 1–2 GiB RAM and 10–20 GiB disk is a planning example, not a universal minimum. Use an existing approved Linux VM rather than buying resources. If using WSL, confirm both terminals are in the same distribution and network context and that localhost forwarding does not violate the lab boundary. A container's loopback is usually separate from the host's; do not publish any ports or use privileged containers to make an exercise work.

### 3.2 Commands and packages

| Tool | Role | Typical Ubuntu/Debian package |
|---|---|---|
| Bash, `printf`, `read`, `test` | Shell, input and status recording | bash |
| `ip`, `ss` | Read-only address, route and socket inventory | iproute2 |
| `ps`, `id` | Own process and identity inspection | procps, coreutils |
| `lsof` (optional) | File descriptors and socket ownership | lsof |
| `nc` (OpenBSD variant preferred) | Single TCP probe and UDP exchange | netcat-openbsd |
| `curl` | Local HTTP request and metadata | curl |
| `jq` | Structured response validation | jq |
| `python3` | Supplied fixtures and conflict test | python3 |
| `timeout`, `mktemp`, `sha256sum`, `cmp`, `wc` | Limits, private workspace, integrity | coreutils; cmp from diffutils |

Check availability; package names are examples, not an installation script. On Fedora/RHEL package names and nc variants differ (often Ncat). Use the installed manual and approved repositories if a disposable lab needs provisioning. Do not install a daemon, grant capabilities or use `sudo` just to satisfy this lab. No package installation is required to read the fallback. The exact Netcat flags used below are for a compatible OpenBSD implementation. Missing or different flags must be treated as a compatibility issue, not a connectivity failure.

```bash
for tool in bash ip ss ps id lsof nc curl jq python3 timeout mktemp sha256sum cmp wc; do
    command -v "$tool" || printf 'Unavailable: %s\n' "$tool"
done
id -u
ss -V
curl --version | head -n 1
jq --version
python3 --version
nc -h 2>&1 | head -n 18
```

`nc -h` may exit nonzero while printing help; the pipeline above is just a display command, not a test of nc connectivity. Record the actual variant. If a required tool is missing, skip the corresponding live branch and record its limitation. Check `man ss`, `man nc`, `man lsof` if installed, `curl --manual`, and `jq --help` for local behavior. Use ordinary UID (not 0) and the approved lab. No privileges are required for own high-numbered local sockets. If socket creation is denied, do not escalate; use Path C.

## 4. Topology and fixture contract

```text
        ONE authorized Linux network namespace (no external interface tests)

 Terminal B: ordinary-user client                Terminal A: owned foreground fixture
 curl / nc / ss / jq                             timeout -> python3
           |                                                |
           +----------- 127.0.0.1 (lo) ---------------------+
                       TCP dynamic HTTP port
                       UDP dynamic echo port (separate phase)
                       TCP dynamic delayed HTTP port (separate phase)

 No wildcard binds; no port publishing; no public endpoints; no real secrets.
 All ports chosen by the kernel when the corresponding fixture binds port 0.
```

A socket has a local address, transport protocol and port. For TCP, a connection also has a peer address and peer port. A server's TCP listening socket is distinct from its accepted connection sockets. The client's ephemeral source port is not the server's service port. UDP can bind a port and receive datagrams without a TCP-style listening state or handshake. The same number can be used independently by UDP and TCP, and in separate namespaces. A bind conflict depends on protocol, namespace, address overlap and socket reuse policy; do not generalize from numeric port equality alone.

The main fixture is the exact roadmap §4.3 shared `mock_api.py`. Run it in HTTP mode only. It supplies `/health` (200, status ok, request ID lab-01); `/unready` (200, status degraded); `/missing` (404); `/broken` (200, invalid JSON); and other synthetic endpoints used later. No credential or authorization mechanism is implemented; a simulated status is not evidence of actual authentication or rate-limit enforcement. The two supplementary fixtures bind only loopback and use kernel-selected ports. The delay fixture demonstrates application wait, not network loss.

## 5. Safety, resource budget and workspace preparation

Before starting, verify authorization, current account, actual namespace, no external access to the fixture, allowed commands, resource limits and stop method. Do not test on a shared production workstation or run the fixture where untrusted local users can reach it. Use a fresh private lab folder, no real datasets, no tokens, no existing files, no redirections into valuable paths. No `sudo`, no global process kill, no firewall/network edits, no `nc -e`, no port ranges, no wildcard listeners. Every network request is a single identified test to loopback only. Do not use proxy-bypass options for real organizational endpoints: the `--noproxy '*'` option here is solely for this owned loopback test. All service lifetimes are bounded; if a fixture expires before you finish, stop and restart with a new dynamic port and evidence folder. Do not keep probing an expired port.

| Limit | Proposed lab setting |
|---|---|
| HTTP fixture lifetime | 180 s per phase; GNU timeout with 2 s kill grace |
| UDP fixture lifetime | 30 s externally, one received datagram, socket wait 20 s |
| Delay fixture lifetime | 30 s externally, one request, 3 s synthetic delay |
| TCP probe | One port; `-w 2`, outer timeout 4 s |
| HTTP request | Connect timeout 2 s; total 4 s (delay exercise total 1 s) |
| HTTP body | Known small mock bodies, curl max-filesize 4096 and explicit size check |
| UDP | One 8-byte synthetic datagram, receive wait ≤4 s, no repetition by default |
| Per scenario | At most 10 sequential active attempts including failures; stop on unexpected behavior |

The response-size limit is a defense in depth for this controlled fixture; curl releases before 8.4.0 do not enforce it while downloading unknown-length responses. The fixture itself is bounded and trusted for this exercise only. Do not treat this recipe as protection against arbitrary malicious servers. Record size and status before parsing. Do not log full inherited environment or unrelated sockets. Store only synthetic evidence; never publish real PIDs tied to other workloads, actual addresses outside the lab, environment secrets or unredacted logs.

In terminal A, start a dedicated Bash shell if needed. Run the following setup once. Do not proceed if UID is root, directory creation fails, or the path is not your owned private directory. The `exit` below ends only the dedicated lab shell.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf 'Use an ordinary authorized lab account.\n' >&2
    exit 1
fi
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-port-lab.XXXXXXXX") || exit 1
cd "$LAB_DIR" || exit 1
export LAB_DIR
printf 'Lab directory: %s\n' "$LAB_DIR"
stat -c '%a %U %n' "$LAB_DIR"
readlink /proc/self/ns/net
ip -br addr show dev lo
ip route get 127.0.0.1
```

In terminal B (also a dedicated ordinary-user Bash shell), enter the exact directory printed by terminal A. Avoid typing example paths. Confirm same namespace identifier, owner, directory permissions and current directory before proceeding. A private directory may inherit setgid (2700); verify group/other access bits remain zero and ownership matches. Do not fix permissions of unrelated files.

```bash
umask 077
read -r -p 'Exact private lab directory from A: ' LAB_DIR
if [ -z "$LAB_DIR" ] || [ ! -d "$LAB_DIR" ] || [ ! -O "$LAB_DIR" ]; then
    printf 'Stop: unverified directory.\n' >&2
    exit 1
fi
cd "$LAB_DIR" || exit 1
export LAB_DIR
pwd
stat -c '%a %U %n' "$LAB_DIR"
id -u
readlink /proc/self/ns/net
```

Use `set -C` (noclobber) in the dedicated B shell for shell redirections if desired; note that it does not protect curl's `-o` or other utilities' own writes. The following commands use new per-attempt directories or files and must not be rerun into existing evidence. If you make a mistake, make a new directory. Never confuse terminal A's foreground service with terminal B's diagnostic commands.

## 6. Guided activity A — prepare and locate the HTTP service

### A1. Create the supplied fixture

In A, save the following exact shared fixture as a new `mock_api.py` in your private directory using your editor. Confirm it did not exist before writing. This code is provided to run; no Python mastery is assumed. Do not change its bind address or enable TLS for Lab 02. It contains later endpoints for reuse, but you only need the explicitly named paths in this lab.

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

What it does: the HTTP server binds to `127.0.0.1`, requests port 0 (kernel assigns an available port), prints that port after successful server construction, and handles controlled GET/HEAD/POST requests. The mock generates small fixed responses. It is not a production server or a safe service for untrusted users. The outer deadline is necessary: a request could occupy its single-threaded handler. Do not send arbitrary bodies or concurrent clients.

```bash
# Terminal A, after saving mock_api.py
python3 -m py_compile mock_api.py || exit 1
timeout -k 2s 180s python3 mock_api.py
```

Expected: one numeric port, for example `49152` (illustrative). A remains occupied by the server. If the process exits, read the error in A; do not continue with a stale number. Record the port immediately. `py_compile` creates only a local `__pycache__` in the lab directory; cleanup later. The foreground command is stopped by Ctrl-C in A, or the deadline. On an unexpected bind failure, do not change the host network, simply stop and investigate fixture/permission errors.

### A2. Register the exact endpoint in terminal B

```bash
read -r -p 'Actual HTTP port printed in A: ' PORT
if ! [[ $PORT =~ ^[0-9]{1,5}$ ]] || (( 10#$PORT < 1024 || 10#$PORT > 65535 )); then
    printf 'Invalid lab port; stop.\n' >&2
    exit 1
fi
PORT=$((10#$PORT))
BASE="http://127.0.0.1:$PORT"
printf 'Local endpoint: %s\n' "$BASE"
ss -H -ltn "sport = :$PORT"
```

Only proceed when the local endpoint is exactly `127.0.0.1:<actual-port>`, TCP is listening, and the process is the fixture you just launched. If `ss` shows nothing, the fixture may have expired, the port may be incorrect, the namespace may differ, or inspection may have failed. If it shows `0.0.0.0` or `[::]` as the local listening address, stop your own fixture and inspect the source. The peer-address wildcard in a LISTEN row (often `0.0.0.0:*`) is not the local bind address. Do not scan ports or query an arbitrary listener to recover the right number.

Illustrative output, not recorded execution:

```text
LISTEN 0 5 127.0.0.1:49152 0.0.0.0:*
```

`-H` suppresses column labels; `-l` lists listening TCP sockets; `-t` selects TCP; `-n` avoids names. `sport` matches the local/source socket port. Re-run without `-H` if you need headings. Queue columns do not measure current service throughput. Successful empty output means no matching visible socket at that instant, not a guarantee that the port will remain unused. A port chosen automatically may differ on each run.

## 7. Guided activity B — identify process ownership

```bash
ss -ltnp "sport = :$PORT"
rc=$?
printf 'ss exit=%s\n' "$rc"
```

If visible, identify `users:(...)`, process name, PID and descriptor. In this same ordinary-user environment the owned Python process should normally be visible, but sandbox or procfs restrictions may suppress details. Do not assume the PID of the `timeout` wrapper is the Python PID. Process identity is not established by a process name alone. Record the exact observed PID, not an invented example; if not visible, use the foreground fixture terminal and instructor-approved own-process inspection; mark process/socket correlation pending if no reliable evidence.

```bash
read -r -p 'Owned fixture PID from socket output: ' MOCK_PID
if [[ $MOCK_PID =~ ^[1-9][0-9]{0,9}$ ]]; then
    ps -p "$MOCK_PID" -o pid=,ppid=,uid=,comm=
else
    printf 'No verified numeric PID; skip process inspection.\n'
fi
```

Compare UID to `id -u`, process command to your fixture, and parent to the known launch context. If a PID disappears, do not reuse a stale identity. The check is read-only; never kill a process based on this result. In case of ambiguous ownership, stop only your own foreground process by its terminal and repeat the inventory before continuing.

Optional independent `lsof` check, if installed:

```bash
if command -v lsof >/dev/null; then
    lsof -nP -iTCP:"$PORT" -sTCP:LISTEN
    printf 'lsof exit=%s\n' "$?"
    if [[ $MOCK_PID =~ ^[1-9][0-9]{0,9}$ ]]; then
        lsof -nP -a -p "$MOCK_PID" -iTCP:"$PORT" -sTCP:LISTEN
        printf 'scoped lsof exit=%s\n' "$?"
    fi
else
    printf 'lsof unavailable; use owned PID and ss evidence.\n'
fi
```

`-nP` avoids DNS and service names; the TCP/port and LISTEN selectors narrow the socket selection; `-a` combines PID and socket criteria with AND. No result or nonzero exit can reflect absent matches, permissions or a race. A socket can have multiple references (e.g., inherited file descriptors). The lab only requires the known fixture association; do not enumerate other users. A missing lsof alone does not block the roadmap's alternative `ss` and own-PID verification, but the lsof-specific practice remains unexecuted.

## 8. Guided activity C — test TCP connectivity with Netcat

Make a prediction: does the client need to know the server's PID to connect? No; the kernel routes the connection by addresses and protocol/port. PID evidence serves diagnosis. The TCP handshake and application request are different actions.

```text
TCP probe                         HTTP request (separate connection)
client SYN -> server              client handshake -> GET /health
client <- SYN-ACK server          server -> HTTP status, headers, JSON body
client ACK -> server              client validates expected result
connect succeeds                  health decision depends on application contract
```

For compatible OpenBSD nc, do one connection-only test in B while A is running:

```bash
timeout -k 1s 4s nc -z -w 2 127.0.0.1 "$PORT"
NC_RC=$?
printf 'TCP probe exit=%s\n' "$NC_RC"
```

`-z` uses zero-I/O connection testing, `-w 2` bounds timeout on this variant, and the outer timeout caps the process lifetime. Do not supply a range or another target. Zero is expected for the owned listening TCP service. A failure is recorded as-is. A GNU timeout 124 ordinarily signals the outer deadline; 137 can occur after forced termination. Check local implementation and stderr before drawing conclusions. `nc` does not issue HTTP, authenticate the application or validate data. A successful connection does not prove the application consumed the bytes or is ready. If nc is not compatible, use the HTTP request below to establish a TCP-backed application observation but mark the separate Netcat skill pending.

After the probe, `ss -tn "( sport = :$PORT or dport = :$PORT )"` may show no established sockets because the connection was short-lived. It might show lifecycle states such as TIME-WAIT. That is not a failed probe. For this lab do not force a persistent connection just to make an ESTAB row appear. Record the exact command, status, observed binding and limitation.

## 9. Guided activity D — inspect HTTP headers, body and semantic health

### D1. Capture an individual response in a fresh directory

In B, verify the server is still alive, port and namespace are unchanged, and `BASE` is exactly the approved loopback URL. Use the following block only while the intended owned fixture is active. Do not copy it to another endpoint. This request is GET-only, direct, without a redirect or retry. A fresh directory prevents overwriting prior output.

```bash
HTTP_CASE=$(mktemp -d "$LAB_DIR/http-health.XXXXXXXX") || exit 1
HTTP_CODE=$(curl -q --noproxy '*' --connect-timeout 2 --max-time 4 \
    --max-filesize 4096 -sS -D "$HTTP_CASE/headers.txt" \
    -o "$HTTP_CASE/body.json" -w '%{http_code}' "$BASE/health")
CURL_RC=$?
printf 'curl_exit=%s http_code=%s\n' "$CURL_RC" "$HTTP_CODE"
```

`-q` first ignores the user's default curl config; `--noproxy '*'` is valid here only because this is a direct owned loopback fixture. `-sS` suppresses progress but retains errors; `-D` writes response headers; `-o` writes body separately; `-w` reports HTTP metadata. The overall timeout includes connection establishment and response transfer. No `-f` is used because the exercise explicitly distinguishes HTTP status from the command status. Capture `CURL_RC` immediately; the status of the shell assignment reflects the command substitution. `000` is curl's indicator when no HTTP response status was received, not an HTTP status code. A nonzero curl status invalidates the transfer even if a response status has been seen.

### D2. Verify the independent conditions

Inspect only when curl completed and the output exists. Do not parse a partial or missing file. Headers in this lab are synthetic. On a real API headers may contain cookies, request identifiers or secrets; never publish them without review. The following block prints only the three relevant header categories and the byte count, then validates the exact contract. Treat the printed verdict and statuses as evidence, not the exit status of the last `printf`.

```bash
if [ "$CURL_RC" -eq 0 ] && [ "$HTTP_CODE" = 200 ] && [ -f "$HTTP_CASE/body.json" ]; then
    sed -n '1p; /^[Cc]ontent-[Tt]ype:/p; /^[Cc]ontent-[Ll]ength:/p' "$HTTP_CASE/headers.txt"
    BODY_BYTES=$(wc -c < "$HTTP_CASE/body.json")
    printf 'body_bytes=%s\n' "$BODY_BYTES"
    if [ "$BODY_BYTES" -le 4096 ]; then
        timeout -k 1s 2s jq -es 'length == 1 and (.[0] | type == "object" and .status == "ok" and (.request_id | type == "string"))' "$HTTP_CASE/body.json" >/dev/null
        JSON_RC=$?
        printf 'json_contract_exit=%s\n' "$JSON_RC"
        if [ "$JSON_RC" -eq 0 ]; then
            jq -c '{status, request_id}' "$HTTP_CASE/body.json"
        fi
    else
        printf 'Body exceeds approved size. Stop.\n'
    fi
else
    printf 'Transfer or HTTP status failed; do not accept body.\n'
fi
```

Expected (illustrative): `curl_exit=0 http_code=200`, status line `HTTP/1.0 200 OK`, `Content-Type: application/json`, valid JSON with `status` equal to `ok` and string `request_id` equal to `lab-01` in the original fixture. Verify the supplied exact fixture ID as a separate expectation if you are proving you reached this specific mock. `jq -e` sets a status based on results, while `-s` gathers all JSON values so the expression requires exactly one object. An empty input, concatenated JSON values, incorrect field type or malformed JSON must not be accepted. `Content-Type` is useful diagnostic evidence but is not proof of valid JSON; the current roadmap contract checks status/body independently. The `Content-Length` header (when present) represents body bytes, not all wire bytes. Compare its value with actual bytes for this fixture. In a broader HTTP context compression/chunking and redirects require care; those are not part of this exercise.

### D3. Independent known-body check and a guided calculation

For `/health`, the fixed values are known independently from the supplied code. JSON key order and whitespace are not semantically significant. Check fixture identity separately from the health predicate.

```bash
# Run only after successful size and transfer checks above.
jq -es 'length == 1 and (.[0] == {status:"ok", request_id:"lab-01"})' "$HTTP_CASE/body.json" >/dev/null
printf 'exact_mock_object_exit=%s\n' "$?"
```

For the exact default `json.dumps` output, the body `{"status": "ok", "request_id": "lab-01"}` is 40 ASCII bytes (verify with `wc -c` on the received file; if different, inspect serialization). Its body contains 40 × 8 = 320 bits. This excludes HTTP headers, TCP/IP headers, acknowledgments and link-layer overhead. A hypothetical 40-byte body transferred in 2 ms has average application-body rate 40 / 0.002 = 20,000 bytes/s = 160,000 bit/s (0.16 Mbit/s decimal). This is a mathematical illustration, not a measured network capacity. Do not benchmark tiny mock calls. The JSON object comparison is more meaningful than a hardcoded serialization length for functional verification; `Content-Length` consistency is separate evidence.

## 10. Guided activity E — reproduce a controlled bind conflict

Keep the known HTTP service running. Confirm its own PID and exact loopback listener again. Predict what will happen if a separate new TCP socket attempts to bind the exact same address and port without any socket reuse flags. The normal expectation is a bind error `EADDRINUSE` (address already in use). This is not a request to the service and does not alter existing sockets. Never try to force a conflicting bind to succeed or apply this experiment to ports owned by other processes.

Save this new file `bind_conflict.py` in your private lab directory. It accepts only a decimal high port, uses fixed loopback and exits immediately. It does not listen, accept requests or send any traffic. If the bind unexpectedly succeeds, it closes the socket automatically and reports a failed negative test.

```python
import errno
import socket
import sys

if len(sys.argv) != 2 or not sys.argv[1].isascii() or not sys.argv[1].isdigit():
    raise SystemExit("Expected one numeric owned fixture port")
port = int(sys.argv[1])
if not 1024 <= port <= 65535:
    raise SystemExit("Port outside approved nonprivileged range")
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    try:
        s.bind(("127.0.0.1", port))
    except OSError as exc:
        if exc.errno != errno.EADDRINUSE:
            print(f"UNEXPECTED_BIND_ERROR errno={exc.errno}")
            raise SystemExit(2)
        print("EXPECTED_EADDRINUSE: competing bind rejected")
        raise SystemExit(0)
    print("UNEXPECTED_BIND_SUCCESS: socket closed; stop and investigate")
    raise SystemExit(1)
```

```bash
ss -ltnp "sport = :$PORT"
# Only continue after confirming this is your active HTTP fixture.
timeout -k 1s 3s python3 bind_conflict.py "$PORT"
CONFLICT_RC=$?
printf 'conflict_test_exit=%s\n' "$CONFLICT_RC"
ss -ltnp "sport = :$PORT"
```

Here test program status 0 means the expected negative condition was detected; it does not mean a second bind succeeded. An unexpected success could mean the service stopped or you used the wrong namespace/port. Stop; reverify the baseline instead of treating it as proof of a kernel problem. An unexpected permission error is not a bind conflict. The fixture must remain alive; use one subsequent `/health` request and the same independent contract from Activity D in a **new** evidence directory to prove the original service still responds. The independent activity later asks you to diagnose a similar failure without this recipe.

In real engineering, an address-in-use error is a symptom: a legitimate listener, an overlapping wildcard binding, a supervisor-created socket or socket lifecycle/reuse rules could be responsible. Inspect identity and purpose; contact the service owner if appropriate. Selecting another approved unused port for your new fixture is preferable to killing an unknown process. Do not change the production service or use address/port reuse to defeat its intended ownership. TCP and UDP are separate protocols; this test does not establish a conflict for UDP.

## 11. Guided activity F — stopped-service negative case

In A stop the exact foreground HTTP fixture with Ctrl-C, or wait for its bounded deadline. Record its final shell status if available. Check the terminal returned and the process is no longer running. In B inspect the original port. If a different process now owns the port, do not probe it. Use the same former endpoint as the known negative case only while the isolated environment is under your control and no replacement listener is visible. Port reuse between inspection and connection is possible; absence of a listener is a time-specific observation, not an exclusive reservation.

```bash
ss -H -ltnp "sport = :$PORT"
```

After confirming absence, execute one TCP probe and one HTTP request only. Do not repeat until a failure is produced. If the server unexpectedly responds, stop and investigate ownership. This lab explicitly avoids inventing an arbitrary closed port or scanning for one.

```bash
timeout -k 1s 4s nc -z -w 2 127.0.0.1 "$PORT"
CLOSED_NC_RC=$?
printf 'closed_tcp_probe_exit=%s\n' "$CLOSED_NC_RC"
CLOSED_CASE=$(mktemp -d "$LAB_DIR/http-closed.XXXXXXXX") || exit 1
CLOSED_HTTP=$(curl -q --noproxy '*' --connect-timeout 2 --max-time 4 \
    --max-filesize 4096 -sS -o "$CLOSED_CASE/body" -w '%{http_code}' "$BASE/health")
CLOSED_RC=$?
printf 'closed_curl_exit=%s http_indicator=%s\n' "$CLOSED_RC" "$CLOSED_HTTP"
```

Expected in a normal unfiltered loopback environment: nc nonzero (often connection refused), curl exit 7 and indicator `000`; `ss` reports no listener. A curl exit 7 is a connection failure, not a universal guarantee that a firewall did not intervene. The stopped-service action plus before/after socket evidence and successful earlier request are the reason the local no-listener explanation is strong. A different observation needs a new hypothesis. Do not parse absent response files. If `nc` was unavailable, record its branch pending and perform the curl case if possible.

## 12. Guided activity G — distinguish a response timeout from a refusal

A closed port commonly fails quickly. A service may instead accept a connection but delay its application response. To illustrate that safely, use a separate temporary server with a three-second deliberate delay. Do not simulate a timeout by filtering packets or sending to an arbitrary unroutable or public IP. This exercise cannot establish a real network connection timeout; it establishes an overall application-request deadline while a socket is reachable.

Save as `delay_api.py` in A. This supplied minimal fixture uses only `127.0.0.1` and port 0, waits for one request, and tries to respond after three seconds. The client will stop waiting earlier. It contains no real data.

```python
import http.server
import time

class Delayed(http.server.BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def do_GET(self):
        time.sleep(3)
        body = b'{"status":"ok"}'
        try:
            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        except (BrokenPipeError, ConnectionResetError):
            print("Client disconnected before delayed response", flush=True)

with http.server.HTTPServer(("127.0.0.1", 0), Delayed) as server:
    server.timeout = 20
    print(server.server_port, flush=True)
    server.handle_request()
```

```bash
# A: a new service, not the old HTTP fixture.
timeout -k 2s 30s python3 delay_api.py
```

In B enter the new printed port. Verify listener and own process association as in A/B above. The delayed server accepts only one request, so do not consume it with a Netcat readiness probe. Use `ss` for readiness, not an active connection. Enter the actual port promptly; if the fixture expires, restart and record a new port. The first request is the timeout scenario, not a retry.

```bash
read -r -p 'Actual delayed HTTP port: ' DELAY_PORT
if ! [[ $DELAY_PORT =~ ^[0-9]{1,5}$ ]] || (( 10#$DELAY_PORT < 1024 || 10#$DELAY_PORT > 65535 )); then
    exit 1
fi
DELAY_PORT=$((10#$DELAY_PORT))
ss -ltnp "sport = :$DELAY_PORT"
```

Only after verifying it is the new owned listener:

```bash
DELAY_CASE=$(mktemp -d "$LAB_DIR/http-delay.XXXXXXXX") || exit 1
DELAY_META=$(curl -q --noproxy '*' --connect-timeout 2 --max-time 1 \
    --max-filesize 4096 -sS -o "$DELAY_CASE/body" \
    -w 'http=%{http_code} connect=%{time_connect} total=%{time_total}' \
    "http://127.0.0.1:$DELAY_PORT/health")
DELAY_RC=$?
printf 'curl_exit=%s %s\n' "$DELAY_RC" "$DELAY_META"
```

Expected curl exit 28 and total near 1 s; connect time may be nonzero and small because the TCP connection completed. The `--max-time 1` deadline applies to the whole transfer and is shorter than the connection timeout. No HTTP status is expected before the deadline in this fixture. The server may detect a client disconnect when it writes, or the write may appear successful due to buffering; neither is evidence that the client consumed the response. Wait for A to return or stop its own foreground fixture, then verify listener removal using `ss -H -ltn "sport = :$DELAY_PORT"`. If curl exit 7 or the service already stopped, this is not a successful timeout demonstration; repeat only after establishing a new owned fixture within the attempt budget. Do not modify routing, firewall, socket buffers or global timeout settings.

Worked example (theoretical): if `time_connect=0.001` s and `time_total=1.002` s, the elapsed time after connection until failure is approximately 1.001 s. Curl timings are cumulative since start; the difference is not a physical one-way network delay. In this controlled fixture the deliberate 3 s wait exceeds 1 s transfer deadline by 2 s. This is a known experimental cause, not a general rule that every timeout is server processing. A timeout elsewhere could be proxy behavior, filtering, routing, a slow TLS handshake, a stalled server or resource contention.

## 13. Guided activity H — inspect and verify a single UDP datagram

UDP is connectionless; `sendto` returning success means the local stack accepted a datagram, not that a remote application received it. An unconnected UDP socket is commonly displayed as UNCONN by `ss`. UDP can be connected at the socket API to select a default peer; that is not a TCP handshake. Do not run UDP scans or `nc -uz` to establish service health. The correct proof for this activity is an exact echo of an independently chosen payload from a known fixture, plus observed UDP binding and cleanup.

Use an instructor-approved echo fixture, or the following self-contained test-only server if explicitly authorized. Save `udp_echo.py` in A. It receives at most one datagram of up to 65 bytes, only responds to exact expected synthetic payload `lab-udp\n`, and closes. It does not echo arbitrary traffic or bind externally. A timeout means no expected exchange was completed; it is not a packet-loss measurement. The outer deadline ensures the fixture cannot persist indefinitely.

```python
import socket

EXPECTED = b"lab-udp\n"
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as server:
    server.bind(("127.0.0.1", 0))
    server.settimeout(20)
    print(server.getsockname()[1], flush=True)
    try:
        payload, peer = server.recvfrom(65)
    except TimeoutError:
        raise SystemExit("No datagram before fixture deadline")
    if peer[0] != "127.0.0.1" or payload != EXPECTED:
        raise SystemExit("Unexpected datagram; no reply sent")
    server.sendto(payload, peer)
    print("Echoed one expected datagram", flush=True)
```

```bash
# A: after the delay fixture has finished.
timeout -k 2s 30s python3 udp_echo.py
```

In B register the actual printed UDP port. Verify the local address, owned PID/UID and UDP state, not TCP LISTEN. The server waits for just one message; no preliminary datagram probes. A UDP socket may disappear immediately after sending the echo.

```bash
read -r -p 'Actual UDP echo port: ' UDP_PORT
if ! [[ $UDP_PORT =~ ^[0-9]{1,5}$ ]] || (( 10#$UDP_PORT < 1024 || 10#$UDP_PORT > 65535 )); then
    exit 1
fi
UDP_PORT=$((10#$UDP_PORT))
ss -lunp "sport = :$UDP_PORT"
```

Expected sample (illustrative): `UNCONN 0 0 127.0.0.1:49321 0.0.0.0:* users:(("python3",pid=12345,fd=3))`. The PID and port are invented for explanation. If lsof is available, `lsof -nP -iUDP:"$UDP_PORT"` is an optional comparison. Do not use TCP state filters for UDP.

### H1. One bounded Netcat exchange

For compatible OpenBSD nc that supports `-u`, `-w` and `-W`, use the following. `-W 1` caps received packets; do not assume all variants have this option. If the installed manual does not support it, use the Python client in H2 instead (not both on the one-shot server). A fresh fixture is required for any later independent variant. Write the expected bytes separately using printf, not by copying the received bytes. No retries or extra requests.

```bash
UDP_CASE=$(mktemp -d "$LAB_DIR/udp-echo.XXXXXXXX") || exit 1
printf 'lab-udp\n' > "$UDP_CASE/expected.bin"
printf 'lab-udp\n' | timeout -k 1s 4s nc -u -w 2 -W 1 127.0.0.1 "$UDP_PORT" > "$UDP_CASE/received.bin"
UDP_RC=${PIPESTATUS[1]}
printf 'udp_client_exit=%s\n' "$UDP_RC"
wc -c "$UDP_CASE/expected.bin" "$UDP_CASE/received.bin"
cmp "$UDP_CASE/expected.bin" "$UDP_CASE/received.bin"
UDP_CMP=$?
printf 'udp_byte_compare_exit=%s\n' "$UDP_CMP"
```

`PIPESTATUS[1]` is the second pipeline command (timeout/nc), captured immediately in Bash; it does not preserve the first stage's status. `printf` writes exactly eight ASCII bytes including the newline. `cmp` zero means exact byte equality; nonzero means differences or I/O trouble (consult stderr). Expected: client exit 0 and exact match. If a variant returns a nonzero exit despite matching bytes (e.g., external deadline after receiving), record both facts; the echo was observed but normal tool completion failed, and the command-workflow gate is unresolved. A successful client exit with empty or wrong output is not a successful echo. The server terminal should report one expected datagram and return; verify that independently. A successful single echo is not a statistical packet-loss or latency benchmark and does not authenticate an arbitrary sender.

### H2. Portable bounded client alternative

Use only if the nc UDP options are unavailable/incompatible and after starting a fresh approved one-shot UDP fixture if a previous attempt may have consumed it. Save as `udp_client.py`. The client has one send and a two-second receive wait, verifies source address and port as well as bytes, and prints the exact received bytes to stdout only after validation. This demonstrates UDP semantics but does not count as a successful Netcat UDP execution.

```python
import socket
import sys

if len(sys.argv) != 2 or not sys.argv[1].isascii() or not sys.argv[1].isdigit():
    raise SystemExit("Expected one numeric owned UDP fixture port")
port = int(sys.argv[1])
if not 1024 <= port <= 65535:
    raise SystemExit("Invalid port")
expected = b"lab-udp\n"
peer = ("127.0.0.1", port)
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as client:
    client.settimeout(2)
    client.sendto(expected, peer)
    received, sender = client.recvfrom(65)
    if sender != peer or received != expected:
        raise SystemExit("Wrong reply source or bytes")
    sys.stdout.buffer.write(received)
```

```bash
UDP_CASE=$(mktemp -d "$LAB_DIR/udp-alt.XXXXXXXX") || exit 1
printf 'lab-udp\n' > "$UDP_CASE/expected.bin"
timeout -k 1s 4s python3 udp_client.py "$UDP_PORT" > "$UDP_CASE/received.bin"
UDP_RC=$?
printf 'udp_client_exit=%s\n' "$UDP_RC"
cmp "$UDP_CASE/expected.bin" "$UDP_CASE/received.bin"
printf 'udp_byte_compare_exit=%s\n' "$?"
```

After the chosen branch, verify A returned and `ss -H -lun "sport = :$UDP_PORT"` shows no matching listener if there is no unrelated reuse. If the echo fixture is not available, use the fallback and mark live UDP pending. Do not infer a UDP failure from TCP `nc -z`, or infer UDP reachability because TCP succeeded at the same port number.

Mathematical reasoning: 7 printable characters (`lab-udp`) plus one newline = 8 bytes. Under an illustrative IPv4 packet with no IP options, IP header 20 bytes + UDP header 8 bytes + application data 8 bytes = 36 bytes at the IP layer per datagram; request and equal reply total 72 bytes, excluding link-layer overhead and any unrelated traffic. For IPv6 the base header would be 40 bytes (extension headers may add more), not 20. This is not measured traffic volume; the lab requires no packet capture. A successful echo from one datagram shows one observed exchange, not 0% packet loss for the network.

## 14. Troubleshooting and representative fallback observations

Use the following **synthetic** diagnostic dataset if a capability is blocked. Do not record these values as actual outputs. Reason from the combination of evidence, not the error string alone.

| Scenario | Socket observation | Client observation | Narrowest supported interpretation |
|---|---|---|---|
| S1 | Owned TCP listener at 127.0.0.1:49152 | nc exit 0; HTTP 200; expected JSON | This local mock met the tested transport and application contract |
| S2 | Same TCP listener | nc exit 0; HTTP 200; JSON status degraded | TCP reachable; readiness contract failed |
| S3 | Former owned listener absent after stop | nc nonzero; curl 7/000 | Observed connection failure; stopped service is a strong hypothesis with before/after evidence |
| S4 | Owned delayed HTTP listener | curl 28 after about one second | Transfer deadline; in fixture deliberate application delay is known |
| S5 | Existing owned TCP listener | second bind returns EADDRINUSE | Competing same-endpoint bind failed |
| S6 | UDP UNCONN bound on loopback | nc exit 0; zero bytes received | No verified UDP echo, result incomplete |
| S7 | UDP UNCONN bound on loopback | exact 8-byte reply and fixture confirmation | One observed application-level UDP exchange |
| S8 | Listener visible, owner hidden | `ss` output lacks users field | Permission/visibility may be limited; do not infer process absence |

Suggested diagnostic order: verify target and namespace; inspect local binding; confirm owned process; choose the correct transport protocol; test one connection or message; inspect HTTP transfer and status; validate body; compare prior/after observations; stop or escalate instead of guessing. On permission errors do not escalate blindly. If a command is unavailable, record `unavailable`, not `failed network`. If `curl` connects to a proxy instead of the intended service, recheck the approved direct loopback configuration. If the actual HTTP response differs from the supplied mock, stop and verify fixture identity, not arbitrary endpoints. Never solve a local problem by disabling security controls. Do not weaken `sudo`, host firewall or network isolation. A wildcard bind is not required for loopback access.

| Common mistake | Better action |
|---|---|
| Wrong terminal, namespace or stale port | Compare namespace IDs and actual fixture output |
| Mistaking peer wildcard for local wildcard | Read local and peer columns separately |
| Killing a process using only a port number | Verify UID/PID/identity; stop only owned foreground fixture |
| Using `nc -z` for application correctness | Validate the HTTP response independently |
| Treating `curl` exit zero as health | Check transfer, exact HTTP status, JSON contract |
| Treating UDP as TCP | Verify actual expected reply and source where possible |
| Calling timeout a proof of firewall drop | Distinguish connect and total deadlines, correlate evidence |
| Ignoring status of failed commands | Record immediately and preserve evidence |
| Using a new arbitrary port as the negative case | Use the stopped owned endpoint; verify no replacement listener |
| Leaving test services running | Foreground timeout plus listener and ownership verification |

## 15. Independent activities — attempt without the guided solutions

Complete these after the guided phase. Work in fresh private subdirectories with new ports. Do not execute on a shared or unapproved host. Record prediction before each action, actual observations, status, interpretation, limitation and cleanup. Use the same bounded fixtures and scope. You may consult installed manuals, but do not copy guided commands unchanged as your sole demonstration. No complete solutions are supplied here.

1. **Binding and identity inventory.** Restart the mock with a new dynamic port. Produce a minimal listener record showing protocol, address, port, namespace, PID and UID. Explain any unavailable ownership details. Show that the port belongs to the new fixture rather than a previous run. Verify stop.
2. **Transport versus readiness.** Use `/unready` in a new run and compare a TCP connection test with the HTTP and JSON contract. Predict whether HTTP 200 will be sufficient. Preserve the outcome without forcing it to match the expected healthy predicate.
3. **Response mismatch.** Select `/broken` or `/missing` in a new run. Distinguish a syntactic body failure from an HTTP failure and explain what would remain unverified if you only looked at curl's exit status.
4. **Controlled bind conflict.** Repeat the negative bind with a new owned listener and demonstrate that it remains functional afterward. Describe a safe alternative to terminating an unidentified listener. Do not bind any unrelated address or port.
5. **Refusal versus timeout.** Compare the stopped-service case and delayed-response case. Record both exit statuses and one timing field, distinguish known fixture causality from a general diagnostic hypothesis, and propose a safe additional test without performing network changes.
6. **UDP evidence.** Start a fresh approved one-shot echo fixture. Capture and independently compare the expected bytes. Document why a hypothetical exit 0 with empty response would not meet acceptance. If your nc variant is incompatible, explain the alternative and pending nc-specific skill.
7. **Interpretation challenge.** Given a supplied hypothetical row with `0.0.0.0:*` in peer column and `127.0.0.1` in local column, explain exposure scope and what additional evidence would be needed in a container or WSL environment. No wildcard listener creation required.
8. **Evidence integrity and failure recovery.** Produce a sanitized diagnostic report and a checksum manifest. Copy one report into a fresh test directory, modify only that copy, and show that the expected integrity check fails. Document cleanup and any blocked competencies.

Reasoning questions: Why might two sockets share a numeric port without a conflict? Why can a TCP listener be present while HTTP readiness fails? Why does a UDP echo's exact payload matter? What does a successful bind test's exit code mean in this specific program? How would your confidence change if socket ownership was not visible? Why is a timeout during HTTP processing different from a failed connection? What would be different on a separate remote VM? Answer before reviewing earlier theory. If unable, return to the corresponding SC02 lesson and repeat with a new fixture. Do not grant privileges to pass a lab gate.

## 16. Diagnostic evidence and independent verification

The required deliverable is `listener-evidence.md` plus small sanitized outputs. Keep raw files in the private workspace and only publish reviewed synthetic evidence. Use a new Markdown report; preserve each attempt instead of overwriting failures. Suggested format:

```text
Lab 02 evidence — attempt <unique identifier>
UTC date/time:
Authorized scope and namespace label:
OS/kernel/tool versions, ordinary account:
Fixture identity, protocol, local address and dynamic port:
Expected observation:
Command (redacted):
Actual output or sanitized summary:
Exit status (including tool and outer timeout as applicable):
Observed HTTP status, headers and body-validation result:
UDP send/receive byte count and cmp result (if applicable):
Process identity correlation:
Hypothesis / supporting evidence / competing explanation:
Independent verification and limitations:
Cleanup result:
Evidence classification: actual | expected | simulated | pending
```

Record one entry for each guided and independent scenario. Keep expected results explicitly labeled. Record absent tools, unsupported options and permissions separately. Do not submit full socket inventories or `/proc` dumps. Preserve only your own fixture's filtered results. Record UTC using `date -u +'%Y-%m-%dT%H:%M:%SZ'`. A snapshot of a process list is not proof that the process continued running after the observation. A single listener observation does not prove future availability. Correlate own PID with UID, command and timing; repeat the check after the conflict and at cleanup. For HTTP, check transfer status, exact status code, valid one-object JSON and expected fields; compare independently against the known fixture values. For UDP, verify exact bytes and server confirmation. For stopped-service and delayed cases retain actual failure statuses, not merely expected numbers. Do not accept a test because a final `printf` succeeded.

After reviewing the report, generate a manifest **from the actual intended report**, not from the modified copy. Only in the owned lab directory, with `listener-evidence.md` created and reviewed. `sha256sum -c` checks bytes against a manifest; it cannot prove the claims written in the report are true. A checksum from an untrusted source is not authentication. Do not include real credentials, private environment or identifying network metadata in a report even if checksummed.

```bash
# B, at the lab directory; create once after writing the report.
if [ -f listener-evidence.md ] && [ ! -e listener-evidence.sha256 ]; then
    (set -C; sha256sum listener-evidence.md > listener-evidence.sha256) && \
        sha256sum -c listener-evidence.sha256
    printf 'manifest_workflow_exit=%s\n' "$?"
else
    printf 'Report missing or manifest already exists; preserve existing files.\n'
fi
```

Independent variant 8 tests integrity using a new copy directory; avoid modifying the original report and do not rewrite the trusted digest to make a failing copy pass. Keep evidence for reviewer; if rerunning create a new attempt directory. The lab should generate only small evidence files; no capture files, core dumps or complete logs are required.

## 17. Cleanup, rollback and recovery

1. In A stop each owned foreground fixture using Ctrl-C if still active; wait for the associated timeout wrapper to return. The UDP and delay fixtures should finish on their own after one request or deadline. Do not use `killall`, `pkill python`, global process resets or broad deletion. If ownership is ambiguous, stop testing and consult the lab owner. If the shell closed unexpectedly, wait for the bounded fixture to expire, verify only the known endpoint, and escalate if an owned listener persists. A disposable VM snapshot is a recovery option, not a required step for this read-only network lab.
2. In B verify each **recorded actual port** using its own protocol filter. Skip unset variables rather than building a broad query. If a listener persists and belongs to someone else, do not stop it. If you cannot establish ownership, record unresolved cleanup. A port could be reused; compare the process identity, not merely the port.

```bash
# B: filter only verified ports from this run.
for TCP_PORT in "${PORT:-}" "${DELAY_PORT:-}"; do
    if [[ $TCP_PORT =~ ^[0-9]{1,5}$ ]] && (( 10#$TCP_PORT >= 1024 && 10#$TCP_PORT <= 65535 )); then
        ss -H -ltnp "sport = :$TCP_PORT"
        printf 'TCP inspection_exit=%s port=%s\n' "$?" "$TCP_PORT"
    fi
done
if [[ ${UDP_PORT:-} =~ ^[0-9]{1,5}$ ]] && (( 10#$UDP_PORT >= 1024 && 10#$UDP_PORT <= 65535 )); then
    ss -H -lunp "sport = :$UDP_PORT"
    printf 'UDP inspection_exit=%s port=%s\n' "$?" "$UDP_PORT"
fi
```

Successful empty filtered output is expected after stop. A nonzero inspection exit is not proof of cleanup. Check the terminal status and any owned PID evidence as well. TIME-WAIT sockets may remain after TCP close; they are not listening services. Do not attempt to clear them. No firewall, DNS, IP addresses or routing were changed, so do not reset any of them. The lab has no persistent daemon or package requirement to undo. If provisioning was performed separately, follow the approved VM recovery policy.

3. Preserve the reviewed report and manifest in your private workspace or approved course folder. Remove only explicitly identified disposable fixture files and generated test outputs after assessment and only with a verified path. Use the file manager or individually reviewed file deletion; no `rm -rf` recipe. Exit both dedicated shells to discard lab variables. If anything unexpected happened, retain sanitized evidence and request help. Never delete another person's files. Confirm no test server remains, no real credentials were used, and no unapproved network traffic was sent. Record cleanup as passed, failed, or pending with reason.

## 18. Laboratory acceptance criteria and mastery gate

These are proposed measurable lab-level gates, not the module's numerical grading policy. Mandatory practical requirements cannot be passed through reading or simulated data. Record `passed` only when actual evidence meets the gate; `pending` when an authorized environment or utility is unavailable; `failed` when actual observed results do not meet the expected contract. Do not average away a safety failure. The optional lsof check has a documented `ss`/owned-PID alternative; the optional Python UDP client establishes UDP exchange but not nc UDP proficiency.

| Gate | Required evidence |
|---|---|
| G1 — Admission and safety | Ordinary user, isolated authorized scope, same namespace, actual dynamic ports, bounded commands, no external exposure or security changes |
| G2 — TCP socket inspection | Actual owned loopback LISTEN observation; distinguish local and peer endpoints |
| G3 — Ownership | PID/UID and known fixture correlation using `ss` and own process evidence; lsof comparison if installed |
| G4 — TCP connectivity | One bounded nc positive test and observed exit; explanation of handshake limits |
| G5 — HTTP correctness | Actual curl status, exact HTTP 200, header evidence, one JSON object with expected fields, independent fixture check |
| G6 — Conflict | Expected same-endpoint bind rejection plus original service still functioning afterward |
| G7 — Negative connection | Former known owned endpoint absent and bounded negative test, no unsupported firewall conclusion |
| G8 — Timeout | Controlled delayed-response deadline observed; correctly distinguished from refused connection |
| G9 — UDP | Actual exact echo and bound UDP evidence, no claim based on zero-I/O scan; mark pending if unavailable |
| G10 — Independent diagnosis | Correct independent `/unready` comparison and at least one alternate failure, justified hypotheses and limitations; independent exercises completed or gaps explicitly recorded |
| G11 — Evidence and cleanup | Sanitized `listener-evidence.md`, manifest and independent verification, listener removal and no unauthorized change |

If G1 fails, stop immediately and remediate authorization. If a tool is unavailable, record the limitation and do the conceptual fallback, then arrange an approved practical retest when possible. If an observed result differs, do not edit it to match the expected output. Identify the failed layer, select one safe distinguishing test, repeat using a new fixture and record both attempts. Reassess only after remediation. Reviewer's approval of the learning material and learner mastery are separate. No practical gate is passed by the author having run a test in a different environment.

At mastery, you should independently explain why a socket can be listening but an API unready; select appropriate diagnostics instead of arbitrary probes; demonstrate controlled positive and negative TCP/HTTP/UDP observations; verify ownership and exact response bytes; explain bind and deadline failures; and safely restore the lab to its initial state.

## 19. Downstream handoff

Retain the local listener report and independent verification method. [Lab 03 — HTTP status, headers, timing and TLS inspection](03-http-status-headers-timing-and-tls-inspection.md) extends this lab into request methods, timing and certificate identity. [Project 03 — AI API connectivity and remote service diagnostics runbook](../Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) will reuse the layered diagnosis, response contract and evidence approach. References may point to later scheduled files not yet generated. Stop here until the next scheduled lab is assigned. Do not expose the mock API or treat it as a model-serving deployment.
