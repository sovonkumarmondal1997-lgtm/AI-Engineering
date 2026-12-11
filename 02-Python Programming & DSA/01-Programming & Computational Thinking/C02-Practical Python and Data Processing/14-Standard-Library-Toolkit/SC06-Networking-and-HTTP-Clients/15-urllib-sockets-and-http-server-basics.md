# urllib, Sockets and HTTP Server Basics

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 14-Standard-Library-Toolkit  
> **Subcategory:** SC06-Networking-and-HTTP-Clients  
> **File:** 15-urllib-sockets-and-http-server-basics.md  
> **Sequence:** 49/88 in category; 17/26 in module  
> **Teaching baseline:** Python 3.13, standard library only  
> **Suggested study time:** 4–6 hours plus independent project practice.

## 1. Purpose, prerequisites and learning outcomes

Imagine a dataset validator that stores its result locally and another program that needs to retrieve the result. Reading a file works when both programs share the same filesystem and agree on access. If one program provides a service through a network interface, the other needs a communication protocol. It must know where to connect, how to represent a request, how to interpret the response, how much data to accept and when to stop waiting.

A program that receives a successful HTTP status but accepts malformed data is not necessarily correct. A program that produces the correct result only when the connection is fast is not reliable. This lesson establishes the foundations of these engineering boundaries. We will use three different abstraction levels: URL manipulation, low-level socket communication, and HTTP client/server APIs. Each level solves a different problem.

The roadmap requires networking fundamentals, Module 07.07 (standard streams and exit codes) and Module 06.05 (resource lifetime and cleanup). It also connects earlier bytes/encoding awareness, JSON, exception handling, monotonic timing, configuration and validation. This lesson previews byte framing without duplicating Module 15, and introduces a small fixture thread without requiring concurrency mastery. Third-party HTTP client libraries belong to 14.19, complete networking security and backend architecture to subsequent coverage.

### Prerequisite diagnostic

Attempt these before the practical work. Record your answers, then revise any failed prerequisite.

| Diagnostic task | Required competency | Revision |
|---|---|---|
| Explain the difference between `b'abc'` and `'abc'`. Encode and decode `café`. | Byte sequences and Unicode | C01 strings, 07.05 |
| Read a JSON object and reject an integer field containing `True`. | Parsing versus validation | 07.04, 06.07 |
| Explain what happens when an exception occurs inside a `with open(...)` block. | Resource ownership | 06.05 |
| Distinguish stdout, stderr and a process exit code from returned Python values. | Process interfaces | 07.07 |
| Explain an IP address, transport port, client and server in your own words. | Networking fundamentals | Computer Fundamentals / Linux networking |
| Calculate a remaining budget when a monotonic clock reads 3.5 s and a deadline is 5.0 s. | Elapsed-time measurement | 14.05 |
| Explain why a secret must not appear in an example URL or log. | Sensitive configuration | 14.12, 14.14 |
| Write a function with one normal and one invalid-input unit test. | Verification | C01 functions, 09 testing bridge |

### Learning outcomes

By the end you should be able to explain the client/server roles, IP addresses and ports, TCP stream semantics, and HTTP request/response structure; parse and construct URLs correctly; perform bounded local socket communication; select and use relevant `urllib` APIs; handle transport, HTTP and payload failures separately; operate a loopback-only educational server; close all owned network resources; and independently verify a small network client with deterministic fixtures. You should be able to defend a timeout policy and explain its limitations rather than merely add a `timeout=` argument.

### Environment and safety

Use a maintained Python 3.13 patch release (`python --version`; on Windows use your installed interpreter, e.g. `py -3.13`). No packages, API keys, administrator privileges or Internet services are required. Run each standalone Python example separately in a private scratch directory. Never name your scripts `socket.py`, `urllib.py`, `http.py`, `json.py` or `ssl.py`; these can shadow the standard library. The guided lab uses three named files in the same scratch directory. Do not add these to the canonical curriculum tree.

All network requests in the runnable code use locally created endpoints on `127.0.0.1` or a connected socket pair. Port `0` asks the OS to choose an available local port; do not try to connect to port zero. Use the actual bound port while the listener remains open. Never switch the bind address to an all-interfaces address, forward a port, disable a firewall, scan ports, or fetch an arbitrary URL supplied by a stranger. If an environment prohibits local sockets, do not bypass the restriction. Complete the non-network tasks and mark execution blocked until you have an authorized local environment.

The lab's server is a disposable fixture in a trusted, private environment, not an application server, authentication service, secure proxy or sandbox. Loopback restricts network reachability, not which local processes may connect. Use only synthetic data. Expected outputs below are predictions for the provided inputs; measure and record your own observed results separately.

## 2. Client/server communication and the network stack

### 2.1 What actually communicates?

A client is a program that initiates an interaction; a server makes a capability available. A server can be a process on the same computer, not necessarily a separate physical machine. One application can be a server for one interaction and a client for another. For example, a validation API can accept a request from a scheduler and retrieve metadata from another service.

```text
Client process                 Operating systems                 Server process
+----------------+                                               +----------------+
| application    |  HTTP request / response (application layer)  | handler        |
| HTTP library   |                                               | HTTP parser    |
| socket handle  |<------ TCP ordered byte stream ------------->| accepted socket|
+----------------+          IP packets / local loopback          +----------------+
```

An IP address identifies a network-layer destination within its addressing context. A port is a transport-layer number used to distinguish endpoints on a host. TCP and UDP have separate port namespaces; a port number alone is not a service identity. A network address is not an authentication credential. A socket is an OS-managed communication endpoint exposed through a Python object. For a TCP connection, the local and remote addresses and ports identify the two endpoints, in addition to protocol and address family. Many connections can share the same server listening port, because their remote endpoints differ.

IPv4 addresses have 32 bits; `127.0.0.1` is a familiar local loopback address. IPv6 has 128-bit addresses, including loopback `::1`. A hostname such as `localhost` may resolve to IPv4, IPv6 or both, and the order can vary. Use the numeric IPv4 loopback address in the labs to avoid external hostname resolution and address-family mismatch. A URL using an IPv6 literal places it inside brackets, e.g. `http://[::1]:8000/health`. These examples are strings for analysis only; do not connect unless a fixture created the destination.

A TCP server usually performs `socket() → bind() → listen() → accept()`. A client performs `socket() → connect()`. The listening socket remains separate from the connected socket returned by `accept()`. The OS assigns the client's ephemeral local port in the usual connection flow. A successful connect means that a TCP connection was established; it does not prove the application is healthy, authorized or ready to process the request.

| Layer/concept | Responsibility | Example of a failure |
|---|---|---|
| URL parsing | Interpret scheme, host, port, path and query | Invalid port text |
| Name resolution | Convert a hostname into address candidates | Name resolution failure |
| IP | Deliver packets between addresses | Unreachable network |
| TCP | Ordered reliable byte stream, retransmission and flow control | Connection reset or refused |
| TLS, when used | Authenticate peers as configured, encrypt and protect transport data | Certificate validation failure |
| HTTP | Request methods, response statuses, fields and content | 404 or 503 |
| Application schema | Business meaning of data | Missing dataset count |

The layers are conceptual, not a rigid one-to-one mapping to Python modules. HTTP/1.1 and HTTP/2 typically use TCP; HTTP/3 uses QUIC over UDP. We only implement local TCP and HTTP/1.x fundamentals here. Do not assume that all HTTP versions use the same transport.

### 2.2 TCP versus UDP awareness

TCP provides an ordered stream of bytes between connected endpoints. The network may delay, lose or reorder individual packets; TCP attempts to recover and exposes bytes in sequence, or signals failure. Its reliability does not imply that a remote application has processed or committed your data. The client may lose the response after a server has already applied a request.

UDP provides datagrams rather than a continuous byte stream and does not itself provide TCP's delivery, ordering or retransmission guarantees. A datagram has a boundary; with TCP, the application defines boundaries. UDP can be appropriate for protocols that implement their own recovery or have latency-sensitive requirements, but it is not the focus here.

## 3. URLs: structure, parsing and construction

### 3.1 Anatomy of a URL

A URL identifies a resource and describes a way to access it. Consider this non-executed teaching string:

```text
http://127.0.0.1:8123/report?dataset=demo&limit=2#summary
|---|  |---------| |--| |-----| |------------------| |-----|
scheme     host    port  path          query          fragment
```

The scheme is the access mechanism, the authority (`netloc` in Python's historical naming) can contain hostname, port and optional user information, the path selects a resource, the query carries additional parameters and the fragment identifies a client-side reference. A fragment is not normally sent as part of an HTTP request target. The fragment is not a mechanism for server-side authorization. Default ports are conventionally 80 for HTTP and 443 for HTTPS when not explicitly supplied. `urlsplit().port` is `None` if omitted; it does not insert the default.

### 3.2 `urllib.parse` APIs

| API | Input and result | Important behavior |
|---|---|---|
| `urlsplit(url, scheme='', allow_fragments=True)` | String or ASCII bytes → five-component structured result | Does not validate all URLs; attributes such as `.port` can raise `ValueError`. |
| `urlparse(...)` | URL → six components (includes `params`) | For typical HTTP URLs prefer `urlsplit` unless you need the separate historical params field. |
| `urlunsplit(parts)` | Five components → URL | May omit empty delimiters; not an exact byte round trip. |
| `urlencode(query, doseq=False, ...)` | Mapping or pairs → encoded query text | `doseq=True` expands sequence values. |
| `parse_qs(qs, keep_blank_values=False, strict_parsing=False, ..., max_num_fields=None)` | Query → dictionary of lists | Repeated keys are retained; bound field count. |
| `parse_qsl(...)` | Query → list of pairs | Preserves pair order; same validation caveats. |
| `quote(text, safe='/', ...)`, `unquote(text, ...)` | Percent-encode or decode components | `safe=''` encodes slash; default unquote can replace malformed Unicode. |
| `quote_plus`, `unquote_plus` | Form/query-style encoding | Space becomes `+`; not appropriate for arbitrary path segments. |
| `urljoin(base, url)` | Resolve relative reference | An absolute second argument can replace the original destination. |

Parsing is not validation. The parser is designed to support many existing use cases, not reject every potentially unsafe string. Modern Python versions strip some control characters during parsing, so checking the parsed result alone is not an adequate policy for raw untrusted input. Validate length, grammar and permitted components before using the result. The lab avoids this complexity by constructing an exact endpoint from trusted fixture information.

**Example 1 — Inspect components without making a network request.**

```python
from urllib.parse import urlsplit

parts = urlsplit('http://127.0.0.1:8123/report?limit=2#summary')
print(parts.scheme, parts.hostname, parts.port)
print(parts.path, parts.query, parts.fragment)
print(urlsplit('https://example.invalid/report').port)
```

Expected output:

```text
http 127.0.0.1 8123
/report limit=2 summary
None
```

`example.invalid` is just a string here. Nothing in `urlsplit` contacts the host.

**Example 2 — Encode query values rather than concatenating strings.**

```python
from urllib.parse import urlencode, parse_qs, quote, unquote

query = urlencode([('dataset', 'A & B'), ('tag', 'x'), ('tag', 'y')])
print(query)
print(parse_qs(query, max_num_fields=8))
segment = quote('café/a', safe='')
print(segment)
print(unquote(segment, errors='strict'))
```

Expected output:

```text
dataset=A+%26+B&tag=x&tag=y
{'dataset': ['A & B'], 'tag': ['x', 'y']}
caf%C3%A9%2Fa
café/a
```

The encoded ampersand belongs to a value, not a query separator. The Unicode path value is represented in UTF-8, then bytes that require escaping become `%HH`. Percent encoding is reversible representation, not encryption. Decode once at the correct boundary; repeatedly decoding input can change its meaning. A valid query syntax can still violate an application schema: repeated `limit` keys might be forbidden, for example.

**Example 3 — Parse, validate and compare.** The following narrow rule recognizes exactly one canonical local teaching URL for a known fixture port. It is intentionally not a general URL validator or an authorization system.

```python
from urllib.parse import urlsplit, urljoin

expected = 'http://127.0.0.1:8123/report'
for candidate in [expected, 'http://127.0.0.1:8123/report#x',
                  'https://127.0.0.1:8123/report', 'http://127.0.0.1:99999/report']:
    try:
        p = urlsplit(candidate)
        valid = (p.scheme == 'http' and p.hostname == '127.0.0.1'
                 and p.port == 8123 and candidate == expected)
    except ValueError:
        valid = False
    print(valid)
print(urljoin(expected, '/health'))
print(urljoin(expected, 'https://example.invalid/other'))
```

Expected output:

```text
True
False
False
False
http://127.0.0.1:8123/health
https://example.invalid/other
```

Do not use `urljoin(trusted_base, untrusted_value)` to enforce a destination. In the last line the base did not constrain the second URL. If a system needs to retrieve external URLs, destination authorization must account for redirects, DNS resolution, proxies, actual connected addresses, network egress controls and permitted protocols. This is a downstream security topic; the current lab does not implement an arbitrary URL fetcher.

## 4. Sockets and byte-stream semantics

### 4.1 The socket API model

Python's `socket` module wraps the operating system's socket API. `socket.socket(family=AF_INET, type=SOCK_STREAM, proto=0, ...)` constructs a socket object. `AF_INET` selects IPv4; `AF_INET6` selects IPv6; `SOCK_STREAM` commonly selects TCP with these families. The protocol value zero asks for the default for the combination. A socket object owns a resource that needs explicit closure.

| Operation | Meaning and return value | Common error or caveat |
|---|---|---|
| `bind(address)` | Associate local address/port; returns `None` | Address already in use or permission error |
| `listen(backlog)` | Enable connection acceptance | Backlog is a queue hint/limit, not the lifetime client count |
| `accept()` | Returns `(connected_socket, peer_address)` | Blocks until connection or timeout |
| `connect(address)` | Establish a connection; returns `None` | Refused, timeout, unreachable |
| `create_connection(address, timeout=..., ...)` | Convenience function returning a connected TCP socket | Hostname resolution/address attempts; not a hard total deadline |
| `send(data)` | Returns number of bytes accepted for sending | May be less than input length |
| `sendall(data)` | Attempts all bytes; returns `None` on success | On error, amount delivered is uncertain |
| `recv(bufsize)` | Returns up to requested bytes | Nonzero buffer size and `b''` means stream EOF |
| `settimeout(seconds)` | Set timeout for subsequent blocking operations | `0` nonblocking, `None` blocking, positive finite seconds for timed operations |
| `shutdown(how)` | Disable one or both directions | Not the same as closing the socket handle |
| `close()` | Release this socket resource | Related wrappers may own references; close all owned objects |
| `getsockname()` / `getpeername()` | Local / remote address information | Peer may not exist for an unconnected socket |

A listener owns the accepting endpoint; each accepted socket must be closed separately. A socket context manager closes its socket on exit, including ordinary exception paths. If you create a file-like wrapper with `makefile()`, it has its own lifetime; don't leave it open or mix buffered reads with direct `recv()` without a deliberate design.

### 4.2 TCP is not a message queue

Suppose a sender calls `sendall(b'AB')` followed by `sendall(b'CD')`. A receiver asking for four bytes may receive `b'ABCD'`, `b'AB'` and later `b'CD'`, or other splits of the same ordered bytes. There is no guarantee that one application write corresponds to one packet or one receive. A return from `sendall` means the local send operation completed, not that a remote application validated or stored the message.

```text
Sender writes:     AB       CD
Transport stream:  A B C D
Receiver reads:    A     B C     D       (one possible split)
Application frame: [      ABCD     ]    (defined by application)
```

An application can frame messages by fixed size, a delimiter with escaping/limits, a length prefix, or end-of-stream when the protocol permits it. A length prefix must be validated before allocating or reading a payload. For a 4-byte unsigned big-endian length, the represented value can be as large as 2^32−1; that does not mean your application should allocate that many bytes. Use a local policy limit first. The full binary-protocol design belongs to Module 15.

**Example 4 — A connected socket pair with known data and EOF.** `socketpair()` uses a local connected pair, which is a stream fixture; it need not be TCP.

```python
import socket

left, right = socket.socketpair()
with left, right:
    left.settimeout(1.0)
    right.settimeout(1.0)
    left.sendall(b'abcdef')
    left.shutdown(socket.SHUT_WR)
    pieces = []
    while True:
        chunk = right.recv(2)
        if not chunk:
            break
        pieces.append(chunk)
    print(b''.join(pieces))
    print(right.recv(2) == b'')
```

Expected output:

```text
b'abcdef'
True
```

This tiny fixture has exactly six known bytes followed by EOF. Do not reuse the unbounded accumulation pattern for an unknown or potentially infinite sender; use the bounded pattern below. The example does not assert the number of receive calls, which can vary.

### 4.3 Bounded exact reads and a decreasing time budget

Use a monotonic clock for elapsed time. An operation timeout limits how long a particular blocking operation can wait; it does not automatically bound a sequence of operations. Consider a ten-chunk message where each read takes 0.4 s. A 0.5-second per-read timeout may allow all reads, taking approximately four seconds. A two-second overall budget requires a shared deadline. Compute remaining time before each blocking read and stop when it is exhausted. A scheduler can resume the program late, so check again before returning success.

**Example 5 — Fixed-length receiver with a bounded payload and deadline.** The helper below accepts an existing, exclusively owned blocking/timed socket and restores its earlier timeout. It intentionally treats EOF before the requested length as a protocol failure. It neither closes the caller's socket nor tries to read beyond the frame.

```python
import socket
from time import monotonic


def recv_exact(sock, size, seconds):
    if type(size) is not int or not 0 <= size <= 4096:
        raise ValueError('invalid frame size')
    if type(seconds) not in (int, float) or not 0.01 <= seconds <= 5:
        raise ValueError('invalid time budget')
    deadline = monotonic() + seconds
    previous = sock.gettimeout()
    data = bytearray()
    try:
        while len(data) < size:
            remaining = deadline - monotonic()
            if remaining <= 0:
                raise TimeoutError('frame budget exhausted')
            sock.settimeout(remaining)
            chunk = sock.recv(min(1024, size - len(data)))
            if not chunk:
                raise EOFError('incomplete frame')
            data.extend(chunk)
        if monotonic() >= deadline:
            raise TimeoutError('frame completed too late')
        return bytes(data)
    finally:
        sock.settimeout(previous)


sender, receiver = socket.socketpair()
with sender, receiver:
    sender.settimeout(1.0)
    receiver.settimeout(0.5)
    sender.sendall(b'abcde')
    print(recv_exact(receiver, 3, 1.0))
    print(recv_exact(receiver, 2, 1.0))
    print(receiver.gettimeout())
    sender.shutdown(socket.SHUT_WR)
    try:
        recv_exact(receiver, 1, 1.0)
    except EOFError:
        print('incomplete frame rejected')
```

Expected output:

```text
b'abc'
b'de'
0.5
incomplete frame rejected
```

Trace the first request: remaining length 3 → receive at most 3 → accumulate until length 3 → convert to immutable bytes. The second request starts at the next unread byte, not at a new connection. The helper restores the previous timeout even on failure. After a partially consumed frame fails, the application should generally discard that connection unless its protocol has a proven recovery mechanism; you cannot undo consumed bytes. Do not share a socket between competing timeout-setting callers. The bound is on this function's received bytes, not on all kernel buffers or the sender's resource use.

**Example 6 — Observe a real timeout with an idle peer.**

```python
import socket

left, right = socket.socketpair()
with left, right:
    right.settimeout(0.05)
    try:
        right.recv(1)
    except TimeoutError:
        print('idle receive timed out')
```

Expected output:

```text
idle receive timed out
```

The peer remains open and sends nothing, so this is not EOF. Do not assert an exact elapsed time; OS scheduling and timer resolution influence observation. Python 3.13 exposes `socket.timeout` as an alias of `TimeoutError`.

### 4.4 A real TCP connection on loopback

**Example 7 — Listener, client and accepted connection.** All payloads are small and bounded; this example uses the known finite reply and EOF, not production message framing. Client and server roles run in one thread for simplicity; the listener is already active before connect.

```python
import socket

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as listener:
    listener.settimeout(2.0)
    listener.bind(('127.0.0.1', 0))
    listener.listen(1)
    with socket.create_connection(listener.getsockname(), timeout=2.0) as client:
        connection, peer = listener.accept()
        with connection:
            connection.settimeout(2.0)
            client.sendall(b'ping')
            client.shutdown(socket.SHUT_WR)
            request = bytearray()
            while len(request) < 5:
                chunk = connection.recv(5 - len(request))
                if not chunk:
                    break
                request.extend(chunk)
            if request != b'ping':
                raise ValueError('unexpected request')
            connection.sendall(b'pong')
        reply = bytearray()
        while len(reply) < 5:
            chunk = client.recv(5 - len(reply))
            if not chunk:
                break
            reply.extend(chunk)
        print(bytes(reply))
        print(peer[0] == '127.0.0.1')
```

Expected output:

```text
b'pong'
True
```

The accepted connection is closed before the client finishes reading. TCP can deliver already queued data and then EOF. The `5`-byte cap permits checking a known four-byte message plus one extra byte; a real protocol should specify how to handle oversize or premature EOF. Because only fixed local peers send these tiny messages, the per-operation timeout and finite loop are appropriate for this demonstration. No sleep is needed for readiness: the listener binds and listens synchronously. Never choose a free port by binding, closing and later assuming it remains free.

## 5. HTTP request and response semantics

HTTP is an application protocol with a shared vocabulary: methods, targets, header fields, status codes and content. For a simple HTTP/1.1 exchange, a request contains a request line, fields, an empty line and possibly body bytes. A response starts with a status line, then fields, an empty line and optional content. Libraries generate and parse the actual wire representation for you; the following is a conceptual illustration, not a raw socket implementation.

```http
GET /report?limit=2 HTTP/1.1
Host: 127.0.0.1:8123
Accept: application/json
Connection: close

```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 11
Connection: close

{"count":2}
```

The example response body is 11 ASCII bytes (including braces, quotation marks, colon and digit, excluding the display newline). HTTP/1.x wire lines are terminated by CRLF. Avoid constructing HTTP syntax yourself for real clients; parsing ambiguities, request framing, connection handling and interoperability are security-sensitive. HTTP/2 and HTTP/3 encode messages differently while retaining much of the semantics.

### 5.1 Methods and application intent

| Method | Typical intent | Safe / idempotent semantics |
|---|---|---|
| GET | Retrieve a representation | Safe and idempotent |
| HEAD | Retrieve response metadata without content | Safe and idempotent |
| POST | Submit data for processing, often create | Not generally safe or idempotent |
| PUT | Create/replace the target representation | Idempotent, not safe |
| PATCH | Apply a partial modification | Not generally idempotent |
| DELETE | Request removal of a target | Idempotent, not safe |
| OPTIONS | Discover communication options | Safe and idempotent |

In HTTP terminology, safe means the client requests read-only semantics, not that the server never logs or measures usage. Idempotent means repeating the same request has the same intended server effect as making it once; response codes and timestamps may differ. DELETE may return success first and 404 later. A defective server can violate method semantics. Do not blindly retry operations that change state. Even a timeout can occur after the server applied the change but before the client received confirmation. Use explicit retry policy, bounded attempts and, where the server supports it, idempotency keys with documented server-side semantics. Retries and third-party client session management are later topics.

### 5.2 Status codes and independent success layers

| Class | Meaning | Examples and handling |
|---|---|---|
| 1xx | Informational | 100 Continue; not the final result |
| 2xx | Successful HTTP handling | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection or cache-related | 301/302/307/308 redirects, 304 Not Modified |
| 4xx | Client-side request problem or refusal | 400 malformed request, 401 authentication required, 403 forbidden, 404 not found, 429 too many requests |
| 5xx | Server-side failure | 500 internal error, 502 bad gateway, 503 unavailable, 504 gateway timeout |

A successful transport means bytes arrived. A 200 status means the server claims successful HTTP handling. The representation must still satisfy media type, encoding, size, parsing, and application schema. A correct JSON object can contain contradictory counts. Conversely, a 404 response is a valid HTTP response to a network request; it is not the same as a connection failure. A 204 response has no content; a client that requires a JSON report must reject that status before decoding. A valid 204 response must not include a Content-Length field.

### 5.3 Header fields and representation data

Header names are case-insensitive in HTTP; field-specific value rules vary. Repeated header fields may be allowed, combinable, or invalid depending on the field. Do not use a single dictionary lookup to assume that all duplicate fields are safe. Useful fields include `Host` (target authority), `Accept` (client preference), `Content-Type` (representation format), `Content-Length` (message-related length where applicable), `Content-Encoding` (content coding), `Transfer-Encoding` (HTTP/1.1 transfer framing), `Authorization` (sensitive credentials), `Location` (redirect destination), `Retry-After`, and `ETag` (representation validator).

Content length is a byte count, not a number of Unicode characters. It is not always present (e.g., certain chunked or close-delimited responses), and a server-supplied value is not proof of safe size. A client may need to stream and count actual bytes; also consider decompression expansion separately from encoded-body size. HTTP parser behavior may hide bytes beyond the declared response framing, so reading `Content-Length + 1` through a response object does not necessarily reveal extra wire bytes. A strict application can reject unsupported framing instead of trying to implement all HTTP modes itself.

**Example 8 — Byte length and JSON schema are distinct.**

```python
import json

text = json.dumps({'label': 'café'}, ensure_ascii=False, separators=(',', ':'))
body = text.encode('utf-8')
print(len(text), len(body))
print(json.loads(body.decode('utf-8'))['label'])
```

Expected output:

```text
16 17
café
```

The character `é` takes two bytes in UTF-8, while ordinary ASCII characters take one. Always compute response size from encoded bytes, and decode using the contract rather than guessing the encoding.

## 6. HTTP clients with urllib

### 6.1 Layers inside the Python library

`urllib.parse` manipulates URLs without network I/O. `urllib.request` builds and opens requests via handlers, with HTTP transport implemented using lower-level `http.client` and sockets. `urllib.error` defines exceptions such as `HTTPError` and `URLError`. `http.server` implements basic local server machinery. These are distinct from the separately installed Requests and HTTPX libraries in the next lesson.

| API | Responsibility |
|---|---|
| `Request(url, data=None, headers={}, ..., method=None)` | Describe a request; default method GET without data, POST with data, unless explicitly selected. |
| `urlopen(url_or_request, data=None, timeout=..., *, context=None)` | Open through the currently installed opener; returns a response-like object for HTTP success. |
| `build_opener(*handlers)` | Construct a dedicated opener with handler policy. |
| `opener.open(request, timeout=...)` | Use that opener without modifying global default policy. |
| `ProxyHandler({})` | Disable proxy discovery for this opener. |
| `HTTPRedirectHandler` | Implements redirect handling; subclass for a specific policy. |
| `response.status`, `.headers`, `.geturl()` | Inspect response status, metadata and effective URL. |
| `response.read(n)` | Return up to n content bytes; unbounded read if no limit supplied. |
| `response.read1(n)` | Buffered reader operation returning up to n bytes, useful in incremental reading. |
| `response.close()` / `with response` | Release response resources on completion or failure. |

HTTP response objects can differ across protocols and handlers; the example contract is specifically a local HTTP response. `urllib.request` is extensible and not limited to HTTP. Never pass untrusted scheme strings into a generic opener. A successful `urlopen` does not automatically validate the contents as JSON or decode text. A read of 1024 bytes is a prefix or a complete small response; it is not a proof of completeness. If you stop early, close the response rather than leaving resources to garbage collection.

**Example 9 — Construct requests without opening them.**

```python
import json
from urllib.request import Request

url = 'http://127.0.0.1:8123/report'
get = Request(url, headers={'Accept': 'application/json'}, method='GET')
body = json.dumps({'dataset': 'demo'}, separators=(',', ':')).encode('utf-8')
post = Request(url, data=body, headers={'Content-Type': 'application/json'}, method='POST')
print(get.get_method(), get.full_url)
print(post.get_method(), post.data)
```

Expected output:

```text
GET http://127.0.0.1:8123/report
POST b'{"dataset":"demo"}'
```

This creates request descriptions only. Sending a request with JSON requires that the target API support that method, media type and schema. We will not send POST to arbitrary services. `Request` normalizes header spelling internally; HTTP header names are case-insensitive.

### 6.2 Basic local server and client

`HTTPServer((host, port), Handler)` creates a TCP listening server and dispatches incoming requests to the given handler class. A subclass of `BaseHTTPRequestHandler` implements `do_GET`, `do_POST` or other supported methods. `send_response(code)` prepares a response status and standard fields, `send_header(name, value)` adds fields, `end_headers()` finishes the header section, and `wfile.write(body_bytes)` writes the content. The server handles parsing the request line and dispatching methods. The default handler protocol version is HTTP/1.0; a server using HTTP/1.1 must correctly handle connection persistence and message framing. We use explicit content length and close connections in our fixtures.

**Example 10 — One bounded local HTTP request.** A one-request worker makes the example self-contained. Both the listening socket and HTTP response have a context-managed lifetime. The fixture limits accept wait and accepted-socket operations. It intentionally serves constant bytes, not files.

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from threading import Thread
from urllib.request import build_opener, ProxyHandler


class LocalServer(HTTPServer):
    def get_request(self):
        conn, addr = super().get_request()
        try:
            conn.settimeout(2.0)
        except OSError:
            conn.close()
            raise
        return conn, addr


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = b'hello local HTTP'
        self.send_response(200)
        self.send_header('Content-Type', 'text/plain; charset=utf-8')
        self.send_header('Content-Length', str(len(body)))
        self.send_header('Connection', 'close')
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, format, *args):
        pass  # quiet synthetic fixture; do not disable real operational logging blindly


with LocalServer(('127.0.0.1', 0), Handler) as server:
    server.timeout = 2.0
    worker = Thread(target=server.handle_request)
    worker.start()
    try:
        url = f'http://127.0.0.1:{server.server_port}/health'
        opener = build_opener(ProxyHandler({}))
        with opener.open(url, timeout=2.0) as response:
            print(response.status)
            print(response.read(1024).decode('utf-8'))
    finally:
        worker.join()
print('server closed')
```

Expected output:

```text
200
hello local HTTP
server closed
```

For an ordinary trusted environment the worker handles one request and returns, or stops waiting on the accept timeout. It is not robust against a hostile local peer that continually sends data; do not generalize this fixture to an exposed service. The dedicated opener is the local equivalent of `with urllib.request.urlopen(local_url, timeout=2) as r: data = r.read(1024)`, but avoids inherited proxies. The fixed handler never redirects. A `serve_forever()` fixture differs from `handle_request()`: it must be stopped through `shutdown()` while the serving loop is running in another thread, then closed. Calling `shutdown()` from the serving thread can deadlock.

### 6.3 HTTP errors and exception ownership

`HTTPError` is a subclass of `URLError`, which is a subclass of `OSError`. An `HTTPError` can own a response body, so close it even when you do not read it. Catch specific exceptions before general ones. `URLError.reason` may be an exception or a text explanation. `TimeoutError` and other `OSError` exceptions may also arise directly from response reads, and `http.client.HTTPException` may indicate a malformed or incomplete HTTP exchange. JSON parsing, Unicode decoding and schema errors occur after transport operations. Do not catch everything and return an empty dictionary: that makes an operational failure indistinguishable from an empty successful result.

**Example 11 — Exception classification without I/O.**

```python
from urllib.error import HTTPError, URLError

print(issubclass(HTTPError, URLError))
print(issubclass(URLError, OSError))
print(issubclass(TimeoutError, OSError))
```

Expected output:

```text
True
True
True
```

A real 404 example and transport-failure tests appear in the guided lab. If a caller catches `URLError` first, its handler also catches `HTTPError` and can incorrectly classify the response as a connection problem. If you choose to consume error content for diagnostics, cap the bytes and sanitize them; the guided lab does not read error bodies at all.

## 7. Timeout policies, security and lifecycle

### 7.1 Timeout is not a complete resource policy

When selecting a timeout, first define what the caller is trying to accomplish. A connection timeout limits one connection attempt. A read timeout limits certain blocked reads. A deadline is an absolute point on a monotonic clock beyond which the caller must not accept success. A retry budget limits repeated attempts. A response-size budget limits accepted bytes. These are related but distinct.

For the local exercises we use small explicit finite timeouts, no retries, no redirects, one request at a time, and a bounded response. We calculate a monotonic deadline and check it around each high-level operation. Unlike the raw socket example, `urllib` does not expose a supported public way to reset every underlying socket operation to the remaining deadline, including connection and response-header parsing. The `timeout` argument alone does not stop a peer that repeatedly sends small amounts of data before each blocking operation expires. Even `read1()` can be delayed by lower-level work. Our deadline checks are cooperative checks at API boundaries, not preemptive cancellation. They reject a result arriving late, but cannot guarantee that control returns exactly at the deadline. DNS lookup, OS scheduling and library processing introduce further uncertainty outside our numeric-loopback fixture.

If a hard job deadline matters, use an architecture with externally supervised work and an explicit cancellation/termination and cleanup policy (for example, a dedicated worker process managed by an authorized supervisor, building on File 14.10). A supervisor must also bound process startup, wait, output, descendants and recovery; `subprocess.run(timeout=...)` itself has platform limitations during process creation. In an async design, cancellation needs cooperation and cleanup too. Do not claim a hard upper bound simply because the code computes a deadline. Later concurrency and production engineering coverage will address these mechanisms in detail.

| Policy | Example in this lesson | What it does not guarantee |
|---|---|---|
| Connect/blocking operation timeout | 2 s maximum requested for fixture operations | Absolute wall-time deadline |
| Application elapsed budget | Check monotonic time before/after blocking calls | Interrupt a blocked high-level call |
| Response bytes | Reject declared length above 4,096; read bounded chunks | Limit parser/header/kernel allocation or malicious server CPU |
| Attempt count | One GET, no retry | Delivery or service availability |
| Route and destination | Exact numeric-loopback URL and fixture port | Authentication of another process on the same host |
| Resource scope | `with` response, `finally` shutdown and join | Cleanup after forced termination or hostile peer |

**Example 12 — Deadline arithmetic (deterministic, no sleeping).**

```python
def remaining(deadline, now):
    return max(0.0, deadline - now)

for now in (10.0, 10.75, 12.0, 12.25):
    print(remaining(12.0, now))
```

Expected output:

```text
2.0
1.25
0.0
0.0
```

At exactly 12.0, the budget is exhausted. Distinguish this from an elapsed measurement made using wall clock (`time.time()`), which can jump. In the guided lab, the `check_deadline` function accepts clock values explicitly to make the exact boundary independently testable; actual calls use `monotonic()`.

### 7.2 Security and trust boundaries

Security is not a single parameter. First determine which actor may request which operation and which data is permitted to leave or enter a system. A network request can access resources that are not available directly to the initiating user. Accepting arbitrary destinations can create server-side request forgery (SSRF) risk. An initial hostname check is not sufficient: redirects can change destinations, proxies can change routing, name resolution can return unexpected addresses, and a parsed URL can differ from assumptions about its raw representation. Do not experiment on unknown services. The safe teaching approach is to remove arbitrary destination selection entirely.

The lab generates the port during fixture startup and constructs the fixed URL itself. `ProxyHandler({})` prevents environment proxy settings from forwarding local data. A redirect handler refuses redirection; the original status is handled as an error. There are no credentials, cookies, arbitrary headers, uploaded files, or real user data. Numeric loopback avoids external DNS dependencies for the client connection; it is not proof of peer identity. A local adversary or shared host may still be unsafe. Production systems need authentication, authorization, network isolation and an explicit destination policy, among other controls.

For real HTTPS, the URL scheme and the TLS security context matter. A correctly verified TLS connection checks the peer certificate against trusted issuers and checks the identity (normally the hostname); it protects transport against tampering and disclosure under its trust assumptions. It does not establish that every HTTP response is correct or that the caller is authorized. Never disable certificate or hostname verification to make a failing request work. Resolve the cause (wrong hostname, expired certificate, missing organizational trust configuration or clock problem) through an authorized process. This lesson does not start a TLS server or send external requests.

**Example 13 — Inspect a default client TLS context, no connection.**

```python
import ssl

context = ssl.create_default_context()
print(context.verify_mode == ssl.CERT_REQUIRED)
print(context.check_hostname)
```

Expected output:

```text
True
True
```

This is an API configuration check, not an executed TLS handshake or security audit. In a real authorized HTTPS client, use appropriate trusted CA configuration and keep certificate and hostname verification enabled. TLS implementation and available trust stores vary by OS and Python build. Do not store API keys in URLs, because URLs are frequently included in logs and diagnostics. Do not log raw headers or response bodies containing secrets. Treat network data as untrusted even when TLS validates the peer.

### 7.3 Why `http.server` is local development only

`http.server` offers educational request handling, not the complete set of security and reliability controls required for a production service. A default file-serving handler can expose the working directory and follow links; CGI and other modes have separate risks. Use a custom handler with constant synthetic responses, never a directory containing private files. Do not bind to all interfaces or publish this fixture. The server does not enforce authentication, authorization, global resource quotas, hostile-request isolation or production-level request-rate and deadline handling. Do not substitute it for a maintained application server, reverse proxy or deployment platform.

Use the listening-server context manager to close the server's socket. For a serving loop in a worker thread, request shutdown from the controlling thread, wait for the serving loop to finish and join the worker, then exit the server context. The `serve_forever(poll_interval=...)` interval governs checking for shutdown; it is not a request-processing deadline. `server.timeout` applies to `handle_request()` waiting for a request, not to `serve_forever()`. An accepted socket timeout is also separate. A single-threaded `HTTPServer` handles one request at a time; a slow handler can delay later requests and shutdown. This is intentional for controlled sequential examples. Advanced multiclient and async architectures are deferred.

## 8. Practical architecture, failure policy and complexity

A maintainable client separates destination selection, network transport, representation decoding, schema validation and business logic. Returning a dictionary on success and a second dictionary with an error message on failure is tempting, but ambiguous: consumers may treat a failure as valid data. Use documented exception categories or a deliberate result type. Never silently accept partially read JSON, and do not silently fall back to old data unless a distinct stale-data contract defines it.

```text
validated configuration + fixture port
               |
        fixed request builder
               |
      local HTTP opener / TCP
               |
          status check ------> status failure
               |
      header & length check --> protocol failure
               |
     bounded body read ------> transport / budget / framing failure
               |
       UTF-8 + JSON parse ---> protocol failure
               |
        schema invariants ---> application data failure
               |
        validated report
```

Use exceptions at meaningful boundaries. An invalid caller option should fail before a socket is opened. An HTTP status failure is distinct from a malformed representation. A transport failure can be intermittent but is not automatically safe to retry. A schema failure is evidence that the response does not meet your contract; retries may simply repeat it. In the lab we do not retry any category. If an operation fails, the context manager releases the response; the fixture is then stopped by the caller. The original exception may contain raw details, so the public messages are deliberately limited; if you retain an exception cause for debugging, do not print arbitrary tracebacks into public logs.

### Complexity and resource accounting

Let `B` be the accepted body byte count, `C` the chunk limit, `R` the number of requests, and `N` the decoded collection size. For a known-length stream, accumulating into a `bytearray` and converting to `bytes` once generally requires linear work in `B` plus I/O; repeatedly concatenating immutable bytes can introduce repeated copies. At most `C` bytes are requested in a single body read. The complete buffer and parsed object coexist briefly; application memory is O(B + decoded representation size), not O(C) just because chunks are used. If an algorithm can process records incrementally and discard them, it can avoid a full response buffer, but ordinary `json.loads()` materializes a document. A streamed line protocol can be appropriate later.

A network request consumes sockets, kernel buffers, possibly resolver and TLS resources, threads or tasks, parser memory and time on both peers. Connection establishment and TLS handshakes cost round trips and processing. Request size and response size are separate. Header handling occurs before our body validator, so a body limit is not a universal memory ceiling. A cap of 4,096 bytes limits accepted body storage, not total process memory. A single HTTP call can trigger much more work at the server; response limits do not constrain server computation. A sequential loop over `R` independent requests adds connection and parsing overhead and can exhaust a job deadline unless the job budgets the total. Connection reuse and pooling are later topics.

### Engineering applications

| Application | Relevant pattern | Failure to guard against |
|---|---|---|
| Dataset metadata client | Bounded typed report, exact schema, version contract | Accepting 200 with contradictory counts |
| Model-serving health probe | Small fixed endpoint, bounded timeout | Mistaking successful TCP connect for model readiness |
| ML experiment artifact client | Explicit media type, length, separate integrity verification | Treating transfer success as artifact authenticity |
| Internal service integration | Authorized destination and explicit failure taxonomy | Blind retries of writes, credential leakage |
| Data pipeline event framing | Exact-length read or bounded delimiter | Partial/coalesced TCP reads |
| Local developer tests | Ephemeral loopback fixture, deterministic payloads | Flaky dependence on remote APIs or fixed ports |

In production, a health probe may test a different property from an inference call. A model can be loaded but unavailable due to accelerator exhaustion. A successful network response is not a statement about the model's numerical accuracy. Keep the interface contract narrow and test its real meaning.

## 9. Guided practical lab — Bounded local dataset-report client

**Difficulty:** intermediate within this module. **Objective:** integrate URL construction, local HTTP, status checks, bounded response reads, typed validation, deadline checks and deterministic cleanup. **Prerequisites:** sections 1–8, functions, dictionaries, JSON, exceptions, `with`, basic classes (the fixture subclass is shown in full) and simple `unittest`. The `contextmanager` decorator is used as a small bridge; detailed generator-based context-manager composition belongs to File 14.18. You do not need to implement threads or decorators yourself to complete this lab.

### 9.1 Problem and contract

A synthetic local dataset service reports the number of accepted and rejected records. Build a client that retrieves and validates one report. The endpoint is constructed from a port supplied by the trusted fixture, not from a user-provided URL. The service only uses dummy data. No external network, authentication token, files, dependencies, retries or unrestricted routing are required.

| Contract field | Rule |
|---|---|
| Destination | `http://127.0.0.1:<fixture-port>/report`, GET only |
| Port | exact `int`, 1–65535; caller must use the live fixture's port |
| Byte limit | exact `int`, 1–4096; default 4096 |
| Operation timeout and elapsed budget | exact `int` or `float`, 0.01–5 s; default 2 s and 4 s respectively; finite by range check; cooperative deadline |
| Status | 200 only; no redirects; other status is `StatusError` |
| Content-Type | one `application/json` field, case-insensitive, surrounding whitespace allowed; parameters rejected by this intentionally narrow contract |
| Content-Length | exactly one ASCII decimal field, 1–5 digits (zero allowed); length <= byte limit |
| Content-Encoding and Transfer-Encoding | absent; no compressed or chunked representations in this lab |
| Body | exactly the declared HTTP body length, strict UTF-8; JSON object with no duplicate keys or non-standard constants |
| Schema | exactly `dataset`, `accepted`, `rejected`, `total`; dataset string `demo`; counts exact integers in 0–1000 |
| Invariant | accepted + rejected = total, total <= 1000 |
| Success | frozen `Report` containing values; no response object escapes |
| Failure | invalid caller options → `ValueError`; status → `StatusError`; transport → `TransportError`; representation/framing/schema → `ProtocolError`; observed elapsed-budget exhaustion → `BudgetError` |
| Cleanup | caller owns fixture; client owns and closes each opened response including HTTPError; fixture stops worker and closes listener |

This is not a general HTTP parser. For example a perfectly valid service may use chunked transfer, `application/json; charset=utf-8`, a different media type, or 201; this application intentionally rejects those because it accepts one small known response format. There is no security claim about malformed HTTP messages not exposed by the underlying parser. A peer may declare a length smaller than what it sends; the response object's framing may hide extra bytes. Our contract checks the exposed response and deliberately does not attempt to reconstruct or validate the entire wire stream. The fixture is trusted and only used for finite tests.

### 9.2 Design and implementation

Create `local_report.py` in your scratch directory. Read it before executing. Predict which functions open sockets, which functions only validate values, and which function owns each resource. The response constructor below exists only for the trusted fixture. Do not permit external requests to supply its status, header names/values or delay. The fixture deliberately permits controlled malformed metadata for negative tests.

```python
# local_report.py
from contextlib import contextmanager
from dataclasses import dataclass
from http.client import HTTPException
from http.server import BaseHTTPRequestHandler, HTTPServer
import json
import re
from threading import Thread
from time import monotonic, sleep
from urllib.error import HTTPError, URLError
from urllib.request import (HTTPRedirectHandler, ProxyHandler, Request,
                            build_opener)

MAX_BYTES = 4096
MAX_RECORDS = 1000


class FetchError(Exception):
    """Expected operational or response-contract failure."""


class StatusError(FetchError):
    def __init__(self, code):
        self.code = code
        super().__init__(f'HTTP status {code}')


class TransportError(FetchError):
    pass


class ProtocolError(FetchError):
    pass


class BudgetError(FetchError):
    pass


@dataclass(frozen=True)
class Report:
    dataset: str
    accepted: int
    rejected: int
    total: int


class NoRedirect(HTTPRedirectHandler):
    def redirect_request(self, req, fp, code, msg, headers, newurl):
        return None  # refuse; the HTTP error path retains the original status


def check_deadline(deadline, now):
    if now >= deadline:
        raise BudgetError('elapsed budget exhausted')


def validate_options(port, limit, timeout, budget):
    if type(port) is not int or not 1 <= port <= 65535:
        raise ValueError('invalid fixture port')
    if type(limit) is not int or not 1 <= limit <= MAX_BYTES:
        raise ValueError('invalid byte limit')
    for value in (timeout, budget):
        if type(value) not in (int, float) or not 0.01 <= value <= 5:
            raise ValueError('invalid time option')


def declared_length(headers, limit):
    types = headers.get_all('Content-Type', [])
    if len(types) != 1 or types[0].strip().lower() != 'application/json':
        raise ProtocolError('unexpected content type')
    if ('Transfer-Encoding' in headers or 'Content-Encoding' in headers):
        raise ProtocolError('unsupported response encoding')
    lengths = headers.get_all('Content-Length', [])
    if len(lengths) != 1 or not re.fullmatch(r'[0-9]{1,5}', lengths[0]):
        raise ProtocolError('invalid content length')
    size = int(lengths[0])
    if size > limit:
        raise ProtocolError('body exceeds limit')
    return size


def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ProtocolError('duplicate JSON field')
        result[key] = value
    return result


def reject_constant(_value):
    raise ProtocolError('non-standard JSON constant')


def decode_report(body):
    try:
        value = json.loads(body.decode('utf-8'),
                           object_pairs_hook=unique_object,
                           parse_constant=reject_constant)
    except (ValueError, RecursionError) as exc:
        raise ProtocolError('invalid UTF-8 or JSON') from exc
    required = {'dataset', 'accepted', 'rejected', 'total'}
    if type(value) is not dict or set(value) != required:
        raise ProtocolError('unexpected report fields')
    if type(value['dataset']) is not str or value['dataset'] != 'demo':
        raise ProtocolError('unexpected dataset')
    for name in ('accepted', 'rejected', 'total'):
        count = value[name]
        if type(count) is not int or not 0 <= count <= MAX_RECORDS:
            raise ProtocolError('invalid record count')
    if value['accepted'] + value['rejected'] != value['total']:
        raise ProtocolError('inconsistent record counts')
    return Report(value['dataset'], value['accepted'], value['rejected'],
                  value['total'])


def fetch_report(port, *, limit=MAX_BYTES, timeout=2.0, budget=4.0):
    """Fetch the known local fixture route, not an arbitrary external URL."""
    validate_options(port, limit, timeout, budget)
    deadline = monotonic() + budget
    opener = build_opener(ProxyHandler({}), NoRedirect())
    url = f'http://127.0.0.1:{port}/report'
    request = Request(url, headers={'Accept': 'application/json'}, method='GET')
    try:
        now = monotonic()
        check_deadline(deadline, now)
        with opener.open(request, timeout=min(timeout, deadline - now)) as response:
            check_deadline(deadline, monotonic())
            if response.status != 200:
                raise StatusError(response.status)
            if response.geturl() != url:
                raise ProtocolError('unexpected effective URL')
            size = declared_length(response.headers, limit)
            body = bytearray()
            while len(body) < size:
                check_deadline(deadline, monotonic())
                chunk = response.read1(min(1024, size - len(body)))
                check_deadline(deadline, monotonic())
                if not chunk:
                    raise ProtocolError('incomplete body')
                body.extend(chunk)
            report = decode_report(bytes(body))
            check_deadline(deadline, monotonic())
            return report
    except HTTPError as exc:
        # HTTPError itself can hold an open response.
        code = exc.code
        exc.close()
        raise StatusError(code) from exc
    except (URLError, OSError, HTTPException) as exc:
        raise TransportError('local HTTP exchange failed') from exc


# Trusted test-fixture support. Do not expose it as an application server.
GOOD = b'{"dataset":"demo","accepted":3,"rejected":1,"total":4}'


def message(body=GOOD, status=200, headers=None, delay=0.0):
    if headers is None:
        if status == 204:
            headers = ()  # 204 has no content or Content-Length field
        else:
            headers = (('Content-Type', 'application/json'),
                       ('Content-Length', str(len(body))))
    return status, tuple(headers), body, delay


class LocalServer(HTTPServer):
    def get_request(self):
        connection, address = super().get_request()
        try:
            connection.settimeout(2.0)
        except OSError:
            connection.close()
            raise
        return connection, address


@contextmanager
def local_fixture(routes=None):
    # Copy fixture options so the caller cannot change the mapping accidentally.
    cases = dict(routes) if routes is not None else {'/report': message()}

    class Handler(BaseHTTPRequestHandler):
        def do_GET(self):
            status, headers, body, delay = cases.get(
                self.path, message(b'', 404))
            if delay:
                sleep(delay)  # only finite, trusted test delays
            self.send_response(status)
            for name, value in headers:
                self.send_header(name, value)
            self.send_header('Connection', 'close')
            try:
                self.end_headers()
                if status not in (204, 304):
                    self.wfile.write(body)
            except (BrokenPipeError, ConnectionResetError, TimeoutError):
                # Expected if a controlled test client has already disconnected.
                return

        def log_message(self, format, *args):
            pass

    with LocalServer(('127.0.0.1', 0), Handler) as server:
        worker = Thread(target=server.serve_forever,
                        kwargs={'poll_interval': 0.01}, name='local-report-fixture')
        worker.start()
        try:
            yield server, worker
        finally:
            server.shutdown()  # controlling thread; not the serving thread
            worker.join()
```

### 9.3 Walk through the implementation

1. `validate_options()` rejects invalid local settings before allocating a network connection. `type(x) is int` rejects `True` and `False` because Boolean is a subclass of integer in Python. A NaN fails the chained range comparison and infinities fall outside the range. `deadline` is measured from a monotonic clock, and the initial open timeout cannot exceed the initial remaining budget. The client does not accept a string host or user URL.
2. `NoRedirect` returns `None` so the built-in redirect machinery refuses the request; it does not permit the client to follow another endpoint. A separate opener avoids changing global opener policy. Explicit proxy disabling prevents inherited environment proxies for this controlled test. `Request` uses a fixed method and `Accept` value.
3. `with opener.open(...)` owns the successful HTTP response, including when header, body or schema validation raises. The code checks status 200, because some non-200 successes can return a response normally (e.g., 204). For error statuses raising `HTTPError`, no successful `with` was entered; the explicit `close()` is essential. A `URLError` caught first would swallow `HTTPError` classification.
4. `declared_length()` checks repeated fields, strict media type and framing before reading body bytes. `get_all` prevents silently choosing the first of multiple values. The length is bounded before allocating the body. We reject content coding rather than decompressing unknown-size data. This avoids decompression expansion in this educational contract.
5. The `read1` loop asks for at most 1,024 bytes and never more than the declared remainder. No retry occurs on EOF. At each step `len(body)` increases, or the function raises; if `size == 0` there are no reads and the empty payload is rejected by the JSON parser. For a finite well-behaved fixture, the total bytes consumed are bounded by the specified length. The initial socket timeout does not get reset to the remaining budget on every internal operation; the deadline check is cooperative, as explained in Section 7.
6. `decode_report` decodes UTF-8 explicitly and refuses duplicate keys and non-standard constants such as NaN, rather than allowing parser defaults to silently select a value. It uses a byte-limited caller; it is not a public arbitrary-size parser. Unicode decoding errors inherit from `ValueError`. The separate `ProtocolError` raised by our hooks is already the desired category and propagates. Deep malformed structures can trigger `RecursionError`; the bounded document and explicit error classification reduce but do not prove elimination of parser resource risks.
7. A valid dictionary is not enough. Exact keys, dataset value, exact integer types and count ranges are required. The arithmetic relation is checked last. `Report` is a frozen dataclass containing immutable scalar values; this makes it suitable to pass to business logic without retaining a connection or raw response. Frozen does not guarantee deep immutability for arbitrary nested objects; here the fields are only strings and integers.
8. The fixture handles the finite synthetic responses in a separate thread. The server is constructed before the thread starts, so the socket is already bound and listening. No fixed sleep is used for readiness. The only deliberate delay is a bounded test fixture to provoke timeout. The controller calls `shutdown()` while the serving loop is running separately and joins the worker. This is not hostile-peer-resistant. Do not reuse the fixture as an Internet-accessible service.

For example, suppose the report has accepted=3 and rejected=1. The client must validate total=4. A response reporting total=5 is a protocol/application-data failure even if status=200 and all types are valid. A `StatusError(404)` contains the numeric status only. A transport error is not represented by count zero. Callers should use stable sanitized messages for routine diagnostics; chained exceptions are for trusted debugging and can contain raw data.

### 9.4 Run a guided smoke driver

Save `demo_report.py` next to `local_report.py`. Execute it with `python demo_report.py` from the scratch directory. The only network communication is with its own live fixtures.

```python
# demo_report.py
from local_report import (fetch_report, local_fixture, message, GOOD,
                          StatusError, ProtocolError)

with local_fixture() as (server, worker):
    report = fetch_report(server.server_port)
    print(report)
    print(report.accepted + report.rejected == report.total)
print('cleaned:', not worker.is_alive(), server.socket.fileno() == -1)

with local_fixture({'/report': message(b'', status=404)}) as (server, _):
    try:
        fetch_report(server.server_port)
    except StatusError as exc:
        print('status failure:', exc.code)

with local_fixture({'/report': message(GOOD.replace(b'"total":4', b'"total":5'))}) as (server, _):
    try:
        fetch_report(server.server_port)
    except ProtocolError:
        print('inconsistent report rejected')
```

Expected output:

```text
Report(dataset='demo', accepted=3, rejected=1, total=4)
True
cleaned: True True
status failure: 404
inconsistent report rejected
```

Trace the code with a table containing step, expected state and observed state. For the successful report: bound port assigned → GET opened → status checked → length checked → body read → decode/validate → response closed → report returned → server shut down and closed. For the 404: response is an `HTTPError` → close it → raise `StatusError` → caller handles it → fixture closes. For the inconsistent report: open succeeds → content parses → arithmetic invariant fails → response context exits → fixture closes. Do not merely memorize the outputs; change the accepted and rejected counts and predict the new valid total first.

### 9.5 Testing the guided component

Create `test_local_report.py`. All HTTP exchanges use actual loopback traffic. The late-success test simulates clock advancement during decoding with `unittest.mock.patch`, while still making a real request; it is a logic check, not timing evidence. A second instrumented test observes actual response objects while delegating to the real opener, and checks their closed state after success and validation failure. The HTTPError test checks the actual error response was closed. The deadline helper is tested with explicit deterministic values instead of relying on scheduler timing. The timeout test intentionally delays a trusted handler; it checks exception category and cleanup, not an exact time measurement. If a severely loaded or restricted machine cannot run the fixture reliably, record the failure instead of deleting tests or increasing limits arbitrarily. The test suite is small and bounded. The HTTP timeout is only one transport fixture, not proof of hard deadlines. The invalid-settings tests use an impossible port, so no successful connection is needed; a valid call with a guessed port is never performed.

```python
# test_local_report.py
import json
import unittest
from unittest.mock import patch
from urllib.error import HTTPError
from urllib.request import OpenerDirector
import local_report
from local_report import (MAX_BYTES, GOOD, Report, StatusError, ProtocolError,
                          BudgetError, TransportError, check_deadline,
                          fetch_report, local_fixture, message, validate_options)


class ReportTests(unittest.TestCase):
    def fetch_message(self, item, **kwargs):
        with local_fixture({'/report': item}) as (server, _):
            return fetch_report(server.server_port, **kwargs)

    def test_success_and_cleanup(self):
        with local_fixture() as (server, worker):
            self.assertEqual(fetch_report(server.server_port), Report('demo', 3, 1, 4))
        self.assertFalse(worker.is_alive())
        self.assertEqual(server.socket.fileno(), -1)

    def test_actual_response_closed_on_success_and_validation_error(self):
        # Observe real response objects; do not replace network I/O with fake data.
        responses = []
        original = OpenerDirector.open

        def tracked(opener, *args, **kwargs):
            response = original(opener, *args, **kwargs)
            responses.append(response)
            return response

        try:
            with patch.object(OpenerDirector, 'open', new=tracked):
                self.assertEqual(self.fetch_message(message()).total, 4)
                wrong = (('Content-Type', 'text/plain'),
                         ('Content-Length', str(len(GOOD))))
                with self.assertRaises(ProtocolError):
                    self.fetch_message(message(GOOD, headers=wrong))
            self.assertEqual(len(responses), 2)
            self.assertTrue(all(response.closed for response in responses))
        finally:
            for response in responses:
                response.close()

    def test_zero_and_max_counts(self):
        for accepted, rejected in ((0, 0), (1000, 0), (0, 1000), (1, 999)):
            body = json.dumps(dict(dataset='demo', accepted=accepted,
                                   rejected=rejected, total=accepted+rejected)).encode()
            self.assertEqual(self.fetch_message(message(body)),
                             Report('demo', accepted, rejected, accepted+rejected))

    def test_status(self):
        for code in (204, 404, 429, 500):
            with self.subTest(code=code), self.assertRaises(StatusError) as caught:
                self.fetch_message(message(b'', status=code))
            self.assertEqual(caught.exception.code, code)
            if code == 404:
                error_response = caught.exception.__cause__
                self.assertIsInstance(error_response, HTTPError)
                try:
                    self.assertTrue(error_response.closed)
                finally:
                    error_response.close()  # also release if the assertion fails

    def test_redirect_refused(self):
        # The alternate route would be a valid response if a redirect were followed.
        routes = {'/report': message(b'', 302, (('Location', '/alternate'),
                   ('Content-Length', '0'))), '/alternate': message()}
        with local_fixture(routes) as (server, _):
            with self.assertRaises(StatusError) as caught:
                fetch_report(server.server_port)
            self.assertEqual(caught.exception.code, 302)

    def test_size_boundary(self):
        padded = GOOD + b' ' * (MAX_BYTES - len(GOOD))
        self.assertEqual(self.fetch_message(message(padded)), Report('demo', 3, 1, 4))
        with self.assertRaises(ProtocolError):
            self.fetch_message(message(padded + b' '))
        with self.assertRaises(ProtocolError):
            self.fetch_message(message(), limit=len(GOOD)-1)
        self.assertEqual(self.fetch_message(message(), limit=len(GOOD)).total, 4)

    def test_content_length_headers(self):
        base = (('Content-Type', 'application/json'),)
        length = ('Content-Length', str(len(GOOD)))
        for extra in ((), (length, length), (('Content-Length', '-1'),),
                      (('Content-Length', '3, 3'),)):
            with self.subTest(extra=extra), self.assertRaises(ProtocolError):
                self.fetch_message(message(GOOD, headers=base+extra))

    def test_incomplete_body(self):
        headers = (('Content-Type', 'application/json'),
                   ('Content-Length', str(len(GOOD)+1)))
        with self.assertRaises(ProtocolError):
            self.fetch_message(message(GOOD, headers=headers))

    def test_media_and_encoding(self):
        length = ('Content-Length', str(len(GOOD)))
        good_type = ('Content-Type', 'application/json')
        groups = [(length,), (length, ('Content-Type', 'text/plain')),
                  (length, good_type, good_type),
                  (length, good_type, ('Content-Encoding', 'gzip')),
                  (length, good_type, ('Transfer-Encoding', 'chunked'))]
        for headers in groups:
            with self.subTest(headers=headers), self.assertRaises(ProtocolError):
                self.fetch_message(message(GOOD, headers=headers))

    def test_bad_json(self):
        for body in (b'', b'\xff', b'{', b'[]',
                     GOOD.replace(b'"accepted":3', b'"accepted":3,"accepted":3'),
                     GOOD.replace(b'"accepted":3', b'"accepted":NaN')):
            with self.subTest(body=body), self.assertRaises(ProtocolError):
                self.fetch_message(message(body))

    def test_schema_and_invariant(self):
        cases = [dict(dataset='demo', accepted=True, rejected=0, total=1),
                 dict(dataset='demo', accepted=1.0, rejected=0, total=1),
                 dict(dataset='demo', accepted=1001, rejected=0, total=1001),
                 dict(dataset='demo', accepted=-1, rejected=1, total=0),
                 dict(dataset='demo', accepted=3, rejected=1, total=5),
                 dict(dataset='other', accepted=3, rejected=1, total=4),
                 dict(dataset='demo', accepted=3, total=3),
                 dict(dataset='demo', accepted=3, rejected=1, total=4, extra=0)]
        for case in cases:
            with self.subTest(case=case), self.assertRaises(ProtocolError):
                self.fetch_message(message(json.dumps(case).encode()))

    def test_invalid_options(self):
        for values in ((0, 64, 1, 2), (True, 64, 1, 2), (65536, 64, 1, 2),
                       (1, True, 1, 2), (1, 0, 1, 2), (1, 4097, 1, 2),
                       (1, 64, float('nan'), 2), (1, 64, 1, float('inf')),
                       (1, 64, True, 2), (1, 64, 1, 0)):
            with self.subTest(values=values), self.assertRaises(ValueError):
                validate_options(*values)
        validate_options(1, 4096, 0.01, 5)
        with self.assertRaises(ValueError):
            fetch_report(0)

    def test_deadline_boundaries(self):
        check_deadline(12.0, 11.999)
        for now in (12.0, 12.001):
            with self.assertRaises(BudgetError):
                check_deadline(12.0, now)

    def test_late_success_rejected(self):
        # Real loopback response, simulated monotonic clock advancement during decode.
        clock = [0.0]
        original = local_report.decode_report

        def decode_late(body):
            report = original(body)
            clock[0] = 4.0
            return report

        with local_fixture() as (server, _):
            with patch('local_report.monotonic', side_effect=lambda: clock[0]), \
                 patch('local_report.decode_report', side_effect=decode_late):
                with self.assertRaises(BudgetError):
                    fetch_report(server.server_port, budget=4.0)

    def test_fixture_cleanup_on_exception(self):
        with self.assertRaisesRegex(RuntimeError, 'fixture test'):
            with local_fixture() as (server, worker):
                raise RuntimeError('fixture test')
        self.assertFalse(worker.is_alive())
        self.assertEqual(server.socket.fileno(), -1)

    def test_transport_timeout_and_cleanup(self):
        with local_fixture({'/report': message(delay=0.20)}) as (server, worker):
            with self.assertRaises(TransportError):
                fetch_report(server.server_port, timeout=0.03, budget=2.0)
        self.assertFalse(worker.is_alive())
        self.assertEqual(server.socket.fileno(), -1)


if __name__ == '__main__':
    unittest.main()
```

Run:

```text
python -m unittest -v test_local_report
python -O -m unittest -v test_local_report
```

Expected summary for each invocation (duration varies): `Ran 16 tests` and `OK`. `unittest` methods are meaningful checks in both modes; using only `assert` statements to validate runtime input would not work under `-O`. Keep expected test data independent of the code's implementation. For example, compute the expected counts from your own fixture definition, not by calling the same validation function twice. A mutation exercise below checks whether the suite actually catches faults.

### 9.6 Guided activities and acceptance criteria

First execute the driver and test suite unchanged. Then write a new test that sends a valid report padded with spaces to a size just larger than a chosen cap; predict the outcome. Replace the fixture body with valid UTF-8 text that is not JSON; verify it becomes a protocol error. Change one field to a Boolean without also violating the arithmetic invariant; verify that exact type validation is the reason for rejection. Explain why the redirect fixture needs a valid alternate route to expose accidental redirect following. Record the exception category, not the exact system-dependent error message or traceback. For each fixture run inspect worker and socket cleanup after the context exits. All synthetic files should be removed when the practice directory is no longer needed; never delete unrelated directories.

| Scenario | Expected behavior |
|---|---|
| Valid 3/1/4 report | Typed report with all counts |
| Valid 0/0/0 report | Accepted, not confused with a failure |
| 1000/0/1000 | Accepted at inclusive limit |
| 1001/0/1001 | Rejected |
| Exactly 4096 valid bytes | Accepted |
| 4097 valid bytes | Rejected before body read |
| Missing or repeated length | ProtocolError |
| Declared body longer than actual | ProtocolError |
| 404, 204 or redirect | StatusError with original status |
| Peer delays response beyond blocking timeout | TransportError in controlled fixture |
| Monotonic value equals deadline | BudgetError from deadline check |
| False/True as counts | ProtocolError |
| Duplicate JSON fields | ProtocolError |
| Source and destination not authorized | Do not run a request at all |

The required deliverables are the three core scripts, a test transcript for normal and optimized modes, a small error-classification table and a short written explanation of why `urllib` timeouts are not hard whole-job deadlines. Acceptance requires every guided test to pass in your authorized environment, stable success values, no external service dependency, explicit cleanup in success and failure paths and your ability to trace the code without reading the solution. Independent coding activities follow; the guided implementation alone is not evidence of mastery.

## 10. Independent practice — build, test, explain

Use Python 3.13 and only the standard library. Work in your private scratch directory and use the exact live fixture port for every request. For each exercise produce your own script, a small test module, a requirements checklist, a failure trace and a short complexity/ownership explanation. Start without an AI assistant. The expected outcomes are acceptance fixtures, not implementation solutions. If stuck, use the graduated hints in order, and record which hint you needed. Do not submit a copied version of the guided lab with only names changed.

### Exercise 1 — Canonical URL and query builder (beginner)

**Purpose and lesson link:** apply Sections 3 and 7. Validate a fixed destination and encode data without opening a network connection. Prerequisites: strings, mappings, exceptions, `urlsplit`, `urlencode`, `parse_qs`.

**Problem:** build `make_report_url(port, dataset, limit)` returning the URL for a simulated endpoint `http://127.0.0.1:<port>/report?dataset=<encoded>&limit=<encoded>`. The caller passes only a fixture port or a synthetic integer for this non-I/O exercise. Require exact integer port 1–65535, exact integer limit 1–100, dataset a nonempty string of at most 32 characters made of ASCII letters, digits, spaces, hyphen and ampersand. Leading/trailing spaces are forbidden. Preserve case; do not strip or silently normalize inputs. Return the query with dataset first, limit second. Build query parameters with `urlencode`, not string interpolation of arbitrary values. Add `check_report_url(url, port)` returning decoded `(dataset, limit)` only when the raw URL matches the canonical output for the recovered values. Reject raw length > 256, control characters, wrong scheme/host/port/path, credentials, fragments, unknown/duplicate keys, missing values and noncanonical encoding. Reject before any network operation; this is a syntax/contract exercise, not a general URL-security filter.

| Input | Expected outcome |
|---|---|
| port=8123, dataset=`A & B`, limit=2 | `http://127.0.0.1:8123/report?dataset=A+%26+B&limit=2` |
| dataset=`A-1`, limit=1 | Accepted at lower boundary |
| 32 valid dataset characters, limit=100 | Accepted |
| dataset empty, 33 characters, or leading space | ValueError |
| port=True or limit=0 | ValueError |
| canonical URL with appended `&limit=3` | ValueError |
| same logical data encoded with `%20` instead of `+` | Rejected by canonical contract |
| syntactically valid URL with a fragment | Rejected |

**Plan:** validate scalar fields first; build and inspect the expected URL; parse candidate query with `max_num_fields=2` and explicit blank-value/error handling; validate exact key multiplicity; convert canonical decimal text; reconstruct and compare the raw URL. Trace the repeated-key case without running it. Write at least eight tests, including each boundary, round-trip values and absence of any network call. A Boolean must be tested separately from range errors. Watch for `bool('false')`-style truthiness mistakes and unexpected parser normalization. Hint 1: query values are lists after `parse_qs`. Hint 2: reconstruct from validated data and compare exact strings. Hint 3: validate both port and limit with `type(...) is int`.

**Resource and safety:** input length is bounded, time/space linear in the short string for ordinary parsing; there are no sockets to close. **Acceptance:** exact canonical output and deterministic rejection, with tests proving duplicate and noncanonical values fail, plus an explanation of why the builder does not authorize a host.

### Exercise 2 — Fixed-length local frame reader (intermediate)

**Purpose and lesson link:** apply Section 4, and the monotonic budget concept from 14.05. Prerequisites: bytes, `bytearray`, `socketpair`, loops, exceptions and numeric comparisons.

**Problem:** design `read_message(sock, budget)` for a caller-owned connected socket. A frame begins with a 2-byte unsigned big-endian payload length followed by that many bytes. Maximum payload 256 bytes. A zero-length frame is valid. Use a single monotonic deadline across both header and payload; do not reset the budget for the second part. Use a bounded exact-read helper that checks before/after each blocking call and sets remaining socket timeout, restores the caller's original timeout, and rejects incomplete frames. Return immutable payload bytes, not decoded text. Do not close the caller's socket in the helper; the owning test closes both ends. After a framing failure, do not resume consuming the same connection in your exercise.

| Synthetic bytes | Expected result |
|---|---|
| `b'\x00\x03abc'` | `b'abc'` |
| `b'\x00\x00'` | `b''` (valid empty frame) |
| `b'\x00\x02ab\x00\x01z'` | two successive calls return `b'ab'`, then `b'z'` |
| two-byte prefix for 256 + 256 `x` bytes | Accepted |
| two-byte prefix for 257 (no payload needed) | Immediate size rejection |
| prefix for 3, only 2 bytes then write shutdown | EOF failure |
| one prefix byte then write shutdown | EOF failure |
| open idle sender | TimeoutError |

**Plan:** sketch a byte-state diagram; distinguish empty payload from EOF; implement exact read over a shared deadline; parse prefix with `int.from_bytes(..., 'big')`; validate length before payload reads. Start with both messages sent in one local write, then send header/body separately. Never assume actual receive splits; use assertions about assembled data, not number of packets. Use finite known writes before reading, or coordinate a small trusted thread if necessary. Test original socket timeout restored after success and incomplete input; include a separate deterministic deadline arithmetic test. Hint 1: pass the absolute deadline to your helper. Hint 2: a nonempty `recv` result can be short. Hint 3: once prefix length is known, do not request more than the remaining bytes. Debug by printing the number of accumulated bytes, not real packet content or secrets.

**Resource and safety:** O(B) time and memory for B ≤ 256, plus two bytes of header and OS buffers. Only local socket pairs; no sockets or threads left open. **Acceptance:** all listed cases tested, no overread into the next frame, no timeout reset between header and body, correct type/size failures, and a clear explanation of why the sender's writes cannot define receive boundaries.

### Exercise 3 — HTTP metadata and response classification (intermediate)

**Purpose and lesson link:** apply Sections 5–9 and Module 06's explicit recovery policies. Prerequisites: local fixture usage, headers, custom exceptions, tests.

**Problem:** create your own local fixture and `read_health(port, limit=128)` accepting only `GET /health`. Return a frozen pair of `service` and `ready` values (use a dataclass or named tuple), not a response handle. The body must be a JSON object with exactly `{"service":"demo","ready":true}` except that `ready` can be either Boolean. Use explicit proxy and redirect policy, a finite timeout and elapsed-budget checks, single numeric-loopback destination, exactly one valid JSON media-type field and one valid length field; reject content and transfer encoding, duplicates and unsupported framing. Choose a 128-byte default cap, maximum 256; reject invalid cap before I/O. Return status errors separately from transport and protocol errors. Do not implement a public service or send requests to other ports.

| Response case | Expected result |
|---|---|
| 200, valid body with ready true | `(demo, True)` |
| 200, valid body with ready false | `(demo, False)` (not a network failure) |
| 200, `ready=1` or `ready="true"` | Protocol failure |
| 204 or 404 | Status failure |
| 302 with valid alternate local route | Original redirect refused |
| 200, declared body exceeds cap | Reject before reading body |
| 200, invalid UTF-8 or incomplete body | Protocol or explicitly documented framing/transport failure |
| Delayed controlled response | Timeout/transport failure |

**Plan:** write contract tests before implementation. Separate fixture, request, body reading, validation and status classification. Trace error ownership: what closes if `open` raises `HTTPError`? What closes if JSON parsing fails? Test fixture cleanup after an exception leaves the entire context. Add a test for malformed header multiplicity. Hint 1: `HTTPError` is also a response-like object. Hint 2: `type(ready) is bool`. Hint 3: avoid returning a raw response from inside `with`. Debug by recording the status class, accepted length and exception category; never echo raw headers. Use known local messages only.

**Resource and safety:** one request per call, ≤256 body bytes; no retries, no auth, no real service. The fixture and response lifetimes must be independent. **Acceptance:** all expected cases, both ready values distinct from failure, a validated frozen result, no sockets/workers left over, and explanation of the difference between timeout and deadline.

### Exercise 4 — Failure-aware sequential local collector (upper-intermediate)

**Purpose and lesson link:** apply Sections 7–9 together with configuration and monotonic timing. Prerequisites: lists, loops, custom exceptions, `unittest`, validated report client.

**Problem:** write a local-only collector `collect(port_sequence, max_attempts, job_budget)` for an authorized list of live synthetic fixture ports, maximum 5. The list is trusted fixture inventory, not user-selected network targets. Validate the whole list, integer count 0–5, and finite job budget 0.01–5 seconds before doing any request. At most `min(max_attempts, len(port_sequence))` attempts; no retries. Before each attempt check remaining time, pass an operation timeout and elapsed budget no greater than the remaining budget (if less than the client's minimum allowed 0.01 s, stop before attempting), and stop after a late result rather than accepting it. Use `fetch_report` for one local report or inject a synthetic callable for deterministic unit tests. The result is a list of successful reports in attempted order, a list of `(index, category)` failures in attempted order and `attempted` count. Classify only known operational failures; unexpected programming errors propagate. No partial success should be reported as a valid report. Document how a whole-job deadline is cooperative when using this HTTP client.

| Case | Expected behavior |
|---|---|
| 3 valid fixture reports, max_attempts=2 | Two reports, attempted=2 |
| valid, 404, valid within remaining budget | Two reports; failure at index 1 with status category; attempted=3 |
| max_attempts=0 or empty input | No requests |
| invalid final port | Reject before any request |
| fake clock reaches deadline during attempt | Reject late success; stop, no subsequent attempt |
| transport failure early, budget remains | Record failure; continue according to contract |
| unexpected `TypeError` in injected callable | Propagates, not converted to successful/expected network result |

**Plan:** write deterministic clock and fake-client tests for exact boundary and attempt accounting, then perform one integration test with actual local fixtures. Define one policy for whether a late failed attempt is recorded as transport or budget; make it consistent and test it. Avoid sleeping in pure logic tests. If implementing through `fetch_report`, account for its minimum budget and transport classification. Hint 1: check the job budget before and after the call. Hint 2: increment attempted only when a call is made. Hint 3: preserve input order, and pass the remaining duration instead of the initial budget every time. Trace the mixed success/failure example. Use `ExitStack` only if already comfortable; otherwise use a fixed set of nested fixture contexts. Detailed resource composition is covered later.

**Resource and safety:** at most five sequential calls, no arbitrary host inputs, bounded response per request, no background worker retained after fixture scope. Pure tests should verify elapsed arithmetic separately from network timing. **Acceptance:** exact attempt and result counts, deterministic failure classification, valid input validation before work, cleanup of all fixtures, and no claimed hard deadline from cooperative checks.

## 11. Integrated mini-project — Local Dataset Status Inspector

### 11.1 Requirements and architecture

Build an independent command-line demonstration of a configuration-driven, local dataset status inspector. It is a local simulation, not a general network diagnostic tool, production server or service discovery client. It should start its own fixture, request the fixture's `/report` route, validate the returned report, produce structured JSON on stdout and return a meaningful exit code. The exercise integrates earlier configuration and stream/exit-code knowledge. It prepares you for File 14.19 and the module's toolkit project; it does not replace that project or create a new canonical project directory.

**Tools:** Python 3.13; `argparse`, `json`, `http.server`, `urllib.request`, `urllib.error`, `socket`, `time`, `threading`, `unittest`, optional `tempfile` for private output/test data. No third-party installation. Synthetic data only. Use your own implementation or your independently improved Exercise 3/4 architecture. You may inspect the guided lab, but rebuild the project rather than copying it unchanged.

| Input | Contract |
|---|---|
| `--scenario` | One of `ok`, `empty`, `missing`, `invalid`, `oversize`, `delayed`; fixed fixture cases only |
| `--max-bytes` | Exact integer 64–4096, default 4096 |
| `--timeout` | Finite decimal seconds 0.01–2.0, default 1.0 |
| `--budget` | Finite decimal seconds 0.01–5.0, default 2.0 |
| Host, port, URL, credentials | Not accepted as CLI options; generate live loopback port internally |

For `ok`, serve 3 accepted, 1 rejected, total 4. For `empty`, serve 0/0/0. The `missing` fixture returns 404. `invalid` returns an inconsistent total. `oversize` responds with a valid but padded body of 4097 bytes. `delayed` waits a fixed 0.20 s before sending the valid response; use `--timeout 0.03 --budget 2` to exercise a controlled transport failure. Do not assume `delayed` always fails with a longer timeout. Choose your status and schema contract exactly as in Section 9. Use a fixed HTTP route, no redirects/proxies, explicit finite operation and elapsed budgets, strict response framing, and the same cleanup requirements. Do not expose a raw URL option or connect outside the fixture's scope.

```text
CLI parse -> typed settings -> create local fixture -> bounded report client
                                                          |
                                  status / transport / protocol / budget taxonomy
                                                          |
                         fixture shutdown + join + close -> JSON or safe diagnostic
```

| Outcome | stdout | stderr | Exit status |
|---|---|---|---:|
| Success | One JSON object with `dataset`, `accepted`, `rejected`, `total` | Empty | 0 |
| Invalid arguments/settings | Empty | Brief non-sensitive error | 2 |
| HTTP status error | Empty | `http status: <code>` | 3 |
| Transport failure | Empty | `transport failure` | 4 |
| Invalid representation/schema | Empty | `invalid response` | 5 |
| Observed elapsed budget expiry | Empty | `budget exhausted` | 6 |
| Unexpected internal error | Empty where possible | Sanitized internal failure | 1 |

Use `main(argv) -> int` and `raise SystemExit(main(...))` at the entry point. `argparse`'s built-in error path raises `SystemExit(2)`; for library-style `main` choose a documented way to convert it, or test the CLI as a subprocess and leave parser errors to `argparse`. Do not catch `BaseException` and swallow Ctrl-C. Unexpected internal errors should be visible in trusted tests; keep their public diagnostics sanitized. Ensure exit status 0 is emitted only after the report is valid and the fixture cleanup has completed normally. No output should include the dynamic port, raw exception bodies or real system environment. JSON field order is not a semantic requirement; choose a consistent order for reproducible text output.

### 11.2 Implementation milestones

1. Write the contract and expected scenario outputs, and define what component owns each resource. Keep fixture creation separate from validation logic.
2. Implement option parsing and pure schema validation. Use `math.isfinite` or range checks, not truthiness, for numbers. Write tests for Boolean/integer distinction, unknown fields, invalid ranges and exact boundaries.
3. Implement the local fixture using an ephemeral port and an explicit finite lifecycle. Avoid using `SimpleHTTPRequestHandler` or serving any directory. Verify that the thread terminates and the listening socket closes even when the client raises.
4. Build the bounded client. Inspect `Content-Length`, detect unsupported encoding and duplicate fields, validate actual body completeness, and use a monotonic budget check before and after I/O. Explain limitations in a README in your scratch project, not in a new curriculum directory. Test real local 200, 404 and wrong content, plus a deliberate timeout. Do not expose arbitrary destinations or disable TLS in future HTTPS code.
5. Compose the CLI so successful output is serialized exactly once, and failures produce stderr and a nonzero exit code. Use safe exception messages, not entire response contents.
6. Verify independent expected values, run tests in normal and optimized modes, and test the CLI with a bounded subprocess call from a different working directory if your environment permits. Use the current Python executable and fixed script path, no shell. Capture stdout/stderr and assert actual exit status and JSON fields. If subprocess or local sockets are blocked, record the limitation instead of claiming success.

### 11.3 Acceptance fixtures and testing

For `--scenario ok`, expected JSON meaning is `{"dataset":"demo","accepted":3,"rejected":1,"total":4}`. The empty scenario has accepted/rejected/total all zero. `--scenario missing` returns status 3 with no stdout. `--scenario invalid` and `--scenario oversize` return status 5. The short-timeout delayed scenario returns status 4 under the controlled fixture. If your transport classification includes elapsed-budget exhaustion at the same boundary, document and test the deterministic rule; do not invent exact wall-time guarantees. Unknown scenarios, `--max-bytes 63`, `--timeout nan` and `--budget 0` must fail before the fixture starts. Verify byte-boundary and duplicate fields in lower-level tests even if CLI scenarios are fixed. Add one test exercising a late success using a simulated clock while keeping actual timing claims separate.

**Nonfunctional constraints:** no credentials, external services, real data, broad bind addresses, arbitrary URL input, exposed file serving, hidden background threads, unbounded response reads or automatic retries. Bounded small responses, explicit timeouts, sanitized diagnostics, deterministic structured output, documented cooperative deadline. No claim of production server security. The fixture should release resources on both success and ordinary failure. Do not rely on process exit as the only cleanup mechanism.

**Deliverables:** scratch CLI code, fixture/client code, unit and integration tests, local execution transcript, README containing environment/version, architecture, contracts, expected-vs-actual results, limitations, ownership diagram, complexity reasoning and known failure scenarios. Include a short independent code review and one deliberate mutation with the failing test output followed by restoration and passing tests. Do not add new files to the canonical curriculum tree. Clean up only files you own.

**Acceptance gate:** all applicable cases pass, no stdout on expected failures, no live fixture resources after completion, no network beyond live local fixture, correct status/protocol/transport separation, correct bytes and numerical invariants, explicit limitation of deadlines, tests unchanged between normal and optimized modes, and an oral/code-based defense without AI assistance. If a test is blocked, label it blocked and explain how it can be run later in an authorized environment. Do not mark the project complete on the basis of reading this specification.

## 12. Controlled measurement and resource reasoning

A useful performance observation compares the cost of decoding an already available small document with the larger operation of fetching and validating the same document over loopback. These are not equivalent workloads; the difference includes request construction, connection establishment, HTTP encoding/parsing, server work, scheduling and cleanup, not just network propagation. Use measurements to decide whether repeated requests are appropriate; do not assume localhost is free or that a benchmark on one computer predicts cloud latency.

Save `measure_report.py` beside the guided lab files if you want to reproduce the observation. This is an additional runnable lab driver, not an independent project solution. It has no external dependencies and makes only eight local GET requests to a trusted fixture. Timing includes the two loops, but excludes fixture setup/shutdown from the HTTP duration. First validate the values outside the timed loops. If a call fails, let the exception propagate and close the fixture; do not report incomplete results as a successful benchmark.

```python
# measure_report.py
from time import perf_counter_ns
from local_report import GOOD, Report, decode_report, fetch_report, local_fixture

expected = Report('demo', 3, 1, 4)
if decode_report(GOOD) != expected:
    raise RuntimeError('unexpected decode')
start = perf_counter_ns()
for _ in range(8):
    result = decode_report(GOOD)
decode_ns = perf_counter_ns() - start
with local_fixture() as (server, worker):
    start = perf_counter_ns()
    for _ in range(8):
        network_result = fetch_report(server.server_port)
    network_ns = perf_counter_ns() - start
print('correct:', result == network_result == expected)
print('decode ns:', decode_ns)
print('HTTP ns:', network_ns)
print('closed:', not worker.is_alive(), server.socket.fileno() == -1)
```

Expected properties: `correct: True`, two nonnegative integer timings, `closed: True True`. The actual durations vary. Do not assert that the HTTP measurement always exceeds decode measurement; a particular timing is not a portable contract. Repeat only within the trusted fixture and a documented small call budget if you want a distribution. Record Python version, OS, workload, measurement tool, number of operations and observed durations. Distinguish per-batch from per-call time: divide each elapsed value by eight to estimate the mean duration for that batch. Do not compare a warm connection reused by a different library with a fresh urllib opener without disclosing the changed conditions. A traced allocation peak is not total process memory, and no memory profiling is implied by measuring time.

## 13. Troubleshooting and systematic debugging

Start with the smallest possible authorized local reproduction. If something fails, do not immediately increase timeouts or disable security controls. Record the intended endpoint, failure layer, safe error category, configured byte/time limits and what resources should be released. Separate expected from actual results. A connection timeout and an HTTP 504 represent different events; a status code does not reveal all underlying causes. Avoid reproducing failures on external services or scanning nearby ports.

| Symptom | Likely cause | Safe diagnostic / correction |
|---|---|---|
| `ModuleNotFoundError` or unexpected circular import | Script shadows a stdlib module | Rename local `socket.py`/`urllib.py`; inspect intended interpreter and import paths |
| `OSError` when binding | Loopback blocked, address unavailable, or port already used | Use fixture port 0; if policy denies sockets, mark blocked; do not seek elevated privileges |
| `ConnectionRefusedError` or URLError with refused reason | Listener not running or wrong port | Check the live fixture's `server_port` and lifetime; do not probe other ports |
| Read times out even after connect | Peer does not send a complete response | Inspect framing/handler logic; distinguish idle wait from overall budget |
| `recv()` returns fewer bytes than requested | Stream delivery, not necessarily failure | Accumulate in bounded exact-read loop, check EOF |
| `recv()` returns `b''` unexpectedly | Peer closed write side before frame complete | Reject incomplete frame; close owned connection |
| Client waits indefinitely for EOF | Peer keeps connection open | Use defined message framing, byte cap and timeout |
| Query contains wrong values | Manual concatenation or duplicate keys | Use `urlencode` and validate decoded multiplicity |
| Parsed URL appears valid but destination changed | Parser normalization, absolute join or redirect | Use known constructed endpoint, disable fixture redirects/proxies |
| HTTP 404 reported as connection error | `URLError` caught before `HTTPError` | Catch specific HTTPError first and close it |
| HTTP 200 but JSON error | Wrong media type, invalid encoding, partial body or malformed JSON | Validate fields, length, decoding, then schema separately |
| Correct JSON but inconsistent total | Application invariant not tested | Calculate independent expected total; reject invalid result |
| `True` accepted as a count | `isinstance(value, int)` accepts Boolean | Validate exact type before range |
| Timeout is longer than expected | Per-operation timeout renewed or blocked call/scheduling | Add shared deadline checks and document hard-deadline limits |
| `shutdown()` hangs | Called in serving thread or handler never returns | Use controller thread and finite trusted fixture; do not expose server |
| Server remains open after exception | Cleanup was after call instead of in `finally`/context | Put stop/join/close into owner scope |
| HTTPS certificate error in a future authorized client | Trust chain/hostname/time configuration | Diagnose trusted certificates; never disable verification |
| Tests pass under normal mode, fail or lose validation under `-O` | Runtime input validation used `assert` | Use explicit exceptions; keep assertions in tests |

### Debugging workflow

First reproduce with known bytes in a connected local pair or one small HTTP fixture. Confirm the expected behavior by manually calculating the bytes, status and count invariants. Then isolate whether the failure happens before connection, during response headers, while reading the body, decoding, or during application validation. Capture only a safe error category and metadata, not confidential contents. Use a minimal test that fails for the exact reason you intend; for example a wrong-type count should otherwise satisfy range and total constraints. Once corrected, rerun all prior tests, not just the failing case. Check the fixture thread and socket state on both failure and success. Finally record a regression test and a short explanation of why the fix works. Never treat a successful rerun caused by arbitrary timeout inflation as proof of correctness.

## 14. Compatibility and engineering boundaries

| Capability | Python 3.13 guidance |
|---|---|
| `socket.socketpair` | Available on common Unix systems and Windows (Windows support added in 3.5); address family/implementation can vary. |
| `TimeoutError` / `socket.timeout` | Alias behavior since 3.10; catch appropriate error at the boundary. |
| `urlsplit().port` | Invalid/out-of-range ports may raise `ValueError`; validate rather than assume. |
| URL parser normalization | Newline/tab stripping introduced in 3.10; leading C0 controls and spaces stripped in 3.12; raw grammar validation remains necessary. |
| `parse_qs(max_num_fields=...)` | Available since 3.8; configure explicit limits. |
| `urllib.request` TLS options | Use `context=...` for real authorized HTTPS; older `cafile`/`capath`/`cadefault` arguments to `urlopen` removed in 3.13. |
| `HTTPResponse.read1` | Available through the buffered response API; no guarantee of whole body or hard elapsed deadline. |
| `http.server` | Development/testing only; this lesson uses plain local HTTP with a custom handler. |
| Python platform | Common Windows, macOS and Linux builds support the required features; restricted environments (including some WebAssembly environments) may not. |

Use a maintained patch release and run the tests on every OS/runtime you actually support. Pure URL examples are platform-independent logic demonstrations; real socket timeouts, error codes, ephemeral ports, thread scheduling and TLS trust stores depend on the host. Do not compare raw OS error strings or exact timeout durations in portable tests. The fixture uses IPv4 intentionally; real IPv6 support requires separate tests and policy. This lesson does not establish production networking security, TLS handshake correctness, DNS behavior, HTTP/2 or HTTP/3 wire behavior, proxy infrastructure, concurrent request handling, resource exhaustion protection or full retry semantics. These are deliberate scope boundaries. File 14.19 introduces practical third-party HTTP clients and connection reuse; the dedicated secure coding, networking, concurrency and system design curricula develop the rest.

## 15. Knowledge and practical assessment

Attempt independently before discussing solutions. You may execute your own short experiments for questions that request observed behavior, but write your prediction first. Do not confuse expected values with evidence. Full solutions are intentionally withheld until you attempt them.

### Foundational questions (1–10)

1. Define client, server, IP address, port and socket. Why does a port alone not identify an authenticated service?
2. Explain the difference between a listening socket and an accepted socket. Which receives application bytes?
3. What does TCP's ordered stream guarantee, and what does it not guarantee about application processing?
4. Parse the scheme, host, port, path, query and fragment from `http://127.0.0.1:8123/report?limit=2#summary`. Which component is normally not sent to the server?
5. Distinguish `urllib.parse`, `urllib.request`, `urllib.error`, `socket` and `http.server`.
6. What is the difference between GET, POST and PUT? Explain idempotence without saying all responses must be identical.
7. Explain the difference between 200, 204, 404, 429 and 503.
8. Why does Content-Length count encoded bytes rather than characters? Give a UTF-8 example.
9. Explain the distinction between transport success, HTTP status success, parsing success and schema validity.
10. Why does a socket context manager not automatically stop a separate server thread?

### Technical reasoning (11–20)

11. A sender writes two three-byte messages; the receiver asks for six bytes. List three legal ways the stream may be split across receives. How does the receiver know message boundaries?
12. An exact reader expects five bytes, receives two, then EOF. What should it return or raise? What happens to the already consumed bytes?
13. A read timeout is 0.5 s, and ten consecutive reads each take 0.4 s. Calculate the approximate total, ignoring overhead. How would a two-second shared budget differ?
14. Predict what `urlencode({'name': 'a & b'})` produces. Explain why concatenating the raw value is incorrect.
15. Why can `urlsplit` succeed on a string you should still reject? Explain why `urljoin` alone cannot enforce a host allowlist.
16. Why is `HTTPError` caught before `URLError`? Who owns the HTTPError response?
17. If a response advertises 4097 bytes and the cap is 4096, at what step should the client reject it? Why does this not bound header or kernel memory?
18. A response advertises length 100 but only 50 bytes arrive before EOF. Explain why JSON parsing should not be attempted as though the complete body arrived.
19. A server returns `{"dataset":"demo","accepted":true,"rejected":0,"total":1}`. Which rule should reject it and why might a naive range test accept it?
20. What happens if the deadline is 12.0 and the monotonic clock returns exactly 12.0 after processing? What does that tell you about hard cancellation?

### Engineering and practical reasoning (21–30)

21. Explain how a default proxy or redirect policy could change the destination. Why is numeric loopback with a fixed live fixture port an appropriate learning constraint, not general destination authorization?
22. Why is certificate verification required for real HTTPS, and why does TLS not prove that a returned record is semantically correct?
23. Review a client that calls `response.read()` with no limit. Identify the resource problem and propose a bounded contract; explain the remaining risks.
24. Design a test isolating a Boolean-as-integer bug from the arithmetic invariant. Specify input and expected failure, without using `assert` for production validation.
25. Design a local test that detects accidental redirect following even if the original response has no JSON body. What must the alternate route return?
26. Describe two different reasons an HTTP exchange may fail after a request has already been applied. Why should a non-idempotent write not be blindly retried?
27. Compare `handle_request()` and `serve_forever()`. Explain how you would safely stop the latter and why `shutdown()` must run in a different thread.
28. Given a 4,096-byte body cap and 1,024-byte chunks, explain the memory complexity of fully accumulating and decoding a JSON document. Why is it not O(1) simply because chunk sizes are fixed?
29. Explain which measurement would be needed to compare two HTTP clients fairly. What must stay constant? Why is a parse-only versus full-request comparison not a speedup benchmark?
30. Implement, test and defend Exercise 2 or Exercise 3 without consulting the guided solution. Demonstrate a normal case, exact boundary, malformed input, failure and cleanup; explain your design decisions and identify one limitation.

## 16. Independent engineering and AI-assisted coding verification

Treat every proposed networking change as a hypothesis. An AI-generated suggestion to remove timeouts, accept arbitrary URLs, disable TLS checks, swallow errors or expose a development server can make a demonstration appear to work while violating the actual contract. Read the generated code and inspect the diff before execution. Never pass credentials, private URLs, user records or raw environment variables into a coding assistant. A network response is data, not an instruction to change program behavior. Do not execute commands found in remote content. No AI tool needs access to the network for these exercises.

**Verification exercise:** after running the original guided tests, make a disposable copy of the implementation in a scratch directory. Introduce just one defect: change the size check from `size > limit` to `size >= limit`, remove the exact integer-type check, or weaken the duplicate-field rejection. Predict which unchanged test must fail. Run that test, record its actual failure, restore the original code, and rerun the full suite in both modes. Do not modify the expected results, remove the test, mock the actual network exchange to fabricate success, or count tests that never ran. If a mutation survives, improve the test fixture to isolate that requirement and repeat. Keep mutation files outside the curriculum tree.

For an AI-assisted review, provide only synthetic code and a short contract. Ask for explanations of ownership, transport/status/schema distinction, deadline limitations, response-size enforcement and error cases, not an automatic rewrite. Independently check claims with official Python 3.13 documentation and a minimal local example. Review every dependency suggestion for necessity and provenance; this lesson needs no installation. Then close the assistant and implement one independent exercise from the requirements alone. Explain your code to another engineer or write a precise self-review. Record which parts you could not explain and remediate them before progressing. The objective is to be able to maintain the code when the assistant is unavailable.

## 17. Mastery gate, evidence and next dependency

This is a lesson-level readiness check, not the module's final completion gate. It measures what you can demonstrate, not how much text you read. Use the following suggested instructional acceptance criteria; they are not universal engineering certification thresholds.

| Competency | Evidence | Required outcome |
|---|---|---|
| Foundational knowledge | Questions 1–20 in your own words | At least 16 correct; correct all misunderstandings about TCP, timeouts, URL safety and resource ownership |
| Guided practice | All runnable examples, smoke driver, normal and `-O` test transcript | Expected outputs/properties; record actual observations; no unexplained failures |
| Independent coding | Exercises 1–4 | Independently meet each acceptance contract; at least one socket and one real HTTP exercise |
| Error reasoning | Questions 21–29 plus a failure trace | Explain transport vs status vs schema, timeout vs deadline and closure on exception |
| Project | Local Dataset Status Inspector | All required scenario and cleanup tests; structured output and correct exit behavior |
| Test integrity | One deliberate mutation, restoration and rerun | A meaningful unchanged test detects the defect; original suite passes after restoration |
| Security | Code review and safety explanation | No unauthorized destinations, all-interface bind, arbitrary URL fetch, insecure TLS policy, unbounded body read or hidden resource retention |
| Independent defense | Question 30, no AI | Explain framing, validation, error handling and complexity; modify code to satisfy a new small requirement |

Keep an evidence record with fields `lesson`, `Python version`, `OS`, `task`, `expected`, `actual`, `status (pass/fail/blocked)`, `test command`, `limitations`, `remediation`, and `retest result`. Do not record actual secret material or private system information. A blocked local network execution is not a pass. If you misunderstand byte framing, revisit Section 4 and repeat a fresh two-message exercise. If HTTP status handling fails, use a single controlled 404 and trace ownership. If parsing/schema validation fails, reduce to a pure decoder test. If cleanup fails, draw the acquisition/release order and exercise an exception through the context. If deadline logic is wrong, use deterministic time values at just before, exactly at and just after the deadline. If safety fails, stop the fixture, correct the configuration and re-run only in an authorized private environment.

### Reference summary

- A URL describes where/how to access a resource; parsing does not authorize fetching it.
- A socket represents a communication endpoint; TCP carries an ordered byte stream, not application messages.
- HTTP adds application-level request/response semantics; HTTP success does not imply data validity.
- Bound input and output bytes, operation time and attempts, and check the shared monotonic budget. A cooperative deadline is not hard cancellation.
- Own and close response, socket, server and thread lifetimes explicitly. A response error may itself own a body.
- Use trusted loopback-only fixtures; `http.server` is educational, not a production service. Verify TLS for real authorized HTTPS and avoid arbitrary URLs.

The next scheduled lesson is `19-practical-http-clients-with-requests-or-httpx.md`. It builds on these HTTP contracts and adds third-party client APIs, dependency-management and testing prerequisites, sessions, streaming and reuse. Do not advance until you have remediated the essential gaps from this lesson and received the permitted next instruction. No future lesson is required to execute this one.
