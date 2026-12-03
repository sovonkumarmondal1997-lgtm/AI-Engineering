# 06 — Network Request and Security Boundary Trace

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`

## 1. Purpose and learning outcomes

A program can execute successfully while failing to obtain the information it needs from another program. A network connection can succeed while an application refuses a request. A website can use encrypted communication while denying a particular user's access. These are different engineering outcomes, and distinguishing them is essential to diagnosing software and AI systems safely.

This lesson integrates the network and security fundamentals from earlier modules with the system model, process lifecycle, file integrity and evidence practices developed in the first five capstone components. You will investigate an intentionally small local client/server system, not administer a production network or build a web application. The server is a supplied standard-library program. No independent Python programming is required.

After completing the lesson, you should be able to:

- Explain the relationships among applications, processes, sockets, IP addresses, routes, ports, TCP, DNS, HTTP and TLS.
- Trace an ordinary HTTPS request over TCP conceptually and distinguish it from a local plaintext HTTP request and from HTTP/3.
- Identify where operating system, network, transport security and application access boundaries apply.
- Safely start a local demonstration server, request a known synthetic file, request a missing resource and stop the server you started.
- Compare HTTP response status, client exit status, response content, and server-side lifecycle evidence.
- Distinguish a name-resolution error, connection failure, timeout, certificate-verification failure and application response without claiming more than the evidence supports.
- Explain authentication, authorization, confidentiality, integrity, least privilege and the limits of a loopback binding.
- Document an investigation with actual observations, supplied examples, predictions, limitations and evidence IDs kept separate.

Reading this lesson or reproducing its illustrative outputs does not establish practical mastery. Actual execution is needed for the local service and cleanup competencies. A conceptual alternative can establish reasoning only.

## 2. Prerequisite review and cross-module integration

| Upstream module | Focused revision | Application here |
|---|---|---|
| `08-Operating-Systems-and-Process-Management/` | Process, PID, lifetime, user/kernel boundary, socket awareness | Identify the running server and its OS-managed communication endpoint |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Working directory, quoting, stdout/stderr, native exit status | Run commands individually and preserve the right result |
| `12-Programs-Languages-and-Runtime-Foundations/` | Program versus process, interpreter, library, runtime | Understand the Python module started by the interpreter |
| `13-Computer-Networks-and-Internet-Fundamentals/` | IP, ports, DNS, routes, TCP, HTTP, TLS, latency | Trace requests and classify communication failures |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, CIA, authentication, authorization, data protection | Set safe boundaries and reject unsupported security workarounds |
| `18-Developer-Workstation-and-Programming-Readiness/` | Trusted interpreter and shell, approved software, local workspace | Select a working Python executable without changing system settings |

Supporting integration: Module 10 explains paths and file contents; Module 15 explains host/guest and container scope; Module 17 explains baselines and hypothesis-driven diagnosis. Capstone component 01 established the investigation charter and evidence policy, component 02 documented the environment, component 04 connected the application to hardware and the kernel, and component 05 established file integrity, process lifecycle and exit status. Reuse those records rather than repeat all their investigations.

### 2.1 Prerequisite self-check

Before live work, answer these in your own words:

1. How does a file differ from the process that serves it?
2. What is the difference between an IP address and a TCP port?
3. Why can an application return incorrect output with exit status zero?
4. What does a shell's working directory determine when a program reads a relative path?
5. How do authentication and authorization differ?
6. Is a VM's loopback address the physical host's loopback address?
7. Which approved Python executable and terminal will you use? How do you know they belong to the same environment?

If an answer is missing or incorrect, revisit the corresponding upstream module or component 05. Do not proceed with live execution if you cannot identify the authorized workspace, interpreter, scope or stopping procedure. The practice does not require completing component 09 prematurely; use the verified interpreter from Module 18 and leave formal workspace reconstruction to component 09.

## 3. Client/server communication fundamentals

### 3.1 What is a network request?

A client is a program that initiates communication to obtain a service or resource. A server is a program that receives requests and provides responses. These are roles, not necessarily two physical computers. Your browser and a local development server may run on the same laptop; in a larger system, a frontend can be a server to a user and a client to a backend.

A request is an application-level message expressing an operation. For example, an HTTP GET asks for a representation of a resource. The receiving program may return that representation, an error explanation, or no usable response if processing fails. The network carries data between endpoints; it does not decide what application behavior is correct.

### 3.2 Components and responsibilities

| Component | Responsibility | Example in this lesson |
|---|---|---|
| Client application | Constructs request and evaluates response | curl command-line client |
| Client process | Executes the client program under OS control | A short-lived curl process |
| Socket | OS-exposed communication endpoint | TCP socket opened by client or server |
| IP address | Identifies a network-layer endpoint in a routing context | `127.0.0.1` (IPv4 loopback) |
| Port | Helps distinguish transport endpoints for a protocol and address | TCP destination port `8765` |
| Operating system | Manages sockets, scheduling, networking and file access | Local kernel and TCP/IP stack |
| Listener | Server socket waiting for incoming connections | Python demonstration server |
| Server process | Accepts connections and interprets HTTP requests | Python running `http.server` |
| Resource | Application-defined target of a request | `/sample.txt` |
| Response | Application result, headers and optional content | HTTP 200 and synthetic bytes |

A socket is not the same as a port. Multiple connections can use one server listening port: the operating system distinguishes established TCP connections by their local and remote addresses and ports (within the relevant network context). A port number alone is not a global identifier or a guarantee about the application running there. TCP and UDP have distinct port namespaces.

### 3.3 URL anatomy

Use the following local URL only after starting your own approved fixture:

```text
http://127.0.0.1:8765/sample.txt
  |        |       |      |
 scheme  address  port  resource path
```

- `http` selects plaintext HTTP, not HTTPS.
- `127.0.0.1` selects an IPv4 loopback destination. No DNS lookup is required to turn this numeric address into an IP address.
- `8765` selects the TCP listening port in this demonstration.
- `/sample.txt` is a URL path interpreted by the HTTP server; it is not automatically an absolute OS filesystem path. The supplied server maps it under its serving directory.

A typical HTTPS URL without an explicit port uses 443 by default; HTTP typically uses 80. Those defaults do not guarantee that a service exists there. This exercise intentionally uses an unprivileged high port and explicit loopback address. It does not require a firewall exception.

### 3.4 Protocol layering

```text
Application:  HTTP request/response           What operation and result?
Security:     TLS (for HTTPS)                Is transport protected and peer trusted?
Transport:    TCP (this HTTP example)        Can bytes flow reliably in order?
Network:      IP / routing                  Which endpoint and route?
Link:         local interface / link         How is traffic carried on this link?
```

This is a simplified logical model, not a diagram of physical hardware. TLS is absent from the localhost HTTP exercise. For a remote request, data may traverse a network adapter, access point, routers or an authorized proxy. For loopback, the OS delivers the traffic locally; it need not transmit frames through a physical network adapter. The IP and TCP layers still matter.

TCP provides an ordered byte stream, retransmitting lost data when possible and reporting failure when communication cannot be maintained. It does not provide HTTP message semantics or encryption. HTTP defines the operation, status and representation independently of the transport implementation. HTTP/3 uses QUIC over UDP, with TLS 1.3 integrated into QUIC, so do not treat the TCP model as universal.

## 4. Trace an ordinary remote HTTPS request

The following is a conceptual trace, not a required Internet activity. Assume a fresh direct HTTPS connection over TCP, no proxy, no cache hit that satisfies the entire request, and an ordinary certificate-based server authentication flow.

```text
Client application
  | 1. Parse URL: hostname, HTTPS, path, port
  v
Name resolution (local cache / resolver / DNS as needed)
  | 2. Candidate IPv4 or IPv6 destination addresses
  v
OS networking stack
  | 3. Select route and establish TCP connection
  v
Remote endpoint
  | 4. TLS handshake: establish keys and verify peer identity
  v
Protected HTTP request ---> server application / authorization / dependencies
  ^                            |
  | 5. Protected response      | resource lookup / processing
  +----------------------------+
  | 6. Client evaluates status, content and application requirements
```

### 4.1 Name resolution

Humans often use hostnames rather than IP addresses. A resolver obtains information associated with a name, including possible address records. The system may already have an answer in a cache or local configuration. Otherwise a resolver may query DNS infrastructure. A recursive resolver may consult authoritative servers through the DNS hierarchy. An A record represents an IPv4 address; an AAAA record represents an IPv6 address. A name may have multiple addresses or aliases. DNS does not establish that a particular HTTP path exists or that a remote service is healthy.

The local exercise avoids this dependency by using the numeric loopback address. `localhost` often resolves locally and may select IPv6 `::1`; it is not interchangeable with the explicitly IPv4-only listener unless the address family matches. A DNS failure is not evidence of a failed TLS handshake because the client may never have reached the TLS step.

### 4.2 Routing and connection establishment

The operating system selects an appropriate route and source address. TCP connection establishment normally exchanges SYN, SYN-ACK and ACK messages; these synchronize the connection endpoints before ordinary data exchange. This describes a conceptual fresh TCP connection, not a packet capture. A connection can fail because the listener is absent, the destination is wrong, a policy blocks traffic, or another problem exists. An error message alone may not identify the cause.

Once connected, data is exchanged through sockets. HTTP parsing happens at the application layer. A successful TCP connection does not prove the server is an HTTP service, or that an HTTP resource exists.

### 4.3 TLS and certificate verification

TLS protects data in transit between its endpoints against eavesdropping and undetected modification when properly configured and authenticated. In typical HTTPS, the client checks that the server certificate is trusted, valid for the intended identity and otherwise acceptable under its trust policy. Handshake key establishment enables protected application data. Client authentication by certificate is possible but is not required in ordinary public browsing; application authentication can happen separately.

A certificate failure may arise from a hostname mismatch, an expired or not-yet-valid certificate, a missing trusted issuer or an incorrect clock. The error is a reason to stop and investigate, not to disable verification. Even valid HTTPS does not guarantee that a website is safe, its content accurate, or the current user authorized. A reverse proxy may terminate TLS, so end-to-end protection of each subsequent hop must be considered independently.

### 4.4 Application processing and response

After the transport and security prerequisites are met, a client can send an HTTP request. The server may route it to a handler, consult access policy, read data and generate a response. The client then checks the application result. Existing connections, caches, redirects, proxies and load balancers can alter the sequence. Do not assume one URL always implies one DNS lookup, one fresh connection or one particular server process.

## 5. Local network architecture and security boundaries

### 5.1 Loopback request trace

```text
                  Authorized lab environment (one OS/network context)
+--------------------------------------------------------------------+
| Terminal B / curl process                                          |
|   GET /sample.txt                                                  |
|          | socket calls                                            |
|          v                                                         |
| OS kernel: local TCP/IP stack and IPv4 loopback                     |
|          | destination 127.0.0.1:8765                              |
|          v                                                         |
| Terminal A / Python HTTP server (listener)                         |
|          | application path mapping and file-read request           |
|          v                                                         |
| OS filesystem access -> dedicated synthetic serving directory      |
|                         sample.txt only                            |
|          |                                                         |
|          +---- response status, headers, body via TCP -> curl      |
+--------------------------------------------------------------------+
 No intended route to another machine; no TLS; no real credentials.
```

The server binds a listening socket to `127.0.0.1:8765`. The client uses an OS-selected local source port for its connection. The listener accepts a connection, a handler interprets the request, and the OS enforces file permissions while the handler reads the file. A cached file read need not produce physical disk I/O (see component 04). The response may be split across multiple TCP segments; a single application request is not necessarily one packet.

Binding to loopback restricts the ordinary direct network reachability of this listener to the local networking context. It does not authenticate local users or other processes, and forwarding or proxy arrangements can change reachability. Never expose the listener via tunneling, port forwarding, public bind addresses or an Internet-accessible development environment. Do not serve private files merely because the address is local.

### 5.2 Host, guest and container scope

If Terminal A is inside a VM or container and Terminal B is on the host, `127.0.0.1` may refer to different network stacks. WSL networking and forwarding behavior depend on configuration. To avoid ambiguity, run both terminals in the same authorized environment and record that scope. Do not modify networking settings to make the exercise work across boundaries. A test that succeeds inside a guest does not prove host or public connectivity.

### 5.3 Distinguishing security controls

| Concept | Question answered | Example and limitation |
|---|---|---|
| Authentication | Who is the communicating party? | TLS server identity check or application login; a username alone is not proof |
| Authorization | What is the identified party allowed to do? | A service permits reading one resource but refuses another |
| Confidentiality | Can unauthorized parties read protected content? | Proper TLS protects transit content, not all endpoint storage |
| Integrity | Can unauthorized modification be detected or prevented? | TLS record protection or file hash against a trusted baseline; different scopes |
| Availability | Is the required service accessible when needed? | A listener and valid response support availability at that moment only |
| Least privilege | What minimum rights and exposure are necessary? | Ordinary account, high port, loopback, synthetic directory |
| Firewall / network policy | Which communication flows are permitted? | A network boundary can restrict reachability; does not replace resource authorization |
| OS file permissions | Which process can read or modify a file? | Server inherits its process access; it should not serve sensitive files |

The Python fixture is intentionally a basic teaching server. It has no exercise-specific authentication or access-control policy and is not production software. It may serve directory listings and follow symbolic links. Use a new directory with only a synthetic regular file, no symlinks or junctions, and no sensitive data. A 200 response from that fixture is not proof of authentication or a production security control.

## 6. HTTP messages and failure interpretation

### 6.1 Conceptual HTTP/1.x message structure

The following examples are illustrative abbreviated messages, not captured traffic. Actual header values and protocol versions can differ.

```http
GET /sample.txt HTTP/1.1
Host: 127.0.0.1:8765

```

```http
HTTP/1.0 200 OK
Content-Type: text/plain
Content-Length: 3

abc
```

The blank line separates headers from message content. The example file contains exactly three ASCII bytes with no trailing newline; Markdown display formatting is not evidence of an extra byte. The client can send HTTP/1.1 while the Python server responds using HTTP/1.0 by default in supported versions. HTTP/2 and HTTP/3 have different wire framing; the status semantics remain relevant.

GET requests a representation and is defined as a safe method in HTTP semantics, meaning the client does not request a state-changing operation. Servers may still log requests and consume resources. Only request the explicitly authorized synthetic paths.

### 6.2 Meaning of response status codes

| Code | General interpretation | Important limitation |
|---|---|---|
| 200 | Request succeeded according to HTTP semantics | Body may still fail the expected-content check |
| 204 | Successful request with no response content | Not a missing or failed transfer solely because the body is empty |
| 301 / 302 | Redirection | Verify the intended destination; do not automatically follow unknown links in this lab |
| 400 | Request cannot be processed as sent | Examine request syntax/context |
| 401 | Valid authentication credentials are required for the target resource | Do not guess credentials or expose tokens |
| 403 | Server understood but refuses the request | Insufficient privileges are one possibility, not a universal explanation |
| 404 | No current representation found or server unwilling to disclose one | A server may conceal a forbidden resource; a 404 is still an HTTP response |
| 429 | Too many requests under applicable rate policy | Do not bypass limits; stop or follow authorized service guidance |
| 500 | Server encountered an unexpected condition | Does not reveal the actual root cause |
| 503 | Service is unable to handle the request at present | May be temporary or due to maintenance; investigate with authorized evidence |

Only 200 and 404 are intentionally generated in the guided fixture. Other statuses are for conceptual interpretation; do not deliberately provoke them on real services.

### 6.3 curl exit codes are not HTTP status codes

A native process reports an exit status to its caller. An HTTP server reports a status in its response. They answer different questions. A correctly delivered 404 response can lead curl to return zero by default because the transfer itself succeeded. curl's optional `--fail` changes its handling of HTTP error responses (typically exit 22 for statuses 400 and above); it does not change the server's status.

| Typical curl exit | Meaning | HTTP response necessarily available? |
|---|---|---|
| 0 | Transfer completed without an error recognized by curl under its options | Depends on protocol and response; for our 200/404 cases, yes |
| 6 | Could not resolve host | No target HTTP response for that failed attempt |
| 7 | Could not connect | No HTTP response from that failed connection |
| 22 | HTTP error handled by `--fail` or related option | HTTP error was recognized; output may be suppressed |
| 28 | Operation timed out | Could have received partial data; examine actual output |
| 60 | Peer certificate verification failed | No ordinary authenticated HTTP response on that failed TLS connection |

These are selected curl-specific codes, not general OS error numbers. Other client programs can use different conventions. A refusal after shutdown often yields code 7, but code 7 alone is not proof of refusal: read the actual diagnostic. Capture the status immediately after each native command: `echo $?` in a Unix-like shell or `$LASTEXITCODE` in PowerShell. The latter is not the Boolean `$?`.

### 6.4 A three-part acceptance check

For the successful fixture request, require all of the following:

1. The response is from your own running fixture, with status 200.
2. The returned content matches the known synthetic file.
3. curl completed with the expected transfer status and the associated server log supports the request.

A 200 with wrong content fails the objective. A 404 with exit zero succeeds as the deliberately expected negative test, but it does not retrieve the requested file. A post-shutdown failure is expected only after independently verifying the service was stopped. Do not count a connection failure at initial startup as successful cleanup.

## 7. Mathematical reasoning: latency, throughput and error rate

Do not benchmark the workstation or generate load for this lesson. The following values are supplied synthetic examples (SUP) and arithmetic (CALC), not actual network measurements. Use them to reinforce Module 13 and Module 17 concepts.

### 7.1 Latency versus throughput

Latency measures elapsed time for a specified operation. Throughput measures completed work per unit time. Payload goodput measures useful payload delivered per unit time, excluding protocol overhead. A nominal link speed is not necessarily observed payload goodput.

Suppose a small remote file transfer delivers 15 MB of payload in 0.75 s. Use decimal MB, where 1 MB = 1,000,000 bytes.

```text
payload goodput = payload size / elapsed time
                = 15 MB / 0.75 s
                = 20 MB/s
                = 160 Mbit/s (8 bits per byte)
```

This average describes the supplied interval only. It does not prove a physical link's maximum bandwidth, nor the latency of a separate request. Headers, retransmission, processing, storage, contention and setup may affect observed results.

### 7.2 Simplified serial latency budget

Assume a fresh request with non-overlapping measured phases, for teaching purposes only:

| Phase | Supplied duration |
|---|---:|
| Name resolution | 20 ms |
| TCP connection | 30 ms |
| TLS establishment | 40 ms |
| Application request through response completion (after TLS) | 110 ms |

Total = 20 + 30 + 40 + 110 = 200 ms = 0.2 s. The last phase includes network travel and server work; it is not exclusively server compute time. Real phases may overlap, be skipped due to reuse, or be measured with cumulative timestamps rather than exclusive durations. Do not sum cumulative times. With strictly serial, identical requests and no other overhead, a theoretical rate would be 1 / 0.2 = 5 requests/s. That is not the maximum throughput of a concurrent service.

### 7.3 Error rate and denominators

Suppose a supplied batch of 50 intended successful GET requests has 47 correct responses, two 404 responses and one timeout. Define a functional success as the expected status and content delivered within the stated time budget.

```text
failed objectives = 2 + 1 = 3
functional error rate = 3 / 50 × 100 = 6%
functional success rate = 47 / 50 × 100 = 94%
```

A 404 can be a deliberate success in a negative test, so define the workload and expected behavior before calculating error rate. The three planned cases in this lab are not a reliability sample and must not be used to claim 33% or 67% service failure rate. A zero exit from a client is not a substitute for the functional success definition.

## 8. Guided practical investigation — authorized localhost fixture

### 8.1 Objectives, resources and constraints

Use two terminals in the same authorized local environment, an existing trusted Python 3 installation supporting `http.server --bind`, and the native curl executable. A private text editor and an existing file manager are sufficient for file creation. No package installation, root/administrator rights, cloud service, GPU, real endpoint, traffic capture or networking configuration changes are needed. If the tools or permission are missing, stop and use Section 10.

Plan for a short supervised session. Start one server only, issue one request per case, and stop it immediately after the checks. Each client request has a three-second maximum transfer time. Do not leave the server unattended. Stop if a firewall prompt appears, the machine is managed without permission, the server binds unexpectedly, the directory is incorrect, a tool reports errors, or an unrelated service is already using the port. Do not approve new exposure or weaken security controls.

### 8.2 Prepare a fresh serving directory

1. Review the charter in component 01 and update its scope to include local communication only. Confirm that you own or have explicit permission to use the lab environment.
2. In the private workspace, create a new unique subdirectory through the file manager, for example `network-fixture-01` if it does not exist. Do not use your home directory, repository root, Downloads, a synchronized shared folder, or an existing file collection.
3. Create `sample.txt` containing `abc` with no newline if your editor supports it. You may copy your known-good synthetic `sample.txt` from component 05 into this new directory, provided the source is a regular file and the destination is new. If a newline exists, record its actual bytes and use that as the baseline. Do not edit your original or backup just to force three bytes.
4. Inspect the directory, including hidden items. It must contain only that regular synthetic file; no symlinks, junctions, directories, secrets, environment folders, logs or repository metadata. Ensure `missing.txt` does not exist. Keep all evidence outside the serving directory.
5. Use component 05's size/hash procedure and record the expected content and actual digest in the private evidence register. For exact three-byte `abc`, the expected SHA-256 is `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`. A newline changes the digest.

### 8.3 Verify tools and current environment

Open Terminal A in that directory. Run each appropriate command individually, and stop on errors. For Linux/macOS:

```sh
pwd
python3 --version
curl --version
```

For Windows PowerShell:

```powershell
Get-Location
python --version
curl.exe --version
```

Use the trusted executable you verified in Module 18; `python3` and `python` are examples, not guarantees about your PATH. A Windows launcher may also be available, but do not select an unknown installation or trigger an app-store installation. If the command resolves to the wrong interpreter, revisit Module 18. PowerShell's `curl` may refer to an alias on some versions; explicitly use `curl.exe` for the native curl tool and its exit codes. Record the versions without exposing personal paths.

In Terminal B, verify that it is the same environment and use the same tool versions. Terminal B does not need to be in the serving directory. Both terminals should be owned by you and kept open until cleanup.

### 8.4 Check the intended port without scanning

Check only the one intended TCP port, 8765. Do not query remote hosts or dump all network connections into the portfolio. On Linux, if `ss` is already available:

```sh
ss -ltn 'sport = :8765'
```

On Windows PowerShell, if the cmdlet is available:

```powershell
Get-NetTCPConnection -LocalPort 8765 -State Listen
```

On macOS, if available and permitted, use the locally documented `lsof` syntax for this single port:

```sh
lsof -nP -iTCP:8765 -sTCP:LISTEN
```

These are optional read-only snapshots. Inspect only whether a listener exists; do not copy unrelated process details. No output, or a tool-specific no-match diagnostic, is not absolute proof of availability: permissions, address families and races matter. The actual bind attempt is the final check. If an existing listener is reported, do not contact or terminate it. Choose another unused authorized high port and substitute it consistently in every command and diagram. If the query tool is absent, record not observed and proceed only if authorized; if the bind fails, stop without touching other processes.

### 8.5 Start your own server in Terminal A

Reconfirm the serving directory and its contents immediately before launch. Use one of these commands, not both.

Linux/macOS:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Windows PowerShell:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

`-m` runs a module using the selected interpreter. `http.server` supplies the simple file-serving HTTP implementation. `8765` is its listening port. `--bind 127.0.0.1` selects the IPv4 loopback address. Omitting `--bind` may expose the server on other interfaces; never omit it in this exercise. Do not enable CGI or use an external bind address.

Wait for a startup message indicating the expected address and port, with no startup error. An illustrative message is:

```text
Serving HTTP on 127.0.0.1 port 8765 (http://127.0.0.1:8765/) ...
```

This text is EXP, not an observation of your computer. Terminal A should remain occupied by the running foreground process. If no readiness message appears within a reasonable short setup interval (e.g., 15 seconds), inspect the terminal for errors; stop your own attempt and record pending rather than repeatedly issuing requests. A process may exist before its listener is ready. Do not interpret an immediate refusal as an absent server until startup state is checked. If any binding differs from the planned address, stop with Ctrl+C and do not contact it.

Optional: repeat the targeted listener check in Terminal B. If a PID is available for your own server, compare it to your process record from component 05. On Unix-like systems `ps -p PID -o pid,comm` and PowerShell `Get-Process -Id PID` require substituting the actual own-process PID, not the literal word `PID`. Do not infer ownership from a process name alone. If PID visibility is unavailable, record your own foreground terminal, readiness message, matching request logs and shutdown observation; do not elevate privileges.

### 8.6 Predict the results

Complete the prediction column before any requests. The expected outcomes are:

| Case | Intended operation | Expected status | Typical curl exit (default handling) |
|---|---|---|---|
| A | Read existing file | 200 | 0 |
| B | Request nonexistent file | 404 | 0 |
| C | Request same existing path after own server stops | No HTTP response if connection refused | 7 commonly |

The following commands use `-q` as curl's first option to prevent loading a default curl configuration file. This keeps hidden user preferences from silently changing the lab request. `--noproxy '*'` is used only for this approved loopback endpoint to prevent unintended proxy routing, not to bypass organizational policy for external services. If direct local requests are prohibited, stop. `--max-time 3` bounds transfer time; `-i` includes response headers in output. Do not add automatic retry, redirection, credentials, or unsafe certificate options.

### 8.7 Case A — existing resource

In Terminal B, Linux/macOS:

```sh
curl -q --noproxy '*' --max-time 3 -i http://127.0.0.1:8765/sample.txt
echo $?
```

Windows PowerShell:

```powershell
curl.exe -q --noproxy '*' --max-time 3 -i http://127.0.0.1:8765/sample.txt
$LASTEXITCODE
```

Record the actual HTTP status line, expected versus actual body, exit code, time and scope. Confirm that Terminal A logged the intended GET and 200. Header names, dates, server versions and formatting can vary; preserve the status and synthetic content, not identifying metadata. The exact three-byte body may run into the shell prompt because it contains no newline; that does not imply extra response content.

If the response is not 200, or the content differs, stop and investigate the directory, path, port, address, startup state and logs. Do not claim success just because curl exited zero.

### 8.8 Case B — missing resource

Only if case A verified your fixture, request the known missing path once.

Linux/macOS:

```sh
curl -q --noproxy '*' --max-time 3 -i http://127.0.0.1:8765/missing.txt
echo $?
```

Windows PowerShell:

```powershell
curl.exe -q --noproxy '*' --max-time 3 -i http://127.0.0.1:8765/missing.txt
$LASTEXITCODE
```

Expect an HTTP 404 response (often with an HTML error body) and typically exit zero. Confirm the corresponding own-server log. This proves an HTTP response was obtained for the missing path; in this controlled scenario, the absent file provides independent supporting evidence for the interpretation. It does not establish that all 404 responses on other services mean a missing physical file.

Optional one-request comparison, if authorized and the prior result is understood:

```sh
curl -q --noproxy '*' --max-time 3 --fail http://127.0.0.1:8765/missing.txt
echo $?
```

PowerShell:

```powershell
curl.exe -q --noproxy '*' --max-time 3 --fail http://127.0.0.1:8765/missing.txt
$LASTEXITCODE
```

Expect curl exit 22 for the 404; the error body may be suppressed. The server still returns 404. This comparison changes only client-side failure handling. It does not alter the server or fix the missing resource.

### 8.9 Case C — stop and verify cleanup

1. Return to Terminal A. Press Ctrl+C once in the foreground terminal running your own fixture. Confirm it returns to the shell and that the server stopped. A keyboard-interrupt message may appear. If the process does not stop normally, stop the exercise and seek help from the authorized owner; do not terminate unrelated processes by name or PID.
2. If available, repeat the targeted listener query for your chosen port. If a new listener appears, do not send a request to it; record the post-stop request gate as pending because the endpoint is no longer known to be yours. TCP TIME_WAIT entries are not listening sockets.
3. Once you have confirmed the fixture stopped and there is no indication of an unrelated listener, make the same existing-file request once in Terminal B.

Linux/macOS:

```sh
curl -q --noproxy '*' --max-time 3 -i http://127.0.0.1:8765/sample.txt
echo $?
```

Windows PowerShell:

```powershell
curl.exe -q --noproxy '*' --max-time 3 -i http://127.0.0.1:8765/sample.txt
$LASTEXITCODE
```

Expect no HTTP response and commonly a connection-refused diagnostic with exit 7. Record the actual error, not a fabricated expected output. If timeout occurs, document it as a timeout rather than a refusal. If a response appears, stop; it may indicate failed cleanup or another service and must not be investigated without authorization. Do not keep retrying.

4. Verify the foreground process is no longer running and record the outcome of the targeted check if available. A failed client request alone is insufficient to prove shutdown. Preserve the synthetic file and evidence locally according to the charter. After verifying the server has stopped, remove only disposable files you created if permitted and no longer needed, using the file manager after confirming each path. No recursive deletion command is required.

### 8.10 Expected-versus-observed worksheet

Fill this yourself; the OBS/RUN cells are deliberately blank.

| Evidence ID | Case | EXP HTTP | EXP exit | Actual HTTP | Actual exit | Actual body/error and log reference | Assessment |
|---|---|---|---|---|---|---|---|
| E-N01 | Startup | Not applicable | Not applicable | — | — | — | Pending |
| E-N02 | A | 200 | 0 | — | — | — | Pending |
| E-N03 | B | 404 | 0 typically | — | — | — | Pending |
| E-N04 | Optional `--fail` | 404 | 22 | — | — | — | Optional |
| E-N05 | Own shutdown | Not applicable | Record if captured | — | — | — | Pending |
| E-N06 | C | None if refused | 7 commonly | — | — | — | Pending |

Do not enter zero for unavailable values. Use `not observed`, `not applicable` or `pending` with an explanation as appropriate. Distinguish absence of an HTTP response from an HTTP status value of zero (which is not a valid response status).

## 9. Engineering reasoning and safe troubleshooting

The purpose of diagnosis is to narrow plausible explanations using discriminating observations, not to try random commands until something changes. A network error can originate in the local environment, a dependency, a remote application or an access policy. Start from the precise operation that failed.

### 9.1 Decision workflow

```text
Define the expected request, response and authorized endpoint
                    |
                    v
Check client tool, environment, address, port and scheme
                    |
                    v
Was name resolution required? -- yes --> Was it successful?
                    |                         | no: investigate resolver evidence
                    v
Was a transport connection established?
        | no: check own listener, address, readiness, scope and diagnostic
        v yes
Was TLS required? -- yes --> Did identity/trust verification succeed?
        |                         | no: stop; investigate approved trust evidence
        v
Was an HTTP response received?
        | no: inspect timing and own-service evidence; do not invent status
        v yes
Does status AND body match the expected application behavior?
        | no: investigate own resource, policy or server evidence
        v yes
Verify evidence and, for local fixture, stop and check cleanup
```

This is a simplified troubleshooting order for the direct TCP-based examples; it is not a claim that curl can always isolate every stage, or that all protocols use TCP. A timeout may occur at several stages and should be investigated in context. Do not start another service, change settings or bypass access controls merely to move to the next branch.

### 9.2 Symptom, hypothesis, observation and conclusion

| Symptom | Plausible explanations | Safe next observation | Bounded conclusion |
|---|---|---|---|
| curl cannot connect before first request | Process not ready, wrong port, different network context, bind failure | Confirm readiness message, inspect own terminal and intended listener | Client could not connect; cause pending |
| Existing path returns 404 | Wrong filename, wrong serving directory, request reached different handler | Compare known path and own server log; inspect only synthetic directory | An HTTP response was delivered; own fixture diagnosis requires matching evidence |
| Server says address already in use | Existing listener, competing bind, address reuse constraints | Check intended port only; choose another authorized unused port | Bind failed; do not assume another process is malicious |
| HTTPS verification fails | Wrong identity, certificate validity or trust problem | Check intended hostname, time and approved trust information with owner | Authenticated TLS establishment failed; do not proceed insecurely |
| Client exits zero with unexpected body | Error page with successful transfer, wrong resource, application error | Compare body against independently defined expected bytes | Transfer success does not establish functional success |
| A timeout occurs | Delayed startup, route/filtering, overloaded dependency or slow response | Inspect elapsed phase/context and matching authorized logs | Time limit exceeded; root cause not determined |
| A response arrives after stopping the fixture | Own process may remain, another listener may exist, context or endpoint differs | Stop requests; check own terminal and targeted listener state | Cleanup is not yet verified |

### 9.3 Worked diagnostic scenario (SUP)

A learner records an initial curl exit of 7 at 10:00:00, observes the server's expected readiness message at 10:00:02, and makes the first permitted request after readiness at 10:00:03. The response is 200, the body is `abc`, and the server's log matches. The earlier error is consistent with a startup race, particularly because readiness was recorded later. It is not proof of a routing fault. The appropriate corrective action is to establish startup readiness before initiating the test, not disable firewall rules.

If the second request instead timed out after startup, the startup-race hypothesis would not fully explain all evidence. The learner should inspect the own-service log, confirm that the listener and client share a network context, and record unresolved uncertainty. These times and results are supplied for reasoning, not measurements from your device.

### 9.4 Common mistakes and corrections

| Misconception or mistake | Correction |
|---|---|
| `127.0.0.1` means the Internet is working | It addresses the local network context; remote DNS, routing and TLS are not exercised |
| A listening port proves a healthy application | A listener only establishes readiness to accept connections at that instant |
| A server process and a listening socket are identical | A process can exist before it binds, and may own multiple sockets |
| 404 means connection refused | An HTTP responder has returned an application-layer status; refusal generally occurs before HTTP |
| 403 proves the password was wrong | 403 indicates refusal; authorization policy or another reason may apply |
| A successful ping proves HTTP works | ICMP reachability and an HTTP service are different; ping is not required here |
| TLS makes every local file safe to expose | TLS protects communication; it does not decide which content a server may disclose |
| A high port or loopback is authentication | Neither authenticates the local caller |
| Change proxy, firewall or trust settings to make a test pass | Preserve security policy; use the authorized alternative or escalate |
| Any failed request after pressing Ctrl+C proves cleanup | Verify the own process stopped and inspect relevant endpoint evidence |
| Copy whole network diagnostic output into a report | Collect only relevant, redacted observations from the approved scope |

### 9.5 Trade-offs and industry application

Local fixtures minimize dependencies, exposure and cost, while giving a controlled environment for functional checks. They cannot establish real remote connectivity, certificate handling, throughput under concurrency, service resilience or production access-control effectiveness. Conversely, testing external services may reveal additional failure modes but introduces organizational policy, privacy, timing and network dependencies. Choose the smallest authorized test that answers the engineering question.

An AI inference API illustrates the importance of this reasoning. A successful TCP/TLS connection can coexist with HTTP 429 due to rate limits, a 403 due to access policy, a 503 due to service availability, or a 200 with an invalid application result. In later modules you will investigate these distinctions with application-level validation, monitoring and deployment architecture. At this stage you only need to understand the failure layer, collect valid evidence and choose a safe next observation. No API account, API key, cloud deployment, model call or actual inference workload is needed.

## 10. Alternative learning route and conceptual security trace

### 10.1 If live execution is unavailable

If Python or curl is absent, local binding is prohibited, permissions are restricted, or the environment is unable to support two terminals, do not install tools or change permissions just to satisfy this lesson. Record the blocker and use the following synthetic observation packet. This supports interpretation and planning only, not actual local execution, process control or cleanup.

| Supplied record | Synthetic evidence (SUP) |
|---|---|
| S-N1 | Server readiness message specifies `127.0.0.1:8765`; same environment as client |
| S-N2 | `GET /sample.txt`; HTTP 200, content `abc`, curl exit 0; matching server log |
| S-N3 | `GET /missing.txt`; HTTP 404, curl exit 0; matching server log |
| S-N4 | Own foreground process stops normally; no targeted listener reported |
| S-N5 | Repeated `GET /sample.txt` after stop: no response, connection refused, exit 7 |

Draw the local request path, classify each record, distinguish HTTP status and process exit, explain what the supplied shutdown record supports and identify which actual evidence is still missing. Label the results SUP, CALC or conceptual reasoning as appropriate. Keep the mandatory live execution gate pending until an approved environment is available.

### 10.2 Required conceptual remote trace (no public request necessary)

Draw an HTTPS request over TCP to an imaginary authorized service. Label the client, resolver/cache, destination address, network route, port, TCP connection, TLS verification, protected HTTP request, access policy, response and client-side validation. Add a firewall/network boundary and the server-side application authorization boundary. Explain why successful DNS, TCP and TLS do not establish resource authorization or correct output. Mark the drawing as a conceptual model, not captured network traffic.

Optionally, if the owner explicitly permits it and you need a benign public example, inspect one ordinary request to an approved public HTTPS endpoint using your existing browser with its normal security settings. Do not include credentials or query parameters containing private information, capture packets, repeat requests, follow unexpected redirects or access a restricted service. Do not alter proxy, DNS, firewall or TLS validation settings. If an error occurs, stop and record it. This optional action is not necessary to complete the conceptual trace and cannot replace the local execution requirement.

## 11. Independent practice and problem-solving

Attempt these activities before reading Section 12. Keep worked solutions separate from independent evidence. Use paper for conceptual exercises and a fresh authorized sandbox for practical work. All supplied situations and measurements are synthetic.

### Exercise 1 — Architecture and boundary reasoning

A browser on the physical host requests `127.0.0.1:8765`, but a Python HTTP server is running inside a VM. The guest has a working client that returns HTTP 200. No network forwarding configuration is supplied.

1. Draw the two networking contexts.
2. Explain why the guest result does not prove that the host can connect to the guest's loopback listener.
3. Propose a safe next step to complete the lesson without changing networking configuration.
4. Explain whether a local HTTP server on loopback automatically authenticates clients.

### Exercise 2 — Classify the failure layer

For each independent case, state the observed layer/outcome, at least one plausible explanation, what the evidence cannot prove, and one safe next observation. Do not execute the remote scenarios.

| Case | Supplied result |
|---|---|
| A | Client cannot resolve an approved remote hostname (curl 6) |
| B | TCP connection refused (curl 7 with refusal diagnostic) |
| C | Certificate verification fails (curl 60) |
| D | HTTP 403, curl 0 |
| E | HTTP 404, curl 0 |
| F | Request exceeds its time limit (curl 28); no additional timing available |
| G | HTTP 200, body differs from expected synthetic content |

### Exercise 3 — Numerical reasoning

A supplied example reports four exclusive phases of a fresh remote request: DNS 15 ms, TCP 25 ms, TLS 35 ms and post-TLS request/response 125 ms. Separately, 24 MB of payload is delivered in 3 seconds. Another supplied workload records 75 intended successful requests, 72 correct responses and 3 failures.

1. Calculate the total request latency in milliseconds and seconds.
2. Calculate the theoretical strictly serial rate under the simplified identical-request assumption.
3. Calculate payload goodput in MB/s and Mbit/s, using decimal units.
4. Calculate the functional error rate and explain why the same calculation cannot characterize the reliability of our deliberately mixed positive/negative fixture tests.

### Exercise 4 — Fresh independent local investigation

After successfully completing the guided investigation, create a different new synthetic directory and use a different existing filename and content (e.g., `note.txt` containing `xyz`). Select a new nonexistent path. Keep the same safety and cleanup contract. Independently prepare a plan, predict the status/body/exit outcomes, start the local fixture, perform the existing and missing-resource cases and shut down. Use the required port only if it is verified available. Record the post-stop result. Do not copy the worked evidence or reuse its outputs as your own. Explain the three cases in terms of transport and application outcome, including whether each fulfills its intended objective. If execution is blocked, record the blocker rather than claim completion.

### Exercise 5 — Technical review of insufficient evidence

A report contains only this claim: “curl returned 0, so the API worked and the system is secure.” It contains no URL scope, HTTP status, expected output, security policy, tool options or logs.

Identify at least five weaknesses in the claim. Rewrite it as a bounded finding, listing the additional evidence necessary for a functional-success conclusion and separately for a security claim. Explain why a successful request does not establish system-wide security.

## 12. Practice answer guide

Use this after submitting your first attempt. These are solutions to practice scenarios, not the final Stage 0 assessment key or evidence of your execution.

**Exercise 1:** The host and guest normally have distinct network stacks; the guest's loopback listener refers to its own environment. Some virtualization configurations support forwarding, but no such configuration is supplied. A safe approach is to run both terminals inside the same authorized guest or another approved local environment. Loopback limits ordinary network exposure but does not authenticate local callers. The diagram must show two distinct loopback contexts and avoid drawing a universal host-to-guest forwarding arrow.

**Exercise 2:**

| Case | Interpretation and safe response |
|---|---|
| A | Name resolution failed; the service might still be healthy. Check intended spelling and approved resolver evidence. Do not change DNS policy. |
| B | Connection attempt failed with a refusal diagnostic; wrong port or absent listener are plausible. Check only own listener or ask the remote service owner. |
| C | TLS peer verification failed. Check intended hostname and approved trust/time information; never disable verification. |
| D | HTTP application response refusing the request. Insufficient authorization is plausible, but exact cause needs policy/log evidence. Do not guess credentials. |
| E | HTTP responder reported not found or withheld resource existence. Check own path and expected mapping; no conclusion about global connectivity. |
| F | Time budget exceeded. The phase and cause remain uncertain; inspect matched timing and approved logs rather than bypass a control. |
| G | Transport/application response succeeded at protocol level, but functional objective failed. Compare the response bytes and intended resource. |

**Exercise 3:** 15 + 25 + 35 + 125 = 200 ms = 0.2 s. Under the explicit serial assumptions, 1 / 0.2 = 5 requests/s. Payload goodput = 24 / 3 = 8 MB/s = 64 Mbit/s. Error rate = 3 / 75 × 100 = 4%; success rate = 96%. These are defined workload metrics, not physical link capacity or service-wide reliability. In the local fixture the 404 and refusal are deliberately expected outcomes and the three cases are not a representative workload sample.

**Exercise 4:** There is no universal actual output to copy. The expected sequence is 200 with the correct new synthetic content and exit zero; 404 with normally zero exit; then, after verified own-process shutdown, a failed connection with no HTTP status (often curl 7). Record actual logs, timestamps, tool options, scope, unexpected errors and cleanup. If the content includes a newline, compare against the recorded actual baseline. The independent exercise is incomplete without actual execution evidence.

**Exercise 5:** Missing status, content validation, intended objective, address/scope, tool configuration, timing/log evidence and security control evidence are all valid deficiencies. A bounded rewrite is: “The recorded client exit was zero under unspecified conditions; the available evidence does not establish functional success or security.” To verify functional success, specify the authorized endpoint, method/path, expected status and body, actual result and relevant logs. To establish a particular security property, define the applicable threat/boundary, expected control and independent evidence that it operated as intended. Do not extrapolate from a successful transfer to the entire system.

## 13. Evidence documentation and technical review

Keep the evidence in a separate private portfolio directory, never in the directory being served. Use the evidence categories established by the roadmap: OBS (direct observation), RUN (actual command), SUP (supplied diagnostic record), SYN (authored artificial case), SIM (controlled model), CALC (arithmetic), EST (estimate), EXP (expected behavior), REF (specification), and REV (reviewer-confirmed conclusion linked to evidence). A learner's diagram can be a conceptual model; it is not a captured packet trace. A simulated result must not be copied into a RUN row.

### 13.1 Investigation report template

```text
Investigation title:
Date/time and timezone:
Authorized scope and environment alias:
Host / guest / container context:
Permission and safety boundary:
Tools and versions:
Synthetic serving directory alias:
Expected file bytes and digest (reference to component 05):
Listener address and selected port:
Startup observation and evidence ID:
Case A expected / actual status, body, exit and log reference:
Case B expected / actual status, body, exit and log reference:
Optional --fail comparison (if performed):
Own-process shutdown evidence:
Case C actual diagnostic, response availability and exit:
Targeted listener evidence (or limitation):
Local diagram and conceptual remote HTTPS diagram:
Hypotheses, supporting and contradictory observations:
Conclusion and unresolved uncertainty:
Cleanup outcome and remaining blockers:
```

For each evidence item record the exact procedure (with sensitive paths replaced by aliases in shared copies), actual result, source, tool version, time, scope, interpretation and limitation. Do not record authentication headers, cookies, real tokens, serial numbers, public addresses, actual machine/user names or private file paths. The synthetic loopback address and chosen exercise port can be retained. Keep raw observations private and share only minimized redacted copies; review screenshots as well as text. A sanitized excerpt should still preserve the relevant status, content and exit information.

### 13.2 Example of a defensible finding (SYN)

“Under the supplied local scenario S-N2, the client received HTTP 200 with the intended three-byte payload and exit zero; the own-server log matched the request. Under S-N3, HTTP 404 and exit zero distinguish missing-resource response from transfer failure. S-N4 and S-N5 support the expected own-service shutdown in the supplied scenario. These records do not demonstrate actual learner execution, external DNS/TLS, production security or throughput.”

Notice the explicit scope and evidence types. Replace the supplied evidence IDs with your own RUN/OBS evidence only after performing the exercises. If you cannot establish which process produced the response, report attribution pending rather than invent a server identity.

## 14. Mastery verification and remediation

Use the checklist below after completing the exercises. It is a formative lesson-level gate derived from the roadmap, not a replacement for the capstone acceptance rubric or final assessments. Do not award yourself a pass solely for reading, running commands without understanding them, or presenting expected results as actual.

| Competency | Required evidence | If not yet demonstrated |
|---|---|---|
| Client/server and layering | Explain IP, port, socket, TCP, HTTP and TLS without conflation | Revisit Module 13 and redraw a fresh trace |
| Scope and authorization | Charter and correct loopback/host/guest boundary | Revisit Modules 14/15 and component 01 before any execution |
| Correct local startup | Actual own-server readiness evidence, intended binding and synthetic directory | Recheck interpreter, paths, permissions and port; no policy changes |
| Existing-resource objective | Actual HTTP 200, correct content, exit and matching own log | Revisit file integrity and functional verification in component 05 |
| Missing-resource objective | Actual 404, captured exit and explanation of its meaning | Repeat on a new missing synthetic path under authorization |
| Own-process cleanup | Actual normal stop, post-stop result, relevant endpoint evidence or visibility limitation | Revisit own-process lifecycle; escalate if stopping is blocked |
| Remote security reasoning | Conceptual HTTPS trace, correct authn/authz/TLS distinctions | Revisit Modules 13/14; explain a different certificate and access-policy scenario |
| Diagnostic reasoning | Independent classification of 403, TLS verification failure and refusal, with bounded next checks | Revisit failure matrix and solve fresh cases |
| Mathematical reasoning | Correct latency, payload rate, units and error-rate denominator | Revisit Modules 02/17 and recompute new values |
| Evidence and independence | Actual or explicitly pending evidence, redacted report and fresh exercise | Repair documentation, then independently repeat missing live tasks |

A demonstrated local execution gate requires actual positive and negative request evidence and verified own-server cleanup, plus an independent explanation. If actual execution is not possible, record conceptual competencies separately and mark execution pending. Do not claim mastery of external networking or production security from the fixture. Safety violations, unauthorized exposure, fabricated evidence and unverified cleanup block the practical gate regardless of other correct answers. Stop and escalate unsafe or unauthorized situations.

### 14.1 Mastery defense

Without consulting the worked answer, explain to a reviewer (or record a provisional self-explanation) why a 404 can accompany curl exit zero, why a certificate error is not repaired by suppressing verification, and why a refusal after confirmed shutdown is a different failure layer. Redraw both local and remote request paths, label at least one network and one application security boundary, and independently demonstrate a fresh local request and cleanup when safe access exists. Identify one fact your evidence cannot establish. A self-review is not independent reviewer confirmation.

### 14.2 Remediation record

| Gap | Evidence ID | Upstream review | Fresh task | Retest result |
|---|---|---|---|---|
| Example only (SYN): HTTP and exit status conflated | Practice response | Module 11 and component 05; Module 13 | Explain new 404/exit-zero example, then record independent actual result | Pending |
| Your gap | — | — | — | Pending |

Revisit only the concepts and skills that are deficient. A conceptual correction does not substitute for repeating a failed practical task. If permissions or tools remain unavailable, seek an approved alternative through the system owner and leave execution pending until actual evidence is obtained.

## 15. Connection to remaining capstone activities

The observations and diagrams from this lesson feed directly into Project 1's end-to-end investigation, component 07's five-resource analysis, component 08's incident reasoning and component 10's evidence portfolio. Project 2 will use supplied incident metrics, including networking indicators, to evaluate alternative explanations without causing real service disruption. Component 09 will independently verify the Python workspace rather than assuming the successful server launch establishes reproducibility. The final Stage 0 practical assessment will require fresh independent execution evidence, and the Stage 1 handoff will require reconciliation with the actual curriculum policy.

Before moving on, ensure your own server is stopped, your report distinguishes expected from observed results, and any unverified skill is recorded explicitly. If the next lesson depends only on conceptual analysis, documented pending live execution does not establish mastery or waive later mandatory evidence. Follow the original stage policy and mentor guidance for progression.

**Next scheduled file:** `07-cpu-gpu-storage-and-resource-bottleneck-analysis.md`.
