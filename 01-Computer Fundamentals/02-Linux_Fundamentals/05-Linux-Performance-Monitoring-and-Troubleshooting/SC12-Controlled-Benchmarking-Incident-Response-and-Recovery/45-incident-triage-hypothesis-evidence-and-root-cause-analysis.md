# 45 — Incident Triage, Hypothesis, Evidence and Root Cause Analysis

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/`  
**Position:** 45/66 — theoretical lesson with guided practical work.  
**Estimated study:** 2–3 hours plus prerequisite remediation (proposed estimate, not a mastery deadline).

## 1. Purpose, prerequisites and outcomes

A monitoring tool can show that a CPU is busy, a process is blocked or a service has exited. None of those observations alone explains why the user cannot complete a request. This lesson combines the commands learned earlier into a method for finding, testing and communicating explanations. It is the bridge between individual diagnostic skills and the controlled remediation lesson 46, Lab 08 and the inference-host incident project. It does not grant authority to respond to a production incident, define enterprise incident policies or teach advanced distributed observability platforms.

Before beginning, revisit lessons 34–44 (bottleneck classification, OOM, disk capacity, blocked I/O, process failure, execution errors, network and systemd faults, training and inference metrics, benchmarking). Reuse module 02 for ownership, paths, permissions and service management; module 03 for log parsing, validated records, checksums and provenance; module 04 for bounded network tests and health contracts. Stage 0 performance measurement, time units, OS process states and resource models are assumed. Reuse lessons 02, 21, 24 and 25 for baseline design, timing, cgroup scope and PSI. Review [34 — bottleneck classification](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md), [37 — blocked I/O](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md), [39 — execution errors](../SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md), [40 — network errors](../SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md), [41 — service logs](../SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md), [42 — training](../SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md), [43 — inference](../SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md), and [44 — benchmarking](44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md).

**Entry check:** Explain why load average is not CPU utilization; why 503 is not automatically a GPU failure; how to identify your own process and its namespace; how to distinguish application output, stderr and exit status; why UTC and monotonic time serve different purposes; and why a successful `systemctl` command is not a functional test. If you cannot explain an item, review its prerequisite before any live activity. Read-only conceptual work may proceed while a practical gate is pending.

By the end you should independently produce a bounded problem statement, scope and impact record, chronological timeline, evidence inventory, at least two falsifiable hypotheses, a discriminating test, a confidence-qualified causal explanation, an escalation decision and a reproducible handoff. You should distinguish mitigation from proof of cause and know when further investigation is unsafe or unnecessary.

**Study order:** Read sections 2–5, predict the outcomes of section 6 before reading its explanations, perform section 7 only after lab admission (or use its offline path), then attempt section 10 unaided. Keep your evidence report in a private workspace. No paid service, GPU or actual model is needed.

## 2. The incident model: from symptom to investigation

### 2.1 What counts as an incident?

An incident is an unexpected disruption or degradation of an intended operation that warrants coordinated investigation or recovery. A batch job can be late, a filesystem can reject writes, a model can respond incorrectly, or an endpoint can be unreachable. A metric exceeding a threshold is an alert or signal, not necessarily an incident. Conversely a service may be failing silently with every infrastructure graph looking normal. Define expected behavior first: for a toy inference API, the contract could require HTTP 200, a validated JSON result and a response within a specified deadline. A process being alive is not the contract.

| Term | Meaning | Example (ILLUSTRATIVE) |
|---|---|---|
| Symptom | Observable deviation from expectation | Client connection refused |
| Impact | Consequence for a defined population | Five scheduled synthetic tasks cannot run |
| Detection | When someone or a check recognized the symptom | First failed probe recorded at 10:00:07Z |
| Trigger | Event that initiates the causal sequence | Input-path configuration changed |
| Direct failure mechanism | How the system stops meeting its contract | App cannot open required file and exits |
| Contributing factor | Condition that increases likelihood, extent or duration | Startup check did not validate required input |
| Underlying cause | Evidence-supported condition explaining why the failure occurred | Invalid path in the effective configuration |
| Hypothesis | An explanation that can be tested | Another owned listener holds the port |
| Mitigation | Action reducing current impact | Restore a known-good synthetic setting |
| Resolution | Recovery of the agreed contract, with supporting checks | Independent requests and comparable progress pass |

A trigger is not automatically the deepest cause. “The deployment happened” is insufficient: what changed, which effective process used it, and how did that change produce the failure? Likewise a missing validation check may be a prevention opportunity but is not an established historical fact unless evidence shows it was absent. An explanation can contain several necessary conditions; you need not force one label onto the whole incident.

### 2.2 Triage and prioritization

Triage is rapid classification to decide what to investigate first and who needs to help. It is not a full root cause analysis. Start by asking: what is affected, who or what depends on it, since when, whether data integrity or security is threatened, whether the impact is growing, and whether you have authority to investigate. Define the actual environment (VM, container, WSL or host), service instance, version, relevant PID/start identity and boot, namespace, cgroup, client location and request class. Record unknowns explicitly rather than expanding scope by guessing. An isolated lab failure is not equivalent to a multi-tenant outage.

The following is a proposed teaching prioritization, not a universal severity scheme:

| Impact / risk | First action | Boundary |
|---|---|---|
| Possible data loss, security exposure, hardware damage, uncontrolled resource use | Stop your own safe experiment if possible, protect evidence, immediately notify the owner | No investigation beyond authorization; follow established security or hardware escalation |
| Widespread outage or increasing failures | Establish impact, notify service owner and coordinate approved mitigation | Do not wait for perfect causal proof while impact grows |
| Isolated performance degradation | Compare contract and baseline, choose bounded diagnostic tests | Do not introduce a new outage by experimenting |
| Benign alert with no observed contract failure | Validate the alert and scope, record uncertainty | No unnecessary corrective action |

Severity (how serious the impact is) and priority (order and urgency of work) are related but not identical. A small failure threatening data integrity can take priority over a larger but harmless delay. Production organizations supply their own severity, on-call and authorization rules. In this curriculum your role is an investigator of owned fixtures. In a team, designate a decision owner, investigator and communication contact; one person can play all three in a lab, but maintain separate responsibilities. Record actions in a common timeline to prevent overlapping changes. Escalation is not failure: it is a decision to transfer risk or expertise to the appropriate owner.

### 2.3 Architecture and investigation loop

```text
Client -> DNS/network -> socket/listener -> service/runtime -> data/model -> output
                              |                    |             |
                         namespace/cgroup      CPU/RAM       disk/GPU/network
                              |                    |             |
                   status and logs <---- timestamped evidence --> progress

Contract deviation -> scope/impact -> preserve evidence -> compare baseline
       -> competing hypotheses -> predict -> choose discriminating safe test
       -> result supports/rejects/insufficient -> revise explanation
       -> authorized mitigation or escalation -> independent verification
       -> document remaining uncertainty -> lesson 46 recovery workflow
```

Follow the request or data path; do not run every utility indiscriminately. For batch work, substitute input, compute stages and completed records for the client request. Look for where the observed path differs from the intended one. A failed listener may be the consequence of an earlier application exit; adding network capacity cannot fix a missing file. Likewise a GPU waiting for input is not necessarily defective. Each cycle through the loop should narrow an uncertainty or demonstrate that escalation is needed. Record negative evidence as carefully as positive evidence.

## 3. Evidence quality, measurement and timelines

### 3.1 Evidence contract

Use the module's evidence labels consistently. An OBSERVED item must contain the command or test, UTC timestamp, environment/scope, version where relevant, output or artifact and exit status. DOCUMENTED describes a manual-defined behavior; ILLUSTRATIVE explains a concept; SIMULATED is invented workload evidence; RECORDED is historical evidence with known provenance (unknown provenance is unverified); CALCULATED is a result derived from stated inputs; ESTIMATED is a planning estimate; HYPOTHESIS is untested; VERIFIED FINDING requires scoped independent evidence plus a discriminating test and stated uncertainty. PENDING / BLOCKED means a required check could not run. A verified conclusion *within a simulation* does not become an observed real incident. An executed synthetic file test is OBSERVED for that test only, not evidence of a real service failure.

For each evidence item record ID, collection time, event time if present, source, host/namespace/cgroup/boot scope, target and identity, exact command with sanitized arguments, units, sampling window, raw status, raw artifact reference, integrity hash and relevant limitation. Keep raw logs restricted; never collect process environments, secrets, customer payloads, unrelated users' process arguments or full unrelated journals. Share a minimal redacted derivative separately and record the transformation. Hashes detect changes relative to a known hash; they do not authenticate a source by themselves. Preserve original evidence before changing configuration when safe; safety and urgent authorized mitigation take precedence over exhaustive collection.

Missing data is not zero and permission-denied is not a negative observation. “No listener seen” is only meaningful for the queried address, protocol, namespace and time, with appropriate visibility. A successful collection command can still capture the wrong PID, stale data or incomplete window. Two dashboards derived from the same counter are not independent confirmation. Prefer an application contract plus a separate resource or system observation. A log line claiming a cause is itself a report, not a guarantee that the explanation is correct.

### 3.2 Build a comparable baseline

A baseline describes how the same workload behaves under known acceptable conditions. Record input size/hash, software/configuration version, concurrency, response contract, resource entitlement and cache/warm-up condition, sampling scope and interval. Compare the incident against the nearest relevant good period, not an arbitrary idle host. For fixed work, compare completions, correctness, wall time, resource activity and errors. Use three bounded repeated trials when admitted and report median and range; for historical incidents use comparable logged windows instead. Do not manufacture a baseline if one was not collected. A historical record from a different machine or request population is contextual evidence, not a controlled control group. Distinguish initial cumulative reports from interval data (lesson 11/15); record actual elapsed interval for rates. Note overhead and sampling gaps, and avoid running intensive tracing or benchmarking during a fragile incident. For short-lived events use the appropriate existing logs rather than pretending a three-second aggregate captured an earlier failure.

ILLUSTRATIVE: baseline median of three comparable requests is 120 ms (110,120,130 ms), incident median is 400 ms (360,400,440 ms). Ratio = 400/120 = 3.33; increase = (400−120)/120 ×100 = 233.33%; incident range = 440−360 = 80 ms versus baseline 20 ms. This is a small teaching comparison, not production tail statistics. If workload changed from one request to eight concurrent requests, do not attribute the difference solely to a configuration change. If failures were excluded, disclose the population and failure count. Averages may conceal individual stalled workers.

### 3.3 Time alignment and reconstruction

UTC wall-clock timestamps are useful for cross-source correlation; monotonic elapsed time is appropriate for measuring durations within its clock domain. Wall time can jump, hosts can disagree and monotonic origins from different boots or hosts cannot be directly subtracted. Record boot ID privately, source timezone, precision, collection delays and known clock offsets; if uncertainty exceeds the event separation, report the order as uncertain. Distinguish event time from ingestion or retrieval time. An alert at 10:01 could refer to a condition that began before the previous sampling window. Use half-open windows `[start,end)` for rate calculations, preserving events on boundaries exactly once. Do not sort only by a formatted time string when timezones differ. Do not invent a timestamp for an undated log. Preserve the original order of equal-time records and note that their relative order may be unknown.

A timeline is not just a list of errors. Include last known good, first known bad, detection, relevant change, evidence collection, authorized intervention and verification. Record source and scope for each event. The first visible symptom is an upper bound on when the failure was detectable at that location, not necessarily the actual start. A gap in logging is not proof that nothing happened. A recovery check marks observed recovery at its time; it does not prove long-term stability.

| Timeline field | Example |
|---|---|
| Event time and precision | 10:00:06Z, seconds |
| Collection time | 10:00:10Z (if supplied) |
| Evidence ID / source | C03 / app exit record |
| Scope | Fictional `lab-perf`, private loopback |
| Event | Exit code 1, missing fixture |
| Interpretation / uncertainty | Input-path hypothesis; exact errno not supplied |

## 4. Selecting tools by question, not habit

The following is an integration map of earlier lessons, not a new command tutorial. **All commands are DOCUMENTED examples, not executed here.** Variables `p`, `port`, `start`, `end` below are explanatory placeholders: define and validate the owned PID (including start identity), numeric approved port, UTC bounds and private service first; never paste undefined placeholders. Use only an admitted ordinary-user disposable lab, already authorized observations, trusted installed tools and appropriate namespaces. Check `command -v`, local help/version and return status; optional unsupported metrics remain pending. Never elevate privileges to retrieve evidence. For sampling, retain at most three interval observations (e.g. `vmstat 1 4`, discard initial cumulative CPU/rate report; process/memory fields are snapshots), one collector group at a time, no repeated polling beyond the module cap. Prefer existing records to load generation. No whole-host scans on shared systems.

| Diagnostic question | Targeted evidence / commands | Interpretation limit and next check |
|---|---|---|
| Is expected output correct? | Existing contract probe; compare status, JSON and intended result | HTTP 200 alone may conceal wrong results; check independent functional result |
| Did an owned process exit or stall? | `ps -p "$p" -o pid,ppid,stat,etime,comm`; owned job wait record | Snapshot and PID reuse; correlate start identity and progress, not a signal request |
| Is CPU constrained? | `vmstat 1 4`, optional `mpstat -P ALL 1 3`, `pidstat -u -p "$p" 1 3` separately | Aggregate idle can hide one busy core or quota; compare task progress and entitlement |
| Is memory causing stalls? | `free -b`, selected `memory.events` and PSI in verified cgroup, `vmstat` si/so | Occupancy is not current pressure; correlate interval stalls and OOM events; never force OOM |
| Is storage on the request path? | `findmnt -T .` on known local lab path, `df -Pk .`, `df -Pi .`, optional `iostat -xz 1 4` | Capacity and latency differ; initial cumulative row omitted, map device, account cache and virtual storage |
| Is a port actually listening? | `ss -ltnp "sport = :$port"` in verified private namespace | PID information may be restricted, different bindings/families matter; verify owner and expected address |
| Is name resolution failing? | Recorded result of approved `getent ahosts` query; lesson 40 bounded loopback client | NSS may not be DNS; no outside probes required; distinguish resolution, connect and application errors |
| Did a service fail at execution or initialization? | `systemctl show lab-perf.service -p LoadState -p ActiveState -p SubState -p Result -p MainPID -p ExecMainCode -p ExecMainStatus` | Properties are current/last invocation state; correlate exact invocation with logs; no modification |
| Which relevant event occurred first? | `journalctl -u lab-perf.service -b --since "$start" --until "$end" --utc -n 20 --no-pager` | Use explicit verified UTC bounds; tail cap can omit earlier events; no permission ≠ no errors; keep private |
| Is a kernel/device failure involved? | Supplied scoped kernel log; authorized bounded current-boot records if previously admitted | Same time alone does not identify failing component; escalate suspected device fault |
| Is accelerator work progressing? | Recorded step/request times, authorized supported vendor query if admitted (29–33) | Activity and VRAM are different metrics; no hardware required; no unsupported claim of GPU malfunction |

For `ss`, `-l` selects listeners, `-t` TCP, `-n` numeric and `-p` process information where allowed. The filter selects the source port; verify address, protocol and namespace too. A successful query with no visible listener does not guarantee a future bind succeeds (race, address reuse, socket state). `systemctl show -p` selects properties, not a complete historical timeline; `journalctl -u` narrows to unit-associated records, `-b` current boot, `--since`/`--until` time bounds, `--utc` display in UTC, `-n 20` bounds rows, `--no-pager` avoids an interactive pager. Inspect local time syntax and scope; `--until` is not a general half-open filter for analytics, so apply an explicit comparison to exported synthetic events as required. A unit name alone does not authorize access. Never create `lab-perf.service` merely to run this lesson; reuse the approved prior fixture if available. If no manager or log access, use section 6. Commands may be absent or restricted in WSL/container; host and guest resources may differ. Do not bypass these restrictions.

## 5. Hypotheses, causal reasoning and decision rules

### 5.1 Construct competing explanations

A useful hypothesis specifies a mechanism, scope, predicted observations, an observation that would weaken it and a safe test. “The server is slow” is a symptom. “The selected service cannot bind its configured TCP address because a verified listener already holds the incompatible binding in the same namespace” is testable. Predict a bind error, a matching existing socket and evidence that startup reaches binding. If the app fails on file initialization before bind and no listener is visible in the right scope, the port-conflict explanation weakens. A test should distinguish alternatives, not merely generate more metrics. Consider likely causes given the architecture, recent changes and evidence, but recent change is a clue, not proof. Choose tests by expected information gain, time, cost, operational risk and reversibility. Prefer a read-only check over a restart. An unknown result must not be counted as a rejection. A supported hypothesis is local to the evidence scope and time; do not assign arbitrary numerical probabilities.

| State | Meaning |
|---|---|
| Open | Plausible and not tested |
| Supported | Prediction matches one or more observations; alternatives remain |
| Weakened / rejected for tested scope | Discriminating prediction contradicted by reliable evidence; state assumptions |
| Inconclusive | Data missing, test confounded or scope mismatch |
| Verified within test | Mechanism independently corroborated and discriminated under stated controls |

### 5.2 Correlation, causation and root cause methods

Correlation means measurements change together. Causation requires a plausible mechanism, appropriate temporal sequence, and evidence distinguishing competing causes. A third factor may cause both high CPU and slow responses; a symptom can also cause additional resource use (retries increase load). A dashboard spike after a failed request may be a consequence. Try to hold everything except the suspected variable constant in a disposable fixture; compare good/bad/good where safe, validate exact output, and record whether changing the variable predicts the result. Do not reintroduce a harmful fault in production. A rollback that changes several things establishes recovery under those changes, not which specific change was causal. A repeatable controlled toy failure is a mechanism demonstration, not proof of a real historical incident.

Use complementary approaches:

- **Problem statement and path analysis:** start with expected versus actual outcome; walk the execution path to the earliest evidenced divergence. Useful for configuration and connectivity incidents.
- **Resource checklist:** examine utilization, queued demand/pressure and errors for resources actually used by the workload. Use process and workload measurements to link resource contention to useful work. This is a starting screen, not a diagnosis.
- **Causal chain / branching why questions:** follow each evidenced link backward, identify triggering events and contributing conditions; stop when evidence runs out. Do not mechanically ask exactly five questions or assign personal blame.
- **Cause tree:** split failure into alternatives such as initialization, bind, dependency, resource limits, and application correctness. Multiple branches can coexist. Mark open branches and discriminating tests; do not treat the diagram as proof.
- **Controlled comparison:** hold inputs, scope and workload constant; compare a specific variable and independently validate output. If change is unsafe or unapproved, stop at the evidence-qualified explanation.

```text
Observed: no response
  +- startup failed
  |    +- input unavailable? -> check exact path in effective context
  |    +- executable denied? -> inspect metadata and startup error
  |    +- bind conflict? -> confirm address, owner and bind errno
  +- service listening but request fails
       +- client path / dependency? -> scoped connect and logs
       +- queue / resource limit? -> progress, pressure and entitlement
       +- wrong response? -> independent functional contract
```

A good root cause statement names the failed contract, immediate mechanism, triggering condition and supported contributors, cites evidence IDs, limits scope and uncertainty, and identifies a verification or prevention test. Example: “Within synthetic case C, the path change is supported as the initiating condition, the missing input and app exit explain the unavailable listener, and successful restore plus independent checks support this mechanism. The reason validation did not prevent the change is unknown.” This is better than “Linux failed.” If two resource constraints contribute, document both and their interaction. Do not infer hardware failure from an error alone.

## 6. Guided diagnostic cases

### 6.1 Original roadmap Fixture C — failed service and hardware evidence (SIMULATED)

The following eight events are the original invented fixture. `P` is symbolic, not a port number to run. Treat each record as supplied evidence within the simulation; they are not logs from your system.

```text
2026-01-01T10:00:00Z lab-perf baseline: health=ok, configured port P, response contract satisfied
2026-01-01T10:00:05Z lab-perf change: synthetic config points to an absent fixture path
2026-01-01T10:00:06Z lab-perf result=exit-code, exit=1, message="missing fixture"
2026-01-01T10:00:07Z client: connection refused on expected private loopback port
2026-01-01T10:00:10Z inventory: no listener on port P, own path check fails
2026-01-01T10:00:15Z remediation: restore known-good synthetic path
2026-01-01T10:00:16Z lab-perf result=success, listener returns expected JSON
2026-01-01T10:00:20Z independent client: 5/5 health checks pass, no new lab errors
```

Construct the timeline: C01 last known good 10:00:00; C02 change at +5 s; C03 exit at +6 s; C04 failed client at +7 s; C05 inventory at +10 s; C06 restoration at +15 s; C07 service success at +16 s; C08 independent checks at +20 s. Calculated change-to-exit = 1 s, exit-to-client observation = 1 s, failed client to restoration = 8 s, failed client to independent verification = 13 s, change to verification = 15 s. Recovery was observed at +16 s by the service record, then confirmed by the listed client checks at +20 s. Do not call 13 seconds the true downtime: start/end are not continuously observed. The 5/5 checks are an observed-in-fixture result only; not enough for a production availability estimate. The fixture's five checks are historical simulated records, not additional live requests to run in section 7.

| Hypothesis | Prediction | Evidence and test | Outcome within case |
|---|---|---|---|
| H1 wrong input path | Effective configuration references absent fixture; app exits | C02,C03,C05; compare exact known-good path; C06 changes it back, C07–08 pass | Strong support for mechanism; confirm effective identity and exact failure on real system |
| H2 occupied local port | Bind reached and fails; incompatible socket exists in same scope | C03 reports missing fixture; C05 no listener at P | Weakened for this window, not a universal rejection of transient conflicts |
| H3 network/DNS failure | App listening and client cannot resolve or connect across network | C04 refusal on private loopback, C05 no listener | Weak as primary explanation; network state not exhaustively measured |
| H4 host or cgroup resource failure | Pressure, limit or kill evidence linked to invocation | No such measurements supplied | Inconclusive, not zero pressure |

**Conclusion:** the missing-path change best explains the given sequence. The app exit is a mechanism, refused connection is a downstream symptom, restoration is a mitigation, and five independent checks support recovery within the fixture. The underlying change-control failure is unknown; investigate whether validation, review or configuration contracts could prevent recurrence, rather than assert they were absent. Real `systemctl` status, errno and journal syntax are not supplied. If the unit process has a different filesystem namespace or service user, a path check in your shell is insufficient; verify in the authorized effective context through the owner.

### 6.2 Competing branch — port conflict (SIMULATED)

A synthetic second service reports `bind` failure `EADDRINUSE` at its configured nonzero loopback port. An authorized `ss` query in the same network namespace identifies a matching incompatible owned listener; process identity is confirmed using owner, parent/start identity and lab manifest. Name resolution and scoped CPU/memory evidence show no relevant anomaly in the supplied window. H1 missing input predicts earlier initialization failure; fixture says initialization succeeded and binding was attempted. H2 conflicting listener predicts that exact bind failure and an incompatible socket; both observations support it. Do not assume every `EADDRINUSE` is a live listener or kill a process merely because it occupies a port. The real `bind` call may also fail because an ephemeral-port selection cannot allocate a port; this case explicitly uses a nonzero port. Check configuration intent and whether the listener is the correct service. With approval in a private lab, use the owner-provided known-good unused binding or close only the verified owned synthetic listener through its documented lifecycle. Compare correct endpoint, functional response and absence of new bind errors. No actual socket changes are required here; lesson 40 already teaches the bounded owned mock. A real conflicting production listener belongs to its owner.

### 6.3 Original roadmap Fixture E — inference request log (SIMULATED)

```jsonl
{"id":"req-01","phase":"incident","ts":"2026-01-01T10:01:00Z","latency_ms":100,"status":200,"ok":true}
{"id":"req-02","phase":"incident","ts":"2026-01-01T10:01:01Z","latency_ms":110,"status":200,"ok":true}
{"id":"req-03","phase":"incident","ts":"2026-01-01T10:01:02Z","latency_ms":130,"status":200,"ok":true}
{"id":"req-04","phase":"incident","ts":"2026-01-01T10:01:03Z","latency_ms":300,"status":200,"ok":true}
{"id":"req-05","phase":"incident","ts":"2026-01-01T10:01:04Z","latency_ms":500,"status":200,"ok":true}
{"id":"req-06","phase":"incident","ts":"2026-01-01T10:01:04Z","latency_ms":800,"status":503,"ok":false}
```

Window `[2026-01-01T10:01:00Z,2026-01-01T10:01:05Z)`; timestamps are completion times. Validate each physical line, unique request ID, known phase, UTC timestamp, finite nonnegative latency, integer status and boolean `ok` consistent with the fixture contract (200 and true = success; unsuccessful rows must be non-200 and false for this fixture). Use the strict parser and negative test patterns from lesson 43; do not silently drop malformed, missing-latency or duplicate records. There are six recorded completed attempts, five successful, one failure. Completion rate = 6/5 = 1.2/s; successful throughput = 5/5 = 1/s; error fraction = 1/6 = 16.67%. Successful latencies sorted: 100,110,130,300,500 ms. Median = 130 ms; sum = 1140 ms; mean = 228 ms; nearest-rank p95 index = ceil(0.95 × 5) = 5, so 500 ms. The failed 800 ms attempt is excluded from success-only latency but counted in errors; label populations. No arrival times, queue delays, resource samples or baseline are supplied. This fixture is not evidence of a CPU/GPU/network root cause or a reliable production percentile. Do not join it to C as one incident merely because timestamps are nearby; these are independent fictional exercises.

Construct H1 CPU saturation predicts relevant task CPU and queued demand rising while progress slows; H2 remote dependency predicts aligned upstream timeout/latency with healthy local execution; H3 memory pressure predicts scoped PSI/reclaim or limit evidence; H4 overload predicts arrivals/concurrency and queue growth. All remain open because the needed discriminating measurements are missing. Next collect same-window per-request stage timings and scoped resource/progress metrics in an approved environment or request the historical records from the owner. The 503 might be emitted by a proxy or service; identify source. No real requests, external tests or concurrency load needed.

### 6.4 Multi-resource training slowdown (SIMULATED)

On an entitled four-CPU host, preprocessing is limited to a cgroup quota of 0.5 CPU equivalent. A model's synthetic loader phase rises from 50 to 200 ms while compute proxy remains 100 ms. During matching samples the count of throttled periods rises 10 over 20 counted periods; memory PSI some total increases by 300,000 µs over 10 seconds, and GPU activity is low. Quota throttling fraction = 10/20 = 50% of counted periods, **not** 50% of CPU time lost. Memory some stall share = 300,000/(10 × 1,000,000) × 100 = 3%, not percent RAM occupied. Serial proxy step duration rises 150→300 ms, rate drops 6.67→3.33 steps/s. These are model assumptions, not actual training measurements. Hypotheses: insufficient CPU entitlement, memory reclaim slowing loader, remote input latency, compute/synchronization waiting. CPU and memory leads can coexist. Map cgroup hierarchy and align loader progress with throttle and pressure deltas; inspect queue readiness and storage/remote evidence before proposing a single approved workload variable. Defer quota changes, actual model training and GPU tuning to later disciplines. Lower loader delay in a toy proves only the toy's relationship; do not label it actual GPU starvation proof.

### 6.5 Device timeout and apparent thermal constraint (SIMULATED)

A checkpoint stalls near a kernel I/O timeout; in a separate supplied health record media errors increase 0→4 for the same hypothetical drive. These facts support escalation and checking recovery readiness, not proof that the disk itself caused every stall. Bus, controller, virtual host, storage path and driver issues are alternatives. Verify time, device mapping and provenance of the health records, preserve evidence and notify owner; do not initiate self-tests, stress, repeated writes or repair commands. A separate temperature reading of 75°C without model-specific limits or throttling evidence cannot establish throttling. If an unexpected thermal or device warning occurs during live lab work, stop your owned exercise where safe and escalate. No hardware access is needed to reason from this case.

### 6.6 Conflicting evidence and misleading recovery (SIMULATED)

A service restarts, `ActiveState=active`, HTTP 200 appears, but the returned model version and deterministic test output differ from the agreed contract. H1 service availability restored is supported only at process/transport levels. H2 wrong artifact/configuration predicts a version or correctness mismatch, supported by independent client evidence. H3 old cached response predicts a mismatch confined to a cache path, still open. Compare exact requested artifact manifest/hash and validated result in the authorized context. A restart alone does not resolve the incident. Record partial recovery and block promotion; hand off to the owner for a minimal approved fix and regression check. The model quality contract here is a deterministic synthetic check, not a full ML evaluation procedure.

## 7. Guided practical — reproduce a missing-path mechanism without a service

### 7.1 Admission and design

This is a tier B owned file exercise (no socket, no service control, no GPU, no stress tool). Prefer an approved disposable Ubuntu LTS VM with a normal non-root user and recovery console. Confirm Stage 1 G3/G4 authorization and admission, writable private local Linux filesystem, at least 64 MiB free and sufficient inodes, adequate RAM/cgroup headroom and responsive system. No primary host or shared production environment. Use a fresh private directory beneath an already approved local lab root. At most a few hundred bytes of workload data, <8 MiB artifacts, one foreground command at a time, no background jobs or induced resource exhaustion. If any admission condition is missing, use section 7.4 offline and mark live competency pending. Read-only inspection of a previously approved service is optional, not a prerequisite to this simulation.

We will emulate just the input-validation stage: the same shell function reads one file selected by a private configuration variable and produces fixed output. Hypothesis P predicts failure only when input is missing; hypothesis Q predicts failure regardless of valid path (e.g. broken function). There is **no socket or systemd manager**, so this cannot demonstrate a real port conflict or service activation. The input is deliberately tiny. Preserve the good configuration, change one private variable, capture each result separately, restore it, and verify output and negative outcome. Do not execute an untrusted config as shell code.

### 7.2 Setup and run

In a dedicated Bash shell in the admitted lab root, inspect the following block, then run it only after manual admission. The `exit` instructions are intended for a dedicated script/subshell, not an interactive login shell. All paths are relative to a fresh unique directory. Use a normal installed Bash and GNU coreutils. `set -u` catches undefined variables; intentional nonzero statuses are captured explicitly, with inherited errexit disabled inside the subshell. The `run_case` function deliberately returns 0 or 1 based on validation; it does not claim to reproduce the kernel errno. `date -u` writes UTC; `sha256sum -c` checks the fixture against its saved digest; `cmp -s` compares bytes silently (0 equal, 1 different, >1 error). A permission or unexpected failure invalidates the experiment rather than proving a missing path.

```bash
(
  set +e # capture intentional nonzero status even if caller enabled errexit
  set +e # capture intentional nonzero status even if caller enabled errexit
  set +e # capture intentional nonzero status even if caller enabled errexit
  set -u
  [ "$(id -u)" -ne 0 ] || { printf 'BLOCKED: root shell\n' >&2; exit 1; }
  umask 077
  LAB=$(mktemp -d "$PWD/linux45.XXXXXXXX") || exit 1
  cd -- "$LAB" || exit 1
  printf 'workspace=%s\n' "$LAB"
  printf 'synthetic-record\n' > good-input.txt || exit 1
  printf 'synthetic-record\n' > expected.txt || exit 1
  sha256sum good-input.txt expected.txt > inputs.sha256 || exit 1
  [ ! -e absent-input.txt ] && [ ! -L absent-input.txt ] || exit 1
  run_case() {
    case "$1" in good-input.txt|absent-input.txt) ;; *) return 2 ;; esac
    if [ ! -f "$1" ]; then
      printf 'missing fixture: %s\n' "$1" >&2
      return 1
    fi
    cat -- "$1"
  }
  trial() {
    phase=$1
    path=$2
    date -u +%FT%TZ > "$phase.start" || return 2
    run_case "$path" > "$phase.out" 2> "$phase.err"
    rc=$?
    date -u +%FT%TZ > "$phase.end" || return 2
    printf '%s\t%s\t%s\n' "$phase" "$path" "$rc" >> trials.tsv || return 2
    return 0
  }
  known_good=good-input.txt
  configured_path=$known_good
  trial baseline "$configured_path" || exit 1
  configured_path=absent-input.txt
  trial incident "$configured_path" || exit 1
  configured_path=$known_good
  trial recovery "$configured_path" || exit 1
  [ "$configured_path" = "$known_good" ] || exit 1
  sha256sum -c inputs.sha256 || exit 1
  cmp -s expected.txt baseline.out || exit 1
  cmp -s expected.txt recovery.out || exit 1
  [ ! -s incident.out ] || exit 1
  [ ! -s baseline.err ] && [ ! -s recovery.err ] || exit 1
  grep -Fxq 'missing fixture: absent-input.txt' incident.err || exit 1
  printf 'baseline\tgood-input.txt\t0\nincident\tabsent-input.txt\t1\nrecovery\tgood-input.txt\t0\n' > expected-trials.tsv || exit 1
  cmp -s expected-trials.tsv trials.tsv || exit 1
  printf 'Functional checks passed for the owned synthetic file test only.\n'
  printf 'Evidence retained at %s; inspect and clean up as described.\n' "$LAB"
)
```

Expected `trials.tsv` (ILLUSTRATIVE, not actual output):

```text
baseline    good-input.txt      0
incident    absent-input.txt    1
recovery    good-input.txt      0
```

The actual separator is a tab. Baseline and recovery should each match the same 17-byte string including newline; incident stdout is empty and stderr names the absent fixture. The exact same file content and independent expected result must match; the saved hash confirms the source was not modified. Wall-clock start/end records can share the same second because this is intentionally tiny; do not compute a benchmark or infer ordering between unrelated events from equal timestamps. Phase order comes from the sequential script, not timestamp resolution. The output check does not validate actual Linux service activation; no actual HTTP requests are sent.

### 7.3 Interpret, stop and clean up

Review outputs privately. If any unexpected result occurs (permission denial, storage error, path mismatch, wrong hash, inaccessible tools or inability to prove scope), stop, preserve private evidence and mark the live test inconclusive; do not change permissions globally or rerun indefinitely. The `trial` wrapper returns success if evidence recording works, not if the synthetic workload succeeded. `trials.tsv` and the independent checks distinguish those meanings. If both baseline and incident failed, H1 alone is insufficient; investigate function/input integrity. If recovery succeeds after only path restoration, H1 is verified **within the executed toy mechanism** and Q is rejected for this tested function; it does not reject all systemd failure causes. Compare results with section 6 and document which service-specific evidence would still be required. The script has no persistent configuration changes, and the private variable is restored before exit. A failure may leave a small evidence directory; it does not require a process kill.

Retain raw evidence only as authorized. Review the exact printed workspace path, enter that directory using a manually verified absolute path, confirm `pwd -P` and inspect its contents. No automatic recursive deletion. After copying the sanitized evidence you need and verifying the copy, delete only the named test files (`good-input.txt`, `expected.txt`, `inputs.sha256`, `trials.tsv`, `expected-trials.tsv`, and each baseline/incident/recovery `.start`, `.end`, `.out`, `.err`) individually; stop on unexpected file, link or ownership. Move to the approved parent and use `rmdir` on that exact empty directory if no evidence needs retention. Confirm no remaining workload or background jobs (none created by this block), document restoration, and record cleanup separately from correctness. If the filesystem becomes unresponsive do not attempt unbounded cleanup; escalate to the lab owner.

### 7.4 Offline path and independent discrimination

If the lab is not admitted, use the expected three-row trace above as SIMULATED, not as execution evidence. Draw the good/bad/good sequence, predict stdout, stderr and status; identify a control that would reject Q. Explicitly state that live observation and cleanup are pending. Independently design a variation in which `good-input.txt` is valid but wrong content; predict why an exit status of 0 is insufficient. Do not modify existing files or run against a real service. If permitted later, create a fresh small fixture and independently verify the expected result; do not run an additional benchmark or concurrent load. The solution to that independent variation is intentionally not provided.

## 8. Escalation, communication and handoff

Escalate when scope is unclear, authorization is absent, evidence requires privileges you do not have, data integrity/security/hardware safety may be at risk, real users or shared workloads are affected, a rollback cannot be verified, or the safe test budget is exhausted. Notify the responsible owner with the current contract deviation and evidence rather than a speculative diagnosis. Record who is authorized to make decisions. Do not repeatedly restart a failing service, clear journals, drop caches, tune sysctls, change quotas, disable security controls, kill unrelated listeners or force hardware faults. Preserve evidence before a safe change if possible; if urgent mitigation precedes complete evidence collection, document what could not be preserved. A mitigation may restore service before root cause is known, so keep the investigation open or hand it off with unresolved branches. Lesson 46 owns formal rollback, regression and postmortem procedures; do not substitute this lesson's evidence report for its acceptance checks.

**Proposed handoff format (SIMULATED example):**

```text
Incident: LAB-C; status: recovery supported in synthetic fixture only
Scope: private lab-perf loopback instance; no real customer impact
Expected: known JSON contract on configured port P
Observed: missing fixture exit, refused client; first failed probe 10:00:07Z
Evidence: C02–C05, path-change and no-listener observations
Hypotheses: H1 supported; H2 weakened for sampled window; H3 weak; H4 open
Action: restore known-good synthetic path (C06); no real changes performed
Verification: C07–C08, 5/5 simulated health checks at 10:00:20Z
Uncertainty: actual errno, cgroup metrics, validation process, true downtime unknown
Owner/next step: lab learner; mentor reviews live evidence if admitted
```

For real work, add incident ID, impact population/window, status, action owner, authorized scope, current risk, evidence locations, pending tests and the next communication deadline according to the organization's policy. Separate facts from inference; give uncertainty even when a manager asks for a single cause. Never expose raw customer data or sensitive configuration in a report. Retain chronological changes and do not overwrite prior observations when a hypothesis changes. Review the final report against the raw evidence: could a second investigator reproduce the reasoning from the same inputs? If not, supply missing metadata or mark the conclusion unverified.

## 9. Engineering implications and trade-offs

| Discipline | Application of this lesson | Scope boundary |
|---|---|---|
| Software/backend | Differentiate code, configuration, dependency and resource failures | No distributed tracing platform design |
| Data engineering | Diagnose pipeline failures by input contract, records completed and storage evidence | No production dataset changes |
| DevOps/SRE/platform | Triage service health and coordinate evidence and safe changes | No production incident command authority |
| ML/MLOps | Link training step progress to loader, quota and GPU evidence | No actual training or accelerator tuning |
| Generative/agentic AI | Identify failing request or workflow stage, preserve safe trace metadata | No confidential prompts or paid calls |
| Cloud/AI infrastructure | Separate visible capacity from entitlement and useful work | No cloud purchase or provider configuration |
| Full-stack/solution engineering | Translate user symptoms into bounded, reproducible technical findings | No customer payload collection |

ILLUSTRATIVE cost example: a synthetic task completing in 30 minutes rather than 60 at ₹120 per allocated host-hour has a time-proportional compute cost of ₹60 instead of ₹120 (assuming same host rate, billable duration and identical valid output, excluding fixed and other charges). That is a ₹60 or 50% reduction, not a promise of actual cloud savings; minimum billing, extra instances, retries and storage/network costs may change it. Investigate cost per correct completed task, not utilization alone. Improving diagnosis can avoid unnecessary provisioning and risky changes. There is a trade-off between more instrumentation and latency, data exposure and cost; choose the smallest evidence set that distinguishes the hypotheses. Real availability and recovery goals belong to the service owner, not universal thresholds.

Common mistakes: interpreting an alert as cause; ignoring scope and timestamps; using only aggregate CPU; conflating errors with symptoms; treating missing metrics as zeros; trusting status rather than functional output; changing multiple variables; ignoring cache and workload differences; excluding failed requests without labeling; confusing a mitigation with permanent resolution; forcing a single root cause; blaming a person; publishing secrets; and continuing after the safe stop condition. Correct each by recording the contract, choosing an independent observation, testing a mechanism within scope, and communicating remaining uncertainty.

## 10. Independent exercises, evidence deliverable and mastery

Attempt these without copying the guided conclusions. No answer key is provided here; review your evidence and defend your reasoning before progressing. Use supplied/synthetic records only unless an environment is admitted.

1. A new fictional service is last known good at 12:00:00Z, first reports an error at 12:00:09Z, a client first fails at 12:00:12Z, an approved change occurs at 12:00:19Z, and an independent check passes at 12:00:23Z. Construct a timeline with source labels, scope and uncertainty; calculate three explicitly named intervals and distinguish them from true downtime.
2. Design a cause tree for the port-conflict branch and two discriminating tests; explicitly describe how the result changes if the listener belongs to the expected service or resides in a different namespace.
3. In a new five-second synthetic window, eight terminal outcomes are recorded: six successful latencies of 90, 120, 160, 240, 350 and 600 ms and two failed requests. Calculate completion rate, successful throughput, error rate, success-only median and nearest-rank p95; state what cannot be inferred about queueing. Design one matched baseline window and explain its comparability.
4. Given two samples of a pressure counter and a job progress counter, choose a 10-second window, calculate rates with units, and propose how counter reset or missing scope would change the interpretation. Invent clearly labeled values, not actual observations.
5. Analyze a training slowdown with CPU quota and memory pressure leads. Write separate predictions, evidence sources and falsifying observations for each. Describe why a change improving loader time could shift the bottleneck.
6. Design the independent variation in section 7.4 and give positive and negative contract tests, evidence labels, stop condition and cleanup plan. Only execute in an admitted environment.
7. A fictional log timestamps a device error 1 second before a service timeout, but clocks may differ by 3 seconds. Explain what chronology can be defended and what evidence you need. Propose escalation rather than unsafe hardware tests.
8. Write a concise incident handoff for an active service that produces wrong results. Include an explicit open hypothesis, impact, action boundary and verification condition. Defend the diagnosis verbally without AI or notes.

### Evidence worksheet (proposed)

| Field | Fill independently |
|---|---|
| Incident ID, contract and impact | |
| Environment, boot/namespace/cgroup, target identity, owner and authorization | |
| Good reference and incident window, version, inputs/hash, concurrency, conditions | |
| Evidence IDs, source and event/collection times, labels, units, status, artifact hashes | |
| Timeline including gaps and precision | |
| At least two hypotheses, predictions, alternatives, discriminating tests and outcomes | |
| Supported direct mechanism, trigger, contributing factors, uncertainty | |
| Proposed minimal authorized intervention, original state and rollback boundary | |
| Independent functional/progress/error checks, regression and cleanup status | |
| Escalation decision and remaining next step | |

**Mastery criteria (lesson-specific proposed gate, subordinate to the roadmap):** correctly explain all terms in section 2; produce a scoped timeline with no invented event; calculate the six key request-window statistics and at least two timeline deltas with correct units; distinguish two competing hypotheses with reliable negative evidence or clearly label an unresolved branch; independently explain a causal chain without forcing a single cause; demonstrate the toy's valid/invalid/valid output and restoration if admitted; explain the limits of that demonstration and all evidence labels; show a safe escalation and handoff. Safety, authorization, evidence integrity and functional correctness are veto gates. Do not claim a practical pass from a syntax check or offline fixture analysis. If live work is blocked, record the conceptual outcomes separately, remedy the admission limitation later, and retain the live gate as pending. No score or approval is implied merely by reading this file.

**Next learning handoff:** [46 — safe remediation, rollback, verification and postmortems](46-safe-remediation-rollback-verification-and-postmortems.md) extends the incident record into a verified change, recovery and postmortem. Later [Lab 08](../Labs/08-build-incident-timeline-and-validate-remediation.md) and [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md) reuse the worksheet and evidence method; those are separately scheduled and may not yet exist. Complete this lesson's independent work before advancing to practical mastery.
