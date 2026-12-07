# Linux Performance Monitoring and Troubleshooting — Projects

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Projects/`  
**Scheduled file:** 59/66  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.

## 1. Purpose and learning outcomes

This directory is the practical integration point for the module's 46 technical lessons and eight laboratories. The three projects progress from collecting trustworthy host evidence, through investigating a workload bottleneck, to responding to a controlled service incident. The goal is not to memorize tools or maximize resource utilization: it is to make defensible engineering decisions, verify their effects and preserve reproducible evidence.

By completing the projects you should be able to:

- Establish an authorized measurement scope and identify the resources actually available to a workload.
- Build bounded, read-only Linux monitoring automation with explicit failure states and validated evidence.
- Separate inventory, utilization, saturation, pressure and errors; distinguish symptoms from causes.
- Compare fixed-work experiments with independent output checks and competing hypotheses.
- Investigate a mock inference-service incident, apply a minimal approved correction and verify recovery.
- Explain limitations, resource costs, privacy, rollback and cleanup; reproduce and defend your work independently.

This is a Linux fundamentals project pathway. It does not require training a model, writing a production inference server, operating a real customer service, building enterprise observability infrastructure, or provisioning a cloud GPU. Implementation files named in the projects are learner artifacts, not additional entries in the curriculum tree.

## 2. Complete project directory inventory

```text
Projects/
├── 01-linux-system-health-and-resource-monitoring-toolkit.md
├── 02-ml-training-job-resource-bottleneck-investigation.md
├── 03-ai-inference-host-incident-response-and-performance-report.md
├── README.md
└── project-acceptance-criteria.md
```

| Order | File | Purpose | Estimated active work |
|---|---|---|---|
| 1 | [01-linux-system-health-and-resource-monitoring-toolkit.md](01-linux-system-health-and-resource-monitoring-toolkit.md) | Build a validated monitoring toolkit and a reusable baseline | 4–6 h |
| 2 | [02-ml-training-job-resource-bottleneck-investigation.md](02-ml-training-job-resource-bottleneck-investigation.md) | Investigate a fixed five-record training proxy, compare matched trials and defend a causal hypothesis | 4–6 h |
| 3 | [03-ai-inference-host-incident-response-and-performance-report.md](03-ai-inference-host-incident-response-and-performance-report.md) | Diagnose a mock inference service, restore known-good behavior and write an incident report | 5–7 h |
| Reference | [README.md](README.md) | This navigation and shared execution/evidence guide | Read before Project 01; revisit at each gate |
| Assessment | [project-acceptance-criteria.md](project-acceptance-criteria.md) | Module-wide project acceptance and assessment contract | Scheduled next; consult when available, before formal acceptance |

The three estimates total 13–19 hours for active project work; the module roadmap budgets 13–20 hours for projects and assessment. These are estimates, not elapsed-time commitments or mastery evidence. Admission, prerequisite remediation, independent review and optional hardware verification may require additional time.

### 2.1 File-design versus learner status

All three project guides have been generated as review candidates. Their author-side checks do not establish that your lab is admitted or that you have implemented, tested or mastered them. The acceptance-criteria file is scheduled after this README; its link is a planned curriculum destination, not evidence that it already exists. Until it is reviewed, use the mandatory checks in each project and the roadmap's common assessment contract for preparation; formal acceptance and freeze remain conditional. Resolve outstanding upstream freeze gates before claiming live completion. Do not overwrite an existing approved project or change the directory tree to bypass a gate.

## 3. Recommended sequence and artifact reuse

```text
Stage 0 + Linux Modules 00–04
                |
   SC01–SC12 + eight labs + admission
                |
   Project 01: observe and validate
                | baseline + schema + limitations + manifest
   Project 02: compare fixed work and test hypotheses
                | timing + oracle + evidence + rollback
   Project 03: diagnose, mitigate and verify recovery
                | incident runbook + postmortem + independent replay
   Common acceptance review -> Module 06 integrated capstone
```

Read all three problem statements and the shared acceptance expectations before implementation. Work in order. Do not begin a live project with an unresolved required predecessor gate. You may study a later conceptual scenario while live access is blocked, but label it separately and do not record a practical pass.

| Handoff | Reuse | Verify before reuse |
|---|---|---|
| Modules 00–04 → 01 | Lab admission, shell runner, permission rules, data validation, interface counters | Exact owner/scope, supported tool versions, safe paths, independent prerequisite check |
| 01 → 02 | Monitoring schema, scoped baseline, fixture tests, evidence manifest, optional-source status | Required metrics and valid report; matching environment; remeasure rather than reuse stale values |
| 01 + 02 → 03 | Resource observations, matched workload method, correctness oracle concept, hypothesis matrix, rollback and cleanup | Valid artifacts and explicit gaps; separate service request contract from training record contract |
| 01–03 → Module 06 | Sanitized reports, runnable artifacts, tests, manifests, recovery ledger and limitations | Independent replay; pending gates carried forward; no automatic capstone acceptance |

Record reused artifact path/alias, version, SHA-256 digest, evidence ID, assumptions, compatibility and owner. If an artifact changes, rerun its affected checks. Preserve originals and separate revisions. A prior report is context, not a current measurement.

## 4. Prerequisites and navigation

### 4.1 Upstream skills

| Curriculum source | Required reuse | Quick independent check |
|---|---|---|
| `01-Computer & Digital Foundation/` | CPU, memory, storage, networking, OS processes, GPU architecture, measurement | Draw workload-to-resource path; distinguish latency and throughput; convert bytes/bits and time units |
| `00-Stage-1-Overview/` | Lab setup, safe-command policy, documentation register, G1–G8 mastery gates | Show authorized ordinary-user scope, recovery path and progress record; G3/G4 are veto gates |
| `01-Linux-Fundamentals-and-Command-Line/` | Quoting, arguments, statuses, streams, shell traps and jobs | Explain a failed pipeline, distinguish a PID and a job, predict cleanup behavior |
| `02-Linux-Filesystem-and-System-Administration/` | Permissions, procfs, storage, service logs, limits and recovery | Explain capacity vs inode exhaustion and process vs cgroup visibility |
| `03-Linux-Text-and-Data-Processing/` | AWK, jq, structured data, validation, checksums and staging | Reject a malformed fixture; explain why partial output is not a successful report |
| `04-Linux-Networking-and-Remote-Server-Management/` | Interface counters, DNS/TCP, socket inspection, curl/jq health checks | Distinguish a connection from application readiness; identify authorized loopback scope |

If you cannot demonstrate a skill, revisit its original module, complete a small independent exercise and record remediation. No advanced Python or ML-framework skills are prerequisites. The Project 03 Python standard-library fixture is supplied infrastructure; understand its binding, contract, mode, timing and logs without needing to design a new server.

### 4.2 Technical lessons by project

Lesson numbers below refer to the original filenames, not their numeric sorting order. Follow the module's displayed subcategory sequence. The linked directories remain the original curriculum paths.

| Original subcategory | Relevant lessons and use | Primary project |
|---|---|---|
| [SC01-Performance-Fundamentals-and-System-Baselines](../SC01-Performance-Fundamentals-and-System-Baselines/) | 01–03: resource model, sampling, load | 01, reused in 02/03 |
| [SC02-Process-Inspection-Signals-and-Scheduling](../SC02-Process-Inspection-Signals-and-Scheduling/) | 04–07: owned processes, signal safety, observation and priority | 01, reused in 03 |
| [SC03-CPU-Memory-and-System-Activity-Monitoring](../SC03-CPU-Memory-and-System-Activity-Monitoring/) | 08–14: topology, procfs, memory, interval and historical activity | All |
| [SC04-Storage-IO-Open-Files-and-File-Descriptors](../SC04-Storage-IO-Open-Files-and-File-Descriptors/) | 15, 16, 18, 19: device I/O and descriptors | All |
| [SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/) | 17, 26–28: hardware inventory, logs, thermal and drive-health awareness | 01, conditional reuse |
| [SC06-System-Call-Tracing-Profiling-and-NUMA](../SC06-System-Call-Tracing-Profiling-and-NUMA/) | 20–23: authorized tracing, timing, counters and locality | 01/02 |
| [SC07-Resource-Limits-and-Pressure-Monitoring](../SC07-Resource-Limits-and-Pressure-Monitoring/) | 24–25: cgroups and PSI | All |
| [SC08-GPU-Monitoring-and-Accelerator-Compatibility](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/) | 29–33: inventory, activity, memory, topology and compatibility | All, optional live device |
| [SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/) | 34–38: competing resource/process explanations | 02/03, supports 01 |
| [SC10-Application-Network-and-Service-Troubleshooting](../SC10-Application-Network-and-Service-Troubleshooting/) | 39–41: execution, network and service failures | 03 |
| [SC11-ML-Training-and-AI-Inference-Performance](../SC11-ML-Training-and-AI-Inference-Performance/) | 42 training; 43 inference | 02, 03 respectively |
| [SC12-Controlled-Benchmarking-Incident-Response-and-Recovery](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/) | 44–46: safe experiments, triage, recovery | 02/03, supports 01 |

Project 01 assumes SC01–08 and uses SC09–12 for interpretation. Project 02 assumes SC01–09, lesson 42 and incident/rollback lessons 45–46 plus Project 01. Project 03 assumes SC09–12, the earlier measurement subcategories and Projects 01/02. None requires executing fio, stress-ng, privileged perf, hardware self-tests or real accelerator workloads.

### 4.3 Laboratory mapping

Read the [Labs guide](../Labs/README.md). Complete all required labs and resolve their gates before integrated live acceptance; the table identifies direct artifact reuse, not permission to skip the other labs.

| Lab | Reused evidence | Direct project |
|---|---|---|
| [01-collect-cpu-memory-disk-and-network-baseline.md](../Labs/01-collect-cpu-memory-disk-and-network-baseline.md) | Timestamped baseline and scope | 01, 02 |
| [02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md](../Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md) | Matched workloads, alternative hypotheses | 02 |
| [03-process-tree-signals-and-graceful-job-cleanup.md](../Labs/03-process-tree-signals-and-graceful-job-cleanup.md) | Owned child identity, exit and reap ledger | 01, reused in 03 |
| [04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md](../Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md) | Capacity/inode and FD distinction | 01, reused in 03 |
| [05-trace-owned-process-and-correlate-log-events.md](../Labs/05-trace-owned-process-and-correlate-log-events.md) | Authorized trace or labeled fixture; timestamp correlation | 02 |
| [06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md](../Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md) | Device evidence or explicit no-device route | 01, 02 |
| [07-troubleshoot-failed-service-and-port-conflict.md](../Labs/07-troubleshoot-failed-service-and-port-conflict.md) | Service/socket diagnosis | 03 |
| [08-build-incident-timeline-and-validate-remediation.md](../Labs/08-build-incident-timeline-and-validate-remediation.md) | Timeline, rollback, functional recovery | 03 |

## 5. Environment, tools and admission

Prefer an authorized disposable local Ubuntu LTS VM, ordinary user and recovery console. A native Linux or WSL2 workspace may be appropriate for admitted read-only checks, not unrestricted workload injection. Containers can expose host counters or restricted procfs; record namespace/cgroup limitations. No physical GPU, specific CPU model, paid cloud instance or API account is required. Do not assume a universal RAM/core specification; verify the owner's allocation and actual headroom.

| Tool family | Use and dependency status |
|---|---|
| Bash, AWK, GNU coreutils (including `date`, `mktemp`, `df`, `timeout`, `sha256sum`, `cmp`), standard procfs and GNU/Linux utilities | Core Project 01/02 reference implementations; check exact dependencies in their setup sections |
| `free`, `ps`, `lscpu`, `nproc`, `vmstat`, `ip`, `ss` | Scoped observations; installed version, visibility and project-specific requirements determine admission |
| Bash `time` with `TIMEFORMAT` and `sleep` | Project 02 timing and bounded serial proxy; GNU external `time` has different formatting and is not required by the supplied implementation |
| `curl`, `jq`, `python3` standard library, Bash and coreutils | Project 03 supplied mock and client; compatible pre-existing mock is allowed only if contract matches |
| `iostat`, `pidstat`, `mpstat`, `sar`, `lsof`, `iotop`, `journalctl`, `strace`, `perf` | Conditional evidence adapters; approved scope, installation, access and version required; otherwise use fixtures |
| NVIDIA/AMD vendor utilities, sensors, SMART/NVMe inventory tools | Optional authorized read-only observations; no configuration, raw writes, stress, self-tests or hardware acquisition |

Use the stage command-reference and source registers and the project-specific dependency worksheets. Do not install automatically or download an untrusted script. Review package identity, license, source, version and installation impact using the upstream policy. `command -v` tests discovery, not compatibility or authorization.

Before executing anything, fill in this admission record:

| Field | Learner record |
|---|---|
| Project / run ID / date UTC | |
| Owner and authorization scope | |
| Environment type, distribution/kernel and tool versions | |
| Exact private writable workspace, recovery console | |
| CPU affinity/quota and memory allocation/headroom | |
| Free blocks, available inodes, active data/evidence allowance | |
| Approved process, interface, port and optional device aliases | |
| Expected workload, duration and stop/rollback plan | |
| Privacy and evidence sharing restrictions | |
| G3/G4 result; pending conditions | |

In the admitted local directory, these read-only preflight commands can help populate the worksheet (run individually and inspect errors):

```bash
id -u
pwd -P
df -Pk .
df -Pi .
free -h
```

Nonzero UID is required for the ordinary-user exercises; it does not by itself establish authorization. These commands do not establish cgroup headroom, thermal safety, or actual filesystem ownership. Verify those separately. Missing mandatory tools, uncertain scope or inadequate resources block live execution. Record the reason and use the fixture route.

### 5.1 Shared safety, spend and stop policy

The stricter of the roadmap, project-specific contract and owner limits applies. Limits are teaching caps, not a guarantee of safety. Never run as root, elevate to bypass a restriction, inspect unrelated users' data, alter host services or cgroups, generate external traffic, expose a public listener, use raw devices or deliberately exhaust RAM, storage, inodes or descriptors. Use only owned processes and fixtures. Stop on unexpected pressure, permission denial, unknown identity, thermal warning, budget breach, lost responsiveness or privacy exposure. Watchdogs do not guarantee termination of a process stuck in uninterruptible I/O. Escalate rather than attempting arbitrary kills or system changes.

| Budget | Maximum/condition |
|---|---|
| Workspace | >64 MiB free, sufficient inodes (Project 01 specifies >100), owner-approved headroom; fresh mode-restricted local directory |
| Fixtures and evidence | ≤8 MiB active synthetic input and ≤8 MiB evidence; check cumulative size; preserve accepted evidence separately |
| Sampling | 1 s nominal, ≤3 interval observations per group, one collector group at a time; optional vendor loop ≤8 s |
| Project 01 | 1–3 interval pairs; 3 s adapter timeout + 1 s escalation; 60 s overall manual invocation cap |
| Project 02 | One serial worker, five records per trial, ≤1.5 s nominal stage waiting plus startup overhead, 4 s watchdog + 1 s escalation; three trials per condition with fresh checks |
| Project 03 | One loopback listener, ≤5 sequential requests per admitted block including health, 1 s connect timeout / 2 s total timeout, ≤4 KiB response-body contract; 30 s nominal listener lifetime, 32 s watchdog + 1 s escalation |
| Spending | Local-first, no paid infrastructure required; stop if execution would require an unapproved purchase, quota increase or external service |

Inspect each project's exact implementation and operational limits before running; do not treat this table as an executable runbook. Never relax a script's bounds to force an experiment to succeed. If lifetime is insufficient for a new phase, record incomplete evidence and restart only the owned fixture under fresh admission.

## 6. Implementation pathway and deliverables

### 6.1 Project 01 — trusted monitoring baseline

**Build:** `derive.awk`, `collect.sh`, deterministic `pair.txt` and positive/negative test records. Capture private command outputs/statuses and normalized metric rows, validate and publish a complete report, preserve the previous valid report if a required observation fails. Conditional adapters must explicitly report missing data; no daemon or universal health score.

**Work sequence:** define input/scope → manually calculate fixture rates → implement and syntax-check → run fixture tests → admit one bounded collection → validate report/manifest → repeat comparable baseline → independently repair a malformed fixture and replay. Read the project's sections 4–9 for exact code, arguments and tests.

**Required evidence:** script and input digests, core CPU/memory/storage/network metrics, command status ledger, raw private evidence, valid/partial bundle, optional-source worksheet, dependency matrix, baseline and overhead comparison, configurable interpretation rules, two competing hypotheses, cleanup and defense. Check that 75% CPU execution share and 50 Mbit/s RX fixture values reproduce; these are calculations, not live health thresholds.

**Exit gate:** required metrics valid, missing/reset/malformed input handled, prior valid report survives a failed attempt, independent rerun and safety/cleanup evidence. Pending optional device results remain visible.

### 6.2 Project 02 — fixed-work training investigation

**Build:** `proxy.sh`, `trial.sh`, five fixed ordered record IDs and independent expected-output oracle. The serial baseline uses 200 ms loader wait plus 100 ms compute wait per step; revised uses 50 ms plus the same 100 ms. Both stages are sleeps, not real ML, actual preprocessing or tensor transfer.

**Work sequence:** reuse Project 01 baseline → define fixed configuration and correctness → collect timing and resource context → run three matched trials per condition, alternating order as documented → compare medians and ranges → test missing-record failure → restore baseline configuration and confirm unchanged output → defend a competing hypothesis and next experiment. Read Project 02 sections 3–10 for exact implementation and fixture routes.

**Required evidence:** dataset and script hashes, stage timestamps, wall/CPU time, count/digest and expected output, complete/partial trial evidence, normalized resource observations with overlap status, six-trial worksheet, alternative explanations, before/after report, rollback/cleanup and independent defense. Separate actual proxy measurements from simulated GPU records. Ideal serial timing is 300→150 ms per step (2×), not a prediction of measured real-world training speedup.

**Exit gate:** all five records preserved, valid matched trials, missing record rejected, alternative causes tested, uncertainty and hardware limitations disclosed; no claim of model accuracy or accelerator starvation without adequate real evidence.

### 6.3 Project 03 — controlled inference-host incident

**Build:** reuse a compatible admitted mock or the supplied `mock.py`, `probe.sh`, `summary.jq`, `summarize.sh`, `phase.sh` and synthetic configuration. Keep the server loopback-only. Validate transport, HTTP status, JSON shape, semantic status and expected inference result separately.

**Work sequence:** inventory and baseline → preserve known-good configuration → inject exactly one approved synthetic mode change → record health and inference results → correlate request IDs and log timestamps → distinguish failure layers → test alternative hypotheses → restore known-good configuration → verify matched health, exact output, errors and latency → close/reap listener → document incident and independently replay another case. Read Project 03 sections 5–11 for exact scripts and controlled negative tests.

**Required evidence:** runbook, architecture, baseline/incident/recovery JSONL, request/window/status records, application logs, scoped resource evidence or gaps, Fixture E arithmetic, negative tests, hypothesis matrix, timeline, change/rollback ledger, before/after report, blameless postmortem, preventive-action owners and cleanup manifest. One health plus three inference probes per phase; keep health and inference populations distinct. HTTP 200/degraded is failure, not healthy service.

**Exit gate:** correct positive and negative classifications, independent arithmetic, known-good restoration, functional and matched performance verification, no unsupported root-cause claim, no unrelated changes, verified cleanup. Three successful mock requests are not a production SLO or stability certification.

## 7. Shared measurement and evidence contract

### 7.1 Baselines and comparison

For each run record environment/scope, exact version, configuration and input digest, expected outputs, workload count/concurrency, UTC start/end, elapsed window, warm-up/cache treatment, monitoring enabled, sample interval/count, exit status and relevant limitations. Obtain a pre-workload baseline, then workload-aligned evidence where authorized. A snapshot before a short workload is context, not proof of resource usage during that workload. Do not extend or stress a fixture just to force temporal overlap. Compare only like populations and matched workloads; state differences or decline comparison when they cannot be controlled.

| Quantity | Calculation / interpretation |
|---|---|
| CPU execution share | Δ defined busy ticks / Δ total accounted ticks × 100; specify idle/iowait/steal treatment; avoid double-counting guest ticks |
| Memory availability | MemAvailable / MemTotal × 100 when comparable; not free RAM or a cgroup entitlement |
| Network rate | Δ bytes × 8 / elapsed seconds; bit/s, not application goodput; reject reset/negative deltas |
| Step throughput | Correct completed steps / full elapsed window (steps/s) |
| Request throughput | Successful inference completions / full phase elapsed seconds; separate attempted throughput |
| Error fraction | Failed attempts / all validly recorded attempts; malformed evidence is a separate integrity problem |
| Median / nearest-rank p95 | Sort stated latency population; median middle value(s); p95 rank ceil(0.95×n); empty population = unavailable |
| Speedup | Baseline elapsed / revised elapsed for same correct work |
| Time reduction | (baseline − revised) / baseline × 100 |
| Cost per success | Attributable cost / successful correct completions; undefined for zero successes |

Use actual monotonic elapsed windows when available and UTC for correlation; document resolution, clock uncertainty and rounding. Report median/range for three matched Project 02 trials, not a production tail estimate. Project 03 rounded UTC windows may materially distort short-phase rates; retain actual elapsed estimator and disclose resolution. Compare with/without monitoring where safe and note overhead. A lower latency is not a success if outputs change, failures increase or evidence is incomplete.

**Worked checkpoint (CALCULATED):** from five steps in 1.5 s and 0.75 s, ideal rates are 3.333 and 6.667 steps/s; speedup = 2 and time reduction = 50%. Fixture E (five successes, one failure, five-second window): 1 success/s, 1/6 = 16.67% errors, 130 ms success median, 500 ms success nearest-rank p95. Recompute from the original fixture in Project 03, not from this answer alone. With zero successes, report no successful latency statistic; do not replace it with zero.

### 7.2 Common normalized resource schema and evidence classes

Reuse Project 01: `timestamp,scope,metric,value,unit,window,source,status,evidence_id`. Preserve source-specific request/trial schemas instead of forcing them into this table. Use a stable evidence ID referencing the private artifact and status. Missing values remain empty/null with explicit reason (unsupported, restricted, absent tool, timeout, parse failure, not sampled); never zero. Distinguish host, VM, container, cgroup, process, interface and device scope. Keep simulated fixtures separate from live data.

| Label | Meaning |
|---|---|
| OBSERVED | Actually executed with command/status/time/scope evidence |
| DOCUMENTED | Tool behavior established by documentation, not execution |
| ILLUSTRATIVE | Invented explanatory example |
| SIMULATED | Synthetic workload or metrics; may have been executed, but not real ML/service evidence |
| RECORDED | Historical evidence with known source/time/environment; unknown provenance stays unverified |
| CALCULATED | Arithmetic from explicit inputs |
| ESTIMATED | Planning or hypothetical estimate |
| HYPOTHESIS | Explanation awaiting discriminating evidence |
| VERIFIED FINDING | Supported within a defined scope by independent evidence and a discriminating test |
| PENDING / BLOCKED | Missing execution, access or verification; record reason and next step |

Example worksheet (ILLUSTRATIVE, not collected data):

| timestamp | scope | metric | value | unit | window | source | status | evidence_id |
|---|---|---|---:|---|---|---|---|---|
| T0 | VM | CPU execution share | 75 | % | 1 s | counter fixture | SIMULATED/valid | F01 |
| T0 | GPU alias | device activity | | % | not sampled | optional vendor tool | PENDING/device absent | G01 |

### 7.3 Diagnostic reasoning worksheet

1. Define affected work, symptom, baseline and impact; distinguish capacity, saturation, pressure and errors.
2. Confirm measurement scope and tool behavior. Inspect only relevant, authorized observations.
3. Write at least two plausible competing hypotheses, predicted evidence and a discriminating test.
4. Change one controlled variable if safe; verify correctness, compare matched results and state residual uncertainty.
5. Keep symptom, trigger, contributing conditions, verified cause and recovery distinct. If evidence is inadequate, say unknown.

| Hypothesis (illustrative) | Evidence to seek | Discriminating test / limitation |
|---|---|---|
| CPU constraint | Eligible CPUs, CPU activity, queue and throttling | Compare scoped process progress and quota counters; high host utilization alone proves neither cause nor saturation |
| Memory pressure | Available memory, paging/PSI and cgroup events | Correlate lost progress with stalls; do not create OOM or infer a leak from one RSS snapshot |
| Storage or remote data wait | Device latency/throughput, interface rates and loader timing | Compare existing authorized evidence with step timing; cached reads may hide physical I/O |
| GPU underfeeding vs compute/synchronization | Matched stage time, activity, VRAM, device entitlement | Use fixture reasoning unless authorized real hardware and aligned samples exist; occupied VRAM is not activity |
| Application rather than TCP failure | Transport, HTTP, JSON, semantic result, request ID | Reproduce 200/degraded while owned listener remains; restore only known-good mode and verify output |

## 8. Hardware-independent alternatives

| Missing capability | Safe learning alternative | Remaining live gate |
|---|---|---|
| GPU/vendor tools | Project 02 Fixture D and Lab 06 labeled GPU evidence; explain occupancy/activity | Device inventory, compatibility and actual correlation pending |
| sysstat/PSI/cgroups | Project worksheets and supplied synthetic counters; manual calculation | Real source/namespace sampling pending |
| systemd or privileged logs/trace | Mock app logs, documented behavior and authorized fixtures | Restricted service/log/tracing competency pending |
| VM admission or mandatory tools | Project 01 deterministic parser fixtures, Project 02 fixed-work reasoning, Project 03 Fixture E and negative-case analysis without live injection | Live implementation, cleanup and replay pending |

Recorded metrics count as RECORDED only with provenance. Use simulated inputs if provenance is unavailable. No hardware purchase is needed to complete a conceptual exercise. Do not present a fixture pass as live compatibility or safety verification.

## 9. Documentation, privacy and reproducibility

Keep artifacts in separate newly created private learner workspaces. The following is a suggested **learner submission layout**, not a modification of the curriculum tree or a mandate to rename project-specific files:

```text
linux05-submission.<unique>/
├── admission-and-versions.md
├── project01/                 # actual collector files, fixtures, bundles
├── project02/                 # actual trial files, oracle and report
├── project03/                 # actual mock files, JSONL, incident dossier
├── tests/                     # expected vs actual, independent replay
├── raw-private/               # access restricted, never public by default
├── sanitized-reports/         # separately checked disclosure-safe copies
├── evidence-index.md
├── SHA256SUMS                 # explicit reviewed files only
└── cleanup-and-review.md
```

Each project retains the exact local filenames used by its implementation. Document how to reproduce from a new approved workspace: prerequisites, script versions/hashes, exact commands/arguments, fixtures, independent expected outputs, expected nonzero paths, actual results, status, and cleanup. Keep required failures and partial outputs distinct from accepted results. A manifest should name only reviewed known files (not itself); a digest detects changes relative to a trusted reference but does not establish authenticity, truth or confidentiality.

Never publish hostnames, usernames, serials, UUIDs, real addresses, credentials, customer data, environment variables, unrelated process command lines, raw logs or other identifying data. Review raw artifacts privately, redact or omit as necessary, and create a separate sanitized manifest. Do not weaken policy to obtain a missing metric. Use the upstream data handling and retention rules. If an artifact contains a secret, stop dissemination and follow the authorized incident procedure.

**Evidence index template:** project/run, claim, evidence ID, artifact alias/path (private index), source/version, scope/window/unit, evidence label, expected vs actual, status, digest, reviewer, limitation, next test.

**Cleanup ledger template:** owner, resource alias, create/start time, verified identity, expected lifetime, stop action/status, wait/reap result, listener/descriptor closure, known files retained or individually removed, rollback validation, remaining issue. Do not recursively delete a path. Keep evidence until review; remove only explicitly identified owned artifacts after checking scope.

## 10. Acceptance, independent mastery and progression

Use the roadmap's common acceptance areas below for preparation and each project-specific checklist for the exact tests. The forthcoming [project-acceptance-criteria.md](project-acceptance-criteria.md) will establish the module-wide framework; do not invent its final scores or certify it in advance. Project 02 contains a proposed 80/100 rubric, subordinate to mandatory gates and the final reviewed criteria; it is not a universal module score. Map statuses without erasing distinctions: PASS, FAIL, PENDING/BLOCKED or CONCEPTUAL-ONLY. Conditional evidence remains pending for full live acceptance.

| Common gate | Evidence required |
|---|---|
| Authorization and safety (veto) | Admission, owner/scope, budgets, stop rules, no unrelated changes |
| Privacy (veto) | Private raw evidence, sanitized review, no secrets or unrelated data |
| Functional correctness | Independent oracle, positive/negative cases, unchanged intended results |
| Measurement integrity | Defined metric, units, scope, window, version, comparable baseline, explicit missing data |
| Diagnosis/evidence | Alternatives, discriminating test, calibrated finding, evidence IDs |
| Recovery and cleanup | Known-good state, appropriate rollback, functional checks, owned resources closed/reaped |
| Reproducibility | Fresh permitted replay, manifest, dependency matrix, original inputs intact |
| Scope/communication | Report, trade-offs, limitations, next experiment and technical defense |

Every applicable mandatory check must pass; no aggregate score overrides a veto. Record why a gate is blocked, remediation, owner and retest. Do not confuse completing a file with passing a learner gate. Do not mark conditional hardware work as observed live competency.

### 10.1 Independent assessment workflow

- Before consulting the reference output, predict results and write the expected-output oracle or reasoning on paper/in private notes.
- Ask a mentor or peer to choose a new small fixture or failure case within the approved envelope, not a hazardous stressor. Preserve their expected results separately.
- Reproduce the permitted project in a fresh workspace from the documented inputs, without copying normalized output. Compare independent calculations and actual statuses; retain negative evidence.
- Explain the code, causal reasoning and recovery without AI assistance first. If a gap emerges, use the named lesson/lab for remediation, then repeat on a new case.
- Ask the reviewer to check safety, privacy, correctness, units, scopes and the manifest. No peer available: record self-review and independent-review pending, rather than claiming external signoff.

| Independent challenge | Minimum evidence |
|---|---|
| Project 01 | Change a counter fixture, reject a reset/malformed value and prove previous valid report survives a failed run |
| Project 02 | Change the illustrative loader duration, calculate expected rate, verify same five records, defend quota vs loader hypotheses |
| Project 03 | New approved synthetic failure or fixture, classify failure layer, calculate success-only latency/error fraction, defend rollback and recovery |

### 10.2 Progress tracker (initial learner state)

| Item | Learner status | Evidence / remediation |
|---|---|---|
| Upstream mastery and G3/G4 admission | Not assessed | |
| Required labs | Not assessed | |
| Project 01 implementation + independent defense | Not assessed | |
| Project 02 investigation + independent defense | Not assessed | |
| Project 03 incident report + independent defense | Not assessed | |
| Safety/privacy and cleanup review | Not assessed | |
| Module-wide acceptance review | Pending scheduled criteria and learner evidence | |
| Module 06 handoff | Pending | |

## 11. Engineering application and next handoff

Software and backend engineers use this method to isolate process or request problems; data engineers diagnose ingestion and I/O; DevOps/SRE/platform engineers use host evidence and safe recovery; ML/MLOps engineers compare stage progress with resource allocation; GenAI/agent and AI infrastructure engineers distinguish service correctness, latency, accelerator activity and cost. Solution engineers communicate limitations and verification scope. None of these projects grants production incident authority or validates real model training/serving performance.

For resource economics, relate cost to useful correct work, not utilization alone. A higher worker count can increase memory/I/O and degrade tail latency; finer sampling can increase overhead. With a hypothetical fixed cost of 18 units and 900 versus 600 successes, cost per success is 0.02 versus 0.03 units (CALCULATED, not billed). Do not project real cloud savings from a tiny synthetic experiment. No paid services are needed.

After project acceptance, transfer the monitoring toolkit, training report and incident dossier to `06-Integrated-Capstone-and-Linux-Readiness/`. Reuse them in end-to-end Linux data-to-AI operations, multi-host troubleshooting simulation, incident diagnosis/evidence review, capstone acceptance and portfolio evidence. The capstone independently assesses readiness; all pending live, review and freeze conditions travel with the evidence.

Return to the module-level [README.md](../README.md) when available and consult [project-acceptance-criteria.md](project-acceptance-criteria.md) before formal acceptance. Do not advance the module or claim mastery on the basis of guide generation alone.
