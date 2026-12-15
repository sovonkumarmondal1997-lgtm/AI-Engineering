# Module 24 — Completion Gate: Modern Python Language Features and Version Compatibility

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `24-Modern-Python-Language-Features-and-Version-Compatibility/`  
**File:** `completion-gate.md` (module root)  
**Schedule:** Category 10/44; module 10/11.  
**Assessment type:** Independent competency demonstration, reproducible practical evidence and engineering defence.  
**Initial learner outcome:** Not assessed.

> This is a competency gate, not another theoretical lesson, an answer key or a release certificate. Every result must come from your own assessment or a reviewer-observed reproduction. The proposed criteria below implement the module roadmap and project specification; approved shared standards and stage governance take precedence when available. Missing mandatory evidence must remain open.

## 1. Purpose and completion boundaries

The module is complete only when you can independently use modern Python features within a declared support policy, diagnose compatibility failures at the correct layer, preserve a consumer contract through a runtime and dependency migration, and defend the resulting evidence. Merely reading six files, reproducing a provided example, running generated code, or collecting a successful test count is not sufficient.

Keep three decisions separate:

| Decision | Question | Evidence owner |
|---|---|---|
| Curriculum readiness | Are the instructional documents reviewed, finalized and frozen under their authoring process? | Curriculum reviewer |
| Learner mastery | Can you explain, implement, debug and reproduce all applicable competencies independently? | Learner and independent reviewer |
| Project release qualification | Are the required runtime and library configurations verified for the specific final artifacts and contracts? | Project verification reviewer |

A good conceptual assessment is valuable even if a target runtime is unavailable. Record it as partial learning progress; it cannot establish complete project qualification or formal module completion. A project release decision in this assignment applies only to the synthetic learning fixture, not to a real production environment. The curriculum's own freeze requirements are tracked separately from your project and learning evidence.

## 2. Entry requirements and assessment sequence

Use the [module README](README.md) for entry diagnostics, environment setup and study order. Verify applicable earlier prerequisites, especially Modules 08 (packages and environments), 09 (regression tests), 16 (public API contracts), 20 (matrix testing), 21 (performance measurement) and initial 22 (distribution artifacts). The roadmap also relies on functions, formatting, validation, exception handling, CLI behavior, explicit encoding and safe local execution. A deficiency in a prerequisite is a remediation task, not evidence that a later competency is demonstrated.

| Phase | Required activity | Record |
|---|---|---|
| G0 | Complete prerequisite diagnostics and record scope and tooling availability | Entry checklist, approved environment identity, unresolved gaps |
| G1 | Attempt every numbered lesson's assessment and required practical exercises | Six lesson evidence records, predictions and correction history |
| G2 | Attempt [practice questions](practice-questions.md) independently | Initial responses, subsequent feedback, corrected reattempts |
| G3 | Independently implement the [integrated project](Projects/01-python-version-migration-and-compatibility-check.md) using the [project guide](Projects/README.md) | Baseline, candidate, tests, artifacts, matrices and milestones |
| G4 | Reproduce results, perform independent no-AI change/debugging and technical defence | Held-out tests, failure/fix/restoration logs and reviewer record |
| G5 | Review all mandatory gates, score the proposed rubric and resolve outstanding findings | Signed or acknowledged decision, limitations and next actions |

G2 is a forward curriculum dependency until the practice-question document is available; do not substitute a self-invented passing grade. You can prepare evidence for other phases in the interim, but leave formal assessment pending. Record initial closed-notes answers before consulting answer guides. Follow the practice-question file's assessment instructions when delivered; this gate does not introduce a conflicting question count or pass mark.

### 2.1 Assessment conditions

- Conceptual and prediction assessments: closed notes, no AI, no running code before recording a prediction. Explain the mechanism and your confidence, then execute a minimal specimen and compare. Preserve the first answer even when wrong.
- Practical assessment: official docs and local help are allowed for API details after the first independent design. Independently design test oracles, implement candidate changes, create holdouts and diagnose failures. Record references and tooling used.
- Independent defence: no AI, no copying a solution or rehearsed explanation from an author-generated implementation. Explain your own code; make a small unseen change or investigate a reviewer-selected failure in an owned disposable workspace. Explain expected versus actual results before modifying anything.
- Review phase: AI may assist with critique after independent implementation, but every proposed change must be inspected, tested and attributed. The reviewer must be able to trace evidence to the actual artifact and runtime. Self-review is not independent peer review.
- No mandatory time limit is imposed by the roadmap. The module's 16–26 hour core study estimate is not a competence score or deadline. Work in bounded sessions and record time separately if useful.

### 2.2 Scope of mandatory and optional work

| Scope | Requirement |
|---|---|
| Core lesson knowledge and practical checks | All applicable required checks from 24.01–06, including the lessons' own assessments, independent exercises and evidence |
| Lesson 24.01 and 24.04 modern-string tasks | Preserve real 3.14 template inspection, restricted renderer and modern adapter test requirements as specified in those lessons. If unavailable, mark the relevant check blocked; do not convert it into a baseline pass. |
| Required project environments | Actual conventional GIL-enabled CPython 3.13 baseline on Linux and Windows x86-64; candidate on actual 3.13 and 3.14 on both platforms |
| Evaluation environments | CPython 3.15 Linux/Windows; record evaluation evidence or limitations, not required support; triage any failure that reveals a required-contract defect |
| Project-only t-string experiment | Optional isolated demo outside installed common source and required test discovery; does not replace lesson-level required modern-string evidence |
| Optional build and native investigations | Free-threaded builds, alternative implementations and native backend experiments where marked optional in the relevant lesson; native ABI awareness is mandatory even without a native-extension build |
| Automation | Required independent workflow design and verified actual matrix; hosted CI or local runner plus CI job specification as allowed by File 07. Nox/tox optional, not required installations. |

An optional exercise may be recorded as not attempted or blocked with a reason, without claiming demonstrated execution. A required exercise may not be waived just because another optional activity passed. Any proposed change to the required support policy, assessment scope or acceptance thresholds must be explicitly reviewed under applicable governance, not made retrospectively to hide a failed row. Until approval, retain the original requirements.

## 3. Theoretical and practical competency verification

Use these IDs in your evidence ledger. They organize, not replace, the full lesson checklists. Every row is mandatory at the stated scope. To mark a row demonstrated, explain the concept correctly without assistance, produce the indicated independent evidence and resolve every critical misconception. Do not rely on a copied guided example as the only practical evidence.

| ID / owning lesson | Required understanding | Independent demonstration and acceptance |
|---|---|---|
| K01 / 24.01 | Ordinary strings, f-strings, dollar templates and t-strings; expression evaluation, conversion, formatting and escaping | Predict and explain a new formatting specimen involving conversion, nested format or evaluation order; verify against actual output; choose a representation justified by an output contract. |
| K02 / 24.01 | AST, parsing, compilation and execution; static segments, interpolation values, rendering and output-context safety | Inspect actual f-string AST; explain t-string attributes and renderer boundary; demonstrate restricted text-node renderer on actual 3.14 as specified. Test escaping/unsupported fields and explain SQL parameter binding versus interpolation. |
| K03 / 24.02 | Warnings versus logging/exceptions, categories, ordered filters, defaults, repeat handling and escalation | Predict a scoped filter experiment; run default/always/error policy cases and verify category/message/count. Show unexpected warning remains visible or fails strict test. |
| K04 / 24.02 | Caller attribution, legacy API evolution, PEP 387 versus local policy, PEP 702 and context-aware warning limitations | Independently write an old/new API warning contract test, including external caller location and strict behavior; justify a deprecation interval and scope. Explain concurrency/version differences without unsupported execution claims. |
| K05 / 24.03 | Release lifecycle, pre-release versus final, security-only and end-of-life, version ordering and implementations | Produce a dated authoritative upstream release table; inspect actual runtime; compare structured versions; explain why identical minor versions can have different builds and why upstream status is not product support. |
| K06 / 24.03 | Supported-release policy versus evidence, minimum and maximum verified versions and exclusions | Independently justify retained source, target, evaluation and excluded rows; compute coverage for the actual evidence; explain one missing row without treating it as compatible or incompatible. |
| K07 / 24.04 | Parser rejection versus runtime guards, compiler checks and historical AST grammar approximation | Produce a real 3.13 syntax-negative specimen and compatible common-source compile check. Explain why a false guard cannot hide unsupported syntax, and why a grammar probe does not reproduce an older interpreter. |
| K08 / 24.04 | Capability detection, optional imports, native/fallback contracts and source isolation | Independently handle a genuine missing optional module without hiding a broken transitive import; exercise both paths under their contracts; retain actual modern-adapter tests and distinguish simulated branch from runtime evidence. |
| K09 / 24.05 | Distribution metadata, `Requires-Python`, dependency constraints, markers, extras, transitive resolution and locks | Explain a local dependency conflict from metadata; build/install approved wheels under a hash-pinned lock, verify negative conflict/hash cases and show installed dependency consistency. |
| K10 / 24.05 | Wheel tags, native ABI, architecture, platform, interpreter build and runtime GIL state | Identify actual supported tags/build and reason about at least one compatible and one incompatible hypothetical native artifact. Explain why pure-wheel eligibility, import success and native parity do not prove complete compatibility. |
| K11 / 24.06 | Regression-first migration, characterization, contracts, deprecation-driven change, data and serialization compatibility | Record immutable original test and fixture hashes; independently make a narrow migration, preserve expected results/errors and CLI/UTF-8/UTC output; identify authorized changes only. |
| K12 / 24.06 | Dependency upgrades, actual multi-version tests, automation, performance, release and rollback | Execute available real rows, diagnose one migration failure, measure bounded comparable workload, rehearse restoration and produce justified release/hold decision. Retain mandatory missing evidence as open. |
| K13 / integrated project | Independently implement the required public API, dependency migration and compatibility test suite | Complete all eight milestones and FR1–FR10 in File 07; meet M24-A1–A8, independent holdouts and mandatory matrix. |
| K14 / cross-cutting | Reproducibility, secure execution, evidence integrity and independent reasoning | Reproduce from preserved revision/artifact/lock/test records; independently explain and correct a failing test; verify actual test count, scope and no hidden skips; attach sanitized raw evidence. |

### 3.1 Lesson-level evidence checkpoints

Use the original learning files' precise requirements. A module reviewer should check the following summary **and** the source checklist, not choose whichever is shorter.

| Lesson | Source checklist and required evidence |
|---|---|
| [24.01 — f-string internals and template strings](SC01-Modern-String-Features-and-Deprecation-Awareness/01-f-string-internals-and-template-strings.md) | §17.1; guided 3.13 lab, Exercises A–C and E baseline, real 3.14 renderer and Exercise D, actual AST and security cases, benchmark method, red/green and defence. Proposed conceptual target 10/12 with corrected missed answers. |
| [24.02 — warnings and deprecations](SC01-Modern-String-Features-and-Deprecation-Awareness/02-the-warnings-module-and-deprecations.md) | §17.1; baseline experiments, caller attribution, scoped strict warning controls, migration and restored tests, Exercises A–D, PEP and version-specific explanation. |
| [24.03 — release matrix](SC02-Version-Feature-and-Runtime-Compatibility/03-python-version-differences-and-supported-release-matrix.md) | §16 lesson-level checklist; dated source snapshot or explicitly historical source, runtime identity, feature probes, policy test mutation/restoration, all independent exercises and ADR. |
| [24.04 — syntax and feature checks](SC02-Version-Feature-and-Runtime-Compatibility/04-feature-availability-and-version-specific-syntax-checks.md) | §16.4; grammar/compiler distinction, syntax rejection, native/fallback and isolated modern adapter, independent Exercises A–D and actual interpreter matrix. |
| [24.05 — runtime and library matrix](SC02-Version-Feature-and-Runtime-Compatibility/05-supported-runtime-and-library-compatibility-matrix.md) | §15.1; metadata, markers, clean lock/install/tests, resolver and native-awareness investigations, Exercises A–D and independent modification; proposed 80% learning target plus mandatory gates. |
| [24.06 — migration and backward compatibility](SC03-Migration-and-Backward-Compatibility-Testing/06-migration-with-deprecation-tests-and-backward-compatibility.md) | §15.3–15.4; baseline integrity, migration warning/data/dependency evidence, performance, mutation/recovery, Exercises A–D and defence; proposed local target 15/18, each dimension ≥2, no critical issue. |

The lesson targets are local formative measures, not points to add to the module rubric. Report each result separately. Correct missed conceptual explanations and reattempt the relevant practical task with new inputs. Where source lesson criteria differ in detail, apply their exact scope and record any unresolved discrepancy rather than inventing a replacement.

## 4. Integrated project acceptance gates

The authority for the application is File 07 §2 (FR1–FR10 and non-functional constraints), §6.2 (T01–T26), §14.1 (M24-A1–A8) and §15 (defence and rubric). Do not solve a different project and claim equivalence. This gate adds no new product features.

| Mandatory ID | Verification and minimum evidence | Reject or block when |
|---|---|---|
| M24-A1 | Actual 3.13 baseline on both required platforms, before migration changes; immutable baseline commit, original tests and fixtures, original wheel/lock hashes, known warning and exact installed identity | Baseline reconstructed after changes without provenance, missing baseline platform or incomplete warning inventory |
| M24-A2 | Old/new agreed normal, empty, negative, boundary and invalid cases; exact errors, signature and keyword contract, no input mutation; unchanged shared tests plus independent modern API tests on all required candidate rows | Shared tests altered to fit implementation, unexpected behavior, only modern call tested, or missing required source/target row |
| M24-A3 | Intentional legacy warning exact category/message/count and actionable caller; warning before validation including invalid calls; strict candidate/CLI paths, unrelated warnings not hidden; old UTC API removed | Missing or misattributed warning, blanket suppression, unintended warning or undocumented warning-as-error behavior |
| M24-A4 | Actual common-source and required-test compilation per row, optional syntax separated from wheel and test collection, 3.13 negative probe and AST heuristic separately labeled | Unsupported syntax in shared source, required test excluded, AST approximation presented as actual interpreter proof |
| M24-A5 | Baseline 0.1.0 with rules 1.0.0 and candidate 0.2.0 with rules 2.0.0, approved wheel/lock hashes, clean resolution/install, metadata/tag/import-origin/vendor API smoke and `pip check`; wrong version/hash rejected | Inherited environment, wrong artifact, missing or incompatible dependency, ignored metadata, unknown downloads, missing logs |
| M24-A6 | Actual CLI subprocess results on required platforms: exact logical stdout/stderr and exit codes, explicit UTF-8, malformed/duplicate JSON, size/epoch limits and non-ASCII path | Fixture changed to fit output, omitted failure case, invalid input accepted, incorrect UTC or encoding, skipped required tests |
| M24-A7 | Honest runtime and library matrices, performance measurements/disposition, ADR, documentation and artifact rollback on promised platforms; reviewed release/hold decision | Missing required row called verified, unresolved regression, rollback from unapproved lookalike artifacts, no reviewer evidence |
| M24-A8 | Independent no-AI consumer migration, parse/runtime explanation, actual failure diagnosis and correction, held-out cases and evidence-based defence | Copied implementation or explanation, AI-dependent debugging, fabricated results, missing independent review |

All eight gates must be satisfied; evidence may be shared across gates by explicit reference rather than duplicated. The reviewer must compare the exact expected test plan with collected cases. T01–T26 are scenarios, not a fixed requirement of 26 test methods: several assertions may share one scenario or a scenario may expand into subtests. A collection count by itself proves nothing.

### 4.1 Minimum contract and negative-control review

- Verify the original bounded integer list and validation order in FR1–FR2 (true integers, not Boolean; at most 100; each ±1,000,000 inclusive). Exercise both public names and compare the same independent oracle. Preserve the original timestamp range [0, 2147483647] and `Z` representation. Verify 4096-byte UTF-8 fixture boundary and all FR4–FR6 CLI rules, including duplicate keys and wrong argument count. Compare logical lines across platforms according to the stated contract; do not require byte-identical line endings where not specified.
- Verify exact candidate warning message `legacy_total is deprecated; use total(values)` and its category, count and call site. Under a strict error filter, an intentional legacy warning can raise before input validation. The accepted change is not unconditional observational equivalence for all warning policies.
- Independently implement at least two holdout tests not copied from the reference implementation. Freeze expected results before implementation inspection; keep them separate from original shared tests. Review T01–T26 for every required case, nonzero collection and no unjustified skips.
- Perform at least the three deliberate implementation defects prescribed in project §13.1: aggregation/boundary, warning/caller and shared-source syntax. Separately verify resolver rejection, hash rejection and missing approved wheel as specified in the project. Run the actual mutated artifact or source, verify import origin, check that the intended assertion or gate fails for the right reason, then restore and rerun. Do not count a broken import as evidence of a behavioral mutation. Keep the accepted source/artifact/test hashes unchanged.

## 5. Actual runtime and library qualification

The policy is inherited from File 07 and File 09. Fill from actual execution only; do not copy the author's review outcomes. A row represents an exact patch/build/platform/revision/artifact set, not every possible Python patch or machine. The following initial matrix contains no learner results.

| ID | Application / CPython minor | Platform (conventional GIL, x86-64) | Policy | Initial outcome | Evidence / blocker |
|---|---|---|---|---|---|
| B-L | 0.1.0 / 3.13 | Linux | Required baseline | UNVERIFIED | — |
| B-W | 0.1.0 / 3.13 | Windows | Required baseline | UNVERIFIED | — |
| C-L13 | 0.2.0 / 3.13 | Linux | Required retained-source | UNVERIFIED | — |
| C-L14 | 0.2.0 / 3.14 | Linux | Required target | UNVERIFIED | — |
| C-W13 | 0.2.0 / 3.13 | Windows | Required retained-source | UNVERIFIED | — |
| C-W14 | 0.2.0 / 3.14 | Windows | Required target | UNVERIFIED | — |
| E-L15 | 0.2.0 / 3.15 | Linux | Evaluation only | UNVERIFIED | — |
| E-W15 | 0.2.0 / 3.15 | Windows | Evaluation only | UNVERIFIED | — |
| N | As documented | Other runtime/build/platform | Outside required scope | OUT OF SCOPE | — |

For every required row attach the full detailed project §10 matrix: identity, approved artifact/lock digests, install and dependency consistency, compile and import, regression/warning, CLI/workload, outcome and blocker. Include appropriate baseline audit or candidate strict policies, not a generic green status. Use the library matrix in project §7.1 to record actual distribution versions, constraints, artifact tags and hashes, import and API evidence and optional/native limitations. Do not substitute a simulated version record, mocked branch, Linux runner with Windows label, grammar heuristic or source-only test for a required row.

| Outcome | Meaning |
|---|---|
| VERIFIED | Every applicable required gate for this exact row passed and reviewable evidence is complete. |
| FAILED | At least one applicable required gate actually failed. Preserve failure diagnostics, even if other tests passed. |
| BLOCKED | A known missing prerequisite prevents a required check (runtime, platform, reviewer or artifact). Record owner and closure evidence. |
| UNVERIFIED | Not attempted or incomplete evidence; no specific execution blocker necessarily established. A missing test/required skip cannot count as passed. |
| OUT OF SCOPE | Explicit policy exclusion; never allowed for one of the six required rows under the current policy. |

Evaluation is a policy classification, not an execution result. Report optional outcomes independently. If evaluation exposes a required-contract defect, triage that defect as a correctness issue regardless of the evaluation-only status.

### 5.1 Coverage and identity checks

Baseline coverage = number of distinct VERIFIED baseline IDs / 2 × 100%. Candidate coverage = number of distinct VERIFIED candidate IDs / 4 × 100%. Both must be 100% for required project matrix qualification. Do not divide by executed rows or count reruns as additional configurations. Illustrative only: two baseline and three candidate rows verified yields 100% baseline and 75% candidate; the release is still HOLD even if every executed test passed. No evaluation or excluded row contributes to either denominator.

Before accepting any row, confirm the actual executable, Python minor and patch/build, OS/architecture, pointer width and build configuration, working directory and installed package origin. Compare source, wheel, lock, fixture and test hashes with the approved revision. Different final artifact bytes require requalification; results from mixed candidate revisions do not establish complete support. Baseline and candidate are distinct approved revisions. Ensure tests are run from outside the source import path where applicable and test reports include all expected required cases.

## 6. Assessment of practical engineering and reproducibility

### 6.1 Evidence package

Use the separate practice workspace, not the curriculum directory. Preserve the project §14.2 deliverables and add a learner completion record (a worksheet or entry in the existing progress tracker, not a new curriculum file). Suggested evidence organization follows the project README; paths are examples, not modifications to the original inventory.

| Record | Required evidence |
|---|---|
| Lesson and question records | ID, initial prediction/answer, actual command/output or reasoning, corrections, assessor and unresolved items |
| Source and contract | Baseline and candidate revisions, reviewed diff, immutable shared tests/fixtures, FR and T mapping, independent holdout tests |
| Build and dependency evidence | Approved four local wheels, hash-pinned requirements, metadata/tag provenance, resolver and install logs, `pip check`, smoke results |
| `compatibility.md` | All required/evaluation rows, detailed per-gate logs, library matrix, exact limitations, date and status |
| `migration-adr.md` | Alternatives, supported policy, warning/deprecation interval, documented behavior change, risk, benchmark thresholds, rollback and decision |
| Practice workspace `README.md`, `CHANGELOG.md` | Reproducible build/run/test commands, usage and migration path, supported versus observed scope, recovery and open issues |
| Raw verification evidence | Commands/exit codes, collected/passed/failed/skipped cases, warning/CLI outputs, failure and restored runs, benchmark samples and CI/local runner evidence |
| `review.md` and completion record | Reviewer findings, independent defence, AI use, gate decisions, corrective action, reassessment and acknowledgement |

For a practical record, capture at least assessment ID, phase, runtime row, date/time (with timezone), exact executable/command/cwd, tool versions, source revision, artifact/test/fixture hashes, observed status, test counts where relevant, sanitized output references, limitation, reviewer and next action. For closed-notes reasoning, record question ID, response, explanation and reviewer feedback rather than inventing an execution log. Label documented knowledge, prediction, simulation, actual observation and peer reproduction separately. Keep raw evidence locally; share sanitized copies. Evidence should be inspectable without credentials or unrelated private machine details.

### 6.2 Reproduction and automation

A reviewer should select at least one verified row and recreate a clean environment from archived approved artifacts, lock, tests, fixtures and documented commands, independently of your original virtual environment. Verify exact runtime identity, installed package origin and gate outcomes. A missing independent reviewer is BLOCKED, not resolved by repeated self-execution. A fresh self-replay is useful evidence but not independent reproduction.

For automation, demonstrate the reviewed local runner or actual CI workflow and the actual required matrix. Verify nonzero expected collected test cases; reject missing/skipped rows, stale artifacts and mismatched revisions. Follow File 07 §11.1: local runner plus CI job specification is permitted when hosted access is unavailable. A configuration file alone is not proof of execution. Preserve failed job logs and explain optional orchestrator gaps. Do not enable publishing or grant write credentials for this assignment.

### 6.3 Performance and recovery

Use File 07 §12's bounded workload and declared methodology. Compare baseline/candidate on the same source interpreter to isolate code/dependency changes, then compare candidate across actual runtimes separately. Record raw repetitions, environment, medians, absolute and relative differences with a positive baseline and comparable workload. The existing proposed investigation threshold is both relative increase >20% and absolute increase >2 microseconds per call in repeatable trials; set the criterion before measuring. A triggered threshold calls for investigation and disposition, not automatic deletion of validation or a claim of incompatibility. No threshold trigger does not establish statistical equivalence or a production SLA. Inconclusive or missing required performance evidence remains unresolved until appropriately reviewed.

Rehearse rollback using archived original artifacts and lock on each promised platform, in a new baseline environment. Confirm original versions, original warning behavior, exact contract and CLI results. Then verify the accepted candidate remains intact. Document why recovery for a real stateful service may additionally require schema/data recovery, backups, idempotency, authorization and business-approved recovery targets; do not claim to have executed those here.

## 7. Safe execution and integrity gates

These are mandatory non-compensable conditions across all phases. A critical failure in any of them blocks acceptance regardless of rubric score.

- Use only owned local synthetic fixtures and approved runtimes/tools. No production credentials, personal data, external APIs, unknown package downloads, public publishing or privileged machine changes. A virtual environment is not a security sandbox; inspect build code before execution. Never execute arbitrary source supplied by an input or AI tool.
- Use reviewed local artifacts and approved hashes; do not bypass dependency metadata or dependency resolution to make a required row pass. Keep baseline artifacts and original test oracle immutable. Verify the actual source/artifact under test.
- Bound input and execution: project fixture ≤4096 bytes and ≤100 true integers, CLI subprocess timeout 5 seconds, investigate suite >30 seconds or local build/install >120 seconds. The roughly 300 MB planning allowance is not a measured maximum. Stop owned stalled processes safely, save evidence and clean only disposable environments. Do not remove archives or unrelated files.
- Preserve output-context safety from Lesson 24.01; a template does not sanitize values automatically. Do not claim general hostile-input protection or sandboxing for the synthetic CLI.
- Treat accidental test removal, weakened assertions, hidden skips, broad warning suppression, fabricated outputs, misleading matrix status and unreviewed AI-generated modifications as blocking findings. Retain and explain the original failure; re-run the affected gates after correction.

If you discover a real secret or unsafe command in evidence, stop the affected activity, protect the data, follow the applicable owner-approved response procedure and record a sanitized finding. Do not reproduce sensitive data in a report. An unresolved critical correctness/security issue cannot be accepted by a scoring exception.

## 8. Independent implementation and defence

Complete the project initial contract and test design, candidate implementation and at least one debugging drill without AI, as specified in File 07 §13.4. The reviewer should select new inputs or a small defect rather than give you the solution. Use the following defence prompts as observed tasks, not as an answer guide.

| Task | Reviewer observes | Required result |
|---|---|---|
| D1 — modern strings | Explain a previously unseen formatting specimen; demonstrate a context-appropriate rendering decision | Correct prediction and mechanism, actual applicable runtime evidence, no blanket sanitization claim |
| D2 — warning contract | Adjust a consumer from the old API to the replacement, preserving argument behavior; run strict policy and verify intentional legacy test | Independent change, actual tests, correct category/caller explanation |
| D3 — parser/runtime failure | Identify why a supplied minimal syntax or import failure occurs; choose proper layer and demonstrate correction | Accurate classification, actual diagnostic and restored result |
| D4 — dependency and policy | Explain one installed metadata record and one blocked/failed row; show why a wheel tag or successful install is insufficient | Accurate evidence references and justified support/hold decision |
| D5 — regression drill | Diagnose a reviewer-selected failure with an independent oracle and new regression case | Failing test for intended cause, narrow fix, restored suite, unchanged protected baseline |
| D6 — recovery and evidence | Walk through rollback artifact identity, performance limitations and the matrix; recreate selected result with reviewer | Reproducible evidence, correct limitations and justified release/hold |

Complete at least two independently designed holdout tests as already required in File 07. A reviewer can vary examples and choose a hidden expected result before showing a failing implementation. Do not share held-out expected results with a code-generation assistant before assessment. Use official documentation only as allowed in §2.1. Record what was done unaided, what required prompting, what was later AI-assisted and whether the result was independently reverified. If you cannot explain or modify a generated change without assistance, record the corresponding competency as not demonstrated and repeat with a new case.

## 9. Proposed rubric and decision rules

Use the **same six dimensions and scale** as File 07 §15.1, applied to the integrated module evidence. The roadmap proposes 15/18 with no dimension below 2 and zero unresolved critical correctness/security issues. This is a provisional learning rubric, not an approved stage-wide certification. It does not average or replace lesson assessments or mandatory gates.

| Score | Observable level |
|---|---|
| 0 | No evidence, incorrect explanation or inability to perform the task |
| 1 | Reproduces a guided step but needs prompting or cannot independently diagnose/explain it |
| 2 | Independently implements normal case and accurately explains the mechanism, with evidence |
| 3 | Also verifies edge/failure cases independently, diagnoses failures, justifies trade-offs and explains evidence limits |

| Dimension (File 07) | Evidence for level 3 | Score 0–3 / references |
|---|---|---|
| Language and version reasoning | Correct prediction and actual syntax/API distinctions, modern strings, justified target and isolated optional feature | — |
| Maintainable design and contracts | Narrow compatibility wrapper, single implementation, exact preserved signature/behavior/data/errors | — |
| Security and correctness | Bounded input, reviewed artifacts, hash/conflict negative controls, independent edge cases and no critical issue | — |
| Runtime and dependency comprehension | Actual honest matrix, metadata/tag/API distinctions, dependency upgrade explanation | — |
| Tool use and lifecycle | Clean installs, strict warning/regression gates, automation design, bounded benchmarks and rollback | — |
| Evidence and independent defence | Reproducible logs, explicit blockers, no-AI change and debugging, reviewer-observed defence | — |
| **Total** | **Maximum 18** | — |

Calculate the sum of all six integer scores. All must be present, in range 0–3. The proposed score gate passes only when total ≥15 and minimum ≥2. For example, 3+3+3+2+2+2 = 15 passes the numeric gate; 3+3+3+3+3+1 = 16 fails the minimum. These numbers are illustrative only; they are not your scores. Do not enter zero merely because a reviewer is absent: record the unassessed dimension separately, and leave the numeric gate unresolved. A 3 for reasoning about a blocked environment never counts as executing that environment.

### 9.1 Status definitions and non-compensable decision logic

Use these decisions for the **learner/module assessment**, distinct from row outcome names and the project release decision.

| Status | Meaning |
|---|---|
| NOT ASSESSED | No assessment attempt and no substantive assessment evidence yet. |
| IN PROGRESS | Some work exists; mandatory evidence is unfinished or scores/review are not yet assessed, without a known specific blocker or observed failed requirement. |
| REMEDIATION REQUIRED | At least one observed mandatory failure, critical issue, failed rubric threshold, test-integrity issue or incorrect independent demonstration. |
| BLOCKED | No known failure requiring remediation, but a mandatory environment, reviewer, practice file, approval or other necessary prerequisite is unavailable. |
| MASTERY EVIDENCE COMPLETE — PROVISIONAL | All lesson/practice/competency/project/independent gates, required rows and numeric rubric pass; no unresolved critical issue. Formal governance or curriculum finalization is pending. |
| COMPLETE | All foregoing gates pass and applicable approved governance and curriculum readiness requirements have been confirmed, recorded and accepted. |

Decision order: if an observed mandatory failure or critical issue exists, use REMEDIATION REQUIRED and list concurrent blockers. Otherwise, a known mandatory assessment prerequisite (other than formal governance/curriculum readiness when all learning/project evidence is complete) unavailable gives BLOCKED. If all assessment gates have not been demonstrated, use NOT ASSESSED or IN PROGRESS as appropriate. Only after all mandatory assessment gates and the score threshold pass may the record reach provisional mastery; unresolved governance/freeze prevents COMPLETE. If governance itself reveals a failed mandatory condition, return to remediation. A missing governance document alone does not invalidate completed local competencies; it prevents formal progression. If all practical and assessment evidence is complete but governance or freeze remains unconfirmed, use the provisional status, not COMPLETE. Never promote a status solely because a numerical threshold passed.

Project release: use HOLD until all eight project gates, required rows, safety/test-integrity requirements, independent review, performance/recovery and other File 07 release checklist requirements pass. When all pass, record qualified for this learning fixture and exact approved scope, subject to review. No formal curriculum approval or rubric score can substitute for a project gate. Project release qualification alone is not module completion.

| Illustrative scenario (not actual learner results) | Module assessment outcome |
|---|---|
| No attempt, blank evidence | NOT ASSESSED |
| Some exercises done; required questions not attempted, no specific prerequisite blocker | IN PROGRESS |
| Score 18/18, required C-L14 unavailable, remaining evidence otherwise satisfactory | BLOCKED |
| Score 16/18 with one dimension 1, and missing Windows runtime | REMEDIATION REQUIRED; retain Windows blocker |
| All learning and project gates pass, governance/freeze not confirmed | MASTERY EVIDENCE COMPLETE — PROVISIONAL |
| All requirements and governance confirmed and reviewed | COMPLETE |

## 10. Learning gaps, remediation and reassessment

Do not erase original failed attempts. Identify the exact competency and failure layer before re-reading the entire module. Record cause, corrective activity, new verification evidence and reviewer disposition.

| Gap observed | Return to | Targeted revision and independent reassessment |
|---|---|---|
| Incorrect evaluation order or template type | 24.01, §17.1; earlier functions/formatting | Predict a different specimen; inspect real AST/Template as applicable; verify rendering and output-context limits |
| Warning absent or wrong location | 24.02, §17.1 | Reproduce scoped category/filter test; vary caller location; strict unexpected-warning control |
| Confuses upstream support with policy | 24.03, §16 | Refresh authoritative snapshot; compare actual identities; propose and defend policy without falsifying support |
| Guards unsupported syntax or masks import defect | 24.04, §16.4 | Build minimal actual negative specimen; isolate incompatible source; distinguish missing dependency from broken installed dependency |
| Incorrect dependency or native claims | 24.05, §15.1; Modules 08/22 | Reproduce resolver conflict, inspect metadata/tags; repeat clean install and import on approved configuration |
| Changed API, data or CLI behavior | 24.06, §15.4; project FR/T | Restore independent oracle; compare baseline/candidate one change at a time; retest full impacted contracts |
| False green from zero/skipped tests or mixed artifacts | project §§10–14; Module 09/20 | Reconcile test collection and row identity; rerun from final exact artifact in clean environment; verify negative controls |
| Performance or recovery gap | 24.06 and project §§12–13; Module 21 | Repeat bounded comparable workload or archived rollback; explain risk and disposition |
| AI dependence or inability to explain failure | Owning lesson and §8 | Repeat unseen no-AI exercise and defence, inspect actual outputs, obtain independent reviewer feedback |
| Missing actual runtime/reviewer | Project README and §5 | Record exact prerequisite/owner; provision only approved environment or reviewer; execute missing gates, not simulations |

Reassessment protocol:

1. Preserve original evidence and label affected competency/gate/row; open a finding with severity, reproduction details and owner.
2. Identify root cause and targeted study, correct the smallest relevant issue, and document any authorized contract change separately.
3. Reattempt a different independent question or practical specimen; run the original failing oracle before/after as appropriate and preserve the evidence.
4. Re-run all affected required gates on the same final approved artifact set; if candidate artifacts, shared tests, dependencies or support policy changed, requalify affected rows, and all required candidate rows when final artifact bytes change. Do not silently revise the immutable baseline.
5. Obtain reviewer disposition, update scores/status and progress tracker with original and reassessment dates. Close only findings supported by actual evidence; retain unresolved blockers. If still unsuccessful, repeat remediation or retain HOLD.

No arbitrary number of attempts is prescribed. Do not rehearse the same memorized answer as proof of a corrected knowledge gap. A later successful scoped test does not delete historical failure evidence.

## 11. Completion record and progression

Fill this worksheet in the existing learning progress/evidence record. It is deliberately blank. Use actual approved shared standards if available: `00-Shared_Standards_and_Templates/` and stage governance under `00-Stage-1-Overview/`, including progress tracker, AI-assisted coding rules, source/version register, project acceptance/evidence standard and stage completion gates. Record any missing bodies and do not claim template compliance from filenames alone.

| Item | Initial entry | Actual result / evidence / date |
|---|---|---|
| Learner and reviewer | Not assigned | — |
| Prerequisite diagnostics G0 | Not assessed | — |
| Lesson gates 24.01–06 | Not assessed | — |
| Practice questions G2 | Not assessed | — |
| K01–K14 competency records | Not assessed | — |
| Project M24-A1–A8 | Not assessed | — |
| Required baseline coverage | Not assessed (denominator 2) | — |
| Required candidate coverage | Not assessed (denominator 4) | — |
| Test integrity / safety / security | Not assessed | — |
| Independent defence and peer reproduction | Not assessed | — |
| Rubric (six scores; total /18; minimum) | Not assessed | — |
| Performance and rollback evidence | Not assessed | — |
| Approved governance and curriculum readiness | Pending confirmation | — |
| Open critical findings / known blockers | Not assessed | — |
| Project release decision | HOLD until evidence | — |
| Module assessment decision | NOT ASSESSED | — |
| Reviewer acknowledgement and next action | Pending | — |

### Final acceptance checklist

- [ ] Every applicable prerequisite and required lesson assessment and independent practical exercise is demonstrated, with actual scope and unresolved optional limits recorded.
- [ ] Practice questions are attempted, reviewed and mistakes independently corrected.
- [ ] All K01–K14 records and M24-A1–A8 are supported by learner evidence and reviewer acceptance.
- [ ] All two required baseline and four required candidate rows are verified for the intended artifacts; optional rows do not inflate coverage.
- [ ] Original contract, tests, artifact hashes, warning/CLI/data behavior, dependency and syntax gates, negative controls, restoration and required performance/recovery evidence are complete.
- [ ] No unresolved critical security, correctness or test-integrity issue; no mandatory skips or fabricated logs.
- [ ] Independent no-AI change, debugging, holdouts, defence and peer reproduction demonstrated.
- [ ] Proposed six-dimension rubric meets threshold (or applicable approved governance requirements, explicitly recorded); mandatory checks still pass.
- [ ] Reviewer records accepted evidence, limitations and release/hold decision; all required formal module/curriculum governance confirmed before claiming completion.

**Progression:** Do not mark Module 24 complete or proceed formally to Module 26 — Metaprogramming and Dynamic Python until applicable mandatory assessment, curriculum review/finalization and governance requirements are satisfied. Retain local mastery progress separately while blocked. The next instructional file in the generation schedule is [practice-questions.md](practice-questions.md), not a claim of learner progression. Transfer verified compatibility policy, warning contract, reproducible artifact/matrix evidence and independent debugging discipline into Modules 26/27 and later stage projects. Stage 2 DSA and whole-stage completion have their own requirements; this gate does not certify them.
