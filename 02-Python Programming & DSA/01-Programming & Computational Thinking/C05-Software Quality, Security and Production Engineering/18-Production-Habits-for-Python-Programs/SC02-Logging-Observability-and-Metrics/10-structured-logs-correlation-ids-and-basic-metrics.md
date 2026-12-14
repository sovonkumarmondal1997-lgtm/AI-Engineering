# Structured Logs, Correlation IDs and Basic Metrics

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Subcategory:** SC02-Logging-Observability-and-Metrics  
**Lesson:** 18.10 — scheduled file 05 of 18 (category position 39 of 69 in the generation schedule)  
**Baseline:** Python 3.13; synchronous, local, single-process examples; pytest for tests.  
**Level:** Foundation to intermediate, with production-oriented reasoning.

---

## 1. Purpose and learning outcomes

In the preceding lesson, you learned to select meaningful logging levels, configure handlers and filters, protect diagnostic information and write machine-readable business output separately from diagnostic messages. This lesson takes those habits one step further: **design software whose operation can be investigated using consistent, correlated events and independently checkable measurements.**

Imagine an engineer operates a small Python job that validates incoming order quantities. One morning, an operator sees the exit status `1`. Did the input fail validation? Did the program fail halfway through the list? Did the result fail to reach stdout? Which lines in the log belong to this attempt? Have failures become more frequent, or is there simply more traffic? How long did the operation take? A generic message such as `something went wrong` cannot answer those questions. Conversely, printing every input record would make the log expensive and potentially disclose confidential information. Observability is not achieved by maximizing the number of messages. It begins with selecting evidence that answers specific engineering questions while respecting trust boundaries and cost.

At the end of this lesson, you should be able to:

- Explain observability, monitoring, telemetry, instrumentation, logs, metrics and traces, including their different capabilities and limitations.
- Design stable machine-readable event schemas with safe, typed fields, timestamps, severity, outcome and a schema version; use Python's logging API and JSON encoding to implement them.
- Distinguish logical job identifiers, execution-attempt IDs, request IDs, broader correlation IDs and trace/span identifiers; propagate one context through cooperating functions without global-state contamination.
- Choose an appropriate clock for a timestamp versus elapsed operation time, and convert integer nanoseconds to seconds correctly.
- Define counters, gauges, histograms, success/failure ratios, throughput, latency and saturation indicators; explain their units, scope, reset behavior and denominator.
- Avoid high-cardinality metric labels and use fixed event types and bounded label domains instead of unique identities or raw input values.
- Implement and independently test a correlated, instrumented batch-preview application with both success and failure events, reconciled counts, duration observations and safe output behavior.
- Diagnose inaccurate telemetry, missing events, double-counting, identity confusion and measurement bias; reason about instrumentation overhead, data protection and failure of the telemetry destination itself.
- Transfer these habits to software, data, backend, DevOps/SRE, ML, MLOps, Generative AI, agent and AI infrastructure engineering without mistaking local instrumentation for a deployed observability platform.

**Scope boundary:** This file develops Python-level instrumentation. It does not implement a metrics server, collectors, distributed tracing, an OpenTelemetry SDK, Prometheus deployment, Grafana dashboards, alert routing or SLO management. Those require later DevOps/SRE, platform and distributed systems lessons. Durable job identity, deduplication, retry semantics, atomic writes and crash recovery are developed in SC03; here their relationship to telemetry is introduced only as needed.

## 2. Prerequisites and how to study

Use this diagnostic before opening the implementation. You should already understand the following from the indicated parts of the curriculum. If you cannot perform the check, revise that earlier topic rather than copying the current example.

| Prerequisite owner | Required capability | Readiness check |
|---|---|---|
| Computer Fundamentals — OS/processes/terminal | Processes, standard streams, environment, exit status | Explain why two successive `python` commands have separate process memory. |
| M04 functions; M10 dataclasses; M11 typing | Functions, mutable versus immutable objects, dependency injection, annotations | Explain why a new list is required for each dataclass instance and why a type hint does not enforce runtime validity. |
| M06 exceptions and M07 CLI/JSON | Error propagation, resource cleanup, structured data, stdout/stderr | Read a JSON object; distinguish a failed operation from a valid value of zero. |
| M09 testing and isolation | pytest, parametrization, tmp_path, exception tests, test doubles | Write a boundary test that rejects a Boolean as an integer quantity. |
| M14 `datetime`, `time`, `uuid` and context utilities | UTC, monotonic clocks, UUID creation | Explain why a wall clock adjustment must not change a measured elapsed interval. |
| M16 design boundaries | Separation of I/O from domain rules | Show where to inject a clock and why a validator should not configure logging. |
| M17.05 and M17.11 | Secret handling, redaction tests, safe configuration | Name three fields that must never appear in a diagnostic dump. |
| M18.01, .03, .12, .02 | Validated startup, 0/1/2 CLI status contract, safe logging | Explain why a successful log line is not a substitute for checking stdout and exit status. |

**Study plan:** read §§3–7 and compute the examples by hand; predict the guided lab's event sequence and counters; build the lab in §8; compare actual results with the contract; execute the suite in §9; investigate a deliberate defect; solve the independent tasks in §12 before looking at hints; build the mini-project and defend it without AI. You need not master a production telemetry backend to complete this lesson.

Set up a new private practice directory and an isolated Python 3.13 environment. Use exclusively synthetic input, small local files, no credentials, no live API calls or remote services. Do not reuse a directory containing business data or a personal `records.json`. The target lesson assumes prerequisites have been studied; learner completion is established only by the evidence in §16.

## 3. Observability from first principles

### 3.1 Why external behavior is not sufficient

Suppose a job consumes an input list, applies rules and produces a summary. The input and output are visible to a caller; intermediate decisions are not automatically visible. Tests help establish selected requirements during development. At runtime, instrumentation supplies selected measurements and event information so engineers can investigate actual behavior. Even a fully green test suite cannot tell you which configuration or workload an operational process is using today.

Telemetry is the evidence an application emits about its operation. Instrumentation is the code and configuration that create and expose that evidence. Monitoring uses selected observations over time to check health, detect deviations and support operational decisions. Observability concerns how well you can reason about the system's internal behavior from available external evidence, especially when a failure was not anticipated in advance. It is a capability of the broader system and its operational practices, not a property acquired merely by importing a logging library.

| Signal | Fundamental unit | Good question | Important limitation |
|---|---|---|---|
| Log | An event record with fields | Which particular run was rejected, and for what controlled reason? | May be filtered, sampled, lost or unordered; expensive to retain at volume. |
| Metric | A numerical observation or aggregation with a defined unit and dimension set | Is failure frequency or duration increasing over comparable windows? | Aggregation usually removes individual identity and may hide outliers or subgroup differences. |
| Trace | A linked collection of timed operations (spans) | How did a request's work traverse cooperating services and where was time spent? | Context, instrumentation and collection must exist across relevant boundaries; incomplete traces are possible. |
| Business result | The output promised by the application's interface | What result did the caller actually receive? | Does not necessarily explain internal performance or failed stages. |
| Exit status | The process-level outcome reported to the caller | Should the scheduler treat the execution as success or failure? | Coarse classification; does not guarantee delivery or persistence of output. |

A dashboard is a presentation of selected measurements; an alert is a rule and notification workflow based on evidence. Neither is the measurement itself. A log record containing a field named `duration_seconds` is a measurement within an event; it becomes a time series only when observations are collected and interpreted with consistent semantics. A trace is more than several log lines sharing an ID: it needs timed operation boundaries and causal or parent/child relationships. We will not implement distributed tracing in this module.

### 3.2 Think in questions, not tools

Begin a design by naming the user-visible or operational risk. Decide which observation would distinguish competing explanations, which signal expresses it best and what must not be recorded.

```text
Question: Why did the batch job fail?
    ├─ status: caller knows whether to accept output
    ├─ correlated event: controlled error category for this run
    ├─ counters: how often comparable runs have failed
    └─ durations: whether failures tend to be quick or slow

Question: Why did the job take longer?
    ├─ compare throughput and duration against input size
    ├─ inspect stage-level events for this run
    └─ later: profile code or use real traces where appropriate
```

An increasing error count by itself may reflect more users, not worse reliability. A low mean duration may hide a minority of slow jobs. An apparently normal metric can be caused by a broken collector. Use multiple independent sources of evidence and maintain a hypothesis rather than deciding that one signal proves a cause.

### 3.3 Four useful categories of measurements

The common SRE framing of latency, traffic, errors and saturation is useful even for small Python tools when interpreted according to their actual workload. For a batch job, latency may be elapsed run seconds; traffic may be batches or records per unit time; errors may be failed execution attempts, not the count of permitted rejected rows; saturation may be queue occupancy relative to capacity or memory usage relative to a known limit. Measure all relevant capacity boundaries rather than equating high utilization with saturation in every system.

| Category | Local batch example | What not to infer |
|---|---|---|
| Latency | Time from start to result flush or detected failure | This is not network-only time, nor CPU time. |
| Traffic | Classified records per second during a defined measurement window | Not necessarily unique customer records; repeated attempts count again. |
| Errors | Failed attempts divided by terminated attempts | Not the same as permitted row-rejection ratio or total number of error-level log messages. |
| Saturation | Bounded queue length / queue capacity (later project) | A gauge of active jobs alone cannot reveal all CPU, memory or downstream bottlenecks. |

The guided lab measures durations, attempt outcomes and record counts, and exposes an active-job gauge for its one worker. It does not measure queue occupancy, resource use or true fleet-level traffic. Those limitations are part of the design contract. If a single local run produces no event, you cannot decide from that alone whether it never started, was killed, or the sink failed.

## 4. Design structured events

### 4.1 Unstructured versus structured output

An unstructured message is optimized mainly for a person to read. An event schema represents meaning as separate fields with agreed types. Consider these illustrative representations of the same failure:

```text
ERROR job demo-job-001 failed, bad input
```

```json
{"schema_version":1,"event":"batch_failed","job_id":"demo-job-001","run_id":"12345678-1234-4234-9234-123456789abc","level":"ERROR","reason":"input_invalid","status":2}
```

The second example illustrates an abbreviated event, not the full guided lab schema. Programs can parse fields rather than guessing from punctuation or a translated human sentence. A `status` stored as the number `2` supports numeric comparisons; the string `"2"` is not the same type. The structured representation is independent of a particular output format: key/value text, a binary protocol or a dictionary in memory can all carry structured events. JSON Lines (one complete JSON object per line) is convenient for a local CLI because consumers can process events individually. Multiple JSON objects separated by newlines are not one single JSON document. A consumer must parse each line and validate its schema, including limits; it must also handle truncated or malformed lines.

Stable event names express what happened, not what a person happened to type. For example, `batch_failed` is stable across messages, while `could not validate 17th row because the amount was weird` combines multiple variables with a changing sentence. Keep messages human-readable where useful, but let names and typed context carry the contract.

### 4.2 Event schema as an interface

Design the event catalog before implementing the logger. Consider identity, outcome, severity, timestamp and safe context; do not include all available fields simply because the logging framework permits them. In a real service, define an owner and compatibility policy for the schema. Adding an optional field may be compatible for tolerant consumers but incompatible for strict consumers; deleting a field or changing a number into a string usually requires a migration plan. A version field does not automatically make an incompatible schema safe.

| Field | Type | Purpose and design rule |
|---|---|---|
| `schema_version` | integer | Identifies contract revision. This lab fixes it at 1. |
| `event` | string from fixed catalog | Operation milestone; suitable for bounded event grouping. |
| `timestamp` | offset-aware ISO 8601 string | Event creation wall time in UTC. Not elapsed time. |
| `level` | string from logger level | Severity. A warning does not necessarily mean the operation failed. |
| `logger` | fixed namespace string | Producer component. Do not include untrusted paths or credentials. |
| `job_id` | synthetic logical identity string | Same named demonstration job across attempts. Not a secret or deduplication guarantee. |
| `run_id` | canonical UUID string | One generated attempt identifier; correlate its events. Never use as a metric label. |
| `status` | integer, terminal events only | Application status: 0 completed, 1 operational failure, 2 invalid input. |
| `reason` | fixed string, failure only | Safe reason category; no raw exception or user text. |
| `metrics` | object, terminal only | Run-scoped numerical snapshot with explicitly defined units. |

A schema should state which fields are required and permitted for each event, including which fields must be absent. For example, `batch_started` has no terminal status because no result exists yet. `batch_failed` must have a reason; a success must not invent a failure category. In this lab, `batch_classified` reports only accepted and rejected row counts; it is not a success event. Logs created before a crash may include it with no terminal event.

### 4.3 How Python creates a structured record

Review the previous lesson's logging flow. The important extension here is attaching context before formatting:

```text
Application decides event name + allowed fields
                 ↓
Logger.log(level, stable message, extra={...})
                 ↓  (if enabled)
LogRecord with custom attributes and created time
                 ↓
Handler threshold and filtering
                 ↓
Formatter selects trusted fields, encodes JSON
                 ↓
Stream writes one JSON object + newline to stderr
```

`extra` takes a dictionary of custom record attributes. The logging machinery merges these attributes into the record; keys must not collide with built-in fields such as `message`, `levelname` or `name`. Choose a distinct attribute (our implementation uses `obs`). A custom `logging.Formatter.format(record)` can select the fields and call `json.dumps` to encode them. The encoder turns quotes, backslashes and newlines inside strings into escaped sequences so they do not become separate records. This does not make the underlying content safe to collect: a correctly escaped password is still a password.

A formatter that simply serializes `record.__dict__` may reveal file paths, arguments, exception information, thread identifiers or data the application should never send. It may also fail when a record contains objects that cannot be encoded. Prefer constructing a safe event from a controlled vocabulary before a record exists, then serializing that event at the handler. A filter can be a second defense, not the only privacy barrier. Do not use `default=str` to dump arbitrary objects; their string representations can contain secrets. JSON encoding with `allow_nan=False` rejects non-finite floating-point values instead of emitting nonstandard `NaN` or `Infinity` tokens. We use integer duration accumulation and a small fixed schema so the output is serializable.

A `LoggerAdapter` is another way of attaching context. It wraps a logger and enriches calls with an `extra` mapping. On Python 3.13, `merge_extra=True` enables merging adapter and per-call extra fields; without it, the adapter's mapping takes precedence over per-call extra (the latter is ignored). Do not assume that feature exists in older versions or use adapter-supplied context from unvalidated input. This lesson explicitly passes `RunContext` to each event builder, making the dependency visible and easy to test. Both approaches can work; choose based on clarity, library ownership and context lifetime.

The underlying logger can reject messages before any record is created, but Python still evaluates the arguments to a logging function before the call. Expensive formatting, snapshots or context extraction may therefore consume time even for suppressed events. Use appropriate severity, an explicit guard with `isEnabledFor` where constructing data is expensive, and a bounded event catalog. The guided lab constructs at most three small event dictionaries on a normal run, so a more complex lazy builder is not needed.

## 5. Identity, correlation and propagation

### 5.1 Separate what is being identified

Suppose a scheduler starts a logical order-validation job twice because the first execution failed. You want to investigate both attempts together but also distinguish their events. A logical job identity and a run identity are different concepts. A request ID often identifies an incoming request at a service boundary; a broader correlation ID can associate several related requests and jobs across boundaries. Names vary by organization: document the semantics, uniqueness scope, source and lifetime of each identifier instead of relying on a field's name alone.

| Identity | Example | Lifetime |
|---|---|---|
| Job ID | `demo-job-001` | Stable across attempts of the same logical synthetic job. In a real batch system derive from a trusted job definition or scheduler, not arbitrary row content. |
| Run ID | A generated UUIDv4 | New for each execution attempt, shared across that attempt's stages. |
| Request ID | A server-generated identifier | One ingress request; downstream work may have separate IDs. |
| Correlation ID | An approved workflow identifier | Links related operations when context is propagated; may outlive a single request. |
| Trace ID / span ID | Identifiers in an actual tracing protocol | Trace groups operations; span identifies one timed unit with relationship metadata. |
| Idempotency key | A stable business-operation key under a documented replay policy | Must represent the same intended effect across retries; later in File 04. |

Generating a new run UUID every time is useful for separating attempts, but would be wrong if used as the stable key to prevent duplicate business effects. A correlation ID is not an authorization credential; it cannot prove who made a request, whether a job was authorized or whether it ran exactly once. In the lab, the fixed job identifier deliberately does not implement persistence or idempotency.

### 5.2 How one context connects events

```text
Logical job demo-job-001
    ├── Attempt A (run_id A)
    │      batch_started A
    │      batch_failed A [input_invalid]
    │
    └── Attempt B (run_id B)
           batch_started B
           batch_classified B
           batch_complete B
```

In an interleaved log stream, A and B might not be adjacent. Filter by `run_id`, then examine the relevant event and known lifecycle. A timestamp is helpful for approximate ordering; clocks on different machines can disagree and delivery can be reordered. IDs support grouping but do not establish causal ordering without additional sequence or relationship evidence. One generated ID per line would destroy grouping; a single constant ID for every run would mix unrelated attempts.

Python's `uuid.uuid4()` creates a random version 4 UUID. It is convenient for opaque correlation IDs; collision probability is small, not mathematically zero. Use `str(uuid4())` to serialize the canonical textual representation. Do not encode emails, customer numbers, credentials or machine addresses into IDs. Some UUID versions may reveal information about their generation inputs. A UUID generated for correlation is not automatically a safe authentication token. If an identity must be globally unique under a business contract, use appropriate persistence and conflict handling; a test of two different UUIDs cannot prove global uniqueness.

### 5.3 Propagation strategies and trust boundaries

Generate identity once at the application's owned entry boundary, create an immutable context object and pass it to components that need it. In a synchronous function chain, explicit parameters are straightforward to inspect and test. For deeper asynchronous or framework-driven code, context-local storage or an adapter can help avoid repetitive parameters. A process-global `current_run_id` that is overwritten at each new request is unsafe when operations can overlap: request A might log request B's identity. A `ContextVar` stores a value within an execution context, and `set` returns a token that can restore the previous value. Context behavior across tasks, threads, subprocesses and network boundaries differs; do not assume that a context is automatically carried through all of them.

A received request header is untrusted even when named `X-Request-ID`. A safe policy may generate an internal ID and associate an approved upstream ID separately after validating length, format, source and data classification. Do not forward arbitrary identity or baggage fields across security boundaries; do not accept a caller's ID as proof of access. Actual distributed tracing requires context serialization and extraction according to a protocol, and instrumentation that records the real timed operations. That work is deferred.

#### Small guided demonstration — context-local restoration

Save the next complete program as `context_demo.py`. Its purpose is to observe context nesting and restoration in one synchronous execution, not to demonstrate concurrency or distributed tracing. No external files or services are needed.

```python
# file: context_demo.py
from contextvars import ContextVar

# Module-level declaration; value belongs to current execution context.
run_id = ContextVar("run_id", default="no-run")


def report(stage: str) -> None:
    print(f"{stage}: {run_id.get()}")


def main() -> None:
    report("outside")
    outer = run_id.set("synthetic-A")
    try:
        report("outer")
        inner = run_id.set("synthetic-B")
        try:
            report("inner")
        finally:
            run_id.reset(inner)
        report("outer restored")
    finally:
        run_id.reset(outer)
    report("outside restored")


if __name__ == "__main__":
    main()
```

Run `python context_demo.py`. Expected output:

```text
outside: no-run
outer: synthetic-A
inner: synthetic-B
outer restored: synthetic-A
outside restored: no-run
```

Trace the token returned by `set`: `inner` restores A, then `outer` restores the default context. `finally` runs for ordinary exceptions too. Independently introduce a controlled exception in the inner block, catch it outside the inner `finally`, and verify A is restored before outer cleanup. Then remove the inner reset in a disposable copy and predict the incorrect `outer restored` line. Restore the original, rerun and record the difference. Never put actual tokens or user data into this demonstration. The main lab intentionally uses explicit propagation, so it does not depend on ambient context or imply this mechanism propagates across process boundaries.

## 6. Timestamps, clocks and operation duration

Two different timing questions require two different clock choices.

| Question | Clock / API | Semantics |
|---|---|---|
| When was the event created? | `record.created` (wall time) formatted with `datetime.fromtimestamp(..., timezone.utc)` | Time positioned on the calendar; system clock adjustments are possible. |
| How long did the operation take? | `time.perf_counter_ns()` at start and finish | Monotonic performance clock; use differences; result is integer nanoseconds. |
| How much CPU time did the process consume? | `time.process_time()` | CPU execution time, not elapsed waiting time. Profiling and deeper measurement belong to Files 06 and M21. |

A UTC timestamp with an explicit `+00:00` offset is easier for machines and operators to interpret than a naive local string. `record.created` is captured when the logging record is constructed, not necessarily when a downstream collector receives it. An event generated by a worker may be delivered much later. UTC avoids local offset ambiguity but does not correct inaccurate system clocks or provide global ordering. In the lab the formatter uses millisecond presentation precision; that is not a claim that timestamps are accurate to one millisecond.

A monotonic clock is not a calendar. Its origin is implementation-defined; a reading such as `10_000_000_000` ns alone is not a UTC instant. Differences measure elapsed time over the same clock domain. The nanosecond API avoids floating-point subtraction of large clock values; it does not guarantee nanosecond resolution. Python 3.13's CPython implementation uses a monotonic performance clock. Actual resolution, suspend behavior and cross-platform details depend on the runtime and operating system. Do not subtract a remote service's monotonic reading from yours.

Worked calculation:

```text
start_ns = 10,000,000,000
end_ns   = 10,125,000,000
elapsed  =    125,000,000 ns
seconds  = 125,000,000 / 1,000,000,000 = 0.125 s
ms       = 125,000,000 / 1,000,000     = 125 ms
```

The guided job measures the interval from immediately before metrics start until classification and publication complete or an ordinary failure is detected. It includes input reads, computation, interim logging and output write/flush. It excludes startup argument rejection, final duration observation and terminal event emission, and any cleanup outside this boundary. It is an operation duration, not a profiling result or a promise about response time under load. A fake clock returning the two values above makes duration assertions deterministic. Real elapsed times will vary; never demand that a real local run take exactly 125 ms.

An application can log start and end timestamps and also record elapsed duration. Do not compute the duration by subtracting those wall-clock timestamps if you have a monotonic measurement. Timeouts are related to elapsed time but require additional controls; instrumentation alone does not enforce a deadline. Bounded retries and deadline management are developed in File 09.

## 7. Design numerical measurements and their contracts

### 7.1 A metric is not just a number

Suppose an operator reports `errors = 8`. Before you can interpret the value, you must ask: eight errors in which process, over what time period, under which definition, among how many attempts, and with which measurement source? Does the value count rejected rows, failed requests, failed attempts, exception occurrences or an error-level logging call? A count that changes semantics between releases is misleading even if its arithmetic is correct.

A metric definition should specify a stable name, numeric type, unit, observation point, aggregation scope, possible dimensions, reset behavior and how to interpret missing observations. A metric label is a key/value dimension used to group or distinguish series; it is not a free-form description of the current event. The same numerical metric with different label sets represents different series in many metrics systems.

### 7.2 Counters

A counter tracks accumulating occurrences or quantities over a defined lifetime. Start at zero, add nonnegative increments at the chosen observation boundary and do not decrement it just because an operation later fails. Resetting on process restart is distinct from decrementing while the same process is running. Examples include jobs started, jobs completed successfully, jobs failed and input rows classified as accepted or rejected.

Consider an operation that performs one read attempt and then a retry that succeeds. It might produce two attempt observations, one attempt failure and one final operation success. These are different metrics. If an application increments an operation-failure counter at every transient attempt failure, the operator could infer that a successful job failed. Count both only when the definitions remain separate. Durable processing and retry policies are taught later; the lab deliberately does not retry anything.

In the lab, one metrics object belongs to a single attempted preview. `jobs_started_total` changes from zero to one. Exactly one success or failure counter is incremented at terminal completion. Row counters reflect classification decisions, not persistence or result delivery. If a validator fails on the second row, the first row's classification still occurred; that count is meaningful even though the job failed and no successful business result is published. Counting that row again when the job is retried would be legitimate for an attempts metric, but not for a unique committed-row metric.

### 7.3 Gauges

A gauge measures current state and can increase or decrease. Examples include queue depth, active requests, bytes currently buffered and workers currently running. Unlike a counter, a gauge of active jobs must go back down when jobs terminate.

```text
State                       started_total   succeeded_total   failed_total   active_jobs
Before first attempt              0                 0              0              0
During first attempt              1                 0              0              1
After ordinary success            1                 1              0              0
```

The invariant here is `started = succeeded + failed + active` throughout an ordinary synchronous lifecycle. For a process-wide metrics registry with concurrent operations, that invariant would require a coordinated snapshot, careful accounting of cancellation and interruptions, and synchronization or atomic primitives as appropriate. The lab owns its metrics instance inside one run and does not promise concurrent safety. A gauge sampled every minute may miss a brief peak, and a crashed process that never emits its last sample cannot be treated as having reported zero. Missing and zero are distinct.

### 7.4 Histograms and distributions

Consider two services that both average 200 ms. Service A has a stable latency near 200 ms. Service B often responds in 20 ms but occasionally takes seconds. These are different user experiences. The mean alone cannot tell you how much of the workload falls into the slow tail. A histogram summarizes a distribution by counting how many observations fall into intervals. The lab uses fixed **disjoint** buckets with inclusive upper bounds, plus a count and total duration. You do not need to store every individual sample.

Illustrative observations, in seconds: `0.05, 0.10, 0.20, 0.80, 2.00`.

| Interval (seconds) | Observation membership | Disjoint count | Cumulative count (at or below upper bound) |
|---|---|---:|---:|
| `[0, 0.1]` | 0.05, 0.10 | 2 | 2 |
| `(0.1, 0.5]` | 0.20 | 1 | 3 |
| `(0.5, 1.0]` | 0.80 | 1 | 4 |
| `(1.0, +infinity)` | 2.00 | 1 | 5 |

```text
0        0.1          0.5          1.0         ...
|-- 2 ---|----- 1 -----|----- 1 -----|------ 1 ------>
Disjoint bucket sum = 2 + 1 + 1 + 1 = 5 observations
Duration sum = 0.05 + 0.10 + 0.20 + 0.80 + 2.00 = 3.15 s
Mean duration = 3.15 / 5 = 0.63 s
Proportion at or below 0.5 s = 3 / 5 = 60%
Proportion strictly above 1.0 s = 1 / 5 = 20%
```

Do not calculate the mean by averaging bucket boundaries. The upper bound is not the duration of every sample in a bucket. Our histogram explicitly retains the sum. When the count is zero, the mean is undefined, not zero. Exact percentile values generally cannot be reconstructed from bucket counts; you can identify a containing interval, and a backend may estimate a percentile using assumptions about the distribution inside that interval. Here, the fourth ordered observation (nearest-rank 80th percentile) lies in `(0.5, 1.0]`; the histogram alone cannot establish that it was exactly 0.80 s. The overflow bucket may have no finite upper bound, so avoid presenting a made-up tail value.

Select bucket boundaries based on intended operational decisions, not on aesthetic spacing. If a requirement says operations should ordinarily finish by 250 ms, a boundary at 0.25 seconds lets you count how many observed operations meet that threshold. Very many buckets increase storage, update and transfer cost; too few hide relevant variation. Never silently change bucket boundaries when aggregating historical data: unlike compatible bucket counts, different boundaries cannot generally be summed to the same meaningful distribution without additional information.

The lab's `disjoint_bucket_counts` is a teaching representation. A classic Prometheus histogram, for example, uses cumulative counts per upper bound and an all-observations bucket, plus separate sum and count. The table shows the difference. The lab does not emit a Prometheus exposition format or claim compatibility with a particular client or backend. Modern metrics systems can also represent other histogram variants; exporter and aggregation implementation details belong later.

### 7.5 Ratios, rates and units

A ratio compares quantities; a rate relates a change to elapsed time. They answer different questions. Consider 20 terminated attempts, 18 successes and 2 failures, during a 40-second observation interval (illustrative, not measured):

- Success ratio = `18 / (18 + 2) = 0.90`, or 90%.
- Failure ratio = `2 / (18 + 2) = 0.10`, or 10%.
- Terminated-attempt throughput = `20 / 40 = 0.5 attempts/s`.
- Failure-event rate for failed attempts = `2 / 40 = 0.05 failed attempts/s`.

If three additional jobs started but were not yet terminated, they do not belong in the denominator of the completion-outcome ratio. If there are no completed attempts, return an explicit missing value or label the ratio undefined; do not silently declare 100% success or 0% failure. A high rejection ratio among rows is not necessarily a high job-failure ratio. For a completed preview with 7 valid and 3 rejected rows, the row-rejection ratio is `3 / 10 = 30%`, while the one execution attempt succeeded under the permitted-rejection policy. These metrics can coexist without contradiction.

For cumulative process counters, compare observations from the same counter identity over a known interval, accounting for resets and missing samples. For example, 110 completed attempts at time 10 seconds and 130 at time 30 seconds yields `(130 - 110) / (30 - 10) = 1 attempt/s`. If the second reading is 5 after restart, naive subtraction gives a negative rate that does not represent completed work. You need reset-aware aggregation, or disjoint per-run observations with a defined collection policy. Our one-shot CLI produces independent snapshots (counters reset per attempt); subtracting the totals of successive invocations is meaningless. Counting terminal events over a window can approximate an outcome rate only when collection completeness, deduplication, timestamps and scope are known. A local terminal snapshot is not a durable time series.

Use seconds consistently for duration; choose a base unit for each metric and make it apparent in the name. Bytes, records, attempts and seconds are not interchangeable. Converting `0.125 s` to `125 ms` is legitimate; labeling a millisecond value as seconds creates a 1,000-fold error. Keep units stable across releases. Avoid the ambiguous name `rate` without explaining its numerator, denominator and units.

### 7.6 Label cardinality and cost

Cardinality is the number of distinct possible or observed values in a dimension. In a metric registry, a series identity commonly includes its name and the set of labels. If you define `requests_total` with labels `operation` (4 permitted values), `outcome` (3) and `environment` (2), at most `4 × 3 × 2 = 24` combinations are possible under those domains (assuming every combination is valid and observed). With 10 instances as another distinct dimension, the upper bound becomes 240. Label combinations not actually observed may not create a series; the multiplication is an upper bound, not an actual storage measurement.

Adding a unique `run_id` as a label can create a different series for every run. If there are 10,000 observed distinct runs in the window and each produces one terminal series, there may already be 10,000 distinct series for that metric before considering other metric families. A classic histogram with several cumulative buckets plus count and sum can add multiple series per label combination. A high-cardinality dimension can create indexing pressure, expensive queries, more memory and retention costs. Sampling does not make an unbounded dimension a well-designed label policy.

| Keep as bounded metric dimension when justified | Prefer controlled logs or omit |
|---|---|
| Approved operation type: preview, validate, transform | Run UUID, request ID, job ID when unbounded |
| Outcome: success, invalid_input, operational_failure | Full exception message, arbitrary error strings |
| Fixed environment: test, staging, production | Full paths, URL query strings, customer IDs |
| Approved model family alias from a finite allowlist | Prompt content, completion text, unbounded tool names |

Even a bounded field must have an operational purpose and a permitted information classification. Avoid labels that expose private data. Hashing an email does not remove its cardinality and may not remove its identifiability. Do not add an ID label just to make an investigation easier; use logs with permitted correlation fields and later use trace links or exemplars under a reviewed policy. For the main lab, there are no metric labels at all: all seven observations belong to the same fixed local workload, and identities exist only on the surrounding event envelope.

## 8. Guided lab — correlated and instrumented batch preview

### 8.1 Problem and acceptance contract

Build a read-only synthetic quantity preview that emits machine-readable events and numerical measurements, with one correlation identifier per run. Keep the prior File 02 preview's business and status rules so the telemetry extension does not silently change the meaning of success. This is a fresh learning implementation, not a patch to the earlier lesson or a production deployment.

**Functional requirements:** Read a bounded JSON list from a fixed private local file; count accepted/rejected quantities and sum valid quantities; emit correlated lifecycle events to stderr; report one successful result to stdout only after classification; finish with the correct status; update attempt and row measurements; record one duration observation on every handled terminal path. Do not perform real writes to business files, retry operations, access a network or load real credentials. The caller owns the local fixture. The program never modifies it.

| Interface | Contract |
|---|---|
| File selection | `records.json` in the current private stable directory. Reject a missing/non-regular input as unavailable. The check does not defeat concurrent path replacement; only a trusted private directory is supported. |
| Input bounds | Read at most 8,193 bytes; reject more than 8,192 bytes. Decode UTF-8, parse JSON, require a list with at most 100 elements. Empty list valid. |
| Row policy | A dictionary with `quantity` of exact type `int` in `[0,100]` is accepted; other rows rejected. Extra fields are ignored and never logged. Booleans and floats are not valid integers under this contract. |
| JSON parser policy | Default Python decoding (including last repeated key winning and acceptance of nonstandard numeric constants); invalid quantities still rejected. Not a strict interoperable schema or a comprehensive resource-exhaustion defense. |
| Output | Exactly one JSON object on stdout on ordinary success: `accepted`, `rejected`, `total_quantity` (integers). No result on failure before publication. If publication itself fails, some bytes may already have escaped; caller must discard output on failure. |
| Status | 0 completed (including permitted rejects); 2 invalid input or unsupported CLI arguments; 1 input unavailable, internal failure or output failure. This is a local application convention, not universal. |
| Identity | `job_id = demo-job-001` for this synthetic workload; generate a fresh UUIDv4 run ID per invocation of the supported CLI. All events within that run share the ID. |
| Logging | Dedicated INFO logger, one JSON object per stderr line, at most 3 lifecycle events on handled execution paths. No raw data, raw exceptions, input filename or environment dump. Invalid invocation rejected before run telemetry with fixed usage text. |
| Metrics | One in-memory metrics instance per attempt. All terminal snapshots have gauge 0, exactly one terminal outcome and one duration sample. Row counters record classification decisions, even on failed attempts. |
| Timing | Integer nanoseconds internally; seconds in histogram export. Clock injected for deterministic tests. Includes business result write and flush; excludes terminal log emission. |
| Operational limits | No concurrent workers, no durable telemetry, no network collector, no audit guarantee, no real retries or shutdown handling. Logging is best effort. |

Example input (save as `records.json`):

```json
[
  {"quantity": 0},
  {"quantity": 7},
  {"quantity": true, "note": "SYNTHETIC_SECRET_DO_NOT_EMIT"}
]
```

Predict output without reading code: `{"accepted": 2, "rejected": 1, "total_quantity": 7}` and exit 0. The zero quantity is valid; the Boolean is invalid even though `bool` subclasses `int`. There is no per-row log and the note is deliberately ignored. For invalid JSON, predict exit 2, no stdout, a start event followed by a terminal failure, counters for one failed attempt and zero classified rows. For a missing file, predict exit 1 with `input_unavailable` instead. If result publication fails after classification, row counters still reflect actual decisions but the job is counted as failed. This distinction matters for future recovery work.

### 8.2 Define the event catalog and measurement invariants before coding

| Event | Severity | Permitted event-specific fields | Operator interpretation |
|---|---|---|---|
| `batch_started` | INFO | `active_jobs=1` | Run boundary entered; no result yet. |
| `batch_classified` | INFO | `accepted`, `rejected` | All rows classified under preview policy; publication may still fail. |
| `batch_complete` | INFO | `status=0`, `metrics` | Result write/flush returned successfully; terminal snapshot. |
| `batch_failed` | ERROR | `status=1 or 2`, `reason`, `metrics` | Handled failure; discard any result bytes. |

All events also carry the common envelope: `schema_version`, `timestamp`, `level`, `logger`, `event`, `run_id`, `job_id`. The reason vocabulary is fixed: `input_invalid`, `input_unavailable`, `output_failed`, `internal_error`. No raw exception text. Startup misuse of the CLI is outside this measurement boundary: fixed usage text and status 2, without attempting input or allocating run metrics. This means a consumer expecting JSON Lines for arbitrary invocations must first handle pre-run usage diagnostics. A real service should document or unify bootstrap telemetry deliberately.

| Metric name | Type | Observation point / interpretation |
|---|---|---|
| `jobs_started_total` | counter (attempts) | Enter run exactly once. |
| `jobs_succeeded_total` | counter (attempts) | Only after output write and flush return successfully. |
| `jobs_failed_total` | counter (attempts) | At ordinary handled terminal failure. Includes invalid input; does not count each rejected row. |
| `active_jobs` | gauge (attempts) | 1 while the run is active, 0 when finished. |
| `accepted_rows_total` | counter (rows) | Classification returns True for a row. Not a commit count. |
| `rejected_rows_total` | counter (rows) | Classification returns False for a row. |
| `job_duration_seconds` | histogram object | One sample per handled terminated attempt (success or failure). Fixed disjoint bucket bounds, count, sum in seconds. |

Invariants:

1. During a normal lifecycle, `started = succeeded + failed + active`; all values are nonnegative; no run is finished twice.
2. On ordinary success, `accepted + rejected == len(rows)`, `0 <= total_quantity <= accepted * 100` and stdout counts agree with the terminal metric snapshot. Hand-compute exact totals as a stronger oracle.
3. On a handled mid-processing failure, classified rows can be fewer than input rows. On an invalid/missing input before classification, both row counters are zero. Terminal job outcome cannot be inferred from row counts alone.
4. `sum(disjoint_bucket_counts) == histogram.count == succeeded + failed` for all completed lab snapshots. `sum_seconds` is nonnegative. A duration on an exact upper boundary goes into that bucket.
5. Every lifecycle event for a single attempt carries the same ID and schema version; different CLI runs have fresh generated IDs; no metric contains identity labels.
6. A synthetic secret can appear in the input or controlled exception but not in emitted business output or diagnostics. The program must not mutate the source fixture.

A forced process kill, unhandled interruption or severe runtime failure can prevent terminal telemetry; invariants apply to the stated ordinary/handled paths. Do not repair missing events by inventing a successful terminal count. The lesson on graceful shutdown later develops a more comprehensive model.

### 8.3 Architecture and setup

```text
CLI entry boundary (no arguments, fixed input file)
         |
         +--> RunContext (generated UUID + fixed synthetic job identity)
         +--> RunMetrics (fresh instance; one attempt)
         +--> dedicated logger + JSON formatter -> stderr
         |
         v
run_preview: start clock, start metrics, emit start
         |
         v
bounded read -> decode -> validate shape/count -> classify rows
         |                         |                   |
         |                         |                   +--> increment row counts
         |                         |                   +--> emit classified event
         |                         v
         |                    reject input (2)
         v
result write/flush (stdout) ------ failure (1)
         |
         v
finish duration, set gauge 0, increment one outcome
         |
         +--> terminal event with metrics (stderr)
         +--> return status to caller
```

Separate business decisions (`valid_quantity`) from local I/O (`read_rows`), observation state (`RunMetrics`, `DurationHistogram`), event construction (`emit_event`), encoding (`JsonEventFormatter`) and process control (`main`). Dependencies such as the clock, validator, output stream and logger can be injected in tests. The `run_preview` function orchestrates these components without needing a global metrics registry. Its injected collaborators are trusted internal code, not arbitrary user-controlled plugins. An untrusted row never becomes a field value or format string. The code is intentionally small and synchronous so you can review every boundary.

Create these learner-owned files (not extra files in the curriculum tree):

```text
observability-lab/
├── observed_preview.py
├── context_demo.py
├── records.json
└── tests/
    └── test_observed_preview.py
```

In a new private directory create an isolated environment using the approved Python 3.13 interpreter, for example `python -m venv .venv`. Activate it using your platform's standard command, or call its interpreter directly: `.venv/bin/python` on POSIX, `.venv\Scripts\python.exe` on Windows. All commands below assume the intended environment is active. Record `python --version` and `python -m pip --version`. The application itself uses only the standard library. For tests, use a reviewed pytest distribution from your approved package source (the example baseline is pytest 9.0.2). If it is not already available, install that approved version in the isolated environment using `python -m pip install pytest==9.0.2` only after reviewing provenance and dependencies. Record `python -m pytest --version`; an installation version pin alone is not a full dependency lock or security verification. Follow Module 08/17 practices for dependency approval. No network is needed for the application or tests after setup.

### 8.4 Complete implementation — `observed_preview.py`

Read each class and function separately, then type or copy the complete program. Predict the event fields and counters before executing it. Do not add prints of input rows for debugging; inspect synthetic values in a private test instead.

```python
# file: observed_preview.py
from collections.abc import Callable
from dataclasses import dataclass, field
from datetime import datetime, timezone
import json
import logging
from pathlib import Path
import stat
import sys
from time import perf_counter_ns
from typing import TextIO
from uuid import UUID, uuid4

MAX_BYTES = 8192
MAX_ROWS = 100
NS_PER_S = 1_000_000_000
BOUNDS_NS = (100_000_000, 500_000_000, NS_PER_S)


class InvalidInput(Exception):
    pass


class InputUnavailable(Exception):
    pass


@dataclass(frozen=True)
class RunContext:
    run_id: UUID = field(default_factory=uuid4)
    job_id: str = field(default="demo-job-001", init=False)


@dataclass
class DurationHistogram:
    # Disjoint buckets, NOT the Prometheus wire format.
    counts: list[int] = field(default_factory=lambda: [0, 0, 0, 0])
    count: int = 0
    total_ns: int = 0

    def observe(self, elapsed_ns: int) -> None:
        if type(elapsed_ns) is not int or elapsed_ns < 0:
            raise ValueError("duration must be nonnegative integer nanoseconds")
        index = next((i for i, bound in enumerate(BOUNDS_NS)
                      if elapsed_ns <= bound), len(BOUNDS_NS))
        self.counts[index] += 1
        self.count += 1
        self.total_ns += elapsed_ns

    def snapshot(self) -> dict:
        return {
            "upper_bounds_seconds": [n / NS_PER_S for n in BOUNDS_NS] + [None],
            "disjoint_bucket_counts": self.counts.copy(),
            "count": self.count,
            "sum_seconds": self.total_ns / NS_PER_S,
        }


@dataclass
class RunMetrics:
    # One synchronous attempt; not shared between threads or processes.
    jobs_started_total: int = 0
    jobs_succeeded_total: int = 0
    jobs_failed_total: int = 0
    active_jobs: int = 0
    accepted_rows_total: int = 0
    rejected_rows_total: int = 0
    duration: DurationHistogram = field(default_factory=DurationHistogram)

    def start(self) -> None:
        if self.jobs_started_total != 0:
            raise RuntimeError("one attempt per metrics instance")
        self.jobs_started_total = 1
        self.active_jobs = 1

    def record_row(self, accepted: bool) -> None:
        if self.active_jobs != 1 or type(accepted) is not bool:
            raise RuntimeError("invalid row observation")
        if accepted:
            self.accepted_rows_total += 1
        else:
            self.rejected_rows_total += 1

    def finish(self, status: int, elapsed_ns: int) -> None:
        if self.active_jobs != 1 or type(status) is not int or status not in (0, 1, 2):
            raise RuntimeError("invalid terminal observation")
        self.duration.observe(elapsed_ns)
        self.active_jobs = 0
        if status == 0:
            self.jobs_succeeded_total += 1
        else:
            self.jobs_failed_total += 1

    def snapshot(self) -> dict:
        return {
            "jobs_started_total": self.jobs_started_total,
            "jobs_succeeded_total": self.jobs_succeeded_total,
            "jobs_failed_total": self.jobs_failed_total,
            "active_jobs": self.active_jobs,
            "accepted_rows_total": self.accepted_rows_total,
            "rejected_rows_total": self.rejected_rows_total,
            "job_duration_seconds": self.duration.snapshot(),
        }


# Fixed event names, severity and reason vocabulary. The event builder below
# receives only internal, validated observations, never request data.
EVENT_LEVELS = {
    "batch_started": logging.INFO,
    "batch_classified": logging.INFO,
    "batch_complete": logging.INFO,
    "batch_failed": logging.ERROR,
}
FAILURE_STATUS = {"input_invalid": 2, "input_unavailable": 1,
                  "output_failed": 1, "internal_error": 1}


def emit_event(logger: logging.Logger, ctx: RunContext, event: str,
               metrics: RunMetrics, *, status: int | None = None,
               reason: str | None = None) -> None:
    if event not in EVENT_LEVELS:
        raise ValueError("unknown event")
    if event == "batch_failed":
        if (type(status) is not int or reason not in FAILURE_STATUS
                or FAILURE_STATUS[reason] != status):
            raise ValueError("invalid failure event")
    elif event == "batch_complete":
        if type(status) is not int or status != 0 or reason is not None:
            raise ValueError("invalid success event")
    elif status is not None or reason is not None:
        raise ValueError("invalid nonterminal event")
    payload = {
        "schema_version": 1,
        "event": event,
        "run_id": str(ctx.run_id),
        "job_id": ctx.job_id,
    }
    if event == "batch_started":
        payload["active_jobs"] = metrics.active_jobs
    elif event == "batch_classified":
        payload["accepted"] = metrics.accepted_rows_total
        payload["rejected"] = metrics.rejected_rows_total
    else:
        payload["status"] = status
        payload["metrics"] = metrics.snapshot()
        if reason is not None:
            payload["reason"] = reason
    logger.log(EVENT_LEVELS[event], event, extra={"obs": payload})


class JsonEventFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        # This formatter is for this application's trusted event builder only.
        # No generic serialization of record.__dict__, message or exc_info.
        envelope = {
            "timestamp": datetime.fromtimestamp(record.created, timezone.utc)
            .isoformat(timespec="milliseconds"),
            "level": record.levelname,
            "logger": record.name,
            **record.obs,
        }
        return json.dumps(envelope, ensure_ascii=True, allow_nan=False,
                          separators=(",", ":"))


class BestEffortHandler(logging.StreamHandler):
    def handleError(self, record: logging.LogRecord) -> None:
        # A failed sink must not recursively log or dump exception contents.
        # Local diagnostic only; not a durable drop counter.
        self.dropped += 1

    def __init__(self, stream: TextIO) -> None:
        super().__init__(stream)
        self.dropped = 0
        self.setFormatter(JsonEventFormatter())


def make_logger(stream: TextIO) -> tuple[logging.Logger, BestEffortHandler]:
    # A standalone logger avoids mutating the host/root logger in this lab.
    # Ordinary packages normally use getLogger(__name__) and entry-point setup.
    logger = logging.Logger("preview.telemetry", logging.INFO)
    logger.propagate = False
    handler = BestEffortHandler(stream)
    logger.addHandler(handler)
    return logger, handler


def read_rows(path: Path) -> list:
    # Private stable directory only; no hostile concurrent path replacement.
    try:
        if not stat.S_ISREG(path.lstat().st_mode):
            raise InputUnavailable("regular local input required")
        with path.open("rb") as source:
            raw = source.read(MAX_BYTES + 1)
    except OSError:
        raise InputUnavailable("local input unavailable") from None
    if len(raw) > MAX_BYTES:
        raise InvalidInput("input limit exceeded")
    try:
        rows = json.loads(raw.decode("utf-8"))
    except (UnicodeError, ValueError, RecursionError):
        raise InvalidInput("invalid JSON input") from None
    if not isinstance(rows, list) or len(rows) > MAX_ROWS:
        raise InvalidInput("invalid batch shape or count")
    return rows


def valid_quantity(row: object) -> bool:
    if not isinstance(row, dict):
        return False
    quantity = row.get("quantity")
    return type(quantity) is int and 0 <= quantity <= 100


def classify(rows: list, metrics: RunMetrics,
             validator: Callable[[object], bool]) -> dict:
    total = 0
    for row in rows:
        accepted = validator(row)
        # The validator is an internal dependency, not a user-supplied plugin.
        metrics.record_row(accepted)
        if accepted:
            total += row["quantity"]
    return {"accepted": metrics.accepted_rows_total,
            "rejected": metrics.rejected_rows_total,
            "total_quantity": total}


def run_preview(path: Path, output: TextIO, logger: logging.Logger, *,
                ctx: RunContext, clock: Callable[[], int] = perf_counter_ns,
                validator: Callable[[object], bool] = valid_quantity) -> int:
    metrics = RunMetrics()
    started_ns = clock()
    metrics.start()
    emit_event(logger, ctx, "batch_started", metrics)
    status, reason = 0, None
    try:
        rows = read_rows(path)
        result = classify(rows, metrics, validator)
        emit_event(logger, ctx, "batch_classified", metrics)
        try:
            line = json.dumps(result, allow_nan=False) + "\n"
            if output.write(line) != len(line):
                raise OSError("incomplete output write")
            output.flush()
        except OSError:
            status, reason = 1, "output_failed"
    except InvalidInput:
        status, reason = 2, "input_invalid"
    except InputUnavailable:
        status, reason = 1, "input_unavailable"
    except Exception:
        # Application boundary: preserve failure; never print raw exception.
        status, reason = 1, "internal_error"
    metrics.finish(status, clock() - started_ns)
    if status == 0:
        emit_event(logger, ctx, "batch_complete", metrics, status=0)
    else:
        emit_event(logger, ctx, "batch_failed", metrics,
                   status=status, reason=reason)
    return status


def main() -> int:
    # Fixed input name and INFO threshold; full config loader belongs to SC01.
    if len(sys.argv) != 1:
        print("usage: python observed_preview.py", file=sys.stderr)
        return 2
    logger, handler = make_logger(sys.stderr)
    try:
        return run_preview(Path("records.json"), sys.stdout, logger,
                           ctx=RunContext())
    finally:
        logger.removeHandler(handler)
        handler.close()


if __name__ == "__main__":
    raise SystemExit(main())
```

### 8.5 Execution walkthrough and implementation choices

**Imports and constants.** `Path` makes the local file interface explicit; `stat` checks the input's file type; `json` decodes and encodes structured data; `logging` routes diagnostic records; `perf_counter_ns` supplies elapsed timing; `datetime` formats UTC wall time; `UUID` and `uuid4` supply an opaque run identifier. `Callable` and `TextIO` express dependency contracts; annotations alone do not validate inputs. The bounded read, maximum row count and fixed histogram boundaries are explicit design policy for this exercise, not universal defaults.

**Run context.** `@dataclass(frozen=True)` prevents ordinary reassignment of fields after construction. `field(default_factory=uuid4)` calls the UUID factory for each new context; it is not equivalent to `run_id: UUID = uuid4()` which would evaluate the factory during class definition and reuse its resulting default. `job_id` has `init=False`, so the caller cannot supply an arbitrary job ID via the constructor. The UUID and string fields are immutable; the same context instance is passed to every event in a run. The implementation assumes context is created by trusted code. A general API accepting external IDs would need explicit runtime validation and privacy rules.

**Histogram.** `counts` uses a factory to create a separate list per instance. Each valid elapsed duration is compared against the ordered upper bounds; `next(..., len(BOUNDS_NS))` selects the first matching index or the overflow index. Increment exactly one bucket, total count and total nanoseconds. On invalid durations, raise before any mutation. Snapshot conversion uses integer division with `/` to produce seconds as a float, and copies the mutable bucket list so future observations do not retroactively change an already returned snapshot. A finite, nonnegative real elapsed interval is assumed; the clock is a trusted monotonic dependency. The example is not intended to support arbitrary enormous integers, indefinitely growing counters or malicious callers mutating the object directly.

**Metric lifecycle.** `start` sets one start and active=1. `record_row` checks that the run is active and the validator returned a Boolean (not an arbitrary truthy value). It increments either accepted or rejected. `finish` records the duration then sets active=0 and one terminal outcome. A second `start` or `finish` is a programming error. `snapshot()` constructs a new dictionary from known numerical values, not from arbitrary object attributes. The dataclass is mutable by design; callers must use its internal methods, and the instance is not shared between threads. A reusable production metrics implementation would provide stronger encapsulation and concurrency-safe semantics. In this exercise the app controls every mutation.

**Event builder and formatter.** `EVENT_LEVELS` fixes valid events and severity. `FAILURE_STATUS` fixes the allowed failure vocabulary and maps each reason to its required status. The builder checks event category and permitted status/reason combinations, then builds a schema-specific payload. `logger.log(..., extra={"obs": payload})` creates a LogRecord carrying that dictionary. The formatter uses record creation time and selected fields, and expands the internally constructed payload to the JSON envelope. It never formats an exception, arbitrary message or full record dictionary. This formatter trusts the private event builder and logger configuration; it is not a general sanitizer for arbitrary loggers or untrusted `extra` mappings. A different caller could violate the contract; do not attach this formatter to a root logger that receives arbitrary records. The tests check exact keys at the actual destination and a representative raw record before formatting.

**Log delivery.** `make_logger` constructs a standalone `logging.Logger` for the lab rather than replacing the root logger or pytest's handlers. The handler sends text to the supplied stream. Python's StreamHandler appends a newline and flushes; ordinary formatting/write/flush exceptions are handled by its error path. The overridden `handleError` counts handled delivery errors locally without dumping the raw exception or attempting another log. It cannot promise all errors are caught, nor recover lost or partially written records. `dropped` is a diagnostic count of handled handler errors, not proof of how many records actually reached a consumer. The handler is detached and closed by its owner without closing the supplied standard stream. This is best-effort operational logging, not an audit transaction. A slow or blocking sink can still delay the application; no asynchronous queue or deadline is implemented. For conventional library code prefer `getLogger(__name__)` and configure routing at the entry point, as taught previously.

**Input and classification.** The loader checks that the fixed local input is regular (rejecting symbolic links under normal stable-directory conditions), reads at most the cap plus one byte inside a `with` block, then releases the handle before classification. A local filesystem error becomes `InputUnavailable`; syntax, decoding, parse recursion or top-level shape/count errors become `InvalidInput`. The fixed error text is safe; the exception contents are not forwarded to telemetry. The pre-check and later open are separate operations, so hostile concurrent path replacement remains a risk; no claim of TOCTOU safety is made. Python's default JSON decoder can accept duplicate keys or nonstandard numbers. The quantity rule still rejects non-integer values, and exact `int` excludes Boolean. Extra fields are not validated, used or emitted. This is bounded local preview logic, not general untrusted-data ingestion.

**Orchestration and result publication.** `run_preview` constructs metrics and records the starting clock reading. After the start event it reads and classifies rows, and reports aggregate counts. Writing and flushing stdout belong inside the measured operation. A short write or raised `OSError` results in status 1 and reason `output_failed`; a successful classification alone is not success. The caller must discard any partial output on a nonzero status. Unexpected ordinary `Exception` from the processing boundary maps to a fixed failure reason; no raw exception or traceback is emitted. In a real application, preserve authorized diagnostic evidence via a reviewed protected channel where required, rather than silently treating all defects alike. Do not catch `BaseException` to suppress termination. The clock and telemetry configuration are trusted and failures outside the protected processing block or process termination may prevent a terminal event. At the terminal boundary the function records elapsed duration and outcome, emits one terminal event and returns the status. The CLI main guard propagates it using `raise SystemExit(main())`. There is no business output file to recover or delete.

For the synthetic input in §8.1 and a deterministic fake elapsed duration of 125 ms, trace the execution:

| Step | `started` | `accepted` | `rejected` | `active` | `success` | `failure` | Output / event |
|---|---:|---:|---:|---:|---:|---:|---|
| Initial metrics | 0 | 0 | 0 | 0 | 0 | 0 | None |
| Enter run | 1 | 0 | 0 | 1 | 0 | 0 | `batch_started` |
| Classify quantity 0 | 1 | 1 | 0 | 1 | 0 | 0 | No per-row log |
| Classify quantity 7 | 1 | 2 | 0 | 1 | 0 | 0 | No per-row log |
| Reject Boolean | 1 | 2 | 1 | 1 | 0 | 0 | No per-row log |
| End classification | 1 | 2 | 1 | 1 | 0 | 0 | `batch_classified` |
| Write and flush | 1 | 2 | 1 | 1 | 0 | 0 | `{"accepted":2,"rejected":1,"total_quantity":7}` |
| Finish | 1 | 2 | 1 | 0 | 1 | 0 | `batch_complete`, bucket counts `[0,1,0,0]`, sum 0.125 s |

The terminal snapshot preserves earlier row decisions but represents outcome at the end of the observed interval. Compare this trace to a failure after the first row: only one accepted row is recorded, no classification-complete event is emitted, active drops to zero and failure increments. The evidence should enable the operator to distinguish the stages.

### 8.6 Execute and inspect the application

Run in the new practice directory with the synthetic fixture. For POSIX shells:

```bash
python observed_preview.py > result.json 2> events.jsonl
status=$?
printf 'exit=%s\n' "$status"
cat result.json
cat events.jsonl
```

For PowerShell:

```powershell
python observed_preview.py > result.json 2> events.jsonl
$status = $LASTEXITCODE
$status
Get-Content result.json
Get-Content events.jsonl
```

The examples assume ordinary native-process redirection and your shell's text encoding; if PowerShell re-encodes output or wraps stderr differently, use the Python subprocess tests in §9 for byte/JSON semantics and record the shell version. The shell creates or truncates the redirected result/log files, not the Python program. Use disposable files only. Never confuse a zero-length redirected output on failure with an absent output file. Store exit status immediately because later commands can change it.

Expected stdout content (JSON whitespace is not significant):

```json
{"accepted": 2, "rejected": 1, "total_quantity": 7}
```

Example of the expected event shape, with illustrative timestamp and run ID (not measured values):

```json
{"timestamp":"2026-01-01T12:00:00.000+00:00","level":"INFO","logger":"preview.telemetry","schema_version":1,"event":"batch_started","run_id":"12345678-1234-4234-9234-123456789abc","job_id":"demo-job-001","active_jobs":1}
{"timestamp":"2026-01-01T12:00:00.100+00:00","level":"INFO","logger":"preview.telemetry","schema_version":1,"event":"batch_classified","run_id":"12345678-1234-4234-9234-123456789abc","job_id":"demo-job-001","accepted":2,"rejected":1}
{"timestamp":"2026-01-01T12:00:00.125+00:00","level":"INFO","logger":"preview.telemetry","schema_version":1,"event":"batch_complete","run_id":"12345678-1234-4234-9234-123456789abc","job_id":"demo-job-001","status":0,"metrics":{"jobs_started_total":1,"jobs_succeeded_total":1,"jobs_failed_total":0,"active_jobs":0,"accepted_rows_total":2,"rejected_rows_total":1,"job_duration_seconds":{"upper_bounds_seconds":[0.1,0.5,1.0,null],"disjoint_bucket_counts":[0,1,0,0],"count":1,"sum_seconds":0.125}}}
```

This block is JSON Lines, not a JSON array. Your real UUID, timestamp and durations should differ. In a real run, duration may be in a different bucket. A terminal event includes a snapshot; if you aggregate multiple runs, deduplicate by run identity outside the metrics labels, and account for missing events and incomplete runs. Do not assert equality of timestamp differences and monotonic duration.

Repeat the program twice. Confirm the job ID is the same and run ID changes. Replace the synthetic `records.json` contents with `[` (a deliberately malformed small fixture); rerun and verify exit 2, no business result, start and failure events with a matching run ID, reason `input_invalid`, and one failure duration. Rename the disposable fixture so the expected filename is absent; verify status 1 and `input_unavailable`. Restore the original fixture afterward. No destructive action on other directories or systems is required. Record the actual evidence rather than copying the illustrative output. If you want to preserve both runs, use different filenames for their stdout/stderr captures so shell redirection does not overwrite your evidence.

## 9. Automated verification — reconcile observations with independently computed results

### 9.1 Choose the right oracle

Do not test only that an event was logged or that metrics are present. Tests must catch incorrect arithmetic, status, correlation, data leakage and output routing. For example, a test that checks `accepted == metrics["accepted_rows_total"]` can pass when both values are wrong. Compute the expected count and sum independently from a tiny fixture, then compare each interface with it. Similarly, do not use the implementation's bucket selection function to calculate the expected bucket in tests: use hand-computed cases at each threshold.

| Risk | Test level / oracle |
|---|---|
| `True` treated as quantity 1 | Parametrized pure validator test with explicit values. |
| Boundary bucket off by one | Unit tests at `bound`, `bound+1 ns` and zero; compare entire bucket list. |
| Count reset or double finish | Lifecycle test, exception contract and unchanged snapshot. |
| Wrong attempt outcome | Local integration with a real temporary JSON file, independent expected counters and status. |
| Wrong correlation or schema | Parse actual emitted JSON Lines; exact field sets, canonical ID, severity, UTC offset. |
| Data leakage | Synthetic sentinel in row and in injected failure; absence in tested outputs; inspect raw record separately. |
| Result delivery failure | Inject a local stream with a write, short-write or flush failure; verify terminal failure even after classification. |
| Log sink failure | Inject local failing handler stream; verify business result and local handler-error count. |
| False success at CLI boundary | Execute real child Python in temporary working directory, check actual `returncode`, stdout and stderr. |
| Time-based flakiness | Inject two deterministic monotonic readings; do not assert exact real elapsed times. |
| High-cardinality identity dimensions | Verify identity is in event envelope but not metric object; two actual CLI invocations. |

Keep real integration tests for the JSON formatter and stream; `caplog` observes LogRecords routed to pytest, not necessarily exactly what your production destination emits. The lab's standalone logger does not propagate to the root, so use a separate named logger for record-capture verification and a supplied stream to inspect the actual formatter. Avoid replacing the root logger or mocking the function under test. No internet, sleeps, random input dependence, external service or filesystem outside the private test directory is required. `tmp_path` supplies isolated directories and the subprocess timeout bounds test waiting for the small child. It is not a production operation deadline.

### 9.2 Complete test implementation — `tests/test_observed_preview.py`

```python
# file: tests/test_observed_preview.py
from datetime import datetime, timedelta
import io
import json
import logging
from pathlib import Path
import subprocess
import sys
from uuid import UUID

import pytest

from observed_preview import (
    DurationHistogram, InputUnavailable, InvalidInput, RunContext, RunMetrics,
    emit_event, make_logger, read_rows, run_preview, valid_quantity,
)

SCRIPT = Path(__file__).resolve().parents[1] / "observed_preview.py"
SENTINEL = "SYNTHETIC_SECRET_DO_NOT_EMIT"
FIXED_ID = UUID("12345678-1234-4234-9234-123456789abc")


def decode_events(stream):
    return [json.loads(line) for line in stream.getvalue().splitlines()]


def write_rows(tmp_path, rows):
    path = tmp_path / "records.json"
    path.write_text(json.dumps(rows), encoding="utf-8")
    return path


def invoke(path, *, output=None, validator=valid_quantity, elapsed_ns=125_000_000):
    out = io.StringIO() if output is None else output
    logs = io.StringIO()
    logger, handler = make_logger(logs)
    clock = iter([10_000_000_000, 10_000_000_000 + elapsed_ns])
    try:
        code = run_preview(path, out, logger, ctx=RunContext(FIXED_ID),
                           clock=lambda: next(clock), validator=validator)
    finally:
        logger.removeHandler(handler)
        handler.close()
    return code, out, logs, decode_events(logs)


@pytest.mark.parametrize("row,expected", [
    ({"quantity": 0}, True), ({"quantity": 100}, True),
    ({"quantity": 1}, True), ({"quantity": -1}, False),
    ({"quantity": 101}, False), ({"quantity": True}, False),
    ({"quantity": False}, False), ({"quantity": 1.0}, False),
    ({"quantity": "1"}, False), ({"quantity": None}, False),
    ({}, False), ([], False), (None, False),
    ({"quantity": 2, "note": SENTINEL}, True),
])
def test_row_contract(row, expected):
    assert valid_quantity(row) is expected


@pytest.mark.parametrize("elapsed,buckets", [
    (0, [1, 0, 0, 0]), (100_000_000, [1, 0, 0, 0]),
    (100_000_001, [0, 1, 0, 0]), (500_000_000, [0, 1, 0, 0]),
    (500_000_001, [0, 0, 1, 0]), (1_000_000_000, [0, 0, 1, 0]),
    (1_000_000_001, [0, 0, 0, 1]),
])
def test_histogram_boundaries(elapsed, buckets):
    h = DurationHistogram()
    h.observe(elapsed)
    s = h.snapshot()
    assert s["disjoint_bucket_counts"] == buckets
    assert s["count"] == 1
    assert s["sum_seconds"] == elapsed / 1_000_000_000


@pytest.mark.parametrize("bad", [-1, True, 0.5, float("nan")])
def test_invalid_duration_no_mutation(bad):
    h = DurationHistogram()
    with pytest.raises(ValueError):
        h.observe(bad)
    assert h.snapshot() == {"upper_bounds_seconds": [0.1, 0.5, 1.0, None],
                            "disjoint_bucket_counts": [0, 0, 0, 0],
                            "count": 0, "sum_seconds": 0.0}


def test_histogram_aggregate_and_snapshot_isolation():
    h = DurationHistogram()
    for n in (50_000_000, 100_000_000, 200_000_000, 800_000_000, 2_000_000_000):
        h.observe(n)
    snapshot = h.snapshot()
    assert snapshot == {"upper_bounds_seconds": [0.1, 0.5, 1.0, None],
                        "disjoint_bucket_counts": [2, 1, 1, 1],
                        "count": 5, "sum_seconds": 3.15}
    snapshot["disjoint_bucket_counts"][0] = 99
    assert h.snapshot()["disjoint_bucket_counts"] == [2, 1, 1, 1]


def test_metrics_lifecycle():
    m = RunMetrics()
    assert m.snapshot()["active_jobs"] == 0
    with pytest.raises(RuntimeError):
        m.record_row(True)
    m.start()
    assert m.snapshot()["active_jobs"] == 1
    m.record_row(True)
    m.record_row(False)
    m.finish(1, 125_000_000)
    s = m.snapshot()
    assert (s["jobs_started_total"], s["jobs_succeeded_total"],
            s["jobs_failed_total"], s["active_jobs"]) == (1, 0, 1, 0)
    assert (s["accepted_rows_total"], s["rejected_rows_total"]) == (1, 1)
    with pytest.raises(RuntimeError):
        m.finish(0, 1)
    with pytest.raises(RuntimeError):
        m.start()
    assert m.snapshot() == s


def test_success_correlation_schema_and_reconciliation(tmp_path):
    path = write_rows(tmp_path, [{"quantity": 0}, {"quantity": 7},
                                 {"quantity": True, "secret": SENTINEL}])
    original = path.read_bytes()
    status, out, logs, events = invoke(path)
    assert status == 0
    assert json.loads(out.getvalue()) == {"accepted": 2, "rejected": 1,
                                         "total_quantity": 7}
    assert [e["event"] for e in events] == ["batch_started", "batch_classified", "batch_complete"]
    common = {"timestamp", "level", "logger", "schema_version", "event", "run_id", "job_id"}
    assert set(events[0]) == common | {"active_jobs"}
    assert set(events[1]) == common | {"accepted", "rejected"}
    assert set(events[2]) == common | {"status", "metrics"}
    for event in events:
        assert event["run_id"] == str(FIXED_ID)
        assert event["job_id"] == "demo-job-001"
        assert event["schema_version"] == 1
        assert event["level"] == "INFO"
        assert event["logger"] == "preview.telemetry"
        assert datetime.fromisoformat(event["timestamp"]).utcoffset() == timedelta(0)
    assert events[0]["active_jobs"] == 1
    assert events[1]["accepted"] == 2 and events[1]["rejected"] == 1
    assert events[-1]["status"] == 0
    assert events[-1]["metrics"] == {
        "jobs_started_total": 1, "jobs_succeeded_total": 1, "jobs_failed_total": 0,
        "active_jobs": 0, "accepted_rows_total": 2, "rejected_rows_total": 1,
        "job_duration_seconds": {"upper_bounds_seconds": [0.1, 0.5, 1.0, None],
                                 "disjoint_bucket_counts": [0, 1, 0, 0],
                                 "count": 1, "sum_seconds": 0.125},
    }
    assert SENTINEL not in logs.getvalue() + out.getvalue()
    assert path.read_bytes() == original
    assert set(tmp_path.iterdir()) == {path}


@pytest.mark.parametrize("rows,expected", [([], (0, 0, 0)),
    ([{"quantity": -1}] * 100, (0, 100, 0)),
    ([{"quantity": 100}] * 100, (100, 0, 10000)),
])
def test_completed_preview_boundaries(tmp_path, rows, expected):
    code, out, _, events = invoke(write_rows(tmp_path, rows))
    assert code == 0
    result = json.loads(out.getvalue())
    assert (result["accepted"], result["rejected"], result["total_quantity"]) == expected
    assert len(events) == 3
    m = events[-1]["metrics"]
    assert (m["accepted_rows_total"], m["rejected_rows_total"]) == expected[:2]


@pytest.mark.parametrize("raw", [b"[", b"{}", b"\xff", b" " * 8193,
                                    json.dumps([0] * 101).encode(),
                                    b'["' + SENTINEL.encode() + b'"'])
def test_invalid_input_failed_run(tmp_path, raw):
    path = tmp_path / "records.json"
    path.write_bytes(raw)
    code, out, logs, events = invoke(path)
    assert code == 2 and out.getvalue() == ""
    assert [e["event"] for e in events] == ["batch_started", "batch_failed"]
    end = events[-1]
    assert end["reason"] == "input_invalid" and end["level"] == "ERROR" and end["status"] == 2
    assert end["run_id"] == events[0]["run_id"]
    m = end["metrics"]
    assert (m["jobs_succeeded_total"], m["jobs_failed_total"], m["active_jobs"]) == (0, 1, 0)
    assert (m["accepted_rows_total"], m["rejected_rows_total"]) == (0, 0)
    assert m["job_duration_seconds"]["count"] == 1
    assert SENTINEL not in logs.getvalue()
    assert path.read_bytes() == raw


def test_byte_boundary(tmp_path):
    path = tmp_path / "records.json"
    path.write_bytes(b"[]" + b" " * 8190)
    assert read_rows(path) == []
    path.write_bytes(b"[]" + b" " * 8191)
    with pytest.raises(InvalidInput):
        read_rows(path)


@pytest.mark.parametrize("directory", [False, True])
def test_unavailable_input(tmp_path, directory):
    path = tmp_path / "records.json"
    if directory:
        path.mkdir()
    with pytest.raises(InputUnavailable):
        read_rows(path)
    code, out, _, events = invoke(path)
    assert code == 1 and out.getvalue() == ""
    assert events[-1]["reason"] == "input_unavailable"
    assert events[-1]["metrics"]["jobs_failed_total"] == 1


def test_partial_processing_failure(tmp_path):
    def broken_validator(row):
        if row["quantity"] == 2:
            raise RuntimeError(SENTINEL)
        return valid_quantity(row)
    code, out, logs, events = invoke(write_rows(tmp_path, [{"quantity": 1}, {"quantity": 2}]),
                                     validator=broken_validator)
    assert code == 1 and out.getvalue() == ""
    assert [e["event"] for e in events] == ["batch_started", "batch_failed"]
    assert events[-1]["reason"] == "internal_error"
    assert events[-1]["metrics"]["accepted_rows_total"] == 1
    assert events[-1]["metrics"]["jobs_failed_total"] == 1
    assert SENTINEL not in logs.getvalue()


@pytest.mark.parametrize("phase", ["write", "short", "flush"])
def test_result_delivery_failure(tmp_path, phase):
    class Broken(io.StringIO):
        def write(self, s):
            if phase == "write":
                raise OSError(SENTINEL)
            if phase == "short":
                return super().write(s[:3])
            return super().write(s)
        def flush(self):
            if phase == "flush":
                raise OSError(SENTINEL)
            return super().flush()
    code, _, logs, events = invoke(write_rows(tmp_path, [{"quantity": 3}]), output=Broken())
    assert code == 1 and events[-1]["reason"] == "output_failed"
    assert [e["event"] for e in events] == ["batch_started", "batch_classified", "batch_failed"]
    assert events[-1]["metrics"]["accepted_rows_total"] == 1
    assert events[-1]["metrics"]["jobs_succeeded_total"] == 0
    assert SENTINEL not in logs.getvalue()


def test_logging_sink_failure_does_not_change_business_result(tmp_path):
    class BrokenSink(io.StringIO):
        def write(self, s):
            raise OSError(SENTINEL)
    sink = BrokenSink()
    logger, handler = make_logger(sink)
    out = io.StringIO()
    try:
        code = run_preview(write_rows(tmp_path, []), out, logger, ctx=RunContext(FIXED_ID))
        assert code == 0 and handler.dropped == 3
        assert json.loads(out.getvalue())["accepted"] == 0
    finally:
        logger.removeHandler(handler)
        handler.close()


def test_raw_log_record_is_safe(caplog):
    logger = logging.getLogger("test.preview.capture")
    m = RunMetrics()
    m.start()
    with caplog.at_level(logging.INFO, logger=logger.name):
        emit_event(logger, RunContext(FIXED_ID), "batch_started", m)
    records = [r for r in caplog.records if r.name == logger.name]
    assert len(records) == 1 and records[0].levelno == logging.INFO
    assert records[0].obs == {"schema_version": 1, "event": "batch_started",
                              "run_id": str(FIXED_ID), "job_id": "demo-job-001", "active_jobs": 1}
    assert records[0].args == () and records[0].exc_info is None


@pytest.mark.parametrize("raw,status,reason", [
    ('[{"quantity":4},{"quantity":false}]', 0, None),
    ("[", 2, "input_invalid"), (None, 1, "input_unavailable"),
])
def test_real_cli(tmp_path, raw, status, reason):
    if raw is not None:
        (tmp_path / "records.json").write_text(raw, encoding="utf-8")
    p = subprocess.run([sys.executable, str(SCRIPT)], cwd=tmp_path,
                       capture_output=True, text=True, timeout=5, check=False)
    assert p.returncode == status
    events = [json.loads(line) for line in p.stderr.splitlines()]
    assert events[-1]["status"] == status
    assert len({e["run_id"] for e in events}) == 1
    assert UUID(events[0]["run_id"]).version == 4
    if status == 0:
        assert json.loads(p.stdout) == {"accepted": 1, "rejected": 1, "total_quantity": 4}
    else:
        assert p.stdout == "" and events[-1]["reason"] == reason


def test_repeat_cli_fresh_run_id_not_metric_label(tmp_path):
    write_rows(tmp_path, [])
    def run():
        p = subprocess.run([sys.executable, str(SCRIPT)], cwd=tmp_path,
                           capture_output=True, text=True, timeout=5, check=True)
        return json.loads(p.stderr.splitlines()[-1])
    one, two = run(), run()
    assert one["run_id"] != two["run_id"]
    assert one["job_id"] == two["job_id"]
    for event in (one, two):
        assert event["metrics"]["jobs_started_total"] == 1
        assert "run_id" not in json.dumps(event["metrics"])
        assert "job_id" not in json.dumps(event["metrics"])


def test_invalid_cli_argument_not_echoed(tmp_path):
    p = subprocess.run([sys.executable, str(SCRIPT), SENTINEL], cwd=tmp_path,
                       capture_output=True, text=True, timeout=5, check=False)
    assert p.returncode == 2 and p.stdout == ""
    assert p.stderr.strip() == "usage: python observed_preview.py"


def test_optimized_cli_still_validates(tmp_path):
    (tmp_path / "records.json").write_text("{}", encoding="utf-8")
    p = subprocess.run([sys.executable, "-O", str(SCRIPT)], cwd=tmp_path,
                       capture_output=True, text=True, timeout=5, check=False)
    assert p.returncode == 2 and p.stdout == ""
    assert json.loads(p.stderr.splitlines()[-1])["reason"] == "input_invalid"


@pytest.mark.parametrize("status", [True, -1, 3, 0.0])
def test_invalid_finish_preserves_active_state(status):
    m = RunMetrics()
    m.start()
    before = m.snapshot()
    with pytest.raises(RuntimeError):
        m.finish(status, 125_000_000)
    assert m.snapshot() == before


@pytest.mark.parametrize("event,status,reason", [
    ("unknown", None, None),
    ("batch_failed", 1, "input_invalid"),
    ("batch_failed", 2, "output_failed"),
    ("batch_failed", True, "internal_error"),
    ("batch_failed", 1, "unknown_reason"),
    ("batch_complete", 1, None),
    ("batch_complete", False, None),
    ("batch_started", 0, None),
])
def test_invalid_event_rejected_before_logging(event, status, reason):
    logs = io.StringIO()
    logger, handler = make_logger(logs)
    try:
        with pytest.raises(ValueError):
            emit_event(logger, RunContext(FIXED_ID), event, RunMetrics(),
                       status=status, reason=reason)
        assert logs.getvalue() == "" and handler.dropped == 0
    finally:
        logger.removeHandler(handler)
        handler.close()


def test_untrusted_control_characters_do_not_become_events(tmp_path):
    path = write_rows(tmp_path, [{"quantity": 0, "note": SENTINEL + "\r\nFAKE_EVENT"}])
    code, out, logs, events = invoke(path)
    assert code == 0 and len(events) == 3
    assert SENTINEL not in logs.getvalue() + out.getvalue()
    assert "FAKE_EVENT" not in logs.getvalue() + out.getvalue()
    assert json.loads(out.getvalue()) == {"accepted": 1, "rejected": 0, "total_quantity": 0}
```

### 9.3 Run, inspect and interpret the suite

From the practice directory:

```bash
python -m py_compile context_demo.py observed_preview.py tests/test_observed_preview.py
python -m pytest --collect-only -q
python -m pytest -q
```

The supplied suite is designed to collect 65 parameter-expanded tests on the example pytest baseline. The expected result is that all pass. Record your actual collection count, command output and exit status. A different environment can affect test collection or execution; do not report the expected count as observed evidence. Real UUID and time values vary; the deterministic fixture controls only the values required for exact assertions. Subprocess tests use real file reads and real stream handling in temporary directories. They check process status and parsed event values; the timeouts are there to protect the test runner, not to establish a speed claim.

Read the tests before running them. In `invoke`, the clock iterator yields exactly two readings. A later code change that reads a third value would fail the test, signalling a changed measurement boundary that needs deliberate review. `StringIO` gives a real in-memory text stream and makes the emitted JSON observable. For the fixture containing 0, 7 and True, expected sum is 7, and 2 rows accepted; these constants are derived from the business policy rather than from the production implementation. For the histogram boundary tests, explicit expected arrays verify that the first matching bucket includes its upper bound. Testing `0.5` or `nan` as invalid duration values demonstrates that the histogram boundary contract requires integer nanoseconds even when a number looks plausible.

For injected write/flush errors, the tests verify status and the terminal event. They do not claim that failed publication retracts bytes already written. The `BrokenSink` test verifies only the handled logging error path and preserved business result; it cannot prove log availability for a crashed or blocked collector. The raw record test confirms known payload fields on a named logger without changing global configuration. Its success complements rather than replaces destination-level tests. No test proves the absence of all possible secret disclosures. Data classification, control of the logger and the complete set of sinks remain engineering responsibilities.

### 9.4 Negative control — deliberately detect incorrect telemetry

Before claiming the tests can detect an error, run a targeted regression negative control in a disposable copy. First verify `test_histogram_boundaries` passes. Change only the comparison in `DurationHistogram.observe` from `elapsed_ns <= bound` to `elapsed_ns < bound`. Predict exactly which cases fail: observations at 0.1, 0.5 and 1.0 seconds should move to the next bucket. Execute `python -m pytest -q tests/test_observed_preview.py -k histogram_boundaries`; the exact-bound tests should fail for their bucket assertions while the other boundary cases should still pass. Do not weaken the expected arrays or remove tests. Restore the original comparison, rerun the targeted and full suite. Record before/after diff and real exit codes. A red test due to import failure would not establish detection of the intended defect.

An additional independent diagnostic: modify the terminal outcome increment (in a separate disposable copy) to increment success on a failed attempt. Predict the affected integration cases and write a targeted regression test using a missing file. Restore implementation, preserve tests and rerun. This deliberate failure exercise connects previous regression-first testing to operational instrumentation. It is not an automated mutation-testing framework or mutation score; those are owned by Module 20.

## 10. Operational troubleshooting, security and resource trade-offs

### 10.1 Investigate a symptom using evidence

| Symptom | Hypothesis and investigation | Correction and verification |
|---|---|---|
| Exit 1 but some rows were accepted | Classification occurred before a later failure; inspect the terminal reason and result status. | Preserve classification counters; correct the failing output or dependency, not the counters. |
| Exit 0 but terminal log missing | Sink delivery failure, level filtering, handler routing or consumer truncation. Compare actual stdout/exit with local sink test. | Check configuration and destination; do not infer failure from absence alone. |
| Duplicate event lines | Duplicate handlers, propagation, collector replay or actual repeated event construction. Group by run ID and compare producer output against consumer. | Remove unintended handler/collector duplication; do not blindly drop all repeated event names. |
| All run IDs identical | UUID created at import, constant reused or context never reset. | Generate at execution boundary; test two runs and multiple events within each. |
| Failure count rises but failure ratio stable | Increased volume, not necessarily degraded reliability. | Compare comparable time windows and denominators; investigate any policy change. |
| Duration seems negative or 1,000 times larger | Wrong clock or units; compare deterministic readings and unit conversion. | Use monotonic deltas and named units; add boundary and exact conversion tests. |
| Histogram count disagrees with bucket total | Double-increment, exclusive/inclusive comparison error or lost snapshot. | Check count conservation and exact upper-bound cases; reconcile only compatible schemas. |
| Counter appears to decrease across CLI invocations | New process/run-scoped metric instance, not necessarily a bug. | Aggregate independent attempts or use a reset-aware counter backend later. |
| Metrics consume unexpectedly large memory | Unbounded labels, retained raw observations, repeated identities or queues. | Restrict label vocabulary and bucket count; measure workload and enforce collection bounds. |
| Unparseable log line | Non-JSON bootstrap message, truncated write, other producer or format change. | Check contract and invocation status; reject malformed lines without echoing raw contents; verify a real child process. |

Use a reproducible investigation sequence: record the exact command, environment and synthetic fixture; identify expected versus actual output, metric definitions and relevant run ID; reproduce the smallest failing case; form a falsifiable hypothesis; write a regression test for the violated invariant; change only the responsible behavior; rerun the failing and existing cases; document remaining risk. Do not instrument by dumping all local variables. An engineer should be able to explain which observation would disprove the hypothesis. A correlation between long durations and more errors does not by itself establish a cause.

### 10.2 Threat model and privacy boundary

The assets are application results, operational evidence, credentials and any sensitive input. The input file and received identity fields are potential trust boundaries. The logger, metric registry, local streams, consumers and future collectors are separate sinks. Logging infrastructure often has different access and retention policies from business data. Data that was legitimately processed is not automatically permitted in telemetry.

| Risk | Defensive decision in this lesson | Residual risk / independent check |
|---|---|---|
| Raw data or exception leaks into a log | Fixed event catalog; only counts, generated identity and fixed reasons; no `repr(row)` or `exc_info`. | Test synthetic secrets in rows and exceptions; other application components and sinks are not covered. |
| Fake event injection through control characters | Do not include arbitrary user text; encode approved fields using JSON. | Truncated streams and external log producers may still yield invalid records; consumer must validate input. |
| Identifier exposes private identity | Generate internal UUID; use fixed synthetic job ID. | Logs can still be sensitive through linkage; restrict access and retention according to purpose. |
| Untrusted path selects unintended input | Fixed file name, stable private directory, regular-file pre-check and bounded read. | Check/open race and filesystem behavior; do not use this pattern in attacker-writable directories. |
| Telemetry overload | At most three lifecycle events per handled run, fixed histogram size, no unbounded dimensions. | An unlimited number of runs or blocked sink still creates operational pressure; external limits needed. |
| Log sink unavailable or error path leaks | Handler error path increments local count without dumping original record or exception. | No guaranteed notification when sink is broken; no recovery of lost events or audit assurance. |
| Incorrect telemetry misleads operator | Independent oracles, terminal invariants, exact schema and real subprocess tests. | A test suite checks selected behaviors; an untested failure or changed workload may still mislead. |

Do not use real passwords, access tokens, private prompts, model artifacts or production inputs in labs. If a credential is accidentally emitted, stop further disclosure, follow your organization's incident procedure, rotate/revoke where appropriate and handle retained copies through the authorized process; hiding one line does not revoke a credential. Review access, retention and transmission of actual telemetry before deployment. The local logger's trust boundary is the internal builder, not arbitrary plugin code. A future collector must validate event schema, sizes, timestamp/ID formats and allowed fields before retaining or forwarding any event.

### 10.3 Instrumentation overhead and resource ownership

Every observation uses resources. Logging creates record objects, formats timestamps, serializes JSON, acquires handler locks and performs I/O. Metrics allocate state and update counters; histogram observations scan fixed bounds in this implementation. Synchronous output can block, a queue can grow if producers outpace consumers, and a collector can become a bottleneck. There is no free observability.

Let `B` be input bytes, `n` be the number of rows and `k` the number of finite histogram bounds. In the intended ordinary bounded workload, reading and decoding require space proportional to the input and resulting JSON object graph (Python object overhead means memory is not equal to file bytes); the JSON parser has additional nesting and input-dependent costs. The classification loop is `O(n)` time with constant-size accumulators under the given fixed-size integer policy and ordinary dictionary lookup assumptions. The histogram update scans at most `k` bounds, `O(k)` time, `O(k)` storage; here `k=3`. Snapshot copies the buckets, `O(k)` extra space. The number of emitted events is bounded by three, independent of row count, and each contains fixed-size schema fields and bounded counts in the lab. Actual runtime and bytes depend on implementation, environment and numeric representations. The lesson does not benchmark performance or claim strict real-time limits. A byte cap plus a row cap reduces exposure but does not prove a time bound for every parser input or filesystem read.

Illustrative log-volume calculation: if each normal run emits three 400-byte events on average and there are 50,000 runs/day, the raw event volume is `3 × 400 × 50,000 = 60,000,000 bytes/day` (60 MB using decimal units), excluding overhead and retention replication. If one event per row were emitted for 100 rows/run at the same estimated event size, that component alone would add `100 × 400 × 50,000 = 2,000,000,000 bytes/day` (2 GB). These are planning assumptions, not measured sizes. To establish actual cost, measure event length, event count, CPU/latency overhead and sink behavior on a representative synthetic workload (File 06). Compare correctness with and without added instrumentation; never optimize by silently deleting required failure evidence.

The synchronous logger is owned by the CLI; detach its handler and close the handler at teardown. The input file is opened in a `with` block and closed before classification. The caller owns the output stream and source fixture; the job does not close stdout or overwrite input. The process-scoped metrics object is discarded on return; no durable state exists. A logging error may result in a partial record, and a real broken stdout pipe can also trigger interpreter shutdown-time flush failures or change the process status; the 0/1/2 contract covers normal functioning streams and the injected application-level failure cases, not every operating-system termination or interpreter cleanup scenario. Nonzero or otherwise abnormal termination instructs the caller not to accept the result. Hard kills can prevent cleanup and terminal logs. Later SC03 and DevOps lessons handle these limits with explicit recovery and infrastructure design.

## 11. Real-world applications and downstream transfer

The same measurement discipline applies across disciplines even when the workload changes. Begin with the contract and operator question, choose the signal and observation point, and exclude data that is not required. These are example designs, not measured systems or deployment guarantees.

| Discipline | Example safe correlated event | Appropriate measurements and important caveat |
|---|---|---|
| Software engineering | Local job failed with a stable reason and run ID | Attempts, completion duration; success is defined by the public interface, not by an INFO message. |
| Backend engineering | Request rejected by validation with server-generated request ID | Request count by approved route template/outcome, active requests, duration histogram. Do not label raw URLs or users. |
| Data engineering | Batch schema rejected, approved source alias and job/run ID | Rows read/classified/committed as separate counters; watermark/queue depth gauges. Retries must not inflate unique committed-row measurements. |
| DevOps/SRE | Startup dependency unavailable, approved service name and operation | Latency/traffic/errors/saturation; later use collection, retention, alerts and reset-aware queries. |
| ML engineering | Feature validation completed, schema version and run ID | Accepted/rejected counts, transform latency, approved resource utilization. Operational metrics do not establish model accuracy or fairness. |
| MLOps | Model deployment verification failed, approved model version | Inference request throughput, duration, error category and resource gauge; bound version cardinality and review data drift separately. |
| Generative AI/LLM | Provider operation terminated, approved provider/model family and correlation ID | Request attempts vs final outcomes; input/output tokens from trusted usage metadata when available; latency, estimated cost with documented pricing/units. Never log prompts, completions or API credentials by default. |
| Agent engineering | Approved tool action denied with fixed policy reason and workflow ID | Tool-call attempts, terminal task outcomes, duration and bounded step count. Authorization and step budgets are enforced separately. |
| AI infrastructure | Model worker capacity allocation failed, approved resource class | Queue depth, memory usage, compute utilization and request duration; saturation requires knowledge of capacity and workload, not just utilization. |

Example: an LLM application retries a provider request twice before one successful answer. A controlled event can carry the workflow run ID and fixed provider category. A request-attempt counter can increase for each invocation while an end-user operation counter increases once on its terminal outcome. Token totals must reflect the provider's actual accounting, which may include retries, caching or other categories; the application cannot assume input/output text length is exact token usage or that all cost has been measured. Avoid storing raw prompt text merely to compute operational metrics. For agent systems, separate tool call identity and workflow identity, and never use an identifier as permission to execute a tool. These distinctions prepare you for later cost, reliability and security engineering without requiring a live API in this lesson.

## 12. Independent programming exercises

Complete each in a separate disposable copy of the practice project. Write requirements and expected outputs first; run the relevant baseline tests; add tests for the changed behavior; document the actual command and output, including failures; restore original state when done. Use Python 3.13 and the same approved pytest environment. Each exercise builds on §§4–10 and prerequisites in §2; none requires a network, personal data or a production system. Do not modify the canonical lesson implementation to hide a failing baseline test. For every exercise deliver source, test cases, a small contract table, a reproduction record and an explanation of the trade-offs. Run `python -m py_compile` on new source files, `python -m pytest --collect-only -q`, and `python -m pytest -q`; use the reviewed lint/type-check tools from M08 if available, recording versions and any unexecuted checks. Cleanup only files created in the exercise directory.

### Exercise A — Reconcile a multi-run histogram (foundation to intermediate)

**Purpose and problem:** An operator has four observations in seconds: 0, 0.1, 0.5 and 1.25. Build `aggregate.py` and `tests/test_aggregate.py` that accept a bounded sequence of nonnegative integer nanoseconds (at most 100 observations), produce disjoint counts, cumulative counts, total and count using the existing bounds and compute a mean or `None` for no observations. The module should be pure with no I/O; reject invalid type, negative duration or oversized input with a fixed `ValueError` before returning any result. Do not retain raw sample values in the result. Document units and maximum accepted duration (choose and justify an integer limit such as 60 seconds for this synthetic lab). The new contract must handle empty input and exact bucket boundaries, and return new independent lists.

Expected for the four observations: disjoint `[2,1,0,1]`, cumulative `[2,3,3,4]`, count 4, sum 1.85 s, mean 0.4625 s. For no observations, count zero, all buckets zero, sum 0 and mean `None`. Test 0, exact edges, one nanosecond above each, overflow, Boolean/float/string, negative, the chosen maximum and above, 100 versus 101 values and snapshot isolation. Independently inject a wrong cumulative conversion; verify a test detects it, restore and rerun. A fixed number of counters uses bounded memory for this workload. A larger domain requires a different numeric and resource contract.

Hints (only after an independent attempt): First classify each observation into exactly one disjoint bucket. Then calculate prefix sums over that count vector. The mean uses the duration sum, not the bucket boundaries. Acceptance: all hand-calculated values match, empty ratio is explicit, invalid cases rejected without exposing inputs, full tests pass and you can derive the result without AI.

### Exercise B — Context-safe interleaved operations (intermediate)

**Purpose and problem:** In `correlate.py`, implement a pure event-grouping function for a bounded list of at most 20 synthetic events from two interleaved runs. Use existing `RunContext` or fixed UUIDs for tests. Define an input event schema containing only run ID, job ID and lifecycle name; reject unknown keys or invalid IDs using a fixed `ValueError`. Produce counts of starts, completed and failed events by run ID (this is a local investigation result, not metric labels). Preserve input ordering within each group. Flag incomplete or inconsistent lifecycles instead of inferring success. No external IDs or secrets are accepted. Reject more than 20 events before building groups; cap each input string according to the schema. Use `tests/test_correlate.py`.

Example sequence: A start, B start, A failure, B classified, B complete. Expected A failed, B completed. A lone start is incomplete; a duplicate terminal, conflicting job ID, success without classification or terminal without start is inconsistent under this exercise's defined lifecycle. If transport reordering is expected in a real system, an ordered-event assumption would need a different reconciliation contract; do not pretend this function handles all distributed ordering. Validate UUIDs and fixed event values, check exact per-group result and no raw unknown value in error text, ensure invalid inputs do not change earlier results. Reproduce the mistake of grouping by job ID rather than run ID; demonstrate why a test fails. Hints: use the ID as a dictionary key for local grouping; encode state transitions explicitly. Acceptance: independent interleaving and incomplete cases pass; explain why grouping by run ID in a bounded local investigation differs from creating one metrics series per run.

### Exercise C — Retry-aware operation accounting (intermediate, preview only)

**Purpose and problem:** Build `attempt_metrics.py` and tests that consume a bounded sequence of synthetic attempt outcomes and return separate counters for attempts, attempt failures, final operations succeeded/failed and a completion ratio. Do not implement actual retry logic or sleep. Use fixed outcomes `retryable_failure`, `permanent_failure`, `success`; no raw exceptions. At most three attempts per synthetic operation and at most ten operations per call. One operation is terminated by its final success/permanent failure or by exhausting three retryable failures; an earlier retryable failure alone may leave an incomplete operation, which must not be counted as terminal. Reject contradictory sequences such as success followed by another attempt. Define the fixed result schema and return `None` for a completion ratio without terminal outcomes.

Example: operation A `[retryable_failure, success]`, operation B `[permanent_failure]`, operation C `[retryable_failure]` (incomplete). Expected attempts 4, attempt failures 3, final successes 1, final failures 1, incomplete operations 1, success ratio 0.5 among terminated operations. Test the three-failure exhaustion boundary, empty input, permanent failure first, invalid transition, unknown outcomes, too many attempts and contradictory status. No business effects, tokens or credentials. Reproduce a bug that treats every attempt failure as an operation failure. Acceptance: attempt and outcome definitions independently verified; explain why safe retries, idempotency and deadlines remain separate engineering concerns. Hint: compute attempt counters while walking each operation, then one terminal decision after checking the entire valid sequence.

### Exercise D — Debug privacy and measurement regressions without AI (independent)

Create a fresh copy of the lab and `tests/test_holdout.py`. First define a contract for an unseen small fixture with valid zero, upper-bound quantity, Boolean, a synthetic control-character-containing secret and one invalid shape. Determine expected result and metric counts manually. Add a new actual subprocess test asserting exit status, parsed event schema, count conservation, single correlation ID and sentinel absence from both streams. Add a unit test with a duration exactly on the second histogram boundary. Then introduce one defect at a time: generate an ID for each event, put raw exception text into an event, omit `metrics.finish` on a failure or change bucket comparison. Only use the synthetic sentinel and disposable fixtures. Identify the first violated invariant from observed output, write or improve the regression test, restore correct code and rerun. Do not weaken tests or use real credentials to check redaction. Acceptance: produce a red/green transcript, minimal diff and root-cause explanation without AI; distinguish a failure due to incorrect behavior from a failure due to test setup. Compare resource cost and privacy trade-offs of the correct implementation. You should be able to defend the exact assertion that detects the defect.

## 13. Mini-project — Correlated local operational report

**Objective:** Design a small local report reader for the batch preview, demonstrating that you can build a usable observability contract rather than only produce logging statements. This is a preparatory exercise for the module project `Projects/01-idempotent-batch-job-with-runbook.md`, not the full idempotent batch job. Work independently after the guided lab and exercises A–D. Reuse the lab's event schema, not its implementation as the test oracle.

### Requirements and design

Create a private `local-report/` directory with `report.py`, `tests/test_report.py`, synthetic `events.jsonl`, a README, a test-plan note and an evidence note. Write a design decision recording schema/version and denominator choices. A report consumes bounded local JSON Lines from trusted private files (max 16 KiB total, max 30 lines, max 4 KiB per line; enforce byte limits before parsing, reject invalid UTF-8, malformed JSON and unknown schema). Do not read arbitrary external paths or connect to services. Only accept version 1 lifecycle events with the exact per-event fields in §8.2; validate field types, UUID format, fixed reason/status combinations and the numerical invariants. Define whether timestamp validation is strict ISO with UTC offset and reject malformed values. Use synthetic canonical UUIDs for fixtures, never an actual person's identity. Treat all received event fields as untrusted even if the file came from a local program. Avoid echoing the raw contents in errors. Bound numeric values to the lab's stated ranges and choose a finite duration cap appropriate for this mini-project; if actual observations exceed it, report an explicit rejection rather than silently dropping them.

The report groups events by run ID, detects duplicates/conflicts/incomplete runs, and summarizes terminal outcomes for the valid ordered streams it supports. Define a duplicate policy: reject identical repeated lifecycle records and conflicting records rather than double-counting. For the initial exercise require exactly one start and at most one terminal event per run, classification milestone before success, consistent job ID, terminal counter values and matching row totals when a classification event exists. Incomplete runs are counted separately, never assigned success or failure without evidence. Do not claim the report reconstructs missing or reordered telemetry or detects every form of tampering. No timestamps from different processes are subtracted for duration; only histogram observations are aggregated.

Example terminal snapshots: A successful preview, classified 2 accepted and 1 rejected; B failed before classification, counts zero; C only started. Report expected `runs_seen=3`, `completed_success=1`, `completed_failure=1`, `incomplete=1`, `failure_ratio=0.5`, `classified_accepted=2`, `classified_rejected=1` **among terminal snapshots only**. If durations of A and B are 0.125 and 0.050 seconds, aggregate two samples with disjoint `[1,1,0,0]` and total 0.175 seconds (compare floats using tolerance or accumulate an explicitly documented integer representation). This fixture is illustrative; create and verify your own valid event sequence. Any counts attributed to incomplete runs must use a separately documented method; this report intentionally does not combine incomplete classified events into the terminal totals.

### Implementation sequence

1. Hand-write the schema and expected results for success/failure/incomplete cases. Establish trust assumptions, limits, error codes and permitted fields before coding.
2. Implement the bounded reader and validator as separate functions; reject invalid events without leaking their contents. Tests should use temporary fixtures and verify original files are unchanged.
3. Implement per-run state reconstruction and an independent count/histogram aggregation function. Never use run IDs as metric labels; the bounded dictionary is a local reconciliation tool.
4. Add CLI wrapper with JSON stdout on success, safe stderr on failure and documented 0/1/2 status. Test actual subprocess behavior, including no partial business output before validation succeeds.
5. Add integration tests for event version mismatch, wrong type, missing/unknown fields, invalid IDs, conflicting job IDs, duplicate terminal, incomplete lifecycle, count conservation, invalid durations, zero denominator, size limits and synthetic secret absence. Add a negative control (e.g. count failure twice) and verify the relevant test fails for the intended reason.
6. In README describe setup, command, schema, scope, limits, source of run identity and failure interpretation. Provide a short operator procedure for missing terminal event and suspected counter error. Do not invent production alert thresholds or claim collection completeness.
7. Execute tests, inspect actual collection, record versions, diff, results and limitations. Delete only synthetic temporary resources you own; keep required evidence privately. Explain a changed requirement independently: how would you account for a completed operation observed twice without counting it twice? Distinguish event deduplication from business-side idempotency.

### Acceptance and mastery criteria

| ID | Required evidence |
|---|---|
| A18.10-P1 | Normal and failed terminal runs grouped correctly, incomplete distinct, exact counts match hand-computed fixture. |
| A18.10-P2 | Histogram count and sum reconcile; incompatible bucket bounds rejected, no invented mean with zero count. |
| A18.10-P3 | Invalid schema, duplicate/conflicting events, oversized input and malformed data rejected with safe diagnostics. |
| A18.10-P4 | IDs remain event-context values, no unbounded exported metric labels; sentinel absent in tested sinks. |
| A18.10-P5 | Real CLI success/failure, nonzero status on invalid input, source file unchanged; isolated tests and negative-control evidence. |
| A18.10-P6 | README and run procedure reproduce result from a clean approved environment; untested conditions stated; independent code defense. |

The mini-project is a learner-created specification; its implementation is not supplied by the guided lesson. It must be independently completed and verified. Persistent idempotent business effects, safe output replacement, retry decisions and recovery procedures are intentionally deferred to the module's subsequent lessons and capstone.

## 14. Knowledge assessment

Answer before consulting the guidance. Include a concrete example, not just a term definition.

| # | Question |
|---:|---|
| 1 | A process returns 0 but no completion log is visible. What can and cannot you conclude? |
| 2 | How do a log, a metric, and a trace differ? Why are correlated JSON lines not distributed tracing? |
| 3 | Why use a schema version and stable event name? What would break a consumer? |
| 4 | Explain why `extra` should not contain arbitrary user data, and what happens when custom names collide with built-in record names. |
| 5 | How do job ID, run ID, request ID and idempotency key differ? Which is stable across attempts? |
| 6 | Why generate a run UUID at entry rather than import? Does UUID uniqueness establish authorization? |
| 7 | What problem does context-local restoration solve? Why is a global variable unsafe for overlapping requests? |
| 8 | Explain why `record.created` and `perf_counter_ns()` answer different questions. Convert 250,000,000 ns to seconds and milliseconds. |
| 9 | How does a counter differ from a gauge? Why can independent per-run counters appear to reset? |
| 10 | For 9 success and 1 failure during 20 s, compute success ratio, failure ratio, and terminated-attempt rate. What if no attempts terminated? |
| 11 | Compute disjoint buckets for durations 0.1, 0.1, 0.5, 1.1 s under this lab's bounds. Compute cumulative counts and mean. |
| 12 | Can a histogram identify an exact percentile from its bucket counts? Explain. |
| 13 | Three operations, two outcomes, four regions: how many possible metric label combinations? What is the consequence of adding a unique request ID? |
| 14 | A job classified 100 rows then failed publishing. Which metrics should change and why? |
| 15 | Why is a single aggregate ERROR log count not equivalent to a job-failure counter? |
| 16 | What is the difference between capturing a raw `LogRecord` and testing actual JSON output? |
| 17 | How do log volume, label cardinality and synchronous I/O affect instrumentation cost? |
| 18 | What does the synthetic secret test establish? What does it not establish? |
| 19 | Which of latency, traffic, errors and saturation does this lab actually observe? Which needs more instrumentation? |
| 20 | If two terminal events arrive for the same run, how would you investigate before aggregating the metrics? |

### Answer guidance (review only after independent attempt)

1. Exit 0 indicates application-level success under the CLI contract if the process status is accurately observed. A missing event may reflect filtering, sink loss or collection failure. Inspect business result and producer/destination independently; it is not evidence of a failed run by itself.
2. Logs describe selected events; metrics express numerical observations with defined semantics; traces relate timed spans, including parent/child or other causal links. Shared IDs alone do not provide spans or distributed propagation.
3. Stable schema allows deterministic parsing; changing field type, removing required fields or changing units can invalidate consumers. Versioning communicates a contract but requires migration/validation.
4. Extra fields become record attributes; collisions with reserved logging attributes are not permitted and can raise errors. Raw input can leak secrets even when correctly JSON-escaped.
5. A job ID identifies logical work, run ID an attempt, request ID a boundary request, idempotency key a defined repeated business effect. A job ID and idempotency key may remain stable across attempts according to the contract; a run ID changes.
6. Import-time creation may reuse a single value; a factory at entry creates a fresh attempt identity. An ID is not proof of authentication or authorization; random IDs can theoretically collide.
7. Restoration returns the prior context value after nested work. A global variable can be overwritten by another operation. Context-local state does not automatically cross all threads, processes or networks.
8. Wall timestamps position events on a calendar; monotonic differences measure elapsed time. 250,000,000 ns = 0.25 s = 250 ms.
9. Counter accumulates during its lifetime; gauge may go up or down. A new process or run has a new metrics instance; subtracting unrelated snapshots misrepresents work.
10. 90%, 10%, 10/20 = 0.5 attempts/s. With no terminal attempts, the outcome ratio is undefined; throughput can be zero over a positive observed interval if measurement is complete.
11. Disjoint `[2,1,0,1]`; cumulative `[2,3,3,4]`; sum 1.8 s, mean 0.45 s. Exact upper bounds belong in their bucket.
12. Only containing intervals (or backend-dependent estimates) are generally available, not exact individual samples. Overflow has no finite upper boundary.
13. At most `3 × 2 × 4 = 24` combinations; a unique request dimension can create unbounded series as requests accumulate.
14. Accepted/rejected counters describe classification; failed attempts increases by 1, success unchanged, active becomes 0, duration count increases once. Any result bytes must be discarded on failure.
15. One job can emit multiple error logs, or an error may be handled and the operation succeed; error logs may also be filtered or lost. Count terminal outcomes at the business boundary.
16. A raw capture checks fields before serialization, while stream/subprocess tests check actual formatting, routing and process behavior. Both can reveal distinct problems.
17. More records, fields and label combinations consume allocation, encoding, storage and query resources; synchronous handlers can delay work. Measure representative load and bound dimensions/volume.
18. It proves absence of a chosen sentinel in the exercised outputs, not absence of every possible secret or proof of all sinks' security.
19. Run durations (latency), attempt and row counts (inputs for traffic), terminal outcomes (errors), and active gauge are observed locally. No time-series collection or capacity/saturation measurement beyond the one active-run state exists.
20. Compare producer records, identity and lifecycle; consider collector replay, duplicate handlers or a real accounting defect. Validate schema and duplication policy; do not aggregate blindly or declare business idempotency.

## 15. AI-assisted coding verification and independent engineering

If you use AI to review or improve this example, first implement and test a small change independently. Provide only synthetic code/data; never share credentials, production logs or confidential rows. Ask for specific review of a contract or invariant, not a blanket claim of production readiness. Review every changed line and reason about execution before running it. Pay special attention to generated code that serializes all record attributes, adds unique IDs as labels, increments an error counter at every exception irrespective of final outcome, changes units, uses wall time for elapsed intervals, moves publication outside the measured scope or swallows errors into exit 0. A model may also change tests to fit incorrect code, delete boundary cases or mock the actual implementation. Preserve independent expected values and review test collection/diff.

Run the original tests, then your own unseen holdout fixtures and a deliberate defect. Do not give the AI the expected holdout output before it implements the change. Inspect failure reasons; a green suite after tests were removed is not valid evidence. Independently explain the identity lifecycle, each metric's unit and observation point, the distinction between classification and completion, and the limitations of the logger. Modify one bound or status policy without AI and demonstrate new tests. If a tool proposes a new external dependency or a hosted observability agent, verify its provenance, permissions and scope before installing anything; this lesson needs no such service. Record which changes were AI-assisted, which were independently designed, what was actually executed and what remains unverified.

## 16. Completion evidence and mastery gate

Keep a private evidence packet for this file: Python version, OS/interpreter, pytest and tool versions, dependency inventory, working directory and commands (sanitized), synthetic fixture and expected results, actual stdout/stderr/exit code for normal and both handled failure cases, collection count and test results, negative-control diff and failure reason, final restored run, exercise solutions, mini-project contract and tests, and independent defense. Record absent dependencies, skipped tests, untested platforms and other limitations as such. Do not attach real secrets or full environment dumps. An observed result must come from your execution, not an expected example or an AI assertion. File generation or successful author-side tests do not mean you have completed the lesson.

| Gate | Measurable requirement |
|---|---|
| G1 — concept | Correctly explain all three signals, identity types, clocks, metric types and their limitations. |
| G2 — arithmetic | Independently calculate histogram, ratios, throughput, units and label cardinality for an unseen small example. |
| G3 — implementation | Run guided code; actual success/validation/operational failure outcomes match contract; reconcile terminal counts and event schema. |
| G4 — verification | Real tests collected, all applicable tests pass, negative control fails for intended reason and restored run passes; test new holdout. |
| G5 — safety | Synthetic secret absent in exercised streams, bounded local input, no unauthorized actions, explain remaining threats and missing guarantees. |
| G6 — independent work | Complete exercises and mini-project acceptance IDs A18.10-P1–P6; explain code and modify one requirement without AI. |
| G7 — operational reasoning | Investigate missing terminal event, bad ratio or wrong histogram; distinguish a log delivery failure from a business operation failure. |
| G8 — evidence | Reproducible record with expected versus observed results, limitations, owner and remediation notes. |

Mark each applicable gate `PASS`, `NEEDS REWORK` or `BLOCKED` with evidence. If a dependency or verification environment is unavailable, document the blocker rather than claiming the gate passed. Revisit §§4–7 for schema or arithmetic gaps, §§8–9 for code and tests, §10 for operational/security reasoning. Advance only after required mastery is independently demonstrated according to the applicable curriculum gate. This lesson's proposed criteria supplement rather than replace any approved shared standards or module completion policy.

## 17. Key takeaways and downstream dependencies

Useful observability starts with explicit, testable definitions. A structured event represents a milestone; correlation identity groups related observations without proving causality or authority. A counter describes accumulating occurrences, a gauge describes current state, and a histogram summarizes a distribution with explicit buckets and units. Use a monotonic clock for elapsed time and UTC for event timestamps. Separate classification, attempt and final outcome semantics; protect secrets before records are constructed; keep unique identities out of metric labels. Verify evidence against independent business outcomes and test failures, not only a dashboard or a successful log line. A local snapshot and best-effort JSON logs are not a complete observability system.

The next scheduled lesson, `../SC03-Idempotency-Safe-Writes-Retries-and-Recovery/04-idempotency-and-repeatable-jobs.md`, builds on the distinction between logical job identity and fresh execution-attempt identity. Durable state, replay and side-effect prevention require additional mechanisms; a run ID and terminal log do not implement them. File 05 will introduce safe replacement, File 09 bounded retries and deadlines, File 11 shutdown/recovery, File 06 measurement before optimization, File 07 controlled dependency maintenance and File 08 runbooks/releases. Module 20 will extend deterministic testing and failure verification. The module project combines these capabilities under its own acceptance contract. Production-scale metrics export, distributed tracing, alerting and observability infrastructure remain later discipline responsibilities.
