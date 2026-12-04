# Linux Netcat (`nc`): TCP, UDP and Local Port Testing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC02-Sockets-Ports-and-Connectivity-Testing/`  
**Original lesson number:** 10 · **Scheduled file:** 11/57  
**Status:** Review candidate; refer to the separate review report for outstanding verification.  
**Suggested study time:** 3–5 active hours, including practice and revision (design estimate).

## 1. Purpose, prerequisites and outcomes

A local demonstration service appears to be running. Its process exists, and `ss` shows a TCP listener. But can a client actually establish a connection? Does the service receive bytes? Does it return the intended response? These are different questions. Netcat provides a small, general-purpose transport diagnostic that helps answer the first two and, with a known test protocol, helps investigate the third.

You will use Netcat only to communicate with explicitly authorized, synthetic laboratory endpoints. You are not learning network scanning, remote command shells, proxy deployment or penetration testing. The purpose is to reason from bounded, independently verified evidence rather than to try many ports until something responds.

### 1.1 Prerequisite checkpoint

| Prior curriculum | Reuse here |
|---|---|
| Stage 0 networking and operating systems | Layers, IP, TCP/UDP, processes, descriptors, isolation |
| Linux module 00 | Admission, command documentation, safety, evidence and mastery gates |
| Linux module 01 | Standard streams, pipes, quoting, foreground jobs, exit status, timeout |
| Linux module 02 | Ownership, ordinary-user permissions, process identity and service state |
| Linux module 03 | Exact data comparison, validation and redaction |
| SC01 lessons 01–07 and 29 | Interfaces, loopback, routes, ICMP, NSS and DNS |
| [08 — ss](08-ss-listening-sockets-connections-and-port-inspection.md) | Listener, connection endpoints, address family, state and port filters |
| [09 — lsof](09-lsof-network-sockets-and-process-ownership.md) | Correlating socket, PID and descriptors; safe ownership investigation |

Before active work, explain why a successful ping cannot prove a TCP port is reachable, why a UDP socket may appear as `UNCONN`, and why loopback is relative to a network namespace. If you cannot, revise the corresponding lesson. Practice requires a confirmed safe environment, not merely completion of reading.

### 1.2 What you will be able to do

- Explain Netcat's client/listener model and how standard streams relate to sockets.
- Identify the installed implementation, select compatible options and bound execution.
- Demonstrate an accepted TCP connection and a controlled refusal without contacting unknown services.
- Send and receive a small, known TCP byte sequence and verify its contents.
- Demonstrate UDP communication using an owned echo socket, with independent payload validation.
- Interpret connection failure, timeout, EOF and silent application behavior without overclaiming.
- Bind a temporary listener exclusively to loopback, verify its owner, then close and verify cleanup.
- Select the next appropriate diagnostic layer and preserve privacy-aware evidence.

## 2. What Netcat is and how it works

Netcat is a family of command-line tools, commonly invoked as `nc`. In client mode it can open a TCP connection or exchange UDP datagrams with a specified endpoint. In listener mode, compatible implementations can bind a local socket and accept traffic. It relays bytes between the socket and its standard input/output. Diagnostic messages normally appear on standard error. It does not automatically understand the structure of an HTTP response, authenticate an SSH server, or validate application data.

Think of Netcat as a small adapter between terminal streams and network sockets. It is not a server framework. The receiving application still determines the meaning of any bytes.

```text
              client user space             server user space
              +-------------+              +---------------+
stdin ------> | nc process  |              | owned fixture |
stdout <----- | socket FD   |              | socket FD     |
stderr <----- | diagnostics |              +-------+-------+
              +------+------+
                     |                             |
              =======+====== kernel ===============+=======
                     |       TCP or UDP            |
              127.0.0.1:ephemeral ------> 127.0.0.1:PORT
                       same lab network namespace
```

A file descriptor is an integer handle to an open resource within a process. Netcat uses the operating system's socket API. The kernel handles routing, TCP state, buffering and transport delivery. Netcat copies bytes and observes errors reported by that API. A TCP acknowledgement is a transport event; it is not proof that an application has read or committed the bytes. A UDP send may succeed locally without any recipient receiving it.

### 2.1 Client versus server

A TCP server binds a local address and port, listens, and accepts connections. Each accepted connection has separate endpoints. A client normally receives an ephemeral source port from the kernel. A UDP receiver binds an address and port and receives individual datagrams; no TCP-style listen/accept handshake is required. UDP `connect()` can select a default peer and restrict received datagrams without establishing a reliable connection.

| Operation | TCP | UDP |
|---|---|---|
| Communication unit | Ordered byte stream | Datagram |
| Setup | Connection handshake | No transport handshake |
| Delivery guarantee | Reliable ordered stream while connection works; failures possible | No built-in delivery, ordering or duplicate-suppression guarantee |
| Application framing | Must define message boundaries | Datagram boundaries at socket API; nc standard streams need not preserve them |
| Positive transport evidence | Completed connection | Received datagram, corroborated by sender/receiver evidence |
| End of stream | FIN/EOF or error | No TCP-equivalent FIN/EOF from peer |

A UDP application may implement its own acknowledgement and retry rules. That is an application protocol, not an inherent UDP guarantee. Avoid large datagrams and unbounded retries; the practice payload is seven bytes.

## 3. TCP connection testing

A TCP connect-only diagnostic asks whether the local stack can complete a connection to one particular destination address and port from the current network context. It sends transport traffic, so it is an **active** test even when no application bytes are sent.

```text
Client                                  Owned TCP listener
   | -------- SYN --------------------------> |
   | <------- SYN + ACK ---------------------- |
   | -------- ACK --------------------------> |
   |           Connection established         |
   | -------- application bytes (optional) --> |
   | <------- application response (optional) |
   |           Orderly close or error          |
```

A listener may accept connections in the kernel while the application has not yet called `accept()`. Thus a positive connect-only result does not prove that user-space processing is functional. A service may accept a connection and then remain silent. Another program may occupy the intended port, or a proxy may terminate the connection on behalf of the actual application. Verify the endpoint identity independently.

### 3.1 Single-endpoint syntax (Debian OpenBSD variant)

The general client grammar is `nc [options] destination port`. The following is a conditional example, not an invitation to probe an arbitrary host:

```bash
# TEMPLATE ONLY: PORT is the verified, currently owned TCP fixture port.
# Run only after the admission and ownership checks in section 8.
timeout -k 1s 5s nc -4 -n -z -v -w 2 127.0.0.1 "$PORT"
```

`-4` chooses IPv4, `-n` avoids name resolution, `-z` requests a connection-only test without interactive application data, `-v` provides diagnostic text, `-w 2` specifies an implementation-dependent wait of two seconds, and the outer GNU `timeout` bounds the command separately. The destination is explicit loopback; the quoted port variable must contain exactly one verified numerical port. Never provide ranges or lists.

If you use a shell with `errexit` enabled, collect status using an `if` statement; otherwise the shell might exit before evidence is recorded. For a normal shell, capture `$?` immediately after the command. The pipeline status of a data-producing `printf` and `nc` is not necessarily the status of both; use Bash `pipefail` and capture the pipeline result or inspect `PIPESTATUS` immediately.

### 3.2 Refusal, silence and timeout

| Observation | Possible explanation | What is not proven | Safe next step |
|---|---|---|---|
| Connect succeeds | A TCP endpoint accepted connection establishment | Correct service, authentication, valid response | Inspect owner; use intended application protocol |
| Connection refused | No listening endpoint or explicit rejection | Entire host down; exact firewall policy | Check listener, protocol and bind address on the owned server |
| Connection times out | Missing response, filtering, congestion, route or return-path issue | Specific firewall rule or root cause | Review route and target inventory; consult owner |
| Network unreachable | Local stack reports route/path problem | Remote host failure | Inspect local route, interface and namespace |
| Permission denied | Local policy or socket permission issue | Packet loss | Stop; check authorized policy, do not elevate blindly |
| Connected but no payload | Application may be silent or waiting for input | Transport failure or successful functional health | Check intended protocol and expected response |
| Reset or EOF | Peer closed/reset or an intermediary did so | Exact application error or identity | Correlate with owned service evidence |

Do not reproduce a real timeout by changing a firewall, breaking the primary NIC, or probing random addresses. The fixture demonstrates **application read silence after successful connection**, not a SYN/handshake timeout. Genuine connection-timeout scenarios may be reasoned about from supplied examples or exercised later in a supervised isolated topology.

## 4. Byte transfer, EOF and stream semantics

TCP presents a byte stream, not an array of application messages. A write of eight bytes may arrive through several reads, or several writes may be coalesced. A correct receiver accumulates bytes until the expected framing condition is met. The supplied fixture uses a fixed-length synthetic request and then expects EOF in the client's sending direction before echoing it.

OpenBSD `nc -N` shuts down the sending direction when its standard input reaches EOF, allowing the peer to finish and send a response. EOF does not necessarily close both directions immediately. Without an appropriate end-of-input behavior, the server might wait for additional bytes while the client waits for a response. `-q` is not interchangeable with `-N` across implementations, and a forced quit may lose response data. Prefer a verified implementation and an independent timeout.

```text
Illustrative bytes: lab-tcp followed by LF
hex:                6c 61 62 2d 74 63 70 0a
length:             8 bytes
```

`printf 'lab-tcp\n'` emits eight bytes, whereas `printf 'lab-tcp'` emits seven. `echo` may append a newline or interpret options differently, so prefer `printf` for reproducible tiny fixtures. Do not transmit secrets, passwords, model weights, or arbitrary file contents with Netcat. Ordinary raw TCP and UDP Netcat exchanges provide no inherent encryption or authenticated peer identity.

A successful byte comparison is scoped to the tiny test exchange; it is not proof of complete API correctness, secure file transfer, or application readiness. Lessons 11–16 introduce protocol-aware HTTP and TLS tools; later lessons use SSH-based transfers and independent digests.

## 5. UDP testing and its limitations

UDP does not establish a connection by exchanging SYN and ACK messages. A sender can submit a datagram successfully even if a receiver does not exist. ICMP errors may be returned for a closed port, but may be filtered, delayed, rate-limited, or not delivered in a way the application observes.

```text
Client UDP socket                        Owned echo socket
   | -------- 'lab-udp' datagram ------------> |
   | <------- identical reply datagram ------- |
   |      Verify exact bytes and peer context  |
```

This echo test is an application-level acknowledgement defined specifically by our fixture. A positive result establishes that the fixture observed the expected datagram and a reply reached the client in that run. It cannot establish a sustained loss rate, remote authentication, or correctness of another UDP-based protocol. No reply could mean the service is absent, intentionally silent, filtering occurred, a reply was lost, or the client exited too soon.

Some implementations perform UDP zero-I/O probes using writes or error heuristics. OpenBSD-style `nc -uz` results can be misleading and do not constitute an affirmative UDP service test. We intentionally do not execute zero-I/O UDP probes. We also do not assume that `nc -u` exit zero means a datagram was received.

The fixture uses Debian OpenBSD `nc` with `-W 1` and a bounded wait so it can stop after receiving the one expected small reply. This is not a guarantee that a general byte stream or arbitrary packet sequence is framed correctly. If your implementation lacks `-W`, use its documented behavior in a separately reviewed lab or mark the test pending. Do not remove the time cap or substitute a random endpoint.

## 6. Command reference and implementation compatibility

Inspect the real binary before copying commands. The name `nc` does not identify its implementation, and aliases, symlinks or a minimal container can change behavior. Use local help rather than guessing a flag. Help may return a nonzero status and print to stderr. That alone does not mean a network test failed.

```bash
# Read-only inventory, in the approved lab.
command -v nc
nc -h 2>&1
command -v ss
ss -V
timeout --version
python3 --version
id -u
```

| Option (Debian OpenBSD nc) | Meaning and limits |
|---|---|
| `-4`, `-6` | Select address family; IPv6 needs an enabled IPv6 stack and verified `::1` binding |
| `-n` | Numeric addresses/services; avoids ordinary hostname lookup |
| `-z` | Connection-oriented zero-I/O diagnostic; use only for one TCP endpoint here |
| `-v` | Diagnostic detail, generally stderr; sanitize infrastructure identifiers |
| `-w 2` | Connect/read waiting behavior per variant; not a universal wall-clock limit; ignored in OpenBSD listen mode |
| `-l` | Bind/listen rather than initiate; always explicit loopback address |
| `-d` | Do not consume stdin; useful for a read-only receiving TCP listener |
| `-N` | Shutdown sending side after input EOF in this implementation |
| `-u` | UDP instead of TCP |
| `-W 1` | Receive-count termination in supported OpenBSD nc versions; used only with tiny UDP echo |
| `-q` | Quit delay after stdin EOF in Debian variant; not a substitute for verified response completion |

Do not use persistence options, shell-execution options, forwarding, broadcast, remote listeners, port ranges or unrestricted transfers in this lesson.

| Family | Typical package/name | Compatibility considerations |
|---|---|---|
| Debian OpenBSD | `netcat-openbsd`, `nc` or `nc.openbsd` | This lesson's tested implementation. Explicit address and port in listen mode; `-N` and `-W` supported in tested version. |
| Traditional Netcat | `netcat-traditional`, `nc.traditional` | Older syntax often uses `-l -p PORT`; EOF behavior and available flags differ; do not assume `-N`/`-W`. |
| Nmap Ncat | `ncat` | Separate program; `--wait` and `--idle-timeout` have distinct purposes; send/receive modes differ. Not needed here. |
| BusyBox nc | BusyBox applet | Compile-time options and listen support vary; help is authoritative for that build. |

Do not install another implementation just to reproduce a screenshot. If required, use the stage command installation matrix and an approved disposable guest with trusted repositories; record actual package/version. Native Linux, WSL2, containers and VMs may differ in loopback visibility, available binaries, port forwarding and socket restrictions. WSL localhost sharing or container host networking can broaden local access. A private IP is not a guarantee of isolation. Prefer a disposable VM without public port forwarding or bridging to a real LAN. Do not test a public cloud service in this lesson.

### 6.1 Exit status and bounded execution

For the reviewed Debian implementation, positive TCP connection-only and successful echo examples are expected to return zero; the controlled refusal is expected nonzero. Other failures and variants can differ. A zero status does not guarantee payload equality. GNU `timeout` commonly returns 124 on deadline expiration, 125 on its own error, 126/127 for invocation/not-found errors, and 137 on a forced KILL; otherwise it generally returns the child status. These are wrapper outcomes, not protocol response codes. A child itself could return 124, so context matters. An inner `nc -w` expiration can produce a different status, including zero in a silent connected exchange. Use the wrapper plus response verification and do not interpret the status as root cause.

## 7. Binding and safe listener lifecycle

A server listening on `127.0.0.1` is reachable through IPv4 loopback in its network namespace. A server listening on `::1` is bound to IPv6 loopback. `0.0.0.0` is wildcard IPv4 and `::` is wildcard IPv6; IPv6 wildcard may also cover IPv4 depending on configuration. Do not use wildcard addresses in these exercises. Do not change the namespace, routing table, firewall, service manager or host configuration to make a test pass.

```text
Allowed topology: one disposable isolated Linux guest
    process A / owned listener   <-- loopback only -->   process B / nc client
    no shared-LAN bridge; no public listener; no port forwarding
```

Before starting an `nc` listener, choose one high unprivileged port using approved inventory, verify no listener exists, start with explicit loopback binding, and then independently verify the actual PID and address using `ss`. An available-port observation can become stale; there is a race between checking and binding. Do not contact a port if the new listener fails, if ownership is ambiguous, or if another process bound it. The automated fixture uses a kernel-assigned candidate and checks child ownership before sending bytes. It cannot replace the admission requirement for a private test environment.

For manual awareness only, a verified Debian OpenBSD receive-only listener template is `timeout -k 1s 15s nc -4 -n -l -d 127.0.0.1 "$PORT"`. Run in a dedicated foreground terminal after choosing the approved port. From another terminal verify `ss -H -4 -ltnp "sport = :$PORT"` and compare the actual owned process, not merely the port. A single client may consume the listener, so do not run a zero-I/O probe before a payload demonstration on a one-shot listener. Close the foreground process using Ctrl-C or let the wrapper terminate it; verify the scoped listener is gone. If it is not, inspect only your known child and escalate rather than using global process termination. TCP TIME-WAIT entries may persist after closure; they are not listening services.

## 8. Guided practical laboratory: admission and preparation

### 8.1 Required environment

- One disposable Linux guest or equivalently isolated, explicitly authorized test namespace; ordinary account, no root or elevated network capabilities.
- Reviewed Debian OpenBSD Netcat, `ss`, GNU `timeout`, Python 3 standard library (fixture only). No paid services or external network access required.
- A new private directory, at least a small amount of available storage, and a few seconds of CPU time. No real credentials or datasets.
- No other uncontrolled local clients. Loopback is not authentication; other processes in the namespace could contact a local socket.

Admission checklist: confirm identity and authorization, network namespace and no port forwarding; verify the executable implementations and expected options, including `-N` and `-W`; identify the maximum duration (35 seconds plus one-second forced-stop grace), one client per scenario and fixed small synthetic payload. Stop if any condition is uncertain. Do not bypass restrictions. No external probes, scans or repeated retries.

### 8.2 Setup

In a dedicated Bash shell, inspect your ordinary UID and use a fresh private directory. If the setup fails, stop instead of reusing an existing path.

```bash
# Run only after admission. In a new Bash shell:
if [[ $(id -u) == 0 ]]; then
    printf 'Stop: use an ordinary lab account.\n' >&2
else
    umask 077
    LAB_DIR=$(mktemp -d "$HOME/nc-lab.XXXXXXXX") && cd "$LAB_DIR" && pwd
fi
```

Copy the complete Python fixture in section 9 into a **new** file `nc_lab.py` in that private directory. Do not run it blindly: read the fixed literal destinations, command arguments, size bounds and cleanup behavior first. Python is provided infrastructure, not a prerequisite programming assignment. You are expected to understand the networking workflow, not to implement threads or write Python yet.

## 9. Complete reproducible test fixture

The fixture creates only its own TCP and UDP loopback sockets. It uses kernel-selected ports, fixed payloads, a reserved non-listening socket for refusal, a single silent TCP test and a one-shot Netcat receiver. All subprocesses have time limits, the listener is cleaned up in `finally`, and sockets close through context managers. The script stops if the installed Netcat is not the reviewed Debian OpenBSD family, if running as root, or if ownership evidence cannot be established. Before running, confirm the actual local help and exact supported options; the family guard alone does not establish version equivalence.

```python
import errno
import os
import re
import shutil
import socket
import subprocess
import threading
import time
from contextlib import ExitStack

HOST = '127.0.0.1'
DATA = b'lab-tcp\n'
UDP = b'lab-udp'
NC = shutil.which('nc')
if not NC or not shutil.which('ss'):
    raise SystemExit('PENDING: nc or ss missing')
if os.geteuid() == 0:
    raise SystemExit('STOP: ordinary account required')
help_result = subprocess.run([NC, '-h'], capture_output=True, timeout=3)
help_text = help_result.stdout + help_result.stderr
if b'OpenBSD netcat' not in help_text or b'Debian patchlevel' not in help_text:
    raise SystemExit('PENDING: fixture requires reviewed Debian OpenBSD nc')
print(help_text.splitlines()[0].decode())
assertions = 0

def check(label, condition):
    global assertions
    if not condition:
        raise RuntimeError('FAIL: ' + label)
    assertions += 1
    print('PASS:', label, flush=True)

def inspect(port, udp=False):
    result = subprocess.run(['ss', '-H', '-4', '-l' + ('un' if udp else 'tn') + 'p',
                             f'sport = :{port}'], capture_output=True, text=True, timeout=3)
    if result.returncode != 0:
        raise RuntimeError('ss failed: ' + str(result.returncode))
    return result.stdout

def owned_row(rows, port, pid):
    endpoint = f'{HOST}:{port}'
    return any(endpoint in row.split() and re.search(r'\bpid=' + str(pid) + r',fd=\d+\)', row)
               for row in rows.splitlines())

def run_nc(args, data=b''):
    result = subprocess.run([NC, *args], input=data, capture_output=True, timeout=5)
    print('nc status=', result.returncode, 'stdout=', repr(result.stdout),
          'stderr=', repr(result.stderr), flush=True)
    return result

def exchange(server, args, expected, udp=False):
    # Only this test socket is contacted; reply is fixed and bounded.
    errors = []
    def serve():
        try:
            if udp:
                payload, peer = server.recvfrom(64)
                if peer[0] != HOST or payload != expected:
                    raise RuntimeError('unexpected UDP input')
                server.sendto(payload, peer)
            else:
                with server.accept()[0] as conn:
                    conn.settimeout(2)
                    if conn.getpeername()[0] != HOST:
                        raise RuntimeError('unexpected TCP peer')
                    payload = bytearray()
                    while len(payload) < len(expected):
                        chunk = conn.recv(len(expected) - len(payload))
                        if not chunk:
                            break
                        payload.extend(chunk)
                    if bytes(payload) != expected or conn.recv(1) != b'':
                        raise RuntimeError('unexpected TCP payload or missing EOF')
                    conn.sendall(payload)
        except Exception as exc:
            errors.append(exc)
    thread = threading.Thread(target=serve, daemon=True)
    thread.start()
    try:
        result = run_nc(args, expected)
    finally:
        thread.join(timeout=4)
    check('bounded fixture exchange and no server error', not thread.is_alive() and not errors)
    check('nc exact echoed bytes and exit zero', result.returncode == 0 and result.stdout == expected)

with ExitStack() as stack:
    tcp = stack.enter_context(socket.socket(socket.AF_INET, socket.SOCK_STREAM))
    tcp.settimeout(2)
    tcp.bind((HOST, 0)); tcp.listen(2)
    port = tcp.getsockname()[1]
    print('Owned TCP port:', port)
    row = inspect(port)
    check('owned TCP listener', owned_row(row, port, os.getpid()))
    result = run_nc(['-4','-n','-z','-v','-w','2',HOST,str(port)])
    check('TCP connect-only exit zero', result.returncode == 0)
    with tcp.accept()[0] as conn:
        conn.settimeout(2)
        check('connect-only delivered no application bytes', conn.recv(1) == b'')
    exchange(tcp, ['-4','-n','-N','-w','2',HOST,str(port)], DATA)
    # Keep a bound but non-listening socket to reserve the negative endpoint.
    closed = stack.enter_context(socket.socket(socket.AF_INET, socket.SOCK_STREAM))
    closed.bind((HOST, 0)); closed_port = closed.getsockname()[1]
    check('reserved non-listening port has no listener', not inspect(closed_port).strip())
    result = run_nc(['-4','-n','-z','-v','-w','2',HOST,str(closed_port)])
    check('TCP refusal negative case', result.returncode != 0 and b'refused' in result.stderr.lower())
    udp = stack.enter_context(socket.socket(socket.AF_INET, socket.SOCK_DGRAM))
    udp.settimeout(2); udp.bind((HOST,0)); udp_port = udp.getsockname()[1]
    print('Owned UDP port:', udp_port)
    check('owned UDP socket', owned_row(inspect(udp_port, True), udp_port, os.getpid()))
    exchange(udp, ['-4','-n','-u','-w','2','-W','1',HOST,str(udp_port)], UDP, udp=True)
    # A TCP listener with no application response: connection succeeds, data is absent.
    result = run_nc(['-4','-n','-d','-w','1',HOST,str(port)])
    check('silent application produced no bytes', result.stdout == b'')
    with tcp.accept()[0] as conn:
        conn.settimeout(2)
        check('silent application case did establish TCP', conn.getpeername()[0] == HOST)
check('TCP listener removed', not inspect(port).strip())
check('UDP socket removed', not inspect(udp_port, True).strip())
# nc listener exercise: select candidate, release reservation, verify child ownership
# before contacting it. Only in an isolated lab; race is explicitly handled.
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as candidate:
    candidate.bind((HOST,0)); listen_port = candidate.getsockname()[1]
check('candidate listener absent before launch', not inspect(listen_port).strip())
with subprocess.Popen([NC,'-4','-n','-l','-d',HOST,str(listen_port)],
                      stdin=subprocess.DEVNULL, stdout=subprocess.PIPE,
                      stderr=subprocess.PIPE) as listener:
    try:
        deadline = time.monotonic() + 2
        owned = False
        while time.monotonic() < deadline and listener.poll() is None:
            row = inspect(listen_port)
            if row.strip():
                owned = owned_row(row, listen_port, listener.pid)
                break
            time.sleep(0.05)
        check('nc listener PID and loopback binding', owned)
        result = run_nc(['-4','-n','-N','-w','2',HOST,str(listen_port)], DATA)
        out, err = listener.communicate(timeout=3)
        print('listener status=', listener.returncode, 'received=', repr(out), 'stderr=', repr(err))
        check('nc listener received exact bytes', listener.returncode == 0 and out == DATA and result.returncode == 0)
    finally:
        if listener.poll() is None:
            listener.terminate()
            try:
                listener.communicate(timeout=1)
            except subprocess.TimeoutExpired:
                listener.kill(); listener.communicate(timeout=1)
check('nc listener removed', not inspect(listen_port).strip())
print('TOTAL PASSED:', assertions)
```

### 9.1 Execution and evidence

```bash
# Run from the new private lab directory, after checking nc_lab.py.
timeout -k 1s 35s python3 -I nc_lab.py
rc=$?
printf 'Fixture status=%s\n' "$rc"
```

If using `errexit`, execute the test in an `if` condition and record the result in the corresponding branch. The script reports six client invocations and one listener invocation (plus help and scoped inspections). A zero status with the expected assertion summary means these bounded tests passed; inspect each result instead of relying on status alone. If a command is missing, the family differs, socket creation is denied, or the ownership check fails, stop and mark the practical test pending or blocked. Do not retry blindly or elevate privileges.

The test's `ss` queries use `-H` to suppress the header, `-4` for the family, `-ltnp` for TCP listeners or `-lunp` for UDP receiving sockets, and a single source-port filter. The program checks the exact endpoint and PID/descriptor pair in the same row. It uses no arbitrary input in shell commands. Python's `subprocess` uses argument lists, not a command shell. An empty successful filtered `ss` result is an observation at that moment, not proof that no process can ever bind the port.

### 9.2 Expected outputs (illustrative)

Port numbers differ every run. The following excerpts are expected patterns, not your execution evidence:

```text
OpenBSD netcat (Debian patchlevel ...)
Owned TCP port: <assigned-port>
PASS: owned TCP listener
nc status= 0 stdout= b'' stderr= b'Connection ... succeeded!\n'
PASS: TCP connect-only exit zero
PASS: connect-only delivered no application bytes
nc status= 0 stdout= b'lab-tcp\n' stderr= b''
PASS: nc exact echoed bytes and exit zero
...
PASS: TCP refusal negative case
...
PASS: UDP socket removed
PASS: nc listener removed
TOTAL PASSED: 18
```

The six client calls are: connect-only, TCP echo, refusal, UDP echo, silent application and Netcat listener payload. The 18 assertions include server completion, byte equality, ownership and cleanup. The code uses `RuntimeError` rather than relying on Python `assert` statements that optimization can remove. A failed check stops the fixture and must not be counted as a pass. Timeouts are safeguards, not exact runtime guarantees under arbitrary operating-system failure.

## 10. Guided activities and interpretation

Complete each prediction before running the fixture, then compare the actual observation. One complete fixture execution covers these activities; do not run it repeatedly to generate a large sample.

### Activity 1 — Inventory and admission

Use section 6 and 8. Record implementation, version, UID and the authorized loopback topology. Explain why an installed `nc` binary does not establish permission to contact every destination. Expected: compatible tools and an admitted environment, otherwise stop.

### Activity 2 — TCP connect-only

Locate the first client invocation in the fixture. Predict that `-z` succeeds when the owned TCP listener is ready. Verify the success message and return code, then read the server's independent check that it accepted a connection and received EOF with no application bytes. The independent check matters: it distinguishes a real connection to this fixture from a printed success message. Explain why the application may not be healthy.

### Activity 3 — TCP exact echo

Predict the request length (eight bytes), identify `-N`, and follow the receive loop and exact comparison. The fixture returns the same known payload only after validating the request and EOF. Expected: exit zero and exact `b'lab-tcp\n'`. If output is shorter, longer, or different, the exchange fails even if `nc` returns zero. No assumption that one TCP read equals one send.

### Activity 4 — Controlled refusal

The fixture reserves a TCP port with a bound socket that has not entered LISTEN, then inspects the port. It contacts only that reserved endpoint. Predict a refusal in the reviewed environment. Verify the nonzero status and diagnostic message. A different outcome requires investigation, not a claim that the firewall dropped traffic. Bound but non-listening is not the same as a port actively accepting TCP connections.

### Activity 5 — UDP echo

Predict a seven-byte reply. Follow the fixture's `recvfrom`, exact data check, and echo to the recorded peer. Client output must exactly match `b'lab-udp'`; exit status alone is insufficient. Explain why the small response does not measure sustained UDP reliability. A missing response cannot distinguish every possible failure.

### Activity 6 — Silent TCP application

The original server listener remains active, but the fixture intentionally does not serve data during the short client call. The client uses `-d -w 1`. Predict successful TCP connection with no application response before the tool stops. Verify empty stdout and the server's later accept. Depending on implementation, the return code may be zero even after a read timeout. This is not a simulated SYN timeout; do not relabel it as a route or firewall failure.

### Activity 7 — Owned Netcat listener

The fixture chooses a candidate port, releases the reservation, verifies no listener, starts a one-shot `nc -l` receiver, and confirms its exact PID and loopback endpoint before sending. Explain the remaining bind race and why ownership checks are needed. The known client sends exactly eight bytes; server stdout must contain those bytes and both commands must exit successfully. Do not use a connect-only test before a one-shot receive demonstration. The receiver is not a shell or arbitrary command runner.

### Activity 8 — Cleanup and evidence

Verify the owned TCP and UDP receiving sockets no longer appear in the scoped output after closure. Verify that the Netcat child has exited. Preserve a sanitized short evidence record only. If interrupted by the outer timeout, inspect the specifically owned endpoints and child state; do not use `killall`, `pkill nc`, `ss -K`, or stop unrelated services. If cleanup cannot be established, stop and ask the lab owner. Delete only the private test directory's known synthetic files when no longer needed, following the upstream filesystem safety policy.

## 11. Worked reasoning and calculations

These are theoretical examples, not measured network throughput.

### Example A — Payload sizes

`lab-tcp` has seven ASCII characters. Adding LF produces eight bytes (64 bits). `lab-udp` has seven bytes (56 bits). For a single IPv4 UDP datagram with a 20-byte IPv4 header (no options) and 8-byte UDP header, the seven-byte payload requires 35 IP-layer bytes. With a 40-byte IPv6 base header and no extension headers it requires 55 bytes. Link headers and other overhead are excluded. TCP is a stream, so do not predict a fixed number of segments solely from a `printf` length.

### Example B — Matching response bytes

If an expected eight-byte TCP response contains LF but only seven bytes arrive, the missing one byte is 12.5% of expected payload length. This is a **payload completeness calculation**, not network packet loss. TCP may retransmit and may expose an incomplete application stream if the connection fails; the actual failure mechanism needs evidence.

### Example C — Time budgets

For an outer five-second GNU timeout with a one-second kill-after grace, the intended termination schedule is TERM at approximately five seconds and KILL approximately one second later if needed. The nominal forced-stop point is six seconds, not a guarantee of exact scheduler timing. Two separately authorized sequential five-second probes could use about ten seconds before grace, not counting setup. This is a budget, not a measured RTT or API latency. Never extend the budget just to obtain a positive result.

### Example D — Distinguishing evidence layers

An owned synthetic listener accepts one TCP connection, sends no data, and the client returns zero. Transport: one accepted connection. Application: zero response bytes; expected eight, so response validation fails. Root cause: not established by these facts alone (in our intentionally silent fixture, the scenario design explains silence). In real operations compare service logs and the protocol contract before claiming the cause.

## 12. Troubleshooting decision workflow

```text
Authorized exact host / address family / protocol / port?
  no -> stop; establish inventory and permission
  yes -> name resolution if needed (SC01; numeric loopback here)
       -> local route / interface (SC01; read-only)
       -> owned listener or UDP receiving socket (ss / lsof)
       -> one bounded transport test (nc)
           TCP success -> independently verify application response
           refusal -> inspect binding, ownership, service state
           timeout -> check route/return-path/policy evidence, escalate
           UDP no reply -> verify receiver and protocol; do not infer closed port
       -> confirm expected bytes / protocol contract
       -> record actual evidence, unknowns, cleanup
```

| Common mistake | Correct reasoning |
|---|---|
| A successful ping proves the service is up | ICMP and TCP/UDP test different mechanisms |
| Listening on all interfaces is harmless | Wildcard binding increases exposure; actual reachability also depends on firewall, NAT and routing |
| Localhost refers to the remote server | Loopback refers to the current namespace |
| `nc -z` is passive | It initiates transport traffic |
| UDP zero-I/O success proves reachability | Require an expected application reply or corroborating receiver evidence |
| Every nonzero status means closed port | Inspect stderr, wrapper status and context |
| All `nc` flags are universal | Verify exact implementation and local help |
| A port number identifies a service | Verify process and protocol; any permitted program could bind that port |
| A one-shot server remains available after a probe | It may consume the connection and exit |
| Killing a process is the first response to a conflict | Inspect owner, purpose, impact and authorization first |
| Plain Netcat is a secure file-transfer mechanism | Use authenticated, encrypted protocols and integrity checks later |
| A timeout proves packet loss | Distinguish connection, application, wrapper and local policy outcomes |

Use layered observations, write at least one alternative hypothesis, and select the smallest permitted next check that could distinguish them. Stop when authorization or recovery conditions are missing.

## 13. Engineering applications and trade-offs

In backend and AI engineering, a model-serving process can listen locally while its model is loading; TCP success does not prove inference readiness. In data engineering a connector might establish TCP but fail authentication or schema negotiation. In DevOps, a service in a container may bind its own loopback rather than an address reachable from another namespace. In platform engineering, a proxy may accept the client connection before a backend is available. In all of these cases, start with endpoint identity, transport evidence, and a protocol-aware functional check.

Netcat's simplicity makes it useful for small diagnostics without requiring an SDK or a production service. Its limitations are equally important: generic raw bytes, no universal authentication or encryption, variant-specific semantics, and a risk of unintentional exposure or side effects. A protocol-aware tool is usually the next step: curl for HTTP (next lesson), OpenSSL for controlled TLS inspection, and SSH for authenticated remote access. Do not infer application-level correctness from a port check. Do not turn a diagnostic into an availability monitor, benchmark or security scanner; those require different authorization, resource limits and acceptance criteria.

## 14. Independent exercises (no solutions supplied)

Attempt these independently after the guided activities. Use paper scenarios when tools or an isolated environment are unavailable. For a practical variant, use only the owned fixture under the same constraints; do not probe a newly chosen unknown address or change system networking.

| ID | Task | Evidence required |
|---|---|---|
| I01 | Draw the client stdin/socket/server/stdout flow. | Label kernel boundary and two endpoints. |
| I02 | Explain why TCP connect-only is an active operation. | Distinguish handshake from payload. |
| I03 | Inspect your Netcat implementation and identify three incompatible-option risks. | Version/help excerpt, no sensitive output. |
| I04 | Predict a one-shot listener's behavior after a zero-I/O probe. | Explain the lifecycle. |
| I05 | Construct a bounded TCP connect-only command for the owned fixture. | Exact scope, timeout, status and interpretation. |
| I06 | Interpret a refusal and propose two possible causes. | One scoped next diagnostic. |
| I07 | Interpret a connected service that returns no data. | Transport vs application conclusion. |
| I08 | Explain how an EOF-sensitive server might stall. | Trace half-close and response. |
| I09 | Predict a UDP send to a silent receiver. | Explain why status is insufficient. |
| I10 | Independently verify a changed synthetic echo string, no larger than 16 ASCII bytes. | Predict length; adapt fixed fixture values under supervision, compare exact bytes. |
| I11 | Calculate IP-layer bytes for a 12-byte UDP payload over IPv4 and IPv6 with base headers only. | Show arithmetic and exclusions. |
| I12 | Interpret an outer timeout result versus a refused connection. | Identify wrapper and child evidence. |
| I13 | Design a loopback-only listener ownership and cleanup checklist. | Verify PID and absence of listener, not just command status. |
| I14 | Explain why a container's local listener may not be reachable from its host. | Namespace diagram, no actual mutation. |
| I15 | Design a layered diagnostic for a synthetic AI service that accepts TCP but returns invalid application data. | Next protocol check, scope, uncertainty and escalation. |

If I10 is attempted, retain all fixture limits, revise the expected byte string and its length together, and have the lab owner approve the changed fixture before execution. Do not substitute arbitrary remote services or increase test traffic. No complete answer key is provided before independent attempts.

## 15. Evidence, mastery and next lesson

### 15.1 Evidence template

| Field | Learner record |
|---|---|
| UTC time, authorized environment and scope | |
| OS/kernel, nc implementation, ss and timeout versions | |
| Ordinary UID and network namespace confirmation | |
| Exact command/arguments, redacted | |
| Expected status and payload | |
| Actual status, relevant stdout/stderr | |
| Independent server or socket evidence | |
| Interpretation and competing hypotheses | |
| Limits and unresolved checks | |
| Cleanup status | |

Record observations separately from illustrative output. A blocked command or unavailable tool remains pending; a paper explanation cannot pass a live test. Do not share raw logs containing identifiers, real addresses, secrets, or unrelated process data. Follow the stage evidence requirements.

### 15.2 Mastery gate

Before advancing, independently explain TCP vs UDP, identify the local implementation, demonstrate one owned positive TCP connect and one reserved closed-port refusal, verify a tiny TCP payload and an expected UDP reply, interpret a silent application without treating it as a connection failure, and demonstrate listener cleanup. Correctly identify why a TCP port check cannot certify JSON correctness. Show one new reasoning scenario and the associated safe next diagnostic. No unsafe execution, broad scanning, credential use, or unapproved service exposure is acceptable. If a capability is unavailable, document the blocker and arrange the authorized practical replay when available; do not mark mastery based on guided reading alone.

### 15.3 Downstream handoff

This closes SC02's transport-diagnostic sequence. Reuse the socket inventory from Lesson 08, ownership workflow from Lesson 09 and bounded transport checks here in Lab 02 (`../Labs/02-localhost-port-and-http-endpoint-testing.md`). Lab 02 also requires the next lesson's HTTP knowledge, so complete its HTTP phase only after that prerequisite. The next scheduled lesson is [11 — curl, HTTP methods, headers and response codes](../SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md). It adds application-protocol meaning without assuming that a reachable port is a healthy service.
