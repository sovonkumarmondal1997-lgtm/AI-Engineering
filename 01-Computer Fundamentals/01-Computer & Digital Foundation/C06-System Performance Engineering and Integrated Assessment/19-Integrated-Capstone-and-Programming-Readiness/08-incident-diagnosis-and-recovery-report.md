# 08 — Incident Diagnosis and Recovery Report

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`

## 1. Purpose and learning outcomes

A workstation suddenly becomes slow after a configuration change. Its CPU is only moderately busy, available RAM falls sharply, swap-in activity increases, and storage requests take longer. A colleague says that the SSD is broken. Another suggests adding more GPU memory. Both have proposed explanations or remedies, but neither has yet established a cause.

This lesson teaches you to investigate such a situation systematically, using the system architecture, file integrity, network trace and resource analysis skills you have already studied. You will work through a supplied workstation incident, distinguish evidence from hypotheses, design a reversible recovery, restore a harmless synthetic file, and write an incident diagnosis and recovery report. The telemetry is supplied synthetic evidence, not a measurement of your computer. The only required live change is to a disposable text fixture in an authorized private workspace. No incident needs to be created on your actual operating system.

After studying and practising this lesson, you should be able to:

- Define a symptom, expected behavior, impact, investigation scope, baseline and recovery target.
- Construct a factual timeline from supplied logs and align it with measurement windows.
- Interpret CPU, RAM, paging, storage, network and GPU evidence in the context of a workload.
- Distinguish an immediate trigger, contributing mechanism, proximate bottleneck and underlying cause.
- Calculate error rates, throughput changes, latency ratios and other diagnostic quantities with correct units and assumptions.
- Develop and evaluate competing hypotheses, identify missing evidence, and propose safe discriminating observations.
- Distinguish troubleshooting, mitigation, remediation, rollback, recovery verification and escalation.
- Restore a synthetic configuration file to a fresh path and verify byte integrity and expected content independently.
- Determine whether supplied recovery data satisfies the stated requirements without claiming actual service recovery or proven causation.
- Communicate findings, uncertainties, evidence provenance, limitations, and follow-up actions in a structured technical report.

This is a guided learning component that prepares you for `Projects/02-workstation-incident-simulation-and-recovery.md`. It is not the independent project, final assessment, professional incident response training or evidence that a real service has been restored.

## 2. Focused prerequisite review and cross-module integration

Use the following map to revisit specific concepts instead of rereading entire modules. The upstream paths are module names within Stage 0.

| Upstream module | Recall | Application here |
|---|---|---|
| `00-Stage-0-Overview/` | Authorized practice, mastery and safety policy | Establish permission, stop rules and evidence requirements |
| `02-Number-Systems-and-Digital-Data-Representation/` | Rates, units, percentages, bytes | Calculate impact and compare windows |
| `05-Memory-Architecture-and-Hierarchy/` | RAM, caches, latency and locality | Interpret memory demand and waiting |
| `06-Storage-Devices-and-Data-Persistence/` | Storage latency, throughput, persistence | Evaluate storage and recovery hypotheses |
| `08-Operating-Systems-and-Process-Management/` | Processes, threads, scheduling and blocking | Explain worker concurrency and waiting |
| `09-Operating-System-Memory-Management/` | Virtual memory, paging, reclaim and swap | Explain why memory pressure can affect storage |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, bytes, hashes, backups | Verify a fresh-path restoration |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Working directory, streams, command status | Execute only bounded, understood commands |
| `12-Programs-Languages-and-Runtime-Foundations/` | Program behavior, exit status | Separate execution success from correctness |
| `13-Computer-Networks-and-Internet-Fundamentals/` | RTT, throughput and application requests | Evaluate network and dependency delay |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, integrity, authorization, redaction | Protect system and evidence |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host/guest scope and resource quotas | Avoid comparing different resource boundaries |
| `16-GPU-and-AI-Accelerator-Architecture/` | Device memory and compute activity | Distinguish GPU occupancy from workload bottlenecks |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Baselines, repeatability and hypothesis testing | Build the investigation and recovery plan |
| `18-Developer-Workstation-and-Programming-Readiness/` | Trusted tools and reproducibility | Use an existing interpreter if available |

Bring your scope charter from capstone 01, inventory from 02, architecture diagrams from 04, file and process evidence from 05, network-layer reasoning from 06, and five-resource worksheet from 07. Component 03 reinforces byte-level representation: a line ending can change a digest without changing the visible text.

### 2.1 Entry diagnostic

Answer these before proceeding to live work. Explain, rather than merely name, each distinction.

| Prompt | Minimum understanding | If unclear, revisit |
|---|---|---|
| Can a process wait even when aggregate CPU busy time is low? | Yes; it can be blocked on I/O or other dependencies, or limited to a subset of processors | Modules 08, 17; component 07 |
| Does low available RAM prove that a particular process is leaking memory? | No; memory accounting, workload demand and attribution matter | Modules 05, 09 |
| Does a matching SHA-256 digest prove that a program now behaves correctly? | No; it supports byte identity against a trusted reference, not functional or service behavior | Modules 10, 12, 14; component 05 |
| Does a stable network RTT rule out remote application delay? | No; RTT and application processing time are different | Module 13; component 06 |
| Can you restore a file over a unique original without owner approval? | No; preserve originals and use a fresh sandbox destination | Modules 00, 14 |
| Does a VM's visible processor count establish its CPU entitlement? | No; quota and host scheduling may restrict it | Module 15 |

If you cannot explain a safety distinction, stop the live portion and correct the gap. Paper analysis may continue. If you cannot calculate a ratio, review component 07 before drawing a conclusion from metrics. Do not change operating system settings to demonstrate understanding.

## 3. Incident investigation fundamentals

### 3.1 What an incident is in this lesson

An incident is a situation in which a system's observed behavior differs materially from its intended or acceptable behavior. A performance incident might involve delayed responses, incorrect results, increased errors, or reduced throughput. Here the term describes a synthetic workstation workload degradation. It does not imply a cybersecurity compromise. Real suspected compromise, data loss or unauthorized access requires escalation under the owner's policy, not this exercise's local-file procedure.

| Term | Meaning | Example |
|---|---|---|
| Expected behavior | What the workload must achieve under stated conditions | At least 90 successful operations/s |
| Symptom | Observed deviation from expectation | Only 64 successful operations/s |
| Impact | Consequence for the intended workload | More failed operations and longer response times |
| Baseline | Reference behavior under comparable conditions | 99 successful operations/s at the same offered load |
| Trigger | Event that may initiate a change | Worker configuration revision B introduced |
| Mechanism | Process by which a change may affect behavior | Additional working sets may increase reclaim and paging |
| Proximate bottleneck | Resource or dependency immediately constraining progress | Possible I/O waiting due to paging |
| Underlying cause | Supported explanation for why the constraint arose | Excessive concurrency relative to effective memory, if confirmed |
| Contributing factor | Condition that helps produce or amplify the incident | Limited memory headroom or unrelated storage traffic |
| Hypothesis | Testable proposed explanation, not yet an established fact | Worker concurrency increased memory pressure |
| Mitigation | Action intended to reduce impact | Return to a previously accepted configuration in the supplied model |
| Remediation | Action addressing a defect or contributing condition | Establish a justified worker limit and test it (proposed only) |
| Rollback | Reversal to a prior approved state | Restore revision A rather than continue revision B |
| Recovery verification | Evidence that required behavior and safety conditions have returned | Compare throughput, error rate, latency and correctness under matched load |
| Escalation | Transfer to an authorized person with the access or expertise required | Ask the owner to investigate suspected real storage failure |

A single incident may have several contributing mechanisms. Avoid forcing every event into one simplistic root cause. A trigger can be verified while its mechanism is still uncertain. A busy resource may be a consequence of another constraint. Restoring acceptable behavior can be urgent even when the underlying cause is not yet known.

### 3.2 Investigation workflow

```text
Expected behavior + authorization + system boundary
                     |
                     v
        Define symptom, impact and time window
                     |
                     v
        Preserve relevant evidence and baseline
                     |
                     v
       Check definitions, units, scope and changes
                     |
                     v
       Form competing hypotheses from system model
                     |
                     v
       Select minimal, safe discriminating observation
                     |
                     v
       Evaluate evidence and residual uncertainty
                     |
          +----------+-----------+
          |                      |
    Safe action possible?   Not authorized / unsafe /
          |                 insufficient evidence
          v                      |
   Plan and authorize            v
   reversible mitigation      Stop / escalate
          |
          v
   Verify integrity + correctness + workload targets
          |
          v
   Document recovery, limitations and follow-up
```

The workflow is iterative, not a requirement to continue investigating despite risk. A stop condition takes precedence at every step. In this lesson no live workload tuning is authorized; the investigation uses supplied data, and the live restoration concerns an inert file only.

### 3.3 Observation versus inference

| Statement | Classification | Why |
|---|---|---|
| The supplied incident disk mean I/O latency is 48 ms | SUP (supplied data) | Explicit value in the case packet |
| The incident-to-baseline disk latency ratio is 16 | CALC (derived arithmetic) | 48 divided by 3 |
| Disk waits may contribute to slower work | Hypothesis / interpretation | Mechanism is plausible but attribution is incomplete |
| The SSD is defective | Unsupported claim | No device-health or service-time evidence establishes a defect |
| The restored synthetic file has the same bytes as the known-good fixture | RUN when actually verified | Result of a specific local check |
| A local file restore proves the workstation incident is resolved | Invalid inference | File integrity and service performance are separate objectives |

Correlation means changes occur together or show statistical association. Causation means one factor actually contributes to producing another effect. Temporal order and recovery after a reversal strengthen a causal hypothesis; they do not automatically establish that no other relevant factor changed. The engineering task is to make a conclusion proportional to its evidence, not to sound certain.

## 4. System context and candidate mechanisms

### 4.1 Conceptual workload architecture

The supplied case describes a synthetic data preparation workload with configurable workers. A worker is a unit of concurrent work; the packet does not specify whether the implementation uses threads or processes. Treat the following as a candidate architecture, not a verified physical topology or implementation description.

```text
          Offered work (100 operations/s in supplied case)
                             |
                             v
                     Work dispatcher
                             |
                   Concurrent worker units
                    /       |          \
              CPU work    RAM working   File / remote
              scheduling  sets          dependencies
                    \       |          /
                      OS / runtime layer
                             |
                Memory management and I/O
                   /                      \
          Storage / swap              Network adapter
                             
      Optional GPU path: activity and device memory observed
      (packet does not establish whether GPU is required)
                             
      Completion records: success, failure and latency
```

The arrows denote logical dependencies and possible resource paths. They do not mean all operations access disk, the network or GPU, or that the operating system is a physical bus. Actual CPU scheduling, memory ownership, I/O paths and GPU use are unknown.

Increasing the number of workers may improve throughput when independent work can progress concurrently. However, worker state, buffers, duplicated data and coordination can increase demand for memory or other resources. If accessible RAM is insufficient for the working set, reclaim and page movement can increase. When required pages must be read back from swap, the affected tasks may wait; competing storage requests may also increase I/O latency. These mechanisms can reduce useful completion rates even when CPU busy time is not near its maximum.

```text
Candidate causal chain (all arrows are hypotheses)

More concurrent workers
          |
          v
Greater effective memory demand
          |
          v
Memory pressure / reclaim / swap-in
          |
          v
Additional I/O or storage contention
          |
          v
Longer worker waits and possible timeouts
          |
          v
Fewer successes and greater completion latency
```

The diagram is deliberately conditional: shared memory can reduce duplication; a higher worker count might instead saturate a CPU core, a lock, a storage device or a remote service. Some page faults are resolved without storage I/O. Disk throughput can rise while latency worsens, especially when extra traffic is not useful application progress. The packet contains no per-worker resource attribution, so you cannot claim that all observed swap-in is due to those workers.

### 4.2 Alternative paths and constraints

| Resource | Possible mechanism | Evidence needed beyond aggregate values |
|---|---|---|
| CPU | Saturated core, restricted quota, scheduling delay, excessive coordination | Per-core or relevant quota and task-level waiting information |
| RAM | Working-set growth, reclaim, swap, memory limit | Per-process or relevant group memory accounting, pressure, swap attribution |
| Storage | Independent device delay, queueing or competing background I/O | Device/service latency, queue depth, per-workload I/O, device status from owner |
| Network | Slow dependency, retransmissions, connection delay | Relevant endpoint/application timings and matched transport evidence |
| GPU | Device compute or transfer constraint, memory capacity, input starvation | Relevant device/engine activity, transfer and workload data |

A resource is not confirmed as a bottleneck simply because it has the highest utilization or largest percentage change. The appropriate measure is whether that resource constrains the workload's required outcome under the stated conditions. A stable low GPU activity level does not by itself prove the GPU is unnecessary; the workload's design is not supplied.

## 5. Evidence, measurement windows and safe diagnostic reasoning

### 5.1 Evidence types

Use the module evidence convention consistently.

| Label | Use |
|---|---|
| OBS | Actual observed system information or measured metric |
| RUN | Actual execution with command, output and result |
| SUP | Supplied diagnostic record; in this case all incident telemetry is synthetic |
| SYN | Authored artificial scenario or fixture |
| SIM | Controlled model or simulation result, clearly delimited |
| CALC | Arithmetic derived from identified inputs |
| EST | Estimate with assumptions |
| EXP | Expected or predicted result, not observed |
| REF | Specification or tool definition |
| REV | Reviewer-confirmed conclusion linked to evidence |

A hypothesis is a claim with a status and supporting evidence IDs, not an additional observation type. A report may contain several types; each must be labeled individually. A calculated ratio from synthetic data does not become an actual measurement. If a tool or observation is unavailable, record `not observed` or `pending`, never zero. Record actual learner results separately from any supplied example or document-author test.

### 5.2 Baseline quality and time alignment

A useful baseline is comparable: same workload definition, input size, offered load, time window, measurement scope and metric calculation. Software revisions, competing jobs, resource quotas, cache state, power state and hardware can change interpretation. A comparison can still be useful when some conditions are unknown, but the uncertainty must be recorded.

Use timestamps with their time zone or UTC offset. `Z` in a timestamp means UTC. Do not mix local time with UTC without conversion. Keep the original log text and normalize times only in a separate timeline. A log entry marks the time a record was emitted, not necessarily the exact physical onset of the underlying condition. The packet supplies clock times and durations but not a calendar date or full clock synchronization evidence; do not invent either. A metric covering a 60-second window cannot establish an instantaneous value at a particular log timestamp.

### 5.3 A discriminating observation

A useful observation is one whose result would meaningfully change your assessment of a hypothesis. Asking for more logs without identifying what you want to learn may waste time and expose private information. First write the prediction, then choose the smallest authorized observation that could support or weaken it.

Example: if the additional workers are responsible for paging, relevant worker or group memory usage and attributable paging should increase around the change, and decline when the prior configuration is restored under comparable conditions. If paging is instead attributable to an unrelated job, that would weaken the worker explanation. Such evidence would be requested from the authorized owner; do not start inspecting other processes indiscriminately.

Per-process resident memory is not always additive: shared pages may be counted in multiple process totals. Memory available is an OS estimate, not the complement of application allocation. Linux pressure measurements, where authorized and available, describe time in which tasks are delayed by resource contention; they are not identical to capacity or utilization. No pressure-stall measurements are supplied in this case. Do not invent them.

## 6. Guided case — supplied Project 2 workstation incident

### 6.1 Problem statement and acceptance targets

**Packet P2 (SUP):** A synthetic workstation runs a provided data preparation tool. The same input size and offered request rate apply in three 60-second windows. Revision B is introduced before the incident window; a controlled simulation restores revision A for the recovery window. These values are supplied teaching data, not actual workstation measurements.

The workload targets for this case are:

| Requirement | Target | Interpretation |
|---|---:|---|
| Successful throughput | At least 90 operations/s | Useful completed work, not merely offered work |
| p95 completed-operation latency | At most 120 ms | Tail latency for the defined completed-operation population |
| Error rate | At most 2% | Failed operations as a fraction of the completed outcomes in this packet |

The targets are specific to this synthetic workload, not universal service-level objectives. In real investigations, error denominator, outcome population and handling of incomplete or timed-out requests must be defined before comparing metrics. p95 is a percentile: roughly 95% of observations in the defined population are at or below it, depending on the percentile method. It is not an arithmetic mean or a bound for every operation. We do not have the raw latency distribution, so cannot recompute p95 or combine these three percentiles into a valid overall percentile.

### 6.2 Original diagnostic telemetry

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

Preserve the original units. GiB and MiB use binary powers of 1024; Mbit/s uses decimal millions of bits per second in this worksheet. Do not compare the disk value directly with the network value without converting units and checking their meanings. The packet explicitly labels CPU busy time as host-level; other metric details such as the exact storage device, network endpoint, GPU engine and monitoring tool are not supplied. Record those details as unknown rather than guessing a vendor or operating system.

### 6.3 Original synthetic log excerpts

```text
10:00:00Z baseline workload_id=demo-01 workers=2 input_count=6000
10:01:00Z config revision B workers=12 input_count=6000
10:01:15Z monitor memory_available_low swap_in_elevated
10:01:30Z worker synthetic_timeout
10:02:00Z authorized simulation restores revision A workers=2
10:02:15Z monitor memory_available_recovered
```

All six entries are SUP. They describe a simulation. They do not identify actual processes, files, people, services or a real failure. No command should be run to reproduce the worker count or the resource pressure.

### 6.4 Construct the timeline before interpreting it

The learner should first transcribe the logs and annotate the measurement windows. Use the following worked timeline only after attempting that step.

| Event ID | Time UTC | Recorded event | Limits of interpretation |
|---|---|---|---|
| E-SL01 | 10:00:00Z | Baseline starts; two workers, 6,000 inputs | Worker implementation not supplied |
| E-SL02 | 10:01:00Z | Revision B, twelve workers, same input count | Change recorded; exact applied state not independently verified |
| E-SL03 | 10:01:15Z | Low available memory and elevated swap-in logged | First supplied warning, not necessarily onset |
| E-SL04 | 10:01:30Z | Synthetic worker timeout logged | No timeout distribution or per-worker cause |
| E-SL05 | 10:02:00Z | Authorized simulation restores revision A, two workers | Modeled restoration, not a live command |
| E-SL06 | 10:02:15Z | Available memory recovered logged | Does not alone establish all workload targets |

```text
UTC       10:00             10:01             10:02             10:03
          |-----------------|-----------------|-----------------|
Window       BASELINE          INCIDENT          RECOVERY
Workers         2                 12                 2
Log                            +15s low RAM       +15s RAM
                               +30s timeout             recovered
```

The end times are inferred from the specified consecutive 60-second windows and shown as a teaching timeline; the original logs do not independently report every window boundary. For clarity, adjacent windows may be treated as start-inclusive and end-exclusive. The order supports a possible relation between configuration change, memory behavior and failure. It does not establish a precise causal chain or rule out other simultaneous changes.

## 7. Worked calculations and resource interpretation

Attempt these calculations from the packet first, with a calculator or paper. Record units and the source values. The following are CALC from SUP, not actual measurements.

### 7.1 Outcome counts and error rates

Purpose: quantify user-facing impact and check that the given outcome counts account for the offered work. For this synthetic packet the rates represent window averages and the success and failure categories exhaust the offered operations.

- `N = r × T`, where `N` is an operation count, `r` is the average rate in operations/s, and `T = 60 s`.
- `error rate (%) = failed count / (successful count + failed count) × 100`.

Baseline: offered = 100 × 60 = 6,000; success = 99 × 60 = 5,940; failure = 1 × 60 = 60. Error rate = 60 / 6,000 × 100 = 1%.

Incident: success = 64 × 60 = 3,840; failure = 36 × 60 = 2,160. Error rate = 2,160 / 6,000 × 100 = 36%.

Recovery: success = 98 × 60 = 5,880; failure = 2 × 60 = 120. Error rate = 120 / 6,000 × 100 = 2%.

| Derived quantity | Baseline | Incident | Recovery |
|---|---:|---:|---:|
| Offered operations | 6,000 | 6,000 | 6,000 |
| Successful operations | 5,940 | 3,840 | 5,880 |
| Failed operations | 60 | 2,160 | 120 |
| Error rate | 1% | 36% | 2% |

The incident produces 2,100 fewer successes than baseline in the same duration. Error rate rises by 35 percentage points (36% − 1%), or a relative 3,500% increase from the baseline; equivalently the rate is 36 times its baseline value. Percentage points are usually clearer here. Do not call the 35-point rise a 35% relative increase.

If actual requests cross window boundaries or remain unfinished, offered and completed counts may differ. A real error-rate definition may use another denominator; you must use the published definition consistently.

### 7.2 Throughput, latency and resource changes

Relative decrease in successful throughput = `(baseline − incident) / baseline × 100`.

Substitute 99 and 64 operations/s: `(99 − 64) / 99 × 100 ≈ 35.35%`. This indicates reduced useful progress despite unchanged offered load. It does not quantify CPU performance directly.

Latency ratio = `incident latency / baseline latency = 420 ms / 95 ms ≈ 4.42`. The incident p95 is about 4.42 times baseline, or about 342.11% higher. The latency difference is 325 ms. Do not subtract percentages of different latency populations; the packet specifies the same definition.

Disk mean I/O latency ratio = `48 ms / 3 ms = 16`. Disk throughput ratio = `90 MiB/s / 40 MiB/s = 2.25`. More bytes transferred with longer I/O waits can be consistent with additional paging or other contention; it does not prove that the drive is defective. A 16× latency ratio does not imply all application operations are 16× slower.

Available RAM decrease = `6.0 − 0.5 = 5.5 GiB`; relative decrease = `5.5 / 6.0 × 100 ≈ 91.67%`. This is the change in reported available memory, not a measurement of memory newly allocated to one process. Swap-in rises from zero to 32 MiB/s. Its relative percentage increase is undefined because the baseline denominator is zero. If 32 MiB/s is the average across the incident window, total swap-in traffic is `32 × 60 = 1,920 MiB = 1.875 GiB`; it need not represent that amount of distinct memory because pages may be read multiple times. Do not subtract it from disk throughput to calculate application I/O without knowing the accounting and device mapping.

GPU memory occupancy = `1 GiB / 8 GiB × 100 = 12.5%` in each window. GPU busy time is separately 4%. They are different quantities, and neither is a measure of achieved floating-point throughput. CPU busy increases by 8 percentage points, not 8% relative. Network RTT increases by 1 ms, while payload throughput falls by 1 Mbit/s. Those modest changes neither establish nor exclude a remote application delay.

### 7.3 Five-resource comparison

| Resource | Baseline → incident → recovery | Evidence-supported interpretation | Not established |
|---|---|---|---|
| CPU | 38% → 46% → 39% | Aggregate CPU busy is moderately higher during incident | No per-core, quota or scheduling-delay proof |
| RAM | 6.0 → 0.5 → 5.8 GiB available; swap-in 0 → 32 → 0 MiB/s | Reduced headroom and paging activity support memory contention hypothesis | No individual worker allocation or leak proved |
| Storage | 3 → 48 → 4 ms; 40 → 90 → 42 MiB/s | Increased I/O latency and traffic coincide with memory symptoms | No independent device defect or complete attribution |
| Network | 18 → 19 → 18 ms RTT; 12 → 11 → 12 Mbit/s | No large RTT change in supplied measurements | Remote processing and relevant endpoint timings unknown |
| GPU | 1/8 GiB throughout; 4% busy throughout | No change in supplied GPU measures | Workload GPU dependence, transfers and other engines unknown |

Keep your component 07 metric dictionary with the report. Do not relabel supplied values as your machine's metrics or add unrelated live samples to this comparison.

## 8. Hypothesis development and evaluation

### 8.1 Start with competing explanations

A strong investigation does not decide on the first explanation that matches one chart. At minimum, compare the three hypotheses below. The fourth and fifth are optional reasoning checks; they are not new required capstone criteria.

| ID | Candidate mechanism | Supporting evidence | Weakening evidence or missing details | Confidence in this packet |
|---|---|---|---|---|
| H1 | Added workers increase memory demand and paging, contributing to I/O waiting | Revision B timing, 5.5 GiB available-RAM drop, 32 MiB/s swap-in, elevated disk latency, recovery after reversal | Worker memory and paging attribution unknown; no controlled repeated trial | Strongest supported, not confirmed |
| H2 | Independent storage subsystem delay constrains the workload | Disk mean latency increases 16× and throughput rises | Paging and rollback timing suggest an alternative; queue/service latency and other I/O unknown | Plausible, less supported |
| H3 | External network dependency becomes slow | Workload latency and timeout symptom could fit dependency delay | RTT changes little; endpoint-specific service timings absent | Plausible, weaker support |
| H4 | CPU single-thread or quota limit | Aggregate busy rises; aggregate averages can hide local saturation | No per-core or quota evidence; memory/I/O symptoms more direct | Unresolved, weaker support |
| H5 | GPU-related constraint or input starvation | GPU busy stays low; input starvation can do this | No change in observed device metrics or evidence GPU is on critical path | Weak, unresolved |

These confidence labels are qualitative instructional judgments. They are not probabilities estimated from data, and none is a verified diagnosis. Do not write that H2 or H3 was ruled out solely because H1 is stronger.

### 8.2 Discriminating checks and their predicted results

All checks below are proposed observations for an authorized owner or additional supplied data, not instructions to access a live production system.

| Hypothesis | Minimal next evidence | What would strengthen it? | What would weaken it? |
|---|---|---|---|
| H1 | Relevant worker/group memory and paging attribution across matched windows, confirmed applied config | Worker working sets and attributable paging rise with B and fall with A | Paging comes from unrelated process or worker demand does not change under controlled comparison |
| H2 | Matched disk queue/service timing and per-workload I/O attribution | Device/service delay persists with normal memory pressure, or independent device evidence supports it | Delay tracks attributable paging and disappears when that traffic ceases, with no independent defect evidence |
| H3 | Relevant endpoint-side application timings and matched transport error/delay records | Remote processing delay or relevant transport problems align with the timeouts | Endpoint and transport timing remain normal for the affected requests |
| H4 | Per-core activity, effective quota and worker scheduling/wait data | Saturated critical core or CPU throttling aligns with delays | Critical workers mostly wait on storage with no relevant CPU constraint |
| H5 | Workload design and relevant GPU engine/transfer/wait records | Critical-path transfer or execution delays coincide with incident | Workload does not use GPU or relevant device path remains healthy |

The evidence must refer to the same workload and scope. In a container, host CPU values may not describe the container quota. In a VM, guest disk timings may include host-side delays. Request only the fields needed; do not dump process command lines, credentials, real paths, or unrelated logs.

### 8.3 Minimal reproduction and counterfactual reasoning

A minimal reproduction is the smallest safe setup that preserves the behavior being investigated. In real engineering it helps separate suspected factors from irrelevant complexity. In this course you must not induce the resource-pressure incident. Instead use the supplied model and change one assumed factor on paper. The actual file exercise later demonstrates a small, reversible integrity failure, not the performance mechanism.

For H1, a useful conceptual comparison would hold input size, offered rate, software version, host/guest scope and other relevant conditions constant while comparing a prior accepted worker setting against the changed setting, with authorization and limits set by the system owner. Collect evidence of both the applied change and the relevant memory/wait behavior. Do not perform this trial on your own machine for this lesson. Reproducing the original unsafe workload is unnecessary.

Counterfactual: if available RAM and swap activity return to baseline but p95 latency remains high, then the original memory hypothesis is insufficient to explain remaining degradation. Inspect storage/service/dependency evidence, recheck workload comparability and do not declare full recovery. If the metrics recover after a rollback but another workload also stops, the recovery comparison is confounded; you cannot isolate the rollback's contribution without additional evidence.

### 8.4 Common diagnostic errors

| Error | Why it is wrong | Better approach |
|---|---|---|
| Treating a log timeout as a root cause | Timeout describes a failed outcome and may result from many delays | Locate the stage at which work waited |
| Equating RAM scarcity with a memory leak | Workload demand, caches, limits and unrelated jobs can also reduce available RAM | Request attribution and time-aligned evidence |
| Calling a slow disk defective | Queueing and extra paging can increase latency even on healthy storage | Separate workload demand from device service behavior |
| Treating a stable RTT as proof the network dependency is healthy | Application processing and request-specific delay may differ | Inspect endpoint timing and relevant request evidence |
| Adding hardware immediately | It may mask the wrong constraint and incur avoidable cost | Test hypotheses and verify compatibility first |
| Making several changes at once | Recovery cannot easily be attributed to a particular action | Use a controlled, documented, reversible intervention when authorized |
| Ignoring missing metric definitions | Comparisons may mix populations, units or scopes | Record unknowns and limit the conclusion |

## 9. Safe mitigation, rollback and recovery verification

### 9.1 Decide on an action, not on a guessed cause

There are two distinct decisions in this case: whether to reduce the current impact and whether the evidence establishes the underlying cause. The supplied model has a previously acceptable revision A. Reverting to it is a reasonable proposed mitigation because it is reversible, addresses the observed configuration change and avoids buying hardware or changing security controls. This is a decision within the supplied scenario only. The real learner is not authorized by the scenario to alter any live worker setting.

| Option | Expected benefit | Trade-off and risk | Decision for this exercise |
|---|---|---|---|
| Restore previously accepted revision A in the model | Return to a configuration associated with acceptable performance | Does not necessarily prove the mechanism or prevent recurrence | Preferred modeled mitigation |
| Collect targeted read-only evidence | Improve attribution and confidence | Takes time and depends on authorized access | Propose specific observations; use supplied evidence now |
| Add RAM or replace storage | Might help if capacity or device service is limiting | Cost, compatibility and incorrect diagnosis risk | No purchase justified by this packet |
| Increase worker count further | Might help a different, non-memory-bound workload | Could worsen resource pressure | Do not attempt |
| Disable swap, security controls or stop unrelated services | May alter resource behavior | Can cause data loss, outages or exposure | Prohibited |

For a real authorized incident, a change plan would identify the owner, approved target and previous state, precise action, dependency and safety checks, risk of changing state, observation interval, success and abort criteria, and how to return to an approved safe state if the action fails. If no safe reversal is available, stop and obtain approval. Do not assume reversing a configuration automatically restores all application state or reverses data writes. In this lesson write this plan conceptually; do not execute it against a real service.

### 9.2 Modeled recovery plan

1. Preserve the supplied baseline, incident logs, metric definitions, configuration revision IDs and existing evidence before interpreting the change.
2. Record that the scenario's authorized simulation returned to revision A at 10:02:00Z, with `workers=2`. Treat this as SUP, not as an executed learner command.
3. Define recovery targets before looking at the recovery values: at least 90 successful operations/s, p95 at most 120 ms, errors at most 2%, under the specified comparable workload.
4. For a real authorized equivalent, verify the intended configuration is actually loaded by the relevant runtime, confirm expected functional output and compare metrics using matched load and windows. Confirm data integrity and unchanged safety controls. If the action does not help, stop additional changes and escalate to the owner; do not automatically reapply a known harmful revision.
5. Compare the supplied recovery measurements to every target. Record remaining uncertainty and the limited observation duration.
6. Propose follow-up verification of sustained behavior and relevant attribution. No fixed sustained period is mandated by the supplied packet; an owner would define an appropriate period based on workload and policy.

### 9.3 Recovery acceptance calculation

| Requirement | Baseline | Incident | Recovery | Recovery comparison |
|---|---:|---:|---:|---|
| Successful throughput ≥90 operations/s | 99 | 64 | 98 | Pass: 8 operations/s above minimum |
| p95 completed-operation latency ≤120 ms | 95 | 420 | 110 | Pass: 10 ms below maximum |
| Error rate ≤2% | 1% | 36% | 2% | Pass: exactly at limit, no margin |

The baseline satisfies all three targets, the incident violates all three, and the supplied recovery window satisfies all three. Equality at an inclusive threshold counts as meeting it. This does not mean recovery exactly equals the baseline: successful throughput is 1 operation/s lower, p95 is 15 ms higher, and error rate is 1 percentage point higher than before. The recovery observation is limited to one supplied 60-second interval; it provides no evidence of sustained production stability or independent functional verification.

The incident error rate decreased by 34 percentage points from incident to recovery, while successful throughput increased by 34 operations/s. The latter is a relative improvement of `34 / 64 × 100 = 53.125%` compared with the incident window. This is not the same as the original 35.35% throughput decline, because the reference denominators differ.

A concise conclusion is: “The supplied recovery window meets all three workload targets after the modeled rollback. H1 is the strongest supported explanation, but the causal mechanism remains unconfirmed. Further matched-window observation and attribution would be needed to justify a definitive diagnosis and sustained recovery claim.”

### 9.4 Recovery has different layers

```text
File content restored       -> byte comparison and trusted digest
          |
          v (not automatic)
Configuration accepted      -> correct parser / runtime state
          |
          v (not automatic)
Functional behavior correct -> expected output and negative checks
          |
          v (not automatic)
Workload targets restored   -> comparable metrics and error outcomes
          |
          v (not automatic)
Sustained safe recovery     -> agreed observation period, integrity,
                               owner approval and no new adverse effects
```

Each layer requires its own evidence. A file hash cannot demonstrate that a runtime consumed the file. A successful command cannot prove that a program's output is correct. A single passing workload window cannot establish future reliability. The next practical exercise verifies only the first layer and a small, supplied content-check program. The performance layer remains SUP.

## 10. Guided practical investigation — restore and verify a synthetic configuration fixture

### 10.1 Purpose, tools and safety gate

Use the file-integrity techniques from component 05 to demonstrate a reversible configuration-content error in a tiny local file. This is not the actual incident reproduction or a service rollback. No application will load this configuration, no worker will be started, and no resource pressure will be created.

**Required:** existing text editor, file manager or shell, a new private authorized directory, and an installed SHA-256 tool. For the optional supplied read-only program use an existing trusted Python 3 interpreter (no packages or installation required). The mandatory hands-on evidence is file copy, mismatch detection, fresh-path restoration, byte comparison and expected content. The optional program adds a functional check of the fixture, not a new stage threshold. If a trusted Python interpreter is unavailable, use the platform byte comparison and verify exact text manually.

Use an ordinary user account. Do not use administrator/root access, network connections, cloud services, new downloads, real configuration files, production logs or credentials. Do not edit any existing user file. If permission is denied, paths are ambiguous, symlinks or other entries are present, or disk space is unexpectedly constrained, stop and select an approved fresh workspace or use the paper route. No real backup or system restore is required. No destructive cleanup commands are provided.

Before running anything:

- Establish authorization and record a lab alias, not your actual device name or full personal path in a shared report.
- Create a new uniquely named directory using your file manager. It must contain no unrelated files, existing destinations or links. Open the terminal inside it and verify the current location. Do not reuse the directory from component 05.
- Identify your operating system, shell and available tools. Use only the matching procedure. Commands below are single steps, not an unattended script. Stop on a failed check rather than blindly continuing.
- Predict the initial copy match, modified copy mismatch, fresh restore match, and preserved original. Write these as EXP.

| Platform | Location and tool availability |
|---|---|
| Linux | `pwd`; `ls -la`; `command -v sha256sum`; `command -v cmp`; optional `command -v python3` |
| macOS | `pwd`; `ls -la`; `command -v shasum`; `command -v cmp`; optional `command -v python3` |
| Windows PowerShell | `Get-Location`; `Get-ChildItem -Force`; `Get-Command Get-FileHash`; `Get-Command Format-Hex`; optional `Get-Command python` |

Confirm the directory contains no unexpected entries (Unix listings include `.` and `..`). Tool lookup alone does not establish that Python resolves to the intended installation; use the trusted interpreter selected previously in Module 18. If your verified interpreter has a different executable name, substitute that name only. Do not change PATH or install tools to force this activity.

### 10.2 Create the known-good fixture

Inside the fresh folder create `workers-known-good.txt` with this single line:

```text
workers=2
```

Use plain ASCII or UTF-8 without a byte-order mark (BOM). Prefer no trailing newline for the simplest case, or allow one LF or CRLF line ending and record the convention. On Linux/macOS the following command creates exactly nine bytes, with no trailing newline. Execute only after checking that the named file is absent, including links, in the private directory. If you are uncertain, use a text editor's new-file operation instead.

```sh
printf '%s' 'workers=2' > workers-known-good.txt
```

On Windows use the editor's plain-text save operation (UTF-8 without BOM or ASCII) to avoid PowerShell version-specific output encoding defaults. Do not use a word processor. The fixture should contain one line only. Inspect the actual bytes and size before using it as the reference.

| Convention | Known-good size | Changed fixture size for `workers=12` |
|---|---:|---:|
| No trailing newline | 9 bytes | 10 bytes |
| One LF (`0A`) | 10 bytes | 11 bytes |
| One CRLF (`0D 0A`) | 11 bytes | 12 bytes |

Reasoning: the ASCII prefix `workers=` has eight bytes; the digit `2` contributes one, and `12` contributes two. Line endings add one or two bytes. Other encodings or extra whitespace change the digest. Never change a known-good reference merely to force agreement with an illustrative hash.

### 10.3 Compute the baseline digest and make a working copy

Record the baseline SHA-256 before changing anything. Use one algorithm consistently. The digest consists of 256 bits, represented by 64 hexadecimal digits. Compare the digest value, not the entire tool output (file names may differ). Letter case in hexadecimal does not change its value.

**Linux:**

```sh
wc -c workers-known-good.txt
sha256sum workers-known-good.txt
```

**macOS:**

```sh
wc -c workers-known-good.txt
shasum -a 256 workers-known-good.txt
```

**Windows PowerShell:**

```powershell
(Get-Item -LiteralPath ./workers-known-good.txt).Length
Get-FileHash -Algorithm SHA256 -LiteralPath ./workers-known-good.txt
Format-Hex -LiteralPath ./workers-known-good.txt
```

Record the observed digest as your local reference. Check that `workers-working.txt` does not already exist, including as a link, by inspecting your private directory. Never continue if it exists. Create a separate copy:

Linux/macOS:

```sh
cp workers-known-good.txt workers-working.txt
```

Windows PowerShell:

```powershell
Copy-Item -LiteralPath ./workers-known-good.txt -Destination ./workers-working.txt -ErrorAction Stop
```

These copy commands can overwrite an existing destination in some circumstances. The fresh, private directory and absence check are prerequisites; do not run them in a shared or concurrently modified directory. Verify that both paths are regular files and no unexpected links or files have appeared. Compute the digest of each using the same platform command as before, changing only the filename. Confirm both match the baseline. If not, stop and investigate before modifying any file.

### 10.4 Create the controlled mismatch

Open only `workers-working.txt` in the editor, check the filename, and replace the content with the following:

```text
workers=12
```

Preserve the chosen line-ending convention if possible. Save only the working copy. Do not edit the known-good file. The value 12 is text; no program loads it and no workers are launched.

Compute SHA-256 for both files and inspect the working copy. Expected: the known-good digest remains identical to the baseline, the working digest differs, and the working text is `workers=12`. A different digest demonstrates different bytes, not a real performance incident. If the known-good digest changed, stop: the source integrity requirement failed. Do not use it as a trusted recovery source until the reference is independently re-established in a new fixture.

### 10.5 Restore to a fresh path

Confirm that `workers-restored.txt` does not exist in the private directory, including as a link. Copy the unmodified known-good reference to that new path. Preserve the changed working copy for evidence.

Linux/macOS:

```sh
cp workers-known-good.txt workers-restored.txt
```

Windows PowerShell:

```powershell
Copy-Item -LiteralPath ./workers-known-good.txt -Destination ./workers-restored.txt -ErrorAction Stop
```

Hash all three files using the matching command. On Linux:

```sh
sha256sum workers-known-good.txt workers-working.txt workers-restored.txt
```

On macOS:

```sh
shasum -a 256 workers-known-good.txt workers-working.txt workers-restored.txt
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ./workers-known-good.txt,./workers-working.txt,./workers-restored.txt
```

Verify the actual bytes, not just digest equality. On Linux/macOS use `cmp` for each pair, capturing the status immediately after the command. Use Bash or a compatible POSIX shell for the examples.

```sh
cmp workers-known-good.txt workers-restored.txt
echo $?
cmp workers-known-good.txt workers-working.txt
echo $?
```

Expected: first comparison status 0 (equal); second status 1 (different). A status greater than 1 indicates a comparison error rather than proof of differing bytes. A successful silent comparison is still an actual result; record the status. Read the restored text with `cat workers-restored.txt`. A file with no trailing newline may display adjacent to the shell prompt; this does not change its bytes.

On Windows PowerShell inspect the tiny files byte-for-byte using `Format-Hex`:

```powershell
Format-Hex -LiteralPath ./workers-known-good.txt
Format-Hex -LiteralPath ./workers-restored.txt
Format-Hex -LiteralPath ./workers-working.txt
Get-Content -LiteralPath ./workers-restored.txt
```

Compare the byte columns and file lengths, not headings or path strings. This manual comparison is adequate for these tiny fixtures. Alternatively use the supplied program in the next section to compare bytes directly. The display of text by `Get-Content` alone does not prove identical line endings. Record the actual outcome, and do not mistake PowerShell's `$?` Boolean success flag for a native process's numeric exit code.

The local acceptance condition is: original digest unchanged, working copy differs, restored copy equals original in digest and bytes, restored content matches the expected fixture, and the working copy remains preserved. These checks verify only the files created for this lesson, not an actual production configuration or backup strategy. The local known-good copy is a teaching reference, not an independent disaster-recovery backup.

### 10.6 Optional supplied read-only verification program

If a trusted Python 3 interpreter is already available, use the following program as a tiny functional check. You are expected to understand the input, expected output and result, not to write independent Python code at this stage. It reads two files, checks their bytes against each other and a small expected-content set, and returns a status. It does not write files, launch workers, contact the network or change any settings.

Save it as `verify_fixture.py` in the same private directory, only if that name is absent. The three permitted reference byte sequences represent the three newline conventions above. The program requires the candidate to match the actual reference bytes exactly; merely being a permitted alternative newline convention does not pass if it differs from the reference.

```python
from pathlib import Path
import sys

if len(sys.argv) != 2:
    print("FAIL: provide one candidate filename", file=sys.stderr)
    sys.exit(2)

candidate_name = sys.argv[1]
if candidate_name not in ("workers-restored.txt", "workers-working.txt"):
    print("FAIL: unexpected fixture filename", file=sys.stderr)
    sys.exit(2)

try:
    reference = Path("workers-known-good.txt").read_bytes()
    candidate = Path(candidate_name).read_bytes()
except OSError:
    print("FAIL: fixture could not be read", file=sys.stderr)
    sys.exit(2)

allowed_reference = (b"workers=2", b"workers=2\n", b"workers=2\r\n")
if reference not in allowed_reference:
    print("FAIL: unexpected known-good content", file=sys.stderr)
    sys.exit(2)

if candidate != reference:
    print("FAIL: candidate differs from known-good bytes", file=sys.stderr)
    sys.exit(3)

print("OK: expected fixture bytes restored")
sys.exit(0)
```

The script is limited to the two named candidate files in the verified workspace. It is not a hardened file validator or sandbox for hostile data. Its checks do not replace your independent recorded baseline digest, and it assumes the known-good file is preserved. Do not run it in a directory containing symlinks, unexpected files or private data. Use the selected interpreter; do not install Python solely for this optional check.

Linux/macOS (assuming the verified name is `python3`):

```sh
python3 verify_fixture.py workers-restored.txt
echo $?
python3 verify_fixture.py workers-working.txt
echo $?
```

Windows PowerShell (assuming the verified name is `python`):

```powershell
python verify_fixture.py workers-restored.txt
$LASTEXITCODE
python verify_fixture.py workers-working.txt
$LASTEXITCODE
```

| Test | Expected stdout | Expected stderr | Expected numeric status |
|---|---|---|---:|
| Restored fixture | `OK: expected fixture bytes restored` | Empty | 0 |
| Changed working fixture | Empty | `FAIL: candidate differs from known-good bytes` | 3 |

Status 2 is a separate usage, reference-content or read-error condition defined by this program. Status 3 means the supplied content check rejected the candidate, not that the actual workstation failed. Do not invent outputs if the interpreter or files are missing. The positive and negative controls establish that the small verifier accepts the expected reference bytes and rejects the changed bytes; they do not establish the correctness of an arbitrary configuration parser or service.

### 10.7 Evidence, failure handling and completion

| Step | Expected relationship (EXP) | Actual result and evidence ID (learner RUN) |
|---|---|---|
| Baseline reference | Valid expected text; baseline digest recorded | ___ |
| Copy before edit | Working digest matches baseline | ___ |
| Changed copy | Working digest differs; known-good unchanged | ___ |
| Fresh restore | Restored digest equals baseline | ___ |
| Byte comparison | Restored equals known-good; working differs | ___ |
| Expected content | Restored text is `workers=2` | ___ |
| Optional positive/negative program checks | Expected messages and statuses 0/3 | ___ or not executed |
| Preservation | Original and changed copy remain intact | ___ |

If a hash mismatch persists, check the filename, algorithm, encoding and line-ending convention. If the copy command fails, do not retry over an existing file; preserve the failure evidence and choose a new approved directory if needed. If a reference or working file unexpectedly changes, stop. If you have touched an actual configuration, do not try to conceal or fix the mistake using further unapproved changes; escalate to its owner. A missing tool is not a failed hash comparison. Record the missing tool, choose a permitted alternative, or leave the live evidence pending.

No background process or server was required for this activity. Confirm none was started. Keep only the necessary synthetic files and private evidence under the approved workspace policy. If later cleaning up, use the file manager to remove only positively identified disposable fixture files after preserving necessary evidence; do not delete unrelated files or use recursive destructive commands. Do not upload unredacted terminal paths or diagnostic data.

**Alternative route:** If no authorized terminal, file-writing permission, or SHA-256 tool is available, complete the timeline, calculations, hypothesis and recovery-plan worksheet on paper. You may explain the expected relationships in the table, labeled EXP. Conceptual recovery reasoning can be assessed, but actual hashing, restoration and functional verification remain unverified. Do not claim that a paper route satisfies a mandatory live restoration gate in the project or practical assessment.

## 11. Technical reporting and evidence portfolio

### 11.1 Report structure

A report should be understandable to an engineer who did not participate. Avoid a chronological dump of screenshots; build an evidence-supported explanation that permits review. Keep the report separate from raw private evidence.

| Section | What to document |
|---|---|
| Summary and status | Symptom, impact, current recovery status, whether cause is confirmed |
| System context and authorization | Workload, scope, environment, authorized activities and exclusions |
| Baseline and acceptance requirements | Definition, units, windows, expected behavior and targets |
| Factual timeline | Time zone, event IDs, records and inferred window boundaries labeled separately |
| Resource analysis | Five-resource table, metric definitions, calculations and unknowns |
| Hypotheses | At least three competing mechanisms, evidence, confidence and discriminating checks |
| Mitigation and rollback | Proposed action, authority, rationale, preserved state, stop criteria and recovery targets |
| Verification | Supplied recovery comparison; separate actual local-file evidence and optional program checks |
| Remaining uncertainties | Missing observations, confounders, limitations and alternative explanations |
| Follow-up and escalation | Next observation, responsible role, condition for action and status |
| Evidence register | Artifact IDs, classification, source, scope, timestamp, method and redaction |

### 11.2 Evidence register template

| ID | Type | Time/window and scope | Source or procedure | Result and unit | Linked claim | Limitation/redaction |
|---|---|---|---|---|---|---|
| E-S01 | SUP | P2 incident, 60 s | Supplied telemetry | 0.5 GiB available RAM | Reduced headroom | Not live telemetry |
| E-S02 | SUP | P2 incident, 60 s | Supplied telemetry | 32 MiB/s swap-in | Paging activity | Attribution unknown |
| E-C01 | CALC | P2 matched windows | 48 / 3 | 16× disk latency ratio | Storage delay increased | No device failure proved |
| E-R___ | RUN | Actual local sandbox, time and OS | Actual command, tool/version | Actual digest/byte comparison | Local restore verification | Pending until executed |

These first three entries are worked illustrations, not learner observations. Use the actual output and timestamp for each RUN entry. Keep raw and redacted copies distinct; if redaction changes a file's bytes, the redacted copy has its own digest and must not be represented as the untouched original. Do not publish private paths, usernames, hostnames, serial numbers, IPs, credentials, keys or sensitive logs. Report tool/version and scope without exposing unnecessary identifiers.

### 11.3 Worked concise report (supplied-data portion only)

**Title:** P2 — Synthetic data preparation slowdown following revision B.

**Status:** The modeled recovery window meets the three stated targets. The leading hypothesis is supported but not confirmed. Actual local restoration evidence is not part of this worked report and must be supplied by the learner.

**Context:** Three matched 60-second windows with an offered rate of 100 operations/s and 6,000 inputs per window. Revision B changes worker count from 2 to 12; the authorized simulation later restores revision A. No production system is involved. All incident logs and measurements are SUP.

**Impact:** Successful throughput falls from 99 to 64 operations/s (35.35% decrease), error rate rises from 1% to 36%, and p95 increases from 95 to 420 ms (4.42×). The incident violates all three synthetic targets.

**Evidence and reasoning:** Available RAM falls to 0.5 GiB, swap-in becomes 32 MiB/s, and disk mean I/O latency increases from 3 to 48 ms. These changes coincide with revision B and reverse toward baseline after modeled rollback. Increased concurrency causing memory pressure and additional storage wait is the strongest candidate explanation. Independent disk delay and remote dependency delay remain plausible alternatives. Aggregate CPU and GPU metrics do not establish the bottleneck. No per-worker memory, paging attribution or dependency-side timing is supplied.

**Mitigation and verification:** The scenario restores A (two workers) at 10:02:00Z. Recovery throughput 98/s, p95 110 ms and errors 2% meet the targets. Error rate is exactly at the maximum, and no sustained recovery evidence is supplied. Actual system behavior is not demonstrated. In the separate local exercise, report actual baseline digest, mismatch, restoration and byte comparison only after execution.

**Next actions:** Request authorized matched-window evidence of applied configuration, relevant memory and paging attribution, storage service/queue timing and dependency-side request timing. Establish an owner-approved sustained verification period and confirm functional correctness before any real recovery claim. Escalate if evidence cannot be collected safely or symptoms persist. No hardware purchase or unsafe configuration modification is justified by this packet.

### 11.4 Technical communication and review questions

Ask a reviewer to select one claim and trace it back to evidence. Can they independently reproduce the arithmetic? Can they distinguish the supplied log from a live result? Does the conclusion say what has not been established? Are all three target comparisons explicit? If the report contains a local file test, can the reviewer see both matching and mismatching evidence and the original reference? If a reviewer is unavailable, label your review provisional self-review rather than independent approval.

## 12. Independent problem-solving — attempt before the answer guide

These are formative learning exercises, not the final knowledge or practical assessment. They use supplied cases and fresh reasoning. Preserve your first attempt. A fresh variant must be used for independent mastery verification if you have already read the answers.

### Exercise A — new incident and recovery target comparison

**SYN case A:** A different training tool offers 80 operations/s over each 50-second window. Its targets are at least 76 successful operations/s, p95 at most 150 ms and error rate at most 5%. No hardware vendor is specified.

| Metric | Baseline | Incident | Recovery |
|---|---:|---:|---:|
| Successful operations/s | 79 | 60 | 77 |
| Failed operations/s | 1 | 20 | 3 |
| p95 latency (ms) | 110 | 360 | 160 |
| Available RAM (GiB) | 5.0 | 0.8 | 4.8 |
| Swap-in (MiB/s) | 0 | 18 | 0 |
| Mean disk latency (ms) | 5 | 25 | 6 |
| Network RTT (ms) | 20 | 21 | 20 |
| CPU busy (%) | 45 | 52 | 46 |
| GPU busy (%) | 3 | 3 | 3 |

Calculate all success and failure counts and error rates, throughput decline, incident p95 ratio, incident disk latency ratio, and recovery acceptance. Explain why apparent RAM recovery is insufficient for declaring full workload recovery. Form three hypotheses and one discriminating observation per hypothesis.

### Exercise B — causation under a confounded rollback

A supplied incident shows low available RAM, high swap-in and high disk latency after a worker-count increase. At the time of rollback, a separate background workload also stops. All measured resource indicators and workload targets recover. Draw two plausible causal paths. Explain what is supported, what remains unknown, and why the success of the rollback alone cannot identify the cause. Specify a safe observation plan without restarting the background workload or increasing worker count on your own machine.

### Exercise C — independent integrity restoration

In a different, newly authorized private directory, create `batch-known-good.txt` containing the single synthetic line `batch=4`. Choose and record its line-ending convention. Create a working copy named `batch-working.txt`, verify the copy, change only the working copy to `batch=8`, and restore from known-good into the absent destination `batch-restored.txt`. Predict and then verify the byte/digest relationships and expected restored content. Use the appropriate platform commands from earlier lessons, adapting only filenames. Do not edit or reuse the previous fixtures. The optional supplied program in Section 10 is specific to `workers` filenames and must not be used unchanged for this exercise. No independent code writing is required. If execution is unavailable, mark the live requirements pending.

### Exercise D — status zero and wrong output

**SYN case D:** An authorized test program is expected to print `OK` and exit 0. After a synthetic rollback, it prints `BAD` and exits 0. Its configuration digest matches the reference. The workload report also shows all performance targets passing. What has been verified? Which requirement fails? What next observation is appropriate? Should recovery be declared complete?

### Exercise E — insufficient evidence and escalation

A learner on a managed shared workstation notices repeated slow operations. There are no relevant logs available under their ordinary account. They propose to stop other users' processes, disable security software, and use an unapproved disk test to reproduce the slowdown. Identify at least three problems with the proposed plan, specify a safe next action, and state what can and cannot be concluded about cause. Write a short owner-facing escalation note containing only appropriate minimized information.

## 13. Practice answer guide — review after attempting

### A. New case

Each window offers `80 × 50 = 4,000` operations. Baseline successes = 3,950 and failures = 50; error rate = 1.25%. Incident successes = 3,000 and failures = 1,000; error rate = 25%. Recovery successes = 3,850 and failures = 150; error rate = 3.75%.

Throughput decline = `(79 − 60) / 79 × 100 ≈ 24.05%`. Incident p95 ratio = `360 / 110 ≈ 3.27`; disk latency ratio = `25 / 5 = 5`. Recovery successful throughput 77/s meets ≥76/s; errors 3.75% meet ≤5%; p95 160 ms exceeds the 150 ms limit by 10 ms. Full workload recovery is not demonstrated. Reduced available RAM and swap-in during the incident support memory-pressure reasoning; disk delay may be independently contributing, and remote processing delay is unresolved even with nearly stable RTT. Request memory attribution, relevant disk service/queue metrics and endpoint timing, respectively. No real underlying cause is proved.

### B. Confounding

One candidate path is more workers → memory demand → paging → I/O waits. A second is unrelated job → memory or storage demand → similar waits. Both may contribute. Recovery after two simultaneous changes supports that the combined conditions matter but cannot separate individual contributions. Ask the owner for workload-attributed memory and I/O data and verified change history across matched windows; use supplied variants or an approved controlled model. Do not recreate a harmful load.

### C. Integrity restoration

The initial working copy must match the original digest and bytes. After the edit, the working copy should differ. The fresh restored file must match the original baseline digest and bytes and show `batch=4`. The two source files must remain intact. Actual digests and command outputs depend on the learner's encoding and newline convention and must not be copied from this guide. A missing execution result cannot be scored as a live success.

### D. Functional correctness

The matching digest supports file content identity against the known-good reference; the program's status establishes its reported execution outcome, and the metrics meet the defined performance targets. The actual output differs from the expected output, so functional verification fails. Check the actual program input, selected executable, loaded configuration and expected behavior in an authorized minimal fixture; preserve evidence. Do not declare complete recovery on performance and exit status alone.

### E. Escalation

Stopping unrelated processes is unauthorized and can disrupt other work; disabling protections introduces security risk; unapproved disk tests may create resource contention, cause service disruption or violate policy. Stop live investigation beyond your permissions. Record the authorized symptom, approximate time/window and affected workload with no private details, state that relevant diagnostic evidence is unavailable, and request the owner to investigate. Example: “The approved training task repeatedly exceeds its expected completion time. Relevant resource and application records are not accessible under my account. No system settings have been changed. Please review the affected workload's authorized logs and resource scope. Cause is unconfirmed.”

## 14. Mastery verification and targeted remediation

The following checks are formative criteria for this lesson, not additional official score thresholds. The roadmap's capstone acceptance rubric and final assessments remain separate.

| Criterion | Demonstration required | Remediation if incomplete |
|---|---|---|
| Context and safety | Define scope, permission, workload, stop rules and exclusions | Revisit 00, 14 and component 01; rewrite charter |
| Timeline and baseline | Distinguish original timestamps from inferred windows; align definitions | Revisit Module 17 and Section 5; reconstruct a fresh timeline |
| Quantitative reasoning | Correct counts, percentages, latency ratios and units with stated denominators | Revisit Module 02 and component 07; calculate a new case |
| Five-resource analysis | Interpret CPU, RAM, storage, network and GPU without overclaiming | Revisit relevant upstream concepts; prepare fresh table |
| Hypotheses | Compare at least three plausible mechanisms with supporting and weakening evidence | Revisit Section 8; state a prediction and falsifying observation for each |
| Causal reasoning | Explain trigger versus underlying cause and confounded rollback | Reattempt Exercise B with a new scenario |
| Mitigation and escalation | Propose reversible authorized action, safety checks and explicit stop criteria | Revisit Modules 14, 17; write a safer conceptual plan |
| Recovery verification | Compare all thresholds, verify expected behavior and state sustained-evidence limit | Reattempt a case where one target remains unmet |
| Actual file recovery | Actual mismatch, fresh-path restore, matching bytes/digest, expected text and source preservation | Revisit component 05; repeat using a fresh fixture |
| Evidence integrity | Separate SUP, CALC, EXP and RUN; disclose missing evidence and review status | Repair evidence register and independently repeat any invalid live check |
| Technical communication | Complete a concise report and defend one supported and one unresolved claim | Rewrite report, trace claims to evidence, obtain review where possible |

Mark each criterion demonstrated, incomplete or pending, with evidence IDs and the reason. If an optional verifier is unavailable, record the limitation; actual file verification is still mandatory for the corresponding live skill. If live hashing/restoration cannot be performed safely, leave that capability pending. A written answer does not substitute for actual execution. Safety breaches and fabricated evidence block acceptance; correct the issue and use fresh evidence before further live tasks.

### 14.1 Closed-notes oral check

Explain why memory pressure and disk latency may be related but not prove disk failure, why a stable RTT cannot rule out remote service delay, why a rollback can meet targets without identifying the underlying cause, and why matching bytes cannot establish program correctness. Then answer: if memory and swap recover but latency remains high, which checks would you request and why? Your answer must not invent measurements or prescribe unsafe actions.

### 14.2 Independent completion checklist

- [ ] I recorded the scope and authorization and identified stop conditions.
- [ ] I created a factual timeline and compared the three supplied windows without mixing unrelated observations.
- [ ] I calculated the required workload and resource metrics with correct units.
- [ ] I evaluated at least three hypotheses and identified missing, discriminating evidence.
- [ ] I proposed a safe, reversible modeled mitigation and checked every recovery target.
- [ ] I performed the actual synthetic file mismatch and fresh-path restoration and recorded byte/hash evidence (leave unchecked and mark pending if blocked).
- [ ] I preserved the original and changed copy, verified expected restored content, and documented cleanup status.
- [ ] I distinguished modeled performance recovery from actual local-file recovery.
- [ ] I prepared a redacted report and evidence register with limitations and escalation guidance.
- [ ] I attempted a fresh independent case and corrected identified knowledge gaps.

A checklist item that is pending is not a demonstrated skill. Do not check an actual-execution item as completed merely because you wrote the predicted result; the alternative route must remain labeled. Use the review table to guide remediation before repeating the relevant task with different inputs. Retain the initial attempt and the corrected attempt. No Stage 0 project, final assessment or Stage 1 entry decision is established by completing this lesson.

## 15. Connection to remaining capstone activities

The report template, timeline, hypothesis matrix and verified local restoration support the later `Projects/02-workstation-incident-simulation-and-recovery.md`. The project will require an independent investigation and separately assessed deliverables; the worked answers here do not constitute project acceptance. Component `09-reproducible-python-workspace-verification.md` will deepen interpreter identity, isolated environments and reproducibility. Component 10 will consolidate the evidence portfolio; the final knowledge and practical assessments and readiness/remediation framework follow later in the roadmap's sequence.

In software engineering, data engineering, DevOps, MLOps and AI infrastructure, the same foundational reasoning helps distinguish slow preprocessing, I/O constraints, configuration regressions, dependency faults and actual capacity limits. Later studies will introduce production telemetry, service-level engineering, automated testing, safe deployment and incident management at appropriate depth. This component does not require advanced profiling, real production operations, distributed model training or paid infrastructure. The immediate subsequent stage remains `02-Linux_Fundamentals/`; Python programming follows later in the curriculum. The essential skill here is to make defensible, safe technical decisions from evidence, and to say explicitly when the evidence is insufficient.
