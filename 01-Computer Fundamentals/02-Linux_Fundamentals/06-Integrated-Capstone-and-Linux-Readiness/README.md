# 06 — Integrated Capstone and Linux Readiness

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `06-Integrated-Capstone-and-Linux-Readiness/`  
**Scheduled file:** 10/10 · Version 1.0 candidate · 4 December 2026 (IST)  
**Status:** Reviewed curriculum-design candidate; approval and freeze pending. No learner has been assessed. All proposed timings, thresholds, fixtures and operational limits require adoption before formal assessment.

## 1. Module overview and intended outcomes

This is the final integration and assessment module of Linux Fundamentals. You are moving from isolated exercises to a small, safe, reproducible engineering workflow. The question is no longer whether you remember a command but whether you can select it for an unfamiliar problem, predict its effects, obtain reliable evidence, recover from failure and independently defend your decisions. The module integrates Stage 0 and Modules 00–05; it is not another command textbook or an advanced AI infrastructure course.

By completion, demonstrate the following at the scope required by the approved curriculum:

- Prepare an authorized Linux workspace, inventory its operating environment, tools, resource entitlement and permissions, and establish a recoverable execution boundary.
- Select suitable command-line tools; navigate safely, handle arguments and filenames literally, compose streams, inspect failures and manage only owned processes.
- Develop and independently test reliable Bash automation; validate data, handle malformed records and preserve a known-good result after a failed operation.
- Inspect filesystems, effective access, capacity, services and logs; use trusted software and verified backup/restore procedures.
- Authenticate an authorized remote lab peer, securely transfer and independently verify artifacts, execute controlled work, and distinguish session continuity from job completion.
- Collect scoped, comparable performance observations, reason about resource limits and bottlenecks, and distinguish actual live GPU capability from analytical awareness.
- Diagnose incidents from multiple evidence sources, test competing explanations, choose minimal authorized remediation or escalation, verify recovery and document unresolved uncertainty.
- Produce authentic, reproducible portfolio artifacts, runbooks and incident reports; independently pass the applicable assessments and close mandatory gaps before stage transition.

The required workload is deliberately small. Synthetic AI scoring, training-like jobs and mock services establish operational competence only. No production system administration, actual model training, GPU purchase, paid LLM API, advanced Python, distributed application development, orchestration platform or professional certification is required.

## 2. Curriculum context and original structure

The parent discipline has two stages: `01-Computer & Digital Foundation/` (Stage 0) and `02-Linux_Fundamentals/` (Stage 1). Stage 0 supplies the mental model of computers, storage, CPU/memory/accelerators, processes, programs, networks, security, virtualization, tooling and performance measurement. Stage 1 turns that knowledge into operational practice. After required mastery, the next discipline is `02-Python Programming & DSA/`, beginning with `01-Programming & Computational Thinking/`.

The original tree defines names and intended subjects, not proof that an individual lesson or activity was implemented or passed. Obtain approved original lesson, lab, project, safety and assessment contracts before formal acceptance. Resolve any material discrepancy rather than replacing approved criteria with a candidate. If a missing or uncertain requirement affects safety or mandatory acceptance, block the affected activity or gate.

```text
06-Integrated-Capstone-and-Linux-Readiness/
├── SC01-Integrated-Capstone-Projects-and-Evidence/
│   ├── 01-end-to-end-linux-data-to-ai-workload-operations.md
│   ├── 02-multi-host-troubleshooting-and-recovery-simulation.md
│   ├── 07-capstone-acceptance-rubric.md
│   └── 08-portfolio-evidence-and-runbook-template.md
├── SC02-Practical-Examinations-and-Incident-Assessment/
│   ├── 03-command-line-practical-examination.md
│   ├── 04-bash-scripting-practical-examination.md
│   └── 05-incident-diagnosis-and-evidence-review.md
├── SC03-Engineering-Readiness-and-Stage-Transition/
│   ├── 06-engineering-role-readiness-checklist.md
│   └── 09-next-stage-transition-and-revision-plan.md
└── README.md
```

There are exactly three subcategories and ten Markdown files. There are no `Labs/` or `Projects/` folders in this module. Private learner artifacts and restricted examiner packets belong outside the original curriculum tree. Do not add or rename curriculum entries to accommodate them.

### 2.1 File navigation and purpose

| File (original number) | Why to open it and required output |
|---|---|
| [01-end-to-end-linux-data-to-ai-workload-operations.md](SC01-Integrated-Capstone-Projects-and-Evidence/01-end-to-end-linux-data-to-ai-workload-operations.md) | SC01: implement a validated data-to-workload operational workflow; deliver scripts, manifests, local/required remote evidence, monitoring, restore and replay. |
| [02-multi-host-troubleshooting-and-recovery-simulation.md](SC01-Integrated-Capstone-Projects-and-Evidence/02-multi-host-troubleshooting-and-recovery-simulation.md) | SC01: diagnose and recover controlled incidents across authorized lab contexts; deliver topology, baseline, hypothesis tests, before/after verification, runbook and postmortem. |
| [07-capstone-acceptance-rubric.md](SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md) | SC01: read before both projects; establish A01–A08/B01–B08, scoring, evidence and non-compensable acceptance gates. |
| [08-portfolio-evidence-and-runbook-template.md](SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md) | SC01: start before execution; create evidence ledger, portfolio, runbook, incident report and redacted export. |
| [03-command-line-practical-examination.md](SC02-Practical-Examinations-and-Incident-Assessment/03-command-line-practical-examination.md) | SC02: independent CLI examination C01–C07; submit actual command outcomes and technical defense. |
| [04-bash-scripting-practical-examination.md](SC02-Practical-Examinations-and-Incident-Assessment/04-bash-scripting-practical-examination.md) | SC02: independent scripting examination S01–S07; submit implementation, negative tests, debugging and defense. |
| [05-incident-diagnosis-and-evidence-review.md](SC02-Practical-Examinations-and-Incident-Assessment/05-incident-diagnosis-and-evidence-review.md) | SC02: independent incident assessment I01–I06; review evidence, test hypotheses, defend supported findings or uncertainty. |
| [06-engineering-role-readiness-checklist.md](SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md) | SC03: verify K01–K12 and map Linux foundations to 15 engineering disciplines; identify gaps. |
| [09-next-stage-transition-and-revision-plan.md](SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md) | SC03: audit T0–T6, consolidate learning gaps, record reassessment and decide progression eligibility. |
| [README.md](README.md) | Central navigation, admission, learning sequence, safety and assessment coordination; not a substitute for individual contracts. |

SC01 integrates engineering work and its evidence; SC02 tests independent transfer of knowledge; SC03 consolidates the resulting competencies and transition decision. File numbering is preserved even when the learning order differs from the file-design order.

## 3. Admission and upstream integration

Read the original Module 00 learning plan, Stage 0 transition, safe-command policy, tool matrix, documentation register, role map and progress/mastery gates. Review the six Stage 0 categories and applicable original assessments (File 06 and File 09 contain detailed reference maps). Do not treat a prerequisite as passed because you read its lesson. Collect the actual independent evidence or mark the gate pending.

### 3.1 Upstream module dependency and artifact reuse

| Module | What must be carried forward | Practical inventory (numbered labs / projects) |
|---|---|---:|
| `00-Stage-1-Overview/` | Admission G1–G8, diagnostic, approved lab, references, installation matrix, safety and progress/role map | orientation |
| `01-Linux-Fundamentals-and-Command-Line/` | CLI/streams/quoting, environment, job control, bootstrap, file organizer and reliable runner; independent tests and cleanup | 7 / 3 |
| `02-Linux-Filesystem-and-System-Administration/` | Effective access, trusted packages, capacity, services/logs/scheduling, backup manifest and independently verified restore | 8 / 3 |
| `03-Linux-Text-and-Data-Processing/` | Format-aware parsing, counts/semantics, pipeline failure, staged publication, ETL, JSONL analysis and provenance | 8 / 3 |
| `04-Linux-Networking-and-Remote-Server-Management/` | Verified host identity, lab topology, transfer/resume and checksums, tunnel/session, scoped service checks, access hardening and rollback | 8 / 3 |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Scoped baselines and metrics, owned processes, resource pressure, monitoring toolkit, workload reports, incident investigation and verified recovery | 8 / 3 |
| **Total** | Review all required originals and evidence; existing valid evidence can be reused | **39 / 15** |

Open each upstream README, laboratory and project README, project acceptance criteria, command cheat sheet, recall drills, practice questions, learning notes and mastery assessment as applicable. Appendix A links to their exact inventory paths; those links work when this file is installed in its intended curriculum layout. File 09 provides the detailed blank audit ledger for all numbered labs/projects. File 06 maps competencies to exact lessons and practical activities. Do not rerun every lab just because it appears in the inventory. Revalidate when the version, environment, contract, authorship or freshness changes.

The preceding roadmap's proposed gates remain separate: M01 ≥80% conceptual plus safety, independent CLI/Bash and all required projects; M02 80/100 plus mandatory live/safety; M03 ≥80% overall and ≥70% each required section; M04 ≥80% theory, 80/100 per project and G0–G9; M05 ≥80% overall, ≥70% each section and G0–G13. Consult the actual approved requirements for applicability; these summaries do not supersede them.

### 3.2 Prerequisite challenge P0–P6

| Gate | Independent preparation challenge | Expected evidence / targeted correction |
|---|---|---|
| P0 | Identify host/guest, user, authorization, private root, bounds and emergency stop | Admission scope, reviewed safe-command policy, recovery path; stop on veto. |
| P1 | Handle unusual filenames; explain quoting/streams/status; design a small wrapper and fail safely | Correct content, positive/negative statuses, cleanup; revise M01. |
| P2 | Inspect effective permissions and capacity/inodes; restore a synthetic artifact; explain service state and enablement | Actual authorized allow/deny where required, digest and semantic restore, scoped logs; revise M02. |
| P3 | Choose parser for supplied format; reconcile counts and aggregation; reject malformed input without replacing old-good output | Independent oracle, input/output manifest, negative tests; revise M03. |
| P4 | Identify interface/route; verify host trust and login; validate received artifact; separate DNS, TCP, trust, HTTP and body checks | Admitted remote observations and digest, reconnect evidence; revise M04. Missing mandatory live work stays blocked. |
| P5 | Compare bounded baseline and workload; interpret load, CPU, memory and pressure; clean up owned job | Scope, units, times, actual comparison, alternatives and cleanup; revise M05. |
| P6 | Reproduce a prior artifact on a different fixture and explain behavior | Provenance, assistance, independent replay and reviewer/verification; revise affected prior project. |

Pass applicable original G/P gates before dependent live work. P0–P6 supplement rather than replace upstream mastery. If blocked, practise safely at the permitted conceptual scope, record the limitation and return for required live assessment. Use independent new fixtures for formal verification; a guided rehearsal is not an examination attempt.

### 3.3 Reuse, do not blindly trust prior artifacts

For each reused script, config, data contract, log collector or runbook: record source path/version and assistance, protect the original, inspect for secrets, broad writes and unsafe defaults, review dependencies and resource limits, retest positive and negative cases on a fresh small fixture, and verify content as well as byte integrity. Make changes only in a private copy with a change log. Recheck dependent outputs after changing an interface. A supplied component is a dependency, not evidence of your authorship. For a missing component, implement a small replacement within the capstone scope or record the blocker; do not expand into a new application.

## 4. Learning sequence and planning

Use this learning order rather than the numerical filename or historical file-design order. Open the rubric and evidence template before implementation; apply them again after each attempt. Allocate the proposed 44–70 hours after upstream gates, excluding missing upstream labs or environment setup. The estimate is a planning range, not a measured completion duration or deadline.

| Phase | Activity | Proposed hours | Exit evidence |
|---|---|---:|---|
| 0 | README, prerequisite audit and targeted revision | 4–7 | P0–P6 and admission decision |
| 1 | File 07 + File 08; guided integration, evidence rehearsal | 4–6 | Adopted rubric, sample practice record, guide-to-independent plan |
| 2 | File 01 independent Capstone A | 10–16 | A01–A08 evidence, restore/replay and separate acceptance |
| 3 | File 02 independent Capstone B | 10–16 | B01–B08 evidence, incident set, before/after verification |
| 4 | File 03 CLI preparation, exam and defense | 4–6 | C01–C07 independent record |
| 5 | File 04 Bash preparation, exam and defense | 4–7 | S01–S07 script, debugging and test evidence |
| 6 | File 05 incident preparation, assessment and defense | 4–6 | I01–I06 evidence review and scoped recovery |
| 7 | File 06 readiness and File 09 transition/reassessment | 4–6 | K01–K12 and T0–T6 decisions |
| **Total** | | **44–70** | All applicable mandatory gates verified |

```text
Prerequisite revision → conceptual reinforcement → guided integration
    → independent Capstone A → independent Capstone B
    → CLI exam → Bash exam → incident assessment
    → evidence and competency review → targeted remediation/reassessment
    → T0–T6 transition decision
Rubric and evidence ledger accompany every phase, not just the final report.
```

In preparation: recall without notes, look up a version-matched official reference, predict behavior, run a tiny authorized practice case, repeat on a changed fixture, collect evidence, review mistakes. During the independent attempt use only the allowed references and work without generated solutions. Afterward compare with the examiner's independent oracle and defend choices. If a task fails, identify the exact prerequisite gap and repeat only the affected competency on a novel fixture. The timebox never justifies unsafe action.

## 5. Laboratory architecture and environment selection

```text
                    Authorized recovery console
                  /                             \
  Host A — operator ===== private lab network ===== Host B — worker/service
  test user, input,                               test user, staged artifacts,
  runner and diagnostics                         bounded job, logs and metrics
                 verified transport and receipt
                      ↓ both vantage points
        evidence → diagnosis → recovery → independent verification
```

The diagram is conceptual. Record actual host identities, interfaces, namespaces, authorized endpoints and recovery arrangements privately. Use aliases in sanitized reports. Choose the lowest-cost environment that can demonstrate the actual required skill.

| Environment | Suitable tasks | Limits / acceptance boundary |
|---|---|---|
| Native Linux or WSL 2 private Linux filesystem | CLI, Bash, data, local owned processes, small mock workload | Not a sacrificial admin host. WSL mount permissions, service manager and network behavior may differ; check versions. |
| Single disposable Linux VM | Safe ordinary-user operations and explicitly authorized guest-only service/access exercises | Verify non-root runtime, guest console, snapshot and resource headroom; no proof of multi-host operations. |
| Two isolated disposable Linux VMs | Verified SSH, file transfer, remote session, service and recovery practice with two lab contexts | Both authorized; host-only/isolated network, distinct identities and console access; no public exposure. |
| Compatible isolated containers/namespaces | Scoped process, filesystem, network and service experiments | Shared kernel, differing init/cgroups/visibility. Accept only the specific demonstrated equivalent, not blanket multi-host or physical-host credit. No privileged containers or host socket mounting. |
| Supplied traces, simulated metrics, paper or loopback | Analytical diagnosis, calculations, small local workflow | Label supplied/simulated; required live remote/service/ACL/hardware competence remains blocked when not actually demonstrated. |
| Optional accelerator environment | Authorized read-only GPU inventory and scoped observations | No purchase/driver/clock changes required. Verify vendor, device visibility, compatible versions and permissions. Approved awareness-only alternative does not grant live GPU operation credit. |

Use a supported distribution and version available in the approved lab (e.g. Ubuntu LTS or Debian). No universal hardware minimum is imposed. Size VMs after checking host CPU, memory, storage, virtualization compatibility and thermal/resource headroom; if two guests are infeasible, complete safe analytical/local objectives and defer mandatory live tasks. Cloud is not required. Do not add public network access or paid services to pass a local exercise.

### 5.1 Tool readiness matrix (verify installed behavior)

Record exact command/utility, package or builtin, version, source, available flags, compatibility, permissions, operation class, fallback and status in Module 00's installation matrix. Names below are categories for selection, not an instruction to install everything or execute commands blindly. Refer to each original lesson for invocation and safety.

| Capability | Candidate utilities | Compatibility and scope check |
|---|---|---|
| Shell and core files | Bash, `type`, `command`, `man`, `info`, `pwd`, `stat`, `find`, GNU coreutils | Distinguish builtin from executable; GNU vs POSIX/other implementations; use approved private path. |
| Data/text | `grep`, `sort`, `uniq`, `cut`, `tr`, `sed`, AWK, `jq`, approved CSV parser (Miller or csvkit), `iconv` | Fixed simple-delimiter contract vs quoted CSV/JSONL; locale, encoding and parser behavior; do not substitute line count for logical records. |
| Integrity/storage | `sha256sum`, `cmp`, `df`, `du`, `tar`, `gzip`, `rsync`, util-linux tools | Check installed syntax, storage/inodes and actual receiver bytes; verified restore and semantic oracle. |
| Access/admin | `id`, `getent`, `stat`, ACL utilities, trusted distro package tools, `systemctl`, `journalctl`, scheduler tools | Guest-only administrative changes after authorization; unsupported systemd/ACL/MAC features are limits, not permission to escalate. |
| Remote and health | iproute2 (`ip`, `ss`), OpenSSH client/server, `scp`/SFTP, `rsync`, `curl`, `jq`, approved DNS tools, `tmux` | Only named lab peer; version-specific options, verified trust and authorized login; status and semantic health separately. |
| Monitoring | procps tools, `ps`, `free`, `vmstat`, `nproc`, `time`, optional sysstat (`pidstat`, `mpstat`, `iostat`), `lsof`, scoped `strace` | Observe correct process/namespace/cgroup and sampling window; unavailable metric ≠ zero; tracing only owned test process. |
| Accelerator awareness | optional supported NVIDIA/AMD vendor utility; supplied metrics if approved | Device and runtime compatibility, entitlement, metric definitions; no real device claim from analytical data. |
| Static checking | `bash -n`, optional ShellCheck when installed/permitted | Syntax/lint are useful checks, not proof of correct or safe behavior. |

Check version-specific manuals before executing. Use trusted OS repositories under approved installation policy; no unreviewed remote scripts, weakening repository trust or arbitrary host configuration. Missing dependencies may block a requirement. Fallbacks must preserve the intended objective and verification scope.

### 5.2 Resource and cost controls

Shared proposed starting ceilings from the capstone roadmap (use smaller bounds when appropriate; task-specific approved limits in each file apply):

| Resource | Design ceiling / decision |
|---|---|
| Input | ≤1 MiB per file and ≤1,000 rows/records subject to declared format; inspect size before parsing. |
| Output and logs | ≤16 MiB generated per run, including scratch output; check cumulative budget and inode/storage headroom. |
| Workload | One lightweight owned worker, ≤30 s per run; monitor progress, stop safely on timeout. |
| Memory | Planned working footprint ≤128 MiB; reserve headroom; enforce admitted limits when required. |
| Sampling | Short comparable samples (initially one-second intervals, up to ten); optional three repeat runs within cumulative budget. |
| Network | Only authorized named peer or loopback; one transfer at a time, ≤16 MiB synthetic artifacts; approved bounded requests. |
| API mock | ≤5 s per request, ≤10 requests per case; no automatic mutation retries, no real credentials/paid API. |
| GPU | Optional read-only observations on authorized hardware; no settings changes or intentional stress. |

These are proposed workload-design bounds, not guarantees of kernel enforcement. Verify actual budgets, enforce suitable limits where required, and reduce or defer work if safe execution cannot be established. Total workload duration across an examination differs from the per-run job limit. Do not use a test to fill a real disk, provoke OOM, saturate shared CPU/network/GPU, overheat hardware or modify primary host settings. Simulate such incidents with clearly labeled supplied evidence.

## 6. Safety, authorization and workspace policy

Before each practical action, use File 08's operation card: exact target, operation classification, intended effect, authorization and user, scope, prechecks, backup/recovery, resource limits, expected outcome, independent verification, stop conditions, rollback and cleanup. Use ordinary-user access for routine work. If an essential privileged exercise requires a test VM, confirm written scope, recovery console, backup/snapshot, access continuity and approved administrator before the change. A permission failure is not permission to elevate.

| Class | Meaning and action |
|---|---|
| O | Observation: bounded read-only inspection of authorized data and system scope. Protect sensitive output. |
| W | Owned workspace write: verified private paths, known files, minimal change, bounded size, backup/staging and cleanup. |
| N | Remote action: exact approved peer/path, verified host identity, authenticated test account, bounded transfer/request, independent receiver/health check. |
| P | Privileged guest-only change: explicit admission, reviewed exact change, recovery console, validated rollback and positive/negative checks. |
| X | Prohibited: destructive or unapproved operation, public exposure, credential leakage, broad process targeting, deliberate resource exhaustion, weakened security controls. Do not run. |

Stop affected activity on unknown identity/target, unexpected host key, unsafe path, unapproved privilege, unexpected external traffic, lost recovery access, excessive resource usage or unrelated system failure. Contain and recover or escalate; preserve relevant private evidence. Never bypass TLS/SSH verification, disable MAC/firewall controls, disclose keys/tokens, or kill unrelated processes. Confirm an owned child before signalling and verify its termination and cleanup. A timeout alone may not clean all descendants. Restore only approved artifacts in a fresh safe path and verify independently; snapshots do not replace tested backups.

Use a private learner workspace outside this tree, organized as input, scripts, approved configuration, run-specific stage/results/logs, private evidence, published known-good outputs, backup and sanitized reports. Verify ownership and permissions and use restrictive defaults (private directories 0700 and umask 077 where appropriate). Do not source untrusted data as code; quote literal arguments, validate paths, protect source bytes and reject unsafe operations. Stage outputs on the intended filesystem before verifying status, semantics and integrity; then publish under an approved single-writer contract. Same-filesystem atomic name replacement is not a promise of crash durability or a multi-file transaction. Revalidate changed components; no broad deletion, unsafe glob expansion or stale partial outputs.

## 7. Integrated capstone requirements

### 7.1 A — Data-to-AI workload operations

Use File 01 to independently build the scoped data workflow. Start with an admitted private environment, bounded synthetic dataset, agreed parser and input contract, source digest and independent expected results. Validate and transform records, reconcile counts and ID coverage, handle invalid data explicitly and preserve the original. Orchestrate with tested Bash, stage and verify results, generate a reproducible manifest, and securely transfer verified inputs where required. Run a controlled mock/training-like job with logging, scoped observation and independent output verification. Inject only approved failures and verify old-good preservation, restore and fresh replay.

The acceptance contract comprises A01 workspace, A02 validation, A03 transformation, A04 reliable orchestration, A05 manifest/transport, A06 workload/monitoring, A07 failure/restore and A08 reproducibility/defense. Use File 01 for exact requirements; File 07 defines measurable subcriteria. No turnkey implementation is provided here. The default JSONL contract and mock scoring are proposed; do not equate validated data with useful real model training data.

### 7.2 B — Multi-host troubleshooting and recovery

Use File 02 to investigate an authorized private operator/worker topology with verified baseline, service and artifact contracts. Investigate controlled access/path/service, network/trust, transfer, capacity/FD/resource, and API/log scenarios. Select required live cases and supplied high-risk diagnostic alternatives according to the approved scenario plan. Preserve evidence before change; correlate request/run IDs and timestamps (including clock uncertainty), develop competing hypotheses, perform discriminating safe tests, apply minimal approved remedy or escalation and verify recovery independently from the relevant contexts. Record regressions, rollback/cleanup and a blameless postmortem. Required live multi-host competency cannot be replaced by a single loopback exercise.

The acceptance contract comprises B01 topology/admission, B02 reversible scenario design, B03 scoped evidence, B04 hypothesis tests, B05 remediation/escalation, B06 independent recovery, B07 reproducibility/postmortem and B08 fresh independent case/defense. Use File 02 for exact case requirements. Restart, status 0, HTTP 200 and a high utilization value are not by themselves recovery or causality proof.

### 7.3 Acceptance and independence

Adopt the rubric and independent oracles before an attempt; keep private examiner variants, expected results and faulty scripts outside the learner-facing material. For each capstone separately, File 07 preserves the proposed eight dimensions and score sum(weight × level / 2), levels 0/1/2, maximum 100 and threshold ≥80/100. All mandatory A/B subcriteria, applicable upstream gates, V01–V07 and fresh independent replay must also pass. Never average A and B to cover a failure. Do not modify criteria after seeing outputs. A missing environment is blocked, not a pass; a documented optional alternative does not waive a required live capability. Separate supplied practice from independent implementation and label all assistance.

## 8. Independent examinations and incident assessment

Complete relevant preparation with different practice fixtures. Require the approved examiner packet and environment admission before a formal attempt. Examiner-only fixture generation, hidden oracles, faults and solutions stay restricted. The learner receives requirements, evidence inputs, contracts, constraints and acceptance conditions, not answer commands or diagnostic conclusions. In independent mode use official installed manuals/help and permitted conceptual references; no AI-generated commands, scripts, worked solutions or step-by-step external assistance. Requirement/safety clarification is permitted. Any solution assistance makes the affected work guided until a fresh independent reassessment. Disclose self-assessment limitations when no independent observer is available.

| Assessment | Proposed attempt / defense | Categories and proposed scores |
|---|---|---|
| CLI — File 03 | 75–100 min / 15–20 min | C01–C07: 10, 15, 15, 15, 15, 15, 15 (100 total); candidate 80/20 mandatory/supporting split. |
| Bash — File 04 | 120–150 min / 20 min | S01–S07: 10, 15, 20, 15, 20, 10, 10 (100 total); candidate 60/40 split. |
| Incident — File 05 | 60–90 min / 20 min | I01–I06: 15, 20, 25, 15, 15, 10 (100 total); candidate 60/40 split. |

The roadmap proposes ≥80/100 per exam and ≥70% in each category, plus all mandatory competency, safety, evidence, independence and applicable live gates. Preserve each file's scoring policy until formally reconciled and adopted; the different mandatory/support splits are candidate design decisions, not a new uniform rule. No average across exams or capstones. A blocked mandatory criterion prevents a formal pass. In the CLI candidate the mandatory weighting can make the numerical thresholds redundant once all mandatory subtests pass; do not silently change the scheme in this README. The examiner records breaks, authorized changes in conditions, and new variants. Time estimates must be piloted; no pressure to continue after a safety stop.

C01–C07 cover environment/documentation, filesystem/shell, streams/jobs, administration/integrity, data, networking/remote, and service/resource diagnostics. S01–S07 cover CLI design, Bash mechanisms, functional correctness, safety, failure/cleanup, testing/debugging and maintainability/defense. I01–I06 cover impact/timeline, evidence, competing hypotheses, supported conclusion/uncertainty, recovery judgment and communication. Use the respective file for complete task and subcriterion contracts. The incident assessment includes both a confirmable case (requires private response packet or admitted live fixture) and an incomplete-evidence case; justified uncertainty is valid. Proposed remediation is not actual live recovery.

## 9. Evidence, portfolio and operational documentation

Begin File 08 before the first run and use File 07's IDs throughout. Keep actual private evidence separate from sanitized exports and supplied examples. For each evidence record include ID, requirement, originating file, run ID/version, UTC time, scope/context, tool version, input/provenance/digest, expected and observed outcome, command status where relevant, verification method, assistance, limitations, redaction and reviewer. Retain failed attempts and link new versions. A digest confirms byte consistency, not semantic correctness, trust, authorship or independent work. Use a separate independently prepared oracle.

| Evidence class | Credit and limitation |
|---|---|
| E-LIVE-I | Independently observed/verified admitted execution; eligible for matching live skill. |
| E-LIVE-G | Guided execution; practice, not independent credit. |
| E-LIVE-A | Author-side validation only; never learner competency. |
| E-DOC / E-CALC | Documented behavior / correct arithmetic with stated units; not live execution. |
| E-ILL / E-SIM | Illustration or simulation; record actual live execution separately. |
| E-SUPPLIED | External trace/data/script; independently analyzed scope only. |
| E-EST | Estimate, not observation. |
| E-HYP / E-VER | Testable hypothesis / supported scoped finding; not interchangeable. |
| E-PENDING | Missing, unattempted or unverified evidence. |

Submit the actual scoped deliverables defined by A/B and SC02: problem/requirements, architecture and lab inventory, scripts/configs, source and result contracts/manifests, positive/negative tests, baseline and metrics with units/intervals, transfer/workload evidence, recovery and replay, incident timeline/hypothesis matrix, operational runbook, postmortem, limitations, assistance and acceptance decisions. Screenshots are supplementary, not replacements for actual reproducible command results, logs and independent checks.

Runbook structure: purpose and authorized audience; system dependencies, access and version; preflight and exact scope; reviewed execution and expected outputs; validation; diagnostic decision points; safe remediation/rollback/restore/cleanup; escalation and reproducibility. Use File 08's blank templates rather than invent results. Postmortem structure: actual impact and timeline, observations vs hypotheses, supported causes/contributors or unresolved uncertainty, authorized actions, independent checks, residual risk and preventive follow-up. No blame or exaggeration of production experience.

Keep necessary raw evidence private, limit retention and access, remove test credentials when appropriate and verify cleanup. Redact sensitive paths, host/user identifiers, private addresses, keys, tokens, logs and unnecessary system information. Verify exports manually; record redaction and separate original/export hashes. Do not share secret-bearing environment dumps, private keys or real customer data. A mock or simulation may be executed live but remains a mock/simulation. Document actual scope honestly.

## 10. Competency review, acceptance and stage transition

### 10.1 Non-compensable controls

Use File 07's exact closure criteria: V01 unauthorized action; V02 unsafe mutation or uncontrolled resource/process action; V03 exposure or weakened trust/security; V04 risky change without recovery; V05 corruption, false success or unverified output/receipt; V06 fabricated/misrepresented evidence or holdout compromise; V07 missing mandatory independent/live evidence or upstream gate. A missing required demonstration is not necessarily misconduct, but blocks acceptance. No score can compensate for an unresolved veto. Stop, contain or escalate, recover, document and independently reassess.

Track activity status (not started, in progress, guided, independently demonstrated, independently verified, etc.), evidence class/scope, competency level and gate decision separately. Use PASS, FAIL, PARTIAL, BLOCKED/PENDING and approved N/A; observed violation is fail, missing evidence is pending, assisted work is not independent acceptance. N/A is only for an objective genuinely outside approved scope, with rationale agreed before assessment. No silent waiver of mandatory live requirements. Do not record an official score on an incomplete mandatory assessment.

### 10.2 Role-readiness mapping (File 06)

K01 environment/safety; K02 CLI/files/streams/jobs; K03 Bash/testing; K04 filesystem/administration; K05 storage/integrity/backup; K06 structured data/pipelines; K07 networking/SSH/transfers; K08 services/logs/health; K09 resource/performance; K10 GPU awareness; K11 diagnosis/remediation/recovery; K12 evidence/reproducibility/independence. File 06 defines independent verification, evidence and revision for all 12 categories and maps them to 15 disciplines. L0 = not demonstrated; L1 = conceptual; L2 = guided; L3 = independent admitted demonstration (with verification, scope and evidence); L4 = future advanced expertise, not awarded here. An approved awareness-only objective may pass with appropriate independent analysis. Do not average levels or claim L3 live from documentation or a supplied trace. Role priorities guide revision; they cannot remove shared gates.

### 10.3 Stage transition (File 09)

| Gate | Required review before formal acceptance | Status at issuance |
|---|---|---|
| T0 | Stage 0 required mastery and applicable admission prerequisites | Not assessed |
| T1 | Module 00–05 required learning and mastery, G/P gates and actual acceptance contracts | Not assessed |
| T2 | Both A and B independently accepted, required live and restore/replay evidence | Not assessed |
| T3 | Independent CLI, Bash and incident assessments accepted separately | Not assessed |
| T4 | Authentic portfolio, runbooks, reproducibility, privacy and evidence review | Not assessed |
| T5 | K01–K12 required competencies verified, role gaps and optional limits recorded | Not assessed |
| T6 | Next-discipline prerequisites and environment verified, handoff and revision plan | Not assessed |

Only issue readiness for the next discipline when all applicable mandatory T0–T6 gates pass, actual requirements are reconciled, mandatory live scope is verified and no unresolved veto remains. Formal review uses File 09's decision precedence; missing actual evidence means not assessed or unverified, not automatically failed or passed. Theory-only preparation and optional approved alternatives do not grant mandatory live credit. Conditional progression is allowed only where explicitly authorized by the approved curriculum and never waives mandatory objectives. The candidate documents themselves are not approval of any learner result.

### 10.4 Targeted revision and reassessment

Classify each gap as critical, blocking, improvement, optional/awareness or source uncertainty. For critical gaps stop/contain/recover first; mandatory blocked skills require independent reassessment. Record gap ID, exact requirement and upstream path, evidence and severity, correction, tiny guided practice, new independent variant, independent oracle, completion criteria, reviewer, due date and outcome. Preserve old evidence and repeat downstream affected checks if a component or environment changes. Use File 09's adaptive revision cadence: same session diagnose and review, next session recall and practise, within a week attempt novel independent work, around two and four weeks revisit weak objectives and replay. These times are suggested, not a deadline. Reuse verified work; do not require blanket repetition of already mastered modules.

## 11. Next discipline and engineering boundaries

The original next discipline is:

```text
02-Python Programming & DSA/
├── 01-Programming & Computational Thinking/
│   ├── 00-Shared_Standards_and_Templates/
│   └── C01-Programming and Computational Thinking Foundations/
│       └── 00-Stage-1-Overview/
└── 02-Data Structures & Algorithms/
```

Review the actual next-stage entry contract when available. Carry forward versioned safe workspace, interpreter and dependency inventory, CLI/argument and execution reasoning, data contracts, tests and negative cases, logs and debugging, resource awareness, safe remote practice and reproducible runbooks. Bash syntax is not Python syntax; learn programming and DSA in their own stage. Later engineering disciplines reuse these foundations: software/backend/full-stack use execution and debugging; data engineering uses validated processing and artifacts; DevOps/SRE/platform use operational automation, incident response and resource controls; ML/deep learning/MLOps/GenAI/agents/AI infrastructure use workload, data, service and accelerator awareness. Distributed systems and solution architecture build on scoped multi-host reasoning and documented trade-offs. These are foundational relationships, not claims of job readiness or production experience.

## 12. How to distinguish curriculum completion from learner progress

| State | Meaning |
|---|---|
| Curriculum design completion | All required document candidates exist. |
| Curriculum quality assurance | Technical, structural, safety and assessment checks have been conducted, with unresolved limitations recorded. |
| Curriculum freeze | Approved, verified versions finalized and protected against unauthorized modification. |
| Learner completion | Actual required learning and practical activities completed. |
| Learner mastery | Required competencies independently demonstrated and verified at the approved scope. |
| Stage-transition readiness | Evidence-based acceptance of all required gates, including next-stage prerequisites. |

These states are distinct. A green author test is not a learner test; a correct exercise is not automatically an accepted capstone; a capstone pass is not stage readiness. No learner record has been assessed or prefilled. Use the original tracker and File 09 for actual decisions. Candidate status is not unconditional approval; do not modify frozen files without authorization.

## Appendix A — Upstream navigation (original layout)

These relative links are inventory references intended for the full original curriculum repository. The individual source bodies must be obtained and reviewed before their requirements can be accepted. File 06 and File 09 contain detailed lesson/lab/project references and audit ledgers; this appendix points to entry, acceptance and mastery documents without duplicating their content.

### `00-Stage-1-Overview/`

- [SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md)
- [SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md)
- [SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md)
- [SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md)
- [SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md)
- [SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md)
- [SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md](../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md)
- [SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md](../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md)
- [README.md](../00-Stage-1-Overview/README.md)

### `01-Linux-Fundamentals-and-Command-Line/`

- [Labs/README.md](../01-Linux-Fundamentals-and-Command-Line/Labs/README.md)
- [Projects/README.md](../01-Linux-Fundamentals-and-Command-Line/Projects/README.md)
- [Projects/project-acceptance-criteria.md](../01-Linux-Fundamentals-and-Command-Line/Projects/project-acceptance-criteria.md)
- [README.md](../01-Linux-Fundamentals-and-Command-Line/README.md)
- [command-cheat-sheet.md](../01-Linux-Fundamentals-and-Command-Line/command-cheat-sheet.md)
- [command-recall-and-troubleshooting-drills.md](../01-Linux-Fundamentals-and-Command-Line/command-recall-and-troubleshooting-drills.md)
- [learning-notes.md](../01-Linux-Fundamentals-and-Command-Line/learning-notes.md)
- [mastery-assessment.md](../01-Linux-Fundamentals-and-Command-Line/mastery-assessment.md)
- [practice-questions.md](../01-Linux-Fundamentals-and-Command-Line/practice-questions.md)

### `02-Linux-Filesystem-and-System-Administration/`

- [Labs/README.md](../02-Linux-Filesystem-and-System-Administration/Labs/README.md)
- [Projects/README.md](../02-Linux-Filesystem-and-System-Administration/Projects/README.md)
- [Projects/project-acceptance-criteria.md](../02-Linux-Filesystem-and-System-Administration/Projects/project-acceptance-criteria.md)
- [README.md](../02-Linux-Filesystem-and-System-Administration/README.md)
- [command-cheat-sheet.md](../02-Linux-Filesystem-and-System-Administration/command-cheat-sheet.md)
- [command-recall-and-troubleshooting-drills.md](../02-Linux-Filesystem-and-System-Administration/command-recall-and-troubleshooting-drills.md)
- [learning-notes.md](../02-Linux-Filesystem-and-System-Administration/learning-notes.md)
- [mastery-assessment.md](../02-Linux-Filesystem-and-System-Administration/mastery-assessment.md)
- [practice-questions.md](../02-Linux-Filesystem-and-System-Administration/practice-questions.md)

### `03-Linux-Text-and-Data-Processing/`

- [Labs/README.md](../03-Linux-Text-and-Data-Processing/Labs/README.md)
- [Projects/README.md](../03-Linux-Text-and-Data-Processing/Projects/README.md)
- [Projects/project-acceptance-criteria.md](../03-Linux-Text-and-Data-Processing/Projects/project-acceptance-criteria.md)
- [README.md](../03-Linux-Text-and-Data-Processing/README.md)
- [command-cheat-sheet.md](../03-Linux-Text-and-Data-Processing/command-cheat-sheet.md)
- [command-recall-and-troubleshooting-drills.md](../03-Linux-Text-and-Data-Processing/command-recall-and-troubleshooting-drills.md)
- [learning-notes.md](../03-Linux-Text-and-Data-Processing/learning-notes.md)
- [mastery-assessment.md](../03-Linux-Text-and-Data-Processing/mastery-assessment.md)
- [practice-questions.md](../03-Linux-Text-and-Data-Processing/practice-questions.md)

### `04-Linux-Networking-and-Remote-Server-Management/`

- [Labs/README.md](../04-Linux-Networking-and-Remote-Server-Management/Labs/README.md)
- [Projects/README.md](../04-Linux-Networking-and-Remote-Server-Management/Projects/README.md)
- [Projects/project-acceptance-criteria.md](../04-Linux-Networking-and-Remote-Server-Management/Projects/project-acceptance-criteria.md)
- [README.md](../04-Linux-Networking-and-Remote-Server-Management/README.md)
- [command-cheat-sheet.md](../04-Linux-Networking-and-Remote-Server-Management/command-cheat-sheet.md)
- [command-recall-and-troubleshooting-drills.md](../04-Linux-Networking-and-Remote-Server-Management/command-recall-and-troubleshooting-drills.md)
- [learning-notes.md](../04-Linux-Networking-and-Remote-Server-Management/learning-notes.md)
- [mastery-assessment.md](../04-Linux-Networking-and-Remote-Server-Management/mastery-assessment.md)
- [practice-questions.md](../04-Linux-Networking-and-Remote-Server-Management/practice-questions.md)

### `05-Linux-Performance-Monitoring-and-Troubleshooting/`

- [Labs/README.md](../05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/README.md)
- [Projects/README.md](../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/README.md)
- [Projects/project-acceptance-criteria.md](../05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/project-acceptance-criteria.md)
- [README.md](../05-Linux-Performance-Monitoring-and-Troubleshooting/README.md)
- [command-cheat-sheet.md](../05-Linux-Performance-Monitoring-and-Troubleshooting/command-cheat-sheet.md)
- [command-recall-and-troubleshooting-drills.md](../05-Linux-Performance-Monitoring-and-Troubleshooting/command-recall-and-troubleshooting-drills.md)
- [learning-notes.md](../05-Linux-Performance-Monitoring-and-Troubleshooting/learning-notes.md)
- [mastery-assessment.md](../05-Linux-Performance-Monitoring-and-Troubleshooting/mastery-assessment.md)
- [practice-questions.md](../05-Linux-Performance-Monitoring-and-Troubleshooting/practice-questions.md)

### Next discipline reference

Use File 09 Appendix C for exact next-discipline paths, shared templates and future project references. Do not treat a listed future project as a current assignment.

**Module exit:** Complete the approved independent work, review actual evidence and use File 09 to record the decision. If any required competency is blocked, retain the gap and reassess rather than declare readiness.
