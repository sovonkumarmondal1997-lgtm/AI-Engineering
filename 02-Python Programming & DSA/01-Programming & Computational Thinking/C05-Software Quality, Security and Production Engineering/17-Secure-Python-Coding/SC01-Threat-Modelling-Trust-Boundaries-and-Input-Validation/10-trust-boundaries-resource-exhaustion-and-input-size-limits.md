# Trust Boundaries, Resource Exhaustion and Input-Size Limits

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `17-Secure-Python-Coding/`  
**Subcategory:** `SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/`  
**Lesson:** 17.10 | Scheduled module file 03/18 | Category file 19/69  
**Baseline:** Python 3.13 | Suggested study: 3–5 hours including independent practice (adjust after the prerequisite check).

## 1. Purpose, prerequisites and learning outcomes

A Python application can reject injection attempts, authorize every request correctly and still be unavailable to legitimate users. Consider a report service that receives a valid document, loads the entire document into memory, creates a second copy while decoding, and produces a large report. Every step can be functionally correct while the combined workload exceeds available memory. Security includes availability, not just confidentiality and integrity.

In 17.01 you learned to identify an untrusted source and a sensitive sink. In 17.08 you learned to model threats and map them to controls and tests. Here, expand the resource-exhaustion threat from that model into measurable limits. The aim is to turn “do not consume too many resources” into an enforceable contract at each stage of a small Python workload. Later lessons apply the same thinking to deserialization, files, commands and HTTP clients.

### 1.1 Readiness diagnostic

| Prerequisite | Check before starting | Remediation if blocked |
|---|---|---|
| M06 — exceptions and validation | Write an explicit `raise ValueError` guard and explain cleanup on failure. | Revise boundary validation and `with`. |
| M07 — streaming and structured data | Explain why `read()` without a size and `readline()` without a limit can allocate large objects. | Revisit streaming and file encodings. |
| M15 — bytes and binary data | Explain the difference between Unicode character count and UTF-8 byte count. | Revise bytes, decoding and compression basics. |
| M09 — testing | Write a normal, exact-boundary and above-boundary test; verify the expected exception. | Revisit parametrization and isolated tests. |
| 17.01 and introductory 17.08 | Identify the input boundary, protected resource and unsafe sink for a local report application. | Review input validation and the threat register. |

Study order: understand the resource model → define limits → trace a bounded reader → implement and test a small service → model other boundaries → complete an unseen variation without AI → document evidence. Do not treat prior reading as proof of competence.

By the end, you should be able to:

- Explain how valid or invalid workloads can degrade availability and distinguish resource exhaustion from other denial-of-service mechanisms.
- Identify CPU, memory, storage, network, worker, descriptor, output and time budgets at application trust boundaries.
- Specify units, inclusive limits, enforcement points, ownership and failure behavior; distinguish byte limits, record limits, quotas, rates and concurrency.
- Read a bounded binary stream without assuming one read fills the requested size; reject oversized input before parsing.
- Prevent excessive record/field processing and response growth in a controlled local service, including cleanup on failure.
- Reason about parser depth, decompression expansion, unbounded iteration, subprocess output, timeouts and runtime isolation without producing dangerous workloads.
- Demonstrate actual rejection, no downstream effects and recovery using independent test oracles; explain residual risks and engineering trade-offs.

## 2. Foundations: resources and trust boundaries

### 2.1 What is a resource?

A resource is a finite capability that software consumes or holds while doing work. A single request may consume several resources at once. The operating system manages physical memory, virtual memory, processes, files and network buffers; Python allocates objects and invokes operating-system and library interfaces. A Python variable is not a reservation of just the payload's bytes: containers, object metadata, temporary copies and native library allocations contribute to process memory too.

| Resource | Unit or measure | Example of consumption | Consequence of exhaustion |
|---|---|---|---|
| CPU | CPU seconds, cores, work units | Parsing, validation, inference, sorting | Other work slows or queues up |
| Memory | Bytes, resident memory, allocation size | Strings, dictionaries, decompressed data | Allocation failure or process termination under memory policy |
| Storage | Bytes, files/inodes | Uploads, temporary files, logs, checkpoints | Writes fail; recovery may be impaired |
| Network | Bytes/request, bytes/sec, connections | Uploading data, downloading reports | Saturated bandwidth or connection pool |
| Handles/workers | Open files, sockets, tasks, active jobs | Retaining open streams or waiting on dependencies | New work cannot acquire a slot |
| Time | Seconds, overall elapsed deadline | Waiting for I/O, queueing, computation | User deadlines missed even when CPU usage is low |
| External spend | Request count, tokens, compute units or currency | Model inference, third-party API use | Budget exceeded despite local system remaining healthy |

A workload includes the supplied data and the work requested on it. For instance, a request to summarize 10 records and a request to summarize millions of records can have the same schema but very different costs. An authenticated customer, a buggy scheduled job, an internal service, a file from a trusted colleague and an LLM-generated tool call can all exceed safe resource budgets. Trust is limited to a specific claim; identity is not permission to use unlimited resources.

### 2.2 Resource exhaustion and denial of service

Resource exhaustion occurs when consumption or retention of finite capacity prevents normal operation. A denial of service (DoS) is loss or degradation of availability; exhaustion is one possible cause. Distributed denial of service (DDoS) involves multiple sources; network-scale defenses are outside this Python lesson. Resource depletion may be accidental or deliberate. The weakness is an absent, insufficient or incorrectly enforced resource contract. A large input alone is not evidence of a security incident. Consider context, capacity, repeated behavior and ownership before classifying an event.

A request can be small yet expensive. Examples include a valid request that asks for more results than the client needs, a compressed file whose expanded representation is larger than its encoded representation, a nested document that requires substantial parser work, or a slow dependency holding a worker slot. Conversely a large sequential file can be processed safely if streaming, disk, output and time budgets match the workload. There is no universal “safe file size.”

A useful distinction:

| Concept | Meaning | Example policy (illustrative) |
|---|---|---|
| Limit | Maximum allowed quantity for one operation | 256 input bytes per local lab request |
| Quota | Allowance across operations in a scope and often a window | A tenant may store 50 MiB of synthetic reports |
| Rate limit | Maximum admitted work/events per interval | A tenant gets 10 requests per minute |
| Concurrency limit | Maximum simultaneously active operations | At most 2 report workers |
| Deadline | Latest permitted completion time | Overall 2 seconds from admission |
| Timeout | Maximum duration associated with an operation or phase | A read should not wait indefinitely |
| Backpressure | Signal or mechanism that limits upstream production when downstream cannot keep up | Stop admitting work when a bounded queue is full |
| Resource leak | Resource remains held longer than intended | File handle never closed after a validation error |

A rate limit alone does not bound in-flight work if requests take a long time. A concurrency limit alone does not bound the queue or total work over time. A size limit alone does not bound time. Apply complementary controls.

### 2.3 Draw the trust boundary before choosing a limit

Extend the 17.08 local report-service model with resource-related assets. Dashed lines below indicate logical control boundaries, not operating-system isolation.

```text
User / file / tool result (untrusted bytes and requested work)
                         |
------------- admission / authority boundary -------------
       validate operation and permission; reserve budget
                         |
------------- input / transport boundary -----------------
       enforce actual bytes, format, input time, source policy
                         |
------------- interpretation boundary --------------------
       bounded parsing, record count, field sizes, depth
                         |
       domain computation (work budget, cooperative checks)
                         |
------------- output / side-effect boundary --------------
       output cap, safe encoding, commit only after acceptance
                         |
       caller / controlled store

On rejection: stop new work -> discard tentative state
            -> release owned resources -> safe failure signal
```

The lab implements the input, interpretation and output boundaries with local data. Authentication, authorization, service admission, real storage and worker isolation remain design responsibilities outside it. An upstream authorized caller must reserve capacity and supply the correct owned stream. Do not pass an untrusted Python stream object implementing arbitrary methods into a privileged interpreter: the lab assumes trusted adapter code, with only its bytes untrusted.

| Threat carried forward from 17.08 | Affected asset | Control and owner | Test or review | Residual risk |
|---|---|---|---|---|
| Input exceeds stated byte budget | Memory, bandwidth | Adapter limits actual bytes | 255/256/257 bytes, short reads | Earlier transport buffering |
| Too many small records or fields | CPU and memory | Parser caps counts/lengths | Count and length boundary tests | Parser implementation cost |
| Slow source or dependency | Workers and time | Adapter timeout; service deadline | Fake clock and I/O failure tests; transport review | Blocking read may not return promptly |
| Expanding compressed data or complex structure | Memory/CPU | Format policy and expansion limits | Tiny local compressed cases; depth model | Native decompressor cost |
| Large report or child output | Memory, storage | Output cap; process owner | Reject before returning; design child-output limits | Buffering by transport or native code |
| Many individually acceptable requests | Shared capacity and fairness | Admission owner: bounded queue, quotas, concurrency | Capacity calculation; later integration tests | Burst traffic and shared dependencies |

The first five controls have selected local evidence or a clearly labelled conceptual check. The last row requires a real service admission layer and is not tested here. Update the threat register when adding new inputs, formats, dependencies or output sinks.

## 3. Derive resource limits from the workload contract

### 3.1 Units, scope and exact boundaries

Start with the largest legitimate input the feature needs. Decide what is counted, where the count is enforced, and how failure is communicated. Use integer byte and record budgets when possible. A byte cap is not a character cap: the string `é` has one Unicode code point but two UTF-8 bytes. One visible grapheme may contain multiple code points. For network/file capacity, count encoded bytes; for display semantics, define the relevant text length separately. Validate again after any normalization that can change size.

`1 KiB = 1024 bytes`, `1 MiB = 1024 × 1024 bytes`. Do not silently confuse decimal MB with MiB. If the allowed size is B and the maximum is inclusive, size B is accepted by the size gate; B+1 is rejected. Acceptance by a size gate does not prove format, permissions or semantic validity. For example, an empty stream meets a 256-byte cap but can violate a nonempty batch requirement.

Define policy in trusted code/configuration, not from the same untrusted request. A negative count or timeout, a boolean interpreted as an integer, zero used where an API interprets it as unlimited, NaN or infinity in time settings, and overly generous administrator defaults all deserve explicit checks. In production, configuration should fail at startup rather than disable safeguards silently. Use `raise`, not `assert`, to enforce a runtime policy.

### 3.2 Work amplification and capacity reasoning

Consider an illustrative service whose measured per-worker peak memory is not yet known. For planning only, suppose a process has 128 MiB available for application workloads, reserves 32 MiB for fixed overhead and wants 24 MiB of safety headroom. The remaining budget is 72 MiB. If an independently measured conservative request peak is 12 MiB, an initial ceiling would be `floor(72 / 12) = 6` concurrent requests. With an 8 MiB shared queue/buffer reservation, the calculation changes to `floor((72 - 8) / 12) = 5`. These are arithmetic illustrations, not actual memory measurements or safe deployment settings. Real requests interact with caches, runtime allocator behavior, native libraries, OS buffers, other processes and tail cases. Measure representative peaks later in M21, load-test in an authorized environment and leave headroom.

If each request admits at most 256 input bytes and 6 requests run at once, raw input payload bytes alone are at most 1536 bytes. That is **not** a bound on RSS. Each parser may allocate decoded text, records, result buffers and temporary objects. A queue of 20 items that each retain a 256-byte body adds up to 5120 payload bytes plus overhead; an unbounded queue invalidates the calculation. In practice bound the queue by count and bytes and reject or defer safely rather than keep allocating memory.

If an encoded 20-byte toy payload expanded to 80 bytes, its output/input ratio would be 4. If the output cap is 64 bytes, reject even if the encoded input is within its cap. For compressed input use both encoded and decoded limits; ratio limits may supplement absolute caps but do not replace them. This toy calculation is not a recipe to produce an exhaustion payload.

### 3.3 Choose an enforcement point before expensive work

| Stage | Policy | Why enforce here? |
|---|---|---|
| Before accepting work | Authority, queue slots, tenant quota, format/declared length where available | Avoid unnecessary reservations or reads |
| While receiving | Actual cumulative bytes, bounded chunks, transport/read timeout | A declaration may be absent, incorrect or refer only to compressed bytes |
| Before parsing | Admitted input limit, permitted format | Avoid calling a costly parser on data already known to be too large |
| During parsing | Record/field/token/depth limits, numeric constraints | Valid bytes can create too many objects or excessive work |
| During computation | Work-unit budget, cancellation/deadline checks | Cap application work rather than rely on hope |
| Before/while output | Encoded output size, record count, sink quota | Avoid allocating a giant response before measuring it |
| On every exit path | Release/close/rollback owned resources | Failures must not accumulate resource leaks |

Do not use an unbounded read followed by `len` as the primary admission check: the allocation has already occurred. An early metadata check is helpful but not authoritative. For a file, the reported size can change, and some special streams do not have a meaningful size. For HTTP, the framing-aware server must enforce actual body limits; do not manually read past a request boundary on a persistent connection. The lab reads a finite stream dedicated to one request; its extra-byte probe would not be a generic HTTP parser.

## 4. Bounded reading and processing

### 4.1 Why a single `read(limit + 1)` is not always enough

On a blocking binary file or `BytesIO`, requesting B+1 bytes is a useful small-input pattern: if you obtain B+1, the byte cap was exceeded. But some stream adapters can return a short, nonempty chunk even though more bytes will arrive. A short read does not generally prove end-of-input. In this lesson's blocking finite-stream contract, a return of `b''` means EOF; a nonblocking adapter returning `None` or raising `BlockingIOError` needs different handling, not a busy retry loop. The code rejects incompatible stream behavior rather than pretending it is EOF.

A robust reader asks for at most the smaller of the configured chunk size and its remaining budget plus one byte. It accumulates only admitted chunks, rejects an extra byte immediately and does not invoke the parser until EOF confirms the whole request is admitted. When the buffer already holds exactly B bytes it must still determine whether the stream has ended. The final probe is at most 1 byte. Do not use `read(0)` for this test: it can return empty bytes without proving EOF. Do not consume the entire source just to discover its size.

```text
B = 8, chunk = 3 (toy budget)
read(3) -> b'abc'    admitted = 3
read(3) -> b'd'      admitted = 4, not EOF
read(3) -> b'efg'    admitted = 7
read(2) -> b'h'      admitted = 8
read(1) -> b''       accept exactly 8 bytes

Alternative final read(1) -> b'i': reject; no parser call.
```

A `bytearray` is useful for accumulating chunks because extending it avoids repeatedly concatenating the entire immutable `bytes` object. Converting it into `bytes` creates another representation and may briefly increase memory. The reader bounds application payload accumulation, not the underlying adapter's buffers or object overhead. The adapter must implement the `read(n)` contract; testing a synthetic adapter's violation is not protection from arbitrary Python code.

### 4.2 Small buffered batches versus true streaming

There are two common designs:

- **Admission then parse:** receive a deliberately small bounded body, then validate and process it. This is easy to reason about and makes rejection before parsing possible. It uses memory proportional to the allowed byte count.
- **Incremental streaming:** process bounded chunks or records without retaining the entire body. Maintain cumulative byte/row counts, cap incomplete record buffering, and enforce per-record and overall deadlines. A malformed late record can appear after earlier records were handled, so do not emit irreversible effects unless the protocol defines partial success. Use a transaction, bounded staging area or explicit checkpoint semantics when needed.

An iterator is not automatically bounded. A line may be arbitrarily long. `list(iterator)` can materialize an unbounded sequence; `for line in stream` can allocate a huge line. A `readline(max_line_bytes + 1)`-style approach on a suitable binary stream can help, but the adapter's line semantics and cumulative byte accounting must be understood. For CSV with quoted newlines or JSON documents, physical lines are not necessarily logical records. Choose a parser compatible with the actual grammar and limits, and do not invent a simplistic split strategy for complex formats.

The guided lab intentionally chooses a very simple ASCII line protocol with no quoting, fixed separators and a small buffered body. It does not claim to parse general CSV or JSON. Use this small example to learn resource accounting, not as a general ingestion framework.

### 4.3 Structural and parser complexity

Input byte count limits the encoded data, but it does not by itself guarantee an acceptable parse cost or memory peak. An object parser may create nested structures, lists, maps or numeric objects. Set limits on nesting depth, total nodes, arrays/maps, record count, individual strings and numeric length/range when the domain permits. If the parser accepts a depth setting, configure and test it before parsing expensive structures. Post-parse inspection catches domain violations, not work already performed by the parser. A naive character count of brackets is not a JSON depth parser because strings and escapes can contain brackets. Python's standard `json.loads` does not offer a documented general `max_depth` argument; do not invent one. When arbitrary structures are needed, select a parser with verified constraints, limit bytes before parsing and consider separate process isolation.

Define depth convention before testing: let the root scalar have depth 0, and each nested container increase depth by 1. For a policy maximum of 2 containers, `[]` has container depth 1, `[[]]` depth 2, `[[[]]]` depth 3 and is rejected. A wide list can have depth 1 but many items; depth and count limits complement each other. These tiny shapes suffice for reasoning. No deep recursion stress experiments are required. Recursive traversal consumes call frames; iterative traversal consumes an explicit worklist. Both need node/work limits. Python's recursion limit protects certain interpreter recursion paths; it is not an application-specific parser budget.

Regex validation can also be costly depending on the expression and input. Prefer simple fixed grammars, length checks before matching, and reviewed expressions rather than complex ambiguous patterns. Avoid trying to benchmark pathological patterns on your machine. Convert numeric text only after limiting its representation; validate the resulting range. Even then, per-record limits do not replace cumulative limits.

## 5. Time, output and runtime controls

### 5.1 Timeout versus deadline

A phase timeout limits a particular operation (such as a connection or read) according to that API's semantics. A deadline limits elapsed time across an entire workflow, including queueing, retries and work if the contract includes them. If a 2-second budget starts at admission and a first phase consumes 0.7 seconds, only 1.3 seconds remain; giving the next phase a fresh 2 seconds would violate that overall budget. Use a monotonic clock for elapsed intervals, not a wall clock that can be adjusted. Its absolute origin is unspecified; use differences or a deadline computed from the same clock.

A cooperative deadline check asks whether time has expired before and after operations and between work units. It cannot preempt a blocked `read()` or a long C/library call. A real service should propagate remaining budget to transport APIs, bound queue wait and expensive tasks, and use supervised isolation/cancellation as appropriate. Thread cancellation is not a universal mechanism for safely stopping arbitrary Python or native computation. A timeout error must not be reported as a hard guarantee that a child or remote job stopped. M18 covers retries and graceful shutdown; M19 covers concurrency in depth.

### 5.2 Output and subprocess budgets

Output is also input to a different component. A request that asks for every matching record can force serialization, memory allocation and transmission. Use pagination, field selection, row/byte limits and bounded output buffers. If the contract promises all-or-nothing output, do not publish a partial result as success. If the protocol allows streaming partial results, define how truncation, terminal failure and resume are represented.

For subprocesses, a timeout and `shell=False` solve different problems from output growth. `subprocess.run(..., capture_output=True)` collects captured output in memory; even a finite duration does not establish a byte cap. `Popen.communicate()` also buffers data and is unsuitable for unlimited output. A supervised subprocess design should select a fixed trusted executable/arguments, enforce an output budget across stdout and stderr, drain both streams without deadlock, stop and reap children on failure and account for child descendants and platform differences. Redirecting output to disk moves the capacity risk; disk quota is still required. A `Popen.communicate(timeout=...)` timeout does not itself kill the child; `run` has different cleanup semantics. Do not implement a general command runner here. The actual lab invokes no external commands or network requests. M17.04 owns subprocess security.

### 5.3 Compressed and archived inputs

Compression represents content using fewer bytes in many cases. The compressed byte count and expanded byte count are separate trust boundaries. A file extension or a metadata size is not a trusted measurement of decompressed data. When compressed inputs are unnecessary, reject the format. When required, cap compressed bytes, expanded bytes, number of archive members, per-member size, nesting and processing time; verify paths separately and constrain storage. Never use a decompress-all API and then check its length as the primary defense.

A small zlib example later illustrates the bounded-output API for a *single complete zlib stream*, not gzip, ZIP, tar or arbitrary archives. Reject trailing data and incomplete streams for this intentionally narrow format. This is only an output-size control; it does not prove a CPU bound, comprehensive parser safety or trusted provenance. Refer to M15 for binary formats and later 17.02 for object deserialization.

### 5.4 Application limits and operating-system isolation

Application guards reject requests gracefully and can express business-specific budgets. OS or orchestration controls can constrain the impact of a process that does not cooperate. Examples: process CPU/address-space/file-size limits where supported, isolated worker processes, cgroups on Linux, platform-specific job controls on Windows, filesystem quotas, bounded connections and network policies. The Python `resource` module is Unix-specific and availability of individual limits varies. A virtual environment isolates Python dependencies, not CPU, permissions or memory. A container alone is not a security guarantee; limits must be configured, understood and verified. Do not change OS settings, create heavy workloads or run as an administrator for this lesson. Hard isolation, capacity engineering, production load testing and distributed admission belong to later systems/DevOps disciplines.

## 6. Guided lab — bounded local quantity-report service

### 6.1 Overview, environment and safety contract

**Purpose:** implement independent byte, record, field, output and cooperative time limits; demonstrate no parse on oversize, cleanup on all ordinary exit paths and recovery on a fresh request. Difficulty: intermediate within M17; prerequisites §§1–5 and pytest. Inputs are exclusively small synthetic bytes in `io.BytesIO` or a trusted blocking adapter. No real reports, external targets, real secrets, server, network, filesystem modifications by the application or subprocess invocation. The companion compression function uses tiny fixed local fixtures. Use Python 3.13 and already approved pytest in an isolated virtual environment. If pytest is unavailable, follow M08 approved dependency setup; record provenance, exact versions and unresolved checks. No paid resources are needed.

Create the following two temporary practice files in a new directory you own, outside the curriculum tree. They are learner-created working files, not additional curriculum entries. Read the code before running. No elevated privileges. Stop if execution unexpectedly hangs, uses external data or creates unplanned files. Each delivered test uses at most a few hundred bytes of payload plus normal interpreter/test overhead; never scale to real exhaustion. On completion close the environment and remove only the disposable files you created if no longer required. Do not delete unrelated paths.

```text
resource-practice/             (disposable local working directory)
  resource_lab.py
  test_resource_lab.py
```

Inspect your active interpreter; use the Python executable in your chosen environment (activation is OS-specific):

```text
python --version
python -m pip --version
python -m pytest --version
python resource_lab.py
python -O resource_lab.py
python -m pytest --collect-only -q test_resource_lab.py
python -m pytest -q test_resource_lab.py
```

### 6.2 Requirements and invariants (write these down before implementation)

Protocol: each nonempty record is `label,quantity` in ASCII, with LF as a separator and optional one terminal LF. No headers, whitespace trimming, CRLF, quoting, blank rows or Unicode labels. Labels contain 1–8 lowercase ASCII letters. Quantities contain 1–3 ASCII digits, representing integers 0–100 inclusive; leading zeros accepted. A batch contains 1–4 records by default. Duplicates are allowed; the report counts records and sums quantities, not unique labels. The response is ASCII `count=N;total=M` with no trailing newline. These restrictions are educational choices, not universal production file rules.

| ID | Requirement / default policy | Observable behavior |
|---|---|---|
| R1 | Actual input ≤ 256 bytes; chunk ≤ 16 bytes | Reject 257+ before parser; short reads continue until EOF |
| R2 | 1–4 records, label 1–8 bytes, numeric field 1–3 bytes, quantity 0–100 | Explicit stable rejection reason for malformed input; valid zero retained |
| R3 | Encoded result ≤ 32 bytes | Return complete result only, reject if output budget would be violated |
| R4 | Cooperative time budget 2.0 seconds by default | Deadline checked before/after reads and parser/aggregation checkpoints; exact deadline rejected |
| R5 | Ownership of provided stream transferred to `process_owned` | Close on success, policy rejection and simulated read failure; no persistent writes |
| R6 | Config limits validated and constrained to small lab ceilings | Cannot request unbounded/negative/bool limits or non-finite duration |
| R7 | Optional compressed format cap: encoded ≤ 64 bytes, expanded ≤ 64 bytes | Accept one complete zlib stream only; reject excess, malformed, incomplete or trailing data |

The byte ceiling can be reached by input that violates a later grammar check; test the byte gate independently. With the default row and field budgets, all valid batches are considerably smaller than 256 bytes. The output gate is normally nonbinding by default; tests lower it using a trusted policy to demonstrate enforcement. The lab has no external state or real authentication: caller authority, admission quotas and transport isolation are assumed upstream. `process_owned` returns only when `with` exits successfully. If a real stream's close itself fails, that error can propagate and may supersede an earlier error; adapters require their own close-failure policy. Low-level helpers borrow resources and do not close them.

Preconditions: finite blocking dedicated binary stream with `read(n)` returning at most n bytes and `b''` on EOF; trusted Python adapter; validated policy; trusted monotonic clock. Postconditions: on success, an exact bounded byte response; on invalid inputs, `Rejected` with a stable code; on I/O exceptions, propagate instead of silently treating failure as EOF. No external effects in either case. Invariants: retained input never exceeds B before the final conversion; requested read length always positive and ≤ chunk; parser not called until admission succeeds; row count bounded before list construction; each numeric conversion occurs only after length and digit checks; result length verified before return. Time checks are cooperative only, not preemptive.

### 6.3 Implementation — `resource_lab.py`


```python
from dataclasses import dataclass
from io import BytesIO
import math
import time
from typing import BinaryIO, Callable
import zlib


class Rejected(ValueError):
    """Stable, non-sensitive rejection code for this local protocol."""


@dataclass(frozen=True)
class Limits:
    input_bytes: int = 256
    chunk_bytes: int = 16
    records: int = 4
    output_bytes: int = 32
    seconds: float = 2.0

    def __post_init__(self) -> None:
        for value, ceiling in (
            (self.input_bytes, 256), (self.chunk_bytes, 16),
            (self.records, 4), (self.output_bytes, 32),
        ):
            if type(value) is not int or not 1 <= value <= ceiling:
                raise ValueError("invalid integer limit")
        if (type(self.seconds) not in (int, float)
                or not 0 < self.seconds <= 2
                or not math.isfinite(self.seconds)):
            raise ValueError("invalid duration")


Clock = Callable[[], float]


def check_time(deadline: float, clock: Clock) -> None:
    if clock() >= deadline:
        raise Rejected("deadline")


def read_bounded(stream: BinaryIO, limits: Limits,
                 deadline: float, clock: Clock) -> bytes:
    buffer = bytearray()
    while True:
        check_time(deadline, clock)
        request = min(limits.chunk_bytes,
                      limits.input_bytes - len(buffer) + 1)
        part = stream.read(request)
        check_time(deadline, clock)
        if type(part) is not bytes or len(part) > request:
            raise Rejected("stream_contract")
        if not part:
            return bytes(buffer)
        if len(buffer) + len(part) > limits.input_bytes:
            raise Rejected("input_size")
        buffer.extend(part)


def parse_records(raw: bytes, limits: Limits,
                  deadline: float, clock: Clock) -> list[int]:
    check_time(deadline, clock)
    if not raw:
        raise Rejected("empty")
    # One terminal LF is a delimiter, not an extra record.
    count = raw.count(b"\n") + (not raw.endswith(b"\n"))
    if count > limits.records:
        raise Rejected("record_count")
    body = raw.removesuffix(b"\n")
    values = []
    for row in body.split(b"\n"):
        check_time(deadline, clock)
        if row.count(b",") != 1:
            raise Rejected("record_shape")
        label, digits = row.split(b",", 1)
        if not 1 <= len(label) <= 8 or not all(
            97 <= byte <= 122 for byte in label
        ):
            raise Rejected("label")
        if not 1 <= len(digits) <= 3 or not digits.isdigit():
            raise Rejected("quantity_format")
        quantity = int(digits)
        if not 0 <= quantity <= 100:
            raise Rejected("quantity_range")
        values.append(quantity)
    check_time(deadline, clock)
    return values


def process_owned(stream: BinaryIO, limits: Limits = Limits(),
                  clock: Clock = time.monotonic) -> bytes:
    with stream:
        deadline = clock() + limits.seconds
        raw = read_bounded(stream, limits, deadline, clock)
        values = parse_records(raw, limits, deadline, clock)
        check_time(deadline, clock)
        result = f"count={len(values)};total={sum(values)}".encode("ascii")
        # Result allocation is already bounded by the record/range policy.
        if len(result) > limits.output_bytes:
            raise Rejected("output_size")
        check_time(deadline, clock)
        return result


def expand_small_zlib(raw: bytes, *, output_limit: int = 64) -> bytes:
    """Bounded expansion of one small, already admitted zlib stream."""
    if type(output_limit) is not int or not 1 <= output_limit <= 64:
        raise ValueError("invalid expansion limit")
    if type(raw) is not bytes:
        raise Rejected("compressed_type")
    if len(raw) > 64:
        raise Rejected("compressed_size")
    decoder = zlib.decompressobj()
    try:
        result = decoder.decompress(raw, max_length=output_limit + 1)
    except zlib.error:
        raise Rejected("compressed_format") from None
    if len(result) > output_limit:
        raise Rejected("expanded_size")
    if not decoder.eof or decoder.unused_data or decoder.unconsumed_tail:
        raise Rejected("compressed_format")
    return result


def main() -> None:
    print(process_owned(BytesIO(b"apple,0\npear,12\n")).decode("ascii"))
    try:
        process_owned(BytesIO(b"apple,101"))
    except Rejected as exc:
        print(f"rejected: {exc}")
    print(expand_small_zlib(zlib.compress(b"demo")).decode("ascii"))


if __name__ == "__main__":
    main()
```

### 6.4 Execution trace and reasoning

Before executing, calculate the report for `b"apple,0\npear,12\n"` manually. There are 16 bytes (8 for the first record including LF and 8 for the second). The default reader requests 16 bytes, receives 16 and asks for another bounded chunk to confirm EOF; it returns the admitted body. The LF count is 2 and the body ends in LF, so the record count is 2. After removing one terminal LF, the parser splits two rows. It converts `b'0'` to 0 (not missing) and `b'12'` to 12. The output is 16 bytes, `count=2;total=12`. The output limit is 32 bytes. After the final time check the `with` statement exits, closing the stream. An empty batch passes the byte gate but fails the record contract. An invalid quantity in the final record causes a rejection without returning an earlier record's partial result.

Read the source in this order:

1. `Limits` is a frozen dataclass holding trusted validated settings. `__post_init__` runs after initialization; it rejects invalid policies rather than interpreting them as unlimited. Exact type checks exclude `bool`, which is a subclass of `int`. The default instance is safe to share here because all fields are immutable scalars and the dataclass is frozen. This is not a general guarantee that every frozen dataclass is deeply immutable.
2. `check_time` compares the supplied clock reading with the absolute deadline. At equality it rejects. The clock is injectable for tests; callers must not control it through input data. In a real adapter the time budget must start at the appropriate ingress point, not necessarily when this function begins.
3. `read_bounded` loops over at most 16 requested bytes each time. The remaining-budget expression always has a positive value as long as the invariant holds. Short reads are accumulated. `b''` indicates completion under the defined contract. If the next chunk would exceed the limit, reject before extending the buffer. This uses the extra byte to detect excess without retaining it.
4. `parse_records` relies on the previously admitted small payload; it is an internal stage, not a general public parser for arbitrary bytes. Count newlines before splitting into rows. A terminal LF is a delimiter; a second terminal LF creates a blank row and is invalid. `removesuffix` removes at most one matching suffix. Every row must contain one comma. The label's ASCII range is checked after length validation; `bytes.isdigit()` tests ASCII decimal digits. The integer conversion runs only after the representation is bounded. The numeric domain is checked independently of format.
5. `process_owned` is the public orchestration boundary for an owned, dedicated stream. `with stream:` manages closure under the standard stream contract, including exceptions. The parser is not invoked on byte rejection or expiration detected in reading. Domain results are retained locally until validation completes. The return expression is computed before exiting the context; the caller does not receive it if cleanup raises. No database, filesystem or remote sink is touched by the service.
6. `expand_small_zlib` handles a separate optional demonstration, not an automatically recognized report format. The input is assumed already received in a bounded adapter; checking `len(raw)` inside this function cannot undo prior allocation. `decompressobj().decompress` uses a strictly positive maximum output length of cap+1. Zero is not safe for this purpose because that API interprets zero as no output limit. Check excess, end-of-stream, unused trailing bytes and unconsumed compressed bytes. Do not call unbounded `flush()` to try to repair truncated input. The result is a bounded byte string; if it were sent to a parser, the parser's own structural checks would still be required. The compression helper has no separate deadline or OS isolation and should only be used as the tiny standalone example here.

Expected driver output (predict, then compare with your own observation):

```text
count=2;total=12
rejected: quantity_range
demo
```

**Cost analysis:** let B be admitted bytes, C the positive requested chunk cap and R the admitted record count. Under a conforming finite stream, each successful nonempty read consumes at least one byte. There can be at most B+1 nonempty reads including the excess probe and at most one EOF check, even if reads are very short. With full chunks the number is approximately `ceil(B/C)+1` for accepted bodies; a short read changes that estimate. Application scanning, byte copying and parsing are linear in the admitted body size for this simple grammar; numeric conversion uses at most 3 digits per record, and aggregation is O(R). Extra payload storage is O(B+R), including temporary copies, not exactly B bytes. Real stream call time is excluded from the CPU complexity estimate. `sum` never sees more than four values, each ≤100. Thus the largest result under the default domain policy is `count=4;total=400` (17 bytes); it is safe to construct this tiny result before measuring. A general serializer that can produce an unbounded result must enforce budgets during encoding, not after building the whole string. These are theoretical bounds on the selected application code, not measured process memory or a wall-clock guarantee.

### 6.5 Verification — `test_resource_lab.py`

Write expected values from the requirements first. The tests exercise actual reader, parser, report construction and decompression behavior; only the parser at the rejection boundary and the clock/adapter are replaced in selected tests. A test double cannot establish real network timing or OS resource enforcement. Keep the exact test inventory. Never weaken the tests just to obtain green output.


```python
from io import BytesIO
import zlib

import pytest
import resource_lab as lab


class TrackingStream(BytesIO):
    def __init__(self, data, short=None):
        super().__init__(data)
        self.requests = []
        self.delivered = 0
        self.short = short

    def read(self, n=-1):
        self.requests.append(n)
        if self.short is not None:
            n = min(n, self.short)
        part = super().read(n)
        self.delivered += len(part)
        return part


@pytest.mark.parametrize("n", [0, 1, 255, 256])
def test_reader_exact_bytes(n):
    with TrackingStream(b"x" * n, short=3) as stream:
        got = lab.read_bounded(stream, lab.Limits(), 2, lambda: 0)
        assert got == b"x" * n
        assert all(1 <= size <= 16 for size in stream.requests)
        assert stream.delivered == n
        if n == 256:
            assert stream.requests[-1] == 1


@pytest.mark.parametrize("n", [257, 260])
def test_oversize_never_parses(monkeypatch, n):
    stream = TrackingStream(b"x" * n, short=3)
    calls = []

    def forbidden(*args):
        calls.append(args)
        raise AssertionError("parser called on rejected input")

    monkeypatch.setattr(lab, "parse_records", forbidden)
    with pytest.raises(lab.Rejected, match="^input_size$"):
        lab.process_owned(stream, clock=lambda: 0)
    assert calls == []
    assert stream.closed
    assert stream.delivered == 257
    assert all(1 <= size <= 16 for size in stream.requests)


@pytest.mark.parametrize("raw,want", [
    (b"a,0", b"count=1;total=0"),
    (b"a,001\n", b"count=1;total=1"),
    (b"abcdefgh,100", b"count=1;total=100"),
    (b"a,1\na,2\nb,3\nc,4\n", b"count=4;total=10"),
    (b"a,100\nb,100\nc,100\nd,100", b"count=4;total=400"),
])
def test_valid_batches(raw, want):
    stream = TrackingStream(raw, short=1)
    assert lab.process_owned(stream, clock=lambda: 0) == want
    assert stream.closed


@pytest.mark.parametrize("raw,code", [
    (b"", "empty"), (b"\n", "record_shape"),
    (b"a,1\n\n", "record_shape"), (b"a,1,2", "record_shape"),
    (b"a1,1", "label"), (b",1", "label"),
    (b"abcdefghi,1", "label"), (b"\xc3\xa9,1", "label"),
    (b"a,", "quantity_format"), (b"a,0000", "quantity_format"),
    (b"a,-1", "quantity_format"), (b"a,1\r\n", "quantity_format"),
    (b"a,101", "quantity_range"), (b"a,999", "quantity_range"),
    (b"a,1\n" * 5, "record_count"),
])
def test_invalid_batches(raw, code):
    stream = TrackingStream(raw)
    with pytest.raises(lab.Rejected) as exc:
        lab.process_owned(stream, clock=lambda: 0)
    assert str(exc.value) == code
    assert stream.closed


@pytest.mark.parametrize("cap,accepted", [(14, False), (15, True), (16, True)])
def test_output_boundary(cap, accepted):
    stream = BytesIO(b"a,0")
    limits = lab.Limits(output_bytes=cap)
    if accepted:
        assert lab.process_owned(stream, limits, lambda: 0) == b"count=1;total=0"
    else:
        with pytest.raises(lab.Rejected, match="^output_size$"):
            lab.process_owned(stream, limits, lambda: 0)
    assert stream.closed


@pytest.mark.parametrize("field,value", [
    ("input_bytes", 0), ("input_bytes", -1), ("input_bytes", 257),
    ("chunk_bytes", True), ("chunk_bytes", 17), ("records", 5),
    ("records", 2.0), ("output_bytes", 33), ("seconds", float("nan")),
    ("seconds", float("inf")), ("seconds", 0), ("seconds", True),
    ("seconds", 3),
])
def test_bad_configuration(field, value):
    with pytest.raises(ValueError):
        lab.Limits(**{field: value})


class FakeClock:
    now = 0.0

    def __call__(self):
        return self.now


class SlowRead(TrackingStream):
    def __init__(self, clock):
        super().__init__(b"a,1")
        self.clock = clock

    def read(self, n=-1):
        result = super().read(n)
        self.clock.now = 2.0
        return result


def test_deadline_after_read_never_parses(monkeypatch):
    clock = FakeClock()
    stream = SlowRead(clock)
    calls = []
    monkeypatch.setattr(lab, "parse_records", lambda *args: calls.append(args))
    with pytest.raises(lab.Rejected, match="^deadline$"):
        lab.process_owned(stream, clock=clock)
    assert stream.closed and calls == []
    assert len(stream.requests) == 1


def test_deadline_before_read():
    stream = TrackingStream(b"a,1")
    with stream, pytest.raises(lab.Rejected, match="^deadline$"):
        lab.read_bounded(stream, lab.Limits(), 2, lambda: 2)
    assert stream.requests == [] and stream.closed


def test_deadline_during_parser():
    # Initial check passes; first row passes; second row expires.
    times = iter([0, 0, 2])
    with pytest.raises(lab.Rejected, match="^deadline$"):
        lab.parse_records(b"a,1\nb,2", lab.Limits(), 2, lambda: next(times))


class BrokenRead(BytesIO):
    def read(self, n=-1):
        raise OSError("synthetic read failure")


def test_io_failure_cleanup_and_recovery():
    stream = BrokenRead(b"a,1")
    with pytest.raises(OSError, match="synthetic read failure"):
        lab.process_owned(stream, clock=lambda: 0)
    assert stream.closed
    assert lab.process_owned(BytesIO(b"a,2"), clock=lambda: 0) == b"count=1;total=2"


@pytest.mark.parametrize("bad", [None, "text", b"x" * 17])
def test_stream_contract(bad):
    class BadStream(BytesIO):
        def read(self, n=-1):
            return bad

    stream = BadStream()
    with pytest.raises(lab.Rejected, match="^stream_contract$"):
        lab.process_owned(stream, clock=lambda: 0)
    assert stream.closed


@pytest.mark.parametrize("n", [0, 1, 63, 64])
def test_expansion_valid(n):
    plain = b"a" * n
    assert lab.expand_small_zlib(zlib.compress(plain)) == plain


def test_expansion_over_limit():
    with pytest.raises(lab.Rejected, match="^expanded_size$"):
        lab.expand_small_zlib(zlib.compress(b"a" * 65))


@pytest.mark.parametrize("raw,code", [
    (b"x" * 65, "compressed_size"), (b"", "compressed_format"),
    (b"invalid", "compressed_format"),
    (zlib.compress(b"a")[:-1], "compressed_format"),
    (zlib.compress(b"a") + b"x", "compressed_format"),
    (zlib.compress(b"a") + zlib.compress(b"b"), "compressed_format"),
])
def test_bad_compressed(raw, code):
    with pytest.raises(lab.Rejected) as exc:
        lab.expand_small_zlib(raw)
    assert str(exc.value) == code


@pytest.mark.parametrize("value", [0, -1, True, 65])
def test_invalid_expansion_limit(value):
    with pytest.raises(ValueError):
        lab.expand_small_zlib(zlib.compress(b"a"), output_limit=value)
```

### 6.6 Test plan, traceability and failure evidence

| Requirement | Case / oracle | Evidence to collect |
|---|---|---|
| R1 | 0, 1, 255, 256 bytes accepted by reader; 257, 260 rejected; adapter returns short chunks | Actual bytes delivered ≤257 on oversize, all requests 1–16, parser not called, closed stream |
| R2 | 1 and 4 records, fifth rejected; labels of 8 vs 9 bytes; zero, 100, 101; malformed rows and non-ASCII | Exact result bytes or rejection code, closure |
| R3 | `count=1;total=0` has 15 bytes; caps 14/15/16 | Reject at 14; exact result at 15/16, closure |
| R4 | Deadline at equality before read, after a simulated slow read, during row parsing | Explicit `deadline`, no read or no parser invocation where applicable |
| R5 | Normal and invalid requests, simulated OSError, independent next request | Closure and no persistent effects by design; successful next request |
| R6 | Zero, negative, oversized, bool, float for integer budget; NaN/infinity duration | `ValueError`; no application work required |
| R7 | Encoded >64, expanded 63/64/65, empty valid stream, truncated/corrupt/trailing streams | Exact bytes or stable rejection code |

The suite contains 64 collected cases in the delivered version if all tests are discovered. Verify collection in your own environment; a count mismatch needs investigation, not acceptance. Run only the named test file. Your observed runtime and timings may differ. No real process exhaustion, hard deadline, network cancellation, persistent transaction recovery, production worker quota or hostile stream object is tested. All test assertions concern synthetic local behavior. No file data is written by the service; the tests demonstrate closure, and the absence of application persistent effects is a design property of this implementation, not a general filesystem audit.

### 6.7 Regression-first negative control (guided)

Run the clean suite first. In a disposable copy only, save a copy of `resource_lab.py` and the test file hash or version-control diff. Change the reader's comparison `len(buffer) + len(part) > limits.input_bytes` to `>=`. This deliberately rejects a legitimate exact-boundary input. Run only `python -m pytest -q test_resource_lab.py -k reader_exact_bytes`. Predict that the 256-byte test fails specifically because it receives `Rejected('input_size')`, not because of a missing import. Restore the original source, confirm the test file is unchanged, run the targeted cases and then the full suite. Do not leave the defect in your working copy; do not alter expected values. A red/green record is evidence that the test detects this selected regression, not a mutation score or universal proof of effectiveness. You can repeat the exercise independently with a different small policy boundary after restoring the code. Do not weaken the resource cap for the negative control.

### 6.8 Troubleshooting with a hypothesis

| Symptom | Hypothesis and minimal check | Corrective action and verification |
|---|---|---|
| 256-byte input rejected | Off-by-one comparison or final EOF probe incorrect | Inspect `len(buffer)` and next requested length in synthetic test; restore inclusive rule; run 255/256/257 cases |
| Only part of a valid batch parsed | Short read was treated as EOF | Reproduce with `TrackingStream(..., short=1)`; continue until true EOF |
| Malformed record accepted | Schema or numeric range check omitted | Use tiny single-row fixture; identify violated contract; add regression before fixing |
| Test sees `stream_contract` | Wrong adapter type, nonblocking result, or oversized returned chunk | Verify trusted adapter contract; do not catch and retry forever |
| `deadline` occurs inconsistently | Wall-clock use, expired deadline or real clock in unit test | Inspect injected clock; use deterministic fake clock for tests; separate integration timing |
| `stream.closed` false | Ownership/cleanup not enforced | Trace exception path, restore context-manager use and run I/O failure test |
| Truncated zlib input accepted | Only output length checked, EOF not checked | Inspect completion flags with tiny fixture, reject incomplete stream |
| No tests collected | Wrong root/file name or environment | Inspect `--collect-only`, interpreter and pytest version; never claim pass from zero tests |

Debug with synthetic values only. Preserve the failure observation, minimize the case, state a hypothesis, change one relevant condition, rerun the focused test, then verify the suite. Do not dump raw request content or secrets to logs. Stop on any unexpected hang or resource access; the lab's cooperative timeout is not a watchdog for a broken adapter. If a test process will not stop normally, follow the safe local process-management procedure from Computer Fundamentals rather than terminating unrelated processes.

## 7. Security and production engineering trade-offs

### 7.1 Fail closed, clean up and recover

An invalid resource contract should not produce a success response. Different failures need different handling:

| Failure | Local contract | Possible real-service handling (illustrative) |
|---|---|---|
| Invalid format, shape or range | `Rejected` | Safe client-facing validation error; do not retry unchanged input |
| Excess input | `Rejected('input_size')` | Reject at ingress; HTTP adapter may use 413 when appropriate |
| Quota/rate violation | Not implemented | Defer/reject per tenant policy; a suitable HTTP API may use 429 |
| Service overloaded | Not implemented | Shed work or return temporary unavailability, e.g. 503 when appropriate |
| Deadline exceeded | `Rejected('deadline')` at checkpoints | Stop admitting work; cancel/cleanup via actual adapter policy; status depends on context |
| I/O failure | Propagated `OSError` | Safe internal diagnosis, close/release, retry only when safe under M18 policy |

The adapter decides how to translate exceptions; the domain does not assume every `ValueError` is a client failure. A retry can multiply resource consumption. Never automatically retry an oversized or invalid request. If work modifies storage, use an explicit transaction or staging policy; rollback on ordinary failure and ensure recovery from abrupt process death separately. Closing a stream is resource cleanup, not a rollback of operations already performed. Graceful cleanup cannot cover all crash or termination mechanisms.

Avoid expensive logging on every rejected byte or repeated request. Record stable error codes, coarse size bands, accepted/rejected counts and duration metrics with bounded cardinality and retention. A request identifier may help correlate events, but never use raw payloads, untrusted filenames, secrets or arbitrary labels as metric dimensions. The logging sink itself needs limits. A rising rejection rate may indicate normal large customers, faulty clients or an incident; do not infer motive from one metric.

### 7.2 Choose the right boundary for the right threat

| Decision | Benefit | Cost or limitation |
|---|---|---|
| Strict small input cap | Early predictable rejection | Legitimate larger workloads need an alternate route |
| Bounded chunking | Limits each application read | More calls; adapter may buffer independently |
| Buffer then parse | Simpler all-or-nothing validation | Memory scales with admitted body size |
| Streaming | Less retained data when implemented carefully | More complexity, partial-effect and framing risks |
| Simple fixed grammar | Predictable implementation cost | Less expressive format and interoperability |
| Per-tenant quotas | Fairness and spend control | Identity/accounting consistency and quota reset policy needed |
| Bounded queue and workers | Avoid overload growth | Backpressure/rejection increases visible latency or failures |
| Separate worker with OS limits | Stronger containment for costly/native work | Startup overhead, operational complexity and platform differences |

Do not make limits arbitrary forever. Establish a feature contract, record capacity assumptions, test representative workloads and observe rejection rates and latency. Increasing a limit changes the system's security and resource assumptions: review the threat register and update boundary tests, queue sizing, output caps and downstream budgets together. Provide users with actionable alternatives such as a bounded batch API or asynchronous job design, not an unlimited override. Keep policy changes reviewed and auditable.

### 7.3 Residual risks and limitations of this lesson

The lab does not constrain memory already allocated in the caller, underlying I/O buffers, native parser work, a malicious adapter object, operating-system memory or CPU consumption, actual wall-clock time during a blocked read/close, real tenant quota, concurrent jobs or external service cost. The zlib helper accepts a tiny, already admitted input and bounds returned expanded bytes; it does not impose a runtime deadline. The simple protocol excludes nested structures rather than parsing them. Authorization and authentication remain separate. A successful test suite verifies selected requirements on the tested environment only; no security certification or production readiness is implied. A deployment owner must decide whether these residual risks are acceptable for the real application and add appropriate controls.

## 8. Transfer to real-world engineering

| Discipline | Example | Apply the lesson | Additional controls not taught here |
|---|---|---|---|
| Software/backend engineering | Report or search API | Body, row, result, request time and tenant limits | Framework framing, auth, rate-limiting, load testing |
| Data engineering | CSV/JSONL ingestion | Bounded file/chunk, row size, invalid-record policy, staging quota | Schema registry, durable checkpoints, distributed processing |
| DevOps/SRE | Worker consuming queue jobs | Bounded queue, worker concurrency, disk and CPU/memory budgets | cgroups, orchestrator policies, alerting, capacity testing |
| ML engineering | Batch inference | Bound number of samples, feature dimensions, decoded size | Model-specific shape constraints, GPU memory profiling |
| MLOps | Training/evaluation job | Limit dataset, runs, compute duration and artifact storage | Scheduler quota, cancellation and lineage |
| Generative AI | Document ingestion or RAG | Bound upload and expanded content, pages/chunks, retrieval count, context and generated tokens | Tokenizer/model-specific limits, latency and privacy policies |
| Agentic AI | Tool execution workflow | Validate model tool arguments, cap tool calls, iterations, elapsed time and external spend | Authority approval, sandboxing, agent-specific governance and safe rollback |
| AI infrastructure | Shared model serving | Admission control, per-tenant budgets, concurrency and output caps | GPU scheduling, KV-cache accounting and multi-tenant isolation |

For example, an AI document pipeline may receive 100 KiB of encoded input, expand it, parse pages, generate chunks, create embeddings and retrieve context. Each stage has different units. A file-byte limit is not a token limit, and a token limit is not a GPU memory guarantee. A bounded workflow defines a policy per stage: maximum encoded/decoded bytes, parsed pages, chunks, embedding batch size, retrieved items, input tokens, output tokens, tool calls, time and spend. Reject, defer or ask the user to narrow the workload before starting expensive model work. This is a design illustration; no model, paid API, external service or GPU is needed for this lesson.

## 9. Independent exercises — attempt before consulting AI or a solution

All exercises use the same approved Python 3.13 environment and small local fixtures. Create temporary working copies only, keep test oracles independent, and record the interpreter/tool versions. No live endpoints, large files, complex stress patterns, external commands or real credentials. Every exercise has an explicit stop condition: interrupt if it exceeds the intended tiny workload or accesses a non-lab resource. Restore working copies after any deliberate defect. The commands in §6.1 apply to the exercise's own named test file; do not run unrelated test directories. The hints are guidance, not complete implementations.

### Exercise A — Change the byte-budget policy (foundational)

**Goal and prerequisites:** apply §4.1, M06 and M09 to an unseen reader policy. In a disposable copy, use the existing public reader with a trusted policy of 12 bytes and chunk size 5. Design your own test adapter that returns at most 2 bytes per call. Implement the tests without changing production behavior. Required input/output contract: an empty stream and 11/12-byte payloads return their exact bytes; 13-byte and 15-byte payloads raise `input_size` after at most 13 delivered bytes. Every read request must be positive and ≤5, and the caller owns closure for the low-level helper. When called through `process_owned`, oversize must not invoke the parser and the stream must be closed. No persistence; ordinary failure should allow a new request.

**Steps and graduated hints:** calculate the next read length by hand for 12 bytes; design the tests before running; record actual requested sizes. Hint 1: distinguish the data already accepted from the next probe. Hint 2: the adapter's returned length may differ from the requested length. Hint 3: use a test spy on the parser only for the rejected boundary, and keep real success tests for the reader.

**Acceptance and evidence:** at least five cases plus a no-parser/closure check, expected oracle table, collected IDs, actual output and red/green proof for the safe inclusive-boundary defect from §6.7. Explain why a 12-byte payload may still be invalid according to the report grammar. No actual larger workload is needed.

### Exercise B — Design a truly incremental line reader (intermediate)

**Goal:** separate cumulative byte limits from incomplete-line limits. In new temporary `stream_exercise.py` and `test_stream_exercise.py`, implement a pure parser/reader for the same restricted ASCII line grammar using a trusted finite binary stream. Limits: at most 32 input bytes, 4 bytes per requested chunk, at most 8 bytes per physical record excluding LF, and at most 3 records. A record may span chunks. One terminal LF is optional; empty input/blank rows are invalid. Reject before extending a pending line above 8 bytes or accepting an excess byte. Return a complete `count=N;total=M` result (cap 17 bytes), never partial output. Preserve zero. No writes, network or subprocesses; context-manage the owned stream and propagate I/O failure.

Example: `b'a,0\nb,2'` → `b'count=2;total=2'`. `b'abcdefg,1'` has 9 bytes without LF, so reject by line limit even though the label itself is otherwise legal. Design exact 8/9-byte, 32/33-byte reader, 3/4-record, short-read, blank-row, malformed numeric, simulated read-error and cleanup cases. Construct size-gate cases separately if a record policy prevents a valid 32-byte batch. State the rejection precedence where several limits fail; do not accidentally promise a particular code for an ambiguous input.

**Hints:** (1) keep a pending byte buffer distinct from total count; (2) delimiters may arrive at a chunk boundary; (3) check all limits before publishing the aggregate. Use a small state diagram and identify where each counter advances. Do not copy the buffer-then-parse implementation and merely rename it streaming.

**Acceptance:** show bounded requested reads, pending line length never exceeds 8, no partial result on invalid last record, correct exact-boundary behavior and closure. Provide implementation, tests, state trace, error contract and complexity argument. Explain that a cooperative clock or real transport timeout is a separate constraint; add a fake-clock checkpoint variation only after the base contract passes.

### Exercise C — Depth and expanded-byte policy review (intermediate)

**Goal:** distinguish pre-parse controls from post-parse validation. No new parser or actual deep input is required. Draw a data-flow diagram for a service that accepts a tiny structured input. Model a 64-byte encoded budget, 64-byte expanded budget, depth maximum 2 containers and node maximum 5 (count every container and scalar). Classify `[]`, `[[]]`, `[[[]]]`, `[1,2,3,4]` and `[1,2,3,4,5]` by depth/node policy. State which checks must be enforced during parsing to prevent expensive reconstruction and which only validate an already built object. Do not use Python's recursion limit as your schema policy.

In a local test copy, exercise the existing zlib helper using a trusted output cap of 8 and fixed synthetic inputs with 7/8/9 expanded bytes. Also check incomplete and trailing data. Do not generate any high-expansion or oversized fixture; these tiny examples suffice. Record the encoded and expanded lengths and distinguish format failure from policy failure. Hints: check the definition of `max_length`; a successful parse may still violate the business schema; a zero-byte expanded stream can be valid for compression but invalid for the report service.

**Acceptance:** hand-calculated depth/node table, two-layer byte policy, at least five independent compression tests with exact outcomes, diagram, limitations and proposal for parser selection/isolation. No claim of verified general JSON depth enforcement.

### Exercise D — Admission and failure policy (advanced within scope)

**Goal:** design a resource contract for a small synthetic AI document-processing service without running one. Given a hypothetical 96 MiB workload budget, 20 MiB reserved for base overhead, 16 MiB headroom and 8 MiB shared queue reservation, calculate the initial maximum workers if each independently assumed request peak is 10 MiB. Record rounding and assumptions; the numbers are not measured. Define caps on input bytes, expanded bytes, pages, chunks, tokens, tool calls, output and total deadline. Include both per-tenant and global budgets, a bounded waiting queue, ownership and cleanup. Choose how to reject new work when capacity is reached, and how to avoid retries multiplying costs.

**Deliverable:** DFD and threat register (at least 5 risks), explicit units and owners, 8 acceptance cases including overload, exact boundaries, cancellation and invalid output, and a residual-risk section. Design paper-only verification for network/worker controls that you cannot execute. Hint 1: subtract reserved capacity before dividing. Hint 2: admission, execution and cleanup need separate evidence. Hint 3: distinguish timeout from actual termination and output from input. Defend a changed queue reservation independently. Do not claim this is a deployment or load test.

## 10. Knowledge assessment and mastery verification

Answer in your own words and with a small counterexample or trace where appropriate. Do not read a completed solution before attempting the exercises.

1. Why can an authenticated, syntactically valid request threaten availability?
2. Distinguish input bytes, character length, record count, depth and work units.
3. Why is `len(stream.read())` too late as the primary input-size guard?
4. Why does a short nonempty read not prove EOF? What does an extra-byte probe establish?
5. Explain why a byte limit alone does not guarantee bounded parser time or process RSS.
6. Compare the buffered lab with true streaming. What changes if earlier rows produce side effects?
7. Why do a per-request cap and tenant rate limit not automatically bound simultaneous memory consumption?
8. Explain the difference between a phase timeout and an overall deadline, and why the lab cannot interrupt a blocked read.
9. Why must subprocess output be budgeted independently of command authorization and timeout?
10. Why do compressed and expanded bytes need separate limits? Why is an incomplete compressed stream rejected?
11. How do depth and node limits complement one another? Why is post-parse depth validation insufficient to prevent parser allocation?
12. What does the local regression test prove? What remains untested?
13. How should resource rejections be recorded without causing an additional logging or privacy risk?
14. What do OS-level resource limits add, and why is a virtual environment not an isolation boundary for resource consumption?
15. Given a valid 15-byte report and cap 14, what must happen? What is the expected state of the owned stream?

### 10.1 AI-assisted coding and independent defence

First implement one changed requirement without AI. If you later use AI, request an explanation or review, not unverified execution. Read every suggested command and dependency. Look for subtle weakening: an unbounded read before the cap, an off-by-one change, treating short reads as EOF, dropping a row limit, using a wall clock, accepting unlimited decompression, swallowing an I/O failure, mocking the entire parser or deleting failing tests. Compare diffs and test counts. Keep the expected results independent of the implementation. Require a reviewer-selected small holdout input you did not design yourself; explain it before executing. No AI-generated claim of memory safety or production readiness replaces evidence. Explain why the final code handles rejection without returning a partial result, and identify at least three residual risks.

### 10.2 Evidence and lesson-level mastery gate

| Evidence item | Required learner submission |
|---|---|
| Context | Python/pytest versions, OS, approved environment, file hashes or Git diff, synthetic fixtures and exact commands |
| Design | Resource DFD with units, enforcement points, ownership, failure behavior and assumptions |
| Guided lab | Driver output, collected test inventory, actual results and relevant failure evidence |
| Regression | Original failure from safe deliberate boundary defect, unchanged test evidence, restoration and green rerun |
| Independent work | Exercise A plus B or C, own implementation/tests where required, and D's capacity/risk rationale |
| Security | Explicit no-parser check on oversized input, closure on rejection and I/O error, output cap and residual risks |
| Independent defence | Answers to assessment and an unseen small variation without AI |
| Limitations | Any blocked or unexecuted checks, platform differences, no hard deadline/OS quota guarantee |

Do not mark mastery because a file exists or tests passed once. Pass the lesson-level check only after demonstrating the defined controls and explaining the limitations independently. If a prerequisite, test or independent defence is missing, record pending or needs rework, revise the relevant section and rerun. This is a lesson-level readiness proposal; the module completion gate and approved stage governance still apply.

## 11. Curriculum connection

Previous: [08-threat-modelling-small-python-services.md](08-threat-modelling-small-python-services.md). Revisit its resource-exhaustion threat and replace vague “bounded input” language with explicit limits, owners and negative tests. Keep the authorization and source/sink checks from [01-untrusted-input-and-injection-risks.md](01-untrusted-input-and-injection-risks.md).

Next: `../SC02-Unsafe-Data-Files-Commands-and-Database-Access/02-unsafe-deserialization.md`. Apply bounded admission and structural checks to data formats; recognize unsafe object reconstruction as a separate issue. Later M17 lessons apply the budgets to filesystem, subprocess, database and HTTP boundaries; M18 adds retries and recovery, M19 adds concurrency and cancellation, M21 develops actual performance measurement. The module project integrates secure file and command validation; this small lab is not a replacement for that project.
