# Completion Evidence — Learning Guide and Reusable Template

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Folder:** `00-Shared_Standards_and_Templates/`  
**Revision:** 1.0 — working candidate  
**Audience:** Beginner to advanced Python learner; use the depth appropriate to the current checkpoint.

## 1. Purpose and learning outcomes

Completion evidence is a structured record of what was attempted, what was actually observed, how the result was verified, and which learning objectives or engineering requirements the evidence supports. It answers a different question from a lesson (what to learn), an exercise specification (what to build), a test plan (what to check), an ADR (why a decision was made), and a code review (what problems a change contains). It connects those records without replacing them.

Imagine that you build a calculator. A screenshot showing the answer 10 proves very little: we do not know the inputs, the code used, whether the answer was manually entered, or whether other cases work. A stronger record identifies the exact operation, expected result calculated independently, source version, actual command, output, test cases, review findings and remaining limitations. If your goal is to implement a calculator independently, the record must additionally demonstrate your ability to write and explain it without prohibited assistance. A screenshot can supplement that evidence; it cannot replace it.

After studying and using this file, you should be able to:

- Identify observable objectives, requirements and acceptance criteria; link each claim to a suitable artifact or observation.
- Separate planned, illustrative, simulated and observed results from actual verification decisions.
- Record guided and independent work separately, including assistance, prerequisite readiness and unresolved gaps.
- Capture source identity, runtime, dependencies, inputs, procedure, expected versus actual behavior, test counts and exit status.
- Explain a defect, retain failing evidence, verify its correction and check regressions without weakening tests.
- Evaluate review, security, performance and reproducibility evidence at the appropriate level.
- Explain what your evidence proves, what it does not prove, and whether the governing completion gate has been met.

This guide provides a proposed shared-folder evidence convention, not an alternative stage completion policy. Follow the actual lesson, module and project acceptance requirements and stricter stage rules. A missing applicable policy must be resolved before claiming its gate passed. Reading this file or filling its fields is not itself proof of mastery.

## 2. Core concepts and prerequisites

### 2.1 What a trustworthy evidence record contains

| Concept | Meaning | Example |
|---|---|---|
| Learning objective (O-ID) | Observable capability you intend to demonstrate | Independently implement an inclusive comparison |
| Requirement (R-ID) | Behavior or constraint the work must satisfy | Flag a valid amount at or above 1000 |
| Acceptance criterion (AC-ID) | Observable condition for accepting a requirement or skill | Equality case returns the Boolean `True` |
| Test case (T-ID) | Specific setup, action and expected result | Input 1000, expect `True` |
| Oracle | Independent basis for the expected result | The stated inclusive rule, not the implementation's output |
| Artifact | Inspectable output or input of work | Source snapshot, test log, hand trace or review record |
| Traceability | Connection between requirement, implementation, check and evidence | R-01 → T-04 → RUN-02 → AC-01 |
| Provenance | Origin, identity and circumstances of a record | Learner's local run on a specified snapshot |
| Reproducibility | Ability to repeat the procedure under stated conditions | Same source, interpreter, fixture and command produce equivalent behavior |
| Residual limitation | What remains untested or uncertain | Only local synthetic data tested, not live behavior |
| Completion gate | Decision based on applicable mandatory checks | Module gate passes only when its actual criteria pass |

IDs are local to their specification or record. Use a qualified reference such as `EX-GUIDED-001@1.0/T-04` when several exercises use the same number. Keep the original IDs; use a mapping if earlier examples number cases differently. A requirement can need several tests, and a test can cover several requirements. Traceability is not a one-to-one counting exercise.

### 2.2 Separate activity, software verification and competency

These are independent dimensions, not a single progress percentage. Record them separately.

| Dimension | Suggested states | What supports a stronger claim |
|---|---|---|
| Learning material development | Not started / Draft / Reviewed candidate / Finalized / Frozen | Author-side content checks and applicable approval |
| Theoretical study | Not started / In progress / Studied | Actual reading, recall or notes; explanation assessed separately |
| Guided practice | Not run / Attempted / Completed with guidance | Learner's own guided execution and record of assistance |
| Independent coding | Not attempted / Attempted / Completed independently / Needs reassessment | New task, own implementation and permitted-assistance record |
| Software implementation | Not started / Partial / Implemented, unverified / Verified within scope | Identified revision and meaningful checks covering claimed behavior |
| Verification independence | Author self-check / Separate learner rerun / Peer or independent reviewer / Not established | Identity, role, method, test independence and scope of rerun |
| Competency | Undemonstrated / Partial or guided / Independently demonstrated within scope | Observable performance, explanation and independent variation |
| Gate and approval | Not evaluated / Blocked / Not passed / Passed; approval separately Pending or Approved | Governing policy and recorded decision authority |

A material author can verify a sample program without demonstrating that a learner can implement it. A learner can finish guided work without independently solving a new task. A peer can verify a program without proving the learner wrote it. Passing a local test suite is evidence for the tested behavior, not blanket verification of software or production readiness. Neither a commit nor a screenshot demonstrates authorship by itself.

### 2.3 Evidence classes and check statuses

Record evidence nature, environment and performer separately so that two valid labels do not conflict.

| Evidence nature | Use |
|---|---|
| Expected (planned) | Prediction made before execution; not an observation. |
| Observed | Actual command output, manual observation or measured result with provenance. |
| Simulated | Output produced by a simulation, mock or modeled scenario; specify whether actually executed or merely estimated. |
| Illustrative | Teaching example, sample record or hypothetical scenario; never a learner's accomplishment. |
| Documented | Claim supported by a relevant specification or official documentation, not a local runtime test. |
| Not run | No observation was made; expected result may exist, actual result does not. |

For example, an observed run using a mock API has nature `Observed`, environment `Simulated (mock API)`. An example can contain actual author observations while its learner fields remain illustrative. An estimate is not a measured benchmark. A manual dry run is observed human reasoning if actually performed; it is not a program run. Unknown provenance is not observed evidence until resolved.

Use the shared check outcomes from [README.md](README.md):

| Check status | Meaning |
|---|---|
| Pass | Executed or otherwise appropriately verified; criterion met within recorded scope. |
| Fail | Verified outcome contradicts the criterion. |
| Blocked | Missing access, prerequisite, environment, policy or other dependency prevents valid verification or decision. |
| Not run | Planned check not yet performed. |
| N/A | Inapplicable to this scope, with specific justification; not a substitute for a missing check. |

A required skip, unexplained deselection, missing artifact, unverified required review, or failed test cannot be silently counted as Pass. A pending approval is not a pass; a gate that has not been evaluated stays Not evaluated. Maintain separate status fields for each check, overall gate, implementation, competencies and approval. Do not convert one into another automatically.

### 2.4 Learn progressively

| Level | Prerequisites | Practice | Exit evidence |
|---|---|---|---|
| Beginner | Computer Fundamentals: files, terminal navigation, basic arithmetic and text editing; current Python lesson | Predict output or hand-trace a small expression; record actual observation and own explanation | Dated note or source snapshot and a correctly labeled result |
| Intermediate | Functions, validation, Git/environment setup in module 08 and testing in module 09 as taught | Record revision, exact command, test IDs, environment and a fixed defect; compare guided vs independent attempts | Reproducible test and review records plus independent variation |
| Advanced | Relevant design, quality, concurrency, performance and packaging modules | Version fixtures/dependencies; capture failure modes, baseline comparison, clean-environment rerun and residual risk | Traceable project acceptance record, independent defense and appropriate reproduction |

Do not require Git, CI, benchmarks, test frameworks or an external reviewer for an introductory paper exercise unless the governing task requires them. If a later task needs a prerequisite you have not learned, record Blocked and revisit it. Use the stage learning and prerequisite map, not the numeric order of directories alone.

## 3. Evidence collection and verification workflow

### 3.1 Before attempting the work: establish the acceptance contract

Read the objective and applicable gate. Use [coding-exercise-template.md](coding-exercise-template.md) for the task specification. Identify the learning objective, each mandatory requirement, evidence needed and allowed assistance. Define expected results from the requirements before running code. Preserve the original specification version; if a requirement changes, record the reason, authorization when needed, new version and affected evidence.

Check prerequisite readiness through a small demonstration rather than assuming it from attendance. For example, explain why 1000 is included in a `>= 1000` condition before implementing it. If your assessment is intended to be independent, record its no-solution or no-AI boundary before starting; choose a new variation not already solved in a tutorial. A mentor can give permitted hints during a guided task, but classify the work accordingly.

Use synthetic or authorized data, a local disposable workspace and the least permissions necessary. Do not start network, cloud, destructive or paid actions without the appropriate authorization. Establish the target, allowed resource budget and cleanup procedure for risk-bearing tasks.

### 3.2 Identify exactly what was tested

Before Git is taught, retain a dated snapshot of the relevant source and test files in your approved workspace. Record names, date and revision label. Later, for a Git repository, record the repository identity (safe local or authorized URL), branch if useful, full commit ID, working directory and whether source/test/config inputs differ from the commit. A Git commit identifies committed content, not uncommitted, untracked, ignored or external inputs.

After module 08, these read-only commands can help inspect a repository. Run from its root; inspect output locally before recording or sharing it:

```bash
git rev-parse HEAD
git status --porcelain=v1 --untracked-files=all
git diff --stat HEAD
```

If no commit exists, `git rev-parse HEAD` cannot identify one; record an actual local snapshot instead. An empty status output indicates no changes reported by that command, not that all runtime inputs are versioned. Inspect ignored configuration and external fixtures separately without revealing secrets. For a dirty tree, retain a safe snapshot of relevant tracked, untracked and necessary ignored inputs, or an approved sanitized patch plus the missing inputs. `git diff HEAD` does not include untracked files. Do not reset, clean, stash or commit merely to obtain a clean-looking evidence record. A digest can identify exact file bytes if a matching artifact is retained, but cannot prove who authored it, when it ran, or that it is secure.

Record the interpreter actually used, OS/architecture, relevant environment settings, dependency versions or lock/manifest references, fixture identities and data origin. For package tests distinguish the source checkout from an installed build. For notebooks record kernel/environment, cell execution order and a fresh-kernel rerun when relevant. For reproducible scripts specify working directory, input files and commands; avoid reliance on undocumented global state or local absolute paths. A dependency list alone does not recreate external services, hardware or a complete environment.

### 3.3 Capture actual observations without editing away failures

Record each run separately. Include an ID, timestamp/timezone, performer, source/test/fixture identity, command or exact manual procedure, expected behavior, stdout/stderr or appropriately redacted excerpts, exit status when applicable, results, artifacts and limitations. A shell exit status is a process result, not a correctness proof. Record it immediately after the command; running another command first can overwrite the value.

After testing instruction, for the sample in section 5, use a terminal in the local example workspace. These are alternative ways to capture an exit status, not commands to execute in every shell. Use the interpreter name configured for your system.

```bash
# Bash or another compatible POSIX shell
python -m unittest -v test_review_rule
printf 'exit=%s\n' "$?"
```

```powershell
# PowerShell
python -m unittest -v test_review_rule
$LASTEXITCODE
```

Capture stdout and stderr when needed; many test runners report on stderr even for successful runs. If storing logs, save both streams without accidentally substituting the status of a pipe, display command or wrapper. For example in Bash, `python -m unittest -v test_review_rule > run.log 2>&1` followed immediately by `printf 'exit=%s\n' "$?"` preserves the test process status; use a distinct filename for each run in a disposable folder. Inspect the log for expected collection and results. Do not rerun with a smaller selection just to turn failures green.

For manual evidence record who checked what, the precise inputs, the observed return/output/state, expected value and how it was derived. A predicted trace and a later actual trace belong in separate columns. Use logs as supporting artifacts rather than pasting every line into a progress tracker.

### 3.4 Verify test quality, not just a green result

Use [test-plan-and-edge-case-template.md](test-plan-and-edge-case-template.md) when available. For early exercises, a few explicit cases may be enough; for a project, plan relevant normal, boundary, empty, missing, malformed, invalid-type/value, exception and failure cases. Record any state preservation, cleanup or recovery requirement. Mark irrelevant categories N/A with a reason (for example, network timeout is inapplicable to a pure calculation). Do not invent tests for unsupported behavior instead of specifying the contract.

Record intended test IDs, collected/selected count if provided, executed count, passed/failed/errors/skipped and expected failures or unexpected passes where relevant. Counts depend on the runner: `unittest` counts test methods and can report multiple subtest failures; pytest counts collected items and can separately report deselections. Do not sum unlike units or infer all assertions ran just from method counts. A failed assertion may stop later checks within the same method. Record affected IDs individually where the requirement demands it.

In pytest, ordinary no-tests-collected status is 5. Other runners, versions or custom configurations may report it differently; inspect both collection and output. Even when an empty suite returns zero, it cannot support a required test claim. Check filters, filenames, paths, imports, skips and expected-failure settings; a passing test after deleting the critical assertion is not evidence for the original requirement. Coverage is a useful signal of executed code, not proof that the assertions were meaningful.

A test oracle should come from the contract, a hand-calculated result, independent implementation, or another justified source. The same faulty formula repeated in the test is not an independent oracle. Preserve agreed acceptance checks across remediation; if changing a genuine test error, review and justify it, record the original and new expectation, then revalidate. Use a protected new case or separate reviewer when the task requires independent assessment. Do not claim a public worked example is an unseen holdout.

### 3.5 Review, security, remediation and performance

Use [code-review-checklist.md](code-review-checklist.md) to record findings and [security-and-data-handling-checklist.md](security-and-data-handling-checklist.md) for applicable data and execution checks. Link the relevant finding IDs, impact, owner, status, correction revision and retest. An ADR's approval does not prove its implementation works; link [architecture-decision-record-template.md](architecture-decision-record-template.md) records to verification of their consequences and constraints.

Keep the original failed run. Explain the observed behavior, expected behavior, reproduction and root cause. Make a minimal justified correction, re-run the affected check and an appropriate regression suite. If the correction creates new risk, expand the checks and update the review. Do not erase the original evidence or report that all tests passed before a correction when they did not. Classify intentional teaching faults as controlled demonstrations rather than actual incidents in the user's project.

Redact passwords, tokens, private data, environment variable values, sensitive paths and customer content before sharing. Use synthetic fixtures and safe example identifiers. Avoid copying an entire environment dump, patch or raw log into a public document. Restrict access to necessary original evidence; preserve a record of redaction and where authorized verification is possible. If a secret is accidentally exposed, stop distribution, notify the owner and follow applicable revocation, rotation and incident procedures. Do not save the secret again as evidence. Record data origin, permission, retention and cleanup where applicable. Evidence can be confidential even if source code is public.

Only measure performance when a task requires it. Define the metric and unit (e.g. seconds for 10,000 records), workload, hardware/OS/runtime, baseline revision, candidate revision, warm-up/setup, repetition count, measurement tool and resource limits. Compare equivalent workloads and correctness, retain individual measurements or a summary with the chosen statistic and spread, and report confounders. A local microbenchmark is not a production latency guarantee. `timeit` can measure small snippets when taught; document setup and repeat conditions rather than extrapolating from a single timing. For small snippets, the best repeat can estimate a lower bound under the measured conditions; retain the other repeats rather than interpreting it as typical production latency. No speed target is assumed by this shared template.

### 3.6 Assess the learner and decide the gate

Ask the learner to explain the contract, predict a new case, explain a design choice and its trade-off, identify a defect, then implement or modify a small unseen variation without forbidden help. Evaluate only capabilities already taught. Record specific observed behavior; do not infer independent competence from generated code or a successful test command alone. A self-assessment is useful but not independent peer approval. If peer verification is required and unavailable, mark it Blocked rather than inventing a reviewer.

Trace each mandatory criterion to applicable evidence and status. Missing mandatory evidence, incorrect critical behavior, exposed credentials, unauthorized actions/data, material unresolved security findings, fabricated evidence, or inability to explain/modify one's own work when required block acceptance. Optional improvements may remain with an owner and follow-up only if allowed by the governing gate; they cannot waive mandatory requirements. Record remediation, reassessment scope and fresh results before changing the gate. A diagnostic score may guide revision, but does not override these blockers.

## 4. Copyable evidence templates

These two formats are proposed for this curriculum. Core fields must be answered for the chosen scope; conditional fields activate when relevant to the objective, risk or governing gate. Write N/A with a reason where a conditional item does not apply; write Not run or Blocked when it applies but is unfinished. Do not keep placeholders in a submitted record unless explicitly labeled as pending. Use links to canonical artifacts instead of duplicating large logs. Store actual evidence in your exercise/project workspace or existing learning record, not by overwriting this reusable file.

### 4.1 Minimal evidence record — first programs and hand traces

Copy the following for a small checkpoint. Do not require tests, Git or performance measurements before they are taught, unless the task explicitly requires them.

```markdown
# Completion evidence — [task and objective]
- Evidence ID / revision / date and timezone:
- Discipline / stage / category / module / lesson or exercise:
- Learner / performer / reviewer (or self-review):
- Objective and prerequisite readiness:
- Requirement and acceptance criterion (source and IDs):
- Activity state: theory / guided / independent / implementation / verification:
- Assistance allowed and actually used:
- Source or dated snapshot and input identity:
- Environment (interpreter/version/OS when executing code):
- Evidence nature / environment type / performer:
- Procedure or command and working directory:
- Expected result and independent basis:
- Actual observed result (or Not run):
- Exit status and test counts if applicable:
- Artifact or trace reference:
- Check status / relevant review and safety findings:
- Independent explanation or variation and result:
- Demonstrated / undemonstrated competence:
- Remaining gaps, corrective action, retest or reassessment:
- Governing gate status / approval / next action:
```

### 4.2 Comprehensive evidence record — module, project and capstone

Copy the full template for more complex work. Tables can be repeated per objective, run or artifact. Use project-local paths or approved restricted links. Keep original observations immutable in the record history; corrections can amend interpretation with date and rationale without falsifying the past.

```markdown
# EV-[ID] — [module/project/checkpoint and title]

## A. Identity and scope (core)
- Record revision / created and updated date/timezone:
- Discipline / stage / category / module / subcategory / exact file or project path:
- Learner / contributor / performer / reviewer role (self or independent) / approval authority:
- Task specification, version, objective IDs, acceptance criteria and gate reference:
- In-scope behavior / non-goals / required evidence / assumptions:
- Policy references and unresolved policy dependencies:

## B. Prerequisites and learning activity (core)
| Prerequisite and source | Required demonstration | Actual result / artifact | Status |
|---|---|---|---|
| [ID] | [check] | [observation] | [status] |

| Activity ID / objective | Theory, guided, independent or project | Required output | Actual activity and artifact | Assistance allowed/used | Activity state |
|---|---|---|---|---|---|
| [ID] | [type] | [output] | [reference] | [record] | [state] |

- Material design status, study status, guided completion and independent completion (separate):
- Implementation status / verification scope and independence:
- Project milestone or feature scope (conditional):

## C. Source, inputs and reproducibility (core; depth conditional)
- Repository or snapshot identity / source and test paths / revision:
- Git commit and working tree state, or dated non-Git snapshot:
- Staged/unstaged/untracked/ignored runtime inputs and safe patch/snapshot reference as needed:
- OS / architecture / Python executable and version / dependency manifest and versions:
- Tool versions, relevant configuration names and non-sensitive values, working directory:
- Fixture/dataset identity, version, origin, permission, seed and data class:
- Environment: local real / sandbox / simulated/mock / authorized external:
- Setup, exact commands or manual procedures, prerequisites and cleanup:
- Resource/time/spend boundary and authorization if relevant:

## D. Requirements and planned verification (core)
| Objective / requirement ID | Acceptance criterion ID and expected result | Test or manual check ID / oracle | Source or artifact path | Mandatory or conditional |
|---|---|---|---|---|
| [IDs] | [criterion] | [ID and independent basis] | [path] | [classification] |

- Relevant normal, boundary, empty, missing, invalid and failure cases; justified N/A:
- Intended test collection/scope and required independence:
- Test plan/version and protected test references (access-controlled where needed):

## E. Execution and manual verification (core; repeat per run)
- Run ID / date-time and timezone / performer / reviewer and independence:
- Source, test, fixture and environment identity (or references to C):
- Evidence nature / environment type / whether actually executed:
- Exact command or manual procedure / working directory:
- Expected result / actual observation / exit status (N/A for manual checks):
- Intended cases / collected, selected, executed and runner count units:
- Passed / failures / errors / skips / deselections / expected failures / unexpected passes (where reported):
- Actual output and artifact references / redaction / deviations / limitations:
- Run outcome and justification:

| Check ID / requirement | Input and expected | Actual observation / run ID | Status | Artifact / limitation |
|---|---|---|---|---|
| [ID] | [expected] | [actual or Not run] | [status] | [ref] |

## F. Review, security and corrective actions (core; depth conditional)
- Code review record / reviewer and scope / finding status:
- Security and data handling record / authorization / redaction / cleanup status:
- ADR decision and validation references if applicable:
| Finding ID / requirement | Severity / impact | Before evidence | Root cause | Corrective action / revision / owner | Retest and regression IDs | Status |
|---|---|---|---|---|---|---|
| [ID] | [impact] | [run] | [cause] | [action] | [run] | [status] |
- Residual limitations, unknowns and unresolved findings (including blocking status):

## G. Performance and operational evidence (conditional)
- Metric / unit / workload / baseline and candidate identity / correctness condition:
- Hardware, runtime, warm-up, setup, repetition and measurement method:
- Actual measurements or Not run / summary statistic and spread / artifact:
- Resource budget, failure/recovery/cleanup verification, limitations and comparability:

## H. Independent competency and reassessment (core)
- Allowed assistance / actual sources, prompts or tools used / scope of assistance:
- Independent task identity and permitted-assistance conditions / attempt before hints:
- Explain contract, code behavior, design decision and trade-off in own words:
- Predict novel case / independently modify or debug / verification evidence:
| Objective | Demonstration required | Actual observable behavior and artifact | Independence | Competency state |
|---|---|---|---|---|
| [ID] | [task] | [actual or Not run] | [scope] | [state] |
- Learning gaps / revision plan / owner / reassessment criteria and results:

## I. Artifact index and traceability (core)
| Artifact ID | Type, path or safe link | Source/run ID, version or digest | Access/redaction/retention | What it supports |
|---|---|---|---|---|
| [ID] | [ref] | [identity] | [policy] | [claim] |
| Requirement / criterion | Implementation ref | Check and run IDs | Review/defect closure | Status and remaining limitation |
|---|---|---|---|---|
| [IDs] | [ref] | [IDs] | [IDs] | [status] |

## J. Completion and approval (core)
- Governing module/project/stage gate and applicable criteria version:
- Mandatory checks passed / failed / blocked / not run; justified N/A:
- Gate status and rationale / unresolved blockers / allowed non-blocking follow-ups:
- Learning and competency status (separate from software and material design):
- Approval status / authority / actual decision date and evidence (or Pending):
- Reassessment status / next action / progress tracker reference:
- Record history (revision, change, reason, date and revalidation):
```

The first row in each table is a placeholder, not a completed result. Delete unused placeholder rows after recording justified applicability. Avoid making broad claims such as “all objectives complete” without enumerating the required scope. Do not invent an approver or use an author-side review as independent sign-off. The full template is not a machine-validated audit schema; later disciplines may define stricter evidence manifests, release controls and automated validation.

## 5. Worked example — record a threshold defect and its correction

### 5.1 Setup and scope

This is a guided evidence-collection exercise reusing the actual specification and public tests from [coding-exercise-template.md](coding-exercise-template.md), section 5. No new exercise implementation is required. Copy its two Python blocks (`review_rule.py` and `test_review_rule.py`) into a disposable local folder. This task uses synthetic integers, standard-library `unittest`, no network, no secrets and no paid service. The optional empty-pytest demonstration below applies only if pytest is already available in the approved learning environment. No installation is necessary.

The example's actual author-side runs illustrate how to record verification evidence. They are not your run results, peer approval, or evidence that you completed any activity. Repeat the procedure yourself and retain your own evidence. The earlier roadmap uses T-03 as the equality example; the expanded File 04 matrix assigns T-03 to 999 and T-04 to 1000. Here all test IDs refer specifically to `EX-GUIDED-001@1.0` in File 04; no source IDs are changed. Its R-01 requires `False` below 1000 and `True` at or above it, R-02 rejects negatives, R-03 rejects other types, R-04 forbids I/O or mutable state, and R-05 requires the argument.

Use the minimal record for the first run, then practice the comprehensive format as follows:

1. Predict 999, 1000 and 1001 from the contract. The expected values are `False`, `True`, `True`.
2. In the disposable copy only, deliberately change the final comparison from `>=` to `>`. Preserve the faulty source and original test file as a named snapshot. This is a controlled defect, not a claim about an existing real project.
3. Run `python -m unittest -v test_review_rule`. Capture the actual output, exit status and failing IDs before correcting anything.
4. Restore `>=`. Retain a second source snapshot and the same unmodified tests. Re-run the identical command and compare.
5. Create a separate empty subfolder named `empty` in the disposable workspace. Run `python -m unittest discover -s empty`. If approved pytest is already installed, optionally run `python -m pytest -q empty`. Record that zero cases support no mandatory test claim. Do not infer the exit code on your environment from this example.
6. Record review findings, traceability, scope limits and pending independent mastery. Remove the temporary practice workspace only after retaining the authorized evidence you need. Do not modify an existing project or remove its tests.

### 5.2 Completed illustrative evidence record

**Identity:** EV-DEMO-005; author-side session dated 9 December 2026 (IST; exact per-run timestamp not captured); example specification EX-GUIDED-001@1.0; discipline and stage as in this file; category `C01-Programming and Computational Thinking Foundations/`; modules `03-Control-Flow-and-Iteration/` and `04-Functions-Scope-and-Functional-Programming/`, with validation and test verification after modules 06 and 09. Performer: curriculum author-side automated execution. Reviewer: author-side self-check. Learner: no learner assessment conducted. Approval: Pending. Objective O-03: derive independent expected cases, trace and detect a boundary regression (see File 04). Prerequisites for learner use: comparisons, Boolean values, functions, exception behavior and test instruction; learner readiness Not run. Material development: reviewed candidate. Learner theory/guided/independent activity: not evidenced. Software: synthetic sample verified within the observed run scope only; no full project implemented by this demonstration.

**Environment and provenance:** Python 3.13.5, Linux x86_64, standard-library unittest; pytest 9.0.2 for optional empty-target comparison, external pytest plugin autoload disabled. Python bytecode writing disabled during these runs; temporary bytecode caches cleared between revisions. Local temporary workspace, no Git repository, no project-specific external dependencies for the six unittest methods.

The code/test artifacts are reproducible from File 04's two blocks with the specified one-line mutation. These are temporary, non-Git snapshots, not repository commits. File byte digests and sanitized output summaries identify the observed versions. The original temporary run directory was not retained, so exact historical raw log reproduction from that directory is unavailable; a new local execution is possible from the recorded source and command. The actual run observations below were produced by the author-side environment, not merely expected results.

| Snapshot | SHA-256 of UTF-8 source with final newline |
|---|---|
| S-BAD: `review_rule.py` with `>` | `2ae36236cf3af146c899cf9d8fe534b52963c8c97648c1193e794a40db532a10` |
| S-FIX: `review_rule.py` with `>=` | `a39859f17b1e9cc06e4e768edad0d50a73823bbc6874ba086d173113f5d4530f` |
| S-TEST: unchanged `test_review_rule.py` | `72f08fa11dc047574961cd3f5cab9bd7d1025bb83c216c189bcb1e3717e80fcb` |

### 5.3 Run results and evidence classification

All four runs are observed author-side executions on local synthetic inputs. The first two use the same test file. The last two intentionally target an empty directory, not the real suite. Expected outcomes were defined from the example contract and test scope; actual output summaries follow. Time and exit code are not performance benchmarks.

| Run ID | Command / snapshot | Expected | Actual summary | Exit | Assessment |
|---|---|---|---|---:|---|
| RUN-01 | `python -m unittest -v test_review_rule` / S-BAD | Equality check detects defect | 6 methods, 3 reported failures, no reported skips/errors | 1 | Software criterion Fail; defect-detection activity succeeded |
| RUN-02 | Same command / S-FIX | All six intended methods pass | 6 methods, all OK; no reported skips/errors | 0 | Scoped test Pass |
| RUN-03 | `python -m unittest discover -s empty` / S-FIX | 0 discovered tests | `Ran 0 tests` / `NO TESTS RAN` | 5 | No evidence of required software tests; gate cannot pass on this run |
| RUN-04 | `python -m pytest -q empty` / S-FIX | 0 collected tests | `no tests ran` | 5 | Same; no required test evidence |

RUN-01 failed `test_valid_amounts` at amount 1000, `test_repeatability`, and `test_no_print`; the last two stopped at the first failed Boolean assertion, so they cannot establish repeatability or empty streams for that revision. RUN-02 exercised the intended six methods again. Public test IDs T-01–T-15 are the planned matrix rows, not 15 separately counted `unittest` methods. No hidden tests, external service, peer reviewer or full project acceptance was exercised. Actual per-case behavior is inferred only to the extent supported by assertions that ran. Source inspection of S-FIX also shows no external calls or mutable state; stream capture alone would not prove absence of every kind of I/O.

| Check ID | Independent expectation | RUN-01 observation/status | RUN-02 observation/status |
|---|---|---|---|
| T-01 / R-01 | 0 → `False` | No reported subtest failure / Pass within case scope | Pass |
| T-02 / R-01 | 500 → `False` | No reported subtest failure / Pass within case scope | Pass |
| T-03 / R-01 | 999 → `False` | No reported subtest failure / Pass within case scope | Pass |
| T-04 / R-01 | 1000 → `True` | `False is not True` / Fail | Pass |
| T-05 / R-01 | 1001 → `True` | No reported subtest failure / Pass within case scope | Pass |
| T-06 / R-02 | -1 → `ValueError` | Method OK | Pass |
| T-07–T-12 / R-03 | invalid types → `TypeError` | Method OK | Pass |
| T-13 / R-04 | repeatability sequence | First assertion failed; remaining sequence Not run | Pass |
| T-14 / R-04 | no captured stream output | Boolean assertion failed before stream assertions; output checks Not run | Pass (Python stream scope) |
| T-15 / R-05 | omitted argument → `TypeError` | Method OK | Pass |

**Finding F-01:** boundary condition excludes equality. Requirement R-01, check T-04. Root cause: exclusive `>` instead of inclusive `>=`. Before evidence RUN-01; correction S-FIX; affected and regression evidence RUN-02; closed within the synthetic demonstration. **Finding F-02:** zero-test discovery does not establish verification. RUN-03 and RUN-04 show the empty target; select the original named suite, retain its intended collection and verify RUN-02. This is a teaching drill, not an actual defect in File 04's original suite.

**Review and safety:** local synthetic values only, no network, no paid service. The sample's type, range and comparison code and unchanged public test suite were inspected; this is author-side review, not full independent security approval. No file I/O failure, service integration, persistence or concurrency is required by this pure function. Performance measurements N/A for the example because no performance criterion was specified. No real customer or project data was used. No claim of a completed security checklist for a future project.

**Manual verification:** the predicted truth table above follows the inclusive contract; no separate learner manual trace or assessment has been performed. Automated assertions provide the recorded execution evidence. **Assistance:** known guided solution reused; independent authorship not assessed. **Competencies:** independent learner explanation, unseen implementation, debugging and test design remain Undemonstrated. **Gate:** author-side synthetic regression check Pass; learner/module completion Not evaluated (applicable governance also not verified); approval Pending. **Next action:** learner completes a distinct independent task, records own observations, remediates gaps and evaluates the applicable gate. Do not copy the example's success into a progress tracker as your own.

## 6. Curriculum and project integration

Use the actual project brief and module `completion-gate.md` where present. The following applications are derived from the original tree and are recommended illustrations, not additional required projects or substitute policies.

| Original category | Evidence focus |
|---|---|
| `C01-Programming and Computational Thinking Foundations/` | Modules 01–05: dry runs, type and control-flow behavior, independent small functions and basic collection semantics; predict, execute and explain. |
| `C02-Practical Python and Data Processing/` | Modules 06, 07, 14, 15, 25: error contracts, file/CLI results, dates and encodings, synthetic data fixtures, notebook reproduction and safe cleanup. |
| `C03-Object-Oriented and Advanced Python Programming/` | Modules 10–13: object state and invariants, type versus runtime checks, iterator lifecycle and protocol contracts. |
| `C04-Software Design, Architecture and Package Engineering/` | Modules 08, 16, 22, 23: source revision, reproducible environment, ADR validation, import/build smoke tests and behavior-preserving refactors. |
| `C05-Software Quality, Security and Production Engineering/` | Modules 09, 17, 18, 20: independent test oracle, negative security checks, error and recovery evidence, regression and CI scope. |
| `C06-Concurrency, Parallelism and Performance Engineering/` | Modules 19, 21: bounded workloads, cancellation and timeout evidence, reproducible measurements and correctness-matched baseline comparisons. |
| `C07-Advanced Python Language and Runtime Engineering/` | Modules 24, 26, 27: compatibility, runtime-specific observations, safe dynamic features and constraints on generalization. |

### Stage-level projects

These ten project directories belong to `C01-Programming and Computational Thinking Foundations/00-Stage-1-Overview/Projects/`. Use the existing artifacts, not new competing mandatory records. Each row is an example of appropriate evidence for a feature after prerequisites.

| Original project folder | Suggested evidence |
|---|---|
| `01-personal-expense-ledger-cli/` | Acceptance criteria, independent arithmetic expectations, invalid input and persistence round-trip, exact money representation ADR. |
| `02-log-investigation-and-reliability-cli/` | Synthetic logs, known expected parse/filter output, malformed data handling and redacted diagnostic evidence. |
| `03-data-quality-and-transformation-pipeline/` | Versioned data fixture and contract, hand-derived expected rows, failure and repeated-run checks, runbook reproduction. |
| `04-rule-based-risk-review-engine/` | Versioned synthetic rules, threshold and precedence checks, golden decisions, error behavior and review closure. |
| `05-inventory-management-system/` | State invariant, failed update without unintended mutation, storage and service tests. |
| `06-reusable-python-validation-library/` | Public API contract, invalid-input cases, isolated build/install/import checks and dependency identity. |
| `07-concurrent-api-data-collector/` | Local mock API, bounded concurrency and cancellation, timeout and cleanup, simulated versus live distinction. |
| `08-streaming-log-processing-toolkit/` | Synthetic input size and origin, lazy-consumption correctness, resource/throughput benchmark if required and limitations. |
| `09-plugin-based-task-execution-engine/` | Trusted local plugin fixture, rejected unknown/unapproved plugins, error isolation and integration checks. |
| `10-production-python-application/` | Acceptance criteria, reproducible release artifact, regression and security checks, recovery and performance evidence as required, independent defense. |

The capstone tree includes `benchmark-report.md`, `release-checklist.md` and `security-review.md`. Reference their actual versions where applicable. Keep project `acceptance-criteria.md`, `learning-notes.md`, tests and architecture decisions as canonical records where present. Link their IDs and artifacts instead of copying them into completion evidence. A capstone evidence record is not an assertion that the application was deployed, used by real customers or independently certified.

### Governance and shared artifact navigation

Use the [folder README](README.md) to select appropriate artifacts, [lesson-template.md](lesson-template.md) for measurable learning objectives, [project-readme-template.md](project-readme-template.md) for reproducible project instructions, and the other shared standards already referenced in this guide. These links correspond to the original project tree; some future files may not yet be authored.

The stage overview contains the authoritative policy locations below. If their bodies are unavailable, use this guide for practice but do not claim their formal gate passed.

- [prerequisite-and-learning-sequence.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md): sequence and admission.
- [progress-tracker.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md): concise progress record linked to evidence.
- [ai-assisted-coding-verification-rules.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md): applicable assistance and verification rules.
- [project-acceptance-and-evidence-standard.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md): governing project evidence requirements.
- [source-and-version-register.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md): source and tool identity.
- [stage-completion-gates.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md): stage acceptance decision.

### Transfer to professional engineering

The same reasoning transfers to software and backend engineering (API contracts and regression evidence), data engineering (dataset lineage, data quality and reconciliation), DevOps/SRE (release identity, incident and rollback results), ML/MLOps (dataset/model versions, evaluation metrics and reproducibility), AI infrastructure (quality-matched latency, throughput and cost), and AI engineering (provider/model versions, task success, negative tests, permissions and failure recovery). These domains have their own detailed metrics, governance and release criteria. A small Python record establishes the evidence habit, not competence in those specialist domains. Stage 2 DSA owns formal proof, complexity, differential testing and benchmark-specific standards; use the corresponding Stage 2 artifacts when you reach them.

## 7. Independent practice, assessment and mastery

### 7.1 Evidence audit — no solution supplied

Two fictional reports concern the same required threshold behavior. Report A says “All tests passed; project complete” with a screenshot of a green icon, no test IDs, revision, actual collection or commands. Report B identifies a local snapshot, test file, threshold contract, exact command and output showing that the equality check failed. Its reviewer is the implementer, and its other required cases have not yet been run.

Without copying the worked example's conclusion, independently answer: Which report supports the stronger specific engineering claim and why? What claim can neither report establish? Which requirements remain blocked? What evidence would you request? What would a valid correction and regression run need to demonstrate? Record your reasoning and distinguish the quality of the evidence from the success of the software.

### 7.2 Practical independent assessment

After the relevant prerequisites, choose an unsolved small specification supplied by the current module or the independent range-classification task in File 04, section 6. Do not request a complete implementation or debugging solution during the independent attempt. Before execution, record allowed assistance, expected results from the contract and planned negative checks. Implement yourself, retain a source snapshot, run the checks and explain the actual behavior. If you discover a defect, retain the initial failure, make a justified fix, re-run relevant and regression checks, then document the result. If no defect occurs, ask a mentor for a safe new faulty variant in a disposable copy; do not fabricate a failure or compromise original tests. The independent result is not supplied here.

Next, explain one significant implementation choice and alternative, predict an unseen boundary or input variant and modify your solution to satisfy a new requirement supplied by a mentor or module. Where a reviewer is required, have them independently inspect or reproduce the relevant evidence; keep their role and actual comments distinct from your self-check. Do not claim independent peer verification if you work alone.

### 7.3 Acceptance and mastery checklist

Use the shared roadmap's diagnostic levels: 0 = missing or not demonstrable; 1 = partial or guided; 2 = independently demonstrated with evidence. Assess only taught, applicable skills; justify N/A. The scoring convention is a proposed diagnostic, not an automatic completion threshold. Record actual artifacts and reassessment outcomes.

| Dimension | Observable behavior for 2 |
|---|---|
| Evidence integrity | Distinguish observation, expected behavior, simulation, illustration and Not run; never fabricate or hide failure. |
| Traceability | Follow at least one objective and requirement through source, test, run and gate using consistent qualified IDs. |
| Reproducibility | Another permitted run or exact procedure reproduces the relevant result with identified inputs and environment. |
| Verification | Detect an incorrect result or missing test; preserve the original and confirm correction and regression without weakening the suite. |
| Review and safety | Explain a relevant finding, demonstrate remediation, protect secrets and avoid unsafe execution. |
| Independent competency | Explain and independently solve or modify an unseen task; disclose all permitted help. |
| Gate reasoning | Identify mandatory unresolved items, avoid false approval, state limitations and specify remediation/reassessment. |

Before claiming completion, verify every governing mandatory requirement, record reviewer/approval authority as applicable, and link actual evidence. A 2 on one dimension does not erase a failure elsewhere. If evidence is missing, assign the appropriate status, revisit the prerequisite or task, repeat the assessment and retain both records. Never change your progress status just because a template has been designed or a guided example was run by someone else.

## 8. Common mistakes and maintenance

| Mistake | Corrective approach |
|---|---|
| Copy a tutorial output into a personal evidence record | Label it illustrative; execute your own task and record your actual result. |
| Report only a successful run after a fix | Preserve failure, correction revision and regression results. |
| Claim all cases ran because a runner returned 0 | Inspect actual collection, intended case IDs, failures/skips and assertions. |
| Link only a commit when the working tree is modified | Record dirty state and safe relevant snapshots, including nontracked inputs. |
| Treat an AI explanation as proof of understanding | Demonstrate an unseen task, independent explanation and modification. |
| Count mock results as live production evidence | Label environment and execution nature separately; constrain claims. |
| Compare timings across different workloads without qualification | Use matched baseline, correctness, environment, units and repeat conditions. |
| Upload raw logs or full environment variables | Inspect, sanitize and restrict access; follow incident procedures if exposure occurs. |
| Give an unknown reviewer an approval label | Record self-review or Pending; obtain required actual approval. |
| Use N/A to hide missing mandatory checks | Mark Not run or Blocked; resolve the dependency or failure. |
| Freeze evidence as a substitute for revalidation | Preserve past observations and append superseding evidence after relevant changes. |

When updating an evidence record, document what changed, why, who performed or reviewed it and which earlier observations still apply. Changes to source, tests, fixtures, requirements, dependencies or environments may invalidate previous acceptance; evaluate affected checks and rerun as needed. Keep original artifacts accessible only as permitted by data policy. Update the progress tracker with the current scoped decision and canonical evidence reference, not a duplicated or inflated record. Apply the actual stage gate and change control rules whenever they are available.
