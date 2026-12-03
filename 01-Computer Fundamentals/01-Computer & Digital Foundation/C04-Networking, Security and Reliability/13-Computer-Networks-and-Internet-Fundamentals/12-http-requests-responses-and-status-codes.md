# 12 — HTTP Requests, Responses and Status Codes

| Curriculum level | Original location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C04-Networking, Security and Reliability/` |
| Module | `13-Computer-Networks-and-Internet-Fundamentals/` |
| File | `12-http-requests-responses-and-status-codes.md` |

**Learning level:** Beginner to integrated foundational understanding.

**Central question:** Once a client can reach a service, how does it express what it wants, how does the service communicate the outcome, and how can an engineer distinguish a failed application request from a failed network connection?

**Study method:** Predict → draw → calculate → inspect → explain → correct. Record your work in L12 of `learning-notes.md`. All message examples, headers, timings and service scenarios below are synthetic (S) or expected unless you personally observe and record them. Only the explicitly authorized, loopback-only fixture in section 12 is intended for live execution. No public API, paid service, credentials, packet capture or configuration change is required.

## 1. Learning objectives and prerequisite readiness

By the end of this lesson, independently:

- Explain HTTP as an application-layer request-response protocol, distinct from TCP, UDP, IP and DNS.
- Break a URL into scheme, host, optional port, path, query and optional fragment.
- Interpret a simple HTTP/1.1 GET request and its response, including header fields, status and content.
- Distinguish GET, HEAD and POST, and explain safe and idempotent method semantics.
- Classify 1xx, 2xx, 3xx, 4xx and 5xx statuses and reason about important individual codes.
- Distinguish an HTTP error response from name-resolution, connection and transfer failures.
- Explain how sessions can exist despite HTTP's stateless semantics, and how intermediaries affect evidence.
- Compare HTTP/1.1, HTTP/2 and HTTP/3 at an architectural level.
- Safely observe a local 200 and 404 response, inspect headers, and compare HTTP status with the client's exit status.
- Explain why repeating a POST after an ambiguous failure may duplicate an operation and why a 200 alone does not prove business correctness.

### 1.1 Recall the prerequisites

| Previous lesson | Recall before continuing |
|---|---|
| 04 — TCP/IP layers | Application messages travel through lower-layer delivery mechanisms. |
| 06 — Address scope | `127.0.0.1` refers to IPv4 loopback in the current networking context. |
| 09 — DNS | A name may resolve to one or more addresses; resolution does not prove service availability. |
| 10 — TCP and UDP | TCP offers a byte stream, not message boundaries; QUIC offers streams over UDP. |
| 11 — Ports and sockets | A local listener and an established connection are distinct. |

**Readiness check:** Why does a correctly resolved hostname not guarantee an HTTP response? Why might `127.0.0.1:8765` be reachable from the same host but not another computer? How can an application distinguish one message from another in a TCP stream? If you cannot explain these, revisit the relevant lessons before proceeding. You do not need to know API programming, HTML development or TLS cryptography yet.

## 2. What HTTP is and why it exists

Hypertext Transfer Protocol (HTTP) is a set of communication rules that allows clients and servers to exchange requests and responses about resources. A resource is something identified by a URI: for example, a document, a model's metadata, a dataset manifest, or a conceptual job. A representation is information describing a resource, such as a JSON document, HTML page or image. A resource need not correspond to a physical file. The same resource can have different representations.

A client is the participant that initiates an HTTP request. A server is the participant that responds to it. These are roles in a particular exchange, not permanent hardware categories. A backend service can act as a server to a mobile app and as a client to another backend.

```text
Client application                      Responding HTTP server
       |                                        |
       |--- request: retrieve a resource ------->|
       |                                        | process request
       |<-- response: outcome and content -------|
       | interpret result                        |
```

A browser uses HTTP to fetch pages and associated resources. A non-browser client uses the same HTTP semantics to communicate with an API (application programming interface). An API is an agreed interface between software components; HTTP is one common means of implementing a remote API, not a synonym for API. REST is an architectural style; not every HTTP API is RESTful.

### 2.1 HTTP is not the network itself

| Responsibility | Mechanism, in an ordinary direct HTTP/1.1 example |
|---|---|
| Find an address for a hostname | System name resolution, often DNS |
| Choose a destination and route | IP and routing |
| Carry ordered bytes between endpoints | TCP |
| Describe the requested operation and result | HTTP |
| Carry frames to the next hop | Ethernet or Wi-Fi on relevant links |

For HTTPS, cryptographic protection is also involved. Lesson 13 covers that mechanism. HTTP/3 uses QUIC over UDP instead of ordinary TCP, so the table is not a universal implementation diagram.

A functioning lower layer makes higher-layer communication possible, but cannot guarantee a correct application outcome. A TCP connection can succeed even when the HTTP service refuses a request. Conversely, an HTTP response received from a cache or gateway does not prove that a particular origin server was contacted.

## 3. URL anatomy — identifying the target

A URL (Uniform Resource Locator) is a kind of URI that identifies a resource through an access mechanism. Consider this **synthetic** example; do not visit it:

```text
http://127.0.0.1:8765/index.html?view=summary#intro
|       |         |    |          |            |
scheme  host     port path       query        fragment
```

| Component | Example | Meaning |
|---|---|---|
| Scheme | `http` | Access mechanism; `https` requests secured HTTP communication. |
| Host | `127.0.0.1` | Host identifier, here a numeric IPv4 address rather than a DNS name. |
| Port | `8765` | Explicit service port. If omitted, HTTP defaults to 80 and HTTPS to 443. |
| Path | `/index.html` | Resource identifier within the target's namespace; not necessarily a disk path. |
| Query | `view=summary` | Additional target data; interpretation depends on the application. |
| Fragment | `intro` | Client-side reference to a part of a representation; not sent as part of the HTTP request target. |

The `?` introduces the query and `#` introduces the fragment. Query parameters often look like `key=value` pairs separated by `&`, but the application defines the interpretation. A query is not automatically a database query. A percent-encoded value such as `hello%20world` represents a space in this example. Do not manually concatenate untrusted values into URLs; use appropriate encoding mechanisms in later programming lessons.

### 3.1 URL versus request target versus endpoint

For an ordinary direct HTTP/1.1 request to the example URL, the request line contains the path and query, not the fragment. The Host field identifies the target authority including the non-default port:

```http
GET /index.html?view=summary HTTP/1.1
Host: 127.0.0.1:8765

```

A proxy may use a different request-target form, and other HTTP versions use different framing. The host and port identify a network service destination in this example, while path and query tell HTTP which target is requested. Two paths on one endpoint may produce entirely different outcomes.

**Worked example:** `https://api.example:8443/jobs?id=42#result` uses HTTPS, host `api.example`, port 8443, path `/jobs`, query `id=42`, and fragment `result`. The host is synthetic, not a live test target. The ordinary origin-form request target would be `/jobs?id=42`. HTTPS is not restricted to port 443, and port 8443 alone does not guarantee TLS.

An IPv6 literal in a URL uses brackets to disambiguate its colons from the port separator: `http://[::1]:8765/index.html`. This is a notation example only; the lab binds IPv4 loopback and does not promise an IPv6 listener.

**Privacy rule:** Do not put passwords, API keys or private prompts in URLs. URLs may appear in histories, access logs or other records. Headers and bodies can also contain secrets; none should be published in diagnostic notes.

## 4. HTTP request messages

HTTP requests communicate intent, target and optionally content. The following examples use a simplified HTTP/1.1 textual representation. Actual HTTP/1.1 lines are separated by CRLF (carriage return and line feed); an empty line separates the header section from the optional message body. Do not assume the displayed Markdown line endings are a ready-to-transmit wire message.

### 4.1 A basic GET

```http
GET /index.html HTTP/1.1
Host: 127.0.0.1:8765
Accept: text/html

```

| Part | Value | Interpretation |
|---|---|---|
| Method | GET | Request a representation of the target resource. |
| Request target | `/index.html` | Identify the requested resource. |
| Version | HTTP/1.1 | Message syntax used in this example. |
| Host | `127.0.0.1:8765` | Target authority. |
| Accept | `text/html` | Communicate a preferred media type; not proof the server will return it. |
| Empty line | — | End of header section. |
| Body | Absent | This ordinary GET has no request content. |

HTTP/1.1 requires a Host field. A server may use it to select a virtual host: multiple logical websites or services can share one IP and port. The protocol method is case-sensitive; header field names are case-insensitive. The meaning of each header's value follows the field's own rules.

GET content has no generally defined semantics and can cause interoperability or security problems. Do not attach a body to GET merely because a client library permits it. Later API design lessons will define appropriate resource and method contracts.

### 4.2 A conceptual POST

```http
POST /jobs HTTP/1.1
Host: api.example
Content-Type: application/json
Content-Length: 14

{"task":"sum"}
```

This is a paper example, not a command. The 14-byte body (ASCII characters encoded as UTF-8, no trailing newline) describes a hypothetical job. A server could accept it, reject it, or implement a different operation. The path and method are interpreted by that service. POST does not inherently mean creation, nor does it automatically mean an operation is safe to repeat.

The request body contains application content. The TCP payload carrying these bytes includes HTTP control information as well. Recall lesson 04: what is a payload depends on the layer under discussion.

## 5. HTTP response messages

The response communicates how the request was handled and may contain a representation or other content. A successful response in the conceptual example could be:

```http
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 14

network-lab-ok
```

Assume the body has exactly 14 ASCII bytes with no trailing newline. This synthetic response is deliberately not a prediction of Python's exact version, headers or content type.

| Part | Meaning |
|---|---|
| `HTTP/1.1` | Protocol version in this message format. |
| `200` | Numeric status code. |
| `OK` | Optional human-readable reason phrase in HTTP/1.1; clients should rely on the code, not the phrase. |
| `Content-Type` | Description of the content's media type and, where applicable, character encoding. |
| `Content-Length` | Number of octets indicated by the field, subject to message semantics. |
| Empty line | End of header section. |
| `network-lab-ok` | Example response content. |

A missing file in the local fixture is expected to yield a 404 response. It may include a small HTML explanation and different headers. It is still a valid HTTP exchange if the transfer completes normally. A response body is not required for every response: HEAD responses have no message content, and 204 and 304 have special no-content rules. For HEAD and 304, a Content-Length field can describe the length a corresponding representation would have under specified conditions, rather than bytes actually delivered in that response.

### 5.1 Headers and body have different jobs

| Field | Typical use | Important limit |
|---|---|---|
| `Accept` | Client's preferred media types | Does not guarantee matching content. |
| `Content-Type` | Media type of associated content | Does not prove the data is valid or safe. |
| `Content-Length` | Content length or specified representation length | Not total network bytes; not required in every response. |
| `Authorization` | Credentials for request authentication | Never copy real values into shared evidence. |
| `Cookie` / `Set-Cookie` | Carry or establish state-related information | Often sensitive; never publish live values. |
| `Location` | Target information for certain responses, such as redirects or creation | Do not blindly follow untrusted targets. |
| `Retry-After` | Suggested delay or date before a follow-up request | Does not authorize a retry or make it idempotent. |
| `Cache-Control` | Caching directives | Does not mean a cache is definitely present. |

HTTP/1.1 supports different message-framing methods; for example, a response can use chunked transfer coding rather than a known content length. A connection close can delimit some responses. Incorrect framing can make a transfer incomplete even when a status line has arrived. Later software engineering lessons cover message parsing and security in detail.

## 6. HTTP methods — expressing intent safely

Methods communicate the requested semantics. This is independent of how the server implements the operation internally. A correct service should honor the advertised semantics, but misconfigured or malicious services may not.

| Method | Intended meaning (simplified) | Safe? | Idempotent? |
|---|---|---|---|
| GET | Retrieve a representation | Yes | Yes |
| HEAD | Like GET but without response content | Yes | Yes |
| POST | Ask target to process the supplied content | No | Not by default |
| PUT | Create or replace target resource state with the supplied representation | No | Yes |
| DELETE | Remove the association between target URI and its current functionality | No | Yes |
| PATCH | Apply a set of changes to a resource | No | Not guaranteed |
| OPTIONS | Ask about communication options | Yes | Yes |

GET, HEAD and POST are the core focus. PUT, DELETE, PATCH and OPTIONS are awareness only; no live write operation is required. TRACE is also defined as safe in the HTTP specification, but is outside this exercise and must not be issued.

**Safe** means the requested semantics are read-oriented, not that no side effect is possible. A GET may generate logs, consume resources, or incur billing in an API. A broken service can wrongly modify state on GET. Safe does not mean authorized or free.

**Idempotent** means the intended server-side effect of multiple identical requests is the same as the effect of one such request. It does not mean every response is identical. For example, deleting an already removed resource might return 404 after the initial successful deletion. That does not by itself violate DELETE's semantics. PUT is idempotent for the same target and representation under the method contract, although logging, concurrent changes and other effects may vary.

### 6.1 HEAD versus GET

HEAD requests metadata without the response content that GET would normally carry. A server should generally send the corresponding GET headers, but may omit fields whose values can only be determined while generating content. A HEAD 200 does not prove a subsequent GET will transfer its body successfully. A HEAD implementation may differ or be unsupported in a particular service.

### 6.2 POST and an ambiguous outcome

```text
Client                Job API                 Worker/storage
  |--- POST /jobs ----->|                         |
  |                     |--- create job ---------->|
  |                     |<-- job created ----------|
  |     response lost X |                         |
  | timeout             |                         |
  |                     |                         |
  |--- repeat POST ---->|--- possible new job ---->|
```

The client knows it did not receive a complete expected response; it does not know whether the first operation took effect. TCP reliability does not provide an exactly-once business transaction. The second request might schedule another job and incur additional compute cost.

If an API explicitly supports a stable operation identifier or idempotency key, its documented behavior may allow retry without duplicating the intended effect. Merely sending an arbitrary header does not implement deduplication. The server must recognize the identifier and handle repeated operations correctly. If there is no such contract, use a documented job-status lookup or ask for authorized reconciliation rather than blindly resending. No retry loop is part of this lesson.

## 7. Status codes — interpreting the outcome

An HTTP status code is a three-digit number associated with a response. The first digit identifies its class. The final response describes how the responding HTTP component handled the request. An exchange can also contain informational responses before its final response. The status code is evidence about a particular exchange, not a universal report about the network, all backend dependencies or the user's business goal.

| Class | Name | Meaning |
|---|---|---|
| 1xx | Informational | Interim information before the final outcome, with special protocol-switching behavior for 101. |
| 2xx | Successful | Request accepted or handled successfully according to the method and specific status. |
| 3xx | Redirection | Further client action or a previously stored representation may be involved. |
| 4xx | Client error | Responding component considers the request unacceptable or unable to be fulfilled under the relevant semantics. |
| 5xx | Server error | Responding component reports an inability or failure to fulfill the request. |

The classification is semantic, not a reliable assignment of blame. A 403 can arise from a gateway policy or a misconfigured permission system; a 502 may arise because an upstream connection failed. Treat each code as a starting point for investigation.

### 7.1 Common success and redirection statuses

| Code | Meaning | Engineering interpretation |
|---|---|---|
| 100 Continue | Interim signal that the request can continue | Not the final result. |
| 200 OK | Request succeeded under its semantics | Check expected content, media type and business result. |
| 201 Created | Request resulted in resource creation | A created job resource need not imply its work is finished. |
| 202 Accepted | Accepted for processing, not completed | Check the documented job status; the eventual task may fail. |
| 204 No Content | Successful response with no content | Do not attempt to parse an absent JSON body. |
| 206 Partial Content | Successful transfer of selected ranges | Verify expected ranges; not automatically a complete file. |
| 301 Moved Permanently | Target has a permanent new URI | Use the approved target; verify redirect behavior. |
| 302 Found | Target temporarily associated with another URI | Follow only under appropriate policy and method handling. |
| 303 See Other | Another URI provides an indirect response | Typically followed with a retrieval request. |
| 304 Not Modified | A conditional retrieval can use a stored representation | Not an ordinary redirect to another location; no content. |
| 307 Temporary Redirect | Temporary redirect preserving method if followed automatically | Be cautious with request content and credentials. |
| 308 Permanent Redirect | Permanent redirect preserving method if followed automatically | Verify destination and configuration. |

For historical compatibility, a client may change POST to GET when following certain 301 or 302 responses. Do not rely on the same behavior across tools or allow a redirected write operation without knowing the policy. No redirect following is needed in the lesson's fixture.

### 7.2 Common request-related statuses

| Code | Meaning | First safe reasoning step |
|---|---|---|
| 400 Bad Request | Invalid or otherwise unacceptable request | Inspect sanitized syntax, parameters and schema. |
| 401 Unauthorized | Valid authentication credentials are missing for the target | Inspect the authentication challenge and approved credential configuration; do not share tokens. |
| 403 Forbidden | Request understood but refused | Inspect permissions and policy; do not assume changing passwords will help. |
| 404 Not Found | Target representation not found or its existence not disclosed | Confirm documented path, environment and responding component. |
| 405 Method Not Allowed | Known method not supported by this target | Consult the API contract and the response's Allow field. |
| 408 Request Timeout | Server did not receive a complete request in its waiting interval | Distinguish received HTTP 408 from the client's own timeout. |
| 409 Conflict | Conflict with current target state | Inspect state and reconcile rather than repeating blindly. |
| 413 Content Too Large | Request content exceeds what the server is willing or able to process | Check size limits and request design. |
| 415 Unsupported Media Type | Request content format is unsupported | Verify Content-Type and encoding. |
| 422 Unprocessable Content | Content syntax/type understood but instructions cannot be processed | Validate fields and business constraints. |
| 429 Too Many Requests | Rate limiting | Stop and inspect quotas, policy and any Retry-After information. |

A 401 response must include an applicable authentication challenge in `WWW-Authenticate`. A 403 does not necessarily imply the client is authenticated. A 404 may intentionally conceal a protected resource. Do not probe protected paths to distinguish those possibilities.

### 7.3 Common server-related statuses

| Code | Meaning | First safe reasoning step |
|---|---|---|
| 500 Internal Server Error | Unexpected server condition prevented fulfillment | Review authorized, correlated service evidence. |
| 501 Not Implemented | Server lacks functionality required to fulfill request | Check whether the method or feature is supported. |
| 502 Bad Gateway | Gateway/proxy received an invalid response from an upstream server | Inspect upstream health and gateway evidence if authorized. |
| 503 Service Unavailable | Server temporarily unable to handle request, e.g. overload or maintenance | Check service health and any Retry-After information; avoid retry storms. |
| 504 Gateway Timeout | Gateway/proxy did not receive a timely upstream response | Separate downstream response from upstream timing; inspect correlated evidence. |

A 504 proves that an HTTP response reached the client, assuming the observation is genuine. It does not prove the origin server was down or that an upstream operation never occurred. An intermediary can generate the status even when the origin was not successfully reached.

### 7.4 Worked examples: same endpoint, different outcomes

In the synthetic local fixture the two requests below have the same host, port and method:

```text
GET /index.html    -> 200 + expected marker content
GET /missing.txt   -> 404 + optional error representation
```

The path changed, not necessarily the network. A 404 is a meaningful application-level observation. It is not evidence that DNS failed. In this exact numeric loopback example, ordinary hostname resolution is not required. In a remote exchange, a cached address or intermediary could account for how the HTTP response was reached.

Now compare three independent cases:

| Observation | What can be concluded | What remains unknown |
|---|---|---|
| 200 with expected synthetic marker | Responding fixture returned the expected content | Performance under load, public reachability, unrelated routes |
| 200 with `{"state":"failed"}` in a hypothetical job-status API | The HTTP retrieval succeeded; reported job state is failed | Why the job failed, whether other work succeeded |
| No HTTP status and connection failure | Client did not establish the intended connection in this attempt | Exact cause until listener, address, route and policy evidence is examined |

The first two cases show why application success must be defined according to the API's contract. A job-status endpoint may correctly return 200 while reporting that a previously submitted job failed.

## 8. Stateless HTTP, sessions, and intermediaries

HTTP is stateless at the protocol semantics level: the meaning of a request is not determined simply by its position on a particular connection. This does not prohibit a server from storing data or remembering a user. HTTP connections can also be reused independently of application sessions.

A session is an application-level mechanism for associating interactions with a continuing context, for example a shopping cart or authenticated login. One common design uses an opaque session identifier carried in a cookie. The server looks up associated state in memory or storage; another design may use a signed token. This lesson does not teach implementation or authentication design.

```text
Conceptual exchange, no actual credential values:
Client -> login request -> server
Client <- response with Set-Cookie (session identifier) <- server
Client -> later request with Cookie (same identifier) -> server
Client <- response based on authorized session context <- server
```

A cookie is not automatically a secure authentication mechanism; attributes, protection, server validation and lifetime matter. Never copy real session identifiers into the journal. A new TCP connection can carry a request for an existing session, and a persistent TCP connection does not prove a user is authenticated.

### 8.1 Origins, gateways and caches

An origin server is responsible for the authoritative response for a resource. A reverse proxy or gateway may receive the request on behalf of an origin, route it, enforce policy or generate a response directly. A forward proxy acts as an intermediary for clients. A cache can reuse an eligible stored response without contacting the origin for every request.

```text
Client ---- HTTP exchange ----> Gateway ---- separate exchange ----> Origin
       <--- response ----------          <--- upstream result ------
                               |
                               +-- policy / cached response / error
```

A 429 from a gateway may be caused by gateway limits. A 502 or 504 may represent an upstream issue. A 200 from a cache can describe a stored representation rather than current origin availability. The responding component and scope of the observation matter. Later lessons cover proxy and VPN awareness and TLS termination; no proxy configuration is needed here.

## 9. HTTP versions — same semantics, different representation on the wire

The HTTP methods and status-code meanings are largely shared by modern HTTP versions. Their message framing and transport mechanisms differ.

| Version | Simplified transport model | Framing and concurrency |
|---|---|---|
| HTTP/1.1 | Typically TCP; HTTPS additionally uses TLS | Textual start lines and header sections; bodies have defined framing, not necessarily text. Connections can be reused. |
| HTTP/2 | TCP; HTTPS typically uses TLS | Binary frames and multiplexed streams over one connection. TCP loss can delay multiple streams on the same connection. |
| HTTP/3 | QUIC over UDP, integrating TLS 1.3 security | HTTP fields and data carried in QUIC streams; independent stream delivery reduces cross-stream transport head-of-line blocking, not all latency or congestion. |

Do not assume an HTTP/2 or HTTP/3 message literally starts with `GET / HTTP/1.1`. The textual examples in this lesson represent HTTP/1.1. HTTP/2 and HTTP/3 use structured fields including pseudo-header fields to communicate method, target and status. A command-line client may print a convenient textual interpretation of such messages; it need not match transmitted bytes.

A simplified direct request path is:

```text
URL -> name resolution if necessary -> destination selection
    -> transport establishment (or connection reuse)
    -> TLS for HTTPS, integrated with QUIC for HTTP/3
    -> HTTP request -> responding HTTP component
    <- HTTP response <- client interprets status, fields, content
```

The order and number of network operations vary with cached names, connection reuse, proxies, protocol negotiation and implementation. A browser may fetch many resources for a single page; one page view is not necessarily one request. One HTTP request may span many TCP segments, and one segment can carry parts of multiple messages. Do not infer packet counts from HTTP request counts.

## 10. Worked calculations — bytes, rates and retry consequences

All numbers in this section are synthetic, not measurements. Use decimal bytes unless otherwise specified. Never equate HTTP body length with total bytes transferred across a network.

### 10.1 Content length and UTF-8

The body `network-lab-ok` contains 14 ASCII characters, each one byte in UTF-8. With no trailing newline the corresponding content length is 14 bytes. With an LF appended, it is 15 bytes; with CRLF appended, it is 16 bytes.

The string `café` has four characters but five UTF-8 bytes: `c`, `a`, `f` contribute three bytes and `é` contributes two. If this exact string is an uncompressed HTTP body, the content length is 5, not 4. For JSON, escaped text and actual encoding can change the serialized byte count. Measure the actual bytes when constructing messages in later programming lessons.

### 10.2 HTTP/1.1 header section size versus content

Take this synthetic response with explicit CRLF line endings and no trailing newline in the body:

```text
HTTP/1.1 200 OK\r\n
Content-Type: text/plain\r\n
Content-Length: 14\r\n
\r\n
network-lab-ok
```

Count the actual CRLF as two bytes, not as four visible backslash characters. The status line is 17 bytes including CRLF, Content-Type line 26 bytes, Content-Length line 20 bytes, and the empty separator 2 bytes. Thus control section = 65 bytes; content = 14 bytes; simplified HTTP message = 79 bytes. The body fraction is 14 / 79 × 100 ≈ 17.72%. TCP/IP headers, link framing, acknowledgments, connection setup and possible security records are not included. No actual server is expected to emit exactly these headers.

### 10.3 Request success rate versus application correctness

A synthetic inference endpoint receives 100 attempted requests. 90 receive complete 200 responses, 4 receive 429, 3 receive 503 and 3 fail without an HTTP status. Of the 90 successful HTTP responses, 85 satisfy the defined application validation.

- HTTP 200 rate among all attempts = 90 / 100 × 100 = 90%.
- HTTP response rate = (90 + 4 + 3) / 100 × 100 = 97%.
- Validated application success rate among all attempts = 85 / 100 × 100 = 85%.
- Validation success among 200 responses = 85 / 90 × 100 ≈ 94.44%.

Denominators must be stated. A dashboard that excludes transport failures may look healthier than one that includes all attempts. These results do not measure model accuracy on a representative evaluation dataset.

### 10.4 Retry cost and Retry-After

Assume 10 job submissions time out after the server accepted every initial request. A naive client repeats all 10, creating 10 additional jobs. If each job consumes 3 compute units, the intended cost is 10 × 3 = 30 units, actual cost is 20 × 3 = 60 units, and duplicate cost is 30 units. This is a hypothetical scenario, not a vendor billing policy. Without operation tracking, the client cannot know from a timeout alone whether this happened.

A hypothetical 429 response with `Retry-After: 120` indicates a requested waiting period of 120 seconds, or 2 minutes. If received at 10:00:00 and interpreted as delay-seconds, the indicated time is 10:02:00. Retry-After can also use an HTTP-date. Respect the service's policy and request semantics; this is not a command to retry at that exact moment. Do not sleep or send a retry in the exercise.

## 11. Evidence-based diagnosis and industry applications

Start with the exact symptom. Separate the observation, possible cause, next check and evidence boundary. Avoid declaring that DNS, firewall, network, model or server is broken solely from a status or error.

| Observed symptom | Possible explanation | Bounded next step / limitation |
|---|---|---|
| Name lookup fails | DNS or system resolution issue | Confirm the intended name and approved resolver context; no public retry loop. |
| Connection refused | Listener absent, incorrect endpoint or active rejection | Inspect your own listener and bind scope; not proof of a remote outage. |
| TLS validation fails | Identity, trust, certificate or clock issue | Stop and document; do not disable certificate checks. |
| Client timeout | Connect or transfer delay, policy or stalled service | Record phase and exact client error; outcome of a write may be unknown. |
| Received 401 | Authentication challenge | Review approved credential setup without exposing secrets. |
| Received 403 | Policy or permission restriction | Check authorization; never bypass access control. |
| Received 404 | Wrong target or responding component concealed/missed it | Compare exact documented path and environment. |
| Received 429 | Rate or quota restriction | Stop; inspect documented limits and safe retry policy. |
| Received 502/503/504 | Gateway or server inability | Use authorized service logs, request identifiers and health evidence. |
| Received 200 with malformed content | HTTP response arrived but contract not satisfied | Validate content type and application schema; no proof of business success. |
| 200 followed by incomplete transfer | Response headers arrived but content transfer failed | Check client exit status and expected byte count. |

### 11.1 HTTP status versus client exit status

A shell exit status describes the command's outcome, not the remote HTTP status. curl normally treats a successfully completed HTTP transfer as successful even if the server returned 404. With `--fail`, an HTTP status of 400 or above normally causes exit 22, subject to documented exceptions. curl's write-out value `000` indicates no HTTP response status was received in the relevant attempt; it is not an HTTP status code. Some failures occur after a status is already received, so examine both values and the actual response body when appropriate.

For a single direct curl request, exit 6 commonly indicates host resolution failure, 7 connection failure, 28 timeout, 60 certificate verification failure. Tool behavior, proxy use, and command options affect interpretation; do not use these numbers as universal OS error codes.

### 11.2 Engineering use cases

| Use case | HTTP reasoning | Evidence to validate |
|---|---|---|
| Model inference API | POST with input, response body with inference result | Schema, model outcome, cost, authorization and duplicate protection |
| Backend health endpoint | GET reports component health | Readiness definition; a successful shallow health check does not prove all dependencies healthy |
| Dataset retrieval API | GET or approved range request | Expected content, length/checksum and authorized source |
| Frontend client | Requests representations and renders responses | Correct path, status, response contract, user experience |
| Asynchronous training job | POST returns 202 or created job resource, GET checks progress | Job state, terminal outcome and operation identity |
| API gateway | Routes traffic and applies policy | Distinguish gateway-produced status from upstream evidence |

Production trade-offs include caching versus freshness, retries versus load and duplicate side effects, detailed diagnostics versus privacy, and connection reuse versus resource limits. Full REST design, authentication implementation, streaming protocols, API gateway configuration, automated retry middleware and distributed tracing remain later topics. For now, practice reasoning about a single exchange and its boundaries.

## 12. Guided practical activity — inspect a local HTTP exchange

**Purpose:** Read the status line, selected headers and body of a controlled local request. Distinguish a successful retrieval, an HTTP error, a HEAD response and a connection failure. This is a lesson-level activity, not the later assessed lab or project.

**Admission:** Use only your own authorized workstation, a normal user account, the same host and network context for both terminals, and a private workspace. Use an existing trusted Python 3 interpreter and curl if available. No installation, administrative privileges, external traffic, router configuration, port forwarding, packet capture, disabling security controls or real credentials are required. Do not run any of the conceptual POST, PUT, DELETE or PATCH examples. If policy prevents local service creation or direct loopback access, stop and complete the supplied paper exercise; mark the live component pending.

### 12.1 Prepare and predict

1. Check existing tool availability using `python3 --version` (Linux/macOS), `py --version` or `python --version` (Windows), and `curl --version` (Linux/macOS) or `curl.exe --version` (Windows PowerShell). Use the appropriate installed interpreter; do not install anything for this exercise. If the command is missing or unfamiliar, ask the mentor or defer the live component.
2. Create a **new empty** folder named `http12-fixture` in your private workspace using an existing file manager or editor. Create exactly one file, `index.html`, with the synthetic marker text `network-lab-ok`. Verify the actual extension, ensure `missing.txt` does not exist, and ensure the directory contains no other files, symlinks, credentials or private material. An editor may append a newline; record this possibility rather than assuming an exact body length.
3. Predict the status and expected body for GET `/index.html`, GET `/missing.txt`, and HEAD `/index.html`. Predict what changes after stopping the server. Write your predictions before testing.
4. In terminal A, enter only the fixture directory and confirm it with `pwd` (POSIX shell) or `Get-Location` (PowerShell). Review the local TCP listener list as learned in lesson 11. Linux: `ss -ltn`; Windows: `netstat -ano -p tcp`; macOS: `lsof -nP -iTCP:8765 -sTCP:LISTEN` if installed. Inspect only the chosen port. If it is occupied or ownership is uncertain, choose another authorized unused high port such as 8766 and replace **every** occurrence of 8765 in the following activity, including the macOS filter. An empty listing is not an absolute guarantee that a subsequent bind will succeed. Never stop another process or probe an unrelated listener.

### 12.2 Start the fixture

In terminal A, from the verified empty-except-for-the-marker folder, run one appropriate command:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Windows PowerShell alternatives (choose only one installed interpreter):

```powershell
py -3 -m http.server 8765 --bind 127.0.0.1
```

or:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

This temporary standard-library file server is not intended for production. Never use `--cgi`, a wildcard bind, a LAN address or a public tunnel. Keep terminal A open in the foreground. Verify that the server announces the expected numeric loopback address and chosen port; check the listener table from terminal B. If the address, port, ownership or bind scope cannot be verified, stop your own process with Ctrl+C and mark the activity blocked. A bind failure is not permission to change firewall or security settings. Do not proceed against any process other than your fixture.

### 12.3 Request the existing resource

In terminal B, in the same networking context but **outside** the served directory, use the following single-line command. On Windows PowerShell substitute `curl.exe` for `curl` for every example. The first option `--disable` avoids personal curl configuration for this reproducible loopback test. `--noproxy '*'` applies only to this authorized same-host fixture; if bypassing a proxy for loopback is prohibited, defer execution rather than circumvent policy. `--connect-timeout` and `--max-time` bound each attempt. `--include` prints response headers as well as content.

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/index.html
```

Immediately record the exit status using `echo $?` on POSIX shells or `$LASTEXITCODE` on Windows PowerShell. Do not run unrelated commands first. Expected outcome: HTTP 200, marker body `network-lab-ok` (possibly with a newline), curl exit 0. Exact HTTP version, reason phrase, server/date fields, content length and media type depend on the fixture and environment. Python may respond with HTTP/1.0 even when curl sent HTTP/1.1. This is not an error by itself.

Example **synthetic**, shortened output (not an observed transcript):

```http
HTTP/1.0 200 OK
Content-Type: text/html
Content-Length: 14

network-lab-ok
```

Read the status, content type, length if present, and body. Identify the blank line separating headers from body. The `.html` extension may lead the fixture to declare `text/html`; it does not turn the plain marker into a structured web application. Match the marker against what you wrote. Record a small redacted observation, not a complete verbose trace.

### 12.4 Request the missing resource

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --include http://127.0.0.1:8765/missing.txt
```

Immediately record the exit status. Expected: HTTP 404 and ordinarily exit 0 because the HTTP transfer completed. The error page and length may differ. Do not use `--fail` in this step: observing HTTP status separately from the client's transfer success is the learning objective. Explain why the same listener can produce 200 for one path and 404 for another. If an unexpected 200 appears, stop and verify the exact synthetic folder and requested path; do not delete unrelated files to force an outcome.

### 12.5 Request metadata using HEAD

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --head http://127.0.0.1:8765/index.html
```

Expected: 200 headers and no response body. `--head` asks curl to use HEAD and handle its response correctly. Do not substitute `-X HEAD`, which changes the method text but does not necessarily configure curl's transfer handling for a HEAD response. Compare the content length, if present, with the preceding GET; it can describe the corresponding GET representation even though HEAD sends no body. Do not interpret a nonzero header length as bytes of body received.

### 12.6 Compare with a stopped listener and clean up

Stop only your own foreground server in terminal A with Ctrl+C. Inspect the chosen TCP port again from terminal B. Existing TIME_WAIT records are not listeners. If the port is now occupied by another process, do not contact it. Only if your listener is absent and no unrelated listener is present, make one bounded GET to the same URL using the command in section 12.3. Expected: no HTTP response and nonzero exit status (often 7). Report actual behavior, not the expected answer, if policy or the environment differs.

Optionally, to record status and downloaded bytes rather than response content, use the following **instead of**, not in addition to, the final GET after stopping the server:

```bash
curl --disable --noproxy '*' --connect-timeout 3 --max-time 10 --silent --show-error --output stopped-body.txt --write-out 'status=%{http_code} bytes=%{size_download}\n' http://127.0.0.1:8765/index.html
```

Run this outside the served directory in your private notes folder only if `stopped-body.txt` is a new unused filename; do not overwrite anything. `status=000` may appear when no HTTP status was received. It is a curl reporting convention, not a server response. Record exit status separately. If the tool fails to support a needed option, use the earlier command or mark that observation unavailable.

Confirm cleanup: your foreground process has stopped; no listener created by you remains; no configuration settings were changed. Delete only the synthetic temporary files you created if no longer needed, preserving the redacted journal. If cleanup cannot be confirmed, do not mark the activity complete. Do not assume no background processes exist merely because your terminal closed.

### 12.7 Evidence record and fallback

If curl is unavailable but a trusted existing browser can safely access the same local fixture without contacting unrelated endpoints, use the two exact numeric loopback URLs for positive and missing-file observations. Do not use a browser profile that injects credentials, remote extensions or proxy behavior if that would violate policy. Inspect status only if existing developer tools are available and you know how to use them; browser error pages are not automatically HTTP statuses. Do not claim HEAD, curl exit status or exact headers were measured with this alternative. If neither approach is authorized, complete the following paper table and leave live verification pending.

| Case | Expected / synthetic HTTP status | Expected curl exit | Content |
|---|---:|---:|---|
| GET existing marker | 200 | 0 | Marker present |
| GET missing file | 404 | 0 | Error representation possible |
| HEAD existing marker | 200 | 0 | No response body |
| GET after own listener stopped | None (write-out may show 000) | 7 in typical direct refusal case | No HTTP response |

The table is an illustrative baseline, not your actual result. Use the following journal template for each performed or blocked step:

```text
L12 observation ID:
Date/time and OS/tool version (redacted):
Authorization and fixture scope:
Prediction:
Command or paper scenario:
Actual result, or reason unavailable:
HTTP status (none if absent):
Client exit status (if available):
Selected non-sensitive fields and body match:
Evidence class: O (observed), I (inferred), S (synthetic), U (unavailable)
Interpretation and remaining uncertainty:
Next safe step:
Cleanup result:
```

Your actual run is O; an explanation of unobserved transport behavior is I; the supplied table is S; an unperformed step is U. Keep real identifiers, tokens, cookies, unrelated listener details and private paths out of public notes. Report a mismatch rather than editing the evidence to match the table.

## 13. Independent practice

Complete these eight exercises without consulting the answer guide. They are paper exercises, not instructions to contact external services.

### Exercise 1 — URL decomposition

Given `https://service.example:9443/models?version=2#details`, identify scheme, host, port, path, query, fragment and the ordinary origin-form HTTP/1.1 request target. Write the Host field. Explain which part is not sent in the HTTP request target.

### Exercise 2 — Read a message

```http
GET /metadata HTTP/1.1
Host: api.example
Accept: application/json

```

Identify method, target, version and fields. Explain whether JSON response content is guaranteed. Write a valid synthetic 200 response with content `{"ok":true}` and correct Content-Length, no newline in the body.

### Exercise 3 — HEAD and bytes

A hypothetical GET returns 200 with Content-Length 256 and 256 bytes of content. Its corresponding HEAD returns 200 with Content-Length 256 and zero body bytes. Are these results inconsistent? Explain. Then calculate the UTF-8 byte length of `AIé` without newline.

### Exercise 4 — Classify outcomes

For each of 201, 202, 204, 304, 401, 403, 404, 429, 502 and 504, state class, basic meaning and one limitation or next safe check. Distinguish 401 from 403 and 504 from a client-side timeout.

### Exercise 5 — Diagnose separate boundaries

A supplied synthetic record reports the following cases. For each, identify what is observed and one unverified hypothesis.

| Case | Result |
|---|---|
| A | No HTTP status, curl exit 6 |
| B | No HTTP status, curl exit 7 |
| C | HTTP 404, curl exit 0 |
| D | HTTP 200, transfer failed before complete body |
| E | HTTP 503 from a gateway |

Do not infer that the origin is down in every case.

### Exercise 6 — Calculate useful success rates

A hypothetical system records 200 attempts: 170 complete 200 responses, 12 complete 429 responses, 8 complete 503 responses and 10 attempts without a status. Of the 170 complete 200 responses, 160 pass application validation. Compute HTTP response rate, HTTP 200 rate, application success rate (each among all attempts), and application validation rate among 200 responses.

### Exercise 7 — Retry ambiguity

A synthetic training API creates a job for each POST. The client sends 6 requests, each creates a job but the responses are lost. It repeats all 6 and creates 6 more. At 4 compute units per job, calculate intended, actual and duplicate cost. Explain why a timeout alone is not proof the first jobs were never created. Compare the safe reasoning for GET, PUT and POST; do not actually send them.

### Exercise 8 — Trace the stack and a session

Draw an ordinary HTTP/1.1 request through a gateway to an origin, then draw an HTTP/3 version at the transport level. Mark which component can generate an error response. Explain how an existing application session may continue across a new transport connection. Explain why neither a 200 nor a persistent socket proves authentication or successful business processing.

### Answer guide — consult only after attempting

1. Scheme HTTPS; host `service.example`; explicit port 9443; path `/models`; query `version=2`; fragment `details`; target `/models?version=2`; Host `service.example:9443`. The fragment is not transmitted as part of that request target. TLS identity and the target's actual availability are not established by the URL.
2. GET, `/metadata`, HTTP/1.1; Host selects target authority, Accept expresses a preferred type. JSON is not guaranteed. A synthetic response is `HTTP/1.1 200 OK`, `Content-Type: application/json`, `Content-Length: 11`, a blank line, then `{"ok":true}`. Its 11 ASCII bytes exclude any trailing newline.
3. No contradiction: HEAD carries metadata for a corresponding GET without its body. `AIé` contains three characters and four UTF-8 bytes. Content-Length is not a character count or total network traffic.
4. 201 (2xx) created, not proof a job completed; 202 (2xx) accepted, not completed; 204 (2xx) no content; 304 (3xx) reuse a stored representation after conditional request, not ordinary redirection; 401 (4xx) valid credentials absent, check challenge; 403 (4xx) refused, check authorized policy; 404 (4xx) target not found/disclosed, check path; 429 (4xx) rate limit, inspect policy and Retry-After; 502 (5xx) invalid upstream response, inspect gateway evidence; 504 (5xx) upstream waiting failure at gateway, not the same as the client receiving no HTTP response. None identifies a root cause by itself.
5. A: name resolution failed for the intended host in this hypothetical direct curl context; resolver policy or misspelling possible. B: connection failure; absent listener or rejection possible. C: HTTP response completed, target missing or concealed; path or routing policy possible. D: status received but content transfer failed; truncation or disconnect possible. E: gateway reported temporary inability; overload or maintenance possible, origin health unknown. All supplied cases are S, not actual observations.
6. Response rate = 190/200 = 95%; HTTP 200 rate = 170/200 = 85%; application success = 160/200 = 80%; validation among 200s = 160/170 ≈ 94.12%. Do not silently change denominators.
7. Intended = 6 × 4 = 24 units; actual = 12 × 4 = 48 units; duplicate = 24 units. An ambiguous failure leaves execution outcome unknown. GET is safe and idempotent by semantics, PUT idempotent but not safe, POST not inherently idempotent. Retry only under the documented policy and operation contract; reconcile unknown writes rather than automatically repeating them.
8. Client ↔ gateway ↔ origin, each with potentially separate transport connections. Gateway and origin may each generate responses. HTTP/1.1 typically uses TCP; HTTP/3 uses QUIC over UDP. Session state is application-level and may be referenced by an approved session identifier on a different connection. Neither a persistent connection nor a status alone proves authenticated identity, authorization or task success.

## 14. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| HTTP and the Internet are identical. | HTTP is one application protocol using network infrastructure. |
| A URL always names a file on disk. | A target may identify a logical resource or service operation. |
| A query string is necessarily SQL. | The application defines query interpretation. |
| A fragment is part of the normal HTTP request target. | Fragment processing is client-side. |
| A port number proves a specific service protocol. | It is a convention or configuration; verify actual behavior. |
| One request equals one TCP segment. | Messages and transport units have different boundaries. |
| All HTTP versions transmit the same textual message. | HTTP/2 and HTTP/3 use different framing and structured fields. |
| Every response has a body. | HEAD, 204 and 304 are important no-content cases. |
| Content-Length counts characters or all network bytes. | It describes bytes of content or a specified representation length under applicable semantics. |
| GET can never cause any side effect or cost. | Safety is a semantic contract, not a guarantee of zero logging, computation or billing. |
| Idempotent means responses are identical. | It describes intended effects, not identical status or content. |
| POST can always be retried after timeout. | The first request may have been applied; require an appropriate operation contract. |
| HTTP 200 proves the model output is correct. | Validate the business result and response contract. |
| HTTP 202 proves a job finished. | It indicates acceptance, not completion. |
| HTTP 401 and 403 are interchangeable. | 401 concerns valid authentication credentials; 403 indicates refusal. |
| HTTP 404 means DNS is broken. | It is an HTTP response about the target, possibly from an intermediary. |
| HTTP 504 equals a client-side connection timeout. | A gateway generated a response; the client received HTTP status. |
| curl exit 0 proves HTTP 2xx. | By default, curl can complete transfers with 4xx or 5xx responses. |
| HTTP statelessness prevents sessions. | Applications can maintain state with cookies, tokens and storage. |
| Successful local HTTP proves public reachability. | Loopback observation is confined to that networking context. |

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes assessment

Answer each in your own words before reviewing the cues. Suggested scoring: 0 = incorrect or missing; 1 = partly correct; 2 = accurate explanation with a relevant example or limitation. This is a lesson-level self-check, not the module's project acceptance contract.

| # | Question |
|---:|---|
| 1 | What responsibility does HTTP have that IP and TCP do not? |
| 2 | Decompose a new URL and explain the fragment boundary. |
| 3 | Draw a GET request and 200 response with fields and body. |
| 4 | Why can HEAD have a nonzero Content-Length and no body? |
| 5 | Distinguish safe and idempotent using GET, PUT and POST. |
| 6 | Why can blindly repeating a POST after timeout create duplicate jobs? |
| 7 | Compare 401, 403, 404 and 429 and safe first responses to each. |
| 8 | Compare 202 and 200; explain why neither alone proves task completion. |
| 9 | How can a 504 response and a client timeout provide different evidence? |
| 10 | Explain why a curl exit 0 with 404 is possible and what 000 means. |
| 11 | Compare HTTP/1.1, HTTP/2 and HTTP/3, then explain session state. |
| 12 | What does a local 200 and a missing-file 404 establish, and what is still unknown? |

**Answer cues:**

1. Method, target, response status and representation semantics; IP routes and TCP carries ordered bytes.
2. Scheme, host, optional port, path, query, fragment; fragment not part of the transmitted HTTP target.
3. Correct request line, Host, blank line, response status line, fields, blank line and appropriate content length.
4. Metadata may describe the corresponding GET representation; HEAD sends no response content.
5. Safe is read-oriented requested semantics; idempotent is same intended effect across identical repeated requests. GET both, PUT idempotent but not safe, POST neither by default.
6. Initial operation may already be applied despite missing response; application-level reconciliation or documented deduplication is needed.
7. Missing valid credentials/challenge, refusal/policy, target absent or concealed, rate limit; do not bypass controls or blindly retry.
8. 202 accepted, 200 success under method semantics; consult job state and contract to determine business completion.
9. 504 is received gateway status about an upstream delay; client timeout may have no status and an unknown outcome.
10. Default curl transfer success can include HTTP error response; 000 is reporting convention when no HTTP status is received, not an HTTP code.
11. HTTP/1.1 textual control syntax over TCP, HTTP/2 binary frames over TCP, HTTP/3 over QUIC/UDP; sessions are application-level, independent of transport reuse.
12. Responding fixture reached and specific paths handled; 200 expected content match, 404 target absent in fixture; no proof of public path, all dependencies or business success.

### 15.2 Mastery checklist

- [ ] Explain HTTP's layer and role without equating it with TCP or the Internet.
- [ ] Correctly decompose an unfamiliar URL and identify its request target.
- [ ] Draw and read a request and response, including content boundaries and byte counts.
- [ ] Distinguish GET, HEAD, POST and safe/idempotent semantics.
- [ ] Interpret the five status classes and the key individual status codes.
- [ ] Explain why transport completion, HTTP success and business correctness are separate.
- [ ] Explain the ambiguity of retrying a write and identify an appropriate safe next step.
- [ ] Compare version framing and state/session boundaries.
- [ ] Complete the safe local activity and cleanup, or record the live requirement as pending if blocked; never claim unperformed observations.
- [ ] Complete independent exercises and correct misconceptions in L12.

Suggested readiness: at least 21/24 on the closed-notes questions, correct all critical distinctions (status versus connection failure, POST retry ambiguity, HEAD/body, safe binding), and complete the local skill before claiming full practical mastery. If local execution is blocked, theory may be marked understood while live practice remains pending. Reassess using new examples. If a safety boundary was crossed, stop and remediate before repeating any activity. This score is a lesson-level suggestion; the module's eventual assessment criteria govern module completion.

## 16. Summary and next learning boundary

HTTP lets applications express intent and receive a structured outcome. The URL identifies the target; the method describes the requested semantics; fields communicate metadata; optional content carries representations or operation inputs. A numeric status describes the HTTP response, not every underlying system or business outcome. GET and HEAD are safe and idempotent by semantics, while POST requires careful handling of uncertain writes. HTTP can support sessions even though its protocol semantics are stateless. Its versions differ in framing and transport, not in the basic meaning of a GET or 404.

In this lesson you used an explicitly synthetic loopback fixture to learn the distinction between successful content retrieval, a missing resource, metadata-only response and connection failure. Record what you actually observed rather than what was predicted. No real credentials or public write requests are needed.

**Next lesson:** `13-https-tls-certificates-and-encryption-in-transit.md`. It explains how TLS protects HTTP communication, establishes service identity, and changes the boundaries of network diagnosis. Do not experiment with certificate bypass, trust-store changes or remote services in advance. Revisit L09–L11 if resolution, transport or listening state remains unclear. Continue only after reviewing your L12 journal and receiving the next learning instruction.
