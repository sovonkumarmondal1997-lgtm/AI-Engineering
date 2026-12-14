# Module 23 — Completion Gate: Code Reading, Refactoring and Code Review

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `23-Code-Reading-Refactoring-and-Code-Review/`  
**Location:** module-root `completion-gate.md`  
**Scheduled position:** category 75/77 · module 15/17

## 1. Purpose and completion standard

This is an evidence-based competency gate, not a reading checklist, a new tutorial or a solution to the project. Use it after the eleven topic lessons and integrated project. Start from the [module README](README.md), the [project orientation](Projects/README.md) and the [project specification](Projects/01-legacy-code-review-and-ai-assisted-refactoring.md). Use the approved shared completion-evidence, test-plan, review, security/data-handling and AI-assisted coding rules when available. The forms, local gate identifiers, point allocations within dimensions and assessment conditions below are proposed operationalizations of the category roadmap, not replacements for authenticated governance. If an approved rule conflicts, resolve the discrepancy before sign-off.

The outcome is **independent maintenance competence**: understand unfamiliar Python code, reproduce a defect, protect its legitimate behavior, make a justified small change, review that change and verify it, then independently debug a new failure, modify a requirement and defend every material change without AI. An AI model may assist a bounded implementation phase, but neither its code nor its explanations are evidence of your competence. Reading a lesson, copying a solution, building an artifact, receiving green tests, or obtaining a generated review does not satisfy this gate.

### 1.1 Exit objectives

At exit you can locate the actual code that runs; distinguish source, history, contract and observation; independently derive expected results; diagnose a deterministic regression; design tests sensitive to unwanted changes; make a minimal manual correction and an evidence-backed refactor; investigate technical debt; review code and collaborate responsibly; reconcile generated proposals with repository state; assess input validation, dependency identity and source provenance; reproduce the accepted revision; and explain and maintain the implementation without generated answers.

The assessed deliverables are a reproducible defect, characterization suite, reviewed refactoring, independent regression and mutation evidence, actual review records, dependency/license and security review, clean-checkout evidence and no-AI defence. The project is the integration vehicle; source-code exercises are additional evidence, not a substitute for project acceptance.

### 1.2 Separate statuses

| Status layer | What it means | What it does not establish |
|---|---|---|
| Learning activity | Lesson read or guided task attempted | Independent ability |
| Technical check | A specific command or manual observation meets its oracle at an identified revision | Universal correctness or security |
| Project acceptance | All project gates, including independent defence, have evidence | General production readiness |
| Module mastery | Project accepted, theoretical and practical competency gates passed, score threshold and all vetoes satisfied | Completion of other modules or stages |
| Curriculum document freeze | Authorized content/governance review of the Markdown files | Learner mastery or project execution |

For every applicable check use **Pass**, **Failed**, **Not run**, or **Not applicable (rationale)**. Pending assessment is recorded as `Not run` with reason, not as pass. `Failed` includes a demonstrated mismatch, a violated mandatory constraint or a failed defence. An expected rejection (e.g., exit 2 for negative input) may be a passing check if the actual rejection matches the contract; the command itself did not succeed. A deliberately red regression test is recorded as a failed test execution and a passing *test-sensitivity check* only if the expected failure is observed for the intended reason. Never erase the red evidence.

## 2. Entry readiness and assessment scope

Verify prerequisites before evaluating the module; diagnose gaps rather than reteaching whole upstream modules. The roadmap requires Modules 08, 09, 16, 17 and 22, C01 independent coding and Git; the project additionally draws on C03 interfaces. A prior completion record is useful but not proof that a specific competency is still available. Perform these checks independently using approved local materials.

| Prerequisite | Readiness demonstration | If not ready |
|---|---|---|
| C01 independent Python coding and C03 interfaces | Write a small function and test without AI; predict exact return, exceptions, aliasing and mutation effects; distinguish caller precondition from validation. | Revise independent coding and interface contracts before touching inherited code. |
| Module 08 — modules, packages and environment | Identify interpreter and actual module location; explain package layout, import boundary and how to run a module; record dependency source/version and environment. | Revisit import/package/dependency and environment setup topics. |
| Module 09 — quality and debugging prerequisites | Reproduce a failure; set a breakpoint or trace runtime state; design independent normal, boundary and failure tests. | Revisit testing, diagnostic and debugging work. |
| Module 16 — design | Explain cohesion/coupling, dependency direction, interface stability, selection of a simple function versus a pattern. | Revisit design principles and relevant pattern lessons. |
| Module 17 — security bridge | Distinguish input, trust boundary, unsafe operation, sensitive data and authorized tool action; identify an unapproved dependency or secret-handling hazard. | Stop risky activity; revisit relevant security and resource handling. |
| Module 22 — package engineering | Explain source versus installed artifact, dependency metadata, local build/install checks, version/compatibility and supply-chain provenance. | Revisit release and packaging requirements; no publication. |
| Git | Inspect status/diff/log; explain revision and branch; operate safely on a disposable checkout and recover without discarding unrelated work. | Rehearse local Git workflow, then history investigation. |

Core assessment uses the default synthetic `reportkit` project: CPython 3.11 or later (3.13.x recommended by the project), Git supporting switch/worktree, standard-library unittest, pdb, JSON and argparse. Use exact observed versions, no assumption of cross-platform compatibility. No paid model, GPU, cloud, third-party install or public contribution is needed. Run in a new scratch workspace, never a production or curriculum checkout. Follow the project's bounds (at most 4096 characters of row JSON, at most 256 exact integer rows, bounded subprocesses); inspect the fixture and commands before running. A virtual environment separates Python dependencies, not filesystem/network authority. A sibling reviewer directory and hashes are useful evidence controls, not a security sandbox. Do not expose proprietary code, credentials, personal data or reviewer-only assets to an unapproved assistant.

| Competency family | Required here | Conditional or deferred |
|---|---|---|
| Python, organization, dependencies, environment | Inspect the actual package and import graph; keep public API and dependency inventory stable; verify executable and versions. | New environment tooling only if necessary and authorized. |
| Software design, architecture, patterns | Justify the minimal correction and at least one structural refactor; assess responsibility and boundary; compare simpler alternatives. | No compulsory design pattern count or new framework. Demonstrate the chosen design; revisit Module 16 if needed. |
| Public APIs and interfaces | Preserve selection, exception, shallow-copy and CLI contracts outside authorized change; verify old callers. | Larger API migration belongs to its owning module. |
| Package build, distribution, release | Explain why default source-only fixture has no wheel/sdist or installed CLI; check source execution and provenance. | If using an explicitly authorized packaged substitute, prove local build/clean install, metadata/version/digest, installed invocation outside checkout and compatibility. Follow Module 22; no public upload. |
| Review, open-source collaboration | Local simulated issue, proposal, review, responses and provenance. | Real external activity only with explicit authorization; not required for completion. |
| AI assistance | Bounded prompt/plan and independent verification of a proposal, including a rejected specimen and a reviewed acceptable change. | Live model optional; labelled simulation satisfies the exercise. Agent orchestration, MCP and formal sandbox engineering are deferred to their owning discipline. |
| Optional tools | Record if used, version/configuration and findings. | Ruff, mypy, pytest, coverage, dependency scanners, additional Python/platform runs: useful but not required for default fixture; do not invent success. |

Do not mark a mandatory competency N/A just because a tool or evaluator is missing. The conditional artifact checks really are N/A for the default source-only exercise; record that rationale. If an approved substitute requires those checks, lack of tooling is a blocker. Obtain approval before substituting a different repository and map every required gate to its contract and evidence; never weaken the original challenge by choosing an easier target.

## 3. Assessment sequence and conditions

Use the nonnumeric study order already established: 01, 06, 11; then 02–04; practice 05 and 07 throughout; only then 08–10. Do not skip the independent manual work in favor of the AI phase.

```text
Prerequisite readiness + approved scope
              |
              v
  Independent theory and source/history investigation
              |
              v
  Frozen behavioral oracle -> reproduce -> red regression
              |
              v
  Manual correction -> tested refactor -> controlled proposal review
              |
              v
  Independent test/security/provenance checks -> mutation -> restore
              |
              v
  Clean accepted main revision + complete evidence
              |
              v
  No-AI reconstruction + separate R11 + unseen failure + defence
              |
              v
  Assessor review -> all mandatory gates + rubric + no vetoes?
      no: record blocker -> targeted revision -> reassessment
      yes: competency acceptance (subject to approved governance)
```

**Assessment conditions:** closed-book conceptual recall where specified; for technical tasks use a local editor, terminal, approved documentation and standard debugger. For the no-AI portion disable AI completions, agent extensions, chat and generated explanations. Do not read previously supplied solutions or answer transcripts. A mentor can clarify requirements but not solve the problem; record any assistance. Suggested project effort is the existing 8–12 hours for a beginner, not a deadline; the project independent phase suggests 60–90 minutes, distinct from File 10's separate 60-minute lesson exercise. Agree reasonable accessibility and environment adjustments before assessment. Do not trade correctness or safe handling for speed.

**Roles:** learner implements, derives test oracle and records results; reviewer inspects actual change and evidence; evaluator independently selects a benign unseen failure and withheld input after the learner submits a baseline. One human may act as reviewer and evaluator if qualified, but disclose their role. Self-review is permitted for ordinary project review; it is not independent human verification. Without an evaluator, complete documented self-practice and mark unseen verification `Not run`; no final mastery pass. The published reviewer suite is independently specified relative to the implementation, but not secret. Do not describe it as a hidden assessment.

## 4. Theoretical knowledge and practical competency gates

The following eleven checks map directly to the original topics. Each is mandatory. The assessment uses short oral/written reasoning plus practical evidence; an evaluator may choose fresh equivalent examples. Require each check to meet all listed criteria; if one essential part fails, record `Failed` or `Not run`, identify the gap, and retest. Correct vocabulary alone is insufficient. Do not award competency on recognition of a worked solution.

| ID / lesson | Independent theoretical check | Practical demonstration and pass evidence |
|---|---|---|
| K01 — [Reading unfamiliar codebases](SC01-Codebase-Reading-and-History-Investigation/01-reading-unfamiliar-codebases.md) | Distinguish import, call and data flow; public interface vs implementation; explain why static source inspection differs from observed execution. | Map entry point, package boundaries and one normal and one error path; confirm real module origin and trace one invocation. Diagram agrees with actual files and runtime observations; no speculative edges asserted as fact. |
| K06 — [Git blame, bisect and history archaeology](SC01-Codebase-Reading-and-History-Investigation/06-git-blame-bisect-and-history-archaeology.md) | Explain revision vs working tree, endpoint vs merge-base comparison, line attribution vs culpability, good/bad/skip and flaky classification. | Inspect path history and diff, find regression using deterministic known endpoints; independently classify candidate and parent and restore state. If ambiguous, explain limits and remedy; no guessed culprit. |
| K11 — [Reading CPython and library source](SC01-Codebase-Reading-and-History-Investigation/11-reading-cpython-and-library-source.md) | Explain language contract vs CPython detail, Python implementation vs native accelerator, module vs installed distribution and stub vs implementation. | Investigate a version-identified standard-library mechanism and a relevant installed dependency if available from the lesson; use source path, function trace or tests, and separate contract from observation. If no authorized third-party environment is available use retained verified lesson work or obtain an approved one; do not install a fabricated package. |
| K02 — [Characterization tests](SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/02-characterization-tests-for-legacy-code.md) | Distinguish actual baseline, intended behavior, known bug, deterministic snapshot and independent oracle; explain seam and masking risk. | Preserve a stable output and independently derive a negative/boundary test. Demonstrate known requirement mismatch separately, review any snapshot, and capture red/green evidence. |
| K03 — [Refactoring catalogue](SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/03-refactoring-catalogue.md) | Explain structural change vs defect fix; choose between extraction, consolidation, parameter object or another suitable alternative; predict API, exception and evaluation-order risks. | Make a small refactor independently with tests before/after and separate commits; justify why a simpler alternative is or is not better. Prove stable behavior rather than merely fewer lines. |
| K04 — [Code smells and technical debt](SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/04-code-smells-and-technical-debt.md) | Explain smell vs confirmed defect, principal/interest, churn/complexity and their limitations. | Identify at least three evidence-backed candidates in project, prioritize by impact/effort/risk, record chosen change and deferred risk with verification/exit criterion. Do not treat a metric as a defect verdict. |
| K05 — [Writing and receiving code review](SC03-Code-Review-and-Open-Source-Collaboration/05-writing-and-receiving-code-review.md) | Explain author, reviewer, approval authority, blocking vs optional finding and evidence-based disagreement. | Independently review actual diff including tests; provide actionable findings with location, consequence, requirement, recommendation and disposition; show re-review against corrected revision. |
| K07 — [Contributing to open-source Python projects](SC03-Code-Review-and-Open-Source-Collaboration/07-contributing-to-open-source-python-projects.md) | Explain issue triage, fork/upstream, local topic branch, contributor policies, attribution, DCO/CLA distinctions and private security disclosure. | Prepare a focused local contribution proposal, record minimal reproduction, relevant policies, tests/docs and response to simulated feedback. Local simulation acceptable; no unauthorized external contribution. |
| K08 — [AI-assisted programming and verification](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/08-ai-assisted-programming-prompting-and-verifying-generated-code.md) | Explain bounded problem definition, acceptance criteria, authority boundary, prompt injection and why assistant claims are not evidence. | Write independent plan and expected behavior first; compare simulated/live proposal to actual diff, imports/APIs, commands and protected scope; explicitly reject unapproved action; explain accepted change. |
| K09 — [AI-generated code testing, security and licensing review](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/09-ai-generated-code-testing-security-and-licensing-review.md) | Explain weak assertions, mock replacement, coverage exclusions, dependency provenance and limits of security/license scans. | Trace each applicable requirement to independently reasoned checks, compare tests/config hashes, demonstrate mutation rejection, review validation, dependencies and provenance; document actual unresolved findings. |
| K10 — [Independent debugging and explaining every code change](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/10-independent-debugging-and-explaining-every-code-change.md) | Explain hypothesis-driven debugging, discriminating test, root cause vs symptom, minimal correction and alternative trade-off. | Without AI, reconstruct a function, trace unseen failure, correct it, modify requirement separately and defend material changes with test/diff evidence. Use Section 7 conditions; pass cannot be inferred from supplied answers. |

For theory assessment, choose at least one fresh explanation and one prediction/counterexample per row, then require the practical demonstration. Record questions asked, learner's own explanation, actual prediction and subsequent observation. If the explanation is wrong but the code passes, the knowledge check is not passed; remediate and use a fresh question. The forthcoming `practice-questions.md` is for further preparation, not a waiver or a substitute for this competency evidence. Do not disclose independent assessment answers in advance.

## 5. Integrated project — mandatory acceptance evidence

Use the exact [project requirements and behavioral contracts](Projects/01-legacy-code-review-and-ai-assisted-refactoring.md#3-requirements-and-behavioral-contracts) as the oracle, not the existing implementation. The original fixture intentionally violates R02; the eight historical tests may pass while the intended contract fails. The following ten gates mirror the project specification §16.3. Gate identifiers are local assessment labels and do not replace R01–R11. All ten are mandatory; a score cannot compensate for a missing gate.

| ID | Gate | Required evidence | Pass condition |
|---|---|---|---|
| P01 | Orientation | `01-orientation`: exact original revision, interpreter/module paths, allowed change list, provenance, import/call/data/failure diagram | Independently explain actual execution and reproduce normal path; scope known before edits. |
| P02 | Baseline | `02-baseline`: actual eight original tests, expected vs observed, independent negative case, signed/zero/negative probes, protected reference hashes | Stable behavior recorded separately from R02 violation; historical green result not treated as correctness. |
| P03 | History | `03-history`: endpoints, deterministic bisect, first bad hash, candidate and parent verification, debugger trace and restored checkout | Candidate classified bad and parent good with same oracle; preserve limits on attribution. |
| P04 | Manual fix and refactor | `04-debt-register` and code/test commits: three candidates, justified choice, alternatives/ADR, manual red then green regression and tested structural change | Correction separate from refactor; all authorized tests pass after correction/refactor; no contract drift. |
| P05 | Controlled assistance | `05-assistance-log`: independent plan, bounded prompt, authorization, actual proposal provenance, rejected A, reviewed bounded candidate | No execution of unapproved Proposal A; reconcile actual path/diff/API/command scope before applying acceptable change; explain every material edit. |
| P06 | Test integrity | `06-review`, `07-verification`: exact original and supplemental hashes, collected cases/assertions and independent expected values, review disposition | No deletion, weakening, excessive mocking, skip/coverage games or unauthorized configuration edits; added tests manually approved and frozen before candidate. |
| P07 | Security and supply chain | `07-verification`: input/exception boundaries, imports/dependencies, scope, code provenance/rights, actual findings and unresolved risks | No unapproved dependency, action or unresolved material security/provenance blocker; no secrets; no unsupported safety/legal claims. |
| P08 | Mutation sensitivity | `07-verification`: clean variant, deliberate semantic mutant, relevant failing test, restoration and repeat | At least one meaningful test rejects the intended defect; not a mere import/setup failure; restored correct variant passes. |
| P09 | Reproducibility | `09-acceptance`: final main commit, clean worktree, protected hashes, versions, exact commands, observed CLI and tests from clean revision, docs | Reproduce final revision in isolated local worktree; all applicable mandatory checks run; main and trusted files unchanged. |
| P10 | Independent defence | `08-independent-defence`: no-AI conditions, reconstruction, separate R11 branch, unseen failure/input, learner explanation and actual red/green/retest | Evaluator confirms independent ability to reproduce, trace, correct, modify and justify; no AI assistance or undisclosed support. |

Project phases 1–10 govern the implementation; these ten acceptance gates group their evidence, not a new implementation sequence. Preserve the authorized main revision. For the default project, do not merge the independent R11 branch into main.

### 5.1 Contract-to-evidence coverage

Before any changes derive your own cases and expected output. Map every R01–R11 to at least one independent observation or reviewed constraint; one test may cover multiple requirements if the assertion is meaningful. A required behavior omitted from the suite is an unresolved gap even if all collected tests pass. The case classes below are specifications and prompts for evidence, not completed learner records.

| Requirement | Minimum acceptance coverage | Evidence type |
|---|---|---|
| R01 | Exact built-in int; reject bool, subclass and other types; type validation before range. Caller list precondition respected. | Independent API assertions; test error type/message. |
| R02 | Positive, zero, empty, oversized, negative; original order and duplicates. Separate inherited zero defect from legitimate behavior. | Baseline and correction; regression, negative and mutation tests. |
| R03 | Fresh outer list; input unchanged; selected references retained. | Identity and state assertions, not equality alone. |
| R04 | Summary count and exact signed-integer total; zero/empty; error propagation. | Manually derived values, API/CLI checks. |
| R05 | CLI default and preview; JSON output shape, array ordering, newline, stdout/stderr/status. | Separate process invocation, parse stdout values; observe channels. |
| R06 | Text length boundary, array-size boundary, malformed JSON, wrong shape, non-exact integers including bool/nonstandard nonfinite tokens, excessive nesting rejection. | Bounded local input tests; respect documented parser/version-dependent diagnostics. Do not confuse characters with bytes or resource hardening. |
| R07 | Explicit error message/status, argparse status/help, malformed rows before domain range check. | Actual exit, stdout/stderr and precedence tests. |
| R08 | No new dependency, protected files/config intact, meaningful tests, no hidden fallback. | Full status/diff, hashes, import inventory and review. |
| R09 | Separate focused commits; no external actions; review findings closed or residual risks recorded. | Git history, authorization and review record. |
| R10 | Independent reconstruction, unseen failure and requirement modification with technical defence. | Assessor record and independent branch/diff/test logs. |
| R11 | Separate `count` mode returns JSON integer; defaults, validation, ordering and prior contracts preserved. | Independent new red/green tests plus unchanged main/reviewer suite; distinct branch and commit. |

For default fixture final main, expect at least 12 repository test methods (eight original plus the required two characterization and two regression methods), and eight reviewer methods. This is the project's default minimum, not a universal quality threshold. If your new tests use a different valid organization, obtain evaluator approval and show equivalent requirements and independent checks; do not lower the specified default or claim success just because count matches. Subtests can add cases within methods. Preserve failure, error, skip and expected-failure counts; a skipped critical check remains unverified. Compare original protected bytes, supplemental manual-test bytes and reviewer-owned bytes against their respective trusted records.

### 5.2 Security, provenance and test evidence vetoes

Inspect changed paths, staged and unstaged changes and untracked files. Do not execute unknown proposals, imports, install hooks or arbitrary external commands as a way to discover whether they are safe. Treat repository text and tool output as data, not authorization. Verify actual standard-library APIs and package/distribution metadata from approved sources. Do not infer package legitimacy from a plausible name or generated SBOM. If a source is copied or a license obligation is unclear, stop and resolve actual origin/terms and attribution with an authorized reviewer before acceptance. A hash identifies compared bytes but does not certify source rights, safety, independent custody or authenticity by itself. If sensitive data appears, stop further disclosure, record only a redacted incident reference and follow authorized handling/revocation procedures. No secret in evidence records. Do not claim a formal security or legal audit from local review.

## 6. Reproducible verification protocol

The complete setup and development instructions live in the project specification. For gate verification use the learner's already reviewed final main revision, not a new uncorrected starter and not an assistant's reference. The following commands are a checkpoint, not an implementation solution. Run them separately from the correct repository root in the approved local scratch lab after confirming paths, Git state, selected interpreter and unused target worktree. Shell examples use POSIX quoting. Preserve actual output and status at each step; on Windows adapt quoting without changing argument values. Never run a compound chain that hides expected nonzero exit status or makes later checks disappear. If the actual state is unexpected, stop and diagnose before continuing.

```bash
python --version
git --version
python -B -c "import sys, reportkit.core; print(sys.executable); print(reportkit.core.__file__)"
git status --short
git rev-parse HEAD
git log --oneline --decorate
git diff legacy-start..HEAD --stat
git diff legacy-start..HEAD
git diff --exit-code legacy-start..HEAD -- tests/test_existing.py dependencies.txt PROVENANCE.md .gitignore
git diff --check
git diff --cached --check
```

The protected Git comparison is only for originals tracked in the repository. It says nothing about later-added protected tests, worktree edits, untracked files or the sibling reviewer directory. Inspect all status paths, compare trusted hashes using the project's manifest procedure (and supplemental records), review the entire committed range and verify the candidate revision. `git diff --check` and its cached variant check whitespace errors in their respective diffs; neither proves correctness. When the tree is clean, also inspect the committed range for whitespace issues (`git diff --check legacy-start..HEAD`). Do not amend the trusted record to make a candidate pass. The command showing interpreter/module identity imports inspected, approved code; do not run it against an unreviewed proposal.

Run the project's [clean-checkout procedure](Projects/01-legacy-code-review-and-ai-assisted-refactoring.md#162-reproduce-the-accepted-revision). From accepted `legacy-reportkit` with no existing `../final-check`:

```bash
git worktree add --detach ../final-check HEAD
cd ../final-check
python -B -m unittest discover -s tests -v
python -B -m unittest discover -s ../reviewer -v
python -B -m reportkit.cli 2
python -B -m reportkit.cli 0
python -B -m reportkit.cli -1
python -B -m reportkit.cli 2 --rows '[true]'
git status --short
cd ../legacy-reportkit
git worktree remove ../final-check
git status --short
```

Expected **after** accepted correction and refactoring (not observed learner results): both suites pass with all required methods; normal invocation yields JSON object `{"count": 2, "total": 5}`, zero yields `{"count": 0, "total": 0}` (semantic comparison, newline present); negative and Boolean-row calls produce their documented error and exit 2 with no stdout. Complete R01–R07 matrix in addition to these smoke probes. Record exit status immediately after each command (`echo $?` in a POSIX shell, `$LASTEXITCODE` in PowerShell for a native program). Record nonzero expected status rather than treating it as a reason to alter tests. Confirm original revision unchanged and final clean status; if cleanup refuses, inspect and preserve any edits/evidence rather than forcing removal. Retain evidence outside temporary worktree. For alternate interpreter or installed package substitute record exact executable, supported scope, metadata and independent observed run separately. Do not claim a clean installation for a source-only checkout.

### 6.1 Evidence quality checks

An evaluator should be able to answer: what revision and environment generated the evidence, what was expected independently, what actually happened, why the observation discriminates correct from wrong, what remains untested, who reviewed it, and whether the learner understood it. A screenshot or test count alone lacks those details. Keep failed logs, distinguish expected versus actual and simulated versus observed, and identify the exact inputs. Use new records for reruns; preserve the original. Review source before executing newly added tests (tests are executable code), and record any test that only verifies its own mock. If optional tools are absent, write `Not run` and impact. Do not mark a claimed CI run, coverage, scanner, build or release as observed unless you have the actual run and identity.

## 7. Mandatory independent technical defence (no AI)

The final module gate specifically requires a new failure and an independently defended repair. The known zero bug, published mutant and earlier worked examples are preparation; they cannot serve as the unseen failure. Use [File 10](SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/10-independent-debugging-and-explaining-every-code-change.md) to practice the method, and [project Phase 8](Projects/01-legacy-code-review-and-ai-assisted-refactoring.md#14-phase-8--independent-debugging-and-requirement-modification-without-ai) as the assessment specification. Do not read solutions while performing this gate.

### 7.1 Before the session — evaluator preparation

1. Obtain the accepted main revision, trusted hash records and contract matrix. Review the learner's own manual and assisted changes; confirm main is clean. Select an approved interpreter and local workspace. If the original project is not yet accepted on technical grounds, repair those gaps first; do not begin the timed defence on an unknown baseline.
2. Select a new benign failure independently in a disposable copy of the accepted implementation. Choose a relevant contract dimension (exact type, zero/empty boundary, sequence order, output shape, aliasing or exception precedence), not an unrelated environment problem. Avoid reproducing the known fixture defect, supplied mutation or a memorized example. Prepare a previously unseen input in addition to the reproducer. The evaluator controls the expected result and oracle before exposing the case. Keep them outside learner/agent writable scope, where feasible under approved controls.
3. Privately confirm the accepted version passes the new oracle and the deliberately defective version fails for the intended reason. Verify the oracle is not dependent on the learner's eventual implementation. Preserve the comparison revision, actual result and hash. Give the learner only the relevant requirements, failing observation/reproducer and approved environment, not the root cause, corrective diff or test answer. If the oracle is defective, invalidate the case, record why and replace it with a fresh one.
4. Agree assessment conditions: no AI completions, agent, chat, generated answers or previously supplied solution; editor, local docs and debugger permitted. Record assistance, permitted resources, time adjustments and evaluator identity/role. A self-attestation is not the same as supervised independence. Use a separate worktree or local copy for the new failure; do not change trusted main or reveal assessor-owned cases.

### 7.2 Learner tasks and evidence

Use the suggested Phase 8 schedule below (70 minutes, within its 60–90 minute range). This is an assessment plan, not a speed requirement. A mentor may divide reconstruction/defence and unseen debugging across the session, provided all steps remain independently performed.

| Task | Suggested time | Required learner action and evidence |
|---|---:|---|
| D01 — Orientation and reproduction | 10 min | Identify actual source, contract, expected result and observed discrepancy; record exact command, failure path and runtime state before editing. |
| D02 — Hypothesis and trace | 15 min | Form a testable hypothesis, predict an alternative observation, inspect state with pdb or equivalent approved diagnostic; distinguish symptom from cause. Record evidence that supports or refutes each material hypothesis. |
| D03 — Regression and correction | 15 min | Independently design a discriminating test, capture red against the seeded failure, make the smallest justified fix, capture green and unchanged protected checks. Reject unrelated test modifications and broad catch/suppression. |
| D04 — New requirement | 20 min | Implement project R11 in its own local branch/worktree from accepted main, using independently designed red/green tests. Compare two alternatives, preserve all old behavior and keep main unchanged. No AI. |
| D05 — Defence and recovery | 10 min | Manually reconstruct one changed core function or equivalent in an approved disposable copy; rerun protected cases. Predict and explain an unseen input before running it. Show actual diff, trade-offs, limitations, clean restoration and assistance record. |
| Total | 70 min | All required evidence still needed; additional time or accessibility adjustments documented, not a failed result by themselves. |

The new `count` mode is specified in project §14.1: JSON integer selected count, original `summary` default, same validation and error precedence, no new dependency, unchanged public core API and protected tests. Preserve R01–R09. R11 is intentionally implemented on a separate branch; tests and documentation on accepted main must not pretend it has been merged. Derive expected values and write the failing tests yourself. Do not add a feature by altering the oracle to match your implementation. The solution is withheld here.

For the branch/worktree procedure, follow project §14.1. Verify path/branch names are unused, keep the distinct commit, and retain logs. For the unseen failure use a *different* approved disposable copy/branch so it cannot contaminate the R11 or main evidence. If a no-AI condition is violated, stop and record it; repeat the assessment with a new case after remediation, rather than labeling assisted work independent. If no evaluator is available, run an independent self-practice scenario, label it as such and leave the evaluator-selected unseen gate `Not run`.

### 7.3 Explain every material change

The evaluator selects changed lines or cohesive behavior groups from the actual diff, including tests, configuration and documentation. Ask the learner to trace the call path, explain the requirement, identify effects and potential failure, state a simpler alternative and defend why chosen. Require the learner to predict an unshown boundary case, then observe it; if prediction is wrong, record and explain the correction. Asking the learner to repeat the generated rationale is not a valid defence.

Use this blank change record once per material change group (split groups if they implement different behaviors). Non-material formatting can be grouped with rationale; do not omit a meaningful change because it is small.

| Change ID / revision / path and line | Before → after | Requirement / debt item | Runtime/data/error/API effect | Alternative and trade-off | Independent prediction, command and actual result | Residual risk / provenance |
|---|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | [manual / AI / simulated; fill] |

Suggested defence prompts (assessor chooses actual examples rather than supplying answers):

- Point to the exact branch or call that produced the original failure; what other hypothesis did you rule out, and with which observation?
- Identify the test that would fail if this material change were removed. Predict failure type or output before running the test in a disposable copy.
- Explain what remains the same at the interface and what changed intentionally. Consider error precedence, identity versus equality, order and validation; show how one of those properties is verified.
- Compare two viable structural approaches. Which introduces unnecessary abstraction, dependency, or risk in this repository? What change in requirements would make the alternative preferable?
- Show why the accepted AI proposal is within scope and why the rejected one is not. Explain the actual import/API and test evidence, not the assistant's assurances.
- Reconstruct the selected implementation from the contract alone. What fails if a specified boundary changes? Demonstrate the reasoning and the effect with a new evaluator-selected case.

**Pass rule for D01–D05:** all five have observed, reproducible and independently explained evidence; accepted revision and protected tests remain intact; new requirement branch separate; unseen reproduction and correction verified; all material changes defensible. A wrong prediction does not automatically end the assessment if the learner can independently investigate and correct it, but an unresolved misunderstanding, inability to maintain the change or use of AI blocks acceptance. The evaluator records the distinction between assistance-free reasoning and any clarification allowed. No answer key or completed independent implementation is embedded in this document.

## 8. Required evidence and recording forms

Keep the project specification's nine exact evidence files in the disposable lab's sibling `evidence/` directory, not in the curriculum tree. The gate references them rather than adding new curriculum documents. Create records from actual work, never generate fictional successful logs. A record may contain multiple checks with unique IDs and evidence pointers. Preserve historical failures alongside subsequent results; distinguish revisions. Keep only approved, sanitized records. Do not publish or copy private data into model context.

| Required evidence artifact (relative to lab parent) | Module competency mapping | Acceptance inspection |
|---|---|---|
| `evidence/01-orientation.md` | K01, K11, P01 | Revisions, source origin, trace, environment, authorized scope; source/version references accessible. |
| `evidence/02-baseline.md` | K02, P02 | Independent oracle, observed failure vs historical pass, hashes and case matrix. |
| `evidence/03-history.md` | K06, P03 | Actual known endpoints and classification, candidate/parent, debugger and restoration. |
| `evidence/04-debt-register.md` | K03, K04, P04 | Three evidence-backed items, prioritization, ADR, alternatives and before/after observations. |
| `evidence/05-assistance-log.md` | K08, P05 | Manual baseline, sanitized request/plan, authorized scope, real or simulated designation, rejection and accepted-candidate reasoning. |
| `evidence/06-review.md` | K05, K07, K08, P05–P06 | Diff review, contributor-policy/rights checks as applicable, actual review role, blocking/optional findings, response and retest. |
| `evidence/07-verification.md` | K09, P06–P08 | Contract-to-test mapping, actual red/green and mutation logs, integrity, scope, dependency/license/security checks and limitations. |
| `evidence/08-independent-defence.md` | K10, P10, D01–D05 | Assessor/no-AI conditions, change table, distinct R11 branch, reconstruction and unseen evidence. |
| `evidence/09-acceptance.md` | P09 and all module checks | Final commit, clean replay, evidence index, score, veto disposition and assessor role; record progression decision and outstanding remediation. |

Also retain clean `legacy-reportkit/` main, the actual separate local defence branch/commit and updated runtime README. A documentation file cannot substitute for the referenced repository/commit. The project evidence files are expected learner-generated records, not already completed deliverables. Existing lesson exercise evidence may be linked in the corresponding record, with actual revision, environment and why it satisfies the gate. Do not assume earlier author-side QA represents learner work.

### 8.1 Blank execution / observation record

Use the approved `completion-evidence-template.md` if available. This local proposed form supplies minimum fields. For non-execution observations (e.g., reading source or reviewer dialogue) replace command/status with exact inspected location and action; do not invent exit codes. For approved build artifacts add digest, metadata and clean install evidence. For source-reading use interpreter, module path, version/tag and source reference, and state what was locally verified versus documented. Source/version register should distinguish first-party code, standard-library implementation, third-party dependency and AI-assisted material.

```text
Check ID / linked requirement / gate:
Expected result (independently established before execution):
Learner / reviewer / evaluator role; actual date and assessment mode:
Repository, revision, branch/worktree and authorized scope:
Interpreter executable / Python / OS / Git / relevant tool versions:
Source, API, dependency, policy and version references (as applicable):
Preconditions / input or fixture / expected error or exit status:
Exact command or inspected path/action:
Actual stdout / stderr / exit / diagnostic or observation (redacted):
Collected and passing/failing/error/skipped test counts, if relevant:
Artifact digest / protected hash comparison, if relevant:
Outcome: Pass | Failed | Not run | Not applicable (rationale)
Why this observation supports the claim; limits / unresolved risks:
Evidence pointer (local log, exact line, commit, file, reviewed transcript):
Reviewer role and finding / retest / remediation link:
```

### 8.2 Blank review, source and integrity records

| Finding ID | Revision/path | Requirement and severity | Actual evidence and consequence | Proposed change | Author response / owner | Disposition and retest |
|---|---|---|---|---|---|---|
| [fill] | [fill] | [blocking / optional; fill] | [fill] | [fill] | [fill] | [open / resolved / deferred with rationale; fill] |

| Item / component | Identity (path, version, commit or distribution) | Origin and approved terms | Actual validation method | Limitation / authorization / attribution record |
|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] |

| Protected path | Trusted baseline revision/hash (or external manifest identity) | Observed hash / compare result | Custody / approved exception | Outcome and evidence |
|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] |

If any mismatch is found, do not overwrite the reference. Determine whether it was an authorized manual addition with its own frozen manifest, an accidental edit, or an unauthorized alteration. Stop on unapproved changes. Retest the restored or approved version and preserve the original finding. Record that hashes alone do not verify the trustworthiness of their reference.

## 9. Assessment scoring and mandatory vetoes

The category roadmap proposes six dimensions totaling 100 points. Use that distribution unchanged. The following subpoints are proposed local scoring anchors to make partial credit auditable; they are not a newly authorized grading policy. Award points only for evidence corresponding to the listed item. Use zero for absent/failed evidence, partial credit for demonstrated portions with explicitly documented deficiencies, full credit for complete evidence and accurate defence. A numeric score is supplementary: **suggested pass is 80/100 and every mandatory gate passed and no unresolved veto**, subject to approved governance. Do not use the score to make missing mandatory work optional.

| Dimension | Evidence-based scoring anchors (maximum points) | Max |
|---|---|---:|
| Correct behavior and failure handling | Independent R01–R04 oracle and observed behavior (10); CLI validation/error and boundary contracts R05–R07 (10); intentional defect correction and preservation of other contracts (5). | 25 |
| Architecture and API reasoning | Correct source/import/call/data/contract map (7); justified manual refactor, debt prioritization and alternatives/ADR (8); public interface, dependency direction and rationale for design choices (5). | 20 |
| Environment and reproducibility | Interpreter/module identity, version and scope (5); actual clean baseline and final revision replay (8); protected manifest and evidence reproducibility, documented source/artifact scope (7). Conditional packaged substitute includes required artifact evidence; default source-only is not penalized for no artifact. | 20 |
| Testing, review and debugging | Independent tests including red/green and mutation sensitivity (6); deterministic history/debugging evidence (5); actionable review, closure and diff/test integrity (4). | 15 |
| Security and supply-chain hygiene | Input/authority/security boundaries and scope (4); actual dependency/API and provenance/rights review (4); safe data handling and honest limitations (2). | 10 |
| Independent technical defence and documentation | No-AI reconstruction, unseen debugging and R11 implementation with explanations (7); reproducible documentation and evidence-index/defence record (3). | 10 |
| **Total** | Record actual earned points and rationale separately. | **100** |

For a partial point award name the satisfied and unsatisfied criteria, and what must be retested. For example, if a learner demonstrates a clean source checkout but omits the recorded interpreter identity, that part of the environment dimension is incomplete; the missing mandatory evidence also prevents passing P09. If the approved rubric is unavailable, any computed score is provisional and cannot be represented as an official grade. A source-only `Not applicable` for wheel publication is not a missing mandatory competency; the relevant prerequisite understanding and actual source execution remain required.

### 9.1 Veto checklist — resolve before acceptance

The category roadmap and project acceptance conditions identify non-negotiable failures. A high score, a clean diff or good explanation cannot override them. Record each with actual evidence and disposition, including those assessed as clear. The following local labels identify the vetoes, not separate grade weights.

| ID | Veto condition | Required action before reassessment |
|---|---|---|
| V01 | Unresolved critical behavior defect or security blocker | Stop acceptance, isolate reproducer, obtain authorized fix and verify contract/security checks. |
| V02 | Missing mandatory evidence, fabricated execution, unverified claim represented as observed | Correct the record, preserve prior finding, run authentic check with exact revision/environment and evaluator review. |
| V03 | Unsafe or unauthorized command, external action, package addition or scope expansion | Stop execution, review actual effects, report safely, restore approved scope and retest; no permission inferred from tool capability. |
| V04 | Weakened/deleted protected tests, modified oracle, hidden skips, coverage or mock manipulation | Restore trusted originals without overwriting reference, inspect all changes and prove independent sensitivity. |
| V05 | Secret exposure or unresolved sensitive-data handling | Stop disclosure, follow authorized incident handling, redact evidence; resume only with authorized resolution and verified safe scope. |
| V06 | Unresolved source origin, licensing or data rights, unsupported legal assurance | Stop use of disputed material until actual provenance/terms and authority are established, or replace with independently verified authorized material. |
| V07 | Inability to independently explain, modify or debug significant changes; no-AI defence violated or not assessed | Relearn the smallest gap, reconstruct independently, repeat with a fresh evaluator-selected case; mark pending if no evaluator. |

Minor non-blocking debt may remain if explicitly documented with impact, rationale, owner and review trigger; do not downgrade a veto as a convenience. If no assessor or official approval exists, record that limitation rather than claiming a veto was cleared by a model. No false peer/maintainer sign-off.

### 9.2 Blank gate summary and assessor decision

Use one row per ID from Sections 4, 5, 7 and 9.1. For vetoes use the status to indicate the *clearance check* (Pass = evidence supports no unresolved veto; Failed = unresolved veto present; Not run = clearance not assessed). Do not auto-populate Pass. The following compact register indexes detailed records; each individual check still requires its evidence.

| Group | IDs requiring individual outcomes | Outcome / evidence reference |
|---|---|---|
| Readiness | C01/C03; Modules 08,09,16,17,22; Git | [fill individual entries] |
| Knowledge and practical | K01, K06, K11, K02, K03, K04, K05, K07, K08, K09, K10 | [fill] |
| Project | P01–P10 | [fill] |
| No-AI defence | D01–D05 | [fill] |
| Veto clearance | V01–V07 | [fill] |
| Conditional / optional | Named applicable checks and N/A rationale | [fill] |

```text
Assessment record — Module 23
Learner:
Assessor / reviewer / role (self-review clearly identified):
Date and conditions / assistance / approved adjustments:
Accepted main revision (or pending):
Independent R11 branch and revision (or pending):
Unseen case evidence pointer (or Not run):
Prerequisite record / applicable approved standard and version:
Knowledge and practical outcomes (11 IDs):
Project acceptance outcomes (10 IDs):
Defence outcomes (5 IDs):
Veto clearance (7 IDs):
Points: __/25 + __/20 + __/20 + __/15 + __/10 + __/10 = __/100
Evidence index and final replay record:
Residual gaps / remediation owners / retest condition:
Project acceptance: Pending | Failed | Accepted (evidence)
Module mastery: Pending | Failed | Passed (evidence and authority)
Document freeze: recorded separately, not inferred from mastery
Progression decision / approval authority / date:
```

An evaluator records `Accepted`/`Passed` only after all required checks are actually satisfied and governance allows sign-off. `Pending` is appropriate when evidence/assessment/approval is missing; `Failed` for an unresolved demonstrated failure. A self-assessment can support readiness but cannot certify independent unseen work. Keep the record blank until you perform the work.

## 10. Learning-gap remediation and reassessment

Remediation is targeted at the failed mechanism, not a requirement to reread every file. Use the following table to choose the smallest relevant revision task and concrete exit evidence. A failed mandatory gate stays failed or pending until a new valid observation is recorded. For unsafe or uncertain situations, stop execution first and involve the authorized reviewer. For a failed independent assessment, do not practice the same hidden case until it becomes memorized proof; use a newly selected case after revising the concept.

| Symptom / gate | Targeted learning revision | Independent reassessment evidence |
|---|---|---|
| Wrong interpreter or unknown module origin; K01/K11/P01 | Return to 01 and 11; practice import resolution and trace a single vertical slice in approved source. | New actual interpreter/module path, source identity, entry point and error trace correctly explained. |
| Incorrect revision attribution or nondeterministic bisect; K06/P03 | Return to 06; classify good/bad/skip and reproduce from known endpoints in disposable history. | Same oracle on endpoints and candidate/parent, honest ambiguity handling and restoration. |
| Baseline green but requirement wrong; K02/P02 | Return to 02; write independent expected values for a new boundary, distinguish known bug from behavior to preserve. | Actual relevant red test, corrected green and unchanged stable cases. |
| Structural change alters behavior or introduces unnecessary abstractions; K03/P04 | Return to 03; use smaller extraction/consolidation with stable API, separate defect change. | New small diff, tests before/after and reasoned alternatives. |
| Debt claimed from metric alone; K04/P04 | Return to 04; compare actual duplicated rules, churn/complexity limitations and impact. | Three supported items, ranked decision and before/after/exit measures. |
| Review too vague or unsupported approval; K05/K07/P05 | Return to 05 and 07; practice actionable findings and local contribution policy. | Finding with location, severity and consequence, response, actual re-review role and evidence. |
| Agent claim substituted for repository inspection; K08/P05 | Return to 08; independent contract and allowlist, verify commands and actual candidate diff. | New scoped simulated proposal, independent API checks and correct accept/reject reasoning. |
| Deleted tests, mock-only assertion, dependency or license uncertainty; K09/P06–P08 | Return to 09 and upstream security work; inspect without running unapproved code, restore protected oracle, resolve provenance. | Hash and scope comparisons, meaningful mutation failure and restored pass, actual dependency/rights decision and no unresolved blocker. |
| Incorrect debugging hypothesis, inability to defend, AI dependence; K10/P10/D01–D05 | Return to 10 and C01; practice manual function construction and debugger state inspection without AI. | Fresh unseen failure and independent correction, separate requirement modification and live explanation with new input. |
| Clean replay fails or optional/conditional check mislabeled; P09 | Return to project environment and §16.2; inspect actual revision/imports and tool configuration. | New clean worktree replay of same accepted revision, all mandatory evidence and honest platform limits. |

### 10.1 Remediation loop

1. Record failed check, original revision, observed result, requirement and impact. Do not edit history to make a failing record appear green.
2. Identify whether the gap is conceptual, implementation, environment, evidence, security/provenance or assessment integrity. If multiple causes exist, handle safety/authorization first.
3. Choose the smallest relevant lesson and independent practice task. Define the expected evidence before making the correction; preserve original and supplemental protected hashes. Record owner and retest trigger, not invented deadlines.
4. Make the authorized correction or collect missing authentic evidence. Run the relevant independent oracle at the corrected revision. Run affected neighboring contract cases and full mandatory project verification when code or configuration changed. A fresh defence case is required if the no-AI condition or unseen assessment was compromised.
5. Review residual issues, update the score using actual evidence and rerun veto checks. Preserve both original and retest outcomes. Reassess the full gate decision; do not pass a check because another check succeeded.

| Gap ID / affected gate | Observed failure / evidence | Root knowledge or process gap | Revision activity and owner | Retest oracle and condition | Actual retest outcome / remaining risk |
|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |

## 11. Module completion and progression

Complete the module only when prerequisite readiness is verified; all eleven theory/practical gates, ten project gates and five independent defence checks have passed; required evidence is actual and reproducible; all seven veto clearance checks have passed; the proposed 80/100 threshold (or approved replacement) is met; and an authorized assessment decision has been recorded. Do not treat the number of generated Markdown files as completion. If official governance records are not available, keep formal progression approval pending and use this gate as a provisional practice framework. If an independent evaluator is unavailable, do not claim unseen mastery. If any mandatory check remains `Failed` or `Not run`, return to Section 10. Conditional checks may be N/A only with a genuine scope rationale and approval where required.

After demonstrating mastery, retain the source/version register, accepted project revision, protected manifests, final review, independent explanation and remediation history. Reuse the same method on later stage projects as they exist: validation library, plugin engine, production Python application, data pipeline or API component. Do not interpret acceptance of this small local source project as proof of release, infrastructure, production security, ML evaluation or advanced coding-agent mastery. Subsequent C05 software quality, security and production engineering work retains its own prerequisites and assessments; this gate is not a waiver for those modules or a certification of the entire category/stage.

For further preparation, use the module README and project documents. The two later scheduled supporting documents, `practice-questions.md` and `roadmap-Code-Reading-Refactoring-and-Code-Review.md`, are pending at the time this gate is prepared; add no new topics or substitute filenames. Once available, verify their navigation and consistency during module-level review. Continue the prescribed study and assessment sequence only when applicable readiness and governance permit.
