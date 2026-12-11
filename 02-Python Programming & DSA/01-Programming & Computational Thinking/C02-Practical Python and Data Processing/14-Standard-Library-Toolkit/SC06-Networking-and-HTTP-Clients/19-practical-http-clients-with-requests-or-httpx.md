# Practical HTTP Clients with Requests or HTTPX

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC06-Networking-and-HTTP-Clients/`  
**File:** `19-practical-http-clients-with-requests-or-httpx.md`  
**Teaching baseline:** Python 3.13; synchronous HTTPX 0.28.1. Requests is compared, not required for the main lab.  
**Suggested study time:** 4–6 hours plus independent project and remediation.

## 1. Purpose, prerequisites and learning outcomes

File 15 introduced sockets, HTTP, URL parsing and urllib. You now know that a successful TCP connection is not a successful HTTP request and a successful HTTP response is not necessarily a valid application result. This lesson preserves those distinctions while adding a practical third-party HTTP API. HTTPX reduces repetitive protocol plumbing; it does not remove your obligation to define resource budgets, authorization, error handling or data contracts. You will learn a reusable synchronous client pattern for data and AI engineering workloads, then test it without an external service. Advanced async HTTP architectures, distributed communication, service meshes and enterprise API security are deferred to their respective modules.

**Prerequisites:** File 14.15 (URL, TCP byte streams, HTTP and local fixtures); Module 08 (imports, virtual environments and dependencies); Module 09 (testing and debugging). Reuse the exception/resource ownership rules of Module 06, JSON and CLI contracts of Module 07, monotonic clocks from 14.05, configuration validation from 14.14, and safe identifier handling from 14.12. You do not need to know a web framework. HTTPX and Requests are not included with Python; `urllib.request`, `http.server`, `socket`, `json`, `time`, and `unittest` are standard-library modules.

Before beginning, answer these diagnostic questions without copying: (1) why can HTTP 200 contain invalid JSON? (2) why might a response read timeout fail to stop a long download? (3) what closes a resource on an exception inside a `with` block? (4) how do you know `pip` is installing into the interpreter you run? (5) how would you test a 404 without contacting a remote website? (6) why should untrusted URL text not directly control the destination? (7) what does `type(True) is int` return? If you cannot explain a question, review the prerequisite and write a tiny reproducible demonstration before proceeding. The answers involve separate transport/status/schema boundaries, per-operation versus elapsed time, context management, `python -m pip`, local test fixtures and explicit input policies; `True` has exact type `bool` although `isinstance(True, int)` is true.

By the end, independently demonstrate that you can:

- Select a client library and create an isolated reproducible dependency environment.
- Construct GET parameters, headers and JSON POST bodies without manually concatenating untrusted values.
- Reuse and close a synchronous client and distinguish pooled TCP connections from logical requests.
- Validate response status, framing, media type, byte budget, JSON syntax and application schema in order.
- Configure connect/read/write/pool timeouts and a monotonic cooperative elapsed budget.
- Implement a bounded retry policy for a known safe operation, test terminal failures, and explain why retries of writes are dangerous.
- Preserve HTTPS verification, protect credentials, restrict destinations and reject unsupported response encodings.
- Test with both a real loopback HTTP server and a deterministic mock transport, including cleanup and failure injection; defend your code without AI.

**Safety and setup:** Run all examples in a private scratch directory, using synthetic records only. All actual network requests in the lesson target a fixture-created address `127.0.0.1` and its live ephemeral port. A mock transport makes no network connection. Do not substitute an arbitrary URL or user-supplied port, run an exposed server, or disable TLS verification. The loopback fixture is not a sandbox, and local processes can access it. `http.server` is not a production server. If your authorized environment prohibits binding loopback, do not bypass that restriction; complete pure/mock tests and record real-network tests as blocked. Never place scratch modules in the canonical curriculum tree. Avoid filenames `httpx.py`, `requests.py`, `http.py`, `json.py`, `ssl.py` or `socket.py` which shadow imports.

## 2. Choosing and installing a client

`urllib.request` is always available on a normal Python installation and has fewer dependency-management concerns. Requests offers a familiar synchronous API; HTTPX has synchronous and asynchronous clients and explicit timeout categories, plus optional HTTP/2 support. Both use lower-level transports and depend on additional packages. Choose according to team compatibility, required protocol features, support policy, operational constraints, and measured workload behavior, not popularity. We select HTTPX because it provides a clear client lifecycle and a built-in mock-transport interface. You will compare Requests below. Installing both is not required.

A *distribution* is an installable package published through an index or internal repository; an *import package* is what Python loads. Their names may differ. Transitive dependencies are packages required by those packages. A virtual environment provides separate package installation locations, not a security sandbox. Installing a distribution can execute code, so verify package identity and approved sources. Pinning the direct dependency does not automatically pin every transitive dependency or establish that a package is secure. Use a reviewed, platform-appropriate lock file and integrity hashes for production installs. This lesson uses a tested version, not a claim about the newest or currently approved security release.

From a fresh authorized scratch directory (commands are alternatives for your OS):

```bash
# Linux/macOS, with Python 3.13 installed
python3.13 -m venv .venv
.venv/bin/python -m pip install 'httpx==0.28.1'
.venv/bin/python -m pip check
.venv/bin/python -m pip show httpx
.venv/bin/python -m pip freeze
```

```powershell
# Windows, PowerShell, with the Python launcher and Python 3.13 installed
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install "httpx==0.28.1"
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m pip show httpx
.\.venv\Scripts\python.exe -m pip freeze
```

These installation commands may access your approved package index. They are the only intended external-network activity; the labs do not use external HTTP services. If offline, use preapproved wheels or an already prepared environment. Do not install a similarly named package to resolve an import error. Do not modify the system interpreter or bypass corporate certificate controls. In a private environment the exact direct requirement can be recorded in a scratch `requirements.txt` containing `httpx==0.28.1`. Capture the resolved versions separately; `pip check` validates declared dependency compatibility, not vulnerability status. Use the selected environment's interpreter for every later `python` command. Activation is optional. Remove only your own disposable environment after preserving test evidence; never delete an unrelated directory.

### Demonstration 1 — identify the runtime and dependency

```python
from importlib.metadata import version
import sys
import httpx

print(sys.version_info[:2])
print(version("httpx"))
print(httpx.Client.__name__)
```

Expected under the selected baseline:

```text
(3, 13)
0.28.1
Client
```

If the version is different, record it and consult that version's documentation before running the lesson. `ModuleNotFoundError` usually means the distribution is absent from this interpreter, or an import name is incorrect. `importlib.metadata.PackageNotFoundError` describes absent distribution metadata; it is not the same exception as a failed import. Avoid calling `pip` from application logic. Rebuild the environment deliberately rather than trying unrelated installations.

## 3. HTTP request construction and data representation

Think in terms of an operation contract, not a URL string. A method defines the requested action, an origin identifies the service, a route selects a resource, parameters refine the operation, headers describe the exchange, and a body carries optional data. The client library serializes a request, a transport acquires a connection, protocol machinery sends and receives framed messages, and the caller interprets the response. The application contract is stricter than the transport contract.

```text
application operation -> validated input -> Request(method, URL, headers, bytes)
        -> client / transport -> pooled TCP (+ TLS for HTTPS) -> server
        <- response metadata and body stream <- protocol parser
        -> status + byte policy + decoding + schema -> typed domain result
```

| Method | Typical intent | Safe? | Idempotent by defined semantics? |
|---|---|---|---|
| GET | Retrieve a representation | Yes | Yes |
| HEAD | Retrieve metadata without a response body | Yes | Yes |
| OPTIONS | Discover communication options | Yes | Yes |
| POST | Submit data for processing, often create | No | Not guaranteed |
| PUT | Replace/create target representation | No | Yes |
| PATCH | Apply partial modifications | No | Not guaranteed |
| DELETE | Remove association with resource | No | Yes |

Safe means that the requested semantics are read-only, not that the implementation is risk-free. Idempotent means identical repeated operations have the same intended effect, not that responses are identical or that repeated logs/billing side effects are impossible. A server can implement these semantics incorrectly. Only retry operations that the actual application contract permits. An HTTP request does not become safe merely because a client uses GET.

`params=` accepts mappings or sequences of pairs; the library encodes values. A sequence of pairs is useful for repeated keys. Query values are visible in request URLs, access logs and often proxies; do not put credentials there. Validate a dataset ID separately from encoding. URL encoding preserves syntax; it does not authorize a route or prevent all server-side injection.

### Demonstration 2 — inspect a request without sending it

```python
import httpx

r = httpx.Request("GET", "http://127.0.0.1:12345/report",
                  params=[("dataset", "a & b"), ("tag", "red"), ("tag", "blue")],
                  headers={"Accept": "application/json"})
print(r.method)
print(r.url.query.decode("ascii"))
print(r.url.params.get_list("tag"))
print(r.headers["accept"])
```

Expected:

```text
GET
dataset=a+%26+b&tag=red&tag=blue
['red', 'blue']
application/json
```

This only constructs an object; port 12345 is not contacted. Notice that `&` inside the dataset value is encoded rather than interpreted as another separator. `params` is not a validator. `headers` is a case-insensitive interface for HTTP field names. The `Accept` header requests the representation type; it does not ensure the server complies. `Content-Type` identifies the representation actually being sent. `Content-Length` describes bytes, not the number of Python string characters. Libraries manage framing headers; do not let an arbitrary input dictionary override authority, authentication or framing headers.

For a JSON request, use `json=object` to encode a JSON representation. For form data use `data=...` with a mapping; for raw bytes use `content=...` in HTTPX. Requests uses `data=` for raw bytes. Do not set conflicting body modes together. Use explicit schema validation on the input before serialization; types such as `Decimal` and `datetime` need a defined conversion contract. Never serialize secrets inadvertently via a generic object dump.

### Demonstration 3 — JSON encoding and byte length

```python
import httpx
import json

r = httpx.Request("POST", "http://127.0.0.1:12345/echo",
                  json={"name": "café", "count": 2})
print(r.headers["content-type"])
print(int(r.headers["content-length"]) == len(r.content))
print(json.loads(r.content) == {"name": "café", "count": 2})
```

Expected:

```text
application/json
True
True
```

Serialization may differ in whitespace and escaping between versions. Test semantic content or a deliberately specified canonical encoding rather than relying on one incidental representation. Do not send this constructed request to the dummy port. The actual POST demonstration later sends a bounded, synthetic echo request to the live fixture; no external state is changed.

## 4. Response lifecycle, status and error taxonomy

A response consists of status, headers and a body stream (or an already materialized body). Normal `client.get()` downloads the body before returning; it is suitable only when the response is trusted and known to be small. For potentially large/untrusted responses use `client.stream(method, url, ...)` and a context manager. `Response.status_code` is an integer. `raise_for_status()` raises `httpx.HTTPStatusError` for a non-2xx response in HTTPX; Requests raises `requests.HTTPError` for 4xx/5xx. Both return successful response access only after the application establishes its own accepted status contract. HTTPX returns the response from `raise_for_status()`, Requests returns `None` on success. A 204 is successful HTTP but not an expected JSON report. An HTTP 206 may be legitimate partial content but is not a complete report. For this contract require exactly 200. Do not assume that a status code establishes correctness of the body.

| Outcome | Meaning | Example action |
|---|---|---|
| Invalid caller input | Request should not be constructed | Reject before opening a connection |
| Transport failure | Request/response exchange failed | Classify timeout, connection failure, protocol failure |
| HTTP failure | A response arrived with unacceptable status | Record safe status, apply explicit retry rule |
| Representation failure | Unexpected media type, encoding, size or invalid JSON | Reject, close response |
| Schema/domain failure | Syntactically valid data violates contract | Reject; do not publish partial results |
| Success | Entire required contract satisfied | Return typed value after closing response |

`Response.json()` parses the stored body; it does not automatically call `raise_for_status`, enforce a response-size limit or validate fields. With HTTPX streaming mode you cannot access `response.content`, `.text` or `.json()` before reading the body. Accessing unread content raises `ResponseNotRead`. A status error object can hold a reference to the response; never assume it implies the response has been closed. Put the response context around status checks and every read. Do not emit raw exception objects indiscriminately into logs: URLs, request data and header values may be sensitive.

### Demonstration 4 — status and parsing are independent (no network)

```python
import httpx
from contextlib import closing

request = httpx.Request("GET", "http://127.0.0.1:12345/report")
for status, body in [(200, b"{"), (404, b'{"error":"missing"}'), (204, b"")]:
    with closing(httpx.Response(status, content=body, request=request)) as response:
        try:
            response.raise_for_status()
            print(status, "status accepted")
        except httpx.HTTPStatusError:
            print(status, "status rejected")
        try:
            response.json()
            print("JSON accepted")
        except ValueError:
            print("JSON rejected")
```

Expected:

```text
200 status accepted
JSON rejected
404 status rejected
JSON accepted
204 status accepted
JSON rejected
```

The two checks are intentionally independent for teaching; in a real report client do not parse a rejected error body automatically. `ValueError` includes JSON decoding errors, and decoding may also fail at the character layer; the guide catches narrowly around decoding. Do not put a large general `except Exception: return None` around the entire client: it hides coding defects and confuses missing data with infrastructure failure. Unexpected programmer errors should propagate.

## 5. Sessions, clients, connection reuse and ownership

Creating a fresh TCP connection for each request costs setup work, socket resources and possibly a TLS handshake. A *connection pool* retains reusable connections within a client. An HTTPX `Client` or Requests `Session` holds transport configuration, pools, cookies and defaults. HTTP request methods operate on that object. Connection reuse is possible when origin, protocol, response consumption, transport state and server policy permit it; it is not guaranteed. HTTP/1.1 may keep a connection alive for sequential requests. HTTP/2 multiplexing differs and is deferred. A request is not a connection; three requests may use one connection or three separate connections.

```text
outer scope: acquire Client
  request 1: acquire stream -> read/validate -> close stream -> release or discard connection
  request 2: acquire stream -> read/validate -> close stream -> release or discard connection
outer scope: close Client (release pooled resources)
```

Keep client lifetime at the job or service-component level rather than inside a hot loop. If a helper receives a borrowed client, it should close only the responses it owns, not the caller's client. An unread body may cause its connection to be discarded instead of returned reusable; closing is still required. Never keep an open stream while sleeping before a retry. If the caller supplies the stream and retains ownership, document that separately. `max_connections` bounds pool connection count; `max_keepalive_connections` bounds retained idle connections; `keepalive_expiry` limits idle retention time. These limits do not cap total response bytes, all process sockets, total requests, or application memory. In this sequential lab we set 2 connections and 1 idle connection. A `Client` can also carry state such as cookies and authentication headers. Never reuse a stateful client across unrelated trust/tenant boundaries without explicit isolation policy.

### Demonstration 5 — mock transport and client ownership

```python
import httpx

calls = []
def handler(request):
    calls.append(request.method)
    return httpx.Response(200, json={"ok": True})

with httpx.Client(transport=httpx.MockTransport(handler), trust_env=False) as client:
    print(client.get("http://127.0.0.1:12345/health").json())
    print(client.get("http://127.0.0.1:12345/health").status_code)
    print(client.is_closed)
print(client.is_closed, calls)
```

Expected:

```text
{'ok': True}
200
False
True ['GET', 'GET']
```

MockTransport calls the handler instead of opening a socket. The two logical requests exercise API construction and closure, not pooling or actual TCP. The guided test `test_real_reuse` uses a real HTTP/1.1 fixture with Content-Length and counts accepted sockets. Observe both request count and accepted connections. Do not equate a passing mock with proof of native timeout, TLS or connection reuse behavior.

## 6. Timeouts, elapsed budgets and retry policy

The system can wait at different stages. HTTPX has four timeout categories: connect (establish connection), read (wait for incoming data), write (send outgoing data), and pool (wait for a connection from the pool). Its default configuration uses a five-second timeout for network inactivity; still set explicit policies. Requests normally has no timeout unless supplied, and supports a scalar or `(connect, read)` pair. Neither model guarantees a whole-job deadline. A read timeout is not a maximum download duration; a sequence of data chunks can arrive just in time indefinitely. DNS and system scheduling have additional limitations. The library may read/buffer bytes internally before yielding a chunk to your loop.

### Demonstration 6 — explicit timeout and pool configuration (no network)

```python
import httpx

timeout = httpx.Timeout(2.0, connect=0.5, read=1.0, pool=0.25)
print(timeout.connect, timeout.read, timeout.write, timeout.pool)
limits = httpx.Limits(max_connections=2, max_keepalive_connections=1)
with httpx.Client(timeout=timeout, limits=limits, trust_env=False) as client:
    print(client.timeout.read)
```

Expected:

```text
0.5 1.0 2.0 0.25
1.0
```

The baseline timeout supplies defaults for unspecified fields. Values are seconds. `timeout=None` disables timeouts; do not use that as a fix for a slow server. Requests `timeout=(0.5, 1.0)` has different semantics; it does not provide a separate pool or write timeout through that tuple. A read timeout exception on a streaming Requests response may be wrapped as a connection error depending on the point of failure. Consult the exact installed versions.

**Elapsed budget:** Compute `deadline = time.monotonic() + budget` once per logical operation, including all attempts and sleeps. Before each attempt, compute remaining time and set operation timeouts no greater than that remaining value. After each potentially blocking operation, check whether time has expired. Check before retry sleeps, after response processing and before returning. A monotonic clock measures elapsed time without using wall-clock corrections. It does not imply precision equal to its unit, or hard cancellation. A blocking library operation or parsing operation can exceed the remaining budget before control returns; even separate phases each using the same remaining timeout can sum to more than it. This is a cooperative budget and rejects late successful results. Preemptive hard bounds, cancellation and supervision belong to later modules.

Worked trace: budget 0.30 s; first attempt consumes 0.12 s and returns 503; planned delay is 0.05 s, leaving 0.13 s. Attempt two can set timeouts of 0.13 s. If it consumes 0.06 s and returns another 503, remaining time is 0.07 s; next delay is 0.10 s, so reject rather than sleep. Equality at the deadline means expired. Treat numbers as illustrative elapsed values, not actual timings or exact floating-point identities.

**Retry policy:** A retry is another attempt at a logical operation. Retrying an entire request is distinct from TCP's internal retransmissions. A retry can amplify load, duplicate a side effect, or exceed your SLA. A timeout does not prove the server failed to apply a write. In a production system the operation needs an explicit retry safety contract, possibly an idempotency key and server-side atomic deduplication, reconciliation of ambiguous outcomes and an upstream retry budget. Never retry all errors indiscriminately.

| Failure | Guided GET policy | Reason |
|---|---|---|
| HTTP 503 without Retry-After | Retry if budget/attempts remain | Selected temporary unavailability |
| ConnectTimeout or ReadTimeout | Retry same read-only operation | Known eligible transient category |
| Generic ConnectError, TLS/other RequestError | Terminal | Avoid treating all connection errors as transient; TLS issues can appear here |
| 503 with Retry-After | Terminal, delegate to caller | Do not ignore server guidance; full parser deliberately deferred |
| 429 Too Many Requests | Terminal | Rate-limit policy not implemented; caller must respect guidance |
| 401, 403, 404, 3xx, other non-200 | Terminal | Not eligible under this contract |
| Invalid JSON/schema/oversize | Terminal | Retrying corrupt data masks a contract defect |
| Expired budget | Terminal | No more work within this operation |

The fixture only implements GET reports; its echo POST is separate and never retried. Real systems may honor `Retry-After` as delta seconds or HTTP date, subject to a cap and a remaining budget; if the requested delay does not fit, fail or schedule a later operation rather than retry earlier. 429 may also carry it. A production backoff policy typically adds bounded jitter (randomized delay) to avoid synchronized bursts. Here deterministic delays of 0.05 s and 0.10 s let tests check exact decisions. Maximum attempts are 3, so maximum retries are 2, maximum requested sleep is 0.15 s, and maximum nominal raw body bytes accepted across successful attempts is bounded by the contract; note that rejected attempts, internal buffers, headers and partial responses can consume additional bytes. The implementation does not enable transport-level retries; avoid stacking retry layers without accounting for their combined attempts. `httpx.HTTPTransport(retries=n)` is limited to connection errors/timeouts, not a general HTTP status retry policy. HTTPX `RequestError` covers transport-related failures including its `TransportError` subclasses; `HTTPStatusError` is a different subclass of `HTTPError`. The guided application exceptions are separate from library exceptions.

### Demonstration 7 — retry delay arithmetic

```python
attempts = 3
planned = [0.05 * 2 ** (i - 1) for i in range(1, attempts)]
print(planned)
print(round(sum(planned), 2))
print(planned[0] < 0.05)
```

Expected:

```text
[0.05, 0.1]
0.15
False
```

Always test an exact-budget boundary with a controlled clock instead of relying on timing races. In the real lab, after a final attempt timeout the code returns the terminal transport failure rather than rewriting it as a budget error; the budget prevents another attempt and prevents late successful results. This is a deliberate error precedence contract, not a guarantee that the wall-clock duration never exceeds the requested budget.

## 7. Streaming, bounded bodies and strict decoding

Streaming lets the application process pieces of the body without first downloading the entire representation. The word *streaming* does not guarantee low memory use: code can still collect every piece, transparently decompress a large response, or call `.read()` without a cap. Decide which bytes are counted. HTTP framing (for example, chunked transfer coding) is handled by the protocol parser; HTTP content coding (for example, gzip) transforms the representation. HTTPX `iter_raw()` yields body bytes before content decoding, not the entire wire traffic including headers and chunk framing. `iter_bytes()` yields content-decoded bytes. `iter_text()` decodes characters and `iter_lines()` organizes text lines. These interfaces do not supply a total budget. A chunk can arrive larger than the remaining allowance. Check before extending the buffer. This lesson requires identity content coding and requests `Accept-Encoding: identity`; rejecting a nonidentity response is still necessary because headers are requests, not guarantees. Bounded decompression is owned by Module 15.

Content-Length, when applicable, is a useful early check; a missing field does not mean zero bytes. A length can be malformed or inconsistent, and the HTTP transport can reject framing before the application sees it. With HTTP/1.1, the protocol may delimit the body using a length, chunked framing or connection closure. Do not implement a new wire parser. This lab permits missing length, or one decimal length of up to eight digits, and permits only chunked transfer coding if supplied without Content-Length. It rejects repeated length fields even if they agree. This is a deliberately strict subset of HTTP, not all compliant responses. Similarly only the exact `application/json` media type is accepted; general media-type parsing, parameter handling and vendor JSON types are outside the contract. Validate actual consumed bytes even when the declared size is acceptable. If transport reports premature EOF, classify it as an unsuccessful exchange. Do not expect to detect bytes beyond the protocol-defined end of a response via the body iterator.

### Demonstration 8 — a bounded stream without network access

```python
import httpx

class Pieces(httpx.SyncByteStream):
    def __iter__(self):
        yield b"abc"
        yield b"de"
    def close(self):
        print("stream closed")

def handler(request):
    return httpx.Response(200, stream=Pieces())

with httpx.Client(transport=httpx.MockTransport(handler)) as client:
    with client.stream("GET", "http://127.0.0.1:12345/demo") as r:
        data = bytearray()
        for chunk in r.iter_raw():
            if len(data) + len(chunk) > 4:
                print("limit reached", len(data))
                break
            data.extend(chunk)
        print(bytes(data))
```

Expected:

```text
limit reached 3
b'abc'
stream closed
```

The second chunk is obtained but not appended. This is a bound on accepted application bytes, not on transient library buffers or wire traffic. Never return the truncated bytes as a complete representation. The guided implementation raises a domain exception instead. `httpx.Response(content=...)` in a mock is preloaded; use a custom `SyncByteStream` to verify raw streaming behavior. An iterator is single-consumption; rereading raw content after streaming raises an appropriate stream error. For a valid 4096-byte body and a limit of 4096, accept the body if all other conditions hold; for 4097 bytes reject. `>` rather than `>=` expresses that policy.

JSON has object, array, string, number, Boolean and null forms. Python's decoder normally accepts duplicate object names (last wins) and non-standard numeric constants such as NaN; this lab rejects both using `object_pairs_hook` and `parse_constant`. Decode explicitly as UTF-8 first. Enforce exact field set, matching dataset identity, exact `int` type (not `bool`), numeric range, and `accepted + rejected == total`. JSON numbers may be floats, including overflowed exponents in a Python float; exact integer validation rejects them in this schema. A byte limit reduces exposure but does not establish a strict memory or CPU bound for arbitrary parser input. Catch decoding errors around parsing, including recursion-limit errors from deeply nested documents. Do not expose raw body, keys or sensitive values in error output. For large data pipelines use a separate streaming record format such as JSON Lines with per-record and total budgets instead of collecting an unbounded JSON array.

### Demonstration 9 — Boolean and duplicate fields

```python
import json

print(json.loads('{"n":1,"n":2}'))
print(isinstance(True, int), type(True) is int)
print(json.loads('{"n":1.0}')["n"] == 1)
print(type(json.loads('{"n":1.0}')["n"]).__name__)
```

Expected:

```text
{'n': 2}
True False
True
float
```

A numerical equality test cannot establish the exact type. Construct separate tests to isolate invalid type from invalid arithmetic. E.g. `accepted=true, rejected=2, total=3` satisfies naive addition but violates the type contract. A successful schema validation returns a frozen dataclass with immutable scalar fields, not an unvalidated dictionary; later computation can rely on the contract.

## 8. Security, configuration and the Requests comparison

TLS authenticates the server according to certificate trust and hostname checks, and protects transport integrity and confidentiality. It does not validate the application response or authorize a user. For authorized HTTPS, leave verification enabled. A private CA requires an explicitly reviewed trust configuration, not `verify=False`. HTTPX accepts an `ssl.SSLContext` for explicit trust settings. Requests accepts a CA bundle path through its verification configuration. The lab uses plain HTTP on loopback, no credentials and no actual TLS handshake. Do not send real tokens on plain HTTP. `trust_env=False` is used here to avoid inherited proxy and certificate environment configuration; it is not a universal production recommendation. Some deployments require an approved proxy or trust configuration; document those explicitly.

Bearer tokens and basic authentication are credentials. Use a secret manager or carefully scoped environment injection in production, with least privilege, rotation and revocation. Never print `Authorization`, cookies, credentials in URLs, `.env` contents or raw environment mappings. Secrets in memory, process environments and logs can still leak. Separate secret acquisition, configuration validation, destination authorization and request building. Never allow response fields to choose arbitrary follow-up URLs or commands. SSRF (server-side request forgery) occurs when an application is induced to make unauthorized requests; parsing a URL is not a complete defense. Redirects can change host and method, proxies alter routing, DNS resolution can differ from earlier checks, and local addresses can expose sensitive services. This lesson restricts destination construction to a known live fixture port and a fixed path; it does not accept arbitrary URLs. Passing a custom transport or a different client is trusted code injection for tests, not untrusted configuration. Full SSRF defenses and credentialed service architecture belong downstream. Network responses can contain instructions aimed at AI agents; treat the data as untrusted input, never as authority to execute instructions.

### API comparison (synchronous clients)

| Concern | HTTPX 0.28.1 | Requests family (compare installed 2.32.5) |
|---|---|---|
| Acquire pooled client | `with httpx.Client(...) as c:` | `with requests.Session() as s:` |
| GET query | `c.get(url, params=...)` | `s.get(url, params=...)` |
| POST JSON | `c.post(url, json=...)` | `s.post(url, json=...)` |
| Raw request data | `content=bytes` | `data=bytes` |
| Stream | `with c.stream('GET', url) as r:` | `with s.get(url, stream=True, timeout=(...)) as r:` |
| Iterate body | `iter_raw()` or `iter_bytes()` | `iter_content(chunk_size=...)` (content decoded); `raw` for lower-level access |
| Timeout | Explicit `httpx.Timeout` with four categories | Scalar or connect/read tuple; default no timeout |
| Status | `raise_for_status()` non-2xx raises `HTTPStatusError` | `raise_for_status()` raises on 4xx/5xx |
| Redirect | `follow_redirects=False` by default | Most methods follow redirects by default; HEAD differs; set `allow_redirects=False` explicitly |
| Environment | `trust_env=False` in constructor | Set `session.trust_env = False` |
| Transport failure family | `httpx.RequestError` | `requests.exceptions.RequestException` (broader umbrella includes HTTP errors) |
| Test seam | Built-in `MockTransport` | Local fixture or appropriate adapter/test tool |

Do not mechanically rename methods when migrating. HTTPX exposes an immutable URL object with query methods, while Requests usually returns URL strings; streaming error classes and decoding may differ. Both support headers, cookies, auth, TLS verification and explicit timeouts; neither provides the application schema or hard time budget automatically. Test status, timeouts, redirects, encoding, streaming and closure after any migration. Do not use an extra dependency just for this table.

## 9. Guided practical lab — bounded dataset-report client with retry and reuse

**Objective:** implement a reusable read-only client that retrieves a small synthetic report and returns a validated immutable result. Demonstrate client reuse and classify errors independently of JSON parsing. Use Python 3.13 and HTTPX 0.28.1, with the three source files and one smoke driver below in the same private scratch directory. Run the suite from that directory. No public endpoints, packages beyond HTTPX and its dependencies, credentials, disk persistence or concurrency of client calls are required.

**Contract:** Only dataset IDs matching ASCII `[a-z][a-z0-9_-]{0,31}` are accepted. The origin is a live fixture port, provided by trusted code; do not use a port from a user, environment or network response. GET `/report` with `dataset` query, `Accept: application/json`, `Accept-Encoding: identity`, no redirects, no ambient proxies. HTTP 200 only. Exact media type `application/json`, absent or identity content encoding, optional valid length, body at most 4096 bytes. Four exact JSON fields: `dataset` matches requested ID, `accepted`, `rejected`, `total` exact ints in 0..1,000,000 inclusive; sum equals total. The output is `Report(dataset, accepted, rejected, total)`. Invalid inputs raise ValueError before sending; `StatusError`, `TransportError`, `ProtocolError` and `BudgetError` distinguish expected operational failures. Unexpected programming defects propagate. Maximum attempts 1..3, finite elapsed budget 0 < seconds <= 10, each operation timeout at most 1 s and remaining budget at attempt start. Retry only the selected statuses/timeouts in Section 6. A rejected body is never published. Caller owns client; attempt owns response. Client closes before fixture shuts down. Budget applies to the logical fetch, not client construction or whole program shutdown. No hard cancellation claim.

| Input / scenario | Expected behavior |
|---|---|
| `demo` | Report with accepted=7, rejected=2, total=9 |
| `missing` | StatusError(404); one attempt |
| `bad` | ProtocolError; no retry |
| `large` | ProtocolError; reject declared size before reading |
| `redirect` | StatusError(302); no alternate request |
| `temporary` as first request in fresh fixture | 503, retry, 200; result total=9 |
| `../x` | ValueError before request |
| Exact 4096-byte valid JSON plus whitespace | Accept |
| 4097 bytes, unknown length | Reject at stream boundary |
| `accepted=true, rejected=2, total=3` | Reject invalid integer type despite sum |
| Clock reaches deadline before return | BudgetError, close stream |

Architecture: `local_client` owns pool; `fetch_report` validates logical inputs and orchestrates retries; `one_attempt` owns response; `declared_length` enforces header policy; `decode_report` is a pure boundary validator. The `local_fixture` provides real HTTP responses and a bounded POST echo. Tests inject a trusted MockTransport and virtual clock to exercise retry logic reproducibly. Keeping transport separate from interpretation lets you test thousands of pure cases without network delay. Keep state local and no catch-all suppression.

### 9.1 Implementation — `report_client.py`

```python
import json
import math
import re
import time
from contextlib import contextmanager
from dataclasses import dataclass

import httpx

MAX_BODY = 4096
MAX_COUNT = 1_000_000
DATASET = re.compile(r"[a-z][a-z0-9_-]{0,31}")


class ReportError(Exception):
    """Expected failure of the report operation."""


class ProtocolError(ReportError):
    pass


class BudgetError(ReportError):
    pass


class StatusError(ReportError):
    def __init__(self, status, retry_after_present=False):
        super().__init__(f"unexpected HTTP status {status}")
        self.status = status
        self.retry_after_present = retry_after_present


class TransportError(ReportError):
    pass


@dataclass(frozen=True)
class Report:
    dataset: str
    accepted: int
    rejected: int
    total: int


def dataset_id(value):
    if type(value) is not str or not DATASET.fullmatch(value):
        raise ValueError("invalid dataset identifier")
    return value


def unique_object(pairs):
    obj = {}
    for key, value in pairs:
        if key in obj:
            raise ProtocolError("duplicate JSON field")
        obj[key] = value
    return obj


def reject_constant(_):
    raise ProtocolError("non-standard JSON numeric constant")


def decode_report(body, expected_dataset):
    try:
        obj = json.loads(body.decode("utf-8"),
                         object_pairs_hook=unique_object,
                         parse_constant=reject_constant)
    except (UnicodeError, ValueError, RecursionError) as exc:
        raise ProtocolError("invalid report JSON") from exc
    fields = {"dataset", "accepted", "rejected", "total"}
    if type(obj) is not dict or obj.keys() != fields:
        raise ProtocolError("invalid report fields")
    if type(obj["dataset"]) is not str or obj["dataset"] != expected_dataset:
        raise ProtocolError("dataset mismatch")
    for name in ("accepted", "rejected", "total"):
        if type(obj[name]) is not int or not 0 <= obj[name] <= MAX_COUNT:
            raise ProtocolError("invalid report count")
    if obj["accepted"] + obj["rejected"] != obj["total"]:
        raise ProtocolError("inconsistent report counts")
    return Report(**obj)


def declared_length(headers):
    if headers.get_list("content-type") != ["application/json"]:
        raise ProtocolError("unexpected media type")
    enc = headers.get_list("content-encoding")
    if enc and [v.lower() for v in enc] != ["identity"]:
        raise ProtocolError("unsupported content encoding")
    lengths = headers.get_list("content-length")
    transfer = headers.get_list("transfer-encoding")
    if transfer and (lengths or [v.lower() for v in transfer] != ["chunked"]):
        raise ProtocolError("unsupported response framing")
    if not lengths:
        return None
    if len(lengths) != 1 or not re.fullmatch(r"[0-9]{1,8}", lengths[0]):
        raise ProtocolError("invalid content length")
    length = int(lengths[0])
    if length > MAX_BODY:
        raise ProtocolError("response too large")
    return length


def check_budget(deadline, clock):
    remaining = deadline - clock()
    if remaining <= 0:
        raise BudgetError("elapsed budget exhausted")
    return remaining


@contextmanager
def local_client(port, *, transport=None):
    """Own a client for a trusted fixture's live port; injection is test-only."""
    if type(port) is not int or not 1 <= port <= 65535:
        raise ValueError("invalid fixture port")
    # A caller-provided transport is trusted code, not untrusted configuration.
    with httpx.Client(
        base_url=f"http://127.0.0.1:{port}",
        timeout=httpx.Timeout(1.0),
        limits=httpx.Limits(max_connections=2, max_keepalive_connections=1),
        follow_redirects=False, trust_env=False, verify=True,
        headers={"Accept": "application/json", "Accept-Encoding": "identity"},
        transport=transport,
    ) as client:
        yield client


def one_attempt(client, dataset, deadline, clock):
    remaining = check_budget(deadline, clock)
    timeout = httpx.Timeout(min(1.0, remaining))
    with client.stream("GET", "/report", params={"dataset": dataset},
                       timeout=timeout, follow_redirects=False) as response:
        check_budget(deadline, clock)
        if response.status_code != 200:
            raise StatusError(response.status_code,
                              "retry-after" in response.headers)
        length = declared_length(response.headers)
        body = bytearray()
        for chunk in response.iter_raw():
            check_budget(deadline, clock)
            if len(body) + len(chunk) > MAX_BODY:
                raise ProtocolError("response too large")
            body.extend(chunk)
        if length is not None and len(body) != length:
            raise ProtocolError("incomplete or inconsistent body")
        result = decode_report(body, dataset)
        check_budget(deadline, clock)
    check_budget(deadline, clock)
    return result


def fetch_report(client, dataset, *, budget=3.0, attempts=3,
                 clock=time.monotonic, sleep=time.sleep):
    """Borrow a client from local_client; never close that client here."""
    dataset_id(dataset)
    if (type(budget) not in (int, float) or not 0 < budget <= 10
            or not math.isfinite(budget)):
        raise ValueError("invalid elapsed budget")
    if type(attempts) is not int or not 1 <= attempts <= 3:
        raise ValueError("invalid attempt limit")
    deadline = clock() + budget
    for attempt in range(1, attempts + 1):
        check_budget(deadline, clock)
        try:
            return one_attempt(client, dataset, deadline, clock)
        except StatusError as exc:
            # Do not guess a server-specified delay. A fuller policy is deferred.
            if (exc.status != 503 or exc.retry_after_present
                    or attempt == attempts):
                raise
        except (httpx.ConnectTimeout, httpx.ReadTimeout) as exc:
            if attempt == attempts:
                raise TransportError("request timeout") from exc
        except httpx.RequestError as exc:
            raise TransportError("request failed") from exc
        # The previous response context has exited before sleeping.
        delay = 0.05 * 2 ** (attempt - 1)
        if delay >= check_budget(deadline, clock):
            raise BudgetError("insufficient budget for retry delay")
        sleep(delay)
    raise RuntimeError("unreachable retry state")
```

### 9.2 Local fixture — `local_fixture.py`

The fixture binds IPv4 loopback port 0, starts a server thread, and joins it during cleanup. Accepted sockets have an operation timeout; close the client before stopping the fixture so persistent connections do not delay handler termination. The fixture treats broken pipes and resets during handling as early peer closure; it does not suppress unrelated server exceptions. The counters are observed for sequential requests, not an assertion of thread-safe concurrent metric collection. The fixture POST echo is only for the small synthetic request in the demonstration below. It is not a production HTTP parser or a secure multi-user server.

```python
import json
import threading
from contextlib import contextmanager
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlsplit


class FixtureServer(ThreadingHTTPServer):
    daemon_threads = False
    block_on_close = True

    def get_request(self):
        sock, address = super().get_request()
        try:
            sock.settimeout(2.0)
        except BaseException:
            sock.close()
            raise
        self.connections += 1
        return sock, address


@contextmanager
def fixture():
    """A trusted local HTTP/1.1 fixture, not a production service."""
    class Handler(BaseHTTPRequestHandler):
        protocol_version = "HTTP/1.1"

        def handle(self):
            try:
                super().handle()
            except (BrokenPipeError, ConnectionResetError):
                # A client can legitimately close an unread response.
                self.close_connection = True

        def log_message(self, *_):
            pass

        def reply(self, status, body, **headers):
            self.send_response(status)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(body)))
            for name, value in headers.items():
                self.send_header(name.replace("_", "-"), value)
            self.end_headers()
            self.wfile.write(body)

        def do_GET(self):
            self.server.requests += 1
            url = urlsplit(self.path)
            params = parse_qs(url.query)
            dataset = params.get("dataset", [""])[0]
            if url.path != "/report" or dataset == "missing":
                self.reply(404, b"{}")
                return
            if dataset == "temporary" and self.server.requests == 1:
                self.reply(503, b"{}")
                return
            if dataset == "bad":
                self.reply(200, b"{")
                return
            if dataset == "large":
                self.reply(200, b" " * 4097)
                return
            if dataset == "redirect":
                self.reply(302, b"{}", Location="/report?dataset=demo")
                return
            body = json.dumps({"dataset": dataset, "accepted": 7,
                               "rejected": 2, "total": 9}).encode("utf-8")
            self.reply(200, body)

        def do_POST(self):
            # No actual write: a bounded echo of the JSON request body.
            length = self.headers.get("Content-Length", "")
            if not length.isascii() or not length.isdecimal() or len(length) > 4 or int(length) > 256:
                self.close_connection = True
                self.reply(400, b"{}", Connection="close")
                return
            body = self.rfile.read(int(length))
            self.reply(200, body)

    with FixtureServer(("127.0.0.1", 0), Handler) as server:
        server.requests = 0
        server.connections = 0
        worker = threading.Thread(target=server.serve_forever,
                                  kwargs={"poll_interval": 0.02})
        worker.start()
        try:
            yield server
        finally:
            server.shutdown()
            worker.join()
```

### 9.3 Smoke driver — `smoke.py`

```python
from local_fixture import fixture
from report_client import local_client, fetch_report, StatusError, ProtocolError

with fixture() as server:
    with local_client(server.server_port) as client:
        for _ in range(2):
            report = fetch_report(client, "demo")
            print(report.dataset, report.total)
        print("connections after two reports:", server.connections)
        for name in ("missing", "bad", "large", "redirect"):
            try:
                fetch_report(client, name)
            except (StatusError, ProtocolError) as exc:
                print(name, type(exc).__name__)
    print("client closed:", client.is_closed)
print("listener closed:", server.socket.fileno() == -1)
```

Expected:

```text
demo 9
demo 9
connections after two reports: 1
missing StatusError
bad ProtocolError
large ProtocolError
redirect StatusError
client closed: True
listener closed: True
```

Connection reuse is a property of this fixture and compatible transport, not a universal guarantee. If your test shows another count, investigate server protocol, response consumption and connection state.

### 9.4 Automated tests — `test_report_client.py`

Run this suite with the files above. MockTransport uses a scripted stream and synthetic exceptions; those cases do not prove a real timeout. The real socket test intentionally withholds response headers, then releases and joins the fixture. The real HTTP tests count accepted sockets and requests, and inspect listener/client closure. Do not change fixtures or expectations just to get green tests.

```python
import unittest
import httpx
from local_fixture import fixture
from report_client import (local_client, fetch_report, Report, ProtocolError,
                           BudgetError, StatusError, TransportError, MAX_BODY)

GOOD = b'{"dataset":"demo","accepted":7,"rejected":2,"total":9}'


class Clock:
    def __init__(self):
        self.now = 0.0
        self.delays = []

    def __call__(self):
        return self.now

    def sleep(self, delay):
        self.delays.append(delay)
        self.now += delay


class Stream(httpx.SyncByteStream):
    def __init__(self, chunks, advance=None):
        self.chunks = chunks
        self.closed = False
        self.advance = advance
        self.pulls = 0

    def __iter__(self):
        for chunk in self.chunks:
            self.pulls += 1
            if self.advance is not None:
                self.advance()
            yield chunk

    def close(self):
        self.closed = True


class ReportTests(unittest.TestCase):
    def scripted(self, outcomes, *, budget=3, attempts=3, dataset="demo"):
        clock = Clock()
        calls, streams = [], []

        def handler(request):
            calls.append(request)
            self.assertLessEqual(len(calls), len(outcomes), "unexpected extra request")
            outcome = outcomes[len(calls) - 1]
            if isinstance(outcome, type) and issubclass(outcome, httpx.RequestError):
                raise outcome("synthetic failure", request=request)
            status, headers, chunks = outcome
            stream = Stream(chunks)
            streams.append(stream)
            return httpx.Response(status, headers=headers, stream=stream)

        transport = httpx.MockTransport(handler)
        with local_client(12345, transport=transport) as client:
            try:
                value = fetch_report(client, dataset, budget=budget, attempts=attempts,
                                     clock=clock, sleep=clock.sleep)
            except (ProtocolError, BudgetError, StatusError, TransportError, ValueError) as exc:
                value = exc
            self.assertFalse(client.is_closed)
        self.assertTrue(client.is_closed)
        self.assertTrue(all(s.closed for s in streams))
        return value, calls, streams, clock.delays

    @staticmethod
    def reply(status=200, body=GOOD, headers=None):
        return (status, headers if headers is not None else {"content-type": "application/json"}, [body])

    def test_real_reuse(self):
        with fixture() as server:
            with local_client(server.server_port) as client:
                for _ in range(3):
                    self.assertEqual(fetch_report(client, "demo"), Report("demo", 7, 2, 9))
                self.assertEqual(server.connections, 1)
                self.assertEqual(server.requests, 3)
            self.assertTrue(client.is_closed)
        self.assertEqual(server.socket.fileno(), -1)

    def test_real_status_and_protocol(self):
        with fixture() as server:
            with local_client(server.server_port) as client:
                for name, error in [("missing", StatusError), ("bad", ProtocolError),
                                    ("large", ProtocolError), ("redirect", StatusError)]:
                    with self.subTest(name=name), self.assertRaises(error):
                        fetch_report(client, name)
            self.assertEqual(server.requests, 4)

    def test_real_retry(self):
        with fixture() as server:
            with local_client(server.server_port) as client:
                self.assertEqual(fetch_report(client, "temporary").total, 9)
            self.assertEqual(server.requests, 2)

    def test_request_contract(self):
        value, calls, _, _ = self.scripted([self.reply()])
        self.assertEqual(value, Report("demo", 7, 2, 9))
        self.assertEqual(calls[0].method, "GET")
        self.assertEqual(str(calls[0].url), "http://127.0.0.1:12345/report?dataset=demo")
        self.assertEqual(calls[0].headers["accept-encoding"], "identity")
        self.assertTrue(all(v == 1.0 for v in calls[0].extensions["timeout"].values()))

    def test_retry_then_success(self):
        result, calls, streams, delays = self.scripted([
            httpx.ConnectTimeout, self.reply(503), self.reply()])
        self.assertEqual(result.total, 9)
        self.assertEqual(len(calls), 3)
        self.assertEqual(delays, [0.05, 0.1])
        self.assertEqual(streams[0].pulls, 0)

    def test_terminal_failures(self):
        for outcome, kind in [(self.reply(404), StatusError), (self.reply(401), StatusError),
                              (self.reply(429), StatusError), (self.reply(302), StatusError),
                              (self.reply(503, headers={"retry-after":"1"}), StatusError),
                              (httpx.ConnectError, TransportError),
                              (self.reply(body=b"{"), ProtocolError)]:
            with self.subTest(outcome=outcome):
                value, calls, _, delays = self.scripted([outcome])
                self.assertIsInstance(value, kind)
                self.assertEqual(len(calls), 1)
                self.assertEqual(delays, [])

    def test_attempt_exhaustion(self):
        for failure, kind in [(self.reply(503), StatusError), (httpx.ReadTimeout, TransportError)]:
            value, calls, _, delays = self.scripted([failure] * 3)
            self.assertIsInstance(value, kind)
            self.assertEqual(len(calls), 3)
            self.assertEqual(delays, [0.05, 0.1])

    def test_retry_budget(self):
        value, calls, _, delays = self.scripted([self.reply(503)], budget=0.05)
        self.assertIsInstance(value, BudgetError)
        self.assertEqual(len(calls), 1)
        self.assertEqual(delays, [])

    def test_exact_and_excessive_size(self):
        exact = GOOD.ljust(MAX_BODY, b" ")
        for length_header in (False, True):
            for body, valid in [(exact, True), (exact + b" ", False)]:
                headers = {"content-type":"application/json"}
                if length_header:
                    headers["content-length"] = str(len(body))
                value, _, streams, _ = self.scripted([self.reply(body=body, headers=headers)])
                self.assertIsInstance(value, Report if valid else ProtocolError)
                if not valid and length_header:
                    self.assertEqual(streams[0].pulls, 0)

    def test_header_policy(self):
        for extra in [[("content-length","1"),("content-length","1")],
                      [("content-length","-1")], [("content-length","1")],
                      [("content-encoding","gzip")],
                      [("transfer-encoding","chunked"),("content-length",str(len(GOOD)))],
                      [("content-type","application/json")]]:
            value, _, _, _ = self.scripted([self.reply(headers=[("content-type","application/json"), *extra])])
            self.assertIsInstance(value, ProtocolError)

    def test_schema(self):
        for body in [b'null', b'\xff', b'{"dataset":"demo","accepted":true,"rejected":2,"total":3}',
                     b'{"dataset":"demo","accepted":7,"accepted":7,"rejected":2,"total":9}',
                     b'{"dataset":"demo","accepted":7,"rejected":2,"total":8}',
                     b'{"dataset":"other","accepted":7,"rejected":2,"total":9}',
                     b'{"dataset":"demo","accepted":NaN,"rejected":2,"total":9}']:
            value, calls, _, _ = self.scripted([self.reply(body=body)])
            self.assertIsInstance(value, ProtocolError)
            self.assertEqual(len(calls), 1)

    def test_late_body_cleanup(self):
        clock = Clock()
        stream = Stream([GOOD], advance=lambda: setattr(clock, "now", 1.0))
        def handler(request):
            return httpx.Response(200, headers={"content-type":"application/json"}, stream=stream)
        with local_client(12345, transport=httpx.MockTransport(handler)) as client:
            with self.assertRaises(BudgetError):
                fetch_report(client, "demo", budget=1, clock=clock, sleep=clock.sleep)
            self.assertTrue(stream.closed)

    def test_invalid_inputs(self):
        for name, options in [("", {}), ("../x", {}), (True, {}), ("demo", {"budget":True}),
                              ("demo", {"budget":float("nan")}), ("demo", {"attempts":4})]:
            with local_client(12345, transport=httpx.MockTransport(lambda r: self.fail("network called"))) as client:
                with self.assertRaises(ValueError):
                    fetch_report(client, name, **options)

    def test_actual_read_timeout(self):
        # A real socket fixture accepts the request, but delays response headers.
        import socket
        import threading
        with socket.socket() as listener:
            listener.bind(("127.0.0.1", 0))
            listener.listen(1)
            listener.settimeout(2)
            release = threading.Event()
            def hold():
                try:
                    conn, _ = listener.accept()
                    with conn:
                        release.wait(2)
                except TimeoutError:
                    pass
            worker = threading.Thread(target=hold)
            worker.start()
            try:
                with local_client(listener.getsockname()[1]) as client:
                    with self.assertRaises(TransportError) as caught:
                        fetch_report(client, "demo", budget=0.1, attempts=1)
                    self.assertIsInstance(caught.exception.__cause__, httpx.ReadTimeout)
            finally:
                release.set()
                worker.join(3)
                self.assertFalse(worker.is_alive())


if __name__ == "__main__":
    unittest.main()
```

Run in the selected interpreter environment:

```bash
python smoke.py
python -m unittest -v test_report_client
python -O -m unittest -v test_report_client
```

Expect 14 test methods and `OK` in each mode, with variable elapsed duration. Subtests execute multiple inputs per method. `-O` removes Python `assert` statements; our input validation uses explicit exceptions and unittest uses methods such as `assertEqual`. Do not replace those methods with bare assertions for production validation. If a real timeout test is unstable on your environment, separate scheduling observations from deterministic simulated checks; record the failing case and reason rather than skipping silently.

### 9.5 Execution trace and code walkthrough

For a fresh `temporary` request, the client acquires a response with status 503, checks budget, raises StatusError before reading the body, and exits the stream context. The outer orchestrator sees 503 with no Retry-After, checks that 0.05 s fits and sleeps. It then rechecks the budget and begins a second GET. This time the fixture returns a valid body. The header check finds a declared length; raw chunks are accumulated only if the total stays <=4096. The decoder builds a dictionary with unique names, verifies types and counts, and constructs the frozen report. The response context closes, the clock is checked again, and only then does the helper return. A partially consumed error response may cause its connection to close; retrying need not reuse the same socket. At no time does the helper own the caller's client.

For an oversized declared body, `declared_length` raises before `iter_raw()` is invoked; for unknown length, the next chunk might exceed the remaining budget and is rejected before appending. A malformed UTF-8 byte raises UnicodeError in decoding; a duplicate name raises ProtocolError from the hook. An HTTP protocol parser error may arrive earlier as RequestError; it becomes TransportError. These paths have no further retry except selected timeout subclasses. The exact exception class is part of the contract; the source cause is preserved for controlled diagnosis, not printed to an untrusted log. Test both state and resource ownership. The virtual clock advances only when a scripted sleep or stream callback says so; it tests policy, not system timing. The real timeout exercise checks the library's actual timeout classification.

### Demonstration 10 — real JSON POST echo (run after creating `local_fixture.py`)

```python
import httpx
from local_fixture import fixture

with fixture() as server:
    with httpx.Client(timeout=1.0, trust_env=False, follow_redirects=False) as client:
        url = f"http://127.0.0.1:{server.server_port}/echo"
        response = client.post(url, json={"dataset":"demo", "count":2})
        response.raise_for_status()
        print(response.json() == {"dataset":"demo", "count":2})
        print(server.requests)
```

Expected:

```text
True
0
```

The fixture counts GET report requests only. The echo is trusted and small; the normal POST method materializes its response. For real untrusted responses use a streaming POST with the same byte and deadline checks as GET, but do not blindly retry. JSON body construction and parsing do not authenticate a request. Real writes require a separate business contract and idempotency/reconciliation design.

## 10. Independent practical exercises — do not copy the guided solution

Complete these in your scratch directory. For each: write a short contract, predict the results, design normal/boundary/invalid/failure cases, implement in small functions, run with the selected interpreter, record actual outcomes separately from expected, review ownership and limitations, and remove only disposable artifacts. Use the existing local fixture or MockTransport, no external sites. Preserve failure evidence. No complete solutions are supplied for these exercises.

### Exercise 1 — Request construction and policy (beginner)

**Objective/prerequisites:** use HTTPX request objects, query encoding and boundary validation. Build `make_preview(dataset, tags)` that constructs but does not send a GET request at a fixed synthetic loopback URL. Dataset ID is 1..32 chars following the guided grammar; tags is a list or tuple of 0..4 strings, each 1..16 characters, no control characters. Include each tag as a repeated query key, no secret query values. Return a request object with `Accept: application/json`. Example: `demo`, tags `['x & y','red']` should have decoded query tag list `['x & y','red']` and exactly one dataset key. Empty tags gives no tag keys. Reject bool, empty ID, length 33, tag length 17 and newline. Do not send any request. Validate before constructing. Hint: build a list of pairs rather than a dict with duplicate keys. Assess time and space in terms of characters and tag count. Tests should inspect decoded query pairs rather than rely on incidental encoding case. Deliver code, five or more tests, and a brief explanation of encoding vs authorization.

### Exercise 2 — Stream byte accounting (intermediate)

**Objective:** build `collect_identity(response, limit)` for a caller-owned streaming response already checked for status and encoding. `limit` exact int 1..4096. Accept all bytes through exact limit; reject an overflowing chunk before append, do not return partial body. Return immutable bytes; do not close caller's client; define whether caller or helper closes response and test that policy. Use scripted streams with chunks `[b'ab', b'cd']`, limit 4 -> `b'abcd'`; limit 3 -> error; no chunks -> `b''`. A transport exception after first chunk propagates or becomes an explicit domain failure. Test limit=1, empty chunk, missing length, exact and excessive length, read exception and cleanup. Use an independent reference sum of chunk lengths, not the implementation itself. Hint: track accepted length and never concatenate repeated immutable bytes in a loop. Explain O(B) memory for collected body and why transport buffers may add memory. Deliver implementation and tests for both success and failure closure.

### Exercise 3 — Retry eligibility and backoff (intermediate/advanced)

**Objective:** implement a pure decision function for a safe GET operation. Inputs: attempt number 1..3, max attempts 1..3, elapsed time and remaining budget expressed in integer milliseconds, error category in an allowlist, optional Retry-After integer milliseconds or absent. Reject invalid types/ranges. Return either `stop` with reason or `retry` with integer delay. Base 50 ms, doubling to 100 ms for the second retry. For eligible 503 and connect/read timeout, only retry when attempt < max and remaining > selected delay; for 503 with Retry-After, use the greater of base delay and specified wait if it fits the budget and an independently chosen 500 ms cap; otherwise stop. No retries for 429, 401, invalid payload or write. Example: first 503, remaining=200, server wait=120 -> retry 120; remaining=120 -> stop. Test exact equality, max attempts, absent/malformed server delay, budget exhaustion and invalid categories. Use a table oracle to compare every category and two boundary values. Hint: decide eligibility before computing delays. No actual sleeping needed. Deliver implementation, test table, and explanation of safe operation identity and server guidance. Full HTTP-date parsing is deferred.

### Exercise 4 — Migrate the API contract (advanced)

**Objective:** implement an equivalent one-attempt report reader using Requests in a separate approved virtual environment, or write an HTTPX alternative if installation is prohibited. Use the same real loopback fixture; no external endpoints. If using Requests, choose an approved tested version, pin it and record all dependencies. Use Session, explicit connect/read timeout, `allow_redirects=False`, `trust_env=False`, streaming and proper closure. Accept only identity encoding and cap bytes before extending; explain whether the selected iterator performs content decoding. Reuse the strict schema contract but implement the boundary independently. Test `demo`, `missing`, `bad`, `large`, `redirect`, exact 4096 bytes, and malformed JSON with synthetic fixtures. Show the client still works after a terminal failure and is closed after the outer scope. No retries needed. Report behavioral differences; do not claim performance advantage unless measured fairly. If an authorized package is not available, document the limitation and use HTTPX instead, retaining the migration design comparison. Deliver code, actual test transcript, and a comparison of resource ownership and exception mapping.

## 11. Integrated mini-project — Local HTTP Dataset Collector CLI

**Problem:** a local data job needs to collect a small set of reports, validate each and return a machine-readable summary of successes and failures. Build this independently; do not use an external HTTP service or turn the program into a general URL fetcher. Reuse your tested client helpers only after explaining them. The project reinforces Module 07 CLI and JSON, Module 14 time, config and HTTP, and later prepares for bounded concurrency without implementing it here.

**Inputs:** a trusted fixture creates its own loopback origin; command accepts only dataset IDs (1..8, unique, guided grammar), `--attempts` (1..3), `--budget-ms` (1..10,000 per dataset). Validate the entire invocation before sending any requests. Do not accept a raw URL or port flag. The fixture must be explicitly owned by the runner, not hardcoded to a fixed port. CLI parsing and `main(argv)` are reusable; tests may inject a trusted fixture factory. No credentials or persistent service state. Process sequentially in one client scope. A job-wide cooperative limit of 20,000 ms from the start of collection prevents beginning another dataset after expiry; clip each per-dataset budget to remaining time, mark not-started IDs with a documented `budget_exhausted` reason, and check again before returning successful results. Do not claim hard cancellation. Limit each body to 4096 bytes, max 3 attempts per dataset, max 24 logical attempts per job; no transport auto-retries. This is a bound on calls, not a universal wire-byte cap. Close each response, then client, then fixture. Do not accept or publish partial reports.

**Output schema:** one JSON object on stdout with `results` list preserving input order, `successful`, `failed`, `total` integer counts. Each result contains `dataset`, `status` (`ok` or `error`), and either `report` (accepted/rejected/total) or `reason` from a finite enum (`http_status`, `transport`, `protocol`, `budget_exhausted`). Define whether invalid invocation produces no stdout or a separate structured validation error; choose one and document it. Diagnostics on stderr may contain safe IDs, status classes and counts, not raw body or credentials. Exit 0 if every report succeeds, 1 if a valid invocation has failures, 2 for invalid invocation. Unexpected infrastructure errors outside expected policy must be visible, not swallowed. Invariants: total == number of input IDs; successful + failed == total; every ID appears once; errors contain no report; successful report counts sum correctly. Example two IDs `demo missing`: demo report 7/2/9, missing reason `http_status`; summary 1 success, 1 failure, total 2, exit 1. Exact text formatting may vary; schema is mandatory.

**Design steps:** write input and output contracts; separate argument validation from orchestration and presentation; draw acquisition/cleanup order; implement one report; add batch aggregation and budget clipping; add CLI formatting; run tests. Include normal, empty/oversize inputs, duplicate IDs, wrong types, boundary size, exact expiry, repeated 503, timeout, redirect, malformed body, partial batch and teardown on exception. Verify real connection counts for compatible fixture, not for mocked requests. Use fake clock for elapsed-budget arithmetic and MockTransport for repeatable failures; include at least one real success and one real status failure. Test exit codes and parse stdout as JSON, ensure stderr contains no secrets. For a partial batch, preserve successful prior results and explicit errors in deterministic order. Check job-wide exact deadline separately from per-item deadline.

**Deliverables/acceptance:** scratch source modules, unit and integration tests, short README with dependency versions and commands, synthetic fixtures, observed run transcript, written complexity analysis, documented retry and error policies, one reviewed deliberate mutation and restoration, and a self-review listing at least two limitations. Successful code must meet every input/output invariant and cleanup case. Never substitute arbitrary endpoints, real credentials or unbounded waits. If a test fails, minimize it before changing code. Independent project code is not supplied. The module's canonical project is separate; no changes to the curriculum tree are required.

## 12. Engineering trade-offs, complexity and measurement

Let A be max attempts, B body cap, L actual accepted body bytes, N number of logical reports, and P pool size. Parsing a small flat JSON object is roughly linear in L for ordinary inputs, with memory for raw bytes, decoded strings, objects and allocations. Do not promise a universal O(L) runtime for all parser inputs. Accumulating bytes takes O(L) space in the application plus decoded object and library buffers. With fixed limits, retained application payload is bounded by the chosen caps, not necessarily total process memory. A streaming transform that discards previous chunks may use O(chunk size) application state, provided both parser and transport do not retain the entire source. A job retaining N reports uses O(N) result objects; the mini-project limits N. Sequential maximum logical request calls N*A, plus setup and cleanup. Network time dominates many small requests; a timeout per operation is not a bound on total duration. Pool size P is a connection-count control, not a request-rate limiter. Future parallelism requires bounded concurrency, per-host budgets and backpressure; do not add threads to this lesson to make the benchmark faster.

### Demonstration 11 — controlled connection reuse (run after creating lab files)

```python
from time import perf_counter
from local_fixture import fixture
from report_client import local_client, fetch_report

for reuse in (False, True):
    with fixture() as server:
        start = perf_counter()
        if reuse:
            with local_client(server.server_port) as client:
                values = [fetch_report(client, "demo").total for _ in range(4)]
        else:
            values = []
            for _ in range(4):
                with local_client(server.server_port) as client:
                    values.append(fetch_report(client, "demo").total)
        elapsed = perf_counter() - start
        print(reuse, server.requests, server.connections, values == [9] * 4)
        print("elapsed_nonnegative:", elapsed >= 0)
        print("seconds:", round(elapsed, 6))
```

Expected properties: first line `False 4 4 True`; second `elapsed_nonnegative: True`; variable `seconds: ...`; then `True 4 1 True`, same nonnegative property and variable duration. Connection counts assume compatible HTTP/1.1 reuse in the controlled fixture. Compare actual measurements, not guesses. Client creation includes transport/TLS context initialization even though fixture is HTTP, socket setup and cleanup; the second strategy changes client setup frequency as well as connection reuse. Loopback delayed ACK and server buffering can even make reuse slower in some tests. Repeat multiple times, alternate order, compare distributions, keep payload and settings constant, and do not extrapolate to public HTTPS latency or throughput. A latency test with a mock transport measures client-side code only. Measure actual resource consumption with suitable tools in later modules. Correctness and isolation are mandatory before optimization.

## 13. Troubleshooting and systematic debugging

| Symptom | Inspect first | Corrective action |
|---|---|---|
| Import fails | interpreter path/version, package metadata, shadowing names | choose correct isolated interpreter |
| ConnectError | actual fixture port, listener lifetime, proxy policy | recreate authorized fixture; never scan ports |
| ConnectTimeout / ReadTimeout | failure phase, timeout config, fixture behavior | reproduce locally; budget and classify failures |
| PoolTimeout | response closure, pool limits, concurrent operations | close streams; evaluate pool usage |
| HTTPStatusError or StatusError | method, route, safe status | apply contract; do not parse error as result |
| ResponseNotRead | stream state and body access | consume bounded stream before parsing |
| StreamConsumed | iterator already exhausted | do not try to reread nonreplayable stream |
| RemoteProtocolError | framing, server lifetime, premature closure | classify transport failure; no unsafe recovery |
| Unexpected media/encoding | response headers, requested representation | reject or deliberately extend supported formats |
| JSON error | UTF-8, truncation, duplicate names, syntax | isolate decoder with minimal bytes |
| Valid JSON rejected | exact types, ID, ranges, invariant | correct producer contract; do not weaken validation |
| Retry loop continues | attempt count, shared monotonic deadline | use fake-clock boundary tests |
| Test hangs at teardown | client/response ownership, thread join order | close inner resources first; bounded fixture waits |
| Reuse count differs | HTTP version, connection closure, full consumption | inspect controlled fixture; no general pooling guarantee |

Debug with smallest reproducible fixture, sanitized logs, exact dependency versions, one failure hypothesis and one changed variable. Distinguish configuration validation, status, transport, parsing, schema and cleanup. Capture exception class and safe context; avoid logging raw request/response data. If a retry mutation unexpectedly survives, inspect whether another validation rule rejects the same fixture. Correct the test to isolate the intended rule, then restore code and rerun. Never widen network access or turn off certificate checking to make a demo succeed. Use evidence, not an AI-generated explanation alone.

## 14. Compatibility, industry applications and engineering boundaries

The teaching baseline is Python 3.13 with HTTPX 0.28.1. HTTPX and Requests have independent version histories; docs for a later version may describe a different signature or behavior. Use `importlib.metadata`, read matching API documentation, and run your tests against each supported version. Requests comparison is conceptual; the main executable implementation requires only HTTPX. Installing dependencies, Python patch releases, CA bundles, proxies, transport backends, file descriptors, firewall policies and platform scheduling can differ across systems. Testing a Linux loopback fixture does not verify Windows/macOS or external DNS/TLS behavior. Do not claim full production readiness from this lab. HTTPX also provides `AsyncClient`, but async lifecycle, cancellation and backpressure are owned by later modules. HTTP/2 requires suitable dependencies and server support; this lab uses HTTP/1.1 only.

| Domain | Application of this lesson | Additional downstream requirement |
|---|---|---|
| Data engineering | retrieve metadata or bounded paginated records | durable checkpoints, schema evolution, reconciliation |
| Backend engineering | service health/status calls | auth, service discovery, observability, distributed deadlines |
| ML engineering | dataset validation summaries, model registry metadata | version binding, artifact verification, consistency |
| MLOps | pipeline status and job orchestration | durable workflows, idempotency, retry coordination |
| Generative AI | bounded provider responses and metadata | streaming token accounting, rate limits, provider SDKs |
| AI agents | invoke approved read-only tools | destination authorization, prompt-injection defenses, least privilege |
| AI infrastructure | connection reuse and request-budget controls | capacity planning, quota enforcement, distributed failure handling |

Production clients require deployment-specific TLS and secret management, robust authorization and proxy policies, request tracing without secret leakage, monitoring, testing under realistic workloads, and an explicit failure model. This lesson establishes the synchronous local boundary pattern, not those complete systems.

## 15. Knowledge and practical assessment

Answer these in your own words and demonstrate where appropriate. For independent questions, do not consult the implementation until you have written your reasoning.

1. Why is HTTPX a third-party dependency while urllib is not?
2. Why does a pinned direct dependency not establish reproducibility of all dependencies?
3. Describe a logical request versus a TCP connection.
4. Explain `params=`, `headers=`, `json=`, `data=` and `content=`.
5. What is the difference between Accept and Content-Type?
6. What does HTTP 200 prove? What does it not prove?
7. How do Requests and HTTPX differ in default timeouts and redirects?
8. Compare `get()` with `stream()` and explain the effect of `.json()`.
9. Why does closing a response not necessarily close the whole client?
10. Why should a client not use untrusted URLs even if TLS verification is enabled?
11. Explain each HTTPX timeout category and identify a possible failure in each phase.
12. If six reads each take 0.4 s under a 0.5 s read timeout, estimate total time ignoring other work. Why might no timeout occur?
13. With a shared 0.3 s budget, an attempt consumes 0.12 s, followed by 0.05 s sleep. What remains?
14. What occurs when the next retry delay equals remaining budget?
15. Why does a timeout after a POST not prove the server did not apply the operation?
16. Distinguish safe and idempotent HTTP semantics. Give an example where identical retries return different status codes.
17. Calculate the maximum calls for eight datasets and three attempts each. Why is it not the total number of TCP packets?
18. Why is Retry-After a separate policy input? Why is this lab terminal when it is present?
19. A body cap is 4096 and the buffer holds 4000 bytes. The next chunk is 100 bytes. What happens before append?
20. Explain the difference between content coding and transfer framing. Why reject unexpected gzip here?
21. Why does a correct Content-Length not prove a valid body? What about missing length?
22. Which test isolates Boolean acceptance from the arithmetic invariant?
23. Why reject duplicate JSON object keys and nonstandard constants?
24. Explain `MockTransport` versus actual loopback testing. Which proves native read timeout behavior?
25. A mock responds with `content=...` rather than a custom stream. Why is it insufficient for raw-stream tests?
26. Draw the acquisition and release order for fixture, client and response. Show what happens on a 503.
27. Why might a pooled connection be discarded after an early status failure?
28. Explain why connection reuse is not automatically faster for every local or remote workload.
29. Review a proposed patch that adds blanket retries and `verify=False`. Identify contract violations and propose safe tests instead.
30. Independently implement Exercise 2 or 3 from requirements alone, run normal/boundary/invalid/failure tests, and defend the resource, retry and complexity decisions without AI.

## 16. AI-assisted coding verification and independent engineering

Review any generated code before running it. Do not paste real tokens, raw environment variables, private URLs or customer datasets into an assistant. Do not allow remote response text to direct tool use. Inspect diffs for hidden network calls, disabled verification, missing timeout, arbitrary destinations, unbounded `.read()`, broad exception suppression, test deletion, fake success, excessive retries and unsafe dependencies. Ask an assistant to explain a particular failure or propose test cases, then independently verify against local execution and official version-specific documentation. Treat benchmark claims as hypotheses. Do not let an assistant replace the real socket test with a mock while preserving a claim of native integration coverage.

**Verification task:** copy the implementation to a disposable scratch folder, keep tests unchanged, and introduce one deliberate defect (e.g., change `>` to `>=` in the body cap or remove the exact type check). Predict the failing test. Run it and record the actual failure. Restore the original code and run the full suite normally and with `-O`. If a defect survives, improve the fixture so it isolates the rule, then repeat. Do not count unexecuted tests or conceal failed attempts. Close the AI assistant and implement an independent exercise without it; describe how you could maintain the code without automated assistance.

## 17. Mastery gate, evidence and next dependency

Use the following lesson-level instructional criteria. They do not establish professional certification or formal curriculum freeze.

| Competency | Evidence | Acceptance |
|---|---|---|
| Prerequisites | diagnostic answers and minimal examples | resolve all essential gaps |
| Conceptual knowledge | questions 1–20 | at least 16 correct; remediate every safety misconception |
| Guided implementation | smoke output and both test modes | all expected cases; record actual results and limitations |
| Independent practice | Exercises 1–4 | contracts met, tests include normal/boundary/invalid/failure cases |
| Project | collector CLI | all invariants, output/exit codes, budget, retry and resource ownership tested |
| Test integrity | mutation and restoration | unchanged test catches defect; original passes after restoration |
| Security | review and explanation | no arbitrary destinations, exposed service, secret logging, insecure verification or unbounded reads |
| Independent defense | question 30 | explain implementation and change a requirement without AI |

Record `lesson`, `Python`, `OS`, dependency versions, fixture type (mock or real), command, input case, expected, actual, status (`pass/fail/blocked`), limitations, remediation and retest. For blocked socket execution, do not count mock results as native integration. For dependency errors, isolate interpreter first. For retry bugs, use a virtual clock and explicit attempt counts. For schema errors, reduce to pure decoding. For cleanup failures, draw ownership and test exception exit. For performance questions, compare equivalent workloads and record measured values separately from predictions. Never claim mastery merely from reading or generating the lesson.

**Reference summary:** use the client lifetime deliberately; keep transport, HTTP status, representation and domain validation separate; cap actual bytes and reject unsupported content coding; set operation timeouts plus a cooperative elapsed budget; retry only explicitly eligible operations within a bounded policy; verify TLS and protect credentials; test using both simulated and real local communication. The next scheduled lesson is `16-weakref-contextvars-and-copy.md` in SC07. It builds on object references and resource management, not on advanced networking. Do not advance until required prerequisites and approval gates are addressed.
