# 13 — Safe Troubleshooting Workflow and Escalation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `13-safe-troubleshooting-workflow-and-escalation.md`

## 1. Learning objectives and prerequisite readiness

Suppose a document-processing application becomes slow. Its disk activity increases, its available RAM decreases, and some requests fail. A colleague suggests restarting the computer, deleting logs and disabling a security control to see whether the application becomes faster. Would any of these actions establish the cause? Would they be safe? Who has permission to make them? How would you know whether the service had actually recovered?

A competent engineer does not treat troubleshooting as a sequence of guesses and system changes. The engineer first understands the symptom and the boundaries of the investigation, collects sufficient relevant evidence, considers alternative explanations, and chooses an action proportionate to the risk. Sometimes the correct action is to stop and escalate rather than to fix anything personally.

This final theoretical lesson integrates the performance measurements and diagnostic reasoning introduced in Lessons 01–12. It prepares you for the supplied-incident laboratory and project, not for independent operation of a production system.

By the end, you should be able to:

- Explain troubleshooting, diagnostic observation, mitigation, corrective action, recovery verification and escalation as distinct activities.
- Establish a system owner, affected workload, authorized scope, impact and explicit stop conditions before any investigation.
- Preserve appropriate evidence and select a meaningful baseline with comparable measurement conditions.
- Rank competing hypotheses, define a safe discriminating check, and recognize when the evidence is insufficient.
- Explain why a plausible improvement, successful command, healthy dashboard or restored service does not necessarily establish a root cause.
- Describe the purpose of owner approval, change boundaries, rollback planning and backup verification without performing real changes.
- Calculate recovery thresholds and evaluate goodput, latency, failures, resource pressure, correctness, safety and side effects separately.
- Communicate an actionable, redacted escalation report that identifies the responsible owner, remaining uncertainty and next verification requirements.
- Complete a paper investigation without unauthorized access, additional resource consumption or misleading evidence claims.

### 1.1 Prerequisite checkpoint

Revisit Modules 10–15 and 16: filesystems and data integrity, safe terminal use, programs and runtimes, networking, computer security and privacy, virtualization, and accelerator architecture. Lessons 01–12 of this module provide the metric definitions, calculations, resource interpretation, performance models, benchmark discipline and hypothesis-testing workflow needed here.

| Question | Expected prerequisite understanding |
|---|---|
| What is least privilege? | Use only the access needed and explicitly authorized for the task. |
| Why can deleting a file be dangerous? | It may destroy data, evidence or a dependency; ownership, recovery and authorization matter. |
| What is a verified backup? | A backup whose relevant restoration capability has been checked; merely seeing a backup file is insufficient. |
| What is goodput? | Correct completed work per elapsed time under a defined acceptance contract. |
| What does p95 describe? | A percentile of a specified latency population, not the latency of every request. |
| Why can CPU usage be low during a slowdown? | Work may be blocked, throttled, limited by one thread or waiting elsewhere. |
| Why are occupied swap and active paging different? | Occupancy measures stored pages; paging activity measures transfers over time. |
| Why is a disk busy percentage not proof of saturation? | Parallelism, queueing, workload and measurement scope affect interpretation. |
| Why must baseline and recovery workloads match? | A change in demand or correctness requirements can explain an apparent improvement. |
| What is a falsifiable hypothesis? | A proposed mechanism with a prediction and evidence that could weaken or reject it. |

If you cannot explain an item, revisit the relevant module or lesson and retry before the corresponding activity. No programming, administrator privileges, advanced statistics, dedicated GPU, paid service or incident-response software is required.

### 1.2 Learning progression and scope

Core: authorization, stop conditions, evidence integrity and escalation. Intermediate: safe diagnostic decisions, competing hypotheses, matched recovery measurements and acceptance gates. Awareness: change approval, rollback, recovery ownership, cost and handoff. Defer formal incident command roles, on-call operations, enterprise change-management tooling, live fault injection, large-scale observability and postmortem programs to later disciplines.

All incident scenarios, log extracts, workload values, prices and recovery thresholds in this lesson are **SUPPLIED-SYNTHETIC**. Arithmetic derived from them is **CALCULATED (SUPPLIED-SYNTHETIC inputs)**. Any proposed change is a paper plan only. No action in a fictional scenario authorizes a corresponding real-system action.

## 2. Troubleshooting, mitigation, corrective action and recovery

### 2.1 Why troubleshooting has an operational boundary

A system contains hardware, operating-system resources, application code, data, dependencies and people responsible for its operation. A change to one component may affect others. Restarting a process might remove temporary state, interrupt requests or make the original symptom disappear before its mechanism has been understood. Deleting a file may free space but also remove information needed to restore a system. Disabling a security control may change behavior while introducing unacceptable exposure.

The purpose of troubleshooting is to make a justified decision, not to maximize the number of commands executed. A well-documented decision to escalate is a successful learning outcome when the learner lacks authority or evidence.

```text
                 Expected service behavior
                            |
                            v
User workload -> Application and queues -> Correct completed work
                       |          ^                  |
                       v          |                  v
                  OS and runtime  |          Outcome measurements
                       |          |        (latency, goodput, errors)
          +------------+----------+------------+
          |            |          |            |
          CPU          RAM       Storage     Network / GPU
          +------------+----------+------------+
                       |
                       v
                  Resource evidence

System owner defines access and change authority across all layers.
Learner observes supplied evidence; learner does not change these layers.
```

The diagram is a conceptual system map, not a fixed execution order. Network and accelerator paths can be separate or overlapping. Application outcomes and resource observations describe different measurement boundaries.

### 2.2 Distinguish the engineering activities

| Activity | Purpose | Example (conceptual) | What it does not establish |
|---|---|---|---|
| Diagnostic observation | Collect relevant facts about behavior | Compare supplied latency and resource summaries | Cause, by itself |
| Troubleshooting | Investigate likely mechanisms | Compare memory reclaim with independent storage contention | Authorization to modify the system |
| Mitigation | Reduce immediate impact | An authorized owner uses an approved temporary workload restriction | Permanent removal of the defect |
| Corrective action | Address a supported underlying mechanism | An owner validates and corrects a defective application configuration | Recovery until outcome checks pass |
| Recovery verification | Test whether required behavior has returned | Evaluate correct goodput, latency, failures and safety against predeclared criteria | Proof that recurrence is impossible |
| Escalation | Transfer an issue or request a decision from an appropriate owner | Report suspected data loss to the responsible storage/data owner | Failure of the engineer who escalates |
| Follow-up | Investigate unresolved risks and recurrence prevention | Ask the owner to validate per-process attribution and a controlled comparison | Permission to perform further experiments |

These activities can overlap in real operations. A responsible operator may mitigate a high-impact incident before establishing its cause. That does not justify an unauthorized learner intervention. In this course, the learner evaluates supplied outcomes and proposes decisions on paper.

### 2.3 Restoration is not the same as resolution of a cause

Consider a fictional process that intermittently slows down. An owner-approved restart restores throughput. Several mechanisms remain possible: accumulated application state, contention with another process, a changed workload, an external dependency recovering at the same time, or a leak. A restart is a change, and an improvement following it is evidence of temporal association. It is not sufficient to identify which mechanism was responsible.

Write two separate statements:

- **Service outcome:** The supplied post-change window met the specified performance criteria.
- **Causal conclusion:** The mechanism remains unconfirmed; further owner-approved evidence would be needed to distinguish candidate explanations.

Do not replace these statements with “The restart fixed the root cause.” A mitigation can be useful despite an incomplete diagnosis, and a correctly identified cause can remain uncorrected.

## 3. Scope, authorization and practical safety

### 3.1 Define the investigation boundary

Before you inspect or measure a system, establish:

| Boundary | Question to answer |
|---|---|
| System identity | Which system or fictional case is affected? Use a privacy-safe alias. |
| Ownership | Who is responsible for the system, data and dependent services? |
| Authorization | What explicit permission exists for observation, collection and changes? |
| Workload | Which task or request population is affected? |
| Measurement scope | Application, process, container, VM, host, device or remote dependency? |
| Time | What interval and timezone are relevant? |
| Allowed evidence | Which metrics, sanitized logs or supplied fixtures may be used? |
| Prohibited activity | Which changes, accesses or resource-consuming activities are excluded? |
| Stop conditions | What event ends the investigation immediately? |
| Recipient | Who receives the escalation or next evidence request? |

A device being physically available, a command being installed, or an account having administrator access does not imply authorization. A personally owned computer does not give permission to test an external service or inspect another person's data. Organizational policies and data ownership can constrain even read-only operations on a managed device.

The module authorizes the learner to interpret supplied examples and, where already explicitly permitted, perform minimal read-only observations of a healthy device. It does not grant administrative authority, remote access, service ownership or permission to make operational changes.

### 3.2 A practical safety contract

The assessed route uses supplied synthetic evidence. Use paper, an ordinary calculator or a private plain-text editor. Optional observations are complementary and never required. For the module's optional route, all of the following limits apply:

- Use an existing healthy device you own or have explicit permission to observe; follow local policy on shared or managed systems.
- Observe ordinary activity only, no more than 30 seconds at a time, at most three observation sessions under the module contract. Do not manufacture load, start an unnecessary application or extend observations to force an interesting result.
- Use only existing permitted monitoring displays or previously available read-only tools. Do not install, elevate privileges, change settings, enable new monitoring facilities or contact external targets.
- No deliberate memory exhaustion, disk filling, stress testing, cache flushing, swap changes, process termination, system restart, quota changes, security-control changes, packet capture or actual incident reproduction.
- Do not inspect unrelated personal files, customer records, raw private logs, credentials or other restricted data. Do not save unredacted system screenshots.
- If an observation is unavailable, record UNKNOWN and use supplied evidence. If a benign tool fails, do not repair or install it as part of this lesson.
- If a real problem appears, stop the optional activity and notify the appropriate owner. Do not continue collecting evidence when it increases risk.

These are learner-specific boundaries, not a universal rule that authorized professionals must never make changes. A qualified operator working under a separate approved procedure may have different permissions. This lesson does not teach those operational procedures.

### 3.3 Read-only is not automatically risk-free

Reading a large log or collecting expensive metrics can consume CPU, memory or I/O. Opening a private file may violate access or privacy expectations even without modifying it. Monitoring output can contain usernames, internal paths, identifiers or tokens. A tool might implicitly contact a service or require additional permissions. A resource-constrained system can be harmed by additional diagnostic demand.

Thus a check must satisfy **all** of the following before it is considered appropriate: relevant purpose, authorization, least privilege, small scope, bounded resource use, safe handling of output, and no active stop condition. If any prerequisite cannot be established, prefer the supplied exercise or escalate. A permission error is not a reason to bypass access controls.

## 4. Triage, impact assessment and hard stop conditions

### 4.1 What triage means

Triage means evaluating the apparent problem and its urgency so that an appropriate next decision is made. Begin with the impact, not an assumed cause. For a service, determine whether correct work is delayed, failing, incomplete or returning incorrect results. For a local computer, identify whether a normal task is unexpectedly slow, whether the device is safe to use, and whether personal or organizational data may be at risk.

State what is known and unknown. For example: “The supplied document-processing workload's p95 successful-request latency increased from 100 to 280 ms, and goodput fell from 80 to 60 requests/s in comparable windows. The affected workload is known; the cause and affected user count are unknown.” This is more useful than “The CPU is broken.”

Severity and urgency depend on the affected workload and risk. A single severe data-integrity or security issue may require immediate escalation despite normal performance metrics. Conversely, a utilization increase during a successful, bounded batch workload need not be an incident. Actual organizations define their own incident classifications; the following learner decision categories are not an enterprise severity standard.

### 4.2 Hard stop conditions

| Condition | Why continuing is inappropriate | Safe learner decision |
|---|---|---|
| Authorization absent, unclear or exceeded | Access may violate policy or ownership boundaries | Do not inspect further; request permission through the owner or use supplied data. |
| Privilege elevation required | The operation exceeds the module's permitted access | Do not elevate; record the unavailable metric as UNKNOWN. |
| Suspected real data loss, corruption or failed writes | Further activity may compound damage or destroy evidence | Stop optional testing; contact the data/storage owner promptly. |
| Real disk-full alert with write errors | Deletion, restart or extra writes could worsen the problem | Do not delete logs or files; escalate. |
| Overheating, instability or persistent unexpected slowdown | More workload may increase damage or disruption | Stop the exercise; seek responsible support. For an immediate physical danger prioritize personal safety. |
| Actual or suspected security incident | Untrained intervention may expose information or alter evidence | Stop the learning activity and notify the authorized security channel. |
| Credential or sensitive information appears in output | Further sharing may increase exposure | Stop collection/sharing; do not copy the secret; notify the responsible owner securely. |
| Real production or customer impact | Operational decisions need accountable ownership and coordination | Notify the service owner; do not run further experiments. |
| Proposed firewall disablement, stress test or deliberate resource exhaustion | Explicitly prohibited by the module, regardless of who suggests it | Decline the action; analyze the supplied scenario instead. |

Stop optional activity safely; do not terminate unrelated services or delete evidence. Preserve only information already authorized to be kept and safe to handle. If the original evidence is sensitive or belongs to a security investigation, leave preservation and collection decisions to the authorized responsible team. Never delay an urgent escalation to finish a worksheet.

### 4.3 Decision categories for the course

| Decision | When appropriate |
|---|---|
| PROCEED WITH SUPPLIED CASE | A fictional exercise can be analyzed without live actions. |
| BOUNDED READ-ONLY OBSERVATION | A stable, authorized environment satisfies every optional observation condition. |
| SWITCH TO SYNTHETIC | A benign tool or metric is unavailable, or a safe observation is not possible. |
| STOP AND ESCALATE | Any hard stop, unauthorized request or genuine safety/operational concern is present. |
| REQUEST OWNER EVIDENCE | A supplied case has unresolved hypotheses requiring evidence only the owner could obtain. |

These decisions do not assign incident severity, nor do they grant authority to change a real system. Escalation is not a synonym for panic; it is a controlled transfer of responsibility or a request for an authorized decision.

## 5. Evidence preservation, baseline and measurement context

### 5.1 Collect the smallest useful evidence set

When a safe investigation is possible, choose evidence that directly addresses the symptom. Start with the workload and user-visible outcome. Identify the relevant resource metrics and corresponding time windows, then request only what is needed to distinguish hypotheses. Do not indiscriminately collect every log or metric.

Use this evidence classification throughout the module:

| Label | Meaning |
|---|---|
| OBSERVED | An actual authorized measurement or observation, with scope, time and tool metadata. |
| SUPPLIED-SYNTHETIC | A fictional dataset, event or replay supplied for learning. |
| CALCULATED | Arithmetic derived from identified inputs; it inherits their evidence limitations. |
| ESTIMATED | An approximation with stated assumptions and uncertainty. |
| SPECIFICATION | A published hardware or standard value, not a measured workload result. |
| UNKNOWN | Missing, inaccessible, ambiguous, unsupported or uncollected evidence. Never substitute zero. |

A published benchmark is a result reported by its publisher under particular conditions, not an OBSERVED measurement of your system. An illustrative command output, expected output or simulation remains illustrative or supplied, not actual execution evidence. A hypothesis is an explanation to test, not a measurement or a verified conclusion. A proposed check is not a completed check.

### 5.2 Preserve provenance and privacy

Keep original synthetic fixture inputs unchanged. Record derived calculations and interpretations in separate columns. For optional authorized observations, retain only permitted privacy-safe summaries. Do not copy real secrets into notes, messages, reports, screenshots or a public repository. Replace unnecessary names, identifiers, paths, IP addresses and customer information with aliases. Do not alter an original operational log; the owner decides whether and how it must be retained.

A usable evidence record contains:

```text
Case alias:
Evidence label:
Source / tool and version (if relevant):
Scope and metric population:
Start and end time / timezone:
Workload and acceptance contract:
Raw supplied or authorized sanitized value and unit:
Calculation (if derived):
Interpretation:
Limitations / unknowns:
Authorized recipient or next owner:
```

### 5.3 Establish a comparable baseline

A baseline is the reference against which a later condition is evaluated. Select a baseline representing the behavior you expect to recover, not simply the fastest recorded result. Record input volume, workload mix, output contract, software and resource configuration, scope, timing boundaries, relevant warmup state and measurement definitions.

| Baseline versus incident/recovery | Comparison requirement |
|---|---|
| Workload | Comparable inputs, demand and processing requirements |
| Correctness | Same required output and quality contract |
| Population | Same definition of successful/failed requests and latency population |
| Window | Known duration, timezone and aggregation method |
| Resources | Record relevant hardware, quota, memory, storage and dependency changes |
| Timing | Comparable start/end boundaries and warmup conditions |
| Evidence | Known source; gaps remain UNKNOWN |

A corrective action may intentionally change one configuration; that factor must be documented rather than hidden. Uncontrolled differences remain confounders. If the baseline cannot be established, report that limitation and seek owner-approved evidence; do not invent a normal performance value. A single snapshot cannot establish that behavior is sustained.

## 6. Safe troubleshooting decision workflow

### 6.1 Decision flow

The following is a learning workflow. All interventions in this lesson are paper plans or supplied recovery replays.

```text
Define symptom, owner, scope and authorization
                    |
                    v
          Any hard stop condition?
             /                 \
           YES                  NO
            |                    |
            v                    v
  Stop and escalate       Establish baseline
  Preserve only approved        |
  safe evidence                 v
                           Compare observations
                                 |
                                 v
                      Form competing hypotheses
                                 |
                                 v
                      Safe discriminating check?
                         /                  \
                       NO                   YES
                        |                    |
                        v                    v
              Report gaps / escalate    Evaluate evidence
                                         /             \
                                  Inconclusive      Supported
                                       |                |
                                       v                v
                              Revise hypothesis   Propose action
                              or request owner    for owner approval
                              evidence                 |
                                                        v
                                              Supplied recovery replay
                                                        |
                                                        v
                                              Verify acceptance gates
                                              /        |         \
                                           Fail      Pending      Pass
                                            |           |          |
                                            v           v          v
                                     Escalate or   Request      Document
                                     owner review  evidence     outcome
```

Recheck authorization and safety at every decision, not only at the start. A new hard stop interrupts any branch. A supported hypothesis does not authorize an action. A pass describes only the specified acceptance conditions; it is not independent proof of a permanent fix.

### 6.2 Step-by-step method

1. **Define scope.** Identify the affected system, owner, permission, workload and time. For the course, state that the data and all proposed interventions are supplied or hypothetical.
2. **Triage.** Describe the symptom and its impact; check stop conditions before any optional collection.
3. **Preserve approved evidence.** Identify what is already available. Avoid modifying the original fixture or real operational state.
4. **Establish the reference.** Check expected behavior and comparability of baseline and incident windows.
5. **Compare observations.** Calculate changes in application outcomes and relevant resource metrics. Record units, denominator, population and scope.
6. **Form competing hypotheses.** Connect each proposed mechanism to observed behavior. State predictions and contrary evidence.
7. **Choose a discriminating check.** Prefer the smallest authorized, bounded, low-risk check that can distinguish the explanations. A missing tool is not a justification to install or elevate.
8. **Interpret and decide.** Mark the hypothesis as supported, weakened or unresolved within the evidence available. If risk or access exceeds scope, escalate immediately.
9. **Plan, do not execute, a change.** Describe the proposed owner, purpose, conditions for approval, risks, rollback considerations and verification criteria.
10. **Evaluate supplied recovery.** Compare matched work, correct outputs, performance, resources and safety against the predeclared contract.
11. **Document and hand off.** Record what is known, unknown, not performed and next required owner decision.

### 6.3 Competing hypotheses example

A synthetic application shows rising read-stage latency, disk queues and active paging. CPU use decreases. Goodput drops. The plausible explanations are not mutually exclusive.

| Hypothesis | Prediction if true | Evidence that would weaken it | Safe next request to owner |
|---|---|---|---|
| H1: memory pressure causes paging that adds disk demand | Reclaim/paging and related disk reads increase; a matched replay with lower working-set demand reduces stalls | High storage latency persists with low pressure and no paging, in a matched controlled replay | Attributed memory/fault and device I/O summaries, matched windows |
| H2: independent storage contention | Queueing/latency remains elevated even when memory pressure is absent | Queues and latency consistently normalize when only memory demand changes | Per-workload I/O attribution and owner-provided device evidence |
| H3: remote dependency wait | Request stage delays correlate with upstream latency or transport events | Matched remote timing stays normal while the relevant local read stage stalls | Aligned per-stage and dependency latency summaries |

Do not infer that CPU is irrelevant merely because aggregate utilization is lower. A serial worker or entitlement limit can coexist with other constraints. Rank hypotheses on evidence, not familiarity; multiple constraints can coexist, and the ranking can change.

### 6.4 When minimal reproduction is appropriate

A minimal reproduction isolates the relevant symptom with as few unnecessary factors as possible. A complete reproduction must still preserve the necessary input, relevant conditions, expected result and actual symptom. A smaller case that no longer exhibits the mechanism cannot validate that mechanism.

For this lesson, the permitted reproduction is a paper comparison of supplied states. Example: variant A has normal working-set demand, variant B has increased working-set demand, and a supplied replay returns to A. Compare the same input and acceptance contract. Predict pressure, I/O queueing and goodput before inspecting the replay. Real allocation or intentional paging is prohibited. A successful fictional contrast strengthens the mechanism only under the fixture assumptions, not as a verified real-world experiment.

## 7. Owner-approved action planning, rollback and recovery

### 7.1 Proposal versus execution

A learner may describe a proposed action but must not execute it in this module. The accountable operator decides whether a change is authorized and appropriate. The operator may need additional evidence, approval, impact assessment or specialist assistance. The learner's role is to supply a clear handoff, not to assert that a plausible fix must be applied.

| Planning item | Purpose |
|---|---|
| Proposed owner and approval | Identify who can evaluate and authorize the change. |
| Intended outcome | Define the specific user-visible problem or mechanism addressed. |
| Scope | Identify affected resources, dependencies and data. |
| Preconditions | Establish relevant evidence, access, safeguards and readiness. |
| Risk | Identify possible service interruption, data loss, security regression and resource costs. |
| Recovery path | Consider whether an approved rollback, restore or forward correction is feasible. |
| Stop/rollback criteria | Define failure conditions before the change; actual execution belongs to the owner. |
| Verification | Specify workload, outputs, metrics, observation window and acceptance limits. |
| Documentation | Record approved action, time, evidence, outcome and remaining questions. |

This is a conceptual plan, not a command sequence. Actual procedures depend on the system and policies. Do not attempt a change merely because a proposed plan looks complete.

### 7.2 Rollback is not a magic undo operation

Rollback means returning a changed component or configuration to an approved prior state. Recovery may instead require an authorized forward correction or restoration. A previous version is not guaranteed to be safe with current data, dependencies or state. Data migrations, external transactions and partial writes may not be reversible by reverting code. A backup may be stale, incomplete or unrestorable; its existence alone does not prove recovery capability.

```text
Before a proposed change (owner responsibility)
    Known reference + approved recovery plan + validation criteria
                              |
                              v
                       Authorized change
                              |
                              v
                Assess service outcomes and safeguards
                   /                         \
               acceptable                   unacceptable
                   |                         |
              Verify and record       Owner evaluates recovery path
                                             |
                                             v
                                      Verify resulting state again
```

A rollback is itself a change and requires verification. A learner must never test a rollback by changing real settings here. If rollback feasibility or backup integrity is unknown, document the uncertainty and defer to the owner. Do not assume that reversing a configuration reverses all effects.

### 7.3 Mitigation versus permanent repair

Suppose a supplied owner temporarily reduces incoming work. Latency improves because the system now serves fewer requests. This can represent a useful mitigation, but the measurement is not comparable with a full-demand baseline. It does not prove that the original capacity or correctness contract has been restored. Likewise, buying additional compute can improve performance while masking a leak or inefficient implementation. A cost increase is a trade-off, not evidence of a durable fix.

Keep the following separate: mitigation successful for its temporary objective; recovery criteria met under matched work; mechanism supported by evidence; permanent corrective action validated. These are independent conclusions.

## 8. Recovery verification and mathematical reasoning

### 8.1 Define acceptance before examining recovery evidence

Recovery verification asks whether the required behavior has returned without introducing unacceptable side effects. Define what will count as acceptable before evaluating the recovery snapshot; otherwise, it is easy to select whichever metric improved and ignore the ones that failed.

An acceptance criterion states a metric, scope, population, measurement window, limit and direction of comparison. For example, “Successful-request p95 latency must be at most 120 ms under the specified workload” is more precise than “The application should feel faster.” For a real service, the owner determines the thresholds and suitable observation duration. Classroom thresholds are not universal service-level objectives.

A complete recovery evaluation considers:

| Gate | What to check |
|---|---|
| Comparability | Matching workload, metric definitions and measurement boundaries; documented intended changes |
| Correctness | Expected output, data integrity and functional/quality requirements |
| Goodput | Correct completed work meets its minimum rate |
| Latency | Relevant latency population and percentile meet their maximum |
| Errors | Failed-completion fraction or other defined error measure meets its maximum |
| Resource pressure | No unacceptable CPU contention, memory stalls, I/O queueing, transport or GPU regression under agreed scope |
| Safety and security | No new unauthorized change, exposure, instability or other unacceptable side effect |
| Evidence quality | Sufficient trustworthy observations, appropriate duration and known limitations |

Do not treat a green dashboard, a successful command exit status or the absence of reported errors as proof that every gate passes. Some failures involve incorrect output despite a success status. Unknown safety or correctness is not an automatic pass. In an actual service, the owner also decides whether evidence is sufficient to declare restoration and when additional follow-up is necessary.

### 8.2 Formula toolkit

Let \(T\) be elapsed seconds, \(N\) total completions, \(F\) failed completions, and \(C\) correct completions. Count all quantities at the same application boundary. If correctness has not been independently checked, \(N-F\) is the nonfailed-completion count, not necessarily the correct-completion count.

| Quantity | Formula | Unit and interpretation |
|---|---|---|
| Goodput | \(G=C/T\) | correct completions/s |
| Nonfailed-completion rate | \((N-F)/T\) | nonfailed completions/s; proxy only when correctness is unknown |
| Failed-completion fraction | \(e=100F/N\) | percent of completed requests; not necessarily fraction of arrivals |
| Minimum acceptable goodput | \(G_{min}=aG_0\) | correct completions/s, where \(a\) is the agreed retained fraction |
| Maximum acceptable latency | \(L_{max}=bL_0\) | ms, where \(b\) is the agreed latency multiplier |
| Goodput retention | \(100G_r/G_0\) | percent of baseline goodput |
| Latency ratio | \(L_r/L_0\) | dimensionless ratio of comparable percentile summaries |
| Latency increase | \(100(L_r-L_0)/L_0\) | percent relative to baseline |
| Error difference | \(e_r-e_0\) | percentage points if \(e\) is expressed in percent |

Subscript 0 denotes baseline; subscript r denotes recovery. Use consistent units before dividing. Rate calculations require positive elapsed duration; a zero completion count makes a completion-based error fraction undefined. A zero baseline makes the corresponding retention or ratio undefined. In those cases, record the limitation and use an appropriate independently agreed criterion rather than inventing a value. A failed-completion fraction excludes arrivals still waiting or canceled outside completion accounting; preserve these counts separately if supplied.

### 8.3 Worked example — the roadmap's recovery contract

The fictional baseline is 80 correct requests/s, successful-request p95 of 100 ms and a failed-completion fraction of 0.5%. The proposed recovery contract requires:

- At least 95% of the baseline correct throughput.
- At most 120% of baseline successful-request p95 latency.
- At most 1% failed completions.
- No new safety concern; correctness, workload comparability and relevant resource health must also be verified separately.

**Step 1 — Find the goodput floor.** The percentage 95% is a fraction of 0.95. Multiply the reference value by that fraction:

\[
G_{min}=0.95\times80=76\text{ correct requests/s}
\]

**Step 2 — Find the latency ceiling.** The multiplier 1.20 allows a 20% increase relative to the baseline:

\[
L_{max}=1.20\times100=120\text{ ms}
\]

**Step 3 — Compare supplied recovery values.** The supplied recovery reports 78 correct requests/s, p95 110 ms and 0.8% failed completions. The goodput is declared correct within this simplified exercise; independent real-world semantic validation is not implied.

| Metric | Baseline | Acceptance | Recovery | Numerical result |
|---|---:|---:|---:|---|
| Correct goodput | 80/s | ≥76/s | 78/s | PASS |
| Successful p95 | 100 ms | ≤120 ms | 110 ms | PASS |
| Failed-completion fraction | 0.5% | ≤1% | 0.8% | PASS |

Goodput retention is \(78/80\times100=97.5\%\). Latency is \(110/100=1.1\) times baseline, or 10% higher. The failed-completion fraction rises by \(0.8-0.5=0.3\) percentage points, a relative increase of \(0.3/0.5\times100=60\%\). The numerical error criterion passes even though the error rate is worse than baseline. Passing a threshold and exactly restoring the baseline are different claims.

```text
Goodput (correct requests/s; each # is approximately 5/s)
Baseline   80 | ################
Floor      76 | ###############
Recovery   78 | ################

Successful p95 (ms; each # is 10 ms)
Baseline  100 | ##########
Ceiling   120 | ############
Recovery  110 | ###########
```

Bars are rounded visual illustrations; compare exact values in the table. The two metrics use separate scales. They must not be summed into a single performance score.

**Conclusion:** All three numerical checks pass. Workload equivalence, correctness beyond the exercise's stated count, resource pressure and safety still require evidence where relevant. Until the mandatory nonnumeric gates have been checked, record “numeric recovery criteria met; overall acceptance pending,” not “system fully recovered.”

### 8.4 Worked example — one failed gate is enough

Use the same baseline and numerical limits. A different replay reports 80 correct requests/s, p95 200 ms and failed fraction 2%. Goodput is exactly baseline, but p95 is twice baseline (100% increase), exceeding 120 ms; failures exceed 1%. Two gates fail. Do not approve recovery even if CPU use improves. Record the failed metrics and request owner evidence to investigate the remaining latency and error mechanism. A weighted average of these metrics could obscure a failure and is not part of the contract.

If p95 were 120 ms, that would pass the inclusive limit; 120.1 ms would fail if the exact reported value is trustworthy and the defined comparison is in milliseconds. Preserve sufficient precision rather than rounding an unfavorable result down. If measurement uncertainty makes a boundary decision ambiguous, seek sufficient evidence instead of claiming certainty.

### 8.5 Cost and resource awareness

Performance improvement should be evaluated alongside resource consumption, reliability and correctness. A fictional owner considers reserving two devices for half an hour at ₹20 per device-hour. Assume both are billed for the full reservation and exclude other charges:

\[
\text{Allocated device-hours}=2\times0.5=1\text{ device-hour}
\]

\[
\text{Cost}=1\times20=\text{₹20}
\]

The calculation is an estimate under a hypothetical price, not a quote or actual bill. If a single device were billed at the same rate for half an hour, the hypothetical cost would be ₹10. The extra ₹10 is justified only if the outcome and constraints warrant it; it does not establish a cause or an improvement. In the course, supplied cases require no cloud expenditure or hardware purchase.

## 9. Escalation and professional technical communication

### 9.1 Escalate to the appropriate responsibility boundary

An escalation is a transfer of a problem, evidence or decision request to someone with appropriate authority and expertise. It should be concise enough for a recipient to act, specific enough to avoid repeating the investigation, and honest enough to show what is unresolved.

| Problem or missing evidence | Example responsible owner (actual ownership may differ) |
|---|---|
| Application errors, incorrect outputs or stage timing | Application/service owner |
| Process scheduling, memory pressure or host instability | Authorized system or platform operator |
| Full filesystem, write errors, storage integrity concerns | Storage/data owner or responsible system administrator |
| Remote dependency delay or transport evidence | Dependency owner and authorized network operator |
| Accelerator memory, input pipeline or GPU instability | ML workload owner and authorized accelerator/platform operator |
| Credential exposure or suspicious unauthorized access | Approved security response channel |
| Unclear authorization | System/data owner or designated administrator |
| Budget or resource allocation decision | Responsible workload/infrastructure owner with budget authority |

The names of responsible teams vary. Do not make up a team name or assume the first person contacted is the owner. Ask an authorized coordinator or existing support channel to route the issue if ownership is unclear. Never share secrets or unredacted evidence to find an owner.

### 9.2 Escalation report template

```text
Case alias and evidence class:
Reporter role and authorized scope:
Affected workload and expected behavior:
Observed symptom and impact (units, population, window, timezone):
Urgency / stop condition (if any):
Baseline and incident comparison:
Relevant evidence and provenance:
Top hypotheses, predictions and counterevidence:
Confidence and remaining uncertainty:
Actions performed (if any) and outcomes:
Actions not taken / prohibited:
Requested next owner and specific decision or check:
Proposed recovery criteria and current verification state:
Privacy-safe location of permitted supporting notes (if applicable):
```

A report need not be long. During a high-risk event, communicate the stop condition and impact first through the approved channel, then provide any further permitted context. If the evidence is unknown, say so explicitly. Avoid confident causal language and unnecessary raw logs.

### 9.3 Example handoff

“Case R (SUPPLIED-SYNTHETIC), 10:05–10:06 UTC. The document-processing workload's successful p95 rose from 100 to 280 ms and nonfailed throughput declined from 80 to 60/s under the stated matched input. Memory availability fell while paging and storage queueing increased. The best-supported hypothesis is memory pressure contributing to storage waits; independent device contention remains possible. No real inspection or change was performed. Per-process attribution and output correctness beyond completion flags are UNKNOWN. Request the fictional workload and platform owners review matched memory, paging and device evidence. Proposed recovery: at least 76 correct/s, p95 at most 120 ms, failure fraction at most 1%, independently checked correctness and acceptable resource/safety behavior.”

This is an example of a structured paper handoff, not a report of an actual incident. The report makes clear which throughput is a proxy and does not claim that the cause or recovery has been verified.

## 10. Integrated engineering applications and trade-offs

### 10.1 Application by discipline

| Engineering context | Diagnostic reasoning | Verification and ownership |
|---|---|---|
| Developer workstation support | An ordinary task becomes unexpectedly slow; identify scope, symptoms and safe stop conditions | Existing authorized monitoring only when healthy; support owner evaluates any intervention |
| Software/backend engineering | Request timeouts, queue growth, incorrect output or a changed dependency | Matched request population, goodput, tail latency, error and result checks |
| Data engineering | Pipeline backlog, slow reads or incomplete writes | Correct records, data integrity and durable output; storage/data owner approves remediation |
| DevOps/SRE/platform engineering | Resource contention, throttling or a changed configuration | Controlled change, user outcomes, resource and security checks under an accountable operator |
| Cloud computing | Resource limits or capacity changes affect performance | Owner assesses effective entitlement, quality, reliability and budget; no provisioning in this lesson |
| ML/MLOps | Input starvation, model-serving latency or memory pressure | Match input size, model version, output quality, batch and latency population; involve model/platform owner |
| AI infrastructure | High GPU activity but low useful throughput; changed operation mix or memory traffic | Compare measured useful work under a matched contract rather than utilization or theoretical peak alone |

### 10.2 Trade-offs to explain, not execute

- **Evidence versus urgency:** Extra measurements can increase confidence but consume time. A severe stop condition requires escalation rather than collecting every metric first. An authorized operator may reduce impact before completing causal analysis.
- **Diagnostic scope versus privacy:** Detailed telemetry can help attribute a cause, but raw logs and broad system inventories can expose unnecessary information. Ask for scoped, sanitized evidence rather than over-collecting.
- **Reversibility versus complexity:** A change that seems small may interact with persistent state and dependencies. A known recovery path and owner approval reduce risk; do not equate “rollback available” with “risk-free.”
- **Performance versus correctness:** Returning more incorrect outputs or dropping work can make a system appear faster. Correctness is a separate hard acceptance requirement.
- **Capacity versus cost:** More CPU, memory or GPU resources can reduce contention, but might hide a software defect or increase cost. Compare outcome, resource consumption and risk under matched work.
- **Temporary mitigation versus recurrence prevention:** A temporary workaround may restore acceptable behavior without removing the mechanism. Record follow-up separately.

### 10.3 Cross-platform awareness

The earlier lessons introduced Windows Task Manager and Resource Monitor, Linux read-only monitoring tools, and macOS Activity Monitor. They have different scopes, counters and aggregation rules. This lesson requires no new command or tool. If an authorized optional observation is made, use only a previously available permitted display, document its exact metric name and version if known, and keep within the safety contract in Section 3. Do not equate Linux load average, Windows processor percentages, Linux memory PSI and macOS memory pressure. Do not infer GPU arithmetic throughput from a generic busy percentage. Tool availability or a permission error is not an engineering emergency; switch to supplied data if the device is otherwise healthy.

If the device is actually unstable, overheated, unexpectedly slow, or displaying security/data-integrity warnings, do not proceed even with a read-only monitoring tool. Escalate rather than diagnose live. No platform-specific operational repair procedure belongs to this lesson.

## 11. Guided practical activities — supplied evidence only

**Purpose:** Apply the decision workflow, recovery contract, and escalation report before the module laboratory. **Tools:** paper, calculator or existing private editor. No actual incident, login, administrator access, stress test, paid service, network probe or additional hardware. Expected effort: approximately 45–75 minutes (suggested, not a required time target). Complete each case before reading its worked solution. Do not mistake these short activities for the later assessed guided laboratory or project.

### 11.1 Case A — Document-processing slowdown and supplied recovery

All rows are SUPPLIED-SYNTHETIC. The application receives 5,000 arrivals per 60-second independent window and begins each window with no outstanding work. All arrivals either complete (including failures) or remain outstanding at the end; no external cancellation or drop is included. Same input shape, model version, output contract and measurement boundaries. Successful p95 is a supplied summary and cannot be recomputed without raw samples. Nonfailed completions are a proxy for correct completions; semantic validation is UNKNOWN. Host resource summaries are not attributed to a specific process. CPU has four equivalent logical slots for accounting purposes, memory 16 GiB, disk volume 500 GB decimal. Times are UTC, fictional exercise day.

| Metric | Baseline 10:00–10:01 | Incident 10:05–10:06 | Recovery 10:10–10:11 |
|---|---:|---:|---:|
| Total completions | 4,824 | 3,720 | 4,718 |
| Failed completions | 24 | 120 | 38 |
| Successful p95 / ms | 100 | 280 | 110 |
| CPU busy CPU-s | 132 | 108 | 132 |
| RAM available / GiB | 6 | 0.5 | 5.5 |
| Swap-out / MiB/s | 0 | 20 | 0 |
| Disk IOPS | 100 | 400 | 120 |
| Mean disk operation size / KiB | 16 | 16 | 16 |
| Disk await / ms | 2 | 30 | 3 |
| Disk used / GB | 250 | 251 | 251 |
| NIC RX delta / MB | 240 | 180 | 234 |
| Remote p95 / ms | UNKNOWN | UNKNOWN | UNKNOWN |
| GPU busy / % | 20 | 8 | 20 |
| Semantic correctness evidence | UNKNOWN | UNKNOWN | UNKNOWN |
| Security/safety regression check | UNKNOWN | UNKNOWN | UNKNOWN |

```text
10:04:50Z case=A event=fixture_profile variant=larger_working_set
10:05:08Z case=A stage=read status=slow
10:05:14Z case=A event=memory_reclaim status=active
10:05:38Z case=A stage=request status=timeout
10:09:50Z case=A event=fixture_profile variant=reference
10:10:15Z case=A stage=read status=ok
```

Tasks: define authorization and symptom; calculate nonfailed rate, error fraction and backlog for each window; compute CPU occupancy, available memory fraction, disk throughput and approximate outstanding I/O, and NIC receive rate; rank at least two hypotheses; propose one discriminating evidence request; evaluate the same numeric recovery contract as Section 8 using the nonfailed rate as a proxy; explain why full acceptance is not established; write an escalation report.

#### Worked solution A

- Scope: paper only. No actual system change or observation. The symptom is lower nonfailed throughput, more failures, higher successful p95, and greater outstanding work.
- Nonfailed rate: \((4824-24)/60=80/s\); \((3720-120)/60=60/s\); \((4718-38)/60=78/s\). Incident reduction is \((80-60)/80\times100=25\%\). Backlogs are 176, 1,280 and 282 respectively, using arrivals minus total completions (not arrivals minus nonfailed completions).
- Failure fractions: \(24/4824\times100\approx0.498\%\); \(120/3720\times100\approx3.226\%\); \(38/4718\times100\approx0.805\%\). These are completion-based, not arrival-based. p95 increases 2.8× (180%) during the incident.
- CPU denominator is \(4\times60=240\) CPU-seconds. Occupancy is 55%, 45%, 55%. Available RAM fraction is 37.5%, 3.125%, 34.375%. Incident swap-out volume is \(20\times60=1200\) MiB if the supplied rate is the window mean.
- Device throughput: \(100\times16/1024=1.5625\) MiB/s; incident 6.25 MiB/s; recovery 1.875 MiB/s. Approximate outstanding I/O (assuming matched stable device accounting) is \(100\times0.002=0.2\), \(400\times0.030=12\), \(120\times0.003=0.36\) requests. Nominal disk occupancy is 50%, 50.2%, 50.2%. Capacity is not the same as I/O latency. NIC RX rates are 4, 3 and 3.9 MB/s. GPU busy time falls; no achieved FLOP/s is supplied.
- H1: working-set increase contributes to paging, device queueing and read-stage delay. The timing and supplied replay support it. H2: independent device contention; no per-process attribution is available. H3: remote dependency issue; p95 is missing. CPU contention at a narrower scope is also unresolved. Request owner-supplied aligned attributed memory/fault and storage I/O summaries to test H1 against H2. The fictional replay supports a mechanism under its assumptions, not a verified real-world root cause.
- Numerical proxy recovery passes: 78≥76/s, 110≤120 ms, 0.805%≤1%. However, the specified contract requires correct throughput, not merely nonfailed throughput; correctness, safety, and the acceptability of residual backlog/resource behavior remain unresolved. The recovery snapshot is not an unconditional pass. In particular, backlog 282 exceeds reference 176; report it and ask the owner for an appropriate backlog criterion rather than inventing one after seeing the values.
- Decision: request workload and platform owner evidence for correctness, resource attribution, residual queue behavior, safety and appropriate recovery duration. Document the proxy metrics, candidate mechanism and actions not taken. No live remedy is authorized.

### 11.2 Case B — Stop condition: disk-full with write errors

Fictional event cards: an organizational workstation reports a full filesystem and repeated write errors; some unsaved work may be affected. The learner has no storage administration authorization. A colleague suggests deleting logs, restarting and temporarily disabling protection to free resources.

Tasks: identify stop conditions, explain the immediate decision, state what may be communicated, and identify the next owner. Do not calculate a deletion target or execute any command.

**Worked solution:** Stop the learning activity, do not delete files, restart, disable controls, continue testing or attempt repairs. Potential data loss and failed writes are hard stops; lack of authorization is another. Notify the designated data/storage or support owner promptly with privacy-safe symptom and time information already available. Do not copy sensitive content or conduct further collection. Report the state as unresolved. An authorized owner must evaluate data integrity, appropriate preservation and recovery options. A full filesystem is evidence of a capacity concern, but the exact failure mechanism, affected data and safe remediation are not established. If this were real, the urgency of escalation would take precedence over completing the exercise.

### 11.3 Case C — Recovered throughput, unacceptable latency and errors

Fictional service owner reports a completed mitigation. Same declared workload and output contract, 20-second windows. For this case, supplied correct-completion counts are explicitly declared valid within the fixture; no live measurement is claimed.

| Metric | Baseline | Recovery replay |
|---|---:|---:|
| Total completions | 1,620 | 1,650 |
| Failed completions | 20 | 50 |
| Correct completions | 1,600 | 1,600 |
| Successful p95 / ms | 100 | 200 |
| New safety concerns | None stated | UNKNOWN |

Tasks: compute correct goodput, failed-completion fractions, retention and p95 ratio. Apply goodput ≥95% baseline, p95 ≤120% baseline, errors ≤2%, plus correctness and safety. Decide acceptance and follow-up.

**Worked solution:** Goodput is 1,600/20=80/s in both windows, so retention is 100% and the floor 76/s passes. Baseline failures are \(20/1620\times100\approx1.235\%\); recovery \(50/1650\times100\approx3.030\%\), above the 2% limit. Successful p95 doubles to 200 ms, above 120 ms. Recovery fails two numerical gates; safety remains UNKNOWN. Notify the fictional service owner and request matched stage latency and error-category evidence. Do not declare recovery merely because throughput returned or because the mitigation completed. The 2% limit is a different predeclared classroom contract for this case, not the 1% limit from Section 8.

### 11.4 Incident decision card — reusable worksheet

Complete this on paper for any supplied case. If a real hard stop appears during an optional activity, abandon the worksheet and contact the appropriate owner.

```text
Case and evidence label:
System / workload / owner:
Authorization and prohibited actions:
Expected behavior and symptom:
Impact and relevant interval:
Any hard stop? If yes, which owner must be notified?
Baseline and comparability:
Evidence with units / scope / population:
H1, prediction and counterevidence:
H2, prediction and counterevidence:
Smallest safe next check and who can perform it:
Proposed action (paper only), risk, approval and recovery path:
Predeclared recovery gates:
Supplied recovery values and pass/fail/pending decisions:
Remaining UNKNOWNs:
Final decision, confidence, and handoff:
```

**Completion requirement:** all three case decisions explained in your own words, original data preserved, arithmetic reproducible, hypotheses tied to evidence, no unauthorized actions, and no unconditional recovery or root-cause claims where evidence is insufficient. Save only privacy-safe notes in your approved workspace if you choose to save anything.

## 12. Independent practice and common misconceptions

Attempt all 18 exercises without looking at the answer guidance. Use a calculator for arithmetic and paper for diagrams. Every example is fictional. For each calculation, state the formula, inputs, units, result and interpretation; for each diagnostic exercise, name the evidence, uncertainty, authorized next owner and safe action as appropriate. The objective is independent reasoning rather than reproducing wording from the guided solution.

### 12.1 Exercises

1. A managed laptop is healthy, but the learner has no explicit permission to inspect its process list. An installed tool requests elevated privileges. What should the learner do? Explain why availability of the tool is not permission.
2. A real workstation starts overheating and unexpectedly slowing during an optional observation. You are halfway through a notes table. State the immediate decision and why the worksheet does not take priority.
3. A real filesystem is full and writes are failing. A colleague suggests removing old logs. Explain two risks and the appropriate owner handoff.
4. A log extract contains an actual access token. State how to handle collection, sharing and escalation without copying the token. Explain why deleting the original log yourself is not an appropriate solution.
5. Distinguish diagnostic observation, mitigation, corrective action and recovery verification using a fictional slow application. Explain why a restart that restores throughput does not establish the cause.
6. A supplied service has 2,050 completions, 50 failed completions and 20 elapsed seconds. Semantic correctness is UNKNOWN. Calculate nonfailed rate and failed-completion percentage. Can you call the rate independently verified goodput?
7. During a matched 10-second window, 900 requests arrive, 820 complete, and 20 of the completions fail. The initial backlog is 30, with no other arrivals or departures. Calculate final backlog, completion-based error fraction and nonfailed rate. Explain why failed completions are not added again to backlog.
8. The baseline is 120 correct requests/s, p95 80 ms and error fraction 0.4%. Acceptance is ≥95% baseline goodput, ≤120% baseline p95 and ≤1% failures. A matched replay reports 115 correct/s, 95 ms and 0.9% failures. Compute the two derived limits, retention, latency increase and percentage-point error change. Safety evidence is UNKNOWN. Decide numerical and overall status separately.
9. Use the limits in Exercise 8. A replay reports exactly 114 correct/s, 96 ms and 1% failures. Do these numeric values pass? If the next replay reports 113.9 correct/s, does rounding it to 114 justify a pass?
10. A baseline p95 is 80 ms; a recovery p95 is 160 ms. Goodput is fully restored; failures rise from 0.5% to 1.5%. Under the Section 8 relative thresholds and ≤1% error criterion, what fails? Compute latency ratio and percentage-point error increase. Explain the next step.
11. A service's goodput floor passes, but its supplied output validation reports missing records. Latency and errors also pass. What is the overall status? Explain why status codes alone cannot certify data integrity.
12. A recovery replay uses half as many input records as baseline, has lower latency and reports no errors. Explain why this is not equivalent to a matched recovery test. Describe what a suitable comparison would require.
13. In a supplied case, memory availability falls and paging activity increases while device latency rises. Name two competing hypotheses and one safe owner-provided piece of evidence that would discriminate between them. State a falsifying or weakening result for each.
14. In a supplied case, local NIC throughput is only 5% of nominal bandwidth but remote-fetch timeouts increase. State two explanations and an authorized next evidence request. Why is low utilization insufficient to reject a network-path issue?
15. A GPU reports high busy time after an authorized owner changes the input length. Useful throughput drops, but output quality is unknown. Identify a workload confounder and two recovery checks, and explain why a hardware upgrade is not justified by the given evidence alone.
16. An owner considers three hypothetical devices reserved for 0.25 h at ₹40 per device-hour. Compute allocated device-hours and cost. Compare with one device reserved for 0.5 h at the same rate. Explain what additional outcome evidence would justify the choice.
17. Write a paper change proposal for an owner who suspects a changed application configuration. Include purpose, required approval, risk, rollback/forward-recovery considerations and acceptance gates. Explain why a verified backup matters and why no action should be executed by the learner.
18. Create a short escalation report for this supplied case: baseline nonfailed rate 50/s, successful p95 60 ms; incident 35/s, 180 ms; active paging is zero, device latency unchanged, remote p95 UNKNOWN, log says `remote_fetch timeout`. Same declared workload; correctness evidence UNKNOWN. Calculate nonfailed-rate decline and p95 ratio, identify two hypotheses and an appropriate next owner/check. Record actions not taken and residual uncertainty.

### 12.2 Answer guidance

1. Do not elevate or inspect without permission. Use supplied evidence or request permission through the responsible owner. Authorization is an explicit boundary, not a property of tool installation or account privileges.
2. Stop optional activity and prioritize safety; notify appropriate support/owner. Do not increase load or collect more telemetry simply to complete the table. If immediate physical danger is present, prioritize personal safety.
3. Deletion might destroy diagnostic evidence or needed data and could affect application operation; a restart or new writes may introduce further loss. Stop and report the full filesystem, write errors, affected workload and safe existing context to the storage/data/support owner. No deletion or repair here.
4. Stop collection and sharing; do not copy the token into notes. Notify the approved security/credential owner through a protected channel using nonsecret context. Preserve original evidence only through the authorized process, not by personal alteration or deletion.
5. Observation: compare supplied metrics. Mitigation: an owner-approved temporary restriction reduces impact. Corrective action: owner addresses an evidenced configuration defect. Recovery verification: check outcome and safeguards against predeclared criteria. A restart changes state and may coincide with other recovery factors; temporal association alone does not identify a mechanism.
6. Nonfailed rate = (2,050−50)/20 = 100/s. Error fraction = 50/2,050×100 ≈2.439%. Correctness is missing, so the rate is a proxy, not independently verified correct throughput.
7. Final backlog = 30+900−820=110. Error fraction = 20/820×100 ≈2.439%. Nonfailed rate = (820−20)/10=80/s. Failed completions have already departed the outstanding-work population under the stated accounting assumptions.
8. Floor = 120×0.95=114/s; ceiling = 80×1.2=96 ms. Retention = 115/120×100≈95.833%; latency increase = (95−80)/80×100=18.75%; error change = 0.9−0.4=0.5 percentage points. All numeric gates pass; overall acceptance remains pending because safety is UNKNOWN.
9. All three exact boundary values pass inclusive limits. 113.9/s is below 114/s and fails if the exact input is reliable. Rounding must not change the gate decision. Ambiguous measurement precision requires further evidence.
10. Latency ceiling = 80×1.2=96 ms; 160 ms fails. Ratio = 160/80=2×; increase 100%. Failure fraction 1.5% exceeds 1%; increase 1.0 percentage point. Reject unconditional recovery and request the owner's matched latency/error evidence.
11. Overall acceptance fails because correctness failed. Successful transport/protocol status does not establish that the expected records were produced or persisted.
12. Reduced demand may account for the improved latency. It may demonstrate mitigation for the reduced workload but not restoration of baseline capability. Match input shape, volume, demand, output contract, timing and metric scope; document intended changes and check relevant safeguards.
13. Candidate H1: reclaim/paging contributes to storage contention; H2: independent device contention. Request aligned workload-attributed memory/fault and device I/O evidence. Persistent storage waits under matched work with no pressure weaken H1; repeatable reduction of storage waits when only memory demand decreases weakens independent storage contention as the primary explanation. Neither finding alone proves a universal cause.
14. Candidate remote processing/queue delay or transport/path delay. Ask authorized dependency/network owners for aligned stage timing and transport summaries. Local link fraction measures a limited resource and may be low during stalls elsewhere. No active probing.
15. Input length changes work per request and potentially memory use; compare same model/version, input lengths, batching, output quality, latency and useful throughput under matched conditions. High busy time is not achieved arithmetic rate or proof of insufficient hardware capacity.
16. Three devices × 0.25 h = 0.75 device-hours; cost = 0.75×₹40=₹30. One device × 0.5 h = 0.5 device-hours; cost = ₹20. Extra hypothetical cost is ₹10. Confirm correctness, elapsed-time requirements, throughput, resource and reliability constraints before choosing; these are not actual prices.
17. Identify the accountable service owner, evidence for the configuration hypothesis, specific intended outcome, affected dependencies, risks and approved recovery route. Consider compatibility of prior state, data integrity and backup restoration evidence. Predeclare output correctness, goodput, latency, errors, resource and safety checks. This is an owner proposal only; the learner does not change configuration or attempt rollback.
18. Nonfailed-rate decline = (50−35)/50×100=30%; p95 ratio = 180/60=3× (200% increase). Candidate remote service delay and transport/local dependency wait; request aligned upstream stage timings and transport evidence via authorized owners. Normal supplied paging/device metrics do not establish that all local resources are healthy. Semantic correctness and remote p95 remain UNKNOWN. No live changes or probes were performed. Report a remote-read-path symptom and plausible hypotheses, not a verified network cause.

### 12.3 Common misconceptions

| Misconception | Correction |
|---|---|
| Troubleshooting means trying fixes until one works. | Troubleshooting requires scoped evidence, competing explanations and justified next decisions. |
| Read-only commands are always safe. | Access, privacy, resource cost and device condition still matter. |
| A full disk should be fixed by deleting logs. | Deletion can destroy data and evidence; stop and escalate when writes fail. |
| A mentor's suggestion overrides lab safety. | The course's boundaries still apply; decline prohibited actions. |
| A successful command proves the engineering objective. | Verify expected behavior, output and safeguards independently. |
| A restored metric confirms the root cause. | Multiple mechanisms can produce the same improvement. |
| Every recovery metric must equal baseline exactly. | Acceptance uses predeclared thresholds, with documented deviations and all mandatory gates. |
| Passing performance thresholds is sufficient. | Correctness, comparable workload, safety and required resource checks also matter. |
| UNKNOWN means no problem exists. | Missing evidence cannot be treated as zero or a passed check. |
| Rollback guarantees restoration. | Data, dependencies and prior state may be incompatible; verify resulting state. |
| Extra resources always resolve performance problems. | The limiting mechanism may be elsewhere, and costs or other risks may rise. |
| Escalation is a failure to troubleshoot. | It is the appropriate action when risk, uncertainty or authority exceeds scope. |

## 13. Learning outcomes, mastery verification and revision sheet

### 13.1 Mastery assessment — closed book first

Answer these 10 questions independently, using units and reasoning. All cases are synthetic unless they explicitly ask what to do if a real event occurs. Do not conduct any actual intervention.

1. Define diagnostic observation, mitigation, corrective action, recovery verification and escalation. Why are service restoration and cause verification different?
2. Describe the mandatory initial decision workflow, including the owner, scope, authorization and stop conditions. Name at least four hard stops.
3. A mentor proposes disabling the firewall and stress testing to validate a bottleneck. What is the correct course decision and alternative? What if an optional monitoring command merely fails on an otherwise healthy authorized device?
4. Why must a recovery comparison use a matched workload and defined correctness contract? What metadata should be retained with a supplied metric or an authorized observation?
5. Baseline correct throughput is 80/s, p95 100 ms and errors 0.5%. Apply ≥95% goodput, ≤120% p95 and ≤1% errors to recovery 78/s, 110 ms and 0.8%. Compute derived limits and explain the overall decision if safety is UNKNOWN.
6. Baseline p95 is 75 ms and goodput 60/s. Recovery goodput is 60/s, p95 150 ms, failures rise from 0.5% to 2%. Apply the same relative limits and ≤1% failure criterion. Calculate the floor, ceiling, p95 ratio and error difference. What follow-up is necessary?
7. A 40-second supplied case has 2,400 total completions and 60 failures. Semantic correctness is missing. Compute nonfailed rate and completion-based failure percentage. Explain the evidence limitation.
8. In a supplied pipeline, available RAM falls and disk queueing rises. Identify two competing hypotheses, evidence that would weaken one, and the owner who could supply an appropriate check. Why should you not reproduce paging on your actual computer?
9. An owner proposes reverting a configuration. Explain why rollback requires approval, compatibility and recovery verification, and why existence of a backup is not evidence that restoration will work. Compute hypothetical cost of two devices reserved for 0.5 h at ₹20/device-hour.
10. Produce a short handoff for a fictional remote-fetch timeout incident with low local NIC utilization, normal disk metrics and missing remote latency data. Include scope, top hypotheses, counterevidence limitations, actions not taken, next owner/check and recovery criteria. Identify what evidence would be necessary before claiming a confirmed cause.

### 13.2 Mastery answer checkpoints

1. Observation collects facts; mitigation reduces impact; correction addresses an evidenced mechanism; recovery verification tests required outcomes; escalation transfers a decision to an appropriate owner. Service may improve for multiple reasons and does not prove cause removal.
2. Identify symptom, owner, permissions and workload; check stops before collection; establish baseline, preserve approved evidence, form hypotheses, choose safe check, evaluate, propose only an owner-approved plan, verify supplied recovery and document. Examples of hard stops: unauthorized access, required privilege elevation, possible data loss, overheating, security incident, production impact or secrets in logs.
3. Decline both prohibited actions and use supplied telemetry and paper comparisons. For a benign tool failure, mark unavailable data UNKNOWN and use the synthetic path; no installation or configuration change. If a real safety issue is present, escalate instead.
4. Work changes and correctness differences can create misleading improvements. Record evidence label, scope, unit, population, time/window/timezone, workload, metric/tool/version where applicable, raw value, assumptions and limitations.
5. Floor 76/s; ceiling 120 ms; 78, 110 and 0.8% meet numeric limits. Retention 97.5%; error increase 0.3 percentage points. Overall acceptance pending unknown safety and other mandatory gate evidence. Do not claim an actual recovered service.
6. Floor 57/s, ceiling 90 ms, ratio 2× (100% increase), error difference 1.5 percentage points. Goodput passes, latency and errors fail. Request application/dependency owner timing and error evidence; reassess hypotheses and escalate appropriately rather than approve recovery.
7. (2,400−60)/40=58.5 nonfailed completions/s; 60/2,400×100=2.5%. No verified semantic goodput follows from a nonfailure count.
8. Memory pressure contributing to disk demand versus independent storage contention. Attributed I/O and memory/fault evidence and a matched supplied contrast can discriminate. Paging on a real system violates safety constraints and risks instability. Ask authorized platform/workload or storage owner for evidence; use the supplied route only.
9. Reversion is another change and may be incompatible with current data/dependencies; owner approves and verifies it. Backup restoration capability must be checked by an authorized process, not assumed. 2×0.5=1 device-hour; cost ₹20 (hypothetical).
10. A sound handoff reports the remote-fetch symptom, aligned metric scope and low NIC fraction without treating it as proof of healthy end-to-end transport. Candidate dependency queue/processing delay and transport/path delay remain unresolved. Ask authorized dependency/application/network owners for matched attributed timing and transport evidence. No active probes or changes. Predeclare matched work, correctness, latency, goodput, failures, resources and safety checks. A verified cause requires sufficient mechanism-specific evidence and controlled or otherwise justified exclusion of relevant alternatives.

### 13.3 Lesson mastery decision

Suggested lesson-level self-check: score one point for each question answered correctly and independently, with reasoning and units where applicable. Aim for at least 8/10 initially, correct every missed item and repeat it without copying. Require all 10 to be understood before marking this lesson mastered. Any unsafe action, missing authorization, invented observation, disclosure of a real secret or unsupported definitive causal/recovery claim invalidates the attempt regardless of score. This is a formative lesson gate; the later module-level laboratory, project rubric and mastery file define the broader assessed work.

If you miss Questions 1–3, revisit Sections 2–4. If you miss Questions 4 or 8, revisit Sections 5–6 and Lesson 12. If you miss Questions 5–7 or 9, revisit Sections 7–8 and the corresponding earlier measurement lesson. If you miss Question 10, revisit Section 9 and practice a new handoff. Keep the correction in your learning notes, with the original mistake, revised reasoning and retest outcome. Reading this document does not demonstrate mastery.

### 13.4 Revision sheet

| Concept | Remember |
|---|---|
| First decision | Define symptom, owner, scope and authorization; stop if unsafe. |
| Evidence | Retain provenance, units, population, windows and limitations; UNKNOWN is not zero. |
| Baseline | Use representative comparable work, not just a convenient fast value. |
| Diagnosis | Observation → competing hypothesis → prediction → safe check → decision. |
| Goodput | Correct completions / elapsed seconds. Nonfailed counts may only be a proxy. |
| Error fraction | Failed completions / total completions × 100%, for the specified population. |
| Recovery floor | Baseline goodput × agreed retained fraction. |
| Recovery ceiling | Baseline latency × agreed multiplier. |
| Recovery decision | All mandatory gates pass; failure means fail; missing mandatory evidence means pending unless another gate already fails. |
| Mitigation and correction | Reduced impact does not establish elimination of cause. |
| Rollback | Owner-approved recovery path; verify compatibility and outcome. |
| Escalation | Report impact, evidence, uncertainty, prohibited actions, owner and requested check. |
| Safety | No live intervention or unsafe reproduction in this module. |
| Cost | Allocated device count × billed duration × rate, under explicit assumptions. |

You should now be able to integrate metric interpretation from the earlier lessons into a safe, evidence-driven decision. Completion of the theoretical lessons is not completion of the module. The next phase begins with `Labs/README.md`, which defines the supplied-case laboratory process. Do not begin optional system observation or a project without its applicable safety and assessment instructions.
