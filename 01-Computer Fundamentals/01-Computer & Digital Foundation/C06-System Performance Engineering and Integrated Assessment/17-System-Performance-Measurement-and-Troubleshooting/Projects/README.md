# Projects — Orientation and investigation guide

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**File:** `Projects/README.md`

**Project:** Diagnose a supplied CPU, memory, disk and network incident.

**Expected effort:** 3–5 hours of active work, excluding prerequisite remediation.  
**Required environment:** Paper or a private plain-text/Markdown workspace and a calculator.  
**Evidence route:** Supplied synthetic Case P only.  
**Project status at entry:** PLANNED — not yet executed, assessed or mastered.

## 1. Purpose and learning objectives

This project is the independent application of the concepts and diagnostic methods developed in the thirteen theoretical lessons and the two laboratories. You will investigate a fictional service incident, explain the observed performance changes, compare alternative explanations, assess a supplied recovery replay and prepare a report another engineer can inspect and recalculate.

You are not building, deploying or repairing a production service. You are learning how to reason about an existing system from limited evidence. Your engineering deliverable is an investigation dossier, not a new application or an automated diagnostic tool.

An investigation is **audit-ready** at this learning level when another reader can identify the original evidence, reproduce the arithmetic, follow the reasoning, distinguish assumptions from observations and understand why your recommended next action is safe. This does not mean the report has been independently audited or certified.

By the end of this project, you should be able to:

- Define the affected workload, expected behavior, measurement boundary and observed impact.
- Calculate application outcome metrics and resource metrics with correct units, intervals and denominators.
- Distinguish visible logical processors from effective CPU entitlement and interpret throttling without confusing event counts with elapsed time.
- Evaluate CPU, memory, storage and network evidence, retaining unavailable GPU telemetry as `UNKNOWN`.
- Organize a chronological account of the incident and relate events to measurement windows without assuming causation.
- Develop at least three competing hypotheses, specify testable predictions and evaluate both supporting and contrary evidence.
- Propose a minimal paper-only comparison using the supplied quota profiles and matched workload conditions.
- Apply the predeclared recovery criteria and distinguish numeric recovery from verified correctness and safety.
- Explain residual uncertainty, communicate the appropriate escalation and identify a safe next evidence request.
- Produce an independent, reproducible, privacy-safe report and evaluate it against the project acceptance criteria.

### 1.1 How this differs from the laboratories

| Activity | Primary purpose | Assistance | Expected evidence |
|---|---|---|---|
| Guided laboratory — Case G | Learn a systematic investigation method | Worked steps and example solutions | Guided calculations, hypotheses and recovery evaluation |
| Independent laboratory — Case I | Diagnose with incomplete evidence | Independent tasks followed by answer guidance | Independent calculations, competing hypotheses and explicit unknowns |
| Project — Case P | Integrate the entire module in an independently assessed report | Task specification, acceptance contract and a reference check after the attempt | Complete incident dossier, justified conclusions, safe replay design, recovery evaluation and self-review |

Use the investigative method you learned in the laboratories, but do not reuse their conclusions as answers. Different resource signals, measurement boundaries and incident mechanisms require independent analysis.

## 2. Project directory and study sequence

The original project directory contains exactly three educational files:

```text
Projects/
├── 01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md
├── README.md
└── project-acceptance-criteria.md
```

The directory listing is not the order in which you should study these documents.

| Order | File | Responsibility |
|---:|---|---|
| 1 | `README.md` | Understand scope, readiness, safety, investigation procedure and deliverables. |
| 2 | `project-acceptance-criteria.md` | Read the scoring rules, hard gates and required evidence before attempting the project. |
| 3 | `01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md` | Investigate Case P, prepare your own report, self-assess, then consult the reference check and revise. |

```text
Completed theory (01–13) + completed Cases G and I
                         |
                         v
                 Project orientation
                         |
                         v
               Read acceptance criteria
                         |
                         v
              Independent Case P attempt
                         |
                         v
                 Draft evidence dossier
                         |
                         v
              Self-review against rubric
                         |
                         v
                Open reference check
                         |
                         v
             Correct, re-evaluate, submit
                         |
                         v
          Assessment + capstone-ready handoff
```

The project report is a learner-created artifact in your private approved learning workspace. It is not a fourth educational file added to this curriculum directory. Keep the supplied files unchanged. Do not begin the independent investigation until the acceptance-criteria document is available and you have read it.

## 3. Admission and prerequisite readiness

### 3.1 Required preparation

Complete the theoretical lessons, then complete the guided and independent laboratories and satisfy their learning gates. Optional live observations are not an admission requirement.

| Previously studied topic | What you must be able to do in the project |
|---|---|
| Lessons 01–02: performance metrics and units | Define latency, throughput, goodput, utilization and saturation; convert time and data units. |
| Lessons 03–04: workload types and CPU interpretation | Distinguish resource bottlenecks from symptoms; normalize CPU usage against visible processors and effective entitlement. |
| Lesson 05: memory interpretation | Explain available memory, reclaim, pressure and active swap; avoid assuming that occupancy implies contention. |
| Lesson 06: storage interpretation | Calculate IOPS-derived byte rates; distinguish device latency, outstanding requests and filesystem capacity. |
| Lesson 07: network and GPU interpretation | Compute RX/TX rates separately; distinguish link activity from remote service performance; retain missing accelerator metrics as unknown. |
| Lessons 08–10: computation and performance models | Recognize that theoretical ceilings and potential speedups are not observed service outcomes. Do not force a Roofline or Amdahl calculation when the required inputs are absent. |
| Lesson 11: measurement reliability | Compare matched workloads, preserve raw values and interpret supplied summaries at their actual evidence level. |
| Lessons 12–13: diagnostic and safety workflow | Construct falsifiable hypotheses, preserve evidence, select safe checks and evaluate recovery or escalation. |
| Guided and independent laboratories | Demonstrate integrated calculations and independent reasoning under incomplete evidence. |

### 3.2 Readiness questions

Answer these without looking at the Case P solution. The numbers are a separate fictional readiness exercise, not the project fixture.

1. A four-logical-CPU environment runs for 5 seconds. A service accumulates 8 CPU-seconds. What fraction of the visible CPU-slot time did it consume?
2. If the same service had a fixed entitlement equivalent to two CPUs throughout that interval, what fraction of its ideal entitlement did it consume? Why is this different from the previous answer?
3. In 10 seconds a service completes 250 requests, including 5 failures. Compute nonfailed completions per second and the completion-based error percentage. Does this alone verify semantic correctness?
4. A device completes 128 operations/s at 8 KiB per operation. Compute its transfer rate in MiB/s. Under a matched stable device boundary with mean I/O time 10 ms, estimate the mean outstanding request count.
5. RX bytes increase by 25 decimal MB in 5 seconds. Calculate MB/s and Mb/s. Does the result establish end-to-end network delay?
6. A memory snapshot reports 4 GiB available out of 16 GiB and zero observed swap-out. Calculate the available fraction. Can you conclude that every process has adequate memory or bandwidth?
7. An accelerator metric is not supplied. What value and evidence status should be recorded?
8. A fictional replay meets the numeric recovery limits but provides no output-correctness evidence. What should you conclude? What action is permitted on a real system during this project?

<details>
<summary>Readiness answer guidance — open after attempting</summary>

1. Visible resource-time = 4 × 5 = 20 CPU-seconds. The service used 8/20 × 100 = 40% of that reference capacity.
2. Entitlement resource-time = 2 × 5 = 10 CPU-seconds. Usage relative to entitlement = 8/10 × 100 = 80%. A configured CPU-time limit is not identical to physical compute performance.
3. Nonfailed completions = 250 − 5 = 245. Rate = 245/10 = 24.5/s. Error fraction = 5/250 × 100 = 2%. Nonfailure is only a proxy for correctness unless the output is independently validated.
4. 128 × 8 = 1,024 KiB/s = 1 MiB/s. Mean outstanding count ≈ 128 × 0.010 = 1.28 requests under the stated approximation. This is not necessarily the number waiting excluding service.
5. 25/5 = 5 MB/s = 40 Mb/s. Traffic volume cannot establish path latency or remote processing time.
6. 4/16 × 100 = 25%. A host-level available-memory estimate does not establish per-service limits or memory-bandwidth adequacy.
7. `UNKNOWN`. Do not substitute zero or infer the GPU's state.
8. Numeric conditions passed, overall acceptance remains conditional on the missing evidence. No live incident remediation or configuration changes are allowed.

</details>

If any answer is wrong, review the related lesson and retry using different numbers. If you cannot explain the authorization or evidence-integrity requirements, stop before the project. These questions are a readiness aid, not the formal project score.

## 4. Environment, resources and authorization

| Item | Requirement |
|---|---|
| Computing environment | Existing private, authorized workspace, or paper. |
| Operating system | Any; no particular OS is required for the assessed project. |
| Tools | Calculator and optional existing text/Markdown editor. |
| CPU, memory and storage | Ordinary note-taking and arithmetic only; no special resource capacity is required. |
| GPU or accelerator | Not required. |
| Internet/network access | Not required for the supplied investigation. Do not connect to a service to reproduce the incident. |
| Cloud or subscription | None required; no cloud resources may be provisioned for this project. |
| Privileges | No administrator/root access, privileged commands or permission changes. |
| Inputs | Case P table and logs, this guide, the acceptance criteria and completed lessons. |
| Outputs | One report in Markdown or plain text, saved privately or prepared on paper and transcribed. |

The fictional service has a Linux-style resource-control context, but the learner does not need Linux or a container runtime. A Windows or macOS learner can complete every assessed task with the supplied numbers. Do not install an operating system, virtualization software, monitoring packages or accelerator drivers to carry out this project.

### 4.1 Safety contract

**Allowed:** read the supplied case, make a local private copy of its synthetic evidence, draw diagrams, calculate rates, compare hypotheses, write a paper-only replay plan and prepare a report. A replay here means comparing provided datasets under stated assumptions, not executing an actual workload or configuration.

**Not allowed:** run a real incident reproduction, modify CPU quotas or cgroups, change CPU affinity, restart or kill processes, change swap or cache settings, fill storage, create network congestion, run stress tests, access a remote service, collect real customer logs, change firewall or other security controls, provision cloud resources or request elevated privileges.

The optional read-only observation route described in the module and laboratory orientation is separate enrichment, not part of the assessed Case P investigation. It may not substitute for any required project evidence. If you already have authorized observations, keep them separate; do not merge them with Case P. If you choose the optional route later, follow the module-wide limits of at most 30 seconds per session and three sessions in total, only on a healthy authorized device, with no deliberately generated system workload. Do not reset the session count when beginning the project.

Stop optional work for overheating, instability, unexpected sustained slowdown, real data loss, unauthorized access, exposed secrets, security incidents or any need for elevated permissions. Notify the responsible owner as appropriate. Synthetic warning logs in the supplied fixture may be analyzed safely; they do not represent actual events on your device.

Save only learner-created notes and sanitized evidence in the approved workspace. If cleanup is needed, remove only your own explicitly identified temporary copies after checking that the required report has been retained. Do not delete source material, real logs, unrelated files or system data.

## 5. Investigation scope — Case P

Case P concerns a fictional service with a defined CPU allocation and host-level resource measurements. Its project specification provides a baseline, an incident window and a supplied recovery replay. The input, model version and expected result contract are declared matched by the fixture.

The detailed metric table, six synthetic log entries, numerical tasks and recovery criteria belong to the project specification, not this orientation. Do not open its reference solution until you have produced your own report and assessed it.

### 5.1 Construct a system boundary map

Use the following generic starting point. Adapt it to the actual fixture; do not invent devices, components, network topology or scheduling behavior not established by the supplied evidence.

```text
                   Application boundary
            arrivals -> service -> completions
                            |
              +-------------+--------------+
              | Service CPU accounting     |
              | visible slots / entitlement|
              | runnable work / throttling  |
              +-------------+--------------+
                            |
                     shared environment
          +-----------------+------------------+
          |                 |                  |
    Host memory       Host SSD I/O       Host network
    available/swap    IOPS/latency       RX/TX counters
          |                 |                  |
          +-----------------+------------------+
                       context only

    GPU telemetry: record availability from the fixture.
```

The diagram distinguishes service-level measurements from host-level contextual evidence. It is not a statement about the precise dependency ordering inside the fictional application. A resource can be active because of unrelated work on the host. A host-wide metric alone cannot assign the activity to a particular service.

### 5.2 Investigation questions

Answer these questions through the project tasks:

- How did user-visible performance change under the stated workload?
- Which metric populations, durations and denominators are comparable across the three windows?
- How does the CPU accounting boundary affect the interpretation of resource consumption?
- What can memory, storage and network context establish, and what do they leave unresolved?
- Which competing mechanisms fit the evidence? Which observations weaken each mechanism?
- What would an additional matched comparison need to hold constant?
- Which recovery criteria can be evaluated, and which require evidence not supplied?
- What is the safest appropriate handoff to the fictional responsible owner?

Do not assume the case title is proof of a cause. Your conclusion must follow from the metric and log evidence, not merely from a label in the exercise.

## 6. Evidence integrity and recording requirements

Use the module's six evidence classifications consistently.

| Label | Use in this project |
|---|---|
| `SUPPLIED-SYNTHETIC` | Original fictional Case P metrics, logs, and declared replay conditions. |
| `CALCULATED` | Values derived from identified supplied inputs using explicit arithmetic. |
| `ESTIMATED` | Model-based predictions or approximations with stated assumptions and uncertainty. |
| `SPECIFICATION` | A published hardware or standard value, if genuinely available and relevant. Do not confuse fictional nominal settings with real manufacturer specifications. |
| `OBSERVED` | Actual authorized observations, if any, outside the assessed project. Never use this label for Case P. |
| `UNKNOWN` | Missing, unavailable, unverified or incompatible data. Do not replace with zero. |

An approximate result computed from a supplied rate and a model can be identified as `CALCULATED` with an explicit model/approximation qualifier, or `ESTIMATED` with its calculation trace. In either case state that its inputs are supplied synthetic values.

A hypothesis is an explanatory claim, not a measurement. Attach its supporting evidence IDs, predicted behavior, counterevidence and confidence. Do not silently promote it to an observed fact.

### 6.1 Preserve the inputs and separate your derivations

Copy the original metric table and log entries into the report without modifying the values, units, timestamp text or unknown fields. Give each input row or event a stable ID in your notes without changing its original content. Put your calculated results in a separate table. If an input is ambiguous, document the ambiguity; do not normalize or repair the original silently.

Use this worksheet for each calculation:

```text
Derived metric ID:
Original evidence ID(s):
Evidence classification:
Metric definition / population:
System scope (application / service / host / device / interface):
Window start/end and timezone, duration:
Raw input values and units:
Formula:
Substitution and unit cancellation:
Exact or unrounded result where practical:
Reported value, unit and rounding:
Assumptions / limitations:
Interpretation:
What this cannot establish:
```

If an actual calendar date or installed software version is not supplied, report it as unknown rather than assigning a date or version to the fictional incident. A supplied percentile is a summary, not the raw individual latency distribution.

### 6.2 Evidence references in the learner report

Identify the supplied project specification and relevant lesson filenames/sections for the definitions and formulas used. This is provenance for your investigation, not an external research bibliography. If you independently consult an authoritative definition, record the actual consulted reference accurately in your own report; never invent a citation. The project learning files themselves do not contain the external research register.

Avoid private paths, real usernames, hostnames, customer information, IP addresses, credentials, API keys and access tokens in any shared copy. Use synthetic aliases. No raw real system screenshots or real incident logs are needed.

## 7. Independent investigation workflow

The following steps specify the procedure, not the Case P solution. Complete them independently after reading the scoring contract.

### Step 1 — Declare scope and impact

Record the fictional case alias, authorized synthetic-only activity, observation windows and affected application boundary. State expected versus incident behavior, using goodput, latency and errors. Check the arrival/completion accounting using the assumptions given. Keep failure and semantic correctness distinct.

### Step 2 — Normalize and calculate

Use a consistent measurement interval for each rate. Record scope and denominator for every resource percentage. Keep decimal networking/storage capacity units distinct from binary operation sizes.

| Required calculation | Formula or procedure | Key guardrail |
|---|---|---|
| Successful-completion rate (goodput proxy) | `(completed − failed) / elapsed seconds` | Failures are included in completions for this case. |
| Completion-based error fraction | `failed / completed × 100%` | Do not change the population without evidence. |
| End backlog accounting | `initial backlog + arrivals − completions − other departures` | Use only fixture-declared accounting assumptions. |
| p95 ratio and increase | `incident p95 / baseline p95`; `(ratio − 1) × 100%` | Compare the same latency population. Do not average percentiles. |
| Visible CPU-slot occupancy | `service CPU-seconds / (visible slots × seconds) × 100%` | Not a measure of total host CPU utilization. |
| Entitlement-relative CPU usage | `service CPU-seconds / (CPU-equivalent entitlement × seconds) × 100%` | Assumes the given fixed entitlement for the window; does not establish instructions/s. |
| Throttled-period fraction | `periods with throttling / total periods × 100%` | Not a percentage of elapsed time stalled, work lost, or CPU capacity lost. |
| Available RAM fraction | `available GiB / total GiB × 100%` | Host estimate; not per-service guarantee. |
| Nominal disk capacity used | `used GB / stated capacity GB × 100%` | Capacity is distinct from I/O performance. |
| Storage throughput | `IOPS × mean operation size` | Convert to B/s or MiB/s correctly; use the same operation population. |
| Approximate mean outstanding disk requests | `IOPS × mean await in seconds` | Requires sufficiently stable, matched device measurement scope; includes service and queue time. |
| Network RX and TX rates | `directional byte delta / elapsed seconds` | Report both directions separately; decimal MB/s × 8 = Mb/s. |
| Nominal RX line-rate fraction | `RX Mb/s / nominal link Mb/s × 100%` | Not measured wire utilization or end-to-end loss. |

If a denominator is zero or unavailable, do not divide; record why the metric is undefined or unknown. Keep adequate intermediate precision and round only for the report. No model-based speedup or arithmetic performance calculation is required unless its actual inputs are supplied.

### Step 3 — Visualize performance without misleading comparisons

Create a performance table or small graph containing the three windows for goodput, successful-request p95 latency and throttled-period fraction. A table is sufficient; plotting software is not required. If drawing graphs, use separate panels or axes with unambiguous units and labels. Use chronological labels and distinguish the supplied recovery replay from a live intervention.

Suggested table layout (fill the cells yourself):

| Metric (unit) | Baseline | Incident | Supplied recovery | Evidence label / scope |
|---|---|---|---|---|
| Goodput proxy (requests/s) | ___ | ___ | ___ | CALCULATED / application |
| Successful p95 (ms) | ___ | ___ | ___ | SUPPLIED-SYNTHETIC / application |
| Throttled periods (%) | ___ | ___ | ___ | CALCULATED / service |

Avoid a single unlabeled vertical scale for requests/s, milliseconds and percentages. If using a graph, identify the baseline and include the raw or derived values so the reader can verify the visual interpretation. Do not manufacture a time series from three window summaries.

### Step 4 — Build a chronological evidence timeline

Record each supplied log entry, its timestamp and the associated window or interval between windows. Separate logged events from derived interpretations. Describe which event preceded the symptom and which observations occurred during the incident. Timing alignment is a prerequisite for meaningful comparison, not proof of a causal mechanism.

| Time / UTC | Original event reference | Window / relation | Directly supplied meaning | Interpretation / uncertainty |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

### Step 5 — Develop and evaluate competing hypotheses

Form at least three plausible hypotheses for Case P. Ensure all four required resource families are addressed, plus the status of GPU telemetry. Alternatives may involve CPU scheduling, memory or storage contention, network/remote delays or application-level waiting. A hypothesis need not receive equal confidence merely because it is considered.

| Hypothesis | Mechanism | Predicted metric/log behavior | Supporting evidence | Contradictory or missing evidence | Safe distinguishing check and owner | Confidence |
|---|---|---|---|---|---|---|
| H1 | ___ | ___ | ___ | ___ | ___ | ___ |
| H2 | ___ | ___ | ___ | ___ | ___ | ___ |
| H3 | ___ | ___ | ___ | ___ | ___ | ___ |

Use qualitative confidence such as weak, plausible or strongly supported within the supplied replay. Explain the basis; do not invent probability percentages. For every hypothesis, name a result that would weaken it. Missing evidence neither supports nor refutes a mechanism by itself.

### Step 6 — Design the smallest safe comparison

Describe a paper-only comparison of the two supplied quota profiles. Specify the single intended changing factor, the matched workload and expected output contract, the observation intervals, the metrics to compare and the predicted result. Identify potential confounders, including shared host activity or different actual processing conditions.

```text
Hypothesis under test:
Reference profile / supplied evidence IDs:
Comparison profile / supplied evidence IDs:
Intended changed factor:
Factors declared equal:
Factors not independently verified:
Predicted outcome before consulting reference answers:
Evidence that would weaken the hypothesis:
Measurement and correctness requirements:
Authorized activity: compare supplied data only.
```

No real quota adjustment or restart is part of the comparison. The supplied recovery data are not proof that you performed an intervention. If a causal distinction needs real service-specific measurements, request them hypothetically from the responsible owner; do not collect them yourself.

### Step 7 — Evaluate recovery and decide escalation

The project specification defines the exact predeclared recovery thresholds. Read them before evaluating the replay, and do not change them after seeing the result. For each criterion record its baseline or target, calculation, replay result and status (`PASS`, `FAIL` or `UNKNOWN`).

Numeric success is not sufficient if the output correctness, security or regression checks remain unverified. A criterion known to fail is not an unknown. Report known failures explicitly. Distinguish a conditional numeric recovery from overall service acceptance; the latter cannot be unconditionally passed with missing required evidence.

Write an escalation decision even if the recovery replay appears favorable. Indicate whether the fictional service owner must verify outstanding correctness, whether resource attribution remains incomplete and what read-only evidence would be most useful. Do not recommend a real system change as an authorized learner action.

### Step 8 — Prepare the report, self-review and revise

Complete the single report specified below. Apply the rubric before consulting the reference check. Then compare your work with the reference, correct inaccuracies and record the changes. If a criterion remains unverified, state it rather than declaring the work passed. A numerical score does not override safety, integrity or coverage requirements.

## 8. Required deliverable — the incident dossier

Deliver a single Markdown or plain-text report. Use the following internal headings as a suggested organization, not as new filenames in the curriculum. Keep the report private until it has been sanitized and you choose to share it with an authorized reviewer.

| Report section | Required contents |
|---|---|
| Scope and safety | Case alias, synthetic-only declaration, authorization boundary, activities not performed and stop conditions. |
| System context | Conceptual architecture diagram, workload, expected output contract, service/host boundaries and measurement intervals. |
| Metric definitions | Metric names, units, populations, denominators and relevant lesson or independently consulted definition references. |
| Evidence table and calculations | Original fixture unchanged, original logs unchanged, separately labeled derivations and calculation traces. |
| Timeline | Chronological events, associated measurement windows and uncertainty about attribution. |
| Hypotheses | At least three alternatives, resource-by-resource interpretation, predictions, supporting and opposing evidence. |
| Replay comparison | Smallest safe controlled-comparison plan and stated assumptions, including what was not actually executed. |
| Decision and limitations | Best-supported mechanism, confidence, alternative explanations, unknowns, and evidence required to improve confidence. |
| Escalation and proposed recovery checks | Impact, responsible owner, recovery acceptance table, pending verification and a proposed next authorized check. |
| Self-review | Rubric evaluation, hard gates, corrections, remaining gaps, assessment status and capstone handoff readiness. |

### 8.1 Report header template

```text
Project: Diagnose a supplied CPU, memory, disk and network incident
Case: P
Learner report version:
Report preparation date:
Incident timestamps: as supplied (UTC; calendar date unknown if absent)
Evidence: SUPPLIED-SYNTHETIC, with labeled derived values
Activity status: PLANNED / IN PROGRESS / ATTEMPTED / SELF-REVIEWED / ASSESSED
Authorization: supplied-data analysis only; no real system intervention
Source fixture: original project specification, unchanged
Independent reviewer status: not assessed / assessed (record actual evidence)
```

The status labels describe your own work, not the state of the fictional service. Do not mark the project assessed unless an assessment was actually completed and its result recorded.

### 8.2 Minimum evidence inventory

Before submission, check that the dossier contains:

- The original case metrics and logs, unmodified, with clear provenance.
- A resource-boundary diagram (hand-drawn and transcribed if necessary, or a text diagram).
- A calculation table covering all required application and resource metrics in all three supplied windows.
- Worked arithmetic with units and denominators, not just final percentages.
- A performance table or graph comparing goodput, latency and throttled-period fraction.
- A chronological log timeline and at least three competing hypotheses with predictions and counterevidence.
- A paper-only controlled replay plan and explanation of its limitations.
- A recovery acceptance table including numeric criteria and unverified correctness/security/regression checks.
- A safe escalation report and next evidence request with a responsible owner.
- A self-review, actual assessment status and remediation record.

Keep the evidence and analysis logically separate even though they are contained in one document. The reader must be able to locate a metric's raw input, arithmetic and conclusion without guessing.

### 8.3 Worked reporting example — unrelated to Case P

The following miniature example demonstrates the reporting method without revealing the project solution. All inputs are invented for orientation practice.

**Input:** in a 10-second fictional observation, a service completes 100 requests, 4 of which fail. Its CPU-time counter increases by 12 CPU-seconds. Three logical CPU slots are visible and its configured entitlement is equivalent to two CPUs throughout the window. No information about output validation, service-specific I/O or GPU activity is provided.

| Evidence ID | Input | Classification | Scope |
|---|---|---|---|
| EX-01 | 10 s observation | SUPPLIED-SYNTHETIC | Window |
| EX-02 | 100 completions; 4 failed | SUPPLIED-SYNTHETIC | Application |
| EX-03 | 12 CPU-seconds; 3 visible slots; 2 CPU-equivalents entitlement | SUPPLIED-SYNTHETIC | Service |
| EX-04 | Semantic output validation not supplied | UNKNOWN | Application |

**Calculation 1 — nonfailed-completion rate:**

- Purpose: quantify the rate of responses without a reported failure.
- Formula: `(completed − failed) / elapsed seconds`.
- Substitution: `(100 − 4) / 10 = 96 / 10`.
- Result: 9.6 requests/s, `CALCULATED` from EX-01 and EX-02.
- Limitation: this is a success-count proxy for goodput, not independent verification that 96 outputs were semantically correct.

**Calculation 2 — error fraction:** `4 / 100 × 100% = 4%`, with completed requests as the population.

**Calculation 3 — visible-slot occupancy:**

Visible resource-time = 3 slots × 10 s = 30 CPU-seconds. Service use = 12 CPU-seconds. Occupancy relative to the visible-slot reference = 12/30 × 100% = 40%.

**Calculation 4 — entitlement-relative usage:**

Ideal configured CPU-time budget = 2 CPU-equivalents × 10 s = 20 CPU-seconds. Usage = 12/20 × 100% = 60%.

The two percentages answer different questions. Neither establishes CPU saturation, a CPU-related latency regression or total host utilization. The sample has no comparative baseline, no queue or throttling observations and no attribution of storage or network activity. Report these limitations rather than invent a diagnosis.

**Example handoff:** A fictional 10-second window contains a 4% completion-based error fraction and a 9.6/s nonfailed-completion rate. Expected error behavior and prior performance are not provided, so the impact relative to a baseline cannot be quantified. CPU time represents 40% of visible-slot time and 60% of configured entitlement. These facts do not identify a root cause. Request matched baseline outcome metrics and service-specific timing through the hypothetical responsible owner. No real action was performed.

## 9. Project acceptance and independent learning requirements

The formal assessment contract is `project-acceptance-criteria.md`. Read it next. It contains seven scoring categories totaling 100 points and the roadmap's suggested pass threshold of at least 80/100. All hard gates and every required resource interpretation must also pass; a high score cannot compensate for a safety violation or fabricated evidence.

The acceptance contract and Case P task requirements both apply. In particular, the rubric's minimum competing-hypothesis evidence is not a reason to omit the project specification's requirement for at least three hypotheses.

### 9.1 Hard gates to keep in view

A project cannot pass with a destructive action, unauthorized access, privacy leak, fabricated measurement, synthetic evidence misrepresented as live, missing core resource coverage, unacknowledged calculation error in the final report, or an unsupported claim of a verified cause. Apply the detailed definitions in the next file. Correct report deficiencies and re-evaluate; do not conceal a real safety violation.

Missing optional hardware or inability to perform live monitoring does not invalidate the supplied-data path. GPU telemetry availability must still be explicitly addressed. A lack of evidence about a particular mechanism is an acceptable finding when it is documented and the corresponding reasoning is sound.

### 9.2 Independent attempt protocol

1. Read this orientation and the acceptance criteria.
2. Open the case specification and read only the task and supplied-evidence sections initially.
3. Write your own calculations, diagram, hypotheses, reproduction plan and recovery decision.
4. Save an identifiable first-attempt version of your report in your approved workspace or preserve its initial reasoning in your notes.
5. Score your first attempt against the rubric and record any gaps you recognize.
6. Open the case's reference check. Compare reasoning and calculations, rather than copying its conclusions.
7. Record every substantive correction and its reason. Recalculate affected values and reconsider dependent conclusions.
8. Re-evaluate the revised report and document any remaining uncertainty, hard-gate issue or assessment gap.

If your Markdown viewer does not collapse answer sections, stop reading at the reference-check heading until you have completed the independent attempt. The objective is genuine knowledge transfer, not recall of the sample solution.

### 9.3 Suggested working schedule

| Phase | Suggested minutes |
|---|---:|
| Orientation and acceptance contract | 20–30 |
| Scope, original evidence and architecture | 20–30 |
| Calculations, metric table and visualization | 45–75 |
| Timeline, hypotheses and replay design | 35–60 |
| Recovery checks, handoff and draft report | 35–60 |
| Self-review, reference comparison and correction | 25–45 |
| Total | 180–300 (3–5 hours) |

This is a suggested allocation, not a time limit or assessment criterion. Pause to revisit prerequisites rather than rushing through unfamiliar calculations.

### 9.4 Professional handoff template

```text
Subject: Case P — supplied synthetic incident investigation
Scope and observation windows:
Expected behavior and measured impact (supplied or calculated):
Highest-priority hypothesis and confidence:
Supporting evidence IDs:
Alternatives / counterevidence:
Known missing evidence and measurement-scope limitations:
Recovery criteria passed / failed / unknown:
Overall recovery acceptance status:
Recommended next evidence request and responsible owner:
Actions not performed / authorization boundary:
Residual risk and follow-up decision:
```

Make the handoff concise enough for the owner to understand the next decision. The full report should retain the calculation and evidence detail needed to support it. A hypothetical request to the service owner is not authorization to contact an actual service, customer or external endpoint.

## 10. Completion, remediation and capstone handoff

### 10.1 Self-check before considering the project complete

- [ ] I completed the theoretical lessons and both laboratory investigations.
- [ ] I read the formal acceptance criteria before starting Case P.
- [ ] I independently produced the report before opening the reference answers.
- [ ] I preserved the fixture inputs, units, scope and log timestamps.
- [ ] I verified calculations, including both CPU denominators and separate RX/TX rates.
- [ ] I addressed CPU, memory, disk and network; I recorded the GPU evidence status.
- [ ] My visualization preserves unlike units and measurement boundaries.
- [ ] I considered at least three hypotheses, including counterevidence and falsifiable predictions.
- [ ] My replay plan is synthetic-only, with matching assumptions and limitations stated.
- [ ] I applied every predeclared recovery criterion and retained unverified criteria as unknown.
- [ ] I documented escalation, ownership, residual uncertainty and a safe next check.
- [ ] I complied with safety, privacy and evidence-integrity requirements.
- [ ] I completed rubric evaluation, reference comparison, corrections and re-evaluation.
- [ ] My recorded assessment status reflects actual evidence, not just the existence of this document.

A checklist supports self-review; it is not independent verification by itself.

### 10.2 Remediation map

| Difficulty | Return to | Demonstrate before retrying |
|---|---|---|
| Goodput, units or latency comparisons | Lessons 01–02 | Recalculate a fresh example with stated populations and units. |
| CPU denominator or throttling errors | Lessons 03–04 | Explain visible slots versus entitlement using new values. |
| Memory occupancy or paging overclaim | Lesson 05 | Distinguish pressure from available-memory and swap snapshots. |
| IOPS, throughput or queue interpretation | Lesson 06 | Compute matched-device rates and explain the approximation. |
| Network or GPU attribution errors | Lesson 07 | Explain why interface-level or missing metrics do not identify service behavior. |
| Invalid comparisons or overclaimed theoretical limits | Lessons 08–11 | Identify missing inputs and confounding factors; preserve evidence class. |
| Weak hypothesis or replay design | Lesson 12 and independent lab | Supply an alternative mechanism, prediction and falsifier. |
| Unsafe action or unjustified recovery approval | Lesson 13 and lab safety contract | Explain stop boundaries, owner authority and conditional recovery. |

Record the error, affected evidence, correction, reason, related lesson and recheck result. Repeat targeted exercises with changed values. Do not alter the supplied Case P data to make your conclusions fit. If a mandatory criterion still fails, the project has not passed.

### 10.3 Capstone reuse

After completing the required project assessment, retain the sanitized report in your private learning workspace. It is intended to support the later `19-Integrated-Capstone-and-Programming-Readiness/` module, particularly resource-bottleneck analysis and incident diagnosis/recovery reporting.

Carry forward the diagram, original synthetic data, calculation trace, competing hypotheses, recovery evaluation, escalation boundaries and unresolved risks. Preserve the evidence classification when reusing any part. The report may demonstrate learning and diagnostic reasoning on supplied evidence; it is not evidence of a real production incident, operational ownership, a shipped product or actual service recovery.

The module's separate practice questions, learning notes and mastery check remain required according to the module learning sequence. Project completion alone does not establish mastery of all thirteen lessons.

## 11. Next scheduled file

Read `project-acceptance-criteria.md` before attempting `01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md`. The project acceptance contract is the next learning file; do not begin the project until it has been provided and understood.

**End of project orientation.**
