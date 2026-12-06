# 40 — Port Conflicts, DNS Failures and Connection Timeouts

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC10-Application-Network-and-Service-Troubleshooting/`  
**Scheduled file:** 40/66 — second lesson of SC10.

## 1. Purpose, learning objectives and prerequisites

A service may be running but unreachable. A client may correctly resolve a name yet connect to the wrong address; a server may fail before it listens; a socket may accept a connection while the model behind it is still loading. These are different failure layers. This lesson turns your existing Linux networking and monitoring knowledge into an integrated diagnostic workflow. Do not treat every networking incident as a firewall problem, every timeout as a slow network, or every listening port as a healthy application.

### Prerequisites and curriculum boundaries

| Upstream material | Reuse |
|---|---|
| Stage 0 networking, OS/process management, security and virtualization | TCP/IP, ports, system calls, process ownership, isolation and least privilege. |
| Stage 1 overview and Module 01 | Lab admission, shell quoting, exit status, bounded commands, safe process cleanup. |
| Module 02 | Service identity, logs, permissions, resource limits and rollback. |
| Module 03 | Structured data validation, timestamps, JSON/jq, private evidence. |
| `04-Linux-Networking-and-Remote-Server-Management/` | Addressing, routes, name resolution, socket inspection, firewall awareness, proxy and HTTP checks, prior local mock. Reuse rather than repeat the networking curriculum. |
| [Lesson 04](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [Lesson 18](../SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md) | Identify process and socket descriptors; inspect only authorized owners. |
| [Lesson 34](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md), [Lesson 37](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md), [Lesson 38](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md) | Separate transport failure from resource constraints and stalled application progress. |
| [Lesson 39](39-permission-denied-path-not-found-and-executable-errors.md) | A service may fail to execute before a bind occurs. |

Entry check: explain a local versus remote endpoint, TCP versus UDP, loopback versus a network interface, a DNS name versus an IP address, a process versus a socket, and shell exit status versus HTTP response status. Explain why a VM or container can have a different network namespace and name-resolution configuration. If you cannot, revise Module 04 and the relevant preceding lessons. Completing a file design does not prove learner mastery.

**Outcomes:** classify local bind failures, name-resolution failures, refusals, connection deadlines, response delays and HTTP/application failures; identify a verified owned listener; select low-risk discriminating tests; measure timing with correct boundaries; reproduce a controlled port conflict and positive/negative health tests; propose minimal authorized remediation, rollback and independent recovery evidence.

Study in order: mechanism → diagnostic matrix → metric interpretation → guided cases → bounded lab → independent exercises → mastery check. Estimated study time 90–150 minutes excluding prerequisites and admission. No paid API, actual model, cloud server or GPU needed. Detailed systemd recovery is lesson 41; inference performance metrics are lesson 43; production incident handling and benchmarking are lessons 44–46. This lesson is foundational Linux application troubleshooting, not network architecture, packet analysis, firewall administration or load testing.

## 2. Trace a request from client to useful work

Imagine a local inference API. A client wants `GET /health`. The request must pass several independent boundaries. A failure at one boundary can prevent all later operations, while a success at one boundary does not prove success at the next.

```text
CLIENT CONTEXT (user, process, network namespace, proxy, deadline)
   |
   +-- URL and protocol selection
   +-- name resolution (if hostname used) -> candidate addresses
   +-- route / source address selection -> local or remote path
   +-- TCP connection establishment (or connection to proxy)
   +-- TLS negotiation and identity verification (HTTPS only)
   +-- HTTP request -> server or intermediary
                                  |
SERVER CONTEXT                    v
  create socket -> bind -> listen -> accept -> parse request
                                  |
                            application readiness
                                  |
                         dependencies / model / data
                                  |
                   response headers + body -> client validation
```

This is a simplified sequence for a fresh direct TCP HTTP(S) request. Connection pools, retries, caches, proxies, IPv4/IPv6 fallback and HTTP/3 change the sequence. For a local numeric HTTP endpoint no DNS or TLS stage is normally needed. Do not apply the TCP state model unchanged to UDP/QUIC.

### 2.1 Endpoints and socket lifecycle

An endpoint combines an address, transport protocol and port, in a particular network namespace. A TCP connection is distinguished by its local and remote address/port pair (and protocol and namespace). The client normally receives an ephemeral local port automatically; the server normally listens on a known service port. The same numeric port on different addresses, transports or namespaces need not conflict. Wildcard bindings and dual-stack settings can make address ranges overlap.

The server asks the kernel to create a socket, associate it with an address/port (`bind`), and place it into listening mode (`listen`). The kernel handles connection establishment and queues pending connections subject to implementation limits. `accept` returns a connected socket for a client; the original listening socket remains available. The application's accept loop, processing capacity and dependencies are separate from the existence of the listener. After a process closes a descriptor, other references can keep the socket alive; a supervisor or socket-activation unit can own the listener independently of the worker.

For the client, a TCP handshake is conceptually SYN → SYN-ACK → ACK. A reset during connection establishment may cause refusal. Lost or filtered traffic may produce retransmissions and eventual failure or a client deadline. A successful handshake establishes transport, not an HTTP response, a valid certificate or correct model output. An HTTP proxy can be the actual peer; make the measurement boundary explicit.

### 2.2 Addresses and incorrect binding

| Address | Meaning in a listener context | Diagnostic implication |
|---|---|---|
| `127.0.0.1` | IPv4 loopback | Reachable within the same network namespace, not directly from another host. |
| `::1` | IPv6 loopback | IPv6 client must use appropriate address; a v4-only listener is different. |
| `0.0.0.0` | IPv4 wildcard bind | Accepts eligible traffic addressed to local IPv4 interfaces, subject to policy. It is not the remote server address clients should use. |
| `::` | IPv6 wildcard bind | May accept mapped IPv4 connections depending on socket options/kernel; do not assume dual-stack. |
| Specific assigned IP | Address-specific bind | Other addresses may not work; address must be usable in the service namespace unless special authorized configuration allows otherwise. |

A remote client using `localhost` targets its own namespace, not the server. A container's loopback is not the host loopback unless networking is explicitly shared. Host port publication, service discovery, NAT, routing and firewall policy are distinct layers. A server listening on the expected port but wrong address family can produce a refusal at the client's chosen address. Never fix this automatically by binding all interfaces: that can expose a private service. Confirm the intended access architecture and use the minimum approved bind address.

### 2.3 Local bind failures are server-side evidence

| Kernel error | Typical meaning | What to verify |
|---|---|---|
| `EADDRINUSE` | Requested bind overlaps an address already in use; other binding rules can also matter. | Exact protocol, local address, port, namespace, socket state, existing owner; competing instance or supervisor. |
| `EADDRNOTAVAIL` | Requested address/interface is not locally available in ordinary configurations. | Address inventory in service namespace; stale configuration, address family, provisioning order. |
| `EACCES` / sometimes policy-related errors | Protected address/port or insufficient permitted access. | Service identity, capability/policy evidence; privileged-port threshold is configurable. |

An error string may be wrapped by a runtime, so record operation, actual errno if available, and exact time. `EADDRINUSE` alone does not identify the competing process. A bound but inactive socket, TIME_WAIT and reuse rules may complicate interpretation; do not assume a missing LISTEN row means a port is free. In Linux, socket reuse options have precise semantics; do not enable `SO_REUSEPORT` or `SO_REUSEADDR` as a generic fix. A kernel-selected port (`bind` with port zero) avoids the check-then-bind race for the initial allocation, because the socket remains bound until closed. Choosing a port by scanning for an unused one and releasing it before startup does not reserve it.

Example (ILLUSTRATIVE): service A is bound to `127.0.0.1:41237` in the lab; service B attempts the same ordinary exclusive TCP bind. B fails. Killing A without ownership/impact evidence may interrupt a healthy service. The correct response is to verify whether A is an intended instance and whether B's configuration is wrong, then use the approved deployment/recovery mechanism. The lab deliberately performs a second bind from the same owned fixture and closes it, never touches another service.

## 3. Name resolution: DNS is only one part of the path

Applications generally translate names through a resolver interface such as `getaddrinfo`. On typical glibc Linux systems, Name Service Switch (NSS) selects sources according to configuration: local files, DNS, systemd-resolved or other mechanisms. Other runtimes can use their own resolver or caching behavior. DNS maps names to records, including A (IPv4) and AAAA (IPv6) addresses; it does not check that a TCP listener or health route is available.

```text
application name + service -> resolver / NSS / runtime cache
                                |-- local hosts mappings
                                |-- configured resolver and DNS caches
                                +-- other configured sources
                             -> zero, one or several candidate addresses
                             -> client's address selection and connection attempt
```

Distinguish the following observations:

| Observation | Candidate explanation | Not yet proven |
|---|---|---|
| Name not found / DNS NXDOMAIN | Wrong name or name absent in the consulted DNS view. | All resolver sources lack it; server down. |
| DNS SERVFAIL | Resolver/server could not complete the query. | Network is physically broken. |
| No DNS response / resolver deadline | Resolver unreachable, filtered, overloaded or another resolution delay. | TCP connection to application timed out. |
| DNS NOERROR but no record of requested type | Name exists without that record type or other answer semantics. | No usable address of any family. |
| Resolution succeeds with unexpected address | Stale cache, split-horizon view, wrong configuration, changed records. | Address is malicious or service is healthy. |
| `getent hosts localhost` works | Configured host lookup can resolve this local name. | External DNS works. |

DNS negative answers and caching are not equivalent to resolver timeout; the latter may yield temporary lookup errors (e.g. `EAI_AGAIN` in an applicable library). `EAI_NONAME` is a library-level name/service lookup failure, not a direct proof of a particular DNS RCODE. Search suffixes can transform an unqualified name; different clients and VPN/container contexts can use different resolvers. Do not change `/etc/resolv.conf`, flush caches, hardcode IPs or alter DNS settings without an approved plan. Never publish internal hostnames, full resolver configuration or private records.

A name-based HTTPS request needs the correct hostname for TLS identity and HTTP routing; replacing a URL with a numeric IP changes semantics and may fail legitimately. An authorized pinned-address comparison can use curl `--resolve` to preserve the URL hostname while testing a known intended address, only when the owner confirms that address and authorization, TLS remains enabled, and no proxy is bypassed improperly. This is conceptual here, not an external command exercise. Do not use `-k` to silence certificate errors. A direct numeric-address test is a useful control only when protocol, authorization, virtual-host behavior and expected service contract are comparable.

## 4. Refusal, timeout, proxy failure and HTTP failure

### 4.1 Read the error at the correct layer

| Symptom | What it supports | Competing hypotheses / next check |
|---|---|---|
| `ECONNREFUSED` | Connection attempt was rejected or no listener accepted the destination connection. | Wrong endpoint, server not listening, reject policy; inspect approved listener and address/namespace. |
| `ENETUNREACH` / `EHOSTUNREACH` | Network or host path unavailable as reported by local/network stack. | Route/policy, neighbor reachability, wrong context; inspect approved route and interface. |
| `ETIMEDOUT` | Kernel connection deadline expired for relevant operation. | Drops, retransmissions, overloaded endpoint or intermediate path. |
| Client timeout (curl 28) | Client operation exceeded an applicable deadline. | DNS, TCP/TLS, response or body phase; inspect timings and logs. |
| Reset after connection | Existing connection was interrupted. | Peer/proxy termination, protocol mismatch, policy; time correlation. |
| TLS certificate/handshake failure | Transport may have established but secure protocol failed. | Trust, hostname, clocks, version, intermediary; preserve identity verification. |
| HTTP 404 | HTTP responder returned not-found status. | Wrong route, virtual host, proxy routing, absent resource. |
| HTTP 503 | HTTP responder reports unavailable service. | Readiness, overload, dependency failure, maintenance; inspect responder and application. |
| HTTP 504 | Gateway reports upstream timeout. | Proxy could not obtain timely upstream response; not proof that client TCP connect failed. |
| HTTP 200 with `status=degraded` | HTTP transaction completed; health contract failed. | Dependency/model not ready, wrong service or schema. |

These are candidate explanations rather than one-to-one mappings. For example, a listener can exist yet be in a different namespace; an explicit reject may mimic no listener; the client may receive a proxy-generated status instead of the application's response. A connection timeout can occur at very low bandwidth utilization. Latency, packet loss, handshakes, upstream queueing and capacity are distinct quantities.

### 4.2 Routing and firewall considerations

Route selection determines the intended interface, next hop and source address under the current routing policy. A read-only `ip route get` lookup predicts kernel routing for supplied inputs; it does not send a test packet or prove that packets reach the target. A firewall can drop silently, reject explicitly or allow a flow. Cloud policy and NAT may also act outside the observed guest. Use the Module 04 read-only workflow and authorized policy records. Never disable a firewall, alter routing, change SSH access rules or bypass network segmentation to make a probe succeed. Lack of permission to inspect policy is a blocker; request the network owner to corroborate the relevant path.

ICMP ping success is not proof that a TCP application port is reachable; failure is not proof that TCP is blocked. Do not use port scans, broad probes, arbitrary remote addresses or repeated retries. In this lesson all active tests are loopback-only.

### 4.3 Proxies and different execution contexts

A proxy can perform resolution itself, terminate TLS, enforce access rules, cache, route or generate HTTP errors. Environment variables such as `http_proxy`, `https_proxy`, `ALL_PROXY` and `NO_PROXY` can alter curl's behavior; precise case, matching and protocol semantics depend on the client. curl intentionally treats `http_proxy` specially (lowercase). A service account may inherit different settings from the login shell; a container may have its own resolver and proxy environment. Inspect variable presence or approved sanitized configuration, not raw environment contents that may contain credentials. The lab explicitly uses `--noproxy '*'` only for the isolated local fixture, not as a recommendation to circumvent enterprise policy. Proxy-specific resolution failure (curl 5) differs from host resolution failure (curl 6). A proxy's success does not establish direct network reachability.

### 4.4 Availability, liveness, readiness and functional correctness

A process existing, a listening socket, a connected TCP session, an HTTP response, and an application ready to do useful work are separate checks. Liveness normally asks if a process should continue running; readiness asks if it should receive traffic. Actual semantics are specified by the service contract. Our mock health contract is **curl status 0 AND HTTP 200 AND valid JSON object with `status` equal to `ok`**. A production service may additionally require a bounded functional operation and dependency/model-version verification. Do not send sensitive inference inputs or paid requests just to test a host. Health responses themselves may be cached, proxied or returned by the wrong listener; confirm identity and correlation.

## 5. Select tools and interpret measurements

Reuse the tools from Module 04. The following are commands or patterns, not permission to inspect an arbitrary system. `$port` and `$pid` must come from the owned lab fixture, not from an unverified process list. Run the actual guided workflow in §8 rather than pasting undefined placeholders.

| Tool / syntax | Relevant outputs and interpretation | Limits |
|---|---|---|
| `ss -ltn` | TCP LISTEN rows, local address:port, peer columns, queues; `-l` listeners, `-t` TCP, `-n` numeric. | Only current namespace/snapshot; do not collect unrelated listener inventory outside private VM. |
| `ss -H -ltnp "sport = :$port"` | Filter exact local port, `-H` suppress header, `-p` process info. | Can omit owner due to permissions; no ownership proof from missing field. Match local address and PID. |
| `ss -tan "sport = :$port"` | All relevant TCP states, including established and possible TIME-WAIT. | Not every bound socket shown in LISTEN; state is instantaneous; version-dependent fields. |
| `ps -p "$pid" -o pid,ppid,stat,comm` | Confirm recorded owned process identity and state. | PID reuse, namespace, visibility and snapshot races; never signal based only on name. |
| `getent hosts localhost` / `getent ahosts localhost` | Configured host lookup and address candidates. | Requires approved isolated resolver context; localhost may resolve via files. Not a DNS wire test. |
| `ip -brief address show lo` / `ip route get 127.0.0.1` | Local loopback inventory and selected route. | No external traffic; does not verify app. Options vary. |
| `curl -q --noproxy '*' --connect-timeout 1 --max-time 3 ...` | Bounded HTTP transaction, exit, status, body and timing. | Numeric loopback lab URL only; timeout scope depends on resolver/backend. No retries/redirects. |
| `jq -e 'type == "object" and .status == "ok"' body.json` | Independently validate expected JSON contract (exit 0 for true). | Check parser status and HTTP status too; valid JSON alone is insufficient. |
| Owned application logs, narrowly scoped journal | Timestamp, request ID, bind error, readiness event. | Service unit ownership and access required; detailed journal workflow is lesson 41. |

`ss` is usually from iproute2; `getent` commonly from glibc utilities; curl, jq and Python 3 may need approved distribution packages. Check `command -v`, installed `--version` or manual syntax before admission; no downloads or installs in the exercise. BusyBox, musl, WSL, container namespaces and restricted procfs can expose different features. No sudo or privilege escalation to obtain missing PID data. Use a labeled simulated case if a tool is absent.

For listening TCP sockets, queue columns refer to pending connections/backlog information rather than ordinary payload bytes; for established sockets receive/send queue values describe queued data under the tool's accounting. Confirm local version semantics before interpreting. Large queues can support a contention hypothesis but one sample neither proves application saturation nor a specific bottleneck. If a process has exited, its descriptor information may already be gone. Correlate with logs and repeated scoped observations, not broad scans.

### 5.1 curl: three independent results

Use `-q` as the first curl option to disable default config loading for a controlled probe. `--noproxy '*'` prevents proxy use for the local test, `--connect-timeout 1` limits the connection phase (including applicable resolution and handshakes), and `--max-time 3` limits the complete transfer. `--silent --show-error` reduces progress output while retaining errors. `--output` separates the body; `--write-out` records fields after the operation. A bounded external supervisor is useful because tool/backend behavior and host scheduling can affect deadlines. Never equate a deadline with exact elapsed time or one particular kernel error.

| curl exit | Meaning (relevant subset) |
|---:|---|
| 0 | Transfer succeeded under curl's configured criteria; HTTP 404 can still return 0 without `--fail`. |
| 5 | Proxy hostname could not be resolved. |
| 6 | Target hostname could not be resolved. |
| 7 | Failed to connect to host/proxy; check stderr for refusal or other cause. |
| 22 | HTTP error with fail-on-HTTP-error enabled, typically status >= 400. |
| 28 | Operation timed out; identify applicable deadline and phase. |
| 35 / 60 | TLS connection error / certificate verification failure respectively; do not disable security checks. |

Other nonzero codes exist (including local output failure); consult local manual. `--fail` changes HTTP error handling but does not validate the response body or business operation. `--fail-with-body` may not be supported on older versions. The lab intentionally does not enable either, so you can see why HTTP 404 and transfer success coexist. HTTP `000` in curl's write-out is a placeholder when no HTTP response code is available, not a server response. Some failed transfers may still have a real HTTP status or partial body. Record exit status immediately, not after an unrelated shell command; preserve stderr separately. `getent` on glibc commonly returns 0 for success, 1 for invalid invocation/database, 2 for missing key, 3 for unsupported enumeration; `timeout` can return 124 if its deadline is hit. Do not label every nonzero result a DNS failure. A successful `ss` command with no matching row is not itself a socket error.

### 5.2 Timing definitions and worked arithmetic

The following curl timing fields are elapsed seconds from operation start, not independent durations. Restrict subtraction examples to one fresh direct request without redirect, retry, connection reuse or proxy. Record actual fields and mark absent/incomplete stages unknown rather than zero.

| Field | What it represents |
|---|---|
| `time_namelookup` | Elapsed through name resolution; numeric addresses can have negligible lookup. |
| `time_connect` | Elapsed until TCP connection establishment for relevant direct TCP request. |
| `time_appconnect` | Elapsed through applicable TLS/application handshake; not meaningful as TLS time for plaintext HTTP. |
| `time_pretransfer` | Elapsed until transfer is about to begin, including applicable protocol setup. |
| `time_starttransfer` | Elapsed until first response byte, including earlier stages and response preparation. |
| `time_total` | Overall elapsed operation time, including complete transfer or termination. |

**CALCULATED from ILLUSTRATIVE successful direct HTTPS request:** lookup 0.020 s, connect 0.060 s, appconnect 0.100 s, pretransfer 0.110 s, starttransfer 0.350 s, total 0.500 s.

1. Name lookup: 0.020 × 1000 = 20 ms.
2. Increment from lookup to connected: (0.060 − 0.020) × 1000 = 40 ms; includes connection-phase work, not a direct RTT measurement.
3. Increment from TCP connection to TLS completion: (0.100 − 0.060) × 1000 = 40 ms under stated assumptions.
4. Setup after TLS: (0.110 − 0.100) × 1000 = 10 ms.
5. Pretransfer to first byte: (0.350 − 0.110) × 1000 = 240 ms; can include network transit, upload, queueing, server work and intermediary effects. Not pure CPU inference time.
6. First byte to end: (0.500 − 0.350) × 1000 = 150 ms; response-transfer phase, potentially paced by server.
7. Check: 20 + 40 + 40 + 10 + 240 + 150 = 500 ms.

**CALCULATED deadline example:** if the connection phase completes at 0.08 s and a 3 s total deadline applies, nominal remaining total budget is 3 − 0.08 = 2.92 s, not an additional 3 s. If the response never arrives and the operation returns 28, that does not prove the TCP handshake failed. If connection setup exceeds the 1 s connection budget, the total budget does not grant it an extra 2 s. Actual timing depends on the client implementation and system conditions.

**CALCULATED baseline example:** three comparable successful mock requests: 120, 130, 150 ms; median 130 ms, range 30 ms. Incident comparison: 600, 650, 700 ms; median 650 ms, range 100 ms. Ratio = 650/130 = 5× slower median. After an authorized correction, median 140 ms: (650−140)/650×100 ≈ 78.46% reduction versus incident; still (140−130)/130×100 ≈ 7.69% above baseline. Verify identical request semantics and output before attributing the change. Three samples do not establish a production p95 or SLO.

**CALCULATED error example:** in a simulated window of 5 attempts, two refusals, one deadline and two validated responses: successful fraction 2/5 = 40%; failed fraction 3/5 = 60%. Do not average only successful request times and call it total user experience. Keep transport, HTTP and health-contract failure categories mutually exclusive in this worksheet (choose first failing layer). Report denominators and sample scope.

## 6. A systematic diagnostic workflow

```text
Record intended endpoint, client context, failure and time
  |
  +-- server never started? -> lesson 39 / service log / lesson 41
  +-- server bind failed? -> verify exact bind address, port, namespace, owner
  |
  +-- client name lookup failed? -> compare resolver evidence and approved name
  +-- route/path evidence missing? -> inspect current context; escalate policy
  +-- TCP refused? -> check correct listener/address and rejection evidence
  +-- deadline? -> identify last completed phase; compare application progress
  +-- TLS error? -> verify hostname/trust/certificates without weakening checks
  +-- HTTP response? -> validate responder, status, expected JSON and function
  |
  Record strongest hypothesis + alternative + discriminating test
  -> minimal authorized correction -> same test -> negative/regression check
  -> verify cleanup / rollback / remaining uncertainty
```

Start with workload identity and impact: which request, expected service, address family, protocol, namespace, source/peer context, start/end UTC and client deadline? Determine whether every request fails or only a subset. Reuse a known-good baseline with the same client identity, address and configuration, not a test from your laptop that reaches a different path. Capture exact exit, status and body contract; note which phase completed. Inspect server bind/accept/readiness evidence if authorized. Align timestamps and request identifiers where available; clock skew and sampling gaps may prevent exact ordering. If a log entry cannot be matched, say so.

Choose a discriminating check: if name lookup fails but a verified equivalent known-good address path works, investigate the resolver rather than compute capacity. If a listener exists but only on loopback and the intended remote access is authorized, review the intended publication/bind configuration rather than restarting blindly. If connect completes quickly but first-byte delay rises, compare application queue/progress and dependency timing rather than raising network bandwidth. A server log saying bind failed plus verified owned conflicting socket plus successful approved restart after removing that conflict can support a causal finding; a single curl error cannot.

Evidence record categories (reuse roadmap): DOCUMENTED behavior; ILLUSTRATIVE invented example; SIMULATED fixture; RECORDED historical data only with provenance; OBSERVED actual admitted run with timestamp, command, exit and scope; CALCULATED result; ESTIMATED planning assumption; HYPOTHESIS; VERIFIED FINDING supported by scoped independent evidence/test; PENDING/BLOCKED. Never convert a missing observation to zero or a hypothesis to a verified cause. The examples below are not actual host incidents.

## 7. Guided incident cases (all SIMULATED)

### Case A — two inference service instances compete for a port

At 10:00:00Z instance A starts and returns healthy JSON on `127.0.0.1:41237`. At 10:00:07Z instance B reports `bind: EADDRINUSE`; a filtered `ss` row identifies A's already verified owned PID. B exits nonzero; the client still receives HTTP 200 from A.

Reasoning: the error occurred at B's bind, not the client's connect. The healthy response may be from the wrong deployment. Alternative: the conflicting socket belongs to a supervisor or another authorized service; PID ownership evidence must match the deployment identity. Compare B's expected endpoint and service configuration to the approved design. If B is an unwanted duplicate, stop only the duplicate through its authorized owner; if B needs a separate endpoint, update its approved configuration and client routing together. Do not kill A merely to free its port. Record original config, rollback and functional service identity. Verify both intended instances and absence of unexpected exposure. The lab in §8 verifies the bind behavior without touching real services.

### Case B — wrong address or address family

A service log reports successful bind to `127.0.0.1:41237`. An authorized client in a separate VM reports refusal at the intended server's private IPv4 address. Server-local health succeeds. No external binding was approved in this scenario.

Reasoning: loopback-only visibility explains why local success does not establish remote accessibility. Alternative: a remote policy reject or incorrect remote address. Verify endpoint selection and namespace with the owner; the server's expected bind policy may intentionally prohibit remote access. If remote access is required, design an authorized service publication path with the network owner; don't switch to wildcard binding or disable a firewall. A separate hypothetical bind failure `EADDRNOTAVAIL` on a retired address points to stale interface configuration, not port collision. A v6-only listener and v4-only client require family-specific checks. Verify approved route from intended client and preserve local access/negative access controls.

### Case C — name lookup failure versus TCP failure

An application log reports temporary name-resolution failure at 10:03:00Z. The same service context's authorized resolver query times out. A historical known-good direct control, preserving identity and approved target address, succeeded. A developer's laptop resolves the name now, but from another network context.

Reasoning: evidence supports a resolver-path hypothesis, not yet a proven broken DNS server. Alternative: incorrect search suffix, stale cached configuration, transient name-service overload or different runtime resolver. Check exact name, configured resolver view and time-correlated owner evidence; avoid replacing names with permanent hardcoded IPs or flushing all caches. Distinguish NXDOMAIN, SERVFAIL and timeout in the supplied resolver records. Ask the resolver owner to correct the scoped record/path if verified; repeat the same name-based application contract, then verify known-good resolution and security policy. No live external DNS negative query is required.

### Case D — deadline after connection, not a connection failure

| Request | Curl exit | Connect (s) | First byte (s) | Total (s) | HTTP | App log |
|---|---:|---:|---:|---:|---|---|
| Baseline | 0 | 0.04 | 0.15 | 0.17 | 200 | completed |
| Incident | 28 | 0.04 | unavailable | 3.00 | none | accepted, waiting on dependency |
| Recovery candidate | 0 | 0.04 | 0.19 | 0.21 | 200 | completed |

The connect phase completed at 40 ms. A total deadline was hit while waiting for a response; the dependency wait log supports investigation but does not by itself prove a specific dependency root cause. Compare the request ID and service state, CPU/memory/cgroup and dependency evidence; slow model initialization, request queue or a proxy deadline may be alternatives. Do not simply extend client timeouts or retry in a loop. If dependency readiness is verified and restored through approved owner action, repeat identical request and body contract; confirm latency against baseline and no new errors. The recovery row alone is insufficient to certify stability.

### Case E — proxy misconfiguration and intermediary responses

A scheduled job reports curl 5; its interactive shell runs successfully. A sanitized configuration comparison shows a different proxy hostname in the job context. Later another job gets HTTP 504 from a gateway with a completed client TCP connection.

Reasoning: these are two distinct symptoms: resolution of the proxy versus gateway waiting for upstream. Inspect approved proxy settings, job identity, time and gateway logs. Alternative: resolver view differs even with identical proxy name; 504 may come from another gateway. Correct only the intended job's approved proxy configuration and verify it via the sanctioned path. Do not bypass enterprise proxies or log credentials. Confirm both transport and application outcome, plus unaffected jobs. A gateway 504 does not establish target host CPU or network utilization.

### Case F — TCP and HTTP succeed but the model is not ready

A mock service listens and accepts local requests. `/wrong` returns HTTP 404 with curl exit 0. `/health` returns HTTP 200 with body `{"status":"loading"}`. The approved contract requires `status=ok`. After a simulated model readiness event, `/health` returns 200 and `{"status":"ok"}`.

Reasoning: first correct the route only if the requested endpoint was wrong; then validate readiness separately. Alternative: wrong virtual host or a proxy returning its own response; compare identity and service logs. A real model deployment would additionally need a small approved functional inference with expected output, not a GPU utilization check alone. Here JSON contract is the only functional requirement. Avoid expensive requests, repeated polling or restarts while a legitimate initialization is progressing. Document the time of readiness and any unresolved dependency uncertainty.

## 8. Guided practice: owned loopback listener and controlled negative tests

### 8.1 Admission and boundaries (mandatory)

Use a disposable local single-user Linux VM with ordinary non-root account, console access, authorized private writable workspace, and no unrelated listeners or workloads. Keep networking disconnected from external networks for this exercise; loopback must be enabled and localhost resolution must be approved as local-only. If those conditions or the Stage 00 G3/G4 gates fail, use §7 and §8.5 only. A shared server, root shell, production host, VPN-connected workstation or unapproved container is not an admitted lab. No sudo, firewall edits, route modifications, public bindings, port scans, external DNS queries or paid APIs. Do not induce a network outage or real timeout. Check available RAM/cgroup headroom, disk and inode headroom (>64 MiB writable free space; enough inodes) and owner resource limits first. Keep workload plus artifacts well below 8 MiB each; three sequential HTTP requests, one temporary listener, one temporary bind socket, one collector at a time, no concurrent load. The finite helper runs under a 20-second supervisory bound (network fixture setup/cleanup, not a CPU stressor); each curl request has 1 s connect and 3 s total limits. Stop on unexpected errors, permission or identity ambiguity, unexpected listening address, new resource pressure, loss of isolation or evidence disclosure. Use a stricter owner budget if needed; otherwise conceptual path. No artificial network timeout is induced.

First prefer the previously approved Module 04 mock if it already implements the same contract and ownership/cleanup controls. Its actual implementation may differ; do not assume it can accept a second bind or be stopped safely. The following self-contained supplied Python helper is an alternative for the exact lab workflow; it is not a Python programming lesson. Read its logic before running. It creates a numeric loopback-only TCP listener, serves two tiny fixed JSON responses, closes the socket, and tries a third negative request. It does not need internet, a GPU or packages beyond the listed tools. Use a trusted installed Python 3, curl, iproute2 (`ss`), getent and coreutils (`timeout`). If jq is available use it for independent validation; the helper also validates JSON with Python's standard library. Confirm local help/version output in private notes. Do not install tools in this exercise.

### 8.2 Prepare a private workspace

Run in a new dedicated ordinary-user Bash shell from the already admitted writable directory. If a precondition fails, stop and use fixtures. Never use an unknown directory as a deletion target.

```bash
if [ "$(id -u)" -eq 0 ]; then printf 'Refuse root lab\n' >&2; exit 1; fi
umask 077
for tool in python3 curl ss getent timeout mktemp; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
done
pwd -P
df -Pk . && df -Pi . && free -h || exit 1
# Manually confirm admission and headroom before continuing.
```

After manual confirmation:

```bash
LAB=$(mktemp -d "$PWD/linux05-40.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'Private workspace: %s\n' "$(pwd -P)"
date -u +%FT%TZ
# Only in the approved offline VM with localhost configured locally:
timeout 3s getent hosts localhost
lookup_rc=$?
printf 'localhost_lookup_exit=%s\n' "$lookup_rc"
# A missing lookup or timeout is a separate observation. Stop and investigate.
[ "$lookup_rc" -eq 0 ] || exit 1
```

Record the local lookup result and its scope. It proves neither DNS-server operation nor application readiness. You may inspect `ip -brief address show lo` and `ip route get 127.0.0.1` in the admitted VM. No external address is needed. An output with ::1 alone is not a test of IPv4 connectivity. The helper will use 127.0.0.1 explicitly.

### 8.3 Supplied bounded helper (save as `mock40.py` inside that new workspace)

The code is provided as a fixture, not required programming knowledge. It uses only a private listener and finite requests. Python manages the owned sockets itself rather than signaling a PID. The filtered `ss` probe corroborates the port; if process info is missing, record ownership visibility as pending. The fixture's own socket identity is independently known inside the helper. The watchdog is a last-resort bound, not a guarantee against every host failure; if it fires, record incomplete exercise and check only the owned lab state. In an admitted offline disposable VM the post-close port race is minimized, not eliminated; if any new listener appears, do not probe it.

```python
import datetime
import errno
import json
import os
import re
import socket
import socketserver
import subprocess
import threading
from http.server import BaseHTTPRequestHandler
from pathlib import Path

if os.getuid() == 0:
    raise SystemExit("Refuse root lab")

HOST = "127.0.0.1"


def stamp():
    return datetime.datetime.now(datetime.timezone.utc).isoformat()


class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.0"

    def setup(self):
        self.request.settimeout(1.0)
        super().setup()

    def do_GET(self):
        ok = self.path == "/health"
        payload = json.dumps({"status": "ok" if ok else "not_found"}).encode()
        self.send_response(200 if ok else 404)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(payload)))
        self.end_headers()
        self.wfile.write(payload)
        print(stamp(), "served", "health" if ok else "wrong-path", flush=True)

    def log_message(self, *_args):
        pass  # only synthetic event labels above, no request data


class PrivateServer(socketserver.TCPServer):
    allow_reuse_address = False
    allow_reuse_port = False


def listener_rows(port):
    result = subprocess.run(
        ["ss", "-H", "-ltnp", "sport = :" + str(port)],
        capture_output=True, text=True, timeout=2, check=False,
    )
    if result.returncode != 0:
        raise RuntimeError("Filtered ss failed; stop, record unavailable")
    return result.stdout.strip()


def probe(port, path, label):
    # Fixed numeric loopback URL, no redirects or retry, no user config.
    body = Path(label + ".json")
    if body.exists():
        raise RuntimeError("Use a fresh workspace")
    result = subprocess.run([
        "curl", "-q", "--noproxy", "*", "--proto", "=http",
        "--connect-timeout", "1", "--max-time", "3",
        "--silent", "--show-error", "--output", str(body),
        "--write-out", "%{http_code} %{time_connect} %{time_starttransfer} %{time_total}",
        "http://" + HOST + ":" + str(port) + path,
    ], capture_output=True, text=True, timeout=4, check=False)
    print(stamp(), label, "curl_exit=", result.returncode,
          "http/connect/first_byte/total=", result.stdout.strip(), flush=True)
    if result.stderr:
        print("synthetic client stderr:", result.stderr.strip(), flush=True)
    fields = result.stdout.split()
    status = fields[0] if fields else None
    return result.returncode, status, body


# OS assigns a free port while socket remains owned; no pre-scan.
with PrivateServer((HOST, 0), Handler) as server:
    address, port = server.socket.getsockname()
    if address != HOST or not 1 <= port <= 65535:
        raise RuntimeError("Unexpected address/port; stop")
    print(stamp(), "owned PID", os.getpid(), "endpoint", address, port, flush=True)
    rows = listener_rows(port)
    if len(rows.splitlines()) != 1 or f"{HOST}:{port}" not in rows:
        raise RuntimeError("Listener evidence ambiguous; stop")
    print("filtered listener:", rows, flush=True)
    reported_pids = {int(value) for value in re.findall(r"pid=(\d+)", rows)}
    if reported_pids and reported_pids != {os.getpid()}:
        raise RuntimeError("Listener owner evidence conflicts; stop")
    if not reported_pids:
        print("PENDING: ss PID attribution unavailable or different format", flush=True)
    # A second ordinary exclusive TCP bind to our exact owned endpoint.
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as second:
        try:
            second.bind((HOST, port))
        except OSError as exc:
            if exc.errno != errno.EADDRINUSE:
                raise
            print(stamp(), "second bind: EADDRINUSE (expected)", flush=True)
        else:
            raise RuntimeError("Unexpected second bind success; stop")
    worker = threading.Thread(target=server.serve_forever,
                              kwargs={"poll_interval": 0.1}, daemon=True)
    worker.start()
    try:
        rc, status, body = probe(port, "/health", "healthy")
        if rc != 0 or status != "200" or json.loads(body.read_text()) != {"status": "ok"}:
            raise RuntimeError("Health contract failed")
        rc, status, body = probe(port, "/wrong", "wrong")
        if rc != 0 or status != "404" or json.loads(body.read_text()) != {"status": "not_found"}:
            raise RuntimeError("Expected negative HTTP contract failed")
    finally:
        server.shutdown()  # called from main thread, not serve_forever thread
        worker.join(timeout=1)
        if worker.is_alive():
            raise RuntimeError("Worker cleanup not verified")
# Context manager closes the listening socket; handler has finished.
if listener_rows(port):
    raise RuntimeError("A listener still exists or port reused; stop without probing")
print(stamp(), "listener absent after close", flush=True)
rc, status, _body = probe(port, "/health", "closed")
if rc != 7 or status != "000":
    raise RuntimeError("Refusal expectation not confirmed; investigate without retry")
if listener_rows(port):
    raise RuntimeError("Unexpected listener after negative test")
print(stamp(), "three tests completed; owned listener closed", flush=True)
```

The helper uses a single serving thread and a maximum of three sequential curl requests, with two served while the socket is open. `serve_forever` is stopped in `finally`; the context manager closes the listening socket; subprocesses have explicit timeouts. The wrapper below supplies a final external time bound. Do not extend this server to a public listener or use it for production. A race after closing the socket is possible; the lab requires a dedicated single-user offline VM with no competing port allocators. If this cannot be established, skip the post-close live probe and analyze its simulated counterpart instead. `curl` 7 with `000` is compatible with refusal, but verify its stderr reports refusal before labeling `ECONNREFUSED`; other connection failures remain hypotheses. The code intentionally stops on mismatch rather than retrying.

Run only after confirming the file is the supplied fixture and admission still holds:

```bash
# Verify source contents before invocation; do not paste untrusted Python.
sha256sum mock40.py > fixture.sha256 || exit 1
python3 -m py_compile mock40.py || exit 1
# py_compile creates a private __pycache__; retain or remove only known entries later.
LC_ALL=C timeout 20s python3 -u mock40.py > run.log 2>&1
run_rc=$?
printf 'helper_exit=%s\n' "$run_rc"
cat run.log
[ "$run_rc" -eq 0 ] || { printf 'Incomplete: inspect own lab, no retry\n' >&2; exit 1; }
sha256sum -c fixture.sha256 || exit 1
if command -v jq >/dev/null; then
    jq -e 'type == "object" and .status == "ok"' healthy.json &&
    jq -e 'type == "object" and .status == "not_found"' wrong.json || exit 1
else
    printf 'Independent jq check pending; helper JSON checks are not a jq execution\n'
fi
```

`timeout` supervises only the newly launched owned fixture and normally requests termination with TERM when its deadline expires; it is not a guarantee of termination for every kernel wait. No forced signal is requested in this exercise. Do not manually issue `kill`, `pkill`, or restart services. If an interruption leaves ambiguous state, stop and use VM console recovery with the owner rather than killing processes by port. The fixture uses no real service files, no credentials and no real customer traffic. `py_compile` checks syntax, not behavior; `sha256sum -c` checks fixture bytes, not security or correctness. The `cat` log is only the private synthetic output; do not publish actual addresses or process IDs without sanitization.

### 8.4 Interpret expected results and verify cleanup

ILLUSTRATIVE only, not actual observations:

| Event | Expected evidence |
|---|---|
| Local lookup | `getent` exit 0 and one or more local address records; no external DNS claim. |
| Owned socket | One matching LISTEN row for the assigned numeric loopback address; helper PID and optional corroborating ss PID. |
| Duplicate bind | `EADDRINUSE` while first owned socket remains open. |
| Healthy request | curl 0, HTTP 200, valid `{"status":"ok"}`. |
| Wrong route | curl 0, HTTP 404, valid `{"status":"not_found"}`. |
| Shutdown | Context closes socket; filtered LISTEN row absent; helper exits normally. |
| Negative request | curl 7 and no HTTP response (`000`); examine stderr for refusal; no body required. |

Do not copy these as observed measurements. Record actual UTC timestamps, tool versions, endpoint scope (redact exact port/PID in shared report), exit codes, status/body, timing fields and deviations. The health result, wrong-route result and closed-port result are distinct tests, not three equivalent performance trials. Do not compute performance improvement across them. For a repeatability study, an admitted learner may perform a fresh run under comparable conditions, max three runs with fresh workspaces and the same limits, no concurrent experiments. Use only corresponding healthy-request timings, report median/range and observer limitations. The helper logs and queries socket state outside the measured transfers; logging, scheduler activity and the local curl process still contribute overhead. Keep the collection method constant, and do not infer host capacity from these tiny transactions. No production performance conclusions.

After the helper exits, verify it reports owned socket closed and no matching LISTEN row; if unavailable or changed, mark pending. TIME_WAIT can remain temporarily and is not a listening socket or proof of leaked process. Do not scan unrelated ports. Retain only private evidence needed for review. List known workspace files and `__pycache__` entries before cleanup. Remove only verified individually created artifacts (`mock40.py`, `fixture.sha256`, `run.log`, `healthy.json`, `wrong.json`, possibly `closed.json` and the exact generated `.pyc` if present) after inspection; use `rmdir` for known empty subdirectories and workspace, never recursive deletion. If the helper failed, evidence first, cleanup only known owned resources, and record the failed gate. No system configuration has changed, so rollback is closing owned sockets/removing known fixtures, not modifying a real network. A healthy original service elsewhere must not be affected.

### 8.5 Alternative path if live execution is blocked

Use the following simulated mini-fixture and §7 cases. It models the guided workflow and is not a recorded execution:

```text
2026-01-01T10:00:00Z mock PID=P endpoint=127.0.0.1:41237 LISTEN
2026-01-01T10:00:01Z second bind EADDRINUSE
2026-01-01T10:00:02Z health curl=0 http=200 body={"status":"ok"}
2026-01-01T10:00:03Z wrong curl=0 http=404 body={"status":"not_found"}
2026-01-01T10:00:04Z owned listener closed; filtered ss empty
2026-01-01T10:00:05Z client curl=7 http=000 stderr=connection refused
```

Explain each line, identify the failure layer and why health and 404 differ despite same curl exit, then state which evidence would independently confirm ownership and cleanup. Mark live socket creation, ownership, actual binding, actual curl behavior and cleanup as PENDING. The roadmap's Fixture C also contains a client refusal after a failed service launch: 10:00:05Z synthetic config points to an absent fixture path; 10:00:06Z service exits 1; 10:00:07Z client reports refusal; 10:00:10Z inventory shows no listener and the owned path check fails. Restoration at 10:00:15Z is followed by expected JSON at 10:00:16Z and five successful health checks at 10:00:20Z (all SIMULATED). This supports a missing-path launch failure, not a port conflict. A client-only line cannot establish bind failure or root cause. Use the service timeline in lesson 41 to corroborate. Conceptual completion does not grant the live gate.

## 9. Evidence, remediation and real-world engineering applications

### Evidence worksheet

| Field | Record |
|---|---|
| Intent and scope | Approved endpoint, protocol, client/server identity labels, namespace, address family, proxy policy and expected health contract. |
| Environment | Linux distribution/kernel, tool versions, VM/container context, resource headroom, admission owner; omit private identifiers in shared report. |
| Baseline and conditions | Same request, deadline, input, route and service version; sample count and measurement method. |
| Symptom | UTC interval, request ID, curl exit, HTTP code, JSON contract and last confirmed phase. |
| Listener evidence | Filtered socket state/address, owned PID verification method, exit status and limitations. |
| Resolver/routing evidence | Approved scoped lookup, selected route and unavailable fields; no credentials. |
| Hypotheses | Strongest candidate, at least one alternative, evidence for/against, discriminating test. |
| Change and rollback | Authorized smallest action, original value, recovery owner, stop condition and restore plan. |
| Verification | Same positive contract, appropriate negative case, comparable timing, no new failures/exposure, cleanup. |
| Evidence labels | Observed, simulated, calculated, hypothesis, verified finding or pending; actual raw data private. |

When recommending a correction, state the layer and responsible owner. Port conflict: reconcile deployment config or authorized duplicate process. Wrong bind: restore approved address or service publication, not broad exposure. Name failure: fix approved record/resolver configuration through its owner. Timeout: examine actual completed stages and dependency/resource evidence before changing client deadlines. HTTP error: fix route, readiness or app configuration only after checking responder identity. Preserve security controls and original values. Validate backup/rollback procedures before real changes; this lesson changes no system config. If the fix fails or opens unintended access, revert through the approved plan and escalate. Success means verified useful work and preserved policy, not a successful restart command.

| Discipline | Application and trade-off |
|---|---|
| Software/backend | Diagnose service startup/HTTP routing; avoid masking app errors with retries or arbitrary permission grants. |
| Data engineering | Resolve database/broker/object-storage connectivity using approved test paths; a worker timeout may be dependency latency, not compute. |
| DevOps/SRE/platform | Preserve service identity, network policy and evidence; correlate readiness and deployment changes. Detailed incident command later. |
| ML/MLOps/AI infrastructure | Separate model-server readiness, dataset transfer, dependency and GPU compute constraints; no GPU purchase needed for diagnosis. |
| GenAI/agent engineering | Distinguish provider resolution, gateway errors, application deadline and agent tool failure; bound retries and protect secrets. |
| Cloud/distributed systems | Guest/namespace observations do not prove cloud network policy, upstream availability or all replicas; escalate cross-layer ownership. |
| Full-stack/solution engineering | Compare client and service context and report functional health rather than only socket reachability. |

**ESTIMATED / CALCULATED cost example:** suppose an illustrative inference VM costs ₹120 per hour and 15 minutes of avoidable failed deployment leaves it allocated but unable to serve. Direct allocated-compute cost = ₹120 × 15/60 = ₹30 (assumes per-hour prorating, no other charges). Three such events = ₹90. This is not a provider quote or observed savings. Faster detection may reduce idle compute only if resources can actually be released or work recovered; do not cut timeouts so aggressively that valid requests fail. Increasing deadlines can hold sockets/workers longer; uncontrolled retries can amplify congestion and duplicate non-idempotent actions. High request throughput or GPU activity cannot compensate for incorrect responses. Choose reliability and useful completed work as the primary outcome.

### Common mistakes to avoid

- Using `localhost` from the wrong host/namespace; treating `0.0.0.0` as a client destination.
- Killing the process that happens to own a port; enabling reuse or wildcard binding without approval.
- Treating `getent` success as proof of DNS or service health; changing resolver settings based on one query.
- Declaring a firewall fault based on a timeout, or a server failure based solely on a client refusal.
- Treating HTTP 200, curl exit 0 or a listener as sufficient readiness evidence.
- Disabling TLS validation, proxy policy or security rules to get a response.
- Measuring curl's cumulative stages as independent additive times, or comparing different request inputs and contexts.
- Recording unknown measurements as zero, using invented logs as observations, or claiming a root cause from correlation.

## 10. Independent practice (attempt before asking for solutions)

Do not execute unapproved remote tests. Use simulations for all external, firewall and proxy scenarios. For practical variations use a new admitted workspace and the supplied bounded helper; no extra network calls beyond its three requests in a run.

1. A server reports `EADDRINUSE` but `ss -ltn` in your container has no matching row. List three scope/state/ownership explanations and a safe test that distinguishes two of them.
2. An app resolves a name via its own resolver but getent returns 2 in your login shell. Explain why these are not necessarily contradictory and what context evidence is needed.
3. A service listens only at ::1; a client calls 127.0.0.1. Draw the two endpoint scopes and propose a test and an authorized corrective path without wildcard exposure.
4. A client records `time_namelookup=0.015`, `time_connect=0.065`, `time_pretransfer=0.070`, `time_starttransfer=0.470`, `time_total=0.550` seconds for one direct fresh HTTP request. Calculate stage increments in milliseconds. Explain what cannot be inferred about server CPU time.
5. Given simulated curl exits 0, 7, 28, 0, 6 and HTTP results 200, none, none, 404, none, with the first response's JSON contract satisfied, calculate successful fraction and classify first failing layers. State why 28 alone is ambiguous.
6. A gateway returns 504 after 2 seconds; server logs show no matching request ID. Form two competing hypotheses, request safe owner evidence, and explain why increasing curl's deadline is not sufficient.
7. In an admitted lab repeat §8 in a new workspace; independently explain the bind evidence and verify JSON/status/cleanup without copying expected results as observations. If not admitted, analyze §8.5 and mark live gate pending. Record one potential observer effect.
8. Write a one-page recovery note for an inference host whose process listens but readiness is degraded. Include precise test contract, authorized remediation, rollback, comparison, negative regression check and remaining uncertainty. Do not use real model or customer data.

## 11. Mastery verification and next handoff

The following proposed lesson-specific gates supplement, not replace, the roadmap's stage gates. Complete the theory and evidence worksheet; defend the diagnostic chain without notes. No numerical pass mark is imposed by this file. Any unsafe action, fabricated evidence, unverified owner or weakened security control is a veto. If an answer fails, revisit the corresponding section and redo an independent variation.

| Gate | Acceptance evidence |
|---|---|
| Concepts | Explain bind, name resolution, refusal, deadline, HTTP status and health separately; distinguish address family and namespace. |
| Tool selection | Choose filtered ss, process identity, getent and bounded curl, with limitations and exit semantics. |
| Quantitative reasoning | Calculate elapsed-stage increments and success/error fractions with correct units/denominator and caveats. |
| Diagnostic reasoning | At least two hypotheses for unfamiliar case, one discriminating safe test, no unwarranted causal claim. |
| Practical execution | In admitted VM: owned listener, second bind EADDRINUSE, correct positive and negative contracts, closure and post-close outcome. If unavailable: PENDING, not waived. |
| Recovery/evidence | Document minimal approved fix, rollback, functional/performance comparison, regression check, cleanup and uncertainty. |
| Independent defense | Explain your own outputs and alternative case without pre-supplied answers; protect identifiers and security boundaries. |

This lesson feeds [Lesson 41](41-systemd-failed-service-and-log-correlated-troubleshooting.md), [Lab 07](../Labs/07-troubleshoot-failed-service-and-port-conflict.md) and [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md). Reuse the scoped listener/health evidence and failure classification for service logs, incident timelines and later inference performance investigation. Do not proceed to service mutation or production incident work merely because this conceptual lesson is complete.
