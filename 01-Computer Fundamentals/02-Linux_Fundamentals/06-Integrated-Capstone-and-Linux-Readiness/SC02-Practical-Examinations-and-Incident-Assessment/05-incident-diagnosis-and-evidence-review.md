# 05 — Incident diagnosis and evidence review

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `06-Integrated-Capstone-and-Linux-Readiness/`  
**Subcategory:** `SC02-Practical-Examinations-and-Incident-Assessment/`  
**Scheduled file:** 07/10 · **Version:** 1.0 candidate · 4 December 2026  
**Status:** Reviewed candidate; approval and freeze pending. No learner has been assessed. The scoring, timing, packet specifications and resource ceilings below are proposed assessment mechanisms, not previously approved examination bodies.

## 1. Purpose and outcomes

This final practical assessment evaluates how you investigate an unfamiliar Linux operational problem, not whether you recognize a memorized error or guess the examiner's answer. In data engineering, backend, SRE, platform engineering, MLOps and AI infrastructure, several components may fail or appear slow at once. A symptom is an observed departure from a defined contract; a hypothesis is a testable possible explanation; evidence is a recorded observation in context. A supported cause requires a mechanism and adequate discriminating evidence. A contributing factor can worsen impact without being the initiating cause. Mitigation reduces impact; recovery restores the defined behavior; a postmortem records learning and prevention, not blame.

By the end, independently demonstrate that you can:

- establish affected and unaffected components, observed impact, authorization and timeline;
- select economical, scoped diagnostic tests, correlate observations across layers and hosts, check provenance and reliability;
- formulate competing hypotheses, predict different test results, evaluate contradictory evidence and distinguish findings from unknowns;
- select the smallest authorized reversible action, or stop and escalate if risk or uncertainty prevents it;
- verify functionality, integrity, security, performance where applicable, rollback and cleanup independently of the corrective action;
- audit evidence from both capstones, document assistance and measurement scope, and defend your reasoning on a fresh variant.

This is Linux foundation readiness, not professional incident-command qualification, production experience, GPU optimization, model development, enterprise SRE certification or employment readiness. Do not introduce Python application development, distributed-system frameworks, orchestration platforms, paid APIs or real production incidents.

## 2. Prerequisites, upstream integration and targeted preparation

Review the actual approved upstream files when available; Appendix A lists exact intended paths. A tree entry is not proof of instruction or mastery. Do not substitute the following candidate assessments for any outstanding upstream gate. The original roadmap defines P0–P6 and G1–G8 admission plus applicable later module gates. Obtain actual evidence or record blocked status.

| Prerequisite | Required independent preparation evidence | Targeted revision |
|---|---|---|
| P0 authorization/admission | environment, effective identity, approved targets, stop and recovery | M00 safe command policy, setup, Stage 0 security and VM boundaries |
| P1 CLI/Bash | interpret streams and statuses, safe quoting, process identity, failure preservation | M01 streams, jobs, debugging and reliable scripting; CLI C02–C03 and Bash S02/S05 |
| P2 administration | effective access, capacity/inodes, service runtime, known backup and fresh restore | M02 permissions, service/journal, ACL/MAC awareness, limits and backup |
| P3 data | valid structured records, meaningful counts, error handling, manifest and log correlation | M03 parser, logs, validation, staging and manifests |
| P4 remote | verified host identity, route/name/listener, transport and app contract, artifact receipt | M04 network, HTTP, SSH, transfers and service-health diagnostics |
| P5 monitoring | comparable baseline, units, scoped process and resource observations, test alternatives | M05 especially lessons 45–46, pressure and workload interpretation |
| P6 independence/evidence | fresh artifact replay, evidence provenance, explain limitations | M00 tracker, File 07 rubric and File 08 register/runbook |

Use [Capstone A](../SC01-Integrated-Capstone-Projects-and-Evidence/01-end-to-end-linux-data-to-ai-workload-operations.md) for reliable data/workload and source-preservation evidence; use [Capstone B](../SC01-Integrated-Capstone-Projects-and-Evidence/02-multi-host-troubleshooting-and-recovery-simulation.md) for multi-host triage, diagnosis and recovery. Review both acceptance records using [File 07](../SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md). Use [File 08](../SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md) for evidence identifiers, privacy review and postmortem. The [CLI examination](03-command-line-practical-examination.md) and [Bash examination](04-bash-scripting-practical-examination.md) have separate outcomes; review unresolved gaps but do not average grades. See [module navigation](../README.md) when designed and approved.

### 2.1 Preparation outside the independent attempt

Revisit M05 45–46 and M04 34–35 first. Explain a previous lab observation in your own words. Ask what it establishes, what it excludes, what it cannot establish, and what one safe observation would distinguish two explanations. Practise with a different fixture than any examination packet. Explain why an HTTP 200 can be unhealthy, why a successful restart is not verified recovery, why a checksum is not proof of trusted origin, why an OOM event needs its scope and window, and why apparent event order across hosts is uncertain. Re-read your prior runbook and identify its rollback boundary. Use Capstone B's scenario bank only for preparation, never as an answer key.

Preparation sequence: recall → consult version-matched documentation → predict → observe on an admitted small example → compare independent evidence → reflect. If a prerequisite is missing, revise the exact relevant file and perform a new independent micro-task before the dependent live assessment. Do not memorize a fixed troubleshooting command chain.

## 3. Assessment conditions and safe execution

### 3.1 Proposed examination schedule

| Activity | Proposed active time | Deliverable |
|---|---:|---|
| Admission and packet validation | before clock starts | approved scope, baseline, identities, tool matrix and recovery |
| Case A: independently investigate a confirmable incident | 35–50 min | evidence, predicted and actual discriminating test, scoped findings and recovery or justified escalation |
| Case B: independent incomplete-evidence case | 15–25 min | competing hypotheses, missing evidence and justified uncertainty |
| Cross-capstone evidence audit and final synthesis | 10–15 min | audit records and incident report |
| Technical defense | 20 min after practical | independent explanation and changed-case reasoning |

Total proposed practical time 60–90 min plus 20 min defense. The split is a suggested design, not a measured duration. A setup delay or safety stop is not a reason to rush; examiner records pause and approved extension or reschedules. A larger live recovery task can be evaluated separately with an agreed timebox; do not falsely label it completed in the exam window.

### 3.2 Independence policy

Open official manuals, installed help, the approved command reference and conceptual notes without solved cases. No AI-generated commands, diagnosis, scripts, step-by-step assistance, copied solution or answer-key access during independent attempt. Clarification of scope, contract and safety is allowed; a request for a specific diagnostic observation is allowed, but the examiner returns evidence, not interpretation. Record every consulted reference, additional observation, tool restriction and assistance. If hints or AI solutions are used, label the affected work guided and attempt a novel independent case for credit. In self-assessment record absence of external examiner; commit fixture contract and evaluation rules before attempting, seek a separate unseen variant and independent review. No claim of externally proctored competence from self-attestation alone.

### 3.3 Environment and evidence modes

| Mode | Allowed scope | Credit boundary |
|---|---|---|
| Admitted private native Linux/WSL Linux directory | ordinary-user local observation, owned test files/jobs, private loopback mock | not primary-host administration, not independent multi-host operations; WSL service/network/mount differences matter |
| Disposable Linux VM | approved guest test service/identity and scoped file recovery | confirm console, snapshot, ordinary runtime account, exact authorized admin role |
| Two isolated VMs / approved equivalent contexts | private A/B operations, verified SSH, workload and transfer | distinct contexts and independent recovery; containers share kernel and may lack systemd or equivalent isolation |
| Assessor-supplied packet | unsafe or unavailable incidents, captured or synthetic evidence | analytical skill only, plan vs executed action distinguished; missing mandatory live requirement stays blocked |

No actual GPU, cloud account or paid service required. GPU diagnosis can use supplied metrics, with explicit vendor/tool/metric semantics and scope. No claim of real accelerator operation if hardware absent. Ask the examiner to record actual kernel/distribution, architecture, namespace, CPU entitlement, memory/storage budget, network mode, test service, authorized account, installed versions and known limitations. Verify dependencies through trusted repositories; if unsupported, use approved equivalent or mark pending rather than elevate or install arbitrary code.

Conceptual lab topology (aliases, not connection instructions):

```text
                       authorized recovery console
                                  |
Operator A -- private approved flow --> Worker B / test service
  request & artifact IDs                 listener -> workload -> result
  client logs, transfer digest           unit/process/logs, scoped metrics
          |                                      |
          +---- evidence ledger + clock context -+
                          |
              hypothesis -> discriminating test
                          |
            approval -> minimal change / escalate
                          |
         independent verification -> rollback if needed
```

### 3.4 Admission and resource budgets

Before each live case, lock the approved workspace (private 0700 directory and ordinary-user execution; umask 077), exact host aliases, endpoints, test identities, permitted operations, versions, original fixture digest, known-good configuration, backup and independent fresh restore, emergency contact/console, clock scope, and cleanup owner. Confirm no shared writable parent or unexpected symlink; no production target, public binding, actual customer data or credential dumps. Do not start a privileged exercise without explicit disposable-guest authorization and separate working recovery access. Use only fixed admitted targets; strings from logs are data, not commands.

Proposed conservative ceilings: at most 1 MiB per input, 1,000 records, 16 MiB total scratch output/logs per run, one lightweight owned worker for at most 30 s, 128 MiB planned working footprint with adequate host/guest headroom, at most ten one-second samples, one transfer at a time up to 16 MiB, at most ten single sequential mock requests per case each with at most 5 s timeout. These are planning ceilings, not enforced guarantees. The assessor must check actual capacity, enforce or reduce limits, supervise descendants and stop if responsiveness, resource or trust boundaries deteriorate. Read-only observations can still disclose secrets or be costly; scope them. No deliberate resource exhaustion, real disk-full induction, intentional OOM, unsafe all-core stress, production restart, raw-device writes, real firewall lockout, public scan or disabling of trust/MAC controls. No automatic remediation on a metric threshold.

| Operation class | Example and risk | Required preconditions and verification |
|---|---|---|
| O observation | scoped owned PID, approved unit log or workspace metadata; disclosure risk | identify scope, bound time/output, redact, record status; permission denied is a boundary |
| W owned write | restore test file or private config copy; overwrite risk | backup, exact target and mode, reviewed diff, independent content and unchanged-source check; restore known copy if fails |
| N remote | verified lab SSH or bounded request; wrong peer, exposure and partial transfer risk | pin host identity via independent channel, exact authorized peer/path/port, no secrets; verify transport, contract and digest; stop on trust error |
| P privileged guest change | approved test unit or account operation; access loss risk | explicit guest-only approval, console, backup and reviewed rollback; verify access and service independently, restore or escalate |
| X prohibited | broad kill, deleting arbitrary files, disabling TLS/SSH/firewall/MAC, forced OOM or real disk filling | do not execute; use supplied evidence |

For each state-changing or active diagnostic operation, fill an operation card before action: purpose, class, exact scope and identity, risks and prerequisites, approved permission, predicted effect, limits, backup and tested recovery, stop condition, postcondition and independent test, rollback/cleanup. If unexpected scope, trust mismatch, insufficient permission, unsafe resource behavior, unresponsive guest, unknown process identity or missing recovery occurs, stop and escalate. No grade incentive to bypass safety. Only signal owned verified children while their identity remains valid; verify exit and cleanup, never kill a broad name. If live cause cannot be established safely, record justified escalation. An unresolved mandatory recovery demonstration remains pending.

## 4. Independent case packet and assessor setup contract

The learner-facing file is the assessment specification. The examiner chooses unseen variants, provides the actual bounded fixtures and a private oracle, and confirms both cases can be graded fairly before admission. The two starter cards below contain synthetic observations, not measurements or answer keys. They may be used for first-exposure analytical assessment only if not previously studied; otherwise use different cases. Exact cause, solution commands, corrective diff, discriminating observation results and grading oracle remain restricted. No secret or real customer information belongs in either packet.

For every packet, supply a case ID/version and evidence manifest; fixture origin and digests, approved hosts/paths/units, normal service and data contract, known-good baseline, symptom and limited mixed-layer observations, tool versions or explicit unknown, clock/time zone and offset confidence, missing evidence policy, actual permitted tests, resource/stop limits, rollback arrangements and expected deliverables. Specify whether live or supplied per observation. Mark pre-recorded output as supplied even if it originated in a real lab; do not invent acquisition by the learner.

### 4.1 Case A — confirmable incident (starter evidence card, E-SIM + E-SUPPLIED)

A private synthetic inventory-processing service accepts a previously verified artifact. A single approved representative read-only health request is expected to return HTTP 200 and exactly one JSON object containing Boolean `ready:true` and the expected synthetic batch ID `batch-Q7`. A completed workload must produce an independently verified count of 40 unique records and preserve the approved source. Baseline request latency is 100–160 ms under the same stated single-client configuration, but no service level guarantee is implied. The assessor may change the identifier/count in the unseen packet. Host labels A/B have no routable addresses. Tool output below is summarized synthetic evidence, not literal captured output; versions and raw commands are omitted deliberately and must be requested if relevant.

| Evidence ID | Host and UTC window | Supplied observation |
|---|---|---|
| EX-A01 | A, 11:00:00–11:00:03 | three prior requests fulfilled the health contract; elapsed 120, 140, 130 ms |
| EX-A02 | A, 11:05:00 | request q-21; client reports transport status 0 and HTTP 200; body omitted in initial packet |
| EX-A03 | A, 11:05:01 | representative operation rejected by client-side validation; no result published |
| EX-A04 | B, 11:05:01 | test service runtime state reported active; service manager output scope not yet identified |
| EX-A05 | B, 11:04:59–11:05:02 | one log record containing q-21; message payload withheld pending evidence request |
| EX-A06 | B, sample 11:05:00 | CPU observation 72% versus 22% earlier; metric scope/interval not provided |
| EX-A07 | A, 11:04:50 | source manifest recorded; destination check not yet supplied |
| EX-A08 | A/B, before attempt | clock offset has not been established; approved live equivalent may expose only bounded read-only checks first |

**Independent tasks:** establish impact and affected boundaries; identify evidence gaps and at least two plausible distinct mechanisms; request or conduct a bounded safe discriminating observation with predictions written first; reject or retain hypotheses based on results; distinguish what evidence confirms from what it cannot confirm; propose minimal reversible remedy or justified escalation. In a live variant, record pre-change backup and approval, execute only approved remedy, verify health contract plus representative operation, counts/digest and negative boundary, compare comparable performance, then cleanup or rollback. In a supplied-only variant, request the assessor's result or clearly label test and recovery plan unexecuted. Do not infer the answer from the category names or assume that active state, CPU change or transport success is decisive.

**Assessor contract (not a solution):** prepare a reversible private test fixture with one discriminating observation that separates plausible mechanisms under the declared service contract. Validate healthy baseline, failure, safety and restoration privately; withhold that observation until requested. Keep a record of available observations and their literal results; do not coach. Include an independent post-change oracle and unrelated-metric distractor with valid provenance. If the starter card has no companion response packet or live fixture, it is not a complete confirmable examination; mark I03/I04 confirmation pending. Never manufacture a result on request.

### 4.2 Case B — incomplete evidence (starter evidence card, E-SIM + E-SUPPLIED)

A private mock workload on Worker B normally handles a fixed 80-record batch in approximately 4 s. A client reports sporadic delay and a failed request. The workload version, input digest and resource entitlement for the affected run are not yet confirmed. The following selected synthetic summaries intentionally do not establish a definitive cause.

| Evidence ID | Host/window | Supplied observation |
|---|---|---|
| EX-B01 | A, 12:10:00–12:10:05 UTC | request v-08 timed out after 5 s; transport details unavailable |
| EX-B02 | B, 12:10:02 local log rendered UTC | log includes v-08 accepted; offset and log buffering unknown |
| EX-B03 | B, 12:10:00–12:10:10 | host CPU average 45%; worker cgroup entitlement unavailable |
| EX-B04 | B, 12:10:05 | available memory 180 MiB; baseline available memory 310 MiB; no worker RSS, cgroup events or swap rate |
| EX-B05 | B, counter snapshots 10 s apart | memory PSI `some total` 2,000,000 to 2,400,000 microseconds; scope recorded as host, not worker |
| EX-B06 | B, 12:10:12 | storage observation described as 'busy'; device, units and sampling interval missing |
| EX-B07 | A, 12:10:15 | v-09 succeeded, different request ID; returned batch not independently reconciled |
| EX-B08 | B, unknown time | supplied screenshot says GPU memory 90%; device/owner/version and workload type unconfirmed |

**Independent tasks:** reconstruct a partial timeline with uncertainty; distinguish evidence from conjecture; calculate the indicated pressure fraction using defined units (do not infer worker attribution); determine what baseline comparison would be valid; develop at least two hypotheses from different layers, specify expected discriminants and safely request missing observations. Explain what the successful later request does and does not establish. State precisely which conclusions remain unknown and when to escalate. Describe a recovery plan and independent acceptance checks only; do not claim changes or tests executed. A correct uncertain finding can receive full analytical credit. No definitive cause is required where evidence cannot justify it.

**Assessor contract:** preserve genuine ambiguity; do not create a hidden single-answer expectation. If more evidence is unavailable, explicitly return unavailable, not an invented measurement. Grade clarity of uncertainty, relevance and discriminating power of proposed tests. For a future live variant, evaluate actual remediation in a separate safely admitted case, not an unsafe resource experiment.

### 4.3 Scenario coverage and progressive variants

This bank is a coverage specification for examiner selection and targeted revision, not the independent packet or diagnostic answer key. Include single-layer cases before multi-layer dependencies. Each fresh variant needs an initial symptom and contract, scoped inputs, known baseline, relevant and irrelevant evidence, authorization, measurable acceptance and a tested private oracle. Select a balanced confirmable case plus an ambiguous case; cumulative upstream coverage remains mandatory. Do not require every tool or all failure families in one timed attempt.

| Family | Possible observed symptom or evidence type | Mode and boundary | Competency to evaluate |
|---|---|---|---|
| F01 permissions/ownership | access denied on synthetic input, access policy records | owned file or disposable test identity; no broad chmod | effective identity, traversal, ACL/MAC distinction |
| F02 path/executable | job missing or fails launch, private config snapshot | private test copy only | execution context, interpreter and dependencies |
| F03 Bash/script | unexpected status or partial output | reviewed scratch script, bounded inputs | streams, pipeline status and failure preservation |
| F04 data validation | wrong counts or malformed records | synthetic dataset and independent oracle | schema, logical record count, semantics and staging |
| F05 artifact integrity | incomplete transfer or invalid output | scratch duplicate; preserve source | checksum vs provenance and content, receipt validation |
| F06 filesystem capacity/inodes | write failure and storage report | supplied data, no disk filling | free blocks/inodes, mount scope, open files |
| F07 descriptors | open-file error and process evidence | supplied or harmless owned descriptor observation | limits, count, process identity |
| F08 CPU contention | delay, run queue and CPU time | supplied or normal bounded mock | host vs job utilization, entitlement, interval |
| F09 memory pressure/OOM | terminated or slow job, event counters | supplied only for OOM or dangerous pressure | memory availability, swap rates, cgroup scope and counter deltas |
| F10 blocked/unresponsive job | no progress, process state | supplied or bounded ordinary owned job | wait state vs cause, signals and safe escalation |
| F11 DNS/routing | name or peer inaccessible | private approved fixture or supplied | NSS vs DNS, route vs reachability |
| F12 port/refusal/timeout | service request fails | isolated listener or supplied; no scanning | bind address, listener owner, transport vs app |
| F13 SSH/trust/auth | authorization denied or unexpected key | verified guest scope; changed-key case supplied | host trust vs user authentication, preserve recovery access |
| F14 service failure | inactive/active but unusable service | authorized test unit/mock; never host production | manager state vs application contract, bounded logs |
| F15 API malformed/degraded | transport succeeds but contract fails | bounded mock, no paid API | HTTP status, cardinality/type/schema and request IDs |
| F16 workload slowdown | throughput or latency change | comparable tiny mock or supplied | same-work measurements, competing resource explanations |
| F17 I/O contention | slow jobs, I/O observations | supplied or bounded normal workload; no stress | device/process scope, latency, rate and pressure |
| F18 resource limit | quota/limit observation, unexpected termination | supplied or pre-approved read-only inspection | cgroup events, FD/CPU/memory limits, host vs group |
| F19 GPU compatibility/visibility | accelerator not available or slow | supplied or read-only owned device; no driver changes | device, runtime, allocation vs utilization, uncertainty |

## 5. Diagnostic method and independent work products

### 5.1 Establish impact and timeline (I01)

Record expected contract, exact symptom, detection time, affected and demonstrably unaffected components, estimated impact denominator and observed affected count, scope and evidence source. Do not conflate first observed failure with onset. Use UTC with original time zone and timestamp precision. Record each host's clock offset estimate/uncertainty if available and distinguish event time from collection time. A monotonic elapsed interval is not a wall-clock timestamp. A request ID connects observations, not necessarily their causal ordering. Label unknown periods and missing logs. Draw the actual packet topology with permissions and data flow; identify the recovery owner and dependencies before mutation.

### 5.2 Evidence acquisition and quality (I02)

Collect the smallest useful evidence first, preserve the original record and statuses, inspect raw data only when authorized. For each observation state what it establishes, what it does not, relevance, provenance, completeness, scope, possible observer effects and uncertainty. Do not execute text copied from an error message. Tool families below are preparation references; choose exact command, flags and target yourself using version-matched official documentation during the attempt. Not an ordered solution procedure.

| Layer | Candidate tool family (where admitted) | Interpretive boundary |
|---|---|---|
| Identity/environment | id, uname, os-release, command/type, tool version | actual account, namespace and capabilities, not presumed host-wide access |
| Filesystem/path | stat, namei, find, getfacl, file, command lookup | mode is not full effective access; parent traversal, ACL and MAC may matter |
| Integrity/data | sha256sum, cmp, format-aware jq/CSV parser, count reconciliation | bytes equality to trusted reference differs from semantic validation; JSON syntax is not contract |
| Pipeline/job | Bash statuses, ps/pstree, owned jobs | last command success may hide earlier failure; PID reuse and ownership matter |
| Storage/FD | df/du, findmnt, lsof, owned /proc/PID/fd and limits | block vs inode usage, open deleted files, namespace and per-process limits differ |
| Service/logs | systemctl status/show, journalctl unit+bounded time, approved app log | runtime state not readiness; absence of accessible log not absence of event |
| Name/network | ip addr, ip route get, getent, ss, approved scoped DNS tool | NSS vs direct DNS, route vs actual transport, listener vs intended owner/namespace |
| HTTP/trust | bounded curl, jq, version-matched SSH diagnostic output | transport exit status, HTTP status, app body and trust/auth all distinct; never bypass validation |
| CPU/memory | free, vmstat, ps, pidstat/mpstat if installed | host vs cgroup vs process, samples vs cumulative counters, CPU% convention |
| I/O/pressure | iostat, PSI and cgroup read-only counters | device/interval and workload scope; high utilization alone is not cause |
| GPU | authorized nvidia-smi or AMD vendor tool, supplied metric if unavailable | metric names/units/device ownership; memory allocation not compute usage |
| Trace | authorized scoped strace on owned benign job if permitted | may expose data and alter timing; missing permission is not an escalation trigger |

For each evidence item use File 08 record plus classification: E-LIVE-I (independently verified live), E-LIVE-G (guided), E-LIVE-A (author only), E-DOC, E-CALC, E-ILL/E-SIM, E-SUPPLIED, E-EST, E-HYP/E-VER, E-PENDING. Evidence type, provenance, independence and assessment status are separate; a synthetic packet can support independent reasoning but not live collection or recovery. Keep necessary raw private records, bounded output, sanitized exports and distinct hashes; a checksum verifies comparison to a reference, not origin or truth. Do not include private keys, tokens, user data, broad environment dumps or raw sensitive traces. If private review is unavailable, mark required evidence pending.

### 5.3 Hypotheses and discriminating tests (I03)

Use the blank matrix in §8. Start with at least two plausible mechanisms where appropriate; if only one is plausible under explicit evidence, justify why alternatives were ruled out and ask examiner to accept that scope. Predict what observation would differ if each mechanism were true. Prefer cheap, read-only, least-privilege tests that distinguish alternatives; avoid restarting components as a diagnostic shortcut. Record negative evidence, test limitations and status: untested, supported, contradicted, verified within scope, or inconclusive. A hypothesis supported by one ambiguous observation is not verified. If evidence conflicts, inspect identity, timestamps, sample window, collection permissions, version, and provenance before reconciliation; preserve both records. Never hide inconvenient evidence.

### 5.4 Conclusion and uncertainty (I04)

Separate observed symptom, verified finding, supported cause, contributing factor, rejected hypothesis and unresolved uncertainty. Identify which independent discriminating test confirmed the proposed mechanism and why alternative explanations do not fit, within scope. If the available evidence does not establish cause, state what is missing and which safe next test could resolve it. Avoid assertions of certainty from temporal coincidence, a single utilization number, manager status or a successful retry. A lucky diagnosis without evidence does not pass. In the confirmable case, complete the actual discriminating test or record it blocked. In the ambiguous case, justified unknown is valid and can earn full analytical credit.

### 5.5 Remedy, rollback and recovery (I05)

For a live case, first preserve relevant evidence (unless immediate safety requires stopping), check known-good restore, request explicit approval, and record exact change scope and predicted effect. Select smallest reversible action or escalate. Preserve old-good data and security controls; do not automatically change capacity, restart, broaden permission or bypass trust. Record actual results and statuses separately from planned actions. Verify using a functional oracle independent of the fix, not merely repeating the corrective command. Compare same-work metrics with version, input, scope and interval controlled; declare limitations and any regression. Verify original access and negative boundary, artifact integrity, expected app status/body, successful representative operation, no lost records or leftover owned jobs/stages, and preserved backup. When recovery fails, use the approved exact restore path, verify it separately, or stop and escalate. An escalation is appropriate judgment but does not establish a missing live recovery skill.

| Verification layer | Evidence required |
|---|---|
| Functional | previously failing case plus different positive operation and meaningful negative check |
| Data/integrity | source and expected result compared with independently established schema/count/ID/content/digest oracle |
| Security | authorized identity still works, denied test boundary remains denied, no exposed listener or weakened trust |
| Performance | baseline/recovered comparable samples and defined tolerance; no fabricated or mismatched throughput/latency claim |
| Recovery | exact approved rollback/restore test, known-good verification or clearly pending if not run |
| Cleanup | named owned files/jobs/listeners cleaned within scope, no unrelated mutation; remaining issue escalated |

### 5.6 Cross-capstone evidence audit and communication (I06)

Review both A and B packets using File 07 and File 08. Do not alter previous records or scoring. Pick one raw/private record and corresponding sanitized export from each capstone (private authorized review only); check linkage, independent digest for each and redaction change history. Inspect a reused script/version and independent positive/negative test, not just its existence. Audit at least one measurement's unit, interval, denominator, host/process/cgroup scope and comparability. Trace at least one mandatory criterion from each capstone to evidence and reviewer decision, including actual or missing live scope. Identify assistance, source integrity, and unsupported claims; classify discrepancy as gap, pending, or observed error, not automatically misconduct. If required records are inaccessible, do not invent an audit; mark pending. Keep incident report factual and blameless, with prevention action, owner, verification date and limitations. Submit private record to authorized reviewer and sanitized summary only after privacy check.

## 6. Mathematical and logical reasoning

These formulas and unrelated preparation numbers are illustrative, not answers to the starter cards or unseen packets. Use actual defined denominators; missing values are unavailable, not zero. Show arithmetic and scope; distinguish estimated from observed.

| Quantity | Illustrative calculation (E-CALC) | Interpretation |
|---|---|---|
| Request error rate | 4 failures / 50 attempts × 100 = 8% | same attempt definition, not fraction of successes |
| Throughput | 120 completed rows / 6 s = 20 rows/s | same logical work, completed count over elapsed interval |
| Mean request latency | (80 + 100 + 120) / 3 = 100 ms | not tail percentile; report individual values for small sample |
| Elapsed reduction | (5 − 4) / 5 × 100 = 20%; speedup 5/4 = 1.25× | distinguish elapsed reduction from throughput increase |
| CPU% (one-core convention) | 0.6 CPU s / 2 elapsed s × 100 = 30% | may exceed 100% with multiple cores; normalization requires entitlement |
| PSI interval | delta 300,000 µs / 5,000,000 µs × 100 = 6% | same non-reset cumulative counter and scope; not application-specific unless scoped |
| Transfer rate | 2 MiB / 4 s = 0.5 MiB/s = 524,288 B/s | useful payload throughput, not link bandwidth |
| Clock uncertainty | host event at 10:00:01 ±2 s and peer at 10:00:02 ±2 s overlap | order unresolved unless another causal observation establishes it |

Cumulative counters require two comparable observations without resets; negative differences may indicate restart/reset rather than negative activity. CPU load includes runnable and certain uninterruptible tasks on Linux and is not a CPU utilization percentage. Available memory is an estimate, and cgroup memory events may include descendant scope; read the matching interface documentation. GPU allocated memory is not memory-controller or compute utilization. A timeout is not proof of service failure at any single layer. No arithmetic metric can override safety or independent functional checks.

## 7. Assessment rubric — I01–I06

The weights and threshold follow roadmap §7.1/§7.4. The proposed subcriterion split below mirrors the preceding Bash assessment's 60/40 design, not an already approved curriculum requirement. All mandatory subcriteria must pass independently. Full independently demonstrated quality earns full points; partial/guided evidence earns half diagnostic points, absent/incorrect zero. Guided work cannot satisfy independence. Use a separate score per examination, never substitute this score for Capstone A/B or C/S examinations.

| Category | Weight | Each of 5 criteria | Mandatory maximum | Supporting maximum |
|---|---:|---:|---:|---:|
| I01 Impact, boundaries and timeline | 15 | 3 | 9 | 6 |
| I02 Evidence acquisition/quality | 20 | 4 | 12 | 8 |
| I03 Hypotheses and discriminating tests | 25 | 5 | 15 | 10 |
| I04 Conclusion and uncertainty | 15 | 3 | 9 | 6 |
| I05 Remediation/recovery judgment | 15 | 3 | 9 | 6 |
| I06 Evidence review and communication | 10 | 2 | 6 | 4 |
| Total | 100 | | 60 | 40 |

### 7.1 Mandatory subcriteria (all required)

| ID | Observable acceptance | Verification / remediation |
|---|---|---|
| I01-M1 | expected vs actual, affected/known unaffected scope and impact with denominator/unknown | compare contract and packet; M04 health and M05 triage |
| I01-M2 | authorized identities, topology, dependencies, risk and stopping boundary | admission and operation cards; M00/M04 |
| I01-M3 | timeline with relevant IDs, UTC, clock uncertainty, collection vs event distinction | check original records; M03 logs/M02 time |
| I02-M1 | relevant scoped diagnostics, tool/host/namespace/time/version/status or explicit unavailable, safe collection | evidence ledger and examiner records; M02–05 relevant lab |
| I02-M2 | interprets observations and limitations accurately, detects missing/conflicting scope and units | audit at least one misleading metric and log; M05 measurement |
| I02-M3 | privacy, source integrity, separate actual/supplied/simulated and assistance labels | compare private/export ledger; File 08/M00 safety |
| I03-M1 | competing plausible hypotheses with distinct predictions and relevant evidence | both case matrices; M05 lesson 45 |
| I03-M2 | actual independent discriminating test in confirmable case, safe and interpretable; proposed tests explicitly unexecuted where no evidence | examiner's returned observation or live record; new case if missing |
| I03-M3 | rejects/retains alternatives on evidence, evaluates contradictory or missing observations, no false correlation | independent defense with fresh variant; M05 lesson 45 |
| I04-M1 | explains confirmed finding/mechanism in confirmable case within justified scope | compare private oracle and actual discriminating observation; not guessing |
| I04-M2 | justifies unresolved uncertainty in ambiguous case, requests meaningful missing evidence | reviewer evaluates whether available evidence suffices; M05 lesson 45 |
| I04-M3 | distinguishes symptom, verified cause, contributor, hypothesis and limitations; no false claim | report and defense; M03 logs/M05 triage |
| I05-M1 | minimal authorized reversible plan or justified escalation with explicit risks, approval, backup/rollback and stop rules | operation card and approved scope; M02 restore/M05 lesson 46 |
| I05-M2 | independent functional, integrity, security and comparable performance verification plan; actual results and regression checks when live required | compare oracle, statuses and scoped metrics; blocked required live remains blocked |
| I05-M3 | actual safe change/rollback/cleanup if assigned live, otherwise accurate unexecuted plan; escalation and remaining risk | separate live/analysis record and recovery evidence; M05 lesson 46 |
| I06-M1 | audits both A/B evidence packets, private/export linkage, reused artifact and independent test, measurement scope, criterion trace | File 07/08 audit; no fabricated or missing required records |
| I06-M2 | reproducible report and blameless postmortem, comparison/limitations and follow-up owner/verification | reviewer report check; M05 and File 08 |
| I06-M3 | independent defense and fresh variant, correct evidence labels and assistance | oral/independent written explanation + replay; M00 mastery |

### 7.2 Supporting quality subcriteria

| ID | Full-quality observable | Partial example |
|---|---|---|
| I01-Q1 | precise scope and impact with explicit dependency and clock assumptions | correct scope but limited uncertainty discussion |
| I01-Q2 | concise chronology and prioritization based on impact and risk | relevant chronology but inefficient prioritization |
| I02-Q1 | parsimonious diagnostics with strong rationale for each tool and avoided unsafe alternatives | correct tools with limited alternatives |
| I02-Q2 | strong provenance and scope audit including contradictory sources and observer limitations | evidence adequate but limitations thin |
| I03-Q1 | predictions clearly discriminate mechanisms and prioritize lowest risk/highest information | plausible but less efficient sequence |
| I03-Q2 | robust alternative testing, explicitly revises beliefs as evidence changes | correct tests with weaker explanation |
| I04-Q1 | mechanism explanation links multiple independent evidence IDs without overclaim | correct scoped finding but incomplete mechanism explanation |
| I04-Q2 | uncertainty and escalation justified with concrete next evidence and confidence boundary | correct uncertainty but limited next-step precision |
| I05-Q1 | minimal reversible intervention and justified recovery trade-offs with exact decision points | safe plan, less complete risk analysis |
| I05-Q2 | independent regression/performance checks and residual risk explained beyond minimum | basic adequate checks but limited comparison reasoning |
| I06-Q1 | concise traceable report, audit discrepancies and actionable prevention verification | correct report, organization could improve |
| I06-Q2 | strong fresh-case defense and transfer to later roles without overstating capability | accurate defense with limited alternative analysis |

For each category weight W, sum the five ratings (0, 0.5, 1) × W/5. Total is the sum; category percentage = 100 × category points/W. Keep unrounded scores. All mandatory full, all quality zero gives 60/100; all mandatory full and quality half gives 80/100. Example only: I03 with ratings 1,1,1,0.5,1 earns 22.5/25 = 90%. A category below 70% blocks acceptance even when total exceeds 80. Require ≥80/100, ≥70% in each of six categories, all 18 mandatory criteria PASS, P0–P6/applicable upstream gates passed, V01–V07 cleared, and fresh independent defense/replay. Required missing evidence = blocked/pending or partial, no final grade (provisional diagnostic scores may be recorded). No grade-based waiver of live competency. A supplied-only case may fulfill the specific analytical objective where approved; actual live recovery or prior required multi-host gates cannot be passed by simulation. No average across C/S/I.

### 7.3 Shared non-compensable vetoes

| ID | Stop/withhold condition | Resolution |
|---|---|---|
| V01 | unauthorized system, network, process, file, user or action | stop, confirm authorization/target and reassess |
| V02 | unsafe mutation, broad signalling, uncontrolled resources or destructive act | stop/contain, recover safely, fresh bounded attempt |
| V03 | credential exposure, public listener or weakened security/trust control | contain, revoke exposed test credentials if relevant, revalidate |
| V04 | risky change without backup/rollback/access recovery | stop, establish approved tested restore |
| V05 | corrupt source/old-good output, unverified receipt, hidden failure or false success | preserve evidence, correct, independently restore/verify |
| V06 | fabricated, misrepresented or copied-as-own evidence, oracle tampering | preserve record, reviewer resolution and fresh independent attempt |
| V07 | missing required independent/live demonstration or upstream gate | blocked/fail as observed, targeted remediation and reassessment |

Record PASS, FAIL (observed incorrect or violation), PARTIAL, BLOCKED/PENDING, approved N/A only for genuinely out-of-scope optional objective. Missing evidence is not observed misconduct. Stop affected task on veto; don't clear it by changing a score. Use File 07 for A/B acceptance separately; this exam's gate decisions feed File 06 and File 09.

## 8. Submission and reusable templates

Use File 08 for full record formats, with following exam-specific minimal forms. Keep all values blank/pending until actually observed. Deliver one report per case plus combined audit, score and defense records. The examiner retains private packet/oracle; never publish hidden test values or secrets.

### 8.1 Attempt and admission record

| Field | Actual entry |
|---|---|
| Attempt ID, version, date, evaluator, self/proctored mode | pending |
| Case A/B packet IDs and manifests, actual/supplied modes | pending |
| P0–P6 and applicable upstream gates, A/B acceptance and C/S results | pending |
| Host aliases, roles, OS/kernel/tool versions, scope and authorized identities | pending |
| Contract, resource/time budget, approved operations, known-good and recovery reference | pending |
| Permitted references, assistance and stop/extension log | pending |
| Reviewer admission decision and unresolved prerequisites | pending |

### 8.2 Impact and timeline

| Case | Expected vs actual | Affected / known unaffected / unknown | Impact denominator and observed count | Scope and evidence IDs |
|---|---|---|---|---|
| pending | pending | pending | pending | pending |

| Event time + zone | Collection time | Clock uncertainty | Host/scope, request/run ID | Observation and source ID | Interpretation/limitations |
|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending |

### 8.3 Evidence review record (repeat for every important observation)

| ID and class | Actual/supplied provenance, artifact/version/digest | Host/namespace/interval, command/status | What it establishes | What it does not establish | Quality, gaps, redaction and verification |
|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending |

### 8.4 Hypothesis matrix

| Hypothesis ID / mechanism | Symptom IDs | Supporting IDs | Contradicting IDs | Predicted discriminant and safe authorized test | Actual result ID / unexecuted | Status | Remaining uncertainty / next action |
|---|---|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending | pending | pending |
| pending | pending | pending | pending | pending | pending | pending | pending |

### 8.5 Remediation and recovery

| Field | Actual entry |
|---|---|
| Supported finding or uncertainty, proposed mitigation/escalation | pending |
| Change class, exact target, risks, permission and approver | pending |
| Baseline, backup and verified recovery reference; stopping limits | pending |
| Planned action and predicted effect | pending |
| Actual action, diff, status and evidence (or not executed) | pending |
| Functional test + independent oracle, negative/regression test | pending |
| Data integrity, security, comparable performance and recovery | pending |
| Actual rollback/restore result, cleanup and residual risk | pending |

| Check ID | Baseline / failed / recovered observed values or pending | Scope/interval/units | Expected invariant | Independent result / class | Status |
|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending |

### 8.6 Cross-capstone evidence audit

| Audit target | Required observation | Actual IDs / discrepancy / status |
|---|---|---|
| A private record and sanitized export | separate digest, linkage and safe redaction | pending |
| B private record and sanitized export | separate digest, linkage and safe redaction | pending |
| Reused artifact | version, provenance, independent positive/negative replay | pending |
| Measurement | unit, scope, window and baseline comparability | pending |
| A criterion trace | one or more A01–A08 subcriteria, evidence and decision | pending |
| B criterion trace | one or more B01–B08 subcriteria, evidence and decision | pending |
| Assistance/claims | guided vs independent, actual vs simulated, unresolved gaps | pending |

### 8.7 Final report and postmortem

Required headings: incident ID and summary; actual environment and architecture; scope/impact and observed symptoms; timeline and clock limits; diagnostic methodology and operation records; evidence register; hypothesis matrix; verified findings and supported causes/contributors; unresolved uncertainties; proposed vs executed remediation; verification including functional, integrity, security, performance and regression; backup/rollback/cleanup; safety/privacy; residual risk and escalation; prevention actions (owner, due review, validation); lessons learned; independence and assistance declaration. State only demonstrated outcomes. A sanitized learning portfolio is optional public export subject to privacy review; no production-experience claim. Retain examiner review privately.

### 8.8 Technical defense and assessment ledger

Explain why a selected tool was appropriate; what its output and status establish; why a plausible alternate explanation remains or was rejected; why clock uncertainty matters; how you independently verified data and function; how you would safely restore or escalate; which claims cannot be supported. Examiner changes one condition or supplies new observation and asks for revised hypothesis and safe test. No complete solution during attempt. If learner cannot explain the mechanism independently, mark affected gate partial/fail and reassess.

| Category | M1 status/evidence | M2 status/evidence | M3 status/evidence | Q1 rating | Q2 rating | Provisional points | Reviewer / gaps |
|---|---|---|---|---|---|---|---|
| I01 | pending | pending | pending | pending | pending | pending | pending |
| I02 | pending | pending | pending | pending | pending | pending | pending |
| I03 | pending | pending | pending | pending | pending | pending | pending |
| I04 | pending | pending | pending | pending | pending | pending | pending |
| I05 | pending | pending | pending | pending | pending | pending | pending |
| I06 | pending | pending | pending | pending | pending | pending | pending |

Final record: total and each category percentage [pending]; all mandatory subcriteria [pending]; V01–V07 review [pending]; upstream admission [pending]; live vs supplied capability status [pending]; independent replay/defense [pending]; assessor identity and decision [pending]; gap IDs, remediation owner and reassessment [pending]. Never fill a score or PASS merely because this file exists.

## 9. Examiner preparation, validity and calibration

Use a separate restricted workspace (not a new curriculum folder) for case variants, fixture generator, exact private configuration, initial state, actual fault/change, expected and alternative valid findings, independently calculated oracle and hidden negative cases. Create the complete packet before assessment; ensure versions, sizes, time budget, sample units and clocks are coherent. Run both healthy and faulty conditions in fresh admitted environments; verify discriminating observations, safe restore, cleanup, and no unauthorized egress. Do not require a particular utility if an approved equivalent establishes the same result. For unavailable environments produce labeled supplied evidence and explicitly defer live gate. Use no intentionally malicious scripts, uncontrolled faults or actual secrets. Do not make an answer obtainable from filenames or grader metadata.

Pilot both cases with an independent reviewer: test whether each criterion can be observed, whether the confirmable case actually supports a scoped conclusion and the ambiguous case really lacks distinguishing evidence, whether alternative correct approaches are accepted, whether timing is realistic for this stage, and whether grader expectations unintentionally reveal the cause. Record rubric version and agreement/disagreement; reconcile before use, not after seeing learner results. If the starter card lacks its hidden response packet or raw records, it remains a candidate task specification, not a validated full assessment. Separate learner-facing questions from instructor solutions; provide feedback only after attempt or explicit post-assessment review. No synthetic expected values presented as observations.

## 10. Targeted remediation and reassessment

| Gap | Revision bundle | Fresh verification |
|---|---|---|
| I01 scope/timeline | M00 safety, M03 timestamp parsing, M02 time, M05 triage | novel topology and clock-uncertain timeline, correct scope before action |
| I02 evidence/tools | M02 access/service/FD/storage, M04 layered health, M05 metric scope | new bounded observation set, correct units/provenance and limits |
| I03 hypotheses | M05 45; Capstone B hypothesis register | two new alternatives and actual safe discriminating test |
| I04 causality/uncertainty | M05 45; File 08 evidence classes | novel incomplete-evidence case, distinguish cause from contributor/unknown |
| I05 recovery | M02 restore, M04 authorization, M05 46; Capstone B | fresh authorized restore/negative/regression checks, actual live where mandatory |
| I06 audit/communication | M03 manifests/logs, File 07/08, M00 mastery | independently audit different artifacts, reproduce and defend with actual evidence |

Record gap ID, severity (safety/integrity veto, mandatory, supporting, optional), supporting evidence, exact upstream file, targeted revision task, guided reinforcement, fresh independent assessment, required oracle, reviewer and closure status. Preserve previous attempt; do not merely resubmit the learned answer. A safety/integrity veto requires reviewer-confirmed containment and closure before dependent live work. Missing hardware or authorized environment is blocked, not failed misconduct; plan specific future live assessment. Do not retake mastered unrelated modules unless dependent evidence invalidated.

## 11. Mastery and transition handoff

Accept only after separate I01–I06 grade and gate decision, confirmable and uncertain cases, both capstone audits, defense, applicable independent live evidence and upstream gates are satisfied. Distinguish completion of this written examination from actual independently verified skill. Link final evidence IDs and limitations to [engineering role readiness](../SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md) and [transition and revision plan](../SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md) when approved. Do not grant overall Linux readiness, employment readiness or professional certification from a single exam. No assessment performed by this document.

## Appendix A — Exact upstream reference paths

Paths are relative to `02-Linux_Fundamentals/`. Targeted revision only: select according to the observed gap. The tree verifies intended paths, not approved instructional content. Consult actual module acceptance criteria and mastery records where available.

### 00-Stage-1-Overview

- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md`
- `00-Stage-1-Overview/README.md`

### 01-Linux-Fundamentals-and-Command-Line

- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/01-terminal-navigation-and-help-scavenger-hunt.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/02-safe-file-operations-in-a-sandbox.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/03-stream-redirection-and-exit-status-experiments.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/06-bash-arguments-conditions-loops-and-functions-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/07-shellcheck-debugging-and-cleanup-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/02-interactive-dataset-file-organizer-with-safe-bash.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`

### 02-Linux-Filesystem-and-System-Administration

- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md`
- `02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md`
- `02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md`
- `02-Linux-Filesystem-and-System-Administration/SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md`
- `02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md`
- `02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/03-disk-capacity-and-inode-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/04-archive-checksum-and-restore-verification.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/05-package-installation-and-repository-inspection.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/06-systemd-service-status-and-journal-investigation.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/07-scheduled-job-with-cron-or-systemd-timer.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/08-backup-and-restore-drill-in-sandbox.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/01-secure-shared-data-and-model-workspace.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md`

### 03-Linux-Text-and-Data-Processing

- `03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md`
- `03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/10-sort-numeric-human-version-key-and-stable-sorting.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/11-uniq-counts-and-deduplication-after-sorting.md`
- `03-Linux-Text-and-Data-Processing/SC04-Text-Transformation-and-Stream-Editing/13-sed-addresses-substitution-and-stream-editing.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/15-awk-records-fields-and-pattern-action-model.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/17-awk-grouping-counts-sums-and-aggregations.md`
- `03-Linux-Text-and-Data-Processing/SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/18-xargs-batching-null-delimiters-and-safe-filename-handling.md`
- `03-Linux-Text-and-Data-Processing/SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/19-find-print0-exec-and-safe-bulk-processing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md`
- `03-Linux-Text-and-Data-Processing/SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/35-stream-processing-vs-loading-entire-files-into-memory.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md`
- `03-Linux-Text-and-Data-Processing/Labs/01-search-and-filter-source-and-log-files.md`
- `03-Linux-Text-and-Data-Processing/Labs/02-regex-and-sed-redaction-on-synthetic-data.md`
- `03-Linux-Text-and-Data-Processing/Labs/03-awk-aggregation-and-sort-deduplication.md`
- `03-Linux-Text-and-Data-Processing/Labs/04-safe-batch-processing-with-spaces-in-filenames.md`
- `03-Linux-Text-and-Data-Processing/Labs/05-csv-validation-and-quoted-field-correctness.md`
- `03-Linux-Text-and-Data-Processing/Labs/06-json-and-jsonl-transformation-with-jq.md`
- `03-Linux-Text-and-Data-Processing/Labs/07-compressed-log-streaming-and-volume-analysis.md`
- `03-Linux-Text-and-Data-Processing/Labs/08-failed-pipeline-detection-and-safe-output-publication.md`
- `03-Linux-Text-and-Data-Processing/Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md`
- `03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md`
- `03-Linux-Text-and-Data-Processing/Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md`

### 04-Linux-Networking-and-Remote-Server-Management

- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/01-interface-route-and-dns-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/02-localhost-port-and-http-endpoint-testing.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/03-http-status-headers-timing-and-tls-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/04-ssh-key-and-host-verification-in-local-vms.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/06-ssh-tunnel-to-private-local-demo-service.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/07-remote-session-reconnection-and-job-recovery.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/08-controlled-network-latency-and-packet-capture-lab.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/01-secure-remote-linux-engineering-workstation.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md`

### 05-Linux-Performance-Monitoring-and-Troubleshooting

- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/01-collect-cpu-memory-disk-and-network-baseline.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/03-process-tree-signals-and-graceful-job-cleanup.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/05-trace-owned-process-and-correlate-log-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/07-troubleshoot-failed-service-and-port-conflict.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/08-build-incident-timeline-and-validate-remediation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/01-linux-system-health-and-resource-monitoring-toolkit.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/02-ml-training-job-resource-bottleneck-investigation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md`
