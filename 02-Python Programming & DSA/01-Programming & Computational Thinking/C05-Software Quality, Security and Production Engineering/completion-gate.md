# Module 09 — Completion Gate: Testing and Systematic Debugging

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**File:** `completion-gate.md` (module root)

## 1. Purpose and decision rule

This gate verifies that you can turn a behavioral requirement into independent evidence, diagnose a previously unseen software failure, repair its root cause and demonstrate that the corrected program behaves as required. It is not an attendance checklist, a summary of the lessons, or a second project specification.

**Module exit outcome:** Given an unseen defect, identify its root cause with a debugger or trace, write a failing regression test, fix it without changing the expected result, and demonstrate isolated green tests.

A learner passes only when every applicable mandatory requirement below and each numbered lesson's own mastery criteria have been demonstrated and reviewed. A successful reference suite, a copied implementation, a high coverage percentage, an AI-generated solution or a green CI badge alone is insufficient. The project score is only one part of completion. The reviewer must inspect the evidence, independently challenge the learner and record a disposition.

Use this module-specific procedure subject to the approved stage governance. The policy and forms here are provisional where the approved shared standards have not been supplied; they do not replace the controlling [stage completion gates](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md), [project acceptance and evidence standard](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md) or [AI-assisted coding verification rules](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md). Obtain and apply those approved versions before formal sign-off. A learner may gather evidence and perform formative assessments while approval is pending; do not mistake this for formal progression.

**Navigation:** [Module README](README.md) · [Project orientation](Projects/README.md) · [Project specification](Projects/01-debug-and-test-a-faulty-data-transform.md) · [Practice questions](practice-questions.md) · [Learning roadmap](roadmap-Testing-and-Systematic-Debugging.md). The last two files are scheduled after this gate in the generation sequence; use them when available. Generation order is not the order of learner assessment.

## 2. Entry requirements and assessment conditions

### 2.1 Readiness checklist

Record evidence rather than checking boxes merely because a file exists.

- [ ] M01–08 core prerequisites completed to the applicable standard; M06 exceptions and M07 file handling verified before file/CLI integration, M08 Git and environment skills verified before the regression-first project.
- [ ] Independently implement a small deterministic Python function from a written requirement; calculate at least one expected value without calling the implementation; explain the required dependency and one potential failure.
- [ ] Explain types, Boolean versus integer behavior, mutation/aliasing, function calls, exceptions and file ownership well enough to investigate the project.
- [ ] Use an approved Python 3.13 environment with the project's `pytest==9.0.2` instructional pin, Git, standard-library debugger, logging and temporary-file tools. Record the actual versions and approved dependency source. A direct pin does not lock all transitive packages.
- [ ] Prepare a private CPU-only lab, synthetic data, explicit allowed paths and bounded tests; no paid services or remote infrastructure required.
- [ ] Review the module README, each lesson's individual mastery gate and the project requirements. Obtain approved shared templates and stage requirements, or record the missing prerequisite as BLOCKED for formal completion.

If you cannot complete the small readiness implementation or explain the expected result, return to the relevant earlier lesson before attempting the project. Do not use AI to perform the diagnostic on your behalf.

### 2.2 Assessment phases

| Phase | Mode | Required output |
|---|---|---|
| A — learning and practice | Guided study, then independent exercises per lesson | Each lesson's required evidence, including intentional failures and restored results where specified. |
| B — integrated project | Independent first attempt; limited assistance under §8 only | Learner-owned repaired project, full test plan, revision history and evidence. |
| C — retrieval practice | Written answers before consulting notes; independent examples/counterexamples | Reasoned answers to the lesson assessments and module practice questions; corrections and fresh attempts. |
| D — independent demonstration | No AI assistance; reviewer-supplied unseen defect/case and changed requirement | Prediction, test, debugger/trace evidence, repair, full verification and technical defence. |
| E — review and disposition | Reviewer inspects source, evidence and independent work | Completed decision record and remediation if necessary. |

Allowed in independent assessment: the local interpreter, pytest, debugger, editor, Git, supplied requirement and reviewer-approved language/API reference material. For the no-AI part, disable generative completion, agent tools, chat-based code generation and AI debugging aids. Reviewer may clarify the contract, not reveal the solution. Use a fresh private copy for each unseen exercise, preserving original accepted evidence. No mandatory speed target is imposed: the roadmap's 20–32 hours is a planning estimate, not a passing criterion. Allow additional project, revision and reassessment time.

## 3. Required lesson-level mastery — all ten lessons

The following IDs are local tracking labels for this gate, not new curriculum files or replacements for existing acceptance IDs. Follow the instructional order **01 → 02 → 03 → 04 → 08 → 05 → 06 → 07 → 09 → 10**. In every row consult the linked file's detailed mastery/evidence section; all mandatory exercises, knowledge checks, critical questions and thresholds in that file still apply. The table is the minimum reviewer-facing summary, not a reduced alternative assessment.

| Gate / source lesson | Required conceptual and practical performance | Evidence / targeted rework | Initial status |
|---|---|---|---|
| L09-01 — [Test levels](SC01-Test-Levels-Pytest-and-Test-Design/01-test-levels-unit-integration-and-end-to-end.md) | Classify tests by actual boundaries and collaborators; design independent oracles; distinguish pure unit tests, real integration and local CLI E2E. Explain costs and blind spots. | Classify six examples, run the prescribed tests and demonstrate a defect caught at each appropriate level. Revisit real file/SQLite and process boundary examples if classification is wrong. | NOT ASSESSED |
| L09-02 — [pytest](SC01-Test-Levels-Pytest-and-Test-Design/02-pytest-assertions-fixtures-and-parametrization.md) | Explain collection and assertion rewriting; construct fixtures with appropriate dependencies, scope and cleanup; parameterize normal and invalid inputs with distinct IDs. | Collection inventory, targeted failure, fixture lifecycle evidence, restored suite and independent exercise. If IDs are missing, inspect collection/configuration before editing tests. | NOT ASSESSED |
| L09-03 — [Arrange–Act–Assert](SC01-Test-Levels-Pytest-and-Test-Design/03-arrange-act-assert-and-test-design.md) | Derive expected outcomes independently; use meaningful value, type and state assertions; separate behavior from implementation details. | Demonstrate why a weak or circular test passes incorrectly, then detect the wrong behavior using an independent oracle; explain a behavior-preserving refactor. | NOT ASSESSED |
| L09-04 — [Boundary, invalid and regression tests](SC01-Test-Levels-Pytest-and-Test-Design/04-boundary-invalid-and-regression-tests.md) | Select equivalence partitions, inclusive boundary and adjacent values, missing/malformed inputs; prove rejection and unchanged state. | Requirement-to-test matrix, exact boundary cases, invalid-batch evidence and regression before/after. Rework using a different interval if reasoning is memorized. | NOT ASSESSED |
| L09-08 — [Exception contracts](SC01-Test-Levels-Pytest-and-Test-Design/08-assertions-and-pytest-raises-for-exception-contracts.md) | Distinguish runtime validation from assertions that may disappear under optimization. Use narrow `pytest.raises` scope, appropriate exception type, structured fields/causes where contracted and cleanup verification. | Intended exception, wrong/missing exception probes, before/after state and resource evidence; explain subclass matching and avoid brittle message matching. | NOT ASSESSED |
| L09-05 — [Debuggers](SC02-Systematic-Debugging-and-Minimal-Reproduction/05-debuggers-breakpoints-and-call-stacks.md) | Use `pdb` or equivalent approved debugger; step into/over/out, navigate frames, inspect locals and caller-owned objects without altering evidence. | Actual breakpoint, branch value, relevant stack frames, hypothesis and root-cause explanation; focused fix and independent variation. | NOT ASSESSED |
| L09-06 — [Tracebacks, logging and minimal reproductions](SC02-Systematic-Debugging-and-Minimal-Reproduction/06-tracebacks-logging-and-minimal-reproductions.md) | Interpret traceback/chained exceptions; distinguish observation from hypothesis; reduce to a standalone reproducible failure; log bounded synthetic diagnostics. | Initial symptom, reduced case preserving failure, diagnostic/trace evidence, rejected hypothesis, repair and regression. Do not expose raw sensitive records. | NOT ASSESSED |
| L09-07 — [Mocking and test doubles](SC03-Test-Doubles-and-Isolated-Test-Environments/07-mocking-and-test-doubles.md) | Distinguish dummy, stub, fake, spy and mock; choose dependency boundary, patch name at lookup location, constrain interface and verify meaningful behavior. | Controlled collaborator failure, restoration evidence, and a real integration case detecting behavior a double misses. Never mock the core transformation to prove that transformation. | NOT ASSESSED |
| L09-09 — [Temporary files and monkeypatch](SC03-Test-Doubles-and-Isolated-Test-Environments/09-temporary-files-monkeypatch-and-isolated-tests.md) | Isolate filesystem, environment, configuration and object state; own resources; restore registered patches; understand fixture scopes and temp retention. | Order-dependent failure before correction, alternate order runs, observed teardown on failure, no unwanted writes, local cleanup evidence. | NOT ASSESSED |
| L09-10 — [Regression-first fixing and CI](SC04-Regression-First-Fixing-and-CI-Checks/10-regression-test-first-bug-fixing-and-basic-ci-checks.md) | Record intended red before fix, investigate root cause, preserve test oracles, review Git diff, verify targeted/full suite and local CI exit status. | Baseline/red/green revisions, unchanged regression test, collected inventory, JUnit report, negative control and restored green; distinguish no collection and hosted CI. | NOT ASSESSED |

For each lesson submit its independent work and knowledge-assessment results (including its own specified passing threshold and mandatory critical questions, where present). The reviewer should ask at least one fresh example or counterexample per topic during review to distinguish recall from understanding. Do not use a fixed total number of project tests to replace any of these lesson gates. If the original lesson requires a mini-project or changed requirement, submit that evidence as well. Guided execution alone is not an independent implementation.

## 4. Integrated project acceptance — mandatory

The [project specification](Projects/01-debug-and-test-a-faulty-data-transform.md) controls the detailed contract, starter, test-plan IDs U01–U10, F01–F10 and C01–C06, evidence, rubric and independent defence. Complete it before final module review. The following preserves its R01–R08 requirements and all six original acceptance IDs.

### 4.1 Contract review before testing

- R01–R02: return a fresh dictionary containing only the original quantity; accept exact built-in `int` from 0 to 100 inclusive, reject booleans, floats, numeric strings, missing/null values and malformed shapes with `ValueError`. Equality alone can miss type errors because `True == 1`.
- R03–R04: batch is a list; preserve order and duplicates, including an empty list; return fresh lists/dictionaries; reject the whole invalid batch and preserve caller-owned state on both success and failure.
- R05–R06: bounded UTF-8 JSON reading (65,536 bytes and 1,000 records inclusive at the file boundary, not the pure function); reject malformed/oversize input or read failure. Only create a new output after full validation. Existing destination bytes must remain unchanged; no new output on invalid input.
- R07–R08: CLI success status 0, specified summary stdout, empty stderr; expected job failure status 2, fixed safe diagnostic stderr, empty stdout. Usage errors also exit 2 with usage diagnostics. Propagate expected library errors (`ValueError` or `OSError` and relevant subclasses); do not suppress unexpected programmer errors.

This is the bounded single-writer local project, not a hostile filesystem or production service. Mid-write output I/O failure may leave an incomplete new file; inspect and discard it as directed by the project brief. Do not claim atomic writes, crash durability or exactly-once execution. The roadmap calls the CLI wrapper optional at original core-lab scope; the existing project brief includes CLI as a required integrated-project exercise. Follow that brief's established scope for this gate without changing the original roadmap IDs.

### 4.2 Acceptance decision matrix

| ID | Required learner behavior | Minimum review evidence | Initial status |
|---|---|---|---|
| A09-01 | 0 and 100 accepted; -1, 101 and True rejected, plus all other specified invalid cases. | Exact-type and independent expected-value assertions; parameterized cases; rejected values yield the specified exception, not unrelated setup failure. U01–U04. | NOT ASSESSED |
| A09-02 | Independently calculated records match; input unchanged on success/rejection. | Literal or reviewed fixture oracle; deep comparison, order/duplicates, freshness and repeated calls. U05–U10, F01/F10. | NOT ASSESSED |
| A09-03 | Failing regression specifically detects the intended defect before repair. | Historical baseline, intended failing assertion or contract failure per distinct cause, minimal reproduction, stack/trace evidence, source-only focused repair, same regression green. Four starter incidents are all required. | NOT ASSESSED |
| A09-04 | Invalid batch produces no output file; existing destination unchanged. | Real local file and CLI rejection on parsable invalid batch; actual paths/bytes checked, not just error return; F02–F09 as applicable, C02–C03. | NOT ASSESSED |
| A09-05 | Fixtures clean up/isolate state; CLI status and stderr correct. | Real subprocess tests C01–C04; justified mocked failure C05 and propagation C06; explicit alternate test orders, restoration, owned resources. | NOT ASSESSED |
| A09-06 | Complete restored test suite green and collected inventory reviewed. | Actual status 0, no missing or skipped mandatory cases, full JUnit report and revision, unchanged historical and regression tests, reviewed diff, negative control and restored green. | NOT ASSESSED |

Review every test-plan case in the project brief, not only the IDs summarized above. Require the exact input-size and record-count limit/limit+1 cases, documented handling of inaccessible input within the local model, safe I/O error behavior and no unauthorized access. A required case cannot be replaced by an optional case or an author-side test. If local permission behavior cannot safely be exercised, record the actual limitation and obtain a reviewer decision under the approved standard; do not claim observed success. The proposed project 80/100 threshold does not compensate for a missing mandatory check.

## 5. Independent module-exit challenge (reviewer administered)

The following procedure evaluates transfer, not recognition of a previously supplied answer. It is required in addition to the six acceptance IDs and all lesson mastery checks. The reviewer prepares a small unseen deterministic defect in a private copy of an authorized synthetic Python task, with written requirements and an independently calculated expected result. The learner must not see the defective line, solution or holdout oracle before the exercise. Choose an unseen failure within M09 scope (boundary, state, exception or file-wiring behavior) rather than a trick requiring advanced language features. Keep the task small and CPU-only.

| Check | What the learner must do without AI | Reviewer acceptance condition |
|---|---|---|
| X09-01 — Contract | Read requirement; state inputs, observable expected output or exception and state change; predict result before running. | Independent oracle, explicit assumptions and test level justified. |
| X09-02 — Reproduce | Run baseline and reproduce the actual defect with smallest meaningful fixture. Preserve evidence. | Reproducible discrepancy; no unrelated import/setup failure presented as a regression. |
| X09-03 — Red | Write a focused regression test and record its expected and actual failure before changing source. | Test fails on the wrong behavior, not a missing fixture or accidental exception; relevant node ID and revision retained. |
| X09-04 — Investigate | Use debugger or traceback/trace to inspect branch, call stack, locals or exception cause. State a hypothesis and rule out at least one plausible alternative using observations. | First violated requirement identified; evidence connects underlying cause to symptom. Do not require a debugger for a diagnosis already established by an adequate trace, but demonstrate debugger competence in L09-05. |
| X09-05 — Repair | Make the smallest justified corrective change; explain why it fixes the cause and preserves unrelated behavior. | Original expected values retained, no deleted/skipped tests, no suppressed unrelated error or over-mocking. |
| X09-06 — Verify | Rerun unchanged targeted regression, full affected suite and isolated/order checks. Inspect collection, exit status and diff; verify restoration. | Actual intended green, independent expected outcomes unchanged, all mandatory cases collected and run; limitations recorded. |
| X09-07 — Transfer | Reviewer's unseen invalid/boundary case and a changed maximum in a separate project copy, as specified below. | Correct prediction, independent tests and adaptation; original accepted revision preserved. |
| X09-08 — Defend | Explain contract, test design, failing path, fix, resource ownership, results, limitations and remaining risks aloud or in a reviewer-approved interactive written defence. | Learner can explain every changed line and assertion, answer follow-ups and diagnose a fresh variation without AI. |

The project defence already requires an unseen invalid/boundary case and a changed upper limit: the reviewer selects an integer between 10 and 99; zero remains valid. Before implementation, specify the new contract, derive boundary and adjacent expectations, identify which previous tests genuinely need revision due to the changed requirement, and write new tests. Preserve unchanged requirements, original project revision and original test evidence. Implement and test the variation in a separate copy. The reviewer may combine the project defence and module transfer activity when the evidence independently demonstrates both sets of requirements. The unseen-defect workflow still must be demonstrated; a passing unseen valid case alone is insufficient. The reviewer must not supply a complete solution. If the chosen variation does not expose an actual defect, administer a separate known-fault task for X09-02 through X09-06.

## 6. Local execution, reproducibility and evidence review

### 6.1 Required workflow

From the learner-owned project root, with the approved environment active (or use its explicit interpreter as explained in the project README), run the following checks **after** repairing the project. Create the private `evidence/` directory as described in the project setup. Choose a fresh report name for a new assessment attempt; the example uses `final.xml`.

```sh
python --version
python -m pytest --version
python -m pip check
git --version
python -m compileall -q quantity_transform.py file_adapter.py quantity_cli.py tests
python -m pytest --collect-only -q
python -m pytest -q --junitxml=evidence/final.xml
git diff --check
git status --short
```

Check each command's actual exit status immediately, using `echo $?` in a POSIX shell or `$LASTEXITCODE` in PowerShell for the preceding native process. Do not chain checks in a way that hides earlier failures. Check the staged diff or the recorded red-to-green revisions too (the project brief explains Git's staged and revision-range checks); an empty unstaged diff is not proof that a committed correction is correct. `compileall` checks syntax, not behavior. `pip check` checks declared installed dependency compatibility, not provenance or security. Use the exact collected node IDs for targeted and alternate-order runs, not guesses. Record version and dependency deviations with approval; clean-environment reproduction is required by the project setup, and an unresolved dependency conflict blocks that evidence.

| pytest status in the pinned version | Interpretation | Reviewer treatment |
|---:|---|---|
| 0 | Successful test session | Inspect inventory, counts, skips, expected failures and required cases; not sufficient alone. |
| 1 | Tests ran and failed | Expected red only when failure matches the documented defect; otherwise NEEDS REWORK. |
| 2 | Interrupted session (collection errors may also surface here) | Investigate actual diagnostic; not proof of intended red or green. |
| 3 | Internal pytest error | Resolve tool failure; do not infer program correctness. |
| 4 | Usage error | Correct command/configuration and repeat. |
| 5 | No tests collected | Gate must reject; inspect discovery and selection. |

Do not allow a shell fallback, unconditional success return, skipped required test or expected-failure mark to turn an invalid result into accepted green. A JUnit report is a record of test outcomes, not proof of gate enforcement. Compare XML counts and per-case outcomes to console status and collected inventory; identify missing tests and any skips/xfails explicitly. A skipped optional test is not evidence of the behavior it would have tested. For each material run retain actual command, environment, revision, expected result and observed status; use different filenames for red, green, negative-control and restoration evidence.

### 6.2 Negative controls and isolation

Perform the project brief's negative-control experiment on a disposable copy: reintroduce one known defect without changing any tests, confirm the actual local test command returns a failure with the intended regression, and restore or discard that copy. Rerun the original corrected workspace. Compare test hashes and reviewed diffs against earlier evidence. Also verify the empty-collection case in a separate empty lab; never remove tests from the real suite to create this experiment. Selected defect detection is not a formal mutation score or exhaustive correctness proof.

Demonstrate at least the project brief's alternate-order checks. A test that passes alone but fails after another test may indicate leaked environment, filesystem, dependency or mutable state; diagnose rather than hide the symptom with reruns. Review actual fixture scope and teardown. `tmp_path` provides a distinct directory per test invocation but pytest can retain directories after the session. `monkeypatch` reverses registered changes, not arbitrary in-place changes to nested state. Verify restoration and cleanup for resources you own. Retain at least one real integration test for each material file/CLI contract that a test double cannot establish.

## 7. Mandatory deliverables and optional extensions

| Evidence group | Required deliverable and review |
|---|---|
| E09-01 — Entry and lessons | Prerequisite diagnostic; ten lesson evidence records, exercise artifacts, knowledge answers and corrected attempts. |
| E09-02 — Contract and test plan | R01–R08, independent expected fixture, requirement/test mapping, boundary, invalid and exception cases, test levels, actual collection and untested cases. |
| E09-03 — Implementation | Learner-owned `quantity_transform.py`, `file_adapter.py`, `quantity_cli.py`, config, fixture and test files; historical suite preserved. |
| E09-04 — Defect notes | Four starter incidents; actual observations, MREs, traceback or debugger records, hypothesis and root cause, red-before-fix and green-after evidence. |
| E09-05 — Revision and test integrity | Baseline/red/green revision IDs, source and test diffs, relevant hashes, full and targeted results and restored negative control. |
| E09-06 — Environment and execution | Actual OS/interpreter/tool versions, approved dependency source/lock status, resolved dependencies (sanitized), `pip check`, exact commands and exit statuses, test inventory and JUnit outputs. |
| E09-07 — Project operations | Learner README/runbook, decision record on separation and real integration, safe local diagnostic behavior, resource constraints and cleanup, known limitations. |
| E09-08 — Acceptance | A09-01–06 reviewed with evidence links and proposed project score, including mandatory file-limit and safe-execution conditions. |
| E09-09 — Independent assessment | X09-01–08 and project defence artifacts, unseen case and changed boundary without AI, reviewer questions and answers; independent practice-question responses. |
| E09-10 — Sign-off | AI assistance record, gaps and remediation, final reviewer decision, approved governance/template versions and progression disposition. |

Store these as learner-owned files or notes in the separate project workspace. Do not add new curriculum files to the original tree. Use the approved [completion evidence template](../../00-Shared_Standards_and_Templates/completion-evidence-template.md), [test plan and edge case template](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md), [code review checklist](../../00-Shared_Standards_and_Templates/code-review-checklist.md), [project README template](../../00-Shared_Standards_and_Templates/project-readme-template.md), [architecture decision record template](../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md), [security and data handling checklist](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) and applicable lesson/exercise templates. These are existing curriculum paths; obtain the approved bodies before formal completion. The blank forms in §10 are a provisional minimum for formative evidence, not an approved replacement.

**Optional:** Hosted GitHub Actions, Ruff, mypy, alternative IDE/debugger, extra runtime platforms and additional tests beyond requirements. If undertaken, record actual runner/revision, statuses, artifact validation and limitations. Explain how required branch-protection checks could enforce a CI result even if hosted CI is not run. No remote repository or payment is necessary for the mandatory local gate. Record optional unexecuted activities as NOT RUN, not PASS. Do not make them mandatory merely because a learner has access to them.

**Out of scope for M09 completion:** comprehensive threat modelling, injection prevention, cryptography, HTTP/SQL security scanning and supply-chain controls (M17); production metrics, retry/backoff, idempotency, crash-safe writes and recovery (M18); coverage/mutation metrics, plugins/hooks, snapshots, fuzzing, Hypothesis, concurrency, runtime matrices and advanced contract-test architecture (M20). M09 still requires bounded safe execution, explicit validation, no invalid-input side effects, safe logs, resource ownership and basic CI. Later-module expertise is not a prerequisite to pass this module.

## 8. Safety, AI-assisted coding and integrity — non-compensable

- Use only authorized local synthetic input, no production or customer data, real credentials or live endpoints. Review commands and source before execution. Keep paths and process scope private; never delete unrelated resources. Use the documented single-writer/no-symlink model and 10-second CLI subprocess test timeout. Do not generalize these bounds to comprehensive parser or filesystem security.
- Observe the project's byte/record caps. Bound diagnostic output and avoid dumping environments, frames or records containing protected data. Use fixed safe diagnostics for expected job failures, inspect private evidence before sharing and record remaining risk. Close files, connections and owned child processes; preserve required sanitized evidence before removing confirmed disposable artifacts. Do not bypass approved dependencies or security policy.
- During permitted practice, independently attempt the task before consulting AI. Record the question, proposed change, actual reviewed diff, independent test oracle, command results and disposition. Treat generated claims as hypotheses. Reject suggestions that delete or skip required tests, mirror faulty code as expected result, change expected values to conceal a defect, catch arbitrary exceptions, mock the behavior under test, leak data or run unauthorized commands.
- During the independent defence, changed-requirement exercise and unseen defect task, do not use AI for diagnosis, implementation, test writing or explanation. The reviewer should ask follow-up questions, request a small independent change or rerun evidence. An AI-produced report or a declaration of non-use is not proof of competence by itself.
- Never fabricate a log, revision, result, count or reviewer identity. Expected observations must remain distinct from observed ones. If integrity is in doubt, invalidate affected evidence, administer a fresh independent task and document the reassessment. Unauthorized/unsafe actions require stopping work, resolving the issue under applicable governance, and reviewing whether safe reassessment is possible. No points or green tests override this requirement.

## 9. Assessment rubric, decision and targeted remediation

The project brief uses the following proposed 100-point instructional rubric; the module gate preserves it without inventing a second numerical threshold.

| Project competency | Maximum | Awarded (reviewer) |
|---|---:|---|
| Contracts and independent test oracles | 15 | — |
| Boundary, invalid and exception tests | 15 | — |
| Reproduction, debugging and root cause | 20 | — |
| Focused repairs and test integrity | 15 | — |
| Integration, isolation and CLI | 15 | — |
| CI, reproducibility and documentation | 10 | — |
| Independent defence | 10 | — |
| **Total** | **100** | — |

Award evidence-supported points according to the brief; document reasons for deductions. The proposed project threshold is **80/100 plus all six acceptance IDs, file-limit and safe-execution requirements, and independent defence**. The stage's approved policy takes precedence when supplied. The module additionally requires every applicable lesson gate, independently demonstrated module-exit task, complete reviewed evidence and governance compliance. Do not average missing mandatory evidence into a passing score. No separate fixed module quiz percentage is introduced; apply individual lesson thresholds and the forthcoming practice-question instructions.

### 9.1 Disposition rules

| Disposition | Meaning | Action |
|---|---|---|
| NOT ASSESSED | Assessment has not occurred; blank records are not evidence. | Start prerequisites and evidence gathering. |
| NEEDS REWORK | An assessed mandatory competency or behavior is deficient, or evidence is invalid. | Identify gap; targeted revision and fresh independent attempt; rerun affected suite. |
| BLOCKED | Required tool, prerequisite, approved standard, authorization, reviewer or verifiable evidence unavailable. | Document what is missing and what can safely be done; do not grant formal PASS. |
| PASS | All applicable mandatory checks are satisfied by reviewed actual evidence, independent competence demonstrated and controlling governance met. | Record reviewer, versions and approval; proceed only to the next authorized curriculum step. |

When both a blocker and a demonstrated deficiency exist, record both; a single overall status may be BLOCKED while the deficiency remains NEEDS REWORK. Never use NOT RUN or N/A for a required acceptance criterion just to obtain PASS. N/A requires a reviewer-approved scope reason and is reserved for genuinely nonapplicable details; optional unexecuted activities use NOT RUN. Reassessment never deletes the original red or failed assessment evidence.

### 9.2 Gap identification and targeted reassessment

| Observed gap | Revisit | Fresh reassessment |
|---|---|---|
| Incorrect test level or circular expected result | L09-01, L09-03 | New requirement with independent literal oracle; select real boundary and demonstrate a wrong implementation detected. |
| Missing collection, incorrect fixture scope or parameter IDs | L09-02, L09-09 | Fresh parameterized cases, collection audit and failure-path restoration. |
| Missed zero, Boolean, adjacent or malformed case | L09-04, L09-08 | Different reviewer-defined interval and invalid partition; narrow exception and unchanged-state test. |
| Wrong frame or unproven diagnosis | L09-05, L09-06 | New unseen failure; capture relevant caller/branch, reduce to MRE and defend actual cause. |
| Excessive mocking or incorrect patch target | L09-07 | New injected failure at real lookup boundary; prove restoration and retain a real integration check. |
| State leak or unsafe cleanup | L09-09 | Fresh isolated test directory/environment case, reverse order, intentional failure and teardown inspection. |
| Missing red evidence, test weakened or misleading gate | L09-03, L09-10 | New seeded defect; record red before repair, unchanged test green, inventory, negative control and actual exit. |
| Missing project acceptance or limit behavior | §4 and project test plan | Rerun failed requirement with independent data at the exact limit and adjacent invalid value; verify no side effects, full suite. |
| Knowledge gap or inability to defend without AI | Relevant lesson and §5 | Repeat independent retrieval with different example; explain and implement changed requirement without AI. |
| Environment or governance missing | §2, §6 and applicable standards | Obtain approved resource/version/authorization; repeat required setup and verification; keep blocker open until actually resolved. |

Reassessment procedure: (1) record original failed check and observation; (2) identify prerequisite or concept gap and define measurable success; (3) revisit only the relevant explanations and guided exercises, then practice independently on a fresh case; (4) rerun targeted and complete affected tests without masking failures; (5) review revised diff, inventory, safety and evidence; (6) record new reviewer disposition and preserve previous attempts. If an earlier accepted result is affected by a changed environment or source revision, reassess that result too. A reviewer may defer sign-off until the necessary evidence can be reproduced.

## 10. Learner evidence and reviewer sign-off forms

Copy these records to private evidence notes. They are intentionally blank. No supplied author-side execution result or project feasibility claim belongs in an observed learner field.

### 10.1 Per-check record (repeat for each lesson, project acceptance ID and independent task)

```text
Learner / attempt ID:
Date, time and timezone:
Check ID (lesson / A09 / X09 / E09):
Requirement and controlling file/version:
Environment (OS, interpreter, Python, pytest, Git, dependency/lock approval):
Workspace authorization and resource bounds:
Source revision and test/fixture SHA-256 (actual bytes):
Independent expected outcome and reasoning:
Test level / node IDs / exact command:
Observed result, exception, stdout/stderr summary and exit status:
Collected / passed / failed / errors / skipped / xfailed / xpassed (where applicable):
Before/after input state, file bytes and cleanup observations:
Red evidence / cause / focused diff / unchanged green evidence (if applicable):
Artifact path or private reference:
AI assistance (allowed practice only) and independent verification:
Untested behavior, assumptions, limitations and residual risk:
Reviewer / review date / disposition / follow-up:
```

### 10.2 Module decision record

| Requirement group | Evidence reference | Status | Reviewer note |
|---|---|---|---|
| Entry prerequisites and approved environment | — | NOT ASSESSED | — |
| All ten lesson mastery gates | — | NOT ASSESSED | — |
| Independent written assessment and corrections | — | NOT ASSESSED | — |
| All six project acceptance IDs, R01–R08 and project rubric | — | NOT ASSESSED | — |
| Unseen defect, changed requirement and defence | — | NOT ASSESSED | — |
| Full local quality gate, inventory, reports and negative control | — | NOT ASSESSED | — |
| Security, authorization, privacy, resource ownership and cleanup | — | NOT ASSESSED | — |
| Evidence integrity, reproducibility and AI verification | — | NOT ASSESSED | — |
| Approved stage/shared-template requirements | — | NOT ASSESSED | — |

```text
Project score (actual / 100):
Mandatory checks met (IDs and evidence references):
Open deficiencies and blockers:
Optional work performed / NOT RUN:
Approved standard and template versions:
Learner declaration of independent work and assistance used:
Reviewer identity / role / review date:
Final module disposition: NOT ASSESSED / NEEDS REWORK / BLOCKED / PASS
Remediation and reassessment reference:
Authorized next learning step:
```

The reviewer signs only after examining the actual implementation, evidence and independent defence. A learner can self-assess for practice but must not fabricate independent reviewer approval. Record the result in the original [progress tracker](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md) under the approved stage process. Curriculum-file generation/review/freeze and learner mastery are separate decisions. A reviewed Markdown document is not a learner PASS.

## 11. Progression beyond M09

After the gate is passed, follow the original stage prerequisites and learning sequence rather than jumping directly to M17, M18 or M20. Complete the intervening core programming, data, architecture and other prerequisite modules where applicable. Carry forward independent test oracles, no-side-effect rejection, diagnostic reasoning, regression preservation and CI integrity into later modules and stage projects. M17 extends defensive controls; M18 extends operational reliability; M20 extends test effectiveness and advanced architecture. None of these later competencies is certified by passing M09.

If a mandatory requirement is unmet, stop formal progression and use §9.2. Preserve actual evidence, schedule a fresh assessment when the missing condition is resolved, and do not mark this module complete prematurely.
