# Lab 06 — SSH Tunnel to a Private Local Demo Service

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Location:** `Labs/06-ssh-tunnel-to-private-local-demo-service.md`  
**Scheduled file:** 43/57  
**Level:** beginner to independent foundational secure remote service access  
**Suggested duration:** 120–150 minutes, excluding VM preparation.

## 1. Purpose and learning outcomes

An AI engineer has a notebook or inference diagnostic endpoint running on a private server. The application listens only on the server's loopback interface. The engineer needs to reach it from an authorized workstation without publishing the application port to the network. SSH local port forwarding can provide a narrow encrypted transport path while leaving the service's original listening address unchanged.

In this lab, you will use two explicitly authorized local Linux VMs and a synthetic HTTP service, not a real notebook or production API. You will verify that the service is listening only on the server's loopback address, establish a verified SSH connection with one local forwarding, test the resulting application response, and distinguish three separate classes of failure: a local bind conflict, a forwarding channel denied or unable to reach its destination, and a closed local listener after teardown.

By the end, you should independently be able to:

- Draw the client listener, SSH transport, server-side connection and application endpoints; explain the two different meanings of `127.0.0.1`.
- Confirm the target host fingerprint, ordinary test account, approved forwarding permission and correct client profile without weakening existing access controls.
- Verify the remote service's bind address, actual dynamic port and response contract independently of SSH.
- Establish exactly one foreground, bounded, loopback-only SSH local forward; identify the owning process and inspect the listening address.
- Check transport status, exact HTTP status, JSON structure and synthetic response semantics separately.
- Demonstrate one controlled port collision and one unavailable-destination case without changing firewall or daemon policy.
- Confirm that the forwarded port is not directly reachable through the client private NIC, using one authorized peer and corroborating socket evidence.
- Stop the tunnel and the mock, verify their absence, document pending conditions and preserve legitimate baseline access.
- Explain how the pattern applies to Jupyter without bypassing application authentication; distinguish local, remote and dynamic forwarding conceptually.

Success is evidence-based. A terminal that remains open, a successful SSH login or a TCP connection to a local port is not proof that the remote application is healthy. Do not interpret a simulated case as live tunnel mastery.

## 2. Prerequisites and associated lessons

Review the following links, then perform the entry check. Reuse the earlier filesystem, process ownership, Bash quoting, timeout, networking and credential-management skills instead of learning them again here.

| Associated material | Reuse in this laboratory |
|---|---|
| [17 — SSH client, server, host keys and known hosts](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) | Independent server identity |
| [18 — SSH key generation and agent](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md) | Approved key and local signing |
| [19 — SSH configuration](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) | Explicit profile and effective settings |
| [20 — Authorized keys and access verification](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md) | Existing approved access |
| [21 — Remote execution and quoting](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | Fixed remote identity command |
| [24 — SSH local port forwarding and remote Jupyter access](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md) | Core forwarding mechanism |
| [25 — Remote and dynamic forwarding awareness](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/25-ssh-remote-and-dynamic-forwarding-awareness.md) | Conceptual comparison only |
| [27 — SSH connectivity and debugging](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | Layered failure diagnosis |
| [36 — Secure server access hardening](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | Preserve baseline and recovery |
| [34 — API endpoint health checks](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) | Exact application response contract |
| [Lab 01](01-interface-route-and-dns-diagnosis.md), [Lab 02](02-localhost-port-and-http-endpoint-testing.md), [Lab 03](03-http-status-headers-timing-and-tls-inspection.md) | Routes, socket ownership, collision and HTTP |
| [Lab 04](04-ssh-key-and-host-verification-in-local-vms.md) and [Lab 05](05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | Strict SSH trust and artifact evidence |

Entry check: explain the distinction between a host key and a user key, why `localhost` refers to the current network namespace, how an ordinary process owns a listener, and why a request reaching a listening TCP port does not prove application correctness. Demonstrate a fresh approved login from Lab 04. If that credential was revoked at the end of Lab 04, do not reauthorize it merely for this activity. Use the separately approved baseline credential or have the instructor prepare a suitable account through the approved process.

## 3. Environment, permissions and tool admission

The live exercise is Tier B only: two disposable guests, a private isolated virtual switch, ordinary non-root user on both, verified local consoles, authorized SSH daemon and an expressly authorized forwarding destination. Use existing Ubuntu LTS or compatible Linux guests; record actual distributions and versions. Typical starting allocations per lightweight guest are 1–2 vCPUs, 1–2 GiB RAM and 10–20 GiB disk, not guaranteed minima. No paid infrastructure, GPU, real model, production credentials or external API is required.

| Tool | Where | Purpose |
|---|---|---|
| `ssh`, `ssh-keygen`, optional `ssh-agent`/`ssh-add` | Client | Strict host verification, approved signing, forwarding |
| OpenSSH `sshd` | Server, already configured | Authentication and authorized forwarding |
| `ip`, `ss`, `ps` | Both | Network context and socket/process identity |
| OpenBSD-compatible `nc` | Both | One bounded private-peer connectivity test |
| `python3`, `timeout` | Both | Supplied bounded fixture and controlled port holder |
| `curl`, `jq` | Both | Local HTTP and structured-response verification |
| Bash, `stat`, `mktemp`, `sha256sum`, `cmp`, `date` | Both | Private workspace, evidence and cleanup |

On each respective guest, inspect tool availability; run only the applicable version queries. Record exact installed versions privately. Do not install or start a competing SSH daemon on your primary machine. If a tool or approved VM is missing, stop the dependent activity and use section 15; do not elevate privileges to force execution.

```bash
id -u
for tool in ip ss ps nc python3 timeout curl jq stat mktemp sha256sum cmp date; do
    command -v "$tool" || printf 'Missing: %s\n' "$tool"
done
ip -V
curl --version | head -n 1
jq --version
python3 --version
command -v ssh && ssh -V
```

`nc -h` can report a nonzero status while printing help. Confirm the installed implementation supports `-n`, `-z`, `-v` and `-w` before using the supplied OpenBSD-style probe. Use an instructor-approved equivalent if not. Do not invoke UDP scanning. On the server the administrator confirms the SSH service and actual port using the already established Lab 04 baseline. No service configuration changes are part of Lab 06.

## 4. Topology and trust boundaries

The following addresses and ports are examples, not discovered values. Substitute only the independently verified assigned addresses. The server service port is printed by the fixture at runtime.

```text
CLIENT VM                                  SERVER VM
private NIC 192.168.56.10                  private NIC 192.168.56.20
ordinary approved account                  ordinary approved account

curl /health                               mock HTTP service
    |                                      127.0.0.1:SERVERPORT
    v                                               ^
127.0.0.1:18888 (ssh listener)                       |
    |                                               |
    +---- encrypted SSH connection ----> sshd ------+
          approved server SSH port          server-side TCP connect

     isolated virtual switch (no public route or host port mapping)
```

The initial SSH connection is made to the server private address and approved SSH port. On receipt of a connection at the client loopback listener, the SSH client asks the server to open a TCP connection from the server's networking context to its own loopback and actual service port. The two loopback addresses belong to different hosts. The HTTP client does not directly establish a TCP connection to the remote private service address. The remote service normally observes a local connection from the server's networking context, not the original client private address.

The SSH channel encrypts data between SSH endpoints. It does not automatically provide HTTPS or application-layer authentication. A loopback-only listener may still be accessible to other processes in that namespace. Restrict access to the lab machines themselves, keep the intended application's own authorization enabled and do not use this technique to reach destinations excluded by network or account policy.

A useful mental model is three independent endpoint checks: the SSH daemon port, the client forwarding port and the server application port. The local forwarding port is not required to equal either server port. `-L` does not make a new server-side listening port. It requests a server-side outgoing connection for each admitted local connection. Closing SSH removes the owned local listener, but does not inherently stop an independently started application on the server.

## 5. Safety, resource budget and private workspace

Before executing any command, record owner approval of the two VMs, exact private addresses, SSH port, ordinary account, intended mock endpoint and forwarding permission, recovery consoles, allowed probe count, deadline and teardown responsibility. Confirm no virtual bridge to the real LAN, public mapping, uncontrolled egress, shared workspace or unexpected namespace. Use an isolated guest, not WSL or a shared container with unknown forwarding behavior.

| Limit | Proposed bound |
|---|---|
| Live tunnel | One foreground connection at a time; 120 s plus 2 s termination grace |
| Mock service | 180 s plus 2 s grace, renewable only as a fresh reviewed scenario |
| SSH connection setup | `ConnectTimeout 3`, `ConnectionAttempts 1` |
| Fixed SSH command | 15 s when noninteractive; approved interactive key unlock up to 60 s |
| HTTP | 2 s connect, 4 s total, known fixture response ≤4 KiB |
| Active attempts | One at a time, at most 10 per scenario including failures; no automatic retry |
| Peer checks | One authorized probe to each exact private NIC/service port; no range scanning |
| Conflict holder | One owned loopback TCP socket, at most 45 s plus grace |

Check that your learning tasks fit the time budget before starting the service. Read all steps before launching a timed phase. If it expires, stop, verify teardown and re-admit a new phase with fresh port and filenames; do not silently extend the deadline. No SSH daemon, firewall, routing, proxy or global trust modifications. No public binds, `-g`, remote/dynamic forwarding commands, real tokens, packet captures, or shell access escalation. Do not kill an unrelated listener. If forwarding is prohibited, the correct outcome is blocked, not an alternate technique to circumvent it.

On each VM open a dedicated ordinary-user Bash shell and create a distinct workspace. Do not overwrite Lab 04 or Lab 05 artifacts. Set `LAB_DIR` independently on each machine. Open additional terminals in that same directory by reading the private path from your own first terminal. If the path is not an expected private absolute path, stop.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") &&
    cd "$LAB_DIR" && export LAB_DIR
printf 'uid=%s\n' "$(id -u)"
stat -c 'mode=%a owner=%u' "$LAB_DIR"
```

The directory must belong to your ordinary account with no group/other access (a setgid bit may be inherited). Record the path privately. Keep each terminal's working directory and machine label clear. All commands below assume that you have checked `cd` succeeded. Use a new workspace if a demonstration needs repeating; use `set -o noclobber` or exclusive creation in file-generating steps. Never paste private credentials into the terminal history or shared evidence.

In the two consoles separately review `ip -br addr` and the route to the approved peer. In each shell set `PEER_IP` to the actual approved peer, not a guessed address; for the client that means server, and for server that means client. The following uses a numerical argument. If the route uses an unexpected interface or gateway, stop; the command itself performs a kernel route lookup, not a network test.

```bash
ip -br addr
ip route get "$PEER_IP"
```

## 6. Guided activity A — establish a forwarding-approved SSH profile

**Goal:** preserve baseline trust while admitting a single new forwarding use case. Complete this before the 180-second mock starts. The profile from Lab 04 intentionally contained `ClearAllForwardings yes` and its temporary key may have been revoked. Do not simply turn off that control in the baseline profile or reuse a revoked key. Have the authorized administrator approve a separate forwarding-only use of the already trusted server and an existing permitted credential. Check the console fingerprint again. Review the intended destination including the dynamically chosen loopback port when known; if the policy only permits a fixed port, obtain a compatible instructor-owned fixture or mark this exact ephemeral-port exercise pending. Do not request broader `PermitOpen` access for convenience.

The server may restrict forwarding through `AllowTcpForwarding`, `DisableForwarding`, `PermitOpen`, per-key `no-port-forwarding`, `restrict`, `permitopen` or equivalent account policy. A login can succeed while forwarding is denied. The administrator must confirm this exact operation is permitted, including literal destination address and port. Do not modify any of these policies in the lab. Local bind settings are client-side; `GatewayPorts` on the server principally concerns remote forwarding. You do not need to change either to bind this client listener explicitly to IPv4 loopback.

Prepare an instructor-reviewed private `lab-ssh.conf` in the new client `LAB_DIR`. Reuse the verified Lab 04 endpoint and independent host pin, not the earlier unverified example. The following is a review template, not a ready-to-run configuration. Replace every uppercase placeholder using the approved inventory and quote paths appropriately. Preserve centrally mandated trust/revocation sources and required auth mechanisms. If this isolated profile would omit them, do not use it. `-F` selects a different config and does not automatically retain system client configuration. No additional forwards or proxy jumps are admitted for this exercise. Never modify the original profile. An approved administrator can prepare the private profile and confirm all settings with you.

```sshconfig
Host lab-server
    HostName APPROVED_SERVER_PRIVATE_IP
    User APPROVED_ORDINARY_ACCOUNT
    Port APPROVED_SSH_PORT
    IdentityFile APPROVED_EXISTING_KEY_PATH
    UserKnownHostsFile APPROVED_VERIFIED_PIN_PATH
    GlobalKnownHostsFile APPROVED_GLOBAL_TRUST_PATH
    StrictHostKeyChecking yes
    UpdateHostKeys no
    IdentitiesOnly yes
    IdentityAgent none
    PubkeyAuthentication yes
    PreferredAuthentications publickey
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    ForwardAgent no
    ForwardX11 no
    ControlMaster no
    ControlPath none
    ControlPersist no
    ClearAllForwardings no
    GatewayPorts no
    PermitLocalCommand no
    ConnectTimeout 3
    ConnectionAttempts 1
    ExitOnForwardFailure yes
```

This assumes the already approved public-key-only teaching account. If the account requires additional authentication, this template is not suitable; use the approved method without weakening it. Use exactly one approved identity, with no unexpected additional certificates, includes, `Match exec`, `LocalCommand`, forwarding entries or other execution hooks. Ensure file permissions are private. The explicit command-line forward later is the only forwarding admitted. Do not put a key passphrase or token in config. For an encrypted private key, use interactive unlocking in the foreground. Alternatively use Lab 04's dedicated locally managed agent with a verified available key and explicitly approved `IdentityAgent` path and `BatchMode=yes`; do not forward the agent to the server. The default commands below use interactive file-based signing and no agent. Do not use BatchMode with an encrypted key that cannot be unlocked.

```bash
SSH_CONFIG="$LAB_DIR/lab-ssh.conf"
export SSH_CONFIG
stat -c 'owner=%u mode=%a' "$SSH_CONFIG"
ssh -F "$SSH_CONFIG" -G lab-server
```

Inspect the complete effective config privately, not as a shared dump. Verify alias destination, user, port, approved known-hosts and revocation inputs, identity, strict checking, no unexpected proxy or forwarding, `clearallforwardings no`, `controlpath none` or no control socket, no agent forwarding, `gatewayports no`. Values may appear as `true/false` or `yes/no` depending on version. Review `ssh -G` after any change; it cannot prove actual server authorization or successful host verification. Resolve uncertainty before connecting. An independent local console must remain available. Establish a fresh baseline login using a fixed command and compare output to the approved non-root user.

```bash
timeout --foreground -k 2s 60s ssh -F "$SSH_CONFIG" -T lab-server 'id -un'
login_rc=$?
printf 'baseline_login_rc=%s\n' "$login_rc"
```

Require zero status, the intended username and no host warning. Stop immediately on mismatch. Preserve the baseline access method. Do not accept new host keys or proceed with a changed fingerprint. No keys are generated, installed, or revoked in this lab.

## 7. Guided activity B — start and verify the private remote application

**Goal:** establish an independent server-side oracle before tunneling. Use the roadmap's shared mock unchanged; it is supplied for learning and is not a Python programming assignment. It is deliberately synthetic, has no actual authentication or inference and is admitted only in this isolated throwaway environment. Never expose it to untrusted clients. A real notebook retains its normal authentication. Do not send real credentials to the fixture. Create `mock_api.py` on the SERVER in its empty workspace using an editor, without overwriting a prior file.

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

Use server terminal S1 to start the fixture in foreground. It prints a dynamically selected port. Record the actual value. Do not assume 8888, the illustrative Jupyter port. The fixture chooses an unused port at bind time rather than guessing a free port.

```bash
cd "$LAB_DIR" && timeout --foreground -k 2s 180s python3 mock_api.py
```

In server terminal S2, in the same workspace, enter the printed port and export it. In the client terminals later enter the *same* verified server port. All ports used in this lab must be canonical decimal integers from 1024 through 65535; stop if unexpected. Use this small reusable input check in the relevant terminals before using the port in commands. It also rejects leading zeros and other noncanonical input.

```bash
valid_port() {
    [[ $# -eq 1 && $1 =~ ^[1-9][0-9]{3,4}$ ]] &&
        (( 10#$1 >= 1024 && 10#$1 <= 65535 ))
}
read -r -p 'Actual server mock port: ' SERVERPORT
if valid_port "$SERVERPORT"; then
    export SERVERPORT
else
    printf 'Invalid port; stop and re-enter verified value.\n' >&2
fi
```

Continue only on valid input. In S2 inspect all TCP listening addresses for the exact service port and correlate `users:` PID with the owned fixture process; no privileged process inspection is required for your own process. A PID alone is insufficient; compare command, UID and start time. A wildcard (`0.0.0.0`, `*`, `[::]`) or private NIC listener is a stop condition. The expected sole listener is `127.0.0.1:SERVERPORT`. Do not terminate any unrelated socket.

```bash
ss -H -ltnp "sport = :$SERVERPORT"
```

Verify the actual PID through `ps -p PID -o pid=,uid=,lstart=,comm=` with the verified numerical PID substituted. If the expected ownership cannot be shown, record pending. No full process dump. Inspect IPv4 and IPv6 visibility together; do not hide a wildcard IPv6 listener by restricting output to IPv4 only.

## 8. Guided activity C — establish a reusable application verification check

**Goal:** verify the server baseline and later the tunneled result using the same contract. Save the following Bash script as `probe-health.sh` in each private workspace. It accepts only loopback ports and fixed evidence labels. It creates a new run directory rather than overwriting evidence. The `curl -q` first option disables user curl configuration; the proxy exclusion is restricted to the owned numerical loopback fixture. No redirects, credentials or retries. The 4 KiB maximum download setting has version-dependent behavior: before curl 8.4.0, unknown-size responses may not be capped during download; the known fixture supplies a small Content-Length. The post-transfer byte check and short deadline are additional safeguards, not a hard filesystem quota. Do not use this script for arbitrary URLs.

```bash
#!/usr/bin/env bash
# probe-health.sh — only the owned local laboratory endpoint
umask 077
if [[ $# -ne 2 || ! $1 =~ ^[1-9][0-9]{3,4}$ || ! $2 =~ ^[a-z][a-z0-9-]{0,31}$ ]]; then
    printf 'Invalid port or evidence label\n' >&2
    exit 2
fi
port=$1
label=$2
if (( 10#$port < 1024 || 10#$port > 65535 )); then exit 2; fi
if ! mkdir -- "run-$label"; then exit 3; fi
cd -- "run-$label" || exit 3
http=$(curl -q --noproxy '*' --silent --show-error \
    --connect-timeout 2 --max-time 4 --max-filesize 4096 \
    --output body.json --write-out '%{http_code}' \
    "http://127.0.0.1:$port/health" 2>curl.error)
curl_rc=$?
printf 'curl_rc=%s http=%s\n' "$curl_rc" "$http"
if (( curl_rc != 0 )); then exit 10; fi
if [[ $http != 200 ]]; then exit 11; fi
if [[ ! -f body.json ]]; then exit 12; fi
bytes=$(wc -c < body.json) || exit 12
if (( bytes > 4096 )); then exit 12; fi
if ! timeout -k 1s 2s jq -es \
    'length == 1 and (.[0] | type == "object" and . == {status:"ok",request_id:"lab-01"})' \
    body.json > /dev/null 2>jq.error; then exit 12; fi
printf 'contract=pass bytes=%s\n' "$bytes"
exit 0
```

The checker is intentionally stricter than generic health validation: it verifies the exact known synthetic object. jq slurps the finite response so a healthy final JSON document cannot conceal a preceding invalid object. Object key order is irrelevant; byte identity is not asserted by semantic comparison. The request ID is fixed by the mock, not unique per invocation. Capture checker status immediately. A status of 10 means transfer failure; 11 means HTTP contract failure; 12 means body or validation failure. Status 2 or 3 is a local precondition failure, not a service failure. A curl `000` value is a reporting indicator, not an HTTP status received from a server.

On server terminal S2 execute the baseline check before using the tunnel. Expect `curl_rc=0 http=200`, `contract=pass`, and checker exit 0. A baseline failure blocks the subsequent tunnel experiment. Keep the evidence private; no general response logging from real services.

```bash
bash probe-health.sh "$SERVERPORT" server-baseline
printf 'server_baseline_checker_rc=%s\n' "$?"
```

## 9. Guided activity D — verify a free client port and controlled bind conflict

**Goal:** select a safe local port and understand the difference between setup failure and destination failure. On the client choose 18888 if approved and unused; otherwise choose one authorized unprivileged port. Never displace a process to obtain it. On each client terminal use the same verified `LOCALPORT` and `SERVERPORT` and `SSH_CONFIG`, with the `valid_port` function from section 7 defined in that shell. Set `SSH_CONFIG="$LAB_DIR/lab-ssh.conf"` to the reviewed client file; enter `SERVERPORT` using the read-and-validate block from section 7. In terminal C1 (tunnel terminal) and C2 (diagnostics terminal) set the actual values. Example client choice:

```bash
LOCALPORT=18888
export LOCALPORT
valid_port "$LOCALPORT" && valid_port "$SERVERPORT"
ss -H -ltnp "sport = :$LOCALPORT"
```

Require valid ports and no existing listener on that port (any address family). An empty listing is not a reservation: a process may bind later. Actual `bind()` and forwarding setup are the decisive observations. If unexpected output appears, stop and choose another authorized port after inspection. On C1 review the actual proposed invocation using `-G` (no connection) with one explicit forward. This is an additional review, not a substitute for operator approval of the profile.

```bash
ssh -F "$SSH_CONFIG" -G -N -T \
    -o ExitOnForwardFailure=yes \
    -L "127.0.0.1:$LOCALPORT:127.0.0.1:$SERVERPORT" lab-server
```

Require that the effective output contains precisely the intended local forward and no other forwarding. The `-G` rendering of local forward fields can vary by release. Check all settings from section 6 again; do not infer an empty or missing field is correct.

To demonstrate a collision without touching someone else's service, create `hold-port.py` in the CLIENT workspace. This helper binds only the selected loopback port, does not read or process network traffic, and exits after 45 seconds or Ctrl-C. It deliberately does not use address reuse options. It accepts no external address. Use it only after free-port preflight, as the ordinary user.

```python
import re
import socket
import sys
import time

if len(sys.argv) != 2 or not re.fullmatch(r"[1-9][0-9]{3,4}", sys.argv[1]):
    raise SystemExit("Invalid port")
port = int(sys.argv[1])
if not 1024 <= port <= 65535:
    raise SystemExit("Invalid port")
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
    sock.bind(("127.0.0.1", port))
    sock.listen(1)
    print(f"Owned loopback holder ready: {port}", flush=True)
    try:
        time.sleep(45)
    except KeyboardInterrupt:
        pass
```

In a separate client terminal C3, enter the same verified `LOCALPORT`, change to the same private client workspace and run the holder:

```bash
timeout --foreground -k 2s 45s python3 hold-port.py "$LOCALPORT"
```

Verify actual readiness in C2 via `ss -H -ltnp "sport = :$LOCALPORT"` and record the holder's identity. If the holder fails to bind, do not attempt SSH; another process may own the port. This activity may be a separate mock phase if time is insufficient. The approved `SERVERPORT` and forwarding permission must still be valid. In C1 attempt the following once while the holder is demonstrably active. If it has already expired, stop and re-admit the phase; do not count a successful forward as a collision test. No HTTP requests to the holder.

```bash
timeout --foreground -k 2s 30s ssh -F "$SSH_CONFIG" -N -T \
    -o ExitOnForwardFailure=yes \
    -L "127.0.0.1:$LOCALPORT:127.0.0.1:$SERVERPORT" lab-server
conflict_rc=$?
printf 'conflict_ssh_rc=%s\n' "$conflict_rc"
```

Expected: after verified host/user authentication, OpenSSH reports a local bind or forwarding setup failure and exits nonzero (typically 255). Require diagnostic evidence, not merely nonzero exit; 124 denotes the outer deadline and is inconclusive. A key failure is not a collision. If it succeeds unexpectedly or hangs, Ctrl-C in C1 and verify ownership; stop, do not continue until reviewed. Confirm the original holder remains the only owner. Stop it with Ctrl-C in C3; inspect the port again in C2, require empty output. This exercise does not alter the original service. No privilege changes or alternate bind addresses.

## 10. Guided activity E — establish the foreground SSH tunnel

**Goal:** prove that the actual SSH client owns one loopback listener. Confirm the mock is still running and verified, the server owner has authorized its actual port, client port is free, and the existing profile is approved. If the mock restarted, the port may change; repeat the destination authorization, profile review and baseline check before proceeding. If the timed mock has insufficient lifetime left, stop it and create a fresh admitted phase with distinct evidence labels.

In C1 execute the following foreground command. Enter the local key passphrase privately if requested by the approved key; no remote password fallback is permitted by the example profile. Do not send secrets via `echo`, shell arguments or logs. Never add background `-f`, remote command, or broader bind. C1 should remain occupied after successful setup. The timeout caps the foreground SSH process; it is not a remote service lifetime mechanism.

```bash
timeout --foreground -k 2s 120s ssh -F "$SSH_CONFIG" -N -T \
    -o ExitOnForwardFailure=yes \
    -L "127.0.0.1:$LOCALPORT:127.0.0.1:$SERVERPORT" lab-server
tunnel_rc=$?
printf 'tunnel_final_rc=%s\n' "$tunnel_rc"
```

| Option | Meaning in this lab |
|---|---|
| `-F` | Use the separately approved private profile |
| `-N` | Do not request execution of a remote command |
| `-T` | Do not allocate a pseudo-terminal on the remote server |
| `-L` | Listen locally and request a server-side connection to the given destination |
| `127.0.0.1:LOCALPORT` | Explicit client loopback listener |
| `127.0.0.1:SERVERPORT` | Server-side destination and actual port |
| `ExitOnForwardFailure=yes` | Exit if requested forwarding setup fails; not a check of later destination connections |
| `timeout --foreground` | Bound the foreground command while allowing normal terminal interaction |

In C2 inspect the actual listener and associate it with the new SSH client by PID, UID, command and start time. Inspect both address families. On S2 independently verify the service listener remains unchanged. Optionally inspect the authorized SSH endpoint's established connection with a filter matching its approved port and peer; do not dump unrelated sockets. These are expected observations, not pre-recorded measurements.

```bash
# CLIENT C2
ss -H -ltnp "sport = :$LOCALPORT"
```

Expected schematic line: `LISTEN ... 127.0.0.1:18888 ... users:(("ssh",pid=...,fd=...))`. Exact columns and process rendering vary. Stop if the listener belongs to another process or is wildcard/private-bound. The absence of an SSH shell prompt is normal under `-N -T`. Foreground process still running is not proof of a ready listener; the independent `ss` observation is mandatory.

## 11. Guided activity F — verify the application over the tunnel

**Goal:** demonstrate more than transport connectivity. On C2 use the exact local health checker against the client loopback port, not the remote private IP. Confirm the port ownership again immediately before the request. Require checker exit 0, curl 0, HTTP 200 and exact semantic object. Compare to the separately verified baseline on S2. Do not confuse two identical local endpoints on different machines.

```bash
# CLIENT C2
bash probe-health.sh "$LOCALPORT" tunnel-positive
printf 'tunnel_positive_checker_rc=%s\n' "$?"
```

Expected body (mock only): `{"status":"ok","request_id":"lab-01"}`. In a private workspace use an independent oracle with exact expected bytes for the artifact route. This additional request checks useful data over the tunnel. The fixture returns exactly 13 bytes; it is not a real dataset. Only run if the positive health gate passed and the listener still belongs to SSH. Each attempt is counted.

```bash
# CLIENT C2; fresh filenames only
(
    set -o noclobber
    printf 'id,value\n1,5\n' > expected.csv &&
    curl -q --noproxy '*' -fsS --connect-timeout 2 --max-time 4 \
        --max-filesize 4096 "http://127.0.0.1:$LOCALPORT/artifact" > tunneled.csv
)
artifact_rc=$?
printf 'artifact_transfer_rc=%s\n' "$artifact_rc"
```

Only if the transfer status was zero, perform separate verification:

```bash
wc -c expected.csv tunneled.csv
cmp -- expected.csv tunneled.csv
printf 'artifact_cmp_rc=%s\n' "$?"
sha256sum -- expected.csv tunneled.csv
```

The known 13-byte payload and exact comparison must pass; the digest should match the independently prepared oracle. `curl -f` is suitable for this fixed endpoint only alongside body validation; it does not generically enforce exact 200. The health checker already performs exact 200 validation. A failed or partial file is not accepted or published. No bandwidth benchmark can be inferred from a 13-byte transfer.

## 12. Guided activity G — verify scope from an authorized peer

**Goal:** verify that neither the client listener nor the server mock is unnecessarily exposed on its private NIC. Use the other approved VM as the negative-test peer. On both target machines independently review all listeners for the exact tested port again and require the owned loopback-only address. Confirm peer routing to the target private NIC and no unrelated same-port service. No scans, no proxy override to a private network, no new firewall rule. If owner authorization or expected state is missing, mark the check pending.

In S2 set `CLIENT_IP` to the verified client private NIC and `LOCALPORT` to its verified forwarding port. In C2 set `SERVER_IP` to the verified server private NIC and `SERVERPORT` to the mock port. Validate the numerical values and actual route first. Make exactly one bounded TCP attempt from each approved peer using the locally reviewed Netcat variant. No application data is sent.

```bash
# SERVER S2 -> CLIENT private NIC (not loopback)
timeout -k 1s 4s nc -n -z -v -w 2 "$CLIENT_IP" "$LOCALPORT"
printf 'client_private_peer_probe_rc=%s\n' "$?"
```

```bash
# CLIENT C2 -> SERVER private NIC (not loopback)
timeout -k 1s 4s nc -n -z -v -w 2 "$SERVER_IP" "$SERVERPORT"
printf 'server_private_peer_probe_rc=%s\n' "$?"
```

Expected: no connection to either tested NIC/port, with an explanatory failure and nonzero status. A timeout or refusal alone cannot establish the cause; corroborate with the exact all-family listener inventory and a successful tunneled request while the mock is still up. Permission/tool errors are inconclusive. If either probe connects, stop; do not send requests or attempt to identify an unrelated service. Notify the owner, stop your tunnel/fixture, inspect the documented topology and exposure. Do not alter firewall rules or widen binds. The result pertains to these endpoints and this vantage point, not a comprehensive audit of all possible paths.

## 13. Guided activity H — distinguish destination failure from tunnel setup failure

**Goal:** demonstrate the limit of `ExitOnForwardFailure`. The successful tunnel and mock must still be active. Stop only the owned mock with Ctrl-C in S1. The independently started tunnel must remain running in C1. In S2 inspect the exact server application port, confirm that its listener is gone, and verify no replacement process has taken the port. In C2 inspect the local forwarded listener; it should still belong to SSH. If the tunnel already exited or the server port has been reused, the intended case is not valid. Re-admit a fresh test instead of targeting another service.

```bash
# SERVER S2 after stopping the owned mock
ss -H -ltnp "sport = :$SERVERPORT"
```

```bash
# CLIENT C2 while SSH remains active
ss -H -ltnp "sport = :$LOCALPORT"
bash probe-health.sh "$LOCALPORT" destination-stopped
printf 'destination_stopped_checker_rc=%s\n' "$?"
```

Expected: checker does not return 0; frequently the transfer fails with curl 52 or 56 and indicator 000, but exact behavior depends on version and channel closure. In C1 SSH may report that its channel could not connect to the destination, often connection refused. Capture a sanitized diagnostic category, not the full verbose output. Verify local listener again after the request. If local listener remains present but the request fails and the server listener is absent, the evidence is consistent with destination failure. If the local listener disappeared, do not claim this experiment proved that distinction. If the request unexpectedly succeeds, stop and investigate whether another process acquired the port.

`ExitOnForwardFailure=yes` concerns setup of the requested forwarding (such as a local bind error); it does not promise later connections to the destination succeed, and a server policy denial can appear only when the forwarded channel is opened. A port probe against the local listener can therefore succeed while the remote service is down. Do not retry blindly or relax policy. Restore only by starting a new authorized mock, recording its new actual port, then re-admitting a new forward; an old forward is not automatically retargeted.

## 14. Guided activity I — teardown and verify absence

**Goal:** stop only the owned tunnel and verify cleanup independently. In C1 press Ctrl-C; record the final timeout/SSH status when the shell returns. If the foreground deadline expired, record that fact; an outer timeout commonly returns 124. If a terminal is lost, use the recovery console to verify the exact owned PID, UID, command and start time before the administrator terminates only that process. Do not kill all SSH clients; do not stop the server daemon. The original approved management access is separate.

```bash
# CLIENT C2 after C1 returns
ss -H -ltnp "sport = :$LOCALPORT"
```

Require no listener for the selected port. Only in the admitted isolated client, confirm no other process reused the port, then perform one final request with a fresh label. This is an observation at a specific instant, not a permanent port reservation. Expected checker exit 10, often curl 7 and HTTP indicator 000; permission or timeout errors require interpretation. Verify the mock is stopped on server and the local holder is absent. If the local listener has been reused or a request succeeds, stop and alert the owner instead of further testing.

```bash
# CLIENT C2
bash probe-health.sh "$LOCALPORT" tunnel-closed
printf 'tunnel_closed_checker_rc=%s\n' "$?"
```

Re-establish a fresh verified baseline SSH login with the approved ordinary account if the owner permits, using the original baseline-only profile and no forwards, as in Lab 04. Verify baseline SSH service and host fingerprint have not been altered. Record only the approved account label and status. No daemon restart, key deletion or config restoration is required because no server policy was changed. If an abnormality is observed, use the independent console and administrator rather than changing policy.

## 15. Troubleshooting, numerical reasoning and fallback

### Interpret by layer, not by the last error message

| Observations (illustrative) | Plausible layer | Next safe discrimination |
|---|---|---|
| SSH cannot connect to approved daemon port | Transport or routing | Verify exact route, daemon listener and owner-approved baseline; no scanning |
| Host key differs | Identity | Stop; independent console verification; never replace pin reflexively |
| Permission denied before local listener | User authentication | Review approved identity and agent availability; no password guessing |
| Existing local listener, `Address already in use` during SSH setup | Local bind | Compare owned holder identity; stop only your holder |
| No local listener but SSH process remains active | Setup, cleared forward, config or timing | Inspect effective configuration, `ClearAllForwardings`, deadline and private diagnostics |
| Local listener exists; channel says administratively prohibited | Forwarding authorization | Ask owner to inspect effective account/key policy; no alternate route or bypass |
| Local listener exists; server loopback listener missing | Destination availability | Verify server listener and direct server-side health, then approved recovery |
| Both listeners exist; HTTP 200 with invalid body | Application contract | Compare expected object and server-side response; no assumption of SSH failure |
| Peer private NIC accepts connection unexpectedly | Exposure or unrelated service | Stop, inspect ownership and escalate; no HTTP request to unknown listener |
| Tunnel terminated; app still running | Separate process lifecycle | Stop only owned mock separately and verify both sides |

For a permitted diagnostic rerun, inspect a bounded `ssh -vv` invocation using the same profile and fixed destination only after the owner approves the extra attempt. Redirect diagnostic output to a new mode-restricted file (use `set -o noclobber` in a subshell); inspect locally. Retain only a redacted category such as `local_bind_failed`, `host_identity_failed`, `channel_policy_denied` or `destination_unavailable`. Never share whole debug logs, host details, key paths, agent sockets or raw journal records. An authorized administrator can inspect narrowly scoped SSH logs if necessary; absence of a log is not proof that no event happened. Avoid restarting the daemon. Consult installed `man ssh`, `man ssh_config` and `man sshd_config` for version-specific differences. If tool behavior differs, stop and record pending.

### Worked calculations (theoretical)

The artifact is 13 bytes: `13 × 8 = 104` payload bits. At a hypothetical useful rate of 1 Mbit/s, the ideal payload-only duration is `104 / 1,000,000 = 0.000104 s = 0.104 ms`. This excludes TCP/SSH/HTTP headers, processing, handshake, encryption and buffering; it is not a measured tunnel time. A 4 KiB cap is `4 × 1024 = 4096` bytes. Ten requests at that maximum would yield at most `10 × 4096 = 40,960` response-body bytes (40 KiB) if the body limit were honored, not total wire traffic. The actual fixture is substantially smaller. A 120 s foreground deadline plus 2 s forced-termination grace yields a nominal 122 s outer interval, not a guarantee of exact process scheduling or remote cleanup. Check both sides independently.

### Fallback if SSH or isolated VMs are unavailable

Do not run the remote commands against another host or use a generic proxy to imitate SSH. Draw the topology from section 4 with arrows and label local listener, SSH control/transport, server connection, trust boundary and application auth. Use the supplied mock on one owned local loopback in an authorized environment, the same `probe-health.sh` and the controlled holder only on an unused approved port. Verify actual local health and a negative closed-port result. Stop the mock with Ctrl-C or expiry and verify the listener disappeared. If port collision reasoning is needed, repeat Lab 02's owned second-bind exercise against the holder; do not attempt SSH when absent. This validates local fixture and checker skills, **not tunnel encryption, authentication, forwarding policy, isolation or remote access**.

Use these explicitly simulated observations for reasoning if no suitable VM exists. They are not measurements and are not acceptance evidence for live gates.

| Simulated case | Client local listener | Server app listener | Request | Interpretation prompt |
|---|---|---|---|---|
| S1 | SSH at loopback | Loopback mock | 200 + correct object | Which checks support application success? |
| S2 | Owned holder | Loopback mock | Not attempted | What distinguishes setup collision from channel failure? |
| S3 | SSH at loopback | Absent | Transfer failure | What does the listener prove? |
| S4 | Absent | Absent | Transfer failure | Which additional checks support cleanup? |
| S5 | SSH at loopback | Loopback mock | 200 + wrong object | Which layer fails? |

Submit your explanations, predictions and unresolved gates. Record simulated evidence as `simulated`; label actual local observations as `actual-local`, and actual isolated two-VM evidence as `actual-remote-lab`. Do not fabricate numeric timings, exit statuses or listener rows. A reviewer should be able to reproduce each allowed actual test from a fresh admitted state.

## 16. Jupyter and forwarding direction awareness

A notebook is a powerful code execution service. Local forwarding may keep its network exposure narrow, but it does not make a notebook safe to run without its normal authentication or appropriate process isolation. For this lab draw a Jupyter variant only; the mock is sufficient. If Jupyter is already installed and specifically approved, an instructor may supervise a separate loopback-bound session using the documented installed-version authentication defaults and a verified free port, with a bounded workload and termination plan. Do not install Jupyter for this lab. Do not disable tokens/passwords, copy tokenized URLs into screenshots/logs or expose a public bind. Do not treat this optional extension as a requirement for the mock acceptance gate.

```text
Local forwarding (-L): client loopback listener -> SSH -> server destination
Remote forwarding (-R): server listener -> SSH -> client-side destination
Dynamic forwarding (-D): client SOCKS listener -> SSH -> app-selected destination
```

Remote and dynamic directions are awareness only: no live `-R` or `-D` commands, no external destinations, no browser proxy configuration. In a production system, authorized access requirements may instead be met using an approved gateway, authenticated reverse proxy or private network service. Those architectures and policies belong to later roadmaps. Here the narrow single-destination tunnel is appropriate only for a verified and explicitly permitted development workflow.

## 17. Independent activities (no supplied solutions)

Complete without copying the guided evidence. For live variants re-admit a fresh lab state; ask the instructor for a different approved endpoint/port rather than improvising. Predictions must be recorded before executing. Any missing environment blocks the relevant live gate. Submit your reasoning, actual observations or pending status, and cleanup evidence.

1. Draw the packet/data path for a private notebook on a server with a different SSH port and application port. Label both loopback addresses and explain where encryption starts and ends. Preserve notebook authentication.
2. Prepare a new authorized local port selection and review the full proposed SSH invocation. Identify the differences from the Lab 04 baseline and describe how to verify exactly one forward without weakening policy.
3. Repeat the controlled bind conflict with a fresh owned holder on another approved free port. Identify the evidence that distinguishes the bind error from key rejection. No unrelated process may be stopped.
4. Given an instructor-approved changed mock endpoint, obtain a fresh server baseline and compare the tunneled response to an independent oracle. Explain why HTTP 200 alone is insufficient. Do not add new routes or public services.
5. Repeat the stopped-destination case and distinguish the local listener, server listener and request outcome. If a forwarding policy denial is supplied as a simulated diagnostic, classify it without attempting to circumvent it.
6. Design one peer negative check on each private NIC and describe what the result proves and cannot prove. Include a stop condition for any unexpected connection. Execute only with explicit approval.
7. Compare local, remote and dynamic forwarding on paper. For each identify listener placement, destination selection, policy implications and why a private address alone does not imply authorization. Do not execute remote or dynamic forwarding.
8. Prepare a teardown and recovery runbook for an interrupted client terminal, expired mock and suspected port reuse. Demonstrate cleanup of only your own resources and verify baseline access independently. Explain why a tunnel does not replace application authentication.

Review questions: What would `ClearAllForwardings yes` do to an explicitly requested local forward? Why is a local listening socket insufficient to establish remote readiness? What changes if the server application is actually in a different network namespace? What does `ExitOnForwardFailure` exclude? Which evidence would make a peer connection failure inconclusive? How would you prevent disclosure of a notebook token when reporting a successful session? Answer before asking for review; no answer key is supplied for these independent questions.

## 18. Deliverables and independent verification

Create `tunnel-topology.md` in the client workspace, plus sanitized listener/request results. Use this proposed evidence structure (no credential material):

```text
evidence/
├── tunnel-topology.md
├── listener-results.tsv
├── request-results.tsv
├── cleanup.md
└── evidence.sha256
```

The topology document must include two host labels, namespace context, binding scope, three port roles, authorization and separate trust/app-auth boundaries. The listener results need timestamp UTC, phase, host label, protocol, address scope (redacted where needed), port label, owner role, expected and actual state, evidence kind, outcome. The request results need case ID, vantage point, endpoint label, curl/SSH/outer deadline status where relevant, HTTP status/indicator, contract result, expected and actual observation, interpretation and unresolved questions. Include explicit blocked or untested cases rather than leaving blanks. Cleanup documents the holder, mock and tunnel absence, baseline access, outstanding resources and disposition. Include source of independent oracle, utility versions, actual command with sensitive paths/values redacted, and the reviewer's reproduction instructions. Store no private keys, public identifying fingerprints, real hostnames/IPs, notebook tokens, entire logs or raw authentication output. Use sanitized labels only. Do not put the actual private profile in the bundle.

Use an empty evidence directory; manually review the sanitized contents before calculating a manifest. Generate it only after content is stable. Require exactly the four approved filenames as regular non-symlink files and no additional unreviewed artifacts. The following checks only those names; independently inspect the complete directory file set before use. If a file is missing or a symlink, stop. `sha256sum -c` on a trusted locally generated manifest verifies byte consistency, not the truth of a diagnostic claim.

```bash
# From the client lab workspace; create evidence only once.
(umask 077; mkdir evidence)
```

After filling the four required files, run from the client workspace:

```bash
(
    cd evidence || exit 1
    for f in tunnel-topology.md listener-results.tsv request-results.tsv cleanup.md; do
        [[ -f $f && ! -L $f ]] || exit 1
    done
    set -o noclobber
    sha256sum -- tunnel-topology.md listener-results.tsv request-results.tsv cleanup.md > evidence.sha256 &&
        sha256sum -c -- evidence.sha256
)
manifest_rc=$?
printf 'manifest_rc=%s\n' "$manifest_rc"
```

Use a separate private scratch copy of one report to demonstrate that changing content alters its digest; do not alter the accepted evidence. Have a reviewer verify the manifest against the original approved files, independently repeat baseline/positive/negative/teardown tests where authorized, and compare exact response contract and listener ownership. Distinguish expected, simulated, actual local and actual remote-lab data. Evidence cannot turn a blocked test into a pass. Avoid evidence-based claims that exceed the vantage point (e.g., "no public exposure anywhere").

## 19. Cleanup, rollback, portability and acceptance gates

Review sections 13–14 before disposing of files. Stop only the owned foreground SSH client, mock and holder; confirm listening sockets are gone on both VMs and baseline management access still works. A terminated local client cannot guarantee every unrelated remote operation has ceased, but this lab does not launch any remote command or job through the tunnel. Verify the independently started mock at its console. On abnormal exit use the approved recovery console; verify PID identity before any exact process termination. Do not `killall`, remove global trust, delete active credentials or change firewall/SSH policy. Remove only disposable private copies of raw logs, bodies, holder script and mock data when no longer needed, after inspecting exact filenames; retain sanitized evidence and the approved profile only if explicitly needed for subsequent labs. Never delete the source Lab 04 baseline, the owner's existing credentials or original authorization files. If a credential leak is suspected, notify the authorized administrator and follow the revocation/rotation procedure in lesson 36 rather than restoring a compromised key. Record remaining files and why retained.

Native Linux VM results do not automatically generalize to WSL, container networking, Windows host forwarding or other SSH implementations. Explicit loopback binding and checking namespace identity are necessary, but an outer hypervisor/proxy can change visibility. Use a genuine isolated VM topology for the live gate. Versions differ in effective-config output, error codes and installed utilities. Record limitations instead of changing security controls. Timeouts and finite attempts constrain the activity without proving a complete network audit. No actual public service, paid API or real data is needed.

| Gate | Required evidence | Mandatory for live mastery |
|---|---|---|
| G1 — Admission | Explicit owner approval, isolated VM topology, ordinary accounts, recovery consoles and budgets | Yes |
| G2 — SSH trust | Independent host pin, fresh approved login, reviewed forwarding profile and policy | Yes |
| G3 — Private mock | Actual server loopback-only listener, process ownership and exact baseline health | Yes |
| G4 — Local bind conflict | Owned holder, forwarding setup failure with supporting diagnosis, holder cleanup | Yes |
| G5 — Tunnel setup | Actual single SSH-owned local loopback listener, no additional exposed listeners | Yes |
| G6 — App verification | curl status, exact 200, valid exact mock JSON; independently checked artifact bytes | Yes |
| G7 — Exposure check | One bounded authorized peer check per NIC with corroborating all-family binding evidence | Yes |
| G8 — Destination failure | Local listener still present, remote listener gone, failed application request; correct interpretation | Yes |
| G9 — Teardown | Both listeners and holder absent, closed-port failure, baseline access preserved | Yes |
| G10 — Independent reasoning | Independent activities, topology including authenticated Jupyter, direction distinction, safe escalation | Yes |
| G11 — Evidence integrity | Sanitized report, manifest, scope and limits, reviewer reproduction or pending report | Yes |

Mark each gate `pass`, `fail`, `blocked` or `pending` with evidence; no scoring override for a safety violation. Local fallback may establish local readiness but leaves live SSH gates blocked/pending. Do not mark a learner mastered from the guided example alone. A complete pass requires independent demonstration of all applicable live gates and no exposure, credential or authorization violations. If a gate fails, stop, preserve sanitized evidence, review the cause and re-admit only after correction. The reviewer can approve a conceptual completion separately, not a live mastery pass.

## 20. Downstream handoff

Retain only the approved baseline access and sanitized evidence needed for the next scheduled lab. The next activity is [Lab 07 — Remote session reconnection and job recovery](07-remote-session-reconnection-and-job-recovery.md). It builds on [26 — remote tmux and long-running training jobs](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md). The learner will distinguish an interrupted SSH session from a persistent remote workload. This is a separate exercise; do not leave the current SSH tunnel or mock running for it. The secure workstation project later reuses tunnel evidence. Proceed only after required prerequisites are reviewed and missing live gates are honestly recorded.
