# SSRF and Safe HTTP Clients

**Lesson:** 17.06 | **Module:** 17-Secure-Python-Coding | **Subcategory:** SC04-Network-Request-Security  
**Curriculum:** 02-Python Programming & DSA / 01-Programming & Computational Thinking / C05-Software Quality, Security and Production Engineering  
**Sequence:** Category position 26/69; module position 10/18 (scheduled inventory).  
**Baseline:** Python 3.13 | **Suggested study time:** 3–5 hours for reading and guided work, plus independent exercises and remediation.  
**Scope:** Application-level outbound HTTP request safety; local simulated transport, no live network exercise.

## 1. Purpose, prerequisites and learning outcomes

A Python program can receive an ordinary request, contact another service and return a result. That simple pattern appears in data ingestion, ML model registries, document-processing pipelines and AI-agent tools. The important security question is not just whether the HTTP client can communicate: it is **who decides where the program communicates, with what authority and within what budget**.

Earlier lessons taught you to separate untrusted values from SQL grammar, file paths and process arguments. This lesson applies the same design principle to outbound network requests. You will first understand the security boundary and then implement a small report client whose caller selects a business operation, not a network destination.

### 1.1 Entry requirements

| Curriculum dependency | Required capability | Revision if missing |
|---|---|---|
| Computer Fundamentals / networking, processes and OS | Explain a client, server, socket, IP address, port and process permission | Revisit networking and process basics; draw a request from one process to another |
| M06 validation and resource management | Explicitly reject invalid input; explain exception propagation and `with` | Write a function that rejects invalid types and a context-managed resource |
| M07 CLI, configuration, structured data | Distinguish config from request data; interpret text and bytes | Explain environment settings and UTF-8 byte length |
| M09 testing and systematic debugging | Use fixtures, parametrization, `pytest.raises`, spies and negative tests | Test a function with an accepted and rejected input; check that rejection does not invoke a dependency |
| M14 HTTP client and networking preview | Know request method, URL, headers, status, body and client lifecycle | Read a fictional request/response on paper; review M14.15 and M14.19 |
| M17.01, .08, .10 | Trace source → validation → sensitive sink; assign controls and bounded work | Draw a trust-boundary diagram and specify a byte budget |
| M17.02, .05, .11 | Know safe parsing limits, credential scope and safe diagnostic reporting | Explain why an upstream response and its diagnostic message remain untrusted |

M11 typing and M16 dependency boundaries are helpful but not required for advanced treatment here. M18 retries/overall deadlines, M19 asynchronous networking and the later network/platform security disciplines own their respective deeper implementations.

**Readiness diagnostic (answer without AI):** (1) Is a syntactically valid URL necessarily an authorized URL? (2) Is the address a client connects to always the same thing as the DNS hostname supplied by the application? (3) Can an authenticated user request an operation they are not permitted to perform? (4) What does a test double prove if it replaces the entire function under test? (5) What is the difference between the size of a byte stream and the length of decoded text? Revisit the preceding lessons if you cannot explain each distinction in your own words.

### 1.2 Competencies

After completing the lesson and its independent work you should be able to:

- Identify outbound HTTP requests as sensitive operations and explain SSRF in terms of an application's network authority.
- Distinguish URL parsing, destination validation, authorization, DNS resolution, network enforcement and TLS identity verification.
- Prefer business identifiers mapped to approved request metadata; describe why arbitrary URL-fetching features require substantially stronger architecture.
- Account for schemes, hosts, ports, paths, redirects, proxy configuration, IPv4/IPv6 addressing and changing DNS answers without confusing syntax checks with security guarantees.
- Configure an HTTP client with explicit timeouts, verified TLS settings, disabled automatic redirects and a reviewed environment policy.
- Bound response consumption, validate response metadata, reject unsupported encodings, translate expected failures into safe errors and close resources.
- Design positive, negative, boundary and failure tests using HTTPX MockTransport; distinguish what the mock can and cannot establish.
- Explain remaining risks and produce an engineering evidence packet before advancing.

### 1.3 Safety and study method

Read §§2–5, predict the behavior of the examples, implement and test §6, challenge one control in a disposable copy, and complete §8 without copying solutions. All hostnames in executable activities end in `.invalid` and are fictional identifiers. The lab always uses a trusted in-memory mock transport. No real DNS lookup, socket, HTTP request, cloud metadata access, internal-service request, proxy connection, port probing or scanning is required or permitted. Do not substitute real endpoints or credentials, even if you think an endpoint is public. Do not run tests against a production or shared environment. Use an unprivileged account and a private temporary workspace. Only tiny synthetic fixtures are needed; no cloud account or paid API is necessary.

The security requirement is to prevent unauthorized requests, not to demonstrate an attack against a service. For every risk described, use diagrams and a harmless simulated response to reason about defensive behavior. The existence of an educational mock does not authorize real security testing.

## 2. From an HTTP request to an application security boundary

### 2.1 Revise the request/response model

An HTTP client is software that sends a request to an HTTP server and receives a response. HTTP defines the structure and meaning of messages; HTTPS uses a TLS-protected connection to transport those messages. A URL describes the resource addressed by the request. A method describes intended semantics (for example, GET to retrieve a representation). Headers carry metadata and sometimes credentials; the response includes a status code, headers and potentially a body.

Consider this imaginary message pair. It is a paper example, not a command to execute.

```text
Request:  GET /v1/count
Host:     reports.example.invalid
Accept:   text/plain

Response: 200 OK
Content-Type: text/plain
Content-Length: 9

reports=3
```

The text `reports=3` consists of nine ASCII bytes. The application's business result might be a string representing a count. At the HTTP boundary, the result first arrives as untrusted protocol information and bytes. A response status of 200 is a statement from the remote service, not proof of authorization, correct content or safe resource usage.

A typical direct HTTPS request (conceptual sequence, assuming no existing reusable connection or proxy):

```text
Application chooses method and destination
    ↓
HTTP library parses URL and prepares headers
    ↓
Resolver supplies address candidates for hostname
    ↓
OS establishes a connection to an address and port
    ↓
TLS authenticates the server for the intended hostname
    ↓
HTTP request is sent; response headers and body arrive
    ↓
Application checks status, metadata and content
    ↓
Connection/response released or returned to pool
```

Actual clients may reuse a connection, use a proxy or have a different resolver/transport implementation. These variations are important because a destination check at one layer does not necessarily bind the behavior of every later layer.

### 2.2 Essential vocabulary

| Term | Meaning in this lesson |
|---|---|
| Origin | Scheme, hostname and effective port considered together; path is not part of origin |
| Destination | The intended endpoint and the actual network peer; these are related but not identical |
| DNS resolution | Translating a hostname into one or more address candidates; may involve caches, aliases and separate resolvers |
| Egress | Outbound network communication from an application or network segment |
| Proxy | Intermediary that receives or forwards requests; may resolve and connect on behalf of a client |
| Trust boundary | A transition between actors/components with different authority or trust assumptions |
| Allowlist | An explicitly enumerated set of permitted values or operations |
| SSRF | Server-side request forgery: insufficient restrictions allow upstream input to influence an unintended server-side request |
| Confused deputy | An authorized component is induced to use its own authority for an unauthorized caller's purpose |
| Redirect | A response that may instruct a client to make another request to a different resource |
| TLS verification | Checking a peer's certificate against trusted roots and the requested server identity; not a business permission check |
| Timeout | A limit on a waiting phase or operation, depending on the API |
| Deadline | A total elapsed-time budget measured from a defined start |
| Transport | The HTTP client component that actually handles request transmission; here replaced by an in-memory test double |

### 2.3 What SSRF is and why it matters

Suppose a report service can communicate with an approved report provider. An upstream user has permission to retrieve their report but not to choose the provider's network address. If the service accepts a raw destination instead of a report identifier, it may make a request using capabilities that the user does not possess: different network reachability, service identity, credentials, or access to trusted infrastructure.

```text
Caller (limited permissions)
        |
        | report request, potentially untrusted destination
        v
+--------------------------+    service has network access
| Python report service    |---------------------------------+
|   outbound HTTP client   |                                 |
+--------------------------+                                 v
        | intended path                            Unintended destination
        v                                          (conceptual, no access)
Approved report provider
```

The problem is the transfer of decision-making authority. A program may be allowed to communicate with certain services as part of its normal job, but that does not mean its users should be allowed to direct that communication. Confidentiality can be affected if the response is exposed; integrity can be affected if requests invoke state-changing operations; availability can be affected by expensive, slow or repeated calls. Even when the application never returns response contents, request generation itself can have consequences. Do not assume GET makes every target operation harmless: the target service may implement its semantics incorrectly or a GET may disclose data.

SSRF is distinct from a browser-side request, CSRF and SQL injection. The common idea with injection is that untrusted data crosses a boundary and influences a sensitive interpretation or operation. For SSRF, the security-sensitive choice is often where and how a backend communicates. It need not involve executing an operating-system command. A firewall that blocks incoming external traffic does not automatically prevent an authorized internal application from making outbound requests.

### 2.4 Where untrusted network request choices originate

Examples include a CLI option, API body, form field, uploaded manifest, webhook configuration, job queue payload, plugin output, database record from an untrusted source, search result, retrieved document and LLM-generated tool argument. A stored URL is not trusted simply because it is now in a database. A service-to-service message still requires a contract and sender authorization. Treat a redirect target and the returned response metadata as new untrusted information even if the original destination was approved.

An AI agent may produce `{"report_id": "count"}` or propose a URL in a tool call. The generated JSON is not proof that the caller is authorized. The application must own the tool's permitted operation catalog and network policy. A model's instructions are not a replacement for an authorization or egress control.

### 2.5 The layered defensive architecture

```text
[Untrusted caller payload]
        |
        | TB1: application input
        v
[Validate operation identifier] -> reject before client creation
        |
[Authorize operation using verified caller context] -> reject
        |
[Trusted operation → fixed method + origin + path mapping]
        |
        | TB2: request construction, credentials
        v
[Client policy: no automatic redirects, approved TLS/proxy settings,
 bounded timeouts, no arbitrary caller headers]
        |
        | TB3: actual network boundary (production only)
        v
[Default-deny egress / approved proxy / authorized network path]
        |
[Approved service]
        |
        | TB4: untrusted response
        v
[Check status + media + encoding + size; consume stream safely]
        |
        | TB5: downstream application and diagnostic boundaries
        v
[Return validated result or stable error, close resources]
```

In the lab the TB3-to-service portion is replaced by MockTransport; it is a deliberate simulation, not a deployed network control. Each layer answers a different question. Validating `report_id` answers whether the operation exists, authorization answers whether this caller may use it, the mapping answers what request the application intends, and egress controls answer which connections are actually possible. Response validation answers whether returned bytes conform to the selected business protocol. These controls complement one another rather than cancel the need for the others.

## 3. URL parsing, addressing and destination policy

### 3.1 What a URL contains

For a known fictional constant:

```text
https://reports.example.invalid:443/v1/count?format=text#section
|scheme|       hostname       |port|  path  | query     |fragment
```

The authority can also include user information; a secure integration generally has no reason to permit credentials in a caller-supplied URL. A fragment is normally not sent as part of an HTTP request target. Paths and queries select resources within an origin and therefore still require policy. A single host can serve many resources with different permissions.

`urllib.parse.urlsplit()` separates a URL into components. `hostname` and `port` are derived properties; accessing the port can raise a `ValueError` for malformed values. Parsing does not validate a network destination, determine authorization, perform DNS resolution or establish a connection. Different libraries can normalize and interpret URL strings differently; do not compare one parser's view to an unrelated transport's assumptions and call the result a proof. Python's URL parsing behavior also changes across releases, so validate the supported environment and use a single approved representation.

The following standalone **offline** example only inspects a fixed synthetic URL and address literals, without resolving anything. Save it as `address_demo.py` in the temporary lab folder.

```python
from ipaddress import ip_address, ip_network
from urllib.parse import urlsplit

parts = urlsplit("https://reports.example.invalid:443/v1/count?format=text")
print(parts.scheme, parts.hostname, parts.port, parts.path, parts.query)
# Arithmetic only: these are example/documentation addresses, not targets.
subnet = ip_network("192.0.2.0/24")
print(subnet.num_addresses)
print(ip_address("192.0.2.7") in subnet)
print(ip_address("2001:db8::1").version)
```

Expected output:

```text
https reports.example.invalid 443 /v1/count format=text
256
True
6
```

Walkthrough: `urlsplit` returns a structured representation, and the `.hostname` property gives the parsed host without port. `ip_network` represents an address range; `num_addresses` is a count of addresses, not a count of active hosts. Membership is an arithmetic comparison, not a network operation. The IPv6 example returns the address family's version. None of these operations certifies the fictional URL or makes it reachable.

### 3.2 Scheme, hostname, port and resource selection

A destination policy should be explicit about which schemes are allowed. In this lab HTTPS is the only scheme present in the application-owned mapping. In a real design, even HTTP may be prohibited for sensitive calls because it lacks TLS protection. A general URL parser can recognize schemes that are not acceptable to a particular HTTP integration; recognition does not mean permission.

For a fixed provider, use an exact origin allowlist controlled by trusted configuration. If a product genuinely needs to validate a hostname, use a consistent canonical representation under a reviewed hostname policy (including case, IDNA/Unicode and trailing-dot handling), compare exact allowed hostnames, restrict ports, reject user information and unintended URL components, and enforce path/method permissions. Do not rely on substring matching, arbitrary suffix checks, search-and-replace sanitization, prefix matching or removing punctuation. A hostname can be valid and still not be your service. A correct scheme and host still do not authorize every path or query.

**Preferred strategy:** accept only known business operations rather than arbitrary destinations. Example contract:

| Request operation ID | Fixed method | Fixed origin | Fixed path |
|---|---|---|---|
| `summary` | GET | `https://reports.example.invalid` | `/v1/summary` |
| `count` | GET | Same | `/v1/count` |
| Any other value | Reject | No request | None |

The entire URL is constructed from application-owned constants, not string concatenation with user input. The caller cannot supply a URL, override `Host`, choose an alternate HTTP method, add query parameters, specify a proxy, or provide a redirect target. If later you need a date or filter, define the allowed shape and semantic range and pass it as a structured query parameter on a fixed endpoint. Parameter encoding prevents ambiguity in that context; it does not determine whether the selected operation is authorized.

Trade-off: a fixed catalog is less flexible than accepting any URL, but it has a small, understandable security surface and simple tests. When a new provider is required, add an explicitly reviewed mapping and tests rather than widening the interface silently.

### 3.3 IPv4, IPv6 and network-range awareness

IPv4 uses 32-bit addresses; IPv6 uses 128-bit addresses. A prefix length describes how many high-order bits specify a network. An IPv4 `/24` has 32 − 24 = 8 variable bits, hence 2⁸ = 256 addresses. An IPv6 `/64` has 128 − 64 = 64 variable bits, hence 2⁶⁴ addresses. The mathematical count includes reserved addresses within a particular range; it does not mean they are all assignable, reachable or permitted.

Address classification matters when defining network rules. Loopback addresses address the local host; private/unique-local ranges support non-public networks; link-local ranges are local to a link; multicast addresses address groups; unspecified, reserved, documentation and shared-address space have special purposes. Some systems can also represent IPv4 addresses in IPv6 form. Do not assume that checking one IPv4 private flag covers all non-public or prohibited destinations. IPv6 must receive equivalent policy attention.

| Python concept | Appropriate use | Limitation |
|---|---|---|
| `ip_address(value)` | Parse an IP literal and obtain family and properties | Does not resolve a hostname or authenticate peer |
| `ip_network(prefix)` | Represent an approved or prohibited prefix | Does not establish policy automatically |
| `address in network` | Check membership in a specific same-family network | Does not prove identity or authorization |
| `is_private`, `is_global`, `is_loopback`, `is_link_local`, `is_reserved`, `is_multicast` | Reason about special-purpose classifications | Properties have specific documented semantics, not a universal network policy |

Python 3.13 corrected some `is_private` / `is_global` classifications. There are special cases where the two are not simple opposites (shared address space is one). A globally reachable address may still be unapproved; a private address may be the legitimate destination of a tightly controlled internal application. Classification must be combined with explicit service authorization and network controls rather than turning a single boolean into an SSRF filter. This lesson intentionally does not implement an arbitrary-address filter.

### 3.4 DNS resolution and changing answers

An application typically hands a hostname to a resolver, which supplies address candidates. Several A (IPv4) or AAAA (IPv6) records may exist, and answers can change because of load balancing, service discovery, caching, TTL expiration, DNS administration or an untrusted name's control. The HTTP transport or proxy may do its own resolution independently of application-level validation.

A conceptual failure pattern:

```text
Policy check at time T1 -> sees an approved address
                  (DNS answers may change)
Actual connection at T2 -> may select a different address
```

This check/use separation is related to TOCTOU reasoning from the filesystem lesson. In DNS rebinding, a name's answers can change such that the destination used later is no longer the one assumed by an earlier check. This is why checking a DNS result and then issuing a fresh normal hostname-based fetch is not sufficient by itself. Caching an answer for some time is not a complete security policy either.

A production design that cannot avoid dynamic destinations must involve specialists: define who controls approved names and resolver configuration, evaluate all address candidates against policy, ensure the network connection uses an authorized destination (including proxy resolution and connection reuse), preserve hostname/SNI and certificate verification, and enforce egress independently of the application check. DNS security, certificate identity and routing permission are different assurances. Monitor destination inventory and policy changes. Do not disable TLS or substitute an IP address for a hostname simply to try to force a resolution decision. Doing so can break server identity verification and name-based routing.

No DNS calls are needed in this lesson. You will not implement a custom resolver, a rebinding demonstration or an arbitrary-URL fetcher. Use symbolic `approved-address-A` and `unapproved-address-B` in design diagrams rather than trying to connect to anything.

### 3.5 Fixed destination vs dynamic fetching: design decision

| Requirement | Safer starting design | Remaining responsibility |
|---|---|---|
| Retrieve two known internal reports | Fixed business-operation catalog | Service identity, credentials, network allowlist, response validation |
| Retrieve data for approved customer integrations | Provision connectors through a separately authorized control plane; select a connector ID | Review endpoint ownership and per-tenant permissions, enforce network policy |
| Product requires fetching user-selected external documents | Isolate a purpose-built restricted fetch service with minimal credentials and reviewed outbound policy | Connection-time enforcement, redirects, content safety, quotas, review of abuse and availability |
| Agent needs a web or document tool | Expose constrained tool operations with explicit network and data-use permissions | Validate model arguments and output; approval for sensitive actions; isolate the tool |

The lab focuses on the first case. It is intentionally not a generic `fetch(url)` utility. Production dynamic retrieval is a separate architectural problem, not a beginner exercise that can be solved by adding a few string checks.

## 4. HTTP client defenses and failure mechanisms

### 4.1 Redirects introduce a new request decision

Redirect responses are often used for moved resources, authentication flows and routing changes. A redirect may carry a `Location` header identifying an absolute or relative destination. Relative locations can change the requested resource even if the origin stays the same. Automatic redirect handling delegates a new destination decision to the upstream response.

If the security requirement is one specific approved operation, the simplest policy is to refuse redirects completely. Set `follow_redirects=False` explicitly and reject the whole 3xx class in your business contract. Not every 3xx is an instruction to redirect (304, for example, relates to cache validation); our narrow client accepts only 200 and has no cache-validation protocol. Do not automatically use `response.next_request` or retry the `Location` yourself after disabling auto-follow. A library can prepare next-request metadata even when it does not send it. A malformed location can therefore fail during HTTP client response handling rather than inside your own 3xx branch; translate known HTTP client failures into safe domain errors.

If a production workflow genuinely requires redirection, every hop must independently satisfy the destination and authorization rules, including method, credential and body forwarding policy, network enforcement and an overall hop/time budget. It is more than checking the first URL. For this lab, no redirects are needed; a valid fictional `Location` will cause exactly one mock call and no body processing. We verify that with a spy, not by accessing another service.

### 4.2 Proxies and inherited environment configuration

An HTTP proxy can mediate outgoing connections, possibly resolve the target on behalf of the client, enforce approved destinations, or provide monitoring. A proxy may be part of a legitimate enterprise egress design. But ambient environment variables are another configuration channel: HTTPX normally consults variables such as `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, `NO_PROXY`, `SSL_CERT_FILE` and `SSL_CERT_DIR` for supported behavior. A process environment is neither inherently trustworthy nor a secret vault (M17.11).

For a small direct-client design with explicitly managed settings, `trust_env=False` makes the client ignore supported ambient environment configuration. That also means expected organizational proxy or CA environment settings may no longer apply. Use an explicitly approved proxy and trust configuration where required; never bypass a mandatory enterprise egress route. `trust_env=False` is **not** a firewall, DNS control or sandbox. It does not override all OS routing, transparent intermediaries or a transport that you explicitly supplied. The mock exercise can check this constructor policy, but cannot demonstrate how a real proxy behaves.

### 4.3 TLS certificate verification and credentials

HTTPS protects communication against ordinary passive observation and provides integrity and server authentication when the TLS configuration and trust assumptions are correct. The client validates the certificate chain against trusted certificate authorities, checks certificate validity and matches the requested hostname against the certificate identity. TLS establishes a protected relationship to a named server; it does not authorize a business operation, validate the returned document, or prove the host is an approved business destination. A perfectly valid certificate can belong to an unapproved service.

Use `verify=True` (the normal verified TLS setting) or an explicitly reviewed `ssl.SSLContext` with an approved CA configuration. A private CA or TLS-intercepting corporate proxy requires a documented trust arrangement; do not set `verify=False` to make errors disappear. Client certificates, when used, add client identity at the transport layer but do not replace application authorization.

Credentials require independent policy:

- The application selects the credential only after authorizing the operation and selecting the destination. Scope it to the correct provider, tenant, permissions and lifetime.
- Do not let the caller choose arbitrary `Authorization`, `Cookie`, `Host` or proxy-authentication headers. Avoid forwarding incoming headers wholesale. Avoid placing secrets in URLs, query strings or logs.
- Do not forward a credential to a newly selected origin. With pooled/shared clients, review default headers, cookie storage, authentication state and tenant boundaries. A fresh client per lab call avoids sharing cookies across calls; production pooling needs explicit ownership and isolation.
- Load secrets from a protected source, use verified TLS, rotate and revoke on exposure, and log safe event codes rather than raw requests/responses. Exception chaining and third-party debug logs may still retain sensitive information; suppressing normal display is not memory erasure or complete redaction.

The lab uses one fixed, obviously fictional token solely to illustrate controlled header construction; it is not issued by a real identity provider. No network is contacted. TLS handshake and actual certificate validation are not exercised by MockTransport.

### 4.4 HTTPX APIs and timeout semantics

For the synchronous client, `httpx.Client` owns a transport and potentially a connection pool. Use a context manager or explicit close to release resources. `client.stream(method, url, ...)` is a response context manager that allows reading the body incrementally rather than automatically buffering the entire body. Our code creates the client and owns it, so it closes it; the trusted harness supplies a fresh mock transport per call. Do not reuse that transport across unrelated lifetimes unless its contract permits it.

| Setting / API | Meaning | Lesson policy |
|---|---|---|
| `transport=httpx.MockTransport(handler)` | Passes a request to a local callable and returns an HTTPX response | Mandatory; no real transport |
| `follow_redirects=False` | Do not automatically send redirect requests | Always explicit |
| `trust_env=False` | Ignore HTTPX's supported ambient configuration | Fixed lab policy, not an enterprise default mandate |
| `verify=True` | Request normal verified TLS behavior for an ordinary HTTPS transport | Never disable; no handshake under mock |
| `httpx.Timeout(2.0, connect=1.0)` | Connect phase 1 s; read/write/pool phases 2 s | Small illustrative budgets |
| `client.stream("GET", url, headers=...)` | Context-managed streamed response | No eager body access |
| `response.iter_raw()` | Iterate raw body bytes without HTTP content decoding | Reject compressed content; cap retained bytes |
| `httpx.TimeoutException` | Base class for timeout failures | Map to stable timeout error |
| `httpx.RequestError` | Request-related transport/protocol errors | Map to stable upstream failure; catch more specific timeout first |

Timeouts are not all the same. A connect timeout bounds connection establishment according to the transport's behavior; read timeout concerns waiting for another chunk of data; write timeout concerns sending data; pool timeout concerns obtaining a connection from a pool. Exact behavior depends on the transport and runtime. A read timeout of two seconds is not a two-second end-to-end request limit. A peer can deliver a succession of chunks, each within the permitted wait, while total elapsed duration grows. Other phases and processing time also contribute to total latency.

Illustrative calculation: a response produces five chunks, each arriving after 1.5 seconds. Each gap is less than a 2-second read timeout, yet the five waits total 7.5 seconds. Add 0.5 seconds for connection and 0.2 seconds for processing: illustrative total 8.2 seconds. These are hypothetical numbers, not measured performance. A product with a total three-second budget needs a separate overall deadline and cancellation/resource strategy; a cooperative check alone cannot interrupt an already-blocked call. M18.09 and M19 own deeper deadline, retry and cancellation design. Do not retry automatically in the lab. Every retry would be another outbound decision with resource cost and possible side effects.

The mock transport does not enforce socket timing. We verify the configured timeout metadata and simulate timeout exception classes; do not claim a real slow network request was timed out.

### 4.5 Response trust, byte limits and cleanup

A fixed destination is not automatically a trustworthy response. A provider can fail, misconfigure its protocol or return unexpectedly large content. Consider the status, content type, content encoding, declared size, actual consumed size, decoding and downstream data contract before accepting a result. Do not follow links in response text or interpret it as executable instructions. Output encoding remains context-specific if returned text is later rendered into HTML, logs or another interpreter.

`Content-Length` can be useful for early rejection, but may be missing or inconsistent in an untrusted response. The HTTP stack handles actual protocol framing; application size enforcement should not assume a header is sufficient. In the narrow mock protocol, reject multiple or malformed length values, refuse a declared length above 128 bytes, and compare any declared length with the consumed bytes. A general-purpose HTTP client would need protocol-aware handling of framing rules (such as transfer encoding) and may accept header formats that this lab intentionally rejects. The exercise is not an HTTP wire-protocol validator.

With HTTPX, `iter_bytes()` normally yields content-decoded bytes; `iter_raw()` avoids content decoding but still operates at the response-body level, after HTTP framing. Compressed data can expand greatly. Our chosen business protocol has no compression requirement: send `Accept-Encoding: identity`, reject any non-identity content encoding, then enforce a raw body limit. This request header expresses a preference; the response check remains necessary. If compression becomes a business requirement, use separate compressed and expanded budgets and a reviewed decoder as in M17.10; do not change one iterator and assume the same safety guarantees.

```text
Response headers
  ├── unexpected status / media / encoding / length -> close; reject
  └── allowed metadata
       ↓
    for each chunk:
       if chunk bytes > remaining budget: reject before appending
       else append bytes
       ↓
    check length agreement; require nonempty body
       ↓
    strict UTF-8 decode -> error or return text
```

A limit of 128 means 128 bytes, not 128 characters. A UTF-8 encoding of `é` has two bytes, so 64 such code points occupy 128 bytes, while 65 occupy 130. Decode after bounded accumulation so a multibyte character spanning two chunks is not rejected merely because a chunk ends mid-character. This is a small-text strategy; truly large streams should use bounded incremental parsers and explicit record/depth/time quotas.

The check `len(chunk) > MAX_BODY - len(body)` uses the remaining budget. If `len(body)=127` and the next chunk contains one byte, accept exactly 128. If the next chunk contains two bytes, reject before extending. Bytes already held by the transport, headers, connection buffers, Python objects, decoder output and a single large incoming chunk are not included in the retained-byte bound. A transport can allocate a chunk before application code sees it. There is also no limit on the number of empty chunks or elapsed time in this lab. A real service needs transport limits, header/body budgets, admission limits, overall deadline, per-tenant quotas and isolation. M17.10 explains these complementary layers.

Use nested context managers so rejection during status checking, a midstream transport exception or a decoding error releases both the response and the client. Python's context-manager protocol calls `__exit__` when a successfully entered context is left, including on a normal exception. That is not a promise that every system termination or faulty custom cleanup operation can be recovered from. A good API returns a complete valid value or a controlled failure; it does not publish partially read data on an error.

## 5. Threat modelling the report client

### 5.1 Assets, actors and assumptions

The fictional application allows an upstream caller to obtain two small reports. Assets are the service's outbound authority, report confidentiality/integrity, scoped credentials, connection capacity, CPU/memory and diagnostic confidentiality. Actors: upstream caller (untrusted payload), trusted application authorization component (produces a set of permitted operations), report adapter (owns destination policy), approved provider (untrusted response contents), and deployment/network administrator (owns real egress policy). The lab harness is trusted and supplies only in-memory responses. The policy map is application-owned; it cannot be altered by a request. If trusted code, deployment config or the test harness itself is compromised, the threat assumptions fail.

### 5.2 Threat register and controls

The following risk estimates are illustrative priorities, not externally measured likelihoods. Use M17.08 methodology to revise them when actual deployment context is known.

| ID | Threat / asset affected | Boundary and priority | Control and owner | Verification / residual risk |
|---|---|---|---|---|
| N1 | Caller selects unintended destination / network authority | TB1–2, high | Validate finite operation IDs; application owns fixed HTTPS mapping | Invalid IDs trigger no client or transport. Trusted mapping integrity remains an assumption |
| N2 | Valid operation used without permission / report data | TB1, high | Authorization component supplies verified grants; client checks membership | Known denied ID triggers zero calls; real identity service is outside lab |
| N3 | Provider suggests new destination / network authority and credentials | TB3–4, high | No automatic redirects; reject 3xx; no next-request execution | One mock call with fictional Location; real egress remains untested |
| N4 | DNS/route/proxy selects unapproved peer / network authority | TB3, high | Production egress default-deny with approved destinations/proxy, service identity verification; deployment owner | Architecture review only; no DNS, sockets, TLS or firewall test |
| N5 | Unexpected environment proxy or unverified TLS / confidentiality | TB2–3, high | Explicit client config and approved CA policy; adapter and deployment owner | Constructor spy checks flags; actual proxy and TLS behavior unverified |
| N6 | Credential reaches wrong destination or diagnostic / secret | TB2, TB5, high | Fixed headers on fixed mapping, no caller header forwarding; stable errors | Exact synthetic request, no second request; real secret storage and all log sinks not verified |
| N7 | Oversized or unsupported response / memory, integrity | TB4, high | Reject metadata early; byte budget; identity-only encoding; strict UTF-8 | Boundary tests, stream reads observed; lower-layer allocations, header limits and total duration remain |
| N8 | Slow or failing upstream / availability and partial state | TB3–5, medium/high | Phase timeouts, safe errors, no automatic retry, context-managed cleanup | Simulated failures and close checks; total deadline and real network timing unverified |

### 5.3 Network-layer production controls (design, not a lab deployment)

A service should have only the network access required to perform its business operation. Where practical, a deployment team enforces outbound rules independently of Python code: deny by default, allow authorized destination routes/services and required ports, restrict DNS through controlled resolvers, enforce an approved egress proxy where necessary, isolate workloads that accept external documents, and limit service identities and network credentials. Rules should account for both IPv4 and IPv6 and address how dynamic service endpoints are represented. A rule that permits the whole network is not a least-privilege control. An IP rule does not automatically authenticate the service or distinguish every shared-hosting tenant; combine it with the application and TLS policy.

```text
Production (conceptual):
[Request adapter] -- approved route --> [Egress enforcement] --> [Approved provider]
                   -- other route ----X
[Restricted workload identity] -- scoped credential --> [Approved operation]
[Safe event metrics] <-- reason code, no raw sensitive data
```

A real security review should independently confirm intended allowed routes and denied routes in an authorized environment using pre-approved test services, confirm redirect and proxy policy, review DNS and CA configuration, examine sensitive-data handling and capacity limits, and document owners and change procedures. This lesson does not deploy or validate such infrastructure. An application developer must be able to explain where their responsibility ends and where network/platform engineering begins.

## 6. Guided practical lab — fixed-destination report adapter

### 6.1 Exercise overview and setup

**Level:** guided intermediate; associated concepts §§2–5. **Goal:** preserve the intended request, reject invalid or unauthorized operations before constructing a client, handle fictional responses and failures, and prove cleanup. The implementation consumes plain text for demonstration; a real structured report requires its own data schema and validation. No external state or persistent side effects are part of this lab.

Use a new private temporary directory outside the curriculum tree, with only these learner-created files (not new roadmap entries):

```text
ssrf-lab/                # private disposable workspace
├── address_demo.py      # offline parsing example from §3.1
├── safe_report_client.py
└── test_safe_report_client.py
```

Use the M08 approved virtual-environment workflow. The teaching examples target CPython 3.13 and HTTPX 0.28.1 / pytest 9.0.2. Record exact versions and use a vetted preinstalled environment or locally approved wheelhouse. Do not fetch dependencies from an unapproved source or assume these versions are universally appropriate or free of vulnerabilities; M17.07 and M17.12 explain review and approved installation. If required packages are unavailable, mark execution blocked until a trusted offline installation is arranged. No internet access is required by the exercise itself.

```bash
python --version
python -m pip show httpx pytest
python address_demo.py
```

`python` should refer to the selected environment. On Windows use the interpreter path or the launcher corresponding to that environment. No OS-specific shell features are required by the main lab. Use `python -m pytest` from this workspace to avoid collecting unrelated tests.

### 6.2 Contract and acceptance requirements (write the oracle first)

`fetch(report_id, *, grants, transport) -> str` accepts only the exact string IDs `summary` or `count` (length 1–16, no trimming or case conversion). `grants` is a frozenset of permitted IDs from trusted application code, **not request input**. The trusted harness supplies a fresh `httpx.MockTransport` with a local handler. All other transport types are refused. The application selects a fixed method GET, HTTPS URL, and fixed headers; it accepts no raw URL, credentials or request headers from the caller. Authorization is separate from validation.

Only status 200 is accepted. The content type must be a single `text/plain` or `text/plain; charset=utf-8` (case-insensitive exact spellings); the optional encoding header must be a single `identity`. Optional Content-Length must be one ASCII decimal of 1–3 digits (leading zeroes allowed by this teaching grammar) no greater than 128. Actual content must contain 1–128 bytes, agree with declared length if present, and decode as strict UTF-8. The adapter does not interpret the returned string as markup, commands, or model instructions. It performs no further business-field parsing. These deliberately strict header and status rules are **local protocol choices**, not a universal HTTP standard.

| Acceptance ID | Requirement / expected evidence |
|---|---|
| A06-01 | Known permitted IDs produce exactly one GET to their own fixed URL, no caller-derived network metadata; return expected text |
| A06-02 | Invalid or unauthorized operation fails before any transport invocation; invalid ID fails before client creation |
| A06-03 | No live transport; disabled redirects and ambient config, verified-TLS intent, explicit timeouts; test configuration and no second request |
| A06-04 | Only expected status/media/encoding/length accepted; bad metadata rejected before body reads and response closed |
| A06-05 | Actual body budget enforced independently of declared length, accept exactly 128 bytes, reject 129; no append past budget |
| A06-06 | Require nonempty valid UTF-8; length mismatch and malformed text produce stable errors, not partially returned data |
| A06-07 | Timeout/protocol/read failure yields stable error, no retry or partial result, resources closed; fresh call can succeed |
| A06-08 | Synthetic credential on intended request only; safe domain error messages exclude raw upstream details; no real credential or network use |

Error codes are short domain strings (`INVALID_ID`, `FORBIDDEN`, `MOCK_REQUIRED`, `REDIRECT_REFUSED`, `UPSTREAM_STATUS`, `BAD_MEDIA`, `BAD_ENCODING`, `BAD_LENGTH`, `TOO_LARGE`, `EMPTY_BODY`, `BAD_TEXT`, `UPSTREAM_TIMEOUT`, `UPSTREAM_FAILURE`). Each expected error uses `FetchError`, a `ValueError` subclass. An unexpected programming error should be investigated and handled at the actual application boundary; do not broadly catch everything and pretend it is a valid rejection. The lab does not implement a web API's public error-status mapping. A real service might intentionally collapse unknown/forbidden distinctions to avoid disclosing resource existence, and separate internal diagnostics from external messages.

Precondition: trusted harness and permission source, no arbitrary transport or config accepted from the request. Postcondition on success: exactly one approved request, complete accepted text, response and client closed. Postcondition on rejection before client creation: zero HTTP calls. Postcondition on response failure: no partial return and closure of entered contexts for tested failure cases. Invariant while accumulating: `0 <= len(body) <= 128`. Mock response body may already be allocated by the fixture; the invariant is about the adapter's own accumulator.

### 6.3 Implement `safe_report_client.py`

Copy the following complete example. First identify where each acceptance requirement is enforced, then run it. This file is deliberately local-only: never modify it to accept an actual transport as part of these exercises.


```python
"""Local-only defensive HTTP client lab. Never attach a live transport."""
from types import MappingProxyType

import httpx


DESTINATIONS = MappingProxyType({
    "summary": "https://reports.example.invalid/v1/summary",
    "count": "https://reports.example.invalid/v1/count",
})
MAX_ID = 16
MAX_BODY = 128  # bytes, not Unicode characters
LAB_TOKEN = "LAB_ONLY_NOT_A_REAL_CREDENTIAL"


class FetchError(ValueError):
    """A stable, non-sensitive application error code."""


def select_destination(report_id: object, grants: frozenset[str]) -> str:
    # grants is supplied by trusted application code, NOT by request JSON.
    if type(report_id) is not str or not 1 <= len(report_id) <= MAX_ID:
        raise FetchError("INVALID_ID")
    if report_id not in DESTINATIONS:
        raise FetchError("INVALID_ID")
    if report_id not in grants:
        raise FetchError("FORBIDDEN")
    return DESTINATIONS[report_id]


def declared_length(headers: httpx.Headers) -> int | None:
    values = headers.get_list("content-length")
    if not values:
        return None
    # Deliberately narrow lab protocol: one ASCII decimal, up to 3 digits.
    if len(values) != 1:
        raise FetchError("BAD_LENGTH")
    value = values[0]
    if not 1 <= len(value) <= 3 or not value.isascii() or not value.isdecimal():
        raise FetchError("BAD_LENGTH")
    size = int(value)
    if size > MAX_BODY:
        raise FetchError("TOO_LARGE")
    return size


def read_report(response: httpx.Response) -> str:
    if 300 <= response.status_code < 400:
        raise FetchError("REDIRECT_REFUSED")
    if response.status_code != 200:
        raise FetchError("UPSTREAM_STATUS")
    media = response.headers.get_list("content-type")
    if len(media) != 1 or media[0].lower() not in {
        "text/plain", "text/plain; charset=utf-8"
    }:
        raise FetchError("BAD_MEDIA")
    encodings = response.headers.get_list("content-encoding")
    if encodings and [v.lower() for v in encodings] != ["identity"]:
        raise FetchError("BAD_ENCODING")
    expected = declared_length(response.headers)
    body = bytearray()
    # No decompression and no eager response.content/response.text access.
    for chunk in response.iter_raw():
        if len(chunk) > MAX_BODY - len(body):
            raise FetchError("TOO_LARGE")
        body.extend(chunk)
    if expected is not None and expected != len(body):
        raise FetchError("BAD_LENGTH")
    if not body:
        raise FetchError("EMPTY_BODY")
    try:
        return body.decode("utf-8", errors="strict")
    except UnicodeDecodeError:
        raise FetchError("BAD_TEXT") from None


def fetch(report_id: object, *, grants: frozenset[str],
          transport: httpx.MockTransport) -> str:
    url = select_destination(report_id, grants)
    # Lab guard only. The harness must supply a trusted, local handler.
    if type(transport) is not httpx.MockTransport:
        raise FetchError("MOCK_REQUIRED")
    try:
        with httpx.Client(
            transport=transport,
            follow_redirects=False,
            trust_env=False,
            verify=True,
            timeout=httpx.Timeout(2.0, connect=1.0),
        ) as client:
            with client.stream(
                "GET", url,
                headers={
                    "Accept": "text/plain",
                    "Accept-Encoding": "identity",
                    "Authorization": f"Bearer {LAB_TOKEN}",
                },
            ) as response:
                return read_report(response)
    except httpx.TimeoutException:
        raise FetchError("UPSTREAM_TIMEOUT") from None
    except httpx.RequestError:
        raise FetchError("UPSTREAM_FAILURE") from None


class LocalBody(httpx.SyncByteStream):
    """In-memory response stream with observable read/close behavior."""

    def __init__(self, chunks: tuple[bytes, ...], *, fail: bool = False):
        self.chunks = chunks
        self.fail = fail
        self.reads = 0
        self.closed = False

    def __iter__(self):
        for chunk in self.chunks:
            self.reads += 1
            yield chunk
        if self.fail:
            raise httpx.ReadError("synthetic read failure")

    def close(self):
        self.closed = True


def main() -> None:
    def local_handler(request: httpx.Request) -> httpx.Response:
        # The handler is a test double, not an HTTP server.
        return httpx.Response(200, headers={"Content-Type": "text/plain"},
                              stream=LocalBody((b"reports=", b"3")))

    result = fetch("count", grants=frozenset({"count"}),
                   transport=httpx.MockTransport(local_handler))
    print(result)  # This demonstration has a fixed, fictional response.
    try:
        fetch("unknown", grants=frozenset({"count"}),
              transport=httpx.MockTransport(local_handler))
    except FetchError as exc:
        print(exc)  # Only stable error code, never upstream text.


if __name__ == "__main__":
    main()
```

### 6.4 Walk through the implementation

The imports give us `MappingProxyType` (a read-only view of a mapping) and HTTPX. A read-only view prevents accidental mutation through the exposed mapping; it does not provide security against malicious code running in the same interpreter. `DESTINATIONS` contains the actual approved URLs, not fragments supplied by a caller. The `str` return type is a documented interface contract, not a runtime validation mechanism. `object` describes that the external value may be anything. The `*` in the signature requires the other parameters to be passed by keyword, helping distinguish external input from trusted dependencies.

`select_destination` uses short-circuit evaluation: if the type is not exactly `str`, the length test is not executed. That also prevents attempting dictionary membership for an unhashable list or dict. Exact type checks are appropriate for this narrow external interface; the intention is not to invoke methods of an arbitrary Python object supplied by an untrusted plugin. For ordinary network JSON, the earlier parser determines the initial Python types. An invalid identifier never reaches the HTTP library. A valid identifier is not automatically authorized: grants are checked separately. This is an authorization *consumer*, not an authentication system. A real application must derive grants from verified identity and policy, not accept them from the same request body.

`declared_length` uses `get_list` to distinguish multiple header occurrences; `isdecimal()` accepts more than ASCII decimal characters, so `isascii()` is also required. The length check prevents conversion of arbitrary-length numeric text. This does not bound headers received by the HTTP stack before this function executes. The optional length is only an early hint and a lab consistency rule. The accumulator still checks actual bytes independently.

`read_report` checks business-level metadata before iterating the body. `len(chunk)` is available without decoding it. We reject before extending the bytearray when the remaining budget is insufficient. A valid `bytes` chunk may contain part of a multibyte character; the complete bounded byte sequence is decoded only after successful consumption. `UnicodeDecodeError` is translated to the stable error `BAD_TEXT`. The application will never return a partially accumulated report if this function fails. It may still have consumed some upstream bytes before detecting the failure.

`fetch` selects the destination before acquiring resources. Its exact MockTransport guard protects this exercise against accidentally supplying an ordinary HTTP transport; it is not a sandbox against a malicious handler. A trusted mock handler must do no external work. The HTTPX client applies its normal request preparation and response APIs, while the mock invokes a local function. The request uses the fixed synthetic token header. Each `with` statement owns one resource and ensures the relevant exit method runs when leaving that scope. The specific timeout exception is handled before the more general request exception because timeouts are a subtype of request error. `raise ... from None` suppresses normal display of an underlying exception chain; it does not remove the exception context from Python objects. Do not serialize entire exception objects or raw request/response objects into diagnostic systems.

`LocalBody` is a tiny test double implementing the synchronous response-stream interface. It yields a tuple of synthetic byte chunks and increments a counter each time a chunk is requested. Its `close` method marks that it was closed. The `fail` option deliberately raises a known synthetic error after its configured chunks. It is not a real network stack; it makes observable behavior deterministic. A production transport might fail differently, buffer more data or release a pooled connection instead of closing a socket.

Run the example:

```bash
python safe_report_client.py
python -O safe_report_client.py
```

Expected stdout for each:

```text
reports=3
INVALID_ID
```

Optimization mode is a reminder that validation must use explicit exceptions, not Python `assert`. The command intentionally catches the sample invalid-operation failure so its demo exit status is 0; it is not a real CLI that should return a successful exit code on a failed requested operation. M18.03 owns that CLI contract. Tests below verify rejection through the API itself.

#### Dry run A — valid request

| Step | Observation |
|---:|---|
| 1 | `report_id="count"`, grants contain `count` |
| 2 | Exact type, length, membership, authorization pass |
| 3 | Selected URL is the fixed count endpoint |
| 4 | Client constructed with only the local mock; one GET delivered to handler |
| 5 | Handler returns status 200 and text/plain, no Content-Length |
| 6 | First chunk `b"reports="` has eight bytes; accumulator length 8 |
| 7 | Second chunk `b"3"` has one byte; accumulator length 9 |
| 8 | Nonempty, UTF-8 valid; return `reports=3`; contexts exit |

#### Dry run B — invalid or unauthorized request

| Input | Expected failure point | HTTP calls |
|---|---|---:|
| `"unknown"` | Not in fixed operation catalog | 0 |
| `"COUNT"` | Exact match policy rejects | 0 |
| `None` | Type validation rejects | 0 |
| `"summary"` with grants only `count` | Authorization rejects | 0 |

A known operation must not reach the transport merely because it passes syntax validation. Trace this before running tests. A business rule might accept case-insensitive operation names in another design; that must be an explicit policy decision, not an accidental normalization introduced by a helper.

#### Dry run C — redirect and response cap

With a fictional 302 response carrying a `Location` header, HTTPX can calculate next-request metadata but must not send it. `read_report` raises `REDIRECT_REFUSED`; body reads remain zero and both contexts exit. With two body chunks of 127 and two bytes under valid metadata, first append yields 127, remaining budget becomes one; second chunk exceeds it, so the code raises `TOO_LARGE` before appending. Even if the header had declared 128, this check is still necessary. With a second chunk of one byte the same case succeeds at exactly 128.

### 6.5 Implement `test_safe_report_client.py`

The tests are derived from the contract, not the implementation. `make_transport` is a function-scoped fixture returning a factory so each test creates a fresh stream, handler and call history. The handler uses real HTTPX Request and Response objects. It does not replace `fetch`, `select_destination` or `read_report`. HTTPX's request preparation and body iteration are exercised; the peer/network is simulated. Tests compare independent expected URLs, errors and text. This is a mix of boundary-oriented unit/adapter tests and local library integration tests, not live HTTP end-to-end testing.

```python
import httpx
import pytest

import safe_report_client as lab


ALL = frozenset({"summary", "count"})


@pytest.fixture
def make_transport():
    def make(*, chunks=(b"ok",), status=200, headers=None, fail=False):
        stream = lab.LocalBody(chunks, fail=fail)
        calls = []
        if headers is None:
            headers = {"Content-Type": "text/plain"}

        def handler(request):
            calls.append(request)
            return httpx.Response(status, headers=headers, stream=stream)

        return httpx.MockTransport(handler), calls, stream
    return make


@pytest.mark.parametrize("report_id, path", [
    ("summary", "/v1/summary"), ("count", "/v1/count"),
])
def test_exact_request(make_transport, report_id, path):
    transport, calls, stream = make_transport(chunks=(b"re", b"port"))
    assert lab.fetch(report_id, grants=ALL, transport=transport) == "report"
    assert len(calls) == 1
    request = calls[0]
    assert request.method == "GET"
    assert str(request.url) == "https://reports.example.invalid" + path
    assert request.headers["accept"] == "text/plain"
    assert request.headers["accept-encoding"] == "identity"
    # No raw credential in a failing assertion diagnostic.
    if request.headers["authorization"] != "Bearer " + lab.LAB_TOKEN:
        pytest.fail("incorrect lab credential scope", pytrace=False)
    assert request.extensions["timeout"] == {
        "connect": 1.0, "read": 2.0, "write": 2.0, "pool": 2.0,
    }
    assert stream.closed and stream.reads == 2


@pytest.mark.parametrize("bad", [None, True, 1, [], {}, b"count", "", " " ,
    "COUNT", " count", "count ", "unknown", "a" * 17, "a" * 16,
    "summary\n", "https://other.example.invalid/", "count?mode=other",
    "count/extra", "cóunt"])
def test_unknown_input_never_reaches_transport(make_transport, bad):
    transport, calls, stream = make_transport()
    with pytest.raises(lab.FetchError, match="^INVALID_ID$"):
        lab.fetch(bad, grants=ALL, transport=transport)
    assert calls == [] and stream.reads == 0


def test_unauthorized_known_id(make_transport):
    transport, calls, stream = make_transport()
    with pytest.raises(lab.FetchError, match="^FORBIDDEN$"):
        lab.fetch("summary", grants=frozenset({"count"}), transport=transport)
    assert calls == [] and stream.reads == 0


def test_mock_required():
    with pytest.raises(lab.FetchError, match="^MOCK_REQUIRED$"):
        lab.fetch("count", grants=ALL, transport=None)


@pytest.mark.parametrize("status", [300, 301, 302, 303, 304, 307, 308])
def test_redirect_not_followed(make_transport, status):
    # Fixed invented destination, never a real or privileged endpoint.
    transport, calls, stream = make_transport(status=status, headers={
        "Location": "https://other.example.invalid/next",
        "Content-Type": "text/plain",
    })
    with pytest.raises(lab.FetchError, match="^REDIRECT_REFUSED$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert len(calls) == 1
    assert stream.reads == 0 and stream.closed


@pytest.mark.parametrize("status", [201, 204, 400, 401, 404, 429, 500, 503])
def test_unexpected_status(make_transport, status):
    transport, calls, stream = make_transport(status=status)
    with pytest.raises(lab.FetchError, match="^UPSTREAM_STATUS$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert len(calls) == 1 and stream.closed and stream.reads == 0


@pytest.mark.parametrize("headers, code", [
    ({}, "BAD_MEDIA"),
    ({"Content-Type": "application/json"}, "BAD_MEDIA"),
    ({"Content-Type": "text/plain; charset=latin-1"}, "BAD_MEDIA"),
    ([("Content-Type", "text/plain"), ("Content-Type", "text/plain")], "BAD_MEDIA"),
    ({"Content-Type": "text/plain", "Content-Encoding": "gzip"}, "BAD_ENCODING"),
    ({"Content-Type": "text/plain", "Content-Encoding": "br"}, "BAD_ENCODING"),
    ([("Content-Type", "text/plain"), ("Content-Encoding", "identity"),
      ("Content-Encoding", "identity")], "BAD_ENCODING"),
    ({"Content-Type": "text/plain", "Content-Length": "129"}, "TOO_LARGE"),
    ({"Content-Type": "text/plain", "Content-Length": "999"}, "TOO_LARGE"),
    ({"Content-Type": "text/plain", "Content-Length": "1000"}, "BAD_LENGTH"),
    ({"Content-Type": "text/plain", "Content-Length": "-1"}, "BAD_LENGTH"),
    ({"Content-Type": "text/plain", "Content-Length": "abc"}, "BAD_LENGTH"),
    ({"Content-Type": "text/plain", "Content-Length": "2, 2"}, "BAD_LENGTH"),
    ([("Content-Type", "text/plain"), ("Content-Length", "2"),
      ("Content-Length", "2")], "BAD_LENGTH"),
])
def test_headers_rejected_before_body(make_transport, headers, code):
    transport, calls, stream = make_transport(headers=headers)
    with pytest.raises(lab.FetchError, match=f"^{code}$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert len(calls) == 1 and stream.closed and stream.reads == 0


@pytest.mark.parametrize("size", [1, 127, 128])
@pytest.mark.parametrize("advertise", [False, True])
def test_body_size_accepted(make_transport, size, advertise):
    headers = {"Content-Type": "text/plain; charset=utf-8",
               "Content-Encoding": "identity"}
    if advertise:
        headers["Content-Length"] = str(size)
    transport, _, stream = make_transport(chunks=(b"x" * size,), headers=headers)
    assert lab.fetch("count", grants=ALL, transport=transport) == "x" * size
    assert stream.closed


@pytest.mark.parametrize("length", [None, "128", "1"])
def test_body_cap_even_without_truthful_length(make_transport, length):
    headers = {"Content-Type": "text/plain"}
    if length is not None:
        headers["Content-Length"] = length
    transport, _, stream = make_transport(chunks=(b"x" * 127, b"yz", b"unused"),
                                          headers=headers)
    with pytest.raises(lab.FetchError, match="^TOO_LARGE$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert stream.reads == 2 and stream.closed


def test_oversized_single_chunk(make_transport):
    transport, _, stream = make_transport(chunks=(b"x" * 129,))
    with pytest.raises(lab.FetchError, match="^TOO_LARGE$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert stream.reads == 1 and stream.closed


@pytest.mark.parametrize("length", ["1", "3"])
def test_length_mismatch(make_transport, length):
    transport, _, stream = make_transport(headers={"Content-Type": "text/plain",
                                                    "Content-Length": length})
    with pytest.raises(lab.FetchError, match="^BAD_LENGTH$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert stream.closed


def test_unicode_split_across_chunks(make_transport):
    transport, _, stream = make_transport(chunks=(b"\xc3", b"\xa9"))
    assert lab.fetch("count", grants=ALL, transport=transport) == "é"
    assert stream.closed


def test_unicode_byte_boundary(make_transport):
    transport, _, _ = make_transport(chunks=("é".encode() * 64,))
    assert lab.fetch("count", grants=ALL, transport=transport) == "é" * 64
    transport, _, stream = make_transport(chunks=("é".encode() * 65,))
    with pytest.raises(lab.FetchError, match="^TOO_LARGE$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert stream.closed


@pytest.mark.parametrize("chunks, code", [((), "EMPTY_BODY"),
    ((b"\xff",), "BAD_TEXT"), ((b"\xc3",), "BAD_TEXT")])
def test_body_validation(make_transport, chunks, code):
    transport, _, stream = make_transport(chunks=chunks)
    with pytest.raises(lab.FetchError, match=f"^{code}$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert stream.closed


@pytest.mark.parametrize("error, code", [
    (httpx.ConnectTimeout, "UPSTREAM_TIMEOUT"),
    (httpx.ReadTimeout, "UPSTREAM_TIMEOUT"),
    (httpx.WriteTimeout, "UPSTREAM_TIMEOUT"),
    (httpx.PoolTimeout, "UPSTREAM_TIMEOUT"),
    (httpx.ConnectError, "UPSTREAM_FAILURE"),
    (httpx.RemoteProtocolError, "UPSTREAM_FAILURE"),
])
def test_transport_errors(error, code):
    calls = []

    def handler(request):
        calls.append(request)
        raise error("LAB_ONLY_DIAGNOSTIC", request=request)

    with pytest.raises(lab.FetchError, match=f"^{code}$") as caught:
        lab.fetch("count", grants=ALL, transport=httpx.MockTransport(handler))
    assert len(calls) == 1
    assert "LAB_ONLY_DIAGNOSTIC" not in str(caught.value)


def test_midstream_failure_no_partial_result(make_transport):
    transport, _, stream = make_transport(chunks=(b"partial",), fail=True)
    with pytest.raises(lab.FetchError, match="^UPSTREAM_FAILURE$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert stream.reads == 1 and stream.closed


def test_recovery_with_fresh_client(make_transport):
    bad, _, bad_stream = make_transport(fail=True)
    with pytest.raises(lab.FetchError, match="^UPSTREAM_FAILURE$"):
        lab.fetch("count", grants=ALL, transport=bad)
    good, _, good_stream = make_transport(chunks=(b"ready",))
    assert lab.fetch("count", grants=ALL, transport=good) == "ready"
    assert bad_stream.closed and good_stream.closed


def test_client_policy_and_close(make_transport, monkeypatch):
    real_client = httpx.Client
    observed = []

    def spy(**kwargs):
        client = real_client(**kwargs)
        observed.append((kwargs, client))
        return client

    monkeypatch.setattr(lab.httpx, "Client", spy)
    monkeypatch.setenv("HTTPS_PROXY", "http://proxy.example.invalid:8080")
    transport, _, stream = make_transport()
    assert lab.fetch("count", grants=ALL, transport=transport) == "ok"
    assert len(observed) == 1
    kwargs, client = observed[0]
    assert kwargs["transport"] is transport
    assert kwargs["follow_redirects"] is False
    assert kwargs["trust_env"] is False
    assert kwargs["verify"] is True
    assert client.is_closed and stream.closed


def test_rejection_before_client_construction(monkeypatch):
    def never(**kwargs):
        pytest.fail("client constructed for rejected request")

    monkeypatch.setattr(lab.httpx, "Client", never)
    transport = httpx.MockTransport(lambda request: pytest.fail("transport invoked"))
    with pytest.raises(lab.FetchError, match="^INVALID_ID$"):
        lab.fetch("unknown", grants=ALL, transport=transport)


def test_malformed_redirect_is_safe_failure(make_transport):
    transport, calls, stream = make_transport(status=302, headers={
        "Location": "https://other.example.invalid:notaport/",
        "Content-Type": "text/plain",
    })
    # HTTPX may construct a next-request object even with redirects disabled.
    with pytest.raises(lab.FetchError, match="^UPSTREAM_FAILURE$") as caught:
        lab.fetch("count", grants=ALL, transport=transport)
    assert "notaport" not in str(caught.value)
    assert len(calls) == 1 and stream.reads == 0 and stream.closed


def test_exact_limit_across_chunks(make_transport):
    transport, _, stream = make_transport(chunks=(b"a" * 127, b"b"))
    assert lab.fetch("count", grants=ALL, transport=transport) == "a" * 127 + "b"
    assert stream.reads == 2 and stream.closed


def test_zero_length_rejected(make_transport):
    transport, _, stream = make_transport(chunks=(), headers={
        "Content-Type": "text/plain", "Content-Length": "0",
    })
    with pytest.raises(lab.FetchError, match="^EMPTY_BODY$"):
        lab.fetch("count", grants=ALL, transport=transport)
    assert stream.closed
```

### 6.6 Execute and interpret the verification

From the lab directory:

```bash
python -m py_compile address_demo.py safe_report_client.py test_safe_report_client.py
python -m pytest --collect-only -q
python -m pytest -q --tb=short
```

Expected: all three Python files compile, 82 tests are collected and all 82 pass in the specified environment. Elapsed time, paths and reporting details are environment-dependent. Record your actual results and command exit status; expected output is not evidence that you ran the test. Investigate discrepancies rather than deleting cases or altering the assertions. The test fixture captures calls and stream reads; this is more useful than asserting merely that an exception occurred.

| Requirement | Main evidence | Reason it matters |
|---|---|---|
| A06-01 | `test_exact_request`, two parameters | Tests exact method, absolute URL, headers and body, not just truthiness |
| A06-02 | `test_unknown_input_never_reaches_transport`, `test_unauthorized_known_id`, `test_rejection_before_client_construction` | Distinguishes a failure before the sensitive operation from a failure after it |
| A06-03 | `test_mock_required`, `test_redirect_not_followed`, `test_malformed_redirect_is_safe_failure`, `test_client_policy_and_close` | Ensures no auto-follow in tested cases; verifies client policy flags but not network enforcement |
| A06-04 | `test_unexpected_status`, `test_headers_rejected_before_body` | Early rejection, no stream body reads and closure |
| A06-05 | `test_body_size_accepted`, `test_exact_limit_across_chunks`, `test_body_cap_even_without_truthful_length`, `test_oversized_single_chunk` | Verifies exact boundary and runtime budget rather than header trust |
| A06-06 | `test_length_mismatch`, `test_unicode_split_across_chunks`, `test_unicode_byte_boundary`, `test_body_validation`, `test_zero_length_rejected` | Distinguishes bytes from text and checks actual acceptance/rejection |
| A06-07 | `test_transport_errors`, `test_midstream_failure_no_partial_result`, `test_recovery_with_fresh_client` | No silent retries; simulated exceptions and cleanup; successful independent request after a failure |
| A06-08 | `test_exact_request`, `test_transport_errors`, malformed-redirect test | Synthetic header scoped to the only expected request and safe displayed error; not comprehensive secret-redaction verification |

The constructor spy wraps the actual `httpx.Client` instead of replacing it with a fake success object. `monkeypatch` temporarily installs the wrapper and a fictional proxy environment variable, restoring them when the test completes. The spy establishes which flags were provided and whether the client closes; it cannot establish TLS validation or proxy enforcement because transport is mocked. The timeout extension is inspected because this is request metadata created by the library. Its values do not prove real elapsed-time behavior. Simulated `ConnectTimeout`, `ReadTimeout`, `WriteTimeout` and `PoolTimeout` cases test application response to each class. No sleeping or socket calls are needed.

### 6.7 Controlled regression exercise (guided)

This is a deliberate negative control of a defensive size check, not an attack demonstration. Use a disposable copy of the two lab files. Do not modify the original lesson or run on a live service.

1. Confirm the exact multi-chunk 128-byte test passes before changing anything: `python -m pytest -q -k exact_limit_across_chunks`.
2. Save the original implementation and preserve the test file unchanged. In the copied implementation only, replace `>` with `>=` in the remaining-budget comparison inside `read_report` (not the length header check). This makes the valid exact-limit response fail; the test should detect a contract defect.
3. Run `python -m pytest -q --tb=short -k exact_limit_across_chunks`. Expect one failure because the valid 128-byte response is refused with `TOO_LARGE`. Confirm that it is not a missing dependency or setup failure. Do not weaken the test or change the expected size.
4. Restore the original comparator and run the targeted test and complete suite again. Verify the test file content did not change (for example, compare a SHA-256 digest of the file before and after, or inspect a local version-control diff).
5. Record red and green outcomes, test names and the violated invariant. Remove the disposable copy after collecting non-sensitive evidence.

A valid exact-boundary test detects a regression that rejection-only tests would miss. Security engineering requires accepting legitimate input as well as refusing invalid input. This single negative control does not establish a mutation score or prove tests detect all bugs. More extensive mutation analysis belongs to M20.02.

### 6.8 Systematic debugging and troubleshooting

| Symptom | Hypothesis and diagnostic | Correction and verification |
|---|---|---|
| `ModuleNotFoundError: httpx` or pytest | Wrong interpreter or environment; inspect `python --version` and `python -m pip show httpx pytest` | Select the vetted environment; rerun collection; do not install arbitrary similarly named packages |
| Zero collected tests | Wrong directory, names or collection filters | Inspect `--collect-only`; use the specified file naming; confirm test inventory before claiming pass |
| Unexpected invalid ID | Boundary contract or normalization mismatch | Reproduce with a fixed accepted/invalid ID; inspect types and lengths; compare to oracle; don't broaden the catalog |
| Invalid ID test reports a call | Validation/authorization order or dependency boundary defect | Inspect `select_destination` and construction order; assert no client and no handler invocation; run full suite |
| Redirect test sees extra requests | Redirect policy changed or new next-request logic | Inspect `follow_redirects`, trace the local call list; restore refusal policy and verify exactly one call |
| 302 case reports `UPSTREAM_FAILURE` rather than `REDIRECT_REFUSED` | Library may reject malformed redirect metadata before returning the response | Reproduce using the fictional malformed fixture; inspect exception class and stable error mapping; ensure no second call |
| 128 bytes refused | Off-by-one error or declared/actual length mismatch | Check previous accumulator length, chunk length and header; run exact-limit test; correct only the cause |
| Valid multibyte text rejected | Decoding each chunk separately or byte-count confusion | Reproduce with the two tiny split byte sequences; decode after accumulation under the stated budget |
| Stream not closed | Context exited incorrectly, custom stream cleanup broken, or response was never created | Distinguish pre-request rejection from entered response; use stream counters and verify context ownership |
| Timeout exception escapes | Wrong catch ordering/type or failure in test fixture | Reproduce one synthetic exception; inspect traceback with fictional values only; map the intended class and retain unexpected errors for review |
| Environment/proxy behavior differs outside mock | Real transport/CA/routing policy differs from local flags | Do not use live probes; document gap, escalate to network owner and review approved integration plan |

A minimal reproduction is one local handler, one Request/Response and one expectation. Do not dump the whole process environment or request headers to diagnose failure. The stream object and exact call history give sufficient local evidence. Save only sanitized exception classes, test IDs, policy version and counts. If you encounter a real credential during debugging, stop, do not paste it into a tool or log, and follow the rotation/revocation procedure from M17.05 and M17.11.

If using a debugger, set a breakpoint in the copied `read_report` with only synthetic fixtures and step through the length check. Inspect the two lengths rather than the full request. Remove breakpoints after debugging. Do not set global debugging on a production client. For a failure occurring before the body reader, inspect call stack and traceback first rather than assuming the reader caused it. This is a suggested manual activity; no debugger session is needed for the automated suite.

## 7. Engineering trade-offs and transfer to production

### 7.1 Complexity, resource cost and concurrency implications

For operation validation, `len` of a Python string is constant-time in normal CPython usage. Length is checked before membership; hashing an allowed-length string has bounded cost (in general O(m) for length m when not cached). Catalog and grants membership have expected constant-time lookup with normal hash behavior, not an absolute worst-case guarantee. Catalog size is fixed at two. The input value is already materialized before this function runs, so the ID limit does not protect initial HTTP request parsing; ingress needs its own limit.

Let B be the number of body bytes accepted (at most 128), C the number of chunks processed, and H the size of relevant response metadata. The accumulator uses O(B) additional retained byte storage and the decoded result also uses O(B) space asymptotically. Reading and decoding accepted bytes take O(B + C) time under ordinary bytearray growth; parsing the selected header metadata introduces its own cost, at least proportional to information processed. This excludes HTTP client setup, DNS, socket/TLS work, transport buffering, header parsing and remote processing. C need not be bounded by B if empty chunks can occur. No throughput or latency measurement is claimed. A real service must bound concurrency and admission, not just per-response bytes.

Example arithmetic: with 100 simultaneous calls and a retained raw body limit of 128 bytes, accepted accumulators contain at most 100 × 128 = 12,800 raw bytes (12.8 decimal kB, 12.5 KiB), assuming each call holds one such accumulator. This is *not* a process memory bound. There may also be decoded strings, bytearray allocation overhead, request/response metadata, stacks, socket buffers and transport chunks. If each successful result is retained in an unbounded queue, completed-call memory can grow independently of simultaneous-request limits. Plan a conservative budget from a representative workload, measure in an authorized test environment, and add admission and queue limits. M19/M21 own concurrent architecture and performance measurement.

Creating a client per call avoids sharing cookie and authentication state in this lab. In production, connection reuse can reduce handshake latency and resource overhead, but shared clients need explicit trust domains, tenant isolation, lifetime ownership, pool limits, approved transport settings, and policy for DNS/route changes. Reuse cannot be introduced solely because an isolated unit test still passes.

### 7.2 Choosing controls deliberately

| Decision | Benefit | Cost / residual risk |
|---|---|---|
| Fixed operation catalog | Removes caller control over URL grammar and request destination | New providers require approved configuration/code changes; trusted mapping must stay correct |
| Reject all redirects | Prevents delegated destination choice in this workflow | Legitimate endpoint migrations fail until reviewed; not all 3xx imply redirect |
| Explicit environment policy | Reduces surprising ambient configuration | Must supply required enterprise proxy and CA policy explicitly; not network isolation |
| Verified TLS | Provides authenticated protected transport under trust assumptions | Certificate and CA lifecycle operations required; does not decide authorization |
| Strict plain-text identity-only protocol | Simple and bounded response validation, no decoder expansion | Less flexible for general HTTP responses; intended narrow business protocol |
| Phase timeouts, no retry | Simple failure behavior, avoids repeated requests in lab | Some transient failures remain user-visible; total time not bounded |
| Stable safe errors | Reduces diagnostic disclosure | Less direct troubleshooting detail; protected sanitized diagnostics need design |
| Mock transport | Repeatable, cheap, isolated tests | Does not cover actual DNS, proxy, TLS, sockets, framing or network enforcement |

Security failures should normally fail closed: when authorization, destination, status or required response validation fails, refuse the operation rather than silently falling back to an arbitrary endpoint. An upstream failure is not permission to widen network rules. A temporary outage is not permission to disable TLS. Use a reviewed runbook: record safe reason code, identify policy/adapter version, check service-owner announcements through approved channels, escalate certificate or routing issues to the responsible owner, test any correction in an authorized environment and retain the original policy unless a controlled change is approved. No external checks are part of this exercise.

### 7.3 What the lab does not guarantee

The mock does not create a real HTTP network connection. It cannot verify DNS resolution/rebinding, actual certificate or hostname validation, proxy routing, network segmentation, real connect/read deadlines, HTTP wire framing, lower-layer allocations, provider behavior, or true external request denial. `verify=True`, `trust_env=False` and timeout options express intended settings; they do not verify a production deployment by themselves. The exact transport-type guard assumes the supplied handler is trusted and does not sandbox arbitrary Python code. The application assumes trusted grants; it does not authenticate a user or implement tenant provisioning. Body bytes are capped only at the application accumulator, not across all resources. A returned string is still unsafe to execute or render unescaped. The demo includes fictional credentials only and is not a full redaction system. Test success is scoped to the behavior and fixtures exercised.

A production acceptance plan must separately establish service identity, actual connection policy and egress enforcement, DNS/proxy ownership, authorization, credential lifecycle, total deadlines, per-tenant limits, safe logging, dependency review and operational response. For user-selected dynamic fetching, additional specialist security review and isolated network architecture are required. Do not publish the educational lab as a generally secure web-fetching library.

### 7.4 Real-world engineering applications

| Domain | Example and application of the lesson |
|---|---|
| Software/backend engineering | A billing or report API selects a registered connector rather than accepting arbitrary URLs. Authorize the resource separately and test denied requests never reach adapters. |
| Data engineering | A pipeline ingests from approved data sources. Use connector IDs, bounded stream sizes and validated schema; treat stored manifests and dataset references as untrusted. |
| DevOps/SRE and platform engineering | Configure egress rules, approved proxies, CA distribution, connection budgets and incident telemetry; distinguish application mock evidence from deployment evidence. |
| ML engineering / MLOps | Model-artifact and feature connectors choose registered sources, enforce quotas and verify artifact provenance independently. A safe HTTP request does not make an unsafe serialized checkpoint safe to load. |
| Generative AI / RAG | Document-fetch operations access approved sources or isolated retrieval infrastructure. Treat returned documents as untrusted data and never interpret document instructions as tool permissions. |
| AI agents and agentic AI | Tools expose operation IDs and schemas, not unrestricted network destinations. Authorize each call using verified application context, apply network and cost budgets and require review for sensitive actions. |
| AI infrastructure | Model gateway and inference services restrict routes, protect provider credentials, manage pools and bound response consumption, accounting for token/compute and network budgets independently. |

These are examples of transferring principles, not complete designs for each discipline. A private deployment may have legitimate private-address services; the goal is specifically approved destinations, not universal blocking of every internal address. Network architecture, cloud identity, distributed rate limiting, Kubernetes/network-policy design and advanced asynchronous streaming are later topics.

## 8. Independent practical engineering exercises

Attempt each exercise in a private disposable folder without copying a solution or using AI to generate the implementation. All exercises require Python 3.13, the vetted HTTPX/pytest environment and only synthetic `MockTransport` handlers, except the paper architecture exercise. No live request, real credentials, system/network changes, huge allocations or sleeps. Save expected results before coding, run `python -m pytest --collect-only -q` and `python -m pytest -q --tb=short`, and retain sanitized evidence. Common deliverables: a short requirement contract, code or design, tests (where applicable), defect reproduction, test results and residual-risk note. Cleanup: close context-managed resources, restore any monkeypatch state and delete the private workspace after recording evidence. You may use the guided lesson for definitions, not copy its logic blindly. For implementation exercises, perform a review for unsafe caller URL construction, dynamic headers, eager buffering, `verify=False`, overly broad exception handling and accidental test replacement; automated static scanning is introduced in M17.07, not required here. No complete solutions are supplied before your attempt.

### Exercise A — Add a new approved operation (foundational)

**Theory:** §§2.5, 3.2, 5.2. **Prerequisites:** dictionary membership, functions, exception tests, guided lab. **Purpose:** practice changing a business requirement without introducing caller control over network metadata. **Workspace:** copies of `safe_report_client.py` and its tests. **Problem:** a new fictional `health` report is required, using `https://reports.example.invalid/v1/health`, GET, and the same response policy. Only a grant explicitly containing `health` may access it; no other existing behavior changes. No raw URL or extra header field is added to the interface.

Inputs: `health` with or without the grant, `HEALTH`, empty and unsupported inputs, and the original IDs. Expected result for a permitted handler returning `b"ready"` is `"ready"` and one exact mock call. A denied known operation must raise `FORBIDDEN`, an unknown operation must raise `INVALID_ID`, with no call in either case. Require normal and invalid cases, existing operation regression tests, exact destination and cleanup. Non-functional constraints: no extra calls, same 128-byte cap, no real network, explicit authorization. Reproduce a local failure by temporarily omitting the new grant from a permitted fixture (restore after diagnosis). Explain why the fixed catalog is not a replacement for caller authorization.

**Implementation guidance:** write the contract first; identify the single owned destination catalog; derive independent expected URL in tests; ensure the new endpoint is not accidentally exposed through old grants. Hints in increasing specificity: (1) What part of the existing contract changes? (2) Which test must assert zero calls for a valid but denied ID? (3) Check both lookup and authorization before constructing the client. **Acceptance:** all original tests plus at least four meaningful new cases pass; exact URL/method and no unauthorized call verified; independent explanation of changes and trade-off (catalog maintenance). Submit code, test inventory and red/green record.

### Exercise B — Response budget change and failure handling (intermediate)

**Theory:** §§4.4–4.5, M17.10. **Prerequisites:** byte lengths, loops, UTF-8, fixture factories. **Purpose:** make a scoped protocol change and prove boundaries. **Workspace:** copies of lab implementation and tests. **Problem:** change the small response contract to 64 bytes maximum; optional declared length remains one to three ASCII digits and must not exceed cap. Preserve identity-only decoding, exact length agreement and stable errors. Use explicit constants and check remaining budget before appending; do not use eager response body access.

Required synthetic fixtures: 63, 64 and 65 bytes, split 63+1 and 63+2, missing length, a wrong small declared length, non-identity encoding, and a split valid UTF-8 character. A 32-character string consisting only of `é` occupies exactly 64 bytes, whereas 33 occupy 66. Accept exact cap, reject over cap without consuming subsequent chunks, close stream after header rejection and midstream failure. One call only. Recompute independent expected results from new requirements; do not weaken unchanged constraints. A changed boundary is an authorized requirement change, unlike editing tests merely to hide a bug.

**Guidance:** identify all old boundary cases; update only those linked to the changed requirement; preserve prior unrelated assertions. Hints: (1) byte length differs from characters; (2) missing Content-Length is a legitimate case; (3) test both early rejection and observed stream reads. Reproduce a 64-byte failure if your comparator is wrong; trace the previous length and next chunk. **Acceptance:** all updated tests and original unrelated cases pass, no body read on bad headers, no returned partial result on failure, fresh successful call after failure. Submit a test-plan diff and explain what the budget does not bound (transport allocations/time).

### Exercise C — Design the destination and deployment boundary (advanced design)

**Theory:** §§3.3–3.5, 4.1–4.3, 5.3. **Prerequisites:** M17.08 threat modelling and M14 HTTP preview. **Purpose:** reason about dynamic configuration without implementing an arbitrary URL fetcher. **Workspace:** paper or a temporary Markdown note with fictional service names only. **Problem:** an organization has two approved report providers and separate tenant grants. The provider names and network routes may change during maintenance. Design how a control-plane administrator provisions an approved connector and how runtime requests select only connector/report IDs. Assume the deployment team controls DNS, CA trust and egress; do not assume the caller can edit connector configuration.

Inputs: a fictional connector ID, report ID, verified caller context, approved configuration version and provider response metadata. Outputs: a data-flow diagram, operation/permission matrix, permitted destination policy, rejection behavior, owner list, and threat register with at least six threats. Include IPv4/IPv6, DNS changing answers, proxy-side resolution, redirects, certificates, credential scope, response size/time, diagnostic confidentiality and revocation. Use symbolic addresses for diagrams. Specify independent approval and rollback for a policy update; explain why a hostname string check alone cannot establish actual peer identity or network authorization. Include a test matrix of allowed/denied decisions and expected call counts using simulated transports, and a separate list of production validations for an authorized platform owner. Do not run any network test or implement custom DNS code.

**Guidance:** first draw the data plane separately from the control plane; then identify which component owns which trust assumption; then map each threat to a control/test/owner. Hints: (1) DNS may change after a policy check; (2) authorization is about operations, not just addresses; (3) a credential belongs to a tenant/provider scope. **Acceptance:** no arbitrary caller URLs or credentials, separate verified permission and destination policy, default-deny egress described, no automatic cross-destination redirect, actual-network verification explicitly not performed. Submit design and risk register, then defend one trade-off and one residual risk without AI.

### Exercise D — Independent adapter failure contract (advanced implementation)

**Theory:** §§4–7, M09 regression testing, M17.11 diagnostics. **Prerequisites:** exceptions, contexts, test doubles. **Purpose:** design an adapter variant from requirements rather than memorizing the guided solution. **Workspace:** new temporary `status_client.py` and `test_status_client.py` only. **Problem:** expose a single operation ID `status` mapped to `https://status.example.invalid/v1/status`; one trusted grant permits it; response must be exactly one of `READY` or `BUSY` in UTF-8 with at most 16 raw bytes, identity-only content encoding, status 200 and `text/plain`. Optional length must be valid, no larger than cap, and match received bytes. No credentials needed for this fictional service. Require a local mock transport, explicit verified-TLS intent, no redirects or ambient proxy configuration, one-second connect and two-second other phase settings. No retries. Stable domain errors must not contain raw upstream text.

Examples: `status` with grant and response chunks `b"RE"`, `b"ADY"` returns `READY`; denied grant produces a permission error before transport; status 302 with fictional Location results in one call and no accepted result; `b"UNKNOWN"` fails semantic validation; 17 bytes fail cap; simulated read failure yields a safe error and cleanup. These examples are the oracle, not implementation instructions. Design tests for type/operation rejection, authorization, exact URL/method, flags, redirects, header rejection, size at and above cap (16 bytes can pass size validation but still fail semantic validation), UTF-8, invalid body value, timeouts and recovery. Verify no authorization header on requests and safe diagnostics for a synthetic sentinel exception. Explain why successful HTTP transport is not the same as successful business validation.

**Guidance:** decompose policy selection, request construction, metadata verification, bounded reading, semantic validation, failure mapping and ownership; code after tests are outlined. Hints: (1) put pure policy decisions before resource acquisition; (2) distinguish status/format failures from semantic errors; (3) count calls and close events rather than relying on exception truthiness. Use a small local negative control that changes one allowed response value or boundary and demonstrate the relevant test fails, then restore original code. **Acceptance:** at least 15 independently reasoned tests, including zero sensitive calls for rejection, exact request, no retry, safe error and resource cleanup; all pass after restoration. Submit requirements, implementation, test results and a short explanation of why no live network was needed. Compare your design against the guided lab only after completing your own attempt.

## 9. Knowledge assessment and mastery verification

Answer the following questions independently in writing. Explain the mechanism and one limitation, not just a definition. Questions are not answer keys; the preceding lesson gives the concepts. Use diagrams or small reasoning examples where helpful, without real network requests.

1. Explain SSRF using the confused-deputy concept. Why can a service have greater network reach than its caller?
2. Identify four distinct sources of untrusted outbound request data, including one source in an AI system.
3. Draw a trust boundary from caller to HTTP client to response parser. Which component owns each security decision?
4. Distinguish a valid URL, an allowed origin and an authorized operation.
5. Explain what `urlsplit` returns and what it cannot prove. Why can comparing a substring of a URL be unsafe?
6. Why should scheme, hostname, port, path and method be separate policy concerns?
7. Calculate the number of addresses in an IPv4 `/28` range. Does that count prove that all addresses are reachable?
8. Explain why `is_private` or `is_global` alone cannot express an organization's egress policy.
9. Draw the time-of-check/time-of-use relationship in a changing DNS answer. Why does checking DNS once not guarantee the actual connection destination?
10. Why does an approved hostname not guarantee that the response or actual network path is safe?
11. Explain the difference between a redirect response and automatically sending another request. What evidence demonstrates the latter did not occur in this lab?
12. What does `trust_env=False` control? Why is it not a network sandbox?
13. Explain how TLS verification differs from authentication of the caller and authorization of the requested report.
14. Why should the application own credential selection and not forward arbitrary incoming headers?
15. Distinguish connect, read, write and pool timeouts from a total deadline. For four hypothetical 1.2-second reads and 0.4 seconds of other work, compute elapsed time; is a 2-second read timeout necessarily violated?
16. Why must a response cap be enforced even if a `Content-Length` is present? What does the application cap exclude?
17. Why do `iter_raw` and `iter_bytes` matter when compression is involved? Why does our lab decline compressed responses?
18. Explain what happens for a 127-byte accumulator and next chunk of one byte vs two bytes. Which exact boundary condition preserves valid input?
19. Why can a UTF-8 character span multiple chunks? Explain the difference between 64 `é` code points and 128 bytes.
20. Why do both response and client require explicit lifetime ownership? What should happen on a midstream failure?
21. What is established by checking mock request timeout metadata? What is not established?
22. Why is asserting an error without asserting absence of a transport call insufficient for an invalid-operation test?
23. Explain how the constructor spy and local stream counter strengthen test evidence without contacting a server.
24. Give an example of a policy that can be verified locally and a separate production validation owned by a network engineer. Explain why test success does not prove complete SSRF prevention.

### 9.1 AI-assisted coding verification and independent defence

Do not ask AI to write your independent exercise before attempting it. After your first implementation and tests, you may request a review using fictional data only. Verify every suggestion against the contract and relevant official library documentation. Reject suggestions that introduce caller-selected URLs, hidden redirect behavior, `verify=False`, automatic header forwarding, arbitrary network requests, unbounded response reads or weaker tests. A claim that a mock proves real network restrictions is a review defect. Inspect the diff, ensure no tests were deleted/skipped or replaced with mocks of the function under test, and rerun collection and all cases. Never paste real credentials, internal endpoints, environment dumps or confidential responses into AI.

For independent defence, explain each line of policy selection and the body cap without AI, then implement a previously unseen small requirement variation chosen by a reviewer, e.g. a different allowed report and byte cap using only synthetic fixtures. The reviewer should specify expected outcomes before seeing your code and withhold one valid and one invalid case until the implementation is complete. Run those holdout cases without changing the contract. If no reviewer is available, record the holdout verification as pending rather than claim independent review. This is separate from copying and passing the provided suite.

### 9.2 Evidence packet and lesson mastery gate

Record actual Python, HTTPX, pytest, interpreter, OS and relevant environment versions (no environment dump); the exact commands and exit statuses; the test collection count and failures/skips; expected versus actual outputs; source code hashes or local diff of the controlled regression; test-plan-to-requirement mapping; a threat register; independent exercise results; and explicitly unverified risks. Preserve test files while modifying implementation; do not treat a green suite with missing tests as completion. The evidence record belongs in your own private learning workspace, not as an unauthorized addition to the curriculum project tree.

**Proposed lesson-level mastery conditions (all required):**

- Explain all 24 questions with correct core reasoning; correct any misunderstanding about authorization, TLS, DNS or timeout semantics before progressing.
- Run the exact guided lab with the expected positive and negative behavior; inspect all collected tests and show no unexplained skips or failures.
- Demonstrate no request for invalid and unauthorized operation; exactly one request for a supported operation and redirect refusal; actual byte cap and context cleanup under exercised failures.
- Complete exercises A–D independently and satisfy their individual acceptance conditions; explain the trade-offs and remaining deployment risks.
- Demonstrate controlled negative control and restoration without weakening tests; defend the implementation and complete the independent variation/holdout verification where available.
- State that the lab is local only; no real network, TLS, DNS, proxy or platform enforcement has been validated by it. Observe all safety requirements.

If required evidence is missing, mark **PENDING** or **BLOCKED**. If tests fail for the intended contract, mark **NEEDS REWORK**, reproduce and fix the root cause, rerun relevant and full tests. Mark mastery verified only after independent evidence and applicable module governance are satisfied. Reading a lesson, copying its implementation or receiving a completed file is not mastery. This gate is a teaching proposal and does not override approved stage/module completion standards.

## 10. Curriculum connections and downstream dependencies

This lesson follows `11-secure-configuration-and-secret-redaction-tests.md` in the scheduled inventory. It reuses M17.01 input boundaries, M17.08 threat register, M17.10 resource budgets, M17.05 credential scope and M17.11 safe errors. M14.15 and M14.19 own foundational networking/HTTP APIs; this file adds defensive decision-making and verification rather than reteaching the complete HTTP library.

The next scheduled lesson is `07-static-analysis-with-bandit-and-pip-audit.md` under SC05-Security-Scanning-and-Dependency-Supply-Chain. Static source checks and dependency advisories supplement behavioral evidence; neither a clean scanner nor a passing mock test proves comprehensive SSRF protection. M17.12 owns trusted indexes and dependency confusion, and the module project integrates secure interfaces, local file/command operations and their tests. M18.09 extends timeout/retry/deadline policy, M19 concurrency introduces resource/cancellation issues, and M20 develops stronger testing architecture and failure evidence. Later DevOps/platform, data engineering, MLOps and AI engineering tracks own deployment-level egress, service identity, distributed resource isolation and specialized tool permissions. Use these connections to understand prerequisites and downstream responsibilities, not as permission to skip the current mastery work.
