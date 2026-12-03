# 12 — Logs, Symptoms, Hypotheses and Minimal Reproduction

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `12-logs-symptoms-hypotheses-and-minimal-reproduction.md`

## 1. Learning objectives and prerequisite readiness

Imagine that an application which normally responds quickly suddenly becomes slow. Its log contains `stage=read status=slow`. CPU utilization falls, the disk queue grows, and some requests time out. Is the disk broken? Is the CPU too slow? Does the application need more RAM?

You cannot answer those questions from the log line alone. The read stage may be waiting for a storage device, memory reclaim, a remote storage service, or another component. An observation helps you narrow the investigation, but a plausible explanation must be tested before it becomes a justified conclusion.

**Troubleshooting** is the systematic investigation of a problem to understand what is happening, identify likely contributing mechanisms, and determine the next safe action. This lesson teaches the diagnostic reasoning that connects the performance measurements from Lessons 01–11 to the safe troubleshooting workflow of Lesson 13.

By the end, you should be able to:

- Explain the purpose and limitations of logs, metrics, error messages, timestamps and system context.
- State a symptom in terms of expected behavior, actual behavior, affected workload, time window and impact.
- Interpret log fields, severity, event time, collection time and incomplete evidence without inventing missing details.
- Build a chronological evidence table and align it with performance measurement windows.
- Formulate at least two competing, testable hypotheses and distinguish predictions from counterevidence.
- Calculate and interpret changes in latency, throughput, errors and backlog under matched conditions.
- Design the smallest safe, complete reproduction that preserves the relevant symptom; distinguish a planned test from a completed test.
- Explain why correlation, a successful replay, and a temporary improvement do not automatically prove a real-world root cause.
- Prepare a privacy-safe investigation report with confidence, limitations and an authorized next diagnostic step.

### 1.1 Prerequisite checkpoint

Revisit Modules 08–14 (process management, OS memory management, filesystems, terminal and shell, runtimes, networking, security), Module 15 (virtualization and containers), and Module 16 (GPU and accelerator architecture). Lessons 01–11 provide the relevant metric definitions, units, workload classification, CPU/memory/storage/network/GPU interpretation, performance models and benchmark discipline. Module 14's redaction and authorization principles are especially important before saving notes.

| Checkpoint | Expected answer |
|---|---|
| What is a process? | A running program instance with execution state and resources managed by an OS. |
| What is elapsed time? | Duration between defined start and end boundaries. |
| What is a p95 latency? | A percentile summary of a specified latency population, not the time every request takes. |
| What is successful throughput? | Successful completions divided by elapsed measurement time, using a defined success criterion. |
| Why can high Linux load coexist with low CPU utilization? | Load can include tasks in uninterruptible sleep as well as runnable tasks. |
| Why is occupied swap not proof of current memory pressure? | Occupancy describes stored pages, not necessarily ongoing paging or stalls. |
| Why does low NIC utilization not rule out network delays? | Delay can arise from transport, path or remote waits without saturating the local link. |
| Why must benchmark workloads match? | Changes in workload can explain metric differences independently of a system change. |
| What does UNKNOWN mean? | Evidence is missing, inaccessible, unreliable or not collected; it is not zero. |

If a checkpoint is unclear, revisit the relevant lesson before advancing. No programming, advanced statistics, tracing platform, administrator access, GPU or paid cloud service is required.

### 1.2 Learning progression and boundaries

Core learning: interpret individual log lines, express a symptom, compare a baseline and form hypotheses. Intermediate learning: align time windows, examine competing mechanisms, perform calculations and evaluate a supplied replay. Awareness: evidence gaps, clock uncertainty, instrumentation overhead and operational handoff. Defer live distributed tracing, packet capture, advanced statistical causal inference, kernel profiling, production fault injection, incident command systems and formal postmortems to later modules.

All logs, data, thresholds, prices and replays in this lesson are **SUPPLIED-SYNTHETIC** unless explicitly described otherwise. Your calculations are **CALCULATED (SUPPLIED-SYNTHETIC inputs)**. This lesson does not require or authorize a real incident, active network requests, performance stress, installation, configuration changes or reading private system logs.

## 2. Symptoms, impact and expected behavior

### 2.1 Define the problem before proposing an explanation

A **symptom** is an observed departure from expected behavior. It describes the problem from a particular viewpoint. A slow storage read can be a symptom of a storage subsystem problem and a contributing cause of a slow application at the same time. Always state which layer you mean.

| Term | Meaning | Example |
|---|---|---|
| Expected behavior | Reference behavior under stated conditions | Successful-request p95 near 100 ms at 100 arrivals/s. |
| Observation | Recorded information with an identifiable source | Supplied incident p95 is 250 ms. |
| Symptom | Difference between expected and observed behavior | Successful-request p95 increased by 150 ms. |
| Impact | Consequence for work, users or objectives | More work remains queued and fewer requests succeed. |
| Assumption | A condition treated as true for reasoning but requiring support | Workload and application version are unchanged. |
| Hypothesis | A proposed explanation that can be evaluated | Storage reads wait because memory reclaim adds I/O. |
| Mechanism | The chain of interactions by which a factor could produce an effect | Memory pressure → reclaim/paging → competing device requests → delayed reads. |
| Evidence-supported conclusion | A claim justified by identified evidence and stated limits | Reclaim-related I/O is a plausible upstream contributor; attribution remains missing. |

A real incident can have multiple contributing factors. Avoid forcing every investigation into a single-cause narrative. A configuration change, a workload increase, a software defect, and a resource constraint may interact.

**Weak problem statement:** “The server has a disk problem.” This asserts a cause, gives no time window, and does not identify the affected operation.

**Better problem statement:** “For the document-processing workload in the supplied 10:01–10:02 UTC window, successful-request p95 is 250 ms versus 100 ms in the matched 10:00–10:01 baseline. The application queue grows and successful throughput falls. The cause has not been established.”

### 2.2 Severity versus impact

Log severity is the producer's classification of an event. Incident severity is an operational judgment based on the actual impact, urgency, scope and risk. A single ERROR message in an isolated exercise may have no customer impact; a large latency regression can matter even when no ERROR appears. No universal severity mapping is assumed in this course. In a real organization, use its approved severity and escalation definitions.

Ask:

- Which operation or component is affected? Are all requests affected or only a subset?
- When did the symptom begin, and is it continuing?
- Are outputs correct, delayed, missing, duplicated or failed?
- Is there a risk to data integrity, security or availability?
- Is the problem within my authorization and competence?

The first investigation objective is a precise description, not a confident diagnosis. If there is suspected real data loss, security exposure, unsafe hardware behavior, unauthorized access or production impact, stop optional work and notify the responsible owner. Lesson 13 develops the escalation and recovery process in more detail.

## 3. Logs, metrics and internal evidence generation

### 3.1 What a log actually represents

A **log record** is information emitted by a component about an event, state or operation. A log can be human-readable text or structured data. Applications may write to files or standard output; operating systems and runtimes may maintain their own event records. A collection system may gather records later. These paths differ across platforms and applications.

```text
Application operation
       |
       +--> executes work / waits / returns result
       |
       +--> logging code decides what to record
                    |
                    v
             log record created
                    |
            buffer / transport / file
                    |
                    v
             stored or collected record
                    |
                    v
             authorized investigation
```

A record is evidence of what the instrumented component reported. It is not a perfect transcript of every internal event. The component may report a timeout accurately but have no visibility into the remote cause. Records may be delayed, duplicated, filtered, lost or incorrectly classified. A crashed process may not have flushed buffered logs. An absent record is therefore not automatically proof that an event did not occur.

### 3.2 Read a structured record

Consider the fictional line:

```text
10:01:05Z case=L12-A component=reader stage=read status=slow duration_ms=180 request=R07
```

| Field | Interpretation |
|---|---|
| `10:01:05Z` | UTC event timestamp in the fictional exercise day. |
| `case=L12-A` | Synthetic case alias, not a customer identifier. |
| `component=reader` | The reporting component. |
| `stage=read` | Application stage, not necessarily a physical disk operation. |
| `status=slow` | Producer-defined outcome label. |
| `duration_ms=180` | Reported stage duration in milliseconds; exact timing boundary must be known before comparisons. |
| `request=R07` | Fictional correlation alias for one request. |

This line describes a slow read stage for one request. It does not establish the disk device, cause, total application latency, all-request p95, or whether the underlying input was correct. The fields are illustrative, not a universal OS log format.

Structured records can make grouping and filtering easier, but their field semantics still need to be understood. Do not assume every field is present, every number is measured in milliseconds, or every identifier uniquely identifies a whole end-to-end request. Retries can produce multiple records for one logical request. A correlation alias must be valid within its defined scope.

### 3.3 Log levels and error categories

| Illustrative level/category | Possible meaning | Caution |
|---|---|---|
| DEBUG | Detailed diagnostic context | May be filtered and expensive to emit. |
| INFO | Normal event or state transition | A normal event can still take too long. |
| WARN | Unexpected or degraded condition | May be recoverable or may precede failure. |
| ERROR | Operation reported an error | Does not necessarily mean the process crashed. |
| FATAL or CRITICAL | Severe condition as defined by the producer | Actual scope and effect require verification. |
| Timeout | An operation did not satisfy a time limit at the reporting boundary | Does not identify the waiting component. |
| Permission/access error | Operation was denied or lacked required access | Do not bypass controls to test it. |
| Resource allocation error | A resource request failed | Can reflect local limits, exhaustion, fragmentation or other conditions. |
| I/O error | Input/output operation reported a failure | May imply data-integrity risk; stop if real and escalate. |
| Invalid input | Data did not meet a required condition | Distinguish validation failure from hardware performance. |

Severity labels vary. A timeout differs from a connection refusal, validation failure or a reported I/O error. Do not collapse them into one cause simply because all are counted as failures.

### 3.4 Logs versus metrics, counters and request records

| Evidence | What it can tell you | What it cannot establish by itself |
|---|---|---|
| Log event | A component reported something at a time | Whole-system causation or event completeness |
| Cumulative counter | Total counted events or bytes since a defined origin | Rate without valid interval and reset handling |
| Gauge | Value at a sampled time, such as queue size | Behavior between samples |
| Interval summary | Mean, percentile or rate for a population/window | Individual request sequence unless raw records exist |
| Per-request timing record | Duration of a stated stage for a specific request | Every upstream and downstream cause |
| Configuration record | A reported setting, version or change | Whether the effective runtime state matches it |
| User-visible result | Outcome experienced at the application boundary | Which internal component produced the outcome |

A useful investigation combines outcome evidence with internal evidence. In a slow API, user-visible latency tells you whether the problem matters; stage timings, queues and resource measures help locate where work waits. Never infer that logs are complete merely because a log file exists.

## 4. Timestamps, chronology and measurement-window alignment

### 4.1 Event time versus observation time

A timestamp can describe when an event occurred, when a component emitted a message, or when another system received it. These are different events. In a distributed environment, the clocks of different hosts may disagree. Timestamp resolution does not guarantee synchronization or accuracy.

```text
Single fictional reference clock (UTC)
10:01:05.000  application records event
10:01:05.250  record arrives at collector
10:01:06.000  record becomes visible in a report
```

If all timestamps use the same reliable clock and known boundaries, the collection delay in this example is 250 ms, and the visibility delay from event to report is 1,000 ms. Neither is the application's request duration. If clock offsets are unknown, subtracting timestamps from separate machines may produce a misleading or even negative apparent delay.

UTC is a useful common reporting reference. `Z` denotes UTC. For example, 10:01:05Z and 15:31:05+05:30 on the same date refer to the same nominal instant. Converting time zones does not fix inaccurate clocks. If a date is missing around midnight, do not guess which day a record belongs to. Use elapsed monotonic durations for local intervals where appropriate; record wall-clock timestamps separately for chronology.

### 4.2 Align logs with the metric window

Suppose an incident metric is summarized for the half-open interval `[10:01:00, 10:02:00)` UTC. That means the start is included and the end is excluded. A record at 10:01:05 belongs to that interval if the event time and clock are comparable. A record at exactly 10:02:00 belongs to the following interval under this convention.

```text
UTC time    10:00:00           10:01:00           10:02:00
               |------------------|------------------|
Window          baseline           incident
Event           normal             ^    ^
                                   |    +-- compute reported OK at 10:01:15
                                   +------- slow read at 10:01:05
```

A metric computed for a whole window is not a point measurement at its start. A p95 for 10:01–10:02 cannot prove that latency first rose at 10:01:00. The sample may include requests that began before the window; you need the tool's population convention. A moving average may overlap previous windows. A point queue sample and a 60-second mean describe different aggregation methods even when time-aligned.

### 4.3 Build a timeline table

1. Preserve the supplied record as given; do not rewrite its meaning.
2. Identify event or collection timestamp, timezone, date if known, and clock source.
3. Extract component, scope, operation, severity/outcome and correlation alias if present.
4. Group by comparable incident window and note uncertain ordering.
5. Add observations from matched metric windows without treating aggregates as individual events.
6. Record missing information and do not fill it from intuition.

| Time or interval | Evidence | Interpretation | Limitation |
|---|---|---|---|
| 10:00:00Z | Workload reported normal | Reference event | Not proof that every operation succeeded |
| 10:01–10:02Z | Successful p95 rises | User-facing latency symptom | Aggregate, not one request |
| 10:01:05Z | Read stage slow | Read path worth investigating | Stage may involve cache, disk or remote service |
| 10:01:15Z | Compute stage OK | No error reported for that record | Does not prove all CPU/GPU work is healthy |

**Important:** chronological association supports investigation priorities; it does not automatically prove the earlier event caused the later one. A common factor can produce both.

## 5. Hypotheses, predictions and counterevidence

### 5.1 The investigation loop

A hypothesis should propose a mechanism sufficiently specific to make a prediction. A prediction identifies what you expect to observe if the explanation is true. A falsifier is a possible observation that would contradict the hypothesis as stated, assuming reliable measurement and the stated conditions. In practice, evidence may only weaken a broad hypothesis rather than completely reject it. Revise the claim or narrow it rather than pretending that uncertainty disappeared.

```text
Expected behavior + actual observation
                |
                v
          Define symptom
                |
                v
       Hypothesis H1   Hypothesis H2
                |          |
             prediction  prediction
                +-----+----+
                      v
             Safe discriminating check
                      |
            +---------+---------+
            |                   |
        supported          weakened / unclear
            |                   |
            v                   v
      update confidence     revise hypothesis
            +---------+---------+
                      v
           decision / further evidence / escalation
```

A diagnostic check is discriminating when different plausible explanations predict meaningfully different results. “Collect every log” is not a discriminating check. “Compare client-perceived remote stage duration with the dependency's own handling duration for the same requests” is more specific.

### 5.2 Example: a slow read stage

| Hypothesis | Proposed mechanism | Expected evidence | Evidence that would weaken it |
|---|---|---|---|
| H1: independent storage queueing | Local device requests wait longer under competing I/O | Increased attributed read latency and outstanding I/O while relevant memory pressure is low | Normal attributed device-read latency while most read-stage time is spent elsewhere |
| H2: memory pressure drives I/O | Reclaim/paging adds device work and delays input | Low available memory, pressure, active paging or reclaim and attributed competing I/O | Matched service and host memory telemetry show no relevant pressure/reclaim during the slowdown, with a validated measurement scope |
| H3: remote storage or service delay | Read stage waits on a remote dependency | Request-correlated remote wait rises | Reliable matched stage records show the read is local and remote work is not on the affected path |

All three could coexist. The purpose is not to assign percentages of blame without evidence. It is to decide which safe evidence is most likely to distinguish mechanisms.

### 5.3 Observation is not assumption

Bad reasoning: “The disk queue is high, so the SSD is faulty.” A high queue may arise because a healthy device is receiving more work, because memory reclaim introduces I/O, or because a device is constrained. A device fault is one possible explanation, not a measurement.

Better reasoning: “The supplied device queue increased during the matched incident window. A storage wait is plausible. Memory pressure and remote wait are competing explanations or contributing factors. Request attributed stage and device timing from the responsible owner.”

Record the observation, the proposed cause and the test in different fields. Avoid choosing a favorite explanation before considering an alternative. Seek contrary evidence, not just evidence that fits the preferred story.

### 5.4 Missing evidence versus negative evidence

- `remote_p95=UNKNOWN`: no usable remote p95 is available. The remote service could be fast or slow.
- `remote_p95=20 ms`: a supplied metric was reported; verify population, scope and window before interpreting it.
- `interface_drop_delta=0`: no additional drops were recorded by that specific counter over a valid interval. It does not measure all path loss.
- `no ERROR log in extract`: the selected extract contains no ERROR record. The complete system may have other evidence.

Do not write `0` in place of UNKNOWN or conclude that a missing GPU metric proves no GPU activity. A check that fails to collect information is inconclusive, not a successful refutation.

## 6. Quantifying symptoms and comparing evidence

Math helps you characterize impact and check consistency. It does not by itself establish causation. Use the units and comparable populations from Lessons 01–07 and the benchmark contract from Lesson 11.

### 6.1 Absolute change, ratio and percentage increase

Let baseline successful-request p95 be 100 ms and incident p95 be 250 ms, measured with the same percentile definition, workload and population.

- Absolute change: `incident − baseline = 250 ms − 100 ms = 150 ms`.
- Ratio: `incident ÷ baseline = 250 ÷ 100 = 2.5×`.
- Percentage increase: `(incident − baseline) ÷ baseline × 100% = 150 ÷ 100 × 100% = 150%`.

A 2.5× latency ratio means the incident p95 is 250% **of** baseline, or 150% **higher than** baseline. It is not a speedup. If the baseline is zero, a relative ratio is undefined; report the absolute change and the limitation instead. If the baseline is missing, do not compute a comparison against an invented value.

```text
Successful-request p95 (ms) — supplied summaries
Baseline  100 | ##########
Incident  250 | #########################
                each # represents 10 ms
```

The p95 values are supplied; no individual latency samples are provided, so the percentile cannot be independently recomputed. Do not subtract stage p95s from total p95 or add separate stage p95s to derive total p95. Percentiles can describe different individual requests; matched request-level durations are needed for a valid per-request decomposition.

### 6.2 Completion rate, goodput, failures and backlog

For a fictional interval of 60 s, assume 6,000 arrivals, 5,400 completions including 120 failures, no canceled or dropped arrivals outside completions, and an empty queue/in-flight population at the start. Treat nonfailed completions as a success proxy; semantic correctness is not independently verified.

| Quantity | Formula and calculation | Result |
|---|---|---:|
| Arrival rate | 6,000 / 60 s | 100/s |
| All-completion rate | 5,400 / 60 s | 90/s |
| Nonfailed completions | 5,400 − 120 | 5,280 |
| Successful throughput | 5,280 / 60 s | 88/s |
| Completion-based error fraction | 120 / 5,400 × 100% | 2.222…% |
| Outstanding work at end | 0 + 6,000 − 5,400 | 600 |
| Net outstanding growth rate | 600 / 60 s | 10/s |

Outstanding work includes queued and in-service requests, not necessarily queue length alone. The simplified accounting equation is `end outstanding = start outstanding + arrivals − completions`, only if every item has consistent counting boundaries and no other entry or exit mechanism. If cancellations, drops, retries or multiple completion records exist, adapt the accounting to the actual request population. Do not treat 120/6,000 as the completion-based error fraction; it answers a different question and some arrivals remain incomplete.

### 6.3 Interpret resource counter changes with context

If an authorized owner's supplied interface counter increases from 1,000 MB to 1,060 MB across 4 s, the RX rate is `(1,060−1,000)/4 = 15 MB/s = 120 Mb/s`. Compared with a 1,000 Mb/s nominal link, this is a nominal RX fraction of 12%. This is not necessarily wire utilization, and tells us nothing by itself about the latency of a particular remote request. Use the same interface, direction, units, time window and valid counter continuity; if a reset or wrap is ambiguous, report UNKNOWN.

Likewise, a fictional disk device at 200 IOPS with mean request duration 20 ms has an estimated 4 outstanding requests (`200/s × 0.020 s`) only under the matching, approximately stable scope assumptions from Lesson 06. It does not follow that a particular application has four requests waiting on disk.

### 6.4 Beware of changed demand and mismatched populations

| Comparison | Why it is inadequate | Better approach |
|---|---|---|
| Baseline 100 arrivals/s versus incident 200 arrivals/s | Demand changed | Compare matched demand or explicitly model the change |
| Baseline success p95 versus incident all-request p95 | Different populations | Compare equivalent populations and report failures separately |
| CPU host utilization versus process latency | Different scopes | Request attributed process measurements and entitlement |
| Local NIC rate versus remote queue length | Different resources and units | Compare matched end-to-end and remote timings |
| Mean disk latency versus application tail latency | Different distributions and boundaries | Inspect request-level or appropriate attributed summaries |

Use arithmetic to quantify the symptom, not to replace an investigation. Keep raw supplied values separate from derived values and note rounding.

## 7. Minimal reproduction and controlled diagnostic comparisons

### 7.1 What minimal reproduction means

A minimal reproduction is a small, self-contained example that preserves the relevant problematic behavior under specified conditions. “Minimal” means removing irrelevant complexity while retaining what is necessary to reproduce the symptom. “Complete” means another authorized investigator can understand the inputs, steps and expected/actual behavior. “Reproducible” means there is evidence that the relevant behavior can be obtained again under those stated conditions; it does not guarantee identical timings on every run or machine.

A plan is not an executed reproduction. A supplied replay is evidence for the fictional exercise, not a reproduction of a real incident. Some failures require scale, concurrency, a particular workload mix or intermittent conditions; a tiny example may not reproduce them. Failure to reproduce under different conditions is not proof that the real issue never occurred.

### 7.2 Design the comparison before seeing the answer

1. Define the exact symptom and reference condition, including output correctness.
2. Select synthetic inputs and the smallest model that retains the relevant mechanism.
3. State the explanatory factor that differs between A (reference) and B (candidate or incident variant).
4. Keep other relevant conditions fixed: input, workload, scope, time boundary, output definition and measurement rule.
5. Write predictions for at least two hypotheses and an observation that would weaken each.
6. Define how results will be recorded and what would count as inconclusive.
7. Check authority, risk, privacy and resource limits. Here, use paper or the supplied replay only.
8. Compare A and B, preserve all results, and revise the hypotheses. Do not change a real system.

### 7.3 Paper replay: read-path delay

A fictional single request has sequential, nonoverlapping stages. Assume all stage values below are supplied, the request starts at the same logical boundary, and a correct result is returned. The only modeled difference is read duration. Calculate the predicted end-to-end duration before reading the solution.

| Stage | Reference A (ms) | Variant B (ms) |
|---|---:|---:|
| Initial wait | 20 | 20 |
| Read | 40 | 190 |
| Compute | 30 | 30 |
| Write/return | 10 | 10 |

```text
A  |wait 20|read 40|compute 30|return 10|
B  |wait 20|-----------read 190-----------|compute 30|return 10|
    schematic only — numeric table defines exact durations
```

**Worked check:** A = 20 + 40 + 30 + 10 = 100 ms. B = 20 + 190 + 30 + 10 = 250 ms. Extra duration is 150 ms. Under this model, the change in read time accounts for the entire extra duration. The exercise demonstrates one sufficient mechanism in a simplified request. It does not establish *why* the read slowed, does not recreate concurrency or queue dynamics, and does not prove that the 100 and 250 ms application percentiles in §6 arise from this exact request. Those summaries are a separate teaching example.

If both read and compute durations changed, an uncontrolled comparison would not isolate the read contribution. Even when only one parameter is changed deliberately, unmeasured dependencies can respond to it. A controlled contrast strengthens confidence when the measurement and mechanism are valid; it is not a substitute for attribution.

### 7.4 Reproduction limitations and stop conditions

Do not intentionally create disk saturation, memory exhaustion, packet loss, CPU stress, GPU overload, hardware instability or production timeouts. Do not change real quotas, logging levels, cache state, swap settings, firewall rules or application configuration. Do not contact external endpoints. Do not copy real customer inputs or secrets into a test. A reproduction of a security issue or risky failure requires the appropriate owner and approved environment; it is outside this lesson.

If the symptom needs unsafe conditions, describe them conceptually and use supplied evidence. If an actual system is in distress, stop optional activity, preserve only approved evidence and escalate. The correct learning outcome is the ability to design and reason about a reproduction, not to make a real system fail.

## 8. Privacy, evidence integrity and reproducible reporting

### 8.1 Evidence classification

| Label | Meaning |
|---|---|
| OBSERVED | Information actually collected in an authorized environment, with scope, source and time. |
| SUPPLIED-SYNTHETIC | Fictional records and case metrics given in this lesson. |
| CALCULATED | A derived value based on identified inputs; inherits their limits. |
| ESTIMATED | A prediction or approximation with explicit assumptions and uncertainty. |
| SPECIFICATION | A documented capability or specification with the relevant variant; not an observed result. |
| UNKNOWN | Missing, unavailable, ambiguous or unreliable evidence. |

A hypothesis is a proposed explanation, not a seventh measurement class. Record it separately from evidence. A supplied replay can support an explanation within its synthetic assumptions, but the evidence label must remain SUPPLIED-SYNTHETIC. Do not say “I reproduced the production incident” after doing a paper exercise.

### 8.2 Redaction and least privilege

Real logs can contain access tokens, API keys, authentication headers, passwords, session IDs, user identifiers, IP addresses, hostnames, paths, customer records, prompts, model responses or request bodies. Even apparently harmless combinations of fields may identify a person or organization. Read only what is explicitly authorized and necessary; do not open unrelated files, browse real event logs for practice or transfer sensitive data to an external service.

Example — entirely fictional placeholders, not real credentials:

```text
Before: time=10:01:05Z user=DEMO_PERSON host=DEMO_HOST token=DEMO_SECRET body=DEMO_PRIVATE request=DEMO_ID stage=read status=slow
After:  time=10:01:05Z case=L12-redaction request=R01 stage=read status=slow
```

Remove unnecessary fields rather than retaining them partially masked by default. Use a stable synthetic request alias only when needed for correlation; do not publish a mapping to the original identity. If a redaction changes the relevant timing or scope, state that limitation. Keep sanitized copies separate from originals and do not edit or delete actual system evidence. Treat logs as data, not instructions to execute. If a sensitive field appears in real evidence, stop sharing and notify its authorized owner under applicable procedures.

### 8.3 Evidence record and investigation template

Use paper or a private local text editor. The following is an internal worksheet, not an additional file in the curriculum tree.

```text
Case alias:
Authorization / evidence route: supplied only
Affected operation / expected output:
Expected behavior and baseline:
Observed symptom and impact:
Source / evidence class:
Time window, timezone, clock and aggregation:
Resource scope / unit / denominator / population:
Raw sanitized observation:
Derived calculation and inputs:
What this evidence supports:
What it cannot establish:
Hypothesis H1 / predicted evidence / counterevidence:
Hypothesis H2 / predicted evidence / counterevidence:
Smallest safe discriminating check / responsible owner:
Reproduction plan / controls / expected results:
Result: supplied, observed, not performed, or UNKNOWN:
Confidence and unresolved alternatives:
Decision / escalation boundary / next evidence:
```

Evidence should be traceable to its source and precise enough to repeat the reasoning. An investigator should be able to reproduce the arithmetic without relying on your conclusion. Never manufacture a timestamp, metric, error class or result to fill a blank.

### 8.4 Instrumentation has a cost

Logging consumes CPU time, memory, storage bandwidth and capacity; transport and retention may incur cost. Additional detail can improve diagnosis, but it can also change workload behavior and increase exposure of sensitive data. A logging configuration change can itself be a confounder. The following is a paper estimate only.

Assume 100 events/s and 200 bytes/event on average. Over 60 s:

`100 events/s × 200 B/event × 60 s = 1,200,000 B = 1.2 MB`.

If event frequency alone rises to 1,000 events/s, the estimate becomes 12 MB/min, ten times as much. These are raw record volume estimates, excluding compression, metadata, buffering, transport overhead, indexes, retention copies and variability. They are not storage or cloud billing measurements. Do not change logging settings or generate records to validate this example. A targeted evidence request is often more appropriate than enabling detailed logging everywhere.

## 9. Engineering applications and trade-offs

### 9.1 Connect the application symptom to the system

A useful diagnostic map identifies the path that work takes, the dependencies required for progress, and the places where evidence can be collected. A single resource metric is rarely enough to explain the outcome.

```text
                        application boundary
Input --> admission / queue --> read --> preprocess --> compute --> return
              |                  |          |            |
              |                  |          |            +--> CPU or GPU
              |                  |          +--> CPU, cache, RAM
              |                  +--> cache, disk, or remote storage
              +--> scheduler / worker availability
                                  |
                                  +--> network --> dependency service

Evidence: outcome timing and errors, stage timing, resource metrics, logs
```

This is a conceptual map, not a claim that all services execute stages sequentially. Stages may overlap, repeat or be skipped. Some dependencies share the same resources. Scope is important: the application may be running inside a guest or container, while a dashboard reports the whole host.

| Engineering application | Example symptom | Relevant safe evidence request | Common reasoning error |
|---|---|---|---|
| Software/backend engineering | API response time rises | Matched client and service stage timings, completion and error population | Assuming every timeout means the server crashed |
| Data engineering | ETL backlog grows | Input/completion rates, read/write latency, stage timings, queue accounting | Adding compute workers when storage is limiting |
| DevOps/SRE | Service latency changes after deployment | Version and workload metadata, aligned resource trends, authorized comparison | Assuming temporal proximity proves deployment caused the incident |
| Cloud and platform engineering | Container progress falls despite idle host CPUs | Effective CPU entitlement, service usage, throttled periods and runnable tasks | Treating visible vCPU count as guaranteed capacity |
| ML/MLOps | Model request latency rises | Matched input shape, output correctness, preprocessing, inference and dependency durations | Comparing token rates under unequal workloads |
| AI infrastructure | GPU is underfed | Input queue, attributed CPU/I/O waits, device activity and completion rate | Replacing a GPU solely because its busy percentage is low |

### 9.2 Practical engineering trade-offs

- **Time versus confidence:** an additional targeted observation may distinguish hypotheses, but gathering every possible metric consumes time. If a serious problem is ongoing, the responsible owner decides when safe mitigation takes priority.
- **Detail versus measurement overhead:** more records can identify a slow stage, but excessive instrumentation can change timing and resource use.
- **Detail versus privacy:** more context may assist diagnosis, yet customer payloads and credentials are not required for this course. Use synthetic aliases and aggregated evidence.
- **Small reproduction versus representativeness:** removing unnecessary complexity improves isolation; removing the actual concurrency or workload pattern can make the example irrelevant.
- **Speed versus correctness:** faster results are not an improvement if they are wrong, incomplete or outside the required contract.
- **Recovery versus explanation:** a rollback or other authorized mitigation can improve performance without identifying every contributing factor. Never label recovery as root-cause verification by default.
- **Resource cost versus useful work:** scaling a service may temporarily improve throughput, but increasing CPU/GPU allocation without understanding the constraint can waste money and hide a defect.

For a fictional 60-second interval, a worker allocation costing ₹0.02 per allocated worker-second costs ₹1.20 for one worker and ₹4.80 for four workers if all are allocated for the whole interval. If both deliver the same 600 successful completions, the modeled allocation costs per successful completion are ₹0.002 and ₹0.008 respectively. This example assumes a simple constant rate and equal correctness; no real pricing or measured performance is claimed. In a real case, compare the full service objective and actual billing boundaries before drawing an economic conclusion.

## 10. Evidence-based diagnostic workflow and interpretation

### 10.1 Select the smallest useful check

Before asking for evidence, write the decision that the evidence would inform. A narrowly scoped request is easier to review, safer to collect and less likely to expose unrelated data. These are proposed requests to authorized owners, not instructions to run commands on their systems.

| Candidate constraint | Evidence that may support it | Counterevidence or next distinguishing check |
|---|---|---|
| Serial CPU execution | One service thread makes progress near its CPU-time limit; demand exceeds completion rate | Attributed thread wait dominates while compute time remains small; check locks and local entitlement |
| CPU quota | Service uses its allowed CPU-time budget; throttle events and runnable work increase | Valid service accounting shows no quota contention in the affected interval |
| Memory capacity pressure | Available memory falls, reclaim or active paging rises, pressure increases | Reliable local memory metrics show no pressure under matched demand; investigate bandwidth/latency or other waits |
| Device I/O queueing | Attributed read/write durations and outstanding requests rise | Device timings remain normal for the affected requests; check cache, remote or software queueing |
| Network/remote delay | Remote stage timing and request-level delay rise | Compare dependency processing time with client-perceived time and relevant transport observations |
| GPU input starvation | Input queue frequently empty, completed work falls, device busy time drops | Matched input remains available while device work itself takes longer; inspect device-stage timing |

A negative result can only weaken the hypothesis it actually tests. Low host RAM pressure, for example, does not refute a container memory limit. Normal average device latency does not exclude a small subset of slow requests. Check scope and data quality first.

### 10.2 Choose the appropriate confidence statement

Use the following classroom vocabulary; it is not a formal probability scale or an enterprise incident classification standard.

| Confidence label | What it means here |
|---|---|
| Unresolved | Evidence is inadequate or competing explanations remain indistinguishable. |
| Plausible | A proposed mechanism is consistent with the evidence, but a distinguishing test is missing. |
| Best-supported within supplied case | The provided observations and replay favor the mechanism over the alternatives examined, subject to limitations. |
| Verified for a stated controlled model | The observed or supplied result establishes a narrow relationship within a defined model; identify the evidence class and assumptions. |

Do not promote a synthetic model conclusion to a verified real-world diagnosis. Even an actual controlled comparison must establish equivalent work, valid measurement and a credible mechanism before supporting a causal claim. Lack of evidence for an alternative is not necessarily evidence against it.

### 10.3 Example of a disciplined handoff

> Supplied Case L12-A shows a successful-request p95 increase from 100 to 250 ms under matched arrivals. Read-stage delays and device queueing coincide with increased memory pressure. Reclaim-related storage contention is plausible, while an independent storage issue and remote dependency delay remain alternatives. Per-process paging/I/O attribution and matched dependency timing are unavailable. Request these scoped summaries from the responsible owners; do not alter the system. All observations are synthetic and the paper replay demonstrates only a sufficient read-delay mechanism.

A handoff must communicate impact, evidence, confidence, limitations and the next owner/check. It must not conceal uncertainty behind a technical-sounding explanation.

## 11. Guided practical activities — supplied evidence only

**Purpose:** practise diagnosis rather than perform an actual incident response. **Tools:** paper, calculator or an existing private text editor. No installations, network calls, privileged commands, real log inspection, load generation, restarts or configuration changes. The existing module safety contract applies to all activities. Optional live monitoring is not needed for this lesson. If the environment is unsafe or unavailable, paper calculations are sufficient.

Use each case's evidence as given. Preserve the original tables, record calculations separately, identify at least two hypotheses with predictions and counterevidence, and write a short redacted handoff. Attempt each case before reading its solution. Cases are fictional and independent of the later formal labs and project.

### 11.1 Guided Case A — Read-path slowdown and memory pressure

**Context:** a fictional document-processing service reads inputs, preprocesses, computes and returns a response. There are two independent 60-second replay windows with identical request input, software version and expected output contract. Each has 6,000 arriving requests, starts with no outstanding work, and counts failures within completions; no extra drops/cancellations are assumed. The host has 4 logical CPU slots and 16 GiB RAM. CPU, memory, disk and NIC statistics are host-level, not attributed to individual requests. Nonfailed completions are the success proxy; semantic correctness has not been independently verified. The p95 summaries apply to successful completions only; raw request-level latencies are not available. All values are SUPPLIED-SYNTHETIC.

| Metric | Baseline 10:00–10:01 UTC | Incident 10:01–10:02 UTC |
|---|---:|---:|
| Arrivals | 6,000 | 6,000 |
| Total completions | 5,940 | 5,400 |
| Failed completions | 30 | 120 |
| Successful-request p95 (ms) | 100 | 250 |
| Queue size (end-of-window sample, waiting only) | 40 | 550 |
| Host CPU busy resource-seconds | 144 | 120 |
| Host RAM available (GiB) | 6 | 0.5 |
| Host swap-out (MiB/s, mean) | 0 | 20 |
| Memory PSI some avg10 (% at window end) | 0.1 | 24 |
| Device IOPS | 200 | 500 |
| Device mean I/O duration (ms) | 2 | 20 |
| Device mean outstanding count (approximate) | 0.4 | 10 |
| NIC RX rate (MB/s) | 15 | 15 |
| Dependency request timing | UNKNOWN | UNKNOWN |
| GPU activity | UNKNOWN | UNKNOWN |

The device queue estimates use matched steady device scopes, not the growing application queue. The PSI and queue end samples are not 60-second averages. There are no real logs or actual incidents.

```text
10:00:00Z case=L12-A component=service event=workload status=normal
10:01:00Z case=L12-A component=monitor event=latency_alert status=active queue_trend=growing
10:01:05Z case=L12-A component=reader stage=read status=slow
10:01:15Z case=L12-A component=worker stage=compute status=ok
10:01:30Z case=L12-A component=os event=memory_reclaim status=active
10:01:45Z case=L12-A component=service stage=request status=timeout
```

The alert time marks the report of a symptom, not proof of the exact first slow request. The extract is selective, not the complete sequence of underlying system events.

**Your tasks:**

1. State the symptom, scope, expected behavior and impact without asserting a cause.
2. Calculate successful throughput, error fractions, end outstanding work, p95 change, CPU utilization, available RAM fraction and disk outstanding-count approximation for both windows. Explain the difference between the waiting-only queue and all outstanding requests.
3. Make a timeline with the key log events and metric windows. Label what each event actually reports.
4. Compare H1 independent storage contention, H2 reclaim/paging-related I/O, and H3 remote storage delay. Specify predictions and counterevidence for each.
5. Choose a targeted, read-only evidence request from the service owner and one from the host/dependency owners; explain which alternatives they address.
6. Use the §7.3 paper replay as a minimal model. Explain why it reproduces a delay pattern without establishing the initiating cause of the real symptom.
7. Write a concise escalation/handoff statement with confidence and missing evidence.

<details>
<summary>Worked solution — open after your attempt</summary>

**Impact and calculations:**

| Derived value | Baseline | Incident |
|---|---:|---:|
| Nonfailed completions | 5,910 | 5,280 |
| Successful throughput | 98.5/s | 88/s |
| Completion-based error fraction | 0.5051% | 2.2222% |
| Outstanding at end | 60 | 600 |
| Implied in-service at end (outstanding minus waiting, if same scope) | 20 | 50 |
| CPU busy fraction (240 CPU-s denominator) | 60% | 50% |
| Available RAM fraction | 37.5% | 3.125% |
| Approximate device mean outstanding I/O | 0.4 | 10 |

Successful throughput decreased by 10.5/s, or about 10.66% of baseline. End outstanding work increased from 60 to 600 (10×), but the two windows are independent snapshots. p95 increased by 150 ms, or 150%, to 2.5× baseline. Mean swap-out implies 20 × 60 = 1,200 MiB transferred during the incident if the mean is correctly defined; this is not swap occupancy. The memory PSI value is a recent stall-time summary, not 24% of RAM occupied. The queue sample is consistent with the given outstanding count, but does not identify the resource on which requests wait.

**Diagnostic reasoning:** the host CPU busy fraction falls while device queueing and memory pressure rise. H2 is a plausible upstream mechanism: reclaim or paging may compete for storage and delay input. H1 is also plausible and could coexist with H2; H3 cannot be evaluated from the available dependency timing. A normal compute outcome in one log is not evidence of normal compute duration across the window. A reclaim warning recorded at 10:01:30 does not establish that reclaim began after the read slowdown; the two log boundaries differ.

H1 would predict attributed device-read delays even without relevant pressure; normal attributed read latency would weaken it. H2 predicts relevant pressure/reclaim and attributable paging or reclaim-related I/O during the slowdown; evidence of absent relevant memory pressure under matched work would weaken it. H3 predicts delayed remote operations on affected requests; confirmation that those requests never depend on remote reads would weaken it.

**Next checks:** request matched read-stage breakdowns (local/cache/remote) from the service owner. Request relevant memory pressure, page-fault/paging activity and per-workload I/O attribution from the host owner; if the stage breakdown reveals remote work, ask the dependency owner for matched timing. Do not collect unrelated data. The provided paper replay demonstrates that added read time can explain a 150 ms single-request delay under fixed sequential assumptions, not why memory pressure or storage queueing occurred. Conclusion: read-path delay with memory and device contention is plausible; attribution and actual cause remain unverified. If equivalent symptoms occur in a real service, report impact to the owner without attempting remediation.

</details>

### 11.2 Guided Case B — Remote-fetch timeout with a lightly utilized link

**Context:** a fictional API calls a remote dependency. Both independent windows are 10 s and contain 500 arrivals, all completed, with failures included in total completions. The same inputs and expected result contract are used. The 1 Gb/s link is nominal and RX statistics refer to the local host interface. The latency population is successful completions. No actual remote endpoint is contacted.

| Metric | Reference | Incident |
|---|---:|---:|
| Successful completions | 495 | 470 |
| Successful p95 (ms) | 80 | 200 |
| Host CPU busy (aggregate %) | 30 | 32 |
| Available RAM (GiB) | 5 | 5 |
| Local device mean I/O duration (ms) | 3 | 3 |
| Local RX bytes delta (decimal MB) | 140 | 150 |
| Local interface drop delta | 0 | 0 |
| Remote dependency processing p95 | UNKNOWN | UNKNOWN |
| Attributed TCP retransmission count | UNKNOWN | UNKNOWN |

```text
11:00:01Z case=L12-B stage=request status=ok
11:10:03Z case=L12-B stage=remote_fetch status=slow
11:10:07Z case=L12-B event=timeout stage=remote_fetch
```

The windows start at 11:00:00 and 11:10:00 UTC. Only a few selected log records are supplied.

**Tasks:** calculate success rates, completion-based errors, incident RX rate and nominal link fraction, and the p95 ratio/increase. Compare two hypotheses: slow dependency handling and transport/path delay. Write one prediction and one potential falsifier for each. Request exactly two safe evidence packages, stating owners and matched time windows. Explain why a local interface drop delta of zero and low nominal utilization cannot establish a healthy path.

**Paper reproduction plan:** a fictional sequential request has 20 ms local work, 30 ms dependency handling and 20 ms combined transport/wait time under reference conditions. The modeled deadline is 200 ms inclusive of all stages, and the request is classified as a timeout if its modeled required duration exceeds 200 ms. Compare two variants separately: one adds 150 ms to dependency handling; the other adds 150 ms to transport/wait. Keep all other values fixed. Compute the modeled required duration and classification. These are not actual observed timeout latencies; a real application might cancel early, retry or report on another boundary.

<details>
<summary>Worked solution — open after your attempt</summary>

Goodput proxy: 49.5/s versus 47/s. Failed counts: 5 and 30. Error fractions: 1% versus 6%. Successful p95 increased by 120 ms, to 2.5× baseline (150% increase). RX rates: 14 and 15 MB/s, or 112 and 120 Mb/s. The incident nominal RX fraction is 120/1,000 × 100% = 12%; reference fraction is 11.2%. These ratios describe byte accounting relative to nominal link rate, not actual path utilization. The host disk mean is unchanged, but this does not rule out every local resource issue.

H1 predicts increased dependency processing or queue wait for the affected calls. Reliable request-correlated remote handling evidence remaining normal while client wait increases weakens that specific explanation. H2 predicts increased time outside dependency handling, possibly with transport delay/retransmission evidence. Matching records showing the extra delay entirely inside the dependency would weaken the proposed transport-dominant mechanism. Neither a timeout nor zero local interface drops proves either hypothesis. A connection pool wait, retries or another application dependency could also contribute.

Evidence request 1: service/dependency owners' matched client and remote request timing summaries with request-population definition, sanitized correlation and both 10-second windows. Evidence request 2: authorized network/transport owner's scoped retransmission and timing summaries for the corresponding connections and windows, if already available. If they do not exist, preserve UNKNOWN; no probes or packet capture are authorized.

Paper replay: reference required duration = 20 + 30 + 20 = 70 ms. Slow-dependency variant = 20 + 180 + 20 = 220 ms. Slow-transport variant = 20 + 30 + 170 = 220 ms. Both exceed the 200 ms deadline. The same modeled symptom can have two distinct mechanisms; matching stage attribution is necessary to distinguish them. Actual successful-request p95 and the paper timeout model are separate examples, not identical measurements.

Decision: unresolved; both mechanisms are plausible. Escalate the real equivalent to the responsible service owner if impact persists.

</details>

### 11.3 Guided Case C — GPU underfeeding or changed workload?

**Context:** two fictional 20-second measurements of a model-serving application. Both use the same model version and success criterion, but the request mix changes. All 200 requests in each window complete successfully under the supplied completion classification; semantic output quality is UNKNOWN. Input token counts are supplied totals, not actual customer data. Device busy percentage is a sampled activity metric and does not establish achieved FLOP/s.

| Metric | Window A | Window B |
|---|---:|---:|
| Successful requests | 200 | 200 |
| Input tokens processed | 20,000 | 40,000 |
| Output tokens generated | 10,000 | 10,000 |
| Successful-request p95 (ms) | 120 | 220 |
| GPU busy (%) | 80 | 55 |
| GPU memory used / capacity (GiB) | 6 / 8 | 6 / 8 |
| Input queue empty fraction of sampled times (%) | 5 | 40 |
| CPU preprocessing stage p95 (ms) | 20 | 70 |
| Per-request GPU completion timing | UNKNOWN | UNKNOWN |

```text
12:00:00Z case=L12-C event=reference_mix avg_input_tokens=100
12:10:00Z case=L12-C event=longer_input_mix avg_input_tokens=200
12:10:05Z case=L12-C stage=preprocess status=slow
12:10:10Z case=L12-C stage=gpu_input status=waiting
```

**Tasks:** compute request/s, input and output tokens/s, mean input tokens/request, GPU memory occupancy and p95 change. Identify the confounder. Propose CPU/input-pipeline starvation and changed work as explanations; explain why they may be linked. State what data is needed to distinguish them from an actual GPU execution slowdown. Plan an A/B paper comparison with matched input lengths and identical output requirements. Do not run any model or allocate a GPU.

<details>
<summary>Worked solution — open after your attempt</summary>

Request throughput is 10/s in both windows. Input processing rates are 1,000 and 2,000 tokens/s; output rates are both 500 tokens/s. Average input length rises from 100 to 200 tokens/request. GPU memory occupancy is 6/8 × 100% = 75% in both. Successful p95 increases by 100 ms, to approximately 1.833× baseline (83.33% higher). Preprocessing p95 rises from 20 to 70 ms; do not subtract that difference from the application p95 to infer the remainder. The individual requests underlying the percentiles may differ.

The longer inputs are a confounding change when evaluating a claim that the GPU configuration became less efficient. More input work may slow preprocessing and reduce input availability, which could explain lower sampled GPU activity. The greater empty-queue fraction supports a starvation hypothesis but is not sufficient to establish an exact causal chain. If matched input is consistently ready while measured GPU completion duration rises, input starvation as the dominant mechanism is weakened; device-side execution becomes more plausible. Request matched input/output shapes, per-request preprocessing/queue/GPU completion timings and the precise device metric scope. Keep batch settings, model, quality and execution boundaries constant for the proposed comparison. The comparison is planned, not executed. Conclusion: the symptom is represented in the fictional fixture, but the GPU-efficiency claim is unresolved because work changed and device timing is missing.

</details>

### 11.4 Practical completion gate

To complete this lesson activity, produce the three case worksheets with correct units and denominators, one timeline each, at least two hypotheses per case, a discriminating evidence request, a paper reproduction or comparison plan, and explicit UNKNOWN values. State exactly which tasks were calculated and which were merely planned. Do not mark live diagnosis, real recovery or independent project mastery as achieved.

## 12. Independent practice and common misconceptions

Attempt the following exercises without the worked answers. Use a calculator for arithmetic if needed, but explain your reasoning in your own words. All inputs are fictional. Questions 15–18 require short written investigations, not just numerical answers.

### 12.1 Exercises

1. Rewrite “the server CPU is broken” as a symptom statement using a supplied baseline p95 of 60 ms, incident p95 of 150 ms, matched workload and a 30-second window. Do not invent a CPU observation.
2. Classify the following as observation, assumption, hypothesis, prediction or decision: (a) log reports `status=timeout`; (b) input size stayed fixed (not yet verified); (c) remote queueing delayed requests; (d) matched dependency wait should rise; (e) request the dependency timing from its owner.
3. Parse `09:15:20Z case=X component=writer stage=flush status=slow duration_ms=42`. Identify what is known and two things that remain unknown.
4. Event time is 09:15:20.000Z and collection time 09:15:20.350Z on a common reliable clock. Calculate the collection delay in milliseconds. Does it measure request latency?
5. Convert 09:15:20Z to UTC+05:30 on the same date. In a half-open window [09:15:00Z, 09:16:00Z), does an event exactly at 09:16:00Z belong to the window?
6. A 10-second sample contains 800 arrivals, 760 completions including 20 failures, with 10 outstanding at the start and no other entries/exits. Calculate arrival rate, total completion rate, success proxy rate, error fraction and end outstanding.
7. Successful p95 increases from 60 to 150 ms. Find absolute increase, ratio and percentage increase. Explain why this is not a speedup.
8. RX counters move from 200 to 260 decimal MB over 5 s; the nominal link is 1 Gb/s. Calculate RX MB/s, Mb/s and nominal rate fraction. What does it not establish?
9. A device reports 400 IOPS and mean duration 15 ms under approximately stable matching scope. Estimate outstanding I/O. Explain why this is not the service's queue size.
10. One window reports 0 recorded local interface drops; another reports `UNKNOWN`. Explain the different evidence meanings.
11. A reference request has sequential stage durations 15, 40 and 25 ms. The middle stage alone rises to 100 ms. Calculate both durations and the absolute difference. What causal conclusion is justified for this paper model?
12. A model has local work 30 ms, remote work 40 ms and transport wait 20 ms. Deadline = 180 ms; add 100 ms to remote work in one variant, and separately add 100 ms to transport wait in another. Classify the modeled outcomes under the same rule as Case B.
13. Estimate uncompressed raw record volume for 250 events/s, 160 B/event, 60 s. Give MB using decimal units. Why is the result not an actual storage bill?
14. Baseline p95 for successes is 100 ms. Incident p95 for all completions is 95 ms but error count rises. Explain why the apparent improvement is not a valid comparison.
15. A storage-read stage slows while active paging rises. Formulate independent-device and reclaim-related hypotheses, one prediction and one potentially disconfirming observation for each. Choose a scoped check.
16. Two components report events 20 ms apart, but clock offsets are UNKNOWN. How should you record their ordering? What information would improve the timeline?
17. Redact this fictional record: `case=Z time=08:00Z user=DEMO_USER host=DEMO_HOST token=DEMO_KEY body=DEMO_BODY stage=fetch status=timeout`. Retain only fields needed for the investigation and explain your choices.
18. A real device reports write errors and seems to contain important work files. A proposed test would fill its storage. State the correct decision, the safe handoff and why a paper case is acceptable here.

### 12.2 Answer guidance

1. In the specified 30-second incident window, reported p95 rose from 60 to 150 ms compared with a matched baseline. The latency population (successful requests or all completions) is not specified; confirm it before interpreting the comparison. Cause unknown. The given information does not establish CPU failure.
2. (a) Observation about the log; (b) assumption; (c) hypothesis; (d) prediction; (e) decision/next check.
3. UTC time, case alias, writer component, flush stage, producer-defined slow status and reported 42 ms duration. Unknown examples: exact durability guarantee, device attribution, root cause, total request latency.
4. 0.350 s = 350 ms. It measures the modeled collection delay, not request latency.
5. 14:45:20+05:30. No; the end timestamp is excluded by the specified convention.
6. 80 arrivals/s; 76 completions/s; 740 nonfailed completions / 10 = 74/s; 20/760 × 100 ≈ 2.6316%; outstanding = 10 + 800 − 760 = 50.
7. +90 ms; 2.5× baseline; +150%. Latency grew, so this ratio is not a performance improvement.
8. 12 MB/s; 96 Mb/s; 9.6% of nominal link rate. It does not establish actual wire utilization, path latency, remote health or absence of packet loss.
9. 400 × 0.015 = 6 outstanding I/O requests approximately. Device and application populations differ.
10. Zero is a recorded value within the specified counter scope and valid interval; UNKNOWN means unavailable or unreliable evidence. Neither justifies a claim of no end-to-end loss.
11. Reference 80 ms; variant 140 ms; +60 ms. Under the stipulated fixed sequential model, the middle-stage increase explains the modeled additional duration. The real reason a stage slows is not established.
12. Reference 90 ms (within deadline); each variant 190 ms (timeout in the model). Two different mechanisms can produce the same symptom.
13. 250 × 160 × 60 = 2,400,000 B = 2.4 MB. Compression, metadata, transport, indexes, retention and pricing are not modeled.
14. Populations differ; fast failures can reduce all-completion latency even as successful requests worsen. Obtain success latency, failed latency and error fractions using matched scope.
15. Independent device contention predicts attributed device waiting even without pressure; normal attributed device timing weakens it. Reclaim-related I/O predicts relevant memory pressure and correlated paging/reclaim I/O; validated absence of relevant pressure weakens it. Request aligned service read-stage breakdown and attributed I/O/reclaim summaries from authorized owners.
16. Report nominal recorded timestamps but ordering as uncertain across clocks; obtain clock offset/uncertainty and trustworthy correlation records. Do not compute a precise cross-host causal delay.
17. `case=Z time=08:00Z stage=fetch status=timeout`. Keep the synthetic case alias, time, stage and outcome. Remove identifying and secret-bearing fields and unnecessary payloads. Do not modify actual raw evidence.
18. Stop; do not fill storage, delete files or modify settings. Notify the responsible owner with approved symptom/scope and risk information. Use supplied evidence for learning; actual fault induction is unnecessary and unauthorized.

### 12.3 Common misconceptions and correction table

| Misconception | Correct interpretation |
|---|---|
| An ERROR line is a root-cause report. | It reports an event at a specific component and boundary. |
| No warning means no problem. | Logging may be incomplete, and slow successful work may produce no warning. |
| All timestamps are comparable after converting to UTC. | Clock accuracy, dates, time sources and event definitions still matter. |
| The highest metric on a dashboard is the bottleneck. | Identify matched work, relevant resource scope, waiting and attributable mechanism. |
| Zero local packet drops means the network is healthy. | Interface counters have limited coverage; path and remote delay remain possible. |
| A lower GPU busy percentage proves inefficient GPU execution. | Workload, input availability and measured useful work matter. |
| Correlation proves cause. | Correlated observations guide hypotheses; competing mechanisms need discriminating evidence. |
| A small replay proves the cause of the original incident. | It establishes a limited modeled behavior, not necessarily the actual initiating mechanism. |
| More detailed logging is always beneficial. | It can consume resources, affect timing and expose private data. |
| Reproduction means making a real system fail. | Use the smallest authorized and safe example; synthetic replay is sufficient here. |
| If a check cannot run, its result is zero. | Record UNKNOWN or not performed. |
| Recovery proves the root cause was removed. | Restoration and causal verification are separate claims. |

## 13. Learning outcomes, mastery verification and revision sheet

### 13.1 Expected learning outcomes

You should now be able to read a sanitized event, separate event time from collection time, describe the symptom in measurable terms, calculate impact from matched populations, identify a potentially constraining path, create competing testable hypotheses, choose an authorized discriminating check, and propose a safe minimal replay with explicit limitations. You should also know when to stop and escalate instead of attempting unsafe remediation.

### 13.2 Closed-book mastery assessment

Attempt these ten questions without referring to the lesson. Use only supplied data and a calculator. Each answer must include reasoning and limitations where relevant.

1. Define log record, symptom, hypothesis, prediction and counterevidence. Explain how they differ in an investigation.
2. State why log severity, user impact and incident severity are not interchangeable. Give a fictional example.
3. An event occurs at 14:20:00.100Z and is collected at 14:20:00.600Z using a common clock. Calculate the collection delay. Explain why the same subtraction may be invalid across unsynchronized hosts.
4. A 20-second window contains 1,000 completions including 40 failures. Calculate successful throughput and completion-based error fraction. If all 1,050 arrivals were distinct, there were no other exits and the initial outstanding count was zero, calculate final outstanding.
5. Successful p95 changes from 100 to 250 ms under matched conditions. Calculate absolute change, ratio and percentage increase, and state what is not proven.
6. A log says `timeout stage=remote_fetch`. Application latency is high, nominal local NIC utilization is 12%, and local disk mean latency is normal. Propose remote dependency wait and local transport/path delay as alternatives. State a prediction and a disconfirming observation for each, request aligned remote timing and retransmission/transport information through the authorized owners, and explain why low NIC utilization cannot refute path delay. Do not claim a cause.
7. Explain the difference between a supplied replay, a planned minimal reproduction and an actually executed authorized reproduction. Describe how to keep a comparison controlled.
8. A sequential paper model has local processing 25 ms, read 50 ms and return 25 ms. Change only read to 125 ms. Calculate both modeled durations and explain the narrow conclusion and its limitation.
9. A log includes a fictional API key and a request body. Explain what to remove, what to retain, how to handle originals, and what to do if sensitive real data is accidentally encountered.
10. A service becomes faster after an owner-authorized change, but workload size also fell and correctness is UNKNOWN. Can you declare the cause verified or service recovery accepted? Explain which matched evidence is needed and when to escalate.

<details>
<summary>Mastery answer key</summary>

1. A log is an emitted record; a symptom is a departure from expected behavior; a hypothesis proposes a mechanism; a prediction describes expected evidence under that mechanism; counterevidence contradicts or weakens the claim. A log does not itself prove a cause.
2. A producer's ERROR classification may concern a retried operation that ultimately succeeds; many slow successful requests may severely affect users without an ERROR. Actual severity requires scope, urgency, risk and policy.
3. 0.500 s = 500 ms. Unknown clock offset can invalidate cross-host subtraction. Timezone conversion alone does not synchronize clocks.
4. Nonfailed completions = 960; 960/20 = 48/s; 40/1,000 × 100 = 4%; final outstanding = 1,050 − 1,000 = 50 under the stated accounting assumptions.
5. +150 ms, 2.5×, +150%. Describes a successful-request latency symptom only; does not establish resource saturation, cause, or the experience of failed requests.
6. Remote handling predicts increased request-correlated remote queue/processing duration; matched normal remote handling with excess client wait weakens it. Path/transport delay predicts increased time outside remote handling and possibly relevant transport symptoms; matched evidence attributing the extra delay entirely to remote processing weakens that specific mechanism. Ask service and dependency owners for aligned request-level or suitable summary timings and network owner for authorized matched transport/retransmission data. Low local link activity and normal local mean disk latency cannot rule out path or remote delay; timeout alone is not a root cause. If evidence remains missing, record UNKNOWN and escalate according to impact.
7. A supplied replay is fictional evidence; a plan is a proposed test not yet performed; an executed reproduction has collected evidence with its own scope and conditions. Match work, output criterion, environment and measurement boundaries, vary the factor of interest, record predictions and preserve results. Never intentionally disrupt a real system for this lesson.
8. Reference 25+50+25 = 100 ms; variant 25+125+25 = 175 ms; +75 ms is fully explained by the stipulated read-duration change within the model. The initiating cause of slow reads in a real system remains unverified.
9. Remove secrets, payloads and unnecessary identity data; retain approved aliases, time, stage and outcome as needed. Keep sanitized copies separate, never alter or share actual originals outside authorization. If real sensitive information is encountered, stop sharing and notify the responsible owner.
10. No. Smaller work confounds the comparison, correctness is missing, and temporal association does not establish causation. Request matched workload, correct outputs, comparable performance/error evidence, exact authorized change and attributable mechanism. Report uncertainty and escalate unresolved risk or production impact.

</details>

### 13.3 Proposed lesson completion criteria

Score one point per fully correct mastery answer. Aim for at least 8/10 initially, then revisit all incorrect questions and demonstrate all ten correctly before recording lesson mastery. Questions 6, 7 and 9 are mandatory safety/evidence-reasoning gates; incorrect diagnostic claims, unauthorized tests or privacy breaches invalidate the attempt regardless of score. Complete the guided cases independently and explain at least one counterexample to your preferred hypothesis aloud. This is a lesson-level instructional check, not the later module-wide assessment rubric or a certification of actual system performance skills.

If you need remediation, revisit §3–4 for event interpretation, §5 and §10 for hypotheses, §6 for calculations, §7 for controlled reproduction, or §8 for redaction. Correct the worksheet before repeating the assessment. Do not declare success just because you have read the answers.

### 13.4 Formula and reasoning revision sheet

| Concept | Formula or rule | Essential condition |
|---|---|---|
| Event collection delay | collection time − event time | Comparable clocks and boundaries |
| Absolute latency change | incident − baseline | Same metric and units |
| Latency ratio | incident / baseline | Nonzero comparable baseline |
| Percentage increase | (incident − baseline) / baseline × 100% | Nonzero baseline; sign matters |
| Successful throughput | nonfailed or verified correct completions / elapsed time | Define success; do not claim unverified correctness |
| Completion error fraction | failed completions / all completions × 100% | Same population, nonzero completions |
| Outstanding work | start + arrivals − completions | Consistent counts; no omitted exits/entries |
| Counter rate | (end − start) / elapsed time | Valid counter continuity and scope |
| Nominal RX fraction | RX Mb/s / nominal Mb/s × 100% | Not necessarily wire utilization |
| Approximate device outstanding I/O | IOPS × mean duration in seconds | Stable, matched device scope |
| Sequential replay time | sum of nonoverlapping stage durations | No overlap or omitted relevant work |
| Raw log volume estimate | events/s × bytes/event × seconds | Estimate only; exclude unspecified overhead |

Final reasoning rule: **Observation → hypothesis → prediction → safe check → result → decision.** Include an alternative explanation, a limitation and a responsible next step. Unknown stays unknown. Correlation is not causation. A timeout is a symptom at a reporting boundary. A synthetic replay is not a real incident reproduction.

The next lesson, `13-safe-troubleshooting-workflow-and-escalation.md`, develops authorization, stop conditions, safe remediation decisions, recovery verification and escalation. The later laboratory and project phases integrate the entire module. Complete the present lesson and its mastery check before progressing.
