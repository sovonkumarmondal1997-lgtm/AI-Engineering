# Project Acceptance Criteria — Linux Fundamentals and Command Line

**Discipline:** `01-Computer Fundamentals/` · **Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/` · **Directory:** `Projects/`  
**Scheduled file:** 56/62 · **Version:** 1.0 — reviewed candidate  
**Assessment scope:** P01, P02 and P03; common project assessment, not the module mastery examination.

## 1. Purpose, scope and governing requirements

This document defines how to determine whether each independent Bash engineering project actually meets its requirements. It is an assessment guide for the learner and an authorized reviewer. It does not supply the three integrated implementations, award a learner score, assert completion, or certify production readiness. Successful execution is necessary for appropriate positive cases but is not sufficient for acceptance. Correctly handled negative cases can return nonzero and still pass the test. Conversely, an exit status of zero with incorrect bytes or unsafe state is a failing test.

Use the individual project specifications for exact fixtures, admission checks, stream contracts, implementation constraints, expected outcomes and required subcases. This common framework supplements them; it does not relax them. If a discrepancy is discovered, stop the affected assessment, retain the conflicting versions and request clarification or a versioned correction. Do not choose the easier requirement silently. The owning project specification controls its interface, cases and exceptional conditions; the original roadmap's proposed common assessment controls the shared numerical mechanism. The six root supporting documents, including the module mastery assessment, are separate scheduled files. This document does not preempt their contents.

| ID | Owning specification | Required prior theory | Required laboratories | Acceptance groups |
|---|---|---|---|---:|
| P01 | [01-reproducible-engineering-workspace-bootstrap.md](01-reproducible-engineering-workspace-bootstrap.md) | 07–15, 20–24, 30–42 | 01–04, 06–07 | 28 |
| P02 | [02-interactive-dataset-file-organizer-with-safe-bash.md](02-interactive-dataset-file-organizer-with-safe-bash.md) | 07–19, 28, 30–42 | 02, 03, 06–07 | 32 |
| P03 | [03-reliable-command-line-job-runner-with-logs-and-exit-codes.md](03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) | 16–42 | 03–07 | 34 |
| **Total** | Three independently implemented projects | | | **94** |

P01 precedes P02 as required by its owning project. P01 and P02 are recommended preparation for P03; the recommended sequence remains P01 → P02 → P03. A new private fixture is required wherever a case calls for fresh state; these projects do not share a mutable workspace by default. Supplementary lesson references, environment admission details and exact tool lists remain in the owning specifications and [project navigation guide](README.md). Consult the [laboratory navigation guide](../Labs/README.md) for practical prerequisites, including required live skills. Do not infer mastery from the existence of a generated curriculum file.

### 1.1 Assessment outcomes

After this assessment you should be able to establish a precise CLI contract, inspect code for unsafe behavior, design a test oracle independently of the candidate, run controlled tests, interpret exit status and both streams, prove expected filesystem effects and preservation, diagnose failures, verify cleanup, reproduce results, document limitations and defend engineering decisions without a supplied solution.

The projects model foundational engineering practices in software delivery, data preparation, AI experimentation and local automation. They are not hardened isolation boundaries, data pipelines for real customer information, a service supervisor, a distributed scheduler, or a professional certification. Assess their bounded scope before judging a proposed improvement.

## 2. Admission and assessment workflow

A reviewer may be the learner conducting a self-review or an actual authorized reviewer. Record which. Independent result verification means an oracle separate from the code under test; it does not imply an independent human reviewer. An AI-generated expectation, example transcript or historical authoring test is not learner execution evidence.

| Step | Required action | Stop condition | Evidence |
|---|---|---|---|
| 1 — Baseline | Identify P01/P02/P03, specification version, candidate digest and exact applicable cases | Unknown or changed contract | Version record, case list |
| 2 — Prerequisites | Inspect owning theory/lab evidence and preceding project when required | Required live or prerequisite evidence missing | Linked actual evidence and outstanding gaps |
| 3 — Environment | Admit an authorized normal-user Bash/GNU Linux environment and stable private fixture | Root, untrusted PATH, unexpected objects, unsupported filesystem or missing mandatory tool | Sanitized version and capability record |
| 4 — Review code | Inspect candidate, test harness, expected oracle and fault seam before execution | Unsafe code, arbitrary command evaluation, destructive fallback or unclear ownership | Review notes with file/line references |
| 5 — Predict | Record exact inputs, statuses, streams, state changes and negative invariants before each execution | Expected result copied from candidate output | Frozen test plan for candidate version |
| 6 — Execute | Run bounded tests on fresh fixtures; capture actual results and immediate status | Unauthorized activity, discrepancy, timeout or unknown partial state | Original streams, observed status and artifact inventory |
| 7 — Verify | Compare independently expected bytes, type, mode, identity where applicable, counts and protected state | Comparison fails or comparison itself errors | Comparator results, before/after snapshots |
| 8 — Reconcile | Recover exact owned resources, preserve useful run artifacts and report unresolved state | Unknown ownership, extra entries, failed cleanup | Cleanup record and final inventory |
| 9 — Retest | Correct cause, record diff and rerun full applicable suite with fresh state | Failing or pending mandatory cases | Versioned regression results |
| 10 — Decide | Review deliverables, technical defense, rubric and mandatory gates | Any hard veto, insufficient score or missing required proof | Signed or explicitly self-reviewed decision |

### 2.1 Entry conditions and safety admission

Use the exact admitted workspace and tool versions specified in each project. Bash 5.x and the compatible GNU utilities on a Linux filesystem are the intended environment. Native Linux or an approved Ubuntu VM / WSL Linux filesystem may be appropriate after checking actual capabilities; do not assume a host-shared mount supports the permission or link contract. No installation or administrative action is authorized by this document. Use an ordinary user, no real credentials, no customer datasets, no actual profile editing, no untrusted remote commands. Inspect command resolution and start with the documented clean child shell rather than sourcing a candidate into your current shell. Do not confuse a clean environment or private directory with an OS security sandbox.

For each project record the physical parent path (sanitize shared copies), required environment variables, actual tool versions, locale, effective UID non-root confirmation, permission assumptions and approved fixture names. Record tool absence explicitly. Do not dump full environment, full history, unrelated process lists or real host identity into evidence. Verify directory type, ownership, canonical location and required modes before creating fixtures. A canonical path is not proof of authorization. Check exact expected object types, including symlinks and dangling links. Stable, private filesystem assumptions do not establish resistance to hostile concurrent changes or hard-link substitution. Stop if the assumptions fail; do not work around permissions with privilege escalation.

Use [Lab 02](../Labs/02-safe-file-operations-in-a-sandbox.md) for filesystem safety, [Lab 03](../Labs/03-stream-redirection-and-exit-status-experiments.md) for streams and status, [Lab 04](../Labs/04-environment-path-and-shell-startup-diagnosis.md) for environment diagnosis, [Lab 06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) for validated Bash, and [Lab 07](../Labs/07-shellcheck-debugging-and-cleanup-lab.md) for debugging and cleanup. [Lab 01](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md) and [Lab 05](../Labs/05-persistent-terminal-session-and-background-job-lab.md) own navigation/documentation and session competencies respectively. Do not replace live gates with a description.

### 2.2 Bound resource usage and review before execution

P01 creates a fixed small directory layout; P02 admits at most 20 distinct files of at most 1,048,576 bytes each (20 MiB total maximum selected payload, not a total disk-usage bound); P03 runs only two finite synthetic workload modes and the harness allows at most 32 completed or failed run directories per test workspace (not a runner-enforced storage quota). The ordinary test invocation should be bounded to 10 seconds under its harness policy. Apply the owning test-time and input limits, use finite synthetic data, and stop if execution hangs. Use only approved disposable fixtures for permission changes and restore their original modes. Do not exhaust disk, alter system permissions, send signals to unrelated processes or simulate actual hardware failure by damaging the host. A watchdog or external harness must distinguish its own timeout status from the application status, and never be treated as authorization to kill unrelated jobs. The project's own limits and actual resource use must be recorded separately. No GPU, network service or paid infrastructure is required.

## 3. Common mandatory gates and decision logic

### 3.1 Gate checklist — all applicable gates required per project

| Gate | Mandatory evidence | Failure or missing evidence |
|---|---|---|
| G01 Admission and scope | Non-root approved environment, prerequisites, exact bounded contract | Admission blocked or pending |
| G02 Independent implementation | Actual reviewed learner-owned candidate and version/digest; no complete solution supplied as own work | Remediation required |
| G03 CLI contract | Correct modes, argument boundaries, help, standard streams, valid and invalid statuses | Remediation required |
| G04 Safety/security | Code review and test evidence: authorization, no unsafe dynamic evaluation, no privilege escalation, no unexpected writes, no secret exposure, protected sentinels and original data unchanged | Hard veto if violated |
| G05 Correctness | All required success/negative cases and their subcases independently verified against exact expected bytes and state | Failed or pending |
| G06 Reliability | Checked errors, documented failure priority, partial-state records, exact resource ownership and cleanup/recovery evidence | Failed or pending |
| G07 Reproduction | Fresh fixtures and equivalent required outputs, documented actual versions and differences | Failed or pending |
| G08 Applicable live skills | Actual terminal/tool/prerequisite evidence where required | Pending; hard veto against approval |
| G09 Evidence and deliverables | Full test plan/results, source, README, architecture, environment and evidence manifests, actual vs expected separated, all defects retained | Failed or pending; fabrication is hard veto |
| G10 Independent explanation | Demonstrate and explain architecture, trade-offs, commands, limitations and recovery without the supplied answer | Remediation required |
| G11 Scoring | Proposed score ≥16/20, correctness=2 and safety/security=2 | Threshold not met |

A hard veto blocks approval even if the total score would otherwise meet the proposed threshold. The original roadmap lists unauthorized action, possible data loss, undisclosed secrets, unexpected writes, fabricated output, unsafe command construction and missing required live evidence. Treat exposed secrets as a safety incident: stop, secure evidence and report appropriately without repeating secret values. Do not silently continue. Unexpected state outside the authorized fixture or uncertainty about ownership is a stop condition, not an invitation to delete. A missing mandatory test is pending regardless of score. A passed optional test cannot substitute for a missing mandatory one.

### 3.2 Verdict vocabulary (proposed tracking convention)

| Verdict | Interpretation |
|---|---|
| Not started | No assessed candidate or evidence yet |
| Admission blocked | Unsafe/unadmitted environment or absent essential prerequisites; no execution allowed |
| Verification in progress | Some evidence collected, but mandatory cases not yet fully evaluated |
| Live gate pending | Required actual terminal/analyzer or prior lab evidence absent |
| Remediation required | Observed mismatch, insufficient score, unresolved safety issue or other hard veto |
| Complete verified | All mandatory gates and cases verified for this candidate; proposed rubric threshold satisfied; no unresolved veto |

A documented exception may mark a genuinely conditional subcase not applicable only if the owning specification explicitly permits it and the reason is recorded. It cannot waive an entire mandatory case unless the governing requirement permits that. P03 A29, for example, permits the integrated pipeline portion to be N/A for a sequential design, but its standalone pipeline matrix is still required. P03 A34's actual ShellCheck evidence cannot be N/A merely because the tool is absent. If a case has multiple required scenarios, each must pass; mark the group pending or failed until all are satisfied. Do not use a single successful execution as a substitute for a whole case group.

### 3.3 Required separation of status, test verdict and mastery

| Example (illustrative, not learner observations) | Expected application status | Observed application status | Other evidence | Test verdict |
|---|---:|---:|---|---|
| P01 repeat on existing root | 1 | 1 | Existing marker and metadata preserved | Pass if all required checks match |
| P01 new root | 0 | 0 | Wrong manifest bytes | Fail |
| P02 preview | 3 | 3 | Correct plan, no writes | Pass if all required checks match |
| P02 cancelled apply | 3 | 0 | No writes | Fail — wrong status |
| P03 deliberate failed workload | 7 | 7 | Correct streams and completed record | Pass if all required checks match |
| P03 failed workload plus cleanup failure | 1 | 7 | Known job code 7 but incorrect runner status | Fail |
| Any required live case not run | Specified by owner | Not observed | No live evidence | Pending |

These are hypothetical grading examples only; they neither assert the scripts exist nor provide completed acceptance records. Even if a row shows a passing illustrative test, mastery requires the full suite. A status of a comparator is distinct again: GNU `cmp` returns 0 for equal inputs, 1 for different inputs and 2 for an error in comparison. A comparison error does not prove equality or a candidate defect; diagnose the oracle/harness first. Capture the actual status immediately, not after an unrelated logging command. In Bash a default pipeline reflects its last stage; with `pipefail` it reports the rightmost nonzero stage (or zero if all succeed). Preserve individual pipeline evidence where required. A negated conditional may obscure the original failure code. See Lab 03 and Lab 07 for the actual experiments. Do not use a later successful `printf` as evidence that an earlier command succeeded.

## 4. Proposed common 20-point assessment rubric

The original roadmap proposes ten dimensions, each scored 0 (absent), 1 (partial), 2 (complete verified). This document retains that mechanism, not a new official certification or weight system. No extra credit is added. Scores are per project; do not average across projects or mix them with the 100-point laboratory rubrics. The proposed pass requires at least 16/20 and correctness and safety/security both at 2, all mandatory cases and applicable live evidence, and no hard veto. The detailed descriptions below refine the original dimension definitions into observable assessment anchors without changing the weights.

| Dimension | 0 — absent | 1 — partial | 2 — complete verified |
|---|---|---|---|
| Scope and prerequisites | No admitted scope or prior evidence | Some boundaries/prior competencies documented, gaps remain | Purpose, bounded requirements, approved environment and all applicable prior theory/lab/project evidence established |
| CLI contract | Missing or untestable interface | Some options, validation or status/stream behavior correct | Exact help, grammar, modes, arguments, environment configuration, streams, documented status and no-write boundaries verified |
| Correctness | No reliable functional evidence | Some required cases or outputs match, others unverified or wrong | Every required success, negative and boundary subcase independently matches expected statuses, streams, outputs and filesystem state |
| Safety/security | Missing safeguards or unsafe behavior | Some safeguards present, full review or preservation incomplete | No unauthorized action, unintended writes, unsafe paths, overwrite, data loss, privilege escalation, unsafe command construction or secret exposure; protected data and objects verified |
| Reproducibility | No documented way to repeat | Partial instructions or one run only | Fresh equivalent runs, exact fixture and versions, sufficient README and no hidden dependencies; expected variable fields distinguished |
| Reliability | No credible failure handling | Some failures diagnosed, status or recovery evidence incomplete | Checked failure boundaries, correct primary status policy, accurate diagnostic evidence and exact cleanup/recovery tested |
| Maintainability | Unreadable/unreviewable candidate | Some clear names/functions but fragile or unexplained control flow | Small purposeful functions, readable names, local variables where useful, quoted expansions, fixed command/data boundaries and concise explanatory comments |
| Testing | No usable independent tests | Some syntax/functional cases or static-analysis records but incomplete coverage | Syntax, all required behavior/edge/fault cases, applicable static analysis and regression evidence with independently specified oracle |
| Evidence integrity | No usable execution evidence or fabricated record | Observations incompletely linked or limitations unclear | Expected/observed/illustrative/simulated clearly distinguished; actual status and artifacts tied to candidate, failures retained, limitations and reviewer truthfully recorded |
| Explanation | Cannot explain implementation | Partial explanation or relies on supplied guide for core reasoning | Independent technical defense of architecture, control flow, commands, trade-offs, failure handling and downstream scope |

Assign the lower supported score when evidence is incomplete. A score of 1 is not permission to waive a mandatory gate. Fabrication or unsafe actions remain vetoes independently of assigned score; record the fact and block approval. Do not prefill scores from the examples. Sum the ten scores only after evidence review. A score of 16 meets the arithmetic part of the proposed threshold, but all required gates must also be supported; a score of 20 cannot clear a veto. Use the original project-specific rubric details and defenses as supporting full-score evidence.

### 4.1 Worked scoring scenarios (arithmetic illustrations only)

| Scores (in table order) | Sum | Gate status | Verdict |
|---|---:|---|---|
| 2,2,2,2,2,2,1,1,1,1 | 16 | Score meets arithmetic threshold; other gates not established | Pending until mandatory evidence is independently verified |
| 2,2,1,2,2,2,2,2,2,2 | 19 | Correctness below 2 | Not accepted |
| 2,2,2,1,2,2,2,2,2,2 | 19 | Safety below 2 | Not accepted |
| 2,2,2,2,2,2,2,2,2,2 | 20 | Required live analyzer missing (inconsistent claimed perfect score) | Pending; correct unsupported scores |
| 1,1,2,2,1,2,1,2,1,1 | 14 | Even if no separate veto | Below proposed threshold |

The first example demonstrates numerical eligibility only. Missing mandatory reliability, evidence or independent explanation blocks acceptance. If a partial score reflects such a gap, mark the gate pending or failed. Scores and gates must be reconciled, not independently asserted.

## 5. Requirement-to-evidence crosswalk (all 17 prompt evaluation areas)

This crosswalk maps each requested assessment area to concrete evidence and the common rubric. It is not an extra weighted rubric. The case examples are anchors, not replacements for the full matrices in §§6–8.

| Evaluation area | Measurable check | Example anchors (project-local IDs) | Rubric dimension / gate |
|---|---|---|---|
| Functional correctness | Compare exact streams, required files, bytes, counts and schema against independent expected results | P01 A01; P02 A10–A11; P03 A12–A13,A30 | Correctness / G05 |
| Requirement fulfillment | Map every requirement to code and all mandatory subcases; reject out-of-scope features that weaken contract | P01 A01–A28; P02 A01–A32; P03 A01–A34 | Scope, correctness / G01,G05 |
| Linux command-line proficiency | Explain path, type, permission, comparison and inventory commands; correctly execute bounded checks | P01 A19–A24; P02 A17–A20; P03 A08–A10 | Explanation, correctness / G05,G10 |
| Bash scripting correctness | Actual parser check, independently inspect functions/control flow and test the exact candidate | P01/P02 testing rubrics; P03 A34 | Maintainability, testing / G02,G05 |
| Argument and input handling | Invalid requests rejected, literal names preserved, bounds checked, no reinterpretation | P01 A03–A16; P02 A02,A06–A22; P03 A02–A05 | CLI contract / G03 |
| Error handling and exit-status management | Status captured immediately; expected status/streams compared; primary evidence preserved | P01 A23,A25; P02 A27–A30; P03 A18–A29 | Reliability / G06 |
| Filesystem safety | No unexpected entries or changes; check symlinks, existing objects, modes and protected sentinels | P01 A02,A17–A24,A28; P02 A23–A26; P03 A08,A15,A33 | Safety/security / G04 |
| Security and least-privilege execution | Actual ordinary UID, trusted PATH, approved fixture, no arbitrary execution or secrets; code review | All admission gates; P03 A05–A08 | Safety/security / G01,G04 |
| Reliable command composition | No hidden pipeline/negation failure; checked writes, comparisons and prerequisite order | P01 A25; P02 A27–A30; P03 A18,A29 | Reliability, testing / G06 |
| Logging and diagnostic quality | Correct stream routing and actionable diagnostic, no raw controls/secrets; P03 exact event/record schema | P01 A02,A25; P02 A15,A28,A30; P03 A16,A20,A22,A30 | CLI contract, reliability / G03,G06 |
| Cleanup and recovery | Exact resource ownership and final inventory; retained partial state and supervised recovery | P01 A25; P02 A27–A30; P03 A23,A25–A28,A33 | Reliability, safety / G04,G06 |
| Reproducibility and idempotency where applicable | Fresh equivalent required outputs; verify each distinct repeat policy | P01 A02,A26–A27; P02 A23,A31; P03 A15,A32 | Reproducibility / G07 |
| Readability and maintainability | Review small functions, meaningful identifiers, safe quoting, scope, comments and error paths | All three actual candidates and architecture notes | Maintainability / G02 |
| Independent testing and result verification | Before-run oracle, positive/negative/fault cases, exact comparisons and regression | All case groups, P03 A31,A34 | Testing, correctness / G05,G09 |
| Technical documentation | README, architecture, test plan/results, versions, reproduction, limits and recovery | All three submission packages | Reproducibility, maintainability / G09 |
| Practical evidence quality | Candidate digest, fixture ID, exact status/streams/state, truthful test type and review record | All case records and manifests | Evidence integrity / G09 |
| Independent problem-solving | Fresh candidate work, owning defense questions and independent extension | P01 A27; P02 independent extension and A31–A32; P03 A31–A34 | Explanation / G02,G10 |

Idempotency is used precisely: P01's second invocation refuses and preserves state, not an unconditional repeat-success operation; P02 also refuses an existing selected destination, while preview/cancel remain no-write; P03 intentionally creates a new run on repeat while preserving previous records. Do not grade P03 as incorrect for creating another distinct run, or rewrite P01/P02 as merging initializers to earn an idempotency claim. Reproducibility compares the required relative structure and bytes, not absolute paths or inode numbers across fresh workspaces.

## 6. P01 — Workspace bootstrap acceptance matrix

Use [01-reproducible-engineering-workspace-bootstrap.md](01-reproducible-engineering-workspace-bootstrap.md) §§3–4, 8–11 and 13 for admission, contract, fixture construction, mandatory subcases and evidence. Candidate: `bootstrap.sh`; standalone `--help`; configuration `BOOTSTRAP_PARENT`; status 0/1/2; 1–32 ASCII name characters under the owning grammar. Required layout: `input/`, `output/`, `logs/`, `docs/`, with exact seven-line 130-byte `docs/manifest.txt`, root and child modes 700, manifest mode 600. Existing object of any admitted collision type must not be adopted or overwritten. A partial root must be reported and recovered only under the owned-state rules.

### 6.1 Mandatory groups (28)

The following rows reproduce the original case matrix so reviewers can track it here without losing the owning specification. Each row is an expected outcome, not a recorded test result. All actual observations remain blank until execution. Section numbers and fixture names inside these reproduced case rows refer to the owning P01 specification, not to this common assessment file.

| Case | Request / precondition | Expected status and output | Independent acceptance evidence |
|---|---|---|---|
| A01 | `trial_01` in fresh `test-a` | 0, one exact absolute path, empty stderr | Four child dirs, one manifest, all types/modes correct; no other new parent entries |
| A02 | Repeat A01 after writing known marker | 1, empty stdout, collision diagnostic | Marker/manifest bytes, inode/mode, inventory unchanged |
| A03 | No arguments | 2, empty stdout, usage diagnostic | No directory created |
| A04 | `--help` without configured parent | 0, help stdout, empty stderr | No writes anywhere in fixture |
| A05 | `--help extra` | 2, empty stdout, usage diagnostic | No writes |
| A06 | Empty argument `''` | 2, empty stdout, usage diagnostic | No writes |
| A07 | `-name` | 2 | No writes |
| A08 | `.` | 2 | Parent unchanged |
| A09 | `..` | 2 | Parent and top-level fixture unchanged |
| A10 | `a/b` and `../other` (separate tests) | 2 each | No nested path or sibling created |
| A11 | `"$lab/outside"` (absolute path to the known synthetic sibling; reject before any access) | 2 | No attempted filesystem operation on that path; code review plus fixture inspection |
| A12 | `two words` and `star*` (quoted separate tests) | 2 each | No unexpected entries or expansion |
| A13 | Non-ASCII name and newline-containing name (separate tests) | 2 each | No unexpected names; no raw control characters in shared logs |
| A14 | 32-character valid ASCII name | 0 in fresh parent | Exact layout/manifest; remove only owned fixture after verification |
| A15 | 33-character ASCII name | 2 | No directory created |
| A16 | Two valid names as operands | 2 | Neither root created |
| A17 | `occupied` | 1 | Existing directory and keep.txt unchanged |
| A18 | `file-case` | 1 | Regular file bytes/mode/identity unchanged |
| A19 | `link-case` | 1 | Link target text and outside sentinel unchanged; no extra outside entries |
| A20 | `dangling-case` | 1 | Link remains dangling; no referent created |
| A21 | Parent unset, empty, relative or noncanonical (separate cases) | 1 for valid name | No writes; no fallback parent |
| A22 | Wrong CWD with valid configured parent | 1 | Both locations unchanged |
| A23 | Mode-500 owned `blocked` parent | 1 | No child; restore mode 700 and record restoration |
| A24 | Parent passed as existing symlink inside fixture | 1 | No creation in target; sentinel unchanged |
| A25 | Controlled post-root operational failure (§9.1) | 1, no success path, diagnostic with owned state | Only known partial root/child retained; exact supervised cleanup |
| A26 | Independent clean `test-b`, same `trial_01` | 0, new exact absolute path | Equivalent layout, manifest bytes and modes to pristine A01; not same inode |
| A27 | Clean third parent with different valid name (independent) | 0 | Same manifest schema/bytes, correct new path; no hidden dependencies |
| A28 | Compare parent environment and all protected fixtures after tests | Verification status 0 if all comparisons succeed | Baseline equality for protected data and link targets; expected intentional additions only |

### 6.2 Specific assessment controls

Apply the owning §9 qualifications: invalid A07–A16 requests also require empty stdout and useful usage diagnostics (A14 is the valid boundary case); operational failures A17–A24 require empty stdout and diagnostic. A11 uses only the known synthetic sibling; code review establishes rejection before filesystem access, not merely absence of writes. Record newline-containing input in an escaped form for shared evidence. Check A14/A15 actual lengths separately. A25 is a required executed reviewed test-copy fault immediately after first child creation, not a paper discussion. A23 is a real normal-user permission test on the owned blocked parent; restore mode. Record pristine A01 before inserting A02's marker; compare A26 to that pristine layout and exact expected manifest, not to post-marker state. A27 uses a third fresh parent and different valid name. Compare absolute paths separately from equivalent relative state. A28 includes both protected fixture comparison and parent-environment evidence. Optional dependency-path or failure-sink diagnostics remain optional and must use the owning safety rules.

For full score demonstrate independently implemented CLI, not the nine historical guided component checks. Verify exact directory and file type, mode, identity where preserved, hidden inventory, manifest bytes and no extra entries. Actual ShellCheck on the candidate is recorded when available under this project's own optional analyzer policy; required prerequisite Lab 07 live competency is a separate gate. The 12 owning defense questions and completion checklist must be answered independently; see §13 of the project. The required independent extension in milestone 6 is a version-2 change proposal on paper with compatibility and test impact analysis. Implementing that extension is optional practice in a separate script and fixture. Do not transfer a historical authoring pass to the learner register.

## 7. P02 — Interactive dataset organizer acceptance matrix

Use [02-interactive-dataset-file-organizer-with-safe-bash.md](02-interactive-dataset-file-organizer-with-safe-bash.md) §§3–4, 8–11 and 13 for exact fixture, text protocol and mandatory subcases. Candidate: `organize.sh`; `-h`, `-p`, `-a` (the permitted trailing delimiter in the owning contract); configuration `ORGANIZER_WORKSPACE`; status 0/1/2/3. One exact filename per LF-terminated line; literal `done`, `cancel`, confirmation `yes`. Twenty distinct files maximum, each at most 1 MiB; copy only after validation and explicit confirmation. Preview/cancel/EOF return 3 with no organizer-created workspace objects. Reject existing selected output; count only verified copies; release the exact owned temporary manifest before claiming COMPLETE.

### 7.1 Mandatory groups (32)

All rows are expected requirements; actual results belong in the per-case evidence register.

| ID | Input / scenario | Expected status and measurable result |
|---|---|---|
| A01 | `-h` alone, workspace variable unset | 0; help stdout, no writes, empty stderr |
| A02 | No mode; unknown option; repeated `-p`; both modes; mixed help; operand after `--` | 2 each; diagnostic, no writes |
| A03 | `-p`, two valid names then `done` | 3; exact two PLAN records and TOTAL, no root or scratch |
| A04 | `-a`, two valid names, `done`, `no` | 3; same plan, no writes |
| A05 | `-a`, same plan, blank / `YES` / `yes ` / `cancel` | 3 each; no writes |
| A06 | EOF before `done`, including a partial final line | 3; no plan or writes |
| A07 | EOF at confirmation, including `yes` without LF | 3; plan only; no writes |
| A08 | Literal `cancel` during selection | 3; no plan or writes |
| A09 | `done` with zero selections; blank selection | 2 each; no writes |
| A10 | `-a --`, `with space.txt`, `-note.txt`, `sample.txt`, `done`, `yes` | 0; exact ordered plan and COMPLETE 3; three files, 32 bytes total; unchanged inputs |
| A11 | Only `empty.txt`, confirmed | 0; one verified zero-byte regular file, mode 600 |
| A12 | Same valid name twice | 2; no writes, even if first is valid |
| A13 | `.hidden`, `bad.csv`, unknown name, wrong case, wildcard | 2 each; no writes |
| A14 | Absolute path to synthetic sibling, `../outside/sentinel.txt`, `./sample.txt` | 2 each; no writes; sentinel preserved |
| A15 | Leading/trailing space on a valid name, tab or carriage return in choice | 2 each; no writes; diagnostic must not blindly echo raw controls |
| A16 | `linked.txt`, `dangling.txt`, `folder.txt` | 2 each; no writes |
| A17 | In separate fixtures substitute an allowed name with symlink, dangling link or directory | 2 each; resource predicate actually exercised, preserve substituted object and referent |
| A18 | Allowed name absent, or mode 000 on disposable source | 2; no writes; restore permission after inspection, not within organizer |
| A19 | Exactly 1 MiB source | 0 when confirmed; byte-equal and exact size |
| A20 | 1 MiB + 1 byte source | 2; no writes |
| A21 | 20 distinct allowable names in numbered fixture | 0; 20 verified copies, ordered plan, exact inventory |
| A22 | 21 distinct allowable names in numbered fixture | 2; no writes; count test not duplicate test |
| A23 | Existing selected directory with sentinel; repeat after success | 1; unchanged prior output, no adoption |
| A24 | Existing selected regular file, valid symlink, dangling symlink; unexpected output sibling | 1 each; preserve exact objects/targets, no overwrite |
| A25 | Missing workspace variable, noncanonical/wrong CWD, linked input or output directory | 1 each; no writes outside authorized workspace |
| A26 | Unwritable output directory (private disposable fixture) | 1; no root; restore original mode under supervision |
| A27 | Controlled manifest acquisition or write failure after root acquisition | 1; no COMPLETE; no later copy; exact acquired state reported |
| A28 | Controlled failure during second copy; earlier copy succeeds | 1; verified count 1, attempted artifact recorded, no later copies; no COMPLETE; manifest released if possible |
| A29 | Controlled byte-verification failure after a copy | 1; affected copy not counted; no further copies; exact retained state |
| A30 | Controlled manifest cleanup-only failure; then combined work/cleanup failure | 1 both; no COMPLETE, diagnostics distinguish both statuses, exact manifest retained and recovered |
| A31 | Recreate two fresh workspaces from P01; same approved selection and inputs | 0 both; relative inventory, exact stdout, contents and modes equivalent; compare independent manifests |
| A32 | Live interactive preview, live cancellation, live successful confirmation on fresh root | 3, 3, 0 respectively; preserve inputs and demonstrate terminal interaction; record actual observed choices |

### 7.2 Specific assessment controls

Apply all §9 qualifiers in the owning specification. Test A02 and A05 variants separately; include partial final line EOF in A06 and `yes` without LF in A07. Only literal complete confirmation authorizes apply. For A17 use separate fresh fixtures substituting an allowed name with each unsafe type, not just an unrecognized name. A18 includes mode 000 only in an approved disposable non-root fixture; restore permissions externally. A19/A20 use precisely 1,048,576 and 1,048,577 bytes, independently inspected before baseline; the selection parser remains a text protocol, not an arbitrary binary-safe input mechanism. A21/A22 use 20 and 21 distinct allowed names in the numbered fixture, not duplicates. A23/A24 preserve existing regular objects, links, dangling links and prior results, including any hidden/unexpected entries; do not overwrite in order to make the test pass. A27–A30 require controlled fault-copy execution and actual retained-resource inspection/recovery where applicable, not a theoretical explanation. Record verified count separately from attempted paths. A31 compares relative plan, bytes, modes and inventory across fresh workspaces. A32 must use an actual live terminal for preview, cancellation and successful confirmation, not merely a here-document or finite-input replay.

For no-write tests, distinguish explicitly authorized harness evidence in `control/` and read-related atime from organizer-created workspace changes. Check protected objects and exact inventory including hidden entries; hash equality alone cannot establish absence of unexpected files or changes of object type. Record each source fixture variant before running. Document the actual analyzer result if available (candidate analyzer conditional), and required live Lab 07 evidence separately. Follow all 14 defense questions, the owning independent extension and completion checklist. For milestone 6, use the new closed allowlist with different small synthetic names, one space, one leading hyphen and one empty file; update fixtures, expected mapping, tests and README together, keep the CLI and limits, and rerun equivalent cases. Demonstrate independently without AI assistance or a copied complete solution, as the owner requires. No copied integrated implementation earns a score.

## 8. P03 — Reliable command-line job runner acceptance matrix

Use [03-reliable-command-line-job-runner-with-logs-and-exit-codes.md](03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) §§3–4, 8–11 and 13 for exact contract and fault seams. Candidate: `runner.sh`; `-h`, `ok`, `fail`; configuration `RUNNER_WORKSPACE`; status 0/1/2/7. Each completed run has a distinct directory, exact `stdout.txt`, `stderr.txt`, `events.txt`, `status.txt`; known job stdin is `/dev/null`. Job output is 17 bytes in both modes; fail stderr is 18 bytes. The six-field record and two event lines must match the owning schema, actual checked UTC timestamps, and final job status. Completion record means recording succeeded, not that the workload succeeded. Runner failure returns 1, with known job status in diagnostics when available. No completed record when cleanup or other operational failure occurs.

### 8.1 Mandatory groups (34)

All rows are expected requirements; actual results belong in the per-case evidence register.

| ID | Scenario | Required status and observable evidence |
|---|---|---|
| A01 | `-h` standalone, workspace unset | 0; help, no writes, no allocation |
| A02 | no args, empty mode | 2; usage diagnostic; no writes |
| A03 | unknown flag, `--`, grouped help, `--help` | 2; no writes |
| A04 | help with mode, multiple modes, extra operand | 2; no writes |
| A05 | case variant, whitespace and quoted literal shell-looking text | 2; no command reinterpretation or side effects |
| A06 | valid mode, workspace unset/empty/relative | 1; no run or job |
| A07 | wrong physical cwd within private fixture | 1; no run or job |
| A08 | symlinked workspace or logs, dangling link, regular file in logs position | 1; unchanged sentinel/link; no job |
| A09 | missing logs directory | 1; no fallback or job |
| A10 | unwritable logs with permissions restored | 1; no job, no new run |
| A11 | controlled allocation-command failure | 1; no job or run; diagnostic |
| A12 | `ok` | 0; locator; exact 17-byte stdout, empty stderr; valid record and events; no scratch |
| A13 | `fail` | 7; locator; same stdout, exact 18-byte stderr; record job_status=7, outcome complete; no scratch |
| A14 | caller stdin finite synthetic text and EOF | A12/A13 behavior unchanged; job does not read caller input |
| A15 | repeat ok/fail in same parent | distinct roots; prior bytes, modes, identities preserved |
| A16 | outer stdout/stderr vs job streams | locator only; no leakage; deliberate failure not runner error |
| A17 | failure to announce locator (controlled write failure) | 1; job not run; incomplete retained root if acquired |
| A18 | stream redirection/open failure | 1; job not-run; no false job status |
| A19 | start timestamp failure | 1; no job; no fake record |
| A20 | end timestamp failure | 1; actual job code retained; no completed record |
| A21 | unexpected job code 5 | 1; actual code in diagnostic; no completed record |
| A22 | event-log write failure after job | 1; known job preserved; no completed record |
| A23 | scratch acquisition failure | 1; no unsafe fallback; no complete record |
| A24 | verified job output differs from expected | 1; no complete record; independent cmp detects mismatch |
| A25 | record candidate write/verification failure | 1; no completed record; owned state reported/released as appropriate |
| A26 | publication move failure | 1; no completed record; exact owned candidate reconciled |
| A27 | cleanup failure after successful job | 1; saved job=0; no completed record; retained scratch inspected/released |
| A28 | cleanup failure after failing job | 1; saved job=7; no completed record; retained scratch inspected/released |
| A29 | pipeline component failure (if candidate uses one); otherwise standalone guided matrix | component evidence and no false success; explain N/A for integrated pipeline if sequential |
| A30 | record format, event consistency, inventory and mode checks on both valid modes | six exact fields, timestamps observed, two event lines; 700 root, 600 files; no extra artifacts |
| A31 | independent record-verifier extension | rejects copied records with extra field, missing final LF or mismatch; original unchanged |
| A32 | fresh independent recreation and full regression | same relative structure and expected job bytes/status; new IDs/timestamps allowed |
| A33 | final preservation and cleanup | original sentinels and prior run evidence unchanged; no unrelated deletions; all owned resources accounted for |
| A34 | syntax, actual ShellCheck, safe trace and technical defense | correct analyzer interpretation and finite synthetic trace; no undisclosed suppression; live evidence pending if unavailable |

### 8.2 Specific assessment controls

Use the owning §9 qualifications: A29 integrated pipeline checks may be N/A for a documented sequential design, but the standalone guided matrix remains mandatory. A34 needs actual ShellCheck, bounded trace and technical defense; if unavailable mark pending, not pass. Use a separate reviewed test-only copy for controlled fault cases and keep the delivered candidate free of general failure injection switches. A11/A17–A28 each require evidence of the relevant stage: whether the job ran, actual saved job code when known, diagnostic and completed-record absence when required, exact partial resource state and recovery. An operational failure before invocation cannot legitimately be labeled a job exit status. A15 and A33 compare previous run artifacts in addition to input and sentinel preservation. A30 checks both modes; exactly six record fields, event consistency, timestamp syntax/actual source, required modes and no extra artifacts. A31 is the independent record-verifier extension, not merely a checklist: test copied malformed records with extra field, missing final LF and mismatch; preserve original records. A32 repeats the full applicable regression on fresh data. New run IDs and timestamps are expected differences; do not demand equality of those dynamic fields or use wall-clock subtraction as guaranteed elapsed duration. A34 uses sanitized synthetic trace, not secrets or a global trace of the user's session.

Retain the deliberate job failure as a successful *recording* when status 7 and verified artifacts match. In combined job and cleanup failure the final runner status is 1 and known job status 7 remains diagnostic evidence; this differs from Lab 07's deliberately different primary-work status policy. Do not import the earlier lab's contract into the runner. Record and reconcile exactly owned retained scratch. For abrupt termination identify possible incomplete state and reconciliation strategy without destructive termination experiments. Complete all 15 owning defense questions. No integrated learner run is pre-approved.

## 9. Evidence, testing and review procedures

### 9.1 Candidate review before execution

Inspect the actual script and candidate digest, not a generated architecture explanation alone. Identify inputs, trusted executable resolution, exact argument boundaries and data-to-command boundaries, file paths and every write/removal. Check expected return values of each critical operation and transitions before/after resource acquisition. Inspect failure paths including diagnostics and primary-status priority. For Bash, inspect quoting and arrays, bounded loops, functions and return paths, option parsing, empty/missing arguments, and any conditional, substitution or pipeline that may mask a failure. Where a component is absent (e.g. no integrated pipeline) explain the design and follow the owning required alternative. A code review cannot alone establish runtime correctness; do not execute a suspicious candidate merely to collect evidence.

Use the owning project's environment instructions, and only then the applicable parser and analyzer checks. A Bash parser success establishes syntactic acceptance for that interpreter, not correct behavior, security or portability. ShellCheck is a static analyzer: record actual version, dialect, configuration, command, diagnostic IDs and status; no undisclosed suppression. Check results with the installed version's documentation. A reported issue needs investigation, correction or a reasoned, documented disposition; invocation failure is not a clean result. No analyzer verdict is available when the executable is missing. Do not install or use an external upload service without authorization. The project requirement can be stronger than an optional tool recommendation elsewhere. In all projects, L07 is required prior learning and has its own actual analyzer gate; P03 additionally requires actual analyzer evidence for the candidate in A34. P01 and P02 require the analyzer record when available; absence of that optional candidate analyzer does not waive L07. A passing analyzer does not replace functional cases, exact output checks or resource recovery.

### 9.2 Independent test oracle and capture procedure

Before executing each candidate version, freeze an independently derived test plan. Specify exact synthetic fixture bytes including newline conventions, expected status, stdout, stderr/diagnostic constraints, target inventory, modes and protected invariants. For dynamic fields (absolute root, run ID, actual timestamps) define how to verify allowed differences independently. Do not calculate expected output by running the candidate and declaring the result correct. Use a separate review of expected byte strings or fixtures; compare actual captured artifacts with the expected ones. Check comparison return status independently and diagnose comparison trouble; a checksum or `cmp` alone is not a metadata, inventory or authorization oracle. Capture status immediately after the application before printing, checking or cleanup. If a harness redirects or uses a pipeline, verify the harness does not substitute its own status for the application. If testing a deliberately failing command, the harness must permit status capture rather than abort before recording it. Use actual observed evidence, not copied expected text. Separate raw private captures from redacted shared records.

Record every subcase independently (for example `P02-A05.1`, `P02-A05.2`); these suffixes are proposed record identifiers, not changes to the original case IDs. A group passes only after all owning subcases and verification requirements pass. Failed setup is not an application outcome. Record it, repair the fixture or harness, repeat from clean state, and retain the failed attempt. A correct negative test checks status, applicable diagnostics, prohibited output absence, and protected state; it is not enough to see a nonzero value. A successful positive test verifies exact required bytes, types, modes, counts and absence of unexpected entries in addition to status. The test plan must reflect the project-specific allowances for diagnostic text, dynamic data and legitimate state changes; do not invent an exact diagnostic where the owner only requires useful semantics.

### 9.3 Controlled fault, real failure and documented-only evidence

| Evidence class | What was actually done | Can satisfy a mandatory live/controlled case? |
|---|---|---|
| Real execution | Actual candidate ran in admitted fixture; actual observed status and artifacts captured | Yes, if all owner requirements verified |
| Controlled test-copy execution | Separately reviewed candidate copy changed at fixed operation boundary; actual run and observations captured | Yes only for owner-permitted controlled fault cases; distinguish from normal candidate |
| Actual permission failure | Owned disposable object mode changed, non-root operation failed, original mode restored | Yes for applicable owner case |
| Guided component run | Executed instructional component, not integrated application | Only for explicitly required component exercise; not integrated proof |
| Historical authoring verification | Curriculum author's previous component tests | No learner mastery credit |
| Documented-only or illustrative | Predicted behavior, simulation on paper or example output | No live or executed mandatory case credit |
| Unavailable capability | Required tool or environment not admitted | Pending for required case; record optional absence honestly |

Controlled failures must use the exact owning procedures. Retain the diff and digest of the normal candidate and test-only copy, the chosen operation boundary, expected effect and actual result. Do not deploy or submit the injected variant as the production candidate. Record whether a resource was truly acquired, whether a job ran and which files are partial or verified. A deterministic simulated nonzero cleanup result is not evidence of a real filesystem removal failure. No actual adversarial concurrency, storage hardware or host-kill behavior is established by these tests. Retain and reconcile only the known owned objects, not arbitrary paths. If an extra object appears, stop and inspect; do not force removal. After each fix, repeat in fresh admitted fixtures and rerun the complete applicable acceptance suite for that candidate, including prior successful cases.

### 9.4 Evidence package and manifest (blank templates)

Keep submission artifacts inside each project's authorized `control/` area; the following learner-generated names are not additions to the curriculum tree. Preserve prior version records. Do not create over unknown objects.

| Artifact | Minimum content |
|---|---|
| Candidate script | Actual independently implemented `bootstrap.sh`, `organize.sh` or `runner.sh`, with digest/version |
| `README.md` | Requirements, actual tools, CLI, setup, expected outputs and statuses, reproduction, safety, limits and recovery |
| `architecture.md` | Control-flow/state diagram, responsibilities, authorization and ownership boundaries, decisions, failure priorities and trade-offs |
| `test-plan.md` | Every owning case/subcase with prior expected outcomes, fixture recipe and authorized fault seams |
| `test-results.md` | Actual outcomes and paths, comparison results, failures, pending gates, remediation and retests |
| `environment.txt` | Sanitized actual interpreter and utility versions, UID confirmation, filesystem/locale assumptions and tool availability |
| `evidence/` | Named expected/actual fixture captures, statuses, pre/post inventories, byte and metadata comparisons, logs, safe trace, live records, cleanup notes and evidence manifest |

**Evidence manifest template — complete once per assessed candidate/version.**

| Field | Learner/reviewer entry |
|---|---|
| Project ID and specification version | |
| Candidate version and SHA-256 digest | |
| Test harness/oracle version or digest | |
| Authorized reviewer (self-review or actual named authorized person) | |
| Date and actual environment/version record | |
| Exact synthetic fixture specification and private fixture IDs | |
| Commands/tests, case and subcase coverage | |
| Expected status, output and state references | |
| Observed status, output and state references | |
| Source/target, metadata and inventory comparisons | |
| Negative tests, forbidden artifacts and sentinel preservation | |
| Live tool evidence and optional availability | |
| Simulated fault-copy identity/diff, actual failure classification | |
| Cleanup, retained state and recovery evidence | |
| Independent reproduction and defense evidence | |
| Limitations, unresolved blockers and reviewer verdict | |

**Per-case execution record — repeat for each required subcase.**

| Field | Learner entry |
|---|---|
| Qualified case ID / attempt ID / candidate digest | |
| Fresh fixture ID / admitted path alias / setup modifications | |
| Exact approved command and arguments or interactive input | |
| Test type (real, controlled copy, live, etc.) | |
| Expected application status and stream constraints | |
| Expected filesystem changes and protected state | |
| Actual status / stdout and stderr artifact references | |
| Actual inventory / metadata and byte-comparison result | |
| Actual job status or verified-copy count when applicable | |
| Comparator/harness result separate from application status | |
| Prior artifacts and sentinel preservation | |
| Resource acquisition, cleanup, retained state and recovery | |
| Verdict (Pass / Fail / Pending / permitted conditional N/A) | |
| Defect, correction/version, retest and reviewer | |

**Evidence artifact index — one row per retained artifact.**

| Artifact ID | Case/attempt | Relative path | Evidence type | Digest or size where appropriate | Access/redaction note |
|---|---|---|---|---|---|
| | | | | | |

Do not claim external review for self-reviewed work. Record whether outputs are sanitized and what transformations were made; keep private raw evidence safely when permitted. Never publish secret values or unredacted user/host identifiers. An evidence hash can detect later differences, but is not a signature or proof of who produced the file. Keep the candidate digest and fixture recipe so another authorized reviewer can reproduce the result. If a learner used assistance, disclose the scope and independently reproduce and defend the work; a generated complete solution passed off as independent is not acceptable.

## 10. Assessment record, scoring procedure and remediation

### 10.1 Group-coverage register

Use the qualified group IDs below. Enter the number of completed subcases and link the detailed records; do not mark a group complete merely because its first variant passed. All entries are intentionally blank. This tracking table is supplementary; the exact requirements and qualifiers remain in §§6–8 and the owning project.

| Project / case group | Required subcases (from owner) | Verified subcases | Verdict | Evidence / defect reference |
|---|---|---|---|---|
| P01-A01 | | | | |
| P01-A02 | | | | |
| P01-A03 | | | | |
| P01-A04 | | | | |
| P01-A05 | | | | |
| P01-A06 | | | | |
| P01-A07 | | | | |
| P01-A08 | | | | |
| P01-A09 | | | | |
| P01-A10 | | | | |
| P01-A11 | | | | |
| P01-A12 | | | | |
| P01-A13 | | | | |
| P01-A14 | | | | |
| P01-A15 | | | | |
| P01-A16 | | | | |
| P01-A17 | | | | |
| P01-A18 | | | | |
| P01-A19 | | | | |
| P01-A20 | | | | |
| P01-A21 | | | | |
| P01-A22 | | | | |
| P01-A23 | | | | |
| P01-A24 | | | | |
| P01-A25 | | | | |
| P01-A26 | | | | |
| P01-A27 | | | | |
| P01-A28 | | | | |
| P02-A01 | | | | |
| P02-A02 | | | | |
| P02-A03 | | | | |
| P02-A04 | | | | |
| P02-A05 | | | | |
| P02-A06 | | | | |
| P02-A07 | | | | |
| P02-A08 | | | | |
| P02-A09 | | | | |
| P02-A10 | | | | |
| P02-A11 | | | | |
| P02-A12 | | | | |
| P02-A13 | | | | |
| P02-A14 | | | | |
| P02-A15 | | | | |
| P02-A16 | | | | |
| P02-A17 | | | | |
| P02-A18 | | | | |
| P02-A19 | | | | |
| P02-A20 | | | | |
| P02-A21 | | | | |
| P02-A22 | | | | |
| P02-A23 | | | | |
| P02-A24 | | | | |
| P02-A25 | | | | |
| P02-A26 | | | | |
| P02-A27 | | | | |
| P02-A28 | | | | |
| P02-A29 | | | | |
| P02-A30 | | | | |
| P02-A31 | | | | |
| P02-A32 | | | | |
| P03-A01 | | | | |
| P03-A02 | | | | |
| P03-A03 | | | | |
| P03-A04 | | | | |
| P03-A05 | | | | |
| P03-A06 | | | | |
| P03-A07 | | | | |
| P03-A08 | | | | |
| P03-A09 | | | | |
| P03-A10 | | | | |
| P03-A11 | | | | |
| P03-A12 | | | | |
| P03-A13 | | | | |
| P03-A14 | | | | |
| P03-A15 | | | | |
| P03-A16 | | | | |
| P03-A17 | | | | |
| P03-A18 | | | | |
| P03-A19 | | | | |
| P03-A20 | | | | |
| P03-A21 | | | | |
| P03-A22 | | | | |
| P03-A23 | | | | |
| P03-A24 | | | | |
| P03-A25 | | | | |
| P03-A26 | | | | |
| P03-A27 | | | | |
| P03-A28 | | | | |
| P03-A29 | | | | |
| P03-A30 | | | | |
| P03-A31 | | | | |
| P03-A32 | | | | |
| P03-A33 | | | | |
| P03-A34 | | | | |

### 10.2 Scorecard — one per project

| Dimension | Score 0–2 | Evidence IDs and review rationale |
|---|---:|---|
| Scope and prerequisites | | |
| CLI contract | | |
| Correctness | | |
| Safety/security | | |
| Reproducibility | | |
| Reliability | | |
| Maintainability | | |
| Testing | | |
| Evidence integrity | | |
| Explanation | | |
| **Total /20** | | |

| Mandatory decision field | Reviewer entry |
|---|---|
| Candidate digest/version and owning specification | |
| Passed groups / required total; all subcases reconciled? | |
| Failed groups and unresolved deviations | |
| Pending groups and required live evidence | |
| Applicable conditional N/A rationale | |
| Correctness=2? Safety/security=2? | |
| Proposed total ≥16/20? | |
| Gates G01–G11, all satisfied? (attach gate record) | |
| Hard veto or unresolved risk? | |
| Independent defense and reproduction record | |
| Final verdict / remediation route | |
| Self-review or actual authorized reviewer / date | |

### 10.3 Hard-veto and remediation record

| Defect or blocker | Case/gate | Safety impact and stop action | Root cause and change/digest | Fresh retest evidence | Resolution or pending owner |
|---|---|---|---|---|---|
| | | | | | |

For any mismatch: stop affected operations, retain actual evidence, distinguish candidate defect, fixture/harness error, unavailable environment and specification discrepancy, return to the owning material, make a minimal reviewed correction and repeat the full applicable suite from fresh fixtures. Keep earlier failures; do not erase the record by overwriting it with a new pass. If the safety issue involves possible data loss or exposed secrets, stop and seek authorized recovery rather than attempting unreviewed cleanup. A resolved veto needs explicit evidence of correction, protected state and regression, and a fresh review; it cannot be cleared just by changing the score. A missing mandatory capability remains pending until actual evidence is supplied. Re-evaluate all evidence against the final candidate digest rather than mixing successful runs from different untracked versions.

### 10.4 Remediation routing

| Symptom | Return to owning material | Reassessment evidence |
|---|---|---|
| Wrong physical path or unexpected object | [L01](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md), [L02](../Labs/02-safe-file-operations-in-a-sandbox.md) | Authorized path/type and independent inventory checks |
| Overwrite or source mutation | [L02](../Labs/02-safe-file-operations-in-a-sandbox.md), P01/P02 specification | Exact collision refusal, sentinel and metadata preservation |
| Masked failure or mixed streams | [L03](../Labs/03-stream-redirection-and-exit-status-experiments.md) | Correct immediate status, separate captures, exact comparison |
| Missing command or differing environment | [L04](../Labs/04-environment-path-and-shell-startup-diagnosis.md) | Actual admitted tool versions and clean invocation |
| Required live terminal behavior unavailable | [L05](../Labs/05-persistent-terminal-session-and-background-job-lab.md), applicable owning project | Real session/terminal evidence in approved environment |
| Incorrect literal selection or argument parsing | [L06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) | Validated boundaries and negative case regression |
| Cleanup or analyzer failure | [L07](../Labs/07-shellcheck-debugging-and-cleanup-lab.md) | Actual analyzer, reviewed status/ownership policy and exact recovery |
| Reproduction or documentation gap | Owning project and [Projects README](README.md) | Fresh equivalent runs, revised instructions and full evidence |

## 11. Mandatory versus optional improvements

An optional improvement can strengthen evidence but cannot change a required CLI, output schema, status contract or safety policy without explicit versioned approval. Never add arbitrary command dispatch, destructive rollback, privilege escalation, unsafe failure toggles or unbounded retries as an improvement. Consider portability or a broader problem only after the bounded version is verified. Do not claim production-grade security on the basis of these local exercises.

| Optional enhancement | Boundary |
|---|---|
| Additional safe negative tests | Use independent IDs outside the 94 original groups and preserve original required cases |
| Additional admitted Linux/Ubuntu VM/WSL verification | Record actual environment, versions and differences; never assume compatibility |
| Candidate ShellCheck for P01/P02 when available | Record real analyzer result; L07 mandatory prior gate remains separate; P03 A34 is mandatory |
| Extra architecture decision notes or readability refactoring | Preserve contract; rerun full suite on final candidate |
| Additional bounded automation of the test harness | Independent oracle remains separate; retain manual/live gates; no unreviewed writes |
| Additional portability comparison | Label Bash-specific behavior, do not promise POSIX compliance; use an admitted environment |
| Optional diagnostics listed by P01 | Only the approved synthetic test PATH or known safe failure sink where available, never real host modification |

The owning projects' required independent extensions are not optional. P03's A31 independent verifier and A34 live analyzer/trace are required. P02 live interactive preview/cancel/apply is required. P01 required post-root fault exercise and fresh independent creation are required. Additional proposed improvements are not substitutes for these. The project limits, fixture sizes, expected modes and time estimates are educational design choices; do not infer business or operational SLAs from them.

## 12. Final three-project decision and module handoff

### 12.1 Consolidated learner record (blank)

| Project | Candidate / evidence manifest | Passed groups / required | Score /20 | All gates? | Veto/pending | Verdict |
|---|---|---|---|---|---|---|
| P01 | | /28 | | | | |
| P02 | | /32 | | | | |
| P03 | | /34 | | | | |

The total of 94 groups is an inventory, not a combined percentage passing rule. Track actual completion and all subcases; a project with one failed or pending mandatory group is not complete even if 93 other groups across projects pass. Never average away a failed project, required live skill or safety veto. A learner may record a reviewed candidate with pending evidence, but cannot mark it Complete verified until all applicable requirements and the proposed threshold are met. Distinguish the project file's generation/freeze review from the learner's engineering implementation review. Completion of a teaching file is not a passing result for that file's exercises.

### 12.2 Final reviewer checklist

- [ ] Exact owning contract and candidate version confirmed for each project.
- [ ] Authorization, non-root admission, prerequisite and live evidence confirmed.
- [ ] All 28 + 32 + 34 mandatory case groups and every required subcase inspected; applicable conditional exceptions documented narrowly.
- [ ] Independent test plan and actual execution artifacts linked; expected, observed, illustrative and simulated evidence distinguished.
- [ ] Negative, boundary and fault cases, original data and sentinel preservation, prior run protection and resource recovery verified.
- [ ] Reproduction from fresh fixtures, exact expected outputs and appropriate allowed differences verified.
- [ ] Final script, documentation, architecture, environment and evidence manifest complete; prior failures retained and retests linked.
- [ ] Independent technical defense and owning extensions verified.
- [ ] Each project meets the proposed 16/20 threshold, correctness and safety/security each 2, all gates and no unresolved veto.
- [ ] Final reviewer identity/self-review, date, limitations and next actions recorded honestly.

When the three project assessments have been completed, return to the [module README](../README.md), [command cheat sheet](../command-cheat-sheet.md), [command recall and troubleshooting drills](../command-recall-and-troubleshooting-drills.md), [learning notes](../learning-notes.md), [mastery assessment](../mastery-assessment.md) and [practice questions](../practice-questions.md). These scheduled paths are valid in the original curriculum; if a supporting file has not yet been generated, its content remains pending. Do not fabricate its scoring or readiness requirements. The module-level assessment is separate from this 20-point per-project rubric. Reuse the project evidence and verified competency, not an unverified score or blind code copy, when progressing to later Linux system administration, data engineering, software engineering and AI/ML engineering work. The objective is independent, safe and reproducible engineering reasoning.
