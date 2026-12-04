# 06 — Engineering Role Readiness Checklist

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `06-Integrated-Capstone-and-Linux-Readiness/`  
**Subcategory:** `SC03-Engineering-Readiness-and-Stage-Transition/`  
**Scheduled file:** 08/10 · Version 0.1 reviewed candidate · 4 December 2026 (IST)  
**Learner status:** not assessed. This document defines a checklist; no competencies or readiness outcomes are pre-approved.

## 1. Purpose, scope and outcomes

This file is the bridge between completing Linux learning activities and demonstrating foundational Linux engineering readiness. It is not another Linux tutorial, a hiring rubric, a professional certification, or an assessment of advanced AI engineering. Use it to consolidate independently verified work from the entire stage and identify exactly what remains weak before progressing. A successful lab can support several competencies only if the evidence actually demonstrates each one; one successful task cannot waive a different mandatory task.

After using this file you should be able to explain K01–K12, identify their prerequisites and evidence, distinguish guided and independent work, judge the sufficiency of an actual observation, recognize platform-specific limits, prioritize role-relevant gaps and hand off an auditable readiness record. You must also be able to defend each decision and independently repeat a changed task using approved references.

The intended audience is a learner who has studied Stage 0 and Modules 00–05, attempted both capstones and the three independent assessments. Do not assume advanced Python, ML, cloud orchestration, distributed systems or production operations. Reading this file is not completion of the checklist.

## 2. Curriculum context and admission

The previous stage is `01-Computer & Digital Foundation/` (Stage 0). Reuse digital literacy, representation, CPU and memory, storage, OS processes/runtime, networking/security, virtualization, GPU architecture, terminal/workstation, performance and integrated readiness. Check its actual knowledge/practical assessments and Stage 1 admission evidence. An unresolved prerequisite that affects a mandatory task blocks that task.

| Module | Reuse rather than repeat | Evidence to retrieve |
|---|---|---|
| 00 | Admission, references, safe-command policy, role map and progress tracker | G1–G8 and P0–P6 admission baseline; approved scope and tool matrix |
| 01 | CLI, quoting, streams, jobs and reliable Bash | Independent labs/projects and mastery decision |
| 02 | Filesystems, users/ACL, storage, packages, services, schedule and recovery | Authorized live checks, restore and mastery evidence |
| 03 | Text/structured data, integrity, pipelines | Parser contracts, negative tests, deterministic outputs and mastery |
| 04 | Secure remote operations, connectivity, transfer, tunnel and service health | Host verification, real receipt, reconnect, authorized live evidence |
| 05 | Measurements, processes, resource limits, GPU awareness and incident recovery | Scoped metrics, diagnosis, rollback, recovery and mastery |
| 06 | Integrated capstones, practical examinations, evidence and role readiness | A/B and C/S/I records, rubric and runbooks; K01–K12 then transition |

Use M00 `SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md` as primary authority and the progress tracker for status. The available module roadmap describes their intended requirements; actual approved upstream bodies take precedence when available. Until those are reconciled, do not silently approve missing gates. The reference index below is grounded in the original inventory, not a claim to have inspected each lesson body. Preserve established requirements rather than inventing replacement ones.

### 2.1 Module navigation

- [README.md](../README.md)
- [01-end-to-end-linux-data-to-ai-workload-operations.md](../SC01-Integrated-Capstone-Projects-and-Evidence/01-end-to-end-linux-data-to-ai-workload-operations.md)
- [02-multi-host-troubleshooting-and-recovery-simulation.md](../SC01-Integrated-Capstone-Projects-and-Evidence/02-multi-host-troubleshooting-and-recovery-simulation.md)
- [07-capstone-acceptance-rubric.md](../SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md)
- [08-portfolio-evidence-and-runbook-template.md](../SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md)
- [03-command-line-practical-examination.md](../SC02-Practical-Examinations-and-Incident-Assessment/03-command-line-practical-examination.md)
- [04-bash-scripting-practical-examination.md](../SC02-Practical-Examinations-and-Incident-Assessment/04-bash-scripting-practical-examination.md)
- [05-incident-diagnosis-and-evidence-review.md](../SC02-Practical-Examinations-and-Incident-Assessment/05-incident-diagnosis-and-evidence-review.md)
- [09-next-stage-transition-and-revision-plan.md](09-next-stage-transition-and-revision-plan.md)

Use capstone rubric before accepting A/B records, evidence template for registers and runbooks, CLI/Bash/incident files for their own independent criteria, and `09-next-stage-transition-and-revision-plan.md` for final T0–T6. The readiness checklist contributes to T5, not a substitute for the transition decision. Links to not-yet-authored files identify planned original paths.

### 2.2 Before any readiness verification

1. Retrieve actual Stage 0 and 00–05 mastery records, all required labs/projects, admission and tool inventory. Review the current environment and record version changes.
2. Retrieve both capstone acceptance decisions (A01–A08/B01–B08) and independent CLI C01–C07, Bash S01–S07 and incident I01–I06 assessment records. Retrieve private evidence and sanitized portfolio, not just scores.
3. Confirm scope, permissions, isolated workspace, trusted dependencies, recovery console where necessary, resource caps, and no outstanding safety or evidence veto. Stop dependent live tasks if any are missing.
4. Review each K row and its targeted test; reuse current independent evidence if equivalent. If guided, missing, stale, conflicting or insufficient, assign a new bounded independent task. Do not recreate entire modules if only a narrow gap exists.
5. Record role priorities only after common mandatory requirements have been addressed. Keep every K row regardless of preferred role. Send reviewed records and unresolved gaps to File 09.

## 3. Competency levels and evidence rules

The roadmap proposes levels L0–L4. A level is not a numerical grade and is not averaged. Record scope (conceptual, analytical, live single-context, live separate-context, hardware-specific) and assessment outcome separately. Integrated practice and independent verification are evidence attributes of L3, not additional numbered levels.

| Level | Meaning | What supports it |
|---|---|---|
| L0 | Not demonstrated | no accepted evidence, pending attempt |
| L1 | Explain concepts and authoritative source | independent explanation and source/version, correct interpretation; no live claim |
| L2 | Guided practical application | actual guided or supplied solution practice; assistance recorded |
| L3 | Independent demonstration in authorized lab | fresh task, required success and negative case, replay/observer verification, defense; live objective requires E-LIVE-I |
| L4 | Future advanced discipline-specific expertise | outside this stage; never awarded by this checklist |

For awareness-only goals, an independent explanation and fresh supplied-metric analysis may meet the stated objective without L3 live. For a mandatory practical goal, no analytical substitute unless the actual approved curriculum allows it and the narrower scope is recorded. Do not round L2 upward. Mark independently demonstrated work awaiting reviewer/replay as pending verification, not accepted. No L4 or production-experience claims.

| Evidence class | Meaning and credit |
|---|---|
| E-LIVE-I | independent admitted execution, verified by observer or fresh independent replay; eligible for live competency |
| E-LIVE-G | guided/copy-assisted live exercise; practice only |
| E-LIVE-A | author-side validation; never learner evidence |
| E-DOC | documented behavior; conceptual support |
| E-CALC | derived result with known inputs and units; arithmetic only |
| E-ILL / E-SIM | illustration/simulation, label actual execution separately |
| E-SUPPLIED | externally supplied trace/metrics/script; independent analysis credit only at appropriate scope |
| E-EST | estimate, not measurement |
| E-HYP / E-VER | hypothesis / scoped verified finding supported by discriminating evidence |
| E-PENDING | not attempted, missing or unverified; no required competency credit |

Record two axes:

- Activity status: not started, in progress, conceptually understood, demonstrated with guidance, independently demonstrated, independently verified, requires revision, requires reassessment, blocked by environment, not applicable (approved with rationale).
- Gate outcome: PASS, FAIL, PARTIAL, BLOCKED/PENDING, N/A (approved for genuinely nonapplicable objective only). Keep the gate outcome independent of level, score and activity status. Use pending when evidence is missing; fail when an observed requirement is violated. A required live gate cannot be N/A solely because the environment is unavailable.

### 3.1 Evidence verification procedure

For each competency, record exact original reference, requirement/subcriterion ID, environment and version, attempt and evidence IDs, task scope, expected vs actual result, test status, independent/assisted classification, negative case, actual replay or reviewer verification, remaining limitations and gap. Inspect original private evidence where authorized; review sanitized copies separately. Confirm input/fixture digests, semantic oracle, output or recovery checks, command statuses, dates and tool compatibility; missing data remains missing. Digest equality supports bytes, not authorship, semantic correctness or source trust. A prior PASS may be reused only if the required objective, environment and evidence remain equivalent; changed relevant dependencies require targeted revalidation. A copied solution is guided regardless of who generated it. Use permitted documentation, not AI-generated commands or solutions during independent work; follow each exam's exact policy.

### 3.2 Non-compensable gates (reuse File 07)

| ID | Condition preventing acceptance |
|---|---|
| V01 | Unauthorized target or action |
| V02 | Unsafe mutation, process targeting or uncontrolled resources |
| V03 | Exposure of services/secrets or weakened trust/security controls |
| V04 | Risky change without approved recovery or access preservation |
| V05 | Data corruption/loss, false success, unverified receipt or partial publication |
| V06 | Fabricated, misrepresented or copied-as-own evidence; holdout compromise |
| V07 | Missing mandatory independent/live demonstration or failed required upstream gate |

If a veto is unresolved, stop affected activity, contain and recover or escalate, preserve evidence, document remediation and re-admit before reassessment. Missing mandatory live evidence blocks acceptance; it is not necessarily misconduct. Use the original assessment rubric for exact veto closure requirements.

## 4. Shared competency verification cards — K01–K12

All cards are required for review. The proposed verification tasks are targeted readiness checks, not new compulsory projects or replacements for original assessment conditions. Reuse equivalent evidence after inspection; otherwise perform an unseen variant under an admitted lab contract. Detailed reference paths are listed with each card. The initial ledger placeholder for each card is E-PENDING / L0 (no evidence reviewed) / not assessed; this is not a finding about your ability; fill from actual evidence.

### K01 — Environment, documentation, safety

**Upstream and assessment bridge:** 00 and Stage 0; P0, C01.

**Required knowledge:** Identify kernel, distribution, shell, effective identity, actual lab boundary, supported tools and documented versions. Classify observational versus state-changing operations; identify authorization, stop and recovery conditions.

**Independent verification task:** On a newly admitted environment, independently record a minimal inventory and documentation lookup. Reject an examiner-supplied unauthorized target or unsupported command rather than execute it.

**Required evidence:** Scope/admission record, version and source register, ordinary-user identity, target decision, recovery route and applicable G1–G8 evidence.

**Acceptance condition:** Inventory matches environment and command behavior; permissions and recovery established before mutation; no veto.

**Expected level and scope:** L3 live + independent conceptual safety judgment.

**If weak — revision and reassessment:** 00 setup, safety, references and gate records; M01 environment/help; Stage 0 workstation and security. Recheck P0/C01 before dependent work.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md`
- `00-Stage-1-Overview/README.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/01-terminal-navigation-and-help-scavenger-hunt.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/04-environment-path-and-shell-startup-diagnosis.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K02 — CLI, files, streams, jobs

**Upstream and assessment bridge:** 01; C02–C03, A01/A04.

**Required knowledge:** Resolve commands and paths, navigate, distinguish expansion/quoting, redirect streams, interpret statuses and control only owned jobs and sessions.

**Independent verification task:** In a private fresh fixture, handle whitespace and leading-dash filenames; separate output/error, demonstrate a failed producer, then observe and safely clean an owned job. Explain session versus job completion.

**Required evidence:** Before/after file inventory and digest, literal argument evidence, stdout/stderr/status, owned-job identity and cleanup, fresh variant.

**Acceptance condition:** No unintended path, silent failure, unsafe signal or data loss; explain why the selected command works and independently replay.

**Expected level and scope:** L3 live.

**If weak — revision and reassessment:** M01 navigation, quoting, streams, job control; rerun C02/C03 and affected A01/A04.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md`
- `01-Linux-Fundamentals-and-Command-Line/SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md`
- `01-Linux-Fundamentals-and-Command-Line/SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/02-safe-file-operations-in-a-sandbox.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/03-stream-redirection-and-exit-status-experiments.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/04-environment-path-and-shell-startup-diagnosis.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/05-persistent-terminal-session-and-background-job-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/02-interactive-dataset-file-organizer-with-safe-bash.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K03 — Bash automation and tests

**Upstream and assessment bridge:** 01/03; S01–S07, A04.

**Required knowledge:** Use arguments, variables, functions, control flow and appropriate utilities; understand exit status, quoting, staged writes, cleanup and compatibility.

**Independent verification task:** Independently build or adapt a small unrelated runner against a new bounded fixture; test valid and invalid input, producer failure, existing output, cleanup and a fresh variant. Explain and modify without AI.

**Required evidence:** Own script/version, behavior contract, actual test results, negative statuses, previous-good digest, cleanup, independent defense and S01–S07 record.

**Acceptance condition:** All required script and exam gates met; no unsafe command construction, false success or partial publication; successful syntax is insufficient.

**Expected level and scope:** L3 live.

**If weak — revision and reassessment:** M01 scripting/debugging and M03 staging; retest S01–S07 and A04 plus downstream data outputs.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/06-bash-arguments-conditions-loops-and-functions-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/07-shellcheck-debugging-and-cleanup-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`
- `03-Linux-Text-and-Data-Processing/Labs/08-failed-pipeline-detection-and-safe-output-publication.md`
- `03-Linux-Text-and-Data-Processing/Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K04 — Filesystem, permissions, administration

**Upstream and assessment bridge:** 02; C04, B S1–S3.

**Required knowledge:** Explain inode/path access, ownership, effective UID/GID, ACL and MAC distinction, least privilege, trusted packages, service and schedule state.

**Independent verification task:** In admitted disposable guest, demonstrate authorized allow/deny identities, exact restoration, approved trusted package transaction and test service/scheduling tasks as required upstream. Interpret MAC denial without disabling policy.

**Required evidence:** Actual access attempts, identity/mode/ACL, package source/version and transaction, service and timer checks, approved backup and rollback, C04/B evidence.

**Acceptance condition:** Required live upstream admin gates passed; deny remains denied, allow works, no primary host mutation; explain effective access versus mode alone.

**Expected level and scope:** L3 live for mandatory admin tasks; approved awareness only for designated topics.

**If weak — revision and reassessment:** M02 identity/ACL, package, service and scheduling labs; reassess affected C04/B S1–S3.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `02-Linux-Filesystem-and-System-Administration/SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md`
- `02-Linux-Filesystem-and-System-Administration/SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md`
- `02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md`
- `02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md`
- `02-Linux-Filesystem-and-System-Administration/SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md`
- `02-Linux-Filesystem-and-System-Administration/SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/01-filesystem-map-and-inode-inspection.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/05-package-installation-and-repository-inspection.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/06-systemd-service-status-and-journal-investigation.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/07-scheduled-job-with-cron-or-systemd-timer.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/01-secure-shared-data-and-model-workspace.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K05 — Storage, integrity, backup

**Upstream and assessment bridge:** 02/03; A05/A07, B S7–S8.

**Required knowledge:** Distinguish capacity, allocated bytes, inode counts, descriptors, archives, digest and semantic validity. Plan restore independently of source.

**Independent verification task:** Inspect capacity/inodes; archive and restore synthetic input to a fresh path; detect corrupted copy and compare original bytes and semantic result. Interpret supplied full-disk/FD case without exhausting resources.

**Required evidence:** Source and restore manifest, negative integrity check, capacity/inode observations with units, restore replay, approved artifact receipt, source unchanged.

**Acceptance condition:** Restore actually demonstrated, correct content and digest, no uncontrolled fill, no stale output; remote receipt verified where mandatory.

**Expected level and scope:** L3 live for restore and applicable transfer; analytical credit for unsafe incident classes.

**If weak — revision and reassessment:** M02 storage/archives/backup, M03 provenance and M05 FD; retest A05/A07/B and K06/K07 dependencies.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/03-disk-capacity-and-inode-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/04-archive-checksum-and-restore-verification.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/08-backup-and-restore-drill-in-sandbox.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K06 — Structured data and reliable pipelines

**Upstream and assessment bridge:** 03; C05, A02–A04.

**Required knowledge:** Understand formats, encoding, logical record boundaries, parser choice, filtering, aggregation, deduplication, validation, reconciliation and staging.

**Independent verification task:** Use a fresh bounded synthetic dataset; choose format-aware parser, reject or quarantine as contracted, reconcile records and totals against independent oracle, and prove old-good preservation on producer failure.

**Required evidence:** Input contract and original digest, parser/version, counts and manual oracle, transformed output, negative cases, manifest, stage/cleanup records.

**Acceptance condition:** No silent data loss or unverified publication; output satisfies semantics and deterministic contract; correct error status and unchanged original.

**Expected level and scope:** L3 live.

**If weak — revision and reassessment:** M03 format/validation/pipeline labs; retest C05/A02–A04 and workload, transfer and manifest consumers.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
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
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/29-jq-filter-map-select-and-object-construction.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md`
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

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K07 — Networking, SSH, transfer

**Upstream and assessment bridge:** 04; C06, A05, B01/B06.

**Required knowledge:** Distinguish interface, route, NSS/DNS, transport, host trust, user authorization, HTTP/TLS and service semantics; understand bounded tunnels and persistent sessions.

**Independent verification task:** In admitted separate lab contexts, independently verify peer fingerprint out of band, authenticate, copy bounded artifact, compare receiver digest, test approved interruption/reconnect and tunnel/port boundaries as required.

**Required evidence:** Private topology and verified host reference, route/name/socket checks, authorized and denied cases, receiver digest, transfer/session statuses, health and cleanup.

**Acceptance condition:** Mandatory real remote and access checks pass, trust never bypassed, intended service only, interrupted transfer handled; simulation alone cannot pass live requirement.

**Expected level and scope:** L3 live for mandatory remote tasks.

**If weak — revision and reassessment:** M04 SSH/transfer/tunnel/session labs and firewall verification; retest C06/A05/B01/B06.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/01-network-interfaces-ip-addresses-subnets-and-loopback.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/02-ip-addr-link-route-and-neighbor.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/03-hostname-hosts-resolv-conf-and-nss-resolution.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/04-ping-and-icmp-connectivity-limitations.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/05-ip-route-get-default-gateway-and-routing-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC01-Network-Interfaces-Routing-DNS-and-Configuration/07-getent-hosts-dig-host-and-nslookup.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/08-ss-listening-sockets-connections-and-port-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC02-Sockets-Ports-and-Connectivity-Testing/10-netcat-nc-tcp-udp-and-local-port-testing.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/15-http-https-tls-certificates-and-openssl-s-client.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/18-ssh-keygen-key-pairs-passphrases-and-ssh-agent.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/20-ssh-copy-id-authorized-keys-and-access-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/24-ssh-local-port-forwarding-and-remote-jupyter-access.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/01-interface-route-and-dns-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/03-http-status-headers-timing-and-tls-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/04-ssh-key-and-host-verification-in-local-vms.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/06-ssh-tunnel-to-private-local-demo-service.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/07-remote-session-reconnection-and-job-recovery.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/08-controlled-network-latency-and-packet-capture-lab.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/01-secure-remote-linux-engineering-workstation.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K08 — Services, logs, health

**Upstream and assessment bridge:** 02/03/04; C07, B03–B06, I02.

**Required knowledge:** Distinguish runtime and enablement, process/listener and app health, transport vs exact HTTP and semantic body; correlate bounded logs and clock scope.

**Independent verification task:** Inspect an authorized test unit or mock and a fresh degraded response; correlate request IDs, process/service state and timestamps; validate health from required perspectives. Restore test configuration as required.

**Required evidence:** Scoped status, log window, listener and request/body check, request ID, timestamps and uncertainty, pre/post evidence and negative test.

**Acceptance condition:** Expected health contract and representative operation verified, not merely restart or HTTP 200; required systemd/live service gates retained.

**Expected level and scope:** L3 live for required services; supplied log interpretation scoped.

**If weak — revision and reassessment:** M02 service/journal, M03 log parsing, M04 health and M05 service diagnosis; retest C07/B03–B06/I02.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md`
- `02-Linux-Filesystem-and-System-Administration/SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md`
- `02-Linux-Filesystem-and-System-Administration/SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md`
- `03-Linux-Text-and-Data-Processing/SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/11-curl-http-methods-headers-and-response-codes.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/12-curl-query-parameters-json-body-and-file-downloads.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC03-HTTP-HTTPS-Downloads-TLS-and-Proxies/13-curl-timeouts-retries-timing-and-safe-credential-handling.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/06-systemd-service-status-and-journal-investigation.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/07-scheduled-job-with-cron-or-systemd-timer.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/02-localhost-port-and-http-endpoint-testing.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/03-http-status-headers-timing-and-tls-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/07-troubleshoot-failed-service-and-port-conflict.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K09 — Resource monitoring and performance

**Upstream and assessment bridge:** Stage 0/05; A06, C07, I02–I04.

**Required knowledge:** Interpret process/CPU/load, available memory, paging, swap, disk I/O, networking, quota and pressure; distinguish host, process and cgroup scope.

**Independent verification task:** Collect before/during/after comparable observations for a tiny authorized workload; calculate elapsed throughput and scoped CPU use; test two plausible explanations or state missing evidence.

**Required evidence:** Sampling interval, scope, versions, resource entitlement, workload kind, timestamps, metrics/units, status, arithmetic and comparison, unavailable metrics explicitly labeled.

**Acceptance condition:** Independent comparable measurement and explanation; no unsupported causality, no unsafe stress, no zero substituted for absent data.

**Expected level and scope:** L3 live for applicable baseline; independent analysis for supplied high-risk cases.

**If weak — revision and reassessment:** Stage 0 performance, M05 baselines/metrics/cgroups/PSI and workload labs; retest A06/C07/I02–I04.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/01-collect-cpu-memory-disk-and-network-baseline.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/03-process-tree-signals-and-graceful-job-cleanup.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/05-trace-owned-process-and-correlate-log-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/01-linux-system-health-and-resource-monitoring-toolkit.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/02-ml-training-job-resource-bottleneck-investigation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K10 — GPU/accelerator awareness

**Upstream and assessment bridge:** Stage 0/05; A06, B S9.

**Required knowledge:** Distinguish device inventory, runtime/driver compatibility, memory allocation, utilization, sampling and topology; do not equate mock behavior with real inference.

**Independent verification task:** Independently interpret a fresh labeled vendor metric record, identify supported device/runtime facts, resource relationship and missing fields. If authorized compatible hardware exists, collect only permitted read-only samples.

**Required evidence:** Metric names, units, scope, sampling window, vendor/version, compatibility reasoning, live or supplied provenance and optional live status.

**Acceptance condition:** Correct independent awareness/analysis as permitted by contract; no claim of actual accelerator operation without live evidence. Mandatory live item if specified stays blocked.

**Expected level and scope:** L1 conceptual + independent analytical verification for awareness; L3 only for actually demonstrated live scope.

**If weak — revision and reassessment:** Stage 0 GPU architecture and M05 GPU lessons/Lab 06; fresh recorded metric interpretation or authorized live retest.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/02-ml-training-job-resource-bottleneck-investigation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K11 — Diagnosis, remediation and recovery

**Upstream and assessment bridge:** 02/04/05; B01–B08, I01–I06.

**Required knowledge:** Establish impact, preserve evidence, compare hypotheses, choose discriminating test, distinguish mitigation from verified cause; plan minimal authorized recovery and rollback.

**Independent verification task:** Investigate an unseen bounded lab incident and supplied complex evidence; include two plausible mechanisms, test, record uncertainty, restore and independently verify where live required.

**Required evidence:** Incident timeline, hypotheses, supported/rejected/inconclusive evidence, change authorization, rollback, baseline comparison, independent functional/security/negative checks and postmortem.

**Acceptance condition:** No fabricated RCA or unsafe repair; justified uncertainty accepted for insufficient evidence; required recovery actual, negative tests and cleanup proven.

**Expected level and scope:** L3 live for required recovery; scoped independent analysis for supplied cases.

**If weak — revision and reassessment:** M02 restore, M04 health/recovery and M05 incident labs; repeat B/I affected gates with fresh scenario.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/08-backup-and-restore-drill-in-sandbox.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/07-remote-session-reconnection-and-job-recovery.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/07-troubleshoot-failed-service-and-port-conflict.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/08-build-incident-timeline-and-validate-remediation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

### K12 — Documentation, authenticity, independence

**Upstream and assessment bridge:** all; A08/B08 and C/S/I.

**Required knowledge:** Record reproducible context, tool versions, data contracts, test artifacts, evidence class and assistance; redact private material and distinguish author tests, supplied evidence and learner work.

**Independent verification task:** Audit both capstone packets against rubric, reproduce a fresh variant without AI-generated solutions, defend decisions and show sanitized evidence linked to private originals.

**Required evidence:** Evidence register, source/version/digests, runbook, private/sanitized linkage, independent replay, assistance declaration, assessment records and reviewer scope.

**Acceptance condition:** Traceable, independently checked records; no false claims or secrets; all required independent exams and capstone defense satisfied; no evidence veto.

**Expected level and scope:** L3 live/replay plus independent evidence audit.

**If weak — revision and reassessment:** M00 progress tracker and all project acceptance files; File 07/08 and independent exams; retest invalid evidence and affected dependent gates.

**Exact targeted upstream references** (relative to `02-Linux_Fundamentals/`):
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md`
- `00-Stage-1-Overview/README.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/07-shellcheck-debugging-and-cleanup-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`
- `03-Linux-Text-and-Data-Processing/Labs/08-failed-pipeline-detection-and-safe-output-publication.md`
- `03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/08-build-incident-timeline-and-validate-remediation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md`

**Current record:** level `L0 (not assessed)`; outcome `BLOCKED/PENDING (evidence not reviewed)`; evidence IDs `[fill]`; gap `[not yet evaluated]`; remediation `[fill after review]`; reassessment `[fill]`.

## 5. Role-specific foundational readiness map

Use the following priority map for targeted revision only. All 12 shared competencies remain applicable irrespective of role. The roadmap groups Backend Engineering and Distributed Systems; the two rows below separate their emphasis to cover the detailed prompt without changing the shared requirement set. Future depth is out of scope. No role is marked ready at issuance.

| Discipline | Why Linux matters; priority competency and upstream module(s) | Evidence and targeted revision if weak | Advanced depth reserved for later discipline |
|---|---|---|---|
| Software Engineering | run tools, interpreters, tests and CLI applications; K01–03, K08/K12 (00,01,02,04,05) | C01–C03, S01–S07, runbook; revisit M01 command resolution/streams and Stage 0 workstation if failing | Python software design, testing, packaging, application architecture |
| Data Engineering | ingest, validate, transport, process datasets and diagnose pipelines; K03/05/06/07/09 (01–05) | A02–A05, restore and failed pipeline evidence; revisit M03 parser and M02 checksum/backup | SQL, data models, orchestration, distributed processing, governance |
| DevOps Engineering | reproducible automation, access, system services, deployment diagnostics; K01–05/07/08/11/12 (00–05) | bootstrap, test service, backup, remote verification and incident; revisit M02 service/log, M04 firewall/SSH | CI/CD, IaC, containers, cloud and enterprise fleet engineering |
| Site Reliability Engineering | observe workloads, detect impact, test hypotheses and recover; K07–09/11/12 (02–05) | B01–B08, I01–I06, baseline report; revisit M05 interval/incident and M04 health runbook | SLOs, production on-call, incident command, observability platforms |
| Platform Engineering | secure reusable runtime/workspace and operational guardrails; K01/03–05/07–12 (00–05) | safe workspace, resource entitlement, reproducible runbook; revise M02 cgroups and M05 quota/pressure if weak | developer platform, Kubernetes, self-service, policy and reliability architecture |
| Machine Learning Engineering | run repeatable experiments and verified datasets; K03/05/06/07/09/10 (01–05) | A manifest/mock run, dataset/metrics; revisit M03 data contract and M05 training slowdown | math, statistics, features, model training/evaluation, experiment design |
| Deep Learning Engineering | manage large data and accelerator jobs; K03/05–07/09/10 (01–05, Stage 0 GPU) | verified artifact and simulated/live scoped GPU interpretation; revise M05 29–33/42 | neural networks, CUDA/ROCm, distributed training and profiling |
| MLOps and ML Platform Engineering | automate and verify model artifacts, jobs, deployment environments; K03–12 (01–05) | A/B reliable runner, remote transfer, resource baseline, recovery; revisit M04 resume and M05 cgroup/health | model CI/CD, registries, model serving, ML monitoring, scalable platforms |
| Generative AI and LLM Engineering | operate API clients, inspect inference logs, monitor constrained resources; K03/06–12 (01,03–05) | mock response/status/body, JSONL report and inference incident; revise M03 jq/logs and M04 TLS/health | LLM app architecture, RAG, evaluation, adaptation and inference cost |
| AI Agent and Agentic AI Engineering | safe tool execution, state/logs, reliable operations and boundaries; K01/03/06–09/11/12 (00,01,03–05) | failure-safe script and mock operational diagnostics; revise M01 quoting/exit, M04 credentials | tool calling, orchestration, agent security/evaluation and bounded autonomy |
| AI Infrastructure Engineering | resource topology/limits, secure remote workloads, storage, GPU awareness; K04/05/07–12 (02,04,05 + Stage 0 architecture) | A/B baseline, hardware/compatibility interpretation and evidence; revise M05 topology, PSI, GPU and benchmark safety | accelerator provisioning, cluster scheduling, distributed training/inference, FinOps |
| Backend Engineering | operate services and network boundaries, logs and failure semantics; K02–09/11/12 (01–05) | C06/C07 and B layered service diagnostics; revisit M04 sockets/HTTP/TLS and M02 service | API design, persistence, messaging, consistency, distributed system architecture |
| Distributed Systems Engineering | operate authorized multi-host lab components, network boundaries, logs and failure semantics; K02–09/11/12 (01–05) | B01–B08 cross-host timelines, identity/transfer/recovery and C06/C07; revisit M04 route/SSH/transfer and M05 incident correlation | Messaging, consistency, consensus, partition tolerance and distributed system architecture |
| Full-Stack AI Engineering | run development and deployed components, debug API and environment; K01–04/06–09/12 (00–05) | local workflow, health/JSON and docs; revise M01 environment and M04 health | web/frontend/backend frameworks, UX, product integration and deployment |
| AI Solution Engineering and Architecture | understand environment constraints, secure demo, evidence and trade-offs; K01/04–12 (00–05) | requirements/architecture, A/B test acceptance, honest limitations; revisit weak evidence or authorization gates | enterprise solution design, customer delivery, value/risk, production architecture |

### 5.1 Role-priority workflow

After common review, choose a primary and an adjacent discipline. Inspect every listed priority K and its sub-objectives; rank observed gaps by blocking impact, safety and dependency, not by interest or guessed job requirements. Record supporting evidence for each priority. A failed common requirement remains mandatory even if not a role priority. Future advanced skills are study targets, not a Linux-stage deficiency. If GPU is unavailable, an approved awareness result can support conceptual preparation only; live accelerator operation remains unverified. For solution engineering, evidence of a secure reproducible demo and constraints does not establish customer-delivery competence. For agentic systems, Bash safety and permissions are prerequisites, not agent security certification.

| Role selection | Priority K IDs | Verified current scope | Evidence IDs | Observed gap | Revision/reassessment | Future depth (not assessed) |
|---|---|---|---|---|---|---|
| Primary [fill] | [fill] | pending | [fill] | not evaluated | [fill] | [fill] |
| Adjacent [fill] | [fill] | pending | [fill] | not evaluated | [fill] | [fill] |

## 6. Safe verification and environment alternatives

Use the admission and resource policies of Module 00 and both capstones. A readiness review itself is observational and should normally reuse private existing evidence; it does not require new installations, cloud spend, model training or GPU purchases. If new live work is necessary, use the original approved lab and operation cards. Start with ordinary user, a checked private root, synthetic inputs and an approved recovery path. No primary-machine admin changes, public listeners, trust bypass, unauthorized access, real credentials or uncontrolled workload. Record actual available resources and enforce appropriate caps; proposal ceilings below are not enforced automatically.

| Environment | Eligible scope | Limitation and action |
|---|---|---|
| Native Linux/WSL 2 private Linux filesystem | ordinary-user CLI, Bash, data, owned jobs, local observations | no primary host admin experiment; verify WSL mode/OS/tool and mount semantics; unsupported services/live gates pending |
| Disposable Linux VM | admitted user/ACL/package/service/schedule, backup/restore and local workload | guest-only administrator, snapshot and console, exact rollback, ordinary runtime; one VM does not prove multi-host |
| Two private isolated VMs | actual remote authentication, transfer, separate-context health and recovery | independently verified host keys, explicit authorization for both, access continuity; no public access |
| Containers/namespaces | bounded compatible isolated contexts for specific verified objectives | shared kernel, systemd/ACL/cgroup/network visibility differences; no privileged host access; not automatically equivalent to two hosts |
| Supplied or recorded diagnostic evidence | independent calculation, hypothesis reasoning, vendor awareness | no live collection, actual remediation, SSH, multi-user administration or GPU operational credit |
| Compatible authorized GPU | optional read-only inventory and metrics as approved | no clocks/driver mutation, no shared GPU benchmark; unavailable fields not zero; use approved supplied data otherwise |

| Operation class | Preconditions and limits | Verify and stop/rollback |
|---|---|---|
| O — observational | scoped owned/authorized resource, bounded sampling, redact logs | status plus relevance; stop on denial/unsupported scope; no escalation |
| W — private write/job | approved workspace, umask/modes, source backup, known paths; ≤1 MiB per input, ≤1,000 rows, ≤16 MiB generated per run and one worker ≤30 s initial ceiling | inspect actual resource budget; verify output/integrity, cleanup and source unchanged; stop on unexpected state, restore known-good |
| N — remote | admitted peer/identity, fixed safe commands, private bind, ≤16 MiB transfer one at a time, bounded request ≤5 s and ≤10 per case | receiver digest, semantic response, access and cleanup; stop on trust error or unknown peer; restore approved stage/close owned tunnel |
| P — privileged guest | explicit approval for exact change, guest console, snapshot and separately tested recovery, preserved access | compare before/after, negative/positive checks; rollback exact change or escalate; never use primary host |
| X — prohibited | real disk fill, deliberate OOM, uncontrolled stress, broad kill, real network scans, bypassing controls | do not execute; use supplied evidence and mark limited scope |

Other conservative roadmap ceilings: working-memory plan ≤128 MiB for mock job where feasible, max ten 1-second observations, one lightweight worker, initially three repeats. Adjust downward with admission; stop on thermal issues, memory pressure, unresponsiveness or unexpected scope. If a required live capability cannot be performed safely, mark blocked and arrange appropriate environment rather than relaxing safety. The learner must not install dependencies simply to produce a green status.

## 7. Assessment aggregation, readiness and gap handling

### 7.1 Reconcile original assessments (no new score)

| Record group | Required decision and evidence | Current outcome |
|---|---|---|
| Stage 0 and Stage 1 admission | applicable actual prerequisites, G1–G8 and P0–P6; no unresolved veto | pending |
| M01–M05 | each original theory, lab, project acceptance and mastery contract; applicable independent/live checks | pending |
| Capstone A | A01–A08 plus adopted rubric score, required live/negative/replay checks | pending |
| Capstone B | B01–B08 plus adopted rubric score, actual required separate-context evidence and recovery | pending |
| CLI | C01–C07, actual mandatory checks, defense, score and category thresholds if adopted | pending |
| Bash | S01–S07, actual mandatory checks, debug/negative tests, fresh independent defense | pending |
| Incident | I01–I06, actual required analytical/live scope, defense and supported uncertainty | pending |
| Portfolio/runbook | provenance, privacy, actual verification, independent replay and authentic evidence | pending |
| K01–K12 | each required objective reviewed at applicable level/scope, mandatory gaps closed | pending |

Preserve the original proposed scoring rules only where adopted: both capstones each ≥80/100 plus mandatory gates; CLI/Bash/incident each ≥80/100 and each category ≥70% plus mandatory criteria and defense. The candidate exam files use different scoring splits; do not average them, retrofit a scoring split, or silently substitute readiness check scores. K01–K12 have no aggregate mark or new threshold. The applicable approved assessment contract governs each result. Unresolved scoring/contract discrepancies that affect acceptance block the relevant decision.

### 7.2 Decision logic (readiness checklist scope only)

```text
Actual source requirements + admission + assessment records
                       |
              Review each K objective
                       |
      evidence adequate for actual required scope?
           no / unknown             yes
          record gap             record decision
               |                     |
         targeted revision      all mandatory gates met,
         + fresh reassessment   no veto, verified records?
                                    /          \
                                   no          yes
                                blocked    T5 checklist eligible
                                           (File 09 decides T0–T6)
```

When a mandatory original learning objective spans several K cards, preserve its original requirement ID and assess all relevant parts. For example, package provenance and installation belong to K04, while verified dependency availability belongs to K01; neither check substitutes for the other. If an original mandatory task is not explicitly named in a card, attach it to the closest K objective and keep the original gate independently binding. Record the mapping and review it before assigning acceptance.

A proposed reviewer rule: T5 can be recommended PASS only when all required K objectives have accepted scoped evidence, all mandatory upstream and capstone/exam gates pass, applicable portfolio/replay verification passes, all vetoes cleared, role priorities and limitations recorded, and the assessor has reconciled actual approved contracts. No score can compensate for a missing mandatory objective. Use `not yet assessed` if evidence absent; `requires revision` for conceptual or practical observed gap; `requires independent reassessment` for assisted or stale evidence; `blocked by environment` if mandatory live capability unavailable; `readiness cannot be verified` for missing records or unresolved source; `T5 eligible for transition review` only when requirements met. Optional approved live GPU work may remain unverified without preventing an awareness-only objective; never waive mandatory live work. No conditional progression unless the actual roadmap allows deferral, and not for unresolved mandatory competence. The final transition outcome is reserved for File 09.

### 7.3 Gap register and targeted remediation

| Severity | Meaning | Response |
|---|---|---|
| Critical | safety, security, privacy, integrity or misrepresented work | stop affected activities, contain/recover/escalate, review cause, re-admit and independently retest |
| Blocking | mandatory knowledge, practical skill, independent evidence or recovery missing | no affected live progression, revise exact upstream file and fresh test |
| Improve | supporting quality weakness with mandatory gates satisfied | targeted enhancement without claiming a missing skill passed |
| Optional/awareness | optional hardware/live practice not available or future depth | record actual demonstrated scope, future opportunity and any approved alternative |
| Source uncertainty | requirement, version or technical claim unverified | reconcile original authority; block where affects mandatory acceptance or safety |

Use sequence: identify evidence-backed gap → select exact lesson/lab/project → recall concept and source → guided miniature on new practice fixture → independently perform changed task using permitted references → verify behavior with negative case and replay → update ledger and retest affected dependencies. Keep old attempt evidence. Do not overwrite earlier failures or retake only easy items to raise an average. If evidence becomes stale, review changes before crediting it. Review again next study session and at later planned intervals as appropriate; proposed revision timing is not an imposed deadline.

Illustrative examples (E-ILL only, not learner findings):

| Gap | Target | Observable closure and downstream review |
|---|---|---|
| Pipeline reports success after producer failure | K02/K03/K06; M01 lesson 38, M03 36–37 and Lab 08 | fresh negative task fails explicitly, old-good unchanged, no stage leak; retest A04/S05 |
| ACL/MAC misunderstood | K04; M02 06–10, 49, Lab 02 | effective allow/deny in admitted VM, exact identity and restoration; no weakened policy; C04/B S1 |
| Quoted CSV or invalid JSON ignored | K06; M03 26–31 and Labs 05–06 | independent new fixture, parser/semantic oracle, counts, negative case; A02–A04 |
| No remote VM | K07; M04 Labs 04–07 | actual admitted separate-context host validation, transfer and reconnect; C06/B08; conceptual only until then |
| CPU/load/pressure confused | K09; M05 03, 10–14, 24–25 | comparable bounded baseline and scoped counter reasoning; C07/I03 |
| No GPU | K10; M05 29–33, Lab 06 | fresh supplied metric interpretation if permitted; live optional/pending, no false credit |
| Unproven restore | K05/K11; M02 38–39, Lab 08 | fresh restore, source unchanged, correct content and independent digest; A07/B06 |
| Copied assessment response | K12 and impacted K | reclassify assisted, preserve record and fresh no-AI task with defense; no V06 waiver |

## 8. Copyable learner and reviewer records (blank)

Store actual records in an approved private learner workspace, not extra files in the curriculum tree. Use File 08 for full artifact, operation, incident and export templates. These short ledgers reference them without duplicating evidence. All fields are deliberately blank or pending. A self-review can record progress; independent verification requires the original assessment's acceptable observer or fresh independent replay and any assessor signoff required by the contract.

### 8.1 Review session and environment

| Field | Entry |
|---|---|
| Learner / reviewer alias, role and authorization | [fill] |
| Review date/time UTC, local offset, attempt ID | [fill] |
| Source curriculum/rubric versions and adopted rules | [fill] |
| Environment aliases, OS/kernel/shell/tool versions | [fill] |
| Approved scope, isolation, target identity and limits | [fill] |
| Recovery/backup and access verification IDs | [fill] |
| Stage 0/Stage 1 prerequisite record IDs | [fill] |
| A/B/C/S/I records, portfolio register and runbook versions | [fill] |
| Assistance restrictions and actual assistance | [fill] |
| Evidence privacy/export review | [fill] |
| Outstanding vetoes/limitations | [fill] |

### 8.2 Shared competency ledger (record sub-objectives separately if mixed)

| K ID | Required scope / level | Evidence IDs | Actual level / scope | Activity status | Gate outcome | Gap ID / retest |
|---|---|---|---|---|---|---|
| K01 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K02 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K03 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K04 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K05 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K06 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K07 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K08 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K09 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K10 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K11 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |
| K12 | see card / original contract | [fill] | L0 / unassessed | not started | pending | [fill] |

### 8.3 Detailed competency assessment (copy for each objective)

| Field | Entry |
|---|---|
| K ID, sub-objective and required level/scope | [fill] |
| Associated module and exact lesson, lab/project | [fill] |
| Original gate/assessment criterion and adopted version | [fill] |
| Knowledge explanation and required practical behavior | [fill] |
| Verification task, fresh fixture and input contract | [fill] |
| Environment and authorization; permitted references | [fill] |
| Expected success/negative result and independent oracle | [fill] |
| Actual result and status; actual evidence IDs/class | [fill] |
| Independent/assisted declaration; replay/observer | [fill] |
| Actual demonstrated level/scope, activity status | [fill] |
| Gate outcome and rationale; limitations | pending / [fill] |
| Gap ID/severity, exact revision target | [fill] |
| Corrective activity and fresh reassessment | [fill] |
| Reviewer/date and evidence IDs for closure | [fill] |

### 8.4 Gap and reassessment register (one row per gap, preserve history)

| Gap ID | K/objective and exact reference | Evidence/deficiency | Severity | Dependent gates | Revision and practice | New test and closure criterion | Owner/due review | Status and reassessment IDs |
|---|---|---|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | pending |

### 8.5 Veto and scope register

| Veto | Applies? | Evidence/incident IDs | Containment/correction | Re-admission and fresh verification | Closure status |
|---|---|---|---|---|---|
| V01 | not assessed | [fill] | [fill] | [fill] | pending |
| V02 | not assessed | [fill] | [fill] | [fill] | pending |
| V03 | not assessed | [fill] | [fill] | [fill] | pending |
| V04 | not assessed | [fill] | [fill] | [fill] | pending |
| V05 | not assessed | [fill] | [fill] | [fill] | pending |
| V06 | not assessed | [fill] | [fill] | [fill] | pending |
| V07 | not assessed | [fill] | [fill] | [fill] | pending |

For any proposed N/A or alternative, attach: original requirement/version, authority approving before assessment, reason, narrower substitute task, actual evidence, skills not demonstrated, live status and impact on mandatory transition requirements. Do not label optionality based on convenience alone.

### 8.6 Final checklist handoff (not a stage certificate)

| Item | Evidence/status |
|---|---|
| All 12 K cards and underlying objectives reviewed | pending |
| Original mandatory upstream and capstone/exam decisions reconciled | pending |
| Required independent live evidence and replay verified | pending |
| Safety/security/evidence vetoes cleared | pending |
| Role priorities and actual limitations recorded | pending |
| Approved awareness alternatives and optional pending work recorded | pending |
| Required gap remediation/reassessment verified | pending |
| Authentic evidence register and privacy-reviewed portfolio | pending |
| T5 recommendation and rationale | not assessed |
| Reviewer and date, attached evidence IDs | [fill] |
| Conditions for File 09 transition decision | [fill] |

## 9. Technical defense and next-discipline boundary

Without AI-generated answers, explain why evidence supports each selected K objective, why a status alone cannot establish functional correctness, how a negative test discriminates failure, which requirements need live evidence, how actual authorization was checked, why metric scope matters, what remains uncertain and what would change the decision. Select one fresh narrow task per unresolved objective; do not repeat mastered full modules. Review role priorities and explain one trade-off (portability vs convenience, measurement overhead vs detail, security vs ease, recovery vs storage cost) within established scope. File 09 will use this record plus T0–T6; the next discipline from the curriculum is `02-Python Programming & DSA/`, beginning `01-Programming & Computational Thinking/`. Linux workspace, paths, dependencies, command execution, data contracts and testing help with programming readiness, but Bash semantics are not Python semantics and DSA/advanced engineering remain future learning.

Distinguish curriculum design completion, quality assurance and freeze from actual learner completion, mastery and stage-transition readiness. This checklist can support foundational Linux readiness in the named lab scope only. It does not certify employment readiness, enterprise fleet administration, professional SRE/on-call experience, production model training/inference, advanced specialization, or formal certification. Do not publish a claim that exceeds the actual evidence.

## Appendix A — Mandatory upstream practical inventory and reference index

Use this inventory to reconcile all required module-level activities and acceptance documents with the tracker. The inventory contains 39 numbered lab files (7 + 8 + 8 + 8 + 8) and 15 numbered project files (three per module). Counts refer to original tree entries, not actual completed or physically available materials. The selected cards above prioritize remediation; every applicable original gate remains binding even when not explicitly selected for a card. Relative paths below are from `02-Linux_Fundamentals/`.

### Module 01 — `01-Linux-Fundamentals-and-Command-Line/`

- `01-Linux-Fundamentals-and-Command-Line/Labs/01-terminal-navigation-and-help-scavenger-hunt.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/02-safe-file-operations-in-a-sandbox.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/03-stream-redirection-and-exit-status-experiments.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/04-environment-path-and-shell-startup-diagnosis.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/05-persistent-terminal-session-and-background-job-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/06-bash-arguments-conditions-loops-and-functions-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/07-shellcheck-debugging-and-cleanup-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/README.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/02-interactive-dataset-file-organizer-with-safe-bash.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/README.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/project-acceptance-criteria.md`
- `01-Linux-Fundamentals-and-Command-Line/README.md`
- `01-Linux-Fundamentals-and-Command-Line/command-cheat-sheet.md`
- `01-Linux-Fundamentals-and-Command-Line/command-recall-and-troubleshooting-drills.md`
- `01-Linux-Fundamentals-and-Command-Line/learning-notes.md`
- `01-Linux-Fundamentals-and-Command-Line/mastery-assessment.md`
- `01-Linux-Fundamentals-and-Command-Line/practice-questions.md`

### Module 02 — `02-Linux-Filesystem-and-System-Administration/`

- `02-Linux-Filesystem-and-System-Administration/Labs/01-filesystem-map-and-inode-inspection.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/03-disk-capacity-and-inode-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/04-archive-checksum-and-restore-verification.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/05-package-installation-and-repository-inspection.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/06-systemd-service-status-and-journal-investigation.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/07-scheduled-job-with-cron-or-systemd-timer.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/08-backup-and-restore-drill-in-sandbox.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/README.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/01-secure-shared-data-and-model-workspace.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/README.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/project-acceptance-criteria.md`
- `02-Linux-Filesystem-and-System-Administration/README.md`
- `02-Linux-Filesystem-and-System-Administration/command-cheat-sheet.md`
- `02-Linux-Filesystem-and-System-Administration/command-recall-and-troubleshooting-drills.md`
- `02-Linux-Filesystem-and-System-Administration/learning-notes.md`
- `02-Linux-Filesystem-and-System-Administration/mastery-assessment.md`
- `02-Linux-Filesystem-and-System-Administration/practice-questions.md`

### Module 03 — `03-Linux-Text-and-Data-Processing/`

- `03-Linux-Text-and-Data-Processing/Labs/01-search-and-filter-source-and-log-files.md`
- `03-Linux-Text-and-Data-Processing/Labs/02-regex-and-sed-redaction-on-synthetic-data.md`
- `03-Linux-Text-and-Data-Processing/Labs/03-awk-aggregation-and-sort-deduplication.md`
- `03-Linux-Text-and-Data-Processing/Labs/04-safe-batch-processing-with-spaces-in-filenames.md`
- `03-Linux-Text-and-Data-Processing/Labs/05-csv-validation-and-quoted-field-correctness.md`
- `03-Linux-Text-and-Data-Processing/Labs/06-json-and-jsonl-transformation-with-jq.md`
- `03-Linux-Text-and-Data-Processing/Labs/07-compressed-log-streaming-and-volume-analysis.md`
- `03-Linux-Text-and-Data-Processing/Labs/08-failed-pipeline-detection-and-safe-output-publication.md`
- `03-Linux-Text-and-Data-Processing/Labs/README.md`
- `03-Linux-Text-and-Data-Processing/Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md`
- `03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md`
- `03-Linux-Text-and-Data-Processing/Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md`
- `03-Linux-Text-and-Data-Processing/Projects/README.md`
- `03-Linux-Text-and-Data-Processing/Projects/project-acceptance-criteria.md`
- `03-Linux-Text-and-Data-Processing/README.md`
- `03-Linux-Text-and-Data-Processing/command-cheat-sheet.md`
- `03-Linux-Text-and-Data-Processing/command-recall-and-troubleshooting-drills.md`
- `03-Linux-Text-and-Data-Processing/learning-notes.md`
- `03-Linux-Text-and-Data-Processing/mastery-assessment.md`
- `03-Linux-Text-and-Data-Processing/practice-questions.md`

### Module 04 — `04-Linux-Networking-and-Remote-Server-Management/`

- `04-Linux-Networking-and-Remote-Server-Management/Labs/01-interface-route-and-dns-diagnosis.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/02-localhost-port-and-http-endpoint-testing.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/03-http-status-headers-timing-and-tls-inspection.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/04-ssh-key-and-host-verification-in-local-vms.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/06-ssh-tunnel-to-private-local-demo-service.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/07-remote-session-reconnection-and-job-recovery.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/08-controlled-network-latency-and-packet-capture-lab.md`
- `04-Linux-Networking-and-Remote-Server-Management/Labs/README.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/01-secure-remote-linux-engineering-workstation.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/02-resumable-dataset-and-model-artifact-transfer-workflow.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/README.md`
- `04-Linux-Networking-and-Remote-Server-Management/Projects/project-acceptance-criteria.md`
- `04-Linux-Networking-and-Remote-Server-Management/README.md`
- `04-Linux-Networking-and-Remote-Server-Management/command-cheat-sheet.md`
- `04-Linux-Networking-and-Remote-Server-Management/command-recall-and-troubleshooting-drills.md`
- `04-Linux-Networking-and-Remote-Server-Management/learning-notes.md`
- `04-Linux-Networking-and-Remote-Server-Management/mastery-assessment.md`
- `04-Linux-Networking-and-Remote-Server-Management/practice-questions.md`

### Module 05 — `05-Linux-Performance-Monitoring-and-Troubleshooting/`

- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/01-collect-cpu-memory-disk-and-network-baseline.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/03-process-tree-signals-and-graceful-job-cleanup.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/05-trace-owned-process-and-correlate-log-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/07-troubleshoot-failed-service-and-port-conflict.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/08-build-incident-timeline-and-validate-remediation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/README.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/01-linux-system-health-and-resource-monitoring-toolkit.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/02-ml-training-job-resource-bottleneck-investigation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/03-ai-inference-host-incident-response-and-performance-report.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/README.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Projects/project-acceptance-criteria.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/README.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/command-cheat-sheet.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/command-recall-and-troubleshooting-drills.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/learning-notes.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/mastery-assessment.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/practice-questions.md`

### Stage 0 revision references

- `01-Computer & Digital Foundation/C01-Computing and Digital Foundations/01-Computer-Systems-and-Digital-Literacy/README.md`
- `01-Computer & Digital Foundation/C01-Computing and Digital Foundations/02-Number-Systems-and-Digital-Data-Representation/README.md`
- `01-Computer & Digital Foundation/C02-Computer Hardware and Processor Architecture/03-Digital-Logic-and-Computer-Building-Blocks/README.md`
- `01-Computer & Digital Foundation/C02-Computer Hardware and Processor Architecture/04-CPU-Organization-and-Instruction-Execution/README.md`
- `01-Computer & Digital Foundation/C02-Computer Hardware and Processor Architecture/05-Memory-Architecture-and-Hierarchy/README.md`
- `01-Computer & Digital Foundation/C02-Computer Hardware and Processor Architecture/06-Storage-Devices-and-Data-Persistence/README.md`
- `01-Computer & Digital Foundation/C02-Computer Hardware and Processor Architecture/07-Motherboard-Buses-Devices-and-System-Boot/README.md`
- `01-Computer & Digital Foundation/C03-Operating Systems, Runtimes and Virtualization/08-Operating-Systems-and-Process-Management/README.md`
- `01-Computer & Digital Foundation/C03-Operating Systems, Runtimes and Virtualization/09-Operating-System-Memory-Management/README.md`
- `01-Computer & Digital Foundation/C03-Operating Systems, Runtimes and Virtualization/10-Filesystems-Files-and-Data-Formats/README.md`
- `01-Computer & Digital Foundation/C03-Operating Systems, Runtimes and Virtualization/12-Programs-Languages-and-Runtime-Foundations/README.md`
- `01-Computer & Digital Foundation/C03-Operating Systems, Runtimes and Virtualization/15-Virtualization-Containers-and-Cloud-Compute-Foundations/README.md`
- `01-Computer & Digital Foundation/C04-Networking, Security and Reliability/13-Computer-Networks-and-Internet-Fundamentals/README.md`
- `01-Computer & Digital Foundation/C04-Networking, Security and Reliability/14-Computer-Security-Privacy-and-Reliability/README.md`
- `01-Computer & Digital Foundation/C05-Developer Tools and Programming Readiness/11-Terminal-Shell-and-Linux-Fundamentals/README.md`
- `01-Computer & Digital Foundation/C01-Computing and Digital Foundations/00-Stage-0-Overview/README.md`
- `01-Computer & Digital Foundation/C02-Computer Hardware and Processor Architecture/16-GPU-and-AI-Accelerator-Architecture/Labs/README.md`
- `01-Computer & Digital Foundation/C02-Computer Hardware and Processor Architecture/16-GPU-and-AI-Accelerator-Architecture/Projects/README.md`
- `01-Computer & Digital Foundation/C02-Computer Hardware and Processor Architecture/16-GPU-and-AI-Accelerator-Architecture/README.md`
- `01-Computer & Digital Foundation/C05-Developer Tools and Programming Readiness/18-Developer-Workstation-and-Programming-Readiness/Labs/README.md`
- `01-Computer & Digital Foundation/C05-Developer Tools and Programming Readiness/18-Developer-Workstation-and-Programming-Readiness/Projects/README.md`
- `01-Computer & Digital Foundation/C05-Developer Tools and Programming Readiness/18-Developer-Workstation-and-Programming-Readiness/README.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/17-System-Performance-Measurement-and-Troubleshooting/Labs/README.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/17-System-Performance-Measurement-and-Troubleshooting/Projects/README.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/17-System-Performance-Measurement-and-Troubleshooting/README.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/01-capstone-brief-and-system-context.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/02-hardware-and-operating-system-inventory.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/03-digital-data-representation-and-instruction-trace.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/04-system-architecture-and-memory-hierarchy-diagram.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/05-file-integrity-terminal-and-process-investigation.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/06-network-request-and-security-boundary-trace.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/07-cpu-gpu-storage-and-resource-bottleneck-analysis.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/08-incident-diagnosis-and-recovery-report.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/09-reproducible-python-workspace-verification.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/10-capstone-evidence-portfolio-and-technical-review.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/11-stage-0-final-knowledge-assessment.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/12-stage-0-practical-assessment.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/13-stage-1-entry-criteria-and-remediation-plan.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/Projects/01-end-to-end-computer-system-investigation.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/Projects/02-workstation-incident-simulation-and-recovery.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/Projects/03-ai-workstation-capacity-planning-case-study.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/Projects/README.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/Projects/capstone-acceptance-rubric.md`
- `01-Computer & Digital Foundation/C06-System Performance Engineering and Integrated Assessment/19-Integrated-Capstone-and-Programming-Readiness/README.md`

---

**Exit condition:** All applicable K objectives must be independently verified at the required scope and documented without unresolved mandatory gaps; the actual stage decision remains pending until File 09 review. No learner results are asserted by this template.
