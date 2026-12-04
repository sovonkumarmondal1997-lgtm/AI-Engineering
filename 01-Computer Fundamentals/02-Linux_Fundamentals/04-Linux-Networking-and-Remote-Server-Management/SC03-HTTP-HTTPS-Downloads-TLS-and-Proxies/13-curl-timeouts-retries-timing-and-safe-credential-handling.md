# Linux curl: Timeouts, Retries, Timing and Safe Credential Handling

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/` — Stage 1  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/`  
**Lesson:** 13 · Scheduled file 14/57  
**Suggested study time:** 6–8 hours including guided practice, independent exercises and review.

## 1. Purpose, prerequisites and learning outcomes

Imagine an AI inference client submitting a request, waiting several seconds and then reporting a timeout. Did the request never leave the machine? Was the connection established? Did the server finish processing? Will retrying charge for the operation a second time? The word *timeout* alone answers none of these questions. Engineers need to bound execution, identify the stage that failed, classify whether another attempt is safe, measure latency meaningfully and prevent credentials from appearing in diagnostic records.

This lesson completes the foundational request-reliability workflow started in `11-curl-http-methods-headers-and-response-codes.md` and `12-curl-query-parameters-json-body-and-file-downloads.md`. Reuse the following knowledge rather than relearning it here:

| Prerequisite | What you should be able to do |
|---|---|
| Shell basics, streams, quoting and statuses (Module 01) | Preserve arguments, distinguish stdout/stderr and capture a command's exit status immediately |
| Filesystem and permissions (Module 02) | Create an owned private directory, understand mode 0600 and protect data files |
| Text and structured-data processing (Module 03) | Interpret JSON values and verify a response contract |
| SC01 | Distinguish DNS, route selection, IP connectivity and interface state |
| SC02 | Identify an owned listener by endpoint and PID; distinguish TCP connection from service health |
| Lessons 11–12 | Explain methods, HTTP statuses, semantic validation, staged output and safe artifact publication |

If you cannot distinguish curl status 0 from HTTP 200, revisit Lesson 11. If you cannot protect an output file from unintended overwrite, revisit Lesson 12. If `ss` ownership inspection is unfamiliar, revisit Lessons 08–09. Do not compensate for missing skills by granting more privileges or testing unfamiliar endpoints.

By the end you should be able to (1) distinguish connection, transfer, retry-window and overall process deadlines; (2) build a bounded GET-only retry policy; (3) interpret elapsed-time milestones without summing cumulative times; (4) classify transport, HTTP and application failures; (5) explain why repeating an ambiguous POST can repeat effects or charges; (6) send a synthetic authorization header through a restricted file without disclosing its value; and (7) collect minimal reproducible evidence, independently verify outcomes and clean up owned resources. TLS negotiation and peer trust are introduced only at the level required for timing and credential safety; Lesson 15 owns detailed certificate work, Lesson 16 owns proxy configuration, and Lesson 34 owns full API health contracts.

## 2. Internal request lifecycle and deadline boundaries

Curl is a user-space client. Its networking library, libcurl, asks the operating system to resolve names and create sockets, then coordinates connection establishment, optional cryptographic handshakes and application data transfer. A single logical request is not a single packet or a single kernel system call. Even a GET may involve several DNS attempts, connection candidates or packets. A connection reused by a client may skip a new TCP handshake; cached resolution may skip network DNS entirely. This is why application request count, socket count, packet count and billing events must not be equated.

```text
Application / shell
    |
    v
curl + libcurl: policy, timers, request serialization
    |
    +--> resolver (if needed) --> NSS / configured resolver
    |
    +--> socket --> kernel routing --> TCP or other transport
    |
    +--> TLS negotiation / peer verification (HTTPS, as applicable)
    |
    +--> request headers + optional body
    |
    +--> remote queue, processing, dependencies
    |
    +<-- response headers + optional body
    |
    v
transport result + HTTP status + independently validated data
```

An ordinary new HTTPS connection includes the DNS (if needed), TCP and TLS steps. HTTP/3 uses QUIC over UDP instead of an ordinary TCP connection; the simple TCP timing decomposition later in this lesson is not a model for every transport. A proxy may terminate or tunnel a connection; the network endpoint that curl connects to may differ from the application origin. Under HTTP/2, multiplexed streams share one connection. These mechanisms alter the meaning of timing fields and the point at which a failure becomes visible.

### 2.1 Four distinct limits

A deadline determines when a client stops waiting. It does not necessarily terminate remote work.

| Control | Scope | What it does not establish |
|---|---|---|
| `--connect-timeout 2` | Connection establishment, including resolution and required handshakes | Entire request completes in two seconds |
| `--max-time 4` (`-m`) | Maximum duration of one curl transfer attempt | All retries together finish within four seconds |
| `--retry-max-time 5` | Elapsed retry window, beginning before first attempt and including waits | A transfer already started stops at five seconds |
| GNU `timeout -k 1s 12s ...` | Outer process-duration control; sends TERM at limit by default and KILL after grace if needed | Remote processing is canceled, or absolute real-time enforcement under every OS failure |

Both curl time options accept fractional seconds in supported versions; use decimal point, not locale-specific commas. The retry window accepts integer seconds in older curl releases, including the 8.10.x family; consult local help before using fractional values for retry-delay or retry-max-time. A value of zero can remove a timeout or disable a retry restriction depending on the particular option; never generalize zero across options. In particular, zero retry-max-time removes that time gate, while zero retry count disables retries.

If you set connect-timeout to two seconds and max-time to four seconds, a slow connection does not receive an extra four seconds after it connects: connection establishment is part of the per-attempt total. For example, in a hypothetical new connection that finishes connecting at 1.5 seconds, roughly 2.5 seconds remain within the four-second transfer budget. The smaller effective deadline wins when both apply. A connection that establishes promptly can still time out during request upload, waiting for response headers, or downloading a response body. Do not call every code 28 a connection timeout.

```text
Illustrative timeline, no retry
0 s         1.5 s                 4 s
|-----------|----------------------|
 connection     request + wait + body
             < remaining ~2.5 s >
     connection cap: 2 s
|-------------|
|----------------------------------|  transfer cap: 4 s
```

A request that times out while reading may have been accepted, queued, fully processed or even committed remotely. A killed client does not prove that a job stopped. Remote cancellation is a separate, authenticated application protocol and must be verified using the operation contract. This matters especially for asynchronous training, batch ingestion and inference requests.

### 2.2 Command anatomy and scope

Use the installed `curl --version`, `curl --help all` and `curl --manual` to check feature support. The examples target Linux Bash, curl with HTTP support, GNU coreutils and a private loopback mock. `-q` must be first after `curl` to suppress implicit curl startup configuration. `--noproxy '*'` is restricted to this authorized loopback fixture; it is not a corporate proxy-bypass recipe. `--proto '=http'` restricts the lab's allowed protocol, and `--globoff` prevents URL glob expansion. In real credentialed requests require verified HTTPS and approved proxy policy. These options are client-side guardrails, not authorization by themselves.

Use exactly one known URL; no redirects, uncontrolled loops, untrusted config, multiple URL operands, `--retry-all-errors`, `--location-trusted`, insecure TLS bypass or paid endpoints are needed. Each test uses a small body and a fresh private output file where required. Read stdout metrics separately from error diagnostics; `-sS` suppresses progress while still reporting errors, not all output. `-f` asks curl to fail for HTTP error responses in common cases; it is not a full HTTP contract checker. The shell status must be saved before invoking another command. With pipelines, the shell may otherwise report the last command's status instead of curl's failure; use explicit status capture and staged response files.

## 3. Failure classification and explicit success criteria

A request succeeds for engineering purposes only when its transport, expected HTTP response and application contract all meet the requirements. Define the contract before sending. A 200 body can be malformed JSON, a degraded health status, an authentication message from a gateway, or unexpected content. A valid JSON object may still have the wrong type or value. Conversely, a 404 can represent a valid HTTP transaction that fails the requested resource contract. Curl status 0 means the transfer met curl's own rules, not that your task completed.

| Curl status (common Linux curl) | Interpretation | Next safe action |
|---|---|---|
| 0 | Transfer completed under configured curl rules | Check HTTP code, headers, body, expected schema/value |
| 5 | Could not resolve proxy | Inspect approved proxy settings; no indiscriminate bypass |
| 6 | Could not resolve host | Revisit NSS/DNS and exact authorized hostname |
| 7 | Could not connect to host/proxy | Inspect route, endpoint, listener, and service evidence |
| 22 | HTTP error with failure handling enabled | Inspect known HTTP status; classify rather than blindly retry |
| 23 | Local output/write problem | Check permitted output path, quota and storage; preserve valid file |
| 28 | Configured operation timed out | Determine reached milestones, check server evidence; no blind replay |
| 35 | TLS handshake problem | Review protocol/trust diagnostics; do not disable verification |
| 60 | Peer certificate verification problem | Verify trust chain, host identity and validity with Lesson 15 |
| 124 | GNU timeout wrapper's deadline status in normal timeout mode | Treat process-level outcome as incomplete; metrics may be absent |
| 137 | Possible SIGKILL result from wrapper/escalation or other kill | Investigate process outcome and remote status; not an HTTP code |

Read installed docs for exact version-specific statuses. The wrapper can also report invocation errors; e.g. GNU timeout documents statuses 125, 126 and 127 for its own failure or command startup problems. Do not confuse curl code 28 with wrapper code 124. A killed process may not flush its final write-out fields. `http_code=000` is curl's reporting convention when a response status is unavailable in a given test; it is not an HTTP response issued by a server. HTTP status can be present even when a transfer later fails.

Consider these examples. A DNS failure before a connection is established points to name-resolution evidence, not a failed model. A connection refusal can occur with a missing listener or active rejection; a route lookup alone cannot establish the cause. A connected client with no response before a deadline could reflect slow computation, queueing, a server deadlock, overloaded dependencies or response-path problems. Check the actual owned server request log/counter where authorized. Do not infer root cause from a single timing field.

## 4. Retry mechanisms, limits and backoff

A retry is a new attempt to obtain the result of an earlier failed or uncertain attempt. Curl's default retry count is zero. `--retry 1` permits one additional eligible retry, so a single simple URL may have an initial attempt and at most one retry through that mechanism. It is not a general bound on all protocol exchanges, packets, connection races, authentication challenges, redirects or internal behavior. We disable redirects in the lab and use GET on known synthetic endpoints. An eligible transient outcome may recover by the next attempt; persistent misconfiguration, invalid credentials, denied access, malformed input or exhausted quotas generally require correction or escalation.

| Option | Meaning and trade-off |
|---|---|
| `--retry N` | Additional retries for curl's selected transient failures; set a small integer and a total budget |
| `--retry-delay D` | Fixed wait in supported versions instead of default exponential schedule; server retry hints may override delay |
| `--retry-max-time W` | Time gate on retry starts, includes waits and prior elapsed attempts; last transfer can extend beyond W |
| `--retry-connrefused` | Optionally includes connection refusal among retry candidates; normally investigate first |
| `--retry-all-errors` | Broadly repeats failed operations when retry is enabled; deliberately excluded from the lab and not a safe default |

For the installed curl 8.10.x manual, default transient cases include operation timeouts and HTTP 408, 429, 500, 502, 503 and 504 (also certain FTP errors, outside this lesson). Consult the actual version; newer releases may change details. Merely being in the retry list does not make a response semantically safe to repeat. `--retry` may react to selected HTTP statuses without `--fail`, but use an explicit expected final HTTP status and check the curl outcome; final HTTP failure may otherwise leave a zero transfer status. A persistent HTTP 429 is not a mandate to keep retrying. A quota may need human action, an approved budget change, or delayed rescheduling.

### 4.1 Backoff and coordinated load

Without an explicit delay or relevant server hint, curl's documented default schedule starts at one second, doubles on successive retries and caps the delay at 600 seconds. In a paper example, three additional retries would wait approximately 1, 2 and 4 seconds, totaling 7 seconds before overhead and transfer durations. Four attempts each using up to three seconds add a nominal 12-second attempt budget, giving 19 seconds before other overhead, if all retries are allowed. This is not the lab configuration. The lab permits at most one retry and uses an outer process limit.

Backoff reduces immediate pressure on a stressed service. It does not remove the additional work created by retries. If thousands of clients retry in sync, the next wave can overload an otherwise recovering server. Production clients often add randomized jitter within an approved policy and coordinate request budgets across workers. For example, a policy with an exponential ceiling of two seconds and full jitter might choose a random wait in [0, 2] seconds. That is a conceptual design choice, not a claim that curl implements that specific jitter algorithm. Honor applicable server minimum waits; do not subtract jitter from them in a way that violates a service contract. The right policy depends on client deadline, workload, quota and service guidance. Avoid layered retries where SDK, proxy and agent orchestration each repeat the same operation invisibly.

### 4.2 Retry-After and rate limiting

HTTP 429 communicates excessive request frequency under the server's policy. It may include `Retry-After`; HTTP 503 may include the same field to communicate expected unavailability. The value can be a nonnegative number of seconds or an HTTP date. An HTTP date requires a reliable time reference; clock skew can affect the computed wait. Respect server hints and service-specific limits, while preserving the client's deadline. If a required wait does not fit, stop, report or schedule an authorized later attempt instead of shortening the wait to force another request. Never increase concurrency to evade a limit.

Curl added Retry-After handling in 7.66.0. Installed behavior should be checked, especially how a server delay interacts with retry-delay and retry-max-time. In the supplementary mock, a first GET returns 503 and Retry-After: 2; the second succeeds. A separate mock always returns 429 with Retry-After: 1. It must not receive more than two attempts under the selected simple one-retry test. Another responds with Retry-After: 10 while the window is only two seconds; the expected behavior on the tested curl family is no retry. These are synthetic policy tests, not a real quota enforcement implementation.

### 4.3 Retry windows versus hard deadlines

Suppose an initial transfer lasts 0.1 seconds, the backoff is one second and the next attempt takes 2.4 seconds. The next attempt can begin at 1.1 seconds, within a two-second retry window, yet finish at about 3.5 seconds. A per-transfer cap of three seconds permits that last attempt. If the full process must fit into a stricter service budget, use an outer limit as well and reserve time for cleanup and caller error handling. The lab has an explicit demonstration in which a second response is delayed until after the retry window has elapsed.

```text
0       0.1        1.1      2.0                 3.5 s
|attempt1|  sleep   |--------- attempt2 ----------|
|-----------------------------| retry-start window
                              ^ not a cancellation boundary
|-------------------------------------------------| process time
```

GNU timeout normally sends TERM when the configured duration expires and, with `-k 1s`, escalates to KILL after the extra grace if the command remains. Treat the configured values as nominal process bounds, not guarantees under arbitrary scheduler stalls or remote execution. Outer timeouts also cover the retry sleep. If termination prevents the transfer from printing metrics or leaves partial output, mark the result incomplete and preserve or discard the staged file according to the approved cleanup policy. Do not publish it.

### 4.4 Output correctness across attempts

Curl can reset an ordinary named output file between retries in supported cases. It cannot reliably rewind arbitrary redirected stdout, pipes, or consumed streaming input. This creates risk of concatenated partial responses and duplicated uploads. The supplied fixture uses `--output` to a fresh private file and captures write-out separately, then checks the final body. For repeated transfers, never use a valid artifact as the output target. Do not assume a successful retry repairs an already published corrupt file. If you require evidence from every attempt, record separate controlled attempt metadata rather than collecting secret-bearing full traces.

## 5. Safety, idempotency and duplicate-cost reasoning

Recall method semantics from Lesson 11. *Safe* describes an operation intended to be read-only. *Idempotent* means repeating an identical request has the same intended server effect as issuing it once. These are semantic promises, not guarantees about actual implementations, latency, rate quotas, log entries, usage metering or resource cost. GET and HEAD are safe and idempotent by definition; PUT and DELETE are idempotent but not safe; POST and PATCH are not generally idempotent. An incorrectly designed API can violate expectations. Even a safe GET can invoke expensive computation or a billable backend.

### 5.1 Ambiguous completion scenario

A client sends a hypothetical POST to submit a model-training job. The server commits job A, but the response is lost. The client observes a timeout. A blind repeat may submit job B. Transport failure does not tell the client whether either job was accepted. A request identifier used for tracing is not necessarily a deduplication key. A random new key on each retry defeats deduplication for the same logical operation.

```text
Client                Server                 Job store
  | POST operation       |                       |
  |--------------------->| commit A              |
  |                      |---------------------->|
  |    response lost X   |                       |
  | timeout              |                       |
  | same action again?   |   risk: second commit |
```

For a real state-changing request, obtain an explicit contract defining whether retries are safe. If supported, a deduplication/idempotency token is generated once per logical operation and reused only for that operation and identical payload. Verify retention period, tenant scope, concurrency semantics, mismatch handling, result lookup and charging rules. Check the accepted operation via a separately authorized status query before deciding whether a new submission is necessary. Do not invent a header name or assume an arbitrary `Idempotency-Key` is honored. Do not assume client timeout releases a server resource. There is no universally safe way to promise zero duplicate charges from the client alone; if a reliable idempotency/billing contract is absent, the safe policy is no automatic replay and escalation. The practical exercises use local GET exclusively with no external billable operation.

### 5.2 A bounded retry decision process

```text
Result available?
  |-- expected status AND validated body --> success; stop
  |-- failure / unknown completion
       |-- operation unsafe or contract unknown --> stop; reconcile
       |-- authentication/trust/input failure --> stop; correct/escalate
       |-- eligible transient condition?
            |-- no --> stop; investigate
            |-- yes --> remaining attempt/time/cost budget?
                 |-- no --> stop; report/defer
                 |-- yes --> respect approved server delay; one bounded retry
```

A retry budget has multiple independent dimensions: number of attempts, process duration, per-attempt duration, backoff, concurrency and possible cost. In a hypothetical system with 100 initial operations and 20 eligible one-time retries, 120 attempts represent a 20% increase in attempts, not necessarily a 20% increase in cost. If two retrying layers each allow one retry, worst-case simple nested behavior can yield four underlying attempts per original operation; if three layers do so, eight. Actual transport exchanges or service billing may differ. The learner should calculate the worst-case *logical* request budget and identify what cannot be known from local metrics.

For paid inference, use provider-approved SDK and retry policies, metering, request reconciliation and budgets; do not call a provider in this lesson. A timeout can occur after tokens were processed. The client's absence of a successful response is not an invoice record. AI agents should not autonomously increase budgets or repeat tools that mutate data. Production reliability includes stopping safely, surfacing ambiguity and preserving evidence for the operator.

## 6. Measuring latency with curl write-out

Curl `-w`/`--write-out` prints selected values after the transfer; `-o` directs the response body elsewhere. Use a narrow, fixed output format rather than dumping all headers or all curl metadata. The following fields are expressed in seconds (unless otherwise described). For an ordinary fresh, direct TCP HTTPS request, interpret them as elapsed milestones from the start, not independent durations.

| Field | Meaning | Limitation |
|---|---|---|
| `%{time_namelookup}` | Elapsed time until name resolution completed | IP literals and cache hits can show small nonzero overhead; not proof of a DNS query |
| `%{time_connect}` | Elapsed time until connection to peer/proxy is established | Not only TCP round-trip time; can include earlier work; may be zero/reused |
| `%{time_appconnect}` | Elapsed time to complete application handshake such as TLS | Usually zero for plain HTTP; not a stand-alone TLS duration |
| `%{time_pretransfer}` | Elapsed time until transfer is about to start | Includes setup/protocol negotiation relevant to the transfer |
| `%{time_starttransfer}` | Elapsed time until the first response byte arrives | Includes prior phases, request transmission and server/path time; not pure compute time |
| `%{time_total}` | Curl's transfer total | May describe the final attempt in a retry invocation; independently measure wall time |
| `%{http_code}` | Last response-status reporting field | 000 when no response status available; not a network-issued code |
| `%{num_connects}` | Number of new connections reported for transfer | Not a reliable count of all HTTP requests or retry attempts |

### 6.1 Worked timing decomposition

The following values are illustrative, not measured. Assume one new direct HTTPS connection, no proxy, redirect, retry, multiplexing or connection reuse, a simple GET and completed response:

```text
milestone (s)   0    .020       .070      .110 .115          .260          .340
                |----|----------|---------|----|--------------|-------------|
                     DNS ready  TCP ready TLS  pretransfer   first byte    done
```

| Calculation | Formula | Result |
|---|---|---:|
| Name resolution elapsed | 0.020 − 0 | 20 ms |
| Approximate connection increment | 0.070 − 0.020 | 50 ms |
| Approximate TLS increment | 0.110 − 0.070 | 40 ms |
| Remaining setup increment | 0.115 − 0.110 | 5 ms |
| Post-setup time to first byte | 0.260 − 0.115 | 145 ms |
| First byte to transfer completion | 0.340 − 0.260 | 80 ms |
| Total | 0.340 × 1000 | 340 ms |

The incremental phases sum to 340 ms. Adding the cumulative fields themselves yields a meaningless 0.915 seconds for the listed milestones. The 145 ms interval includes request sending, propagation, queuing, processing and response-header arrival effects; it does not isolate the server's actual computation. For a large upload, that interval can include substantial upload time. An LLM streaming API's first HTTP byte may be headers or an event rather than the first generated token; time-to-first-token requires application-level instrumentation. Network latency, throughput, model prefill, queueing and token generation are different measurements. Do not compare local curl TTFB directly with model-inference metrics from another environment.

For plain HTTP, do not subtract a zero time_appconnect from time_connect or assume a negative TLS phase. Mark TLS not applicable. A reused connection can have zero or different connection milestones; redirects can accumulate values across stages; proxies, HTTP/2 and QUIC change interpretations. Under failures, some milestones may be unavailable or zero. A zero field is not proof that an operation took no time. Use the protocol, endpoint, connection behavior and outcome as context.

### 6.2 Wall-clock measurement, variation and evidence

Wall time includes process startup, waits, retries, scheduler delays and shutdown overhead. A monotonic clock (for example Python `time.monotonic()`) measures elapsed time without dependence on wall-clock corrections. The supplied fixture independently records wall seconds and selected curl milestones. In a simple one-retry case, curl's final-attempt `time_total` can be far smaller than the wall time; the server request count is the independent attempt-count evidence. Never sum final transfer times to infer the hidden retry delay without knowing which attempt each metric represents.

Measure a baseline under the same host, namespace, protocol, version and request shape. Repeat only within a pre-approved tiny request budget; this lesson is not load testing or benchmarking. A sample of one cannot establish a percentile, SLA, bottleneck or throughput limit. For an illustrative four-request sample of 80, 90, 100 and 130 ms, mean is (80+90+100+130)/4 = 100 ms; range is 50 ms. Do not generalize from it to production p95. Report actual sample counts, method, endpoint class, timeouts, failure cases and units. Preserve uncertainty and record whether the timing was synthetic, measured or predicted.

## 7. HTTP authentication, authorization and credential protection

Authentication establishes the identity or credential presented to a service; authorization determines permitted actions. A bearer token grants access to whoever can present it, subject to the server's validation, scope and other controls. Basic authentication encodes username/password, not encrypts them; real credentials require verified transport protection. OAuth 2.0 and token issuance are outside this module. A bearer token is not necessarily a JWT, and decoding a JWT does not verify it. A service may authenticate a request but deny its requested operation.

HTTP uses authorization headers, e.g. `Authorization: Bearer LAB-ONLY-NOT-A-SECRET` in a local synthetic exercise. This literal is intentionally public and nonfunctional anywhere else; the lab merely compares it against a constant. A real authorization header must travel over authenticated HTTPS with certificate verification and approved proxy settings. Do not send real tokens even to loopback HTTP, disable TLS verification, place tokens in URL query parameters, follow unreviewed redirects, or assume `-q` makes unknown configuration safe. Scope credentials to the exact authorized origin, audience and operation. TLS protects the connection to the verified endpoint, not secrets stored by the endpoint or visible in process memory.

401 usually indicates missing or unacceptable authentication credentials; a standards-conforming challenge uses WWW-Authenticate. 403 indicates refusal to fulfill the request, often insufficient permissions; exact API conventions vary. Do not repeatedly submit invalid credentials, widen scope, use another identity or bypass access controls. The original mock returns a synthetic 401 without a challenge, so it is not an authentication implementation. The supplementary mock returns a simple Bearer challenge for a missing or wrong fake header, and only a Boolean result for success. It is not an OAuth server, does not validate signatures or expiry, does not model a real role policy, and has no real token storage.

### 7.1 Exposure surfaces and safer alternatives

| Exposure surface | Why it matters | Safer operational practice |
|---|---|---|
| Shell history | Literal pasted commands may persist or sync | Do not type real credentials in commands; use approved injection |
| CLI arguments (`-H "Authorization: Bearer $TOKEN"`) | Expanded token is in argv; process inspection or tools may capture it | Use approved credential mechanism or protected config/header input instead |
| Environment | Exported variables may propagate to subprocesses, dumps or diagnostics | Minimize scope and lifetime; do not treat environment as inherently secure |
| Shell xtrace (`set -x`) | Logs expanded commands and values | Disable tracing before any secret-bearing workflow; avoid dumping env/config |
| Curl verbose and trace | Headers, payloads or connection details may be exposed, depending on version | Never trace real credentials; use synthetic fixtures and scoped timing fields |
| URL query or user-info | URLs may appear in many logs, histories and redirects | Keep secrets out of URLs |
| Config files / header files | Contents persist in files, backups, editor swaps | Trusted file, least privilege, private directory, mode 0600, controlled lifecycle |
| API/server logs and exceptions | Server, proxy or agent may store raw request content | Redact at source; structured allowlist logging; minimal retention |
| Process memory and core dumps | Credentials can remain accessible to privileged or same-user actors | Isolate workloads, minimize retention and follow approved dump/secret policy |
| AI coding agents and tickets | Copying raw logs can send secrets to unintended parties | Share synthetic examples and sanitized status/metrics only |

Quoting a token protects shell syntax; it does not hide the expanded argv. `read -s` can hide typed characters at the prompt but does not guarantee safe downstream handling. `unset TOKEN` does not securely erase process memory, copies, logs or backups. File mode 0600 permits the owner to read and write, denies ordinary group/other mode access, but is not a guarantee against privileged access, same-user processes, ACLs, filesystem behavior, backup systems or an already compromised account. Removing a config file unlinks it; it does not securely erase prior physical storage. Never claim a technique eliminates all leak paths.

### 7.2 Approved secret delivery and incident response

In production prefer a supported credential store, workload identity, short-lived scoped tokens and approved injection mechanisms. Obtain secrets through an authorized flow and ensure they are not printed, traced, logged or saved in repositories. A restricted explicit curl config can reduce exposure via command arguments if the trusted file is created with restrictive mode from the outset, used only by authorized code and removed according to policy. The path remains visible and contents are still read by curl. Do not use arbitrary configs supplied by an untrusted repository: they can change URLs, proxies, output and other behavior. Review non-secret configuration independently. A header file via supported `--header @file` is another possible mechanism, with the same file-lifecycle and origin-scope requirements. `--netrc-file` is relevant to certain username/password workflows, not a universal bearer-token store. Do not substitute one authentication scheme for another.

The supplied fixture creates a private file with exclusive creation and 0600 permissions, writes only the fake header, and removes it in a `finally` clause. It does not echo the file, print curl argv, use verbose/trace, include the token in returned data or export it. Only the file path appears in the curl arguments. The synthetic exercise is the only permitted authorization-header demonstration here. If an actual credential is exposed, stop using it, notify the appropriate owner/security channel, revoke or rotate it using the approved process, scope the exposure and follow the incident policy. Do not simply delete a log and assume safety; copies may remain. Do not place the credential in an incident ticket or portfolio evidence.

## 8. Practical admission and environment preparation

Use a disposable, explicitly authorized Linux VM or isolated container with no untrusted local processes and no external service exposure. Run as an ordinary user. The supplied fixture requires Python 3, Bash, curl, `ss`, `ps`, GNU timeout and standard local filesystem operations. Do not install anything automatically, use sudo, change DNS, edit firewalls, use packet capture, disable verification or send traffic to a public address. If these tools are absent, stop and obtain an approved lab separately. Source code is supplied so that a beginner can learn diagnostics without first learning Python programming; read it before running. It is not production server code. Do not adapt it to accept untrusted input or change binding to a wildcard.

Start a fresh dedicated Bash shell. The following activity creates an owned empty private directory. Run every block only in that same session. If a step fails, stop; preserve diagnostic evidence rather than continuing with incomplete state. Do not paste `exit` into a shell managing other work. No real credential should exist in the lab.

```bash
set -euo pipefail
umask 077
[[ $(id -u) != 0 ]] || { printf 'Use an unprivileged account\n' >&2; exit 1; }
for tool in curl python3 ss ps timeout mktemp stat id sed; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
done
LAB=$(mktemp -d)
cd -- "$LAB"
printf 'Private lab directory: %s\n' "$LAB"
stat -c 'mode=%a owner=%u' .
curl --version
python3 --version
```

Save the exact following source as `mock_api.py` in that private directory. It is the original shared roadmap mock, reused unchanged. The code has an optional TLS branch for later lessons; do not activate it here. Do not start this script by itself for the automated activity; the supplied harness starts it, reads its kernel-assigned port, verifies ownership and stops its own process. The original mock is a local single-threaded teaching server, not hardened for untrusted clients. This is why isolation and an independent harness time limit are mandatory.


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


## 9. Controlled timing and retry fixture

Save this separate supplied program as `timing_lab.py` in the same directory. It does not modify the original mock. Its supplementary server returns bounded artificial delays, selected response codes and Retry-After headers. It verifies listener ownership before every request, restricts curl to known numeric loopback URLs and records independent monotonic timing and server-side attempt counts. A reserved non-listening socket creates the negative connection test without guessing another process's port. All subprocesses and the whole lab have time limits. The Python code uses a small number of fixed GET requests and a short-lived synthetic config; no other method is exercised, no actual secrets or paid APIs are used. Review the source; run it only as supplied in the isolated environment. Do not run Python with `-O` because some guard assertions would be disabled. The time-delay assertions may fail under exceptional scheduling conditions; record such results instead of weakening the limits.


```python
"""Run only in a disposable, authorized Linux lab. No real credentials."""
import http.server
import json
import os
from pathlib import Path
import re
import select
import socket
import subprocess
import sys
import threading
import time
from collections import Counter
from contextlib import contextmanager

assert os.geteuid() != 0, "Use an unprivileged account"
os.umask(0o077)
root = Path.cwd()
assert root.stat().st_uid == os.geteuid() and root.stat().st_mode & 0o077 == 0
assert (root / "mock_api.py").is_file()
TOKEN = "LAB-ONLY-NOT-A-SECRET"
FMT = ('{"code":"%{http_code}","dns":%{time_namelookup},'
       '"connect":%{time_connect},"tls":%{time_appconnect},'
       '"pre":%{time_pretransfer},"first":%{time_starttransfer},'
       '"total":%{time_total},"connections":%{num_connects}}\n')
checks = 0

def verify(label, condition):
    global checks
    if not condition:
        raise RuntimeError("FAIL: " + label)
    checks += 1
    print("PASS:", label, flush=True)

def owner(port, pid):
    row = subprocess.run(["ss", "-H", "-ltnp",
                          f"src 127.0.0.1 and sport = :{port}"],
                         capture_output=True, text=True, timeout=2, check=True)
    rows = row.stdout.splitlines()
    uid = subprocess.run(["ps", "-p", str(pid), "-o", "euid="],
                         capture_output=True, text=True, timeout=2, check=True)
    if not (len(rows) == 1 and rows[0].split()[3] == f"127.0.0.1:{port}"
            and re.search(rf"\bpid={pid},fd=\d+\b", rows[0])
            and uid.stdout.strip() == str(os.geteuid())):
        raise RuntimeError("Ownership not established; stop")

def no_owned_listener(port, pid):
    row = subprocess.run(["ss", "-H", "-ltnp",
                          f"src 127.0.0.1 and sport = :{port}"],
                         capture_output=True, text=True, timeout=2, check=True)
    return not re.search(rf"\bpid={pid},fd=\d+\b", row.stdout)

def request(port, pid, path, name, *, limit=4, options=(), outer=10):
    # Paths/options are fixed by this supplied fixture, not untrusted input.
    owner(port, pid)
    out = root / (name + ".body")
    if out.exists() or out.is_symlink():
        raise RuntimeError("Use a fresh lab workspace")
    command = ["timeout", "-k", "1s", str(outer), "curl", "-q",
               "--noproxy", "*", "--proto", "=http", "--globoff",
               "--connect-timeout", "2", "--max-time", str(limit),
               "--max-filesize", "4096", "-sS", "--output", str(out),
               "--write-out", FMT, *options, f"http://127.0.0.1:{port}{path}"]
    start = time.monotonic()
    r = subprocess.run(command, capture_output=True, text=True, timeout=outer + 3)
    elapsed = time.monotonic() - start
    # Never print curl diagnostics or headers indiscriminately.
    m = json.loads(r.stdout) if r.stdout.strip() else None
    if m is not None:
        print(name, "exit=", r.returncode, "metrics=", m,
              "wall_s=", round(elapsed, 3), flush=True)
    else:
        print(name, "exit=", r.returncode, "no final metrics", flush=True)
    data = out.read_bytes() if out.exists() else b""
    return r.returncode, m, data, elapsed

def payload(data):
    return json.loads(data)

# Original roadmap mock: unchanged source, separate owned process.
with subprocess.Popen([sys.executable, "mock_api.py"], stdout=subprocess.PIPE,
                      stderr=subprocess.DEVNULL, text=True) as original:
    try:
        if not select.select([original.stdout], [], [], 3)[0]:
            raise RuntimeError("Original mock did not become ready")
        port = int(original.stdout.readline().strip())
        assert 1 <= port <= 65535
        pid = original.pid
        rc, m, body, _ = request(port, pid, "/health", "health")
        verify("health HTTP and curl status", rc == 0 and m["code"] == "200")
        verify("health semantic contract", payload(body)["status"] == "ok")
        verify("timing fields cumulative", 0 <= m["dns"] <= m["connect"] <= m["pre"] <= m["first"] <= m["total"])
        verify("no TLS in local HTTP", m["tls"] == 0)
        rc, m, body, _ = request(port, pid, "/health", "healthy_retry", limit=3,
                                options=("--retry", "1", "--retry-max-time", "5", "--fail"), outer=12)
        verify("healthy GET with retry enabled", rc == 0 and m["code"] == "200" and payload(body)["status"] == "ok")
        rc, m, _, _ = request(port, pid, "/limited", "limited", options=("--fail",))
        verify("original 429 with fail option", rc == 22 and m["code"] == "429")
        rc, m, _, _ = request(port, pid, "/error", "error", options=("--fail",))
        verify("original 500 with fail option", rc == 22 and m["code"] == "500")
    finally:
        original.terminate()
        try:
            original.wait(timeout=2)
        except subprocess.TimeoutExpired:
            original.kill()
            original.wait(timeout=2)
    verify("original process stopped", original.poll() is not None)
    verify("original owned listener removed", no_owned_listener(port, pid))

# Supplementary local fixture: original mock is NOT changed.
class LabServer(http.server.HTTPServer):
    def get_request(self):
        conn, addr = super().get_request()
        conn.settimeout(2)
        return conn, addr

class Handler(http.server.BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass  # Never log the synthetic header value.
    def do_GET(self):
        server = self.server
        path = self.path
        server.counts[path] += 1
        n = server.counts[path]
        server.times.setdefault(path, []).append(time.monotonic())
        code, data, extra = 200, {"status": "ok"}, {}
        if path == "/slow" or path == "/outer":
            time.sleep(1.3)  # bounded deliberate response delay
        elif path == "/flaky" and n == 1:
            code, data, extra = 503, {"error": "transient"}, {"Retry-After": "2"}
        elif path == "/overrun":
            if n == 1:
                code, data, extra = 503, {"error": "transient"}, {"Retry-After": "1"}
            else:
                time.sleep(1.3)
        elif path == "/persistent":
            code, data, extra = 429, {"error": "limited"}, {"Retry-After": "1"}
        elif path == "/longwait":
            code, data, extra = 503, {"error": "wait"}, {"Retry-After": "10"}
        elif path == "/auth":
            ok = self.headers.get("Authorization") == "Bearer " + TOKEN
            server.auth_match = ok
            if not ok:
                code, data = 401, {"accepted": False}
                extra = {"WWW-Authenticate": 'Bearer realm="synthetic-lab"'}
            else:
                data = {"accepted": True}
        elif path != "/flaky":
            code, data = 404, {"error": "missing"}
        body = json.dumps(data).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        for k, v in extra.items():
            self.send_header(k, v)
        try:
            self.end_headers()
            self.wfile.write(body)
        except (BrokenPipeError, ConnectionResetError, TimeoutError):
            pass  # client deadline may expire before response

@contextmanager
def local_server():
    with LabServer(("127.0.0.1", 0), Handler) as s:
        s.counts, s.times, s.auth_match = Counter(), {}, False
        th = threading.Thread(target=s.serve_forever, kwargs={"poll_interval": 0.05}, daemon=True)
        th.start()
        try:
            yield s
        finally:
            s.shutdown()
            th.join(timeout=3)
            if th.is_alive():
                raise RuntimeError("Server did not stop")
    verify("supplementary owned listener removed", no_owned_listener(s.server_port, os.getpid()))

pid = os.getpid()
with local_server() as s:
    port = s.server_port
    rc, m, _, _ = request(port, pid, "/slow", "slow", limit=0.4)
    verify("transfer timeout, no HTTP response", rc == 28 and m["code"] == "000")
    verify("TCP connected before transfer timeout", m["connect"] > 0 and s.counts["/slow"] == 1)
# New server avoids overlap with previous delayed handler.
with local_server() as s:
    rc, m, _, _ = request(s.server_port, pid, "/outer", "outer", limit=4, outer=0.5)
    verify("outer timeout status", rc == 124)
    verify("outer timeout after server admission", s.counts["/outer"] == 1)
with local_server() as s:
    rc, m, body, _ = request(s.server_port, pid, "/flaky", "flaky", limit=3,
                            options=("--retry", "1", "--retry-max-time", "5", "--fail"), outer=12)
    verify("503 then 200 final outcome", rc == 0 and m["code"] == "200" and payload(body)["status"] == "ok")
    verify("exactly two GET attempts", s.counts["/flaky"] == 2)
    gap = s.times["/flaky"][1] - s.times["/flaky"][0]
    verify("two-second Retry-After observed", gap >= 1.95)
    print("Flaky request arrival separation seconds:", round(gap, 3), flush=True)
    rc, m, body, elapsed = request(s.server_port, pid, "/overrun", "overrun", limit=3,
                                  options=("--retry", "1", "--retry-max-time", "2", "--fail"), outer=6)
    verify("final attempt can extend past retry window", rc == 0 and m["code"] == "200" and elapsed > 2 and s.counts["/overrun"] == 2 and payload(body)["status"] == "ok")
    rc, m, _, _ = request(s.server_port, pid, "/persistent", "persistent", limit=3,
                          options=("--retry", "1", "--retry-max-time", "5", "--fail"), outer=12)
    verify("persistent 429 final failure", rc == 22 and m["code"] == "429")
    verify("persistent request count bounded at two", s.counts["/persistent"] == 2)
    rc, m, _, _ = request(s.server_port, pid, "/longwait", "longwait", limit=2,
                          options=("--retry", "1", "--retry-max-time", "2", "--fail"), outer=4)
    verify("long Retry-After final failure", rc == 22 and m["code"] == "503")
    verify("long Retry-After did not trigger retry", s.counts["/longwait"] == 1)
    rc, m, _, _ = request(s.server_port, pid, "/auth", "unauth", options=("--fail",))
    verify("synthetic auth absent rejected", rc == 22 and m["code"] == "401" and not s.auth_match)
    # Restricted config file contains a fake token, never a real credential.
    cfg = root / "synthetic-auth.cfg"
    fd = os.open(cfg, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    try:
        with os.fdopen(fd, "w", encoding="ascii") as f:
            f.write('header = "Authorization: Bearer ' + TOKEN + '"\n')
        verify("config mode 0600", cfg.stat().st_mode & 0o777 == 0o600)
        rc, m, body, _ = request(s.server_port, pid, "/auth", "auth", options=("--config", str(cfg), "--fail"))
        verify("synthetic header accepted", rc == 0 and m["code"] == "200" and payload(body) == {"accepted": True} and s.auth_match)
        verify("response excludes token", TOKEN.encode() not in body)
    finally:
        cfg.unlink()
    verify("synthetic config removed", not cfg.exists())
# An owned reserved-but-not-listening port gives a bounded refusal test.
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as reserved:
    reserved.bind(("127.0.0.1", 0))
    p = reserved.getsockname()[1]
    row = subprocess.run(["ss", "-H", "-ltn", f"src 127.0.0.1 and sport = :{p}"], capture_output=True, text=True, timeout=2, check=True)
    assert not row.stdout.strip()
    r = subprocess.run(["timeout", "-k", "1s", "5", "curl", "-q", "--noproxy", "*", "--proto", "=http", "--globoff", "--connect-timeout", "2", "--max-time", "3", "-sS", "-o", "/dev/null", "-w", "%{http_code}", f"http://127.0.0.1:{p}/health"], capture_output=True, text=True, timeout=7)
    verify("reserved endpoint connection refusal", r.returncode == 7 and r.stdout == "000")
print("Total assertions:", checks, flush=True)
```


## 10. Guided learning activities: predict, execute, verify

### A. Verify the admission boundary

Before starting, confirm the new directory is owned by your user, has mode 0700 and contains only the two supplied sources. The directory must not be a shared or production path. Check that `curl --version` includes HTTP support. Explain how the kernel's port 0 allocation prevents choosing a stale fixed port; explain why PID, UID and exact address checks are also needed. These are snapshot checks, not a guarantee against hostile local processes. Do not run the exercise if another user can access the mock namespace or private files. Predict the sequence and classify the evidence you will receive. Save the code through your editor without adding extra output or network targets.

### B. Execute the exact bounded fixture

```bash
[[ $(pwd -P) == "$LAB" ]] || { printf 'Wrong workspace\n' >&2; exit 1; }
[[ $(stat -c '%a' .) == 700 ]] || { printf 'Not private\n' >&2; exit 1; }
[[ -f mock_api.py && -f timing_lab.py && ! -L mock_api.py && ! -L timing_lab.py ]] || exit 1
python3 -c 'from pathlib import Path; import ast; [ast.parse(Path(p).read_text(), filename=p) for p in ("mock_api.py", "timing_lab.py")]'
if timeout -k 1s 35s python3 timing_lab.py; then
    printf 'Harness finished; inspect individual assertions and saved bodies\n'
else
    rc=$?
    printf 'Harness failed or incomplete: exit=%s\n' "$rc" >&2
    exit "$rc"
fi
```

The code launches the original mock, performs a few GETs, terminates and waits for that child, and then starts its own temporary local servers in turn. It closes the supplementary servers at the end of their context. The overall deadline is a safety net, not evidence of cleanup after abnormal process termination. If the outer harness expires, do not start a new instance before independently confirming that its owned process/listeners are gone. Do not terminate an arbitrary PID based solely on a port. Record actual output with no unrelated infrastructure identifiers. The fixture is intentionally self-contained, runs once, and refuses to overwrite existing output paths. Repeat only in a fresh directory if your authorized exercise budget permits.

### C. Healthy transfer and timing fields

Expected: the original `/health` returns 200, exit 0, and a JSON object with `status: ok`. The cumulative applicable times should be nonnegative and ordered in this simple direct new-connection scenario. TLS is not applicable. Curl reports one new connection for the transfer; do not call that a universal count of server requests. The fixture's second healthy test enables a single retry but should not require one, using max-time 3, retry-max-time 5 and an outer limit of 12 seconds. This establishes successful execution with retry configured, not proof that an actual retry occurred.

For a manual follow-up in an isolated lab only, restart the original mock in a separate terminal with `timeout -k 1s 180s python3 mock_api.py`, read its actual port, verify the owning PID/UID with `ss -H -ltnp` scoped to `src 127.0.0.1 and sport = :PORT` and `ps -p PID -o euid=,comm=`, and define BASE as that exact numeric loopback origin. Substitute verified numeric port/PID in those inspection commands, not a guessed value. Never reuse the stale port of a stopped fixture. The following is a command form for that separately admitted endpoint, not a command to run after the automated fixture has closed:

```text
curl -q --noproxy '*' --proto '=http' --globoff -sS \
  --connect-timeout 2 --max-time 4 --max-filesize 4096 \
  -o /dev/null \
  -w 'code=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first=%{time_starttransfer} total=%{time_total}\n' \
  "$BASE/health"
```

This measurement discards the body and cannot establish its content contract; the automated test preserves and validates the actual body separately. In a separate one-time healthy GET, the roadmap's bounded retry form is:

```text
timeout -k 1s 12s curl -q --noproxy '*' --proto '=http' --globoff \
  --connect-timeout 2 --max-time 3 --max-filesize 4096 \
  --retry 1 --retry-max-time 5 -fsS -o healthy-retry.body \
  -w 'code=%{http_code} total=%{time_total}\n' "$BASE/health"
```

Use a fresh unused output path, no shell redirection of the response body, no redirects, and confirm the correct endpoint immediately before executing. Save the command status immediately. Inspect the exact expected HTTP status via write-out and parse the body independently as done in the automated fixture. The separate manual procedure is optional; the automated sequence already exercises the concepts. Stop the owned manual mock from its own terminal and verify cleanup. Do not use this form on a real or billable API.

### D. Compare a transfer deadline with an outer deadline

For `/slow` the supplementary server intentionally delays 1.3 seconds. Curl uses a per-transfer deadline of 0.4 seconds. Expected: curl exits 28, the server has received one GET, time_connect is positive and no HTTP status has been observed. This is a controlled application-response wait, not a DNS or TCP-connect timeout. The server may later attempt a response despite the client's exit; it catches ordinary write failure. The test explicitly waits for server cleanup before the next fixture. For `/outer`, the client has max-time 4, but the wrapper expires at 0.5 seconds, yielding status 124 under ordinary GNU timeout behavior. The server count establishes admission before termination. Final curl write-out may be absent. Record how this demonstrates the difference between process timeout and transfer timeout. Genuine TCP handshake timeout, mid-body timeout and TLS timeout are not constructed here; do not change the firewall or probe a silent external address to simulate them.

### E. Observe one bounded retry after 503

The `/flaky` fixture returns 503 with Retry-After: 2 on the first request; the second returns 200 with the expected small JSON result. The command uses `--retry 1 --retry-max-time 5 --max-time 3` with an outer 12-second cap. The server must see exactly two GET attempts and a separation consistent with the two-second hint. Compare final curl transfer duration with the independent wall clock. The final response alone would conceal the first error and waiting period. The exact delay depends on version, execution overhead and scheduling; record the observed numbers, not the expected ones as measurements. Explain why an automatic loop using all errors and infinite retries would be wrong even in a test environment.

### F. Verify retry-window overrun and persistent throttling

`/overrun` first returns 503 with Retry-After: 1; the next attempt waits 1.3 seconds before sending the response. With a two-second retry window and three-second per-transfer cap, the simple expected sequence finishes after the retry window but still within the outer six-second cap. This illustrates the final-attempt boundary rather than a bug in curl. `/persistent` always returns 429 with Retry-After: 1, and `/longwait` always returns 503 with Retry-After: 10. The former is eligible for one retry and ends with curl 22 and HTTP 429; the latter has an insufficient retry window and should stop after one request in the tested version. Predict the number of requests and final status for each. Do not replace these controlled counters with number-of-connections metrics. A real quota policy could require deferring entirely rather than retrying even once.

### G. Verify synthetic authorization and restricted file lifecycle

Inspect the source section creating `synthetic-auth.cfg`. Before sending, it requires a fresh path and creates mode 0600; the fixture independently verifies its mode. It first sends a request without a header to `/auth`, expecting 401 with curl 22. It then uses a fixed config file containing the synthetic bearer header, expecting 200, curl 0 and the precise Boolean acceptance body. It checks that the returned data excludes the fake token. It deletes the config in a finally clause and checks absence. The file name alone appears in the curl command. This reduces argv disclosure of the value but does not guarantee full secret isolation. Never print the config or run verbose/trace with real credentials. The endpoint does not implement actual token validation or authorization; this is a mechanism and safe-handling exercise only. If a real secret is present, stop and use the approved credential workflow instead.

### H. Differentiate connection refusal from application timeout

The final test creates an owned socket with a kernel-assigned loopback port, reserves it without calling listen, verifies absence of a listener and attempts one GET with no retry. Expect status 7 and HTTP code 000 in a normal Linux environment. Compare with the `/slow` response timeout and explain the different evidence. An external active rejection may have other causes; the lab's specific controlled condition is the only cause established here. The reserved socket closes when its context exits. Do not test arbitrary port ranges or guessed endpoints.

## 11. Evidence capture and diagnostic reasoning

Use this blank table for actual observations, not a completed answer key. Fill status codes, curl/wrapper status, applicable timings in seconds, request counts and the actual result. A field unavailable on your system must be marked unavailable, not zero. Distinguish documented expectation from observation. Never put raw authorization headers or full diagnostics into your report.

| Scenario | Expected condition | Actual exit/HTTP | Actual count | Actual times | Interpretation / evidence |
|---|---|---|---|---|---|
| Original health | Valid healthy body | | | | |
| Healthy with retry enabled | Success | | | | |
| Original 429/500 | HTTP failure with fail option | | | | |
| Delayed response | Transfer deadline | | | | |
| Wrapper deadline | Outer termination | | | | |
| Flaky GET | 503 then 200 | | | | |
| Window overrun | Last attempt allowed | | | | |
| Persistent 429 | Budget exhausted | | | | |
| Long Retry-After | No retry | | | | |
| Synthetic auth absent/present | Reject/accept | | | | |
| Reserved port | Connection refused | | | | |

Record environment/version, unprivileged UID, the known lab-only endpoint class, selected option values, source fixture names, start/end conditions, counts and cleanup evidence. Keep local output private. If a command fails, capture its status immediately. Do not include unrelated process information, private addresses, actual secrets or complete environment dumps. If you need deeper diagnosis, use only a new synthetic reproduction with explicitly scoped logs. A successful `PASS` line from the supplied fixture is not a substitute for understanding why the assertion is meaningful; independently reason about failure alternatives.

A disciplined diagnosis proceeds through (1) authorization and exact endpoint; (2) client syntax and local file handling; (3) DNS/NSS if relevant; (4) route, listener and process ownership; (5) transport and TLS verification; (6) HTTP status; (7) parsed application result; (8) retry/cost policy; (9) independent server evidence and cleanup. Do not restart production services or modify network configuration merely because one client timed out. In a real system, correlate timestamps and request IDs with the approved service owner, not with a broad scrape of all logs. Retry only if the operation's contract, failure class and remaining budget permit.

## 12. Engineering applications, trade-offs and compatibility

| Discipline / scenario | Application | Trade-off and verification |
|---|---|---|
| Software/backend engineering | Bounded dependency requests and safe error handling | Too short causes false failures; too long consumes resources; trace logical operation separately from attempts |
| Data engineering | Read-only metadata checks and artifact ingestion | Retry only immutable/authorized resources; verify staged data; avoid duplicate jobs |
| DevOps/SRE | Distinguish slow dependency from unreachable endpoint | Avoid aggressive probes amplifying an outage; correlate with approved service telemetry |
| ML/DL and MLOps | Check model-serving endpoints and checkpoint availability | A healthy listener does not prove model readiness; protect artifacts and avoid duplicate training submissions |
| Generative AI | Diagnose API latency, rate limits and uncertain inference completion | TTFB differs from first token; retries can generate additional cost; use contract-aware policy |
| Agentic AI | Limit tool-call retries and enforce approval boundaries | Nested loops multiply attempts; stop when state/cost uncertain; preserve operation identity |
| Platform/AI infrastructure | Set bounded upstream and caller budgets | Queue time, handshake and execution are distinct; coordinate budgets across layers |
| Full-stack and solution engineering | Report useful diagnostics without customer secrets | Minimal metadata and approved escalation protect trust while retaining reproducibility |

Choosing timeouts requires service expectations and measured distributions, not a universal number. Interactive requests often require a short deadline; large downloads or asynchronous jobs may require other designs. For long-running jobs, consider accepted-job/status workflows rather than increasing an HTTP deadline indefinitely. Use separate per-attempt and total budgets, backpressure, limited concurrency and service-approved retry classification. Jitter, load shedding, circuit breakers and durable workflow design are awareness concepts; implementation belongs to later programming, backend and platform roadmaps.

Native Linux distributions may package different curl, TLS libraries, resolver backends, protocol features and GNU utility versions. WSL and containers have different network namespaces, loopback visibility, proxy integration, trust stores and process supervision; `127.0.0.1` always refers to the relevant networking environment, not necessarily the host's service. Do not use host-network mode as a convenience to bypass lab isolation. In minimal images, Python, Bash, ss or GNU timeout may be absent or replaced by another implementation. Check versions and help. BSD/macOS timeout availability and syntax differ; PowerShell quoting and native curl invocation differ; this is not a Windows command guide. Cloud metadata endpoints and public APIs are forbidden here. Never assume a laptop's measured time transfers to a VM or another region. DNS and TLS timings are conceptual here because the harness uses a numeric HTTP loopback origin. Lesson 15 provides controlled TLS verification later; do not create external DNS or TLS failures solely to obtain a nonzero timing field.

### Common mistakes and correction

| Mistake | Corrective reasoning |
|---|---|
| Connection timeout is whole-request deadline | Establish per-attempt and outer bounds independently |
| Retry-max-time kills the final transfer | It gates retry starts; bound that final attempt too |
| `--retry 1` means one total request | Initial attempt plus up to one extra eligible retry |
| Sum all write-out milestone values | Subtract appropriate milestones only under valid assumptions |
| Interpret final time_total as end-to-end retry wall time | Measure wall time separately and count attempts at the server |
| Assume zero time_appconnect means instant HTTPS | Plain HTTP, reuse or missing observation can yield zero |
| Retry all 429s or all POSTs | Respect policy and deduplication/cost contract; stop if ambiguous |
| `curl -f` verifies application correctness | Check expected HTTP status and parsed response contract |
| Add real token to `-H`, rely on quoting | Quoting is not secret protection; use approved injection |
| Print a restricted config to verify contents | Verify ownership, mode and synthetic response without printing secrets |
| Disable certificate validation for timeout diagnosis | Correct trust/identity instead; preserve verification |
| Publish output after timeout | Stage, verify, then publish only after complete success |

## 13. Worked numerical and logical reasoning

1. **Time conversions:** 0.260 seconds is 260 ms. 4 seconds is 4,000 ms. A hypothetical 340 ms transfer has six non-overlapping increments shown in section 6 totaling 340 ms. These are not measurements from the fixture.
2. **Remaining attempt budget:** 4 s maximum minus 1.5 s elapsed connection time leaves approximately 2.5 s, assuming no other effective earlier limit. The connection cap does not add time to the whole transfer cap.
3. **Additional attempts:** one initial attempt + one retry = two simple logical attempts. If 100 operations experience 20 retries, total attempts = 120; increase = (120−100)/100 × 100 = 20%.
4. **Backoff sum:** 1+2+4 = 7 seconds for three default waits in the illustrative no-hint case. Four 3 s attempt caps total 12 s; nominal combined schedule is 19 s. The actual retry window, outer cap, errors and server hint may shorten or change it.
5. **Retry-window crossing:** 0.1 + 1 + 2.4 = 3.5 s; last attempt begins at 1.1 s, within a 2 s retry-start window. Do not treat 2 s as a cancellation point.
6. **Nested budgets:** two layers each capable of two attempts can multiply to 2×2 = 4 underlying attempts; three layers to 2³ = 8 under the stated simplified worst-case assumptions. Count actual requests separately.
7. **Hypothetical cost:** If a service charges 2 artificial units per accepted request and both an initial and repeated request are accepted and billed, possible total is 4 units, of which 2 are additional. If only one is accepted, billing may differ. These are invented units, not prices or provider rules. A client cannot infer billing from a timeout.
8. **Sample statistics:** the four illustrative values 80, 90, 100, 130 ms sum to 400 ms and mean 100 ms. Range = 130−80 = 50 ms. Do not derive a reliable production percentile from four observations.
9. **Outer process cap:** 12 s initial limit plus 1 s kill-after grace gives nominal 13 s escalation point. OS scheduling and process behavior may affect actual completion; remote work is independent.
10. **Credential permissions:** octal 0600 gives the owner read (4) + write (2) = 6; group and other each 0. Octal 0700 for the directory gives owner read/write/traverse. This does not prove absence of ACLs, same-user access or privileged access.

## 14. Independent practice and mastery preparation

Complete these independently. Use paper reasoning or the supplied authorized isolated fixture only. Do not introduce new public endpoints or actual credentials. Do not ask an AI tool to generate your answers before making your own attempt. For empirical tasks, state a prediction, record the actual result and explain disagreements. Do not claim a pending test as completed.

1. Draw the path from curl through the resolver, kernel socket, transport, TLS and application, identifying at least four places a request could stall.
2. Explain the difference between the four time limits; design a bounded policy for a simple read-only local metadata check with one allowed retry.
3. Given a 3-second connection cap and 5-second transfer cap with connection established at 2.2 seconds, calculate the remaining nominal transfer time and explain why the caps are not additive.
4. Using an illustrative fresh HTTPS transfer with cumulative values 0.015, 0.045, 0.080, 0.090, 0.230 and 0.300 seconds, calculate valid phase increments and identify the assumptions. Explain why the first-byte interval is not pure compute time.
5. Explain why DNS milestone values on a numeric loopback URL cannot establish actual DNS query latency and why a zero TLS milestone is not a successful certificate test.
6. Independently identify transport failure, HTTP error and valid HTTP success with incorrect application data. Explain which evidence from Lessons 11–12 you need in addition to timing.
7. Predict the `/slow` and `/outer` outcomes before running the fixture; compare observed server counts and exit statuses, and explain any missing metric.
8. Predict the flaky and persistent retry counts. Record the measured attempt separation, final curl time and monotonic wall time. Explain what cannot be inferred from num_connects.
9. Explain why the retry window can be exceeded by a final permitted attempt. Use your own timing diagram and the fixture's overrun evidence.
10. For an illustrative server Retry-After of 30 seconds and an eight-second remaining operation budget, propose a safe decision; explain handling of date-format hints and clock uncertainty.
11. Design a paper policy for an ambiguous POST that might have created a model job. Explain the required deduplication and billing guarantees and how to reconcile when the contract is absent. Do not execute the POST.
12. Calculate the maximum simple nested logical attempts for two layers with two retries each. Discuss quota, concurrency and cost risks without making up actual prices.
13. Inspect the fixture's synthetic config mechanism. Explain which leak paths it reduces, which remain, why it must use the exact authorized origin, and what you would do after real secret exposure.
14. Compare a connection refusal with a response deadline using the reserved-port and delayed-response evidence. Form two competing hypotheses for a hypothetical production timeout and propose authorized evidence to distinguish them without modifying the network.
15. Write a short sanitized runbook containing admission, version checks, budgets, expected response contract, retry eligibility, status classification, credential policy, evidence, cleanup and an escalation path. Defend it orally without AI assistance.

## 15. Cleanup, mastery gate and downstream integration

The automated fixture stops its original child process, closes its own supplementary sockets, verifies the absence of its PID from scoped listener results and removes the synthetic config. This is evidence for the normal run; after interruption, inspect independently before assuming cleanup. Remaining output bodies are tiny local evidence files. Keep them only in the private directory for the exercise. Verify actual paths and names before removing owned files individually. Do not run recursive or wildcard deletion. Do not remove unrelated files, change another process or modify system configuration. Delete rejected staged output only under the approved evidence and retention policy. Never store real credentials in the workspace; if exposed, treat the event as an incident rather than ordinary cleanup. For any separate manual exercise, stop your own server through its own terminal and verify listener removal.

Before progressing, demonstrate without AI assistance that you can: identify applicable timeout layers; correctly interpret cumulative metrics; distinguish 28, 124, 7, 6, 22 and 60 at a conceptual level; independently verify at least one successful healthy GET and one negative outcome; explain the bounded retry and Retry-After behavior using actual server-count evidence; refuse blind replay of an ambiguous state-changing operation; handle the synthetic config privately; verify cleanup; and explain why a local timeout does not prove server cancellation or no billing. The learner's practical evidence, not completion of this reading, determines mastery. If a tool or environment prevents a required exercise, document the gap and complete authorized verification before claiming mastery. Critical safety failures, exposure of real secrets, unbounded retries, guessing endpoints or fabricating evidence block mastery.

The next file, `14-wget-downloads-resume-and-integrity-verification.md`, reuses bounded execution and the staging/integrity practices from Lesson 12 for file downloads and controlled resume. Lesson 15 extends TLS verification; Lesson 16 extends proxy behavior. Later SC08 service-health lessons reuse the layered status, timing and JSON contract workflow. Continue only after you can independently defend your timeout and retry policy within the authorized lab scope.
