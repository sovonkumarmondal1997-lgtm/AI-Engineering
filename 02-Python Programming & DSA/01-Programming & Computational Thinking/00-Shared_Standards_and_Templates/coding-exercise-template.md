# Coding Exercise Template — Learning Guide and Reusable Exercise Record

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Folder:** `00-Shared_Standards_and_Templates/`  
**Revision:** 1.0 — working curriculum candidate  
**Audience:** Beginner through advanced Python learner; activate sections according to taught prerequisites.

## 1. Purpose and learning outcomes

A coding exercise is a bounded programming problem that develops a particular skill and provides observable evidence that the learner can apply it. Its specification says what must happen, not necessarily how to implement it. An exercise is different from a lesson (which teaches a concept), a worked example (which demonstrates a solution), a project (which integrates several skills into a usable artifact), and an assessment (which evaluates ability under defined conditions). One exercise can serve as an assessment only when its assistance rules and acceptance criteria are appropriate.

This document provides a reusable way to move from an idea to an independently implemented, tested and explained solution. Do not fill a template just to finish paperwork. The value is in solving a clearly defined problem, detecting mistakes and establishing evidence. Start with [Shared Standards and Templates](README.md). The stage's actual learning sequence, AI-use rules and completion gates take precedence over these working conventions. Do not mark unavailable required checks as passed.

After using this template, you should be able to:

- Restate a problem, identify missing information, and translate it into measurable requirements.
- Identify inputs, outputs, preconditions, postconditions, invariants, error behavior and side effects.
- Decompose a problem into smaller tasks, reason about alternatives and trace a planned algorithm before writing it.
- Produce meaningful expected results independently of the implementation, including boundary and invalid inputs.
- Implement readable Python code, execute it safely, diagnose a failure and verify a correction.
- Explain your decisions, resource use and limitations without relying on an AI assistant.
- Preserve requirements, tests, actual execution evidence and assistance disclosure; complete a fresh independent variation.

## 2. Concepts, prerequisites and difficulty

### 2.1 Understand the anatomy of an exercise

| Term | Meaning | Small example |
|---|---|---|
| Objective | Observable skill to develop | Implement and test an inclusive comparison. |
| Problem statement | The need expressed without prescribing unnecessary implementation details | Flag an amount for review when it reaches a limit. |
| Functional requirement | A required observable behavior | Return a Boolean indicating whether review is required. |
| Non-functional requirement | A quality or operating constraint | Process only authorized local inputs. |
| Input domain | Values and types the contract accepts | Nonnegative built-in integers. |
| Output | Return value, printed result, file or other observable effect | Return `True` or `False`; do not print it inside the function. |
| Precondition | Condition that must hold for an operation's successful path | Amount is a valid nonnegative integer. |
| Postcondition | Condition that holds after successful execution | Result is a Boolean matching the threshold rule. |
| Invariant | Property maintained at each specified point of an operation | An inventory balance never becomes negative after an accepted update. |
| Error contract | Observable behavior when an input or operation fails | Raise the specified exception rather than silently giving an ordinary result. |
| Side effect | Change outside the returned value | Writing a file or mutating a caller's list. |
| Constraint | Limit that must be respected | No network access; no third-party packages. |
| Assumption | Stated condition used to reason about the exercise | All amounts have already been converted to minor units. |
| Non-goal | Something deliberately excluded | No currency conversion or real lending decision. |
| Acceptance criterion | A verifiable condition for completion | A value equal to the threshold returns `True`. |
| Test oracle | Independent reason for the expected result | Compare by hand against the stated rule, not the candidate code. |
| Fixture | Controlled input or setup for a test | A synthetic list of transactions, including an empty list. |
| Dry run | Manual tracing of values and execution steps | Record input, comparison result, selected branch and output. |
| Regression | A previously correct behavior becomes incorrect | Changing `>=` to `>` breaks the equality case. |

A precondition does not excuse failing to handle invalid input when the contract explicitly requires rejection. Successful paths have preconditions; rejection paths have their own requirements. An invariant must specify when it holds (for example, after each successful update), not merely state a desired outcome at program exit.

Separate the **specification**, **solution** and **test fixtures**. The specification establishes the obligation; code implements it; fixtures and expected outcomes challenge that implementation. You can change an implementation without changing its contract. If a requirement is wrong or ambiguous, agree on the revised requirement, record the change and update the corresponding expected results before modifying code. Do not move a boundary simply because the program failed a test.

### 2.2 Prerequisite-aware learning progression

Reuse basic file navigation, terminal, operating-system and safe-workspace skills from `01-Computer Fundamentals/`. You do not need a cloud account, GPU or paid service. Learn the relevant Python lesson before attempting its independent exercise. Do not require Git, classes, test frameworks, packaging or profilers before those topics have been introduced.

| Level | Prerequisites | Suitable exercise | Minimum evidence |
|---|---|---|---|
| Orientation | Reading, arithmetic, simple comparisons | Describe input/process/output on paper. | Restatement, expected results, manual trace. |
| Beginner | Expressions, variables, conditionals, loops as applicable | Small script or bounded calculation. | Original attempt, runnable code when ready, manual checks. |
| Intermediate | Functions, collections, exceptions, files; module 08 for Git/environments and 09 for automated tests | Reusable function, parser or CLI task with explicit contract. | Revision, repeatable checks, failure diagnosis and retest. |
| Advanced | Relevant OOP, types, design, security, concurrency or packaging lessons | Component behavior under resource or failure constraints. | Interface and resource contracts, regression evidence, design rationale. |
| Integration | Relevant project/module prerequisites | End-to-end feature with multiple components and recovery behavior. | Traceability, reproducibility, review, independent defense. |

Difficulty depends on the skills required, input complexity, number of dependencies, ambiguity, failure modes and independence—not line count. Use the actual prerequisite map rather than assuming numerical folder order is strict. If an exercise intentionally introduces a new concept, label it as guided practice and teach it before independently assessing it.

## 3. How to design and solve an exercise

### 3.1 Define the problem before implementing it

Use this repeatable sequence. For a tiny exercise, one page may be sufficient. For a larger feature, link separate records instead of repeating entire documents.

```text
Lesson objective → guided example → independent restatement and initial attempt
→ input/output and failure contract → safety check → expected cases and acceptance IDs
→ decomposition and dry run → implementation → execution → debugging and retest
→ review and evidence → independent variation → applicable completion gate
```

First ask what the caller needs. Identify whether the task expects a function result, console output, a file, a state update or a combination. Specify units, data representation, types, allowed ranges, ordering and treatment of missing values. For input from a terminal or file, distinguish raw text from the converted value; the function contract might reject a string even when a CLI is expected to parse that string. Identify whether the function may mutate its inputs. If a caller is expected to retry, define the permitted behavior on repeated invocation.

Write requirements using observable language. “Make it fast” is not an acceptance criterion. “Process a fixture of 1,000 rows without loading an unbounded source into memory” establishes a relevant workload but still needs a measurement method and agreed memory limit if memory usage is a release gate. Do not invent arbitrary performance thresholds for a beginner task.

### 3.2 Decompose and reason

Break the problem into manageable responsibilities. For example, a file-based report may require input validation, parsing, computation, output formatting and cleanup. Some steps may be unnecessary for a pure calculation. Do not create classes, service layers or abstractions simply because they are possible. Prefer the smallest understandable solution that meets the requirements.

Use a paper sketch before code: identify the inputs, transformations, outputs and failure paths. Pseudocode is an informal description of the algorithm; it is not executable Python. It should be detailed enough to dry-run, but it need not prescribe variable names or syntax. For independent exercises, the learner writes the pseudocode. An instructor may give an initial hint about decomposition, but should avoid giving the full algorithm if algorithm design is the skill being assessed.

An example of a dry-run table (for a guided arithmetic problem):

| Step | Input/state | Operation | New state or result |
|---|---|---|---|
| 1 | price = 30, quantity = 2 | Read the stated values | price = 30, quantity = 2 |
| 2 | Both inputs | Multiply | total = 60 |
| 3 | total = 60 | Return total | 60 |

This demonstrates a trace; it is not execution evidence. For loops, record initialization, representative iterations and termination; for mutable state, compare before and after; for recursion, identify the base case after the relevant lesson. If a loop invariant is part of the task, explain why initialization, each update and termination preserve the required property. Formal proofs and specialized algorithm design are developed in `02-Data Structures & Algorithms/`.

### 3.3 Build expected cases before writing the solution

Choose inputs based on the specification, not on lines already written. An ordinary example checks typical behavior; a boundary example checks immediately below, at and above a threshold. Empty, missing and invalid values are distinct: an empty list may be valid, `None` may be invalid, and an omitted required argument may be rejected by Python before the function body runs. Define these explicitly where relevant. Do not force every category into an exercise that has no corresponding behavior.

| Case family | Questions to ask |
|---|---|
| Normal | What should typical, valid input produce? |
| Boundary | Where does the rule change? What happens at both ends of the permitted range? |
| Empty/missing | Is an empty collection accepted? Is a missing value allowed? |
| Invalid | What about incorrect type, malformed text, negative numbers, or unsupported values? |
| State | Are mutations, duplicates, ordering and repeated calls intentional? |
| Failure | What if a file is missing, a write fails, or a dependency times out? |
| Resources | Is input bounded? Does the operation finish and release resources? |
| Regression | Does the new implementation still meet previously accepted behavior? |

Derive expected results using a small hand calculation, truth table, contract, trusted independent implementation or other justified oracle. Keep the oracle independent of the algorithm under test. Do not use the candidate function to generate its own expected output. Use small synthetic inputs that expose the behavior clearly. Record test IDs and requirement IDs. For example, T-02 verifies R-01 at the threshold. A single requirement may need multiple cases, and one case can check several requirements.

### 3.4 Implement, debug and improve

Work in small increments. First implement one required behavior, then test it. Add relevant error behavior. Use meaningful names, consistent indentation, narrowly scoped functions and comments that explain non-obvious decisions. Do not introduce unneeded dependencies or swallow errors merely to avoid a traceback. Type annotations, when taught, communicate intent; they do not generally enforce runtime validation. Review changes using [Code Review Checklist](code-review-checklist.md).

Debugging is a disciplined investigation of why observed behavior differs from expected behavior. A useful sequence is:

1. Reproduce the failure using the smallest permitted input.
2. Record the exact input, command, expected result and actual result or exception.
3. Read the traceback from the error toward the relevant user-code location; distinguish syntax, runtime and logical errors.
4. Form a specific hypothesis, such as an incorrect boundary condition; inspect intermediate values using manual tracing, temporary diagnostic output or a debugger after it has been taught.
5. Change one relevant cause, then rerun the failing case and related regression cases. Preserve the original failure and subsequent passing evidence.
6. Remove temporary sensitive or distracting output and ensure diagnostic changes did not modify the contract.

A debugger such as `pdb` can pause at a breakpoint, inspect local values and step through code. Use it locally with synthetic data. It can execute expressions in the debugging context, so do not paste untrusted commands. Before the debugger lesson, paper traces and carefully scoped print statements are sufficient. Never publish private variables, secrets or real records in debugging output.

Refactoring means changing internal structure while preserving specified behavior. Establish a passing baseline first, change structure in small steps, then rerun the unchanged acceptance tests. If tests were wrong, correct them through a separate documented requirement review. Never weaken assertions, delete inconvenient cases or mock away the very behavior that must be tested.

### 3.5 Complexity, resources and engineering trade-offs

Begin with concrete questions: How many items does the program examine? Does it store a second copy? Can it stop early? What grows when inputs grow? Once taught, define an input-size variable (for example, `n` records) and discuss time and auxiliary space. A single scan doing constant-cost work per item takes O(n) time in that model; building a new list of n items uses O(n) additional storage for references. Actual costs can depend on integer size, string length, allocation, I/O and runtime implementation. Formal asymptotic analysis and proofs belong to Stage 2; don't claim an unqualified O(1) operation when values or their representation can grow without bound.

For advanced exercises, separate algorithmic reasoning from empirical measurement. Define workload, environment, metric, baseline, repeated runs and resource limits before measuring. State whether elapsed time includes setup and I/O. Report actual measurements and uncertainty rather than promised speedups. Correctness and safety must be preserved during optimization. Record a significant architectural choice with [Architecture Decision Record Template](architecture-decision-record-template.md), but do not require an ADR for routine syntax choices.

### 3.6 Safe execution and responsible AI assistance

Before running code, confirm the working directory, input ownership, destination paths and permissions. Use local synthetic fixtures, disposable directories and bounded workloads. No external service or real financial/personal data is needed in the worked example. Do not execute untrusted scripts, use administrator privileges, install unapproved packages, write to production resources or upload source/data without authorization. A virtual environment is not a security sandbox. If a file operation is taught, constrain paths to an approved workspace, handle conflicts explicitly and test cleanup on failure. Never include real secrets in code, tests, logs or prompts. If sensitive data was exposed, stop and follow the applicable incident process, including credential revocation or rotation when appropriate.

Use the [Security and Data Handling Checklist](security-and-data-handling-checklist.md) for relevant risks and the [Test Plan and Edge Case Template](test-plan-and-edge-case-template.md) for substantial tests. If those shared files are not yet available, follow the shared README and preserve outstanding verification items. A task involving external actions or paid resources must be separately authorized and bounded; use a mock or local simulation otherwise.

Define assistance before starting:

- Guided: the learner may see a worked demonstration and ask permitted questions.
- Independent practice: attempt the problem unaided first; use progressive hints only after recording the initial plan and specific difficulty. Disclose each hint and affected work.
- Independent assessment: no AI-generated solution, AI debugging or other assistance prohibited by the applicable gate. Use only permitted references. If assistance compromises independence, record that attempt as assisted and perform a fresh task under the required conditions.

After any permitted AI assistance, inspect the actual changes, verify library APIs and dependency provenance, run your own requirement-derived tests, explain each part, and perform an unaided variation. Do not treat an assistant's assertion that tests passed as execution evidence. Never share restricted material or credentials. Store full solutions separately from independent exercises; release them only after the relevant attempt and permitted assessment conditions. For a solo learner, a previously seen problem is practice, not a secure hidden assessment.

## 4. Reusable templates

### 4.1 Choosing the appropriate size

The lightweight version is for one small learning objective. The full version supports modules, projects and advanced engineering tasks. **Core** fields are required for this working exercise convention; **conditional** fields apply when the exercise involves the relevant behavior or taught tooling; **optional** extensions are enrichment, not substitutes for core acceptance. A required check that cannot run is `Blocked` or `Not run`, not `N/A`. Stage or project policy may require additional fields.

Copy the template into the relevant exercise or project record, preserving this shared reference. Do not overwrite the master template. Replace bracketed placeholders. Use the real source lesson path and exact revision when known. Maintain a dated local snapshot before Git is taught; later record the commit and working-tree changes. A small exercise may use manual evidence instead of automated tests until the appropriate module. Larger tasks should link a separate test plan, review record and project README instead of copying their entire contents.

### 4.2 Lightweight exercise record (beginner)

```markdown
# EX-[ID] — [title]
- Lesson/module/subcategory: [actual relative path]
- Difficulty/prerequisites: [level; required skills]
- Objective: [observable skill]
- Problem/non-goals: [what to solve; what is excluded]
- Contract: [input domain/units; output; error behavior; side effects; constraints]
- Assistance rules: [guided/independent; allowed resources]
- Safety: [local workspace; synthetic data; permissions]

## Expected cases and acceptance
| Test ID | Requirement ID | Input | Expected result and independent basis |
|---|---|---|---|
| T-01 | R-01 | [input] | [expected; why] |

## My attempt
- Restatement and decomposition: [own words]
- Plan/pseudocode and dry run: [before code]
- Implementation reference: [file/snapshot]
- Actual results: [case IDs, procedure/command, observed result, status]
- Defect and correction: [failure, cause, fix, retest; or none observed]
- Assistance disclosure: [none or actual help]
- Reflection and independent variation: [explanation; fresh task reference]
- Acceptance: [Pass/Fail/Blocked/Not run; evidence; outstanding items]
```

### 4.3 Full exercise specification and learner record

Use parts A and B as the exercise specification, part C as the learner's work and part D as verification. Keep a teacher's solution or holdout cases outside the learner-visible specification until appropriately released. A completed example is not evidence of a learner completing the task.

```markdown
# EX-[ID] — [specific exercise title]

## A. Exercise specification (core)
- Discipline/stage: [exact names]
- Category/module/subcategory: [exact names or justified N/A]
- Associated lesson(s): [relative link(s)]
- Exercise revision/date/owner: [values]
- Difficulty and time box: [level; suggested duration, not an automatic pass]
- Prerequisites and readiness check: [skills and how checked]
- Learning objectives: [observable actions O-01, O-02 ...]
- Relevant Python concepts: [already taught; new concept only for guided work]
- Assistance policy: [guided/independent/assessment; permitted tools and references]
- Problem and context: [need, intended caller, why useful]
- Non-goals: [excluded behaviors]
- Assumptions: [explicit; resolution owner if uncertain]

### Contract and requirements
| ID | Required observable behavior | Priority | Acceptance method |
|---|---|---|---|
| R-01 | [behavior] | Required | [T-01 or manual check] |

- Inputs: [types, representation, units, domain, size, format, examples]
- Outputs: [type, shape, units, return/print/write, ordering]
- Preconditions: [successful-call conditions]
- Postconditions: [success guarantees]
- Invariants (conditional): [property and points at which it must hold]
- Error behavior: [invalid/missing input and failure response]
- Side effects: [allowed mutations, files, external calls; or none]
- Constraints: [permitted tools, dependencies, time/resource bounds, compatibility]
- Non-functional requirements (conditional): [measurable quality/safety limits]
- Security and execution boundaries: [workspace, fixture rights, permissions,
  data classification, prohibited actions, resource limit and cleanup as applicable]
- Significant design choices (conditional): [ADR reference or decision rationale]

### Representative examples and test design
| Test ID | Requirement ID(s) | Category | Setup/input | Expected result/error/state | Oracle |
|---|---|---|---|---|---|
| T-01 | R-01 | Normal | [value] | [result] | [independent reasoning] |

- Relevant normal, boundary, empty/missing, invalid, failure and regression cases.
- Justified N/A for inapplicable case families.
- Independent test/holdout owner and custody (conditional): [where kept, who can see;
  if self-administered, state that limitation; no hidden-test claims without evidence]
- Test-plan reference (conditional): [link to actual test plan]

## B. Learning activities (core)
- Guided demonstration: [separate related example, tracing activity, expected behavior]
- Independent task: [precise deliverable, no complete solution]
- Progressive hints: [conceptual hint; narrower diagnostic hint; no solution release]
- Answer release: [after independent attempt and only as permitted]
- Optional extensions: [new requirement and additional acceptance criteria]

## C. Learner attempt (core; complete before requesting solution assistance)
- Start date, prerequisites checked and initial unaided effort: [record]
- Restatement and questions: [own words; unresolved ambiguity]
- Decomposition: [smaller responsibilities]
- Algorithm/pseudocode or diagram: [own plan]
- Dry run: [input, step, state, output; expected not observed]
- Alternatives and trade-offs (conditional): [why chosen]
- Implementation references: [files, revision/snapshot]
- Environment: [OS, interpreter/version, dependencies, setup/commands]
- Complexity/resources (conditional): [input-size measure, time, space, assumptions;
  observed benchmark only if actually measured]
- Actual assistance: [tool/person, purpose, affected work, permitted status]

## D. Verification and acceptance (core)
| Test ID | Revision | Procedure/command | Expected | Actual | Status | Evidence |
|---|---|---|---|---|---|---|
| T-01 | [rev] | [steps] | [expected] | [observed or Not run] | [state] | [reference] |

- Environment and run date: [exact conditions; exit status where applicable]
- Test and requirement coverage: [missing/blocked cases, reason]
- Debug log: [reproduction, hypothesis, inspected state, correction, rerun]
- Regression checks: [original test IDs and actual rerun results]
- Code review: [self/peer distinction, findings, closure and evidence]
- Safety and cleanup: [checks, actual outcome, residual risk]
- Required deliverables: [source, notes, tests, logs, review, supporting links]
- Reflection: [what learned, limitations, what to improve]
- Independent mastery: [fresh task ID, allowed resources, explanation,
  unaided implementation/change, actual check results]
- Acceptance decision: [Pass/Fail/Blocked/Not run; justified N/A per check]
- Outstanding requirements and remediation: [owner/action/retest]
- Completion evidence reference: [actual record; applicable module gate]
```

### 4.4 Field-quality and evidence rules

| Field | Quality check |
|---|---|
| Objective | Describes an action you can demonstrate, not merely “understand Python.” |
| Requirement | Has a stable ID and observable outcome; avoids ambiguity about units and error paths. |
| Example | Input and expected result follow the same contract, including types. |
| Plan | Written before the implementation or explicitly labeled retrospective. |
| Test | Has an independent basis; not a tautology or duplicated implementation. |
| Result | Identifies actual run or manual verification; no fabricated log, date or pass. |
| Difficulty | Respects prerequisites and assesses intended skills. |
| Assistance | Accurately discloses permitted and unpermitted help. |
| Extension | Has separate scope and acceptance; does not silently alter the original contract. |
| Completion | Links evidence to the correct revision and records unresolved items. |

Use the [Lesson Template](lesson-template.md) for theoretical instruction; this file specifies and records practice. Use [Completion Evidence Template](completion-evidence-template.md) for learning claims, and [Project README Template](project-readme-template.md) when the exercise becomes a reusable project. Where those files are pending, the shared README describes their intended responsibilities. Do not present their future content as established policy.

## 5. Completed guided exercise example — deterministic review threshold

This is a completed teaching example, not the independent assessment. The same rule appears in the shared roadmap and earlier review material. Do not count reproducing its known solution as unseen problem-solving. The related independent activity in section 6 has no complete solution here. The business rule is synthetic and is not a real financial risk model or a financial recommendation.

### 5.1 Exercise specification

**ID:** EX-GUIDED-001; revision 1.0. **Difficulty:** beginner on paper, intermediate when implementing validation and automated tests. **Suggested practice:** 20 minutes tracing and 30–45 minutes implementing/reviewing after prerequisites. **Learning context:** `01-Computational-Thinking-and-Program-Design/`, `02-Python-Core-Language-and-Data-Types/`, `03-Control-Flow-and-Iteration/`, `04-Functions-Scope-and-Functional-Programming/`, followed by `06-Exceptions-Validation-and-Resource-Management/` and `09-Testing-and-Systematic-Debugging/` as prerequisites permit. Primary theory: `01-Computational-Thinking-and-Program-Design/SC03-Requirements-Correctness-and-Debugging/09-requirements-constraints-and-test-cases-before-coding.md`; also `SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md` within that module, `06-Exceptions-Validation-and-Resource-Management/SC01-Error-Taxonomy-and-Exception-Handling/01-exceptions-validation-and-useful-errors.md`, and `09-Testing-and-Systematic-Debugging/SC01-Test-Levels-Pytest-and-Test-Design/04-boundary-invalid-and-regression-tests.md`. These are existing tree entries; the lesson bodies and final prerequisites must be checked when studying. **Prerequisites:** comparisons, functions, Boolean values, type identity and exceptions for full implementation; automated testing only after testing instruction. **Readiness:** explain `999 < 1000`, `1000 == 1000`, `1001 > 1000` and the difference between a returned Boolean and printed text. **Assistance:** guided; viewing the complete example is allowed.

**Problem:** A local toy transaction review tool needs a deterministic flag. Implement `is_review_required(amount)` returning whether a nonnegative amount in integer minor units reaches 1000. The rule is inclusive. No input conversion, currency rounding, storage, logging, API call or real transaction data is needed.

**Objectives:** O-01 translate an inclusive rule into a Boolean result; O-02 distinguish invalid types from invalid values; O-03 derive independent cases, trace behavior and detect a boundary regression.

| ID | Required behavior | Acceptance |
|---|---|---|
| R-01 | For nonnegative built-in integer input, return `True` when amount is at least 1000 and `False` otherwise. Return actual `bool`, not 0/1. | T-01–T-05 |
| R-02 | Reject a negative built-in integer with `ValueError`. | T-06 |
| R-03 | Reject all other types with `TypeError`, including `bool`, strings, floats, `None` and custom integer subclasses. | T-07–T-12 |
| R-04 | No I/O, input mutation, external calls or mutable global state; only deterministic calculation or specified exception. | Inspection; repeated-call case T-13 and output capture T-14 |
| R-05 | The single required argument cannot be omitted. | T-15 |

**Contract:** exactly one argument; successful-call precondition is built-in `int` with value >= 0. No maximum numerical amount specified; do not construct enormous adversarial integers for the lab. Postcondition is a Boolean equivalent to the stated rule. Input is immutable, no state invariant beyond absence of mutable state is needed. Invalid input type is rejected first, then negative value. Error messages are explanatory but not part of the exact public contract. `bool` is a subclass of `int`; accepting only the exact built-in type is a deliberate exercise choice, not the general rule for Python input validation. An omitted argument is a call-signature error raised by Python; T-15 checks its class separately. No dependencies beyond Python's standard library. Workspace: a new local practice directory, synthetic inputs only; no installs, network or privileged access.

### 5.2 Expected test matrix (before execution)

| Test ID | Requirement | Input/setup | Expected result | Independent basis |
|---|---|---|---|---|
| T-01 | R-01 | 0 | `False` | Minimum valid amount, below limit |
| T-02 | R-01 | 500 | `False` | Ordinary amount below limit |
| T-03 | R-01 | 999 | `False` | One below 1000 |
| T-04 | R-01 | 1000 | `True` | Equality included |
| T-05 | R-01 | 1001 | `True` | One above limit |
| T-06 | R-02 | -1 | `ValueError` | Negative value forbidden |
| T-07 | R-03 | `"1000"` | `TypeError` | String is not built-in int |
| T-08 | R-03 | `True` | `TypeError` | Boolean excluded |
| T-09 | R-03 | 1000.0 | `TypeError` | Float excluded |
| T-10 | R-03 | `None` | `TypeError` | Missing-value sentinel excluded |
| T-11 | R-03 | `""` | `TypeError` | Empty text excluded |
| T-12 | R-03 | An instance of an int subclass | `TypeError` | Exact-type policy |
| T-13 | R-04 | 1000, 999, 1000 in sequence | `True`, `False`, `True` | Same input has same result |
| T-14 | R-04 | 1000, capture stdout/stderr | Both empty | Function does not print |
| T-15 | R-05 | No argument | `TypeError` | Required positional argument missing |

T-15 checks the interface; T-14 only checks the captured Python streams, not all possible I/O. Source inspection complements these tests. File-not-found, timeouts, concurrency, external dependency failure and integration tests are N/A because the function performs no such operations. These are public illustrative cases, not protected holdout tests.

### 5.3 Guided decomposition and dry run

Break the rule into three concerns: validate the type; validate the value; apply the comparison and return the result. This is the guided solution's pseudocode, not the required plan for section 6.

```text
Receive amount
If the exact type is not built-in integer: signal TypeError
If amount is negative: signal ValueError
Return whether amount is greater than or equal to 1000
```

| Input | Type valid? | Nonnegative? | Comparison | Expected outcome |
|---|---|---|---|---|
| 999 | Yes | Yes | False | `False` |
| 1000 | Yes | Yes | True | `True` |
| -1 | Yes | No | Not evaluated | `ValueError` |
| True | No | Not evaluated | Not evaluated | `TypeError` |

A beginner can stop at this manual trace and revisit implementation after functions/exceptions. Avoid pretending a paper trace is a runtime test. The chosen implementation has a fixed number of guard and comparison operations; under a bounded-size input model it uses constant auxiliary space and time. Python integers can be arbitrary precision, so do not generalize this observation into a bound for all integer arithmetic or conversion workloads. There is no benchmark claim.

### 5.4 Guided implementation and checks

Save the following in `review_rule.py` within the local exercise workspace, not the shared templates folder. Read every line and predict the outcomes first.

```python
# review_rule.py

def is_review_required(amount: int) -> bool:
    """Return whether a valid amount reaches the review threshold."""
    if type(amount) is not int:
        raise TypeError("amount must be an integer")
    if amount < 0:
        raise ValueError("amount must be non-negative")
    return amount >= 1000
```

The type guard enforces exact-type policy; an `isinstance(amount, int)` guard alone would accept booleans and integer subclasses. The annotation is useful documentation but is not itself a runtime guard. After the type is known, the value guard handles the invalid range. The final expression directly returns a Boolean. A threshold of 1000 is in the specified units; no hidden conversion or state is introduced.

After automated testing is taught (and you can read basic class and context-manager syntax, including the small int subclass fixture), save this public guided test suite in `test_review_rule.py` alongside the function. `unittest.TestCase` groups related checks; `assertIs` checks identity with the Boolean singleton rather than mere equality to 0 or 1; `assertRaises` requires the specified exception class or a subclass. `subTest` labels individual cases within one test method, so the reported number of methods differs from the number of matrix rows. `redirect_stdout` and `redirect_stderr` capture text from Python's standard streams inside the context. They temporarily change process-global streams: this serial test is appropriate, but do not reuse the technique as a thread-safe capture mechanism or for subprocess output.

```python
# test_review_rule.py
import io
import unittest
from contextlib import redirect_stderr, redirect_stdout

from review_rule import is_review_required


class DerivedInt(int):
    pass


class ReviewRuleTests(unittest.TestCase):
    def test_valid_amounts(self):
        cases = [(0, False), (500, False), (999, False),
                 (1000, True), (1001, True)]
        for amount, expected in cases:
            with self.subTest(amount=amount):
                self.assertIs(is_review_required(amount), expected)

    def test_negative(self):
        with self.assertRaises(ValueError):
            is_review_required(-1)

    def test_invalid_types(self):
        cases = ["1000", True, 1000.0, None, "", DerivedInt(1000)]
        for amount in cases:
            with self.subTest(amount=amount):
                with self.assertRaises(TypeError):
                    is_review_required(amount)

    def test_repeatability(self):
        self.assertIs(is_review_required(1000), True)
        self.assertIs(is_review_required(999), False)
        self.assertIs(is_review_required(1000), True)

    def test_no_print(self):
        out, err = io.StringIO(), io.StringIO()
        with redirect_stdout(out), redirect_stderr(err):
            self.assertIs(is_review_required(1000), True)
        self.assertEqual(out.getvalue(), "")
        self.assertEqual(err.getvalue(), "")

    def test_missing_argument(self):
        with self.assertRaises(TypeError):
            is_review_required()
```

Open a terminal in that workspace; use the approved interpreter command for your system (`python`, or `python3` where appropriate). Confirm its version and execute the explicit test module:

```bash
python --version
python -m unittest -v test_review_rule
```

Expected: six test methods reported, all successful; exit status zero. The six methods cover fifteen matrix cases (some have multiple checks). Actual results for your own run are not yet recorded. No third-party dependency is necessary. If the command cannot import your module, confirm both filenames, working directory and interpreter before changing code.

### 5.5 Guided debugging and review activity

Make a disposable copy of the exercise (do not alter your accepted baseline). Change only the final comparison from `>=` to `>`. Predict which cases must fail before running the unchanged tests. T-04 should detect the equality defect; T-13 and T-14 also call the equality boundary. Their result assertions may fail before later repeatability/output checks; that does not establish an output or state defect. The ordinary below/above values alone cannot distinguish the implementations. This is deliberate fault injection in a local exercise, not a production change.

Record the failed test names and their observed assertion messages. Compare the required inclusive rule with the changed code. Restore `>=` in your copy and rerun the entire original test suite. Confirm recovery; compare code against the original requirements and review the tests themselves. A passing test suite is useful evidence for tested cases, not proof for all possible behavior. If your result differs from the prediction, investigate rather than copying a sample log. Remove disposable files only within your own workspace once evidence is saved.

### 5.6 Example acceptance and evidence record

This is an example of a completed specification and guided implementation; the learner's execution and acceptance fields are intentionally blank until actually performed.

| Item | Expected artifact or outcome | Learner status |
|---|---|---|
| O-01/O-02 | Own manual trace and explanation of validation order | Not run |
| R-01–R-03, T-15 | Original test suite, actual output and exact revision | Not run |
| R-04 | Inspection of implementation and T-13/T-14 | Not run |
| O-03 | Fault reproduction, unchanged tests, restored passing results | Not run |
| Review | Self-review of function and test design | Not run |
| Safety | Local synthetic inputs, disposable copy, cleanup | Not run |
| Independent mastery | Section 6 unaided task and evidence | Not run |

Deliver the trace, `review_rule.py`, `test_review_rule.py`, the interpreter version, command/output, defect and retest record, assistance disclosure, explanation and independent task record. Record actual status in the completion evidence template. Do not claim an independent pass for merely transcribing this demonstration.

## 6. Independent coding task — configurable range classification

Do this after the guided demonstration, without consulting a complete solution. This is a new exercise, not an existing project-tree file. No implementation, algorithm answer or complete automated test suite is supplied. The public cases are specifications, not hidden assessment data. If you have not yet studied functions and exceptions, defer executable implementation and work on a manual interpretation first.

**ID:** EX-INDEPENDENT-001. **Objective:** independently interpret two inclusive boundaries, validate a function contract, derive tests and explain the behavior. **Relevant concepts:** comparisons, conditionals, functions, types, exceptions, Boolean logic and automated testing when taught. **Difficulty:** intermediate. **Assistance:** no AI or solution lookup for the first attempt and mastery run. Standard library reference permitted if the applicable assessment permits it; record what was consulted.

Implement `classify_amount(amount, lower, upper)` for a local synthetic categorization task. Each argument must have exact built-in type `int` and be nonnegative. Reject any wrong type with `TypeError` before considering value validity; reject any negative integer or a reversed interval (`lower > upper`) with `ValueError`. On success return the exact string `below`, `within`, or `above`: the inclusive interval is within, everything smaller than lower is below, and everything larger than upper is above. Equal bounds are valid. No conversion, printing, state mutation, I/O, or third-party packages.

| ID | Acceptance criterion |
|---|---|
| R-01 | All three successful categories match the specified contract, including equality at both bounds. |
| R-02 | All wrong types are rejected with `TypeError` before checking values. |
| R-03 | Negative values or reversed bounds are rejected with `ValueError`. |
| R-04 | Repeated calls are deterministic; no side effects; source readable and explainable. |

| Public case ID | Input `(amount, lower, upper)` | Expected |
|---|---|---|
| T-01 | `(9, 10, 20)` | `below` |
| T-02 | `(10, 10, 20)` | `within` |
| T-03 | `(15, 10, 20)` | `within` |
| T-04 | `(20, 10, 20)` | `within` |
| T-05 | `(21, 10, 20)` | `above` |
| T-06 | `(0, 0, 0)` | `within` |
| T-07 | `(1, 2, 1)` | `ValueError` |
| T-08 | `(-1, 0, 2)` | `ValueError` |
| T-09 | `(True, 0, 2)` | `TypeError` |
| T-10 | `(-1, "0", 2)` | `TypeError` |

Before coding, complete the lightweight or full record: restate the problem, identify successful/error paths, calculate at least four additional expected cases (including invalid inputs in positions other than amount), write your own pseudocode and trace an equal-bound case. Then implement in your own local exercise file, write your own checks, execute them, record failures and correct them. Explain type-versus-value error precedence and verify absence of side effects by inspection and appropriate checks. Document complexity only with clear input-size assumptions.

**Progressive hints — read only if stuck after an attempt:**

1. Draw a number line with two marked points; label the regions and endpoints.
2. Separate what makes a call valid from what classifies a valid call. Consider cases containing multiple simultaneous invalid inputs.
3. Compare your expected table with the observed result for each endpoint. Trace the exact condition that led to the unexpected category. Do not change the expected category to fit the code.

If you used hints, label the attempt as assisted. A fresh variation under the required no-assistance conditions is needed for independent assessment. Do not ask for the full solution before you submit your initial plan and attempted implementation. An assessor can select another equivalent boundary problem after the attempt; this published problem cannot serve as a secret holdout once studied.

**Optional extension:** after core acceptance, specify a separate batch-classification interface that preserves input order and defines whether one invalid record rejects the whole batch or produces a per-record error. Document that choice, empty input, input mutation policy, and an appropriate size bound. Do not change the original function's contract. A second extension, after performance lessons, compares two correct implementations on identical bounded synthetic workloads with actual measurements. Neither is required for the core exercise.

## 7. Application across the Python curriculum

The following are suggested exercise applications based on the original tree, not new mandatory project requirements. Use the actual module's lessons, `practice-questions.md`, `Projects/` and `completion-gate.md` where present. Keep theory and practical evidence linked. Do not rename existing entries or introduce extra shared template files.

| Original category | Progressive use of exercise specifications |
|---|---|
| `C01-Programming and Computational Thinking Foundations/` | Modules 01–05: trace business rules, type/equality behavior, conditions and loops, function contracts, ordering and deduplication. Begin with hand calculations and move to independently implemented functions. |
| `C02-Practical Python and Data Processing/` | Modules 06, 07, 14, 15, 25: validate exceptions, CLI/file I/O, time/encoding, malformed bytes and notebooks. Specify fixtures, error semantics, permissions and cleanup. |
| `C03-Object-Oriented and Advanced Python Programming/` | Modules 10–13: model state invariants, typing/runtime boundaries, iterator exhaustion, context cleanup, equality/hash contracts. |
| `C04-Software Design, Architecture and Package Engineering/` | Modules 08, 16, 22, 23: reproducible imports/dependencies, API boundaries, behavior-preserving refactors, local package builds and independent review of changes. |
| `C05-Software Quality, Security and Production Engineering/` | Modules 09, 17, 18, 20: reproduce defects, verify safe input rejection, define repeated-run behavior, failure scenarios and meaningful regression/property checks. |
| `C06-Concurrency, Parallelism and Performance Engineering/` | Modules 19, 21: bounded local workloads, timeout/cancellation, cleanup, baseline comparison and measured performance. |
| `C07-Advanced Python Language and Runtime Engineering/` | Modules 24, 26, 27: version compatibility, safe dynamic features and CPython-specific behavior; distinguish runtime observations from language guarantees. |

### Stage-level project integration

These projects are under `C01-Programming and Computational Thinking Foundations/00-Stage-1-Overview/Projects/`. Select a small independently implementable feature within the existing brief; the exercise record supports, but does not replace, `acceptance-criteria.md` and project-specific requirements.

| Original project folder | Suggested exercise and verification focus |
|---|---|
| `01-personal-expense-ledger-cli/` | Implement a valid amount calculation; verify units, malformed input and exact expected totals. |
| `02-log-investigation-and-reliability-cli/` | Parse synthetic log records; specify malformed/empty inputs and redacted outputs. |
| `03-data-quality-and-transformation-pipeline/` | Validate one data-quality rule and transformation with a hand-computed fixture; verify repeated-run behavior. |
| `04-rule-based-risk-review-engine/` | Specify and implement one deterministic rule; test threshold, precedence and invalid inputs against independent expected decisions. |
| `05-inventory-management-system/` | Implement one inventory update; test quantity invariants and failure without unwanted state changes. |
| `06-reusable-python-validation-library/` | Implement one public validator; test error contract and package import/compatibility when taught. |
| `07-concurrent-api-data-collector/` | Implement bounded collection using local mocks; verify timeout, cancellation and cleanup after concurrency lessons. |
| `08-streaming-log-processing-toolkit/` | Implement a lazy parser; test exhaustion, malformed input and bounded consumption; measure only with defined workload. |
| `09-plugin-based-task-execution-engine/` | Implement a trusted local registry behavior; verify unknown names and rejection of unauthorized plugins. |
| `10-production-python-application/` | Complete a bounded feature with acceptance tests, failure recovery, reproducible environment and independent defense. |

The same specification habit transfers to data engineering (schema and transform contracts), backend engineering (API behavior), DevOps (repeatable operational actions), ML/MLOps (input and evaluation contracts), and AI engineering (bounded tool calls and output validation). Later disciplines teach their deeper frameworks and domain metrics. This Python file does not certify production readiness or replace those curricula.

## 8. Acceptance, mastery and common mistakes

For each exercise, verify the objectives, independent attempt, relevant normal and negative cases, reproducibility, readable implementation, safety, defects and regression results. Explain the contract without reading the solution, trace a new input and adapt the code to one new requirement while preserving unchanged behavior. A practical self-check is to answer: What are the input and output types? Why is the boundary correct? What happens on invalid input? How do I know the tests would detect a real error? Which assumptions would make my solution unsuitable? Can I modify and debug it without assistance?

Use the following proposed mastery diagnostic; stricter module requirements override it. Rate each dimension as 0 (not demonstrated), 1 (demonstrated with help or incomplete), or 2 (independent and verified): contract reasoning, decomposition, implementation, test design, debugging and explanation. Target 2 in each applicable dimension before claiming independent mastery. Record actual evidence for each rating; do not average away a correctness or safety failure. An applicable mandatory test that failed or has not run prevents the corresponding acceptance claim. If independent performance is incomplete, record the gap, study the prerequisite, practice a different example and repeat a fresh task. Completion of this template is not completion of the Python stage.

| Common mistake | Corrective action |
|---|---|
| Starting code before understanding inputs | Restate the problem and write examples with units/types. |
| Treating a sample as the whole contract | Include meaningful boundary and rejection cases. |
| Using the implementation as its own test oracle | Compute expectations independently before editing. |
| Confusing a printed result with a returned value | Specify the required observation and test it. |
| Catching every error and returning success | Use the specified failure behavior; verify rejection cases. |
| Adding complex abstractions before learning them | Choose the simplest taught technique that meets the requirements. |
| Changing tests to get green results | Preserve agreed cases, review test changes and rerun regressions. |
| Claiming an exercise is independent after copying AI output | Disclose assistance and do a fresh unaided variation. |
| Recording expected outputs as executed outputs | Store actual commands, results and revision; mark unrun checks honestly. |
| Using real credentials or private data in examples | Use synthetic fixtures, authorized workspaces and sanitized evidence. |

Maintain copied exercise specifications as versioned records. If a requirement or expected result changes, document the reason, affected tests and new revision. Keep prior evidence with its original version. Recheck relative links when moving an exercise into its actual module. Do not silently revise assessment conditions or reuse a known answer as an unseen task. Follow the stage's governing completion and verification files when available.
