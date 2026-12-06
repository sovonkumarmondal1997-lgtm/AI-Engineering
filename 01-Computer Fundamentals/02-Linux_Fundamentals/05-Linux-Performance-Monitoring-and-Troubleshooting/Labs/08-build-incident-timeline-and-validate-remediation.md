# Lab 08 — Build Incident Timeline and Validate Remediation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Labs/` — scheduled file 54/66, eighth and final laboratory.  
**Estimated study:** 2–3 hours plus prerequisite review; live work only after admission.  
**Evidence classification:** all supplied incidents and request measurements are SIMULATED. No production authority or live results are supplied.

## 1. Overview, objectives and entry gate

This laboratory integrates the preceding seven labs. Instead of treating a monitoring command as a diagnosis, you will build a defensible record of an incident, compare it against a known baseline, evaluate alternative mechanisms, select a narrow corrective action, and independently establish whether the expected workload behavior returned. You will leave an incident report, a hypothesis matrix, an evidence manifest, reproducibility instructions, a safe recovery record and a blameless postmortem. The report should allow another engineer to reproduce your reasoning without relying on your interpretation alone.

An incident is a departure from a defined operational contract. Triage identifies scope, urgency, immediate risks and the appropriate owner. A symptom (e.g., connection refused) is not a mechanism (e.g., no listener after application startup failed). A contributing factor may make the incident more likely or severe without being its immediate cause. Remediation changes something to mitigate or correct an evidenced mechanism. Rollback restores a specified earlier state; recovery requires independent proof of correct behavior. A postmortem records both the incident and the improvements to reduce recurrence or impact. Lesson 45 teaches the investigation framework; lesson 46 teaches change safety. This lab applies them rather than introducing a new incident-management framework.

### 1.1 Prerequisites and navigation

Review Stage 0 performance, operating systems and security; Linux Modules 01–04 for quoting, exit statuses, process ownership, configuration backup, JSONL validation, checksums, loopback connections and service health. Review SC09–SC12, particularly [34 — bottleneck classification](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md), [39 — execution failures](../SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md), [40 — networking](../SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md), [41 — service logs](../SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md), [43 — inference metrics](../SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md), [44 — controlled benchmarking](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md), [45 — triage](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md), and [46 — recovery](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md).

Reuse evidence and safe procedures from [Lab 01](01-collect-cpu-memory-disk-and-network-baseline.md), [Lab 02](02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md), [Lab 03](03-process-tree-signals-and-graceful-job-cleanup.md), [Lab 04](04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md), [Lab 05](05-trace-owned-process-and-correlate-log-events.md), [Lab 06](06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md) and [Lab 07](07-troubleshoot-failed-service-and-port-conflict.md). Do not repeat their load experiments to obtain incident evidence. Later [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md) uses your sanitized report and runbook; completing this lab does not complete that project.

Before starting, independently explain: why an exit code of zero is not application readiness; why a process identity requires more than a numeric PID; why `df` and `du` differ in scope; why high GPU memory use need not imply GPU saturation; how a missing input differs from a missing executable; and why a backup hash is not a tested rollback. Calculate the error fraction for one failed attempt out of six. If unable to explain, revisit the associated lesson or lab. Prior safety gates must be satisfied before live work.

### 1.2 Outcomes

At the end, you should be able to establish a bounded incident and impact statement; preserve original evidence; normalize timestamps without inventing event order; select scoped process, resource and log observations; test at least two competing hypotheses; distinguish a supported immediate mechanism from an unknown deeper cause; design an authorized action with an executable rollback and stop rules; compare correct fixed work before and after; reject false recovery; and independently replay a changed incident. Assess analytical and live competencies separately.

## 2. Environment, workload limits and admission

| Path | Required resources | What can be demonstrated |
|---|---|---|
| O — offline | Paper/spreadsheet or local isolated ordinary-user workspace for the supplied tiny text data; optional Bash, Python 3 standard library, SHA-256 tools | Timeline, statistics, hypothesis reasoning, simulated change and postmortem |
| B — live loopback | Admitted disposable Linux VM and approved Lab 07 owned loopback mock, Bash, Python, curl, jq, ss | Actual controlled second-bind failure and recovery of the intended listener |
| D — live service | Separate admitted disposable systemd VM, approved Module 02 `lab-perf.service`, owner procedure, console/snapshot, allowed journal access and Lab 07 D prerequisites | Actual controlled missing-input service failure, owner-supervised recovery and original-state verification |

No accelerator, new framework, paid API or cloud rental is required. An existing authorized GPU observation may be read from prior lab evidence but no GPU workload is started. If a live gate fails, choose O and keep live remediation pending. WSL, container, shared VM, managed notebook, unavailable systemd or missing privileges must not be made equivalent to the admitted environment by disabling safeguards. Do not install tools as part of this lab. Record actual path, `command -v`, installed version (documented version flag), and capability for every used utility. Python is a supplied analysis helper, not a prerequisite programming lesson; do manual arithmetic or use Module 03's approved per-record validation approach if Python is absent.

### 2.1 Safety contract (applies to all shell blocks and live work)

- Only ordinary non-root user in a dedicated shell and authorized private local Linux workspace. Check `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h` and owner-approved VM/cgroup limits before creating files. More than 64 MiB writable free space and at least 64 free inodes (conservative lab decision); reject unavailable quota/headroom information for live work. Verify no active unrelated jobs. Use fresh `mktemp` workspace and `umask 077`. No personal inputs, credentials, arbitrary mounts or symlinks in workload paths.
- At most 8 MiB total active workload data and 8 MiB retained sanitized evidence. This offline exercise uses only a few KiB of data; parser caps each input at 16 KiB. Keep raw evidence private and bounded as well; stop before the budget is consumed. Check `du -sk -- .` between phases and budget outstanding writes, including any logs, before proceeding. Do not equate allocated blocks with exact payload bytes. No copying an unbounded journal.
- One owned worker, one collector group at a time; 1-second intervals with three interval observations for baseline sampling, maximum three short repeated trials. Nominal small compute ≤3 s and external ≤5 s TERM watchdog where applicable. Reuse Lab 07's already bounded supervised listener lifecycle (not a compute stressor); maximum five sequential bounded mock HTTP requests per run, connection 1 s and total 3 s per request. No concurrent load, external traffic or port scans. Record actual start/end; a watchdog does not guarantee immediate termination.
- Tier A read-only authorized observations; B tiny owned file/socket changes only; C restricted observations only if already permitted; D changes only the prevalidated unit and exact config with owner approval, snapshot, local console, known restore procedure. Observer does not escalate privileges. No `sudo`, arbitrary kill, repeated restarts, system-wide tuning, `sysctl`/cgroup writes, quota changes, raw devices, cache dropping, driver changes, deliberate OOM, filling a disk, blocked-I/O induction or unsafe hardware experiments. No real production incident.
- Stop on unexpected status, uncertain process/endpoint/file identity, unauthorized data, newly high pressure, resource limits, thermal warning, loss of responsiveness, unknown dependency, permission denial or evidence budget breach. Preserve partial evidence privately. Owner determines safe rollback or console/snapshot recovery; never force termination of an unrelated process. Only use actual owned child PID captured at launch, verified PPID/UID/start identity if signaling is part of the earlier approved procedure. No broad kill or retry loop. If no safe action exists, escalate and record BLOCKED.

### 2.2 Pre-change worksheet (complete before live execution)

| Field | Learner entry |
|---|---|
| Run ID, UTC, path, owner/approval | ... |
| Machine/VM, boot/namespace, tool versions, non-root identity | ... |
| Exact fixture, endpoint or configuration identity, dependencies | ... |
| Impact boundary; expected contract and unaffected boundary | ... |
| Available disk/inodes, memory, resource quotas and estimated output | ... |
| Baseline input, count, request options, response contract, sample window | ... |
| Proposed single change; reason; evidence predicting outcome | ... |
| Known-good backup, checksum, metadata, verification, rollback target | ... |
| Stop/rollback triggers; owner console/snapshot and authorized restore procedure | ... |
| Recovery/negative/regression acceptance; independent reviewer | ... |

Do not begin if any required entry is unknown. In O, write SIMULATED and mark hardware, permissions, actual configuration and live commands PENDING. Do not invent approval, a PID or command output.

## 3. Guided activity A — triage and preserve original evidence

### 3.1 Define the contract and evidence model

The service case (C) expects the approved private listener and correct JSON health contract. The request-metric case (E) defines success as integer status 200 and boolean `ok=true`. They are **separate simulated incidents** with different windows and cannot be joined by timestamp alone. Case E has completion records, not actual host metrics, client bodies, or start times. We will supplement E with explicitly invented baseline/recovery records only for statistical practice. Never label them actual measurements. Use a separate incident ID for each case.

```text
Incident ID + owner + expected contract + bounded impact
    -> preserve original records and hashes
    -> aligned timeline (source, event time, scope, uncertainty)
    -> competing hypotheses -> discriminating tests -> supported finding/unknown
    -> approved minimal change + rollback/stop plan
    -> independent functional + performance + regression evidence
    -> original-state restoration / residual risk / escalation
    -> postmortem -> accountable preventive tests -> fresh replay
```

Evidence labels: OBSERVED = actual admitted command/measurement with time, scope and exit status; RECORDED = supplied real capture with known provenance; SIMULATED = invented teaching record; DOCUMENTED = behavior specified by a tool; CALCULATED = derived arithmetic with inputs and units; HYPOTHESIS = explanation awaiting a test; VERIFIED FINDING = evidence-supported scoped conclusion with discriminating check; PENDING/BLOCKED = not established. A checksum establishes byte equality relative to a trusted reference, not completeness, authenticity, truth or the identity of the original producer. A normalized table is a derivative; keep originals separate, record the transformation and hash both. Redact only copies; do not publish raw logs, hostname, usernames, internal identifiers or tokens. Hash the sanitized shareable artifacts independently.

### 3.2 Original Fixture C — failed service and hardware evidence (SIMULATED)

Copy the exact lines (without Markdown fences) to `fixture-c.txt` if using tools. Work on a derivative timeline, not the source file.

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

`P` is symbolic; never use it in a real command. The trace fallback from the roadmap is also invented: `openat(AT_FDCWD, "./absent-fixture.txt", O_RDONLY) = -1 ENOENT`. A different hypothetical hardware case reports a kernel I/O timeout during checkpoint delay and media errors rising 0 to 4; this warrants owner escalation and backup verification rather than a proven device cause. A temperature of 75°C without device limits and throttling evidence is inconclusive. Do not reproduce hardware failures. These distinct examples are not additional lines in C.

### 3.3 Timeline worksheet and guided interpretation

| UTC event | Source/label | Scope | Observed statement within simulation | Interpretation / uncertainty |
|---|---|---|---|---|
| 10:00:00 | C1, SIMULATED | lab-perf | Health contract satisfied | Known-good sample, not continuous baseline |
| 10:00:05 | C2 | synthetic change | Path points to absent input | Candidate trigger, not sole organizational cause |
| 10:00:06 | C3 | application result | exit=1, missing fixture | Supports startup failure after launch; not 203/EXEC |
| 10:00:07 | C4 | client | Connection refused | TCP connection failure, not HTTP response |
| 10:00:10 | C5 | inventory | No listener; path check fails | Corroborates H1; only one snapshot |
| 10:00:15 | C6 | remediation | Known-good path restored | Change completed in simulation; no proof of recovery yet |
| 10:00:16 | C7 | service | Expected JSON returned | First evidenced success, not sustained health |
| 10:00:20 | C8 | independent client | 5/5 health checks, no new lab errors | Recovery evidence limited to this synthetic contract and window |

Date is 2026-01-01 and Z means UTC. For actual work capture source event timestamps (UTC with explicit zone), collection time, command and status, boot ID/manager invocation or process start identity when available, request ID, time precision, resource scope and known clock-offset uncertainty. Retain original order and raw timezone. Sort only a derivative and do not infer order for equal timestamps; wall time can step or differ between hosts. Monotonic elapsed measurements within one boot/process answer duration questions; do not compare unrelated monotonic clocks. A journal receive time may not equal application event time. Missing evidence is unknown, not a zero or a negative observation. UTC normalization does not remove clock skew.

**Worked interval arithmetic (CALCULATED from C):** Change to exit = 6−5 = 1 s; refusal to correction = 15−7 = 8 s; correction to first expected response = 16−15 = 1 s; refusal to first expected response = 16−7 = 9 s; refusal to independent verification = 20−7 = 13 s; known-good sample to verification = 20−0 = 20 s. Five successful checks out of five = 100% in the simulated sample. Actual failure onset/end and total downtime are not established by sparse probes. These checks are not a production SLO or an assertion of five live requests in addition to Lab 07's cap.

## 4. Guided activity B — competing explanations and action plan

### 4.1 Initial assessment and hypothesis matrix

Write impact before root cause: "In C, a synthetic client could not reach the expected private health endpoint at 10:00:07Z after a path change. Only the lab unit and its test client are in scope. No customer traffic or production impact is evidenced." Severity is an owner-defined policy, not a universal number; in the lab any risk outside the synthetic boundary takes precedence over speed of recovery. If the issue were a real unavailable inference host, identify affected model/API versions, routes, regions, and workloads through authorized owners rather than extrapolate from one client.

| Candidate | Prediction if true | Supporting / contrary evidence in C | Independent discriminating test (proposed, not executed) | Confidence in simulation |
|---|---|---|---|---|
| H1 incorrect input path | App logs missing required input, exits; exact path absent in service account context; correct path restores fixed contract | C2, C3, C5, C6–8 support; no actual file metadata supplied | Owner verifies effective input, mount and read access; restore exactly one path; independent positive test; same input | Strongly supported immediate mechanism within C |
| H2 port conflict | Bind returns EADDRINUSE for matching address, protocol and namespace; another listener owns port | No listener at C5 and missing-path event favor H1, but C5 cannot exclude earlier transient occupant | Reuse Lab 07 owned second bind and scoped `ss`, exact owner/start identity; do not kill incumbent | Not supported by current C; not proven impossible |
| H3 resource limit | Failed allocation/throttling or pressure aligned to invocation and missing progress | No scoped counters or resource events in C | Read authorized cgroup and memory events, interval pressure and job progress; correlate with same window | Unknown; no positive evidence |
| H4 access/namespace mismatch | Path exists for observer but is missing/unreadable for service identity | No identity-specific path check described beyond own path check | Owner validates effective namespace/UID/readability without changing permissions | Alternative needs evidence |

C supports the path change as the immediate failure mechanism in this simulated sequence. It does not explain why the bad value escaped validation, whether a deployment guard existed, or the exact causal relationship of all downstream failures. State deeper cause UNKNOWN; propose a controlled pre-activation path check as a preventive test, not an established missing control. In an actual incident prefer an independent change/test that discriminates H1 from H2/H4, with all other conditions fixed. Do not restart until the owner has authorized it and preserved evidence. A change that restores service without resolving the underlying uncertainty is still valuable mitigation; distinguish the two in the report.

### 4.2 Safe change record for C (SIMULATED)

| Step | Plan and decision | Verification / stop condition |
|---|---|---|
| Assess | Confirm exact owned unit, input setting, loopback contract and safe window | Unexpected owner, unknown scope or actual incident: stop/escalate |
| Preserve | Record effective configuration, known-good path, original owner/mode, backup and checksum, bounded logs and health outcome | No independently usable backup or console: no change |
| Predict | Restoring known-good input should allow the approved unit to start and return correct JSON | H2/H4 still possible; inspect actual evidence |
| Execute | Owner restores only the synthetic input selector and uses approved activation procedure once | Manager error, unexpected bind, missing backup or pressure: stop; no retry loop |
| Validate | Compare same endpoint/contract, verify HTTP transfer, status, exact JSON, process identity and relevant error records | Any incorrect result or uncertain identity: recovery NOT VERIFIED |
| Rollback | If the correction introduces risk, owner evaluates whether returning to the saved pre-change state is safe; else use known-good snapshot/console | Restored bytes, owner/mode, effective config and original operational state must be verified; no blind restore of a known-failed state |
| Follow-up | Preserve negative and positive evidence, compare baseline and recovery, check unaffected boundary; record residual uncertainty | Follow-up action requires owner, due date and acceptance test |

Separate backup of incident state for investigation from a known-good recovery target. Restoring a known-bad selector is not a production recovery plan. Lesson 46 demonstrates rollback only within its isolated private-file fixture. Do not intentionally regress a recovered service. For O, every action in this worksheet is simulated; mark live action, rollback and cleanup pending. You must not fill fields with invented hashes or actual manager status.

## 5. Guided activity C — request evidence, comparison and validation

### 5.1 Original Fixture E (SIMULATED)

Copy this exact JSONL into `incident.jsonl` when using tools. Each physical line is one record, with an ID unique within the supplied set. Use the original completion-time window `[2026-01-01T10:01:00Z, 2026-01-01T10:01:05Z)`. This is not the timeline in C.

```jsonl
{"id":"req-01","phase":"incident","ts":"2026-01-01T10:01:00Z","latency_ms":100,"status":200,"ok":true}
{"id":"req-02","phase":"incident","ts":"2026-01-01T10:01:01Z","latency_ms":110,"status":200,"ok":true}
{"id":"req-03","phase":"incident","ts":"2026-01-01T10:01:02Z","latency_ms":130,"status":200,"ok":true}
{"id":"req-04","phase":"incident","ts":"2026-01-01T10:01:03Z","latency_ms":300,"status":200,"ok":true}
{"id":"req-05","phase":"incident","ts":"2026-01-01T10:01:04Z","latency_ms":500,"status":200,"ok":true}
{"id":"req-06","phase":"incident","ts":"2026-01-01T10:01:04Z","latency_ms":800,"status":503,"ok":false}
```

For this exercise add the following independent **new simulated** baseline and recovery sets. These are not part of the source roadmap, and there is no claim the original E actually used these workload conditions. For arithmetic practice assume the same synthetic request type, contract, offered count and fixed five-second completion window; original E does not contain input size, arrival, retry, hardware, queue, resource or model identity. Therefore real matched-work comparability is not established. Any real performance comparison requires that context. Use the two files below verbatim for the guided arithmetic, and later create a distinct dataset for independent exercise.

`baseline.jsonl`, window `[10:00:30Z,10:00:35Z)` on 2026-01-01:

```jsonl
{"id":"baseline-01","phase":"baseline","ts":"2026-01-01T10:00:30Z","latency_ms":80,"status":200,"ok":true}
{"id":"baseline-02","phase":"baseline","ts":"2026-01-01T10:00:31Z","latency_ms":90,"status":200,"ok":true}
{"id":"baseline-03","phase":"baseline","ts":"2026-01-01T10:00:32Z","latency_ms":100,"status":200,"ok":true}
{"id":"baseline-04","phase":"baseline","ts":"2026-01-01T10:00:33Z","latency_ms":100,"status":200,"ok":true}
{"id":"baseline-05","phase":"baseline","ts":"2026-01-01T10:00:34Z","latency_ms":110,"status":200,"ok":true}
{"id":"baseline-06","phase":"baseline","ts":"2026-01-01T10:00:34Z","latency_ms":120,"status":200,"ok":true}
```

`recovery.jsonl`, window `[10:02:00Z,10:02:05Z)` on 2026-01-01:

```jsonl
{"id":"recovery-01","phase":"recovery","ts":"2026-01-01T10:02:00Z","latency_ms":90,"status":200,"ok":true}
{"id":"recovery-02","phase":"recovery","ts":"2026-01-01T10:02:01Z","latency_ms":100,"status":200,"ok":true}
{"id":"recovery-03","phase":"recovery","ts":"2026-01-01T10:02:02Z","latency_ms":110,"status":200,"ok":true}
{"id":"recovery-04","phase":"recovery","ts":"2026-01-01T10:02:03Z","latency_ms":110,"status":200,"ok":true}
{"id":"recovery-05","phase":"recovery","ts":"2026-01-01T10:02:04Z","latency_ms":120,"status":200,"ok":true}
{"id":"recovery-06","phase":"recovery","ts":"2026-01-01T10:02:04Z","latency_ms":140,"status":200,"ok":true}
```

### 5.2 Metric definitions and worked calculations

| Metric | Definition | Scope and caveat |
|---|---|---|
| Completed attempts | count of valid completion records within half-open window | Includes failures, not necessarily all arrivals; in-flight/missing logs not measured |
| Successful completions | status 200 AND `ok=true` for this fixture | Not independent body proof; use actual contract for live service |
| Failed completions | valid completions minus successful | Malformed records are evidence errors, not failed requests; reject dataset rather than shrink denominator silently |
| Completion throughput | completed attempts / window seconds, attempts/s | Window duration is explicit, not last minus first timestamp |
| Successful throughput | successful completions / window seconds, successes/s | Not offered load or capacity |
| Error fraction | failed valid completions / valid completions × 100% | Not all customer requests unless record coverage established |
| Success-only median | sorted middle value, average two middle values for even n | Distinct population from all-attempt latency; include n |
| Success-only p95 | sorted value at one-indexed rank ceil(0.95 n) | Nearest-rank convention, descriptive only; tiny samples not production tail estimate |

| Metric | Baseline (new simulated) | Incident (original E) | Recovery (new simulated) |
|---|---:|---:|---:|
| Window | 5 s | 5 s | 5 s |
| Completed attempts | 6 | 6 | 6 |
| Successful | 6 | 5 | 6 |
| Failed | 0 | 1 | 0 |
| Completion throughput | 1.2/s | 1.2/s | 1.2/s |
| Successful throughput | 1.2/s | 1.0/s | 1.2/s |
| Error fraction | 0% | 16.67% | 0% |
| Median successful latency | 100 ms | 130 ms | 110 ms |
| Nearest-rank p95 successful latency | 120 ms | 500 ms | 140 ms |
| Successful latency min–max | 80–120 ms | 100–500 ms | 90–140 ms |

Incident success population [100,110,130,300,500], median = 130 ms; rank ceil(0.95×5)=5, so p95=500 ms. The 800 ms failed request remains in the valid failure denominator, not success-only latency. Baseline sorted six values [80,90,100,100,110,120] median=(100+100)/2=100; recovery [90,100,110,110,120,140] median=110. Both six-element nearest ranks are 6. Completion count /5=1.2/s all phases; successful recovery improvement over incident=(1.2−1.0)/1.0×100=20%; error fraction falls by 16.67 percentage points, not 16.67% relative to zero baseline. Median recovery versus incident=(130−110)/130×100≈15.38% reduction, but recovery versus baseline=(110−100)/100×100=10% increase. Recovery p95 relative to baseline=(140−120)/120×100≈16.67% increase. Equal timestamp on E rows 5/6 cannot establish concurrency or order. Neither a mean nor p95 from this sample proves a production SLO; no queue delay or network duration can be reconstructed from completions.

**Illustrative acceptance rule (set before comparing):** no valid failed completions; six expected valid rows; same synthetic input/contract and window; median ≤110% of baseline; descriptive maximum successful latency ≤125% of baseline (not a production p95 target); independent functional evidence, no new errors, scope and resource context comparable. Numerical checks: 100×1.10=110 ms; 120×1.25=150 ms. Recovery matches these numeric teaching gates, but the functional and resource context of E is not supplied. Report "simulated numeric checks pass; actual functional recovery and cause not established". Do not treat a zero recorded error as proof of perfect reliability. If recovery rows include a bad body with `ok=false`, even HTTP 200 is a failure under the contract (the narrow fixture validator below instead rejects inconsistent status/ok; quarantine that different schema and document the change, rather than force it into E). In real systems status 200 and functional failure may coexist, so define status/body independently; this fixture uses a specific convention.

### 5.3 Optional offline tool setup (ordinary user, no service changes)

For manual O, skip all commands and write the same worksheets on paper or in a local note, including provenance and calculation checks. For tool-assisted O, use the admission worksheet from §2. The following setup is run only after approval and headroom review in a fresh dedicated Bash shell, in the approved local lab root. It does not create any listeners or workload. Guard all later blocks against wrong directory. Use the same shell; do not use `set -e` to handle expected negatives. `df -P` fields are used only for an admitted simple local filesystem; if output shape differs, stop and review manually. `du` is allocation, not exact bytes. Check tools/versions, including Python's version, before running.

```bash
[ "$(id -u)" -ne 0 ] || { printf 'Refusing root lab\n' >&2; exit 1; }
set +e
set -o noclobber
umask 077
export LC_ALL=C
for tool in mktemp df free awk du sha256sum python3 date cmp mkdir cat; do
    command -v "$tool" >/dev/null || exit 1
done
pwd -P || exit 1
free -h || exit 1
set -o pipefail
df -Pk . | awk 'NR==2 {ok=($4~/^[0-9]+$/ && $4>65536)} END {exit !(NR==2 && ok)}' || exit 1
df -Pi . | awk 'NR==2 {ok=($4~/^[0-9]+$/ && $4>=64)} END {exit !(NR==2 && ok)}' || exit 1
LAB=$(mktemp -d "$PWD/linux05-lab08.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
LAB=$(pwd -P) || exit 1
mkdir -m 700 originals evidence || exit 1
printf 'SIMULATED inputs only; collection UTC: %s\n' "$(date -u +%FT%TZ)" > evidence/provenance.txt || exit 1
printf 'Workspace: %s\n' "$LAB"
```

Save the three JSONL blocks and C into the named `originals/` files using a plain-text editor (UTF-8, no fences, one trailing newline, no extra rows). Verify ordinary regular files, no symlinks, correct content and byte budget. Save the next supplied helper as `summarize.py` in the lab root; do not install a package. Before analyzing, compare the original fixture text against §3.2 and §5.1, record that comparison in provenance, and preserve a manifest. Record copy errors rather than overwriting input. The manifest is not an authority for external data provenance.

```bash
[ "$(id -u)" -ne 0 ] && [ -n "${LAB:-}" ] && [ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
[ -d originals ] && [ ! -L originals ] && [ -d evidence ] && [ ! -L evidence ] || exit 1
for f in originals/fixture-c.txt originals/baseline.jsonl originals/incident.jsonl originals/recovery.jsonl summarize.py; do
    [ -f "$f" ] && [ ! -L "$f" ] && [ -O "$f" ] || exit 1
done
du -sk -- . | awk 'NR==1 {ok=($1~/^[0-9]+$/ && $1<=512)} END {exit !(NR==1 && ok)}' || exit 1
sha256sum -- originals/fixture-c.txt originals/baseline.jsonl originals/incident.jsonl originals/recovery.jsonl summarize.py > evidence/input.sha256 || exit 1
sha256sum --strict -c evidence/input.sha256 || exit 1
```

### 5.4 Supplied strict JSONL analysis helper

This is intentionally a small reusable offline validator, not a service or parser for arbitrary production logs. It reads at most 16 KiB of each known file, checks all physical lines, enforces an exact six-row cohort, exact fields, unique IDs across all three files, strict UTC seconds and explicit phase/window, finite nonnegative numeric latency (booleans are not numbers here), integer HTTP status 100–599, boolean `ok`, and the fixture status/boolean equivalence. It rejects duplicate JSON object keys and nonstandard NaN/Infinity. A single invalid row fails the whole report; preserve the source and explain the failure, do not silently discard it or overwrite evidence. No start-time data is inferred. Zero successful records produce null median/p95/range, not zero latency. `datetime.strptime` validates the calendar and a regular expression validates the exact shape. The supplied program uses known fixed windows, so it is not a generic ingestion pipeline. Read it even if new to Python; the relevant programming skills are covered later.

```python
import json
import math
import re
import sys
from datetime import datetime, timezone
from pathlib import Path

LIMIT = 16384
WINDOWS = {
    "baseline": ("2026-01-01T10:00:30Z", "2026-01-01T10:00:35Z"),
    "incident": ("2026-01-01T10:01:00Z", "2026-01-01T10:01:05Z"),
    "recovery": ("2026-01-01T10:02:00Z", "2026-01-01T10:02:05Z"),
}
FIELDS = {"id", "phase", "ts", "latency_ms", "status", "ok"}


def utc(value):
    if type(value) is not str or not re.fullmatch(
        r"[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z", value
    ):
        raise ValueError("timestamp must be UTC seconds")
    return datetime.strptime(value, "%Y-%m-%dT%H:%M:%SZ").replace(tzinfo=timezone.utc)


def unique_object(pairs):
    obj = {}
    for key, value in pairs:
        if key in obj:
            raise ValueError("duplicate JSON key")
        obj[key] = value
    return obj


def reject_constant(value):
    raise ValueError("nonstandard JSON numeric constant")


def validate(data, phase, seen):
    if len(data) > LIMIT:
        raise ValueError("file exceeds input limit")
    start, end = map(utc, WINDOWS[phase])
    lines = data.decode("utf-8", errors="strict").split("\n")
    if lines[-1] == "":
        lines.pop()  # remove only one terminal newline
    if len(lines) != 6:
        raise ValueError(f"{phase}: expected exactly six physical records")
    records = []
    local_ids = set()
    for n, line in enumerate(lines, 1):
        try:
            obj = json.loads(line, object_pairs_hook=unique_object,
                             parse_constant=reject_constant)
            if type(obj) is not dict or set(obj) != FIELDS:
                raise ValueError("incorrect fields or record type")
            rid = obj["id"]
            if type(rid) is not str or not re.fullmatch(r"[A-Za-z0-9_-]{1,64}", rid):
                raise ValueError("invalid request ID")
            if rid in seen or rid in local_ids:
                raise ValueError("duplicate request ID")
            if obj["phase"] != phase:
                raise ValueError("wrong phase")
            if not start <= utc(obj["ts"]) < end:
                raise ValueError("completion outside window")
            latency = obj["latency_ms"]
            if type(latency) not in (int, float) or latency < 0 or not math.isfinite(latency):
                raise ValueError("invalid latency")
            status = obj["status"]
            if type(status) is not int or not 100 <= status <= 599:
                raise ValueError("invalid HTTP status")
            if type(obj["ok"]) is not bool or obj["ok"] != (status == 200):
                raise ValueError("fixture status/ok contract mismatch")
            local_ids.add(rid)
            records.append(obj)
        except (ValueError, TypeError, OverflowError, RecursionError) as exc:
            raise ValueError(f"{phase}: line {n}: {exc}") from exc
    seen.update(local_ids)  # commit IDs only when all rows are valid
    return records


def summarize(records, phase):
    start, end = map(utc, WINDOWS[phase])
    duration = (end - start).total_seconds()
    n = len(records)
    good = sorted(float(r["latency_ms"]) for r in records if r["ok"])
    k = len(good)
    # Half-sum avoids overflow in an even-sized cohort of finite floats.
    # Subnormal rounding can differ at extremes; this is a lab-scale helper.
    median = (good[k // 2] if k % 2 else
              good[k // 2 - 1] / 2 + good[k // 2] / 2) if k else None
    return {
        "phase": phase, "window_start_utc": WINDOWS[phase][0],
        "window_end_utc_exclusive": WINDOWS[phase][1], "window_seconds": duration,
        "completed": n, "successful": k, "failed": n - k,
        "completed_per_s": n / duration, "successful_per_s": k / duration,
        "error_percent": 100 * (n - k) / n,
        "success_latency_n": k, "success_median_ms": median,
        "success_p95_nearest_rank_ms": good[(95 * k + 99) // 100 - 1] if k else None,
        "success_min_ms": good[0] if k else None,
        "success_max_ms": good[-1] if k else None,
    }


def main():
    seen = set()
    output = []
    try:
        for phase in WINDOWS:
            path = Path("originals") / (phase + ".jsonl")
            if path.is_symlink() or not path.is_file():
                raise ValueError(f"{phase}: expected regular non-symlink input")
            with path.open("rb") as src:
                data = src.read(LIMIT + 1)
            output.append(summarize(validate(data, phase, seen), phase))
        print(json.dumps({"evidence": "SIMULATED", "cohorts": output},
                         indent=2, allow_nan=False))
    except (OSError, ValueError, OverflowError, RecursionError) as exc:
        print(f"REJECT: {exc}", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run once after setup, capture stdout/stderr separately and capture status immediately. If the parser fails, preserve the diagnostic. Correct only a new derived copy or recopy the known fixture into a new approved workspace; never rewrite original evidence. For the guided data the report is expected to match the §5.2 table, with floating-point representation differences. The helper converts latency to floating point; it is intended for ordinary lab-scale millisecond values, not exact arithmetic on extreme magnitudes. `json.tool` is not equivalent to JSONL validation. The code does not prove any source record truthful. No process workload or service mutation is performed by this helper.

```bash
[ "$(id -u)" -ne 0 ] && [ -n "${LAB:-}" ] && [ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
[ -d originals ] && [ ! -L originals ] && [ -d evidence ] && [ ! -L evidence ] || exit 1
[ -f evidence/input.sha256 ] && [ ! -L evidence/input.sha256 ] && [ -O evidence/input.sha256 ] || exit 1
sha256sum --strict -c evidence/input.sha256 || exit 1
[ ! -e evidence/metrics.json ] && [ ! -e evidence/metrics.err ] && [ ! -e evidence/metrics.rc ] || exit 1
python3 summarize.py > evidence/metrics.json 2> evidence/metrics.err
rc=$?
printf '%s\n' "$rc" > evidence/metrics.rc || exit 1
[ "$rc" -eq 0 ] || { printf 'Validation failed; preserve evidence and stop\n' >&2; exit 1; }
sha256sum --strict -c evidence/input.sha256 || exit 1
cat evidence/metrics.json
```

### 5.5 Verify without trusting the helper

Independently count each row, check unique IDs and types, sort only success latencies, calculate the nearest-rank index and window duration. Record the population and compare every metric to §5.2 (allow rounding only at display). Test rejection in separate fresh derived inputs or a new workspace using the same validator: one missing `latency_ms`, one malformed JSON line, one duplicate ID; also try missing row, wrong phase/window, duplicate key, boolean latency and nonfinite latency. Keep each mutation separate, label synthetic invalid input, and predict nonzero result before running. Do not alter originals or manifest to get a pass. Test a valid all-failed cohort: confirm success rate zero, latency null and failed fraction 100%; this is a valid data set, not recovery. At most one helper per test, serially, no stress; manual reasoning acceptable if tools absent. The validator limits inputs but isn't hardened for adversarial external data. Record exact commands, status and errors or PENDING. No actual error rate or latency of a live API follows from the helper.

## 6. Guided activity D — authorized live integration or offline decision replay

Choose one live path B or D only if all its existing Lab 07 prerequisites and upstream safety gates are satisfied. Otherwise perform the decision replay in §4 and the offline metrics in §5. Do not recreate a new unit or service helper; use the approved existing implementation and exact scope. For B the helper owns both sockets inside one process; the incident affects the attempted replacement, not necessarily existing clients. For D, prior validated `lab-perf.service` is mandatory. Missing implementation, no systemd PID 1, ambiguous user/namespace, no authorized owner or invalid backup blocks D. Do not substitute a real service. The source of live logs must be authorized; for O the original simulated C is sufficient. Do not add extra requests to an existing Lab 07 run.

### 6.1 Baseline, incident and recovery collection plan

In a fresh admitted workspace reuse Lab 07's exact B or D procedure (B §4, D §5) and Lab 01's bounded collector approach for CPU/memory/disk/network resource context. Review the run contract, response schema and actual endpoint from the owner; record tool versions, UTC, boot, PID start identity, cgroup scope and available resource headroom. Use one collector group at a time; collect only the few relevant snapshots, interval samples (one second, three interval observations when appropriate) and exact command statuses. No competing workload or new benchmark. Align sample and event windows, explicitly record if observations happen after a short incident. Do not call host-wide quiet CPU proof of unused cgroup quota. If optional tools unavailable, record N/A. Capture separate stdout/stderr; use existing approved file-size and duration caps. A read-only diagnostic may still expose sensitive identifiers; stop if scope exceeds permission. Do not wait for resource sampling while a service is in a risky failed state; prioritize safe restoration.

| Evidence / source | Scope & unit | How to use |
|---|---|---|
| `ps` selected PID/PPID, start ticks, state | Exact owned process, `/proc/PID/stat` identity | Link to invocation; PID can be reused; no identity = no signal |
| `ss -ltn` or permitted `ss -ltnp`, filter actual port | Socket namespace, local address/port; no owner information may be visible | Distinguish refusal, absent listener and second-bind failure; not application readiness |
| `free -h`, `vmstat 1 4`, relevant cgroup reads | Host vs cgroup; memory availability, runnable/blocked tasks, interval CPU shares | First vmstat row typically since boot, retain but exclude interval comparison; avoid inferring resource limits from global averages |
| `df -Pk .`, `df -Pi .`, optional scoped `iostat` | Selected filesystem and device, KiB/inodes, interval IOPS/latency | Space/IOPS/latency evidence only if same workload and sampling scope; no deliberate exhaustion |
| `ip -s link` or exact authorized interface counter pair | Interface bytes and elapsed s | Lab 01 delta method, no external traffic, no direction inference from total |
| `systemctl show/status lab-perf.service` and bounded `journalctl -b -u lab-perf.service` with actual time bounds | D only; unit, boot, invocation, selected properties and permitted logs | Use Lab 07 §5.2 capture; no privileged broad logs; journal absence may be retention/permission, not no errors |
| Mock application event log and client `curl` evidence | B owned helper, D approved unit, exact request tag and endpoint | Correlate cause/time, transfer exit, HTTP status and exact JSON |

For any metric record start/end timestamps, interval, scope, source/unit, raw reference and status. For counter differences confirm same identity, no reset/wrap, positive elapsed duration and unit conversion. Preserve baseline as measured before the deliberate synthetic condition. If a process has already exited, report missing process observation rather than fabricate data. The `systemctl` manager properties describe its state, not proof of functional service. `journalctl --since`/`--until` narrow the time range and `-n` caps displayed entries as in Lab 07, not proof all prior events were retained. `curl -q --noproxy '*' --connect-timeout 1 --max-time 3` in approved fixture probes avoids user config/proxy and bounds request; capture actual exit and HTTP code/body separately. Do not directly copy placeholders. Never test against an unrelated endpoint. Use exactly the existing Lab 07 probe contracts, not a universal health rule.

### 6.2 Execute the approved run and record each decision

| Phase | B: approved loopback mock | D: owner-supervised service |
|---|---|---|
| Admission | Verify fixture source, private IPv4 loopback and OS-assigned port; one listener, bounded helper; record identity | Confirm original active/inactive state, exact input config, service account, mount namespace, port, activation and rollback procedure, console/snapshot |
| Baseline | First health request, independent body check; preserve inputs and known-good response; snapshot listener and host context | Baseline probe and unit/invocation, known-good input/backup hash/metadata; record host context |
| Synthetic incident | Owned contender attempts same bind, actual EADDRINUSE expected; incumbent health check after failure | Owner changes only approved selector to absent private input, never deletes good input, activates once under approved procedure; record failure/logs and one negative probe |
| Hypotheses | Wrong address or incorrect socket owner vs occupied exact port; use actual bind result, same address family/namespace and owner evidence | H1/H2/H3 from §4; compare exact input path/permission evidence, unit/log and socket; no speculative changes |
| Correct | Existing helper closes owned A and attempts replacement as documented; do not take over other listener if reuse fails | Owner restores known-good setting with verified backup and metadata; reload definitions only if changed, start/restart only approved unit once |
| Verify | Third health request same endpoint and exact expected body, fourth wrong-route negative, fifth expected no connection after close | Two same-contract recovery probes as in Lab 07 (baseline 1, incident 1, recovery 2; optional fifth after intentional stop only if admitted and no other owner) |
| Restore and stop | Helper finishes; verify both owned sockets closed, no remaining owned child, no unrelated port takeover | Restore approved original running/inactive state; verify actual config, owner/mode, listener/children/activation state and backup; negative only if approved |

Live corrective actions are restricted to these previously specified procedures. If owner or reviewer cannot establish admission, do not execute; replay on paper with explicit simulated decisions. If a repair fails, preserve failure and invoke approved rollback only if safe; no repeat blind restarts. A client timeout doesn't necessarily terminate server work. If scope changes or another owner appears on the port, do not probe or signal. If service is originally running, restore the original approved behavior; do not insist on a closed port in that case. Verify independent output (`jq -e -s` exact known JSON contract, HTTP status, transfer exit, expected endpoint and ownership) as in Lab 07. A healthy incumbent during a port conflict is not proof that the replacement activated; require replacement identity from approved helper events and independent probe. For C's missing input, restoring bytes without checking effective config and actual service identity is insufficient. For live logs only use the actual owner-approved UTC window; never run a query using the fictional 2026-01-01 timestamps. Record action start/end and rc, before and after state, and backup verification, not just the command you intended to run.

### 6.3 Comparable before/after and negative controls

Within the strict request cap compare baseline request 1 to the corresponding first same-contract recovery probe (B request 3, D recovered1). Record both elapsed times in ms (curl seconds ×1000), status/contract result and exact request count 1 vs 1. Additional D recovery probe is a limited stability check, not a new matched cohort. The incident probe (D) or contender result and incumbent probe (B) are separate outcomes; B wrong-route and closed-port negatives are expected failure controls, not baseline errors. Do not combine dissimilar endpoints/routes or include closed-state intentional negatives in availability. Compare a single matched observed sample and report uncertainty, not a reliable latency distribution or capacity measurement. The five-second six-record cohorts in §5 are an offline example, not an instruction to exceed live cap. Do not send more requests to obtain percentiles. Compare resource snapshots and scope qualitatively and calculate a valid rate only when intervals and identity match; if not, mark incomparable. A proposed 10% median tolerance from §5 is illustrative for simulated cohorts and not a universal live gate. Agree on a live functional/latency guard before running, then record outcome (single-sample latency is only indicative). If reliable performance verification requires more samples, mark pending rather than increase load.

Use a recovery matrix: transfer completed; status correct; exact body correct; intended owner/activation identity; preserved input/backup integrity; no new relevant errors in bounded accessible logs; comparable workload context; approved original state and child/socket cleanup. Mark each PASS, FAIL, PENDING, or N/A with evidence locator. If functional result passes but latency or resource guard fails, classify functional recovery candidate with unresolved regression, not full recovery. If logs/metrics inaccessible, state the limit; no proof of absence. The negative control must fail as predicted (wrong route or intentionally absent input/closed owned listener) without changing unrelated state; record actual result. Review any unexpected failure with the owner before restoring state. Keep incident evidence even after recovery.

## 7. Guided activity E — simulated changed cases and engineering trade-offs

The following are new, independent SIMULATED examples. Use them to practice qualified conclusions; do not merge them with C or E.

| Case | Evidence | Reasoned response |
|---|---|---|
| Port conflict with correct input | App can read input; bind EADDRINUSE; exact same loopback socket owned by approved incumbent | H2 supported within scenario; owner determines intended endpoint and replacement plan, verify both identities; never kill an unknown occupant |
| Resource restriction | Host CPU 20%; scoped cgroup counters show 8 of 20 counted periods throttled; request progress falls | 8/20=40% counted periods, not wall-time loss; investigate entitlement and matching progress; no cgroup writes |
| Functional regression | All three recovered HTTP statuses 200; one expected body incorrect | Functional success 2/3, failure 1/3≈33.33%; don't call 3/3 healthy; check model/config and contract; no retries to hide failure |
| Latency regression | Baseline median 120 ms, incident 400 ms, recovery 130 ms; baseline max 180 ms, recovery max 450 ms (same small cohort size) | Median reduction (400−130)/400=67.5%, residual increase 10/120≈8.33%; max 450/180=2.5×; tail concern remains; do not claim full recovery from median |
| Storage warning | Checkpoint stalls; hypothetical media errors rise 0→4 and kernel timeout | Δ4 errors; preserve evidence and escalate/verify backups, no device test or repair in this lab |
| Cost decision | A synthetic job costs ₹2/min, matched 100-record workload before 5 min, after 4 min | ₹10→₹8, ₹2 or 20% less assumed cost; same correctness, resource pricing and billing assumptions required; not a benchmark or actual bill |

In industry a service team separates response coordination (scope, communication, approval), technical investigation and verification. A single learner can fill those roles sequentially; independent evidence matters more than a title. For AI systems, include model/config version and workload identifiers, success and output contract, cold/warm conditions, queue/CPU/VRAM scope, and comparable rate/latency; never infer model quality from HTTP alone. Avoid expensive capacity expansion before determining whether a configuration error, data-path stall, queue or quota explains lost progress. A cheap change that reduces median latency but worsens failures or compromises data is unacceptable. Do not collect extra sensitive telemetry just to fill a template. Record cost assumptions (rate × time or completed work), not unsupported savings or SLA claims.

## 8. Guided activity F — incident report and blameless postmortem

### 8.1 Worked postmortem (C, simulated only)

**Title/ID:** C-SIM — synthetic service startup failure after input-path change. **Status:** recovery demonstrated within simulated records only; live remediation and root-cause validation pending. **Impact:** private client observed refusal, no evidence of real users, exact downtime unknown. **Detection:** C4 at 10:00:07Z. **Timeline:** use §3.3, cite C1–C8 as row locators. **Immediate mechanism:** application reports missing input and exits 1 following synthetic path change, leaving no listener at C5. Restoration plus independent successful checks support the immediate path mechanism within C. **Contributing factors:** wrong selector value; upstream reason for acceptance of bad selector unknown. H2 transient conflict and H4 namespace/access mismatch not exhaustively disproven. **Response:** restore known-good synthetic path, expected JSON at 10:00:16Z, five checks in simulated window ending 10:00:20Z. **Rollback:** conceptual owner-approved restoration; no actual config hashes, owner records or rollback execution supplied. **What went well:** distinguish client symptom from application error and verify independent contract; **what to improve:** preserve effective config, resource context and invocation evidence. **Residual risk:** no real baseline metrics, insufficient duration/coverage; no claim long-term recurrence prevention. The incident is simulated; do not assign blame or invent actual team/process failure.

| Proposed action | Proposed owner role | Due (relative to approved incident review) | Independent acceptance test |
|---|---|---|---|
| Validate configured input before activation | Service owner | +7 days | Authorized test rejects absent input and accepts correct readable fixture in actual service context |
| Preserve startup error and invocation identity | Observability owner | +14 days | Fresh synthetic failure yields scoped timestamped error with run identity; no secrets in export |
| Add independent client contract check | Verification owner | +14 days | Good body accepted; wrong body and expected connection failure rejected; same fixed input |
| Exercise rollback procedure | Lab owner | +21 days | Restore approved configuration, hash and metadata, verify original behavior and clean resources in isolated VM |

These owners and dates are illustrative roles and deadlines, not assigned actual commitments. Action completion requires test evidence, reviewer and sign-off; not merely closing a ticket. A blameless report explains the conditions and safeguards, not personal fault. Do not assert a missing preflight check existed without evidence: proposed validation is a risk-reduction action.

### 8.2 Required learner artifacts and templates

Use `evidence/` in a private workspace or equivalent paper worksheets. All names are learner-generated outputs, not additions to the curriculum tree. Keep originals, copies, negative tests and derivative calculations distinct. Use exact relative artifact locators and SHA-256; never run commands embedded in logs. For O with no tooling, manifest lists source IDs and exact text/version, hashes PENDING until performed. For admitted live path retain the existing Lab 07 evidence paths and link to them instead of duplicating large logs.

| Artifact | Minimum content |
|---|---|
| `admission.txt` | Run ID, environment, scope, approval, tool versions, resource caps and path; O label or blocked live gates |
| `incident-report.md` | Contract, impact, scope, baseline, source references, analysis, confidence, recovery status and escalation |
| `timeline.tsv` | Event time UTC, original time/zone, collection time, case/run ID, source/locator, evidence label, status, event, uncertainty |
| `hypotheses.md` | At least two alternatives, predictions, supporting/contrary evidence, independent test, decision and confidence |
| `change-record.md` | Precondition, exact intended/actual action, owner, rollback target, trigger, backup hash/metadata, stop and result |
| `comparison.tsv` | Phase, window, input and workload IDs/count, unit, resource scope, outcome population, metric/value, raw locator, limitation |
| `verification.md` | Functional positives/negatives, comparable performance, regression, identity, integrity and state-restoration checklist with PASS/FAIL/PENDING |
| `postmortem.md` | Incident timeline, impact, causal mechanism and uncertainty, action owners/dates/tests, follow-up status |
| `replay.md` | Environment and dependency requirements, exact step order/commands, expected outcomes, alternate paths, independent replay results |
| `manifest.sha256` and `cleanup.txt` | Explicit retained file list/digests, validation result, retention/redaction status, owned process/socket/file cleanup and pending risks |

Use this report skeleton:

```text
Incident ID / evidence type / owner / UTC window:
Expected contract and affected/unaffected scope:
Observed symptom, detection and known impact (unknowns explicit):
Baseline + input identity + measurement scope + source locators:
Timeline and precision / gaps / clock caveats:
Hypotheses (predictions / evidence for / against / discriminating tests):
Immediate mechanism confidence / contributing factors / deeper cause unknowns:
Authorized change, backup, rollback target and stop conditions:
Actual or simulated action and status (do not mix):
Independent functional results and negative controls:
Comparable pre/post metrics with units / count / uncertainty / resource context:
Regressions and residual risks; escalation / original-state restoration:
Postmortem actions (owner, due, test, reviewer, status):
Replay instructions / manifest / retained evidence / cleanup:
```

Preserve raw input hashes before and after analysis. Use a separate manifest of final sanitized deliverables, not including the manifest itself. In admitted tool-assisted O, after creating the named deliverables above, verify each is your owned regular file, no symlink and correct evidence label. Review for private content. Run the following only when the stated files exist and budget remains; if one is missing stop rather than silently omit. `sha256sum --strict -c` returns nonzero on mismatch or missing file; inspect the status immediately. Never use a manifest from an untrusted source to direct arbitrary reads. A hash cannot attest that a simulation is observed.

```bash
[ "$(id -u)" -ne 0 ] && [ -n "${LAB:-}" ] && [ "$(pwd -P)" = "$LAB" ] && [ -O . ] || exit 1
files=(evidence/admission.txt evidence/incident-report.md evidence/timeline.tsv evidence/hypotheses.md evidence/change-record.md evidence/comparison.tsv evidence/verification.md evidence/postmortem.md evidence/replay.md evidence/cleanup.txt evidence/metrics.json evidence/metrics.rc evidence/input.sha256 evidence/provenance.txt)
for f in "${files[@]}"; do
    [ -f "$f" ] && [ ! -L "$f" ] && [ -O "$f" ] || exit 1
done
[ -d evidence ] && [ ! -L evidence ] || exit 1
du -sk -- . | awk 'NR==1 {ok=($1~/^[0-9]+$/ && $1<=7168)} END {exit !(NR==1 && ok)}' || exit 1
sha256sum --strict -c evidence/input.sha256 || exit 1
sha256sum -- "${files[@]}" > evidence/manifest.sha256 || exit 1
sha256sum --strict -c evidence/manifest.sha256 || exit 1
```

The 7 MiB allocation pre-check leaves headroom within 8 MiB for the small manifest, not an unconditional quota. Confirm actual bytes and allocation remain within cap afterward. This example manifest covers those selected report files and the original manifest; retain raw parser stderr privately with its status and hash in separate private evidence if appropriate, never silently redact originals. The selected manifest does not prove that all private evidence was captured. For B/D make an explicit list of the approved own evidence files in the existing run rather than blindly use O's filenames. A reviewer checks against original hash, exact row counts, unit definitions and independent calculations. If a report changes, preserve old version and create a new named manifest, not overwrite trusted original. If sanitization changes content, record the transformation and re-hash the derivative.

## 9. Troubleshooting and common mistakes

| Symptom or mistake | Safe next step |
|---|---|
| Root or unknown lab identity | Do not run shell steps; use manual O and record BLOCKED |
| Missing systemd, fixture or journal access | No privilege workaround; use C and explicitly mark service gate pending |
| Missing command or incompatible flags | Record tool/version and status; use existing reviewed equivalent or manual O; do not install arbitrary packages |
| No listener after error | Correlate exact path and application error, inspect scope; not automatically DNS or port conflict |
| `EADDRINUSE` without owner | Verify address/namespace/ownership through authorized owner; do not terminate unknown PID |
| HTTP 200 but invalid body | Functional gate fails, preserve raw response privately, verify contract and configuration |
| Curl 7 or 28 | Connection failure or timeout, not a proven cause; use scoped timing/log evidence |
| Clock jumps or tied events | Keep original timestamps and precision; record order uncertainty; use monotonic interval when available |
| Six valid rows become five after parser error | Reject or quarantine explicitly; no denominator manipulation; inspect derived copy |
| Recovered latency improves but failures remain | Report partial recovery; investigate failure cohort and negative tests |
| Backup hash matches but service still fails | Verify effective loaded config, owner/mode, startup and independent response; invoke authorized rollback/escalation |
| Budget breach, stuck child or uncertain cleanup | Stop, preserve evidence, consult lab owner; no recursive deletion, broad signal or forced retry |

## 10. Independent exercises — attempt before consulting solutions

Use fresh synthetic IDs and changed conditions; do not copy the guided cause or postmortem. For each exercise state scope, evidence labels, two hypotheses where appropriate, independent test, safe stopping condition and confidence. Write reasoning even when blocked. The exercises contain data or tasks, not complete answers.

1. **Changed symptom replay (required).** A new simulated unit reports successful input access at 11:20:00Z, bind error at 11:20:01Z, an owned listener on the intended port at 11:20:02Z and an application exit at 11:20:03Z. Produce a timeline and hypothesis matrix distinguishing H1 from H2, choose the minimal authorized corrective plan, rollback and independent test. Do not assume the incumbent must be stopped.
2. **Clock ambiguity.** Two logs show 12:00:01.000Z and 12:00:00.900Z; one host's clock uncertainty is ±200 ms and the other's ±150 ms. Describe whether the order is established and how to correlate using request IDs and local monotonic elapsed time.
3. **New request cohort.** Invent a fresh six-row, five-second synthetic baseline and recovery with unique IDs, one valid failure in the incident and all successful baseline; calculate completion and successful throughput, error fraction, success median and nearest-rank p95. Record explicit window and same-contract assumptions; describe what cannot be inferred. If using the fixed helper, adapt its window/phase constants in a separate reviewed copy, preserve original hashes and validate new boundaries.
4. **Invalid data.** Create separate synthetic negative inputs with missing latency, duplicate ID and malformed JSON. Predict outcomes before testing a derived copy. Explain why malformed records are not valid failed attempts, and how missing coverage affects confidence.
5. **Resource limit alternative.** In a separate simulation, host busy CPU 18%, scoped throttling increases 12 of 30 counted periods, memory pressure increases and completed records/s falls from 80 to 35. Choose relevant metrics and two discriminating tests. State what must be held constant; no actual cgroup changes.
6. **Rollback and regression.** A recovered mock has baseline latency values 95,105,115 ms and post-change 100,120,155 ms. Functional responses are correct, but one new permission warning appears. Set a justified threshold before evaluating a fresh variant, calculate differences and choose whether to accept, rollback or escalate, with original-state verification.
7. **Integrity failure.** A copied report's hash no longer matches the manifest. Identify possible explanations, retain both copies, propose safe provenance checks, and decide what evidence cannot be trusted. Do not regenerate the manifest to hide mismatch.
8. **Independent full replay and defense (required).** Use a different provided synthetic failure than C, such as correct input with port conflict or quota evidence, or an owner-approved fresh Lab 07 path within its cap. Produce the complete artifacts in §8.2. Explain why your chosen test discriminates at least two causes and defend every denominator, confidence label, rollback trigger and remaining uncertainty without reading the guided answer. A reviewer independently recalculates two metrics and checks a negative control.

## 11. Cleanup, acceptance, mastery and next steps

### 11.1 Cleanup and restoration

O manual: retain report and mark no live resources created; no claim system restored. O tools: confirm foreground helper exited and no owned jobs were launched; retain known originals and reports privately; verify manifest and actual allocation. If owner requires deletion, enumerate exact files you created and inspect ownership/path in the fresh private directory; remove only named approved files after retention review, then `rmdir` only verified empty directories. No recursive deletion, wildcard deletion or deletion through arbitrary variables. Preserve invalid fixtures and failure evidence until reviewed. If retained, record actual path and owner, budget and retention decision. B/D: follow Lab 07 §10.3 and exact approved procedure; confirm original state, owned child reaped, no unauthorized listener, file/backup identity, no new unauthorized changes and evidence retained. If unsure, mark PENDING and escalate to owner; do not forcibly clean up. Restoration may mean active service with expected socket or inactive service with no owned listener depending on original state. Evidence of one socket absence is not a global process inventory. No real hardware adjustment or service change is authorized by this document.

### 11.2 Acceptance gates

All applicable gates must pass for the corresponding competency; a safety or integrity failure vetoes a pass. No numerical score can override safety. Record reviewer, date, actual artifact locators and scope. An offline analysis pass must be explicitly labeled OFFLINE, not a live pass. These are lab-specific design criteria, not a production certification.

| Gate | Required evidence and acceptance |
|---|---|
| A1 admission/provenance | Exact source labels, run/scope/approval or O, resource caps; no fabricated evidence or unsafe actions |
| A2 triage and timeline | Original C preserved, complete chronological derivative, UTC/source/status/units/precision, exact interval calculations and impact uncertainty |
| A3 hypotheses | Two or more alternatives, predicted observations, competing evidence and independent tests, explicit cause confidence |
| A4 change plan | Minimal authorized change, preconditions, verified backup plan, rollback target/trigger, stop/escalation and scope |
| A5 metric integrity | E and supplemental sets distinguished; validate physical rows, reject three required invalid scenarios (manual or tool evidence identified), recalculate counts/error/median/p95/rates, correct windows and populations |
| A6 recovery and regression | Separate positive/negative evidence, independent contract test plan or actual outcome, before/after comparable context and explicit residual risk; no invented performance |
| A7 postmortem/reproducibility | All artifacts in §8.2, actions with owner/date/test/reviewer, raw and sanitized provenance, manifest or PENDING for manual-only |
| A8 independent reasoning | Fresh changed symptom and full replay from §10; defend conclusions and independent arithmetic; no memorized answer |
| L1 live admission and execution | Actual owner-approved B or D, non-root, exact fixture and logs, within request/resource limits, real exit statuses |
| L2 live recovery and rollback | Independent positive/negative output and process/socket/config identity, approved restore evidence, matched limited performance and regression assessment; actual rollback only if appropriate and approved, otherwise documented tested recovery path from prerequisite and pending actual rollback |
| L3 live cleanup | Original-state verification, actual owned child/socket release, resource budget, retained evidence, no unsafe action |

Report separately: analytical competency A1–A8 (offline manual versus tool-assisted); live loopback L1–L3 (B); live systemd L1–L3 (D). Passing B does not pass D. If a tool-assisted manifest or validation is not performed, mark that skill pending even if manual reasoning passes. The original simulated fixtures cannot establish real deployment, hardware or service competency. If mandatory upstream safety gates or any applicable live gate are pending, do not mark live pass. Mastery requires independent replay and explanation; if any gap remains, revisit the associated lesson and repeat a fresh bounded case after owner approval. Review your evidence in [Labs README](README.md) when available; no next lab is automatically started. The following projects reuse these artifacts only after the applicable gates and approval are satisfied.
