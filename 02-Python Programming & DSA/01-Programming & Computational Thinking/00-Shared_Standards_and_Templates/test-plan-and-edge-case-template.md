# Test Planning and Edge-Case Analysis — Learning Guide and Reusable Template

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Folder:** `00-Shared_Standards_and_Templates/`  
**Revision:** 1.0 — reviewed candidate  
**Audience:** Complete beginner progressing to independent, production-oriented Python engineering.

## 1. Purpose and learning outcomes

A test plan describes what you intend to verify, how you will verify it, the expected results, and the conditions for accepting the work. A test case is one concrete check. Edge-case analysis identifies inputs or conditions near the limits of the intended behavior, including unusual but valid inputs and invalid requests. The plan is prepared before implementation or before a change is tested. Actual results are appended only after execution. A plan is not evidence that a test ran.

Imagine a rule that sends transactions of 1000 units or more for review. Checking 500 and 2000 looks reassuring, but tells you nothing about whether 1000 itself is handled correctly. The requirement says that equality is included. A meaningful plan includes 999, 1000 and 1001; the expected values come from that requirement, not from the program. The same discipline applies to a file-size limit, retry count, batch capacity or numerical model input.

After studying and applying this file, you should be able to:

- Translate requirements, interfaces, state invariants and risks into identifiable verification cases.
- Derive expected outputs independently, including error behavior, side effects and cleanup.
- Select useful normal, boundary, empty, missing, invalid and failure cases without testing arbitrary combinations blindly.
- Trace a simple program manually, then write and execute meaningful automated assertions after the relevant prerequisites.
- Choose appropriate unit, integration and end-to-end tests; understand the limitations of mocks and coverage.
- Reproduce a failing test, investigate its cause, preserve the original evidence, correct the defect and rerun the original suite.
- Record test scope, source identity, dependencies, actual results, skipped cases, security findings and outstanding risks.
- Independently design a small test suite and defend its adequacy without relying on a generated solution.

This file is the shared test-planning workflow, not the detailed testing course, a formal software certification, a substitute for the project acceptance criteria or proof of learner mastery. Module 09 owns the detailed mechanics of testing and debugging. The actual module, project and stage governance policies take precedence. If a required policy is unavailable, its gate remains unresolved. The conventions here are proposed for this stage and may be applied at proportional depth.

Related shared standards: [folder orientation](README.md), [coding exercise](coding-exercise-template.md), [lesson design](lesson-template.md), [architecture decisions](architecture-decision-record-template.md), [code review](code-review-checklist.md), [security checklist](security-and-data-handling-checklist.md), [project README](project-readme-template.md), and [completion evidence](completion-evidence-template.md).

## 2. Foundations, prerequisites and learning progression

### 2.1 Essential terminology

| Concept | Meaning | Small example |
|---|---|---|
| Requirement | A stated behavior or constraint | Include equality at 1000 |
| Acceptance criterion | Observable condition for accepting a requirement | Returns actual Boolean `True` at 1000 |
| Test oracle | Independent basis for expected behavior | Rule approved before implementation |
| Test case | Setup, action, expected result and verdict | Supply 1000, compare result with `True` |
| Test suite | Collection of related test cases | Threshold, invalid type and negative amount cases |
| Fixture | Controlled input or setup | Synthetic file in a temporary directory |
| Assertion | Check that produces a test failure on mismatch | Check identity with `True` |
| Equivalence partition | Group of inputs expected to be treated similarly | Valid integers below threshold |
| Boundary value | Value at or adjacent to a domain or decision limit | 999, 1000, 1001 |
| Negative test | Deliberately invalid or adverse condition | Reject a string rather than silently convert it |
| Regression test | Test protecting an established behavior from future changes | Recheck equality after changing validation |
| Defect | Mismatch with a requirement or intended behavior | Equality incorrectly rejected |
| Coverage | Measurement of exercised code or specified items | Executed lines and branch destinations |
| Test double | Substitute for a dependency | Fake clock or local mock HTTP server |
| Flaky test | Test whose outcome varies without an intended change | Test relying on uncontrolled scheduling |
| Invariant | Condition that should remain true across relevant operations | Rejected withdrawal leaves balance unchanged |

A positive test is not necessarily one that expects `True`; it checks a valid scenario. A negative test passes when the required rejection or safe failure happens. A program can execute without crashing yet produce the wrong output. A test may fail because of a product defect, incorrect oracle, stale fixture, environmental problem or test bug. Investigate rather than immediately editing production code or expected values.

Verification asks whether the work meets specified requirements. Validation asks whether it meets its intended use. A function suite can verify arithmetic without validating whether the business rule is useful or fair. Both are scoped claims. A finite test suite generally cannot establish the absence of all defects.

### 2.2 What must you know first?

| Learning phase | Prerequisites | Practice and evidence |
|---|---|---|
| Beginner | Read a requirement, basic arithmetic, comparisons and paper tracing | Define inputs and outputs; predict expected results before running a script; capture output manually |
| Early programming | Variables, control flow, functions, collections | Write normal and boundary cases; identify wrong branches and unexpected mutation |
| Intermediate | Exceptions, files, modules, terminal, environments, basic testing syntax | Use `unittest` or pytest; check exception classes, isolated fixtures, CLI output and exit codes |
| Advanced | Interfaces, types, resource management, concurrency, profiling and packaging as taught | Integration, state transitions, deterministic failure injection, compatibility matrix, coverage and bounded measurements |
| Capstone | Applicable earlier modules and project-specific acceptance requirements | Requirements-to-tests traceability, release artifact verification, recovery, security and independent defense |

You can start with paper before writing a single Python test. If you cannot explain why a value is expected, revisit the relevant requirement or concept. After automated testing is introduced, learn to read the runner's output and to reproduce failures without assistance. Use an approved local interpreter and isolated workspace; no paid compute, public deployment or live service is required for this folder.

### 2.3 Quick diagnostic

Before a lesson on tests, answer: What does the inclusive rule require at equality? Is a blank string the same as an omitted argument? If a program raises an exception, can that be correct? What is different about a predicted result and a captured result? Can a screenshot of a green test run prove a different revision is correct? If you cannot answer, use a manual trace and requirement table before using automation. Review the result after practice, not merely after reading answers.

## 3. Engineering workflow for designing and executing tests

### 3.1 Begin with a contract, not with implementation

Define the component, user or caller, observable interface, valid domain, required errors, side effects and non-goals. Describe preconditions (what must be true before an operation) and postconditions (what must be true afterward). For stateful objects, define invariants and transitions. Specify units, precision, ordering, duplicate handling, missing values and resource budgets where relevant. An input type annotation is not runtime enforcement.

A vague requirement such as “handle invalid input” cannot determine an oracle. Ask whether invalid data must be rejected, skipped, transformed or quarantined; what exception, message, status or state change is expected; and whether later work should continue. Do not invent behavior on behalf of the requirement owner. Record unresolved contract choices as Blocked until resolved. If a contract changes, approve and version it separately from a defect fix.

Use stable local identifiers `R-xx` for requirements, `AC-xx` for acceptance criteria, `T-xx` for cases, `RUN-xx` for attempts and `DEF-xx` for defects. Qualify IDs by specification or plan version when crossing documents. One case may satisfy multiple requirements; one requirement may need multiple cases. Traceability is a many-to-many relation, not a score based on counting rows. Link the authoritative requirement rather than duplicating or renumbering it.

Example: R-01 says the threshold is inclusive. AC-01 requires correct decisions for the valid domain including equality. T-03 in the roadmap matrix tests equality. RUN-02 may later reveal a defect in that case. DEF-01 records the failure and a retest on a corrected revision. A completion evidence record links to these objects; it does not rewrite the plan.

### 3.2 Build a meaningful edge-case matrix

| Case family | What to ask | Example and expected behavior |
|---|---|---|
| Ordinary valid | Does the typical input meet the contract? | 500 returns `False` for review threshold |
| Boundary | Is the limit inclusive or exclusive? | 999 false, 1000 true, 1001 true |
| Minimum/maximum | Are limits defined, and what happens outside them? | 0 valid; -1 rejected; no invented upper bound |
| Empty | What does a present but empty value mean? | Empty text may be valid for a text field but not an integer |
| Missing | Is value absent, omitted, `None`, or a missing key? | Omitted function argument versus explicitly supplied `None` |
| Invalid type | Is coercion intended? | Exact integer contract rejects `True`, floats and strings |
| Malformed | Is syntax valid but semantic content invalid? | Valid JSON containing a forbidden field value |
| Duplicates/order | Is order stable, and are repeats allowed? | Duplicate inventory ID must follow documented rule |
| Numeric precision | Are rounding and special values specified? | Currency minor units; NaN/inf if floats are in scope |
| Unicode/encoding | What text and encoding are supported? | UTF-8 input and invalid encoding error policy |
| State transition | What changes, and what must not change? | A failed update preserves original inventory state |
| Dependency failure | How does it fail or recover? | Local fake client times out; bounded retry or clear error |
| Security boundary | Is an unauthorized operation denied safely? | Local synthetic invalid path; no real secret exposure |
| Resource boundary | Is work bounded? | Max permitted file size and one byte beyond |
| Regression | Can a known defect return? | Preserve equality case after comparison fix |

For integer range `[10, 20]`, test 9, 10, 11, 19, 20, 21 if appropriate, plus an interior representative. For floats, “one below” is not automatically subtracting one; use the contract's precision or a justified representable neighbor, and compare with a meaningful tolerance if approximate arithmetic is required. For strings, measure the specified unit (characters, bytes or another defined unit), not an assumed one. Do not create huge inputs or trigger harmful workloads to test a limit; use a small configurable bound or isolated synthetic fixture.

Partitioning is an efficient heuristic, not proof that all members behave alike. Interactions can break that assumption. Choose combinations based on risk (e.g., empty file and malformed header may be distinct). Distinguish impossible states from unsupported states. Record excluded cases with reason, rather than silently ignoring them. A required case cannot be marked N/A simply because implementation or tooling is missing.

### 3.3 Choose test levels and methods

| Level/method | Purpose | Example | Limitation |
|---|---|---|---|
| Manual trace | Understand control flow and expected state | Trace 999 and 1000 on paper | Not actual runtime execution |
| Unit | Verify small component in isolation | Function returns exact Boolean | Does not prove callers or deployment work |
| Integration | Verify real interaction between selected components | Read synthetic CSV, validate and write report | May omit full user journey |
| End-to-end / CLI | Verify the whole selected workflow through public interface | Execute CLI with fixture; check stdout, stderr, exit and resulting file | Slower and more environment-dependent |
| Contract | Verify behavior at an interface | Schema, error class, public API compatibility | Contract may itself be incomplete |
| Regression | Protect known requirement or fix | Boundary defect test retained | Only as strong as selected cases |
| Property-based | Check specified general property over generated examples | Sorting preserves length and element multiplicity | Not exhaustive or a mathematical proof |
| Controlled failure/recovery | Verify a known adverse event and recovery | Local timeout, denied write, cancelled task | Simulated fault is not proof of live failure behavior |
| Performance/resource | Measure bounded workload against stated budget | Peak memory and throughput for fixed synthetic input | Result limited to workload and environment |

A mock or stub can make failure handling deterministic and inexpensive. It cannot prove that the real dependency speaks the same protocol, has the same side effects or behaves under load. If the real interface is in scope, retain an integration test in a safe authorized environment, or mark it unverified. A simulated environment can produce real observed test results; the claim is still limited to simulation. Test implementation detail only if it is itself part of the contract; excessive internal mocks make refactoring unnecessarily difficult.

### 3.4 Prepare an independent oracle and meaningful assertions

A useful test has an arrange (setup), act (invoke), assert (compare) structure; include teardown when required. Calculate expected output from the specification or a separately justified reference. Do not compute it by calling the function under test a second time. Do not just compare a value with itself. For the worked rule, identity (`is True` or `is False`) checks the exact Boolean return type; equality alone would accept integer 1 or 0. For collections, assert order if promised, multiplicity, keys, mutation and other observable constraints. For expected errors, assert the type and any message or code explicitly defined in the public contract. Avoid requiring incidental message wording. Check that failure does not leave partial writes, leaked handles or unexpected state when relevant.

Golden files are saved expected outputs. Derive and review them independently, version them, and review differences rather than blindly regenerating them from the current implementation. A second implementation can act as a reference only if its own correctness and independence are justified. Formal algorithm proofs and brute-force differential methods belong to Stage 2; here they are awareness only.

Write down your expected results before running the test. If the result surprises you, determine whether the specification, expected result or code is wrong. Corrections to an incorrect oracle require an explicit rationale and review; do not modify tests just to make them pass.

### 3.5 Isolation, environment, fixtures and safety

Record the exact source revision (Git commit and working-tree state or hash/snapshot of relevant files), Python version, OS, architecture, dependency versions, test runner configuration, fixture version, commands and working directory. Do not invent commit IDs. Record changes to environment variables without their secret values. Tests should not depend on ordering or stale artifacts, machine-specific paths, real time, live services or global state unless that dependency is explicitly part of the test. Use fresh state per case, controlled randomness (record seed where relevant), a fake clock for deterministic time behavior, temporary directories for file fixtures, and context-managed resources. pytest's `tmp_path` provides a per-test temporary path; retention behavior is configured by pytest, so do not assume immediate secure deletion. When necessary, explicitly clean your own test artifacts safely. Verify cleanup on failure as well as on success.

Use synthetic data by default. Do not test live credentials, private logs, external services or another person's system without authorization. For database writes use isolated disposable fixtures and check transaction behavior; rollback may not reverse every external side effect. Never point a destructive test at production. Set resource bounds, timeouts, concurrency limits and a teardown plan before executing. Timeouts are not a guarantee that background work or child processes have stopped; verify cleanup if relevant. Review generated code and test fixtures under the security checklist before running them.

### 3.6 Execute, diagnose and record

1. Read the requirement and plan, check safety, confirm the source snapshot and environment, and collect/discover the intended tests.
2. Verify that the selected tests match the planned cases. A zero-test run, filtered-out required case, unexpected skip, xfail, unexpected pass, runner error or missing artifact must be investigated. Do not count a skipped or expected-failure test as verified behavior. Exact exit-code behavior depends on runner/version. pytest exit 5 means no tests were collected; exit 0 alone does not establish all required checks ran.
3. Execute the documented command, record stdout/stderr or sanitized log, exit status, case IDs, test counts, failures, skips and duration if useful. Record manual observations separately. The number of parameterized cases, methods and subtests can differ; specify what was counted.
4. Compare each actual result with its independent oracle. A failure is evidence, not an embarrassment. Save the smallest safe reproduction and identify the affected requirement.
5. Diagnose: reproduce with the same source and input; inspect trace or stack; classify requirement ambiguity, product defect, test defect or environment issue; change one factor at a time. If using a debugger later, inspect state rather than changing code randomly. Do not disclose sensitive input in diagnostics.
6. Record defect impact, severity, root cause or current hypothesis, proposed fix and owner. Review the change and any test modification. Re-execute the failing case and related cases; then run the required regression suite on the corrected revision. Preserve the before/after evidence and test identity. Retest the built artifact if that is the deliverable.
7. Evaluate exit criteria; record remaining risks, untested behavior and evidence links. Submit the result to the relevant module/project gate. Do not claim a peer approved your work if it was self-reviewed.

### 3.7 Coverage, robustness and performance: progressive depth

Statement coverage counts measured statements exercised. Branch coverage measures the possible source-line transitions observed by a coverage tool. A branch-complete run does not mean every decision outcome, Boolean combination, numerical boundary or state sequence has been evaluated. A test with no meaningful assertion may execute every line. Coverage is a diagnostic to find unexercised behavior, not a substitute for requirements and oracles. Report the measurement scope, exclusions, tool version and denominator. Do not use a universal 100% threshold or weaken assertions, delete tests, exclude files or mock away behavior to improve metrics.

After module 09, use parameterization to share test logic while keeping distinct IDs. Later, use property-based testing with Hypothesis if approved and introduced; generated inputs should satisfy the stated domain and properties should express independent requirements. Save a minimized failing example as regression evidence. A controlled mutation (e.g., replacing an inclusive comparison in a disposable copy) is a useful check that a test detects that fault. A mutation campaign is more elaborate and may contain equivalent mutants; a single caught mutation does not establish a mutation score or complete test adequacy.

For performance tests after the relevant module, define workload, size and distribution, baseline, warm-up, number of trials, hardware and runtime, elapsed time versus CPU time, peak memory measurement and variability. Compare like-for-like, preserving correctness. Avoid claiming a speedup from one noisy measurement or ignoring failed runs. For concurrency, define state invariants, controlled scheduling or coordination, deadline and shutdown behavior; repeated passes do not prove race freedom. Do not use sleep-based timing as the sole oracle. Security tests should be bounded and authorized, and performance failure must not be allowed to consume unlimited resources. No performance benchmark is required for the tiny example in section 5.

## 4. Reusable test plan and edge-case templates

The copyable forms below are alternatives, not two mandatory documents. Choose the compact form for a small exercise. Use the comprehensive form for multi-component or risky work. Within either, M = required baseline, C = required when applicable, O = optional. A C field is not optional when its trigger is present; give a reason for N/A. Stricter course policies override these conventions. Keep canonical evidence in one record and link it from other documents. Place the filled plan in the appropriate existing learning/project record; this shared file stays reusable. Do not introduce new curriculum files or folders without authorization.

### 4.1 Compact form (copy and fill)

````markdown
# Test plan — [feature/exercise]
- Plan ID/version, objective ID, discipline/stage/category/module/file (M):
- Requirement/acceptance references and source identity (M):
- Interface, input domain, output/error and side effects (M):
- Scope, risks, exclusions and unresolved contract decisions (M):
- Expected case derivation (M):
- Environment, fixture, command or manual steps (M; versions where applicable):
- Safety and cleanup (M; proportionate):

| Case ID | Req/AC | Input/setup | Expected and basis | Actual/run ref | Status |
|---|---|---|---|---|---|
| T-01 | R-01/AC-01 | [valid] | [result and reason] | Not run | Not run |
| T-02 | R-01/AC-01 | [boundary] | [result and reason] | Not run | Not run |
| T-03 | [ID] | [invalid/empty/missing] | [error or result] | Not run | Not run |

- Applicable case families omitted and reason (M):
- Execution ID, source version, counts, exit status, sanitized evidence (M after run):
- Defect, correction and regression record (C if failure/change):
- Independent assessment, assistance and unresolved risks (M):
- Acceptance criteria, gate result and next action (M):
````

### 4.2 Comprehensive form (copy and fill)

````markdown
# Test plan — [component/release]
## A. Identity and ownership (M)
- Plan ID/version/date; author, executor, reviewer or self-review:
- Discipline/stage/category/module/subcategory/file, objective and prerequisites:
- Component, repository/source snapshot, branch/commit/dirty status or hashes:
- Governing requirement, acceptance, security and completion references:
- Change under test, prior plan/defect IDs and decision record if applicable:

## B. Scope and risk (M)
- Intended functionality and consumer:
- In scope, excluded scope with justification, assumptions and constraints:
- Criticality, failure impact, trust boundaries and resource/safety limits:
- Open contract questions, dependencies and admission blockers:

## C. Requirements and contracts (M)
| R/AC ID | Observable behavior | Domain/error/side effects | Priority | Oracle/reference | Cases |
|---|---|---|---|---|---|
| R-01/AC-01 | [behavior] | [contract] | Required | [independent basis] | T-01 |
- State invariants/transitions and cleanup guarantees (C):
- Interface compatibility, schema, units, precision and ordering (C):

## D. Strategy, tools and environment (M)
- Manual/unit/integration/end-to-end levels and their purpose:
- Source/artifact version, OS, architecture, Python, dependencies, runner/version:
- Workspace, exact commands, working directory, configuration and test selection:
- Fixture origin, version, synthetic data and allowed usage:
- Oracle construction, fixture isolation, randomness/time controls:
- Mocked versus real dependencies, authorized targets and limitations (C):
- Resource cap, timeout, cleanup, recovery and verification of cleanup (C):
- Compatibility matrix, benchmark conditions or concurrency controls (C):

## E. Planned test and edge-case matrix (M; add rows as needed)
| ID | R/AC | Level/family | Setup and input | Action | Expected and oracle | Priority |
|---|---|---|---|---|---|---|
| T-01 | R-01/AC-01 | Unit/normal | [fixture] | [invoke] | [result; reason] | Required |
| T-02 | R-01/AC-01 | Unit/boundary | [limit] | [invoke] | [result; reason] | Required |
| T-03 | [ID] | Negative | [invalid] | [invoke] | [error/state] | Required |
- Check valid, below/at/above limits, empty, absent, invalid types/values, malformed,
  duplicates/order, failures, state, security, cleanup, performance and regression.
- For each relevant family missing from matrix: add cases or justify N/A.
- Record deferred required cases as Blocked, not N/A.
- Protected assessment cases and custody (C; do not disclose hidden expected answers):

## F. Entry, execution and observations (M)
- Entry: approved scope, source identity, oracle review, safe fixtures, environment:
- Run ID/date/executor, revision, tool versions, test selection and exact command:
- Collection count, executed count, passes, failures/errors, skips/xfails/xpasses:
- Exit status, sanitized log path, fixture/source/test artifact hashes where useful:
| T-ID | RUN-ID/source | Expected reference | Actual observation | Status | Evidence |
|---|---|---|---|---|---|
| T-01 | [run/rev] | [matrix] | Not run | Not run | [none yet] |
- Manual trace/inspection evidence separately labeled:
- Coverage scope, denominator, exclusions and limitations (C):
- Performance/operational observations, units and workload (C):

## G. Defect investigation and regression (C if finding/change)
| DEF-ID | R/T/run | Observed mismatch/impact | Severity/owner | Root cause or hypothesis | Fix revision | Retest and regression ref | State |
|---|---|---|---|---|---|---|---|
| DEF-01 | [IDs] | [expected vs actual] | [classification] | [cause] | [revision] | [new run] | Open |
- Test/fixture/oracle changes, reason and review:
- Preserve failing evidence and rerun original relevant checks:
- Residual risks, untested failure modes and remediation owner/due date:

## H. Exit criteria and approval (M)
- Required cases collected and actually verified; failures and skips resolved:
- Contract, security, code review, cleanup and project criteria satisfied:
- Untested/blocked items and any authorized exception with scope/owner/expiry:
- Regression evidence on accepted revision or artifact:
- Independent reproduction or self-review limitations, assistance disclosure:
- Independent learner explanation/implementation evidence where required:
- Gate decision (Pass/Fail/Blocked/Not run), reviewer, date and next action:
- Link canonical completion evidence and progress tracker entry:
````

### 4.3 Field usage and gate interpretation

| Field group | Why it matters | Completion check |
|---|---|---|
| A–B | Binds a claim to a target and bounded scope | Can another person identify the work and its risks? |
| C–E | Prevents self-confirming tests and gaps | Does every required contract have an observable case or justified verification method? |
| F | Distinguishes expected results from actual evidence | Are intended cases collected, executed and matched to the correct revision? |
| G | Makes correction auditable | Can you reproduce the defect and verify the fix without weakened tests? |
| H | Makes acceptance explicit | Do all applicable mandatory requirements pass; are limitations and reviewer roles honest? |

Use `Pass`, `Fail`, `Blocked`, `Not run`, and justified `N/A` as in the shared README. Record runner-specific skips, xfails, errors and test selection as observations, then evaluate the corresponding case against its actual requirement. Pass means the identified check was performed and met the expected criterion. Fail means an observed mismatch. Blocked means required verification cannot proceed. Not run means planned but not performed. N/A requires evidence of non-applicability. A missing mandatory check, skipped critical case, unresolved defect, unavailable governing gate or unapproved material risk cannot be averaged away by a high pass rate. A reviewer may authorize an exception only within applicable policy; the learner cannot self-waive a binding security or acceptance requirement. Link the evidence to [completion evidence](completion-evidence-template.md), review findings to [code review](code-review-checklist.md), and any risk/security finding to [security checklist](security-and-data-handling-checklist.md).

## 5. Worked example — requirement-derived review-rule test plan

### 5.1 Specification and planned cases

This is a synthetic teaching example using the rule in the supplied roadmap. It is not a real transaction system. Plan ID `TP-DEMO-001@1.0`; sample objective: independently design and verify the boundary and invalid-input behavior. Study this demonstration after functions, exceptions and basic test syntax; before those lessons, do the table by hand. Do not count the instructor's runs as your own.

| ID | Contract |
|---|---|
| R-01 | Built-in nonnegative integers return the Boolean `True` at or above 1000, `False` below 1000. |
| R-02 | Negative built-in integers raise `ValueError`. |
| R-03 | All other types raise `TypeError`, including booleans and integer subclasses. |
| R-04 | Supplemental from the guided exercise: deterministic, no mutation, external calls, I/O or mutable global state. |
| R-05 | Supplemental from the guided exercise: one required argument must be provided. |

Type is checked first; `bool` is a subclass of `int`, so use exact type checking for this specific contract. The function does not accept numeric strings or coerce them. No upper amount limit is specified; no giant adversarial integers needed. No external files, network, permissions or state transitions are relevant. No timing SLA exists. Expected results come from the contract, not the function implementation. AC-01: all required case results match; AC-02: relevant no-side-effect inspection and tests pass; AC-03: targeted defect detected and unchanged full suite passes after restoration. These AC identifiers are local to this illustrative plan.

The first eight test IDs preserve the original roadmap matrix. T-09 through T-16 are extensions to match the more comprehensive exercise and evidence examples; no original ID has been silently renumbered. Each row's result is initially `Not run` for the learner; the author's observed runs are separate below.

| ID | Requirement | Input/setup | Expected | Basis | File 04 equivalent |
|---|---|---|---|---|---|
| T-01 | R-01 | 0 | `False` | Minimum valid, below | T-01 |
| T-02 | R-01 | 999 | `False` | One below | T-03 |
| T-03 | R-01 | 1000 | `True` | Equality included | T-04 |
| T-04 | R-01 | 1001 | `True` | One above | T-05 |
| T-05 | R-02 | -1 | `ValueError` | Negative rejected | T-06 |
| T-06 | R-03 | `"1000"` | `TypeError` | Text not int | T-07 |
| T-07 | R-03 | `True` | `TypeError` | Boolean excluded | T-08 |
| T-08 | R-03 | 1.5 | `TypeError` | Float excluded | T-09 partition, not same input |
| T-09 | R-03 | `None` | `TypeError` | Explicit missing sentinel | T-10 |
| T-10 | R-03 | `""` | `TypeError` | Empty text | T-11 |
| T-11 | R-03 | int subclass instance | `TypeError` | Exact type policy | T-12 |
| T-12 | R-05 | No argument | `TypeError` | Required call argument | T-15 |
| T-13 | R-04 | 1000, 999, 1000 | `True`, `False`, `True` | Deterministic | T-13 |
| T-14 | R-04 | 1000, captured Python streams | Both empty | No print/error output | T-14 |
| T-15 | R-01 | 500 | `False` | Ordinary valid amount | T-02 |
| T-16 | R-03 | 1000.0 | `TypeError` | Integral-valued float still wrong type | T-09 |

T-13 checks selected repeated calls and T-14 checks captured Python standard streams only, not all I/O. Review the source to verify absence of external calls, mutation and mutable global state within the inspected function. These cases are public teaching examples, not an independent protected assessment. The broader acceptance policy is not available; no stage gate is claimed.

### 5.2 Manual trace and implementation

| Input | Exact int? | Negative? | Threshold comparison | Expected |
|---|---|---|---|---|
| 999 | Yes | No | False | `False` |
| 1000 | Yes | No | True | `True` |
| -1 | Yes | Yes | Not evaluated | `ValueError` |
| True | No | Not evaluated | Not evaluated | `TypeError` |

Save the following two files in a disposable local exercise workspace, not in the shared standards folder. The first is the component under test, `review_rule.py`:

```python
def is_review_required(amount: int) -> bool:
    """Return whether a valid amount reaches the review threshold."""
    if type(amount) is not int:
        raise TypeError("amount must be an integer")
    if amount < 0:
        raise ValueError("amount must be non-negative")
    return amount >= 1000
```

The second is `test_review_rule.py`. `pytest.param` labels cases, `pytest.raises` checks exception class (or subclass), and `capsys` captures Python standard streams for the test. `assert ... is expected` checks identity with the expected Boolean. The expected values are written directly from the table; they are not computed by the implementation. `DerivedInt` is a minimal class used only to verify the exact-type contract. Revisit it after class basics if needed.

```python
import pytest
from review_rule import is_review_required


class DerivedInt(int):
    pass


@pytest.mark.parametrize("amount, expected", [
    pytest.param(0, False, id="T-01"),
    pytest.param(999, False, id="T-02"),
    pytest.param(1000, True, id="T-03"),
    pytest.param(1001, True, id="T-04"),
    pytest.param(500, False, id="T-15"),
])
def test_threshold(amount, expected):
    assert is_review_required(amount) is expected


def test_T05_negative():
    with pytest.raises(ValueError):
        is_review_required(-1)


@pytest.mark.parametrize("amount", [
    pytest.param("1000", id="T-06"),
    pytest.param(True, id="T-07"),
    pytest.param(1.5, id="T-08"),
    pytest.param(None, id="T-09"),
    pytest.param("", id="T-10"),
    pytest.param(DerivedInt(1000), id="T-11"),
    pytest.param(1000.0, id="T-16"),
])
def test_invalid_type(amount):
    with pytest.raises(TypeError):
        is_review_required(amount)


def test_T12_omitted():
    with pytest.raises(TypeError):
        is_review_required()


def test_T13_repeat():
    results = [is_review_required(x) for x in (1000, 999, 1000)]
    assert results == [True, False, True]
    assert all(type(x) is bool for x in results)


def test_T14_no_output(capsys):
    is_review_required(1000)
    captured = capsys.readouterr()
    assert captured.out == ""
    assert captured.err == ""
```

### 5.3 Execution procedure and targeted defect drill

Use your approved Python environment; check `python --version`, `python -m pytest --version` and, if using coverage, `python -m coverage --version`. pytest and coverage.py are third-party packages. Install approved versions only after the package and environment lessons, following the project dependency instructions; do not install unknown packages or use administrator privileges. The author used already installed tools and no network. If you do not have them, do the manual trace or adapt the cases to the standard-library `unittest` after module 09; record which method you used.

Run from the directory with both source files. The tested Linux/POSIX shell setup disables third-party pytest plugin autoload and bytecode writes for the exercise; it does not make arbitrary code safe. Remove any uncontrolled pytest option overrides before testing. In PowerShell use `$env:PYTEST_DISABLE_PLUGIN_AUTOLOAD = '1'` and `$env:PYTHONDONTWRITEBYTECODE = '1'` in the exercise session instead; this adaptation was not tested on Windows. Check the working directory and approved workspace first.

```bash
export PYTEST_DISABLE_PLUGIN_AUTOLOAD=1
export PYTHONDONTWRITEBYTECODE=1
unset PYTEST_ADDOPTS
python -m pytest --collect-only -q -p no:cacheprovider test_review_rule.py
python -m pytest -q -p no:cacheprovider test_review_rule.py
```

Expected collection: 16 cases; expected full baseline: 16 passes, no failures or skips. Record actual results yourself. Keep a copy of the original code and unchanged test file. In the disposable source only, change `>= 1000` to `> 1000`. Do not make this change to real project code. Rerun the full suite. Expect T-03 and T-13 to fail because equality is excluded. The test harness must remain unchanged. Save the failure record, restore the exact original implementation, then rerun all required tests. Compare the source and test versions before and after. If an unexpected result occurs, check the imported module, source path, test selection and environment. Do not weaken expected outputs to repair a defect.

Optional advanced drill, only after coverage is introduced: while the disposable defect is present, select four tests that omit equality. The following command deliberately demonstrates insufficient test selection; **never use it as the release gate**. `coverage run --branch` measures execution in the specified source module; `coverage json` exposes separate statement and branch counts.

```bash
python -m coverage run --branch --source=review_rule -m pytest -q -p no:cacheprovider 'test_review_rule.py::test_threshold[T-02]' 'test_review_rule.py::test_threshold[T-04]' test_review_rule.py::test_T05_negative 'test_review_rule.py::test_invalid_type[T-06]'
python -m coverage report -m
python -m coverage json -o coverage.json
```

The selected values 999 and 1001, one invalid value and one invalid type execute all measured lines and branches in this implementation, but they omit the equality condition. A percentage of 100% can coexist with the known defect. Do not generalize the measured branch opportunities into every possible predicate outcome or input combination. Restore source even if a command fails. Retain only sanitized evidence and remove the disposable workspace when finished according to the security checklist.

### 5.4 Author-observed execution record (not learner evidence)

The author executed the exact code blocks above using CPython 3.13.5, pytest 9.0.2 and coverage.py 7.13.3 on Linux x86-64. Source and test hashes, exact commands and logs are in the separate individual review report. No Git commit or peer sign-off is claimed. Tests ran in separate subprocesses with plugin autoload disabled; the original test file was unchanged. Observations:

| Run | Scope/revision | Collected/executed | Actual | Exit | Interpretation |
|---|---|---:|---|---:|---|
| RUN-01 | Collection, original | 16 collected, 0 executed | All expected IDs discovered | 0 | Collection only, not acceptance |
| RUN-02 | Full, original | 16 | 16 passed | 0 | Baseline behavior verified in scope |
| RUN-03 | Full, deliberate comparison defect | 16 | 14 passed, 2 failed | 1 | T-03 and T-13 detected defect |
| RUN-04 | Selected four, defective | 4 | 4 passed | 0 | Misleading success for partial scope |
| RUN-05 | Coverage reports for RUN-04 | N/A | 6/6 statements, 4/4 branch destinations; 100% each | 0 | Measured source only, not a correctness verdict |
| RUN-06 | Full, restored | 16 | 16 passed | 0 | Regression passed for selected full matrix |

No skips or xfails were reported in the execution suites. DEF-01: equality returned `False` instead of `True`; repeated sequence returned three `False` values. The cause was the deliberate exclusive comparison. Restoring the inclusive comparison fixed it; source and test hashes matched the original. This is actual author-side execution of synthetic code, not independent peer assessment or evidence of live software quality. Source inspection supports no external calls, I/O and mutation in this small function; the tests alone do not prove all possible side effects absent. No cross-platform, external service, property-based, performance or integration tests were executed. Those levels are either not applicable to the pure function or not established by this example. The learner's own plan and results remain Not run.

## 6. Application throughout the Python curriculum

The table maps intended practices to the original stage categories, not verified content of underlying lessons. Apply the depth indicated by each module's actual prerequisite and completion policy. The stage overview's governance remains authoritative.

| Original category | Test-planning application |
|---|---|
| `C01-Programming and Computational Thinking Foundations/` | Modules 01–05: paper traces, predicates, branch/loop boundaries, empty/single collections, duplicates and deterministic functions. Define expected results before coding. |
| `C02-Practical Python and Data Processing/` | Modules 06–07, 14–15: missing or malformed file, encoding, exception types, resource closure, parser contracts and CLI exit/output checks. |
| `C03-Object-Oriented and Advanced Python Programming/` | Class invariants and transitions, runtime validation, iterator exhaustion, decorator behavior, context-manager cleanup and interface contracts. |
| `C04-Software Design, Architecture and Package Engineering/` | Modules 08, 16, 22: module boundaries, public API compatibility, fresh environments, installed package checks rather than only source imports. |
| `C05-Software Quality, Security and Production Engineering/` | Modules 09, 17–18: meaningful tests, debugging, security rejection and negative cases, operational failure/recovery and documented regression. |
| `C06-Concurrency, Parallelism and Performance Engineering/` | Modules 19–21: cancellation, shutdown, bounded work, backpressure, deterministic fixtures, workload and benchmark comparability. |
| `C07-Advanced Python Language and Runtime Engineering/` | Modules 24–27: version-specific behavior, runtime limitations, plugin/import and dynamic features with scoped compatibility evidence. |

### Stage-level project applications

| Existing project repository | Example requirement and useful tests (proposed, not implemented here) |
|---|---|
| `01-personal-expense-ledger-cli/` | Valid and invalid minor units; add/list CLI; persistence and reload; failed writes and no corruption. |
| `02-log-investigation-and-reliability-cli/` | Empty, malformed and invalid encoding fixtures; date/filter boundaries; bounded reads, no secret disclosure. |
| `03-data-quality-and-transformation-pipeline/` | Missing columns, duplicate IDs, nulls, output reconciliation, repeat processing and failure cleanup. |
| `04-rule-based-risk-review-engine/` | Inclusive thresholds, rule precedence, approved independent `tests/golden/decisions.jsonl`, versioned rule changes. |
| `05-inventory-management-system/` | State transitions, insufficient stock, invalid input, rejected update preserves stock, persistent repository integration. |
| `06-reusable-python-validation-library/` | Public API types and exceptions, package import from installed wheel, compatibility and clean setup. |
| `07-concurrent-api-data-collector/` | Local mock timeout, malformed response, bounded concurrency and retries, cancellation and cleanup; real network behavior separate. |
| `08-streaming-log-processing-toolkit/` | Empty/partial/malformed input, chunk boundaries, bounded memory, deterministic workload and equivalent output. |
| `09-plugin-based-task-execution-engine/` | Trusted plugin selection, invalid interface, duplicate registration, denied execution, failure isolation and cleanup. |
| `10-production-python-application/` | End-to-end acceptance, versioned artifact, security negative tests, workload budget, rollback/recovery evidence and independent defense. |

Use existing `acceptance-criteria.md`, `tests/`, project README, `learning-notes.md`, and where present `data-contract.md`, `runbook.md`, `benchmark-report.md`, `release-checklist.md` and `security-review.md`. Link test evidence rather than duplicating it. Use [stage project acceptance and evidence standard](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md) and [stage completion gates](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md) when authored and available. Apply actual module `completion-gate.md` requirements where present. A link to a planned file does not establish its contents.

### Transfer to later disciplines

Data engineering extends fixture and schema contracts to grain, lineage, freshness and reconciliation. Backend engineering adds protocol, authorization, idempotency, consistency and recovery testing. DevOps/SRE adds build and deployment gates, artifact integrity, controlled fault exercises and rollback. ML engineering adds held-out evaluation, leakage checks, reproducible training and metric uncertainty; passing unit tests does not establish model generalization. MLOps adds model/data version lineage and promotion/rollback. AI/agent engineering adds evaluation datasets, repeated trials for nondeterministic outputs, tool authorization, prompt-injection defenses and safe simulations. AI infrastructure adds quality-matched latency, throughput, memory and cost measurements. These are downstream applications, not new prerequisites or detailed lessons in this shared file.

## 7. Independent practice and mastery verification

### 7.1 Guided review questions

Explain in your own words why a plan is not an execution record, why a rejected input can be a passing negative test, why equality must be tested, and why full branch coverage is not full input coverage. Compare a real file integration test with a mocked parser. Describe the difference between `None`, an empty string and an omitted argument. Identify what a skipped required test means for acceptance. Explain how you would investigate a failed test without changing the expected result simply to obtain a pass. Use section 5 as the guided demonstration, not as an independent assessment.

### 7.2 Independent exercise — bounded inventory withdrawal

Use a new local exercise workspace after functions, exceptions and testing are learned. Define a pure function `remaining_stock(stock, requested)` with two exact built-in integer arguments. The contract is: both must be nonnegative; a valid request must not exceed stock; return an exact built-in integer equal to stock minus request. If either argument is the wrong type, raise `TypeError` before any numeric range check. If either valid integer is negative or the request exceeds stock, raise `ValueError`. Omitted arguments produce the normal Python signature error. No mutation, external calls, I/O or global state. Zero stock and a zero request are allowed. There is no separate maximum stock value defined. Do not introduce huge adversarial values. This is not a real inventory service and does not imply transaction safety under concurrency.

Before implementing, write your own requirement and acceptance identifiers, create an independent oracle and case matrix, and justify valid, boundary, invalid, empty/missing and type-error precedence cases. Include two separate valid cases and at least one distinguishing case for each required failure behavior. Choose an appropriate test strategy, record non-applicable case families and the reason. Implement the function and automated tests yourself, with no AI code generation during the independent attempt. If assistance becomes necessary, record it and repeat a fresh equivalent task unaided; do not label the assisted attempt independent. Predict expected results before execution. Do not copy the threshold example as a complete solution.

After the baseline suite passes, introduce one harmless deliberate defect into a disposable copy (e.g., incorrectly reject equality of request and stock), verify the unchanged test suite detects it, restore the original, rerun, and preserve before/after evidence. If your tests miss the defect, record the gap and add a separately reasoned case before repeating. Explain whether a property such as conservation of stock is useful and what it does not establish. No full implementation, expected case matrix or reference test suite is supplied for this independent task. A reviewer may set separate protected cases from the same contract; do not invent or expose their answers. The independent task has not been executed on your behalf.

### 7.3 Assessment and remediation

Use the following diagnostic rubric (proposed learning aid, not the stage gate). Rate each dimension `0` = cannot perform, `1` = performs with substantial assistance or incomplete evidence, `2` = independently performs with accurate reasoning and evidence.

| Dimension | Evidence for score 2 |
|---|---|
| Contract and oracle | Requirement-derived expected behavior and justified ambiguity handling |
| Case selection | Relevant normal, boundary, invalid, missing and state/failure cases where applicable |
| Assertions and isolation | Meaningful observable assertions, safe controlled fixtures, reproducible commands |
| Execution and diagnosis | Actual collection/results, clear failure diagnosis and source identity |
| Regression and integrity | Unchanged original checks detect targeted fault; restoration and retest documented |
| Independent defense | Can explain and modify the test plan and implementation without prohibited help |

Suggested readiness is 12/12 with all applicable mandatory checks satisfied; this is a local diagnostic, not a universal grading rule. Any incomplete or assisted dimension requires remediation and fresh reassessment. Do not average away a security failure, missing requirement, unverified case or evidence-integrity concern. If a required skill has not yet been taught, defer it rather than claim mastery; use the stage prerequisite map. A peer review is useful where available; self-review must be labeled as such. Record actual assistance, environment and results in File 05. Do not claim personal learner progress from the author-observed example.

## 8. Common mistakes, maintenance and completion

| Mistake | Corrective approach |
|---|---|
| Start testing without defining expected behavior | Clarify contract and derive independent oracle first |
| Test only ordinary values | Include limits, missing/empty, invalid and relevant failures |
| Confuse test count with coverage of requirements | Trace each critical requirement to meaningful cases |
| Treat runner exit 0 as complete verification | Check collection, selection, skips, failures, source and artifacts |
| Derive expected outputs from current code | Use independently justified expected values or reviewed reference |
| Mock everything | Retain applicable real-interface integration tests |
| Use mutable shared fixtures or uncontrolled timing | Isolate state, control inputs/time and clean up resources |
| Change tests to pass after a failure | Investigate cause; review legitimate oracle changes; preserve original evidence |
| Report 100% coverage as absence of defects | State measured scope and missing behavioral cases; use targeted negative tests |
| Use real private data in tests or upload logs to AI | Synthetic fixtures, safe permissions, minimization and sanitized evidence |
| Claim copied or AI-generated tests demonstrate independent skill | Independently explain, modify and execute; disclose assistance |
| Claim local test success equals production readiness | Record untested platform, workload, dependencies, operational and governance requirements |

Update the plan when requirements, interfaces, fixtures, dependencies, risk, source revision or test environment change. Keep a versioned change history, review test diffs and expected values, and rerun affected acceptance checks. Keep failing evidence and the corrected results; do not silently overwrite historical runs. Retain only approved sanitized artifacts and follow data retention policies. Protect required holdout tests if a reviewer provides them. Treat generated tests and runner claims as untrusted until independently checked, including checks for deleted assertions, hidden skips, test filtering and excessive mocking. Do not run AI-suggested commands or install packages blindly.

Before moving forward, verify that your applicable mandatory requirements have meaningful evidence, original regression tests are preserved, required reviews and security checks are satisfied, unresolved issues are recorded, and independent competency has been demonstrated where required. Report the actual gate status. The template is useful at every later module but does not itself grant completion or freeze approval.

**Change history:** Revision 1.0 — initial reviewed candidate, with roadmap-preserved case IDs, supplemental cases, tested comparison-defect and coverage demonstration. Formal freeze pending governing requirements and final folder-level consistency review.
