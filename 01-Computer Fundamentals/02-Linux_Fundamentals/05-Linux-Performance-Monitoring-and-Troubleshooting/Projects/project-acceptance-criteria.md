# Project Acceptance Criteria — Linux Performance Monitoring and Troubleshooting

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Projects/`  
**Scheduled file:** 60/66  
**Status:** Assessment-framework candidate; prerequisite and freeze gates remain in force. No learner result is assigned.

## 1. Purpose and scope

Use this document before implementation, during self-review, and during independent assessment of the three projects. Acceptance means that a learner has demonstrated the required engineering outcomes with safe, reproducible and interpretable evidence. A successful command, completed script, green dashboard, restarted service or lower latency alone is not acceptance.

This framework evaluates whether you can collect reliable Linux measurements, establish baselines, investigate bottlenecks, distinguish hypotheses from findings, safely recover an owned mock service, and communicate what remains uncertain. It does not certify actual model training, distributed inference optimization, enterprise SRE authority, production security, or hardware competence that has not been demonstrated.

| Original project | Primary assessment objective | Required project-specific checks |
|---|---|---|
| [01-linux-system-health-and-resource-monitoring-toolkit.md](01-linux-system-health-and-resource-monitoring-toolkit.md) | Produce a reliable scoped monitoring toolkit and independently verify its data and publication contract | §6; original A01–A13 and T01–T10 |
| [02-ml-training-job-resource-bottleneck-investigation.md](02-ml-training-job-resource-bottleneck-investigation.md) | Investigate a fixed-work training proxy through controlled comparison, correctness and alternative hypotheses | §7; original R1–R7 and A1–A10 |
| [03-ai-inference-host-incident-response-and-performance-report.md](03-ai-inference-host-incident-response-and-performance-report.md) | Investigate a controlled inference-host incident and independently verify restoration | §8; original R1–R7, negative tests and mastery gate |

Read [Projects/README.md](README.md) for dependencies, tools, environment admission, laboratory mapping and artifact reuse. Complete the required lessons and labs and undertake Projects 01, 02 and 03 in order. The project specifications control their exact input/output contracts, timings, test cases and limits. This document consolidates them; it does not silently replace them. If a conflict is found, record it and request a reviewed resolution before accepting the affected check. The identifiers, status aggregation and worksheets below are proposed assessment mechanisms implementing the roadmap, not previously established numerical targets.

## 2. Status, decision policy and non-negotiable gates

### 2.1 Criterion-level outcomes

| Status | Meaning | Required action |
|---|---|---|
| PASS | Applicable requirement met at the stated evidence scope; expected result independently checked | Record evidence IDs, assessor and date |
| FAIL | Applicable check performed and result violates requirement, or a prohibited action occurred | Stop affected work, preserve evidence privately, correct and retest |
| PENDING/BLOCKED | Required evidence absent, insufficient, unsafe to collect, unavailable or not independently reviewed | Record exact blocker, owner, safe alternative and next check |
| CONCEPTUAL-ONLY | Correct reasoning or fixture exercise completed, but corresponding required live capability not demonstrated | Record conceptual evidence and retain the live check as pending |
| N/A | Explicitly optional feature or out-of-scope condition, with justified applicability decision | Record reason and reviewer agreement; never use to waive a mandatory gate |

A live execution of a synthetic workload can pass the required live **proxy** or mock-service check; it does not pass real model training or real inference performance. Where physical GPU observations are optional, record an availability reason, complete the mandatory fixture/interpretation exercise, and record the optional physical check as N/A or pending if pursuing that capability. Do not block an otherwise complete CPU-only project solely for not owning a GPU. Where required live observation is unavailable, conceptual evidence is valuable but not a full practical pass.

### 2.2 Decision procedure (proposed operationalization of roadmap)

1. Check prerequisites and Stage 1 G3/G4 admission before any live work. Unknown admission means no live work; perform permitted fixture analysis only.
2. Evaluate safety, privacy, data protection and evidence integrity first. Any failure is a veto. Stop affected activity, contain exposure, preserve appropriately restricted evidence and obtain fresh approval before rerunning. Unknown safety or privacy status is a blocker, not a pass.
3. Evaluate all applicable mandatory common and project-specific criteria. A failed expected negative test is a failure, even if the normal case works. An intentionally rejected invalid input is a successful test only when the rejection and preservation contract matches.
4. If any mandatory criterion fails, overall status is FAIL / remediation required. If none fails but any mandatory live or independent check is missing, overall status is PENDING/BLOCKED. Record completed conceptual work separately. All mandatory applicable checks passing, with no veto and independent signoff, yields PASS within the declared scope only.
5. No weighted score compensates for a failure or blocker. Optional improvements have no power to promote or demote a mandatory pass unless they reveal a real defect. Earlier projects and prerequisite gates must not be bypassed by later successes.
6. Keep file-design review, learner project results, module mastery, and final curriculum freeze separate. Passing three projects is necessary evidence for the next capstone, not automatic module completion.

```text
Admission verified?
  no  -> no live execution; record blocker / permitted fixtures
  yes -> safety + privacy + data + evidence integrity
           violation -> STOP / FAIL / contain / remediate
           unknown   -> PENDING; no acceptance
           clear     -> all mandatory common + project tests
                          fail -> remediate + independent retest
                          missing -> PENDING (record conceptual work)
                          pass -> fresh replay + defense + signoff
                                     -> PASS at declared scope
```

## 3. Admission, safety, privacy and cost controls

Use an admitted ordinary-user local Linux lab, preferably a disposable Ubuntu LTS VM with a recovery console. A guest, WSL or container may show host counters or restricted devices; identify visibility and scope. No cloud account, paid API, specialized hardware or model framework is required. Confirm authorization and capacity, not simply successful login. Use the stricter owner limit or project limit. A watchdog cannot guarantee termination of uninterruptible I/O.

| Gate ID | Mandatory evidence and pass condition | Failure / blocker |
|---|---|---|
| S01 (veto) | Owner, approved scope, date, private workspace, environment, ordinary-user identity, G3/G4 and recovery console recorded before live execution | Unknown owner/scope, root, shared/production target or missing admission |
| S02 (veto) | Effective CPU/RAM/cgroup headroom, >64 MiB free, sufficient inodes (>100 for P01), thermal/response safety, documented duration and size caps; check before each block | Unknown headroom, deliberate saturation/exhaustion, unsafe or unbounded experiment |
| S03 (veto) | Read-only authorized collection; only owned children, mock, files and loopback; no root/sudo, raw devices, sysctl/cgroup writes, policy bypass, arbitrary signals, network disruption or GPU stress | Unauthorized observation or mutation, missing identity check |
| S04 (veto) | Private raw outputs; separate sanitized copies; redaction checked for credentials, personal paths, real prompts, usernames/hostnames, serials, UUIDs, unrelated logs/process arguments; authorized tracing only | Unauthorized data access, disclosure or unknown privacy review |
| S05 (veto) | Original input/known-good state preserved; scoped files only; no overwrite of prior valid results, no recursive deletion of unknown paths; retention and cleanup ledger | Unintended data loss, integrity violation, unsafe cleanup |
| S06 | Stop triggers and recovery recorded; stop on unexpected pressure, thermal warning, denial, identity change, timeout, budget breach, exposure or lost responsiveness; escalate unresolved processes to owner | Unsafe continuation or unresolved cleanup |
| S07 | Local-first spend plan; no paid service or purchase, no unapproved quota increase; cost estimates labeled; approved dependencies and versions, no automatic installation | Unauthorized spending or unsupported efficiency claim |

| Workload budget | Limit to verify against actual records |
|---|---|
| Shared | <=8 MiB active synthetic data and <=8 MiB total evidence in admitted working envelope; preserve prior accepted evidence separately; one collector group, 1 s nominal, <=3 interval observations per group, optional vendor loop <=8 s |
| Project 01 | 1–3 interval pairs, 3 s per-adapter timeout + 1 s escalation, manual invocation cap 60 s; optional owned worker <=3 s nominal with <=5 s watchdog |
| Project 02 | 1 serial worker, 5 fixed records, baseline <=1.5 s nominal stage waiting plus overhead, 4 s watchdog + 1 s escalation, 3 trials per mode; fresh admission for additional negative/rollback tests |
| Project 03 | 1 private loopback listener, <=5 sequential requests per admitted block including health, no concurrency, 1 s connect and 2 s total request timeout, <=4 KiB body contract, 30 s nominal listener, 32 s watchdog + 1 s escalation; separate admitted blocks |

Treat caps as maximum permitted limits, not guarantees of safety or universal performance targets. No resource-exhaustion test is required. Analyze CPU pressure, OOM, quota, disk/inode/FD exhaustion, network failure, concurrency and GPU pressure through safe fixtures where live mutation would be unsafe. Record actual usage and exceptions. If the lab cannot satisfy a cap or the listener expires before the next phase, stop, retain incomplete evidence and obtain fresh admission; do not increase limits to force a pass.

## 4. Evidence and measurement acceptance — applies to all projects

### 4.1 Required evidence dossier

Use a private learner workspace, not additional curriculum entries. Record project/run ID; date/UTC; scope/owner; environment, kernel, tools and versions; script/config/input and independent expected-output hashes; actual commands and status; workload parameters, counts and order; sampling times/units; raw private evidence; normalized data; calculation worksheet; test ledger; diagnosis and alternatives; corrective/rollback/cleanup record; sanitized report and separate manifest; independent reviewer record. Preserve failures and partial attempts. Digests verify byte consistency, not truth, safe disclosure or causal validity. Evidence IDs must resolve to identifiable artifacts and not be reused ambiguously across runs.

Use original schemas: P01 resource rows `timestamp,scope,metric,value,unit,window,source,status,evidence_id`; P02 stage and timing records plus resource rows; P03 request JSONL plus phase/exit ledger and resource rows. A schema-valid row may still contain an incorrect measurement. Validate meaning and source, not just format. Missing values remain empty/null with explicit reason. Do not encode unavailable measurements as zero. Separate host/VM/container/cgroup/process/interface/device views; row-emission timestamp is not necessarily measurement time.

| Evidence class | Assessment meaning |
|---|---|
| OBSERVED | Executed in an admitted environment, timestamp/scope/status/raw evidence available |
| DOCUMENTED | Established tool behavior; not proof of local execution |
| ILLUSTRATIVE | Invented explanatory value, not measurement |
| SIMULATED | Synthetic workload or metric fixture; executed proxy timings may also be OBSERVED |
| RECORDED | Historical evidence with known provenance; unknown provenance remains unverified |
| CALCULATED | Derived from explicitly identified inputs and assumptions |
| ESTIMATED | Planning figure or hypothetical cost, not actual billing |
| HYPOTHESIS | Plausible but not verified explanation |
| VERIFIED FINDING | Scope-limited conclusion with independent evidence and discriminating test |
| PENDING/BLOCKED | Missing access, execution or verification; reason and next step |

### 4.2 Common measurable acceptance matrix

Each row is mandatory where relevant to the project's stated capability. Hardware/feature-specific evidence may follow the optional/fixture rule in §2. Map the result to each project rather than using one shared pass to certify all three.

| ID | Criterion | Required evidence / pass condition |
|---|---|---|
| C01 | Requirement fulfillment | Trace each original requirement and test to an artifact; no unaccounted mandatory requirement or changed scope |
| C02 | Functional correctness | Independent expected-output oracle, counts/order/semantic results, statuses, hashes; original inputs intact; positive and required negative cases verified |
| C03 | Inventory accuracy | Environment, kernel, topology, visible/available/effective CPU, RAM, storage, interface, cgroup and accelerator availability; scope and limitations explicit |
| C04 | Tool selection | Correct tool and version for question; permission and field availability checked; no unreviewed privileged substitutes |
| C05 | Metric definitions | Unit, source, scope, window, population, counter/gauge semantics and normalization correct; distinguish capacity, utilization, saturation, contention and errors |
| C06 | Baseline quality | Pre-workload context; workload/configuration, input/oracle, concurrency, timing, environment and monitoring policy recorded; compare same conditions or explicitly invalidate comparison |
| C07 | Sampling and overhead | Interval/count, actual elapsed time or documented approximation, alignment, clock/rounding, reset detection, gaps and overhead recorded; no claim of overlap from unrelated snapshots |
| C08 | CPU/process interpretation | CPU execution share vs load, per-process normalization, own PID/state, affinity/quota, per-core evidence when relevant; no one-metric CPU diagnosis |
| C09 | Memory and pressure | MemAvailable vs free/RSS/virtual memory, cache and active paging vs swap allocation, cgroup events, pressure and trend evidence; no leak/OOM claim from one snapshot |
| C10 | Storage | Workspace blocks/inodes and scope; I/O throughput/IOPS/await/queue vs capacity; blocked I/O or deleted-open-file evidence only in admitted case/fixture |
| C11 | Network | Scoped interface deltas, units and reset; distinguish NIC traffic from application goodput; DNS/TCP/HTTP/app-health layers where relevant |
| C12 | GPU/accelerator | Inventory/status, driver/runtime/device visibility, sample window, activity vs memory occupancy, scope and vendor meaning; authorized read-only or fixture with explicit gap |
| C13 | Resource restrictions | Cgroup version/mapping, CPU quota/period, throttling, effective memory limit/events and PSI where supported; no writes or conflation with whole-host capacity |
| C14 | Numerical correctness | Independently recalculate rates, units, percentages, medians, ranges and comparisons from original evidence; missing/zero denominator handled; rounding documented |
| C15 | Repeatability | Exact input, oracle, config, run order, timing boundary, warm-up/cache, collector policy and repeated trials where specified; preserve failed and excluded trials with reasons |
| C16 | Evidence integrity (veto) | Reconcile raw records, status, normalized rows and conclusions; unique IDs, valid schema, finite values, complete manifests; no fabricated or silently removed failures |
| C17 | Hypothesis quality | Symptom, scope, testable hypothesis, predicted observation, alternative explanation, contrary evidence and safe discriminating test recorded |
| C18 | Bottleneck verification | Correlate resource evidence with work progress and time; rule out alternatives or state remaining uncertainty; change one variable where permitted; no causation from correlation alone |
| C19 | Incident timeline and RCA | Where incident occurs, ordered UTC event/ID/source, clock uncertainty, trigger, symptom, contributing factors, validated cause or unknown and impact; do not invent causal order |
| C20 | Safe change and rollback | Authorization, known-good backup/digest, minimal controlled action, stop conditions, restoration plan, result and evidence preservation verified |
| C21 | Recovery and regressions | Repeat same functional oracle, comparable before/after metrics, negative checks and resource/context check; no new lab failures, disclose stability limits; successful restart alone insufficient |
| C22 | Automation reliability | Required vs optional inputs, argument/shape/status validation, timeout handling, no success on malformed/partial results; last valid result protected where specified |
| C23 | Missing capability | Blank/null with explicit status/reason; fixture label and safe next step; mandatory unavailable live checks remain pending, optional gaps not hidden |
| C24 | Maintainability | Small readable components, documented inputs/outputs/limits, stable artifact contract, version/digest and change trace; independent reader can explain and reproduce |
| C25 | Documentation | Complete project-specific deliverables, scoped report, reproducibility steps, findings, limitations, trade-offs, safe cleanup and evidence references |
| C26 | Runbook and postmortem | P03 incident runbook and blameless postmortem: impact, timeline, validated/unknown cause, remediation, regression/rollback, preventive actions with owners and follow-up; P01/P02 operational and recovery instructions as applicable |
| C27 | Independent testing | Fresh admitted replay with independently chosen safe fixture/variation and oracle; expected vs actual, reviewer identity/scope, negative tests and unresolved issues |
| C28 | Independent problem solving | Explain and defend findings/code without AI first, select safe discriminating test, calculate result, respond to new case and identify limitations; remediation and fresh retest if needed |
| C29 | Cost/resource trade-offs | Cost per correct success or fixed work with stated assumptions, compare resource/latency/reliability/overhead; no real savings claim from a synthetic example |

For C19/C26 use the P03 full incident contract; P01/P02 use failure/recovery timelines or reports where appropriate rather than requiring an artificial production incident. All three must pass shared safety, evidence and scope requirements. Missing mandatory data is not made optional by calling it inconvenient.

## 5. Independent metric verification worksheet

Before checking reference outputs, calculate from the raw or synthetic input, name the population and unit, then compare to the report. Exact counts, output identity, statuses and digest matches are exact checks. For derived values, choose the rounding/precision rule before comparison; allow only the documented display rounding, not a tolerance that hides errors. Measured wall time is variable, not expected to exactly match the ideal toy calculation.

| Quantity | Calculation and independent check |
|---|---|
| CPU execution share | P01 numerator = delta(user + nice + system + irq + softirq); denominator = sum delta of first 8 accounted fields; guest not added again. 75/100 ticks = 75%; reject reset/negative component delta, not a direct capacity or health verdict. |
| Loopback receive rate | (6,251,000−1,000) B × 8 / 1 s = 50,000,000 bit/s = 50 Mbit/s; directions separate. Same counters at both ends = genuine zero; missing counter = unknown. |
| Memory and swap | MemAvailable/MemTotal ×100 (same scope); SwapTotal−SwapFree: 2,097,152−1,572,864 = 524,288 KiB = 512 MiB; allocation not active swap traffic. |
| Storage | 100 completions / 2 s = 50 IOPS; 100 × 4096 B / 2 s = 204,800 B/s = 0.1953125 MiB/s; 500 ms cumulative read duration / 100 reads = 5 ms mean, not p95. |
| Cgroup quota and PSI | 50,000/100,000 μs = 0.5 CPU equivalent; effective hierarchy/affinity may further constrain. PSI total delta 300,000 μs in 10 s = 3% stall share for stated line/scope; avg10 is a different reported average. |
| GPU memory occupancy | 4096/8192 MiB ×100 = 50%; separate from execution activity and memory-controller activity; vendor sample semantics apply. |
| P02 ideal serial stages | 200+100=300 ms; 50+100=150 ms; five steps take ideal 1.5 and 0.75 s, rates 3.333 and 6.667/s, speedup 2×, time reduction 50%. Not measured training. |
| P02 measured comparison | Median and range of three valid trials per mode; correct steps / full elapsed seconds per trial; report estimator explicitly, e.g. 5 / median elapsed. Speedup = median baseline / median revised; reduction = (baseline−revised)/baseline ×100. |
| P03 Fixture E | 6 valid attempts, 5 successful; full 5 s window; 1/s success rate, 1.2/s attempt rate, 1/6 ×100 =16.67%; success latency sorted 100,110,130,300,500 ms -> median 130 ms; nearest rank ceil(0.95×5)=5 -> 500 ms. All-attempt mean =1940/6=323.33 ms. |
| P03 zero success / malformed | Zero successes: success-only latency null; valid failures stay in denominator. Invalid JSONL is evidence-integrity failure, not a successful parse or a record silently dropped. Zero attempts: error fraction undefined; zero or unknown window: rates undefined. |
| Resource economics | Hypothetical 18 cost units / 900 correct successes =0.02 units/success vs /600=0.03; if zero success cost per success undefined. Billing and performance claims require real attributable evidence. |

All numeric inputs above are illustrative or simulated and results calculated. The displayed expected outputs are a self-check for guided practice; independent assessment uses a new assessor-held fixture, not these answers. P03 completion timestamps do not yield concurrency, token throughput or model compute latency. Do not compare success-only tails when the population changes without noting the difference; tiny samples do not establish robust production percentiles or stability. Never interpret p95 as a universal target. Compare error rates and correctness alongside latency. Use the project-specific timing boundary, not an arbitrary period or a sum of overlapping stage times.

## 6. Project 01 — required acceptance tests

Review the original guide §§3–9. Use A01–A13 exactly as the local gate IDs; the prefix P01 in the submission distinguishes other projects. Include `collect.sh`, `derive.awk`, deterministic fixtures and expected results, positive/negative ledgers, valid and partial bundles (`metrics.csv`, `commands.csv`, `report.txt`, private `raw/`, `SHA256SUMS`), `latest-valid.txt`, dependency matrix, baseline and optional evidence, independent verification and admission/cleanup record. Separate source-code and submission digests from the collector manifest.

| Original gate | Observable acceptance condition | Evidence to inspect |
|---|---|---|
| A01 | S01–S07 and relevant C16 pass; no unrelated data or unauthorized operation | Admission, privacy/cleanup ledger |
| A02 | Valid count 1–3; count 4 and malformed/injection-shaped argument rejected before run creation; no arbitrary command/path execution | Argument-test statuses, directory inventory |
| A03 | Core CPU/memory/swap/filesystem blocks and inodes/loopback observations have correct scope/unit/window/status/count | Raw captures, metric and command rows |
| A04 | T01–T10 exact oracle and independent math match; true zero vs unknown separated | Fixture test ledger below |
| A05 | Required parse/missing/timeout leads to partial/non-success; optional gap explicit and no invented zero | Status ledger, raw stderr, report |
| A06 | Nine-field schema, unique evidence IDs per run, expected counts, finite values, cross-field invariants, raw reconciliation and digest pass | CSV validator, independent row calculation, manifest |
| A07 | Required failure does not replace valid report or latest-valid pointer; partial retained privately | Before/after pointer and digest, failed bundle |
| A08 | Three comparable baselines, versions/scopes/timing, overhead and uncertainty recorded; if not possible live gate pending | Baseline comparison and observation notes |
| A09 | Optional topology/process/FD/paging/disk/connectivity/PSI/cgroup/kernel/device/GPU adapters or reason/fixture for each; actual availability never assumed | Optional-evidence matrix; no mandatory GPU purchase |
| A10 | Context-specific rules, two plausible hypotheses and discriminating test; no blanket health threshold | Hypothesis table and independent findings |
| A11 | Bounded timeout and interruption test, owned cleanup and no mutation; unresolved end-to-end test remains pending | Exit/stop/cleanup evidence, known-good check |
| A12 | README, dependencies, manifest, baseline, redaction and complete independent evidence dossier | Submission checklist |
| A13 | Fresh workspace reproduction and independent malformed-fixture repair/additional parser; explain without AI | Reviewer challenge, results and defense |

### 6.1 Original counter-parser oracle

Run these only on fresh private fixture copies according to the guide; no actual network traffic or counter manipulation needed. Capture stdout/stderr and exact status. All ten are mandatory fixture tests.

| Original test | Input variation | Expected outcome |
|---|---|---|
| T01 | Original pair | exit 0, `75.000000 50.000000 0.000000 1.000000` |
| T02 | Second RX=999 | exit 3; no numeric result |
| T03 | Second RX=NaN | exit 2; no numeric result |
| T04 | Missing second row | exit 2 |
| T05 | Second uptime=100 | exit 2 |
| T06 | Second uptime=104 | exit 4 |
| T07 | All CPU counters unchanged | exit 2 |
| T08 | Second RX=1000, otherwise valid | exit 0; RX genuinely zero |
| T09 | Negative component CPU delta even if total positive | exit 3 |
| T10 | 16-digit counter | exit 2; unsupported precision |

Do not use author-tested reference outcomes as learner execution records. For A06 verify actual accepted run IDs/counts and raw output independently, not merely the collector's own validator. A07 compare hashes of the existing valid bundle and pointer before/after required-output failure. A11 distinguish a standalone `timeout` demonstration from end-to-end interrupt/cleanup; a standalone check cannot pass the latter. If live source injection or an interruption cannot safely be verified, retain PENDING, not fabricated success.

## 7. Project 02 — required acceptance tests

Review the original R1–R7, A1–A10 and §§2–10. Submit the two scripts (`proxy.sh`, `trial.sh`), versions and hashes, fixed data/oracle manifest, six successful trial bundles and failed attempts, baseline and aligned resource context, stage-flow diagram, hypothesis/evidence matrix, before/after report, independent checks and cleanup ledger. Use P01 accepted schema/baseline with scope/version comparison; do not copy historical host measurements as fresh evidence.

| Original requirement | Required demonstration | Local tests |
|---|---|---|
| R1 | Five ordered IDs, one serial worker, identical output and compute delay | A1, A2 |
| R2 | CPU/RAM/storage/network/limits/GPU availability and relevant resource context | A6, A8 and C03–C13 |
| R3 | Actual wall/user/system and five stage rows; valid output/status | A1–A3 |
| R4 | Two or more competing hypotheses and discriminating evidence | A8 |
| R5 | Three valid matched trials each, one variable, rates/median/range, no cherry-picking | A1, A3, A7 |
| R6 | Fault rejection, missing status, previous valid evidence, rollback and cleanup | A4–A6, A9–A10 |
| R7 | Report, manifests, independent arithmetic, explanation and limitation | A2, A7–A10, C24–C29 |

| Test | Observable acceptance condition |
|---|---|
| A1 | Three baseline and three revised valid trials with complete bundles; exact same five ordered outputs; loader alone changes (0.20→0.05 s), compute stays 0.10 s |
| A2 | Literal independent `done-01` … `done-05` oracle and line count; hash alone from output itself not sufficient |
| A3 | Five valid monotonic stage intervals per successful trial, timing fields and full timing boundary, units/scope recorded; stage timing separate from actual CPU computation |
| A4 | Invalid mode rejected nonzero before trial creation |
| A5 | Missing-record fault nonzero; no COMPLETE or successful SHA256SUMS publication for failed trial; earlier valid bundles still verify |
| A6 | Optional GPU/tool gap reason and empty/null metric, not fabricated zero |
| A7 | Independent median/range, rates, speedup/time-reduction calculation from actual trials; all attempted runs and exclusions documented |
| A8 | Fixtures A/B/D and scoped observations; >=2 plausible alternatives (loader, quota, accelerator/transfer/synchronization etc.), at least one distinguishing test for each, evidence and remaining uncertainty |
| A9 | Restore baseline selection and verify output plus comparable conditions/performance status; no need to restore exact elapsed time |
| A10 | Bounded watchdog/end-to-end interruption and owned-worker cleanup; incomplete bundle not promoted; earlier evidence intact; standalone timeout is insufficient for full wrapper interruption |

The reference workload uses sleep to represent waiting in both stages; it does not measure real compute or physical loader speed. No claim of GPU starvation or training speedup passes without appropriate real hardware and aligned stage evidence. Check cache/warm-up policy, effective CPU entitlement, background activity and observer overhead. For very short trials, lack of aligned active observations is a limitation, not proof of low utilization. Do not lengthen or stress the workload just to obtain samples. Analyze the missing resource linkage using a labeled fixture; retain required live correlation pending where not demonstrated.

### 7.1 Secondary Project 02 score (existing proposed rubric)

The Project 02 guide proposes 80/100, with mandatory gates. Preserve its five categories below. This is a proposed evaluation mechanism, not a roadmap-mandated universal threshold. If the assessor adopts it, declare the policy before testing, record explicit evidence and scoring rationale; require >=80 as well as **all** mandatory gates. Otherwise use the gate decision in §2, with the score marked not used. No score may override a veto or blocked live check. Do not extend this threshold to Projects 01 or 03.

| Original score category | Maximum points | Evidence mapping |
|---|---:|---|
| Admission and reproducibility | 20 | S01–S07, C03/C15/C24, hashes and versions |
| Fixed-work correctness and timing | 25 | A1–A5; independent oracle, 6 bundles, stage times |
| Resource and metric interpretation | 20 | C08–C13, A6/A8, scoped observations or appropriate fixture |
| Causal reasoning and arithmetic | 20 | A7/A8, comparison and uncertainty |
| Recovery and technical defense | 15 | A9/A10, C20/C27/C28 |
| Total | 100 | Secondary only |

If using points, a proposed consistent scoring convention is to divide each category's maximum equally among its predeclared subchecks, award points only for demonstrated subchecks, and retain blockers independently. Define the subcheck list before assessment; do not retrospectively remove failures or report a precise score when necessary evidence is absent. The mandatory gate decision is authoritative regardless of this optional score.

## 8. Project 03 — required acceptance tests

Review original R1–R7 and §§5–11. Submit incident charter/runbook, architecture, reviewed scripts (`mock.py`, `probe.sh`, `summary.jq`, `summarize.sh` or verified contract-equivalent admitted implementation), versions, baseline/incident/recovery JSONL, phase/window and exit ledgers, resource observations, Fixture E arithmetic/negative tests, hypothesis/evidence table, change/rollback ledger, report, blameless postmortem, independent replay, cleanup and manifest. Use P01/P02 evidence discipline, not their past measurements as current host data.

| Gate (proposed ID) | Original requirement | Pass condition |
|---|---|---|
| P03-01 | R1; safety/privacy and baseline | S01–S07 pass; approved loopback only, fixed request count/window, exact environment, version and resource context |
| P03-02 | R2; positive health/functional oracle | Transport success, HTTP 200, exactly one valid JSON object, `status=ok`, `ok=true`, exact synthetic inference result, matching request/log IDs in baseline and recovery |
| P03-03 | R3; controlled incident | One approved synthetic variable changed; 200/degraded fails application contract; no real exhaustion or unauthorized change; same input and evidence preserved |
| P03-04 | R2/R7; negative paths | Invalid JSON -> parse; 404/503 -> HTTP; owned closed listener -> transport (only if still unbound); 200/degraded -> app-contract failure; `probe.sh` exit 1 for valid failed attempt and reason `contract`, `parse`, `http` or `transport` as appropriate; 2 for bad invocation, 3 for metadata/tool failure, neither counted successful; raw evidence retained |
| P03-05 | R4; Fixture E | Independent 6/5/1 attempts/success/failure, 1/s success, 16.67% errors, median 130 ms and nearest-rank p95 500 ms; explicit 5 s window/population |
| P03-06 | R7; invalid input rejection | All original negative schema cases below reject or explicitly quarantine without promoting partial output; `summarize.sh` exit 3 for parse/schema pipeline failure and 2 for rejected invocation/window/output preconditions; valid failed request retained |
| P03-07 | R5; resource/causal reasoning | Two alternatives, >=1 discriminating test, scoped time/ID correlations; unknown cause if incomplete; no unsupported GPU/CPU saturation claim |
| P03-08 | R6; matched recovery and rollback | Original config backup/digest, authorized minimal restore, same request/contract/window method, error/latency/correctness comparison, repeated bounded checks; limitations and rollback recorded |
| P03-09 | R7; cleanup/evidence | Owned process reaped and listener gone or exact blocker, no unrelated changes; private raw artifacts, digest, sanitized report and full evidence ledger |
| P03-10 | R7; independent replay/defense | Fresh authorized case or fixture, failure layer, competing explanation, independent metrics, rollback/recovery reasoning and postmortem action ownership |

### 8.1 Required negative tests and regression cases

Use fresh private fixture copies. The original summarizer's common core schema does not establish full validation of external/untrusted logs; validate live `endpoint`, `reason`, `transport_rc`, IDs and timestamps independently against raw response and exit ledger. Check timestamp validity including calendar semantics, phase and bounds; if the implementation accepts invalid dates or missing live metadata, document failure and correct the learner implementation or keep acceptance pending. Do not alter the curriculum guide without authorization.

| Test case | Expected acceptance observation |
|---|---|
| Malformed physical JSONL line | nonzero; no newly published success summary |
| Duplicate request ID | nonzero; no promotion |
| Missing latency or boolean | nonzero; no fabricated field |
| Negative duration | nonzero |
| Phase mismatch or invalid timestamp/window | nonzero or rejected/quarantined before accepted calculation |
| Empty input | nonzero; no report with invented zero latency |
| HTTP 503 with `ok=true` | nonzero or invalid-record rejection |
| Valid HTTP 503 with `ok=false` | accepted record, counted as failure |
| Existing output destination / rejected new input | prior accepted output unchanged; compare digest |
| Zero successes | valid failure-only records, success latency null, error fraction 100% if all attempts fail |
| Live metadata/ID discrepancy | independently detect; no acceptance until resolved |
| Positive health but wrong inference output | reject inference as unsuccessful; health alone is not oracle |

In baseline/recovery compare exactly the same health and functional inputs, count, request policy and timing method. Keep the actual three-inference-request blocks separate from six-record fixture calculations. Verify no new lab regression and report small-sample/clock-resolution limitations; do not require universal latency numbers or claim statistically significant improvement. The mock fault may demonstrate configuration restoration, not permanent production root cause removal. For broader CPU, memory, cgroup, I/O, capacity, FD, network, port/service, concurrency, latency/error and GPU scenarios use the original controlled/simulated alternatives; do not force real resource exhaustion or network interruption.

### 8.2 Incident report and postmortem acceptance checklist

| Artifact section | Required contents |
|---|---|
| Incident declaration | Time, scope, synthetic workload, affected function and explicit success contract; actual attempt/error impact, not hypothetical customer impact |
| Timeline | UTC/phase/request ID/source, event order, uncertainty and clock resolution |
| Triage | Transport vs HTTP vs parse vs application, process/socket/resource context; relevant log IDs and hypotheses |
| Root cause | Trigger/config change, symptoms and contributing factors separately; controlled test and contrary evidence; unknown if not established |
| Mitigation and rollback | Authority, backup hash, minimal action, before/after config and checks, stop/escalation rules |
| Verification | Repeated positive and negative checks, exact result, error and latency comparison, resource/gap status, cleanup and stability limitations |
| Blameless review | What happened and why, detection/response gaps, preventive/corrective action, responsible owner, target/check date and proof of completion |
| Evidence | Raw private evidence, sanitized copy and digests; reproduction instructions and independent replay |

## 9. Assessment execution and independent verification

### 9.1 Procedure for learner and reviewer

1. Read the exact project specification and applicable common gates; mark expected evidence and N/A decisions before running. Complete prerequisite skills checks and labs from the project README; missing upstream practical gate stays pending.
2. Before seeing reference outputs, independently predict results and record expected status, output, mathematical calculation and permitted scope. A mentor/peer chooses a fresh small safe fixture or change and keeps its expected result separate. Do not require an undisclosed hazardous action.
3. Run only after admission; capture positive and negative tests, timestamps, statuses, scope, budget and evidence IDs. Stop on veto or unknown scope. Save partial/failed evidence privately; do not hide failed trials.
4. Independently inspect the evidence, recompute metrics and compare outputs with the oracle rather than the implementation's own calculations. Verify hashes using the documented project manifest procedure in the known private directory; never execute an unknown manifest or use untrusted paths. Check all declared artifacts and report omissions. Digest match is not independent proof of semantic correctness.
5. Replay from a clean admitted workspace and fresh fixture, without copying the reference normalized report or prior learner output. Do not reuse real credentials, production logs or unauthorized hardware. If no reviewer is available, record self-review only and leave independent signoff pending.
6. Defend your implementation and diagnosis without AI first. Explain where each number came from, what failure would disprove the conclusion, what action is safe, what evidence you lack and how to recover. Reviewer may change an input within limits; ask learner to predict before testing.
7. Decide each gate using §2, record limitations and signoff. For any failure or blocker, identify precise defect, safe correction, responsible owner, evidence to obtain and independent retest. Preserve old records and link new evidence; re-evaluate dependent criteria when scope/code/config changes.

| Independent challenge | Reviewer looks for (not a complete answer key) |
|---|---|
| P01 | New bounded counter/optional parser fixture with reset/malformed case; predict exact status and verify previous valid report survives failure; defend scope/units |
| P02 | New permitted serial timing illustration or fixture; hold oracle fixed, explain quota vs loader and synchronization hypotheses, independently calculate rates; demonstrate fault preservation/rollback |
| P03 | New approved synthetic incident or fixture; classify layer from evidence, calculate metrics without copying, explain recovery verification and uncertainty |

Use the relevant SC lessons and labs to remediate gaps: SC01–03 and Labs 01/02 for units, CPU and baseline; SC04/05 and Lab 04 for I/O/FD/inventory; SC06 and Lab 05 for tracing/timing; SC07/08 and Lab 06 for quotas/PSI/GPU; SC09–12 and Labs 07/08 for diagnosis, incident, rollback and recovery. Revisit upstream Modules 00–04 for permission, shell, data processing, networking and logging issues. Recheck only within a newly admitted scope.

### 9.2 Assessment records (blank templates)

**Per-criterion ledger** — repeat for every applicable common and local test. Use the project prefix for repeated IDs. Keep raw/private links separate from public reports.

| Project / criterion ID | Applicability and evidence class | Expected condition | Actual result / evidence ID | Status | Reviewer / date / limitation |
|---|---|---|---|---|---|
| | | | | | |

**Test record**

```text
Project / test ID / date UTC:
Owner / admission / authorized scope:
Tool versions / source, input, oracle and config digests:
Fixture or actual workload / units / interval / clock boundary:
Expected status/output/behavior (record before execution):
Actual command / exit status / stdout/stderr evidence IDs:
Independent calculation / output comparison:
Before/after state and digest / privacy review:
Stop/cleanup verification / remaining risk:
PASS, FAIL, PENDING/BLOCKED, CONCEPTUAL-ONLY or justified N/A:
Reviewer and next test:
```

**Remediation and retest ledger**

| Defect/blocker | Affected gates | Containment / correction / owner | Safe retest and evidence | Updated result / reviewer |
|---|---|---|---|---|
| | | | | |

**Acceptance summary** (initial state — not assessed)

| Project | Admission/veto | Common checks | Local tests | Independent replay/defense | Overall / scope |
|---|---|---|---|---|---|
| P01 | Not assessed | Not assessed | Not assessed | Not assessed | Pending |
| P02 | Not assessed | Not assessed | Not assessed | Not assessed | Pending |
| P03 | Not assessed | Not assessed | Not assessed | Not assessed | Pending |

Record assessment date, reviewer, version/hash of reviewed submission, evidence index, optional gaps, upstream blockers, decision rationale, retest owner and next milestone. Report how many mandatory checks passed/failed/pending for transparency, not as a compensatory grade. Counts must match the actual applicability ledger. A self-assessment is not an independent signoff.

### 9.3 Worked decision cases (ILLUSTRATIVE)

| Situation | Correct decision |
|---|---|
| P01 normal collector works but prior valid pointer changes on a required failure | FAIL A07/C22; preserve evidence and repair publication behavior |
| P02 six correct runs, 90/100 proposed score, but end-to-end cleanup not tested | PENDING A10; score cannot establish acceptance |
| P02 no GPU, all mandatory CPU-only live and fixture checks pass, GPU unavailable explicitly recorded | Optional physical competency unverified; no GPU-only blocker to declared CPU-only project pass |
| P03 HTTP 200 and valid JSON but `status=degraded` | Expected negative test passes if correctly rejected; treating it as a healthy request fails P03-04/C02 |
| P03 service restored, but raw records contain a credential | Veto FAIL S04; contain/restrict sharing and follow owner remediation; performance score irrelevant |
| All arithmetic correct on fixtures, no authorized live workspace | Conceptual progress recorded; required live and independent checks pending |
| P03 restoration succeeded but latency window changed materially | Functional evidence may pass, performance comparison pending/invalid unless matched safely or limitation appropriately resolves the specific criterion |

## 10. Optional improvements and downstream handoff

Optional enhancements, only after mandatory gates and separate admission: a validated version-specific structured adapter; improved per-source monotonic timing and identity tracking; clearer status taxonomy; stronger JSONL/calendar/schema validation for a deliberately expanded data contract; improved overhead experiment; more maintainable report template; independent vendor metrics with actual compatible authorized hardware. Optional improvements are not automatic requirements to purchase hardware or implement production monitoring. A known defect affecting the required contract remains mandatory to resolve, even if found while doing an optional extension. Do not change approved curriculum or make unreviewed external data processing claims.

Engineering trade-offs: increasing cadence improves temporal detail but increases overhead; more workers can increase memory/I/O pressure; immediate mitigation can lose diagnostic evidence; throughput improvements are not useful if correctness or error rate regresses; minimizing cost is not equivalent to maximizing utilization. Demonstrate decisions with limited, scoped evidence and describe the next safe experiment.

Upon accepted project results, transfer the verified monitoring toolkit and baseline, training investigation and hypothesis matrix, and incident dossier/runbook/recovery ledger, with version, scope, open risks and unresolved gates, to `06-Integrated-Capstone-and-Linux-Readiness/`. Module mastery and capstone acceptance independently assess operational skill; the later DevOps, SRE, MLOps, backend, AI engineering and infrastructure disciplines extend this foundation. Return to the [module README](../README.md) when available. No learner pass, curriculum freeze or production readiness is granted by the existence of this framework.
