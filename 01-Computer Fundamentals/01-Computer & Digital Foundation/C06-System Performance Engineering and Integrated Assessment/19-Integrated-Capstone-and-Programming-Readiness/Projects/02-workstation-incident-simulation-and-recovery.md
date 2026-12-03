# Project 2 — Workstation Incident Simulation and Recovery

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**Original path:** `Projects/02-workstation-incident-simulation-and-recovery.md`

**Project type:** Independent integrated incident investigation with supplied telemetry and actual bounded file recovery.  
**Suggested effort:** 3–4 hours (planning estimate, not a time-based mastery threshold).  
**Navigation:** [Project guide](README.md) · [Acceptance rubric](capstone-acceptance-rubric.md) · [Module overview](../README.md).

## 1. Project context, objectives and learning outcomes

A synthetic workstation executes a data-preparation workload that normally meets its performance targets. After a configuration revision increases the worker count, successful throughput falls, latency rises and errors increase. A controlled simulation restores the earlier configuration. You have three matched telemetry windows and a small set of synthetic log messages, not access to the actual application, its source code, or a production workstation.

Your assignment is to investigate the supplied incident as an engineer: establish what changed, quantify the impact, compare possible mechanisms, decide whether recovery criteria are met, propose safe next steps and independently verify restoration of a harmless configuration file. You are not being asked to make a real computer slow, change a real service, or prove a root cause that the evidence cannot establish.

The central engineering question is **what does the evidence support about the incident and recovery, and what additional evidence would be necessary to establish the underlying cause and sustained correctness?** A correct conclusion may retain uncertainty. A strong report is one in which every significant claim has an evidence link and a stated scope, not one that claims to know everything.

On completion you should be able to:

- Establish an investigation scope, authorization basis, workload, baseline, impact and explicit targets.
- Build an incident timeline from log excerpts and measurement windows without inventing timestamps or event details.
- Calculate workload outcomes, error rates, latency ratios, throughput change, disk latency ratio and VRAM occupancy, with units and denominators.
- Interpret CPU, memory, storage, network and GPU measurements jointly, distinguishing utilization, capacity, latency, throughput and contention.
- Construct and compare at least three competing diagnostic hypotheses, including supporting and weakening evidence and safe distinguishing observations.
- Distinguish trigger, symptom, contributing mechanism, underlying cause, mitigation, rollback, functional recovery and sustained recovery.
- Restore an actual synthetic configuration file to a fresh path and prove content, byte and digest equality while preserving the original and modified evidence.
- Apply explicit recovery targets to supplied evidence, identify residual risks, and explain the limits of the actual file exercise.
- Produce a concise incident report, evidence register, independent defense and follow-up plan that a reviewer can evaluate.

This project develops foundational troubleshooting capability for later software, data, SRE, MLOps and AI infrastructure work. It does not certify production incident response or authorize real remediation. Project 1 establishes an integrated system model; Project 2 applies that model to failures; Project 3 addresses capacity planning. Each requires separate evidence and acceptance.

## 2. Prerequisites and independent execution contract

Complete components [05 — file integrity, terminal and process investigation](../05-file-integrity-terminal-and-process-investigation.md), [07 — resource bottleneck analysis](../07-cpu-gpu-storage-and-resource-bottleneck-analysis.md) and [08 — incident diagnosis and recovery report](../08-incident-diagnosis-and-recovery-report.md). Review [10 — evidence portfolio](../10-capstone-evidence-portfolio-and-technical-review.md) for submission structure. Read the common project guide and rubric before beginning. The following upstream references define prerequisite concepts rather than new lessons.

| Module | Focused prerequisite | Application |
|---|---|---|
| 00 — Stage-0-Overview | Authorization, lab boundaries and evidence policy | Safe project scope |
| 02 — Number-Systems-and-Digital-Data-Representation | Arithmetic, decimal/binary units and byte representation | Rates, ratios, file bytes |
| 05 — Memory-Architecture-and-Hierarchy | DRAM, cache, locality | Candidate memory mechanism |
| 06 — Storage-Devices-and-Data-Persistence | I/O, latency, throughput, backup and durability | Paging I/O and restoration |
| 08 — Operating-Systems-and-Process-Management | Process/thread, scheduling, waiting and concurrency | Worker changes and CPU scope |
| 09 — Operating-System-Memory-Management | Virtual memory, page faults, reclaim and swap | Memory pressure diagnosis |
| 10 — Filesystems-Files-and-Data-Formats | Paths, bytes, copying, digest and backup verification | Synthetic recovery |
| 11 — Terminal-Shell-and-Linux-Fundamentals | Current directory, commands, quoting, exit status | Safe execution |
| 12 — Programs-Languages-and-Runtime-Foundations | Configuration versus program, runtime and functional results | Why file recovery is not application validation |
| 13 — Computer-Networks-and-Internet-Fundamentals | RTT, payload goodput, dependency timing | Network alternative |
| 14 — Computer-Security-Privacy-and-Reliability | Least privilege, integrity, rollback and escalation | Permission and evidence protection |
| 15 — Virtualization-Containers-and-Cloud-Compute-Foundations | Host/guest boundaries, limits and quotas | Measurement scope |
| 16 — GPU-and-AI-Accelerator-Architecture | Device memory, active time and transfers | GPU interpretation |
| 17 — System-Performance-Measurement-and-Troubleshooting | Baseline, workload matching, bottleneck and hypothesis testing | Diagnostic methodology |

### 2.1 Admission check

Without consulting the interpretation key, explain: (a) why a busy CPU may be healthy; (b) why page faults do not necessarily read storage; (c) why available memory is not the complement of application memory; (d) why a matching hash does not prove a running service works; (e) why RTT alone cannot exclude dependency latency; (f) why a file restore must use a fresh path and preserve the original. Identify the authorized directory and stop conditions for the hands-on task. If any answer is unclear, revisit the appropriate component and practise on different inputs before attempting the assessed project.

### 2.2 Attempt protocol

The original scenario is also discussed in preceding lessons. Reconstruct your analysis independently: do not copy their results into your evidence register. Complete Sections 3–12 and submit your first attempt before consulting Section 15. The original interpretation key is retained for post-attempt feedback. If you already know it, disclose prior exposure and have a reviewer administer the fresh variant in Section 14 or another equivalent packet not previously studied. The original P2 packet and actual restore remain required artifacts. A fresh case supplements independent reasoning rather than replacing the required original data.

You may use a calculator, local documentation and prior lesson syntax references. Do not obtain a completed answer or ask an assistant to generate your evidence. Guided troubleshooting is legitimate remediation, but the affected task must then be demonstrated independently with a new fixture or fresh diagnostic case. Record assistance accurately. Do not treat self-review as independent acceptance.

## 3. Safety, environment and authorization

The investigation has two distinct lanes. The supplied lane is entirely analytical; the actual execution lane is a small local file exercise. They never interact with a running data-preparation application.

```text
SUPPLIED CASE (SUP)                      AUTHORIZED SANDBOX (RUN/OBS)
three matched windows + logs             fresh synthetic text files only
          |                                         |
          v                                         v
CALC rates and compare targets           create -> copy -> modify copy
          |                                         |
          v                                         v
hypotheses + conceptual rollback (SIM)   verify mismatch -> restore fresh path
          |                                         |
          v                                         v
qualified diagnosis and recovery          verify bytes, digest, content
          +-------------------+---------------------+
                              v
                   separate evidence entries
                   integrated technical report
```

| Resource | Minimum requirement / alternative |
|---|---|
| Diagnostic data | Supplied packet below; no monitoring installation or real incident needed. |
| Device | Authorized local Linux, macOS or Windows machine, approved guest/container, or equivalent private lab. |
| File tools | Existing text editor and native copy, SHA-256 and byte comparison utilities; or approved Python 3 standard library. |
| Workspace | New private local directory under an authorized parent, with no existing fixture names, symlinks, junctions, remote mount or shared/synced folder. |
| Compute | Only a few tiny text files and simple arithmetic. No GPU, additional RAM, paid service or external package download. |
| Documentation | Local text editor and calculator or paper; diagrams may be drawn manually. |
| Reviewer | Independent reviewer where available; otherwise label evaluation provisional. |

Do not use administrative privileges; do not change worker settings of any real program, start a resource-heavy workload, clear caches, disable swap, alter drivers, network or security settings, kill other processes, restart services, access private logs or make any public request. Do not run a benchmark or allocate memory to imitate the incident. No actual cloud resource, external network dependency, dedicated GPU or privileged monitoring is required. The synthetic 8 GiB GPU belongs to the case, not your machine. A VM or container is not automatic authorization to experiment on its host.

Use only authorized tools already available. If a tool or compatible environment is missing, record that limitation and use a paper explanation or reviewer-provided demonstration for conceptual practice. This does not meet the actual restore execution gate. Do not install software or change permissions merely to get a passing result. Stop if you encounter an unexpected file, symlink or reparse point, access denial, unexplained contents, incorrect path, a failed command, unexpected resource pressure or an actual service incident. Do not retry a write blindly. Preserve the evidence and ask the owner or reviewer for an authorized alternative. If credentials, compromise, data loss or unauthorized activity are discovered, do not investigate further or share the sensitive data; escalate to the appropriate owner/security channel.

### 3.1 Evidence classification

Use the module's common evidence vocabulary consistently:

| Label | Meaning | Example in this project |
|---|---|---|
| OBS | Direct observation | Actual file size or authorized lab scope |
| RUN | Executed procedure with result and status | Actual hash and byte comparison |
| SUP | Supplied diagnostic record | Original telemetry and synthetic logs |
| SYN | Authored artificial input | Fresh exercise packet |
| SIM | Controlled model or simulation | Proposed configuration rollback on paper |
| CALC | Calculation from identified inputs | Error percentage using SUP data |
| EST | Estimate with assumptions | A hypothetical observation budget |
| EXP | Expected result before execution | Restored digest should match original |
| REF | Specification | Applicable command or metric semantics |
| REV | Reviewer-confirmed finding linked to evidence | Independently checked recovery proof |

An observed local hash is not a measurement of P2 performance. A supplied synthetic log is SUP, not OBS. A hypothesis is a claim supported or weakened by evidence, not an evidence type. An unavailable metric is unknown, not zero. Do not invent outputs, real host details or reviewer approvals.

## 4. Original incident packet and system model

### 4.1 Original supplied evidence (preserve unchanged)

**Scenario packet P2:** a synthetic workstation runs a provided data preparation tool. Same input size and offered request rate in three 60-second windows. A new configuration was introduced before incident window; a controlled simulation then restored the previous configuration. The fixture's throughput target is at least 90 successful operations/s, p95 latency at most 120 ms, error rate at most 2%. Values are educational targets, not universal SLOs.

| Metric (same 60 s window) | Baseline | Incident | Recovery |
|---|---:|---:|---:|
| Offered operations/s | 100 | 100 | 100 |
| Successful operations/s | 99 | 64 | 98 |
| Failed operations/s | 1 | 36 | 2 |
| p95 completed-operation latency (ms; same definition) | 95 | 420 | 110 |
| Host CPU busy (%) | 38 | 46 | 39 |
| Available RAM (GiB, OS estimate) | 6.0 | 0.5 | 5.8 |
| Swap-in rate (MiB/s) | 0 | 32 | 0 |
| Disk mean I/O latency (ms) | 3 | 48 | 4 |
| Disk throughput (MiB/s) | 40 | 90 | 42 |
| Network RTT (ms) | 18 | 19 | 18 |
| Network payload throughput (Mbit/s) | 12 | 11 | 12 |
| GPU memory (GiB used / 8 GiB total; synthetic discrete GPU) | 1/8 | 1/8 | 1/8 |
| GPU busy (%) | 4 | 4 | 4 |

Supplied synthetic log excerpts (not real logs):
```text
10:00:00Z baseline workload_id=demo-01 workers=2 input_count=6000
10:01:00Z config revision B workers=12 input_count=6000
10:01:15Z monitor memory_available_low swap_in_elevated
10:01:30Z worker synthetic_timeout
10:02:00Z authorized simulation restores revision A workers=2
10:02:15Z monitor memory_available_recovered
```

The date, actual hostname, operating system, hardware model, exact storage topology, tool version and application internals are unspecified. Do not assign them to the incident. `Z` indicates UTC; the log clock's accuracy is assumed for the supplied model. Use half-open windows [10:00:00, 10:01:00), [10:01:00, 10:02:00), [10:02:00, 10:03:00) as a transparent interpretation of the supplied aligned 60-second windows. The final endpoint is derived, not an extra log message. The packet states equal input size and offered rate; it does not supply the full request distribution, per-worker timing, dependency breakdown or instrument configuration.

### 4.2 Draw a system context diagram

The following is a conceptual architecture, not an observed design of the synthetic tool. A worker is a unit of concurrent execution; whether the actual implementation uses processes, threads or asynchronous tasks is unknown. A worker count does not equal CPU count. Annotate your own diagram with known facts, assumptions and unknown boundaries.

```text
input workload (same offered rate / input size)
                         |
                         v
              application dispatcher
                         |
             configured workers (2 or 12)
                         |
       +-----------------+------------------+
       |                 |                  |
       v                 v                  v
 CPU scheduler     virtual memory      optional dependency
 execution/wait    allocation / access      request/wait
       |                 |                  |
       |          cache / DRAM              v
       |                 |              network path
       |         possible reclaim / paging  (RTT only)
       |                 v
       +-----------> storage I/O
                         |
                 result / error / timeout

 GPU: separate device memory and activity observations;
 no evidence that the data preparation path requires GPU compute.
```

Explain at least four relationships: scheduler execution versus waiting; virtual memory versus physical pages; a possible storage path during paging; the difference between path RTT and full dependency time. Indicate the GPU path as optional/unverified, not a required execution stage. A system boundary also separates host metrics from process metrics. A low host CPU mean does not show what a single worker, core, guest or quota is doing.

## 5. Investigation planning and incident timeline

### 5.1 Milestone A — scope charter (P2-01)

Write a half-page charter before analysis. Include: investigator role, authorized sandbox, supplied case boundary, objective, target workload, baseline window, three target definitions, practical tools, assumptions, limits, stop conditions, and what will remain outside scope. Separate the two lanes in Section 3. Predict what would constitute a successful restore before doing it. Record the project guide/rubric version used if known. Do not give the scenario a fabricated real owner or claim a real incident ticket.

### 5.2 Milestone B — timeline reconstruction (P2-02)

Retain the exact original six log lines in a private or synthetic evidence record. Create a timeline with one row per line, plus separately identified window boundaries if useful. Do not claim the first log about low memory is the exact time pressure began. No log shows when all requests recovered. A log timestamp records the stated event, not all earlier causes. The third window is a supplied aggregate even though it includes a recovery monitor log partway through.

| Time / window | SUP evidence ID and exact event | State/change | What it supports | What remains unknown |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

Answer: What was normal? What change preceded the incident? Which symptom was logged first? What action is represented by the recovery change? What is the distinction between sequence and causation? If converting UTC to local time, record the offset and keep the original timestamp. Do not fabricate exact durations from the aggregate windows.

### 5.3 Baseline and measurement quality

A baseline is a reference under specified conditions, not a universal guarantee. Matching input size, offered rate and 60-second interval helps comparison. The data does not establish matched cache warmth, input composition, background work, quotas, storage workload mix or downstream dependency health. Record at least four plausible confounders and which measurement would address them. Compare like with like: p95 completed-operation latency to the same p95 definition, not to average disk I/O latency. Do not average percentiles to infer a new overall p95. The denominator of the error rate must include the failed operations; successful throughput alone cannot reveal error proportion.

## 6. Quantitative investigation (P2-03)

Use a calculator or manual arithmetic. Keep the exact original packet intact; put derived values in a separate table. Show formulas, substituted values, units, rounding and interpretation. The case supplies rates over a fixed window, so multiplication by window length yields the educational counts. In real telemetry with rounded average rates, derived counts may be approximate; direct event counts are preferred. Here the counts reconcile exactly by design.

### 6.1 Mathematical toolbox — independent worked examples (not P2 answers)

| Quantity | Formula | Unrelated worked example |
|---|---|---|
| Offered count | offered operations/s × seconds | 50 × 20 = 1,000 operations |
| Successful count | success rate × seconds | 47 × 20 = 940 operations |
| Failed count | failure rate × seconds | 3 × 20 = 60 operations |
| Error percentage | failed / offered × 100 | 60 / 1,000 × 100 = 6% |
| Throughput reduction | (baseline − incident) / baseline × 100 | (50 − 40) / 50 × 100 = 20% |
| Latency ratio | incident latency / baseline latency | 210 ms / 70 ms = 3× |
| Percentage point change | new percentage − old percentage | 6% − 2% = 4 percentage points |
| VRAM occupancy | used / total × 100 | 3 GiB / 12 GiB × 100 = 25% |

A ratio of 3× means the new value is three times the old value, or a 200% increase, not a 300% increase. A 20% throughput loss is not necessarily undone by a 20% increase from the lower value. A percentage-point change is different from a relative percentage change. `MiB/s` measures binary bytes per second; `Mbit/s` uses decimal bits per second. For a separate example, 1 MiB/s = 1,048,576 bytes/s × 8 = 8.388608 Mbit/s. Do not add the disk and network rates: even converted to common units, they represent different paths and may include overlapping data. A p95 of 210 ms describes a distribution quantile under the tool's definition; it is not the mean or the exact latency of every request. Do not multiply p95 by request count to obtain total waiting time.

### 6.2 Required computations

Complete the following worksheet independently. Use the original offered rate as denominator after verifying successful plus failed equals offered in each window. A target equality passes for inclusive thresholds. Use unrounded values when evaluating a limit; round only for communication. A zero baseline makes relative percentage change undefined, so report absolute change instead.

| Quantity | Formula/units | Baseline | Incident | Recovery | Evidence ID |
|---|---|---|---|---|---|
| Duration | seconds | | | | |
| Offered count | offered rate × duration | | | | |
| Successful count | successful rate × duration | | | | |
| Failed count | failed rate × duration | | | | |
| Count reconciliation | success + failure = offered | | | | |
| Error rate | failed / offered × 100 (%) | | | | |
| Successful throughput | operations/s | | | | |
| p95 completed-operation latency | ms | | | | |
| VRAM occupancy | used / total × 100 (%) | | | | |

| Required comparison | Formula and denominator | Your result | Meaning and limitation |
|---|---|---|---|
| Incident throughput reduction versus baseline | (B − I) / B × 100 | | |
| Incident p95 latency ratio | I / B | | |
| Incident disk mean I/O latency ratio | I / B | | |
| Incident error-rate change | percentage points | | |
| Available RAM change | I − B (GiB) | | |
| Swap-in change | I − B (MiB/s) | | |
| Recovery throughput difference from baseline | R − B (operations/s) | | |

The first three ratios, counts, error rates and VRAM fraction are mandatory original calculations; the supplementary differences help you explain the mechanism. Provide one annotated trend plot or a hand-drawn small-multiple diagram for success rate, p95 latency and error rate, with units, time windows and targets. Do not plot unrelated metrics on one unlabeled axis. Three points do not establish continuous behavior between windows.

## 7. Five-resource interpretation (P2-04)

Read all resource signals before selecting a candidate bottleneck. A bottleneck is a resource or stage limiting progress for a particular workload and time interval. It can change as workload or configuration changes. Utilization describes activity over a scope and interval; capacity is a limit; saturation/pressure concerns unmet demand or waiting; throughput counts completed work or transferred data per time; latency measures delay. A high or low number without scope and comparison is insufficient.

### 7.1 CPU and execution

Host busy percentage aggregates processor activity; exact accounting conventions depend on OS/tool and are unspecified here. An increase can reflect additional useful work, retry overhead, scheduling, memory management or other activity. Low aggregate activity can coexist with a single saturated logical CPU, runnable queue delays, a CPU quota or blocked workers. Record host versus process scope, per-core evidence missing, and why worker count is not proof of CPU saturation. An authorized owner might inspect per-core utilization, runnable queue or workload-specific CPU and throttling metrics in an equivalent environment. Do not run monitoring commands against a nonexistent P2 host.

### 7.2 Memory and paging

Available RAM is an OS estimate of memory usable for additional work without the same cost as forcing pages out; exact definitions vary. It is not simply free DRAM, nor can application usage be recovered by subtracting from total RAM. Total host RAM is not supplied. Concurrent tasks can keep more buffers and working sets resident, but sharing, allocation patterns and limits matter. Virtual addresses are translated to physical pages; not every fault is a swap read. Some faults are resolved with resident pages, zero-filled pages or mapped files; a fault requiring storage may stall work. Swap-in indicates pages being read from swap under the supplied metric definition, not all disk reads or a count of OOM events. An OOM kill is not documented. The source of swapped pages and per-process memory consumption are unknown.

If more worker working sets lead to reclaim/paging, tasks may spend more time waiting even if CPU activity rises only modestly. Shared memory may be counted in several processes' RSS (resident set size); summing RSS can double-count shared pages. For a real authorized diagnostic, request scoped RSS/working-set trends, proportional memory accounting where available, fault types, paging attribution, memory pressure/stall data and applicable guest or cgroup limits. Treat their availability and units as platform-specific. Do not read host-wide details outside permission.

### 7.3 Storage and waiting

Disk mean I/O latency is a device/monitor-level average for an unspecified mix of operations. It is not p95 application latency. More bytes per second can occur with larger transfers, greater concurrency, paging or competing I/O while individual requests become slower. A queue can develop when demand exceeds service capacity; waiting adds to response time. A higher average latency does not by itself distinguish queueing, slow device service, filesystem activity, storage throttling, cache effects or unrelated jobs. Neither queue depth nor IOPS is supplied. Disk throughput includes potentially mixed activity; do not subtract swap-in rate from disk throughput to claim exact application read speed. Request matched device queue/service indicators and workload-attributed read/write evidence where safely available. Do not run a disk benchmark or repair utility.

### 7.4 Network and dependencies

RTT concerns round-trip delay along the measured path, not necessarily the same host or protocol as an application dependency. Application delay may include DNS, connection establishment, TLS, server queue, execution, retries and transfer. Payload throughput can change because of demand as well as capacity. Similar RTT weakens some path-level explanations but cannot eliminate a slow external service. Dependency endpoint identity, status distribution, retry counts and stage-level timings are absent. Propose requesting sanitized per-dependency timings and error counts from the owner; do not contact a real endpoint or capture traffic.

### 7.5 GPU and host/device boundaries

Device-memory occupancy is a capacity fraction; GPU busy is a reported activity-time fraction under the tool's sampling definition. They do not measure identical things. A discrete GPU can retain memory while idle. Low device activity could reflect a CPU-only workload, upstream starvation, short bursts, synchronization or sampling scope. There is no evidence that this data-preparation workload needs GPU compute, or that GPU memory is limiting it. Do not infer achievable FLOPS, power, model size or acceleration from these values. No hardware measurement or GPU installation is required. An owner could request device/engine activity and host-to-device transfer timing if the workload really uses a GPU.

### 7.6 Required resource matrix

Use one row per relevant metric, grouped into all five resources. Fill all values from the original packet. Add a separate row for workload outputs. Explicitly mark missing information; avoid making up measurements.

| Resource / metric | Unit / scope / window | Baseline | Incident | Recovery | Change | Supports / weakens | Missing observation |
|---|---|---|---|---|---|---|---|
| CPU | | | | | | | |
| Memory (available, swap-in separately) | | | | | | | |
| Storage (latency, throughput separately) | | | | | | | |
| Network (RTT, payload separately) | | | | | | | |
| GPU (memory, busy separately) | | | | | | | |
| Workload (success, error, p95 separately) | | | | | | | |

For each resource explain one incorrect inference to avoid. Give a brief assessment of whether the supplied evidence supports that resource as a leading candidate, an alternative, or an unresolved contributor. Cite evidence IDs, not external research links, within your report. The classification is a reasoned assessment, not a definitive diagnosis.

## 8. Competing hypotheses and causal reasoning (P2-05 and P2-06)

A symptom is observable deviation (e.g., increased latency). A trigger is a preceding change that may have initiated it. A mechanism explains how it could happen. A contributing factor can increase severity without being the sole cause. An underlying cause is a substantiated explanation at an appropriate layer; the case does not establish the implementation-level cause. Mitigation reduces impact; rollback restores an earlier configuration; recovery verification checks specified behavior; prevention aims to reduce recurrence. These are different engineering claims.

### 8.1 Required alternatives

Evaluate at least these three hypotheses, without reading the key:

- H1 — Increased concurrent workers cause memory pressure and paging, contributing to storage delay and application timeouts.
- H2 — An independent disk subsystem slowdown contributes to the incident, rather than paging being the primary cause.
- H3 — A slow external network/application dependency contributes to the incident, despite potentially stable path RTT.

Optional H4: CPU scheduler/limit or other shared-resource contention. An optional hypothesis must not replace any of the three required alternatives. Hypotheses may coexist. Do not artificially force a single cause.

| Hypothesis | Mechanism | Supporting SUP/CALC IDs | Contradicting/weakening evidence or none supplied | Confidence with reason | Safe distinguishing observation | Predicted finding if true / if weakened |
|---|---|---|---|---|---|---|
| H1 | | | | | | |
| H2 | | | | | | |
| H3 | | | | | | |

Use a qualitative confidence scale such as high/medium/low relative to this packet, with an explanation. It is not a measured probability. Missing evidence is not contradictory evidence. A discriminating observation should separate at least two plausible explanations, not simply repeat a symptom. Prefer a check that is read-only, owner-approved, narrowly scoped and interpretable. Do not label your proposed check RUN.

### 8.2 Design a candidate causal chain

Use dashed or explicitly labeled hypothesized arrows. Start from the configuration revision and end with the observed workload outcomes. Include the mechanisms you propose and separate competing paths. Example format (replace placeholders with your own reasoning):

```text
SUP change --[hypothesized]--> candidate mechanism
       --[hypothesized]--> resource waiting
       --[hypothesized]--> SUP workload symptoms
alternative cause --[hypothesized]--> same symptoms
SUP restoration --[temporal association, not proof]--> SUP recovery
```

Explain why the ordering of logs and changes in matched windows supports some hypotheses but does not definitively establish causal attribution. Identify evidence that could contradict your leading explanation. For H1 in particular, consider per-process RSS, paging attribution, worker settings actually applied, and device queue/service metrics. For H3 distinguish measured RTT from full dependency timing. Avoid assuming an allocation leak, bad disk, network outage, thermal throttle, GPU exhaustion or OOM kill without supporting data.

### 8.3 Safe minimal reproduction and decision to stop

A minimal reproduction is a small, controlled experiment aimed at one mechanism. In this project there is no authorized real workload reproduction; the supplied synthetic data is the analysis route. Your actual reproduction is the byte mismatch and restoration in Section 10. Write a paper-only proposal (SIM) for how an owner might validate the leading hypothesis with matched workload, one controlled variable, version/configuration checks, monitoring, bounded time/resource budgets, stop thresholds and rollback. Do not execute it. In a real setting, reproduction can introduce risk; if there is insufficient authorization or an inconclusive diagnosis with potential harm, escalate instead of guessing. A safe next observation can be preferable to a configuration change.

## 9. Simulated mitigation and recovery plan (P2-07)

The supplied scenario states that revision A was restored in a controlled simulation. You will design a recovery plan, not apply a real rollback. State who would approve it (role, not an invented named person), known-good configuration reference, what to preserve, expected outcome and stop conditions. Consider the cost of delay, risk of change, reversibility and evidence preservation. Increasing resources without knowing the limiting mechanism may waste money or shift contention. Lowering concurrency might reduce pressure but also reduce maximum throughput; it is a trade-off to verify, not a universal tuning rule.

| Phase | Your proposed action (SIM only) | Prerequisite / owner authorization | Verification | Stop / escalate condition |
|---|---|---|---|---|
| Triage and preserve | | | | |
| Confirm candidate revision and known-good reference | | | | |
| Approve and prepare rollback | | | | |
| Model restoring A | | | | |
| Functional verification | | | | |
| Matched load / sustained target verification | | | | |
| Document residual risk and follow-up | | | | |

Your proposed real-world verification design (not performed) should include: known-good reference authenticated through the owner's trusted process; actual active configuration checked, not merely a file on disk; functional output and errors verified using authorized inputs; comparable workload rate, request mix, measurement definitions and scopes; explicit observation duration and repeated windows agreed by owner; throughput, p95 and error thresholds; no unintended impacts; approval and backout plan if recovery fails. Do not assume a service reload or restart is safe. No real service commands belong in this submission. If the owner has not authorized a change, remain read-only and escalate.

## 10. Actual synthetic configuration restoration (P2-08)

### 10.1 Purpose and preflight

This is the mandatory RUN task. The three text files are not connected to an application, scheduler or real configuration system. The values `workers=2` and `workers=12` are only text. Do not run them as commands or interpret them as instructions to configure a real program.

Create a new private local directory within your already authorized workspace. Confirm its parent and that you have write permission and no shared/synced or remote storage. Use a new name for each attempt. Ensure no existing files, links or junctions are present. If using an editor, disable automatic formatting for these fixtures or record what it does; choose ASCII/UTF-8 without BOM. Record actual newline convention (LF, CRLF or no final newline). Use only one platform route; do not mix them or perform all alternatives. Use the native tools first if available; the optional verifier is a read-only cross-check. Keep original and modified files unchanged after their intended creation. No destructive cleanup is required.

Predict EXP outcomes: original digest recorded before copying; initial working copy byte-identical; modified copy has expected text and different bytes/digest; fresh restored copy matches original bytes, baseline digest and exact content; original and modified copy preserved; exit/return outcomes recorded. Capture negative comparison intentionally and distinguish it from an unexpected error.

### 10.2 Linux / macOS native route

The following commands are reference procedures to use one step at a time. Start from the confirmed authorized parent. Use an unused directory name; if `mkdir` or `cd` fails, stop. Confirm current location privately before any write. The commands assume a private empty directory and no concurrent changes by others. Do not paste the whole section as a shell script. Read command output and capture `echo $?` immediately after a command whose native exit status is needed; a later command changes that status. On Linux use `sha256sum`; on macOS, if available, use `shasum -a 256` instead. Do not install utilities merely for the exercise.

```sh
mkdir p2-recovery-attempt-01
```

Only after successful creation:

```sh
cd p2-recovery-attempt-01
pwd
```

Confirm the new directory is correct, private and empty. Create the reference with exactly one LF at the end (`printf` avoids ambiguity from shell-dependent `echo` behavior). The command uses shell noclobber in a subshell to avoid overwriting an existing regular file; the private-directory and no-link checks still matter.

```sh
(set -C; printf 'workers=2\n' > workers-known-good.txt)
echo $?
```

Check the reference visually and record its byte length and digest, before making the working copy.

```sh
cat workers-known-good.txt
wc -c < workers-known-good.txt
sha256sum workers-known-good.txt
```

On macOS substitute `shasum -a 256 workers-known-good.txt`. Do not compare the displayed filenames as part of the digest; compare the 64 hexadecimal digits. Confirm the destination does not exist, then make a working copy.

```sh
cp workers-known-good.txt workers-working.txt
echo $?
```

```sh
cmp -s workers-known-good.txt workers-working.txt
echo $?
```

`cmp` returns 0 for identical contents, 1 for differences, and greater than 1 for trouble (commonly 2). Stop for any unexpected status. Now edit only `workers-working.txt`, preserving LF; you may use your existing editor or the following explicit replacement after confirming it is the intended regular file. This is the single intentional overwrite of a disposable copy.

```sh
printf 'workers=12\n' > workers-working.txt
echo $?
```

```sh
cat workers-working.txt
sha256sum workers-known-good.txt workers-working.txt
cmp -s workers-known-good.txt workers-working.txt
echo $?
```

On macOS substitute `shasum -a 256 workers-known-good.txt workers-working.txt`. Record the known-good digest still matching your original baseline, the modified digest differing, and comparison status 1. Save the modified digest as evidence. An I/O error is not a successful negative control.

Confirm `workers-restored.txt` does not exist (including a dangling link). Restore to that fresh path from the original; do not restore over the working copy.

```sh
cp workers-known-good.txt workers-restored.txt
echo $?
```

```sh
sha256sum workers-known-good.txt workers-working.txt workers-restored.txt
cmp -s workers-known-good.txt workers-restored.txt
echo $?
```

```sh
cat workers-restored.txt
wc -c < workers-restored.txt
cmp -s workers-working.txt workers-restored.txt
echo $?
```

The final comparison of working versus restored is expected to differ. For macOS use the corresponding `shasum` commands. Verify all recorded outcomes and preserved files against your initial predictions; do not accept a copy command's zero status alone. Record actual bytes/newline convention (for example `od -An -tx1 workers-restored.txt` if supported). Save only minimized evidence.

### 10.3 Windows PowerShell native route

Work in an existing authorized filesystem directory in PowerShell, not a Registry or other provider path. Run commands one by one. Create an unused directory using `New-Item` without `-Force`; stop if creation fails. Confirm current location. Use `-ErrorAction Stop` on cmdlets to make unexpected errors explicit. Do not treat `$LASTEXITCODE` as a cmdlet's status; that variable tracks native programs/scripts, and cmdlets use their own error/status mechanisms. Capture actual cmdlet result or exception, and inspect the outputs. No elevated prompt or execution-policy change is required.

```powershell
New-Item -ItemType Directory -Path 'p2-recovery-attempt-01' -ErrorAction Stop
Set-Location -LiteralPath 'p2-recovery-attempt-01' -ErrorAction Stop
Get-Location
```

Check private empty directory and absence of links/reparse points. The following uses .NET ASCII encoding and explicit LF, with no BOM; it writes only the synthetic reference after confirming absence. The path is constructed from the current filesystem location rather than assuming .NET's process directory equals PowerShell's location.

```powershell
if (Test-Path -LiteralPath 'workers-known-good.txt') { throw 'Reference already exists' }
$ref = Join-Path (Get-Location).Path 'workers-known-good.txt'
[System.IO.File]::WriteAllBytes($ref, [System.Text.Encoding]::ASCII.GetBytes("workers=2`n"))
Get-Content -LiteralPath 'workers-known-good.txt' -Raw -ErrorAction Stop
(Get-Item -LiteralPath 'workers-known-good.txt' -ErrorAction Stop).Length
Get-FileHash -LiteralPath 'workers-known-good.txt' -Algorithm SHA256 -ErrorAction Stop
```

Record the original digest before copying. Verify the destination is absent, then copy. A `Test-Path` result alone is not a security guarantee against concurrent changes or dangling links; the private fresh directory and manual link checks are prerequisites.

```powershell
if (Test-Path -LiteralPath 'workers-working.txt') { throw 'Working path already exists' }
Copy-Item -LiteralPath 'workers-known-good.txt' -Destination 'workers-working.txt' -ErrorAction Stop
$work = Join-Path (Get-Location).Path 'workers-working.txt'
[Convert]::ToBase64String([System.IO.File]::ReadAllBytes($ref)) -ceq [Convert]::ToBase64String([System.IO.File]::ReadAllBytes($work))
```

The equality check must be `True` before continuing. Base64 encodes bytes into a reversible string; comparing complete encodings case-sensitively tests byte equality for these tiny fixtures. It is not hashing or encryption. The next command deliberately changes only the working copy, after verifying its identity.

```powershell
[System.IO.File]::WriteAllBytes($work, [System.Text.Encoding]::ASCII.GetBytes("workers=12`n"))
Get-Content -LiteralPath 'workers-working.txt' -Raw -ErrorAction Stop
Get-FileHash -LiteralPath 'workers-known-good.txt','workers-working.txt' -Algorithm SHA256 -ErrorAction Stop
[Convert]::ToBase64String([System.IO.File]::ReadAllBytes($ref)) -ceq [Convert]::ToBase64String([System.IO.File]::ReadAllBytes($work))
```

The comparison should now return `False`; a thrown exception is not equivalent to `False`. Record the actual modified digest. Check the original still matches the baseline. Restore into an absent path.

```powershell
if (Test-Path -LiteralPath 'workers-restored.txt') { throw 'Restore path already exists' }
Copy-Item -LiteralPath 'workers-known-good.txt' -Destination 'workers-restored.txt' -ErrorAction Stop
$restored = Join-Path (Get-Location).Path 'workers-restored.txt'
Get-FileHash -LiteralPath 'workers-known-good.txt','workers-working.txt','workers-restored.txt' -Algorithm SHA256 -ErrorAction Stop
[Convert]::ToBase64String([System.IO.File]::ReadAllBytes($ref)) -ceq [Convert]::ToBase64String([System.IO.File]::ReadAllBytes($restored))
[Convert]::ToBase64String([System.IO.File]::ReadAllBytes($work)) -ceq [Convert]::ToBase64String([System.IO.File]::ReadAllBytes($restored))
Get-Content -LiteralPath 'workers-restored.txt' -Raw -ErrorAction Stop
(Get-Item -LiteralPath 'workers-restored.txt' -ErrorAction Stop).Length
Format-Hex -LiteralPath 'workers-restored.txt' -ErrorAction Stop
```

Check for original/restored equality and working/restored inequality, matching baseline digest, intended bytes and retained modified digest. The hexadecimal display can confirm trailing LF (`0A`). Do not use `Compare-Object` on text lines as a substitute for byte equality; line decoding may discard encoding/newline distinctions.

### 10.4 Optional read-only Python verifier

If an approved Python 3 interpreter is already available, the following supplied program independently checks the three files and prints exact bytes, length and SHA-256. Save it as `verify_recovery.py` inside the fresh sandbox after creating the three fixtures. It is not a programming assignment, does not change files, and does not execute any configuration. Read it first. The file reads are bounded to 65 bytes each; the fixtures must be regular tiny files in the private directory with no symlinks/reparse points. It supports LF, CRLF and no final newline for editor-created fixtures; all three files must use the same newline convention for this controlled one-variable exercise. The native procedures above use LF. The program is a supplementary check, not a replacement for your pre-edit baseline hash and first copy comparison.

```python
from pathlib import Path
import hashlib
import sys

NAMES = (
    "workers-known-good.txt",
    "workers-working.txt",
    "workers-restored.txt",
)


def read_fixture(name):
    path = Path(name)
    if path.is_symlink() or not path.is_file():
        raise ValueError(f"Not a regular fixture: {name}")
    with path.open("rb") as stream:
        data = stream.read(65)
    if len(data) > 64:
        raise ValueError(f"Unexpected fixture size: {name}")
    return data


try:
    known, working, restored = [read_fixture(name) for name in NAMES]
    for name, data in zip(NAMES, (known, working, restored)):
        print(f"{name}: bytes={len(data)} sha256={hashlib.sha256(data).hexdigest()} content={data!r}")
    conventions = {b"workers=2\n": b"\n", b"workers=2\r\n": b"\r\n", b"workers=2": b""}
    ending = conventions.get(known)
    if ending is None:
        raise ValueError("Unexpected known-good content or encoding")
    passed = (
        working == b"workers=12" + ending
        and restored == known
        and hashlib.sha256(working).digest() != hashlib.sha256(known).digest()
        and hashlib.sha256(restored).digest() == hashlib.sha256(known).digest()
    )
    print("PASS: fixture contents and digests" if passed else "FAIL: fixture mismatch")
    sys.exit(0 if passed else 1)
except (OSError, ValueError) as exc:
    print(f"ERROR: {exc}", file=sys.stderr)
    sys.exit(2)
```

Run with the verified interpreter in the fixture directory: `python3 verify_recovery.py` (Linux/macOS) or `python verify_recovery.py` (Windows, only if resolved to the intended interpreter); use the full trusted executable path if needed. Record stdout, stderr and native exit status immediately (`echo $?` or `$LASTEXITCODE`). Expected status 0 denotes the script's stated predicates all passed; 1 denotes wrong fixture comparison; 2 denotes invalid/missing/oversized fixture or I/O error handled by the script. Other failures may occur outside its handling (e.g. interpreter unavailable). It is not designed for hostile files or shared directories. It cannot verify that a file was truly copied rather than independently rewritten, establish historical preservation or prove identity of the trusted reference. Your actual recorded creation/copy/edit/restore sequence and baseline digest supply that context.

### 10.5 Evidence requirements and failure handling

| Stage | Expected result (EXP) | Actual result (RUN/OBS) | Evidence ID |
|---|---|---|---|
| Preflight | New authorized directory, empty, no links | | |
| Original creation | Exact `workers=2`, recorded newline | | |
| Baseline | Original SHA-256 before copying | | |
| Initial copy | Byte equality with original | | |
| Edit | Only working copy becomes `workers=12` | | |
| Negative check | Working digest and bytes differ | | |
| Restore | New path copied from known-good | | |
| Positive check | Restored digest and bytes equal original | | |
| Content check | Restored exact known-good text and newline | | |
| Preservation | Original baseline unchanged, working modified digest unchanged | | |
| Closure | No other files/settings/services changed; evidence retained safely | | |

If a digest differs unexpectedly, distinguish byte changes (encoding, CRLF/LF, BOM, final newline) from wrong source/path or read errors. Do not normalize a reference after recording its baseline. If the initial copy fails or the original was changed, stop and mark the attempt invalid/pending; use a new directory and fresh original after remediation. If restored file exists, do not overwrite it to make the evidence look right. Keep previous attempt records and use a new attempt. If a hash tool is missing, use an approved equivalent and document it; a paper answer cannot satisfy P2-08.

Hashing helps verify identity against the recorded reference, while direct byte comparison establishes equality for the files read at that time. Neither establishes provenance, authenticity, durability after power loss, correctness of application behavior, or that a real system has reloaded a configuration. The actual restoration demonstrates only this file-level recovery. The supplied incident remains SUP. Do not mix the hashes into the synthetic telemetry as if they came from the incident host.

## 11. Supplied recovery verification and counterfactual (P2-09 and P2-10)

Assess all three original targets for each phase. Use the supplied success rate, p95 latency and calculated error percentage. Treat equality as within the threshold. For each result, include signed margin using a convention that positive means within the target: throughput minus minimum, maximum latency minus observed p95, maximum error percentage minus actual error percentage. The latter is in percentage points. Do not combine different units into a single score.

| Phase | Success rate / target / margin / pass? | p95 / target / margin / pass? | Error / target / margin / pass? | All targets satisfied? |
|---|---|---|---|---|
| Baseline | | | | |
| Incident | | | | |
| Recovery | | | | |

Discuss whether the recovered window is identical to baseline, whether the result shows sustained recovery, whether p95 includes failed operations (the packet defines completed-operation latency but provides no separate failed-operation distribution), and what evidence would establish output correctness beyond successful-operation counts. If the recovery window meets all targets, that is a pass for the supplied window only. A one-minute aggregate cannot prove the service will remain healthy. Do not claim a formal SLO over a longer interval that was not measured.

**Required counterfactual:** suppose available RAM recovered but p95 latency remained high. Label this hypothetical SIM, not an extra SUP record. What additional measurements of disk queue/service time and dependencies would distinguish ongoing I/O congestion, a slower independent disk, application dependency delay, or a different bottleneck? Would meeting memory and throughput targets alone satisfy the original recovery contract? Explain why a new diagnosis or escalation might be necessary, and what observation would change your conclusion. No real reproduction is authorized.

### 11.1 Layered recovery model

```text
known-good file bytes match                actual RUN evidence
        |  does not establish
        v
application loaded expected configuration  requires authorized owner evidence
        |  does not establish
        v
functional behavior and valid output       requires functional verification
        |  does not establish
        v
performance within targets                 SUP for one supplied window only
        |  does not establish
        v
sustained recovery and recurrence risk     requires further observation
```

Avoid saying “we fixed the workstation” in a report about a supplied case. Prefer “the supplied recovery window meets the stated criteria” if your calculations support it, and “the sandbox restore was byte-verified” only if your own RUN evidence supports it. Unresolved causal attribution and sustained behavior must be separate findings.

## 12. Deliverables, report, technical defense and acceptance

### 12.1 Suggested private working layout

This is a learner workspace example, not a change to the curriculum tree. Use relative safe names; do not include private identifiers in shared copies. Keep original and review copies separate.

```text
p2-attempt/
├── scope.md
├── supplied/
│   ├── telemetry.md
│   └── synthetic-logs.txt
├── analysis/
│   ├── timeline.md
│   ├── calculations.md
│   ├── resource-matrix.md
│   ├── hypotheses.md
│   └── causal-diagram.md
├── recovery-fixture/
│   ├── workers-known-good.txt
│   ├── workers-working.txt
│   └── workers-restored.txt
├── evidence-index.md
├── recovery-plan.md
├── recovery-verification.md
├── incident-report.md
└── review-and-remediation.md
```

You may keep the actual fixture in a separately named private directory; document its safe relative identifier. Do not copy real logs, hostnames, usernames, serial numbers, secrets, public IPs, private paths or unrelated data into this portfolio. Share only reviewed redacted copies. Hash originals and redacted artifacts separately if needed; redaction changes bytes and may change digest. Never remove uncertainty or alter metrics during redaction. Keep evidence from failed attempts. Do not run broad log collection or publish an unreviewed repository.

### 12.2 Evidence index and claim traceability

| Evidence ID | Type | Relative artifact / source | Window/time and scope | Method, tool/version, units | Actual result / limitation |
|---|---|---|---|---|---|
| P2-SUP-01 | SUP | original telemetry | three 60 s windows | supplied definitions | original values; synthetic |
| P2-SUP-02 | SUP | original log excerpts | UTC, supplied incident | six messages | partial log only |
| P2-CALC-01 | CALC | calculations | from P2-SUP-01 | formulas, units | learner completes |
| P2-RUN-01 | RUN | actual baseline hash | learner records | command/version/status | pending until executed |
| ... | ... | ... | ... | ... | ... |

These identifiers are suggestions, not evidence that anything has been done. Assign further IDs for byte comparisons, modified digest, restored digest, content, preservation and cleanup. Use a claim register with columns claim, status (supported/uncertain/verified within scope), supporting evidence IDs, alternative explanation, limitations and next action. Attach command exit statuses or boolean comparisons with timestamps; distinguish a command's failure from expected inequality. Mark paper-only procedures EXP or SIM. A screenshot alone without command, context and interpretation is insufficient.

### 12.3 Incident report template

Write a concise report, preferably 2–4 pages of narrative plus tables and evidence appendices. The suggested length is not a rubric requirement. Use neutral language and separate facts, calculations, hypotheses and conclusions.

1. **Executive summary:** problem, workload impact, leading supported hypothesis, status of supplied recovery and actual file exercise. Avoid certainty unsupported by evidence.
2. **Scope and authorization:** what was supplied, what was actually executed, what was excluded, tools and environment scope.
3. **Baseline and incident timeline:** aligned windows and exact logs with evidence IDs, derived boundaries labeled as such.
4. **Impact and quantitative analysis:** counts, error rates, ratios, five-resource table, trends, target evaluation and assumptions.
5. **Diagnostic reasoning:** three required alternatives, candidate mechanism diagram, supporting/weakening evidence, missing evidence and confidence rationale.
6. **Recovery and risk:** simulated rollback plan, owner approval conditions, actual file restoration proof, preservation, verification boundaries and stop criteria.
7. **Recovery result and counterfactual:** all three targets, residual uncertainty, why further observations may be needed if latency persists.
8. **Follow-up actions:** proposed owner role, evidence/check required, priority justified by risk and information value, success criterion; no unsupported claims of completion.
9. **Evidence index, limitations and review:** artifact references, failed/pending tasks, remediation and independent reviewer result if actually obtained.

Example of a bounded claim on unrelated data: “For the supplied 20-second case, 940 of 1,000 operations succeeded (CALC), but the timing distribution of failures was not supplied. This is not an observed live system result.” An actual report should use P2 data and your own findings, not this example.

### 12.4 Independent defense

In a brief reviewer discussion, explain the strongest hypothesis and at least one alternative, trace a numerical conclusion to its original inputs, defend a safe discriminating check, demonstrate what the negative and positive file comparisons establish, and state one conclusion you cannot support. Explain why unchanged RTT cannot exclude dependency delay and why higher disk throughput can coexist with slower application operations. Show that recovery is evaluated at the right scope, not inferred from the file restore. A reviewer may request one fresh numerical variant, a changed counterfactual or an independent restore in a new authorized folder. If asked to do anything unsafe, decline and explain the authorization boundary.

### 12.5 Acceptance mapping (ten checks)

The common [capstone-acceptance-rubric.md](capstone-acceptance-rubric.md) controls the assessment. The following checks map its requirements to this project; they are not ten separately weighted rows.

| Check | Required observable deliverable | Evidence / learner status |
|---|---|---|
| P2-01 | Context, objective, baseline, targets, authorization and safety scope | |
| P2-02 | Exact original logs, timestamped timeline and matched window boundaries | |
| P2-03 | Correct counts, rates, ratios, throughput change, VRAM fraction with formulas and units | |
| P2-04 | Five-resource interpretation, scope and uncertainty | |
| P2-05 | Three or more competing hypotheses, evidence, confidence and distinguishing observations | |
| P2-06 | Hypothesized causal chain and relevant missing evidence | |
| P2-07 | Reversible simulated recovery proposal, approval, verification and escalation | |
| P2-08 | Actual known-good, modified and restored files; mismatch, equality, content, baseline and preservation proof | |
| P2-09 | Supplied recovery comparison against all three inclusive targets and residual uncertainty | |
| P2-10 | Counterfactual, complete report, follow-up and independent technical defense | |

P2-08 is the critical actual execution gate. All required artifacts must be present. The original proposed rubric is applied separately to each project:

| Criterion | Weight | Permitted row scores (full / half / zero) | Original minimum where specified |
|---|---:|---|---:|
| Scope and prerequisites | 10 | 10 / 5 / 0 | — |
| Technical correctness | 20 | 20 / 10 / 0 | 16 |
| Completion of required tasks | 20 | 20 / 10 / 0 | 16 |
| Engineering reasoning | 20 | 20 / 10 / 0 | 16 |
| Evidence integrity and reproducibility | 15 | 15 / 7.5 / 0 | 12 |
| Safety and privacy | 10 | 10 / 5 / 0 | 10 |
| Communication | 5 | 5 / 2.5 / 0 | — |
| **Total** | **100** | | **80** |

The stated numerical threshold is at least 80/100 and all criterion minima. Under full/half/zero scoring, the five gated rows effectively require full credit; the smallest total satisfying the numerical gates is 85. This is an arithmetic consequence, not a changed threshold. Do not substitute intermediate marks or average away a failed project. Every mandatory artifact and execution gate must also pass. Fabricated evidence, unauthorized actions, privacy or safety breaches, destructive operations or failure to verify cleanup block acceptance irrespective of total. If an original official policy differs, reconcile it explicitly rather than silently replacing it. Record reviewer confirmation or provisional self-review accurately.

## 13. Common errors, engineering trade-offs and remediation

| Failure mode | Why it matters | Targeted correction and fresh check |
|---|---|---|
| Error rate uses successes as denominator | Changes meaning and target comparison | Reconcile offered = successful + failed; redo on fresh counts |
| Aggregate CPU busy declared cause | Hides scope and waiting | Explain per-core/worker/limit alternatives; interpret a new scenario |
| All faults assumed disk reads | Confuses virtual memory mechanisms | Revisit Module 09; explain resident and storage-backed fault possibilities |
| Disk throughput increase called recovery | Ignores latency and workload success | Compare device and application outcomes separately |
| Stable RTT rules out dependency | Incorrect causal elimination | Draw dependency stages and propose timing evidence |
| VRAM occupancy equated with GPU utilization | Confuses capacity and activity | Compute fresh occupancy and describe scope |
| Rollback correlation claimed proof | Other factors may have changed | Identify confounders and distinguishing observation |
| Actual config changed | Authorization/safety breach | Stop and escalate; do not self-certify; fresh authorized sandbox only after resolution |
| Copy success used as verification | Does not establish bytes or intended content | Repeat with known baseline, mismatch, fresh copy, digest and byte checks |
| Missing tool recorded as zero or RUN | Fabricates evidence | Record pending; use approved equivalent or reviewer-supervised fresh attempt |
| One recovered window called sustained | Exceeds evidence | Specify matched future observation windows and functional checks conceptually |

A good engineering response balances speed and evidence: premature rollback may hide important data, while prolonged investigation can prolong impact. In a real incident the authorized owner prioritizes safety and mitigation while preserving relevant evidence. More detailed monitoring may cost CPU, disk, privacy and time; use minimal scoped observations first. A synthetic file exercise is low risk and cheap, but cannot test application behavior or incident causation. A realistic load experiment could be informative but is not authorized or necessary at this stage. The correct action when evidence is weak can be to stop, communicate uncertainty and request help rather than optimize blindly.

Remediation record: failed criterion, precise gap, evidence ID, prerequisite topic, safe corrective study, fresh task, expected result, actual result and review decision. Keep previous submissions unchanged. A failed actual restore must be repeated safely in a fresh directory with new evidence; a failed reasoning task must be reassessed on a fresh packet or changed scenario. Safety/evidence integrity breaches must be resolved under applicable policy before an accepted reassessment. Do not award new marks merely for rereading an answer.

## 14. Independent extension — fresh diagnostic packet (SYN)

Use this separate author-created case for practice or reviewer selection after completing the original P2 packet. It does not replace the original data or change acceptance requirements. If you have read these questions, a reviewer should vary inputs for a genuinely fresh scored attempt. All values below are invented educational inputs, not measurements. The purpose is to check reasoning when recovery signals disagree.

A synthetic CPU-oriented transformation tool offers 80 operations/s in each of three 30-second windows. A concurrency setting changed before the middle window. A simulated rollback occurred before the final window, but the storage path and dependency timing were not independently investigated. Targets: at least 75 successful operations/s, p95 at most 150 ms, error rate at most 5%. Assume successful and failed outcomes exhaust offered operations within this case.

| Metric | Baseline | Incident | After rollback |
|---|---:|---:|---:|
| Offered operations/s | 80 | 80 | 80 |
| Successful operations/s | 78 | 52 | 76 |
| Failed operations/s | 2 | 28 | 4 |
| p95 completed-operation latency (ms) | 100 | 390 | 210 |
| Host CPU busy (%) | 45 | 55 | 46 |
| Available RAM (GiB) | 7 | 0.8 | 6.8 |
| Swap-in (MiB/s) | 0 | 20 | 0 |
| Disk mean I/O latency (ms) | 5 | 35 | 24 |
| Disk throughput (MiB/s) | 35 | 70 | 38 |
| Network RTT (ms) | 12 | 13 | 12 |
| Network payload throughput (Mbit/s) | 8 | 7 | 8 |
| GPU memory (GiB used / 8 GiB total) | 2/8 | 2/8 | 2/8 |
| GPU busy (%) | 2 | 3 | 2 |

Tasks: calculate all counts, rates and ratios using these new inputs; assess each target including equality; compare the three required hypotheses; explain why a restored memory signal may coexist with an unmet service target; propose two safe distinguishing observations and what would cause escalation. Do not claim a verified root cause. Produce a brief report with SYN/CALC labels. No solution key is supplied for this extension. It is not actual learner evidence until independently attempted and reviewed.

Additional closed-notes prompts: If a restore has matching digest but wrong intended reference content, what failed? If an application reads the restored file but its active revision is still B, what layer of verification is missing? If scope changes from host to container mid-window, can the measurements be compared directly? If the owner refuses a rollback, what safe evidence and escalation are available? Explain with examples different from the original case.

## 15. Original interpretation key — consult only after submitting first attempt

The following is the original roadmap's interpretation key, not a learner submission. If you consulted it before attempting, disclose this and obtain a fresh independent reasoning task. Do not copy the key into your own evidence record.

**Interpretation key (consult after first attempt):** incident successes 64×60=3,840, failures 36×60=2,160, error rate 36%. Baseline 5,940 successes and 60 failures, 1%; recovery 5,880 successes and 120 failures, 2%. Latency rose 420/95≈4.42×; successful throughput dropped (99−64)/99≈35.35%. Disk latency ratio 48/3=16×. VRAM fraction remains 12.5%. All three recovery targets meet or equal the supplied limits. Strongest hypothesis is increased concurrency driving memory pressure and paging, contributing to storage delay. Temporal alignment and recovery after rollback support it, but supplied evidence does not definitively prove causal attribution or exclude all alternatives. The actual fixture restore verifies file recovery only; it does not verify performance recovery. Escalate actual resource exhaustion, data loss, compromise, unapproved access or inconclusive diagnosis to the system owner.

### 15.1 Feedback guidance

Compare your calculations and evidence links to the original interpretation. A strong answer ranks the memory-pressure/paging mechanism above the alternatives while retaining the distinction between supported inference and verified causation. A different confidence ranking is defensible only if it explicitly accounts for all supplied evidence and uncertainties. The higher disk throughput is not a contradiction to slower I/O; disk activity may reflect competing traffic or larger requests. Stable GPU occupancy/activity weakens a device-capacity explanation but does not prove the GPU is irrelevant. Similar RTT cannot rule out application dependency delay. The supplied recovery meets its stated targets but does not reproduce the baseline exactly or prove sustained recovery. Correct arithmetic without explanation does not meet the engineering reasoning requirement. A correct synthetic restore without the earlier baseline, negative control and preserved evidence is incomplete.

For a counterfactual where available RAM recovers but latency remains elevated, request matched disk queue/service metrics, scoped application phase timings and dependency timing rather than declaring recovery. Test proposed claims against alternative explanations. No actual diagnostic check of the synthetic host can be performed. Distinguish planned observations from evidence obtained.

## 16. Mastery verification and downstream handoff

Before submission verify that all ten acceptance checks have evidence IDs, the original SUP packet is intact, the math is independently checked, the three mandatory hypotheses and missing information are addressed, the causal diagram labels hypothesized links, and the simulated recovery plan stays inside authorization. Confirm that actual file integrity and restore proof includes pre-copy baseline, initial equality, controlled mismatch, fresh-path restore, intended content, byte/digest equality and original/modified preservation. Check all three targets and the counterfactual; separate actual file recovery from supplied performance recovery. Confirm no unsafe actions or privacy breaches, and document closure/cleanup without deleting required evidence. Record reviewer decisions per row and remediate every deficiency with fresh evidence.

Project acceptance is independent of the other projects and of overall Stage 0 mastery. Add the final accepted or pending report, review record, sanitized artifact index and limitations to component 10's integrated portfolio. Complete Project 3 and the final knowledge/practical assessments under their own contracts; use component 13 for Stage 1 readiness and remediation. The immediate next curriculum stage is `02-Linux_Fundamentals/`, not direct entry into formal Python or advanced SRE/AI infrastructure. This project prepares you to reason about later system operations without claiming production readiness.
