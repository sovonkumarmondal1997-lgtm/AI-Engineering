# Multi-Host Troubleshooting and Recovery Simulation

**Capstone B — integrated independent project**  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `06-Integrated-Capstone-and-Linux-Readiness/`  
**Subcategory:** `SC01-Integrated-Capstone-Projects-and-Evidence/`  
**Planned effort:** 10–16 hours after prerequisite admission (proposed; setup and remediation excluded).  
**Document status:** Reviewed candidate; finalization and freeze pending. No learner result is implied.

## 1. Project purpose and engineering problem

You operate two isolated Linux laboratory systems. Host A is the operator/client; Host B receives synthetic artifacts, executes a small approved job and exposes a private demonstration health endpoint. A reviewer introduces reversible faults into the test environment. Your responsibility is to detect failure, establish its scope, collect evidence from the affected layers, test alternative explanations, choose an authorized minimal correction or escalation, and independently verify recovery. Preserve the original data and security boundaries throughout.

This project integrates Linux skills already learned. You are **not** building a distributed application, training a model, implementing a production SRE platform or running an enterprise incident. Reuse an existing supplied mock HTTP service or an admitted disposable-guest test unit and the verified synthetic data workflow from [Capstone A](01-end-to-end-linux-data-to-ai-workload-operations.md). No public server, paid API or GPU is required.

### 1.1 Outcomes

On independent completion you should be able to:

- Draw a bounded topology, state the expected behavior of each component and establish a healthy, reproducible baseline on A and B.
- Diagnose across filesystem access, configuration, process, service, routing, name resolution, transport, trust, application and resource layers without indiscriminately executing every command.
- Correlate timestamps, host/boot identity, process identity, request IDs, artifact manifests and workload outcomes; distinguish observations, hypotheses, findings and supported causes.
- Select safe discriminating tests, evaluate at least two plausible hypotheses per case, recognize insufficient evidence and escalate instead of inventing a cause.
- Apply a reviewed minimal reversible change only within approved scope; independently verify functionality, security, integrity, performance, cleanup and rollback.
- Produce reusable troubleshooting runbooks, incident records and a blameless postmortem; repeat the process on an unfamiliar case and defend decisions without generated solutions.

### 1.2 Engineering context and boundaries

| Discipline | How this capstone prepares you |
|---|---|
| Software/backend/full-stack engineering | Separate application errors from configuration, permissions, dependencies and service/network failure. |
| Data engineering | Verify transfers, data contracts, counts and checksums; prevent bad artifacts entering a pipeline. |
| DevOps/platform engineering | Diagnose environment differences, service lifecycle, access, dependency versions and recovery procedures. |
| SRE | Establish impact, use hypotheses and comparable baselines, preserve evidence, validate recovery and document preventive action. |
| ML/deep learning/MLOps | Diagnose remote workload execution and artifact failures; distinguish storage/data loading, CPU and memory constraints from optional GPU symptoms. |
| GenAI/agent engineering | Separate API transport from response semantics; preserve tool and credential boundaries; do not let automation remediate blindly. |
| AI infrastructure/distributed systems/cloud | Reason about host and namespace visibility, resource entitlements, dependencies and remote failure boundaries. |
| Solution engineering/architecture | Communicate scope, operational risk, trade-offs, evidence and residual limitations. |

These are foundational competencies, not a professional certification or production experience. A mock workload's measurements do not characterize real model training or inference.

## 2. Prerequisites and integration contract

Before starting the assessed project, complete the applicable upstream gates, P0–P6 from Capstone A §2, Capstone A acceptance, and review [07-capstone-acceptance-rubric.md](07-capstone-acceptance-rubric.md) and [08-portfolio-evidence-and-runbook-template.md](08-portfolio-evidence-and-runbook-template.md). The latter two files are scheduled later: use the roadmap's proposed B01–B08 and evidence contract for preparation, defer formal acceptance until the authoritative versions are reconciled. Do not weaken upstream requirements because an environment is unavailable.

| Upstream module | Prerequisite and artifact to reuse | Independent revalidation |
|---|---|---|
| Stage 0 — `01-Computer & Digital Foundation/` | OS/process/memory/storage, networking/security, virtualization, GPU awareness, measurement and workstation foundations | Explain host vs guest, virtual memory, file persistence, TCP vs HTTP and units; revise relevant concept if confused. |
| 00 — `00-Stage-1-Overview/` | G1–G8 admission, safety policy, reference/tool matrix, tracker and role map | Confirm scope, user, recovery and reference versions independently on both hosts. |
| 01 — `01-Linux-Fundamentals-and-Command-Line/` | Reliable runner/bootstrap, CLI and Bash status/quoting/cleanup | Demonstrate a positive case, failed producer and safe filename variant; never execute untrusted data as code. |
| 02 — `02-Linux-Filesystem-and-System-Administration/` | User/access design, service runbook, backup manifest, restore drill | Check test identity allow/deny, inventory and restore into fresh path; distinguish systemd state from actual functionality. |
| 03 — `03-Linux-Text-and-Data-Processing/` | Validated ETL, JSONL/log parsing, manifest and publication tests | Verify expected IDs/counts and bounded parsing; malformed artifact must not publish. |
| 04 — `04-Linux-Networking-and-Remote-Server-Management/` | G0–G9, approved topology, host verification, transfer, remote access and health runbook | Confirm pinned host identity, exact endpoint, verified receipt, connection/reconnection and approved access boundary. |
| 05 — `05-Linux-Performance-Monitoring-and-Troubleshooting/` | G0–G13, monitoring toolkit, workload baseline, incident evidence and rollback | Interpret interval/scope, compare same work, distinguish pressure from utilization; show owned process cleanup. |
| Capstone A | Accepted source dataset, manifest, runner, output contract and independent restore/replay | Run a fresh bounded positive and negative fixture; preserve source snapshot. |

Retain Module 00–05 learning, lab, project and mastery records (39 prior lab records and 15 project records per roadmap). Use Capstone A §2.1–2.4 for the gate proposal details, exact upstream file register and artifact reuse protocol. A reused script is a dependency, not evidence of your independent authorship. Record version/hash, source path, author, assistance, contract and prior acceptance status; inspect it for credentials, unsafe defaults, unexpected writes, external targets and dependencies. Keep original read-only/protected, adapt a private copy, re-test relevant interfaces. Missing, stale or guided-only evidence requires targeted independent replay. Do not repeat already demonstrated modules indiscriminately.

### 2.1 Admission and prerequisite challenge

| Gate | Demonstration required before dependent work |
|---|---|
| P0 | Identify A/B environment, actual effective identities, authorized paths and endpoint, resource limits, emergency stop and recovery console. |
| P1 | Predict quoting and exit statuses, inspect unfamiliar filenames, handle command failure and explain stdout/stderr. |
| P2 | Verify file/directory traversal and effective access, capacity/inodes, backup integrity and fresh restore; explain service state vs enablement. |
| P3 | Independently validate a small fixture, count/aggregate records, reject malformed input and preserve old output. |
| P4 | Verify host trust from a separate trusted source, actual authorized account, route/name/listener and secure transfer receipt; explain reconnect boundaries. |
| P5 | Record a bounded baseline with units, interval and scope; distinguish CPU, load, memory availability, pressure, I/O and optional GPU metrics. |
| P6 | Reproduce one upstream artifact on an unseen fixture, defend unexpected outcome and record assistance honestly. |

Record gate, evidence ID, result, gap and remediation/reassessment date. If a mandatory gate fails or is blocked, stop the dependent live activity; use conceptual preparation only. The exact later scheduled rubric must not override an upstream safety veto.

## 3. Laboratory architecture, authorization and resource budgets

### 3.1 Supported environments

| Environment | Use | Limits |
|---|---|---|
| Two disposable Linux VMs on host-only or isolated private network | Preferred live multi-host track | Distinct guest identities, normal test users, supported tool versions, recovery consoles and tested backups. No bridged/public listener. |
| Two isolated compatible containers/namespaces | Assessor-approved equivalent for specifically matched skills | Shared kernel; different capabilities, systemd, cgroups and SSH may be absent; not evidence of independent physical hosts. No privileged container or host socket mount. |
| Single VM, native Linux or WSL 2 private Linux workspace | Local observation, guided mock and supplied evidence analysis | Do not change primary host firewall, route, accounts, boot or system services. WSL and mounted filesystem permissions/networking differ. Live multi-host requirement remains pending unless a specific equivalent is approved. |
| Supplied logs, traces or synthetic metrics | Analytical skills where live operation is unsafe or impossible | Not evidence of live SSH, multi-host recovery, hardware operation or actual resource exhaustion. |

Use supported distributions available locally (e.g. Ubuntu LTS or Debian) and trusted OS package repositories. Compare tool flags with installed documentation, not assumed latest releases. No new software or privileged setup unless explicitly approved; missing dependency is a blocked gate, not a reason to install arbitrary internet scripts. No hardware purchase. If two VMs exceed safe host headroom, use analytical preparation and defer live requirements.

### 3.2 Topology and boundaries

```text
                      independent recovery console / hypervisor
                         |                              |
  Host A: operator       |     isolated private LAN     |  Host B: worker/service
  normal lab user        |==============================|  normal lab user
  reviewed input + manifest ---- authenticated SSH ------> private receipt stage
  scoped client ----------- approved service flow ------> supplied test service
  response validator <---- status, body, request ID ----- synthetic job + output
  A evidence / UTC sample                              B evidence / UTC sample
             \________________ incident timeline _________________/
                  test hypotheses -> approved change -> verify
```

No Internet route is required for the exercise. No real data, credentials or production services may enter the lab. Actual addresses, peer alias, interface, port, protocol, certificate/host-key reference and allowed flow are recorded privately by the assessor. A/B are diagram labels, not resolvable hostnames. Use direct service access only if admitted; for a loopback service on B use a separately approved private SSH tunnel from A, bound to A loopback. Never expose a service publicly to make a health test pass.

| Component | Contract | Verification |
|---|---|---|
| A client/controller | approved peer and path, bounded requests, unique run/request ID | independently check endpoint and status/body, record actual elapsed time |
| B receiving workspace | separate immutable source/copy, staging and approved published path | expected size/digest, semantic contract and effective permissions |
| B service | expected bind, approved port, service identity, bounded test response | local and A-side representative operation, exact health contract |
| B workload | one known synthetic job, validated input and result IDs | job exit, output oracle, no abandoned process or partial publication |
| Monitoring/evidence | matched scope, UTC plus elapsed durations, scoped logs | timestamps/units/tool versions/availability and correlation IDs |
| Recovery plane | independent console, verified backup and reviewed exact change | restore into fresh path, confirm access and recovery without broad modifications |

### 3.3 Admission inventory (fill before any live task)

| Field | Host A | Host B |
|---|---|---|
| Environment type, distribution/kernel/architecture, boot/context identifier | pending | pending |
| Approved alias, effective UID/GID, test account role | pending | pending |
| Workspace owner/mode, filesystem, source and backup identifiers | pending | pending |
| Available CPUs, memory headroom, storage/inodes, cgroup/namespace context | pending | pending |
| Interface, private address/subnet, name resolution and expected route | pending | pending |
| Allowed SSH/service flow, verified host-key reference, TLS CA if applicable | pending | pending |
| Approved unit/process identity, service contract and dependency versions | pending | pending |
| Recovery console, stop owner, backup/restore test evidence | pending | pending |
| Time source, UTC sample and synchronization uncertainty | pending | pending |

Check tool availability with `command -v`, builtin availability with `type`/`help`; record actual versions and manual coverage. Do not dump all environment variables or private configuration. Use only synthetic settings and approved paths, test identities and protected dummy keys. Set restrictive umask and private directories; verify actual ownership/ACL and parent paths rather than relying on umask alone.

### 3.4 Conservative starting caps (proposed; same contract as Capstone A)

| Resource | Ceiling / stop condition |
|---|---|
| Input and artifacts | ≤1 MiB per input, ≤1,000 rows, ≤16 MiB total generated artifacts/logs per run; confirm disk/inode headroom. |
| Workload | One lightweight owned worker, ≤30 seconds per run; no all-core stress, intentional OOM or real disk/inode exhaustion. |
| Memory | Plan ≤128 MiB for mock working footprint, reserve guest and host headroom; enforce limits if required and supported. Stop on pressure/unresponsiveness. |
| Monitoring | Initially 3 matched runs, optional 1-second samples (maximum 10); account for overhead. |
| Transfer | Only admitted peer, one at a time, ≤16 MiB synthetic artifacts; optional documented `--bwlimit=1024` with installed units checked. |
| Requests | One at a time, ≤5 s timeout, ≤10 per case; no automatic mutation retries. Require a small approved body size and enforce output cap outside curl if needed. |
| GPU | Optional read-only inventory/owned workload; no device settings, driver changes or unsupported elevation. |

These are design budgets, not guaranteed enforcement. Admit only when actual isolation and monitoring are adequate. A timeout may not clean every descendant: confirm identity and cleanup separately. Stop for unexpected target/key/certificate, unapproved traffic, uncertain process ownership, missing rollback, accidental exposure, resource overrun, unusual hardware temperature or unrelated real failure. Preserve necessary evidence and use authorized console/escalation. Do not reboot or change the primary system.

### 3.5 Operation classes and authorization

| Class | Examples | Conditions, verification and cleanup |
|---|---|---|
| O — observation | `id`, `stat`, `df`, `ps`, route/listener/log inspection | ordinary user, scoped reads; redact unnecessary identifiers, no elevation on denied output. |
| W — owned workspace change | stage/copy synthetic files, private configuration variant, own process launch | exact reviewed path, backup first if changing existing file, verify content/mode, restore known copy and remove only enumerated temporary names. |
| N — authorized remote/active diagnostic | SSH, rsync, bounded mock HTTP request, approved tunnel | verify peer, host key/TLS and scope first; record status, integrity, close owned session/port. |
| P — privileged guest change | test unit, test account/ACL or approved guest firewall exercise | authorized administrator and disposable guest only; reviewed diff, recovery console, snapshot plus backup, independent positive/negative checks, exact rollback. No primary host changes. |
| X — prohibited | broad kill, public exposure, disabled trust controls, uncontrolled stress or deliberate real disk/OOM exhaustion, arbitrary raw device writes, real production incidents | do not execute; use simulated evidence and escalate any real occurrence. |

Before W/N/P write a change ticket with purpose, exact target, authorized identity, preconditions, command class, expected effects/status, budget, backup, verification, stop and rollback. Preserve access. Use independent host fingerprint verification, strict SSH host checks and trusted TLS chain/hostname. Do not use `StrictHostKeyChecking=no`, `curl -k`, broad firewall disable or MAC-policy weakening. Never include private keys, passwords, tokens, raw environment, unredacted traces or packet captures in submissions. Do not use broad process-name matches for termination. Check owned PID and context; request graceful stop, wait/reap and confirm no remaining descendants. For tracing or capture, use only an approved prior-lab procedure on owned process/private synthetic flow, strict duration/output scope and redaction; defer if not authorized.

## 4. Guided preparation (not independent assessment)

Work in a newly created, verified private directory, on an ordinary account, in a separate Bash process. Examples use unrelated small fixtures and do not disclose assessed case solutions. Predict outcomes, execute, record actual status, explain mechanism and repeat with changed inputs. Stop if a named fixture already exists. Do not treat illustrative outputs as measured data.

### 4.1 Distinguish syntax, semantic health and status

A file can contain valid JSON while violating the application contract. In this tiny practice case a single object must have a Boolean `ready` field set to true. `jq -s` reads all JSON values into an array, so use this only for bounded input. The filter emits one Boolean, and `-e` makes false or null a nonzero result. Malformed JSON and cardinality violations must also be rejected.

```bash
set -o pipefail
printf '%s\n' '{"ready":true}' | jq -s -e 'length == 1 and (.[0] | type == "object" and .ready == true)'
status=$?
printf 'validator status: %s\n' "$status"
exit "$status"
```

Illustrative expected result: `true` and status 0. On separate attempts try `ready:false`, string `"true"`, missing field, two objects, blank input and malformed JSON. Each must return nonzero (do not assume one universal numeric parser error). The producer here is a fixed tiny literal; `pipefail` preserves an upstream failure in the pipeline status. Save the status immediately and return it rather than accidentally returning the logging command’s status. This example validates body semantics only; it cannot establish connectivity, HTTP status, authentication or complete service recovery. JSON duplicate-member rejection requires a parser that exposes duplicates or a trusted fixture contract; jq alone cannot prove that property.

### 4.2 Integrity versus semantic correctness

In a fresh private directory, create a two-line synthetic note and an independent manifest, copy into a newly created destination, verify there. This is local copy practice, not evidence of SSH transfer.

```bash
umask 077
printf 'practice\nrevision\n' > note.txt || exit 1
sha256sum note.txt > note.sha256 || exit 1
mkdir -m 700 received || exit 1
cp -- note.txt received/ || exit 1
(cd received && sha256sum -c ../note.sha256) || exit 1
cmp -s note.txt received/note.txt || exit 1
```

Expected illustrative result: checksum OK and overall success. Change only the copied note by adding a line, require checksum mismatch, restore from the unchanged source into a fresh directory and compare. Independently confirm two expected lines. A matched digest proves matching bytes under the expected digest, not source authenticity, schema correctness or successful application use.

### 4.3 Evidence reasoning without an answer key

Suppose a supplied mock client shows a timeout, B logs a matching request identifier, and memory availability changes near the same time. Which layer has actually been observed? What might explain the symptom besides memory? What missing evidence would separate queueing, slow application processing and network delay? A temporal association alone cannot establish root cause. Ask a mentor for a new small practice case after explaining your reasoning.

### 4.4 Diagnostic tool selection and interpretation

Select tools for a testable question; record status, expected and actual result, timestamp, scope and next test. The table is a reference, not a command sequence to copy into independent work. Replace conceptual placeholders only with actual authorized, reviewed values. Inspect installed flags; examples assume Linux/GNU and Bash where relevant.

| Question / layer | Candidate observation or bounded test | Interpretation / limit |
|---|---|---|
| Which host and identity? | `id`, `uname -m`, `/etc/os-release`, `pwd -P` | effective UID/GID and actual environment, not authorization by itself |
| Does a file exist and is access effective? | `stat`, `namei -l`, `getfacl`, `file` on approved path | traversal requires directory search permission; ACL/MAC can alter effective access; file type heuristic not proof |
| Which command/interpreter? | `type`, `command -v`, inspect shebang and working directory; `bash -n` on private script | syntax check not behavioral correctness; avoid executing unknown script |
| Is storage actually constrained? | `df -Pk .`, `df -Pi .`, bounded `du`, scoped `lsof` and `/proc/PID/fd` for owned process | distinguish blocks, inodes, deleted-open allocation and descriptor count; missing permission is not zero |
| What package/service is installed? | trusted package inventory (`dpkg-query` or RPM equivalent); versioned manuals | package installed does not imply service running; no installation/update without admission |
| Name resolution or route? | `getent hosts` for approved alias; `dig` only against approved lab resolver; `ip addr`, `ip route get` for approved address | NSS may use sources other than DNS; route lookup does not send an end-to-end health request |
| Listener or connectivity? | `ss -ltn`, scoped `ss` filters, authorized bounded TCP/HTTP probe; `ping` only approved peer | listener can be namespace-local or wrong bind; ICMP not a service test; timeout is not a definitive firewall diagnosis |
| Host trust or user authentication? | approved private SSH config, `ssh -G` for effective options where supported, scoped verbose trace | trust and login are distinct; unexpected host key => stop and independently verify, never auto-accept |
| Service state or application? | `systemctl status` for admitted unit, `journalctl --unit` bounded window and line count, process/listener checks | state vs enablement; `daemon-reload` reloads unit definitions, not application config; restart is a mutation, not proof of recovery |
| HTTP transport vs application contract? | curl status, exact HTTP code, bounded body and jq/semantic validation; trusted TLS if required | default curl may return 0 for HTTP errors; HTTP 200 can carry invalid/degraded response; no bypass/retry of trust errors |
| Artifact complete? | rsync dry-run and reviewed paths, final receiver digest, independent expected count/IDs | dry-run does not transfer; rsync transfer checks differ from `--checksum` pre-transfer selection; partial staging is not publication |
| Process progress? | `ps` scoped to owned PID/process tree, `pstree` if supported; actual job status and progress logs | PID alone can be reused; signal delivery is not exit; zombie is not a running workload |
| CPU and memory? | `nproc`, `lscpu`, `free -b`, `vmstat 1 4`, optional `pidstat`/`mpstat` | load includes runnable and uninterruptible tasks on Linux; per-process CPU convention, entitlement and intervals matter; available != free |
| I/O and pressure? | optional `iostat`, `sar`, scoped PSI and cgroup v2 `cpu.stat`, `memory.events` | interval vs lifetime, hierarchical vs local counters, scope and pressure stalls; high utilization alone is not causal |
| GPU/accelerator? | read-only approved `nvidia-smi` or version-matched AMD tool; supplied evidence if absent | allocation, activity and throughput differ; device visibility and runtime compatibility are separate; no clocks/driver changes |
| Deeper observation? | authorized bounded `strace` on owned process, scoped kernel/log evidence if readable | overhead, restricted access and sensitive arguments; don't elevate or collect broad raw dumps |

For a pre-admitted fixed mock endpoint, record the curl transport return code separately from its HTTP response code and bounded body. A typical reviewed invocation uses `--connect-timeout`, `--max-time`, `--output` and `--write-out '%{http_code}'`, no redirect following, and approved proxy settings. In a fresh private workspace use a private staged output path, not a published artifact. Do not run against placeholder URLs; check that the endpoint resolves to the admitted peer. Proxy variables, curl configuration and redirects can change the path; inspect settings without dumping secrets, use a clean approved configuration and exact target. Confirm body-size enforcement via the admitted supervisor/quota and server contract; max-time alone is not a byte cap. No request with credentials over plaintext HTTP. Verify status, bounded body, exact single-object contract and representative job/data separately.

For transfers use approved source and destination paths, pinned host identity and independent manifest. A dry-run with itemized changes helps inspect scope, but cannot establish a successful write. A private partial directory may support resumed rsync transfers when versions/permissions permit; inspect the installed documentation, never use `--delete` or an arbitrary shared partial directory, and publish only after complete receiver validation. Do not assume scp provides rsync resume semantics. A persistent terminal session may survive disconnect, but not a guest reboot or application crash; verify job result separately.

## 5. Independent project specification

### 5.1 Functional and non-functional requirements

| Requirement | Observable expected behavior |
|---|---|
| B01 | Approved isolated topology, separate identities, recovery console, least privilege and healthy baseline including service and data oracle; no public exposure. |
| B02 | Reviewed reversible scenario bank, bounded injection and rollback plan, actual/simulated evidence labeled. |
| B03 | Relevant A/B evidence across network, service/process, access, storage/transfer and resource layers; IDs, timestamps, clock uncertainty and no secrets. |
| B04 | At least two plausible hypotheses per case; discriminating tests, accurate statuses/metrics, supported findings or justified uncertainty. |
| B05 | Minimal authorized remedy or justified escalation; pre-change backup, recovery path and unchanged security controls. |
| B06 | Independent functional, connection/auth boundary, artifact integrity and comparable performance checks; negative test, previous good artifact protected. |
| B07 | Cleanup, replayable recovery, blameless postmortem, preventive actions, owners, evidence IDs and remaining limitations. |
| B08 | Fresh independent incident and technical defense; demonstrate mandatory live multi-host capabilities or mark them blocked. |

Non-functional requirements: bounded resources; no unauthorized external communication; least privilege; reproducible synthetic fixtures, preserved source and known-good output; separate private raw and sanitized export; no fabricated root cause; versioned contracts, change log and review; minimal complexity; no unapproved dependency installation. Require explicit stop, rollback and escalation conditions for each case. Agree acceptable same-work performance tolerance before assessment based on healthy baseline variability; do not set a universal latency target for arbitrary hardware.

### 5.2 Healthy baseline and input/output contracts

Before injecting any fault, confirm A and B identity, route/name, expected allowed flow, verified SSH access and B's private listener/service. Review the pre-supplied service and synthetic job. Example proposed health contract: exact HTTP 200, exactly one JSON object with `ready:true`, request ID if specified, no unexpected endpoint; separate representative operation proves output validity. Capstone A accepted dataset/manifest is the preferred artifact. Use a fresh reviewer-selected small variant with independent expected record count, ID set, digest and expected result values. Distinguish real model, simplified demo and mock; default is mock. Do not write an application server or advanced parser as part of this capstone.

Record for each baseline attempt: run ID, request ID, host/context, version/config hash, UTC and time uncertainty, route/listener state, client transport status, HTTP status and body validity, input/output digest and semantic oracle, job status, elapsed time, completed work, CPU/memory/storage/network scope, optional GPU and unavailable metrics. Run three comparable lightweight attempts and define the reference distribution (min/median/max is sufficient). Retain negative access/invalid body tests in the approved scope. Verify restore to a fresh path before assessor injection. Do not proceed if initial state is already unhealthy or there is no recovery path.

| Baseline item | Expected criterion | Actual / evidence |
|---|---|---|
| A/B separate contexts and secure access | identities and host-key reference match admitted inventory | pending |
| Local and remote service checks | authorized flow, exact status and body, representative job result | pending |
| Artifact receipt | expected digest and semantic oracle match, source unchanged | pending |
| Resource and workload observation | consistent scopes/units, cap respected, same work completed | pending |
| Backup and restore | independent fresh-path copy verified | pending |
| Negative boundary | expected rejection in authorized test; no unauthorized probing | pending |

### 5.3 Scenario families — preparation and assessor guidance

Prepare all ten families. The table identifies training topics and safe scenario boundaries, not the actual hidden fault or exact recovery sequence. The assessor privately selects fresh variants and prepares a separate restricted fixture/expected-outcome record; learner receives only starting symptoms, admitted topology, approved tools and evidence. Learner must not see the injection record or solution before attempting. No unsafe hidden test. Begin with single faults, then combine two interacting bounded conditions only after safe single-case practice. High-risk resource cases are supplied synthetic evidence rather than induced real failures.

| Family | Safe setup boundary (assessor only; no exact injection commands) | Evidence to consider / recovery invariant |
|---|---|---|
| S1 — permissions/ownership | disposable owned test file or directory with saved original mode; guest test account/ACL only if admitted | effective identity, traversal/ACL/MAC, required allow and deny, original bytes unchanged |
| S2 — missing path/interpreter/config/script | private copied fixture/config, never host config; unfamiliar small runner status issue | executable, working dir, shebang, syntax vs logical result, old good output preserved |
| S3 — service failed/degraded | approved mock or disposable unit, known recovery console; no host service restart | service/process/socket vs response and representative operation, positive and negative contract |
| S4 — wrong bind/port conflict/refusal/timeout | bounded owned listeners in admitted lab, private bind, no scanning or real firewall lockout | ownership, namespace, actual bind, timing and reachability; intended listener only |
| S5 — DNS/routing | private test alias/config or supplied DNS/route records; no primary route or resolver change | NSS vs DNS, actual route and destination, successful authorized transport and response |
| S6 — SSH/trust | rejected dummy-key attempt with existing authorized access preserved; unexpected key case via supplied evidence | distinguish transport, pinned trust and user access; allowed key succeeds, unapproved key denied, no trust bypass |
| S7 — interrupted or corrupt artifact | interrupt only own bounded transfer or modify scratch duplicate; never originals | transfer status and partial state, full digest and semantic count, no partial publication |
| S8 — storage/inodes/FD | supplied full-volume/inode metrics; optional tiny owned open/unlink or child-only FD-limit prior drill | distinguish df/du/inodes/descriptors; owned closure and good artifact restored; no actual disk fill |
| S9 — CPU/memory/OOM/blocked I/O/GPU | bounded same-work comparison or supplied cgroup/PSI/device records; no exhaustion or hardware setting change | scope/units, progress, quota, pressure, swap/I/O, GPU visibility/runtime; matched performance or justified escalation |
| S10 — API/log correlation | approved synthetic responses (invalid body, error, delay, absent request ID), no paid endpoint or credentials | separate transport, status, semantics, timing and request correlation; exact body contract and representative operation |

**Independent minimum (roadmap proposal):** at least four independent cases, including one multi-layer case, spanning access/network, service/config/permissions, transfer and workload/metrics with actual A/B observations for applicable mandatory live requirements, **plus** a supplied complex resource case if live injection is unsafe. Demonstrate required upstream live skills separately where not covered. The evaluator approves case coverage before work, not after scores. If two admitted contexts are unavailable, perform conceptual/supplied-evidence work only and leave mandatory multi-host gates pending. Genuine optional GPU operation is N/A only with approved rationale and awareness evidence; no live GPU skill claim.

### 5.4 Learner-facing independent task cards (fresh variants required)

| Card | Symptom brief (illustrative, assessor varies fixtures) | Required demonstration; no solution provided |
|---|---|---|
| B-T1 | A cannot complete an approved access or service request that previously worked. | Scope A/B, preserve evidence, compare at least two layer hypotheses; verify intended authorized access and negative boundary. |
| B-T2 | B reports an unhealthy service or fails a small job after a private lab change. | Compare baseline, dependency/path/access/process evidence, plan approved reversible fix, prove exact response and representative job. |
| B-T3 | A reports a transfer attempt complete or interrupted; B's artifact may not satisfy its contract. | Verify source and received artifact independently, reject incomplete output, recover safely and verify semantic result. |
| B-T4 | Same synthetic workload now takes longer or fails while one or more symptoms overlap. | Multi-layer hypothesis test with scoped metrics and logs, recover or escalate, repeat matched workload and compare. |
| B-T5 | Reviewer provides a complex resource incident evidence packet (no executable fault required). | Interpret evidence and units, build timeline, assess alternative causes and remaining uncertainty; propose safe test/remedy/rollback, label as analysis not live recovery. |

For every card receive privately: approved starting conditions, fixture version and expected contract (not answer), exact target/scope, tool matrix, permitted references, stop and rollback constraints, evidence requirements, assessor contact and timebox. Do not proceed on missing authorization or unhealthy baseline unrelated to the case. The reviewer keeps the exact fault, independent oracle and holdout verification separate. If self-assessing, precommit case contract and expected invariants, use a distinct fixture generated by a separate evaluator if available, disclose absence of proctor. Never claim independent hidden-case validation when you already know the solution.

## 6. Operating procedure: triage to verified recovery

### 6.1 Milestones and decreasing guidance

| Milestone | Activity | Suggested effort (included in project total) | Exit evidence |
|---|---|---:|---|
| 1 | Admission, upstream checks, topology and known-good restore | 2–3 h | approved scope, inventory, contract, backup |
| 2 | Guided unrelated practice and healthy A/B baseline | 2–3 h | baseline measurements, negative checks, documented tool choices |
| 3 | Independent single-layer and transfer cases | 3–5 h | case-specific evidence, hypotheses, remediation and verification |
| 4 | Multi-layer and complex supplied resource case | 2–3 h | causal uncertainty, scoped comparison, recovery or escalation |
| 5 | Fresh replay, defense and postmortem | 1–2 h | rubric evidence, sanitized runbook, gap plan |

Timebox is proposed; do not rush a risky change. Guidance ladder: (1) point to relevant conceptual layer; (2) point to upstream lesson/man page; (3) suggest a discriminating question; (4) provide detailed guided procedure only after independent attempt is recorded. Any solution-level assistance changes the evidence label to guided and requires a fresh independent variant. During assessed attempt use installed help/man pages, official version-matched documentation and approved concept cheat sheets, not AI-generated commands, scripts, complete diagnostic solutions or step-by-step mentor fixes. Safety/requirement clarification is permitted; disclose assistance.

### 6.2 Incident triage and evidence-first workflow

1. **Detect and scope:** state expected state, observed failure, affected/unaffected components, users/workloads (synthetic), impact, time window, severity in lab, admission and stop rules. If unrelated real issue, stop and escalate.
2. **Preserve first evidence:** save bounded status, stdout/stderr, relevant logs, scoped metrics, path metadata and digests before any state change. Record command, host/context, UTC/time uncertainty, return code, version, fixture and expected observation. Preserve known-good comparison. If evidence collection itself causes hazard, prioritize safe stop and document loss.
3. **Correlate:** use matching run/request ID, host and boot/context, process identity and time range. Record UTC clock synchronization/offset uncertainty, local elapsed duration measured separately; do not compare absolute times as if clocks are identical. Logs may be delayed/rotated; absent log is not proof no event occurred.
4. **Hypothesize:** write at least two plausible mechanisms from different relevant layers, expected observations and cheapest safe discriminating test. Avoid assuming the most visible metric is the cause.
5. **Test:** start with read-only observations; use exact admitted target for any active probe. Record whether a result supports, contradicts or is inconclusive, and why. Missing permissions/tools remain limitations; never elevate simply for a metric.
6. **Decide and plan:** choose minimal reversible correction, bounded mitigation or justified escalation. Identify owner and exact authorized target, change diff, data/config backup, independent recovery path, expected functional outcome, regressions, stop and rollback conditions. Keep trust, firewall and access controls intact.
7. **Execute and verify:** after approval, execute only reviewed change. Re-run original failed test plus independently selected representative operation from relevant A/B vantage points. Verify exact status/body, job output IDs/count/values, digest, positive/negative boundary, same-work performance and cleanup. Repeat an approved short window (e.g. three bounded requests). Record remaining risk.
8. **Rollback or escalate:** if verification fails or unexpected effects occur, stop additional changes, restore approved config/copy or use authorized guest recovery console/snapshot. Reverify known-good baseline and source integrity. A backup is not proven until restore is tested; snapshot is not substitute for independent backup. If recovery unavailable, escalate and record uncertainty.
9. **Postmortem and replay:** document impact, timeline, findings/limitations, mitigation vs verified cause, actions and owner/date; replay a new case or recovery procedure independently, without exposing secrets or answer key.

```text
Failed request / job / artifact
  |
  +-- Scope and target admitted? -- no --> STOP / escalate
  |
  +-- Expected name and route? -- unclear --> compare A/B name & routing evidence
  +-- Correct transport and listener? -- unclear --> inspect bind, namespace, path
  +-- Trust and authorized identity valid? -- no --> STOP on trust error; verify independently
  +-- Response and representative operation valid? -- no --> inspect app/config/access/data
  +-- Same work, process progress and resource scope? -- unclear --> bounded measurements
  +-- Artifact semantic and byte integrity? -- no --> reject staged result
  |
  +-- Discriminating evidence adequate? -- no --> safe next test / escalation
  +-- Minimal authorized change with rollback? -- no --> escalation
  +-- Independent recovery and regression tests pass? -- no --> rollback / escalation
  +-- Document verified outcome, cleanup and residual risk
```

Adapt order to symptom, not a fixed recipe. For example, a failed SSH host trust check takes priority over any data transfer; a missing input doesn't require network probes. A restart can mask an issue without explaining it. Do not automate destructive actions from metrics. A valid HTTP response does not prove healthy dependencies or authorized access; verify the actual contract.

### 6.3 Evidence timeline, hypothesis and decision templates

**Example (E-SIM, not a completed incident):**

| UTC sample | Host / ID | Observation | What remains uncertain |
|---|---|---|---|
| 10:00:00 | A / sim-1 | request r-17 started, client later reports timeout (configured 5 s) | timing of transport and handler not yet localized |
| 10:00:02 | B / sim-2 | r-17 accepted in mock log | clock offset, completion and response unknown |
| 10:00:04 | B / sim-3 | available memory changed | no scoped job pressure/progress evidence |
| 10:00:10 | A / sim-4 | r-18 later succeeds | intermittent symptom, not proven cause or sustained recovery |

The start timestamp is not the timeout timestamp. State clock uncertainty, do not infer precise inter-host latency. Ask what additional observation would discriminate plausible causes; don't provide a root cause from this insufficient evidence.

**Blank timeline:**

| Case ID / event ID | Host / boot or namespace | UTC / uncertainty | Run/request/process ID | Actual observation / status | Source / evidence ID | Interpretation limit |
|---|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending | pending |

**Hypothesis matrix (fill for each independent case):**

| Hypothesis | Mechanism and prediction | Supporting evidence | Contradicting evidence | Safe test / expected discriminant | Actual result | Status (supported/rejected/inconclusive) | Next test or action |
|---|---|---|---|---|---|---|---|
| H1 | pending | pending | pending | pending | pending | pending | pending |
| H2 | pending | pending | pending | pending | pending | pending | pending |

A supported hypothesis is not automatically a verified root cause. Identify direct trigger, contributing conditions and remaining unknowns separately. Evidence sufficiency matters more than forcing one answer. If a proposed test cannot distinguish alternatives, revise the test or state why unavailable.

**Change and recovery record:**

| Field | Record |
|---|---|
| Case, owner, timestamp, affected scope and expected behavior | pending |
| Hypothesis and evidence IDs supporting change; alternative considered | pending |
| Exact target, operation class, authorization, intended diff and risk | pending |
| Backup digest / fresh restore evidence, console and rollback owner | pending |
| Resource limits, stop conditions and expected result | pending |
| Actual change/status, original failure re-test, independent representative check | pending |
| Positive/negative authorization checks, data oracle, comparable metrics | pending |
| Regression, cleanup, rollback status and remaining uncertainty | pending |

## 7. Performance and mathematical reasoning

Use the same scope, data, versions, configuration, resource entitlement, sampling interval and operation contract when comparing baseline and recovery. Use monotonic elapsed duration where possible; UTC is for correlation, not reliable elapsed duration across unsynchronized hosts. Distinguish count, rate, percentage-point change and relative change. Record units and rounding. These worked values are **E-CALC**, not your machine measurements.

| Metric | Worked example | Interpretation |
|---|---|---|
| Useful transfer rate | 4 MiB = 4,194,304 B; / 2 s = 2 MiB/s = 16,777,216 bit/s | payload rate, not link capacity; 16.777216 decimal Mbit/s |
| Ideal transfer duration | 8 MB at 16 Mbit/s: 8×8/16 = 4 s | decimal units, ignores overhead/retries/disk |
| Workload throughput | 60 valid results / 3 s = 20 records/s | successful completed results, not attempted or instantaneous |
| Failure rate | 2 failed of 10 requests = 20%; 1 failed of 10 = 10% | 10 percentage-point reduction; relative reduction 50%; small samples not general SLO |
| Elapsed improvement | 2.4 s baseline to 1.8 s recovery = 25% elapsed reduction; speed ratio 2.4/1.8 ≈ 1.33× | same work only; throughput increases ≈33.3% for equal completed work |
| Process CPU | ΔCPU 1.2 s / Δwall 2 s ×100 = 60% one-core convention | 15% normalized to four fully available cores; entitlement may differ |
| Pressure | Δstall 50,000 μs / 1,000,000 μs = 5% | compatible PSI cumulative counter/window and scope, not CPU utilization |
| GPU memory allocation | 256 MiB / 1,024 MiB ×100 = 25% | allocation ratio not compute or memory-controller activity |
| Clock uncertainty | A event ±40 ms, B event ±60 ms, apparent separation 70 ms | combined worst-case 100 ms; order not established from timestamps alone |
| Mean request latency | (100+120+130+150) ms /4 =125 ms | no tail-latency claim from four observations |

Read interval metrics carefully: the first `vmstat` row can summarize since boot; subsequent interval observations differ. Host-level load and utilization are not per-job entitlement. For cgroup v2 inspect only readable approved context and relevant counters; `memory.events` may include descendants (local variant differs); compare deltas and distinguish limit events, OOM and OOM kills. CPU quota/throttling may slow work despite low host CPU. PSI `some` and `full` describe different stall conditions; verify kernel/scope behavior, including system CPU `full` compatibility. GPU allocation, active time, runtime visibility and device capacity are distinct. Use supplied evidence for unavailable optional metrics and mark missing observations unavailable, not zero. A single high value is not enough to establish cause.

**Independent calculation tasks:** on the actual new fixture compute useful transfer rate in B/s and bit/s, same-work completion throughput, attempted and successful request counts, relative elapsed change and uncertainty about cross-host ordering. Record calculation operands/units and an independent arithmetic check. If no live transfer or accelerator exists, label any supplied calculation as analytical only.

| Before / during failure / after | Scope, versions, units and interval | Metric and count | Actual | Evidence ID / limitations |
|---|---|---|---|---|
| pending | pending | pending | pending | pending |

## 8. Verification matrix and deliverables

### 8.1 Acceptance test design

| Test | Required invariant / independent oracle |
|---|---|
| Healthy A/B baseline | separate admitted identities; positive authenticated access, expected route/bind, exact service contract, representative workload output and matching digest |
| Unauthorized dummy-key or denied test identity (admitted) | expected rejection, no weakening of security or impact to approved access; no scanning |
| Missing path/config/permission case | explicit failure evidence, preserved original; expected allow/deny and representative operation after approved fix |
| Service/endpoint case | status and body both valid after recovery; wrong body rejected even with HTTP 200; intended listener/context only |
| Partial/corrupt transfer | receiver mismatch detected, old good output unchanged, no workload on invalid input; verified full receipt/semantic oracle after safe resume or restart |
| Resource/performance case | same work and compatible scope/units before/after, alternative hypothesis tests; no unsafe exhaustion; supplied evidence labeled |
| Failed proposed remediation | rollback/escalation criteria triggered, known-good restore verified when executable; no hidden failure |
| Repeated recovery | independent fresh case/replay, representative output and negative test, no stale job/session/stage; exact cleanup record |
| Evidence and privacy | source/assistance/class recorded, reviewer can replay and inspect, no credentials or fabricated claims; sanitized export hash separate |

### 8.2 Required deliverables (private learner workspace, not curriculum tree additions)

```text
capstone-b-workspace/  # verified private root
  inventory/          # admitted A/B topology, environment, versions, flows
  input/              # immutable synthetic fixture and source manifest
  backup/             # independent restore point, checked before case
  baseline/           # comparable healthy observations
  cases/<case-id>/    # scoped private raw evidence and hypothesis/change records
  runs/<run-id>/      # staged receipt, verified outputs, bounded logs
  report-sanitized/   # portfolio, incident records, runbook, postmortem
```

Submit: problem statement, functional/non-functional requirements, architecture and topology diagram with redacted aliases; environment/hardware/tool/config inventory and baseline; scenario coverage record without hidden answers; per-case A/B timestamped diagnostic evidence, timeline and hypothesis matrix; approved change/rollback plan, configuration diff, backup/fresh restore, functional/security/integrity/performance recovery checks; runbook, cleanup/replay records, incident report and blameless postmortem; limitations, assistance and independence declaration; portfolio summary and B01–B08 status ledger. Link actual evidence IDs. Use [08-portfolio-evidence-and-runbook-template.md](08-portfolio-evidence-and-runbook-template.md) when available. Screenshot alone is insufficient for a reproducible command or metric claim.

### 8.3 Evidence classification (same as Capstone A)

| Label | Meaning / credit |
|---|---|
| E-LIVE-I | independent live admitted execution, verified by fresh rerun/observer; eligible for matched live skill |
| E-LIVE-G | guided live execution; practice only until independent replay |
| E-LIVE-A | author-side test; not learner evidence |
| E-DOC | documented behavior/version, not execution |
| E-CALC | arithmetic with defined inputs and units |
| E-ILL / E-SIM | illustrative/simulated data or workload, analytical or scoped simulation credit only |
| E-SUPPLIED | external fixture, trace or script; independent analysis credit, not collection/authorship |
| E-EST | estimated planning values, not measurement |
| E-HYP / E-VER | hypothesis vs verified scoped finding; state discriminating test and uncertainty |
| E-PENDING | unavailable/unattempted/blocked; no required mastery credit |

Record actual result, evidence label and result status separately. A live run of a synthetic mock is still mock application behavior. Two live VM contexts can demonstrate laboratory multi-host operations; supplied traces cannot prove live recovery. Record assistance precisely. Keep necessary raw evidence private and restricted, sanitize export and separately hash original/export (redaction changes bytes). Review export manually for secrets, private identifiers/paths and confidential logs. Use synthetic data from the start. Revoke dummy lab credentials according to approved cleanup after assessment; preserve recovery access until authorized end of lab. Do not publish false production experience.

**Evidence register:**

| Evidence ID / requirement | Host/scope | UTC / interval | Fixture digest/version | Command or procedure | Expected | Actual / status | Class/assistance | Integrity/redaction/replay | Reviewer / status |
|---|---|---|---|---|---|---|---|---|---|
| B-R01-E01 / B01 | pending | pending | pending | pending | admitted baseline | pending | E-PENDING | pending | pending |

### 8.4 Incident report, blameless postmortem and runbook

For each incident record identifier, detection/timeframe, environment/topology, affected and unaffected components, impact/severity, baseline, observations and timeline, competing hypotheses, test results with evidence IDs, verified findings and contributing factors or unresolved uncertainty, authorized mitigation/remediation and diff, rollback, functional/security/integrity/performance verification, residual risk, follow-up actions and lessons. Distinguish proposed from executed action. Do not force a definitive RCA when evidence insufficient. Postmortem should describe system/operational conditions, not blame a person. Assign preventive actions specific owner, target outcome and review date. Record escalation when root cause or authorized recovery remains unresolved.

Runbook must include version/owner, purpose, scope and audience, dependencies and approved targets, credential handling, environment/preflight, startup/workload/transfer steps, health and monitoring checks, decision tree and safe tool usage with expected observations/status, bounded troubleshooting, escalation, backup/restore/rollback, independent post-change checks, cleanup, limitations, reproducibility and change history. Use exact approved commands only in completed learner runbook after validation; do not include secret material. A new reviewer should be able to reproduce a fresh permitted run and verify negative cases. Keep report and operational instructions distinct.

## 9. Engineering decisions, common mistakes and mastery

| Trade-off / mistake | Engineering reasoning and corrective approach |
|---|---|
| Restart first vs observe first | Restart may restore service but erase evidence or hide cause; preserve bounded evidence first unless safety requires immediate approved mitigation. |
| Many commands vs one discriminating test | Excessive output obscures signal and leaks information; choose test that separates hypotheses, record limitations. |
| Fast transfer vs verification | Extra integrity and semantic checks cost time but prevent incorrect artifact execution; compare useful throughput, not theoretical speed. |
| Broad access vs least privilege | Permissive mode/firewall may mask problem while introducing exposure; correct exact authorized dependency/access and retain denied boundary. |
| Detailed telemetry vs overhead/privacy | Collect minimal useful scoped metrics/logs; timestamps/intervals and observer overhead matter; no raw secret dumps. |
| Container convenience vs VM isolation | Shared kernel and restricted service manager change visibility; record which competencies are matched, don't overclaim independent host behavior. |
| Automation vs human authorization | Runner can report status, not autonomously change security or kill unrelated processes; approval and rollback reduce risk. |
| Host metrics vs job/cgroup metrics | Different denominators and scopes; high load, swap use, GPU memory or I/O wait alone cannot prove bottleneck. |
| Successful status vs correct outcome | Verify content, contract, negative tests and same-work recovery independently; process restart or checksum alone insufficient. |
| Snapshot vs independent backup | Snapshot may share failure boundary; verify fresh-path restore separately; preserve original data. |
| Exact cause vs uncertainty | A correct unresolved conclusion plus next discriminating test is stronger than fabricated RCA. |
| Larger lab vs low-cost bounded exercise | Two small VMs can be useful; don't buy GPUs/cloud or exhaust your machine; use supplied evidence only for matched analytical skills. |

### 9.1 Proposed acceptance rubric bridge

Use [07-capstone-acceptance-rubric.md](07-capstone-acceptance-rubric.md) before formal evaluation. Until its approval, preserve the roadmap's B01–B08 mandatory rows and proposed weighting. These are not an existing finalized grading rule. Score each dimension independently: 0 absent/incorrect, 1 assisted/partial, 2 independently demonstrated and verifiable. Weighted score = sum(weight × level/2), maximum 100; proposed threshold ≥80/100, all applicable mandatory B rows PASS plus safety/evidence veto checks and fresh independent replay. No grade can override blocked mandatory live work. Optional N/A only with prior approval, report earned/available and normalize only per approved rubric; never omit mandatory rows.

| Dimension | Weight | B mapping |
|---|---:|---|
| Problem/scope/architecture/admission | 10 | B01 |
| CLI/Bash integration/reliability | 15 | B02–B04 |
| Data/FS/integrity/dependencies | 15 | B03/B06 |
| Networking/secure access/transfer | 10 | B01/B03/B06 |
| Workload/metric interpretation | 10 | B03/B04/B06 |
| Failure detection/diagnosis | 15 | B04 |
| Recovery/security/cleanup | 15 | B05–B07 |
| Evidence/reproducibility/independence | 10 | B07/B08 |

Critical vetoes: unauthorized target or action; unsafe mutation, public exposure, secret leak, destructive/unbounded activity, unsafe process targeting, trust-control bypass, absent recovery plan for risky action, loss/corruption or unverified destination, false success/hidden failure, fabricated/misrepresented evidence, missing mandatory independent live/practical demonstration. Stop, contain, recover/escalate and reassess; score cannot compensate.

| Mandatory row | Independent test/evidence required | Status / IDs / reviewer |
|---|---|---|
| B01 | topology, admitted A/B identity, recovery and baseline | pending |
| B02 | safe scenario constraints, approved rollback and correct labels | pending |
| B03 | scoped evidence across layers, correlated IDs/time, versions | pending |
| B04 | competing hypotheses per case and discriminating tests | pending |
| B05 | approved minimal remedy/escalation and pre-change recovery | pending |
| B06 | independent positive/negative, representative output, digest, same-work comparison | pending |
| B07 | cleanup, reproducible recovery, blameless postmortem/actions | pending |
| B08 | unseen independent variant, oral defense, applicable live gates | pending |

Statuses: PASS, FAIL, PARTIAL, BLOCKED/PENDING, N/A (approved genuine scope exception only). A negative test returning nonzero may PASS; a command returning zero may FAIL. Record guided and independent results separately; never mark a required unavailable capability passed. No status inferred from document creation.

### 9.2 Independent defense and reassessment

Explain without generated solutions: how you know the host and target were correct; why two hypotheses were plausible; what each observation does and does not establish; why one test discriminated; why you preserved old output; how your remedy avoided weakened security; why independent recovery checks were sufficient within scope; how metrics were made comparable; what cannot be concluded from synthetic or missing evidence. Reviewer changes a fixture or symptom and asks you to independently revise diagnostic choices and repeat a test. Separate instructor-side solutions until after attempted assessment.

| Gap type | Targeted action | Reassessment |
|---|---|---|
| Authorization/trust/safety | stop affected task, revisit Module 00 and relevant M04 trust and lab policy | fresh admission and independent positive/negative case; no score override |
| CLI/Bash/path/access | revise exact M01/M02 lesson and relevant lab | fresh unfamiliar path/permission/status variant |
| Data/transfer/integrity | revise M03 staging/manifest and M04 secure transfer | new valid/corrupt fixture, source preservation and receiver oracle |
| Resource/diagnostic reasoning | revise M05 baseline, units, pressure and hypothesis lessons | new scoped evidence, competing predictions and comparison |
| Recovery/evidence | revisit M02 backup, M05 safe remediation and portfolio requirements | fresh restore/replay, verified regression checks, honest report |
| Environment blocked | document missing dependency or host, use conceptual alternative | required live demonstration when admitted; no automatic N/A |

Record exact upstream path, affected B criterion, old evidence, severity, targeted practice, fresh variant, actual result and reviewer. Preserve failed attempt. Final acceptance only after independent evidence, mandatory gates and rubric reconciliation. The command-line and Bash practical examinations and incident-diagnosis assessment remain separate; role readiness and stage transition depend on all applicable upstream and capstone gates, not this project alone.

## Appendix A — Targeted upstream revision index

Consult exact original lessons and the appropriate labs/projects in their own modules; use the complete dependency register in the roadmap and Capstone A §2.4 for wider prerequisites. The list below is an inventory of intended coverage, not proof that each instructional file body is available or that you completed it. Use the actual approved bodies when available; reconcile discrepancies before assessment.

| Module | Exact source paths relative to named module | Revision / integration purpose |
|---|---|---|
| 00 | `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 00 | `README.md` | Admission, prerequisite, safe execution and readiness policy; consult the relevant original file or prior proposed roadmap. |
| 01 | `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md`; `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md`; `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md` | A/S/B: owned jobs, session persistence, script design/control flow |
| 02 | `SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md`; `SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md`; `SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md`; `SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md` | A/B/C: filesystem, identities, effective access and least privilege |
| 02 | `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md`; `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md`; `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md`; `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md`; `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md`; `SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md`; `SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md` | A/B: capacity, device visibility, durability and integrity |
| 02 | `SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md`; `SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md`; `SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md`; `SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md`; `SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md`; `SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md`; `SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md`; `SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md`; `SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md` | B/C/I: trusted software, service lifecycle, journals and time |
| 02 | `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md`; `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md`; `SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md`; `SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md`; `SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md`; `SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md`; `SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md` | A/B/I: limits, security policy, backup and sync |
| 03 | `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md`; `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md`; `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md`; `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/29-jq-filter-map-select-and-object-construction.md`; `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md`; `SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md`; `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md` | A/B/I: format-aware parsing, logs, validation |
| 04 | `SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md`; `SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md`; `SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md`; `SC02-Sockets-Ports-and-Connectivity-Testing/09-lsof-network-sockets-and-process-ownership.md`; `SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md` | B/C/I: interface, route, NSS, endpoint and listener diagnosis |
| 04 | `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md`; `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md`; `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md`; `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md`; `SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/16-proxy-environment-variables-and-no-proxy.md` | B/I: HTTP/TLS, retry and proxy distinctions |
| 04 | `SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md`; `SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md` | A/B: host trust, user keys, remote command and diagnostics |
| 04 | `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md`; `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md`; `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md`; `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md`; `SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md`; `SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md`; `SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md` | A/B: secure transfers, tunnels, sessions and access restrictions |
| 04 | `SC07-Network-Capture-Performance-and-Container-Networking/31-tcp-retransmissions-latency-throughput-and-packet-loss.md`; `SC07-Network-Capture-Performance-and-Container-Networking/32-iperf3-bandwidth-testing-on-authorized-lab-hosts.md`; `SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md`; `SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md` | A/B/I: measurement and functional service checks |
| 05 | `SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md`; `SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md`; `SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md`; `SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md`; `SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md`; `SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md` | A/B/C: baseline, process scope, CPU and memory interpretation |
| 05 | `SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md`; `SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md`; `SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md`; `SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md`; `SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md`; `SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md`; `SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md` | B/I: scoped metrics, storage/FD, trace and timing |
| 05 | `SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md`; `SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md`; `SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md` | A/B/R: resource constraints and accelerator awareness |
| 05 | `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`; `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md`; `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md`; `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md`; `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md`; `SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md`; `SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md`; `SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md` | B/I: alternative fault hypotheses |
| 05 | `SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md`; `SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md`; `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md`; `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md`; `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md` | A/B/I: training/inference limits, safe benchmarking and incident response |

### Practical artifact reuse


**Module `01-Linux-Fundamentals-and-Command-Line/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/01-terminal-navigation-and-help-scavenger-hunt.md` | C/P1: select command/help and navigate a new fixture |
| `Labs/02-safe-file-operations-in-a-sandbox.md` | A/C/S: safe path and file changes; verify source preserved |
| `Labs/03-stream-redirection-and-exit-status-experiments.md` | A/S: capture stage status and streams |
| `Labs/04-environment-path-and-shell-startup-diagnosis.md` | A/B/S: environment and PATH diagnosis |
| `Labs/05-persistent-terminal-session-and-background-job-lab.md` | A/B: owned job/session recovery |
| `Labs/06-bash-arguments-conditions-loops-and-functions-lab.md` | A/S: argument/control-flow tests |
| `Labs/07-shellcheck-debugging-and-cleanup-lab.md` | A/S: static checks, debug and scoped cleanup |
| `Projects/01-reproducible-engineering-workspace-bootstrap.md` | A/P1: reuse bootstrap after path/version checks |
| `Projects/02-interactive-dataset-file-organizer-with-safe-bash.md` | A/S: reuse safe organizer and fresh weird-name test |
| `Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md` | A/S: reuse runner after error/status/cleanup tests |

**Module `02-Linux-Filesystem-and-System-Administration/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/01-filesystem-map-and-inode-inspection.md` | B/C: inspect filesystem and inode scope |
| `Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md` | A/B: allow/deny test identity in admitted VM |
| `Labs/03-disk-capacity-and-inode-diagnosis.md` | B/I: capacity vs inode evidence |
| `Labs/04-archive-checksum-and-restore-verification.md` | A/B: archive digest and restore |
| `Labs/05-package-installation-and-repository-inspection.md` | A: versioned trusted dependency admission |
| `Labs/06-systemd-service-status-and-journal-investigation.md` | B/I: status and scoped journal correlation |
| `Labs/07-scheduled-job-with-cron-or-systemd-timer.md` | B: schedule/run log correlation in authorized VM |
| `Labs/08-backup-and-restore-drill-in-sandbox.md` | A/B: independent restore into new location |
| `Projects/01-secure-shared-data-and-model-workspace.md` | A: private workspace access contract |
| `Projects/02-local-service-operations-and-log-retention-runbook.md` | B: service and retention runbook |
| `Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md` | A/B: verify independent restore and rollback |

**Module `03-Linux-Text-and-Data-Processing/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/01-search-and-filter-source-and-log-files.md` | B/I: select scoped log records |
| `Labs/02-regex-and-sed-redaction-on-synthetic-data.md` | A/B: synthetic redaction with negative checks |
| `Labs/03-awk-aggregation-and-sort-deduplication.md` | A/C: fresh grouping oracle and dedup |
| `Labs/04-safe-batch-processing-with-spaces-in-filenames.md` | A/S: filenames as data |
| `Labs/05-csv-validation-and-quoted-field-correctness.md` | A: quoted CSV with format-aware parser |
| `Labs/06-json-and-jsonl-transformation-with-jq.md` | A/B/S: validate JSONL and type/schema |
| `Labs/07-compressed-log-streaming-and-volume-analysis.md` | A/B: bounded compressed input and counts |
| `Labs/08-failed-pipeline-detection-and-safe-output-publication.md` | A/S: preserve old output when producer fails |
| `Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md` | A: ETL adaptation and exact semantic oracle |
| `Projects/02-ml-dataset-profiling-and-integrity-manifest.md` | A: manifest/count/hash provenance |
| `Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md` | B/I: request IDs and error counts |

**Module `04-Linux-Networking-and-Remote-Server-Management/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/01-interface-route-and-dns-diagnosis.md` | B/C: route and name-resolution separation |
| `Labs/02-localhost-port-and-http-endpoint-testing.md` | B/C: listener and HTTP body evidence |
| `Labs/03-http-status-headers-timing-and-tls-inspection.md` | B/I: timing and certificate trust checks |
| `Labs/04-ssh-key-and-host-verification-in-local-vms.md` | A/B: verify lab host and auth independently |
| `Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md` | A/B: staged transfer and checksum mismatch rejection |
| `Labs/06-ssh-tunnel-to-private-local-demo-service.md` | A/B: private tunnel admission; no exposure |
| `Labs/07-remote-session-reconnection-and-job-recovery.md` | A/B: reconnection vs host recovery |
| `Labs/08-controlled-network-latency-and-packet-capture-lab.md` | B/I: only authorized bounded packet/latency evidence |
| `Projects/01-secure-remote-linux-engineering-workstation.md` | A/B: approved access topology and recovery console |
| `Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md` | A/B: controlled interruption and digest recheck |
| `Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md` | B/I: layered diagnostic runbook and functional health |

**Module `05-Linux-Performance-Monitoring-and-Troubleshooting/`**

| Exact source path | Reuse and revalidation target |
|---|---|
| `Labs/01-collect-cpu-memory-disk-and-network-baseline.md` | A/B: matched scope and intervals |
| `Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md` | A/I: controlled comparable workload and hypotheses |
| `Labs/03-process-tree-signals-and-graceful-job-cleanup.md` | A/B: owned process cleanup |
| `Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md` | B/I: FD/capacity supplied or bounded live case |
| `Labs/05-trace-owned-process-and-correlate-log-events.md` | B/I: owned trace and event correlation |
| `Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md` | A/R: GPU live or explicitly recorded/simulated metrics |
| `Labs/07-troubleshoot-failed-service-and-port-conflict.md` | B/I: failed service and port conflict |
| `Labs/08-build-incident-timeline-and-validate-remediation.md` | B/I: timeline and before/after checks |
| `Projects/01-linux-system-health-and-resource-monitoring-toolkit.md` | A/B: reusable bounded monitoring toolkit |
| `Projects/02-ml-training-job-resource-bottleneck-investigation.md` | A/I: independent workload-progress and resource correlation |
| `Projects/03-ai-inference-host-incident-response-and-performance-report.md` | B/I: incident report, diagnosis and recovery verification |

For further revision use the original Stage 0 dependency map and the applicable module-level acceptance files. Do not infer completed competencies from this index.
