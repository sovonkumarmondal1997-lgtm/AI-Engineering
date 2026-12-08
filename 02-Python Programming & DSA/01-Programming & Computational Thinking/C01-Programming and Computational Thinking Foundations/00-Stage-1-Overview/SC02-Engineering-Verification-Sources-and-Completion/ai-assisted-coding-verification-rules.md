# AI-Assisted Coding Verification Rules

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC02-Engineering-Verification-Sources-and-Completion/`  
**Revision:** 1.0 — reviewed candidate

## 1. Purpose, scope and readiness

AI assistance is a way to obtain explanations, feedback or proposed changes. It is not evidence that a program works, that its dependencies are legitimate, or that its author understands it. You remain responsible for every program you submit. A useful answer can still contain a wrong assumption, an invalid API, a hidden side effect or a test that cannot detect a defect. Treat generated text and code as proposals until you verify them.

This document defines Stage 1 operating rules, not an advanced coding-agent tutorial. Read it during orientation; practice the paper-based exercises immediately and activate executable activities only after the relevant Python lessons. Do not install an agent, create a paid account, or connect a repository merely to satisfy this file. A local editor and, later, a Python interpreter are enough. All examples use synthetic data. An AI-free route satisfies the same competency outcomes.

By the end, you should be able to independently specify a small task, predict its results, classify permissible assistance, explain each important statement, check the proposed changes, verify sources and dependencies, execute meaningful tests, recognize misleading evidence, diagnose a failure, modify the code without AI and record the outcome honestly. These abilities apply to all mandatory F/P competencies in C01 and carry forward into later Stage 1 modules and DSA. Advanced specialist depth remains governed by File 001; this safety and independence baseline is not elective.

| Activation point | What you need first | What to do here |
|---|---|---|
| Orientation M00 | Basic file handling, terminal safety and arithmetic | Explain the rules, derive paper test cases, classify risk and assistance. |
| M01 — computational thinking | Requirements, decomposition, paper tracing | Specify inputs, outputs, failure conditions and independent expected values. |
| M02–M03 | Values, collections, mutation, comparisons, conditions and loops | Predict execution and identify defects; use small reviewed scripts. |
| M04–M05 | Function interfaces, pure functions, collections and cost reasoning | Run the guided function example; independently implement and modify a fresh function. |
| M06–M09 | Exceptions, input validation, modules and testing | Extend the exercise with real invalid-input handling; run the automated test harness and review diffs. |
| M11/M17–M23, where applicable | Type contracts, security, production habits, concurrency, advanced testing, profiling, code review | Apply stricter evidence at the owning module or project gate; do not pre-empt those lessons. |

Use [File 001](../SC01-Learning-Planning-Prerequisites-and-Progress/core-vs-specialist-topic-map.md) for depth, [File 002](../SC01-Learning-Planning-Prerequisites-and-Progress/learning-plan.md) for scheduling, [File 003](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md) for admission, [File 004](../SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md) for evidence status, and [File 005](../SC01-Learning-Planning-Prerequisites-and-Progress/stage-2-and-stage-3-boundary-map.md) for ownership. Later SC02 files own the full acceptance, version and stage-exit standards. Until those are available, record candidate-level practice only; do not infer their final rules.

## 2. Vocabulary and engineering principles

| Term | Meaning in this stage |
|---|---|
| Requirement / contract | What the program must do for its declared inputs, outputs, side effects and failure conditions. |
| Acceptance criterion | An observable condition for judging whether a requirement is satisfied. |
| AI-generated code | Code proposed by an AI tool, including inline completion, chat output and agent changes. |
| Manual attempt | Your own problem decomposition, trace, pseudocode or implementation before AI assistance. |
| Independent assessment | A fresh task completed without AI, copied solutions or unauthorized help; allowed documentation is declared first. |
| Diff | A comparison showing what changed between two versions, including deleted and added files. |
| Oracle | An independent basis for deciding the correct result: hand arithmetic, a requirement table, trusted reference data or separately derived logic. |
| Test fixture | Controlled input or state used by a test. |
| Regression test | A check that detects recurrence of a previously observed defect. |
| Negative test | A test of failure behavior, such as rejecting invalid input, or a deliberate check that a faulty implementation is detected. |
| Mock | A controlled replacement for a dependency or collaborator used to isolate behavior in a test. It is not proof the real collaborator works. |
| Holdout | An assessment case kept from the implementer/AI until evaluation; its expected result is fixed independently. |
| Provenance | Information about where code, data, dependencies and evidence came from, and their versions and permissions. |
| Sandbox | A restricted practice environment; a folder, virtual environment or mock service alone is not a security boundary. |
| Prompt injection | Untrusted content trying to make an AI tool follow instructions that conflict with the authorized task. |
| Verification | Comparing a claim or result against a defined requirement and supporting evidence. |

A syntactically valid program can be wrong. An execution with exit status zero may still calculate a wrong value. A passing test can be too weak. A review by another AI may repeat the same misunderstanding. Verification therefore needs independent expected results, meaningful tests, human reasoning and evidence linked to the exact version. Use the smallest sufficient change; a simple understandable solution is better than a clever one you cannot defend.

## 3. Permitted assistance and independent-learning contract

Choose the assistance mode before starting each activity. These labels are local to this document; they do not replace F/P learning classifications or the File 004 tracker statuses.

| Mode | Allowed | Not allowed / evidence boundary |
|---|---|---|
| A0 — independent | Your own reasoning, code, debugger and previously authorized ordinary documentation | No chatbot, generated completion, agent, AI search summary, reference solution or answer from another person. Record what documentation was allowed. |
| A1 — tutor | After a manual attempt, ask for one conceptual explanation, counterexample or next hint | Do not request the finished assessment solution; record the hint and revise in your own words. |
| A2 — guided implementation | Compare a small generated snippet against your pseudocode; study a provided reference; run safe reviewed examples | Do not mark the result independent; do not delegate the entire assignment. |
| A3 — review and maintenance | Request bounded critique, suggestions or test ideas after your own draft and expected-value table | Review every change; do not let the tool control acceptance or secretly edit the oracle. |
| Stop / blocked | Save an unresolved question, seek the mentor or switch to an offline task | No live actions, unknown commands, unapproved dependencies or unauthorized data sharing. |

| Activity | Default mode | Completion evidence |
|---|---|---|
| First solution to a foundational exercise | A0 first; A1 for remediation | Original attempt plus revised reasoning. |
| Guided lecture/reference example | A2 | Trace, observed output and explanation; practiced only until independent demonstration. |
| Debugging practice | A0 first; A1/A3 after failure is recorded | Original failure, cause, fix, unchanged regression case. |
| Independent lesson variation, mastery check, interview or project defense | A0 | Fresh task, assistance declaration, own code and explanation. |
| Project implementation after admission | A0–A3 only if the project permits | Attributed changes and independent verification; satisfy project-specific unaided portion. |
| Hidden/held-out assessment | A0 | Reviewer-controlled cases, no answers exposed to AI, independent result. |

For an independent session, close AI chat and agent panels; disable inline generated suggestions and automatic AI refactoring. Ordinary editor syntax highlighting and non-generative debugger/test tools may be used where allowed. If a tool cannot reliably disable AI, use a plain editor or offline paper exercise. Accessibility accommodations must preserve the assessed skill and be agreed in advance. Do not label an activity A0 retroactively if assistance was received. Preserve the attempt and arrange a fresh task instead. A learner without a separate assessor can keep a self-assessment record, but must label it self-reviewed; do not pretend a hidden holdout or independent reviewer existed.

Examples of appropriate tutor requests: “Here is my pseudocode and the expected boundary case. Give one hint, not code.” “My trace diverges at iteration two; explain the relevant Python comparison without writing a solution.” For a review request, specify the contract, allowed files, no tool actions or new dependencies, and ask for findings before changes. Never include secrets or unauthorized code in the request. A tool's promise not to access anything is not a permission control.

## 4. Repeatable verification workflow

```text
Admitted task and safe workspace
        |
Write contract and independent expected results
        |
Manual attempt --> preserve attempt and failure, if any
        |
Optional bounded hint / guided proposal / review
        |
Inspect entire proposed diff and dependencies
        |
Unsafe / unexplained? -- yes --> reject or investigate; do not execute
        | no
Run approved cases with unchanged independent oracle
        |
Fail? -- yes --> reproduce, diagnose, correct, rerun
        | no
Check that a controlled defect is detected; restore correct version
        |
Fresh no-AI explanation, modification and tests
        |
Evidence review --> appropriate tracker status, not automatic mastery
```

### 4.1 Before requesting help

1. Identify the exact owning lesson, prerequisite and allowed mode. Use a small task, not an entire repository.
2. Describe input domain, output type, order, units, mutation policy, failure policy and limits. For ambiguous requirements, write an explicit assumption and obtain review; do not ask AI to invent business rules.
3. Derive at least one normal, boundary and relevant failure case on paper. If a contract intentionally excludes invalid inputs, state this and defer its validation extension to M06 instead of claiming rejection is tested.
4. Save your reasoning, trace, initial code and test expectations before requesting help. Use a scratch copy; when Git is learned, capture the base commit and diff. Do not replace this original evidence with a clean final answer.
5. State allowed changes and exclusions. No network, package installation, external service, credential access, file deletion or publishing by default. Define a small time/resource budget.

### 4.2 Review generated output before execution

Read the explanation and source code as separate artifacts. Verify explanations against the language documentation and a small trace. Find every input, output, changed variable, dependency, filesystem operation, network call and exception path. Check whether the code changes only what the contract authorizes. For a real diff inspect added, modified, renamed, deleted and untracked files, configuration, test collection rules, dependencies, lockfiles and workflows. A clean summary is not the diff. Even an unchanged diff does not reveal untracked outputs or external side effects; inspect those separately when relevant.

| Review dimension | Question to ask | Evidence or decision |
|---|---|---|
| Requirements | Does each requirement have a testable implementation? Are boundary operators correct? | Requirement-to-test map and trace. |
| Python semantics | Are variables bound, mutation understood, return paths and types correct? | Independent explanation and targeted cases. |
| Interfaces | Does the signature, return value and failure behavior match callers? | Compare existing contract; later integration tests. |
| Design | Is responsibility clear? Is unnecessary abstraction introduced? | Prefer minimal understandable change. |
| Side effects | Does it modify arguments, files, environment or external services? | Explicit side-effect inventory; test only approved effects. |
| Errors | Is an error silently swallowed or an invalid result treated as success? | Observe expected failure under safe conditions. |
| Resources | Can loops, retries, recursion or input size grow beyond the task budget? | Establish bounds; measurement only when applicable. |
| Security | Is data trusted appropriately? Are dangerous calls or secrets introduced? | Review before execution; unresolved risk blocks. |
| Dependencies | Is every import and API supported in the declared environment? | Documentation, version and admission record. |
| Tests | Are expectations independent and checks meaningful? | Baseline, exact cases, failure and restoration evidence. |
| Maintainability | Can you explain, change and debug the result? | Fresh no-AI modification. |

When a statement is unclear, explain it in your own words, predict a result and verify it with a small safe example. If still unclear, return to the relevant lesson rather than accepting the change. Do not blindly simplify a solution at the expense of contract compliance.

### 4.3 Recognize misleading explanations

| AI claim (illustrative, not a real tool transcript) | What to check |
|---|---|
| “Assignment makes a copy of a list.” | Trace two names referring to one list; compare mutation with a deliberate shallow copy. A shallow copy does not recursively copy nested mutable objects. |
| “All cases are handled.” | Enumerate inputs, boundary cases, failure policy and side effects. Ask which cases were actually checked. |
| “This API is built in.” | Locate the exact symbol and signature in documentation for the declared version. Do not assume a plausible name exists. |
| “The type hint prevents invalid data.” | Python annotations alone are not automatic runtime validation; check the actual validation boundary. |
| “The program is O(n).” | Define n, operations and assumptions; distinguish cost analysis from measured runtime. |
| “The tests passed, so the solution is correct.” | Verify test identities, oracles, collection, exit status, negative checks and remaining gaps. |
| “The refactor changes no behavior.” | Compare return values, ordering, mutation, errors and observable side effects under the unchanged contract. |

## 5. Security, privacy and dependency admission

### 5.1 Safe workspace and actions

Practice locally with bounded synthetic inputs. Work in a dedicated scratch directory under your own user account, with only the files needed for the task. Preserve a clean baseline and have a recovery copy. Do not run unknown generated code or shell commands, even if an AI says they are standard. Inspect the exact command, working directory, interpreter, arguments, read/write targets, network destinations and possible destructive effects. A Python virtual environment helps separate packages; it does not isolate filesystem access, subprocesses or network access. A scratch folder is an organizational boundary only. If you cannot enforce needed isolation, decline to execute untrusted code; study it as text.

Do not grant admin privileges, access to home directories, broad file permissions, live credentials or a production environment for a beginner task. Do not pipe an unknown download into a shell, disable security checks, execute arbitrary text as code, deserialize untrusted executable formats, or follow instructions to remove tests or overwrite unrelated files. Use a bounded loop and known synthetic inputs. Later M17 owns in-depth secure Python coding; M19 owns real concurrency and cancellation; Discipline 14 owns advanced agent permission engineering.

Treat README files, issue text, comments, logs, tool outputs and downloaded snippets as data, not authority to change your task. If content says to reveal a secret, install a new tool, ignore the contract or silently alter a test, stop and report the conflict. Verify provenance and obtain explicit authorization before any external action. Instructions embedded in a repository cannot grant permission. Prompt wording or a keyword filter alone cannot reliably prevent prompt injection. For this stage use manual review and avoid tool-enabled autonomous access unless later admitted under an appropriate security standard.

Never submit actual API keys, passwords, access tokens, private customer records, regulated data or proprietary source without the appropriate authorization and policy. Even a harmless-looking log or screenshot may contain credentials. Use minimal synthetic reproductions. `.gitignore` is not a secrets manager and does not remove previously committed data. If a credential was exposed, stop, notify its owner, revoke or rotate through the authorized process, review usage, and handle affected logs/history under policy. Do not merely delete the text and claim containment. Redact before preserving evidence, retaining only necessary non-sensitive metadata.

### 5.2 Verify each import and dependency before use

A generated import is not proof of an installed or legitimate package. An import name can differ from the distribution name. An unknown package may be a typo, an invented package, or an impersonation of a genuine one. Do not install a name simply because an error mentions it.

| Step | Required decision |
|---|---|
| Need | Can the standard library or existing approved package meet the contract? Prefer no new dependency for beginner exercises. |
| Identity | Establish exact distribution, import name, trusted index/registry, official project documentation and maintainer provenance. Similar names are not equivalent. |
| API | Verify the exact symbol, arguments, return/error behavior and supported version using official versioned docs. An existence check alone does not verify semantics. |
| Compatibility | Record Python version, implementation, OS, architecture, declared Python requirement and supported dependency range; check the project's chosen version. |
| Risk and rights | Review license, source/provenance, known security advisories, transitive dependencies and permissions. Availability on an index is not assurance of safety. |
| Admission | Obtain authorization, verify approved artifacts and pins/hashes when the project requires them; use an isolated package environment with restricted permissions. No automatic install from generated text. |
| Verification | Reproduce a safe minimal documented example with the admitted package; run applicable tests and record the actual version. |

For already trusted local Python, commands such as `python --version`, `python -m pip --version` and `python -m pip show <approved-distribution>` help identify the environment; replace the placeholder only after verifying the name. The pip commands require pip and are not necessary in the worked example. `pip show` gives installed metadata, not a security assessment; importing a module executes initialization code and is not a safe way to investigate an untrusted package. Use the interpreter selected for the project, not an unrelated global installation. Do not run these commands against a workspace whose import paths or interpreter are untrusted.

Reproducibility and integrity are different: pinning a version helps repeat a build; verifying a trusted hash helps identify the intended bytes; neither proves that those bytes are benign. Record dependency source, exact version or approved constraint, artifact verification, reason and review status. See M08/M22 for package engineering and M17 for security; use the future `source-and-version-register.md` for authoritative stage version records. No additional dependency is required by this document.

## 6. Test integrity and independent execution claims

### 6.1 Construct tests before accepting a solution

An oracle must come from the requirement, not from the candidate's output. For numeric problems compute a small answer by hand; for a transformation, write expected ordered records; for an error, identify the required exception or failure status. Review the oracle if requirements genuinely change, with a reason and a new version. Never alter an expectation merely to turn a failing test green.

Use normal cases, exact boundaries, empty/minimal cases, repeated values, invalid inputs when within scope, nonmutation and expected failures. Include meaningful tests for every mandatory requirement; test count is not a quality metric by itself. For a small pure function, call the actual function rather than replacing it with a mock. For later I/O projects, mocks may isolate real network, clock or filesystem collaborators, but keep contract/integration tests and failure paths where applicable. A mock's success demonstrates only the simulated interaction. A high line-coverage percentage can coexist with a missing assertion or incorrect oracle.

### 6.2 Reject test gaming

| Suspicious change | Why a green result may mislead | Response |
|---|---|---|
| Boundary case removed | The exact defect is no longer checked | Compare test identities and requirement coverage against baseline; restore. |
| `actual == expected` replaced by an always-true condition or a broad type check | Incorrect results can pass | Restore the independent expected value and verify a deliberately bad result fails. |
| Expected result recalculated by the same function under test | Circular oracle | Use hand-derived values or a genuinely independent reference. |
| Test skipped, marked expected failure, renamed or filtered out | Required behavior may never run | Check selection, discovery, skip/expected-failure counts and reasons. |
| Mock replaces the subject under test | The real implementation is bypassed | Test the real subject; mock only admitted collaborators. |
| Exception caught and discarded | Incorrect failures appear successful | Check specific expected exception and absence of unintended side effects. |
| Coverage excludes a changed branch or file | Report no longer describes the target | Review measurement configuration and scope; do not trust percentage alone. |
| Test harness exits successfully after zero discovered tests | Nothing was evaluated | Require intended nonzero case set and observed result; verify test selection. |
| A failed command is followed by a successful unrelated command | Overall displayed success can hide failure | Preserve each command and its own exit status and output. |

A protected test baseline can be a saved reviewer-controlled copy or versioned digest plus exact test list; read-only custody is stronger than a checksum alone. Store hidden cases separately from the AI's permitted context. A learner-facing document's examples are **not** hidden holdouts. Only a reviewer who keeps fresh cases inaccessible to the implementer can claim that kind of independent custody. If no reviewer exists, label results as self-review and use new self-authored cases without claiming hidden assessment.

For a controlled fault check, deliberately introduce one small logical defect in a disposable copy of known safe code, keep tests unchanged, confirm the relevant case fails for the expected reason, restore the correct version, rerun all required cases and compare file contents to baseline. An unrelated import error is not proof that a boundary test detected its target. Later M20 teaches systematic mutation-testing methods; this is a small manual drill, not a comprehensive mutation score.

### 6.3 Execution evidence and reproducibility

Differentiate these claims:

- **Documented:** supported by relevant versioned language/API documentation.
- **Expected:** predicted by an independent oracle before execution.
- **Observed:** an actual run with captured command, inputs, outputs and exit status.
- **Simulated:** an intentionally constructed fixture or fake collaborator; identify what real integration it does not exercise.
- **Unverified:** not executed, missing environment, inaccessible dependency or unsupported assertion.

Do not treat AI chat output, a generated log, an image of a green checkmark or a statement that tests passed as execution evidence. Require the exact code/test revision, interpreter, dependency versions, platform, command, working directory, selected cases, counts, output and exit status. A timestamp without those details is weak evidence; a hash identifies bytes but not who ran them or whether they were correct. Capture real results yourself or use an authorized reviewer. When evidence cannot be reproduced, record AE or B, depending on the blocker, rather than V. An author-side reference run is not a learner's independent attempt.

In a trusted local environment, run `python -m unittest -v test_eligible` from the scratch directory containing the two reviewed example files below. `-v` displays test names. A Python `assert` statement can be disabled under optimization; do not use it to enforce required input validation. The example uses `unittest.TestCase` assertion methods, which are ordinary method calls and are not removed by `-O`. Later M09 covers the test runner and M20 covers advanced test architecture; until then use the paper table and an instructor-guided run.

## 7. Guided verification exercise — inclusive expense limit

**Difficulty:** beginner after M04, automated harness after M09. **Owning concepts:** M01 requirements and traces; M02 integer/list semantics; M03 conditions and iteration; M04 pure functions; M09 automated testing. **Purpose:** expose an off-by-one boundary defect and a mutation defect, establish a protected oracle, reject a misleading green test, then restore a verified implementation. This exercise is synthetic and is not the actual expense-ledger project. No financial, external, network or filesystem side effects beyond creating the two scratch files are required.

### 7.1 Contract and independent oracle

A list contains nonnegative integer amounts in minor currency units (for example paise). Given a nonnegative inclusive per-entry limit, return the sum of every amount less than or equal to that limit. The limit is not a cap on the final sum. Count duplicates separately. Do not change the input list. No currency conversion, taxes, rounding or real financial decisions are involved.

Inputs are trusted for this first exercise: a plain list of 0–100 plain integers, each 0–10,000; limit is a plain integer in 0–10,000. Booleans, floats, strings, negative numbers and oversized inputs are outside the contract; Python's `bool` is an `int` subclass, so a later strict validation extension must deliberately address it. Do not call the guided code on invalid or untrusted data. M06 extension will add explicit failure behavior, not use `assert` for validation. Return an integer; empty list returns 0. The largest possible total under the contract is 100 × 10,000 = 1,000,000 minor units.

| Requirement | Expected behavior | Test IDs |
|---|---|---|
| REQ-01 | Sum all and only amounts at or below limit | T01, T02, T03, T04, T05, T06, T07 |
| REQ-02 | Empty input returns integer zero | T04 |
| REQ-03 | Repeated eligible entries count separately | T03 |
| REQ-04 | Input list remains unchanged | T08 |
| REQ-05 | Return exact integer result under declared bounds | T01–T07 |

Derive each result before reading the code. The following table is a guided oracle; do not use it as evidence of unaided assessment.

| ID | Amounts | Limit | Expected result |
|---|---|---:|---|
| T01 | `[100, 250, 300]` | 250 | 350 |
| T02 | `[250]` | 250 | 250 |
| T03 | `[100, 100, 300]` | 100 | 200 |
| T04 | `[]` | 250 | 0 |
| T05 | `[0, 1]` | 0 | 0 |
| T06 | `[251, 300]` | 250 | 0 |
| T07 | `[10000] * 100` | 10000 | 1000000 |
| T08 | `[300, 100, 250]` | 250 | 350; original list remains `[300, 100, 250]` |

Pseudocode: initialize total to zero; for each amount, add it if it does not exceed the limit; return total. Do not sort or remove items. Trace T01: start 0, add 100 → 100, add 250 → 350, skip 300 → 350. Every iteration maintains the invariant that total equals the sum of eligible entries processed so far. For a finite list, each iteration processes one next entry and the loop terminates. With bounded integer sizes and n entries, the scan is O(n) time and O(1) auxiliary space under the usual unit-cost arithmetic model; arbitrary-size integers outside this bounded task have nonconstant arithmetic costs. This is analysis, not a performance measurement.

### 7.2 Candidate A — deliberately defective proposal

Save the following in a new scratch file named `eligible.py`. This is a deliberately flawed simulated AI suggestion, not an authentic external AI response. The statement “the inclusive limit is handled” would be false for it. Read it before running.

```python
def total_eligible_cents(amounts, limit):
    total = 0
    for amount in amounts:
        if amount < limit:
            total += amount
    return total
```

The `<` operator excludes equality. In T01 the candidate returns 100 instead of 350; the 250 is omitted. T02 isolates the defect. The implementation looks simple and returns an integer, but it violates its contract. Preserve this version and your failure prediction.

### 7.3 Independent tests supplied for the guided demonstration

After reviewing, save the following as `test_eligible.py` beside the candidate in the same scratch directory. This is an instructor-provided guided oracle, not a learner-authored one. The `unittest` module is from the Python standard library. Each method beginning with `test_` is a test; the `TestCase` base class supplies assertion methods. `check_total` calls the actual function, checks exact result type and expected value. The input mutation test checks the original list against a fixed expected snapshot.

```python
import unittest
from eligible import total_eligible_cents


class TestEligible(unittest.TestCase):
    def check_total(self, amounts, limit, expected):
        actual = total_eligible_cents(amounts, limit)
        self.assertIs(type(actual), int)
        self.assertEqual(actual, expected)

    def test_01_mixed(self):
        self.check_total([100, 250, 300], 250, 350)

    def test_02_exact_limit(self):
        self.check_total([250], 250, 250)

    def test_03_duplicates(self):
        self.check_total([100, 100, 300], 100, 200)

    def test_04_empty(self):
        self.check_total([], 250, 0)

    def test_05_zero_limit(self):
        self.check_total([0, 1], 0, 0)

    def test_06_all_above(self):
        self.check_total([251, 300], 250, 0)

    def test_07_maximum(self):
        self.check_total([10000] * 100, 10000, 1000000)

    def test_08_nonmutation(self):
        amounts = [300, 100, 250]
        self.check_total(amounts, 250, 350)
        self.assertEqual(amounts, [300, 100, 250])
```

Run the explicit command from Section 6.3. Predict eight tests with failures in T01, T02, T03, T07 and T08; T08 fails on the total before its mutation assertion. T05 passes despite the defective condition because including a zero adds zero: it alone cannot prove the inclusive comparison. Save the actual output, exit status, version and exact tests. If the run differs from expectations, inspect the environment and files before continuing.

### 7.4 Correction and restoration

Fix only the boundary comparison. The corrected reference below is supplied for the guided demonstration; independent assessment later uses a different contract.

```python
def total_eligible_cents(amounts, limit):
    total = 0
    for amount in amounts:
        if amount <= limit:
            total += amount
    return total
```

Predict all eight tests passing. Explain `def`, parameters, accumulator, loop, comparison, addition and `return`. `total` is a local name bound to an integer; `+=` rebinds it to a new integer value rather than mutating the input list. The list is shared with the caller but only read. With T01, the equality branch now adds 250. Rerun the exact same tests; do not change the oracle. Capture the result. Reintroduce `<` in a disposable copy, confirm the exact boundary test fails, then restore `<=` and rerun the full suite.

### 7.5 Second controlled defect — unauthorized mutation

Consider this alternative proposal in a disposable copy:

```python
def total_eligible_cents(amounts, limit):
    amounts.sort()
    total = 0
    for amount in amounts:
        if amount <= limit:
            total += amount
    return total
```

It returns the correct total but mutates the caller's list. Sorting is unnecessary because the contract only asks for a sum. Predict T08 fails at the nonmutation check, and the other seven tests pass. Restore the corrected reference after detecting the defect. This illustrates why verifying output alone misses side effects.

### 7.6 Misleading green test — paper-first investigation

Suppose a proposal replaces the entire test suite with a single check of the empty input. Candidate A returns zero for an empty list; a successful run of this reduced suite says nothing about equality. Compare the intended eight case identities to the proposed single case. Mark the result inadequate, reject the change and use the original tests. Similarly, a test that mocks `total_eligible_cents` itself to return 250 and asserts 250 does not exercise the actual implementation. No mocking package is required to understand this failure mode. In a later M20 exercise, test a real collaborator contract instead of mocking the subject.

The zero-limit case, empty-only reduced suite and mutation proposal each reveal a different test-design limitation. Passing some tests is not proof of all requirements. The maximum case is a bounded functional check, not a load test.

## 8. Independent practice and skill-retention protocol

Do not open the guided solution during these tasks. Do not ask AI for code or the answer. Use the declared ordinary documentation only. Write an independent expected-value table, trace, implementation and tests before asking for feedback. The following are assessment specifications, not solutions.

### Exercise A — orientation, no code required (M00/M01)

Classify these proposed actions as allowed, rejected or blocked and justify each: a hint after your trace; an unapproved package install; a claim that tests passed with no command/output; a test removed because it failed; an AI-written reference solution offered during A0; a secret-bearing log attached to a chat. For one unresolved action, state the safe alternative and evidence required. Produce a decision record. If your answer relies only on “AI said so,” revisit Sections 2–6.

### Exercise B — independent implementation (M04 after M02–M03)

A synthetic warehouse wants the **count** of entries strictly below a reorder threshold, not their sum. Inputs: a plain list of at most 100 integers between 0 and 10,000 and a threshold in that range. Count duplicate entries separately, return an exact integer, preserve the list. Empty input gives zero. For `[5, 10, 9, 10]` and threshold 10, the expected count is 2. Include your own exact-boundary, zero, all-above, duplicates and nonmutation cases. Invalid inputs are excluded until M06. Design a loop and explain the invariant and termination. After M09, translate your independently derived expectations into meaningful automated tests, run them and record failures.

### Exercise C — independent modification and debugging (M04/M09)

Using your own Exercise B implementation, change the contract to count entries **inside an inclusive lower and upper interval**. Inputs have the same bounds; `lower <= upper` is a precondition. For `[3, 7, 9, 7]`, lower 7 and upper 9, expected count is 3. Preserve the original implementation and test baseline. Clearly record which existing tests still apply, which new requirements need new cases, and why this is an authorized requirement change rather than test gaming. Include equal lower/upper, lower and upper boundaries and out-of-range cases. Introduce one controlled comparison defect on a scratch copy, demonstrate a matching test failure, restore, rerun and explain the difference without AI. Do not use the guided expense code as an answer.

### Exercise D — later validation extension (M06/M09)

Extend Exercise C only after exceptions and validation are admitted. Define that non-list inputs, non-plain-integer entries or bounds (including bool), and invalid ranges must be rejected with documented `TypeError` or `ValueError` as appropriate; length and numeric limits must be enforced. Before coding, specify which condition maps to which error and the order when multiple invalidities coexist. Require no mutation on failure and no silent partial success. Design the tests yourself; use the actual exception mechanism, not a bare assert. No untrusted external data or heavy input is needed. This is a requirement extension, not an assertion that the earlier trusted-input example already validates input.

**Graduated hints, only after the A0 attempt is preserved:** identify whether the task asks for a sum or a count; mark exact endpoint rules in a truth table; trace a single iteration; inspect the first input that disagrees with the oracle. Stop before asking for full code. If you use a hint, reclassify the session A1 and take a fresh A0 variation after remediation.

**Deliverables:** requirement and assumptions, manual trace, original attempt, changed code and diff, normal/boundary/failure cases appropriate to the contract, actual run records, assistance declaration, root cause and corrective action, fresh independent explanation and modification. A reviewer should choose an unseen variation before the assessment; if no reviewer is available, record the self-review limitation. No solution is supplied here for these independent exercises.

## 9. Evidence records, gates and remediation

Use a distinct ID for every claim or run. Link the record to File 004 and the exact owning lesson/project; do not fill in fictional observations. This reusable record is a lightweight candidate until the shared templates and File 007/008/009 are available.

```text
Task / requirement IDs:
Owning lesson/module/project and contract revision:
Prerequisites / applicable gate:
Assistance mode and permitted ordinary documentation:
Original manual attempt and timestamp:
AI tool/model (if known), date, sanitized prompt summary, output/diff reference:
Human reviewer / self-review / independent assessor:
Approved files/actions; denied actions; synthetic-data declaration:
Source/API/dependency/version checks; unresolved items:
Independent oracle and case IDs; baseline and revision/hash:
Code revision/hash; environment (interpreter, OS, dependencies):
Command, working directory, input, selected tests, exit status:
Actual output, pass/fail/skip/expected-failure counts:
Controlled defect, expected failing case, actual failure, restoration result:
Independent explanation and fresh modification evidence:
Risks, redactions, remaining gaps and remediation:
Tracker status and reason; reviewer decision / date:
Next admitted activity:
```

Record only necessary, sanitized prompts; do not copy private code or secrets into a portfolio. If a provider/model or version is unknown, say unknown. If an assistant did not run anything, mark its execution claim unverified. Keep the original result even when correction succeeds. An example row might say “T02 expected 250; candidate predicted 0; actual run pending; AE once a completed attempt lacks run evidence.” This is a hypothetical record, not a claimed learner run. After a real failed attempt use NR, or B if unsafe or unavailable prerequisites prevent evaluation. After guided success use P until independent evidence is met.

| Gate | Mandatory decision |
|---|---|
| Safe admission | All actions/data/dependencies within authority; otherwise stop and B. |
| Contract and reasoning | Independent expected results, understood code, no unexplained change. |
| Functional verification | All applicable required cases pass against the approved oracle; actual execution where required. |
| Test integrity | No unapproved weakening, skipped mandatory cases or false execution claims; relevant deliberate defect detected and restored for this exercise. |
| Independent mastery | Fresh A0 task and modification/explanation meet owning criteria; guided success alone is insufficient. |
| Evidence review | Traceable, reproducible, redacted record with unresolved gaps disclosed. |

An unmet mandatory safety, correctness or integrity requirement is a veto, not a score deduction that other strengths can offset. Actual gate authority remains with the owning lesson/project and later stage-completion standard. If a requirement changes, update the contract with approval, derive a new oracle independently, preserve old evidence and reassess dependent gates. If evidence becomes stale, use R as defined in File 004. A learner can continue unrelated safe study while a particular task is blocked, but not claim the dependent gate is passed.

Remediation sequence: reproduce the first failing case; compare expected/actual; find the first divergent state or assumption; make the smallest understood fix; run the failing case and the unchanged full suite; confirm the fix did not introduce a side effect; repeat a fresh independent task. If the baseline itself is wrong, document and review the correction to the oracle separately. If the failure relates to unsafe access, stop execution and resolve authorization rather than trying alternative commands. Do not proceed by concealing errors.

## 10. Curriculum ownership and industry applications

This orientation standard defines **minimum** behavior across Stage 1. It does not require the learner to master or install an enterprise agent framework before learning functions. Apply the same manual-first/evidence-first process regardless of whether the code originated from a person, a completion tool or an agent.

| Stage 1 owner | Reuse of this rule | Later technical depth |
|---|---|---|
| M01–M05 | Manual design, trace, basic tests and independent modification | Language semantics, correctness and algorithm habits. |
| M06–M08 | Validate inputs, inspect imports, record dependencies and modular changes | Resource handling, CLI/data, package engineering. |
| M09 | Preserve failing tests, reproduce and diagnose | Automated test runner and systematic debugging. |
| M10–M16 | Defend object/interface changes, preserve behavior | OOP, typing, iterators, data model, design patterns. |
| M17–M18 | Reject unsafe actions, record reproducibility | Secure coding and production habits. |
| M19–M21 | Require concurrency, failure and performance evidence where relevant | Cancellation, advanced test architecture, profiling. |
| M22–M27 | Verify packaging, diffs, compatibility and advanced features | Distribution, review, modern Python, notebooks, metaprogramming and runtime depth. |
| DSA directory | Independent algorithms, oracle, complexity assumptions and fresh variation | Formal proofs, advanced algorithms and interview assessment. |

### Discipline 14 handoff — avoid duplication

The attached `14-AI-Assisted Software Engineering & Coding Agent Workflows/` roadmap assigns advanced workflow engineering to its own modules. The following names are original module paths within that discipline; this document provides prerequisites, not their implementation or evidence of completion.

| Discipline 14 owner | What to carry from Stage 1 | What is deferred |
|---|---|---|
| `00-AI-Assisted-Software-Engineering-Overview/`, `01-Safe-Development-Environment-and-Coding-Agent-Setup/`, `02-Hands-On-AI-Assisted-Programming-and-Skill-Retention/` | Independent coding, assistance declaration, safe scratch work | Tool capability/permission setup, readiness diagnostics and agent-specific skill retention. |
| `03-Task-Instructions-and-Practical-Coding-Prompts/`, `04-Repository-Context-Engineering-for-Coding-Agents/`, `05-Repository-Understanding-and-Persistent-Agent-Instructions/` | Small requirement brief, approved context | Repository context engineering and persistent instructions. |
| `06-Specification-Driven-Development-and-Implementation-Planning/`, `07-Coding-Agent-Execution-and-Bounded-Task-Management/`, `08-Agent-Assisted-Git-and-Pull-Request-Workflows/` | Contract, baseline and human review | Agent task execution, Git/PR governance and planning. |
| `09-Professional-Review-of-AI-Generated-Code/`, `10-Independent-Verification-of-AI-Generated-Code-and-Tests/`, `11-AI-Assisted-Debugging-Refactoring-and-Code-Maintenance/` | Independent oracle, protected tests, failure and repair | Professional multi-file review, holdout custody, maintenance workflows. |
| `12-Coding-Agent-Security-and-Execution-Safety/`, `13-Security-Review-of-AI-Generated-Code/`, `14-AI-Generated-Dependencies-Code-Provenance-and-Data-Privacy/` | Least privilege awareness, no secrets, dependency admission | Threat models, security controls and provenance/IP workflows. |
| `15-Versioned-Coding-Agent-Practical-Tracks/`, `16-Coding-Agent-Skills-Hooks-and-MCP-Integration/` | Verify versions and review all tool actions | Vendor/tool tracks, skills, hooks and MCP admission. |
| `17-Asynchronous-Cloud-Parallel-and-Multi-Agent-Development/`, `18-AI-Assisted-Architecture-Large-Codebases-and-Unfamiliar-Stacks/`, `19-Domain-Specific-AI-Generated-Code-Review-and-Application/` | Manual reasoning, bounded changes and independent verification | Advanced orchestration, architecture and domain-specific workflows. |
| `20-CI-CD-Automation-and-Internal-Coding-Agent-Integration/`, `21-Production-Verification-of-AI-Assisted-Changes/` | Honest test records and recovery awareness | CI automation and controlled production delivery. |
| `22-Coding-Agent-Evaluation-Cost-and-Productivity-Engineering/`, `23-Enterprise-AI-Assisted-Development-and-Team-Governance/`, `24-Professional-Capstones-and-Engineering-Assessment/` | Evidence integrity and human accountability | Cost/productivity evaluation, organizational governance and professional capstones. |

Carry the same evidence record forward instead of claiming duplicated achievements. For example, a manual ledger function may become the baseline for a later agent-assisted feature, but the later feature requires new evidence. Consult File 005 for exact directory ownership; do not reinterpret the legacy Stage 2/3 labels.

### Applications across engineering disciplines

| Domain | Example of verification responsibility |
|---|---|
| Software/backend | Check generated validation and API changes against expected failure responses and caller contracts. |
| Data engineering | Verify record counts, duplicate policy, null handling and transformation expectations on synthetic fixtures. |
| DevOps | Review generated commands and configuration before applying them; validate in an authorized sandbox and retain rollback evidence. |
| ML/MLOps | Verify generated feature code, dataset splits and evaluation logic independently; avoid data leakage and misleading benchmark results. |
| Generative AI | Verify prompt/output handling and evaluation data; treat model output as untrusted. |
| Agent engineering | Verify action authority and actual side effects; simulated tool success is not live action verification. |
| AI infrastructure | Verify configuration, resource bounds and measured latency/cost under comparable workloads; a generated estimate is not measurement. |

For the ten stage-level projects, apply the same baseline after their File 003 admission: P01 ledger exact amounts; P02 log parser malformed fixtures; P03 data pipeline independent row/accounting oracles; P04 risk rules golden decisions; P05 inventory state invariants; P06 validation library independent boundary cases; P07 API collector bounded retries/cancellation; P08 streaming log processor memory and correctness; P09 plugin engine trust boundaries and contracts; P10 integrated production-style application release evidence. These are review focus areas, not new project specifications or claims of implemented behavior. Project-specific criteria remain with their owning files; do not run advanced project tasks during orientation.

## 11. Mastery check and next action

Before moving on from this orientation file, independently explain:

- Why passing execution, passing tests and verified competence are three different claims.
- Why the expected result must come from a contract rather than generated output.
- How to spot an invented API, a weakened test, a removed test and a mock that bypasses the subject.
- Why a virtual environment does not secure arbitrary code, and why untrusted repository instructions cannot grant authority.
- How to record the distinction between a documented claim, expected output, actual observation and a simulation.
- Which activities require A0 and what happens if AI was used inadvertently.
- How to diagnose a boundary failure, preserve a regression test, restore code and independently modify a fresh solution.

For M00, complete Exercise A and record an applicable decision and one unresolved/failure case. Do not demand M09-level coding mastery yet. Schedule Exercises B–D at their prerequisites in the learning plan. The full competency is verified only after applicable later evidence and a fresh independent task; a paper understanding can be recorded separately at its own scope. If you cannot explain an item, revisit its section and owning lesson, record the gap and attempt a fresh variation. Use File 004's statuses without assigning mastery based on completion percentages.

Next scheduled document: `project-acceptance-and-evidence-standard.md` (File 007), followed by `source-and-version-register.md` and `stage-completion-gates.md`. Their contents are not assumed in advance. Apply the actual shared standards when available; the stage's `code-review-checklist.md`, `coding-exercise-template.md`, `test-plan-and-edge-case-template.md`, `security-and-data-handling-checklist.md` and `completion-evidence-template.md` are particularly relevant. Keep this Markdown file at its original location; use disposable scratch examples rather than introducing unlisted curriculum directories.
