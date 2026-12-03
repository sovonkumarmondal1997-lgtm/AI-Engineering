# 17 — System Performance Measurement and Troubleshooting

## 1. Module overview

| Curriculum level | Original name |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C06-System Performance Engineering and Integrated Assessment/` |
| Module | `17-System-Performance-Measurement-and-Troubleshooting/` |
| Current file | `README.md` |
| Learning level | Foundational, progressing to integrated beginner-level engineering investigation |
| Core study effort | 31–45 active hours, excluding remediation |
| Required expenditure | None |
| Core learning environment | Paper, calculator or existing private plain-text workspace; supplied synthetic evidence |

### 1.1 Why this module matters

Imagine that a document-processing application becomes slow. Is its processor too weak? Is the application waiting for storage? Is memory pressure causing repeated paging? Is it waiting for a remote service? Is its GPU waiting for input?

All of these are possible. The fact that an application is slow does not tell you which explanation is correct. Purchasing more hardware before identifying the actual constraint may increase cost without improving the application.

**System performance engineering** is the practice of understanding how a system completes useful work, measuring that work and the resources involved, locating constraints, and evaluating improvements under stated conditions.

**Troubleshooting** is a structured investigation of unexpected behavior. It combines system knowledge, observations, competing explanations and safe checks to determine what is supported by the evidence.

This module integrates the computer architecture, operating system, networking and accelerator foundations introduced earlier. You will learn to reason from measurements, not simply memorize monitoring commands or dashboard indicators.

The core route does not require programming, advanced mathematics, a GPU, additional software or a cloud account.

### 1.2 Learning objectives

By the end of this module, you should be able to:

- Define latency, throughput, capacity, utilization, queueing, saturation and error rate, and distinguish useful completed work from failed attempts.
- Convert time, frequency, data-size and data-rate units without mixing incompatible quantities.
- Interpret CPU time, system load, core counts and effective processing capacity.
- Distinguish memory capacity, availability, caching, pressure, paging and bandwidth.
- Interpret storage capacity, IOPS, I/O latency, throughput and queueing.
- Interpret network rates and GPU activity with attention to metric scope and meaning.
- Distinguish floating-point operation counts, arithmetic rates, theoretical peak and achieved performance.
- Apply simple Roofline and Amdahl calculations with explicit assumptions and limitations.
- Design a small, matched benchmark comparison, account for warmup and variation, and retain raw evidence.
- Investigate supplied incidents by constructing a timeline, proposing alternative hypotheses, identifying missing evidence and designing safe minimal reproductions.
- Verify supplied recovery evidence against predefined conditions, communicate uncertainty and escalate when appropriate.
- Produce an independently reasoned, privacy-safe evidence dossier for the integrated capstone.

These are learning objectives, not claims that reading this README demonstrates mastery.

## 2. How a system produces performance

A workload is the work a system is asked to perform, such as reading documents, processing records, responding to requests or generating model outputs. Its size, input characteristics, arrival pattern and correctness requirements matter when comparing results.

A simplified system map:

```text
                          User / client
                               |
                         Requests / input
                               v
                    +----------------------+
                    | Application and queue|
                    +----------------------+
                       |    |     |     |
                       |    |     |     +----> Remote service
                       |    |     |                ^
                       |    |     +----> Network --+
                       |    +----------> Storage / filesystem
                       +---------------> CPU <--> Cache <--> RAM
                                          |
                                          +--> Device transfer
                                                    |
                                                    v
                                             GPU <--> GPU memory

                 Responses / completed work / errors
```

This is a conceptual dependency map, not a literal hardware wiring diagram. Several stages may run concurrently; a remote service can itself contain the same resource types. Not every workload uses a GPU or network.

The application depends on hardware, operating system scheduling and resource management, runtime behavior, and sometimes external systems. A delay in one part may leave another part underused.

### 2.1 Initial metric vocabulary

| Quantity | Question it answers | Example unit |
|---|---|---|
| Latency | How long did an operation take from its specified start to finish? | ms, s |
| Throughput | How much work completed per unit of time? | requests/s, records/s |
| Goodput (successful throughput in this module) | How much successful useful work completed per unit of time? | successful requests/s |
| Capacity | How much resource is available, or how much work can be supported under stated constraints? | GiB, sustainable requests/s |
| Utilization | What fraction of a defined resource or its available time was consumed? | % |
| Saturation | Is there demand waiting because a resource cannot serve it immediately? | waiting tasks, queue length, stall time |
| Error fraction | What fraction of the specified population failed? | % |

Always identify what is being measured, at which boundary, during which interval, and with what units. A resource's busy percentage is not a direct measurement of the application's correctness or speed.

### 2.2 A worked introductory example

All values in this example are **SUPPLIED-SYNTHETIC**, not observations of a real machine.

A fictional service completes 100 requests during a five-second window. Ten completions are failures. One resource is busy for three of those five seconds. Consider one request that waits 20 ms and then receives 60 ms of service, with no overlapping or additional stages.

**Step 1 — Count useful work.**

- Successful completions = total completions − failed completions = 100 − 10 = 90.
- Completion rate = total completions / elapsed time = 100 / 5 s = 20 requests/s.
- Successful throughput = successful completions / elapsed time = 90 / 5 s = 18 successful requests/s.
- Completion-based error fraction = failed completions / total completions × 100 = 10 / 100 × 100 = 10%.

Here, the fictional exercise treats a nonfailed completion as successful. In a real investigation, output correctness needs separate evidence. The error fraction is relative to completions, not all arrivals.

**Step 2 — Calculate utilization for the specified resource.**

For one resource with a five-second available-time denominator:

`Utilization = busy time / available resource-time × 100`

`= 3 s / 5 s × 100 = 60%`

This is not an aggregate multicore CPU percentage and says nothing by itself about other resources.

**Step 3 — Calculate the example request's latency.**

```text
Elapsed time (ms)
0                  20                                        80
|------ waiting ----|--------------- service -----------------|
Arrival             Service starts                            Finish
```

`Latency = waiting time + service time = 20 ms + 60 ms = 80 ms`

This additive formula applies to this simple sequential example. It does not automatically apply to overlapping stages.

**Engineering interpretation:** the service completes 18 nonfailed requests per second, and the selected resource is busy 60% of the observation window. We do not know whether that resource limits throughput, whether arrivals accumulated in a queue, or whether the outputs were semantically correct. Additional evidence is necessary.

### 2.3 Resource interpretation preview

| Resource | Useful questions | Mistake to avoid |
|---|---|---|
| CPU | Is work executing or waiting? Is one logical processor busy? Is actual CPU time restricted? | Assuming a low aggregate percentage rules out a CPU constraint. |
| Memory | Is there usable headroom? Are tasks stalled or pages being moved? Is data movement slow? | Treating cached RAM or historical swap occupancy alone as proof of a problem. |
| Storage | Is there space to store data? Are device operations slow or queued? | Treating filesystem fullness and I/O performance as the same measurement. |
| Network | How long do exchanges take? How much useful data arrives? Are errors or retransmissions relevant? | Assuming a low local interface rate excludes remote delay. |
| GPU | Is the appropriate engine active? Is device memory occupied? Is the application producing useful output? | Treating GPU activity, memory occupancy and achieved arithmetic performance as interchangeable. |

A bottleneck is a constraint on the useful performance of a particular workload under specified conditions. More than one constraint can exist, and the constraint may move after an improvement.

### 2.4 From observation to justified decision

```text
Define expected behavior and actual symptom
                    |
             Confirm safe scope
                    |
         Compare relevant baseline evidence
                    |
         Form competing explanations
                    |
         Predict evidence for and against each
                    |
        Choose a safe discriminating check
                    |
         Interpret result and uncertainty
                    |
      Report / escalate / propose authorized action
                    |
       Verify recovery against agreed conditions
```

This sequence is iterative. If evidence is insufficient, record uncertainty rather than inventing a cause. If actual safety, data integrity or authorization is at risk, stop before continuing the diagnostic sequence.

## 3. Prerequisite knowledge and curriculum continuity

The following prerequisite map identifies the intended conceptual contributions of earlier modules. If a topic has not been mastered, revisit the relevant material rather than repeating every previous module. The category grouping in the directory tree is not by itself a study order.

| Earlier module | Knowledge used here |
|---|---|
| `00-Stage-0-Overview` | Private workspace, learning sequence, safe laboratory boundaries |
| `01-Computer-Systems-and-Digital-Literacy` | Hardware, software, computer components, input and output |
| `02-Number-Systems-and-Digital-Data-Representation` | Bits, bytes, units, arithmetic representation and floating-point basics |
| `03-Digital-Logic-and-Computer-Building-Blocks` | Clock and digital operations |
| `04-CPU-Organization-and-Instruction-Execution` | Cores, hardware threads, clock cycles, instructions, CPI and IPC |
| `05-Memory-Architecture-and-Hierarchy` | Cache, RAM, locality, latency and bandwidth |
| `06-Storage-Devices-and-Data-Persistence` | Storage interfaces, latency, throughput, IOPS and queue depth |
| `07-Motherboard-Buses-Devices-and-System-Boot` | Device interconnects and hardware context |
| `08-Operating-Systems-and-Process-Management` | Processes, scheduling, running and waiting states |
| `09-Operating-System-Memory-Management` | Virtual memory, paging, reclaim and memory exhaustion |
| `10-Filesystems-Files-and-Data-Formats` | Filesystem capacity, file handling and integrity |
| `11-Terminal-Shell-and-Linux-Fundamentals` | Safe read-only inspection and working with output |
| `12-Programs-Languages-and-Runtime-Foundations` | Application execution and runtime boundaries |
| `13-Computer-Networks-and-Internet-Fundamentals` | Network transfer, round-trip latency and connectivity |
| `14-Computer-Security-Privacy-and-Reliability` | Least privilege, redaction and safe escalation |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations` | Host, guest and container scope; allocated resources |
| `16-GPU-and-AI-Accelerator-Architecture` | Accelerator execution, memory, transfers and floating-point operations |
| `18-Developer-Workstation-and-Programming-Readiness` | Reproducible workspace; revisit when relevant if not yet studied |

### 3.1 Readiness diagnostic

Before Lesson 01, try the following without notes:

1. Explain the difference between a CPU core and a hardware thread.
2. Distinguish RAM, cache and persistent storage.
3. Describe a running process and a waiting process.
4. Explain a local connection versus a remote service connection.
5. Convert 1,500 ms to seconds and 8 bits to bytes.
6. Describe how to identify and use a private, authorized learning workspace without modifying unrelated files.

**Self-check:** 1,500 ms ÷ 1,000 = 1.5 s; 8 bits = 1 byte. A physical core supplies execution resources; a hardware thread is a hardware execution context, and multiple hardware threads may share a core. Cache holds data for faster access; RAM holds active data and instructions; persistent storage retains data across ordinary power loss subject to the device and write-durability behavior. A running process is executing, while a waiting task cannot presently progress until its relevant condition is met. A remote dependency runs across a system boundary and may introduce communication delay. Use only the previously established private learning area or paper.

If any response is uncertain, revisit the corresponding prerequisite and retry. Before Lessons 08–09, revisit floating-point formats and multiply-accumulate operations from Modules 02 and 16. Before Lesson 12, practice redacting a fictional log from Module 14. Record these checks as pass or revisit; do not assume they have been completed.

## 4. Complete original module project tree

```text
17-System-Performance-Measurement-and-Troubleshooting/
├── 01-latency-throughput-capacity-and-utilization.md
├── 02-time-units-clock-frequency-and-data-rate-calculations.md
├── 03-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md
├── 04-cpu-utilization-load-and-core-count-interpretation.md
├── 05-memory-usage-cache-pressure-and-swap-interpretation.md
├── 06-disk-capacity-io-latency-and-throughput-interpretation.md
├── 07-network-and-gpu-metric-interpretation.md
├── 08-flops-versus-flop-per-second-and-peak-versus-achieved-performance.md
├── 09-compute-versus-memory-bandwidth-limits-roofline-intuition.md
├── 10-speedup-and-amdahls-law-simple-examples.md
├── 11-benchmark-baselines-warmup-repeatability-and-variation.md
├── 12-logs-symptoms-hypotheses-and-minimal-reproduction.md
├── 13-safe-troubleshooting-workflow-and-escalation.md
├── Labs/
│   ├── 01-diagnose-a-supplied-cpu-memory-disk-and-network-incident-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

The tree is an inventory of the learning files. The sequence below determines when to study them; directory display order is not necessarily the study order.

## 5. Learning sequence and individual file responsibilities

### 5.1 Theory phase

Read this README first, initialize `learning-notes.md`, and read the safety contract in Section 6 before any activity. The lab safety instructions in `Labs/README.md` must also be read before laboratory work.

| Lesson | Focus and intended learning result |
|---|---|
| 01 | Latency, throughput, capacity and utilization; define work, interpret queues and compute basic rates. |
| 02 | Time units, clock frequency and data rates; normalize measurements and calculate rates with units. |
| 03 | CPU-bound, memory-bound, I/O-bound and network-bound workloads; identify candidate constraints and falsifiers. |
| 04 | CPU utilization, load and core count; interpret aggregate and per-CPU values and effective entitlement. |
| 05 | Memory usage, cache pressure and swap; distinguish available memory from active pressure. |
| 06 | Disk capacity, I/O latency and throughput; calculate IOPS-based transfer rate and interpret device queues. |
| 07 | Network and GPU metrics; distinguish direction, scope, device activity and useful work. |
| 08 | FLOP counts and FLOP/s; compare matching arithmetic conventions and precision. |
| 09 | Roofline intuition; estimate compute and memory-bandwidth ceilings at a specified memory boundary. |
| 10 | Speedup and Amdahl's Law; calculate ideal fixed-workload acceleration and diminishing returns. |
| 11 | Benchmark baselines, warmup, repeatability and variation; preserve repeated observations and compare equivalent work. |
| 12 | Logs, symptoms, hypotheses and minimal reproduction; formulate testable explanations and counterevidence. |
| 13 | Safe troubleshooting workflow and escalation; evaluate stop conditions, recovery criteria and handoff decisions. |

Lesson 08 introduces arithmetic work versus arithmetic rate. Lesson 09 introduces a modeled upper bound based on both compute capability and memory traffic. Lesson 10 introduces the limits of accelerating only part of a fixed workload. These models guide investigation; they are not measurements or guaranteed runtime predictions.

### 5.2 Practical and assessment phase

| Order | File | Responsibility |
|---:|---|---|
| 1 | `Labs/README.md` | Establish the core synthetic route, optional observation boundaries, tools and evidence requirements. |
| 2 | `Labs/01-diagnose-a-supplied-cpu-memory-disk-and-network-incident-guided-lab.md` | Guided investigation of Case G: document-processing slowdown involving memory pressure and storage queueing. |
| 3 | `Labs/02-independent-practice-and-evidence.md` | Independently investigate Case I, with incomplete remote timing evidence; do not force a root-cause conclusion. |
| 4 | `Projects/README.md` | Understand the project brief, required evidence and deliverables. |
| 5 | `Projects/project-acceptance-criteria.md` | Read the assessment criteria and hard safety/integrity gates before starting the project. |
| 6 | `Projects/01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md` | Independently analyze Case P, distinguishing visible CPU resources from effective entitlement and competing explanations. |
| 7 | `practice-questions.md` | Attempt the formative conceptual and numerical assessment. |
| 8 | `module-review-and-mastery-check.md` | Complete the module exit assessment, oral defense, remediation and capstone handoff. |

Maintain `learning-notes.md` throughout. Complete independent activities before consulting their reference solutions.

### 5.3 Recommended study effort

| Phase | Active hours |
|---|---:|
| Orientation and readiness | 1–2 |
| Lessons 01–03: metric literacy | 4–6 |
| Lessons 04–07: resource diagnosis | 7–9 |
| Lessons 08–10: computational performance models | 5–7 |
| Lessons 11–13: measurement and investigation | 5–7 |
| Guided and independent labs | 4–6 |
| Independent project | 3–5 |
| Formative assessment and final review | 2–3 |
| **Total** | **31–45** |

These are planning estimates, not mastery deadlines. Additional targeted review may be necessary.

### 5.4 Study method for each lesson

```text
Read the concept
       |
Explain it in your own words
       |
Draw the mechanism or measurement boundary
       |
Work through the calculation with units
       |
Interpret the result and state its limitations
       |
Complete independent practice
       |
Check understanding and remediate errors
```

For every calculation, identify the input values, define variables, write the formula, state units and assumptions, substitute the values, compute the result and interpret what it means. Keep the original values separate from derived values.

## 6. Safety, authorization and resource contract

### 6.1 Core route — supplied evidence

All required investigations can be completed using supplied synthetic datasets and fictional diagnostic logs. Paper and a calculator are sufficient; an existing private text editor may be used to retain notes.

No new applications, administrator permissions, GPU access, network connection, paid service, cloud resource or additional hardware is required. The lab and project cases are paper investigations and supplied replays, not instructions to reproduce faults on your device.

### 6.2 Optional route — bounded local observation

Only observe an owned or explicitly authorized, healthy device with existing monitoring capabilities. On managed or shared systems, obtain the responsible owner's authorization first. If unavailable, use the core route.

| Environment | Possible existing read-only interface |
|---|---|
| Windows | Task Manager or Resource Monitor |
| Linux | Existing system monitor or already available read-only utilities, explained in later lessons |
| macOS | Activity Monitor |
| GPU-capable system | Existing device-specific monitoring view, if supported and authorized |
| No supported device or tool | Supplied synthetic metrics; mark uncollected fields UNKNOWN |

Metric labels and accounting differ by platform, tool, version and scope. A host's observations need not describe a guest, container or individual process. Do not try to create an exact cross-platform equivalent when one is unavailable.

Optional resource observations must use ordinary existing activity only, at most 30 seconds per session and at most three sessions for the module. Do not deliberately generate high load. A separate tiny optional benchmark in the later lab is permitted only under its own documented limits if an existing Python interpreter is available and the device is healthy. Neither optional activity is required for completion.

Do not install tools to complete this module. Do not elevate privileges or bypass access restrictions. Do not remotely log in, probe external services, capture packets, perform stress tests, induce memory exhaustion, fill disks, clear caches, change swap, kill processes, change quotas, alter system settings, overclock hardware, disable protections or run production traffic experiments.

Stop immediately for unexpected slowdown, overheating, instability, suspected data loss, write errors, a security incident, exposed credentials, unauthorized access or real service impact. Report only approved information to the responsible owner. Do not attempt a corrective system change. If the optional tool is missing or fails, use the supplied route instead.

### 6.3 Workspace, privacy and cleanup

Use paper or the approved private learning workspace. Save only synthetic or appropriately sanitized evidence. Avoid recording raw system screenshots, unrelated logs, filenames containing personal information, host identifiers, IP addresses, tokens, credentials or customer data. Do not upload private telemetry.

If an optional exercise creates a learner-owned scratch file, retain it only as needed in that approved workspace. Any later cleanup must be limited to the learner's own identified temporary artifacts; no system or application file deletion is part of this module. If unsure, leave the artifact untouched and consult its owner.

## 7. Evidence integrity and measurement discipline

### 7.1 Required evidence classes

| Label | Meaning |
|---|---|
| OBSERVED | Information actually collected from an authorized system, with the tool, scope, unit, timestamp and measurement interval recorded. |
| SUPPLIED-SYNTHETIC | Fictional case data or logs supplied for this course. A supplied replay or an illustrative example is not a live experiment. |
| CALCULATED | A result derived from explicitly identified inputs; its evidential limitations are inherited from the inputs. |
| ESTIMATED | An approximation under stated assumptions, with uncertainty acknowledged. |
| SPECIFICATION | A stated hardware or standards value, with the relevant variant and provenance; not achieved performance. |
| UNKNOWN | Not collected, inaccessible, ambiguous or unsupported. Never replace it with zero. |

A published benchmark is a reported result from a specified external test, not a measurement performed by the learner. Expected output is a prediction until actual execution is recorded. A mathematical performance ceiling is a calculation under assumptions, not a hardware measurement. A diagnostic hypothesis is a proposed explanation, not a separate measurement.

If a result is calculated from supplied synthetic inputs, label it **CALCULATED (SUPPLIED-SYNTHETIC inputs)**. Do not claim that analyzing a synthetic case demonstrates live monitoring or incident recovery experience.

### 7.2 Evidence record template

Use the following fields whenever recording a case or an optional authorized observation.

```text
Case / system alias:
Evidence class:
Timestamp and timezone:
Observation window / sampling interval:
System or resource scope (host / guest / container / process / device):
Metric name and unit:
Tool and version (if applicable; otherwise UNKNOWN or not applicable):
Workload and population:
Expected result / correctness evidence:
Original value and provenance:
Formula and derived value (if applicable):
Interpretation:
Limitations and unknowns:
Candidate explanation / alternative:
Safe next check and responsible owner:
```

When working with a synthetic table, cite the case name and row in your private notes as its provenance. When recording an observation, identify the actual tool and version if known. Do not use evidence collection as an excuse to access unrelated or restricted information.

### 7.3 Comparison discipline

Before saying that one workload or configuration is faster than another, check that the work, required output quality, relevant measurement boundary and units match. Note differences in input size, software, hardware, warmup, cache state, background activity, power or temperature. Preserve repeated results rather than selecting only favorable samples.

Do not treat high utilization as proof of saturation. Do not treat low utilization as proof of sufficient capacity or good performance. Interpret user-visible outcomes and resource behavior together, and preserve uncertainty when the necessary evidence is absent.

## 8. Engineering applications and scope boundaries

| Subsequent discipline | How this module prepares you |
|---|---|
| Linux system administration | Interpret resource indicators before progressing to more detailed command-line monitoring. |
| Python and software engineering | Reason about elapsed time, work performed, correctness and reproducible comparisons. |
| Data Engineering & Architecture | Analyze pipeline throughput, storage access, data transfer and memory demand. |
| DevOps, SRE and Platform Engineering | Understand service symptoms, resource constraints, safe diagnostic reasoning and operational evidence. |
| Machine Learning and AI infrastructure | Distinguish accelerator activity, memory limitations, arithmetic rate and useful training/inference output. |
| Backend & Distributed Systems | Relate request latency, queues, concurrency, external dependencies and successful throughput. |

Engineering performance decisions balance latency, throughput, correctness, reliability, security, resource consumption and cost. More workers may improve throughput but increase contention; more memory may improve capacity without improving bandwidth; a faster GPU may not help a slow input pipeline. These are conditional engineering trade-offs, not universal outcomes.

This module does **not** require advanced queueing-theory derivations, kernel tracing, hardware performance-counter collection, advanced statistical inference, NUMA tuning, GPU kernel optimization, workload stress testing, production remediation, fleet sizing or formal SLO/error-budget engineering. Detailed Linux operational drills belong in `02-Linux_Fundamentals/`, particularly `05-Linux-Performance-Monitoring-and-Troubleshooting/`. Preserve the boundary between conceptual diagnosis here and deeper operational practice later.

## 9. Module completion and capstone handoff

Complete the following checks after studying the lessons and undertaking the required activities. The assessment thresholds are the learning roadmap's proposed criteria, not universal professional certification standards.

- [ ] Complete all 13 lessons and maintain learning notes, including calculation errors and remediation.
- [ ] Explain at least 11 of the 13 lesson-level distinctions correctly on the initial concept check; remediate and explain all 13 correctly on retry.
- [ ] Attempt all 26 formative questions. Aim for at least 21/26 initially, with correct reasoning and units; correct every missed item and verify the corrections.
- [ ] Complete guided Case G and independent Case I, including competing hypotheses, evidence limitations and safe escalation reasoning.
- [ ] Complete independent Case P with a reproducible report. Achieve at least 80/100 on the project rubric, correctly address all required resources and satisfy all safety and evidence-integrity hard gates.
- [ ] Demonstrate an oral defense of one metric, one numerical example, one competing hypothesis and one stop condition; all four must be correct.
- [ ] Document remaining gaps, remediation and recheck results before recording completion.

A critical safety violation, unauthorized activity, privacy exposure, fabricated evidence or unsupported claim of a verified underlying cause invalidates the relevant attempt. Optional live observation is not mandatory; its absence must not be disguised as completion of live practical work.

The final project dossier should contain a system map, original case data, calculations, timeline, competing hypotheses, comparison and recovery criteria, escalation recommendation, limitations and evidence labels. Keep it in the approved private workspace.

Reuse this labeled dossier in `19-Integrated-Capstone-and-Programming-Readiness/`, especially:

- `07-cpu-gpu-storage-and-resource-bottleneck-analysis.md`
- `08-incident-diagnosis-and-recovery-report.md`

Record it as supplied-synthetic case evidence, not a production incident or independently shipped system.

## 10. Start here

1. Complete the readiness diagnostic in Section 3.1.
2. Set up the intended `learning-notes.md` or private paper notes.
3. Confirm that you understand the safety and evidence contract.
4. Begin `01-latency-throughput-capacity-and-utilization.md` when instructed.

The goal is not to make a computer busy. The goal is to understand whether a system is completing the right work, at the required performance, within its resource and safety constraints, and to support any conclusion with appropriate evidence.
