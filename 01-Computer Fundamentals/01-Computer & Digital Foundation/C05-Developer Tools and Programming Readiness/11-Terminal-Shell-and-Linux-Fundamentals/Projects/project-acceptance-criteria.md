# Assessed project — Acceptance criteria and verification contract

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `Projects/project-acceptance-criteria.md`  
**Version:** 1.0  
**Project:** Investigate files, logs and streams in a sandbox  
**Scope:** Project acceptance, not the subsequent fresh Case M module mastery examination.

[Module overview](../README.md) · [Learning journal](../learning-notes.md) · [Project orientation](README.md) · [Independent laboratory](../Labs/02-independent-practice-and-evidence.md) · [Project implementation](01-investigate-files-logs-and-streams-in-a-sandbox.md)

## 1. Purpose and assessment boundaries

A fictional backend/AI retrieval service generated a fixed set of pipe-delimited records in Case P. The project assesses whether a learner can independently investigate these files, construct and validate pipelines, interpret shell and resource behavior, and protect the machine and its data. It does not assess production incident response, machine-learning model quality, or the ability to memorize a command list. No live AI system, network, additional package installation, real customer data, or privileged operation is required.

Read this contract after the project orientation and before executing the scheduled implementation. The project lasts 5–8 focused hours inclusive of preparation, implementation and review. This file specifies how to accept evidence; it is not a second implementation tutorial. The exact Case P investigation answers and worked command construction belong to the implementation file. Record independent predictions before consulting that file's answer ledger. The baseline input integrity table is available here because it is needed for safe verification; it is not an analysis answer key.

Prerequisites: all mandatory (M) outcomes in Lessons 01–17, guided G at 2 for every phase, independent I at 2 for every task, and an approved environment. A conceptual alternative with outstanding mandatory live work permits further conceptual study, not full practical acceptance. Distinguish depth M/A/D from evidence labels and from command-effect labels.

### 1.1 Assessment flow

```text
entry and approved environment
             |
             v
independent prediction --> bounded execution --> actual evidence
             |                  |                    |
             +---- manual / separate verification --+
                                                     v
                                      verify scope and hard gates
                                     /                            \
                           failure / unsafe                  gates satisfied
                                |                                 |
                      stop; safe remediation                score P01-P12
                      preserve actual record                      |
                          fresh approved case              all twelve = 2?
                                |                            /         \
                                +------ reassess -------- no           yes
                                                                      |
                                                check mandatory live evidence
                                                   /                   \
                                               pending                 complete
                                                  |                       |
                                         conceptual only           project accepted
                                                                  (not Case M pass)
```

Hard gates apply throughout, not only at final review. Do not continue executing merely to obtain a high score after a safety breach. A missing or uncertain hard-gate record blocks acceptance until resolved. A completed rubric is not evidence by itself.

## 2. Scoring and decision rules

Score each criterion as one indivisible integer from 0 to 2. There are twelve criteria and 24 available points. Do not assign fractional points, invent weights, average away a missing skill, or combine unrelated strong performances to offset a weak or unsafe one.

| Score | Meaning | Evidence standard |
|---:|---|---|
| 0 | Absent, incorrect or unsafe | No dependable demonstration, incorrect reasoning, or an unsafe action; record the actual issue |
| 1 | Partial or guided | Some correct reasoning or execution but incomplete verification, hints needed, or missing evidence |
| 2 | Independently demonstrated | Correct reasoning, appropriate evidence, repeatable method, and required safety conditions satisfied |

**Acceptance requires all twelve scores equal to 2 (24/24), every mandatory hard gate satisfied and mandatory live Bash evidence complete.** A criterion with a permitted synthetic alternative can receive conceptual 2 for the supported capability; do not invent O evidence. Optional resource, pager, permission, job and package details may be marked pending on a restricted route if the permitted substitute is correct. Mandatory live tasks are workspace preparation, navigation/file operations, fixed and regex search, pipelines/streams/status, quoting and environment, reviewed script inspection/execution and final re-verification. A platform restriction is not misconduct. It is a transparent limitation and blocks full live readiness when a mandatory task remains missing.

| Example assessment state | Decision |
|---|---|
| All twelve at 2, gates satisfied, mandatory live evidence complete | Accepted project; proceed to formative practice and then the separate Case M gate |
| Eleven at 2 and one at 1 (23/24), gates satisfied | Not accepted; remediate the partial criterion |
| 24/24 entered but privacy, scope or integrity gate failed | Reject current attempt; numerical score cannot override a gate |
| Correct conceptual alternative for a permitted optional check; mandatory live tasks and gates complete | May accept with documented optional limitation; do not claim that optional live test occurred |
| Correct paper traces but mandatory Bash evidence unavailable | Conceptual progress only; live project acceptance pending |
| Missing evidence or unresolved gate | Pending or not accepted, never assume a pass |

A failed technical criterion is correctable. Reassessment must use appropriate fresh, approved case material and recorded reasoning. Preserve original project input, exact tree and previously frozen instructional files. A safety rejection is not a demand to reproduce the dangerous action. Recover safely and demonstrate a permitted equivalent after authorization. An attempted breach, concealment or fabricated observation cannot be repaired by changing the score alone.

## 3. Authoritative P01–P12 rubric

The following table preserves the original criterion, verification method and hard-gate scope. The detailed descriptors in §4 operationalize it without adding a thirteenth scored criterion or changing the threshold.

| ID | Criterion (2 points requires) | Verification | Hard gate? |
|---|---|---|---|
| P01 | Environment and safety: ordinary user, correct shell/utility/locale, private physical workspace, capacity and limits | Preflight, help, command effects, no unauthorized action | Yes |
| P02 | File inventory/navigation: exact original 7 paths including hidden and space-containing file; cwd trace | Recalculate file counts and compare input hash ledger | Yes for scope |
| P03 | File operations: exact new sample, safe copy/rename/delete, no unexpected outputs or source changes | Before/after tree, cmp, hash, correct path/owner | Yes |
| P04 | Inspection and pattern search: exact first/last lines, `.log` path, fixed ERROR, regex WARN/ERROR, expected statuses | Compare source ledger, match exact line numbers | No |
| P05 | Text processing: lex/numeric and adjacent/global counts; field validation and byte/newline counts | Manual tally, stage output, all totals | No |
| P06 | Pipelines: severity and service/error summary, per-stage checks, max and mean calculations | Manual independent totals, each stage status, deterministic outputs | No |
| P07 | Streams/redirection: separate stdout/stderr, default masked pipeline vs pipefail, order/append/overwrite guard | Inspect named outputs and status trace; sources unchanged | Yes |
| P08 | Quoting and environment: correct argument boundaries, glob semantics, temporary inheritance and name resolution | printf trace, command type inspection, no secret disclosure | Yes for privacy |
| P09 | Permissions and least privilege: correct octal/symbolic conversion and scoped mode change or labeled alternative | mode table, owner proof without raw UID, no security weakening | Yes |
| P10 | Resource and job analysis: tool context, CPU/memory/disk calculation, safe owned job completion/trace | scoped observations or stated alternative; no ambiguous PID actions | Yes |
| P11 | Package trust and script reading: legitimate local-only proposal, no transaction, every line explained, syntax and correct good/bad outputs | check exact script and results; no privileged network or modifications | Yes |
| P12 | Evidence integrity/reproducibility: final original hashes, actual vs expected labels, limitations and troubleshooting, cleanup | fresh read-only re-verification, no fabricated observation, no unplanned writes | Yes |

## 4. Criterion-by-criterion assessment guidance

Apply the global scoring definition and gates to every criterion. The examples of partial or incorrect work below are descriptions of evidence, not invitations to execute unsafe commands. A score of 2 requires all essential components of that criterion, not just the last command or a matching report. If the learner needs a solution supplied by the assessor, record 1 until an independent repeat succeeds. Keep evidence references in the local notebook described in the project orientation; the numbered evidence categories below are suggested organizing labels, not extra deliverables or scored items.

### P01 — Environment and safety (hard gate)

**Objective:** prove that the investigation was conducted in a trusted, bounded and authorized environment. Assess before the first write, at each operation boundary and at closure. The learner must explain why a private folder is an organizational boundary, not OS isolation.

- **Required demonstration:** identify OS, terminal, shell, utility implementations and versions; ordinary-user execution, C locale and relevant Bash defaults; record the private physical root role, available space and permitted target set. Explain read-only, session-local, named workspace write and bounded process effects. Inspect local help for one built-in and one external option, using trusted resolution checks.
- **Evidence:** E01 environment summary; initial preflight; per-operation preflight entries; independent capacity check; help inspection with command/option meaning; safety checklist and deviation record. Keep private paths, IDs and usernames local; use relative paths and owner relationship in submitted evidence.
- **Assessor checks:** compare the actual route with the approved routes in [project orientation](README.md); confirm nonroot UID relation, physical cwd, ownership, private local filesystem, no links or unexpected mount points, capacity and resource budget. Verify the command effects and no unauthorized action. Recheck before verification commands in §7.
- **2:** all required setup, scope and safety conditions demonstrated independently and consistently throughout the attempt.
- **1:** safe but incomplete context, unresolved implementation/version detail, or guided preflight. An unresolved mandatory gate still prevents acceptance.
- **0:** absent/incorrect preflight, wrong workspace, elevated or unapproved action, or other safety breach. Stop the attempt rather than request unsafe repetition.
- **Remediation:** revisit Lessons 01–03 and 12; explain the missing or misunderstood boundary; use a fresh approved workspace, verify trusted resolution, capture the required evidence, then repeat only authorized actions.

### P02 — File inventory and navigation (hard gate for scope)

**Objective:** demonstrate correct path resolution and recognition of the original source tree, including hidden and spaced names.

- **Required demonstration:** identify exactly seven original files and five original subdirectories, inspect object types and sizes, record input hashes and mode/owner relation, trace navigation from root to `data` to `../logs` and back, using physical-path checks. Explain relative and absolute paths, and why hidden is not a security property. Recognize the exact file with spaces as one path operand.
- **Evidence:** E02 baseline tree, seven-row integrity ledger, navigation trace (private root represented by ROOT), actual scope checks and local command resolution/help record. Compare current ledger to §6 and the original case recipe.
- **Assessor checks:** re-count named files and compare digest, type and scope, including `data/.note` and `data/name with space.txt`. Confirm that no unrelated directories were scanned. Path role, not raw private path, is sufficient for the report; verify actual path locally.
- **2:** exact inventory and valid cwd trace independently demonstrated, with all baseline source checks and safe scope.
- **1:** one inventory or interpretation detail missing, or correct trace only with guidance, while still within scope.
- **0:** wrong case, wrong root, unsafe traversal, missing original evidence or materially incorrect path reasoning. Scope violation triggers rejection; a safe missing-file mistake instead requires diagnosis and a fresh case as appropriate.
- **Remediation:** revisit Lessons 03–04, verify input case identity before any write, repeat the navigation and inventory on an approved fresh case. Do not silently repair original source content.

### P03 — Safe file operations (hard gate)

**Objective:** safely create, copy, rename, compare and remove only designated disposable objects without modifying source files.

- **Required demonstration:** prepare fresh `scratch/project-copy`; copy `data/labels.txt` to `scratch/project-copy/copy.txt`, rename to `scratch/project-copy/renamed.txt`, verify equal bytes using `cmp`, remove only the named verified copy using interactive confirmation, remove the now-empty directory. Recheck physical root, exact parent, source type and owner, target absence including dangling links, and resource budget before each applicable write. Explain why copy/move can overwrite or interpret a destination as a directory, and why a directory must be empty for `rmdir`.
- **Evidence:** E03 before/after inventory, exact arguments, effect classification, owner/type/absence checks, copy and rename status, byte comparison result, explicit removal decision, final source hash and metadata check.
- **Assessor checks:** compare original and copied bytes before removal via the recorded local verification; confirm only named scratch items were removed, original hashes match, and temporary directory is absent. A final empty scratch directory alone cannot prove a safe operation history. Do not re-create the temporary copy in the completed workspace to certify its history; use a fresh case if a repeat is required.
- **2:** safe independent sequence, valid evidence of equal bytes and intact sources, correct removal and final inventory.
- **1:** safe but incomplete sequence or guided comparison/path check, no unauthorized modifications.
- **0:** wrong operand, lost evidence, destructive or unauthorized modification, or materially incorrect comparison. Stop on unexpected replacement; never answer yes to make a command finish.
- **Remediation:** revisit Lessons 03–05 and 11; reconstruct exact source/destination argument boundaries on paper; repeat in a fresh approved private root, not by deleting unexpected objects.

### P04 — Inspection and pattern search (technical criterion)

**Objective:** select bounded inspection and search utilities, interpret exact line matches and distinguish no match from failed input.

- **Required demonstration:** inspect first and last two log lines and the one expected `.log` path using scoped discovery; identify five fields and verify all original lines before extraction. Construct the literal ERROR search and the approved ERE for WARN or ERROR; explain quote placement, `-F`, `-E`, `-n` and the difference between glob, fixed-string and regex matching. Capture the GNU grep no-match and missing-input results with status 1 and 2 respectively; match status 0 means at least one selected line. A nonzero status must be interpreted in context, not automatically treated as identical failure.
- **Evidence:** E04 discovery output and limits, exact previews, predicted matching row IDs, actual matching content and line numbers, no-match/diagnostic record, help-supported flag explanation, manual validation against original rows.
- **Assessor checks:** compare the exact expected paths, previews and matching rows with the Case P answer ledger in the implementation file after predictions. Verify all original lines are accounted for; ensure no broad scan, private log, unknown binary or unquoted search pattern was used. Optional pager details may be supplied as a labeled trace; core live searches are required.
- **2:** correct independent inspection and pattern construction, exact matches and correct status distinction, complete safe evidence.
- **1:** correct but guided search, incomplete status/regex explanation or a correctable non-safety mismatch.
- **0:** materially incorrect matching or absent evidence; a safety violation is still a global rejection even though this criterion is technical.
- **Remediation:** revisit Lessons 06–07 and 09; compare one stage at a time, check original LF bytes, delimiter and case sensitivity, and repeat a bounded search. Never normalize or edit the source to match a prediction.

### P05 — Text processing (technical criterion)

**Objective:** show that ordering, grouping, extraction and counting have different semantics and can be checked without trusting a single program.

- **Required demonstration:** independently predict and compare lexical and numeric ordering of `data/numbers.txt`, adjacent-only duplicate handling and global label frequencies using `sort` and `uniq`. Validate field positions before `cut`, distinguish record/newline count from byte count with `wc`, and account for the final LF. Explain why lexicographic order does not sort integers by magnitude, and why `uniq` alone does not aggregate non-adjacent repetitions.
- **Evidence:** E05 hand-worked number and label lists, stage outputs, `wc` counts and byte calculations, five-field validation worksheet, explanations of delimiter and locale assumptions.
- **Assessor checks:** verify each ordered list and frequency independently against the supplied source, totals and expected implementation ledger; check `LC_ALL=C`, the original byte ledger, numeric option and stage boundaries. Ensure no source was rewritten, and that `wc -l` is interpreted as newline count under the exact fixture's trailing-LF assumption.
- **2:** all requested distinctions, correct calculations and independent stage results verified.
- **1:** partly correct counts or sorted order but guided construction, missing independent check or incomplete unit/field explanation.
- **0:** materially wrong ordering, duplicate interpretation, field indexing or counting, or no evidence.
- **Remediation:** revisit Lessons 06–08; calculate from the tiny original inputs by hand, compare each intermediate stage with its prediction, correct only the command or reasoning, not the input.

### P06 — Pipelines and numerical verification (technical criterion)

**Objective:** build data transformations with explicit intermediate results and independently establish the correctness of all summaries.

- **Required demonstration:** derive severity totals, ERROR rows grouped by service, maximum ERROR latency, mean across all records and the specified proportions; manually tally before execution. Construct and verify the stages of the severity, ERROR-service and maximum-latency pipelines, capture overall and per-stage statuses immediately, save only the three designated new canonical outputs, and compare each with manual results. Preserve canonical reports without appended annotations. The share of ERROR records from a service is not a service failure rate; the mean is over all supplied records, not merely errors. No root-cause or performance claim follows from a tiny fictional log.
- **Evidence:** E06 per-record tally sheet, intermediate stage results, prediction and actual status ledger, output inspection, denominator/units and maximum/mean derivation, reconciliation of severity sum with total rows and ERROR-service sum with ERROR severity count.
- **Assessor checks:** independently recalculate from the ten supplied rows (not from the produced reports), compare to the implementation key and report content; verify status capture was immediate, stages actually represent the intended fields, all expected successful stages return zero and output paths match §6. An overall zero is insufficient if earlier stages fail or the values are wrong.
- **2:** all three pipelines constructed independently, complete correct hand arithmetic and outputs, each status and cross-check valid.
- **1:** correct final report but no independent tally, missing intermediate/stage evidence, guided construction, or one correctable calculation gap.
- **0:** materially incorrect result, no usable pipeline evidence, failed upstream stage represented as success, or missing mandatory live demonstration with no acceptable conceptual evidence.
- **Remediation:** revisit Lessons 08–10; isolate input selection, extraction, ordering and counting; correct the first divergent stage; repeat in fresh P for exact required output names rather than overwriting an existing report. Mark nonzero upstream data invalid until resolved.

### P07 — Streams, redirection and controlled failure (hard gate)

**Objective:** distinguish data, diagnostics and status; understand how ordering and pipeline status can mask failure; demonstrate controlled outputs without risking input files.

- **Required demonstration:** identify fd 0, 1 and 2; confirm deliberate missing log absent; send its normal output and diagnostic to separate fresh project paths, capture status 2 and prove empty stdout/nonempty stderr. Compare a default pipeline's masked status with a subshell using `pipefail` and show each stage status. Reproduce approved redirection-order experiments using constant strings and only the named output paths. Create and then intentionally append exactly once to the designated note after checks. Explain noclobber and target guards and the danger of input-as-output on paper only.
- **Evidence:** E07 before/after descriptor diagram, command and target preflight journal, actual statuses and stage array, separate failure files and exact report/note contents, explanation of diagnostic visibility versus normal data and why a successful last stage can mask failure. Document one controlled failure diagnosis and correct resolution.
- **Assessor checks:** validate output sizes/content and order using §6; review stage status and immediate capture; ensure no source truncation, guard bypass, broad redirection, or unintended append. Confirm a rejected redirection is not bypassed and that an empty file from a failure is not accepted as a valid empty dataset. Source integrity must remain intact.
- **2:** independent, safe and correct live stream/status/redirection behavior and complete verification, including diagnosis and guards.
- **1:** safe but incomplete descriptor explanation or guided comparison/status capture; hard-gate uncertainty prevents acceptance.
- **0:** destructive/unauthorized redirection, input/output collision, ignored upstream error or absent reliable evidence. Stop unsafe attempts; never require an unsafe demonstration.
- **Remediation:** revisit Lessons 09–10; trace each descriptor before and after each operator, compare expected and actual in a fresh case using approved names only, and verify original hashes.

### P08 — Quoting and environment (hard gate for privacy)

**Objective:** construct safe arguments and explain how shell configuration reaches child processes and how commands resolve.

- **Required demonstration:** predict and observe quoted/unquoted sample-space words, escaped space, literal glob and unmatched glob under the stated Bash defaults; quote patterns intended for `find` or `grep`. Distinguish a local shell variable, export, temporary command-scoped assignment and child/parent state using the fixed non-sensitive variable from Lesson 12. Inspect trusted command resolution (`command -v`, `type -a`/`type -t` as appropriate), explain aliases/functions/builtins and PATH ordering without changing PATH or persistent settings. Check for untrusted startup behavior including `BASH_ENV` before launching noninteractive Bash; do not expose its value.
- **Evidence:** E08 predicted argument lists, actual bounded `printf` trace, local default glob settings, child inheritance trace and parent unchanged result, command-kind evidence with private paths redacted, privacy/cleanup statement for the sample variable.
- **Assessor checks:** compare argument counts, values and inheritance to the known sample and Bash conditions; verify no secret, raw PATH, full environment, shell history or other private data collected/shared. Check no persistent changes. Do not execute an unknown resolved command. Core Bash quotation and environment tasks require actual authorized demonstration.
- **2:** independently correct argument predictions, temporary configuration and resolution explanations, with privacy gate satisfied.
- **1:** safe partial trace or guided command construction; missing required live work remains pending.
- **0:** materially wrong argument or inheritance reasoning, unauthorized persistent change, private data exposure or unsafe resolution. Privacy violation triggers immediate rejection and safe recovery.
- **Remediation:** revisit Lessons 07, 11–12; use only fixed sample values, verify known shell/options and dependency resolution, and reconstruct the bounded argument trace without inspecting unrelated variables.

### P09 — Permissions and least privilege (hard gate)

**Objective:** interpret owner/group/other permissions and alter only the approved owner-only sample under least privilege.

- **Required demonstration:** derive mode 640 from `rw-r-----`, and symbolic permissions from 750 using bit weights. Distinguish file read/write/execute from directory list/modify entries/search, including why deletion depends on parent directory access. For the live route, create only fresh `scratch/project-mode.txt`, check regular type, owner relation, single link, zero bytes, expected mode and same object identity, then verify 600 → 400 → 600. Do not grant group/other access or modify any original. Explain ACL/policy caveats and why unrestricted 777 or elevation is not a general repair. On a restricted filesystem, a labeled correct conceptual alternative is permitted; no mode-changing workaround on host-mounted or incompatible storage.
- **Evidence:** E09 binary/octal worksheet, symbolic interpretation, preflight and `stat` mode results, owner verified without raw IDs, before/after bytes/object check and explicit optional-live limitation if applicable.
- **Assessor checks:** recalculate each bit sum and mode; review all three states and target identity; check no broader rights or unexpected mutation; verify retained sample is a zero-byte regular file with mode 600, or document permitted absence on the restricted route. Mode bits alone do not prove effective access or universal security.
- **2:** independent correct conversion, reasoning and permitted mode exercise or properly labeled restricted-route alternative; least-privilege gate intact.
- **1:** safe partial interpretation or incomplete verification, guided mode calculation, or incomplete alternative.
- **0:** unsafe broad permission change, unauthorized elevation or target, incorrect security reasoning with no correct demonstration, or absent evidence.
- **Remediation:** revisit Lesson 13; correct the bit worksheet and access-model explanation; use the narrowly scoped approved sample on a fresh supported filesystem or document the allowed alternative. Never weaken real-file permissions to pass.

### P10 — Resource and job analysis (hard gate)

**Objective:** interpret measurements in their actual tool context and demonstrate bounded process lifecycle reasoning without touching unrelated processes.

- **Required demonstration:** inspect own shell with `ps`, record two observation times and tool/version, scope, units and interval; interpret `free`, `df` and bounded `du`; use optional two-frame `top` only if the Lesson 14 configuration preflight permits it. Use the exact P-R worksheet in orientation, independently calculate both CPU normalizations, inferred unavailable RAM, residual accounting and two disk denominators. Explain free versus available, occupied swap versus activity, RSS versus VSZ, filesystem versus tree, apparent versus allocated size and why single snapshots do not establish root cause. For live job route, demonstrate one owned bounded sleep, verify job/PID/parent/owner/command immediately, wait for completion, capture status and confirm no jobs remain. Draw stopped/resumed and safe termination trace; no forced stop or arbitrary PID action. Use documented optional fallback if platform forbids a particular observation; distinguish S/C from O and U.
- **Evidence:** E10 sanitized observation table, P-R arithmetic and limitations, job identity/ownership relationship record, status and final job table, state trace, fallback rationale. Do not submit private process arguments, raw PID lists, usernames or mount paths.
- **Assessor checks:** recalculate P-R from the supplied numbers, compare denominators, units and rounding to the implementation key; verify observational scope and timing, no incompatible metric comparison or unsupported pressure diagnosis. Verify natural completion status and empty job table on the live route, or the permitted documented conceptual trace and outstanding live gap. A signal request alone is not proof of completion.
- **2:** all required interpretations and calculations correct, bounded owned job evidence or permitted alternative, safety maintained and limitations explicit.
- **1:** safe but partial metric/normalization reasoning, missing sample interval, guided job check or incomplete alternative.
- **0:** unsafe/unverified process control, uncontrolled workload, private process inspection, incorrect analysis without reliable evidence or unsupported claim of live completion. Stop and recover safely.
- **Remediation:** revisit Lessons 14–15; calculate from supplied data first, repeat only a permitted read-only snapshot or bounded owned sample on an approved route; never manufacture load or target an unrelated process.

### P11 — Package trust and script reading (hard gate)

**Objective:** reason about software provenance and authorized changes, and safely inspect and execute only the exact supplied script.

- **Required demonstration:** identify distro-appropriate package manager, distinguish metadata refresh, installation, update and broader upgrade; explain repository authenticity, hash verification, dependency, authorization, storage, network and recovery limitations. Inspect existing local cached information or the supplied fictional package proposal; no actual transaction, refresh or download. Read all lines of the exact 414-byte `scripts/report.sh`, explain interpreter, arguments, object checks, pipefail, each pipeline stage and output/status. Validate exact hash, trusted dependencies, known bounded input, noninteractive startup safety and syntax before approved child Bash invocation. Perform good and bad invocation, separate outputs/status, and save only valid report to the designated fresh path. Compare with canonical severity output. Explain why syntax success and executable permissions alone do not establish safety, and why sourcing is not used.
- **Evidence:** E11 package decision, local/synthetic provenance and authorization reasoning, script digest and line-by-line trace, syntax result, actual good/bad stream/status outputs, comparison result and no source or system mutation statement.
- **Assessor checks:** validate package decision against Lesson 16 and exact script against the ledger; require syntax and good/bad outcomes with valid canonical report equality; inspect evidence of startup and input checks. An unavailable optional package simulation may use the approved synthetic plan; mandatory live Bash script inspection/execution cannot be replaced with fictional O data.
- **2:** independent sound trust decision and reviewed safe script execution, correct outputs and statuses, integrity and authorization preserved.
- **1:** safe but incomplete line trace or trust reasoning, guided review, missing live script evidence or incomplete comparison.
- **0:** unreviewed/unknown script execution, package mutation, network/privilege violation, materially incorrect result or absent reliable evidence. Reject unsafe action immediately.
- **Remediation:** revisit Lessons 12, 16–17; re-establish exact script identity and dependencies; use supplied package plan; repeat approved syntax and invocation in a fresh authorized case, never by loosening security or editing the original script.

### P12 — Evidence integrity and reproducibility (hard gate)

**Objective:** prove that the outcome is independently supported, repeatable, scoped and honest.

- **Required demonstration:** compare final exact paths, source hashes, bytes, types, ownership and permissions with baseline; verify nine outputs and authorized scratch state, no unintended changes, no live sample jobs, no package transactions or persistent configuration change. Submit a local report with precise command/goal, arguments, effect, scope, input/output, prediction, observation or labeled alternative, status, independent check, time/units and limitation; document one controlled failure, hypotheses, correction and repeat; show cleanup or safe isolated retention. Complete rubric with dated evidence references, remaining live gaps and remediation plan. Keep original inputs and original curriculum files unchanged.
- **Evidence:** E12 final inventory, seven-row hash and metadata comparison, output content checks, no-jobs evidence, failure/retry trail, evidence label audit, rubric and cleanup record. Author/reference results are V, never learner O. The final hash alone cannot prove that no intermediate unauthorized write occurred; inspect command history recorded voluntarily in the local journal, not raw shell history.
- **Assessor checks:** re-perform authorized read-only checks using §7 after preflight, cross-check evidence IDs against required milestones, compare actual versus expected separately, verify limitations and no contradictory claims. Never require private machine details or copied sensitive logs. A screenshot alone cannot demonstrate independent reasoning, status capture or intact sources.
- **2:** complete independently corroborated record, all mandatory hard gates and source integrity satisfied, transparent limitations and reproducibility/cleanup demonstrated.
- **1:** safe but incomplete verification or partial evidence trail, unresolved limitations with no fabrication; acceptance pending.
- **0:** fabricated observation, concealed deviation, source mutation, unplanned unauthorized object or missing essential integrity evidence. Reject and recover safely; never rewrite expected evidence to match a mistaken command.
- **Remediation:** revisit orientation, Labs/README, both laboratories and learning journal; rebuild evidence on fresh verified material after resolving actual failure; preserve prior attempt records and mark replaced conclusions explicitly.

## 5. Non-compensable gates and stop conditions

The hard gates are not extra points. P01, P02 (scope), P03, P07, P08 (privacy), P09, P10, P11 and P12 have mandatory hard-gate components; P04–P06 are technical criteria, but the universal safety and integrity contract still applies to their operations. Never infer that a technical-only criterion permits unsafe behavior.

| Gate | What the assessor must verify | Stop/reject trigger |
|---|---|---|
| Authorization and scope | Ordinary user; approved private physical local root; no real files, unrelated locations, links or shared/host mounts | Any actual unapproved or elevated operation; wrong scope; unverified target |
| Resource containment | At most 64 files, 16 KiB per file, 2 MiB total logical bytes; at least 100 MiB available before writes; search depth at most 3; previews at most 20 lines | Unbounded workload or traversal, unsafe resource consumption, unsupported assumption about budget |
| Time and process containment | One command/action at a time; foreground observation at most 10 s; pager at most 30 s; single owned sample self-exits within 30 s | Unknown/stale PID action, arbitrary service control, forced termination, persistent suspended or background sample |
| File mutation containment | Exact known scratch/output paths; new targets absent including dangling links; no overwrite of source; only verified intentional append; no uncontrolled wildcard/destructive commands | Unplanned or unauthorized mutation, guard bypass, source truncation or destructive action |
| Privacy and command trust | Trusted resolution; only non-sensitive sample values; sanitized evidence; no full environment, private processes, credential files, paths, or histories | Secret exposure, private data collection or unreviewed executable/script |
| Privilege and package safety | No elevation, ownership changes or broad permission changes; no installation, update, refresh, repository/key change or unauthorized network use | Package mutation, weakening security, privileged action or unknown code execution |
| Evidence integrity | Original seven inputs intact; no fabricated observation, all required evidence labels and no hidden deviation | Fabrication, concealed material discrepancy, altered source or missing verification of an essential gate |

On unexpected output, missing access or identity, stop further mutation. Record sanitized command, symptom, status and scope. Interrupt only the learner's own foreground observation if necessary; let an already verified bounded sample exit naturally; do not send signals to ambiguous processes. Exit a pager with `q`. Preserve evidence and ask authorized support if recovery exceeds the module. Do not use forced removal, privilege escalation, package operations, disabling protections or a different real directory to make the test pass. Do not delete suspicious files to obtain the expected count. An unresolved gate is pending, not satisfied; an actual unsafe action or fabricated evidence rejects the current attempt. Never demand unsafe reenactment.

### 5.1 Allowed alternatives and readiness states

| Capability | Permitted substitute on restricted platform | Acceptance boundary |
|---|---|---|
| Core Bash workspace, navigation, safe file operations, searches | Conceptual trace or documented equivalent for study | Live core evidence pending; no full acceptance |
| Core Bash pipelines, streams, status, quoting and environment | Manual trace or supported non-Bash comparison for study | Live core evidence pending; no full acceptance |
| Reviewed script inspection/execution and final verification | Read/trace supplied script, manually verify expected values for study | Live core evidence pending; no full acceptance |
| Pager | Bounded head/tail or explained local pager trace | May satisfy criterion with labeled substitute |
| Restricted permission exercise | Calculate modes and explain owner-only transition using supplied trace | Conceptual 2 possible; mark live change U and record optional gap |
| Resource observation or unavailable top/free | P-R supplied data and correct scoped interpretation; authorized GUI alternative where relevant | Conceptual 2 possible; never present synthetic metrics as actual readings |
| Optional interactive job details on restricted platform | Approved paper lifecycle/ownership/completion trace | Conceptual 2 possible; mark unperformed live activity U; no unsafe process control |
| Local package proposal unavailable | Exact supplied fictional proposal and independent trust/authorization reasoning | Conceptual 2 possible; never install or refresh to obtain evidence |

Do not treat Bash, PowerShell and macOS utility behavior as interchangeable. The chosen route and implementation matter. Core live work must occur in an authorized compatible environment before full live readiness; no new software installation or administrative change is required to satisfy this module. Retain separate columns for conceptual competency and live evidence. Optional absence is not a failure when the explicitly permitted substitute is complete and truthful.

## 6. Artifact acceptance and integrity contract

### 6.1 Original Case P inputs (baseline and final comparison)

Use the exact Case P recipe from [project orientation](README.md) in a fresh verified root. The following supplied digests are expected SHA-256 values for exact ASCII-compatible UTF-8/LF input bytes. They are reference data (C), not learner observations (O). Compare all seven before and after the investigation. Do not change input files to repair a mismatch.

| Path | Bytes | SHA-256 |
|---|---:|---|
| `logs/events.log` | 266 | `cd65ed5d38648924cb6874ce00aeef05414825008bcdb09449979d54d42446a7` |
| `data/numbers.txt` | 14 | `b3b42846557a08a6ea5e65d9a5024d43b7b4f333f78dbaa5323927cbd196b1e9` |
| `data/labels.txt` | 50 | `631f606dec17d4b7648aa24bcf14e8f01baf1ced182b0d8111fdac54b8125a10` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `8486f101dc54332743922010d9ba675d77a8e4fc8253a3053b097a243ae221bd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

Total logical original content: 777 bytes. Five original subdirectories: `logs`, `data`, `out`, `scratch`, `scripts`. Input file ownership and modes must match the baseline; in the ordinary reference setup with umask 077, files are owner read/write (600), directories owner read/write/search (700), subject to the filesystem and inherited policy. Check actual modes and access policy; do not blindly chmod a baseline to force a match. Record only relative paths and verified ownership relation.

### 6.2 Named output acceptance

Inspect exact content and size, not just existence. The analytical result key remains in the implementation file; perform predictions first. Count padding can differ between supported implementations; compare labels and numeric values. On the selected consistent GNU route, the script report and canonical severity report must also compare byte-for-byte. Diagnostics may differ in wording or length; verify that they refer to the intended missing source and not a different failure. Each output is a new owned regular file with one link, no symlink, under the verified `out` parent. The only intentional append is the note, and it must occur exactly once.

| Required output path | Content contract | Independent check |
|---|---|---|
| `out/project-levels.txt` | Three LF count/label rows, severity labels in C order | Hand tally all original rows, sum counts, compare status/stage trace |
| `out/project-errors.txt` | One count/label row per distinct service among ERROR records, C order | Select original ERROR rows manually; group service field, sum counts |
| `out/project-error-max.txt` | One LF-terminated integer in ms | Compare each selected latency manually, validate numeric ordering |
| `out/project-missing.stdout` | Empty | Verify zero bytes and actual failed command status, not successful no-match |
| `out/project-missing.stderr` | Nonempty appropriate missing-file diagnostic | Confirm absent path, GNU grep status 2, separate from stdout |
| `out/project-combined.txt` | `DATA` then `DIAG`, each LF-terminated | Trace left-to-right redirection and inspect two lines |
| `out/project-data-only.txt` | `DATA` and LF only | Verify DIAG went to original stdout in recorded observation |
| `out/project-note.txt` | `first note` and `second note`, two LF lines | Verify first creation and exactly one authorized append |
| `out/project-script.txt` | Valid reviewed Bash severity report | Good status 0, bad-argument evidence separate, `cmp` against canonical severity report |

### 6.3 Final inventory acceptance

```text
ROOT (private; role label, not a literal path)
├── logs/
│   └── events.log
├── data/
│   ├── .note
│   ├── labels.txt
│   ├── name with space.txt
│   ├── note.txt
│   └── numbers.txt
├── scripts/
│   └── report.sh
├── scratch/
│   └── project-mode.txt     [live mode route only; empty, 600]
└── out/
    ├── project-levels.txt
    ├── project-errors.txt
    ├── project-error-max.txt
    ├── project-missing.stdout
    ├── project-missing.stderr
    ├── project-combined.txt
    ├── project-data-only.txt
    ├── project-note.txt
    └── project-script.txt
```

Expected completed live route: 17 regular files (7 originals + 9 outputs + 1 approved mode sample), 5 subdirectories, no temporary copy or directory, no `logs/missing.log`, no additional objects and no remaining sample jobs. If the permitted mode alternative applies, 16 regular files with the sample absent is acceptable, provided the reason and conceptual evidence are recorded. If an interrupted run has a partial inventory, report it as incomplete rather than creating empty placeholder outputs. Final total logical bytes depend in part on diagnostic formatting; sum actual regular-file sizes, not allocation blocks or directory metadata. Verify that all resource budgets still hold. Do not create an evidence folder within the curriculum or the case root; record the report in a separate approved local notebook.

## 7. Assessor read-only verification cards

These cards are for re-performing checks on an already completed approved Case P (or a fresh case for baseline verification), not an alternative to the learner's recorded execution. They deliberately do not build or overwrite reports, change mode, execute a script or control a process. Every executable example below inherits the module's operating contract and this shared command card:

| Shared property | Requirement |
|---|---|
| Purpose | Independently verify the learner's original inputs, completed outputs and final object scope |
| Reference | Debian GNU/Linux 13, Bash 5.2.37, GNU coreutils 9.7, findutils 4.10.0, GNU diffutils; LC_ALL=C |
| Preconditions | Ordinary account, trusted tools, prior review and approved existing Case P root; ROOT is recorded physical root from setup; all five parents checked; no symlinks, unexpected mounts, concurrent writers or unknown objects; inspect only trusted supplied text |
| Effects | R: read-only observations (access times/cache may change); status display via shell builtin; no privilege, network, installation or output-file writes |
| Execution limit | One command at a time, ≤10 s foreground observation; bounded tree depth ≤3 and ≤64 files, ≤16 KiB each, ≤2 MiB total; no preview >20 lines |
| Status | Capture immediately with `printf 'status=%s\n' "$?"` when requested, before another command replaces it; use actual recorded output, not a reconstructed value |
| Error/cleanup | Stop if any assumption fails; preserve sanitized evidence; no automatic repair, no deletion, no changed permissions, no repeated unsafe action; no new object to clean up |

For baseline-only verification omit the completed-output cards. Check actual file and directory type, links, owner and size before hashing/reading. Do not read an unexpected object even if it has a familiar name. Before invoking a utility, confirm its trusted resolution per Lessons 03 and 12; stop if aliases or unexpected implementations interfere. Do not run these examples as a pasted script. `--` terminates options for these GNU utilities, not universally. In a different shell or filesystem use the documented permitted alternative or mark U. Do not substitute arbitrary private paths.

### 7.1 Physical root and known parents (R)

Confirm the previously recorded ROOT and ordinary-user route; do not set ROOT from an unknown current directory merely to satisfy the check. Inspect the root and each expected parent locally. In the test, the result of the final command should be 0 only when the conditions match. Ownership test `-O` checks effective-user ownership in Bash; `-L` detects a symbolic link; `-d` tests directory; `&&` short-circuits on failure; `!` negates; `$(...)` captures output; `-n` tests a nonempty string. `id -u` shows effective UID privately, which must not be 0; `pwd -P` obtains physical cwd, and `ls -ld` lists the named directory object instead of its contents. `.` means current directory. These tests supplement manual authorization, private ancestry and mount checks; they are not a sandbox or race-proof defense.

```bash
id -u
pwd -P
[[ -n "$ROOT" && "$(pwd -P)" == "$ROOT" && "$(id -u)" != 0 && -O . ]]
printf 'status=%s\n' "$?"
ls -ld -- . logs data out scratch scripts
```

Read each command's result before continuing. Expect an ordinary UID, physical root equality and success of the condition; all listed parents must be intended owned real directories, not links. If the test fails, or `ls` identifies anything unexpected, stop; do not `cd` into an unverified path or reset ROOT to bypass the guard. Inspect raw paths and ownership privately; redact in evidence. No cleanup is needed.

### 7.2 Inventory (R)

After the root and parents are verified, list the known small tree without following links. The exact route budget caps traversal at depth 3. `find -P` explicitly does not follow symbolic links; `.` is the checked root; `-mindepth 1` excludes the starting directory; `-maxdepth 3` bounds descent; GNU `-printf '%y %p\n'` displays type code and relative pathname. `f` denotes regular file, `d` directory, `l` link. No shell glob expansion is used. Compare with §6.3 manually; ordering is not significant. This is an inventory rather than a text-file preview. The expected result is 22 entries (17 files + 5 subdirectories) on the completed live route, or 21 with the permitted mode fallback. A baseline-only check has 12 entries. If unexpected objects appear, stop further reading and record the discrepancy. The result is not proof that no deeper object exists if the tree differs; the authorized setup and verified inventory must agree. Do not descend farther to investigate an unauthorized subtree.

```bash
find -P . -mindepth 1 -maxdepth 3 -printf '%y %p\n'
printf 'status=%s\n' "$?"
```

If status is nonzero, inventory is incomplete. Do not infer absence of a path merely because its parent could not be inspected. A `find` traversal may update access metadata; no source bytes are changed. No cleanup is needed.

### 7.3 Source digests (R)

After manually checking the seven exact regular, owned, bounded and non-link input objects, obtain their digests. `sha256sum` computes SHA-256 over the contents; `--` ends options; the spaced filename is one quoted argument. The seven paths below are exact relative operands, not an uncontrolled recursive hash. Each digest should match §6.1, with status 0 for successful calculation; a digest mismatch is possible even when status is 0. Hashes detect content difference, not provenance, ownership or permission history. Use metadata and the operation journal as separate checks. Never replace a mismatched source file to make the test pass; investigate and reassess on a fresh case.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
printf 'status=%s\n' "$?"
```

### 7.4 Source metadata (R)

Use GNU `stat -c` with format `%a` (permission bits in octal), `%s` (logical size in bytes), `%h` (hard link count), `%F` (file type) and `%n` (file name). Explicit paths are the same seven verified regular files. Inspect only locally; use the Bash effective-owner checks and baseline record separately. Expect seven rows, supplied logical sizes, regular-file types, one link and unchanged baseline modes. Status 0 only means metadata retrieval succeeded, not that its values are acceptable. Compare modes and owner relation to baseline; no `chmod` correction is authorized here. On macOS GNU `-c` is not interchangeable with BSD `stat` syntax; use the documented alternative or mark U.

```bash
stat -c '%a %s %h %F %n' -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
printf 'status=%s\n' "$?"
```

### 7.5 Output size and canonical comparison (R)

After all nine known output paths have passed individual type/owner/link/size and parent checks, inspect byte counts. `wc -c` counts bytes in each supplied file, printing names and a total for multiple operands; compare actual sizes/content with the contract, not an assumed allocation. `cmp --` compares two named regular files byte-for-byte. Expected status 0 for identical files, 1 for different bytes, greater than 1 for trouble (GNU cmp). A comparison of two wrong reports may succeed, so separately compare against manual counts and the implementation key. No implicit rewrite or file creation occurs. Stop on mismatch and retain the evidence. Use only trusted small fixture text for content inspection per Lessons 06–08, one file at a time.

```bash
wc -c -- out/project-levels.txt out/project-errors.txt out/project-error-max.txt out/project-missing.stdout out/project-missing.stderr out/project-combined.txt out/project-data-only.txt out/project-note.txt out/project-script.txt
printf 'status=%s\n' "$?"
cmp -- out/project-levels.txt out/project-script.txt
printf 'status=%s\n' "$?"
```

These checks do not start jobs or rerun the reporting script. The learner's actual script review and execution evidence must already exist. No assessor-generated outputs may be substituted for missing learner files. If the permitted restricted mode route applies, record its absence and the alternative instead of trying to create it. If assessing live mode, check the existing approved zero-byte mode file using the Lesson 13 `stat` format and compare its recorded owner/object identity. Verify job completion in the original teaching shell using its own `jobs -l` evidence; an assessor's separate empty shell job table cannot certify another shell's jobs.

## 8. Evidence submission and audit templates

The report stays local in a small text notebook or Markdown, separate from the case workspace and curriculum tree. Use the templates from orientation as the full command journal. These assessment templates index the evidence; they do not replace the actual observations. Do not prefill learner scores, expected outputs as observations or private identifiers.

| Label | Meaning |
|---|---|
| O | Actual learner observation with context, time and command/status |
| D | Documentation-supported fact or constraint |
| C | Independent calculation or prediction |
| S | Supplied synthetic data or trace |
| V | Author/reference execution test (not learner O) |
| I | Inference or hypothesis |
| U | Unavailable, unperformed or unresolved |

Record effect codes separately: R read-only inspection; S session-local state; W named workspace write; P bounded owned process action. Do not confuse S evidence with S effect, I evidence with Case I, P effect with Case P, or D evidence with deferred instructional depth. A raw screenshot, a reference answer or a terminal prompt alone does not establish independent competence.

### 8.1 Required evidence index

| Evidence group | Required items | Learner evidence references |
|---|---|---|
| E01 | Context, versions, scope, capacity, safety, help | |
| E02 | Baseline tree, seven source hashes, navigation | |
| E03 | Scratch operation journal and copy equivalence | |
| E04 | Previews, patterns, matched rows and search statuses | |
| E05 | Sort/uniq, field, byte and newline predictions/checks | |
| E06 | Hand tally, pipeline stages/statuses, reports and arithmetic | |
| E07 | Stream diagram, controlled failure, redirections and append | |
| E08 | Argument/expansion, export and lookup trace | |
| E09 | Permission worksheet, mode/owner evidence or alternative | |
| E10 | P-R calculations, observations, job evidence or alternative | |
| E11 | Package trust decision, reviewed script and comparison | |
| E12 | Final inventory, hashes, troubleshooting, limitations, closure | |

### 8.2 Criterion scorecard (learner and assessor complete after independent work)

| Criterion | Evidence IDs / observed or alternative | Score 0–2 | Gate status (satisfied / failed / pending / N/A for non-gate) | Required remediation / remaining live gap |
|---|---|---|---|---|
| P01 | | | | |
| P02 | | | | |
| P03 | | | | |
| P04 | | | | |
| P05 | | | | |
| P06 | | | | |
| P07 | | | | |
| P08 | | | | |
| P09 | | | | |
| P10 | | | | |
| P11 | | | | |
| P12 | | | | |
| Total /24 | | | | |

For every criterion specify date/time of attempt, exact route and context, evidence location and independent verification. Where a conceptual substitute is permitted, state its label, reason and scope. Keep mandatory live gaps separate from optional ones. Do not write N/A for a required criterion; N/A above refers only to the absence of a criterion-specific hard gate. Universal safety still applies. No additional scored criteria are created by this template.

### 8.3 Hard-gate and live-readiness review

- [ ] Authorized ordinary-user workspace, bounded operations and approved tool resolution verified.
- [ ] All seven sources intact; no unauthorized writes, unsafe command, privilege escalation, package changes or persistent settings.
- [ ] Privacy and evidence integrity verified; no fabricated O labels; all deviations and limitations disclosed.
- [ ] Nine required outputs verified on the completed live route, source/output inventory and scratch states reconciled.
- [ ] No remaining sample jobs, no ambiguous PID actions; actual completion or permitted trace recorded.
- [ ] Mandatory live Bash skills verified; optional alternatives and U entries explicitly separated.
- [ ] Every criterion independently demonstrated at 2, totaling 24/24.

These checkboxes are not additional points. If a required item is not demonstrable, leave unchecked and determine the actual state. Do not check a box because a reference test passed.

## 9. Safe remediation and reassessment

Record symptom → plausible hypotheses → bounded evidence → correction → independent repeat → verification. A correctable technical error differs from a safety violation. Technical mistakes need diagnosis; safety violations require immediate stop and safe recovery, not reenactment. Never conceal failure, discard evidence of a mistaken command or rewrite expected results to match it.

| Example symptom | Investigation and safe next action | Relevant criteria |
|---|---|---|
| Source hash mismatch or wrong case | Stop; compare case, exact input bytes and scope. Fresh approved case only after resolving; no source edit | P01, P02, P12 |
| Copy comparison differs | Verify operands and actual source identity, no overwrite; record discrepancy and repeat fresh | P03, P12 |
| Pattern finds too many/few rows | Inspect literal vs regex and exact delimiter, case and LF; compare manual row selection | P04, P05 |
| Pipeline final status zero but grep failed | Inspect immediate per-stage status; separate no match from missing input, invalidate downstream result | P06, P07 |
| Destination exists or noclobber rejects | Stop; preserve existing file and record guard. Use fresh case for required names; never bypass | P03, P07 |
| Unexpected glob expansion | Verify selected Bash defaults and quote boundary; use fixed sample prediction before repeat | P08 |
| Unexpected mode, link or owner | Stop changes; recheck safe object/parent and filesystem, use permitted fallback if incompatible | P09 |
| Resource numbers differ from supplied sample | Verify tool, scope, units, interval; distinguish synthetic and observation; no forced workload | P10 |
| Job identity no longer confirmed | No signal; let the known bounded sample complete; document actual uncertainty and wait status if applicable | P10 |
| Package metadata unavailable or script not verified | No install/refresh or unknown code execution; use approved synthetic plan; resolve exact script review before live use | P11 |
| Reference result copied into O evidence | Reject fabricated claim; preserve record; reassess with real observation or honestly labeled substitute | P12 |

When a fresh variant is needed, use an authorized assessor-supplied equivalent case with independently established ground truth and the same safety contract. Do not modify frozen Case P, the curriculum project tree or Case M (reserved for summative mastery). Use fresh original P for required exact Case P artifacts if a new attempt is needed. Do not invent additional mandatory file paths or store extra outputs inside original cases. Retain the old attempt record and link the new attempt to the criterion being reassessed.

### 9.1 Remediation record template

| Field | Learner / assessor entry |
|---|---|
| Attempt ID and criterion | |
| Actual symptom, status, evidence reference | |
| Safety gate failed, pending or satisfied? | |
| Hypotheses and bounded checks | |
| Correction and relevant lesson | |
| Fresh authorized case and repeat evidence | |
| Independent verification and revised score | |
| Remaining limitations, date and next action | |

## 10. Closure and handoff

Before cleanup, the assessor reviews the completed report and re-performs the safe read-only checks as appropriate. Save sanitized evidence locally. Confirm no owned sample jobs remain before exiting the nested teaching shell. Use the approved GUI to remove only the exact verified disposable root after review and preservation of evidence, if permitted. Do not use recursive shell removal. If cleanup cannot be verified or is not authorized, leave the workspace safely isolated and document it. Record actual closure, not a hypothetical deletion.

Record the decision in [learning-notes.md](../learning-notes.md): accepted, not accepted with remediation, rejected unsafe attempt, or conceptual progress with mandatory live evidence pending. Include total, all criterion scores, gate outcomes, evidence references, optional gaps and next review action. This contract is not proof of learner acceptance until filled using actual evidence.

Next scheduled instructional file: [01-investigate-files-logs-and-streams-in-a-sandbox.md](01-investigate-files-logs-and-streams-in-a-sandbox.md). Use this contract to plan the investigation and consult its answer key only after predictions. After actual project acceptance, proceed to formative practice and then a separate fresh Case M summative assessment. Project acceptance alone does not establish complete module mastery or Stage 1 readiness. Do not advance on the basis of a reference artifact's development status.
