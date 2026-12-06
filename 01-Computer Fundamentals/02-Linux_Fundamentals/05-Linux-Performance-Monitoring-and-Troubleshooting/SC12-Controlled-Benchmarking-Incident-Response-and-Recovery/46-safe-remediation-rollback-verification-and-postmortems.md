# 46 — Safe Remediation, Rollback, Verification and Postmortems

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/`  
**Position:** 46/66 — final theoretical lesson, with guided practical work.  
**Estimated study:** 2–3 hours plus prerequisite review (proposed estimate, not a deadline).

## 1. Purpose, prerequisites and learning outcomes

Lesson 45 teaches how to establish a problem, investigate competing explanations and qualify the evidence. Lesson 46 answers the next engineering question: how do we change a system without making an incident worse, establish that the expected behavior has returned, and reduce the probability or impact of a similar failure? A successful command is an event. Recovery is an evidence-supported state of a workload. Preventing recurrence is a separate engineering responsibility.

This is foundational Linux operational practice, not authorization to administer production services. All proposed live work is confined to admitted ordinary-user disposable Linux laboratories. The final practical lesson exercise uses only tiny private files, no service manager mutation, paid services, GPU or real customer data. A separately approved synthetic service can be used through the existing laboratory contract; no new systemd configuration is introduced here.

**Prerequisites and reuse:** Stage 0 computer security, reliability, OS processes, memory and performance measurement; Linux Module 01 exit statuses, safe quoting and job cleanup; Module 02 ownership, permissions, service configuration, backup and restoration; Module 03 checksums, staged output, validated records and manifests; Module 04 loopback probes and health contracts. Revisit these lessons as required:

- [34 — bottleneck classification](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md), [35 — memory incidents](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md), [36 — storage capacity](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md), [37 — blocked I/O](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md), [38 — process failure](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md).
- [39 — execution errors](../SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md), [40 — network errors](../SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md), [41 — service logs](../SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md).
- [42 — training](../SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md), [43 — inference](../SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md), [44 — benchmarking](44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md), [45 — incident triage](45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md).

**Entry diagnostic:** Explain TERM versus KILL and why a blocked task might not exit immediately; how to identify a workload's PID/start identity and cgroup; why `systemctl is-active` is not an application test; how to capture exit status and distinguish stderr from valid output; why a backup must be restored and tested; and how to compare equivalent workload samples. If any answer is unclear, revise the relevant prerequisite. Do not proceed with a live exercise if a mandatory upstream safety or laboratory gate remains pending.

After studying this lesson, you should be able to choose a narrow authorized corrective action, define stop and rollback criteria before changing anything, preserve recoverable state and evidence, explain the potential blast radius and side effects, test a rollback, verify correctness and comparable performance, communicate residual uncertainty, and produce a blameless postmortem with testable follow-up actions. Work through sections 2–5, predict each case in section 6, complete section 7 or its offline alternative, prepare the report in section 8, and attempt section 10 independently.

## 2. Remediation, mitigation and resolution

### 2.1 A change is a hypothesis in action

A remediation is an intentional correction made to reduce current impact or address a supported causal mechanism. A mitigation reduces impact without necessarily eliminating the underlying defect. A permanent correction addresses a verified failure mechanism and is supported by appropriate regression tests. Rollback restores a specified earlier configuration, version or state; it does not automatically undo all external effects. Recovery means that an agreed workload contract is met again within a defined scope and observation window. Resolution may be declared according to the incident owner's policy; recurrence risks and preventive work can remain open. A postmortem records how the incident occurred and how to improve the system.

| Concept | ILLUSTRATIVE example | Evidence needed |
|---|---|---|
| Mitigation | Reduce an approved mock service's offered load | Successful responses and reduced backlog at the admitted rate |
| Remediation | Restore the known-good synthetic input path | Effective path, successful workload output and negative tests |
| Rollback | Restore the exact preceding private configuration | Backup checksum, effective configuration, original behavior reproduced |
| Recovery | Client receives correct output with acceptable latency | Independent end-to-end checks and matched resource measurements |
| Permanent correction | Reject an invalid path before activation | Automated test for both valid and invalid inputs, safe activation and regression checks |

Recovery can precede full causal certainty: for example, reverting a recent configuration may restore service without establishing which part of the change was responsible. Do not wait for a perfect explanation if the incident owner can safely mitigate serious impact. Equally, do not present a successful rollback as definitive proof that a particular person, component or code line caused the incident. Preserve the alternate hypotheses from lesson 45 and revisit them after stabilization.

### 2.2 Why restart is not a universal fix

A restart stops and starts a workload through its lifecycle manager. It may release transient resources, load new configuration or clear temporary state. It can also lose in-flight work, interrupt users, trigger expensive model loading, repeat failing startup logic, destroy volatile evidence or introduce duplicate processing. If the input path remains wrong, every restart may repeat the failure. A healthy process after a restart may serve a stale model or invalid response. An exit code of zero may merely show that the manager accepted and completed a requested operation according to its unit semantics.

A useful analogy is restoring a machine's power: the lights coming on does not establish that it produces the correct output. Check the original contract. For a data pipeline, compare record counts and content; for an inference service, check response schema and deterministic mock output; for training, verify checkpoint consistency and completed steps. No real model accuracy claim follows from a toy checksum test.

### 2.3 The recovery control loop

```text
Problem + impact + supported hypothesis (lesson 45)
                |
                v
     Authorization + risk + stop conditions
                |
         unsafe? ---- yes ---> preserve evidence / escalate
                | no
                v
       Baseline + backup + rollback plan
                |
                v
      Minimal approved change (one variable)
                |
                v
  Independent functional + performance + safety checks
       |                         |
       | pass                    | fail / unknown / risk grows
       v                         v
  Bounded observation     stop; approved rollback if safe
       |                         |
       v                         v
  Report recovery scope    verify restored state; escalate if not safe
       |
       v
  Postmortem -> owned actions -> independent follow-up tests
```

The loop is not a rigid script for every incident. If data loss, security exposure or hardware damage is suspected, the priority is to stop the owned activity if safe, notify the responsible owner and preserve appropriate evidence. An incident can be mitigated while the postmortem investigation continues. Do not expand operational authority because a diagram suggests another step.

## 3. Select and authorize a safe change

### 3.1 Define the proposed change before execution

Write a change record in plain language before touching state. Identify the exact environment (host/VM/container, boot, unit or owned process, mount and namespace), who owns it, the permitted window, the current effective configuration, the expected result and the reason a particular correction is preferable to alternatives. Confirm that a proposed change really reaches the affected workload; a file on the host may not be mounted in the container and a user service differs from a system service.

| Field | ILLUSTRATIVE entry for private mock |
|---|---|
| Impact | Synthetic request fails because required fixture is absent |
| Evidence | Path check fails, application exits 1, independent request fails |
| Competing hypothesis | Port conflict not supported by scoped listener check; not universally excluded |
| Proposed change | Replace only the toy input-path setting with known-good relative path |
| Authorization | Owner of isolated VM and private fixture approves exact change |
| Blast radius | One disposable config and one finite mock invocation |
| Precondition | Known-good input checksum, sufficient space, backup verified |
| Success | Exact expected output, no failure, negative path still rejected |
| Stop | Any unexpected write, permission failure, changed input hash, unknown identity or resource warning |
| Rollback | Restore preceding snapshot in same directory, independently verify bytes and behavior |
| Follow-up | Validate path before activation; test invalid path and recovery |

Blast radius means the set of resources, workloads or users affected if the change behaves unexpectedly. The scope of a command is not necessarily its blast radius: a service with a dependency may affect multiple applications; changing a parent cgroup can affect descendants; deleting a file may affect a reader whose open reference persists. Prefer a change at the smallest effective layer. Do not modify the host to fix a single disposable workload when a workload-specific correction is available.

### 3.2 Risk, authorization and operational judgment

Assess probability of failure, severity, affected scope, reversibility, evidence quality, data sensitivity, and time to recover. These are qualitative dimensions at this stage; multiplying arbitrary scores does not establish objective safety. Consider doing nothing, a read-only check, a narrower mitigation, an approved change and escalation. A small change with untested rollback can be riskier than a larger action with an established recovery process. Ask the owner before changing service, limits, permissions, networking or persistent state. Permission from the operating system is not authorization from the owner.

| Action class | Example | Requirement |
|---|---|---|
| Observational | Selected status fields, known private log, checksum | Authorized scope, privacy and bounded samples |
| Active diagnostic | One bounded loopback health check | Approved endpoint and request contract |
| Private state-changing | Stage a known toy config and replace the owned file | Fresh workspace, verified backup, exact targets, stop and restore plan |
| Service state-changing | Approved stop/start or reload of synthetic unit | Precreated unit, owner authorization, disposable VM, console/snapshot, tested rollback |
| Resource configuration | Approved adjustment to a workload quota or worker count | Capacity review, affected hierarchy, change and rollback plan; conceptual here |
| High-risk/irreversible | Raw-device writes, destructive cleanup, shared firewall changes | Outside this lesson; do not perform |

A missing owner, incompatible version, unfamiliar process, unknown file, unverified backup, unknown memory/temperature headroom or unavailable recovery console blocks the associated live action. Record PENDING / BLOCKED rather than improvising. Never use `sudo`, broaden permissions to everyone, disable MAC protections, bypass a quota, disable cooling, run unrestricted benchmarks, force an OOM, fill storage or deliberately break networking to learn remediation.

### 3.3 A decision matrix for common Linux incidents

| Symptom and supporting evidence | Narrow candidate correction (only if approved) | Alternative / side effect | Verification and stop |
|---|---|---|---|
| Owned batch job is using one CPU and producing correct but slow output | Adjust an application algorithm or batch parameter in a future isolated comparison | More workers may increase memory pressure or CPU contention | Fixed input and correct output; comparable throughput; stop on pressure |
| Cgroup throttling counters rise while throughput declines | Review workload entitlement and demand; propose right-sizing | Increasing quota can starve neighbors; a parent limit may still bind | Same work, quota scope, deltas, errors; no live cgroup write here |
| Memory high events, reclaim stalls and slowdown | Reduce admitted buffering or batch demand in mock workload | Throughput can fall; memory cap may be unrelated | Memory/current pressure and progress, not just lower RSS |
| Deleted-open log retains allocation | Owner-managed log reopening or graceful lifecycle change | Deleting more names does not close references; restart may lose work | Correct mount, released references, capacity, log continuity |
| Owned service has invalid input path | Restore known-good path only | Broad chmod or running as root masks root issue and weakens policy | Effective config, output, independent probe, negative test |
| Port conflict supported by exact owned listener identity | Coordinate use of an approved free private port or graceful owned listener shutdown | Killing by process name may affect unrelated tasks | Exact endpoint, listener owner and independent client; no broad signals |
| Storage I/O timeout and worsening device health evidence | Preserve evidence, verify backups with owner, escalate | Forced restart or heavy disk tests may increase risk | Owner-approved safe recovery; no drive repair attempts |
| GPU activity low with input starvation hypothesis | Compare one bounded loader parameter in synthetic workload | GPU idle may reflect sync or insufficient demand | Fixed sample count, step timing and output; no hardware modification |

These are candidates, not prescriptions. Do not apply a row solely because an isolated graph looks similar. Reuse lessons 34–43 to distinguish causal evidence and correlations.

## 4. Baselines, backups and rollback planning

### 4.1 Preserve before changing

Record the before state while it is safe: UTC timestamp, workload version, effective configuration, input identity and checksum, relevant service state, exact command and exit status, scope, sample window, resource measurements, expected contract, and observed impact. If timing matters, use monotonic elapsed durations and comparable windows; UTC aligns logs but may jump. A cumulative counter is not an interval rate: use deltas from the same scope and boot; reject resets and missing data. Record the collector/version and overhead. Preserve relevant private logs before restart when safe, but do not delay urgent mitigation just to collect more data. Never export raw credentials, environment dumps, customer input, private paths or full host logs. Keep raw evidence private; share sanitized summaries and explicit provenance.

A **baseline** is a comparable reference state, not a backup. A **backup** is a recoverable copy of specified data/configuration and metadata. A **snapshot** captures a state at a boundary defined by its mechanism; it may be crash-consistent rather than application-consistent. A **restore test** validates that the stored material can actually be used for the intended recovery. For a private text config, compare a digest and bytes; for a real service, the owner's backup policy must cover permissions, ownership, ACLs, labels, dependencies, data formats, secrets handling and consistency. A file copy cannot restore a database transaction or reverse external effects. A snapshot is not a guarantee of recoverability or independent storage durability.

### 4.2 Rollback plan versus cleanup

Rollback is a planned action to return to a specified preceding state. The preceding state may itself be unhealthy! For example, the change starts from an invalid configuration; restoring that exact invalid config tests reversibility but intentionally returns the disposable fixture to a failed state. In a real incident never roll back to a known failed state merely to demonstrate a test. A rollback may instead target a separately validated known-good release. Cleanup closes and removes owned temporary resources when done. Recovery verification checks the target behavior after either action. Make these explicit rather than treating them as synonyms.

For the private-file exercise, maintain three separate states:

```text
original lab state (good) ------ saved original
incident state (bad path) ------ saved preceding snapshot
candidate correction (good) ---- staged and validated before replacement
```

After the candidate passes, deliberately restore the bad snapshot **only in the isolated toy fixture**, confirm the expected failure, then restore the original good state and verify again. This proves that the planned bytes can be restored and that the mock consumes them. It does not prove a production rollback is safe.

A practical rollback plan contains the exact rollback target and its checksum or version, restoration order, owner, allowed time window, abort triggers, dependent resources, data-consistency constraints and independent acceptance checks. If rollback is no longer safe (e.g., incompatible schema changes, new writes or externally dispatched requests), stop and escalate for a forward repair or owner-designed recovery. Never assume reversing a shell command reverses all its consequences. A read-only backup verification is preferable to an unapproved restore.

### 4.3 File-level staging and limits of atomic replacement

Writing directly into an active file can leave partial content if interrupted. In a private local filesystem, stage a new regular file in the same directory, validate it, then replace the owned destination using a same-filesystem rename operation. The directory entry replacement can be atomic from the point of view of name lookup. An already open descriptor may continue referring to the old object. Atomic visibility is not crash durability, multi-file consistency or automatic service reload. A command such as `mv` can fall back to copying across filesystems, which is why the demonstration keeps source and destination in one fresh directory. Real durable updates require application-specific sync, metadata and recovery protocols beyond this lesson. Never perform this pattern on unfamiliar or shared configuration paths. Confirm no concurrent writers or symlinks; a private directory simplifies, but does not guarantee safety on a compromised system.

### 4.4 Recovery controls and commands

Reuse exact syntax verified against installed manuals before use. The following examples describe approved **read-only** checks for the precreated `lab-perf.service` only; do not create a unit, change manager state or run on a shared host to complete this lesson. In a user-manager lab use the appropriate `--user` context; do not silently substitute a system unit. If no matching approved unit exists, analyze Fixture C instead.

| Command or operation | Purpose and expected semantics | Limitations / safety |
|---|---|---|
| `systemctl show lab-perf.service -p ActiveState -p SubState -p Result -p MainPID` | Inspect selected manager properties | Unit type/version matters; manager result is not client health; status may be unavailable |
| `systemctl is-active lab-perf.service` | Query activation state; nonzero if not active for this single unit | An active unit may be a completed oneshot or unready application |
| `journalctl -u lab-perf.service -b -n 20 --no-pager` | Last 20 matching records for current boot | May omit earlier incident; explicit time range from lesson 41 when needed; protect logs; no access escalation |
| `sha256sum -- file` | Digest of specified owned regular file | A successful hash is not proof of valid configuration or authentic provenance |
| `sha256sum -c manifest` | Compare against trusted private manifest | Check path contents and status; not proof of recoverability |
| `cmp -s -- before after` | Compare bytes; 0 equal, 1 different, >1 trouble for GNU cmp | Distinguish mismatch and tool error; not metadata comparison |
| `cp -- source destination` | Copy fixture bytes to a new known destination | State-changing; exact paths, space, ownership and backup; not a general metadata-preserving backup plan |
| `mv -T -- stage target` | GNU mv treats target as file rather than directory; replacement in same directory | State-changing; no unrelated target, no symlinks, check installed version |

Placeholders `file`, `manifest`, `before`, `after`, `source`, `destination`, `stage`, `target` are explanatory labels, not arbitrary paths to paste. The exact runnable exercise is in §7. A denied or missing observation is unknown, not zero. Never grant new capabilities or elevate privileges to get logs.

For authorized service lifecycle recovery, distinguish `daemon-reload` (manager reloads unit definitions), `reload` (unit-specific reload of service configuration if supported), `restart` (stop/start), `start` (activate) and `stop` (deactivate). None validates application configuration, output or data integrity by itself. A restart may affect dependencies and resource usage; a reload may not apply changes to all workers. `reset-failed` clears recorded failed state and start-rate-limit counters for the selected unit, so preserve evidence first; it does not repair a defect. These operations are intentionally not executable instructions in this lesson. For the already approved synthetic unit, follow Module 02's exact authorization, precreated unit, snapshot, console and change procedures. Check effective configuration, service logs, independent health contract and resource recovery after the owner's action. No real service change is needed for §7.

Safe process recovery similarly requires verifying PID, parent, owner, namespace and start identity and preferring the owning service manager or parent supervision. A signal accepted by the kernel is not termination, and TERM may be handled or delayed. An exited child must be reaped; a zombie cannot be made to exit again. An uninterruptible task may remain until its wait resolves. Do not use arbitrary kill, broad `pkill`, KILL escalation, or reboot for a demonstration. If identity or safe termination is uncertain, stop and escalate.

Resource configuration changes have non-local effects: cgroup v2 CPU and memory limits are hierarchical, a memory reduction can provoke reclaim or OOM, and a raised quota does not guarantee actual CPU capacity. Record effective before/after resource entitlement and workload; verify memory events/pressure deltas, progress and neighboring impact within owner scope. Do not change cgroup files, sysctl, affinity, driver or hardware settings here. Use a simulated decision or an admitted application parameter change only.

## 5. Independent recovery and regression verification

### 5.1 The verification ladder

Before making a change, agree on what would count as recovery and what would trigger rollback. Avoid inventing a universal CPU or latency threshold after seeing results. The following ladder is a proposed teaching mechanism for an isolated workload. All applicable checks must pass; an unavailable mandatory check is pending.

| Level | Question | Example |
|---|---|---|
| 0 — Change integrity | Did the expected config actually change, with permissions intact? | Compare exact path, digest, metadata and effective configuration |
| 1 — Lifecycle | Is the intended process/unit in the required state? | Selected unit properties and verified owner/PID |
| 2 — Connectivity | Is the exact admitted endpoint reachable? | Bounded loopback connection; listener ownership and namespace |
| 3 — Functional correctness | Does a separate client or checker receive correct results? | HTTP code plus parsed JSON contract, deterministic output, expected failure case |
| 4 — Performance | Has the original performance symptom improved under equivalent work? | Latency, successful throughput, errors, count, resource scope |
| 5 — Security and integrity | Are access rules, data and checkpoints unchanged as required? | Digest, ownership/mode, correct records, no new forbidden access |
| 6 — Stability | Does the result persist over the agreed observation window? | Repeat bounded checks, pressure/queue/error trends and recurrence signals |
| 7 — Recovery readiness | Can the recovery procedure be repeated or safely reversed? | Restore test, evidence manifest and owner handoff |

A positive test checks an operation that should succeed. A negative test checks a condition that should be rejected without damage. A regression test checks previously supported behavior that the change might have broken. Do not deliberately take down a recovered production service to test a negative case; use an isolated mock and non-mutating request. Independent verification uses a separately defined expected output, a different observation layer, or a checker not relying solely on the command under test. For example, a manager says active while a separate client checks functional JSON. Two readings of the same counter do not constitute independent confirmation of an application contract.

### 5.2 Matched before-and-after measurements

Use the same workload, request count and size, input hash, concurrency, resource entitlement, version except for the change under test, warm-up policy, sampling duration, tool and scope. Record any unavoidable difference. Use median and range over three short comparable trials where admitted, and keep all raw samples. For a request population record success and failure counts; a successful-request percentile excludes failed attempts only when the population is clearly stated. Report errors separately; never drop timeouts to make latency look good. For small samples, tail percentiles are descriptive only. Compare workload progress with resource measures, not utilization alone.

**ILLUSTRATIVE roadmap comparison:** baseline median 120 ms, incident median 400 ms, recovery median 130 ms; same workload and zero errors after recovery. This supports near-baseline median performance, not proof that all issues have resolved. The original roadmap does not specify raw samples or a tolerance. Do not invent them as measured data. To practice, the following separate SIMULATED three-trial sets have those medians:

| Phase | Median of each comparable trial (ms) | Median of trial medians (ms) | Range of trial medians (ms) |
|---|---|---:|---:|
| Baseline | 110, 120, 130 | 120 | 20 |
| Incident | 380, 400, 420 | 400 | 40 |
| Recovery | 120, 130, 140 | 130 | 20 |

These are trial summary values, not pooled request latencies. You cannot compute a pooled p95 or error rate from them. Keep per-request raw data for that purpose.

**CALCULATED:**

1. Incident compared with baseline: `400 / 120 = 3.333…` times the baseline median; absolute increase `400 - 120 = 280 ms`; relative increase `280 / 120 × 100 = 233.33%`.
2. Recovery compared with incident: `400 - 130 = 270 ms` saved; `270 / 400 × 100 = 67.5%` reduction in the median. Ratio `400 / 130 ≈ 3.08`. This is a latency ratio, not necessarily throughput speedup.
3. Recovery compared with baseline: `130 - 120 = 10 ms`; `10 / 120 × 100 ≈ 8.33%` above baseline.
4. If the toy contract, agreed before the change, allows at most 10% median regression, limit `120 × 1.10 = 132 ms`. The median 130 ms passes that one criterion. It still needs tail, functional, error, security and stability checks. This tolerance is illustrative, not a universal SLO.

For throughput, use successful completions divided by the actual window duration. For errors, use failed attempts divided by attempted requests with a defined treatment of unfinished attempts. If a five-second window contains 10 attempts, 8 successful completions and 2 failed completions, success throughput is `8 / 5 = 1.6/s`, attempt rate `10 / 5 = 2/s`, and error fraction `2 / 10 = 20%`. A revised matched window with 10 successful and no failed completions gives `2/s` and `0/10 = 0%`. Successful throughput improves `(2 - 1.6) / 1.6 × 100 = 25%`; this is only for the supplied simulated window. Zero observed failures is not proof of zero future failures. Do not treat a count of completed requests as arrival rate when arrivals and outstanding work are unknown.

### 5.3 Monitoring for recurrence and regressions

For the admitted private experiment, choose up to three one-second interval observations, one collector group at a time, and at most three short measured trials with stricter owner limits. Use no load beyond loopback and no more than five sequential bounded mock requests per run. Keep data and logs within separate 8 MiB caps; the file experiment is far smaller. Monitor responsiveness, known resource headroom, unexpected errors, hardware warnings and pressure. Stop if any condition becomes unsafe or measurements are unavailable where needed for admission. Do not use additional load to test safety. A tiny sample that finishes before a one-second collector runs may yield no meaningful workload-specific resource sample; record not resolved instead of synthesizing readings.

| Original symptom | Recovery signal | Regression / recurrence signal |
|---|---|---|
| Slow CPU-limited work | Correct completed work, shorter matched elapsed time | New memory pressure, failed outputs, neighbor contention |
| Memory pressure | Comparable progress, lower scoped stalls, no new OOM events | Renewed swap traffic, rising pressure, changed workload size |
| Disk capacity failure | Writable private target, capacity restored, verified data | Failed writes, inode shortage, remaining deleted-open references |
| Network timeout | Independent admitted endpoint response and correct payload | Renewed connection errors, increased latency or incorrect binding |
| Training slowdown | Samples/s and step time with equal work, checkpoint integrity | Higher GPU activity but unchanged or worse progress, output divergence |
| Inference slowdown | Successful requests/s, error counts, latency distribution, contract | Queue growth, increased p95, wrong results, resource-limit events |

Use `vmstat 1 4` only in an admitted private environment and distinguish its initial report from the following three intervals. For device latency, use mapped device and interval `iostat` as learned in lesson 15; for memory/cgroup/PSI, read only supported authorized fields with matching scope. GPU memory occupancy is not computational utilization; no vendor metric alone establishes recovery. Use lesson 43's request records for independent latency analysis. Do not run all collectors at once or compare a traced execution with an untraced baseline as if conditions were identical. Host measurements may not represent a container's allocation.

## 6. Guided cases: choose, verify, and qualify the conclusion

### 6.1 Original Fixture C — service recovery (SIMULATED)

The following original curriculum fixture is reproduced verbatim. It is not a real journal or a live observation; P is a symbolic port.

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

**Reasoning:** the evidence connects a configuration change to a missing required input and application exit. The connection refusal is a consequence in this explanation, not proof of firewall failure. The no-listener observation and missing path support the hypothesis; a different verified owned listener plus `EADDRINUSE` would support a separate port-conflict branch. Restore only the approved known-good synthetic path. The expected JSON is a functional result, not just a listening socket. Five independent health checks support recovery of the tested contract. They cannot establish historical availability or robust production p95.

**CALCULATED timeline:** change to exit: `06 - 05 = 1 s`; first recorded client failure to restored setting: `15 - 07 = 8 s`; first failure to first recorded successful result: `16 - 07 = 9 s`; first failure to final verification: `20 - 07 = 13 s`; first successful result to final verification: `20 - 16 = 4 s`. These are event intervals, not exact outage duration. There are no continuous observations between events; the exact start/end of impact and affected population remain unknown. The record does not specify total real requests, all security checks, performance distributions, or whether rollback was tested. The supported finding is narrowly a simulated health recovery, not comprehensive permanent resolution.

**Proposed follow-up:** test configuration input existence and access under the intended identity before activation, add a separate health probe, and document a validated previous configuration and restore test. Missing preflight validation is a plausible prevention opportunity, not a historically verified defect from these rows alone.

### 6.2 A restart restores availability but not the underlying cause (SIMULATED)

A worker has RSS 180, 260, then 410 MiB during three equal-sized workload intervals. After an approved restart it returns to 190 MiB and the client contract passes. Later RSS climbs again. The restart mitigated current symptoms; the growth might be a leak, cache, retained buffers or changing input characteristics. Treat recurrence as an unresolved condition. Preserve sanitized trends, compare equal work, inspect cgroup scope and allocator behavior in a later appropriate course. Do not repeatedly restart without owner approval or claim a leak merely from growth. If checkpoint integrity is unknown, stop rather than resuming a real training job.

### 6.3 More CPU quota, worse memory pressure (SIMULATED)

A toy cgroup has a quota/period of `50000/100000` microseconds, equivalent to 0.5 CPU-time units per second in the simplified sustained model. A proposed entitlement of `100000/100000` is 1 CPU equivalent; ancestor limits and affinity can constrain actual execution. An invented matched experiment improves 4 to 6 completed steps/s, or `(6 - 4)/4 × 100 = 50%`. But new memory-pressure stalls and a failed output appear. The functional contract has failed, so the change is not accepted. Investigate batching and buffer growth; use an approved restore if safe. A lower time-per-step is irrelevant if results are lost. This is a paper exercise: no cgroup files are written.

### 6.4 Disk-capacity mitigation with an integrity risk (SIMULATED)

A file-producing job fails writes while a separate device report shows high usage. A private log remains open after unlink, and a known owned writer is identified. Deleting additional files indiscriminately is not justified. An owner-managed close/reopen may release the remaining allocation, but verify mount scope, log retention, job outputs and no missing records. Suppose available space rises from 100 to 350 MiB: delta `350 - 100 = 250 MiB`. If output integrity is unverified, recovery remains partial even if available space improves. Actual device errors or persistent D-state tasks require escalation, not forced reboot or raw-device testing. No capacity failure is induced.

### 6.5 Near-baseline latency with a tail regression (SIMULATED)

Use the roadmap median values from §5.2. Separately suppose an adequately instrumented matched test reports baseline p95 180 ms, recovered p95 350 ms, and a pre-agreed toy limit of 200 ms. Tail increase is `(350 - 180)/180 × 100 = 94.44%`. Median passes its illustrative criterion but p95 fails. Retain the narrow recovery claim for median only and investigate the tail with request counts, scope and queueing evidence. These p95 figures are invented for reasoning, not derived from three trial medians; actual production confidence requires an appropriate population and sampling design.

### 6.6 Correctness and cost in AI engineering (SIMULATED)

A mock training workload completes a fixed dataset in 40 minutes before and 25 minutes after an approved loader change, with a verified identical mock output. Speedup `40/25 = 1.6×`, time reduction `(40 - 25)/40 × 100 = 37.5%`. At a hypothetical constant ₹120/hour for an allocated host, runtime-only cost is `120 × 40/60 = ₹80` versus `120 × 25/60 = ₹50`, a ₹30 or 37.5% decrease. Billing minimums, data transfer, storage, idle allocations and correctness costs can invalidate this estimate. No actual bill or vendor rate is asserted. If a checkpoint or model result is invalid, the cost comparison is not a successful engineering outcome. A toy digest does not establish model quality; later ML studies own evaluation of real models. Do not purchase resources for this exercise.

## 7. Guided practical: reversible private-file remediation

### 7.1 Admission, limits and planning

**Tier B — owned private file mutation.** Use a disposable local Linux VM, a dedicated ordinary-user Bash shell, a known writable local Linux lab root with no unrelated files in the new workspace, no concurrent writer and explicit owner admission. Reuse Stage 1 G3/G4 and Module 05 §4.2/4.3. Verify VM recovery access, approved resource envelope, >64 MiB free writable space and sufficient inodes (`df -Pk .`, `df -Pi .`), memory headroom (`free -h`), ordinary identity (`id -u`), current absolute location (`pwd -P`), tool provenance/versions and responsiveness. Do not run if root, unknown hardware/resource limits, shared server, unexpected filesystem, untrusted tools, permission error, possible concurrent mutation or unresolved mandatory safety gate. Read-only study can proceed; the integrated live gate stays pending. WSL/container support for read-only observations does not automatically admit this mutation exercise. No systemd, network, accelerator, external service, background worker, elevated privilege or intentionally high load is used. All files are tiny synthetic text (under 8 MiB active data and 8 MiB evidence); use no more than three comparable performance trials if separately approved; this activity measures correctness rather than benchmark timing. Each `cat` or hash reads a tiny owned regular file. Stop for unexpected error, pressure, permission, identity change, storage warning, inconsistent output or loss of responsiveness. No recursive cleanup.

The scenario reuses the missing-path mechanism from lessons 39, 41 and 45. It is a file-based stand-in for a service reading an input setting, not a systemd service. The intended original content is `fixture-v1` followed by a newline. The mock application reads `current.conf`, accepts exactly one of two known relative selectors and attempts to read that file. Only the original good input exists. The independent checker compares actual stdout to a separately specified expected file, ensures stderr is empty on success, and requires nonzero status and empty stdout on the expected failure. It checks input hash and verifies the exact snapshot bytes after each transition. The state change affects only `current.conf` in a fresh private directory. A true service would additionally require reload/activation and client checks as described in §4.4; do not infer them here.

**Plan before execution:** (1) preserve original good state and input; (2) stage bad path to model incident; (3) preserve incident snapshot and validate candidate; (4) restore good candidate and test; (5) intentionally test rollback to the immediately preceding bad snapshot inside this disposable fixture only; (6) restore good original and repeat independent checks; (7) preserve evidence and clean up only named fixtures after review. An unexpected command failure causes the script to stop and leave its private directory for owner review. No blind trap overwrites evidence or retries. On unexpected failure the rollback is a decision, not automatic. Do not attempt a recovery if the file path, type, identity or backup is uncertain.

### 7.2 Complete proposed Bash demonstration

Review the whole block before running it in the admitted root directory. Start a fresh Bash process with no inherited errexit; the subshell also explicitly disables inherited errexit and noclobber so negative tests can be evaluated intentionally and the only permitted replacement is the owned file. The block requires the standard GNU tools used in earlier modules. It does not install anything. `bash -n` checks syntax, not functional behavior. Record your own exit status immediately.

```bash
(
  set +e
  set +C
  [ "$(id -u)" -ne 0 ] || { printf 'Refusing root lab\n' >&2; exit 1; }
  umask 077
  export LC_ALL=C
  for tool in mktemp cat cp cmp mv sha256sum date grep; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
  done
  LAB=$(mktemp -d "$PWD/linux05-remediation.XXXXXXXX") || exit 1
  cd -- "$LAB" || exit 1
  printf 'Private workspace: %s\n' "$(pwd -P)"
  printf 'fixture-v1\n' > good.txt || exit 1
  printf 'fixture-v1\n' > expected.txt || exit 1
  printf 'good.txt\n' > current.conf || exit 1
  cp -- current.conf original.conf || exit 1
  sha256sum -- good.txt expected.txt original.conf > original.sha256 || exit 1
  sha256sum -c original.sha256 || exit 1

  # Only known synthetic selectors; never execute or source a configuration.
  run_mock() {
    local selector
    IFS= read -r selector < current.conf || return 2
    case "$selector" in
      good.txt|absent.txt) cat -- "$selector" ;;
      *) printf 'Invalid selector\n' >&2; return 2 ;;
    esac
  }
  # Stage a verified copy and replace exactly one owned regular config.
  install_fixture() {
    local source=$1
    case "$source" in original.conf|bad.conf|incident.conf) ;; *) return 2 ;; esac
    [ -f "$source" ] && [ ! -L "$source" ] && [ -O "$source" ] || return 2
    [ -f current.conf ] && [ ! -L current.conf ] && [ -O current.conf ] || return 2
    [ ! -e stage.conf ] && [ ! -L stage.conf ] || return 2
    cp -- "$source" stage.conf || return 2
    cmp -s -- "$source" stage.conf || return 2
    mv -T -- stage.conf current.conf || return 2
    cmp -s -- "$source" current.conf || return 2
  }
  capture() {
    local label=$1 rc stamp
    case "$label" in baseline|incident|recovery|rollback|restored) ;; *) return 2 ;; esac
    stamp=$(date -u +%FT%TZ) || return 2
    : > "$label.out" && : > "$label.err" || return 2
    run_mock > "$label.out" 2> "$label.err"
    rc=$?
    [ -f "$label.out" ] && [ -f "$label.err" ] || return 2
    printf '%s\n' "$rc" > "$label.rc" || return 2
    printf '%s %s rc=%s\n' "$stamp" "$label" "$rc" >> timeline.txt || return 2
  }
  require_good() {
    local label=$1 rc
    IFS= read -r rc < "$label.rc" || return 2
    [ "$rc" = 0 ] && [ ! -s "$label.err" ] &&
      cmp -s -- expected.txt "$label.out" &&
      sha256sum -c original.sha256 >/dev/null
  }
  require_bad() {
    local label=$1 rc
    IFS= read -r rc < "$label.rc" || return 2
    # Known absent fixture and failed cat; output must not be accepted.
    [ ! -e absent.txt ] && [ ! -L absent.txt ] &&
      [ "$rc" = 1 ] && [ ! -s "$label.out" ] &&
      grep -Fq -- "absent.txt" "$label.err" &&
      grep -Fq -- "No such file or directory" "$label.err" &&
      sha256sum -c original.sha256 >/dev/null
  }

  capture baseline && require_good baseline || exit 1
  printf 'absent.txt\n' > bad.conf || exit 1
  [ ! -e absent.txt ] && [ ! -L absent.txt ] || exit 1
  install_fixture bad.conf || exit 1
  capture incident && require_bad incident || exit 1
  cp -- current.conf incident.conf || exit 1
  cmp -s -- bad.conf incident.conf || exit 1
  sha256sum -- incident.conf > incident.sha256 || exit 1

  # Minimal remediation, only after the incident snapshot exists.
  sha256sum -c incident.sha256 || exit 1
  install_fixture original.conf || exit 1
  capture recovery && require_good recovery || exit 1

  # Deliberate rollback test: only this isolated toy returns to its bad state.
  sha256sum -c incident.sha256 || exit 1
  install_fixture incident.conf || exit 1
  capture rollback && require_bad rollback || exit 1

  # Restore the known-good original lab state and re-check independently.
  sha256sum -c original.sha256 || exit 1
  install_fixture original.conf || exit 1
  capture restored && require_good restored || exit 1
  cmp -s -- original.conf current.conf || exit 1
  sha256sum -c incident.sha256 || exit 1
  cat -- timeline.txt || exit 1
  printf 'Toy transitions verified; review retained private evidence: %s\n' "$LAB"
)
```

The entire block is a proposed learner activity. **Expected behavior (ILLUSTRATIVE, not observed):** baseline, recovery and restored phases exit 0, match the independent expected bytes, and have no stderr. Incident and rollback exit 1 under the intended GNU cat missing-file case, produce empty stdout and a nonempty diagnostic. Timestamps may coincide because this is tiny work; they represent capture start times, not precise performance durations. If a different implementation reports a different nonzero status, do not blindly edit the checker: verify documented semantics, exact absent path and failure cause. Unexpected errors block acceptance. Each call to `capture` records an application exit code but returns success when evidence collection succeeds; the separate check validates the application result. Both results are needed. The comparison does not use `source` or `eval`; the selector is data, not executable text. The checksum manifest covers the original file contents, not ACLs or metadata, and the demonstration does not claim durable commits. The `mv -T` GNU-specific option is appropriate for the stated environment; stop if unavailable.

### 7.3 Verify and clean up independently

From the original shell, record the block's exit status. On a nonzero result, stop; locate the printed private directory only after confirming its actual path, owner, scope and contents; review the failure before any restoration. An incomplete experiment is not recovered. For a complete run, enter the exact printed directory manually only after checking it is the private owned workspace, not a symlink or unrelated directory. Inspect `pwd -P` and `ls -la`; check the two manifests contain only the expected local names (`good.txt`, `expected.txt`, `original.conf`, `incident.conf`) before checking their digests. Then inspect `sha256sum -c original.sha256`, `sha256sum -c incident.sha256`, `cmp -s -- original.conf current.conf` and the recorded `.rc`, `.out`, `.err` files. Record compare exit status immediately. Verify the five phases independently against the expected status sequence `0,1,0,1,0`, check the expected output text and missing-file diagnostic, ensure `stage.conf` and `absent.txt` are absent, and verify no unrelated path was touched. Do not assume a checksum alone proves success. The run creates no persistent processes, sockets or external dependencies; if an unexpected resource remains, do not terminate unknown processes.

Create a sanitized evidence report before cleanup: capture time, environment/version, exact script, exit status, actual phase records, checksums, safety checks, any failure and the backup/rollback outcome. Retain privately as needed. If the owner approves deletion after verifying exact directory and individually named regular files, remove only the listed fixture files. Use `rm --` only on known files; no glob, recursive deletion or unknown environment-variable target. The following optional cleanup block is intended **only after a fully successful run**, with no unexpected files; if anything differs, preserve the directory and inspect with the owner.

```bash
# From the reviewed private workspace of the completed run ONLY.
# Manually check exact printed path, ownership, type and contents first.
(
  [ "$(id -u)" -ne 0 ] || exit 1
  [ -O . ] || exit 1
  case "${PWD##*/}" in linux05-remediation.????????) ;; *) exit 1 ;; esac
  files=(good.txt expected.txt current.conf original.conf original.sha256
         bad.conf incident.conf incident.sha256 timeline.txt
         baseline.out baseline.err baseline.rc incident.out incident.err incident.rc
         recovery.out recovery.err recovery.rc rollback.out rollback.err rollback.rc
         restored.out restored.err restored.rc)
  for f in "${files[@]}"; do
    [ -f "$f" ] && [ ! -L "$f" ] && [ -O "$f" ] || exit 1
  done
  # Review manifest entries manually before these checks: only known local names.
  sha256sum -c --strict original.sha256 && sha256sum -c --strict incident.sha256 || exit 1
  cmp -s -- original.conf current.conf || exit 1
  printf 'Retain sanitized evidence before proceeding. Inspect exact files above.\n'
  # Deliberate manual confirmation in this dedicated shell; do not automate it.
  printf 'Type CLEAN to delete only these fixture files: '
  IFS= read -r confirm || exit 1
  [ "$confirm" = CLEAN ] || exit 1
  rm -- "${files[@]}" || exit 1
  ls -la
)
```

The confirmation is not a substitute for manual admission or path verification. The cleanup block leaves the directory itself in place. After confirming it is empty, leave it with `cd ..` and optionally use `rmdir` with its exact verified directory name (not a placeholder). If `rmdir` refuses, preserve remaining files and investigate, never switch to recursive removal. If a failed run left incomplete artifacts, do not use this successful-run cleanup block. Review individual files and the recovery plan instead.

### 7.4 Optional service path and offline alternative

If the original precreated `lab-perf.service` from Module 02 and its validated private health-check artifact are available in an admitted disposable VM, reuse them, with separate owner approval and exact documented service configuration. Record before config, unit identity, boot and relevant journal; verify an independent known-good health response with an approved endpoint. Propose one narrow path restoration or owned listener correction, prepare rollback and preserve data. Follow the previously approved lifecycle procedure (not a new privileged command here). After the owner action, check effective config, scoped state, journal and independent expected output. Up to three comparable short trial samples and five sequential mock requests per run; no concurrent load. Test rollback only on a disposable fixture where deliberately returning to failed state is safe. Verify final original state and cleanup. If any component is absent, keep this live capability pending. Do not invent a substitute unit on a shared machine.

Offline alternative: use §6.1 and the expected transition sequence in §7.2 to fill the change plan, verify predicted output/failure conditions, identify missing evidence, calculate intervals, and write a conditional rollback record. Mark all observations SIMULATED and live steps PENDING / BLOCKED. A simulated timeline does not establish actual Linux rollback, signal handling, systemd or resource recovery competence.

## 8. Blameless postmortems and follow-up verification

### 8.1 What a postmortem is

A postmortem is a structured learning document following an incident. It should be factual, accessible to the authorized audience and explicit about what is known, what remains uncertain, what mitigated impact, and what changes will reduce risk. Blameless means examining the conditions, information, tooling and constraints that influenced actions rather than assigning personal fault. It does not mean concealing harmful behavior, abandoning security review, removing ownership or refusing accountability. Use established escalation channels for security or personnel issues; avoid sensitive data in a broadly shared report.

Agree on postmortem triggers before incidents where possible (for example data loss, significant service impairment or an emergency intervention); exact thresholds belong to the owner, not this lesson. Have another authorized reviewer check impact, causal claims, proposed actions and privacy before sharing the report. A useful postmortem separates impact from metrics, observed events from hypotheses, immediate mitigation from prevention, and test results from intentions. It need not contain a single root cause. If the evidence supports only a partial causal chain, document the boundary. A corrective action should have an owner, due date or planned review window, priority, testable outcome and closure evidence. Closing the incident does not automatically close preventive actions. A postmortem without follow-up verification may document the failure accurately but leave recurrence risk unchanged.

### 8.2 Example postmortem — Fixture C (SIMULATED)

| Field | Example |
|---|---|
| Incident ID | LAB-C-001, synthetic only |
| Scope | Private mock service, expected symbolic loopback port P |
| Expected behavior | Correct JSON contract; known-good input fixture |
| Observed impact | Recorded client refusal at 10:00:07Z; total affected request count and exact downtime unknown |
| Detection | First recorded client failure; no earlier detection event supplied |
| Trigger | Synthetic input-path change at 10:00:05Z |
| Supported mechanism | Missing required fixture, app exit 1 and absence of expected listener |
| Alternatives | Port conflict less supported by observed no-listener/path check at 10:00:10Z; cannot exclude all earlier activity |
| Mitigation | Restore known-good synthetic path at 10:00:15Z |
| Verification | Expected JSON at 10:00:16Z, five independent successful health checks by 10:00:20Z |
| Remaining uncertainty | No actual latency distribution, scope of other clients, complete preflight configuration, rollback test or longer stability record supplied |
| Contributing-factor candidate | Absence or inadequacy of preactivation validation; investigate rather than assert |
| What helped | Scoped path check, listener evidence and independent client contract |
| What could improve | Earlier validation and repeatable rollback acceptance criteria |
| Recovery claim | Simulated tested contract recovered in the supplied window; durable resolution not established |

Use the exact timeline in §6.1 as the event appendix. Do not attach real private logs to the teaching example. The following action register is a proposed plan, not completed work or actual assigned personnel.

| Action | Proposed owner role | Proposed deadline | Acceptance / closure evidence |
|---|---|---|---|
| Validate input path in preflight under intended identity | Application maintainer | Before next mock release | Good fixture accepted; absent fixture rejected before activation; no broad permission change |
| Add independent functional health check | Service owner | Before next exercise | Expected JSON passes; wrong payload fails; bounded timeout and explicit status handling |
| Version known-good config and test restore | Lab owner | Before Lab 08 | Manifest, exact restore record, positive and negative checks, original state verified |
| Document error signals and review recurrence | Operations learner | Next supervised review | Timeline, comparable samples, unresolved uncertainties and action status |

A vague action such as “be more careful” cannot be independently tested. Prefer changing a system control, test, validation or operational procedure. The owner can decline or revise proposed actions with justification and risk acceptance; that decision belongs in the report. Follow-up should test a new independent case, not just replay the exact happy path used by the author.

### 8.3 Reusable reporting template

```text
Incident ID / environment / authorization:
Scope, affected workload and expected contract:
Impact, population, known time window and missing data:
Before state, baseline and evidence identifiers:
Timeline (UTC; boot/invocation/scope; observed vs inferred):
Hypotheses, discriminating tests and remaining uncertainty:
Supported causal mechanism(s) and contributing factors:
Approved change, blast radius, backup and stop/rollback conditions:
Actual change and exit status / evidence:
Independent functional positive + negative checks:
Comparable latency, successful throughput, errors, resource deltas:
Security / data integrity / regression checks:
Rollback test or explicit reason not attempted:
Recovered scope and observation window; remaining risk:
Cleanup/restored environment and evidence manifest:
Actions: owner, priority, due/review window, acceptance test, closure proof:
Review decision (verified / partial / pending / escalation):
```

Label evidence using the module contract: OBSERVED (actual admitted run, command, timestamp, exit, scope), DOCUMENTED (manual behavior), ILLUSTRATIVE (teaching example), SIMULATED (invented fixture), RECORDED (supplied historical evidence with provenance), CALCULATED (from stated inputs), ESTIMATED (planning), HYPOTHESIS (needs test), VERIFIED FINDING (independent scoped evidence and discriminating test), PENDING / BLOCKED (not verified, reason and next step). An expected output is not an observed run. A SHA-256 digest supports byte integrity against a trusted reference, not attribution, correctness or completeness of a postmortem. Report the original immutable reference when possible; protect sensitive identifiers and keep sanitized evidence separately. No unknown metric becomes zero.

## 9. Engineering applications, trade-offs and common mistakes

| Discipline | Application within this lesson's foundational scope |
|---|---|
| Software/backend/full-stack | Validate deployment config and client-visible output; distinguish healthy process from correct service |
| Data engineering | Preserve input/output manifests; avoid duplicate or lost records when restarting a job |
| DevOps/SRE/platform | Plan an authorized, reversible change with scope, stop conditions, regression checks and action ownership |
| ML/MLOps | Protect dataset identity, checkpoint state, step progress and model-version compatibility before resuming |
| Generative AI / agentic AI | Check deterministic mock response contract and authorized side effects; never blindly replay a tool action that may already have executed |
| AI infrastructure/cloud/distributed systems | Qualify entitlement, resource pressure, dependency and cost effects; no host-wide change for a narrow incident |
| Solution engineering | Communicate what recovered, what remains uncertain and what evidence supports acceptance |

Time-to-recover, evidence preservation, safety, latency, throughput, resource use, cost, operational complexity and reliability can conflict. A fast mitigation that loses data is unacceptable; an exhaustive diagnosis that delays safe stabilization can also be harmful. Decide using owner-approved objectives, not whichever metric improves. Resource and cost reductions require equivalent useful work and correctness, not simply lower utilization. More monitoring can add overhead, and repeated model starts can consume unnecessary time and allocation cost. Hardware and version support vary across Linux distributions, native hosts, VMs, WSL, containers and cloud instances. Systemd may not be PID 1, journal access may be restricted, cgroup version and hierarchy may differ, filesystems may have different rename and persistence semantics, and real device counters may be unavailable. The GNU-specific file demonstration must be run only where its documented tools and local filesystem semantics apply. No GPU or paid API is required. Use an offline alternative rather than weakening restrictions.

Common mistakes to correct:

- Treating a green status or successful command as end-to-end recovery; check the original contract independently.
- Changing multiple variables at once; preserve a baseline and test a minimal correction.
- Backing up after the change, or confusing a checksum with a restore test; preserve separate original and preceding snapshots.
- Rolling back to a failed or incompatible state without understanding new writes or dependencies; escalate when reversibility is unclear.
- Applying universal thresholds, comparing different workloads, or ignoring tail errors; use explicit matched scope and population.
- Assuming no recurrence because a few checks pass; report the limited observation window.
- Treating a postmortem as a blame report; investigate controls and conditions, assign concrete follow-up ownership.
- Hiding failed experiments or missing measurements; preserve evidence and state limitations.

## 10. Independent practice and mastery gate

Attempt these without copying the guided answers. All datasets below are SIMULATED or ILLUSTRATIVE; no live incident is required. Do not perform administrative changes for these independent reasoning tasks.

1. An approved service restart completes, the manager says active, but an independent client returns HTTP 200 with the wrong model-version field. Write the verification and escalation decision, including which claims are not supported.
2. A toy input configuration points to an inaccessible directory. Competing explanations are missing traverse permission, an incorrect path, and a mount restriction. Write a minimal read-only test plan, rollback preconditions and a rejected unsafe correction. Do not change permissions on the host.
3. Baseline trial medians are 90, 100, 110 ms; incident 240, 250, 280 ms; recovered 105, 115, 130 ms. Compute medians, ranges, reduction versus incident and regression versus baseline. The pre-agreed toy median tolerance is 12%. Decide the median criterion and list additional required checks.
4. In a matched 4-second request window, baseline has 12 successes and 0 failures; incident has 7 successes and 5 failures; candidate has 11 successes and 1 failure. Calculate success throughput and error fractions, and evaluate a proposed zero-failure recovery requirement. Explain why sample count matters.
5. A workload quota was increased, throughput improved, but its parent cgroup shows growing pressure and an unrelated approved sibling slows down. Propose a rollback decision, scope and owner communication without writing any resource settings.
6. A private configuration has a backup digest, but the new version writes an incompatible output format. Explain why restoring bytes is insufficient. Prepare a recovery decision that preserves newly produced data without attempting a real restore.
7. Construct a new four-event timeline: expected health at 09:10:00Z, first timeout at 09:10:12Z, mitigation at 09:10:25Z, verified correct response at 09:10:34Z. Distinguish event intervals from exact downtime; draft a conditional postmortem with two measurable actions, including owner roles and closure evidence.
8. Design an independent variant of §7 with a different safe synthetic input and a separately authored checker. Predict success and failure, specify the exact owned files, plan rollback, validate unchanged inputs, record evidence and verify cleanup. Execute only after admission; otherwise submit a simulated plan and mark the live gate pending. Do not add a real service, stress workload, external connection or privilege escalation.

**Proposed mastery requirements (not attained results):** explain mitigation versus permanent resolution and why successful commands are insufficient; submit an authorization and change/rollback plan; defend at least two competing hypotheses and a minimal corrective action; compute the independent performance examples with correct denominators; preserve original and preceding configuration evidence; distinguish positive, negative, regression and stability checks; produce an evidence-qualified postmortem with owners and closure tests; demonstrate safe restoration and cleanup in an admitted environment or explicitly mark the practical gate pending. Safety, data integrity and evidence honesty are veto conditions regardless of other performance. An independent assessor should introduce an unseen failure variation and check the reasoning and original-state restoration. If evidence is missing, revise the prerequisite and repeat only the relevant safe activity. Do not treat completion of reading as mastery.

This lesson hands the change record, evidence worksheet, recovery checks and postmortem to [Lab 08](../Labs/08-build-incident-timeline-and-validate-remediation.md), [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md) and the [module mastery assessment](../mastery-assessment.md). Their complete instructions are scheduled separately. The next scheduled file is [Lab 01 — collect baseline](../Labs/01-collect-cpu-memory-disk-and-network-baseline.md), not another theoretical lesson. The Stage 1 integrated capstone will independently assess Linux readiness; no automatic pass or production authority follows from this file.
