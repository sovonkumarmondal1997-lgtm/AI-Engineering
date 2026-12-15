# Memory versus throughput trade-offs for streaming data

**File:** `11-memory-vs-throughput-tradeoffs-for-streaming-data.md`  
**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 21-Profiling-Memory-and-Runtime-Performance  
**Subcategory:** SC02-Memory-Allocation-Garbage-Collection-and-Streaming  
**Study position:** 08/16 in Module 21; 29/37 in the supplied category schedule. The filename number 11 is intentional.  
**Runtime:** CPython 3.13, conventional GIL-enabled build; standard library only.  
**Suggested study time:** 4–6 hours, including independent work; adjust to prerequisite gaps.

## 1. Purpose, prerequisites and outcomes

Imagine a log-processing program that reads 200 GB of records on a worker with a 2 GiB memory budget. Loading the entire file into a list cannot be the default architecture. But replacing the list with a generator does not automatically solve the problem: the program may accumulate distinct keys, enqueue every parsed record, or build one enormous output string. A different implementation that uses batches might process more records per second but also increase peak memory and the time a record waits before reaching its destination. The engineer's job is to satisfy a specified correctness contract, latency requirement and resource budget, not merely to replace one syntax with another.

This lesson completes SC02 by applying the allocation, retention and GC concepts from Files 04–06 to a complete streaming workload. It applies File 10's measurement discipline and File 03's separation of timing from instrumentation. It prepares you for File 07's CPython optimization idioms and for the module's streaming-parser project. The project will require a separate integrated implementation and its own acceptance evidence; this is a lesson lab, not that completed project.

| Prerequisite | Self-check before starting | Remediation |
|---|---|---|
| Module 05 collection choice, complexity and aggregation | Can you compute count and sum without keeping all input values? | Write a loop invariant for a running total. |
| Modules 06–07 file handling, exceptions, JSONL | Explain the difference between an empty file and an empty record. What closes a file after a parsing exception? | Practice `with`, validation and JSONL. |
| Module 12 iterators and generators | Predict when a generator reads its first item; explain exhaustion. | Trace a two-yield function manually. |
| Modules 14–15 time, binary/text and decoding | Explain why bytes and Unicode characters are different units. | Encode a multibyte string and compare lengths. |
| Module 19 queues and task ownership | Distinguish queue size, in-flight work, worker count and rate limit. | Revisit Files 06, 09 and 11 of Module 19. |
| Files 03, 10, 04–06 of Module 21 | Explain elapsed time vs CPU time, traced peak vs RSS, and why GC policy must be recorded. | Repeat the smaller baseline and allocation labs. |
| Modules 09 and 20 testing | Construct a failing test for a short final batch or malformed record. | Review independent expected values and failure tests. |

Do not run the benchmark before you can reason about these basics. An unavailable Memray or py-spy installation is not a runtime dependency of this lab; it does not waive the earlier competencies.

By the end you should be able to:

- Trace a record through raw I/O, decoding, parsing, transformation, buffering, aggregation and output.
- Implement and compare eager, incremental and bounded-batch processing with equivalent semantics.
- Establish byte, record-count, batch and queue limits; explain why they address different risks.
- Predict memory complexity, prove output equivalence, measure throughput and traced peak separately, and report uncertainty.
- Explain how output retention, key cardinality, downstream stalls and native allocations can invalidate apparently bounded designs.
- Choose a streaming architecture using resource limits, latency targets, maintainability and failure semantics, then independently defend the choice.

**Learning sequence:** theory → predict → dry-run → implement → test → measure → interpret → change one factor → repeat → defend without AI assistance.

## 2. Streaming from first principles

### 2.1 Vocabulary and mental model

A **record** is a logical unit of work, such as a log event or a training example. A **stream** is a sequence consumed over time; it can be finite (a local file) or potentially indefinite (an event source). **Eager evaluation** computes or materializes data immediately; **lazy evaluation** delays work until it is requested. **Incremental processing** updates results as each item arrives. A **batch** is a logical group of records handled together. A **chunk** may instead be a block of bytes; do not assume it contains whole records. A **buffer** temporarily holds data between stages, often to reduce the number of transfers or absorb a short mismatch in rates. **Backpressure** propagates a downstream capacity constraint upstream. **Retained state** is data that stays alive after processing the current record; it may be necessary for correctness or accidental.

Streaming is not synonymous with a network, a generator, concurrency, or constant memory. A simple loop reading a local file is streaming. A generator can yield a million-element list. A concurrent service can store all pending requests in memory. Distinguish the interface (how values are obtained), the lifetime (how long they stay), and the execution model (who executes them and when).

### 2.2 Eager versus pull-based processing

Suppose a file contains four validated integer values: 4, 7, 2, 9. We need count and sum, not the original list.

```text
Eager:
source -> read/parse -> [4, 7, 2, 9] -> reduction -> (4, 22)
                        ^ retained values until reduction finishes

Incremental:
source -> one parsed value -> update (count, total) -> release value
             ^ next request only when consumer is ready

Batched (B=2):
source -> (4, 7) -> partial result (2, 11)
       -> (2, 9) -> partial result (2, 11)
                     combine -> (4, 22)
```

Dry-run the incremental approach:

| After value | Count | Total | Need prior values? |
|---:|---:|---:|---|
| Start | 0 | 0 | No |
| 4 | 1 | 4 | No |
| 7 | 2 | 11 | No |
| 2 | 3 | 13 | No |
| 9 | 4 | 22 | No |

Invariant: after consuming exactly k valid records, count equals k and total equals the sum of those k values. Initially the invariant holds for the empty prefix. Reading a valid value increments count and adds that value; this preserves the invariant. On exhaustion it establishes the final result. A malformed record raises, so there is no successful final aggregate for an invalid input. Chunked aggregation preserves the same invariant at batch boundaries by adding the batch length and its sum. This proof is independent of the timing results.

The proof works for bounded integer values. Floating-point reductions can produce different rounded results when grouping changes; order-sensitive operations (such as a rolling update or emitting events) need different contracts. Exact distinct-count state or a global sort cannot generally be replaced with a fixed-size running sum. Do not silently relax numerical precision or result ordering for performance.

### 2.3 Iterator and generator lifetimes

An iterator supplies successive values to `next()` until `StopIteration`. A generator function creates a generator object when called; executing its body starts on iteration. At `yield`, local state stays available to resume the computation. It is a single-pass source unless the application explicitly creates a fresh iterator. `list(iterator)` exhausts it and retains the results. A later traversal of that same exhausted iterator sees nothing. A generator expression evaluates its outermost iterable expression when created, while its item computation is lazy; do not assume every expression is deferred.

A file-owning generator may hold a file open across yields. If a consumer exits early, relying on prompt destruction is not portable. Prefer explicit resource ownership. In this lab `aggregate()` owns the file with `with`; `records()` borrows it. The generator must be consumed inside the file scope. An alternative is a context-managed iterator or an explicitly closed owning generator. Avoid returning a lazy iterator over an already-closed file.

The following are reading examples, not additional scripts to execute:

| Expression | Memory/lifetime implication |
|---|---|
| `sum(v for v in source)` | Lazy reduction, provided source and computation do not retain large state. |
| `sum([v for v in source])` | A full list survives until reduction. |
| `sorted(source)` | Materializes sorted results; global order requires more state or external sorting. |
| `list(batched(source, 100))` | All batches survive, so a bounded batch constructor alone does not bound total memory. |
| `counts[key] += 1` | If keys continually grow, retained dictionary state grows. |
| `itertools.tee(source, 2)` | A slower consumer can cause substantial buffering of values already read by the faster consumer. |

### 2.4 What happens to the bytes?

```text
Storage / file system cache (OS)
          |
       raw I/O
          |
  Python binary buffer (e.g., 8 KiB)
          |
  bounded record bytes (up to 512 B including LF in this lab)
          |
  UTF-8 decode -> Python str -> JSON parse -> temporary object
          |
  schema validation -> integer projection -> reduction / batch
          |
  result serialization -> output buffer -> sink
```

The OS may cache file pages independently of Python's buffers. A `readline()` call is not necessarily a disk operation or a system call; the buffered stream can often supply data already fetched. A larger I/O buffer may reduce lower-level calls, while a larger record batch may reduce application-level calls. They are independent knobs. Neither changes the number of records to be parsed here. JSON serialization and decoding create temporary objects; parsing can dominate total compute even if aggregation becomes faster. Python object overhead, list/tuple reference arrays and allocator behavior make memory larger than raw payload bytes.

Text mode decodes bytes and can translate newlines. It is convenient for trusted small text data; explicitly specify `encoding='utf-8'`. Text stream size limits count characters rather than encoded bytes. For a byte-level limit on a regular file, use binary mode and `readline(limit + 1)`. Check length and framing before decoding. One Unicode character may require multiple UTF-8 bytes, and a raw byte chunk may split a character or a record. A parser for arbitrary byte chunks needs a bounded carry-over buffer and an incremental decoder or explicit byte-level framing. Never decode independent arbitrary chunks as if each contained complete UTF-8 text. A binary length-prefixed protocol must validate its declared length before allocating or reading the payload; a huge declared length is not a safe allocation request.

The lab uses newline-delimited UTF-8 JSON with an additional strict policy that each record ends in LF (CRLF also accepted). General JSON Lines permits a final complete value without a newline; our stricter policy deliberately flags that case as incomplete. A blank line is not a valid record. An empty file returns the empty aggregate. The byte cap includes the terminator. Reject an oversize line instead of continuing to parse its suffix as a new record. For a blocking local buffered regular file, `readline(513)` returns at most 513 bytes to the caller (the underlying buffer may prefetch more). If fewer than 513 bytes return without LF, the file is incomplete according to the contract. Do not reuse this EOF assumption for arbitrary sockets or nonblocking streams without an appropriate framing protocol.

### 2.5 Where buffering belongs

- **Input buffer:** absorbs read granularity and can amortize I/O overhead. Its size is in bytes, not records. In the lab, compare 8,192 and 65,536 bytes using the same batch size.
- **Batch:** groups logical records to amortize a fixed cost (e.g., one database insert transaction or one model invocation). In the lab, only reduction grouping changes; there is no simulated remote fixed cost.
- **Output buffer:** accumulates encoded bytes before sending or writing. An application that builds a list of every result or joins all lines loses streaming bounds even when its input is incremental.
- **Queue:** stores pending work between stages. A capacity of 32 means at most 32 entries in the queue, not a 32-byte limit, and does not count active workers or upstream held items.

For a sink that needs every transformed record, emit each record or a bounded batch. Preserve order if required. For file output, a common all-or-nothing design writes to a new temporary file in the destination directory, closes and validates it, and then replaces a destination only under explicit authorization and the filesystem's supported semantics. A crash-durability guarantee requires more than a Python `flush()` (appropriate filesystem synchronization and error handling are separate concerns). If streaming partial output directly to an external sink, define whether earlier successes remain committed, how failures are reported, and whether retries may duplicate effects. Use the idempotency and shutdown concepts from Module 18; do not hide a partial commit behind a success flag.

## 3. Reasoning about memory, throughput and latency

### 3.1 Space complexity and a practical budget

Let N be record count, L the maximum live parsed-record footprint (not just input bytes), B batch size, Q queue capacity in batches, W active workers, F total I/O buffering, K retained distinct-key count, and A the per-key state footprint. A rough working-set model is:

```text
M_peak ≈ M_base + F + M_parse + M_retained + M_queued + M_inflight + M_output
M_retained ≈ K × A (for an exact per-key aggregate, plus container overhead)
M_queued ≈ Q × B × L (if each queued item is a batch of B records)
M_inflight ≈ (W + producer-held batches + sink-held batches) × B × L
```

This is a planning estimate, not a guaranteed RSS bound. It omits allocator rounding, temporary copies, container references, native memory and OS effects unless you explicitly account for them. Avoid double-counting shared objects or assuming object memory equals serialized size. During a batch transition the previous batch can still be referenced while a new one is filled; reserve room for overlapping live batches. Use measured object/byte sizes and test peak allocations, RSS and native memory as appropriate.

For this lab, the eager implementation retains N projected integers, not N original JSON objects. Ignoring fixed input limits and assuming bounded integer values and record size, its extra space is O(N); the incremental reduction uses O(1) record-sized state; the batched version uses O(B). All three scan and parse all bytes, so they are O(total input bytes) under the bounded schema and broadly O(N) for uniformly bounded records. Arbitrary precision integers can grow with the sum; our count/value caps bound the accumulator. More general streaming arithmetic may require O(log N) bits for a counter. Do not say the entire process is O(1) memory merely because an accumulator is.

A worked estimate: a queue contains up to four batches of 100 records, two workers own one batch each, and a producer and sink can each hold one. Assume each decoded record costs 2 KiB, including relevant per-item overhead, and reserve another 128 KiB for I/O and parsing. Payload budget = (4+2+1+1) × 100 × 2 KiB = 1,600 KiB. Adding 128 KiB gives 1,728 KiB = 1.6875 MiB, before interpreter, allocator and other state. If an exact grouping dictionary has 50,000 keys and measured 200 B per key including estimated table overhead, add about 10,000,000 B ≈ 9.54 MiB. That dictionary, not the queue, may be the dominant allocation. If record sizes vary widely, cap bytes as well as entries or admit work based on explicit byte reservations. Do not pretend a queue maxsize alone enforces a byte budget.

### 3.2 Rate, duration and resource metrics

| Metric | Definition | Interpretation |
|---|---|---|
| End-to-end wall duration T | Time from opening input until the final aggregate and file close in this lab | Includes processing, waiting and scheduling inside the boundary. |
| CPU duration | Process CPU consumption over a nearby interval | Not request latency, not whole-system utilization. |
| Record throughput | N/T in records/s, with T in seconds | Counts valid processed records; failures do not count as successful full workloads. |
| Byte throughput | input bytes/T in B/s or MiB/s | Useful when record sizes differ; label byte units. |
| First-output latency | Time from arrival/start to first externally observable result | Not measured by the aggregate-only lab. |
| Per-record latency | Completion timestamp minus arrival timestamp per record | May include queue wait and batch formation; collect a representative distribution. |
| Traced peak | Highest total live traced allocation bytes within tracing window | Excludes untraced allocations and OS memory. |
| RSS | Resident memory pages attributed to the process at an observation | Includes more than traced Python heap, can retain pages after frees. |

Use consistent units: 1 KiB = 1,024 B, 1 MiB = 1,048,576 B, 1 ms = 0.001 s. A median wall time of 80 ms for 20,000 records gives 20,000/0.080 = 250,000 records/s. If the file contains 1,100,000 B, byte throughput is 1,100,000/0.080/1,048,576 ≈ 13.11 MiB/s. If the baseline takes 100 ms and a candidate 80 ms, speedup = 100/80 = 1.25×, elapsed time reduction = (100−80)/100 × 100 = 20%, and throughput gain for fixed input = (1.25−1) × 100 = 25%. These are illustrative values, not measurements.

### 3.3 Batch size and the amortization model

Suppose a hypothetical sink requires 2 ms fixed overhead per batch plus 0.02 ms per record. A full batch of B records costs about `2 + 0.02 × B` ms. Ignoring upstream rate, network variability and contention:

| B | Batch service time (ms) | Approx. records/s | Live payload at 2 KiB/record |
|---:|---:|---:|---:|
| 1 | 2.02 | 495 | 2 KiB |
| 10 | 2.20 | 4,545 | 20 KiB |
| 100 | 4.00 | 25,000 | 200 KiB |
| 1,000 | 22.00 | 45,455 | 2,000 KiB |

As B grows, the fixed cost per record (2/B ms) falls; the idealized service rate approaches 50,000 records/s. That model does not include a slow source. If records arrive evenly at 500/s, filling a batch of 100 takes 99 intervals × 2 ms = 198 ms after its first record arrives. With a full batch service time of 4 ms, first-record completion is about 202 ms after arrival in this simplified model. A deadline-triggered partial flush can reduce waiting at the cost of smaller batches and more fixed overhead. For a 50 ms latency budget, B=100 without a time limit is unsuitable at that arrival rate. A maximum batch age, size and byte limit are often all needed; when batching model inference, include token lengths and device memory too.

There is no universally optimal B. Larger batches may increase allocation pressure, CPU cache misses, serialization copies, GC activity, queue wait, tail latency or failure replay size. They may also be faster when reducing network, transaction or native-call overhead. Try several sizes under the same semantics; hold other parameters fixed. Plot memory and throughput versus B and look for a feasible region, not just the largest throughput value.

### 3.4 Producer, consumer and backpressure

```text
source -> bounded reader -> producer-held batch -> [Q slots] -> W workers
                                            ^          |             |
                                            |     await capacity     v
                                            +---------------- bounded sink
```

With a pull-based synchronous pipeline, a slow consumer naturally delays requesting the next item. In a concurrent pipeline, an explicit queue is useful when stages can overlap (e.g., waiting for network I/O while another stage transforms a record). If producer rate λ is 1,200 records/s and sustainable consumer rate μ is 1,000 records/s, the backlog increases by about 200 records/s until capacity is reached. An empty queue of 400 records fills in roughly two seconds at those stable rates, ignoring initial transients. After that, admission must block, reject, spill to an explicitly budgeted durable store or apply a documented loss policy. Unlimited queues postpone failure rather than removing it. Even stable average rates do not guarantee short waits during bursts. Under steady-state conditions, Little's Law relates mean in-system work to arrival rate times mean residence time; do not apply it to instantaneous bursts or interpret it as a tail-latency bound.

A positive `queue.Queue(maxsize=...)` is appropriate for threaded coordination, and `asyncio.Queue` for tasks on the same event loop; neither is a durable distributed queue. With async `put`, a full queue suspends the producer until space becomes available. With a synchronous thread queue, blocking `put` occupies the calling thread while it waits. Queue capacity limits waiting items, not active tasks, rate or all memory. Use fixed workers, bounded admission, bounded output and explicit failure handling together. A semaphore caps active entries but does not by itself cap eagerly created tasks. On success acknowledge each dequeued item and wait for the defined drain; on failure stop accepting work, cancel or signal workers, report abandoned items according to policy, and release resources. The local demo later uses fail-fast task ownership; it does not simulate durable acknowledgment or exactly-once processing.

### 3.5 Choosing an architecture

| Situation | Candidate | Reasons to reject or modify |
|---|---|---|
| Small bounded reference table reused many times | Eager | Memory budget or mutable stale data; measure repeated use. |
| Huge finite input, one count/sum pass | Incremental | Repeated random access or global exact sort requirements. |
| Expensive fixed downstream call cost | Bounded batch | Tight per-record deadlines, high record size variance, failure atomicity. |
| Slow I/O with independent stages | Bounded concurrent queue | Pure CPU work under conventional GIL may not benefit; IPC or native code has costs. |
| Exact aggregation over many distinct keys | Spill/partition/external store | Additional I/O, durability, ordering and merging complexity. |
| Approximation acceptable by contract | Bounded sketch or window | Accuracy/error bounds and eviction semantics must be explicit. |

Prefer the simplest architecture that meets the requirements. Parallel processes can duplicate memory and increase serialization cost; threads can share memory but need synchronization; async scheduling is cooperative, and ordinary blocking file reads can stall an event loop. Do not offload work just to make a simple file lab concurrent. OS page cache and CPU quotas can change the apparent bottleneck. Reuse Module 19's execution-model selection and leave distributed partitioning and GPU-specific profiling to their owning disciplines.

## 4. Guided practical lab — bounded JSONL aggregation

**Difficulty:** intermediate. **Objective:** establish a correct baseline, then compare incremental and chunked alternatives without changing the parsing contract. **Execution model:** one sequential file reader and one reduction; no concurrency in the measured workload. **Tools:** Python 3.13 and a terminal, no third-party libraries, network, GPU or paid services. A standard laptop with available RAM and a few tens of MiB of scratch disk is sufficient for the supplied synthetic inputs. Verify `python --version`, `python -c "import sys; print(sys.implementation.name, sys.version)"`, and use an isolated scratch directory outside the curriculum tree. On Windows use the appropriate `py -3.13` command if `python` points to a different interpreter. The commands assume the interpreter is correctly selected. Do not run on a production file, pipe, device, remote mount or a confidential dataset.

### 4.1 Contract and limits

Each input line is a UTF-8 JSON object with exactly two distinct keys: `value` (integer 0–1,000,000, excluding booleans) and `tag` (Unicode string of at most 64 characters, excluding lone surrogate code points). Each line including LF is at most 512 bytes. Accept CRLF; reject a missing final LF even when the JSON value itself is syntactically valid. No more than 50,000 records per input, so accepted raw record bytes are at most 25,600,000 B, about 24.41 MiB; the supplied generator produces much smaller files. `records()` is for blocking regular binary files and `BytesIO` test fixtures. Reject duplicate keys, blank lines, invalid UTF-8, malformed JSON, incompatible schema and excess records. It must stop at the first invalid record; there is no recovery or skipping policy. Integer values are projected and only those are reduced; the tags are validated but not kept. An empty file yields `(0, 0)`. Results are `(count, sum)`; no aggregate is published on an error. All versions use the same reader, schema and result format. No externally visible output is created by the reducer.

Maximum batch size is 1,000; tested batch sizes are 1, 100, 1,000. Buffer settings are 8 and 64 KiB. Only `generate()` writes input, and it creates an exclusive new file. Use a temporary directory, not a user-supplied external path. A failed fixture generation may leave a partial file; the temporary directory owner removes it. No global resource limit is modified. The sample accepts a maximum file length by record count and line size, not an arbitrary external file of unknown behavior. This is not a production-grade sandbox against hostile content; a real service also needs total resource quotas, secure path resolution, trusted destinations, decompression bounds and external execution deadlines. Stop if resources grow unexpectedly, if validation fails, or if a run exceeds the time budget in §5. Do not retry indefinitely.

Before copying code, draw the memory ownership graph and predict which line causes eager memory to scale with N. Estimate the two aggregates for 2,000 and 20,000 records using the repeated sequence 1,000 through 1,999. Derive the sum of one cycle from arithmetic progression: 1,000 × (1,000 + 1,999)/2 = 1,499,500. For any tail length t, the sum is 1,000t + t(t−1)/2. This gives an independent reference for generated inputs, rather than just checking two potentially wrong implementations against one another.

### 4.2 Create `stream_lab.py`

Copy this complete file into the scratch directory. Do not add it to the original curriculum tree.


```python
"""Bounded synthetic JSONL aggregation lab (CPython 3.13)."""
import json
from itertools import batched
from pathlib import Path
from typing import BinaryIO, Iterator

MAX_LINE = 512  # includes LF
MAX_RECORDS = 50_000
MAX_BATCH = 1000
BUFFERS = (8192, 65536)
MODES = ('eager', 'incremental', 'batch1', 'batch100', 'batch1000')

class RecordError(ValueError):
    pass

def unique_object(pairs):
    obj = {}
    for key, value in pairs:
        if key in obj:
            raise ValueError('duplicate key')
        obj[key] = value
    return obj

def records(source: BinaryIO) -> Iterator[int]:
    """Borrow source; caller closes it."""
    for number in range(1, MAX_RECORDS + 2):
        raw = source.readline(MAX_LINE + 1)
        if not raw:
            return
        if number > MAX_RECORDS:
            raise RecordError('record limit exceeded')
        if len(raw) > MAX_LINE:
            raise RecordError(f'line {number}: exceeds byte limit')
        if not raw.endswith(b'\n'):
            raise RecordError(f'line {number}: missing LF (lab policy)')
        try:
            obj = json.loads(raw.decode('utf-8'), object_pairs_hook=unique_object)
        except (ValueError, RecursionError) as exc:
            raise RecordError(f'line {number}: invalid JSON or UTF-8') from exc
        if (type(obj) is not dict or set(obj) != {'value', 'tag'}
                or type(obj['value']) is not int
                or not 0 <= obj['value'] <= 1_000_000
                or type(obj['tag']) is not str or len(obj['tag']) > 64
                or any(0xD800 <= ord(ch) <= 0xDFFF for ch in obj['tag'])):
            raise RecordError(f'line {number}: invalid schema')
        yield obj['value']
    raise RuntimeError('unreachable')

def eager(values):
    items = list(values)
    return len(items), sum(items)

def incremental(values):
    count = total = 0
    for value in values:
        count += 1
        total += value
    return count, total

def chunked(values, size):
    if type(size) is not int or not 1 <= size <= MAX_BATCH:
        raise ValueError('invalid batch size')
    count = total = 0
    for group in batched(values, size):
        count += len(group)
        total += sum(group)
    return count, total

def aggregate(path: Path, mode: str, buffer: int = 8192):
    if mode not in MODES or buffer not in BUFFERS:
        raise ValueError('invalid mode or buffer')
    with path.open('rb', buffering=buffer) as source:
        values = records(source)
        if mode == 'eager':
            return eager(values)
        if mode == 'incremental':
            return incremental(values)
        return chunked(values, int(mode[5:]))

def generate(path: Path, count: int):
    if type(count) is not int or not 0 <= count <= MAX_RECORDS:
        raise ValueError('invalid count')
    with path.open('xb') as sink:
        for i in range(count):
            obj = {'value': 1000 + i % 1000, 'tag': 'x' * (8 + i % 48)}
            sink.write(json.dumps(obj, separators=(',', ':')).encode('utf-8') + b'\n')

def expected(count):
    cycles, tail = divmod(count, 1000)
    return count, cycles * 1_499_500 + 1000 * tail + tail * (tail - 1) // 2
```

### 4.3 Walkthrough and diagnostic checkpoints

1. `records` is a generator. The function's body runs when an item is requested; the loop bounds admissions. `readline(MAX_LINE + 1)` detects overflow before the decoder sees a huge record. At exactly 512 bytes including LF, a valid record is allowed. At EOF the empty byte string ends iteration. The extra iteration checks whether record 50,001 exists rather than silently truncating. A read failure propagates as an I/O exception. The `with` in `aggregate` closes the file even then.
2. `raw.decode('utf-8')` enforces encoding. `json.loads` constructs temporary Python values; `object_pairs_hook` allows rejection of duplicates before a dictionary silently overwrites them. `ValueError` includes invalid encoding and parse errors; chained exceptions retain a diagnostic cause. `RecursionError` is treated as invalid record. The lab error includes a line index but no input contents; the chained exception may contain input details, so do not export arbitrary tracebacks from a real service. JSON's default decoder accepts certain nonstandard numeric literals, but the exact schema and type/range checks reject any such values in accepted records. `type(x) is int` excludes `bool`, which is a subclass of `int`.
3. After validation, the integer is yielded. The suspended generator can retain local variables such as `obj` until the next iteration or exhaustion. The cap on raw bytes and the projected state limit this cost; raw-byte length alone does not imply the same number of heap bytes. The reader retains no growing history.
4. `eager` materializes the projected values with `list` then uses `len` and `sum`. It is a realistic, simple baseline for repeated traversal, not an intentionally pathological version that also copies the original file. `incremental` uses two accumulators. `chunked` obtains a tuple from `itertools.batched`, a standard-library API added in Python 3.12. Python 3.13 adds `strict`; default behavior permits a short final tuple. Here that is required. Earlier Python versions need a separately tested `islice`-based implementation; do not claim compatibility just by removing the import.
5. `aggregate` selects a known strategy and buffer size and owns the file's context. Batch size is validated in `chunked`; do not accept arbitrary batch sizes from an untrusted config. Each measurement creates a new iterator; never benchmark a second pass over an exhausted generator.
6. `generate` uses one deterministic sequence and variable tag lengths to keep content representative within the chosen schema. It opens in exclusive-create mode, so existing data is not overwritten. The test fixture, not the reducer, defines expected output. `expected` is a closed-form independent oracle for this specific fixture, not a general parser.

Dry-run the reader on a three-line fixture with values 5, 0 and 9, then trace batch size 2. The first group yields count 2 and total 5; the final group yields one value, making the final result `(3, 14)`. If the last line is malformed, the parser must raise; no method may report `(2, 5)` as a successful full result. Notice that the eager implementation has already stored the first two values; the incremental version already updated its local total. Neither commits output externally, so fail-fast semantics remain equivalent.

### 4.4 Create and run `test_stream_lab.py`

Predict the expected result of every test before reading its body. The tests compare against known results, use independent arithmetic, detect boundary errors and check resource ownership. They do not assert fragile timing thresholds.

```python
import io
import tempfile
import unittest
from pathlib import Path
from unittest.mock import patch
import stream_lab as lab

class StreamTests(unittest.TestCase):
    def test_known_result_and_short_batch(self):
        data = b'{"value":5,"tag":"a"}\n{"value":0,"tag":"b"}\n{"value":9,"tag":"c"}\n'
        for fn in (lab.eager, lab.incremental, lambda x: lab.chunked(x, 2)):
            self.assertEqual(fn(lab.records(io.BytesIO(data))), (3, 14))

    def test_empty(self):
        for fn in (lab.eager, lab.incremental, lambda x: lab.chunked(x, 100)):
            self.assertEqual(fn(lab.records(io.BytesIO())), (0, 0))

    def test_max_line_and_oversize(self):
        base = b'{"value":1,"tag":""}'
        valid = base + b' ' * (lab.MAX_LINE - len(base) - 1) + b'\n'
        self.assertEqual(len(valid), lab.MAX_LINE)
        self.assertEqual(list(lab.records(io.BytesIO(valid))), [1])
        source = io.BytesIO(b'x' * 4096 + b'\n')
        with self.assertRaisesRegex(lab.RecordError, 'byte limit'):
            next(lab.records(source))
        self.assertEqual(source.tell(), lab.MAX_LINE + 1)

    def test_invalid_records(self):
        cases = (b'\n', b'{}\n', b'null\n', b'{"value":true,"tag":""}\n',
                 b'{"value":-1,"tag":""}\n', b'{"value":1.0,"tag":""}\n',
                 b'{"value":1,"tag":"\xff"}\n', b'{"value":1,"value":2,"tag":""}\n',
                 b'{"value":1,"tag":"\\ud800"}\n', b'{"value":1,"tag":"x"',
                 b'{"value":1,"tag":""}', b'{"value":1000001,"tag":""}\n')
        for raw in cases:
            with self.subTest(raw=raw), self.assertRaises(lab.RecordError):
                list(lab.records(io.BytesIO(raw)))

    def test_crlf_and_utf8(self):
        data = '{"value":7,"tag":"বাংলা"}\r\n'.encode('utf-8')
        self.assertEqual(list(lab.records(io.BytesIO(data))), [7])

    def test_record_limit(self):
        line = b'{"value":1,"tag":""}\n'
        with patch.object(lab, 'MAX_RECORDS', 2):
            with self.assertRaisesRegex(lab.RecordError, 'record limit'):
                lab.incremental(lab.records(io.BytesIO(line * 3)))
            self.assertEqual(lab.incremental(lab.records(io.BytesIO(line * 2))), (2, 2))

    def test_invalid_batch(self):
        for size in (0, -1, 1001, True, 1.5):
            with self.subTest(size=size), self.assertRaises(ValueError):
                lab.chunked(iter([1]), size)

    def test_all_modes_and_buffers(self):
        with tempfile.TemporaryDirectory() as temp:
            path = Path(temp) / 'data.jsonl'
            lab.generate(path, 1003)
            for mode in lab.MODES:
                for buffer in lab.BUFFERS:
                    self.assertEqual(lab.aggregate(path, mode, buffer), lab.expected(1003))
            with self.assertRaises(FileExistsError):
                lab.generate(path, 2)
            self.assertEqual(lab.aggregate(path, 'incremental'), lab.expected(1003))

    def test_owner_closes_on_failure(self):
        source = io.BytesIO(b'bad\n')
        with patch.object(Path, 'open', return_value=source):
            with self.assertRaises(lab.RecordError):
                lab.aggregate(Path('unused'), 'incremental')
        self.assertTrue(source.closed)

    def test_generator_is_lazy(self):
        source = io.BytesIO(b'{"value":4,"tag":""}\nbad\n')
        values = lab.records(source)
        self.assertEqual(source.tell(), 0)
        self.assertEqual(next(values), 4)
        with self.assertRaises(lab.RecordError):
            next(values)

if __name__ == '__main__':
    unittest.main()
```

Run from the scratch directory:

```bash
python -m unittest -v test_stream_lab
```

Expected: 10 test methods pass. Timing of the tests themselves varies. The suite covers normal records, short final batch, empty input, exact byte limit, oversize rejection after a bounded read, malformed cases, CRLF and multibyte UTF-8, max count behavior (temporarily lowered using a scoped patch), invalid batch sizes, all modes and both buffer settings, exclusive creation, failure closure and lazy failure. `BytesIO.tell()` verifies the requested read boundary for this controlled in-memory stream; it does not measure disk prefetch. The mocked file object in the cleanup test verifies context-manager closure on failure, not the behavior of a real failing disk. No production data is required. Additional adversarial input shapes and actual I/O errors remain independent exercises.

If a test fails, do not begin benchmarking. Reproduce the smallest fixture; inspect the input type, byte length, framing and schema. Check whether you accidentally used text mode, moved validation after aggregation, reset count in the batch loop, discarded an incomplete batch, or forgot to reopen the file. Do not modify the tests to match a broken result. Record the exception class and line, then make a minimal fix and rerun the suite.

**Guided lab acceptance:** all 10 tests pass; explain the invariant and a short final batch; demonstrate a bounded read on an oversized record; show the owner closes on failure; explain why a generator alone does not guarantee small memory. Preserve exact code and commands for your evidence.

## 5. Guided practical lab — measure memory and throughput independently

**Difficulty:** intermediate to advanced. **Purpose:** evaluate an explicit memory/throughput trade-off. Use the same input for each configuration, re-open it each time, keep GC enabled, and compare timing and memory in separate Python invocations. The input generation, warm-up, `gc.collect()`, validation of final aggregate, printing and report serialization are outside the measured operation. Each measured operation includes opening, buffered reads, UTF-8 decoding, JSON validation, integer aggregation and file closure. It does not measure cold startup, production I/O, output-file generation or per-record latency. The two clocks use slightly different boundaries; do not subtract CPU from wall time as an exact wait-time estimator.

### 5.1 Predeclare experimental design

| Factor | Plan |
|---|---|
| Dataset sizes | 2,000 and 20,000 records, generated by the same deterministic fixture algorithm. |
| Primary baseline | `eager`, 8 KiB I/O buffer. |
| Primary candidates | `incremental`, `batch1`, `batch100`, `batch1000`, all with 8 KiB I/O buffer. |
| One-factor buffer comparison | `batch100` at 8 vs 64 KiB. |
| Timing | 5 repetitions per configuration per dataset; `perf_counter_ns()` for elapsed and `process_time_ns()` for process CPU; tracing off. |
| Memory | 3 repetitions per configuration per dataset; `tracemalloc.start(1)` after warm-up, then measure peak/current and stop in `finally`. |
| Ordering | Seeded shuffle of configuration order within each repetition to reduce systematic order bias; no guarantee that noise is eliminated. |
| Equivalence | Check closed-form count and sum for every warm-up and every measured trial. |
| Execution | Four independent Python invocations (two metrics × two sizes). Trials within an invocation share a process, not a fresh interpreter for each trial. |
| Reporting | Preserve all raw observations, median and range of wall times, median traced peaks, throughput from median wall time. |

Warm-up is included to reduce cold interpreter and cache effects, but it does not stabilize all workloads or guarantee the file resides in the OS cache. Explicit collection before each trial is a declared controlled policy, not a recommendation to collect after every production batch. Leave automatic GC enabled. Record the actual threshold values, not assumptions from the version label. A cold-start or cold-storage benchmark needs a different methodology; do not flush global OS caches for this lab.

Choose a hypothetical target before seeing results: for the 20,000-record fixture, preserve the exact aggregate, keep median traced peak below 128 KiB, and avoid any clearly demonstrated greater-than-10% wall-time slowdown relative to the baseline. These numbers are teaching choices, not a universal budget. The traced-peak budget is not an RSS limit. Use a conservative decision rule: if timing ranges overlap, treat a small relative difference as inconclusive. If all candidate times exceed all baseline times and medians indicate a >10% slowdown, investigate; if the opposite separation holds and medians show an improvement, report a provisional local observation. Even non-overlapping small samples do not prove statistical significance or future behavior. Formal performance gates require representative baselines, a noise policy, sufficient repeats, calibrated thresholds and historical comparisons (File 10). Do not use this rule to accept a production rollout.

### 5.2 Create `measure_stream.py`

The script generates data in a private temporary directory. It checks its cooperative deadline between trials; it is not a hard interrupt for a stuck operation. Only use the generated local regular files. If a command exceeds 60 seconds, interrupt it with Ctrl+C and investigate; allow a small margin for cleanup, do not run repeated uncontrolled attempts. In a managed lab an outer process timeout may enforce a separate hard deadline. No threads or child processes are created by the script. The report file is created exclusively only after a complete run, but an interruption while writing can leave incomplete JSON: treat it as invalid and use a new name. Do not delete unrelated files to rerun.

```python
"""Run timing and memory as separate invocations; synthetic files only."""
import argparse
import gc
import json
import os
import platform
import random
import statistics
import sys
import sysconfig
import tempfile
import time
import tracemalloc
from pathlib import Path
import stream_lab as lab

CONFIGS = [(mode, 8192) for mode in lab.MODES] + [('batch100', 65536)]
COUNTS = (2000, 20000)

def trial(path, count, mode, buffer, metric):
    want = lab.expected(count)
    if tracemalloc.is_tracing() or not gc.isenabled():
        raise RuntimeError('use default GC and no pre-existing tracing')
    if lab.aggregate(path, mode, buffer) != want:
        raise RuntimeError('warmup mismatch')
    gc.collect()  # outside measurement, default automatic GC remains enabled
    if metric == 'time':
        cpu0 = time.process_time_ns()
        start = time.perf_counter_ns()
        result = lab.aggregate(path, mode, buffer)
        elapsed = time.perf_counter_ns() - start
        cpu = time.process_time_ns() - cpu0
        observed = {'wall_ns': elapsed, 'cpu_ns': cpu}
    elif metric == 'memory':
        tracemalloc.start(1)
        try:
            result = lab.aggregate(path, mode, buffer)
            current, peak = tracemalloc.get_traced_memory()
        finally:
            tracemalloc.stop()
        observed = {'current_bytes': current, 'peak_bytes': peak}
    else:
        raise ValueError('unknown metric')
    if result != want:
        raise RuntimeError('measured result mismatch')
    return {'result': list(result), **observed}

def run(metric, count):
    rows = []
    rng = random.Random(21)
    deadline = time.monotonic() + 60
    repeats = 5 if metric == 'time' else 3
    with tempfile.TemporaryDirectory(prefix='stream11-') as temp:
        path = Path(temp) / 'data.jsonl'
        lab.generate(path, count)
        file_bytes = path.stat().st_size
        for rep in range(repeats):
            order = CONFIGS.copy()
            rng.shuffle(order)
            for mode, buffer in order:
                if time.monotonic() >= deadline:
                    raise TimeoutError('stop before next trial')
                rows.append({'count': count, 'file_bytes': file_bytes,
                             'metric': metric, 'rep': rep + 1,
                             'mode': mode, 'buffer': buffer,
                             **trial(path, count, mode, buffer, metric)})
    return {'environment': {'python': sys.version, 'platform': platform.platform(),
                            'implementation': sys.implementation.name,
                            'free_threaded_build': sysconfig.get_config_var('Py_GIL_DISABLED'),
                            'gil_enabled': getattr(sys, '_is_gil_enabled', lambda: None)(),
                            'gc_enabled': gc.isenabled(), 'gc_threshold': gc.get_threshold(),
                            'cpu_count': os.cpu_count()}, 'rows': rows}

def summary(report):
    for mode, buffer in CONFIGS:
        subset = [r for r in report['rows'] if (r['mode'], r['buffer']) == (mode, buffer)]
        if subset[0]['metric'] == 'time':
            times = [r['wall_ns'] for r in subset]
            median = statistics.median(times)
            count = subset[0]['count']
            print(f'{mode:11} {buffer:5} {median/1e6:8.3f} ms '
                  f'{min(times)/1e6:.3f}..{max(times)/1e6:.3f} ms '
                  f'{count*1e9/median:9.0f} records/s')
        else:
            peaks = [r['peak_bytes'] for r in subset]
            print(f'{mode:11} {buffer:5} {statistics.median(peaks)/1024:8.2f} KiB')

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('metric', choices=('time', 'memory'))
    parser.add_argument('count', type=int, choices=COUNTS)
    parser.add_argument('output', type=Path)
    args = parser.parse_args()
    if args.output.exists():
        raise FileExistsError(args.output)
    report = run(args.metric, args.count)
    with args.output.open('x', encoding='utf-8') as sink:
        json.dump(report, sink, indent=2)
    summary(report)

if __name__ == '__main__':
    main()
```

### 5.3 Execute the measurement matrix

Use four separate commands. The report filenames are examples; choose unused ones if repeating. Each run measures six configurations, and the full matrix contains 60 timing observations plus 36 traced-memory observations. No external tool or credentials are needed.

```bash
python measure_stream.py time 2000 time-small.json
python measure_stream.py memory 2000 memory-small.json
python measure_stream.py time 20000 time-large.json
python measure_stream.py memory 20000 memory-large.json
```

Read each generated JSON report before relying on the console summary. Check that the row count is 30 for each timing report and 18 for each memory report, each `(mode, buffer, rep)` is unique, all results equal the oracle, times are positive, and traced peaks are no lower than their corresponding final current values. Verify the input byte count matches between metric runs at the same N. If pre-existing tracing is enabled (for example `PYTHONTRACEMALLOC`), start a clean interpreter without that setting; never stop another application's profiler. The script owns tracing during its memory run only. The runtime, build flag, GIL state, GC settings and reported CPU count are captured. Also record storage, effective CPU quota/affinity, free RAM, hardware and background activity if known; CPU count alone is not an entitlement to that many cores. Record unavailable fields as unknown rather than inventing values.

For each configuration compute median of the individual wall-time observations, then divide N by that median in seconds. This is the throughput corresponding to the median duration, not a pooled average over multiple requests. Keep min and max to expose variation. Compute peak reduction as `(baseline_peak - candidate_peak) / baseline_peak × 100`; use raw bytes, not rounded table values. Plot peak versus N at a fixed batch size and peak versus B at fixed N. Never pool the memory-instrumented runtime into the timing dataset. `tracemalloc` measures allocations visible to its tracing mechanism after it starts; the recorded peak can be substantially smaller than actual RSS. It excludes fixture generation, pre-existing objects, allocator-reserved but untraced memory, OS page cache and some native allocations. If total process memory is the requirement, repeat in a separate RSS measurement mode using a platform-appropriate monitor; record sample frequency and distinguish current RSS from lifetime peak RSS. Use Memray in a supported environment for richer native allocation attribution; it is not required to execute this lab.

### 5.4 Reference observation from an executed lab

The following observations came from the exact scripts above on Linux x86-64, conventional CPython 3.13.5, GC enabled with thresholds `(2000, 10, 10)`. Files were 110,744 B and 1,109,744 B. All measured aggregates matched `(2000, 2999000)` and `(20000, 29990000)` respectively. These are reference measurements only, not expected exact values for your machine. They are not RSS measurements or production performance promises.

| Records | Mode | Buffer KiB | Median wall ms | Wall range ms | Records/s | Median traced peak KiB |
|---:|---|---:|---:|---|---:|---:|
| 2,000 | eager | 8 | 8.932 | 8.854–8.975 | 223,904 | 92.12 |
| 2,000 | incremental | 8 | 9.070 | 8.867–9.166 | 220,512 | 21.80 |
| 2,000 | batch1 | 8 | 9.215 | 9.059–9.334 | 217,031 | 21.85 |
| 2,000 | batch100 | 8 | 9.075 | 8.807–9.123 | 220,392 | 28.81 |
| 2,000 | batch1000 | 8 | 8.898 | 8.723–9.167 | 224,781 | 92.21 |
| 2,000 | batch100 | 64 | 9.256 | 9.138–9.365 | 216,069 | 84.81 |
| 20,000 | eager | 8 | 88.699 | 85.590–92.263 | 225,481 | 737.67 |
| 20,000 | incremental | 8 | 86.367 | 85.914–90.047 | 231,571 | 21.76 |
| 20,000 | batch1 | 8 | 91.916 | 88.389–93.518 | 217,589 | 21.90 |
| 20,000 | batch100 | 8 | 86.037 | 85.400–94.060 | 232,458 | 28.86 |
| 20,000 | batch1000 | 8 | 86.902 | 85.932–90.472 | 230,144 | 92.17 |
| 20,000 | batch100 | 64 | 85.446 | 85.045–93.204 | 234,065 | 84.81 |

Interpretation: with 20,000 records, median peak bytes were 755,377 for eager and 22,280 for incremental. The observed traced-peak reduction is about 97.05%; the smaller dataset shows a reduction from 94,335 to 22,327 B, about 76.33%. Increasing N by ten times greatly increased eager peak and left the incremental peak approximately unchanged under this workload. This is consistent with the space model but two data points do not constitute a proof of constant memory for other schemas, data sizes or implementations. At fixed batch size 100, increasing the file buffer by 56 KiB raised median traced peak by about 56 KiB at both sizes; do not assume every runtime allocates buffers the same way. A batch of 1,000 retained more memory than 100, even though throughput was not clearly better. At N=2,000 the large batch's peak was slightly higher than the eager peak; batching is not inherently a memory improvement when the input is already small relative to B.

All five candidate timing ranges overlap the primary baseline range at 20,000 records; the fastest median does not prove the best sustainable throughput. At 2,000 records, batch1 and the 64 KiB buffer case have non-overlapping ranges against eager, but their median slowdowns are below 10% and samples are limited. Under the stated illustrative budget, all incremental/batched candidates at 20,000 records satisfy the traced-peak target. No >10% slowdown was established; the relative speed claim is inconclusive. A provisional choice for a simple count/sum workload is `incremental` at 8 KiB: it has the smallest measured traced peak and simplest aggregation state, and does not introduce batch-fill delay. If a downstream API imposes fixed per-call costs, a separate real downstream workload might justify `batch100` or another bounded size. Do not infer that from this local aggregate-only experiment.

### 5.5 Investigation after the first benchmark

If wall duration rises after reducing memory, form a hypothesis: perhaps Python-level iteration overhead increased, batching created extra copies, the output sink became slower, or parsing dominates all variants. Reuse `cProfile` or an authorized sampling profiler from SC01 for a separate diagnostic run. Do not use profiled durations as the benchmark. To determine whether JSON parsing is dominant, profile the shared reader and compare the relative call costs, then construct a narrowly scoped reduction-only microbenchmark in a separate experiment. A reduction-only microbenchmark cannot justify end-to-end claims by itself. Change one factor, preserve validation and results, rerun correctness tests, repeat the same measurement procedure. Consider collecting first-output latency and per-record latency in an independent workload with an observable sink; do not claim those metrics from the aggregate report.

**Acceptance:** four complete reports, 96 verified observations, exact expected results, correct time and memory units, range and median comparisons, a reasoned choice or inconclusive verdict, and a clear explanation of measurement limitations. Your numbers need not match the reference. If the machine is too slow, reduce dataset sizes and repeats explicitly, update the expected matrix and record the change; reduced evidence may be inconclusive. Do not change the byte cap or hide invalid records for a faster result. Cleanup: the script deletes its temporary fixture directory on ordinary scope exit; keep only the four reports and your scratch code/test evidence until review. After a hard kill, inspect and remove only the known lab-created temporary directory if it remains.

## 6. Guided practical lab — backpressure at a bounded asynchronous queue

**Difficulty:** intermediate, assumes Module 19's TaskGroup, cancellation and queue lessons. This is an intentionally tiny separate mechanism demonstration, not a measured concurrent version of the file parser. Three synthetic integers, one producer, one consumer, two queue slots, no external I/O, no paid services. It uses events to observe that a third put cannot complete until the consumer removes an item. It also injects a consumer failure and checks propagation. There is a two-second cooperative timeout; the work is purely cooperative and finite. Do not replace the synthetic consumer with blocking file or network operations. No `asyncio.to_thread` or executor is required.

```text
producer: put 10 -> put 20 -> attempt 30 (wait: full) -> put sentinel
consumer: wait for attempt -> observe full -> get 10 -> get 20 -> get 30 -> sentinel
```

Predict what the result and the boolean should be. On success, every dequeued item including the sentinel is acknowledged; only the consumer updates the count and total. On failure, TaskGroup cancels the blocked producer and waits for its exit. No queue drain is attempted after failure: this deliberately abandons a small local queue, which has no durable obligations. Do not generalize this to a persistent work system without explicitly tracking abandoned jobs. The failure path must not hang on `join()` for items that will never be acknowledged.

Create `queue_demo.py` in the same scratch directory:

```python
"""Deterministic backpressure lab: two tasks, two queue slots, three items."""
import asyncio

async def run_pipeline(fail=False):
    queue = asyncio.Queue(maxsize=2)
    attempting_third = asyncio.Event()
    third_accepted = asyncio.Event()
    sentinel = object()
    observed = []  # fixed-size evidence: exactly one observation on success

    async def producer():
        await queue.put(10)
        await queue.put(20)
        attempting_third.set()
        await queue.put(30)
        third_accepted.set()
        await queue.put(sentinel)

    async def consumer():
        await attempting_third.wait()
        observed.append(queue.full() and not third_accepted.is_set())
        if fail:
            raise ValueError('synthetic sink failure')
        count = total = 0
        while True:
            item = await queue.get()
            try:
                if item is sentinel:
                    return count, total
                count += 1
                total += item
            finally:
                queue.task_done()

    async with asyncio.timeout(2):
        async with asyncio.TaskGroup() as group:
            group.create_task(producer())
            result_task = group.create_task(consumer())
        await queue.join()
    return result_task.result(), observed[0]

async def main():
    result, blocked = await run_pipeline()
    if result != (3, 60) or not blocked:
        raise RuntimeError('pipeline contract violated')
    print('result:', result, 'producer waited:', blocked)
    try:
        await run_pipeline(fail=True)
    except* ValueError:
        print('synthetic failure propagated; task group exited')
    else:
        raise RuntimeError('expected failure')

if __name__ == '__main__':
    asyncio.run(main())
```

Run `python queue_demo.py`. Expected output:

```text
result: (3, 60) producer waited: True
synthetic failure propagated; task group exited
```

The producer puts 10 and 20 into an initially empty queue; these puts can complete without suspending because capacity is available. It sets `attempting_third` and then awaits a put on a full queue. The consumer waits for that event; it observes `full()` and that `third_accepted` is unset before removing anything. Since both are on one cooperative loop and no await occurs between the observation expressions, this is a controlled observation rather than a polling-based thread synchronization protocol. Removing items frees space and lets the blocked put proceed. The sentinel appears after all data because one producer uses FIFO admission. A sentinel is not a universal multi-producer shutdown protocol. `task_done()` in `finally` balances each `get()` on success, including sentinel. `TaskGroup` owns both tasks and the outer timeout limits cooperative waiting. The failing case intentionally raises after the producer's full-queue attempt; cancellation is not swallowed. `except* ValueError` handles the intended grouped failure; unrelated grouped exceptions still propagate. No threads are created, no external data is touched, and no task remains owned by the group on its exit. The example does not establish hard deadlines for arbitrary blocking work or an exhaustive resource-leak test.

**Acceptance:** observe the full queue before consumer removal, validate `(3, 60)`, and propagate the intended failure without a successful result. Explain why raising before a drain is correct under this specific fail-fast policy. Modify the queue to capacity 1 only after redesigning the event protocol (the current producer sets the event after two puts, so blindly changing the capacity would cause a cooperative timeout). Predict that failure, then if you run it keep the existing deadline and restore the original. For a more realistic system calculate a byte budget and account for the producer's pending put, the worker's item and the sink. Do not measure throughput from this three-item exercise.

## 7. Engineering troubleshooting and production design

Use the following investigation sequence rather than increasing buffers indiscriminately.

| Symptom | Plausible hypothesis | Discriminating experiment | Response if supported |
|---|---|---|---|
| Peak memory grows with number of input records | Materialized list, retained output or exact key state | Hold record size and batch size fixed; compare N; inspect snapshot diffs and retaining owners | Remove unnecessary retention or introduce explicit state bounds/spill strategy. |
| Peak grows with B but throughput flattens | Per-record parsing dominates fixed batch overhead | Hold buffer fixed; test multiple B, separate parser profiling | Reduce B if latency/memory matters. |
| Higher RSS with little traced growth | Native buffer or allocator/page retention | Sample RSS separately; use supported native profiler; review object ownership | Diagnose before declaring a leak; avoid blanket GC changes. |
| Large input stalls or raises a decode error | Oversized or incomplete frame, invalid encoding | Reproduce small synthetic boundary case; inspect length and framing | Enforce byte limit before parse and define incomplete-record policy. |
| Consumer is slow, queue persistently full | Sink is bottleneck; admission rate exceeds service | Track accepted/completed/abandoned counts, queue occupancy and end-to-end latency | Limit admission, reduce upstream work, tune sink or scale only with evidence. |
| Process memory grows although queue is bounded | Worker-held batches, producer pending batch, output retention or high-cardinality state | Draw all owners and measure each stage separately | Budget all in-flight work and bound downstream state. |
| Throughput suddenly improves but count decreases | Exhausted generator, dropped tail, skipped errors or weaker validation | Independent oracle and adversarial tests | Reject optimization; restore semantics. |
| Increasing I/O buffer shows no improvement | Page cache already warm or CPU-bound parsing | Profile shared reader, compare same dataset and buffer only | Keep smaller buffer unless other workload evidence supports larger. |
| First-output latency high despite strong throughput | Batch fill, queue wait, downstream flush | Instrument arrival and publish timestamps; measure distribution | Add maximum batch age and byte/record caps; balance fixed cost. |

### 7.1 Resource lifecycle and operational safety

When a pipeline reads a finite file, success means the entire accepted input was processed and final output meets the contract. A parse failure should include safe diagnostic context and a non-success status. For an infinite stream, define success per committed event or window, not per entire stream. Specify ownership of each reader, writer, queue and batch; specify who closes it and when. If a batch fails after partial commits, distinguish retrying the full batch from retrying uncommitted records. Retries require idempotent effects or deduplication; those mechanisms are covered in Module 18 and distributed/data-engineering tracks.

Do not make memory safety rely on GC threshold changes or finalizers. File and connection scopes must release deterministically; a generator can remain suspended and keep an object reachable. Do not capture large objects in diagnostic closures or logging buffers. For an external compressed stream, cap both compressed input and expanded output before processing; a fixed chunk size does not cap total decompressed bytes. Validate user input and authorize destinations. Avoid putting secrets, full source records or sensitive file paths in benchmark reports, traces or AI prompts.

A realistic performance requirement might state: for representative bounded records and a declared worker allocation, process at least X records/s while staying within Y MiB peak RSS and p95 latency Z ms; preserve ordering and output validation. X, Y and Z must come from an actual workload and operational objectives, not from this toy lab. Establish the baseline, choose instrumentation and report units; under load, separately measure accepted vs completed work, queue occupancy, rejection rate, latency distribution and resource usage. Maintain a rollback plan and a dedicated performance test environment if feasible. Do not use a single shared CI run as decisive evidence of a regression.

### 7.2 Practical applications across engineering disciplines

| Domain | Typical streaming path | Trade-off to investigate |
|---|---|---|
| Software/backend engineering | Request events → validation → aggregate or output | Memory budget, request latency, safe failure reporting. |
| Data engineering | JSONL/CSV source → transformation → batch load | File size, batch transaction overhead, output ordering and replay. |
| DevOps/SRE | Logs → parser → windowed counters → metrics | Cardinality limits, burst capacity, rejection/drop policy. |
| ML engineering/MLOps | Dataset records → feature transforms → mini-batches | Host memory, device input pipeline stalls, training batch semantics and reproducibility. |
| LLM/Generative AI | Documents → bounded chunks → embedding batches → index | Variable token lengths, API rate and context limits, output commit and retries. |
| Agentic AI | Tool results → bounded admission → validation → downstream calls | Queue and request limits, cancellation and partial effects. |
| AI infrastructure | Request preprocessing → model-serving admission → response stream | Host/device memory and batch-fill versus tail latency; GPU measurements are separate. |

These are architectural applications, not measured results of the local JSONL lab. Specialized frameworks have their own batching, buffering, prefetching, memory and failure semantics. Investigate those interfaces in their owning disciplines instead of assuming that Python's `batched` reproduces their behavior. For example, ML data loader workers may prefetch multiple batches each; count those in the memory budget and verify actual worker/device memory. A fixed number of text chunks does not bound total token count or embedding output size. Streaming LLM output can improve perceived time to first token without reducing total compute or provider cost.

## 8. Independent practical exercises (no complete solutions)

Complete these without asking AI to implement the final solution. Use the same environment, contracts, safety limits and separate measurement policy from §§4–5 unless an exercise explicitly modifies them. Work only in a disposable scratch directory. All data must be locally generated; at most 50,000 input records, 512 bytes per record, 1,000 records per batch, 64 KiB file buffer, at most 60 seconds per benchmark invocation (stop sooner for resource exhaustion). No more than two async worker tasks in the queue exercise; no paid service or external network. Capture the exact code, tests, commands, raw measurements, expected and actual outputs, limits and failures. If you change the contract, make the change explicit and test it; do not silently weaken the baseline. These are extensions of this lesson, not new curriculum files.

### Exercise A — Bounded incremental statistics (beginner/intermediate)

**Problem:** the consumer needs count, sum, minimum and maximum. Implement a streaming reducer that never materializes the input; empty input has count and sum 0, min/max `None`. Reuse `records()` and its fail-fast behavior. Add a bounded-batch implementation producing the same exact result. Keep integer values and tags as defined in §4. Baseline: eager list of the projected values; no extra duplicate lists. Output: a four-value tuple, not a history. Test known small inputs, repeated zeros, empty input, maximum value, incomplete final batch and malformed input. Compare 2,000 and 20,000 records with independent expected values, separate timing and traced peaks. **Hints in increasing specificity:** (1) ask what state is necessary after each record; (2) handle initialization of extrema without an arbitrary sentinel; (3) partial extrema can be combined only for nonempty batches. **Acceptance:** all tests pass, no growing list in the incremental path, correct invariant, raw benchmark report and an explained local decision. If peak grows unexpectedly, inspect retained locals. Clean up temporary files and report any failed run.

### Exercise B — Buffer and batch-size decision (intermediate)

**Problem:** for the same count/sum contract, evaluate batch sizes 1, 10, 100, 500, 1,000 at fixed 8 KiB buffer; then vary only the input buffer from 8 to 64 KiB at your chosen B. Use both fixture sizes and the same warm-up, five timing and three memory observations per configuration. Split into bounded invocations if needed. Extend allowed modes explicitly and validate batch size before allocation. Do not change JSON validation. **Non-functional objective:** minimize peak traced allocations subject to your declared throughput objective; treat overlapping ranges as uncertainty. Include tests for size 0, 1, 1,000, 1,001, N smaller than B and nonmultiple of B. **Hints:** (1) use a factorial comparison only if you can explain interactions; (2) for a one-factor comparison change only B or buffer, not both; (3) inspect raw distributions before ranking. **Acceptance:** table/plot of peak and throughput versus B, units and raw observations, selection defended with resource budget and a counterexample where the chosen B is inappropriate. If no configuration meets the objective, say so. Do not claim production significance.

### Exercise C — Stream transformed output, with an explicit publication contract (intermediate/advanced)

**Problem:** write each validated integer as a JSONL object containing a doubled value, in the original input order. Preserve every accepted record, and reject malformed input. Design an all-or-nothing publication policy for a *new* destination in your scratch directory (use a private staging file; do not overwrite unrelated files). Specify whether a failing publish leaves staging output and how you clean it up; never claim crash durability without testing the necessary OS guarantees. Keep output buffering bounded; the transformed records are small by construction, and total output is capped by input count and a separately stated output byte limit. Baseline: materialize transformed values then serialize; candidate: emit incrementally. Measure whole read-transform-write-close path in separate timing and memory runs, with output generation and final validation appropriately separated and declared. Test output count, order, duplicate values, empty file, malformed final record, existing destination refusal and injected sink failure. **Hints:** (1) decide who owns each file; (2) design tests that inspect the destination after an exception; (3) distinguish staging from commit; (4) consider output-buffer and encoded-line overhead. **Acceptance:** identical output bytes for valid fixtures, no successful partial publication under the stated lab contract, staging cleanup in ordinary failure cases, separate raw evidence and reasoned discussion of crash/retry limitations. Do not attempt production-grade file replacement or concurrent writers in this exercise.

### Exercise D — Cardinality defeats streaming (advanced)

**Problem:** adapt the synthetic schema in a new isolated fixture so `tag` is a group key. Compare an exact grouping dictionary for a fixed four-key workload versus a unique-key-per-record workload. Preserve exact sums per key; do not make one comparison faster by dropping groups. At 2,000 and 20,000 records measure traced peak and throughput separately. Then design a bounded-window alternative with a maximum 100-record window and explicitly different output semantics (do not compare it as equivalent to global grouping). If the business requires exact global results with arbitrary K under fixed memory, propose an external partition/spill design with bounded disk and merge costs; implementation is optional and outside this lesson. **Hints:** (1) track number of distinct retained keys; (2) the generator input can be small while dictionary remains large; (3) eviction changes the answer; (4) measure output retention too. **Acceptance:** independent correctness oracle for group sums, cardinality evidence, correct explanation of O(K) state, bounded-window tests and an ADR explaining why exact global and bounded-window semantics differ. No unbounded key generator or oversized disk use.

### Exercise E — Bounded queue and downstream stall (advanced)

**Problem:** extend §6 with a producer that offers at most 100 small integer records, one consumer, queue capacity 4, byte/payload cap and a finite cooperative deadline. Simulate a downstream stall with an event, not indefinite sleep. Observe that admission stops at full capacity and resumes when the consumer is released. Define normal drain and fail-fast abandonment policies; track accepted, completed and abandoned counts with a precise counting convention (sentinel excluded). Keep no list of all pending tasks. Use one producer and one consumer, both owned by a TaskGroup; do not create one task per record or place blocking file I/O on the loop. Add a deterministic failure before drain, cancellation while full and timeout case, all in a disposable process. Test the queue bound using controlled synchronization; never infer correctness merely from elapsed sleep time. **Hints:** (1) include a pending producer item and a consumer-held item in the resource estimate; (2) define ownership of acknowledgment; (3) on fail-fast exit do not wait for an abandoned queue to drain; (4) report incomplete work instead of silently claiming success. **Acceptance:** no hang under the explicit deadline, all owned tasks joined on exit, correct result and counts on success, non-success and documented abandoned work on failure, observed queue capacity and memory-budget calculation. Do not infer real load throughput from synthetic event waits; a representative downstream benchmark is a separate follow-up.

## 9. Knowledge assessment and independent defence

Attempt these before consulting external explanations. No answers are supplied here; use your own dry-runs, experiments and notes. Explain assumptions explicitly.

1. Why does `list(records(source))` change memory growth compared with consuming one value at a time? What if `records` itself retains every parsed object?
2. Describe the lifetime of a suspended generator, including its borrowed file. What happens if the file closes before iteration finishes?
3. A `readline()` loop validates length after reading. Why might that be unsafe for arbitrary long lines? Design a byte-limit policy before decoding.
4. Explain the difference between 512 bytes and 512 Unicode characters, and why arbitrary byte chunks can split UTF-8 characters.
5. Describe the behavior of `batched` when N=103 and B=100. What would happen with strict mode enabled?
6. Prove the incremental count/sum invariant and extend it to batches. Why does the same proof need additional assumptions for floating point?
7. For 40,000 records processed in 0.16 s and 2,400,000 input bytes, calculate records/s and MiB/s. State the measurement boundary needed for a valid comparison.
8. If baseline median traced peak is 800 KiB and candidate is 50 KiB, compute peak reduction. Does that imply the same RSS reduction?
9. A sink has 4 ms fixed overhead and 0.01 ms per record. Compare ideal service throughput for B=1 and B=100. Explain what the model omits.
10. At an arrival rate of 200 records/s, how long does it take the first record of a full 50-record batch to wait for the other 49? Would this meet a 100 ms latency budget before service begins?
11. Estimate queued and in-flight payload when queue capacity is 3 batches, B=50, W=2, one producer and one sink each retain one batch, and decoded record size is estimated at 3 KiB. What other memory is excluded?
12. Explain why a semaphore or bounded queue alone is not a complete memory cap, and why a permanently overloaded pipeline cannot be repaired just by doubling queue capacity.
13. Explain why a larger input file buffer and a larger record batch are not interchangeable. Design a controlled experiment varying only one.
14. In the reference table, why is `batch100` at 64 KiB not established as faster than `incremental` at 8 KiB? How would you reduce uncertainty?
15. Design a benchmark for first-output latency and total throughput of a streaming sink. Include output semantics, correctness, data diversity, memory metrics and failure policy.

### Independent code-review and AI-assisted verification exercise

After completing your own implementation, you may ask an assistant to review it, but require every proposed change to preserve the independent oracle, tests and resource limits. Treat generated code and claims as untrusted until verified. Look for these plausible failures: replacing `readline(MAX_LINE + 1)` with an unbounded read; changing the malformed-record policy; using `list(batched(...))`; dropping short final batches; disabling GC for only one candidate; including fixture generation in just one timing; logging every record; reporting only the fastest timing; replacing real tests with mocks that always return the expected total. Explain why each breaks a contract or measurement assumption. Ask for a minimal diff, inspect it line by line, run the original tests and at least two new independent holdout cases before and after, and compare raw measurements under identical settings. Never grant broad shell, filesystem, network or production permissions for these exercises. Do not send private records or traces to an external model.

Then close AI assistance. From a blank editor, write a bounded iterator for a three-line synthetic fixture and an incremental count/sum reducer, test a short batch and an oversize line, and explain all resource owners. Make one change (e.g., add an independent bounded running statistic) without AI, rerun tests, and defend why correctness and memory limits still hold. Record what you can reproduce independently and what you still need to revisit.

## 10. Mastery and completion evidence

Use the checklist only after doing the practical work. Reading the file or seeing the reference results is not mastery.

- [ ] I can explain eager, lazy, incremental, byte chunking, record batching and buffering, with separate units and ownership.
- [ ] I can prove the aggregate invariant and identify cases where integer assumptions or output semantics do not transfer.
- [ ] I can enforce byte and record-count limits before decoding, reject malformed/truncated data and explain the strict LF policy.
- [ ] I have executed and retained the original correctness tests, added independent boundary and failure tests, and preserved the original contract.
- [ ] I measured two input sizes, at least three batch sizes, and an independent buffer comparison; I retained all repeated raw observations or explicitly documented a reduced matrix.
- [ ] I measured elapsed/CPU duration without tracing and traced peak in separate runs; I can explain what is not measured.
- [ ] I can calculate throughput, peak-memory reduction and estimate in-flight memory, using explicit units and assumptions.
- [ ] I demonstrated bounded-queue backpressure and failure propagation, and can explain why capacity is not a byte or rate limit.
- [ ] I can identify retained output, growing key state, pending tasks and allocator behavior as separate sources of memory growth.
- [ ] I can select or reject an implementation using correctness, resource budget, timing uncertainty and latency requirements rather than a single median.
- [ ] I completed the independent exercises and assessment, documented limitations, and defended at least one change without AI assistance.

Prepare a concise decision record: **context** (workload, input bounds, output semantics, resource budget); **alternatives** (eager/incremental/batched/queue); **decision** and **reasoning**; **evidence** (exact version, code, test outputs, commands, raw reports, baseline and candidate summaries, environmental limitations); **consequences** (memory, throughput, latency, error and maintenance trade-offs); **rollback/revisit conditions** (different workload distribution, larger key cardinality, changed runtime, new sink bottleneck). Mark each competency verified, pending or blocked. If a profiler or OS capability is unavailable, record that explicitly rather than treating a substitute metric as equivalent. Preserve evidence privately and clean up generated files when review is complete.

**Handoff:** the next scheduled file is `07-cpython-performance-idioms.md` in SC03. Bring the tested baseline, memory/throughput decision and independent correctness evidence. That lesson will investigate maintainable CPython optimizations after profiling, not presume that micro-optimizations or native rewrites are necessary. The later streaming-parser project will combine these techniques with an integrated benchmark and regression report. Do not proceed on the basis of reference measurements alone if your prerequisite or mastery checks remain unresolved.
