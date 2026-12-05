# SSH local port forwarding and remote Jupyter access

**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/`  
**File:** `24-ssh-local-port-forwarding-and-remote-jupyter-access.md`  
**Suggested study:** 4–6 hours; complete the live two-VM gate separately when authorized.

## 1. Purpose, prerequisites and learning outcomes

Imagine that your notebook kernel needs to run on an engineering server, but you want to use a browser on your own laptop. The server's notebook interface must not be published to the internet just because you need to see it. SSH local port forwarding provides a way to connect a local socket to an explicitly permitted remote service over an authenticated SSH connection. The browser can remain on your workstation while the notebook, Python process, files and computation remain on the server. A tunnel is neither a general network-access entitlement nor a replacement for the application's own security controls.

This lesson applies SC04 Lessons 17–21 and 27: strict host-key verification, user authentication, dedicated identities, client configuration, command boundaries and layered diagnosis. Reuse Lessons 01–02, 05, 08–10 for loopback, routing, socket binding, port ownership and connectivity; Lessons 11–16 for HTTP, TLS, timeouts, proxies and credentials; Lessons 22–23 for the distinction between transferring artifacts and accessing services. Reuse Module 01's shell and process control and Module 02's ordinary-account permissions. Before live practice, satisfy Lab 04's SSH access gate and the approved Stage 1 laboratory policy. The full approved upstream lesson bodies and safety contracts govern any real operations; if unavailable, stop at the conceptual and isolated local exercises.

By the end you should be able to draw the client listener, SSH transport and destination socket; explain which machine interprets each address; safely choose and inspect a local port; construct a single explicit loopback forward; verify server trust, authentication, listener ownership and a known application response separately; diagnose an occupied port, unavailable destination and denied channel; explain why Jupyter retains authentication; and close the tunnel without terminating unrelated work. Lab 06 will integrate these skills; Lesson 25 compares forwarding directions, and Lesson 26 addresses persistent remote jobs. Do not configure remote or dynamic forwarding in this file. No public endpoint, actual notebook workload, GPU, paid API, new package or cloud expense is necessary.

Learning sequence: study the endpoint model and syntax; trace the three network legs; reason about authorization and browser security; execute the local fixture; then perform the conditional two-VM exercises. Record actual observations separately from expected outcomes and synthetic examples. A local model does not satisfy a live SSH gate.

## 2. What local forwarding is and why it matters

A port is part of a transport-layer endpoint, not a physical cable. A listening TCP socket is created by a process through the kernel's socket interface. Another process establishes a connection to the socket's address and port. Recall that the loopback interface routes traffic inside the current network namespace: a request to `127.0.0.1` on your laptop does not travel to a different machine. The identical address on your server refers to the server's own loopback namespace. A VM or container can have yet another loopback namespace, even when it is hosted on the same physical computer.

Local SSH forwarding creates a listening socket on the SSH client side. For each accepted TCP connection, the SSH client requests a forwarding channel over its authenticated SSH transport. The receiving SSH endpoint opens a separate TCP connection toward the configured destination, if server and account policy permit it. It relays bytes bidirectionally between the local connection and that destination. A fixed forward does not parse HTTP semantics; it carries TCP stream bytes. A browser may open multiple TCP connections and therefore multiple logical forwarding channels through the same SSH transport. These are not one shared TCP socket at the application endpoints.

Here is the original roadmap topology. SSH uses its configured server address and port (often TCP 22); it is not necessary for the Jupyter port to be reachable directly from the workstation.

```text
CLIENT HOST / NAMESPACE                    SERVER HOST / NAMESPACE
Browser or curl                            Private service / Jupyter
   | TCP to 127.0.0.1:18888                   ^ TCP to 127.0.0.1:8888
   v                                         |
ssh client listener                      sshd / authorized connection process
127.0.0.1:18888                          destination connector
   +========== protected SSH transport ======+
             existing TCP connection
             to verified lab-server
```

The two loopback addresses refer to different hosts. The service must listen in a namespace accessible to the server-side connector. If it runs in an isolated container, the server's loopback may not be the container's loopback; ask the authorized service owner for the correct design. Do not publish container ports or modify network namespaces to make this example work. In a client environment such as WSL, a browser on Windows may be outside the SSH process's namespace; verify the platform's actual local forwarding behavior rather than assuming all loopbacks are interchangeable.

A direct alternative would require the application service to be reachable from the client network, typically with explicitly managed access control and secure transport. That can be appropriate for an approved managed service, but is outside this exercise. Local forwarding is useful for a short, individually authorized engineering session, not a substitute for a well-designed service gateway, multi-user JupyterHub, identity-aware access proxy, network policy or production service deployment. Do not use a tunnel to evade an organizational firewall, VPN requirement or proxy policy.

## 3. How the forwarding channel works internally

Separate the following milestones. First the SSH client resolves and reaches the verified SSH endpoint, negotiates cryptographic transport and verifies the host key. It authenticates the user. It sets up the requested local listener according to its options and effective configuration; the implementation determines the exact setup ordering. Only when an application connects to that listener does the local-forward channel require the server to connect to the ultimate destination. A successful bind does not mean that this later operation will succeed.

```text
Browser           SSH client             SSH server             Service
   |                   |---- SSH authenticated transport ---->|   |
   |                   |  local socket listening                   |
   |-- local TCP ----->|                                          |
   |                   |-- channel open (direct-tcpip) ------>|   |
   |                   |    destination 127.0.0.1:8888        |   |
   |                   |                                     |-- TCP -->
   |                   |<-- channel confirmation or failure -|   |
   |-- HTTP bytes ---->|==== protected channel data ========>|--->|
   |<-- response ------|<=== protected channel data =========|<---|
   |-- close local ----|--- channel EOF/close as appropriate -|   |
```

The protocol uses channel identifiers and flow-control windows to distinguish simultaneous byte streams and limit outstanding data. SSH transport encryption protects the bytes between the SSH client and server. The local browser-to-SSH-client and server-to-application TCP legs are separate and do not automatically gain TLS encryption. They are loopback legs in this topology. A remote service beyond the SSH server would introduce another network segment and trust boundary; do not extend this exercise to it. If the application uses HTTPS, certificate and name verification still apply; do not turn off TLS verification just because SSH is involved. Do not change HTTP to HTTPS without understanding the actual service protocol. An SSH channel can carry TLS bytes but does not generate a valid application certificate.

The server-side connection is made from the remote endpoint, so the service generally sees the remote connector's source address, not your laptop's original source IP. An application must not rely on loopback origin as proof of user identity. TCP forwarding channels do not require a shell or terminal session. An ordinary TCP forward does not forward arbitrary UDP traffic, change the client's routing table or create a VPN. It does not grant access to arbitrary destinations. Distinguish this from a jump host, where SSH is transported to another SSH endpoint (Lesson 19), and from remote and dynamic forwarding (next lesson). Neither a successful SSH login nor an existing listener guarantees service permission.

## 4. Command syntax and endpoint selection

The original roadmap specifies this form (syntax reference, not unconditional permission to execute):

```text
ssh -F "$LAB_DIR/lab-ssh.conf" -N -T -o ExitOnForwardFailure=yes -L 127.0.0.1:18888:127.0.0.1:8888 lab-server
```

| Field | Interpretation |
|---|---|
| `-F FILE` | Use the independently reviewed alternate client configuration. |
| `-N` | Request no remote command execution. |
| `-T` | Do not allocate a remote pseudo-terminal. |
| `-o ExitOnForwardFailure=yes` | Fail the SSH invocation if it cannot establish the requested forwarding setup; not a health check of future destination connections. |
| `-L` | Request local forwarding. |
| First `127.0.0.1` | Bind the local listener explicitly to IPv4 loopback on the client. |
| `18888` | Client listener TCP port. |
| Second `127.0.0.1` | Host the server-side connector will reach; server loopback here. |
| `8888` | Destination service TCP port on the server. |
| `lab-server` | Approved SSH alias selecting SSH host, account, identity and SSH service port. |

General syntax is `-L [bind_address:]port:host:hostport`. Use an explicit bind address. IPv6 literals need bracketed notation, e.g. `[::1]` in the relevant field; this lab uses IPv4 only. A destination hostname, when used, is interpreted on the server side, so the server's resolver and routing matter. The example intentionally uses numeric loopback to avoid DNS ambiguity on the destination leg. The SSH alias itself is resolved on the client side according to effective SSH configuration; it is not the forwarded application name. `ssh -p PORT` selects SSH's connection port, not the forwarded local or destination port. Port numbers do not have to match on the two hosts. Both 18888 and 8888 are nonprivileged numerical ports under the usual Linux policy; actual low-port privileges are platform/configuration-dependent. Never use elevated privileges to work around a port conflict.

`LocalForward` in a reviewed SSH client configuration can describe the same forwarding mapping, e.g. `LocalForward 127.0.0.1:18888 127.0.0.1:8888`. For this lesson keep the forward on the command line so intent is visible and do not also add an identical `LocalForward` entry. Inherited extra `LocalForward`, `RemoteForward`, `DynamicForward`, X11, agent or device forwarding directives may change exposure. Review the complete static file and effective configuration before use. Do not apply `ClearAllForwardings=yes` to an invocation intended to keep an explicit `-L`, because it clears configured and command-line forwards. Do not use automatic backgrounding (`-f`) or connection sharing for the learner tunnel; controlling a foreground process makes ownership and shutdown clearer.

`ConnectTimeout=3` and `ConnectionAttempts=1` bound initial connection attempts, not the duration of the tunnel. An outer `timeout -k 1s 120s` bounds the local foreground operation in this lab; SSH may exit earlier on errors or user interruption. A keepalive such as `ServerAliveInterval` detects an unresponsive SSH peer with `ServerAliveCountMax`, not whether Jupyter is healthy. Never confuse a keepalive with an application health probe or a guarantee of remote workload shutdown. In the live procedure capture SSH's actual local exit status after it terminates; no exit status is available for a still-running foreground process.

## 5. Security boundaries, host verification and policy

A safe forward has at least four independently assessed gates: approved endpoint and host key; successful user authentication; permission for the requested forwarding channel and destination; and the intended application's own authentication, authorization and health. Host-key mismatch requires stopping and independent verification as in Lesson 17. Use a dedicated authorized account and approved identity. `IdentitiesOnly=yes` restricts identity selection but does not itself disable an agent. If an agent is needed, use the approved dedicated identity rather than forwarding the agent. Never use an unrelated key, accept an unverified host key or delete a trust record merely because a tunnel fails.

| Control | Where evaluated | What it does and does not prove |
|---|---|---|
| `StrictHostKeyChecking yes` | Client | Requires trusted host identity; does not authorize a service. |
| `ForwardAgent no` | Client | Avoids remote use of the local agent; does not disable local agent authentication. |
| `GatewayPorts no` | Client | Restricts default local forwarding exposure; keep explicit loopback binding anyway. |
| `AllowTcpForwarding local` | Server | Can permit only local-from-client TCP forwarding, subject to other restrictions. |
| `PermitOpen 127.0.0.1:8888` | Server | Illustrates narrowing allowed destination; exact name/address matching and other policy matter. |
| `DisableForwarding yes` | Server | Overrides forwarding permissions to disable forwarding. |
| `restrict`, `no-port-forwarding`, `permitopen` | Authorized-key policy | May restrict forwarding for the authenticating key. |
| Token/password or managed identity | Application | Establishes app identity; not replaced by SSH authentication. |

These are policy-awareness examples, not instructions to edit server configuration. Some authorized-key restrictions interact; a server owner must evaluate the actual applicable policy. `PermitOpen` does not generally resolve a supplied name to compare equivalent numeric addresses; an authorized literal may differ from `localhost`. Never change the destination spelling to bypass a denial. Verify installed manuals and approved settings with the administrator, using the proper account context. `GatewayPorts` in server configuration has a different role for remote forwards; do not conflate it with client settings. Disabling TCP forwarding alone is not a complete containment policy for a user with an unrestricted shell who can create their own sockets; this reinforces the need for organizational authorization and least privilege.

Loopback-only is not equivalent to private-to-one-user. Other local processes/users, browser extensions or host virtualization bridges might access a local socket. SSH authenticates the tunnel owner, not every process connecting to its forwarded listener. Do not add `-g`, bind to a wildcard, add firewall exceptions, expose remote services on public interfaces or start an unauthenticated notebook. A listener bound to `0.0.0.0`, `::`, `*`, or an unexpected interface must be treated as a failed safety check, even if an existing firewall seems to block it. Keep the lab isolated, avoid sensitive workloads and record only necessary redacted diagnostics. A scoped peer test (one authorized source, one approved destination port) is defense-in-depth, not proof of permanent inaccessibility; the absence of a public bind and effective policy must also be established. Do not probe arbitrary peer addresses, other ports or a production machine.

## 6. Jupyter Notebook and JupyterLab access awareness

JupyterLab provides a browser-based engineering interface; modern Jupyter Notebook and Lab commonly use Jupyter Server for HTTP APIs, file management and kernel communication. A notebook kernel can execute code with its server-side account's privileges. Browser rendering occurs locally while code execution and data access occur remotely. Filesystem and kernel privileges do not become restricted just because the browser goes through a tunnel. A server started in a small working directory is convenient for navigation, but `root_dir` is not a sandbox for kernels.

The safe intended flow is: the approved Jupyter service binds server loopback; a verified SSH client forwards client loopback to that exact port; your browser accesses `http://127.0.0.1:18888/` for the approved HTTP service; Jupyter independently requires its configured token, password or managed authentication. If the service is HTTPS, use the approved URL/certificate and retain hostname verification. The browser's HTTP Host, cookies, origins and websocket URLs must be compatible with the application. Don't weaken cross-origin, XSRF, origin, host-header or cookie policy to fix a problem. A browser redirect or an HTML login page is not a validated notebook session. Access to the login page can be expected before authentication; protected notebook APIs and resources must remain protected. Kernel messaging typically needs persistent WebSocket connections, which a TCP forward can carry. A successful simple health request does not verify WebSocket behavior or actual kernel execution.

A normal token-enabled Jupyter instance generates a secret token; a configured password or approved external identity system can use different login behavior. Treat tokens as credentials, not harmless URL parameters. Enter a token through the normal private login form (or approved login workflow), not by pasting a token-bearing URL into shell history, a message, screenshot, notebook output or support ticket. Do not publish `jupyter server list` or startup logs, which may show sensitive URLs. Avoid browser history, shared profiles, clipboard sync and screen sharing containing secrets. Never disable token/password authentication for this exercise. If authentication or access policy is unclear, use the mock instead. Do not test with real credentials in generated evidence.

For an already installed and explicitly approved modern JupyterLab instance, inspect installed help for `ServerApp.ip`, `ServerApp.port`, `ServerApp.port_retries`, `ServerApp.open_browser` and `ServerApp.root_dir`. The intended configuration values are `127.0.0.1`, `8888`, `0`, `False` and a fresh private notebook directory respectively. A zero port-retry count prevents silent selection of a different port if the requested port is occupied. Configuration names and defaults differ by Notebook/Jupyter Server version; inspect the actual startup binding and authentication configuration, including loaded extensions. If an approved owner chooses to start such an instance, they must retain normal authentication, use an ordinary account, avoid secrets in arguments, keep startup output private, apply a bounded session policy, and stop it using the application's normal shutdown procedure. No actual Jupyter launch, authentication bypass or notebook execution is required here. The mock and Jupyter must not occupy 8888 simultaneously. Never launch on a shared remote machine without explicit service authorization, resource limits and cleanup planning.

## 7. Quantitative reasoning and engineering trade-offs

Ports are 16-bit field values: there are 2^16 = 65,536 numerical values, 0 through 65,535. TCP port zero is reserved in the protocol's ordinary endpoint use; binding to zero in a local socket API asks the OS to choose an available port. The roadmap uses two explicitly agreed fixed ports. Their difference (18888 − 8888 = 10,000) is arithmetic only; it imposes no forwarding rule. The SSH transport may use a third service port such as 22, while each TCP connection also has an ephemeral source port.

For N simultaneous browser TCP connections, an idealized local forward may have N accepted local application sockets, N corresponding forwarding channels and N destination TCP connections, plus one established SSH transport and one listening socket. At N = 4, the logical TCP connections in the topology total 4 + 1 + 4 = 9, not counting the listener as an established connection. The SSH implementation's actual process/descriptor counts depend on multiplexing, runtime and account policy. A browser can reuse HTTP connections; requests and connections are not the same quantity.

Worked latency example (theoretical, not measured): if a simple serial operation spends 2 ms on client loopback, 40 ms in the already-established SSH path's round-trip contribution and 3 ms in the remote service/loopback work, the simplified response budget is 2 + 40 + 3 = 45 ms. SSH setup, additional handshakes, browser scheduling, server queues, serialization and encryption can add time. Do not treat the sum as a precise predictive model. Doubling the middle contribution to 80 ms changes the illustrative sum to 85 ms, an increase of 40 ms. For a 4 MiB synthetic payload at 8 MiB/s ideal sustained application goodput, 4/8 = 0.5 s; 4 MiB = 4,194,304 bytes. An interactive notebook is dominated by different workloads; streaming output or rendering large figures may use significant bandwidth and memory even when the model weights remain remote. A tunnel does not automatically reduce compute cost or transfer all data more efficiently. Prefer explicit artifact transfers for large datasets and checkpoints (Lessons 22–23). Avoid repeated large downloads through a browser.

A 120-second tunnel cap and one-second kill-after grace give a nominal local wrapper budget of 121 seconds from start, not a guaranteed remote job deadline. Three four-second health request limits yield 12 nominal seconds if sequential, excluding setup; choose only the few requests necessary to establish each result. Keep the mock tiny: its body is 37 ASCII bytes (verify using `len` or `wc -c`); four successful mock bodies would be 148 bytes of application payload, excluding headers and transport overhead. Do not benchmark from such a small sample. A fixed forward is simple and auditable, but the manual lifecycle is inconvenient for many users and failures. Long-running workloads need approved persistence, checkpoints or a scheduler, not reliance on a browser connection. Managed multi-user services need separate identity, isolation, authorization, logging and capacity controls.

## 8. Layered diagnosis and common misconceptions

Troubleshoot the earliest unresolved layer. First identify which terminal and namespace you are observing. Verify effective alias, intended SSH host/port and host trust. Next check local socket ownership and actual bind. Then verify forwarding policy and server-side destination listener. Finally test the intended application response and authentication. Do not change multiple parameters simultaneously; preserve the baseline and record one evidence-backed change at a time.

| Observation | Possible layer | Evidence and safe action |
|---|---|---|
| Local `Address already in use` | Client bind | Inspect exact local port with `ss`; do not kill another process. Stop or request an approved unused port. |
| SSH host-key mismatch | Server identity | Stop; preserve trust and verify through an independent console. |
| Permission denied during login | User authentication | Review SC04 evidence; no credential guessing or fallback downgrade. |
| Local listener absent | Client setup | Inspect foreground SSH status and reviewed config; no blind retry. |
| Listener exists but channel says administratively prohibited | Forwarding policy | Check approved destination and owner-provided effective policy; stop if disallowed. |
| Channel open failure / connect refused | Server-side destination | Inspect server-local listener and authorized direct mock health. |
| Browser/curl reaches a different service | Local listener or stale alias | Verify PID, bind, expected health body and target; stop on mismatch. |
| HTTP 404 | Application/path | Confirm approved path and intended mock, not random URL discovery. |
| Login page or 401/403 | Application security/policy | Use approved login workflow; don't disable checks. |
| Client HTTP timeout | Any downstream stage | Separate direct server health from forwarded path; compare bounded evidence. |
| HTTPS certificate mismatch | Application TLS | Verify expected name/certificate using approved trust, never `-k`. |
| Tunnel stopped but notebook still running | Independent workload lifecycle | Inspect service/jobs through approved management; don't assume cancellation. |

Actual diagnostic wording and exit status depend on implementation. The application client may report a reset, empty reply or another transport error when an SSH channel cannot open; do not expect a universal HTTP status for SSH failures. An HTTP 502 in the local teaching model below is deliberately generated by its HTTP responder, not an OpenSSH error response. Likewise a local TCP success cannot establish the destination; an application status 200 cannot establish the expected content or real authentication. `ExitOnForwardFailure=yes` is a setup gate, not an end-to-end test. `-N` does not mean anonymous access; `-T` does not disable TCP forwarding; closing a terminal session does not necessarily close all channels in a shared SSH transport. The lesson explicitly avoids sharing so the learner controls the foreground SSH process.

## 9. Laboratory admission and tool inventory

Use only a disposable private lab, ordinary account and synthetic data. The conditional live exercise requires two independently authorized VMs, approved private network, server owner's explicit forwarding permission for the single endpoint, confirmed recovery console, verified SSH host key, previously tested user authentication and reviewed private `lab-ssh.conf`. Do not expose public listeners, alter firewall or daemon settings, install missing packages or change privileges to force a pass. Local practice uses only owned loopback sockets. Separate mock, SSH and client terminals. Never paste a real password, token, private key, or unredacted diagnostic log into the report. If the actual approved Stage 1 safety instructions are unavailable, use isolated local practice only if authorized, otherwise use the paper exercise.

```bash
for tool in ssh sshd ssh-keygen ss curl python3 timeout; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available\n' "$tool"
    else
        printf '%s: unavailable on PATH\n' "$tool"
    fi
done
python3 --version
curl --version | head -n 1
ss -V
```

Check versions and `man ssh`, `man ssh_config`, `man sshd_config` in the relevant environment. Inspect `jupyter lab --version` and installed help only if the optional service is already approved; the local mock needs neither Jupyter nor OpenSSH. Systemd service names and visibility vary; do not assume `ss -p` can show processes owned by another account. If ownership cannot be established independently, stop rather than escalate privileges. An empty `ss` output must be accompanied by successful command execution and correct filter; no matching row is a momentary observation, not a port reservation. Do not use an arbitrary unused port inferred from a different namespace.

## 10. Guided local experiment: bounded health-response model

This is a local-only application-level analogy with two owned HTTP listeners and a third owned non-listening socket. It does not implement SSH, encryption, authentication, a byte-stream tunnel or arbitrary forwarding. Its frontend accepts only a fixed `/health` request and makes only a fixed loopback request to a fixture-owned destination; it cannot forward a client-selected URL, open a tunnel or reach another host. It intentionally uses ephemeral ports rather than the roadmap's fixed VM ports. The program checks local binding and ownership using `ss`, tests a second-bind conflict, obtains independent server-side request counts, deliberately switches the destination to a held non-listening endpoint, restores the original destination and verifies teardown. No peer test, real Jupyter service, external request or real credential is involved.

In a fresh private directory save the exact supplied code as `local_health_model.py`. This code is a provided fixture, not a Python programming assignment. Read it to identify the controlled endpoints and stop if the environment is not isolated or the executable paths differ without review. Use `umask 077`; create the directory with `mktemp -d` and record its exact path. Do not overwrite a previously existing file.

```python
import errno
import http.client
import http.server
import json
import os
import re
import socket
import subprocess
import threading

# Restricted health-response model, not a TCP proxy or SSH implementation.
# Every connection is to a socket created below, on IPv4 loopback.
if os.geteuid() == 0:
    raise SystemExit('Use an ordinary account in an isolated authorized lab.')
checks = 0

def check(name, condition):
    global checks
    if not condition:
        raise RuntimeError(name)
    checks += 1
    print('PASS:', name, flush=True)

BODY = b'{"status":"ok","request_id":"lab-01"}'
FAIL = b'{"status":"destination-unavailable"}'

class Server(http.server.HTTPServer):
    allow_reuse_address = False
    def get_request(self):
        conn, address = super().get_request()
        conn.settimeout(2)
        return conn, address

class Base(http.server.BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass
    def reply(self, code, body):
        self.send_response(code)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(body)))
        self.send_header('Connection', 'close')
        self.end_headers()
        self.wfile.write(body)

class Backend(Base):
    def do_GET(self):
        self.server.hits += 1
        self.reply(200, BODY) if self.path == '/health' else self.reply(404, b'{}')

class Front(Base):
    def do_GET(self):
        self.server.hits += 1
        if self.path != '/health':
            self.reply(404, b'{}')
            return
        # Destination is supplied by the fixture, never by a request.
        c = http.client.HTTPConnection('127.0.0.1', self.server.target, timeout=2)
        try:
            c.request('GET', '/health')
            r = c.getresponse()
            data = r.read(129)
            if r.status != 200 or data != BODY:
                self.reply(502, FAIL)
            else:
                self.reply(200, data)
        except (OSError, http.client.HTTPException):
            self.reply(502, FAIL)
        finally:
            c.close()

# No inherited proxy, credential, or user configuration in subprocesses.
ENV = {'PATH': '/usr/local/bin:/usr/bin:/bin', 'LC_ALL': 'C', 'HOME': '/nonexistent'}
def run(args):
    return subprocess.run(args, env=ENV, capture_output=True, timeout=5, check=False)

def rows(port):
    r = run(['ss', '-H', '-ltnp', 'sport', '=', f':{port}'])
    if r.returncode:
        raise RuntimeError('ss inspection failed')
    return r.stdout.decode().splitlines()

def owned(server):
    port = server.server_port
    observed = rows(port)
    # With ss -H -ltnp, the local address is column 4.
    return (len(observed) == 1 and observed[0].split()[3] == f'127.0.0.1:{port}'
            and f'pid={os.getpid()},' in observed[0]
            and f'fd={server.fileno()})' in observed[0])

def get(server, path='/health'):
    if not owned(server):
        raise RuntimeError('Listener ownership/binding changed; stop')
    return run(['curl', '-q', '--noproxy', '*', '--proto', '=http', '--globoff',
                '-fsS', '--max-time', '4', '--connect-timeout', '2', '--retry', '0',
                '--write-out', '\n%{http_code}', f'http://127.0.0.1:{server.server_port}{path}'])

servers = []
threads = []
reserved = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
try:
    reserved.bind(('127.0.0.1', 0))
    blocked_port = reserved.getsockname()[1]
    back = Server(('127.0.0.1', 0), Backend)
    servers.append(back)
    front = Server(('127.0.0.1', 0), Front)
    servers.append(front)
    for s in servers:
        s.hits = 0
        t = threading.Thread(target=s.serve_forever, kwargs={'poll_interval': .05}, daemon=True)
        t.start()
        threads.append(t)
    front.target = back.server_port
    check('three distinct owned endpoints', len({blocked_port, back.server_port, front.server_port}) == 3)
    check('backend loopback listener and ownership', owned(back))
    check('frontend loopback listener and ownership', owned(front))
    check('reserved endpoint not listening', not rows(blocked_port))
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as clash:
        try:
            clash.bind(('127.0.0.1', front.server_port))
        except OSError as e:
            check('second bind rejected with EADDRINUSE', e.errno == errno.EADDRINUSE)
        else:
            raise RuntimeError('Unexpected successful conflicting bind')
    r = get(back)
    check('direct curl success', r.returncode == 0)
    check('direct HTTP status 200', r.stdout.endswith(b'\n200'))
    check('exact direct health payload', r.stdout == BODY + b'\n200')
    check('independent parsed health fields', json.loads(r.stdout.rsplit(b'\n', 1)[0]) == {'status': 'ok', 'request_id': 'lab-01'})
    r = get(front)
    check('fixed health relay success', r.returncode == 0 and r.stdout == BODY + b'\n200')
    check('both legs observed by handlers', (front.hits, back.hits) == (1, 2))
    r = get(front, '/not-health')
    check('unapproved path rejected', r.returncode == 22 and r.stdout == b'\n404')
    check('rejected path did not reach backend', back.hits == 2)
    # Switch ONLY the fixture's fixed destination to the owned non-listening endpoint.
    front.target = blocked_port
    check('frontend remains listening after destination change', owned(front))
    check('negative destination remains reserved and non-listening', not rows(blocked_port))
    r = get(front)
    check('destination failure reported by HTTP relay', r.returncode == 22 and r.stdout == b'\n502')
    check('backend did not receive failed request', back.hits == 2)
    check('listener is still present after failed request', owned(front))
    front.target = back.server_port
    r = get(front)
    check('restored fixture destination works', r.returncode == 0 and r.stdout == BODY + b'\n200')
    check('finite request counts', (front.hits, back.hits) == (4, 3))
    print(f'Actual local ports: frontend={front.server_port}; backend={back.server_port}; reserved={blocked_port}')
    print('Actual curl statuses: direct=0/200; relay=0/200; rejected path=22/404; unavailable destination=22/502; recovery=0/200')
finally:
    for s, t in zip(servers, threads):
        s.shutdown()
        t.join(3)
    for s in servers:
        s.server_close()
    reserved.close()
check('owned server threads stopped', all(not t.is_alive() for t in threads))
# Observe only; do not actively probe a relinquished port that may have been reused.
check('no former owned listeners remain', all(not rows(s.server_port) for s in servers))
print(f'{checks} checks passed; local HTTP health model only; no SSH or Jupyter')
```

Run only the supplied fixture from that private directory as the ordinary user, with no real credentials or unrelated services in the namespace:

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'Use an ordinary account; stop.' >&2
    exit 1
fi
# Current directory must be the new private directory holding this reviewed file.
timeout -k 1s 20s python3 ./local_health_model.py
rc=$?
printf 'fixture status=%s\n' "$rc"
```

The expected successful result is a finite series of PASS messages and 22 checks passed. Port values are assigned by the kernel and vary per run. Expect curl exit 0 with HTTP 200 and the exact known JSON; a non-health request receives 404 and `-f` makes curl return 22; the deliberately unavailable destination yields the model's own HTTP 502 and exit 22 while the frontend stays bound. A subsequent healthy request succeeds. The model's 502 is not evidence that SSH generates HTTP responses. It has no arbitrary forwarding capability. A failed bind has the platform's `EADDRINUSE` meaning. The controlled endpoint is reserved throughout the negative attempt, which avoids contacting an unrelated process that might occupy a released port. After cleanup it only inspects former ports; it does not actively contact a port that could now be owned by another application. If a former port unexpectedly appears, investigate ownership and report uncertainty, never kill it. Preserve sanitized output and remove only the supplied temporary file/directory when permitted. If a forced timeout or signal prevents normal cleanup, independently inspect owned processes and sockets before declaring completion. Stop on unexpected output or any policy mismatch; no automatic retries.

## 11. Conditional live exercise: server-side private demo

The following exercises are conditional on §9, not commands to execute on an unreviewed server. Work in three terminals: server console A, client tunnel B, client test C. Keep recovery access. In A, the approved ordinary account creates a private workspace (`umask 077`, `mktemp -d`), saves this supplied script as `private_demo.py` exclusively, then verifies port 8888. This independent small demo intentionally uses the roadmap's fixed port and known health body, instead of changing the earlier shared ephemeral-port mock. It has no file serving, code execution, upstream calls or real credentials. Do not use it on a public-facing host.

```python
import http.server
import os
import sys

if os.geteuid() == 0 or len(sys.argv) != 2 or sys.argv[1] not in ('0', '8888'):
    raise SystemExit('Ordinary account; choose 8888 in the approved VM or 0 for local testing.')

class Demo(http.server.BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass
    def do_GET(self):
        body = b'{"status":"ok","request_id":"lab-01"}' if self.path == '/health' else b'{}'
        self.send_response(200 if self.path == '/health' else 404)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(body)))
        self.send_header('Connection', 'close')
        self.end_headers()
        self.wfile.write(body)

class Server(http.server.HTTPServer):
    allow_reuse_address = False
    def get_request(self):
        conn, address = super().get_request()
        conn.settimeout(2)
        return conn, address

with Server(('127.0.0.1', int(sys.argv[1])), Demo) as server:
    print(f'PID={os.getpid()} PORT={server.server_port}', flush=True)
    try:
        server.serve_forever(poll_interval=.1)
    except KeyboardInterrupt:
        pass
```

In A (server), after confirmation that this is the authorized isolated VM, run the exact-port preflight and start the reviewed file. If the port is occupied, stop; don't terminate an unrelated service or try alternate ports blindly. The binding itself is authoritative; the preflight does not reserve the port. Start with no active notebook instance. Use a finite server deadline longer than the tunnel deadline.

```bash
if [ "$(id -u)" -eq 0 ]; then exit 1; fi
# Current directory: fresh private server workspace containing private_demo.py.
rows=$(ss -H -ltn 'sport = :8888') || exit 1
if [ -n "$rows" ]; then
    printf '%s\n' 'Port 8888 occupied; stop.' >&2
    exit 1
fi
timeout -k 1s 180s python3 ./private_demo.py 8888
rc=$?
printf 'demo status=%s\n' "$rc"
```

From a second server console, inspect exact ownership (`ss -H -ltnp 'sport = :8888'`); compare the local address and printed PID with the demo's startup line. Require exactly the intended IPv4 loopback listener, no wildcard or unintended IPv6 listener. Use one direct health request after confirming ownership and scope. The server-side console is a separate authorized access path; do not obtain it by weakening SSH trust. This pre-tunnel check distinguishes an unavailable backend from a forwarding problem.

```bash
ss -H -ltnp 'sport = :8888'
# Human gate: confirm exact demo PID, loopback bind and correct server namespace.
# Execute the next command only after passing that gate.
curl -q --noproxy '*' -fsS --max-time 4 http://127.0.0.1:8888/health
rc=$?
printf '\nhealth status=%s\n' "$rc"
```

Expected direct body: `{"status":"ok","request_id":"lab-01"}` and curl status 0. Check exact parsed fields or compare complete bytes to an independently specified reference, not merely an HTTP 200. The direct command contacts only the approved mock, not Jupyter. If the listener is not exactly the owned demo, stop without requesting it. No other endpoints are needed.

## 12. Conditional live exercise: client forward, verification and shutdown

In B (client), confirm the existing SSH configuration and the intended endpoint from Lesson 19. It must be static, self-contained, independently reviewed and free of executable `Match`, unreviewed `Include`, arbitrary proxy commands and additional forward directives. Confirm the identity, strict known-host files and no unexpected forwarding or connection sharing. Ensure the verified `lab-server` alias identifies the same VM from §11, not a public server. Use existing authorized identity only. `$LAB_DIR` must denote the prior approved, private client workspace, not the server's home. Do not copy a token or private key between terminals. Use `ssh -G` only after reviewing the static configuration; conditional `Match exec` can run code. This inspection does not establish actual connectivity.

```bash
: "${LAB_DIR:?Set the approved private client workspace}"
if [ ! -d "$LAB_DIR" ] || [ -L "$LAB_DIR" ] || \
   [ ! -f "$LAB_DIR/lab-ssh.conf" ] || [ -L "$LAB_DIR/lab-ssh.conf" ]; then
    exit 1
fi
# Inspect only the already-reviewed static configuration, privately.
timeout -k 1s 5s ssh -F "$LAB_DIR/lab-ssh.conf" -G lab-server
```

Review effective `hostname`, `user`, `port`, `identityfile`, `identitiesonly`, `userknownhostsfile`, `globalknownhostsfile`, `stricthostkeychecking`, `forwardagent`, `forwardx11`, proxy and control socket settings. Ensure the chosen trust binding and permissions from SC04. Verify no extra local, remote or dynamic forwards are configured. Do not collect raw configuration output into a public report. If the command is unavailable, record pending. Only after both VM preflight and authorization pass, run the foreground forward. This is the original command with additional finite deadline and explicit safeguards; these settings do not replace reviewing inherited options. `BatchMode=yes` assumes the previously verified noninteractive dedicated identity is usable; if it isn't, stop and follow the approved authentication workflow, not automatic fallbacks. The shell remains occupied until the tunnel ends.

```bash
if [ "$(id -u)" -eq 0 ]; then exit 1; fi
: "${LAB_DIR:?Set the approved private client workspace}"
rows=$(ss -H -ltn 'sport = :18888') || exit 1
if [ -n "$rows" ]; then
    printf '%s\n' 'Client port 18888 occupied; stop.' >&2
    exit 1
fi
timeout -k 1s 120s ssh -F "$LAB_DIR/lab-ssh.conf" -N -T \
    -o ExitOnForwardFailure=yes -o StrictHostKeyChecking=yes \
    -o IdentitiesOnly=yes -o ForwardAgent=no -o ForwardX11=no \
    -o GatewayPorts=no -o ControlMaster=no -o ControlPath=none \
    -o BatchMode=yes -o ConnectionAttempts=1 -o ConnectTimeout=3 \
    -L 127.0.0.1:18888:127.0.0.1:8888 lab-server
rc=$?
printf 'local SSH wrapper status=%s\n' "$rc"
```

In C, confirm that the exact `127.0.0.1:18888` listener belongs to B's SSH process in the same namespace. Use PID and process-parent evidence from the owned terminal, not name alone. Check the absence of other binds for that port. A printed command line is not ownership proof. Use a single authorized peer test to the client VM's approved private NIC address and 18888 only if the lab owner explicitly approves and confirms no unrelated service there; expected no connection to the loopback forward. If peer access is unavailable, record exposure test pending. Do not widen a bind to test it. Before requesting the tunnel, inspect the client listener and server demo ownership again. Then use the original exact roadmap health command, explicitly bypassing proxies **only for this approved local mock**.

```bash
ss -H -ltnp 'sport = :18888'
# Human gate: confirm the foreground tunnel's PID and exact loopback-only bind.
# Do not run the next command if ownership or authorized scope is uncertain.
curl -q --noproxy '*' -fsS --max-time 4 http://127.0.0.1:18888/health
rc=$?
printf '\nforwarded health status=%s\n' "$rc"
```

Compare the returned bytes/fields to the expected fixed service response and the server-side direct result. Record status, redacted endpoint labels and time interval. No token or user-specific content. If the body matches and both listener records match, this establishes the intended health operation at that time, not perpetual reachability or full application security. A fresh unauthorized peer reaching the port or a wildcard listener is a safety failure even if the health response is correct. Stop immediately and escalate. If the host identity changes or the forward is denied by policy, do not try a different path or weaken permissions. Keep detailed error diagnostics private and bounded; Lesson 27 explains verbose SSH inspection.

Negative exercise (optional only in the same isolated approved VM, after a successful positive test): stop the owned mock in A with Ctrl-C while leaving the owned tunnel in B running briefly. Verify the owned server listener is gone and no replacement service occupies the destination. The client listener may remain. With the owner controlling both VMs and no other process using the destination, make one bounded request from C; expect failure rather than the known service body. Do not run if port reuse or isolation is uncertain. Observe SSH diagnostic channel failure privately. Exact curl status and SSH diagnostic wording may vary; do not assume HTTP 502. This demonstrates why `ExitOnForwardFailure` does not test later destination availability. If the policy disallows this negative test, describe the expected behavior and record pending. Do not change server policy or deliberately interrupt a production SSH session.

Close B with Ctrl-C in the owning foreground terminal (or allow the bounded wrapper to finish). Record status, then inspect `ss -H -ltnp 'sport = :18888'` in C. Verify the old owned listener disappeared, not just that the command returned. If the isolated approved VM is still under your exclusive control and you have confirmed no replacement listener or unrelated service, one bounded curl negative test may establish that local access fails. If ownership is uncertain, perform no active post-release probe; use inspection and report the limitation. Stop A's mock if it is still running, and inspect the server port. Stop only your own process; no `killall`, no broad process termination or service restart. The local wrapper does not stop a separate Jupyter instance or kernel. Verify any independently approved workload state before cleanup. Preserve only sanitized evidence; remove precisely your temporary files and directories under the lab policy. If cleanup is uncertain, keep the recovery console and seek help. Do not close an independent recovery session to hide a failure.

## 13. Guided practice and troubleshooting drills

Complete in this sequence. Activities 1–4 are local/conceptual; activities 5–8 require the live gate where indicated. The provided model has expected outcomes because it is guided; independently solve the exercises in §14 without reusing the model's answers.

1. Draw the client and server namespaces with both loopback addresses and the SSH endpoint. Trace a browser request in both directions; label the three TCP legs and the protected portion. Explain why the remote kernel still executes remotely.
2. Parse the original `-L` mapping field by field. Compare the SSH service port with the local listener and destination port. Explain `-N`, `-T`, setup failure checking and the danger of additional configured forwards.
3. Run the restricted local fixture. Record the independently owned listener rows, exact conflict result, direct response, frontend response and handler counts. Explain the limits of a local bind as evidence. Do not use the model as a generic forwarding service.
4. Observe the reserved-destination negative and recovery outcomes in the fixture. Explain why the frontend's 502 is synthetic and why a true SSH client may report no HTTP status at all. Verify normal shutdown and former-listener absence.
5. On the approved server VM only, start the bounded private demo. Independently inspect the exact listener and owner; compare the direct health body. If missing tools or authorization, record pending, not pass.
6. On the approved client VM only, review the static configuration and establish the single local forward with the foreground command. Record the intended and observed bind, one bounded health request, expected body and user authorization. Check authorized peer nonreachability if possible.
7. Perform the optional controlled destination failure, or write a reasoned diagnosis if it is not authorized. Close the owned tunnel and demo, verify teardown and reconcile any surviving application processes. Never create a deliberate policy denial by changing daemon settings.
8. Draw an optional approved Jupyter topology showing server loopback, client browser, SSH trust, application login and remote kernel. Explain how you would verify the actual binding, keep authentication enabled and avoid token-bearing logs. If actual Jupyter is already approved and available, an owner-supervised normal login and clean service shutdown may be separately verified without collecting a token. Otherwise complete the paper scenario only.

Troubleshooting discipline: record symptom, earliest known layer, evidence, one authorized next action, independent check and unresolved uncertainty. If a failure has multiple plausible causes, list them and prioritize a safe discriminator rather than guessing. Example: browser fails but direct server health succeeds, local listener is present; inspect the client diagnostic channel for the exact approved destination and server policy, rather than reinstalling Jupyter. Example: local port conflict prevents listener creation; select an alternative only after obtaining permission and updating the entire mapping and verification plan, not by killing the unknown listener. If a notebook runs but browser cannot reconnect, inspect session/application state before starting another kernel, avoiding duplicate compute jobs.

## 14. Independent exercises and evidence submission

Attempt these without complete worked solutions. Use diagrams, reasoned predictions and only the authorized local/VM resources already provided. Do not run arbitrary network probes or intentionally insecure commands to solve an exercise.

1. Draw a mapping from a different explicitly approved client port to the same server loopback service; label all four `-L` fields.
2. Explain what would happen if the destination field were mistakenly interpreted as the client loopback address.
3. Compare a forwarding listener with an established TCP connection and an SSH channel. Explain which `ss` observations support each, and what cannot be inferred from them.
4. A VM has an occupied local port. Write a safe diagnostic plan that preserves the existing process and chooses a new authorized mapping only if approved.
5. Given a valid host key and a user-authentication failure, identify the next layer to investigate, including what actions must not be taken.
6. A server accepts SSH login but denies forwarding to a destination. Explain how to distinguish policy denial from a missing listener without changing the policy.
7. Given a listener that remains open after an unsuccessful channel request, design an independent verification of the destination and client path.
8. A browser gets a login page through the approved tunnel. Explain what is established and what authentication and application checks remain.
9. A notebook's URL contains a credential in a query string. Write a safe evidence-sharing and secret-handling plan without including the actual secret.
10. Explain why a loopback socket is not a per-user access-control mechanism; identify additional protections for a shared workstation.
11. Draw the relevant namespace boundaries for a server-side container or WSL-based client; identify the information needed before assuming loopback connectivity.
12. Calculate a nominal request time budget for three independently limited requests of six seconds each and explain why the sum does not prove remote termination.
13. For six independent active browser TCP connections multiplexed over one SSH transport, reason about logical channel and connection counts under the simplified topology.
14. Write a teardown checklist that distinguishes the tunnel, demo service, browser and independent remote workload; define an explicit stop condition if ownership becomes uncertain.
15. Design a minimal sanitized incident report for a forwarded private service that returns unexpected JSON despite HTTP 200; include evidence of scope, identity, endpoint, expected and observed fields, status, next safe action and uncertainty.

Evidence for Lab 06 later: create `tunnel-topology.md` and sanitized listener/request results in your own lab evidence workspace (not the curriculum tree). Include date/time and environment, authorization scope, versions, approved host labels, configured listener/destination, expected response, actual statuses, independent checks, peer test or reason pending, negative test, teardown verification and limitations. Separate documented behavior, theoretical math, actual local-model results, actual live VM results and synthetic examples. Redact infrastructure details, account identities, fingerprints where identifying, tokens, paths and raw logs; preserve enough consistent labels to correlate evidence. Do not mark a test passed if the environment lacked the tool or the result was inferred. No generated answer should substitute for your own independent explanation.

## 15. Mastery gate, reference navigation and next lesson

Score independently using five categories, each 0–4 points: topology and internal mechanisms; command/options and endpoint reasoning; authorization and application security; practical positive/negative verification; diagnosis, teardown and evidence integrity. Award 0 for missing, 1 for major gaps, 2 for partial with help, 3 for correct independent demonstration with minor omissions, 4 for complete and independently verified reasoning/evidence. Suggested threshold 16/20, with mandatory safety gates regardless of score: verified host, approved account/destination, explicit loopback-only binding on both ends, known response comparison, no authentication bypass, no unauthorized peer/probe, preservation of unrelated processes, verified shutdown. This lesson's actual live gate requires an authorized tunnel and destination verification; a local model or a diagram earns conceptual/practical-local evidence only. Record unperformed peer or destination tests as pending with reasons; use the official Stage 1 mastery and Lab 06 acceptance policies when supplied. Any exposure or identity failure is a stop condition, not a low score to average away.

Revision map: if unclear about addresses, return to Lesson 01; socket inspection, Lessons 08–10; HTTP and proxy behavior, Lessons 11–16; host trust, Lesson 17; identities and configuration, Lessons 18–20; command boundaries, Lesson 21; troubleshooting, Lesson 27. For manual lookup use `man ssh`, `man ssh_config`, `man sshd_config`, `man ss`, `man curl`, installed Jupyter help and the Jupyter Server operator documentation (security and configuration). These are functional references for actual version-specific operation. Do not run configuration examples from documentation without checking authorization and safety.

Next: `25-ssh-remote-and-dynamic-forwarding-awareness.md`. It compares listening sides and destination selection at conceptual scope. Do not proceed to live remote or dynamic forwarding, public binding, proxy bypass or persistent training workflows as part of this lesson. Complete and record the current mastery outcomes first.
