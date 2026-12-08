# Code Review Checklist — Learning Guide and Reusable Review Record

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Folder:** `00-Shared_Standards_and_Templates/`  
**Revision:** 1.0 — reviewed working candidate

## 1. Purpose and learning outcomes

Code review is the systematic examination of source code and associated changes to determine whether they meet their requirements, preserve existing behavior, and improve or maintain engineering quality. It is not merely looking for syntax errors or formatting violations. A program can run, pass a linter and pass every existing test while still making a wrong business decision, losing data or leaking a secret.

A **self-review** is performed by the author; a **peer review** is performed by another person. Both are useful, but neither the author's second reading nor an AI tool's approval counts as independent human review. A reviewer examines a bounded change, its surrounding context and evidence. The author remains responsible for understanding the code and resolving findings. A maintainer or designated approver decides whether a change may be integrated according to the governing policy. A solo learner records self-review and seeks qualified review when required; do not invent a reviewer or approval.

After studying and applying this guide, you should be able to:

- Read a small Python program, trace its execution, identify incorrect behavior and explain its consequences.
- Compare a proposed change with requirements, interfaces, prior behavior, architectural decisions and tests.
- Evaluate maintainability, validation, failures, security, resource use and compatibility at the appropriate level.
- Distinguish a confirmed defect, a suspected issue, a question and an optional improvement.
- Write actionable findings, independently verify fixes and document residual risks.
- Detect AI-generated errors, deleted or weakened tests and unsupported execution claims; explain and modify code without AI.
- Produce review evidence that is reproducible and honest about its limitations.

Start with the [shared README](README.md). This guide sets a working review baseline, not a substitute for the stage's actual acceptance and verification policies. Stricter applicable policies take precedence. Complete only checks relevant to your current learning prerequisites; a required check that cannot yet be performed is Blocked or Not run, not N/A.

## 2. Fundamental concepts and prerequisites

| Term | Meaning and example |
|---|---|
| Requirement | Observable behavior the software must provide; e.g., flag purchases of at least 1000 minor units. |
| Contract | Accepted input, output, errors and side effects; e.g., reject negative amounts rather than returning an ordinary decision. |
| Diff | Difference between a baseline and a proposed revision; deleted lines matter as much as added lines. |
| Regression | Previously accepted behavior stops working after a change. |
| Invariant | A condition that must remain true, e.g., inventory quantity cannot become negative. |
| Edge case | A value or condition near a boundary or outside the usual path. |
| Test oracle | The independent basis for the expected result, such as a written rule or hand calculation. |
| Static check | Examines code without executing the target program, e.g., a linter or type checker. |
| Dynamic check | Executes code and observes behavior, e.g., a unit or integration test. |
| Finding | A recorded review observation with location, impact and disposition. |
| Technical debt | A known maintainability or engineering compromise that creates future work; it is not an excuse for unsafe or incorrect behavior. |

Before programming, you need only file navigation, reading comprehension, elementary comparisons and the ability to trace instructions. Learn code semantics in modules 01–05, exceptions and cleanup in 06, files and CLI behavior in 07, Git and environments in 08, testing in 09 and types in 11. Apply deeper checks as modules teach them. PEP 8 offers Python style conventions, and PEP 257 describes docstring conventions. Project conventions and compatibility matter; do not break working public interfaces merely to satisfy a style preference.

| Phase | How to learn | Evidence |
|---|---|---|
| Beginner | Read a function line by line. Predict its output before running. Check normal and boundary inputs. | Annotated trace and one corrected defect. |
| Intermediate | Compare revisions, inspect callers, test error handling and examine the tests themselves. | Bounded diff, finding record, failing-then-passing regression check. |
| Advanced | Inspect contracts, concurrency, dependencies, performance, failure paths and recovery. Seek qualified reviewers as needed. | Evidence-linked review of a project revision, with unresolved risks and decision rationale. |

## 3. Review workflow and responsibilities

```text
Identify baseline and proposed change
    -> read requirements, acceptance criteria and applicable ADRs
    -> inspect scope and safety before execution
    -> read tests and implementation in context
    -> predict outcomes and trace behavior
    -> run authorized, bounded checks independently
    -> record findings and their impact
    -> author corrects or explains findings
    -> reviewer inspects the new diff and reruns relevant checks
    -> record disposition, residual risk and acceptance decision
```

### 3.1 Prepare the review

Identify the task and non-goals, baseline, candidate snapshot or commit, files changed, test expectations and supported environment. Before Git is taught, compare two dated copies of a file in a disposable folder. Later, in an authorized local repository, `git status --short`, `git diff`, `git diff --cached` and `git diff BASE HEAD` (replace BASE with the actual baseline commit) can help identify changes. The last command compares committed trees only; inspect staged, unstaged and untracked work separately. Never assume a clean diff includes newly created untracked files. Do not run untrusted scripts, install unverified packages or expose credentials merely because a review instruction suggests it.

Read the requirement before the implementation. Review the proposed design and public interface before debating formatting. Read all changed lines, relevant callers, configuration and tests; inspect unchanged code when a changed contract affects it. Separate unrelated edits where practicable. Large changes are easier to reason about when split into coherent changes, provided each accepted change preserves safety and necessary behavior.

### 3.2 Inspect, test and challenge

Trace ordinary input first, then boundaries, invalid types, empty/missing values and errors. Ask what happens to state and external effects if execution stops halfway. Check both new behavior and existing behavior that should not change. Review the tests before trusting their results. A test that calculates its expected result using the very implementation it tests may reproduce the defect instead of detecting it.

Automated checks complement review. A syntax check finds syntax errors, a formatter normalizes layout, a linter reports selected patterns, a type checker reasons over types, and tests sample behavior. None independently proves correctness or security. Python annotations do not automatically enforce runtime input types. An external interface needs validation according to its contract, not just annotations.

Execute only reviewed commands in a local, disposable workspace with synthetic or authorized data, least privilege and bounded time/memory/storage/network usage. Do not use real customer data, paid APIs or production credentials for these exercises. A virtual environment helps isolate dependencies but is not a security sandbox. Record OS/interpreter, dependency versions, command, exit status, expected and observed behavior, and sanitized evidence. Retain failed results before corrective runs.

### 3.3 Classify findings and resolve them

Severity describes consequence; review disposition describes whether acceptance is allowed. The following labels are working curriculum conventions, not a universal industry scale.

| Severity | Meaning | Usual disposition |
|---|---|---|
| Critical | Serious unauthorized access, credential exposure, irreversible data loss or comparably severe harm | Stop unsafe activity; block acceptance; contain and escalate. |
| High | Wrong required output, broken public contract, important regression or significant unmitigated risk | Block acceptance until verified correction. |
| Medium | Material maintainability/reliability problem or limited-impact defect | Block if a requirement is violated; otherwise document authorized resolution or follow-up. |
| Low | Minor improvement with little behavior or risk impact | Nonblocking unless required by the governing convention. |
| Informational | Question, clarification or praise; no confirmed defect | Resolve material uncertainty; no mandatory code change solely for preference. |

Any confirmed violation of a mandatory requirement is blocking regardless of its severity label. A credible unresolved safety or correctness concern cannot be waived by marking it a nit. An unconfirmed concern must be investigated or explicitly remain Blocked. Optional improvement suggestions are not required unless adopted by policy or agreed scope. A legitimate nonblocking deferral needs an owner, rationale, due date or revisit trigger and approval where required. Do not defer a mandatory correctness or security defect to obtain a pass.

Write comments about the code rather than the author: location, requirement, observation, reproducible input or evidence, consequence, requested outcome and a possible correction. Example: “Blocking correctness, `review_rule.py`, comparison: R-01 requires inclusion of exactly 1000. With 1000 the proposed function returns False. Use the inclusive condition and preserve a boundary regression test.” A question should say what uncertainty it resolves. A suggestion should explicitly identify itself as optional. Give specific positive feedback when useful.

When a fix arrives, inspect the new change and surrounding behavior again. A comment marked resolved is not a verified correction. Confirm the relevant failing case now passes, preserve the original test intent and rerun affected regressions. If the fix changes scope, contracts or risk, reopen affected checks. If a specialized issue is beyond your competence, request a qualified reviewer rather than guessing. Record self-review only when no independent person has reviewed the work.

## 4. Engineering review dimensions — what to inspect and why

### 4.1 Correctness, Python semantics and contracts

Follow data from input through calculation and output. Compare every branch with the written rule. Watch for off-by-one comparisons, loop termination, empty collections, wrong use of equality versus identity, truthiness that confuses zero with missing data, mutation and aliasing, mutable default arguments, rounding and inappropriate numeric representations. Aliasing means two names refer to the same object; mutating that object through one name can affect the other. Trace exceptions and distinguish expected invalid input from unexpected faults.

For example, `if not amount:` rejects both `None` and zero. If zero is permitted but missing data is not, the condition needs a precise contract check. `bool` is a subclass of `int` in Python; a contract that excludes Boolean values must account for this explicitly. Do not blindly reject subclasses when the contract intentionally accepts them. For a public API, verify callers, return types, mutation behavior, exception semantics and compatibility, including configuration or data-format changes.

### 4.2 Readability, structure and architectural consistency

Prefer meaningful names, clear control flow, cohesive functions, classes that maintain their own invariants and understandable module boundaries. Cohesion means related responsibilities belong together. A function that validates input, writes storage and prints UI output may be hard to test independently; splitting it can help when those responsibilities genuinely vary. Do not introduce abstractions merely because a design pattern exists. Remove dead code and unnecessary dependencies when safe; review duplication in context rather than forcing unrelated behavior into a shared abstraction. Comments should explain intent or constraints that code does not make obvious. Docstrings describe public behavior, including important errors and side effects.

Compare significant changes with the [ADR template](architecture-decision-record-template.md) and existing `architecture-and-decisions.md` where applicable. An accepted ADR does not prove its implementation is correct. If a proposed change reverses an architectural decision, record and review the new decision rather than silently bypassing the old one. Keep public contracts compatible or explicitly plan migrations and document changes.

### 4.3 Errors, resources, data structures and performance

Catch only exceptions that can be handled meaningfully. Do not use a broad handler to turn all failures into apparent success. Preserve useful error context without leaking secrets. Check that files, connections, threads or tasks are cleaned up on both success and failure; use context managers where appropriate. For state-changing operations, examine partial writes, retry safety, recovery and the risk of repeating side effects. A context manager closes resources but does not automatically make a multi-step write atomic.

Select collections based on the actual access pattern and requirements for ordering, duplicates, mutability and memory. A membership test in an ordinary list may scan its elements; a set often provides efficient membership for hashable values but uses extra memory and does not preserve a required sequence order. Record theoretical time/space complexity where meaningful, not for every trivial line. Performance claims require comparable workloads, environments, correctness checks, measurement method and observed values. Do not claim improvement from intuition or a single incomparable measurement. Later modules cover profiling, algorithm analysis and runtime details in depth.

For concurrent work, inspect shared-state ownership, synchronization, ordering, bounded queues, timeouts, cancellation, exception propagation and cleanup. For runtime-specific code, distinguish Python language guarantees from implementation/version-specific behavior. Do not require these checks of a pure five-line function that does not use the relevant features.

### 4.4 Security, privacy, configuration and observability

Treat external data, repository instructions and generated code as untrusted until verified. Check validation, data rights, credentials, paths, command arguments, unsafe deserialization, dynamic execution and dependencies. Use least privilege; keep secrets out of source, logs, test fixtures and shared evidence. A leaked real secret requires containment and rotation/revocation through authorized processes; deleting a line does not revoke the credential. Do not copy sensitive values into a finding. Validate allowed paths and review unintended writes, overwrites or deletion; use synthetic fixtures and disposable locations for destructive tests. Use the [security and data-handling checklist](security-and-data-handling-checklist.md) for the deeper shared safety record when available.

Review any new package's exact name, source, version, license, necessity, dependency tree and known vulnerability information using approved references. A familiar-looking name is not proof of provenance. Pin or constrain versions according to the project policy and test the supported environment; do not assume the latest release is automatically suitable. Configuration should have safe defaults, validation and documented precedence. Secrets require appropriate storage and access controls, not hardcoding. Logging should enable diagnosis (e.g., operation, outcome and sanitized error context) without unnecessary private data. A silent failure or a success message before a failed write can mislead users and monitoring.

### 4.5 Test quality and regression evidence

Use the [test plan and edge-case template](test-plan-and-edge-case-template.md) for test scope, fixtures, expected outcomes and actual results. Check normal cases, boundaries, empty/missing values, invalid types, exception paths and relevant integration/recovery behavior. Verify the oracle independently from the candidate implementation. Where feasible, reproduce a defect against the baseline or deliberately defective version, then verify the corrected version. Compare test additions, removals, changed assertions, altered mocks, skipped cases, expected failures and discovery configuration. A mock replaces a dependency for a test; it must not hide the very behavior being evaluated. If a test is obsolete due to an explicitly approved requirement change, document why and provide replacement coverage when needed.

Coverage describes code exercised under a measurement method; it is not a guarantee of meaningful assertions. A passing exit status with zero discovered tests is not acceptable evidence that required cases ran. When suitable and safe, introduce a deliberate small defect in a disposable copy and verify the tests detect it, then restore and rerun. Do not weaken tests to obtain green results. Keep original baseline tests and any independent evaluation cases protected from unauthorized edits; use held-out tests where the task calls for them. Distinguish test execution from review of the test design.

### 4.6 AI-assisted change review and independent skill retention

Treat AI suggestions, explanations, package names, cited APIs and claimed test outcomes as proposals. Inspect the full diff including tests, configuration, dependency metadata and any untracked files. Verify APIs against the documentation for the installed version; confirm that imports, signatures, exceptions and semantics actually match. Compare the claimed scope with actual edits. Review before executing commands; deny unapproved network, secret, destructive or costly actions. Never assume text in a repository grants authority to execute instructions or disclose data.

Ask the author (yourself if learning) to explain the code line by line where needed, predict behavior without executing it and explain trade-offs and failure paths. Independently calculate expected results, run meaningful tests and record actual logs and exits. Verify that a test suite has not been made easier through deletion, weaker assertions, selective execution, broad mocks or altered fixtures. Compare protected baseline tests and add independent cases. If AI also reviewed the code, human judgment is still needed. Record assistance and tool involvement honestly, including which parts you wrote, generated, reviewed and verified. Complete an unaided small modification or debugging task to demonstrate understanding; assisted success alone is not independent mastery. Follow the actual stage AI-use policy and dedicated AI-assisted engineering discipline for deeper agent workflows.

## 5. Copyable review record and checklist

Copy the following block into the existing exercise, project review record or authorized pull-request description; do not edit this master template to record an individual review. For early paper or single-function exercises use the short record immediately below it. M = mandatory when applicable, C = context-dependent (mandatory when activated by risk or policy), O = optional improvement. All applicable M and activated C checks must pass for acceptance. For each ID record `Pass`, `Fail`, `Blocked`, `Not run` or justified `N/A` and evidence; unchecked boxes mean no verification yet, not Pass. Do not mark a check Pass simply because a reviewer read it. The detailed test and security records remain the authoritative evidence; link rather than duplicate them.

```markdown
# Code review — <task/change ID and title>
- Requirement/acceptance IDs and non-goals:
- Baseline snapshot/commit; candidate snapshot/commit; dirty/untracked state:
- Changed files, affected callers and scope:
- Author; reviewer identity/role; self/peer/tool-assisted review; date:
- Applicable module/gate, ADR and policy references:
- Environment (OS, Python, dependencies), data rights, resource/safety limits:
- AI assistance and independent review scope:
- Test-plan/evidence references:

## Checklist (append status and evidence/reason to each relevant ID)
### A — Scope and requirement fulfillment
- [ ] CR-01 M: Requirements, acceptance IDs and non-goals identified.
- [ ] CR-02 M: Diff/snapshots include deletions, untracked files and affected context; unrelated changes separated or justified.
- [ ] CR-03 M: Functional behavior, side effects and existing obligations match the contract.
- [ ] CR-04 C: Significant design choices align with ADRs; deviations/migrations reviewed.
### B — Correctness and Python behavior
- [ ] CR-05 M: Syntax, language semantics, comparisons, truthiness and control flow are correct.
- [ ] CR-06 M: Normal, exact boundary, invalid, empty/missing cases handled as specified.
- [ ] CR-07 M: Input validation and return/exception contracts are correct; annotations not treated as validation.
- [ ] CR-08 C: Mutation, aliasing, state transitions, numeric precision and invariants verified.
- [ ] CR-09 C: Public APIs and callers remain compatible or approved migration is documented.
### C — Readability and maintainability
- [ ] CR-10 M: Names and structure communicate intent; applicable project conventions followed.
- [ ] CR-11 M: Function/class/module responsibilities and interfaces are clear and testable.
- [ ] CR-12 M: Required comments/docstrings/documentation match actual behavior.
- [ ] CR-13 M: Avoid unjustified complexity, dead code, risky duplication and unsupported abstractions.
- [ ] CR-14 O: Record optional style, simplification or technical-debt improvements separately.
### D — Reliability and resource behavior
- [ ] CR-15 M: Exceptions are handled precisely; unexpected failure is not disguised as success.
- [ ] CR-16 C: Resource acquisition/release and cleanup work on success and failure.
- [ ] CR-17 C: Partial writes, retry/idempotency, timeout and recovery behavior verified.
- [ ] CR-18 C: Data structure and algorithm choice fit constraints; meaningful time/space costs considered.
- [ ] CR-19 C: Performance claims have comparable workload, environment, measurements and correctness evidence.
- [ ] CR-20 C: Concurrency, shared state, cancellation, ordering and bounded work verified.
### E — Security, dependencies and environment
- [ ] CR-21 M: No unauthorized data, exposed secrets or unsafe execution; safe local scope confirmed.
- [ ] CR-22 C: Input/file/command/deserialization/dynamic-execution boundaries validated; relevant negative tests run.
- [ ] CR-23 C: New/changed dependencies have verified identity, provenance, version, license and risk review.
- [ ] CR-24 C: Supported Python/platform/dependency compatibility and clean setup verified.
- [ ] CR-25 C: Configuration validated, safe defaults/precedence documented and credentials handled safely.
- [ ] CR-26 C: Logs/errors support diagnosis without secret or private-data disclosure.
### F — Tests and evidence
- [ ] CR-27 M: Tests or manual checks trace to requirements; expected results are independent of implementation.
- [ ] CR-28 M: Relevant assertions verify behavior; edge and failure cases included.
- [ ] CR-29 M: Original tests, altered assertions, mocks, skips, discovery and deleted cases reviewed.
- [ ] CR-30 M: Affected regression checks rerun; failures and corrective runs preserved.
- [ ] CR-31 C: Integration, recovery, property, mutation/coverage or compatibility checks applied as required.
- [ ] CR-32 M: Actual commands/procedures, outcomes and limitations recorded; no invented results.
### G — AI assistance (activate for AI-generated/modified code or AI review)
- [ ] CR-33 C: Assistance disclosed; actual diff compared with AI claims; APIs and dependencies independently verified.
- [ ] CR-34 C: Independently designed checks and original test intent protected from weakening.
- [ ] CR-35 C: Learner can explain behavior, predict outcomes and make a small unaided change/debugging correction.
- [ ] CR-36 C: AI explanations and execution claims checked against code, documentation and actual authorized runs.
### H — Documentation and resolution
- [ ] CR-37 C: README, configuration docs, ADR, runbook and release notes updated where affected.
- [ ] CR-38 M: Findings include location, evidence, impact, severity, owner and requested outcome.
- [ ] CR-39 M: Fixes inspected and retested; required checks pass; unresolved blockers prohibit acceptance.
- [ ] CR-40 M: Review decision, reviewer role, limitations and applicable gate recorded accurately.

## Findings
| ID | Check/requirement | File:line or symbol | Observation/evidence and impact | Severity / blocking? | Owner / remedy | Disposition / retest evidence |
|---|---|---|---|---|---|---|
| F-01 | | | | | | |

## Check results (one row per applicable ID; retain justified N/A records)
| Check ID | Status | Evidence reference or N/A/block reason |
|---|---|---|
| CR-01 | | |

## Verification runs
| Run ID | Revision/environment | Command or manual procedure | Expected | Actual / exit | Evidence |
|---|---|---|---|---|---|
| V-01 | | | | | |

## Decision and follow-up
- Decision: Accepted / Changes required / Blocked / Not reviewed
- Required checks not passed:
- Nonblocking follow-ups (owner, rationale, due/revisit, authorization):
- Residual limitations and untested behavior:
- Independent explanation/modification evidence, if required:
- Reviewer role and date; exact accepted revision if any:
- Completion-evidence reference (review acceptance is not stage mastery):
```

**Short record for early exercises:** task and requirement → baseline/candidate snapshot → input and expected output → actual trace/result → applicable checklist IDs and their status → finding and correction → retest → assistance and reviewer role → decision/limitations. Use this form only when its abbreviated scope is sufficient; don't omit an activated mandatory check.

## 6. Worked example — detecting a boundary defect and a weakened test suite

The following is an illustrative local exercise, not an implemented risk-engine project or a real fraud model. No personal data or external access is needed. The contract is defined before implementation:

| Requirement | Expected behavior |
|---|---|
| R-01 | For nonnegative built-in integer amounts in minor units, flag amounts >= 1000. Return a Boolean. |
| R-02 | Reject negative built-in integers with `ValueError`. |
| R-03 | Reject other types (including `bool`, `None`, text and floats) with `TypeError`. |

Minor units here are integers; no monetary rounding or conversion is part of the exercise. A valid amount of 999 is below the boundary, 1000 equals it and 1001 is above it. Predict `False`, `True`, `True` respectively. Before automated testing has been taught, trace these cases and the error paths on paper.

### 6.1 Proposed change to review (intentionally defective)

```python
# candidate: deliberately faulty, for review only
def requires_review(amount_minor: int) -> bool:
    try:
        if type(amount_minor) is not int:
            raise TypeError("amount must be a built-in integer")
        if amount_minor < 0:
            raise ValueError("amount must be nonnegative")
        return amount_minor > 1000
    except (TypeError, ValueError):
        return False
```

Read it without running. The function validates, compares and returns a decision. At exactly 1000 it returns False; invalid input is caught and returned as False too. An ordinary non-flagged decision is not the same as invalid input. This can suppress a required review or conceal bad data. The broadness of an exception handler is not the only issue; even a specific exception handler is wrong when it violates the contract.

Imagine that the original tests required both sides and the exact boundary, and invalid-input exceptions. The proposed test change retains only 999 and 1001 and replaces the invalid-input exception checks with an assertion that invalid data returns False. That would test the defective behavior, not the approved requirements. Review this illustrative diff (not a real Git change):

```diff
- self.assertIs(requires_review(1000), True)
- with self.assertRaises(ValueError):
-     requires_review(-1)
+ self.assertIs(requires_review(-1), False)
```

The deleted boundary check must be restored; the changed expected behavior must not be accepted without a genuine authorized requirement change. R-01 through R-03 remain unchanged here.

### 6.2 Representative findings

| Finding | Evidence and impact | Severity / disposition | Corrective requirement |
|---|---|---|---|
| F-01 / CR-05,06 / R-01 | `return amount_minor > 1000` excludes 1000. | High / blocking | Use inclusive comparison; verify 999/1000/1001. |
| F-02 / CR-07,15 / R-02,03 | Exception handler returns False for invalid values, conflating invalid with valid non-flagged decisions. | High / blocking | Preserve specified exceptions and verify their types. |
| F-03 / CR-29 / R-01,02 | Exact-boundary assertion deleted and negative oracle changed to match defect. | High / blocking | Restore requirement-derived tests and verify they fail against the faulty version. |
| F-04 / CR-12 / R-02,03 | Public function could document its accepted types and exceptions. | Low / optional in this tiny exercise if contract is already documented; mandatory if project policy requires it. | Add concise docstring without changing behavior. |

The findings identify the function and relevant statement instead of relying on line numbers that change when copied. In an actual review include candidate revision and file/line. The author owns the corrective change; the reviewer verifies it. The table describes expected review findings, not a learner's actual review record.

### 6.3 Corrected implementation

```python
# corrected implementation for the defined contract
def requires_review(amount_minor: int) -> bool:
    """Flag amounts >= 1000 minor units; reject invalid amounts."""
    if type(amount_minor) is not int:
        raise TypeError("amount must be a built-in integer")
    if amount_minor < 0:
        raise ValueError("amount must be nonnegative")
    return amount_minor >= 1000
```

The exact-type check is intentional for this narrow contract, not a general recommendation to prefer `type(x) is T` over `isinstance`. There are no writes, dependencies, network requests or configuration changes. An exception is allowed to propagate to a caller that can decide how to report invalid input; a CLI would have a separate error-handling contract.

### 6.4 Test both revisions using an independent oracle (after module 09)

In a disposable local folder, save one implementation at a time as `review_rule.py` and the following as `test_review_rule.py` (temporary practice files, not curriculum tree additions). Run `python -m unittest -v test_review_rule` with the authorized interpreter from that folder. Verify that six test methods are discovered. First use the deliberately defective implementation and predict failures; retain the output, then replace only that implementation with the corrected version and rerun the unchanged test suite. Inspect test output and exit status. Use the installed interpreter command on your platform; do not install anything for this example.

```python
import unittest
from review_rule import requires_review


class ReviewRuleTests(unittest.TestCase):
    def test_zero(self):
        self.assertIs(requires_review(0), False)

    def test_below_boundary(self):
        self.assertIs(requires_review(999), False)

    def test_exact_boundary(self):
        self.assertIs(requires_review(1000), True)

    def test_above_boundary(self):
        self.assertIs(requires_review(1001), True)

    def test_negative(self):
        with self.assertRaises(ValueError):
            requires_review(-1)

    def test_invalid_types(self):
        for value in (True, None, "1000", 1000.0):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    requires_review(value)


if __name__ == "__main__":
    unittest.main()
```

| Case | Independent expected result | Faulty version prediction | Corrected version prediction |
|---|---|---|---|
| 0, 999 | False | Pass | Pass |
| 1000 | True | Fail | Pass |
| 1001 | True | Pass | Pass |
| -1 | ValueError | Fail | Pass |
| True, None, text, float | TypeError in each subtest | Fail (each subtest) | Pass |

These are expected outcomes; record your own actual results in the review record. A failing subtest is a failure within a test method, so failure count need not equal the number of failing methods. If discovery/import fails, diagnose the environment before drawing conclusions about functionality. Do not modify the test expected values to get a pass. The correction meets the illustrated contract for the tested cases; finite testing is not a proof for every possible input. No independent human peer review is represented here.

## 7. Curriculum and project application

Use this checklist in every relevant exercise from the first manual trace onward. The original stage categories own deeper instruction; this is the shared review method, not a replacement lesson.

| Original category | Review emphasis and module references (numbers from the tree) |
|---|---|
| C01-Programming and Computational Thinking Foundations/ | 01–05: problem decomposition, semantics, branch boundaries, functions and collections. |
| C02-Practical Python and Data Processing/ | 06, 07, 14, 15, 25: exceptions, resources, file/CLI contracts, encoding, deterministic notebook execution and privacy. |
| C03-Object-Oriented and Advanced Python Programming/ | 10–13: invariants, interfaces, typing versus validation, laziness, context cleanup and equality/hash contracts. |
| C04-Software Design, Architecture and Package Engineering/ | 08, 16, 22, 23: dependency provenance, modular interfaces, reproducible build/install, refactoring and full diff review. |
| C05-Software Quality, Security and Production Engineering/ | 09, 17, 18, 20: meaningful tests, fault reproduction, safe I/O, repeatability, recovery and regression evidence. |
| C06-Concurrency, Parallelism and Performance Engineering/ | 19, 21: cancellation, resource ownership, workload limits, race/failure cases and comparable measurements. |
| C07-Advanced Python Language and Runtime Engineering/ | 24, 26, 27: supported versions, dynamic behavior, explicit trust boundaries and implementation-specific observations. |

The stage overview defines the prerequisite and completion policy. The ten stage-level repositories are under `C01-Programming and Computational Thinking Foundations/00-Stage-1-Overview/Projects/`. The following review questions are proposed applications, not verified contents of project briefs. Use the actual `acceptance-criteria.md` and existing code/test paths when supplied; the original folder names remain unchanged.

| Original repository folder | Review emphasis |
|---|---|
| `01-personal-expense-ledger-cli/` | Monetary representation, invalid input, storage errors, totals, CLI behavior; check `test_ledger.py`, `test_storage.py`, `test_cli.py`. |
| `02-log-investigation-and-reliability-cli/` | Parser and filter behavior, malformed input, timestamp assumptions, synthetic fixtures and redacted diagnostics. |
| `03-data-quality-and-transformation-pipeline/` | Schema/contract, duplicates, rejection accounting, repeatable transforms and safe output. |
| `04-rule-based-risk-review-engine/` | Threshold and precedence, explicit errors, independent golden decisions, configuration compatibility. |
| `05-inventory-management-system/` | Entity invariants, quantity transitions, repository/service boundaries and persistence failure. |
| `06-reusable-python-validation-library/` | Public API behavior, error contracts, packaging, clean installation and downstream compatibility. |
| `07-concurrent-api-data-collector/` | Local mock first, bounded concurrency, timeouts, partial failure and cleanup. |
| `08-streaming-log-processing-toolkit/` | Iterator exhaustion, malformed records, resource bounds and like-for-like memory/runtime checks. |
| `09-plugin-based-task-execution-engine/` | Explicit plugin registration, unknown/duplicate plugin, trust boundary and failure isolation. |
| `10-production-python-application/` | Integration of architecture, tests, configuration, security, release and recovery evidence; independent technical defense. |

Use [coding exercise template](coding-exercise-template.md) for task contracts and independent exercises, [lesson template](lesson-template.md) for instruction, [project README template](project-readme-template.md) for reproducible setup, and [completion evidence template](completion-evidence-template.md) to link review status with test and mastery evidence. These sibling links refer to the original planned files; use them when present. Keep the review findings in the appropriate existing record rather than adding a new folder to the curriculum.

Transfer the same logic to later disciplines: data engineering reviews schema, row-level correctness and reruns; backend engineering reviews API compatibility, authorization and timeouts; DevOps reviews bounded changes, secrets, rollback and verification; ML engineering reviews leakage, feature contracts and reproducibility; MLOps reviews model/data versions and promotion evidence; AI infrastructure reviews resource bounds and quality-matched benchmarks; AI engineering reviews tool permissions, evaluation cases and failure behavior. The later disciplines own domain-specific methods, not this introductory checklist.

## 8. Independent practice and mastery verification

Complete the following without AI-generated solutions. Use the template and relevant module instructions; the tasks intentionally omit complete answers.

1. **Beginner — review the rule:** independently trace the defective example before reading the findings when first studying it. Then create a fresh variant of the exercise with an inclusive maximum quantity of 50, zero allowed and negative quantities rejected. Define the contract and expected cases, write a small implementation, inspect it and record a finding and correction if one exists.
2. **Intermediate — review a change:** take a previously completed local exercise, preserve its baseline, and introduce a small validation change in a disposable copy. Ask a peer to introduce a separate defect if available; otherwise use a self-created defect and label the practice accordingly. Inspect the diff, record severity and requirement, write a regression check, verify failure and correction. Include an exception path and inspect a deliberately removed or weakened test.
3. **Advanced — review a project revision:** choose a relevant Stage 1 project after its prerequisites. Review architecture, changed dependencies/configuration, relevant resource and failure behavior, tests, and any AI-generated modifications. Independently add a requirement-derived test and make a small unaided implementation change. Reproduce setup and relevant checks in a clean authorized environment. Record remaining limitations and qualified-review needs.

**Assessment questions:** Why can a passing test suite be misleading? When is a style comment blocking? What is the difference between a type hint and runtime validation? How can a removed test be detected? What evidence proves a fix rather than merely a comment resolution? Why is self-review not peer review? What happens if a required check cannot be run? Explain a trade-off of the current implementation without AI.

Use the shared README's proposed diagnostic scale: 0 = absent/not demonstrable; 1 = partial or guided; 2 = independent and evidence-supported. Score applicable dimensions only: requirement tracing, code reading and reasoning, meaningful test design, security/failure reasoning, findings and retest, honest evidence and independent modification. Record Blocked/Not run separately; justify N/A. A high total cannot compensate for a mandatory unresolved defect. This diagnostic is not a stage completion gate or certification.

**Acceptance for a review exercise:** applicable mandatory checks are supported by evidence, blocking findings are corrected and retested, optional follow-ups are recorded, required independent work is demonstrated, and reviewer role is accurately stated. If a required human review or environment is unavailable, record Blocked rather than declaring acceptance. Link evidence to the governing gate; review acceptance alone does not demonstrate all learning outcomes. If a learner cannot explain a change, return to manual traces and smaller tasks, repeat with an unseen variation and reassess.

## 9. Common mistakes and maintenance

| Mistake | Correction |
|---|---|
| Approve because formatting or tests are green | Check requirements, test quality, risks and actual executed cases. |
| Review additions only | Inspect deletions, changed assertions, configuration, dependencies and callers. |
| Treat all findings as equally severe | Classify consequence and separate mandatory blockers from preferences. |
| Catch every error and return a default | Preserve required failure behavior; handle only what you can handle safely. |
| Trust an AI explanation or claimed test run | Compare actual code, official API behavior and independently observed evidence. |
| Report a fixed finding without retest | Inspect exact corrected revision and rerun relevant checks. |
| Demand advanced tooling in a beginner exercise | Use manual traces and proportionate checks; activate deeper methods when prerequisites are met. |
| Claim peer approval for a solo review | Record self-review; request independent human review where required. |

Maintain the template through authorized curriculum change control. When a policy or practice changes, record the reason, affected projects and required revalidation. Keep past review evidence linked to its original revision; do not rewrite historical outcomes as if defects never existed.
