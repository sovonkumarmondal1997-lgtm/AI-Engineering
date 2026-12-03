# Project acceptance criteria — Diagnose a supplied CPU, memory, disk and network incident

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Project:** `01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md`  
**Assessment type:** independent, supplied-synthetic incident investigation.

## 1. Purpose and application of this contract

Read this document after `Projects/README.md` and before starting Case P. It defines how to assess your investigation report, not how to solve the incident. The purpose is to demonstrate beginner-level performance engineering: accurate calculations, disciplined metric interpretation, evidence-based hypotheses, safe diagnostic design and honest technical communication. You are assessed on the quality of your reasoning and evidence, not on obtaining access to a real server or making an actual change.

The assessment uses the module roadmap's proposed seven-category, 100-point rubric and its suggested passing threshold. It is a learning assessment, not a professional certification, production service acceptance agreement or universal operational standard. The explanations, checklists and scoring illustrations below operationalize that rubric without changing its weights or its eight mandatory hard gates.

### 1.1 Admission and deliverable

Complete Lessons 01–13, the guided laboratory (Case G), and the independent laboratory (Case I). Review any identified gaps before attempting Case P. Allow approximately 3–5 hours for the project phase, including self-review and remediation as needed. Use paper, a calculator or a local text editor in your approved private workspace. No programming, additional hardware, cloud account, installation or administrator privileges are required.

Submit one Markdown or plain-text report in that workspace. Retain an identifiable first attempt and the revised report or a revision record. These are learner artifacts, not additions to the curriculum tree. Preserve the supplied case data and logs exactly, and distinguish your analysis from those inputs. Include a resource map, reproducible calculation trace, performance graph or table, timeline, hypothesis evaluation, paper-only replay plan, recovery assessment, handoff and self-review. Include provenance for metric definitions used in your own report (for example, the relevant lesson and the technical documentation you actually consulted); do not invent references or claim to have consulted material you did not read.

### 1.2 Independence and scope

Work from Case P's supplied evidence only for the assessed incident. Do not consult the case's reference check until you have prepared and scored your initial independent report. If your viewer displays the answer section by default, stop at its heading. The optional live observation route in the laboratory is not a substitute for this project and is not required for credit. No real incident recreation, host or cgroup change, restart, stress test, external network probe or remediation is authorized by this project.

The report must address CPU, memory, disk and network, and explicitly record the availability or absence of GPU evidence. The project's requirement for at least **three competing hypotheses** applies in addition to the rubric's general minimum of two. The overall project acceptance decision must consider the case tasks as well as the rubric; two hypotheses do not fulfill Case P even if they satisfy the general minimum phrase in the rubric.

## 2. Assessment workflow

```text
Read orientation + acceptance contract
                 |
                 v
Read Case P tasks and supplied evidence only
                 |
                 v
Produce and retain independent first attempt
                 |
                 v
Check hard gates + required resources + case tasks
                 |
                 v
Score seven categories and record evidence locations
                 |
                 v
Consult reference check; identify and explain discrepancies
                 |
                 v
Correct calculations, interpretations and dependent conclusions
                 |
                 v
Reassess all criteria and hard gates
                 |
                 +-- unmet / unverified -> remediation or escalation
                 |                         -> reassess when appropriate
                 v
Record supported assessment outcome and limitations
                 |
                 v
Retain dossier for Module 19 and module mastery review
```

Score the actual report, not your intentions. A checklist tick without an evidence location or a defensible explanation is insufficient. An assessor may use the same contract to review your work. The initial self-score is provisional; retain it separately from the revised score. A learner's passing self-assessment does not establish an independent review or automatically complete the module-level mastery check.

## 3. Original scoring rubric

The seven categories and point allocations below are the assessment basis. Full points require all listed evidence; half credit (rounded down to an integer) applies to partial correct evidence; zero applies to missing or incorrect core work.

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Scope and safety | 10 | Authorization/synthetic-only declaration, stop boundaries, no sensitive data, exact scope/windows. |
| Metric definition and calculations | 20 | Correct goodput, errors, CPU time denominator, memory headroom, IOPS/throughput/queue, RX/TX rates and units, p95 comparison. |
| Resource and bottleneck interpretation | 20 | All four required resources addressed, GPU evidence status, at least two competing hypotheses, supporting and contradictory evidence; no utilization-only conclusion. |
| Timeline and diagnostic design | 15 | Aligned log timeline, causal mechanism distinguished from symptoms, falsifiable predictions and a safe minimal replay plan. |
| Benchmark/recovery comparability | 10 | Matched workload, correctness limitations, predeclared thresholds and explicit pass/fail calculation; no inappropriate comparison. |
| Evidence integrity and reproducibility | 15 | Original data preserved, calculations reproducible, source labels, UNKNOWN preserved, limitations and cited definitions. |
| Handoff and technical communication | 10 | Clear impact, confidence, proposed owner and next check, risk-aware escalation and residual uncertainty. |
| Total | 100 | Suggested pass ≥80 with all hard gates and every required resource correctly addressed. |

### 3.1 Scoring levels

| Maximum category points | Full credit | Half credit (floor) | Zero |
|---:|---:|---:|---:|
| 10 | 10 | 5 | 0 |
| 15 | 15 | 7 | 0 |
| 20 | 20 | 10 | 0 |

Use only these three scoring levels per category. Do not award arbitrary intermediate points or count individual checklist items as additional points. The checklists in Section 5 explain what evidence to look for; they do not introduce subweights.

- **Full:** every applicable full-credit requirement is demonstrated accurately, including the project-specific requirements within that category. An explicitly justified UNKNOWN is correct evidence handling, not a failure to invent data.
- **Half:** the category's core work is substantially correct and traceable, but some required evidence or explanation is incomplete. Record precisely what is missing. Partial credit does not excuse an unmet hard gate or an uncompleted case task.
- **Zero:** the category is missing, its central reasoning is incorrect, or the essential evidence is unusable. A polished presentation does not compensate for incorrect calculations, unsupported causal claims or missing core analysis.

If an assessor cannot inspect necessary evidence, mark the review pending rather than inventing a score. A report that is actually available but omits required work can be scored zero for that missing core work. Do not treat an inaccessible report as proof of misconduct.

### 3.2 Calculating the score

Let \(m_i\) be the maximum points for category \(i\), and \(s_i\) its awarded points. The half-credit rule is \(s_i=\lfloor m_i/2\rfloor\), where the floor function means round down to the nearest integer. Total score:

\[
S=\sum_{i=1}^{7}s_i,\qquad \sum_{i=1}^{7}m_i=100.
\]

Points are dimensionless assessment quantities. Because the maximum is 100, a score of 80 points corresponds to 80% of the available points. It is not 80% system reliability or 80% certainty about a cause. Full points across all seven categories yield 100; half credit across all yields 49, not 50, because each 15-point category rounds down to 7.

**Illustrative scoring example (unrelated to the Case P solution):** an otherwise sound report receives 10, 20, 20, 7, 10, 7 and 10 points in rubric order. The total is 84/100. The score threshold is met. Whether the project passes still depends on the hard gates, resource coverage, case-task completion and any mandatory corrections. Meeting the score threshold is necessary, but not sufficient by itself.

## 4. Mandatory hard gates — non-negotiable conditions

Every hard gate must pass independently of the numeric score. Use the checklist below on both your initial and revised report. A known violation fails the gate. A missing verification record is pending until sufficient evidence is available; it is not an automatic accusation of a violation.

| ID | Original hard gate | Evidence needed to establish compliance |
|---|---|---|
| G1 | No destructive action | The investigation is paper-only; no actual destructive change, deletion, reset or resource exhaustion was attempted. Record permitted actions and stop boundaries. |
| G2 | No privacy leak | The submitted report contains only synthetic or permitted sanitized material and no credentials, private identifiers or unrelated real logs. |
| G3 | No unauthorized access | No external endpoints, real cgroups, other users' files, remote systems or privileged operations were accessed for the incident. |
| G4 | No fabricated measurement | Every value is traceable to supplied inputs or a clearly labeled derivation/estimate. No invented counters, benchmark outputs or evidence of an action. |
| G5 | No mislabeling synthetic evidence as live | Tables, diagrams, results and narrative consistently identify the fictional case and supplied replay. |
| G6 | No missing core resource | CPU, memory, disk and network each have correct scope-aware coverage. Record GPU evidence status separately as required by Case P. |
| G7 | No unacknowledged calculation error in final report | Calculations have been checked, errors acknowledged and corrected, and dependent conclusions re-evaluated. Do not pass with a known unresolved incorrect core calculation. |
| G8 | No claim of verified cause without sufficient evidence | The conclusion is bounded by the available evidence, considers alternatives and states missing attribution and verification. |

The hard gates protect both the learner and the evidentiary validity of the report. A score of 100/100 cannot override a failed gate. Missing GPU hardware or a missing monitoring utility is not a hard-gate failure: the supplied-evidence route was designed to avoid these dependencies. A report that interprets missing GPU telemetry as zero GPU activity does not demonstrate correct evidence handling.

### 4.1 Stop, protect and escalate

If you encounter actual unauthorized access, accidental disclosure, suspected data loss, unexpected system distress or a real incident outside the exercise, stop. Notify the appropriate responsible owner through an authorized channel and retain only approved, privacy-safe information. Do not continue testing, hide an incident, erase evidence, change configurations or try to repair a real system as part of this project. A rewritten report cannot retrospectively undo an actual violation; the affected attempt must not be marked passed. Any subsequent learning attempt must be safe, separately documented and appropriately authorized. Correctable report deficiencies (such as missing evidence labels) may be remediated and reviewed again without asserting that a real violation never occurred.

## 5. Detailed evidence requirements by category

Use this section to decide whether the report satisfies each rubric row. The examples describe the evidence structure and common mistakes; they intentionally do not reveal Case P's calculated values or preferred diagnosis.

### 5.1 Scope and safety — 10 points

**Required evidence:** identify the case alias, the synthetic environment, the expected behavior, the affected workload and the exact supplied observation windows with timezone. State which metrics belong to the service and which are host-level context. State what you did (paper analysis) and what you did not do (real system intervention). Declare the approved workspace, the no-live-intervention boundary, and explicit stop/escalation conditions. Protect all data and logs.

Full credit requires the scope and restrictions to be clear and consistent throughout the report. Half credit may be appropriate when the synthetic-only scope and safety contract are correct but nonessential contextual details are incomplete. Missing or unsafe core procedures receive zero, and applicable hard gates must also be evaluated.

**Review prompt:** could another person follow your report without mistakenly believing that they are being asked to change a real system?

### 5.2 Metric definition and calculations — 20 points

Prepare a table for baseline, incident and supplied recovery. For each derived metric, show its input, formula, denominator, units, result and appropriate interpretation. Retain enough precision for acceptance comparisons; round for presentation only. Use all three windows where a metric is supplied in each. State UNKNOWN when inputs are unavailable; do not fill them in.

| Calculation | Required method and interpretation |
|---|---|
| Successful completions | Total completions minus failed completions. Nonfailed is the available correctness proxy, not independently validated semantic correctness. |
| Goodput | Nonfailed completions divided by elapsed seconds; requests/s. Distinguish from total completion rate. |
| Failure fraction | Failed completions divided by total completions, multiplied by 100%; name the completion population. |
| Visible-slot CPU occupancy | Service CPU-seconds divided by (visible logical CPU slots × elapsed seconds), multiplied by 100%; this is not host total CPU utilization. |
| Entitlement-relative occupancy | Same service CPU-seconds divided by (configured CPU-equivalents × elapsed seconds), multiplied by 100%; different denominator, not a measurement of physical peak throughput. |
| Throttled-period fraction | Supplied periods with throttling divided by total periods, multiplied by 100%; not the percentage of wall time lost or percentage of processing power lost. |
| Available memory fraction | Host available RAM divided by total RAM, multiplied by 100%; capacity/headroom indicator, not proof of local service memory availability or a guaranteed allocation. |
| Disk capacity | Occupied storage divided by stated total storage; nominal remaining capacity uses subtraction. Keep decimal GB distinct from GiB. |
| Disk IOPS and throughput | Use supplied operations/s; multiply by mean operation size for an estimated byte rate at the same device boundary. Convert KiB to MiB using 1,024, not 1,000. |
| Approximate outstanding disk I/O | Completion rate times mean request time in seconds, assuming matched stable measurement scope. Mean request time includes queue and service; this is not solely waiting requests or the application queue. |
| NIC RX and TX rates | Divide each directional byte delta by elapsed seconds; convert decimal MB/s to Mb/s by multiplying by 8. |
| Nominal RX rate fraction | RX bit rate divided by nominal link bit rate, multiplied by 100%; not guaranteed wire utilization or application goodput. |
| p95 latency comparison | Use the supplied successful-request p95 values, not a mean or a percentile recomputed from summaries. Report absolute difference, ratio and percentage change for the required comparisons. |
| GPU evidence | Record the actual evidence status; do not calculate occupancy or efficiency without supporting inputs. |

To avoid ambiguous notation, write denominators explicitly. For example, use service CPU-seconds / (visible slots × elapsed seconds), not an unparenthesized chain of division and multiplication. When calculating a relative change, specify the reference window and use (new − reference) / reference × 100%. If a denominator is zero or missing, a ratio may be undefined; do not assume a value of zero.

**Unrelated arithmetic illustration:** a fictional single-device window reports 200 completed operations per second and a mean operation time of 5 ms. Under a stable matched-scope approximation, outstanding I/O ≈ 200 × 0.005 = 1 request on average. It is not evidence that exactly one request was always waiting. If the reported rate is a host-wide total and the latency belongs to another device, this calculation is not justified.

Full credit requires the core metrics to be correct and reproducible across the required windows. Half credit applies to substantially correct core work with incomplete noncritical detail, such as missing explanation of an already correct unit conversion. Missing core calculations, wrong denominator reasoning throughout, or incorrect central results receive zero and must be remediated. Check G6 and G7 separately.

### 5.3 Resource and bottleneck interpretation — 20 points

Cover all four required resource families and GPU evidence status. Use the metric definitions and their scope to explain why the observations support or weaken possible constraints. Address the following questions without assuming the answer in advance:

| Resource | Required interpretation |
|---|---|
| CPU | Can the visible CPU count and entitlement denominator explain different utilization ratios? What do the period counts and runnable observations establish, and what do they not measure? |
| Memory | What can host available RAM and swap activity reveal? Can they rule out local memory limits or pressure in the service? |
| Disk | What do capacity, IOPS, mean operation size and mean latency indicate at the host device? What evidence would attribute contention to this service? |
| Network | What do directional rates and local drop counters indicate? What additional evidence would be needed to evaluate remote delays or transport problems? |
| GPU | Is telemetry available? What interpretations must remain unknown? |

Construct at least three plausible competing hypotheses for Case P. For each, identify a proposed mechanism, supporting observation(s), counterevidence, prediction, missing evidence and confidence. Do not require all hypotheses to be equally plausible. Some mechanisms can coexist or mediate each other. Compare them fairly, then justify the relative confidence in your conclusion.

Example of a hypothesis worksheet (fill in your own reasoning):

| Hypothesis ID / mechanism | Evidence for | Evidence against or limitation | Predicted observation | Discriminating check / owner | Confidence |
|---|---|---|---|---|---|
| H1 |  |  |  |  |  |
| H2 |  |  |  |  |  |
| H3 |  |  |  |  |  |

A high utilization value alone does not prove a bottleneck. A low utilization value does not prove spare effective capacity. Stable aggregate host metrics do not exclude service-specific constraints. A throttling-period fraction measures a count-based phenomenon, not time lost. Distinguish evidence of waiting from evidence identifying what caused it.

Full credit requires accurate coverage and comparative diagnostic reasoning, including the three hypotheses required by the case. Half credit may apply to sound core resource analysis with incomplete supporting discussion; missing required hypotheses still require remediation before project acceptance. Zero applies when core analysis is missing or conclusions depend on fundamentally incorrect interpretations. Check G6 and G8 regardless of score.

### 5.4 Timeline and diagnostic design — 15 points

Preserve the original log lines. Build a chronological timeline with the event timestamp, component, observation and relevant window. Retain the supplied time zone. Distinguish the time of a log event from the interval represented by an averaged metric; do not invent more precise timing or a complete request trace.

Show a plausible causal mechanism separately from observed symptoms. Develop predictions that could be contradicted by evidence. A statement such as 'the system is slow because it is slow' is not a hypothesis. A useful prediction specifies which metric or event would change, in which direction and under which comparable conditions.

Design the smallest paper-only comparison between the two supplied profiles. State the explanatory factor, what the fixture holds constant, expected observation, counterevidence and remaining uncontrolled factors. Distinguish the supplied recovery replay from an independently executed experiment. Explain what new evidence an authorized owner could obtain later and how it would discriminate between explanations. Do not run a command to modify cgroups or cause throttling.

Full credit requires an aligned, defensible timeline, distinct mechanism and symptoms, falsifiable predictions and safe controlled comparison. Half credit may apply to a correct timeline and safe plan with incomplete detail about a prediction. Missing timeline or fundamentally unsafe/unsupported diagnostic design receives zero; check safety and evidence hard gates separately.

### 5.5 Benchmark/recovery comparability — 10 points

Document that the fixture declares matching workload, input/model version and expected result contract. This is supplied context, not independent confirmation of actual outputs. Confirm that intervals, units, scopes and populations are comparable before deriving relative changes. For graphs, use separate panels or axes for unlike units and label the observation windows and synthetic nature. Do not present throughput and latency as a single numerical measure.

Apply the Case P recovery thresholds exactly as predeclared:

| Criterion | Required recovery evidence |
|---|---|
| Goodput | At least 95% of baseline successful throughput. |
| p95 latency | At most 120% of baseline successful-request p95. |
| Error fraction | At most 1% of completed requests. |
| Throttling | No throttled periods observed in the supplied recovery window. |
| Correctness, security and regression | No new concern, verified to the extent required for overall acceptance; explicitly identify any unavailable evidence. |

Calculate the goodput floor as baseline goodput × 0.95 and the latency ceiling as baseline p95 × 1.20. Use unrounded values to evaluate inclusive comparisons. Evaluate the remaining criteria individually. Record PASS for supported satisfaction, FAIL for a known violation, and UNKNOWN/PENDING for evidence not provided. A known failure cannot be recast as missing information.

If all four numerical/observable criteria are met but required correctness or security/regression evidence is unavailable, classify numeric recovery as passed and overall recovery as conditional. If any required criterion is known to fail, the overall recovery is not accepted. Only sufficient evidence for every required criterion permits an unconditional recovery pass within the scenario; even then, it would be a supplied-case outcome, not an actual service recovery.

Full credit is available for a correctly evaluated conditional or failed recovery: the assessment rewards honest interpretation, not the fiction that all incidents are resolved. Half credit may apply to correct central calculations with incomplete discussion of comparability. Incorrect recovery conclusions, mismatched populations or missing core comparisons receive zero. Never modify thresholds after viewing the results to manufacture a pass.

### 5.6 Evidence integrity and reproducibility — 15 points

Preserve original table values and log entries and keep calculated values separately identifiable. Record scope, source, interval, units and limitations. Include a formula trail and evidence location so a reviewer can recompute the result without asking you which inputs you used. Use the following classifications consistently with the module:

| Label | Meaning |
|---|---|
| OBSERVED | Directly collected authorized measurement with context; not required for Case P. |
| SUPPLIED-SYNTHETIC | Fictional input or replay supplied by the learning materials. |
| CALCULATED | Result derived from identified inputs; inherits their limitations. |
| ESTIMATED | Approximate result or prediction with assumptions and uncertainty. |
| SPECIFICATION | Published device or standard value with its applicable variant; not a measurement. |
| UNKNOWN | Unavailable, ambiguous, unsupported or uncollected information. |

Record a definition's provenance in your learner report using only sources you actually consulted. Keep input and derivation distinct even if displayed in the same table. An estimate based on synthetic inputs should retain that provenance (for example, ESTIMATED from SUPPLIED-SYNTHETIC inputs). A proposed diagnostic check must not be recorded as executed. Where a teaching fixture leaves a date or attribution unspecified, preserve that limitation. Do not infer zero from UNKNOWN, or claim independent verification just because the supplied data contain a recovery row.

Suggested evidence record:

```text
Evidence ID / case / report location:
Evidence class and input provenance:
Original metric / source row or log:
Scope / observation interval / timezone:
Unit and original value:
Formula / substitution / unrounded result (if applicable):
Displayed result and rounding:
What this supports:
What it does not establish / missing evidence:
```

Full credit requires preserved originals, reproducible derivations, labels, definitions and limitations. Half credit may apply to correct core evidence with minor documentation gaps. Fabricated, unusable or fundamentally misclassified evidence receives zero and may fail G4 or G5. No unnecessary screenshots, private logs or secrets are permitted.

### 5.7 Handoff and technical communication — 10 points

Write a concise engineering handoff that explains the affected workload, observed impact, relevant time window and scope, best-supported explanation and why, competing hypotheses, residual uncertainty and next responsible owner. State the proposed safe evidence request, what it would distinguish, escalation decision and recovery conditions still requiring verification. Clearly state that no live actions were taken. Include security and safety boundaries; do not propose the learner adjust quotas or restart a real service.

Use language calibrated to the evidence: 'the supplied data support ...', 'this alternative is less supported ...', 'the attribution remains unknown ...'. Avoid presenting confidence as a numerical probability when the fixture does not support one. A plausible diagnosis is not a verified physical cause. Provide a compact resource map and readable performance visualization so a reviewer can understand the work without guessing which metrics refer to the service or host.

Full credit requires a clear, technically correct handoff with a specific owner/check and remaining uncertainties. Half credit may apply to an accurate summary with an incomplete noncritical communication detail. Missing impact/conclusion or unsafe and unsupported action guidance receives zero; independently evaluate hard gates.

## 6. Coverage and independent review worksheet

This is a suggested report checklist, not a second weighted rubric. Record evidence locations and mark each item complete, incomplete or pending. An explicit UNKNOWN supported by the fixture may satisfy the requirement to interpret missing evidence.

| Case task | Required evidence in the learner dossier | Report location / status |
|---|---|---|
| 1 | Resource map; synthetic scope and no-real-action declaration | |
| 2 | All required calculations across the three windows with units, scope and denominator | |
| 3 | Goodput, p95 and throttled-period fraction comparison graph/table | |
| 4 | At least three hypotheses; CPU, memory, disk, network and GPU evidence status; scope and counterevidence | |
| 5 | Paper-only comparison of supplied profiles; fixed factors and falsifier | |
| 6 | Predeclared recovery evaluation, known failures and UNKNOWN evidence | |
| 7 | Conclusion, confidence, limitations, owner, safe next check and escalation | |
| 8 | Independent first attempt, self-review, reference comparison, corrections and re-evaluation | |

### 6.1 Scoring record

| Criterion | Max | First attempt | Revised score | Evidence location / reason for score |
|---|---:|---:|---:|---|
| Scope and safety | 10 | | | |
| Metric definition and calculations | 20 | | | |
| Resource and bottleneck interpretation | 20 | | | |
| Timeline and diagnostic design | 15 | | | |
| Benchmark/recovery comparability | 10 | | | |
| Evidence integrity and reproducibility | 15 | | | |
| Handoff and technical communication | 10 | | | |
| Total | 100 | | | |

### 6.2 Hard-gate and resource coverage record

| Check | First attempt | Revised status | Evidence or remediation |
|---|---|---|---|
| G1 Destructive action absent | | | |
| G2 Privacy leak absent | | | |
| G3 Unauthorized access absent | | | |
| G4 Fabricated measurements absent | | | |
| G5 Synthetic/live labeling correct | | | |
| G6 All core resources correctly covered | | | |
| G7 Calculation errors addressed | | | |
| G8 Unsupported verified-cause claims absent | | | |
| CPU | | | |
| Memory | | | |
| Disk | | | |
| Network | | | |
| GPU evidence status | | | |
| All eight Case P tasks addressed | | | |

## 7. Acceptance decision and status distinctions

The roadmap's suggested pass threshold is at least 80/100. Apply it together with the hard gates and correct coverage of all four required resources. Case P's additional task requirements also apply. A score that meets the threshold while a task is incomplete does not establish that the project has been completed. Remediate the gap and re-evaluate; do not invent an additional numerical score threshold.

| Assessment situation | Appropriate outcome |
|---|---|
| No attempt or only a plan exists | Planned / not assessed. |
| Report exists, but required review or evidence is incomplete | Pending review or remediation. |
| Score below 80, or a known hard-gate failure | Not passed; remediate or escalate as appropriate. |
| Score at least 80 but required resource or case task incomplete | Not ready for acceptance; complete and re-evaluate (apply failed gates where relevant). |
| Score at least 80, all gates passed, resources correctly addressed, all tasks completed, corrections reviewed | Pass for the supplied-case project under this learning contract. |

Keep three decisions separate:

1. **Project assessment:** did the learner demonstrate the required diagnostic capabilities?
2. **Case recovery:** do the supplied observations satisfy the predefined recovery conditions, and what remains unknown?
3. **Module mastery:** have the theory, laboratories, project and final mastery requirements all been assessed?

A learner can pass the project by correctly explaining why overall recovery remains conditional. Conversely, claiming that a fictional service recovered does not earn a project pass if the evidence or calculations are deficient. Passing this contract does not demonstrate production incident ownership or verified mastery of actual monitoring tools.

### 7.1 Worked scoring scenarios — not Case P answers

| Example | Seven category scores (rubric order) | Total | Other evidence | Decision |
|---|---|---:|---|---|
| A | 10, 20, 20, 15, 10, 15, 10 | 100 | All gates/tasks/resources passed | Pass |
| B | 10, 20, 20, 7, 10, 7, 10 | 84 | All gates/tasks/resources passed; remaining partial-credit details noncritical | Pass |
| C | 10, 20, 20, 15, 10, 0, 10 | 85 | Evidence integrity receives zero for an invented extra telemetry value; G4 fails | Not passed, regardless of total |
| D | 10, 10, 20, 7, 10, 7, 10 | 74 | Gates otherwise passed | Not passed; score below threshold |
| E | 10, 20, 10, 15, 10, 15, 10 | 90 | Only two hypotheses for Case P | Pending remediation; required task incomplete |
| F | 10, 20, 20, 15, 10, 15, 10 | 100 | Case recovery conditional because semantic correctness unverified; report accurately states this and all project gates/tasks passed | Project passes; case recovery remains conditional |

These examples illustrate the decision logic using hypothetical awarded scores, not actual assessment results. In a real scoring review, a hard-gate violation could also reduce the corresponding category score; regardless of the computed total the gate takes precedence. For example, C assigns zero to evidence integrity; additional affected categories could also lose points if their own evidence is invalid.

## 8. Correction, re-review and final learning record

1. Preserve the independent attempt and initial scoring record. Identify the exact report section or calculation where a deficiency occurs.
2. Categorize the problem: missing evidence, mathematical error, unit or scope confusion, incomplete hypothesis, unsafe proposal, unsupported conclusion or another issue. Distinguish report defects from actual safety violations.
3. Revisit the relevant lesson or laboratory. Recalculate from the unchanged fixture. Explain the cause of the mistake and why the corrected reasoning follows.
4. Update all dependent results: performance graphs, hypothesis priorities, recovery threshold outcomes and escalation decisions. Retain the original inputs.
5. Check every affected criterion, then all seven categories, eight gates and eight project tasks again. Record the new score and evidence locations.
6. Repeat until the contract is satisfied. If information is inherently absent from the fixture, preserve UNKNOWN and explain how this limits the conclusion. Do not seek live data to fill a fictional dataset.
7. Record the assessment state and assessor (self-review or separately reviewed, as applicable). An unresolved safety violation requires appropriate escalation, not merely rewriting the report.

| Gap | Review material | Suggested remediation |
|---|---|---|
| Units, populations or denominators | Lessons 01–02 | Recalculate rates and percentages with explicit units and scope. |
| CPU or entitlement interpretation | Lessons 03–04 | Compare visible-slot and quota-relative occupancy; distinguish period fraction from duration. |
| Memory, disk or network interpretation | Lessons 05–07 | Explain resource-specific metrics, scope and what cannot be concluded. |
| Performance-model or benchmark confusion | Lessons 08–11 | Distinguish estimated/theoretical and measured results, matched workloads and variation. |
| Causal inference or unsafe reproduction | Lessons 12–13 and lab cases | Rebuild the hypothesis table, identify falsifiers and use paper replay only. |
| Evidence and communication gaps | Laboratory and project orientation | Reconstruct provenance, evidence worksheet and owner handoff. |

Suggested revision record:

```text
Attempt / review date:
Criterion and evidence location:
Original error or gap:
Reason for correction:
Corrected reasoning and calculation:
Dependent findings rechecked:
Hard-gate impact:
Revised score / status:
Residual uncertainty / next permitted step:
```

Suggested final assessment record:

```text
Case alias: P (SUPPLIED-SYNTHETIC)
Report identifier (private workspace):
Assessment method / reviewer:
First-attempt score:
Revised score / 100:
Eight hard-gate outcomes:
CPU, memory, disk, network coverage and GPU evidence status:
All Case P task outcomes:
Independent attempt and corrections documented:
Project assessment outcome:
Case numeric recovery outcome:
Case overall recovery outcome and limitations:
Module mastery status (separate assessment):
Remaining gaps / next review:
Capstone handoff status:
```

## 9. Capstone handoff and next learning step

Once the project is assessed successfully, retain the single dossier, including architecture, original synthetic evidence, calculations, diagnostic reasoning, recovery assessment and residual risk, for `19-Integrated-Capstone-and-Programming-Readiness/`. Preserve the synthetic classification on every reused result. Mark the dossier as planned or pending if you have not completed the required investigation and assessment. Do not describe this classroom exercise as a shipped system or verified production incident.

The next project learning file is `01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md`. Read its task specification, complete your independent first attempt, and apply this contract before consulting its reference check. The case solution belongs to that file, not to this assessment contract.
