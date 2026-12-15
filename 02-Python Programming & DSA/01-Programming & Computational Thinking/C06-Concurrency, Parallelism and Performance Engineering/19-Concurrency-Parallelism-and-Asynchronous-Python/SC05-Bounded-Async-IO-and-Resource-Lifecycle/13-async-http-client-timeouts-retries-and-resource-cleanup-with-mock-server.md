# 19.13 — Async HTTP client, timeouts, retries and resource cleanup with mock server

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
**Subcategory:** SC05-Bounded-Async-IO-and-Resource-Lifecycle  
**Scheduled position:** 15/37 category; 15/21 module  
**Runtime baseline:** CPython 3.13; HTTPX 0.28.1  
**Level:** beginner in asynchronous networking → advanced engineering foundations  
**Suggested study time:** 5–7 hours, excluding prerequisite revision.

## 1. Purpose, learning outcomes and study sequence

You have already learned to schedule tasks, own their lifetimes, bound queues and close resources. Now combine those capabilities into an asynchronous HTTP integration. A client that merely returns the correct JSON on a healthy connection is not sufficient: it must also behave correctly when the server is slow, overloaded, unavailable, returns unexpectedly large data or when its caller no longer needs the result.

This lesson is the first actual asynchronous socket integration in SC05. It applies the preceding work rather than repeating the full HTTP, synchronous client, security or asyncio curriculum. The next file owns comprehensive shutdown and leak investigation; Module 21 owns detailed CPU and memory profiling.

By the end, independently:

- Draw the relationship among the coroutine, event loop, HTTP client, transport, connection pool, socket and remote service.
- Configure and reuse one `httpx.AsyncClient` for a controlled lifetime. Explain why a client per request is generally a poor default.
- Distinguish connect, read, write, pool-acquisition timeouts from a request/job-wide deadline and a batch deadline.
- Design an explicit retry decision for safe GETs; distinguish transient transport errors, HTTP statuses, permanent faults and cancellation.
- Apply finite attempts, exponential backoff, jitter, `Retry-After` and remaining-deadline checks without retrying arbitrary failures.
- Bound task creation, connection usage, input count, response bytes and retained results; explain why these are not rate or token limits.
- Close streaming responses and the client during success, rejection, error, timeout and cancellation; verify local server handlers and connections are closed.
- Distinguish deterministic in-process transport tests from actual loopback TCP evidence and explain what neither establishes about an external production service.
- Compare equivalent workloads using latency and throughput measurements, and defend your design without relying on generated code.

Study sequence: review prerequisites → sketch the protocol and resource model → trace timeout and retry decisions on paper → execute Lab A → execute Lab B → run and inspect Lab C tests → independently implement the exercises → document evidence and complete the mastery gate. Do not start with a paid API or a production SDK.

## 2. Prerequisites and readiness assessment

| Dependency | Required ability |
|---|---|
| C02 HTTP foundations | Read a request line, method, status, headers and JSON body; distinguish HTTP from TCP and TLS. |
| C05 secure client, idempotency and retry | Explain authorized destinations, input validation, transient vs permanent failures, side-effect ambiguity and a safe retry contract. |
| 19.07–08 | Explain coroutine vs task, await suspension, blocking calls and event-loop ownership. |
| 19.09–10 | Explain TaskGroup, propagated cancellation, deadlines and grouped failures. |
| 19.11 | Distinguish bounded admission, connection limits, workers, queues and rate limits. |
| [19.12](12-async-iterators-generators-and-context-managers.md) | Explain `async for`, context-managed resource lifetimes and early-exit cleanup. |
| Python environment and testing foundations | Create an isolated environment, install an authorized dependency, run scripts and read `unittest` failures. |

Readiness check, answer before running code:

1. Is an HTTP 503 response a successful transport operation? Is it a successful business operation?
2. What happens to a task when a socket read cannot yet complete? What if it calls `time.sleep()` instead?
3. Why is a semaphore permit not a connection, request-per-second quota or proof of memory boundedness?
4. If a server completes a payment but the response is lost, is retrying the POST automatically safe?
5. Where should `async with client.stream(...)` end relative to the lifetime of a retry delay?
6. Why must a TaskGroup finish before its shared client is closed?

Expected reasoning: transport success and application success are different; a pending nonblocking operation allows the event loop to run other work; blocking calls monopolize that loop thread; each limit regulates a different resource; a missing response proves nothing about server commit; leave the response scope before waiting to retry; the owner closes the client after child teardown. If you cannot explain these, revise the corresponding previous lesson and attempt the questions again. These prerequisite abilities are not presumed mastered merely because lesson files exist.

## 3. Asynchronous HTTP from first principles

### 3.1 Terminology and mechanism

An HTTP client sends requests to a service and receives responses. In an HTTP/1.1 exchange a request includes a method, target and headers, optionally a body. The response includes a status, headers and usually a body. A response may arrive in multiple chunks. TCP supplies an ordered byte stream rather than one message per read. HTTP framing (e.g. Content-Length or chunked encoding) tells a protocol implementation how to interpret the byte stream. TLS provides an authenticated encrypted transport when HTTPS is used; HTTP does not imply encryption by itself.

A **socket** is the OS communication endpoint. A **connection** is the established transport relationship; a **request** is an application message using it. A **pool** manages reusable transport connections, including idle ones. A **transport** is the layer through which HTTPX dispatches a request. A `MockTransport` can substitute an in-memory handler, eliminating actual network activity.

Suppose a retrieval system asks six independent sources for metadata. Each operation spends most time waiting on service processing and response bytes. During a genuinely asynchronous wait, the event loop can dispatch a different ready task. No Python CPU parallelism is implied; computation that parses a very large response or invokes a blocking SDK can still monopolize the event-loop thread. A process pool for CPU-heavy transforms or a bounded thread adapter for legacy synchronous I/O may be appropriate (Files 19.04 and 19.08); do not add either until the workload and ownership model warrant it.

```text
Application task (async def)
  | await client request / stream
  v
AsyncClient -> URL, headers, timeout and transport policy
  | obtain connection (may await)
  v
Connection pool -> reuse idle or establish new transport
  | socket I/O; suspend if not ready
  v
OS networking -> service -> response headers -> body chunks
  ^                                             |
  +---- readiness/completion -> event loop ------+
                          task resumes, validates, closes response
```

This is a conceptual architecture, not a public description of HTTPX private internals. HTTPX uses a transport stack; an asyncio backend cooperates with the event loop, which may use readiness or completion notifications depending on OS. On the tested Linux environment, localhost TCP still uses kernel socket machinery, but it does not traverse a real remote network. A mock handler bypasses that socket path altogether.

### 3.2 Client and response APIs

| API | Role and contract |
|---|---|
| `httpx.AsyncClient(...)` | Own reusable client configuration, connection pool and transport resources. |
| `async with client` | Establish owner lifetime; exit awaits closure. Do not reopen a closed client. |
| `await client.get(path)` / `await client.request(method, path)` | Standard request returning a response with body normally read; suitable only for a bounded trusted response. |
| `async with client.stream(method, path) as response` | Return streaming response; scope closes it on exit. |
| `response.status_code`, `response.headers` | Inspect status and metadata; header keys are case-insensitive. |
| `response.raise_for_status()` | Raise `HTTPStatusError` for non-success (non-2xx) in HTTPX; unlike some libraries, redirects also raise. |
| `await response.aread()` | Read the whole response; not a response-size limiter. |
| `response.aiter_bytes()` / `aiter_text()` / `aiter_lines()` | Async iteration over decoded content. |
| `response.aiter_raw()` | Stream body bytes before content decoding, not complete TCP packets or raw HTTP framing. |
| `await response.aclose()` | Close a streaming response explicitly when using manual ownership. Prefer a context manager. |
| `await client.aclose()` / `client.is_closed` | Close client and inspect its logical closed state. |
| `httpx.MockTransport(handler)` | Inject controlled responses/exceptions; no real connection establishment or socket wait. |

Using a synchronous `httpx.Client` inside an async function still blocks that loop. `async def` is not a conversion of synchronous libraries into asynchronous libraries. HTTPX is selected because the roadmap explicitly uses it; aiohttp offers similar concepts but different types, lifecycle and timeout APIs. Do not mix their parameter names.

### 3.3 One client, many requests, one owner

Create a client at an application lifespan or finite batch boundary, not inside the hot loop. Its active children can use it concurrently within the same event loop; do not casually share the async client between threads or independent loops. Keep the client alive until every child that needs it is terminal. A response stream is a child resource of the client; finish reading or close it before reusing its connection. Full consumption of a properly framed keep-alive HTTP/1.1 response permits reuse if the transport and peer allow it. Aborting a body may require closing the connection instead. Never promise that `aclose()` returns every connection to the reusable pool.

```text
owner: open client ------------------------------------ close client
       | TaskGroup (children borrow the client)       |
       | worker A -> stream A -> read/close -> done   |
       | worker B -> stream B -> read/close -> done   |
       +---- join/cancel/observe every child ----------+
```

`httpx.Limits(max_connections=2, max_keepalive_connections=2, keepalive_expiry=2)` describes a connection-pool cap of two connections, up to two idle reusable connections and a keep-alive expiry of two seconds. It does not mean two requests per second. In HTTP/1.1 a connection generally services one in-flight request at a time in this client model; HTTP/2 multiplexing can allow multiple streams per connection subject to negotiated limits. Do not generalize the HTTP/1.1 experiment to HTTP/2. A connection may be closed by the peer, expire or be replaced after an interrupted response. Total connections created over a long run can exceed the simultaneous cap.

### 3.4 HTTP status and business result

A 2xx response still needs schema validation. An empty 204 response is not a valid `{"value": integer}` for the lab; an HTML error page marked 200 is also invalid. HTTPX reports protocol/transport failures as exception types, and the response status becomes `HTTPStatusError` when `raise_for_status()` is called. Do not catch `Exception` and return an empty list. Preserve the actual error type and causal context. Application outcome accounting needs a job ID and a distinction between successful, rejected, failed, cancelled and unknown remote state.

## 4. Timeouts and deadlines: independent budgets

### 4.1 Timeout phases

| Setting | What is bounded | HTTPX exception | Not a guarantee of |
|---|---|---|---|
| `connect` | Waiting to establish a connection | `ConnectTimeout` | Whole request duration |
| `read` | Waiting for a response-data chunk | `ReadTimeout` | Entire body finishing within that value |
| `write` | Waiting to send a request-data chunk | `WriteTimeout` | Server receiving/committing nothing |
| `pool` | Waiting to acquire a connection | `PoolTimeout` | Downstream service being down |
| `asyncio.timeout_at(deadline)` | Cooperative application operation including retries and waits in scope | Built-in `TimeoutError` outside scope | Hard preemption or instant teardown |

HTTPX supports client defaults and per-request overrides. Its usual default timeout is five seconds of network inactivity; the lesson always configures all four explicitly. `timeout=None` disables HTTPX timeouts; avoid this as a normal engineering choice. `TimeoutException` is the HTTPX base for the four phase exceptions and is not the built-in `TimeoutError` produced by an asyncio timeout context. A `PoolTimeout` often indicates local contention rather than remote network failure. Retrying it immediately can exacerbate the contention.

A response sending one chunk every 100 ms can last 10 seconds without triggering a 150 ms read timeout. The 150 ms read timeout is not a total transfer cap. In the lab, a delayed-body route sends headers then withholds the body behind an event. That makes the read timeout distinguishable from the connect timeout. A separate pool test holds the only connection and attempts another request; the server does not see the second request.

### 4.2 Absolute deadlines and propagation

Let D be an absolute deadline in the event loop's monotonic time domain, t the current loop time, and R the remaining budget. Compute `R = max(0, D - t)`; never use wall-clock time for elapsed durations. Use `asyncio.timeout_at(D)` for a local async operation; pass the original deadline or a clipped remaining budget to downstream operations. Clock values from different machines/loops are not portable absolute timestamps. Across services transmit an agreed deadline protocol or remaining duration, allowing for clock skew and transit time.

Example: original deadline 1,000 ms from admission, 350 ms spent in upstream work, 100 ms cleanup allowance, local cap 800 ms. Remaining 650 ms; next work cap `min(800, 650-100)=550 ms`. If a retry delay plus minimum useful operation budget does not fit, fail or return an explicitly incomplete result; never create a fresh 1,000 ms budget.

The lab starts a per-job deadline at invocation and a separate batch scope at worker creation. Time waiting in the batch before a worker claims a job is covered by the batch scope, not by that job's timer. A production request deadline might start at arrival, before queue admission; propagate it explicitly. `asyncio.timeout_at()` cancels the current task at expiry and translates its own cancellation into `TimeoutError` at scope exit. External cancellation must remain `CancelledError`. Blocking CPU code and uncooperative cleanup can exceed a deadline; cancellation is a cooperative request, not proof of remote rollback. An OS watchdog is an additional laboratory stop, not part of the client API.

### 4.3 Request cancellation and side effects

Consider a provider accepting a request, charging tokens and computing a response. Closing the local socket or cancelling the awaiting task may end local waiting, while the provider continues. In a lost-response scenario the caller has an unknown outcome, not proof that the operation never happened. Record a request ID and use a documented idempotency/reconciliation contract for side-effectful operations. Do not interpret client cancellation as billing cancellation or data deletion. Our loopback `/slow` test observes the server handler still active immediately after client cancellation, then releases it explicitly.

## 5. Retry policy, rate awareness and security

### 5.1 A retry is another attempt, not a guaranteed recovery

| Failure | This lab's decision | Production reasoning |
|---|---|---|
| `ConnectError` / `ConnectTimeout` | Retry safe GET, at most three total attempts | Classify underlying cause; certificate verification, invalid host and persistent configuration errors are not transient. |
| HTTP 429 / 503 | Retry safe GET only if attempt/time/Retry-After policy permits | Respect provider quota, overload guidance and idempotency. |
| HTTP 400/401/403/404/500 and redirects | Do not retry in this lab | Some systems allow selected 5xx with explicit contract; auth/validation generally require correction. |
| `ReadTimeout`, `WriteTimeout`, `PoolTimeout`, protocol error | Do not retry in this lab | Assess side effects, local pressure and service-specific policy; do not blanket-retry. |
| Oversized, compressed or invalid JSON payload | Reject | Retrying a deterministic validation failure generally wastes resources. |
| External cancellation / overall deadline | Propagate | Do not turn cancellation into a retry or success. |

The initial attempt counts as one. A three-attempt policy allows two retries, not three. HTTPX transport-level retry options can cover connection faults; the sample uses its own explicit retry layer and no additional configured transport retries. Avoid multiplying retry budgets when SDK, proxy and application independently retry. Two layers with three total attempts each can produce up to nine attempts under a worst-case nested design. Across six jobs the three-attempt lab policy allows at most 18 attempts, not a guarantee that those attempts will occur.

GET is defined as safe and idempotent in HTTP semantics, but only use this lab for genuinely read-only synthetic endpoints. Real GET can still incur logging, charges or implementation-specific effects. Idempotent means repeated identical requests have the same intended server effect, not necessarily the same returned bytes. PUT/DELETE have idempotent method semantics but require an application contract; POST and tool calls cannot be blindly retried. A provider-supported idempotency key must remain stable across retries of the same logical operation, bound to the correct payload and retention scope, and backed by reconciliation if the state is unknown. Generating a new key for each attempt defeats deduplication.

### 5.2 Exponential backoff, bounded jitter and Retry-After

Use a base delay b, cap c and zero-based retry index i. `upper = min(c, b * 2**i)`. Full jitter samples uniformly from `[0, upper]`. The laboratory uses b=0.01 s and c=0.2 s. With 3 attempts, upper bounds are 10 ms and 20 ms; total client-generated sleep is at most 30 ms without server hints. In production, delays normally reflect service recommendations and deadlines, not these tiny instructional values. Jitter makes simultaneous clients less likely to retry in lockstep. A fixed backoff without jitter is easier to test but can synchronize a fleet.

`Retry-After` can be nonnegative integer seconds or an HTTP date. 429 can include it; 503 may include it. A past date means no additional positive wait. Date conversion uses UTC wall time; actual sleep/deadline uses monotonic time. Clock skew is possible. The lab parses bounded header length; a malformed or excessively long header on a retryable status causes a conservative stop rather than inventing a shorter delay. If the valid server delay is above 0.2 s, stop and propagate status rather than shorten it. Otherwise wait at least the requested delay (`max(jitter, server_delay)`) and only if it fits remaining budget. `Retry-After: 60` is therefore not slept for 60 seconds in this lab and is not retried early. A production queue may defer a job until a later eligible time rather than hold a worker sleeping for minutes. Tests inject `sleep` and `uniform` to control randomness and record the exact chosen delay; the injected hooks are trusted fixtures, not user-supplied callbacks.

```text
attempt -> status/transport outcome -> classify
   success -> bounded read + schema -> close -> return
   nonretryable / last attempt -> close -> raise
   retryable -> close response -> check server hint + remaining deadline
        fits? -> jittered sleep -> next attempt
        no?  -> propagate status or budget failure
   cancellation -> unwind scopes -> propagate (never retry)
```

### 5.3 Independent resource controls

| Resource | Example control | Unit |
|---|---|---|
| Worker tasks | fixed 2 | active job coordinators |
| Connection pool | max 2 | connections |
| Queue from previous lesson | capacity 8 | items, not bytes |
| Rate limiter | token/leaky bucket or quota scheduler | request attempts/time |
| Token budget | provider-aware quota | model tokens/time or cost |
| Retry cap | 3 | attempts per job |
| Response buffer | 4,096 | accumulated body bytes |
| Overall job budget | 1 s | elapsed monotonic duration |
| Batch workload | up to 8 | jobs and retained results |

A semaphore around the entire `get_local()` call counts logical active jobs, including backoff; a semaphore around only a single request attempt counts a different region. Holding a permit during a long backoff can protect service pressure but decrease useful utilization. Releasing it can increase throughput while allowing an unbounded waiting-task population unless admission is separately bounded. For large input, reuse File 19.11's fixed workers, bounded queues and incremental sink rather than `gather()` on a million coroutines. A rate limiter must charge each actual attempt, not just original jobs. A connection pool alone cannot enforce a provider's RPM, TPM or monetary quota.

### 5.4 Authorization, TLS and response-size safety

This lab is closed: only the server created by its own owner on `127.0.0.1` at an OS-assigned ephemeral port, or an in-process `MockTransport` with a reserved `.invalid` base. No DNS lookup of `.invalid` is needed or permitted. The path allowlist contains fixed literal paths only, not arbitrary URLs, query strings, hosts or user-supplied ports. The port argument is a trusted owner capability by convention, not an external request parameter; never expose the factory as an arbitrary localhost proxy. The client has `follow_redirects=False`, `trust_env=False`, `verify=True`. These reduce unintended routing (environment proxies and redirects) and preserve certificate verification for HTTPS; `verify=True` does not magically encrypt plain HTTP. The real lab is intentionally HTTP on loopback, not a TLS test. For production HTTPS verify the hostname and certificate chain with appropriate trusted CA/SSL context, do not disable verification to make a failing request work. For approved custom CAs use explicit context and secure credential handling. Never log authorization headers, cookie values, signed URLs, response bodies with private data or credentials.

This is not a general SSRF defense. Production request destinations require the full Module 17 policy: authorization and allowlists, appropriate DNS/IP and redirect controls, network egress restrictions and defense against rebinding and indirect destinations. A URL string check alone is not sufficient. Do not turn the fixture into a listening public server or point the code at live infrastructure. If loopback sockets are unavailable, run only mock tests and report the socket path as unverified.

A response-size limit must be enforced while consuming data, not only after `.json()`. `Content-Length` can be absent, incorrect or describe encoded bytes. For the controlled fixture the lab requests identity encoding, rejects unexpected `Content-Encoding`, iterates raw bytes in logical chunks of 1,024 and checks `len(buffer)+len(chunk)` before extending. The 4,096-byte bound applies to the application accumulation buffer, not peak process RSS or all allocations: transport and kernel buffers, the already delivered chunk, mock fixture body, parser allocation and object overhead can exceed it. `aiter_bytes()` applies decompression; checking the decoded chunk after it is allocated does not bound decompressor allocation. An actual compressed-response system needs limits on wire size, decoded size, expansion ratio and resource-controlled parsing. This lab deliberately does not implement decompression. Input JSON is small and synthetic, schema validates a single integer 0–100 (reject bool); it is not a general hostile JSON parser. Strict duplicate-key, content-type, nesting and semantic validation can be added in later secure client work. Use time and size limits together: an infinite trickle can otherwise consume a connection indefinitely.

## 6. Mathematical reasoning, complexity and measurement

### 6.1 Idealized concurrency and throughput

For N independent equal-duration HTTP operations of duration T, W workers and C usable HTTP/1.1 connections, ideal active parallel waiting is `min(W,C)` (assuming no stricter limit). Batch duration is approximately `ceil(N/min(W,C))*T` with no overhead. For 6 jobs, T=20 ms, W=C=2: sequential 120 ms, ideal two-worker batch 60 ms, ideal speedup 2. This is waiting overlap, not two Python cores executing simultaneously. Throughput is completed jobs divided by elapsed seconds. The actual service may serialize work, throttle or suffer extra contention; queueing, retries, setup and parsing add time. A 50 ms operation with two workers gives an ideal 40 jobs/s; a 10 requests/s provider quota lowers sustainable throughput to at most 10 attempts/s, less for jobs needing retries. More workers can increase latency without raising goodput.

### 6.2 Measure distinct boundaries

- Per-job latency in Lab B starts immediately before `get_local()` and ends after response closure and parsing. It includes pool wait, response transfer, retries and backoff when present, but excludes time before that worker claims the input. It is not time-to-first-byte or end-to-end admission latency.
- Batch duration includes TaskGroup startup, all worker activity, result writes and child join. It excludes fixture/client creation, initial warm-up request, validation/allocation before the timer and final client/server shutdown in both modes. Warm up one connection in each trial; the second connection in the concurrent case may still be established during measurement. A separate lifecycle-inclusive experiment can answer a different question.
- Record five alternating trials per mode, raw batch durations, per-trial medians of job latency, minimum, maximum and median. Six equivalent `/delay` jobs, exact results, same two-connection cap, fresh fixture/client for each trial. Timing uses `loop.time()`; debug mode has overhead. Avoid comparing arbitrary single observations or pooling medians as if they were raw samples. Five trials cannot estimate reliable p99 or production SLA.

Observed sample calculations from the provided run: 140.065 ms one worker, 79.928 ms two workers. Speedup `140.065/79.928 ≈ 1.752`; elapsed reduction `100*(1-79.928/140.065) ≈ 42.94%`; goodput estimate `6/0.079928 ≈ 75.07 jobs/s`. The one-worker estimate is about 42.84 jobs/s. These are local synthetic comparisons; not a statement about a cloud service, GPU inference or billing. Individual job median may increase even as batch throughput improves; inspect both. Retest your own environment and keep your actual output separate from the illustrative run.

### 6.3 Work and storage bounds

With N jobs and A attempts, number of requests is O(N A), bounded by 24 for the maximum eight-job batch if each uses three attempts. Actual `/delay` benchmark makes one request per job. Worker scheduling O(W) tasks; finite result and duration arrays O(N), not a streaming sink. Application body storage is O(B) per active read for B=4096 bytes, so two workers can retain up to 8,192 accumulated body bytes at a moment (excluding chunks, parsed objects, transport buffers and allocator overhead). `json.loads()` and schema validation use CPU and allocations; input size is deliberately small. A large result list may dominate memory regardless of streaming. Do not infer physical memory or network byte totals from these simple bounds. Module 21 measures actual allocation and peak memory.

## 7. Controlled environment, setup and stop conditions

Use Python 3.13 in an isolated local directory. CPython 3.13.5 conventional GIL-enabled Linux x86-64 was used for the included sample run; HTTPX 0.28.1, httpcore 1.0.9, anyio 4.13.0, h11 0.16.0, certifi 2026.5.20 and idna 3.17 were installed. The sample had five logical CPUs visible, a four-CPU quota and a 4 GiB memory limit; no special hardware is needed. Windows/macOS and other Python builds may require separate compatibility verification. The code uses public APIs in Python 3.11+ but this is not a claim of practical cross-version compatibility.

Make a new folder `http13-lab` outside a production checkout. Create a virtual environment using the installed Python 3.13 interpreter. If HTTPX is already available in an approved environment, use that; otherwise install only from an approved package source or offline wheelhouse. Dependency installation may require authorized internet access, but executing the lab never needs external requests or paid API keys. Pin the top-level package and record exact resolved dependencies; use a reviewed hashed lockfile for production. The setup below is illustrative (not part of the measured code execution):

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install httpx==0.28.1
python -m pip check
python -m pip freeze
python --version
```

Save each of the next three complete scripts under its exact filename in that directory. Compile and run as separate processes. The GNU `timeout` wrapper is available on Linux; on other platforms use a supervised subprocess or an IDE test timeout. Do not substitute an unbounded wait. On timeout, stop the disposable process, inspect the exception and verify resource release before repeating. The safety watchdog is independent of the 2 s cooperative scopes. No shared production credentials, other people's services, public listener, untrusted network addresses, packet flood or benchmarking against external endpoints.

```bash
python -m py_compile client_lab.py socket_lab.py test_http_lab.py
timeout -k 2s 20s python -X dev client_lab.py
timeout -k 2s 20s python -X dev socket_lab.py
timeout -k 2s 20s python -X dev test_http_lab.py
```

Resource constraints: 2 connections per client, 2 batch workers, 8 jobs, 3 attempts/job, 4,096 accumulated bytes, 1,024-byte logical chunks, at most 2 s per job, a 2 s batch timeout, four concurrently tracked server connections, at most 64 requests per accepted handler and 2 s server per-iteration safety timeout. The fixture only accepts a small subset of HTTP/1.1 GET; it is not hardened against arbitrary processes on the same host. Its over-capacity path closes a new writer; do not stress it, expose it publicly or claim a production resource bound. All requests come from our own clients. If unfamiliar local activity appears, stop the process rather than continuing. On an environment where binding loopback is prohibited, run Lab A and mock tests only and record the skipped socket scenarios.

## 8. Guided Lab A — bounded client policy and deterministic transport

**Difficulty:** intermediate. **Purpose:** expand the roadmap `get_local()` specimen from safe GET, bounded connect retry, 2-second maximum scope and 4,096-byte cap into a policy with jitter, status classification and explicit Retry-After. The specimen uses decoded bytes; this variation intentionally requests identity encoding and rejects compressed responses so raw bytes are the bounded application buffer. **Inputs:** trusted local client, literal route, attempts 1–3, job budget up to 2 s. **Output:** validated dictionary `{"value": 0..100}` or specific exception. **Contract:** no arbitrary target; no automatic retries after nonretryable failures; close each stream before backoff; never suppress cancellation. **Task ownership:** caller owns client, `get_local` owns one response at a time. The mock handler runs inside the caller's async flow; no socket is created.

### 8.1 Complete implementation — `client_lab.py`

```python
"""Bounded GET policy for the closed laboratory only."""
import asyncio
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
import json
import math
import random
import re

import httpx

PATHS = frozenset({"/data", "/slow", "/delay", "/retry", "/bad", "/large", "/redirect"})
MAX_BODY = 4096


class BodyLimitError(ValueError):
    pass


class InvalidPayload(ValueError):
    pass


def make_client(*, port=None, mock=None, connections=2, read=0.15, pool=0.10):
    """Only the lab's trusted owner supplies the ephemeral port or mock handler."""
    if (port is None) == (mock is None):
        raise ValueError("choose exactly one local transport")
    if port is not None and (type(port) is not int or not 1 <= port <= 65535):
        raise ValueError("invalid port")
    if type(connections) is not int or not 1 <= connections <= 2:
        raise ValueError("invalid connection limit")
    if any(type(x) not in (int, float) or not math.isfinite(x) or not 0 < x <= 1
           for x in (read, pool)):
        raise ValueError("invalid phase timeout")
    base = f"http://127.0.0.1:{port}" if port is not None else "http://lab.invalid"
    return httpx.AsyncClient(
        base_url=base, transport=httpx.MockTransport(mock) if mock is not None else None,
        timeout=httpx.Timeout(connect=0.3, read=read, write=0.3, pool=pool),
        limits=httpx.Limits(max_connections=connections,
                            max_keepalive_connections=connections, keepalive_expiry=2),
        follow_redirects=False, trust_env=False, verify=True,
        headers={"Accept-Encoding": "identity", "Accept": "application/json"},
    )


def retry_after(value, *, now=None):
    """Return seconds or None for malformed/missing header; never sleep here."""
    if value is None or len(value) > 128:
        return None
    value = value.strip()
    if re.fullmatch(r"[0-9]{1,128}", value):
        return float(value)
    try:
        dt = parsedate_to_datetime(value)
        if dt.tzinfo is None:
            return None
        return max(0.0, (dt - (now or datetime.now(timezone.utc))).total_seconds())
    except (TypeError, ValueError, OverflowError):
        return None


async def read_value(response):
    # Reject compression instead of claiming a decoded-size bound on allocations.
    if response.headers.get("content-encoding", "identity").lower() != "identity":
        raise InvalidPayload("unexpected content encoding")
    data = bytearray()
    async for chunk in response.aiter_raw(chunk_size=1024):
        if len(data) + len(chunk) > MAX_BODY:
            raise BodyLimitError("response too large")
        data.extend(chunk)
    try:
        obj = json.loads(data)
    except (ValueError, RecursionError) as exc:
        raise InvalidPayload("invalid JSON") from exc
    if (not isinstance(obj, dict) or set(obj) != {"value"}
            or type(obj["value"]) is not int or not 0 <= obj["value"] <= 100):
        raise InvalidPayload("invalid response schema")
    return obj


async def get_local(client, path, *, attempts=3, budget=1.0,
                    sleep=asyncio.sleep, uniform=random.uniform):
    """Use only a client from make_client, never an arbitrary caller-supplied client."""
    if not isinstance(path, str) or path not in PATHS:
        raise ValueError("unapproved route")
    if type(attempts) is not int or not 1 <= attempts <= 3:
        raise ValueError("invalid attempt limit")
    if (type(budget) not in (int, float) or not math.isfinite(budget)
            or not 0 < budget <= 2):
        raise ValueError("invalid job budget")
    loop = asyncio.get_running_loop()
    deadline = loop.time() + budget
    async with asyncio.timeout_at(deadline):
        for index in range(attempts):
            server_delay = None
            try:
                async with client.stream("GET", path) as response:
                    response.raise_for_status()
                    return await read_value(response)
            except (httpx.ConnectError, httpx.ConnectTimeout):
                # Synthetic local connection faults only; production must classify causes.
                if index + 1 == attempts:
                    raise
            except httpx.HTTPStatusError as exc:
                if exc.response.status_code not in {429, 503} or index + 1 == attempts:
                    raise
                header = exc.response.headers.get("Retry-After")
                server_delay = retry_after(header)
                if header is not None and (server_delay is None or server_delay > 0.2):
                    raise  # Never shorten a server's valid requested delay.
            delay = uniform(0, min(0.2, 0.01 * 2**index))
            if server_delay is not None:
                delay = max(delay, server_delay)
            if delay >= deadline - loop.time():
                raise TimeoutError("insufficient retry budget")
            await sleep(delay)  # Response scope already exited.
    raise AssertionError("unreachable")


async def main():
    calls = 0
    delays = []

    async def handler(request):
        nonlocal calls
        calls += 1
        if calls == 1:
            raise httpx.ConnectError("synthetic connection failure", request=request)
        return httpx.Response(200, stream=Bytes(b'{"value":7}'))

    async def record_sleep(delay):
        delays.append(delay)

    async with make_client(mock=handler) as client:
        print("mock recovery:", await get_local(client, "/data", sleep=record_sleep,
                                                uniform=lambda low, high: high))
    print("attempts:", calls, "delays:", delays, "client closed:", client.is_closed)


class Bytes(httpx.AsyncByteStream):
    """Finite test stream with observable close; not a real socket."""
    def __init__(self, payload):
        self.payload = payload
        self.closed = False

    async def __aiter__(self):
        yield self.payload

    async def aclose(self):
        self.closed = True


if __name__ == "__main__":
    asyncio.run(main())
```

### 8.2 Walkthrough and guided practice

1. Inspect `make_client`: it requires exactly one of the trusted server port and mock handler, sets all four timeouts and both pool limits, disables environment routing and redirects. The helper assumes the provided client came from this factory; it is not an enforcement boundary for a hostile caller holding a differently configured client. Do not expose the client/port/path as arbitrary parameters of a web service.
2. Inspect `retry_after`: input is an HTTP header or None. It uses wall-clock UTC to calculate delay from a date, returns seconds, and never sleeps. The retry loop decides whether a valid delay is feasible. Malformed hints abort that status retry. Test with `0`, `60`, malformed values, date in the past and a fixed future date.
3. Inspect `read_value`: reject nonidentity encoding; check length before extending the bytearray; parse only after complete bounded body consumption. `Bytes` implements an asynchronous test stream with a close flag. An already-materialized mock payload consumes memory before the limit; this is a policy test, not a physical memory measurement. Use an actual stream object rather than `Response(content=...)` for tests needing raw iteration on an open response; pre-read responses may have already consumed the stream.
4. Trace a single retry: attempt 1 raises `ConnectError` before a response exists; classifier allows retry; injected random source picks 10 ms; injected sleep records it without real delay; attempt 2 returns an open stream; the body is read, validated and closed; client scope exits. `asyncio.timeout_at` encloses both attempts and their backoff.
5. Trace a 503 with Retry-After 0: `raise_for_status()` raises inside the response context, which exits first; only then the exception handler makes its retry decision. An error body need not be read to decide; aborting it may close the connection. Trace a 400 and a too-large response: neither is retried. `CancelledError` is not handled by these catches.

Representative actual output:

```text
mock recovery: {'value': 7}
attempts: 2 delays: [0.01] client closed: True
```

**Acceptance:** one injected connect failure then success gives exactly two calls; three consecutive failures raise the third `ConnectError` and sleep twice; 400 produces one call; invalid destination never reaches handler; body of 4,096 valid JSON bytes succeeds and 4,097 fails; error response closes before retry; cancellation is propagated and closes the stream. Confirm these in Lab C, then change the attempt count to 2 in a disposable copy and predict how the exhaustion test must differ (do not modify the production policy and its tests simultaneously to manufacture a pass). Diagnose a failure by first inspecting which exception class is raised and which boundary owns cleanup, not by increasing timeouts. Record expected/actual calls, delay values, closure flags and a concise trace of the failure.

## 9. Guided Lab B — real loopback HTTP fixture and concurrency comparison

**Difficulty:** intermediate–advanced foundations. **Purpose:** verify socket-specific properties that a fake transport cannot establish. **Prerequisites:** Lab A, TaskGroup ownership and async streams. **Input:** only the fixed synthetic routes below. **Output:** validated results, measured batch/job durations, server counters and closure evidence. The server and client run in the same event loop; waiting is asynchronous; no remote internet service is involved. Only one client per fixture in normal tests. The server does not implement arbitrary HTTP, uploads, chunked request parsing, TLS or authentication. It is a disposable controlled fixture, not a production HTTP server.

| Route | Behaviour |
|---|---|
| `/data` | 200 with `{"value":7}`; persistent HTTP/1.1 connection. |
| `/slow` | 200 headers with known body length, then await a gate before sending body. |
| `/delay` | Wait 20 ms before writing complete 200 response. |
| `/retry` | First request 503 with Retry-After 0; subsequent request 200. |
| `/bad` | 400, nonretryable. |
| `/large` | 4,097-byte body, rejected. |
| `/redirect` | 302 to reserved `.invalid`, not followed. |

The `/slow` event enables deterministic pool/cancellation experiments. For read timeout the gate is deliberately left closed until the timeout occurs, rather than hoping that an arbitrary sleep aligns with a test. The server can remain active after a client disconnects, illustrating that stopping local waiting does not stop remote work. Handler counters represent local fixture activity, not authoritative client resource counts. The server lifecycle uses `asyncio.start_server()` with an ephemeral port, owns writers and handler tasks, stops admission then releases/cancels owned handlers, awaits them and checks listener/task/writer state. The client context is nested inside server ownership; its child tasks finish first. The stream reader limit is a buffer/line mechanism, not a general hard bound on all network allocation.

### 9.1 Complete implementation — `socket_lab.py`

```python
"""Disposable HTTP/1.1 fixture: loopback only, fixed routes, no production server."""
import asyncio
from collections import Counter
from contextlib import asynccontextmanager
import statistics

from client_lab import get_local, make_client


class LocalServer:
    def __init__(self):
        self.connections = 0
        self.writers = set()
        self.tasks = set()
        self.errors = []
        self.requests = Counter()
        self.slow_started = asyncio.Event()
        self.release = asyncio.Event()
        self.active = 0
        self.peak = 0
        self.peak_connections = 0

    def connected(self, reader, writer):
        if len(self.writers) >= 4:
            writer.close()
            return
        self.connections += 1
        self.writers.add(writer)
        self.peak_connections = max(self.peak_connections, len(self.writers))
        task = asyncio.create_task(self.handle(reader, writer), name="lab-http-connection")
        self.tasks.add(task)
        task.add_done_callback(self.finished)

    def finished(self, task):
        self.tasks.discard(task)
        if not task.cancelled() and task.exception() is not None:
            self.errors.append(type(task.exception()).__name__)

    async def handle(self, reader, writer):
        try:
            for _ in range(64):
                async with asyncio.timeout(2):
                    header = await reader.readuntil(b"\r\n\r\n")
                    method, path, version = header.split(b"\r\n", 1)[0].split()
                    if method != b"GET" or version != b"HTTP/1.1":
                        break
                    self.requests[path] += 1
                    self.active += 1
                    self.peak = max(self.peak, self.active)
                    try:
                        await self.respond(path, writer)
                    finally:
                        self.active -= 1
        except (asyncio.IncompleteReadError, asyncio.LimitOverrunError,
                ConnectionError, TimeoutError, ValueError):
            # Expected fixture disconnect, malformed request or safety timeout.
            pass
        finally:
            writer.close()
            try:
                await writer.wait_closed()
            except ConnectionError:
                pass
            finally:
                self.writers.discard(writer)

    async def respond(self, path, writer):
        status, body, extra = b"200 OK", b'{"value":7}', b""
        if path == b"/bad":
            status = b"400 Bad Request"
        elif path == b"/retry" and self.requests[path] == 1:
            status, extra = b"503 Service Unavailable", b"Retry-After: 0\r\n"
        elif path == b"/large":
            body = b"x" * 4097
        elif path == b"/redirect":
            status, extra = b"302 Found", b"Location: http://lab.invalid/data\r\n"
        elif path == b"/delay":
            await asyncio.sleep(0.02)
        elif path not in {b"/data", b"/slow", b"/retry"}:
            status = b"404 Not Found"
        head = (b"HTTP/1.1 " + status + b"\r\nContent-Type: application/json\r\n"
                + b"Content-Length: " + str(len(body)).encode() + b"\r\n" + extra + b"\r\n")
        if path == b"/slow":
            writer.write(head)
            await writer.drain()
            self.slow_started.set()
            await self.release.wait()
            writer.write(body)
        else:
            writer.write(head + body)
        await writer.drain()


@asynccontextmanager
async def local_server():
    fixture = LocalServer()
    server = await asyncio.start_server(fixture.connected, "127.0.0.1", 0, limit=4096)
    fixture.server = server
    fixture.port = server.sockets[0].getsockname()[1]
    try:
        yield fixture
    finally:
        server.close()  # Stop accepting before disposing owned handlers.
        fixture.release.set()
        for writer in tuple(fixture.writers):
            writer.close()
        tasks = tuple(fixture.tasks)
        for task in tasks:
            task.cancel()
        await asyncio.gather(*tasks, return_exceptions=True)
        # A task cancelled before its first instruction may not run its finally.
        for writer in tuple(fixture.writers):
            try:
                await writer.wait_closed()
            except ConnectionError:
                pass
            finally:
                fixture.writers.discard(writer)
        await server.wait_closed()
        assert not fixture.writers and not fixture.tasks and not fixture.active
        assert not server.is_serving() and not fixture.errors, fixture.errors


async def batch(client, count, workers):
    """Finite batch; fixed workers, at most 8 inputs and 2 workers."""
    if type(count) is not int or not 0 <= count <= 8:
        raise ValueError("invalid count")
    if type(workers) is not int or not 1 <= workers <= 2:
        raise ValueError("invalid worker count")
    results = [None] * count
    elapsed = [0.0] * count
    loop = asyncio.get_running_loop()
    # Loop-owned counter: no await between read and increment.
    next_index = 0

    async def worker():
        nonlocal next_index
        while next_index < count:
            index = next_index
            next_index += 1
            start = loop.time()
            results[index] = await get_local(client, "/delay")
            elapsed[index] = (loop.time() - start) * 1000

    start = loop.time()
    async with asyncio.timeout(2):
        async with asyncio.TaskGroup() as group:
            for _ in range(min(count, workers)):
                group.create_task(worker())
    return results, elapsed, (loop.time() - start) * 1000


async def main():
    async with local_server() as fixture:
        async with make_client(port=fixture.port) as client:
            print("first two responses:", await get_local(client, "/data"),
                  await get_local(client, "/data"))
            print("connections after sequential reuse:", fixture.connections)
            print("retry response:", await get_local(client, "/retry", uniform=lambda a, b: 0))
            print("retry route calls:", fixture.requests[b"/retry"])
        print("client closed:", client.is_closed)
    print("server closed:", not fixture.server.is_serving(), "handlers:", len(fixture.tasks),
          "writers:", len(fixture.writers))

    # Warm client with one request, then alternate measurement order. Fresh
    # fixture/client per trial so neither configuration inherits the other pool.
    samples = {1: [], 2: []}
    for repetition in range(5):
        for workers in ((1, 2) if repetition % 2 == 0 else (2, 1)):
            async with local_server() as fixture:
                async with make_client(port=fixture.port) as client:
                    assert await get_local(client, "/data") == {"value": 7}
                    result, latency, duration = await batch(client, 6, workers)
                    assert result == [{"value": 7}] * 6
                    samples[workers].append(duration)
                    print(f"workers={workers} trial={repetition+1} batch_ms={duration:.3f} "
                          f"request_median_ms={statistics.median(latency):.3f} "
                          f"connections={fixture.connections} peak_handlers={fixture.peak}")
    for workers, values in samples.items():
        median = statistics.median(values)
        print(f"workers={workers} median_ms={median:.3f} min={min(values):.3f} "
              f"max={max(values):.3f} jobs_per_sec={6000/median:.3f}")


if __name__ == "__main__":
    asyncio.run(main())
```

### 9.2 Execution trace, invariants and measurements

On `/data`, first request opens a connection and receives a framed response. The response stream is fully consumed, so the second request can use the same connection. The server observed one accepted connection after two requests. The `/retry` route returns a 503 once, and the next request succeeds. We do not assert that the failed response connection is reused because it was not fully consumed.

The benchmark uses a finite shared loop-owned index; `next_index` read/increment has no await between them and all workers belong to the same event loop. Do not move this operation across threads or add an await inside the read/modify/write without revisiting ownership. Each worker writes to a distinct result slot. An unexpected failure aborts the batch through TaskGroup; it is not a partial success. On large or streaming workloads replace the finite arrays with explicit bounded input/output queues and incremental sink. A count of zero creates no workers, returns empty arrays, and does not perform requests.

The batch timer starts after validation and arrays, before the deadline scope and task creation. The per-job timer starts after the worker claims an index. Initial warm-up is excluded for both modes; the second connection may open during two-worker timing. The benchmark uses a fresh server/client for each trial, with alternating ordering. It includes debug instrumentation overhead. Do not claim hard real-time timing or external throughput from this comparison.

```text
first two responses: {'value': 7} {'value': 7}
connections after sequential reuse: 1
retry response: {'value': 7}
retry route calls: 2
client closed: True
server closed: True handlers: 0 writers: 0
```

Actual recorded batch results (milliseconds, equivalent six-job workload):

| Trial | 1 worker batch | 2 worker batch | 1 worker median job | 2 worker median job |
|---:|---:|---:|---:|---:|
| 1 | 138.292 | 79.928 | 22.804 | 25.245 |
| 2 | 140.065 | 76.475 | 23.100 | 25.208 |
| 3 | 139.467 | 77.905 | 22.993 | 25.588 |
| 4 | 147.646 | 81.357 | 23.908 | 25.471 |
| 5 | 158.574 | 85.492 | 23.473 | 28.485 |
| Median batch | 140.065 | 79.928 | — | — |
| Minimum batch | 138.292 | 76.475 | — | — |
| Maximum batch | 158.574 | 85.492 | — | — |
| Jobs/s from median batch | 42.837 | 75.067 | — | — |

All result arrays matched six copies of `{"value":7}`. The server recorded one/two accepted connections and one/two peak active handlers in the corresponding trials. The first two connections are counted including warm-up; observed peak activity is server-side. This comparison establishes local waiting overlap with the same completed workload. It does not establish a CPU speedup, stable p99, production throughput, HTTPS performance or actual rate quota compliance. Individual job latency was higher in the two-worker samples despite the batch finishing earlier. Measure before deciding whether throughput or per-request latency is the priority.

**Guided task:** sketch a timeline for the one-connection pool test: worker A holds a connection awaiting the `/slow` body; worker B starts `/data`; its pool timer expires before it obtains a connection; no `/data` request reaches the fixture; release A, then B's new operation succeeds using the freed connection. Contrast this with a server 503, where the server actually received the request. **Acceptance:** two sequential responses use one connection; retry route exactly two calls; batch results/latencies have correct sizes; server peak handlers within worker count and tracked connection peak within two for the tested fixture; listener stops and owned tasks/writers empty. Do not use `qsize` or private HTTPX pool attributes as a correctness oracle. The local server counters and externally observable outcomes are the evidence.

## 10. Guided Lab C — deterministic automated verification

**Difficulty:** intermediate–advanced. **Purpose:** verify normal, boundary, invalid, failure and cancellation scenarios without using live services. **Tools:** `unittest.IsolatedAsyncioTestCase`, `MockTransport`, events, `asyncio.timeout`, actual localhost fixture. Every case owns its own client; fixture state is isolated. The test runner checks unfinished tasks before its own final cleanup. Avoid sleeps for coordinating event arrival; real timeout expiry and deliberate synthetic delay are separate tests. Ensure every background child has an owner and every blocked event is released or the task cancelled in `finally`.

### 10.1 Complete implementation — `test_http_lab.py`

```python
import asyncio
from datetime import datetime, timezone
import unittest

import httpx
from client_lab import BodyLimitError, Bytes, InvalidPayload, get_local, make_client, retry_after
from socket_lab import batch, local_server


class HTTPTests(unittest.IsolatedAsyncioTestCase):
    async def asyncTearDown(self):
        # Allow already scheduled completion callbacks to run; no arbitrary sleep.
        await asyncio.sleep(0)
        self.assertEqual([t.get_name() for t in asyncio.all_tasks()
                          if t is not asyncio.current_task() and not t.done()], [])

    async def test_mock_connect_recovery_and_exhaustion(self):
        for failures in (0, 1, 3):
            with self.subTest(failures=failures):
                calls, delays = [], []

                async def handler(request):
                    calls.append(request.url)
                    if len(calls) <= failures:
                        raise httpx.ConnectError("synthetic", request=request)
                    return httpx.Response(200, stream=Bytes(b'{"value":7}'))

                async def sleep(delay):
                    delays.append(delay)

                async with make_client(mock=handler) as client:
                    if failures == 3:
                        with self.assertRaises(httpx.ConnectError):
                            await get_local(client, "/data", sleep=sleep, uniform=lambda a, b: b)
                    else:
                        self.assertEqual(await get_local(client, "/data", sleep=sleep,
                                                         uniform=lambda a, b: b), {"value": 7})
                self.assertTrue(client.is_closed)
                self.assertEqual(len(calls), min(failures+1, 3))
                self.assertEqual(delays, [0.01, 0.02][:min(failures, 2)])

    async def test_connect_timeout_injected(self):
        calls = 0

        async def handler(request):
            nonlocal calls
            calls += 1
            raise httpx.ConnectTimeout("injected", request=request)

        async with make_client(mock=handler) as client:
            with self.assertRaises(httpx.ConnectTimeout):
                await get_local(client, "/data", attempts=2, uniform=lambda a, b: 0)
        self.assertEqual(calls, 2)

    async def test_nonretry_status(self):
        for status in (302, 400, 401, 403, 404, 500):
            with self.subTest(status=status):
                calls = []

                async def handler(request):
                    calls.append(request.url)
                    return httpx.Response(status, headers={"Location": "http://elsewhere.invalid"})

                async with make_client(mock=handler) as client:
                    with self.assertRaises(httpx.HTTPStatusError):
                        await get_local(client, "/data")
                self.assertEqual(len(calls), 1)

    async def test_retry_after_and_status(self):
        calls, delays, bodies = [], [], []

        async def handler(request):
            calls.append(request.url)
            stream = Bytes(b'{"value":7}')
            bodies.append(stream)
            return httpx.Response(429 if len(calls) == 1 else 200,
                                  headers={"Retry-After": "0"}, stream=stream)

        async def sleep(delay):
            self.assertTrue(bodies[-1].closed)  # close before sleeping
            delays.append(delay)

        async with make_client(mock=handler) as client:
            self.assertEqual(await get_local(client, "/data", sleep=sleep,
                                             uniform=lambda a, b: b), {"value": 7})
        self.assertEqual(len(calls), 2)
        self.assertEqual(delays, [0.01])
        self.assertTrue(all(b.closed for b in bodies))

    async def test_status_exhaustion_and_long_retry_after(self):
        for header, expected in (("0", 3), ("60", 1), ("malformed", 1), ("9"*128, 1)):
            with self.subTest(header=header):
                calls = []

                def handler(request):
                    calls.append(request.url)
                    return httpx.Response(503, headers={"Retry-After": header})

                async with make_client(mock=handler) as client:
                    with self.assertRaises(httpx.HTTPStatusError):
                        await get_local(client, "/data", uniform=lambda a, b: 0)
                self.assertEqual(len(calls), expected)

    def test_retry_after_parser(self):
        now = datetime(2026, 1, 1, tzinfo=timezone.utc)
        for header, expected in ((None, None), ("2", 2), ("-1", None), ("bad", None),
                                 ("Thu, 01 Jan 2026 00:00:03 GMT", 3),
                                 ("Wed, 31 Dec 2025 23:59:59 GMT", 0)):
            with self.subTest(header=header):
                self.assertEqual(retry_after(header, now=now), expected)

    async def test_body_limit_and_schema(self):
        valid = b'{"value":7}'
        cases = [(valid+b' '*(4096-len(valid)), {}, None),
                 (valid+b' '*(4097-len(valid)), {}, BodyLimitError),
                 (b'{"value":true}', {}, InvalidPayload),
                 (b'broken', {}, InvalidPayload),
                 (valid, {"Content-Encoding": "gzip"}, InvalidPayload)]
        for payload, headers, error in cases:
            with self.subTest(length=len(payload), error=error):
                body = Bytes(payload)
                calls = []

                def handler(request):
                    calls.append(request.url)
                    return httpx.Response(200, headers=headers, stream=body)

                async with make_client(mock=handler) as client:
                    if error:
                        with self.assertRaises(error):
                            await get_local(client, "/data")
                    else:
                        self.assertEqual(await get_local(client, "/data"), {"value":7})
                self.assertTrue(body.closed and client.is_closed)
                self.assertEqual(len(calls), 1)

    async def test_invalid_input_never_calls_transport(self):
        def handler(request):
            self.fail("invalid input reached transport")

        async with make_client(mock=handler) as client:
            for path, kwargs in (("https://elsewhere.invalid", {}), ("//elsewhere.invalid", {}),
                                 ("/data?x=1", {}), ("/data", {"attempts": 0}),
                                 ("/data", {"attempts": True}), ("/data", {"budget": 0}),
                                 ("/data", {"budget": float("nan")})):
                with self.subTest(path=path, kwargs=kwargs), self.assertRaises(ValueError):
                    await get_local(client, path, **kwargs)

    async def test_retry_budget(self):
        calls = []

        def handler(request):
            calls.append(request.url)
            raise httpx.ConnectError("synthetic", request=request)

        async with make_client(mock=handler) as client:
            with self.assertRaises(TimeoutError):
                await get_local(client, "/data", budget=0.005, uniform=lambda a, b: b)
        self.assertEqual(len(calls), 1)

    async def test_mock_cancel_stream(self):
        started = asyncio.Event()
        body_closed = asyncio.Event()

        class Pending(httpx.AsyncByteStream):
            async def __aiter__(self):
                started.set()
                await asyncio.Event().wait()
                yield b""

            async def aclose(self):
                body_closed.set()

        async with make_client(mock=lambda r: httpx.Response(200, stream=Pending())) as client:
            async with asyncio.timeout(2):
                task = asyncio.create_task(get_local(client, "/data"))
                try:
                    await started.wait()
                    task.cancel()
                    with self.assertRaises(asyncio.CancelledError):
                        await task
                finally:
                    if not task.done():
                        task.cancel()
                    await asyncio.gather(task, return_exceptions=True)
            self.assertTrue(body_closed.is_set())
        self.assertTrue(client.is_closed)

    async def test_mock_other_network_failures_not_retried(self):
        for kind in (httpx.ReadTimeout, httpx.WriteTimeout, httpx.PoolTimeout,
                     httpx.RemoteProtocolError):
            with self.subTest(kind=kind):
                calls = []

                def handler(request):
                    calls.append(request.url)
                    raise kind("synthetic", request=request)

                async with make_client(mock=handler) as client:
                    with self.assertRaises(kind):
                        await get_local(client, "/data")
                self.assertEqual(len(calls), 1)

    async def test_cancel_during_backoff(self):
        entered = asyncio.Event()
        calls = []

        def handler(request):
            calls.append(request.url)
            raise httpx.ConnectError("synthetic", request=request)

        async def sleep(delay):
            entered.set()
            await asyncio.Event().wait()

        async with make_client(mock=handler) as client:
            task = asyncio.create_task(get_local(client, "/data", sleep=sleep))
            try:
                async with asyncio.timeout(2):
                    await entered.wait()
                    task.cancel()
                    with self.assertRaises(asyncio.CancelledError): await task
            finally:
                if not task.done(): task.cancel()
                await asyncio.gather(task, return_exceptions=True)
        self.assertEqual(len(calls), 1)

    def test_factory_validation(self):
        for kwargs in ({}, {"port":0}, {"port":True}, {"port":65536},
                       {"port":1234,"connections":3}, {"port":1234,"read":0},
                       {"port":1234,"pool":float("inf")},
                       {"port":1234,"mock":lambda r: None}):
            with self.subTest(kwargs=kwargs), self.assertRaises(ValueError):
                make_client(**kwargs)

    async def test_socket_reuse_and_retry(self):
        async with local_server() as fixture:
            async with make_client(port=fixture.port) as client:
                for _ in range(2):
                    self.assertEqual(await get_local(client, "/data"), {"value":7})
                self.assertEqual(fixture.connections, 1)
                self.assertEqual(await get_local(client, "/retry", uniform=lambda a,b:0), {"value":7})
                self.assertEqual(fixture.requests[b"/retry"], 2)
            self.assertTrue(client.is_closed)
        self.assertFalse(fixture.server.is_serving())
        self.assertEqual(len(fixture.writers), 0)
        self.assertEqual(len(fixture.tasks), 0)

    async def test_socket_read_timeout(self):
        async with local_server() as fixture:
            async with make_client(port=fixture.port, read=0.03) as client:
                with self.assertRaises(httpx.ReadTimeout):
                    await get_local(client, "/slow")
                self.assertTrue(fixture.slow_started.is_set())
                self.assertEqual(fixture.requests[b"/slow"], 1)
                fixture.release.set()
                self.assertEqual(await get_local(client, "/data"), {"value":7})

    async def test_socket_pool_timeout(self):
        async with local_server() as fixture:
            async with make_client(port=fixture.port, connections=1, read=0.9, pool=0.03) as client:
                task = asyncio.create_task(get_local(client, "/slow"))
                try:
                    async with asyncio.timeout(2):
                        await fixture.slow_started.wait()
                        with self.assertRaises(httpx.PoolTimeout):
                            await get_local(client, "/data")
                        self.assertEqual(fixture.requests[b"/data"], 0)
                        fixture.release.set()
                        self.assertEqual(await task, {"value":7})
                    self.assertEqual(await get_local(client, "/data"), {"value":7})
                    self.assertEqual(fixture.connections, 1)
                finally:
                    fixture.release.set()
                    if not task.done(): task.cancel()
                    await asyncio.gather(task, return_exceptions=True)

    async def test_socket_deadline(self):
        async with local_server() as fixture:
            async with make_client(port=fixture.port, read=0.9) as client:
                with self.assertRaises(TimeoutError):
                    await get_local(client, "/slow", budget=0.08)
                self.assertTrue(fixture.slow_started.is_set())
                self.assertEqual(fixture.requests[b"/slow"], 1)
                fixture.release.set()

    async def test_socket_cancel(self):
        async with local_server() as fixture:
            async with make_client(port=fixture.port, read=0.9) as client:
                task = asyncio.create_task(get_local(client, "/slow"))
                try:
                    async with asyncio.timeout(2):
                        await fixture.slow_started.wait()
                        task.cancel()
                        with self.assertRaises(asyncio.CancelledError): await task
                    # The server coroutine has NOT been stopped by client cancellation.
                    self.assertEqual(fixture.active, 1)
                finally:
                    fixture.release.set()
                    if not task.done(): task.cancel()
                    await asyncio.gather(task, return_exceptions=True)
                self.assertEqual(await get_local(client, "/data"), {"value":7})

    async def test_socket_nonretry_and_limit(self):
        async with local_server() as fixture:
            async with make_client(port=fixture.port) as client:
                for path, kind in (("/bad", httpx.HTTPStatusError),
                                   ("/redirect", httpx.HTTPStatusError), ("/large", BodyLimitError)):
                    with self.subTest(path=path), self.assertRaises(kind):
                        await get_local(client, path)
                    self.assertEqual(fixture.requests[path.encode()], 1)
                self.assertEqual(await get_local(client, "/data"), {"value":7})
                self.assertEqual(fixture.requests[b"/data"], 1)

    async def test_batch_bounds(self):
        for count in (0, 1, 8):
            for workers in (1, 2):
                with self.subTest(count=count, workers=workers):
                    async with local_server() as fixture:
                        async with make_client(port=fixture.port) as client:
                            result, latency, duration = await batch(client, count, workers)
                            self.assertEqual(result, [{"value":7}]*count)
                            self.assertEqual(len(latency), count)
                            self.assertGreaterEqual(duration, 0)
                            self.assertLessEqual(fixture.peak, workers)
                            self.assertLessEqual(fixture.peak_connections, 2)
                            self.assertEqual(fixture.requests[b"/delay"], count)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

### 10.2 Test matrix and interpretation

| Test family | Transport | What proves the contract |
|---|---|---|
| Success, connect failure recovery and exhaustion | Mock | Exact response, calls and injected delays |
| ConnectTimeout and other network exception classification | Mock | Injected exception classes and attempt counts; no actual phase timeout |
| 429/503, 302/400/etc., malformed/long Retry-After | Mock | Retry/nonretry decisions, closed error stream before wait |
| Retry-After parser | Pure function | Fixed UTC date, integer delay, missing/malformed values |
| 4,096 vs 4,097 bytes, invalid schema, unexpected encoding | Mock | Boundary and error classes, response close flag |
| Invalid inputs | Mock | Invalid target/attempt/budget never reaches transport |
| Deadline feasibility before retry | Mock | One call and TimeoutError when next delay does not fit |
| Cancellation in streamed body and retry sleep | Mock | Explicit start event, propagated cancellation, body closure or no second attempt |
| Reuse and actual 503 | Socket | Server connection/request counters |
| Read timeout | Socket | Headers arrived, body withheld, ReadTimeout, subsequent successful request |
| Pool timeout | Socket | Only connection occupied, PoolTimeout, no second request reached server, recovery |
| Overall deadline | Socket | 80 ms job deadline earlier than 900 ms phase read timeout |
| Client cancellation | Socket | Cancellation propagated, server work still active, release, recovery |
| 400/302/large body | Socket | One attempt for each, valid subsequent request |
| 0/1/8 jobs × 1/2 workers | Socket | Correct results and exact counts, active and connection limits |
| Factory validation | Pure function | Invalid construction arguments rejected |

The included test suite ran 20 test methods successfully. Subtests cover multiple failure types, response lengths and 6 batch configurations; do not confuse method count with subtest count. All tests check real observable results; they do not simply call the code. Actual connect/write timeouts, TLS verification on a live handshake, remote network loss, DNS and HTTP/2 remain untested. MockTransport does not model actual pool acquisition, DNS, socket timeouts or memory allocated by decoding. A fake timeout raised by a handler is policy evidence, not proof that a configured timer expired. A loopback server tests real socket behavior under local controlled conditions, not the Internet.

### 10.3 Test integrity and negative control

A useful negative control intentionally breaks one property in a disposable copy while keeping the tests unchanged. Change only the `> MAX_BODY` check to `> MAX_BODY + 1` in a copy of `client_lab.py`. The valid 4,097-byte JSON padding fixture should no longer raise the expected BodyLimitError; the socket oversized invalid JSON body should instead raise InvalidPayload. The unchanged suite must reject both cases (one assertion failure and one unexpected error were observed). Restore original by using a clean copy and rerun; 20 tests should pass. Do not weaken a test, delete assertions, alter expected values to the mutated behaviour or claim a pass based on test execution alone. Inspect the actual traceback and explain which contract is violated. If a mutation passes, investigate whether it is equivalent or the oracle is weak, then add a meaningful independent test before declaring verification.

### 10.4 Evidence and resource checks

`client.is_closed` proves the client reports its logical close state. Mock close flags prove the fixture's `aclose` was called. Socket tests assert server listener not serving, tracked handler set and writer set empty, and active count zero. `asyncTearDown` checks unfinished tasks before the runner's final teardown. These are meaningful scoped checks but not proof that every OS descriptor or native allocation is reclaimed across arbitrary failures. The fixture's overflow connection branch, repeated cancellation, cleanup exception injection, server task cancelled before entry and hard watchdog expiry have not been forced; the normal fixture paths are bounded and tested. More comprehensive OS descriptor/leak checks, repeated startup/shutdown and escalation are owned by 19.15. A `ResourceWarning` is a diagnostic symptom; absence of warnings is not proof of absence of leaks. Use isolated subprocesses for reproducibility and do not assert process-wide counts in a shared test environment.

## 11. Failure analysis and systematic debugging

Start with a reproducible case and a typed failure classification. Do not turn every symptom into an increased timeout or additional retries.

| Symptom | Likely boundary | Investigate | Corrective decision |
|---|---|---|---|
| `ConnectError` | DNS, route, refused connection, TLS/config | Confirm authorized endpoint and underlying cause, inspect test fixture startup | Fix permanent cause; bounded retry only if known transient and safe |
| `ConnectTimeout` | Establishment | Phase settings, route, server acceptance | Confirm network/endpoint; don't disable verification |
| `ReadTimeout` | Header/body data wait | Does the server send bytes? Is a stream stalled? | Apply phase and overall deadline; close response; classify side-effect risk |
| `WriteTimeout` | Request body transfer | Payload size, receiver capacity, transport | Bound uploads; no blind replay of unknown writes |
| `PoolTimeout` | Local connection availability | Outstanding streams, connection cap, worker concurrency, pool wait | Close streams, bound admission; avoid retry storm |
| HTTP 429 | Provider quota | Retry-After, attempts per time, token limits | Honor quota and delay; reduce rate; avoid synchronized retry |
| HTTP 503 | Service availability | Server overload, Retry-After, health | Bounded transient policy, circuit breaking or deferral if appropriate |
| HTTP 401/403 | Authentication/authorization | Approved credential scope and policy | Correct authorization, do not retry blindly or print secrets |
| 2xx but parse failure | Response contract | Size, encoding, schema and actual content type | Reject malformed data; don't pretend empty result is success |
| Client cancelled but server still active | Distributed ownership | Confirm request ID and remote outcome | Reconcile; don't claim remote rollback |
| Unexpected pending task at exit | Lifetime ownership | Task names, traceback and child scopes | Await/cancel owned tasks, close client after teardown |
| Latency rises with more workers | Bottleneck/queue | Batch goodput, phase metrics, service latency | Reduce concurrency/rate or remove bottleneck only with measurements |

For debugging, run one test method using `python -X dev -m unittest -v test_http_lab.HTTPTests.test_socket_pool_timeout`. Reconstruct the timeline: expected first request started, only connection occupied, second call timed out waiting for acquisition, server counted zero second calls, release, follow-up success. If it fails, check the gate and fixture cleanup before retrying. A transport mock that immediately raises PoolTimeout cannot establish real pool saturation. For actual socket debugging do not capture external traffic or print sensitive payloads. Asyncio debug mode can show slow callbacks or unobserved task errors; it introduces instrumentation overhead. Avoid logging full exception objects to external sinks because URLs and body details can contain secrets; prefer allowlisted fields such as synthetic route name, attempt count, exception class, status, elapsed time and result code.

If the server cannot bind to localhost, do not replace it with a public endpoint; run the mock cases explicitly, e.g. `python -m unittest -v test_http_lab.HTTPTests.test_mock_connect_recovery_and_exhaustion`, and report missing socket evidence. If `httpx` import fails, verify activated environment and package provenance. If a `RuntimeError` reports closed stream or consumed content, inspect whether the response was buffered before raw iteration or whether it is being accessed after its scope. If results unexpectedly stall, check for synchronous I/O, no available connection and cleanup ordered incorrectly. If a retry occurs after cancellation, inspect broad exception handling, shield usage and lifetime boundaries. Never hide a failure by replacing it with an empty successful response.

## 12. Production architecture, applications and trade-offs

### 12.1 Build a bounded service integration

Use a single owning application lifespan per client policy/endpoint grouping; initialize configuration and approved credentials at startup, close admission on shutdown, await tasks/worker group and then close client. Separate independent provider pools when isolation matters (bulkhead), since one saturated downstream should not starve unrelated services. Enforce request and token rate quotas at attempt admission, queue item and byte bounds, per-job absolute deadline, retry budget, response limit, result sink and explicit status reporting. For large streams use a bounded incremental parser; do not keep the complete body unless a known contract makes it safe. If an independent operation fails, decide fail-fast versus typed partial result before implementing. Unknown errors should propagate, not be normalized into an expected missing result. A circuit breaker or delayed retry queue can prevent overload amplification; this lesson explains the design boundary, not a production implementation.

```text
trusted inputs -> validate -> bounded admission -> fixed workers
      -> remaining deadline + rate/token budget -> provider-specific pool
      -> attempt -> classify -> close stream -> bounded retry (if allowed)
      -> typed outcome -> bounded sink / durable record
shutdown: stop admission -> drain or cancel -> await workers -> close clients
```

A semaphore counts holders; a pool counts connections; a rate limiter counts attempts over time; a deadline counts elapsed duration. Define a distinct measurement for each. When multiple worker processes each create two-connection pools, total service connections can scale with the number of processes, not remain two globally. Coordinate service-wide quotas at the appropriate layer. The maximum number of local job attempts is N×A, but the external service may have its own retry or fan-out behavior. Build observability around original jobs vs attempts, failure category, in-flight requests, pool wait, queue wait, service latency, result bytes, timeout counts and goodput. Report resource metrics as actual measurements, not inferred by an API setting.

### 12.2 Applications across the engineering discipline

| Domain | Example decision |
|---|---|
| Backend/software engineering | Reuse client for service fan-out, allocate request-wide deadline, propagate cancellations and define partial result policy. |
| Data engineering | Paginated ingestion with bounded queue/sink, per-page retry contract and checkpointing; avoid duplicate ingestion. |
| Distributed systems | Treat lost response as unknown state; reconcile request ID, use idempotency and retry budgets rather than assume exactly-once. |
| DevOps / SRE | Observe pool contention and error rate; avoid synchronized retries; test shutdown and resource cleanup before rollout. |
| ML Engineering | Collect feature metadata asynchronously; delegate CPU-heavy parsing/inference separately; bound model result size. |
| MLOps | Batch metadata and model registry requests, distinguish service outage from local pool saturation; preserve audit context. |
| Generative AI / RAG | Bound document fetches, close streams early, respect provider rate/token budgets; do not assume cancellation stops token charges. |
| Agentic AI | Tool invocation can cause side effects; explicit idempotency/reconciliation policy and per-tool deadlines; don't automatically replay writes. |
| AI infrastructure | Provider-specific clients, concurrency/rate/cost budgets and bounded retry amplification; measure successful work per unit cost rather than request count alone. |

### 12.3 Compatibility and engineering decisions

CPython 3.13 is the curriculum baseline. `asyncio.TaskGroup` and `asyncio.timeout_at` arrived in 3.11; the examples use no 3.14-only syntax. HTTPX version is pinned for reproduction, not presented as latest. HTTPX supports async operation in supported async backends, but these examples deliberately use asyncio. Different versions, free-threaded interpreters, OS socket timing, certificate stores, local firewall and container policies can alter behavior; test them before declaring compatibility. The code uses an IPv4 loopback literal and a fixed HTTP/1.1 fixture; there is no DNS, TLS handshake, proxy or HTTP/2 experiment. Do not replace `verify=True` with `False` to make production certificates work. The server is not a standards-complete HTTP parser; choose a mature authorized framework for integration testing outside this lab. Avoid extra dependencies until they address a measured need; an approved retry library can implement equivalent policy but must preserve the application's safety and deadline contract.

## 13. Common misconceptions and design review

| Misconception | Correct engineering reasoning |
|---|---|
| `async def` automatically makes a blocking HTTP library nonblocking | Awaiting genuine async I/O or using a bounded offload adapter matters. |
| One `AsyncClient` per call is safer | It can discard connection reuse and create connection churn; own a shared client carefully. |
| `max_connections=2` means 2 requests/s | Connections are simultaneous resource slots, not time-window quota. |
| Read timeout is total timeout | It bounds waits for incoming data, while a separate deadline bounds the cooperative job scope. |
| Three retries means three attempts | Three retries normally follow the original attempt; this lab specifies three total attempts. |
| Any network error is transient | Certificate or configuration errors may persist; classify before retry. |
| A failed status automatically raises | Call `raise_for_status()` or handle status explicitly. |
| 2xx guarantees usable data | Size, encoding and schema must be checked. |
| `Content-Length` proves total memory | It is metadata, often encoded, and may be absent; enforce actual streamed byte limits. |
| Closing a response guarantees connection reuse | Interrupted/unread streams may close their connection instead. |
| Mock transport validates pooling and network timing | It bypasses actual socket transport; use loopback tests for those properties. |
| Cancelled task means remote request never completed | Local cancellation is not remote rollback. |
| Faster batch proves all requests individually faster | Measure individual latency and goodput separately. |
| `trust_env=False` is complete SSRF protection | It is one routing control; enforce a full authorization/egress policy separately. |

Review the sample code as an engineer: name the owner of each task, stream, client, listener and writer. State the maximum configured resource counts and which counters verify them. Identify any untested path or unverified assumption. If you cannot explain why a 503 response is closed before backoff, trace the `async with` exit and exception handler again.

## 14. Independent practical exercises

These exercises are deliberately not fully solved. Use the same CPython 3.13 environment, pinned HTTPX, trusted fixture owner, fixed loopback routes or in-process mocks, no external requests, no paid services, and the 20-second outer watchdog. Run each exercise in a disposable copy. A larger task count is not a goal. For all exercises retain code, exact commands, environment/dependency versions, expected and actual results, failure traces, cleanup evidence and a short explanation of your design trade-off. Test normal, boundary, invalid and failure scenarios; never modify tests simply to make an incorrect implementation pass. If using AI assistance, first write the contract and independent tests yourself, then explain and modify the code unaided. The following common acceptance conditions apply: no arbitrary target, no credential exposure, explicit finite admission/attempt/size/deadline limits, actual outcomes distinguished from predictions, cancellation propagated, and no unfinished owned tasks or open owned fixture resources after normal/controlled failure paths.

### Exercise 1 — Read-only metadata collector (beginner–intermediate)

**Purpose:** apply status, response schema, retries, and deterministic close contracts. **Prerequisites:** Labs A/C, HTTP methods and status. **Problem:** design `fetch_metadata(client, route, *, budget, attempts)` for two fixed synthetic record routes (add a fixture-only literal route, never accept URL). Use `MockTransport` with finite scripted responses. **Input/output:** return validated `{"value": int}` or a typed failure, not an empty success. Max two active operations, 3 attempts each, 4,096 bytes, 1 s job budget. **Workload:** I/O wait simulation. **Implementation guidance:** start with one happy path, then explicit error classification, then injected sleep and deterministic jitter. Draw request→classify→close→retry flow before coding. **Normal/boundary/failure:** success; two failures then success; exhausted attempts; 429 with Retry-After 0 and 60; 400; invalid JSON; 4,096/4,097 bytes; invalid target; cancellation in backoff. **Hints:** (1) Count actual calls in handler. (2) Leave response scope before sleep. (3) Use a closure flag on the test stream. **Acceptance:** exact attempts and delays, valid result, no network requests, close observed, no suppressed cancellation. No speedup claim is required; measure calls and elapsed scope for diagnostics. Submit a short explanation of how a POST idempotency contract would differ, without implementing external writes.

### Exercise 2 — Pool saturation and deadline investigation (intermediate)

**Purpose:** distinguish network-phase timeouts from overall deadline. **Prerequisites:** Lab B/C, File 19.09. **Problem:** implement a test harness that holds one connection with `/slow`, starts a second request and compares a one-connection pool to two connections. Use the fixture's gate, not sleep-based scheduling. **Inputs:** connection cap 1 or 2, pool timeout 30 ms, read timeout 900 ms, total budget 80–1,000 ms. **Outputs:** report typed exception or result and server request count. **Tasks:** caller owns group, first child owns slow response, second owns new request; fixture owner releases gate on every path. **Baseline:** one connection and blocked read; alternative two connections with same workload. Capture monotonic elapsed duration but assert states/types rather than exact time; record at least three repeat observations if comparing time, note variation. **Failure cases:** pool expiry, read expiry with smaller read cap, overall deadline earlier than read cap, external cancellation, invalid limit. **Hints:** (1) Wait for `slow_started`. (2) Assert `/data` count before releasing the gate. (3) Compare which exception is raised and why. **Acceptance:** with one connection the second request raises PoolTimeout and reaches no server handler; with two and adequate budget the second succeeds while first remains held; client and server clean up, first task is explicitly awaited. State which real TCP behaviors and untested phases remain.

### Exercise 3 — Bounded retrieval pipeline with explicit partial outcomes (intermediate–advanced)

**Purpose:** combine File 19.11's bounded input/output and File 19.09's task ownership with the HTTP client. **Problem:** stream up to 24 integer job IDs from a lazy generator; map each to an approved synthetic route using a local mapping. Return outcomes through a sink that retains count and sum, plus a bounded diagnostic summary rather than a list of every payload. **Contracts:** input/output capacity 2, workers 3, operation permits 2, max connections 2, 3 attempts per job, 4,096 bytes, 2 s total batch budget; expected `HTTPStatusError` for selected statuses maps to a typed failed/rejected outcome only under a documented policy; unexpected failures abort, cancellation propagates. Count admitted, emitted, failed and abandoned (including worker-held jobs) separately. **Diagram:** source→queue→workers→permit→client→output queue→sink. **Workload:** small local mock/socket jobs; no external endpoints. **Tests:** blocked input/output, slow sink, expected status, fatal worker exception, cancellation while pool wait or output wait, zero jobs, exact upper bound. **Hints:** (1) Keep worker tasks fixed. (2) Do not put a large result list in the sink. (3) Separate acknowledgement from success; drain only after group teardown. **Measurement:** compare equivalent results and queue high-water, peak active handlers and batch duration, not raw memory claims. **Acceptance:** queue/worker/connection limits verified independently, result identities and accounting checked, no false success on fatal errors, all owned resources closed, one deliberate mutation rejected by unchanged tests.

### Exercise 4 — Request budget and retry-amplification design (advanced foundations)

**Purpose:** reason about service integration under quotas and uncertain remote effects. **Problem:** implement a pure policy simulator for a fictional retrieval provider, with no real requests. Input sequence of at most 32 synthetic outcomes, request deadline, max attempts, allowed request-attempt rate, and deterministic random sequence. Produce an auditable attempt schedule or explicit stop reason. Use fake monotonic time to avoid sleeping. **Requirements:** enforce max attempts, bounded backoff, non-shortened valid Retry-After, deadline feasibility, a simple rate limit whose exact window semantics you define; distinguish a safe GET from a side-effectful POST with unknown outcome. For POST return an unknown/reconciliation state unless a documented fictional idempotency contract authorizes another attempt. Do not implement real billing or payment. **Baseline:** naive policy calculation on paper; compare retry count and rejected cases under the bounded policy, no uncontrolled naive loop. **Failure scenarios:** 429 with large hint, clock/date parse error, exhausted budget, invalid rate, repeated transient failures, duplicate job ID, cancellation before next attempt. **Hints:** (1) Use one original deadline, not a new budget per attempt. (2) Count attempts against quota. (3) Use an independent expected schedule and property checks on maximum attempts. **Acceptance:** no scheduled attempt beyond deadline or rate limit, never retry an unknown side effect without the stipulated contract, every stop reason explicit, tests include at least one independently designed boundary case and one mutation. Explain the architecture as if reviewing it with an SRE: what would need separate evidence for production deployment?

## 15. Knowledge assessment, evidence and mastery gate

Answer the following without consulting generated code first. Then verify against the lesson and executed evidence. Keep your original answers and corrections.

1. Draw the client/transport/pool/socket/event-loop flow and explain the suspension points.
2. Why can two HTTP requests use one TCP connection in sequence? Why might a partially consumed response require a new connection?
3. Explain the four HTTPX timeouts using a concrete symptom for each.
4. If a server emits one chunk every 100 ms and read timeout is 150 ms, can the overall operation last many seconds? How would you limit it?
5. Distinguish TimeoutError from httpx.ReadTimeout and external CancelledError.
6. With three total attempts, 10 ms base and full jitter, what is the maximum client-generated backoff before the last attempt without server hints?
7. Why must an error response close before retry sleep?
8. What should happen if Retry-After is 60 seconds and the overall budget is 1 second?
9. Why should a permanent certificate validation error not be retried as if it were transient? Why not set verify=False?
10. How can a provider still execute an operation after local cancellation? Describe a reconciliation contract.
11. Distinguish task count, active operation permits, connection cap, request rate, tokens and response buffer size.
12. Why does a 4,096-byte application buffer not guarantee 4,096 bytes of process memory? What changes with compressed bodies?
13. Which results are evidence from MockTransport and which require actual loopback TCP? What remains untested?
14. Given 140.065 and 79.928 ms for equal six-job batches, calculate throughput, speedup and elapsed reduction; explain measurement boundaries.
15. Why can more workers improve batch throughput but worsen per-job median latency? Which metric is relevant for a user-facing service?

Self-check concepts (not substitute for your answers): pooling is lifetime-aware; phase waits are not overall duration; `asyncio.timeout` is cooperative; 30 ms client jitter cap across two retries; close before waiting; respect server hints or stop; classify permanent faults; remote state may be unknown; independent budgets; raw accumulation is not RSS; mocks test policies and local sockets test actual pool/read paths; approximately 1.752×, 42.94%, 42.84 vs 75.07 jobs/s; latency/goodput trade-off.

### Evidence record (local template, not a claim of learner completion)

| Field | Your evidence |
|---|---|
| Date, exact interpreter/build, OS/architecture, CPU and memory limits | |
| HTTPX and resolved dependency versions | |
| Code revision/hash and executed commands | |
| Fixed destination and authorization boundary | |
| Input/worker/connection/attempt/size/deadline settings | |
| Expected and actual results for normal and negative cases | |
| Raw benchmark samples, timing boundaries, median/min/max | |
| Failure traces, actual exception types and attempt counts | |
| Response/client/server closure and unfinished-task checks | |
| Mock vs socket vs theoretical results | |
| Independent modification and unchanged-test retest | |
| Known limitations, unanswered questions and remediation | |

**Proposed mastery gate:** explain at least 12/15 concepts correctly, including all safety-critical questions 3–12; pass the supplied applicable test cases without weakening them; complete Exercises 1–3 with their mandatory bounds, cancellation, rejection and cleanup criteria, and design Exercise 4's policy with independent tests; show one unaided change (e.g. add a safe fixture route and boundary case), run unchanged regression tests and explain the failure/recovery trace. No unresolved safety/correctness defect may be treated as a pass. If socket execution is unavailable, mark that evidence pending and do not claim mastery of actual pooling/timeouts. An approved curriculum gate may supersede this instructional threshold. File generation is not evidence of your mastery. Review any failures, remediate prerequisite gaps, and re-test before moving on.

## 16. Summary and handoff

An asynchronous HTTP client is an owned resource with several independent limits. Reuse it inside a defined lifespan, schedule a bounded number of tasks, apply explicit phase timeouts and a separate deadline, classify failures before retrying, honor server hints, bound response accumulation and close each stream. Local cancellation is not remote rollback. Use mocks for deterministic policy and loopback for actual socket behavior; never turn the lab into uncontrolled external traffic. Measure equivalent work and explain the boundaries, never infer production claims from local samples.

Previous lesson: [12-async-iterators-generators-and-context-managers.md](12-async-iterators-generators-and-context-managers.md).

Next scheduled topic: `15-concurrency-shutdown-cancellation-and-resource-leak-tests.md` (position 16/37, 16/21, same SC05). It extends resource ownership into comprehensive shutdown, accepted/completed/failed/abandoned accounting, repeatable failure teardown and leak-check limitations across execution models. Advance only under the curriculum's applicable review/freeze and learner-readiness requirements.
