# Python Reference Implementation and Test Template

**File F12 — Shared standards and templates | Schema v1.0 (review candidate)**

- Discipline: `02-Python Programming & DSA/`
- Stage: `02-Data Structures & Algorithms/`
- Module: `00-Shared_Standards_and_Templates/`
- Audience: beginner in DSA with foundational Python knowledge.
- Function: a reusable engineering standard and workbook, not a replacement for the Python or DSA testing curriculum.

## 1. Purpose, scope, prerequisites and learning outcomes

An algorithm is a method of solving a problem; its implementation is the executable realization of that method. A reference implementation is an explicitly specified, readable implementation used as a trusted point of comparison **after verification appropriate to its purpose**. Calling code a reference does not prove that it is correct. In this standard, the reference baseline is deliberately simple and independent of the optimized candidate. Both need checking against the same problem specification.

This file bridges a mathematical algorithm and software that someone else can run, inspect, test, and change safely. It defines how to document an interface, turn an invariant into Python code, build tests that detect meaningful errors, reproduce a failure, and preserve evidence for the exact version of the code. It is intended for use with each substantial DSA solution, including practice, projects and later applied algorithms. It does not require an elaborate test framework for every small exercise.

### 1.1 What to bring from Stage 1

These module IDs are from `01-Programming & Computational Thinking/`, not DSA module IDs.

| Upstream owner | Reuse here | Quick readiness check |
|---|---|---|
| 02 Python Core Language and Data Types | Lists, integers, sets, equality, mutability | Explain why `set()` and `{}` create different objects. |
| 03 Control Flow and Iteration | Loops, branches and early return | Trace a loop over three items. |
| 04 Functions, Scope and Functional Programming | Arguments, return values and local variables | Write a function that returns a Boolean without printing. |
| 06 Exceptions, Validation and Resource Management | Explicit errors at boundaries | Explain when invalid input should raise `TypeError`. |
| 09 Testing and Systematic Debugging | Unit tests and reproducible failures | Write a known-answer test that fails for incorrect code. |
| 11 Python Typing and Interface Contracts | Type annotations versus runtime guarantees | Explain why a type annotation does not reject a wrong argument automatically. |
| 20 Advanced Testing and Test Architecture | Properties, regression, coverage and test isolation | Describe a property and a specific test that could falsify it. |
| 24 Modern Python Language Features and Version Compatibility | Interpreter compatibility and version evidence | Report your interpreter and distinguish syntax compatibility from an executed test. |

Also reuse Stage 1 shared `code-review-checklist.md`, `test-plan-and-edge-case-template.md`, `completion-evidence-template.md`, and `security-and-data-handling-checklist.md`. If a readiness check fails, revisit its owner and attempt a small example. You do not need to implement advanced graphs, trees or LRU caches at entry.

### 1.2 How this file fits the DSA workflow

The roadmap learning sequence is different from the file-generation sequence. F12 is used in the foundational engineering pass after introductory proof and cost reasoning; full application is reinforced in DSA 03, the Python toolkit, and through the algorithm modules and capstones. At entry, a small pure function and meaningful tests are sufficient. Later, data structures need operation sequences, graph algorithms may need witness validation, and approximate algorithms need quality criteria as well as correctness checks on exact components.

| Shared document | Responsibility and interface with F12 |
|---|---|
| F01 `README.md` | Entry point and shared evidence rules. |
| F02 `algorithm-template-and-correctness-proof-template.md` | Contract, pseudocode, invariant, proof and termination. F12 implements these obligations. |
| F03 `applied-algorithm-benchmark-template.md` | Separate empirical timing and memory evidence. Use only if a performance decision is relevant. |
| F04 `brute-force-oracle-and-differential-testing-template.md` | Independent oracle, bounded exhaustive/random testing and counterexample reduction. |
| F05 `complexity-and-constraint-analysis-template.md` | Mathematical costs, cost model and resource constraints. |
| F06 `interview-mock-scorecard-template.md` | Live implementation and independent explanation evidence. |
| F07 `lesson-teaching-and-practice-standard.md` | Teaching progression from worked example to unseen practice. |
| F08 `online-assessment-review-template.md` | Authorized submission failures, reproduction and correction. |
| F09 `original-to-redesigned-migration-register.md` | Curriculum change traceability, not individual algorithm attempt history. |
| F10 `pattern-recognition-and-counterexample-template.md` | Candidate choice and rejected assumptions. |
| F11 `problem-record-and-source-attribution-template.md` | Stable problem ID, provenance, attempt classification and evidence index. |
| F12 `python-reference-implementation-and-test-template.md` | Executable implementation contract, test plan and observed results. |
| F13 `readiness-rubric-and-remediation-template.md` | Independent competency assessment and remediation. |
| F14 `role-specific-preparation-template.md` | Role-relevant implementation tasks, not employer guarantees. |
| F15 `spaced-repetition-and-error-log-template.md` | Retain errors and schedule fresh reattempts. |

Link these records rather than copying entire proofs, performance tables or source histories into every test report. Use the same stable problem ID, but identify each distinct implementation revision separately. A test result for revision A does not certify revision B even when the filenames are unchanged.

### 1.3 Observable objectives

| ID | By completing this file, you should be able to | Evidence |
|---|---|---|
| LO1 | Specify inputs, outputs, errors, assumptions and side effects | Written contract and interface |
| LO2 | Translate a baseline and invariant into readable Python | Code, trace and explanation |
| LO3 | Design independent normal, boundary, invalid and regression tests | Test table and executable suite |
| LO4 | Verify optimized code against an independently reasoned oracle | Bounded exhaustive and seeded comparisons |
| LO5 | Reproduce a defect, correct it, and retain a meaningful regression | Failing and passing results and exact failing input |
| LO6 | Record interpreter, dependencies, commands and precise artifact identity | Reproducible execution record |
| LO7 | Independently implement and defend a fresh changed-contract solution | Unseen task, proof, tests and remediation evidence |

## 2. Fundamentals: what a trustworthy implementation means

### 2.1 Contract before code

A function's signature defines how it is called, but the full contract describes its observable behavior. Consider `duplicate_seen(values: list[int]) -> bool`. The name and annotations suggest a list of integers and a Boolean result. They do not answer the following questions: Is an empty list permitted? Is the input sorted? Is the caller allowed to change it concurrently? Should the function sort in place? Does a Boolean count as an integer? Must the function return a duplicate's index? What happens on invalid input?

The contract resolves these questions before the implementation is chosen. An input assumption is a condition the caller must satisfy. A postcondition is a promise about the result or state after successful completion. A side effect changes externally observable state, such as mutating the argument or writing a file. An error contract defines rejected inputs and permitted exceptions. A resource constraint may define a maximum input size or memory allowance; it is separate from the logical meaning of the answer.

For our example, `[]` and `[5]` are valid and return `False`; `[2, 4, 2]` is valid and returns `True`. `[True, 1]` is outside the exact-integer contract even though Python considers `bool` a subtype of `int` and `True == 1`. A function returning `1` instead of `True` fails the exact-Boolean return contract even though these values compare equal in Python. A sorted output would not be a substitute for the required Boolean. Define these decisions based on the problem, not on incidental language behavior.

### 2.2 Algorithm, baseline, candidate and oracle

The algorithm is the abstract procedure. Pseudocode is a readable representation of that procedure without committing to language details. The baseline is a simple correct candidate, often expensive. The optimized candidate attempts to improve a resource cost or another engineering property. An oracle determines whether an observed result satisfies the contract. A simple baseline can serve as an oracle over small inputs once independently justified; sometimes a validator or exact known output is a better oracle.

For duplicate existence, a pair-enumerating baseline is direct: check all pairs with different indices. The optimized candidate remembers values already visited. These implement different mechanisms, reducing the likelihood of a shared implementation error. They can still share a wrong specification. Independently expected examples and proof therefore remain necessary.

| Artifact | Question answered | Does not establish by itself |
|---|---|---|
| Contract | What behavior is promised? | That code actually meets it |
| Proof | Why does the abstract method satisfy it for admissible inputs? | That every line of the Python translation matches the method |
| Source code | What actually executes? | Correctness merely because it compiles |
| Test result | What was observed on selected inputs and environment? | Universal correctness on unbounded inputs |
| Complexity analysis | How does modeled work/storage grow? | A measured runtime or process memory limit |
| Benchmark | What was measured for a particular workload? | Proof of correctness or universal resource guarantees |

### 2.3 Readable Python is a verification tool

Use a descriptive name, explicit return type, focused responsibility, meaningful docstring and local state. A reviewer should be able to connect each branch to the proof. In the set scan, `seen` names the set of values from the processed prefix. Membership must be checked before insertion. The early return certifies a previously seen value; the final return certifies completion of the scan without a match. A compressed expression might hide these obligations or conceal resource costs.

Prefer simple interfaces. Keep parsing, database queries, printing and timing outside the algorithm core unless the specification requires them. A pure computation is easier to test independently. Do not use module-level mutable sets or mutable default arguments to remember values across independent calls. If state is genuinely required, document its lifecycle and test operations in sequence. If the algorithm consumes an iterator, changes input order, or returns a view into an existing collection, document that explicitly; none of those behaviors is interchangeable with a read-only list function.

Type annotations are for communication and tooling, not automatic enforcement by the Python runtime. A static checker may reject a call with a tuple before execution; a caller can still pass it at runtime. For public input validation, write explicit conditions and exceptions. Do not rely on a bare `assert` for this purpose: optimized Python can omit assertion statements. Test frameworks provide dedicated check methods; for `unittest`, methods such as `assertIs`, `assertEqual` and `assertRaises` are ordinary method calls, and the suite in this file is tested in both normal and optimized execution. This does not imply that every assertion mechanism in every test runner is identical.

### 2.4 Trusted core and checked boundary

A trusted core operates under documented preconditions. A checked entry point validates inputs before invoking the core. Separating them allows the mathematical proof to focus on valid inputs while the interface defines how malformed inputs are handled. It also lets benchmark reports distinguish core work from boundary work.

```text
Caller (possibly untrusted input)
    -> checked_duplicate: validate container and every item
        -> duplicate_seen: assume valid input and scan
            -> exact Boolean result
    -> invalid input: TypeError before core invocation
```

The wrapper checks the whole valid list even if the core would return early on the first two items. That is intentional: `[0, 0, "bad"]` is rejected rather than accepted because an early duplicate exists. Under the stated bounded-size model, full validation adds linear work to valid inputs. Do not claim the best-case cost of the core for the checked interface. A production service may additionally need input-size limits, immutable snapshots or synchronization; the lab contract excludes concurrent mutation and does not implement an application-wide resource policy. Validating types does not make arbitrary-size processing safe.

For this curriculum example, exact types are required: `type(values) is list` and `type(x) is int`. In many real APIs, accepting subclasses or broader sequences is useful. Use `isinstance` or a protocol only if the contract actually permits them and the algorithm handles the resulting behavior. The exact-type decision here preserves the earlier proof contract; it is not a universal Python style rule.

### 2.5 Tests as experiments

A test has setup, action and observation. Arrange the input and expected result, act by calling the target function, then assert that relevant output and state satisfy the contract. Derive expected values independently, not from the implementation being tested. A test that calls a function but never checks its return can succeed for wrong behavior. A test that merely compares two implementations can miss an error common to both. A test which catches every exception and treats it as success cannot distinguish a correctly raised `TypeError` from an unrelated error.

Use a small deterministic case first. On `[2, 4, 2]`, the expected answer is `True` because positions 0 and 2 match. A test can also assert that the list is unchanged and the result is the actual Boolean singleton `True`. This verifies more of the contract than `assert result` alone. For integer lists, a shallow copy is enough to retain a snapshot of values. For nested mutable objects, that assumption may fail: choose a suitable snapshot or verify structural and identity properties explicitly. A before/after check verifies final observable content, not that no temporary mutation occurred during execution. Code review and concurrency assumptions matter if temporary mutation is forbidden.

## 3. Step-by-step implementation and verification standard

### 3.1 The recommended workflow

1. Open a problem record (F11) and capture source permission, constraints, stable ID and attempt classification. Restate the contract in your own words.
2. Write normal, boundary and invalid examples with independently derived expected results. Confirm what the program must not change. Treat ambiguity as a contract question, not an invitation to guess.
3. Design and justify a direct baseline (F02). Make its operations transparent. Check it against known answers before relying on it as an oracle.
4. Derive the optimized method (F10), its invariant and termination (F02), and its cost (F05). Identify what assumptions make the optimization valid and what cases might expose a wrong assumption.
5. Implement a small function that matches the pseudocode. Keep checked boundary logic distinct from internal assumptions, and state whether input mutation or randomness is permitted.
6. Run known-answer and boundary tests first. Check exception behavior only on entry points whose contract defines invalid-input handling. Test the return type, side effects and repeated calls when appropriate.
7. Compare baseline and candidate over a bounded finite domain and varied seeded data (F04). For multiple valid outputs, validate witnesses or canonicalize only the equivalences allowed by the contract.
8. Reproduce any failure with the exact input; preserve the failing revision, observation and regression. Change the smallest relevant behavior, review its proof obligations and rerun the unchanged suite plus the new regression.
9. If performance matters, measure the now-correct code under controlled workload conditions (F03). Keep execution scope and implementation revisions consistent.
10. Record the environment, code and test hashes, commands, outcomes, residual risks and review status. Complete independent transfer and error review through F13/F15 when those records are available.

This order is iterative. A failing test may reveal an ambiguous contract, an invalid proof assumption or an incorrect test oracle rather than a Python syntax error. Do not edit expected results simply to make the suite green. If a contract changes, record its revision, explain why the old test no longer applies, and update the proof and all affected tests together.

### 3.2 Test design categories

| Category | Purpose | Example for duplicate existence |
|---|---|---|
| Normal/known-answer | Check ordinary expected behavior | `[2,4,6] -> False`, `[2,4,2] -> True` |
| Boundary | Check minimum or meaningful extremes | Empty, singleton, late duplicate, large integer |
| Invalid | Verify explicit public error contract | Tuple, `bool` item, nested list, invalid tail |
| Adversarial | Exercise plausible difficult distributions | All distinct, all equal, separated repeat, equal hash but unequal values |
| Oracle comparison | Compare independently derived behavior | Pair enumeration against set scan |
| Finite exhaustive | Cover every element of a declared small domain | Lengths 0–6 over {-1,0,1} |
| Seeded randomized | Broaden explored input families | Multiple value ranges and variable lengths |
| Metamorphic | Check relations under valid transformations | Reversing order preserves duplicate existence |
| Regression | Preserve a failure-triggering case | `[9,0,4,0,8] -> True` after zero defect |
| State/isolation | Check no leaked state between calls | Duplicate call followed by singleton call |
| Compatibility | Execute the same intended contract on target runtimes | Normal and optimized CPython; other versions pending |

A test category is not a count of unique inputs. Cases may overlap deliberately. The test suite in this file has eight test methods, many input cases and multiple implementation calls per case. Never add categories and claim that the sum represents unique cases. Tests should remain bounded in time and memory. An exhaustive reference that is cheap at length six may be unreasonable at length one hundred thousand.

### 3.3 Environment and reproducibility

Record the Python implementation (for example CPython), exact version, operating system/architecture when relevant, invocation directory, source and test revisions, dependency versions, test commands, and any options that affect behavior. The lab uses syntax available in Python 3.10+, with no third-party runtime or test packages. Only CPython 3.13.5 has been exercised here; syntax intent is not a support guarantee. Before promising support for other interpreter versions, run the suite there and record outcomes. A virtual environment separates third-party packages, but does not by itself pin their versions, guarantee compatibility, or make code trustworthy.

Use a local practice directory, not a production repository or an active employer assessment. Example layout (optional, not a change to the roadmap):

```text
practice/DSA-DEMO-001/
  problem-record.md
  implementation-record.md
  duplicate_detection.py
  test_duplicate_detection.py
  evidence/
    test-run.txt
    negative-control.txt
  proof-and-cost.md
```

The Markdown file below includes the full lab source. Copy each labeled block into its exact filename in the same directory. From that directory, use `python --version` and `python -m unittest -v`. On Windows, if `python` is not the desired interpreter, use the installed Python launcher and explicitly select the interpreter, then record that command. Avoid editing an environment blindly to force a pass. If an optional dependency is needed later, record its tested version, obtain it from an approved source, and use an isolated environment. Never put credentials, proprietary inputs or unauthorized assessment materials into examples or logs.

### 3.4 Test failure, review and evidence lifecycle

A failure is an observation, not a diagnosis. Distinguish incorrect results (assertion failure), unexpected exceptions, test discovery failures, missing imports and environment mismatches. First verify that the test runner loaded the intended module and collected the expected tests. Then identify a minimal valid failing case, expected versus actual behavior, and a plausible cause. Check the cause with code tracing or a deliberate bounded experiment. Fix the defect, retain a regression and rerun the full suite. Record a corrected result separately from the initial failure.

For executed evidence, use an exact source commit or digest for each relevant artifact, including tests. A SHA-256 digest fingerprints bytes; it does not certify meaning, correctness, authorship or approval. If a file changes (even line endings), its byte digest may change. Record how it was generated and match it to the source actually executed. For example, `sha256sum duplicate_detection.py test_duplicate_detection.py` on Linux or `Get-FileHash -Algorithm SHA256 duplicate_detection.py,test_duplicate_detection.py` in PowerShell. Do not label an unexecuted example as passing. Separate `draft`, `checked`, `blocked` and `approved`; approval requires actual authority and evidence, not just a green runner. Unknown evidence should be Pending with owner and next check. N/A requires a reason.

## 4. Reusable blank Python reference implementation and test template

Copy the following record into your practice workspace. Do not fill the curriculum master with your individual attempt. R means required; O means optional. An applicable field without evidence is Pending, not a pass. For a brief exercise, concise values and links are enough. Expand the record for performance-sensitive or reusable components.

```markdown
# Python implementation and test record

## A. Identity and contract
- R Problem ID:
- R Record/schema version:
- R Author/date/attempt classification:
- R Contract revision and F11 record:
- R Function signature(s) and docstring location:
- R Valid input types, size constraints and preconditions:
- R Output type, meaning, tie/order rules:
- R Invalid input policy and specified exceptions:
- R Mutation, side effects, state, concurrency and determinism policy:
- R Assumptions and exclusions:

## B. Implementation design
- R Baseline algorithm and proof link (F02):
- R Candidate algorithm and selection link (F10):
- R Invariant, termination and implementation correspondence:
- R Validation boundary versus trusted core:
- R Implementation path(s), revision/commit or SHA-256:
- R Test source path(s), revision/commit or SHA-256:
- R Cost model, cases, auxiliary/output memory and F05 link:
- O Rejected alternatives, diagrams, code review link:

## C. Execution environment
- R Target interpreter(s) / compatibility requirements:
- R Actual tested implementation, version, OS/architecture:
- R Dependency names and exact versions (or standard library only):
- R Working directory, test commands, options:
- R Setup / input generation / seeds where applicable:
- O Lockfile, CI job, configuration, static checker:

## D. Test design
| ID | Category | Input/fixture or generator | Expected output/error/state | Independent rationale | Test method |
|---|---|---|---|---|---|
| T01 | | | | | |

- R Known-answer and boundary cases:
- R Invalid cases or N/A with reason:
- R Output type, mutation and state checks:
- R Oracle/validator and independence rationale (F04):
- R Exhaustive domain and/or seeded generation, bounds, counts or N/A:
- R Comparison rule, tie handling, tolerances or N/A:
- R Regression cases or N/A with reason:
- O Metamorphic, stateful, coverage and mutation checks:

## E. Executed results and failures
| Run ID | Exact code/test revision | Command | Observed outcome | Evidence path | Scope/limitations |
|---|---|---|---|---|---|
| RUN-01 | | | Pending | | |

- R Collected test methods/cases, failures, errors, skips and exit status:
- R Failing input, expected vs actual, reproduction and cause (or N/A):
- R Correction, regression and complete rerun evidence (or N/A):
- R Remaining risks and untested configurations:
- O Static-analysis / coverage / benchmark evidence (F03):

## F. Review and progression
- R Status (draft / checked / blocked / approved) and evidence:
- R Proof/cost/test consistency check:
- R Source provenance and assistance disclosure (F11):
- R Independent implementation / explanation evidence or Pending:
- R Remediation, next action, owner and review point:
- O Reviewer, actual approval record, additional observations:
```

### 4.1 Why each section is required

| Section | Main question | Failure it prevents |
|---|---|---|
| A | Exactly what must this function do? | Silent changes to required output or input domain |
| B | Which method, proof and actual code are being evaluated? | A correct proof attached to unrelated code |
| C | Can another person run the same procedure? | Unrepeatable results and unsupported compatibility claims |
| D | Which obligations does each test exercise? | Tests with no meaningful assertions or independent expectations |
| E | What actually happened, on which revision? | Replacing failures with fabricated pass results |
| F | What can be concluded and what remains to do? | Treating an instructional run as independent mastery or formal approval |

A compact entry for an introductory exercise can consist of the problem ID, contract, function location, proof/cost link, test command, expected and observed output, exact revision, environment and review status. Do not omit actual error evidence or invent a result simply to keep it short.

## 5. Completed template — DSA-DEMO-001

The following is a completed **instructional** implementation record. It describes a new local execution of the lab in Section 6, not a learner submission or a production workload.

### A. Identity and contract

- Problem ID: `DSA-DEMO-001`; title: Duplicate existence; source: original instructional example shared by this module.
- Schema: F12 v1.0; author: curriculum demonstration; date: 15 December 2026; classification: `worked-demonstration` (F11). Learner performance is not assessed.
- Valid inputs: ordinary finite Python lists of exact `int` objects (no `bool` or custom subclasses); no concurrent mutation during a call. Empty and singleton lists are valid. Negative, zero and arbitrary-order values are valid. No fixed numerical range or maximum length is part of the mathematical contract; practical local tests are bounded.
- Result: actual `bool`, true if and only if there exist distinct indices i < j with equal values. No indices or counts are returned; no tie rule is needed. No mutation, I/O, shared state or randomness inside the algorithm.
- `duplicate_brute(values: list[int]) -> bool` and `duplicate_seen(values: list[int]) -> bool` assume valid inputs. `checked_duplicate(values: list[int]) -> bool` checks all inputs and raises `TypeError` for invalid container or element type. No other behavior is promised for invalid input to the trusted cores.
- The exact-list boundary follows File 02's clarified contract; it also excludes integer subclasses. No coercion of string, float, Boolean or user-defined objects is performed. Resource exhaustion and concurrent callers are outside the lab's guarantees.

### B. Implementation design

The baseline enumerates all pairs i < j. If it returns true, an equal pair was found; otherwise every pair was considered. The optimized method holds a set containing exactly the values processed so far, assuming no early return. Each new value is compared with this set before insertion. If found, there is an equal earlier value and true is justified. Otherwise the invariant is preserved. At ordinary termination, all input values were distinct and false is justified. The finite loops terminate. This is the same method as F02, with additional executable contract checks in this file.

| Evidence role | Companion record |
|---|---|
| Contract, proof and termination | F02 `algorithm-template-and-correctness-proof-template.md` |
| Oracle and regression rationale | F04 `brute-force-oracle-and-differential-testing-template.md` |
| Cost model and constraints | F05 `complexity-and-constraint-analysis-template.md` |
| Pattern selection | F10 `pattern-recognition-and-counterexample-template.md` |
| Source and attempt classification | F11 `problem-record-and-source-attribution-template.md` |
| Historical core benchmark, not a new measurement | F03 `applied-algorithm-benchmark-template.md` |

Let n denote list length and assume bounded-cost integer hashing, comparison, indexing and reference operations for the introductory model. On distinct input the baseline makes n(n−1)/2 equality comparisons, so worst-case time is Θ(n²) and auxiliary storage is Θ(1) model units. The candidate makes n membership calls and n insertions; under expected constant-cost hash operations and amortized growth, its expected all-distinct time is Θ(n), with O(n) auxiliary entries. Collisions can produce quadratic work under the bounded-cost model. Arbitrary-precision integers introduce bit-length-dependent costs. Both cores can return in constant modeled work for a duplicate in the first two positions. The checked wrapper scans the entire valid list before calling the core, so valid-input best-case work is Θ(n) as n grows. It adds constant-sized validation state in the introductory model, not a second copy of the list. The Boolean output is constant sized. See F05 for fuller case and cost-model reasoning. Neither the cost model nor the tests prove a particular time or memory limit.

Implementation artifact: `duplicate_detection.py` (Section 6.2). Test artifact: `test_duplicate_detection.py` (Section 6.3). Exact SHA-256 fingerprints and execution record appear in Section 6.5. These artifacts are a new revision pair, not assumed byte-identical to previous worked examples.

### C. Environment

- Interpreter used: CPython 3.13.5, Linux-6.18.64-x86_64-with-glibc2.41, x86_64.
- Dependency policy: standard library only; no installation necessary. Examples target Python 3.10+ syntax; only the interpreter listed above has been tested. Other supported runtime decisions belong to the consuming project.
- Commands run in the directory containing both source files: `python -m unittest -v` and `python -O -m unittest -v`.
- Finite exhaustive domain: all lists of length 0 through 6 drawn from {-1, 0, 1}. Seeded test: `Random(42)`, 500 cases, lengths 0 through 40, values drawn from three ranges.
- No static checker, coverage measurement, CI compatibility matrix, benchmark or deployment test is claimed in this execution.

### D. Test design record

| Test method | Category / domain | Expected behavior and rationale |
|---|---|---|
| `test_known_answers` | 8 hand-derived cases; all three functions | Correct exact Boolean; original list unchanged. |
| `test_invalid_boundary` | 8 invalid inputs; checked function only | `TypeError`, including invalid tail after an early duplicate. |
| `test_exhaustive_small_domain` | 1,093 finite lists | Baseline equals both candidates; no observable final mutation. |
| `test_seeded_random` | 500 cases | Independent pair enumeration agrees; record seed, trial and actual input on failure. |
| `test_reversal_property` | 5 lists | Reversal preserves existence; this property alone cannot detect constant-return bugs. |
| `test_regression` | 4 cases | Includes previously studied zero-repeat, late-repeat and singleton cases. |
| `test_hash_collision_and_large_integers` | 4 cases | Equal hashes are not equal values; large exact integers remain valid. |
| `test_repeated_calls_are_isolated` | 4 calls per function | Separate calls cannot inherit previous values. |

The pair count at n=4 is 6; the exhaustive domain contains 1+3+9+27+81+243+729 = 1,093 lists, including the empty list. These categories overlap and the numbers do not represent unique test inputs across the suite. The independently derived baseline is also tested against known answers. It is not sufficient to have the optimized algorithm generate its own expected outputs.

### E. Results and failure history

The normal and optimized runs each passed all eight methods with no failures, errors or skips. An isolated negative-control revision that ignores repeated zeros was tested against the unchanged suite: it produced nine failure reports and a nonzero exit status. The clean implementation was rerun and passed all eight methods again. The negative control is intentional, not a defect remaining in the final implementation. See Section 6.5 for exact reproduction steps and observed summaries.

### F. Review and progression

Record status: `checked` for the local worked example. No independent learner solution, production deployment, formal reviewer approval or multi-version compatibility has been established. Next learner action: run and explain the lab, independently solve the changed first-repeated-index contract in Section 9, retain test and proof records, and reassess with F13. Record any gap with F15 when available. This example is not a certificate of algorithm mastery.

## 6. Practical Python laboratory

### 6.1 Before typing: predict and trace

| Input | Expected | Reason |
|---|---|---|
| `[]` | `False` | No pair exists. |
| `[0]` | `False` | A position cannot pair with itself. |
| `[2,4,2]` | `True` | Positions 0 and 2 match. |
| `[2,4,6]` | `False` | Every value is distinct. |
| `[-1,0,-1]` | `True` | Positions 0 and 2 match. |
| `[0,0]` | `True` | Zero is a legitimate repeated integer. |
| `[3,3,3]` | `True` | At least one pair exists. |
| `[1,2,3,1]` | `True` | A match at the end still counts. |

Trace `[2,4,2]` by hand:

| Step | Value | `seen` before | Action |
|---|---|---|---|
| 0 | 2 | empty | Insert 2. |
| 1 | 4 | {2} | Insert 4. |
| 2 | 2 | {2,4} | Already present; return `True`. |

The invariant connects the proof to the implementation. In the baseline the outer index chooses one position and the inner index starts after it, never comparing an element with itself. In the candidate the empty set must be created inside each call. `set.add` occurs only after the membership check. If you return false inside the loop upon seeing a new value, the remaining suffix will never be inspected.

### 6.2 Implementation — save as `duplicate_detection.py`

```python
def duplicate_brute(values: list[int]) -> bool:
    """Return whether two different positions contain equal integers.

    Requires an ordinary list of exact integers, with no concurrent mutation.
    Does not modify the input.
    """
    for i in range(len(values)):
        for j in range(i + 1, len(values)):
            if values[i] == values[j]:
                return True
    return False


def duplicate_seen(values: list[int]) -> bool:
    """Detect a duplicate in a valid list, without modifying it."""
    seen: set[int] = set()
    for x in values:
        if x in seen:
            return True
        seen.add(x)
    return False


def checked_duplicate(values: list[int]) -> bool:
    """Return duplicate existence; raise TypeError for invalid input.

    Only an exact list containing exact int objects is accepted.
    The caller must prevent concurrent mutation during the call.
    """
    if type(values) is not list or any(type(x) is not int for x in values):
        raise TypeError("expected an ordinary list of exact integers")
    return duplicate_seen(values)
```

The `range` stop is exclusive, so the inner loop enumerates the later indices through n−1. No list slice is created. The candidate uses a local set whose elements are immutable integers. The checked function first rejects any non-exact list (short-circuit evaluation avoids iterating over a wrong container); `any` scans until an invalid element is found or the list is exhausted. Only then does it call the trusted core. In both cores the final `False` is outside the loops. The wrapper's annotations remain useful even though deliberate negative tests pass values outside the annotated domain. A static checker may flag such calls; they are deliberate runtime contract tests, not evidence that a static checker passed.

### 6.3 Test suite — save as `test_duplicate_detection.py`

```python
from itertools import product
from random import Random
import sys
import unittest

from duplicate_detection import checked_duplicate, duplicate_brute, duplicate_seen


class CustomList(list):
    pass


class CustomInt(int):
    pass


class DuplicateTests(unittest.TestCase):
    def check_case(self, fn, values, expected):
        # Each implementation receives its own shallow copy. Integers are immutable.
        sample = values.copy()
        before = sample.copy()
        actual = fn(sample)
        self.assertIs(actual, expected, (fn.__name__, values))
        self.assertEqual(sample, before, (fn.__name__, values))

    def test_known_answers(self):
        cases = [([], False), ([0], False), ([2, 4, 2], True),
                 ([2, 4, 6], False), ([-1, 0, -1], True),
                 ([0, 0], True), ([3, 3, 3], True), ([1, 2, 3, 1], True)]
        for values, expected in cases:
            for fn in (duplicate_brute, duplicate_seen, checked_duplicate):
                with self.subTest(values=values, fn=fn.__name__):
                    self.check_case(fn, values, expected)

    def test_invalid_boundary(self):
        cases = [None, (1, 2), [True, 1], [1, "1"], [[1]],
                 CustomList([1, 2]), [CustomInt(1)], [0, 0, "bad"]]
        for bad in cases:
            with self.subTest(value=repr(bad)):
                with self.assertRaises(TypeError):
                    checked_duplicate(bad)

    def compare_valid(self, values):
        oracle_input = values.copy()
        expected = duplicate_brute(oracle_input)
        self.assertIs(type(expected), bool)
        self.assertEqual(oracle_input, values)
        for fn in (duplicate_seen, checked_duplicate):
            self.check_case(fn, values, expected)

    def test_exhaustive_small_domain(self):
        for n in range(7):
            for items in product((-1, 0, 1), repeat=n):
                self.compare_valid(list(items))

    def test_seeded_random(self):
        rng = Random(42)
        for i in range(500):
            n = rng.randrange(41)
            radius = rng.choice([2, 50, 1000])
            values = [rng.randint(-radius, radius) for _ in range(n)]
            with self.subTest(seed=42, trial=i, values=values):
                self.compare_valid(values)

    def test_reversal_property(self):
        for values in ([], [1], [2, 4, 2], [5, -1, 0, 5], [5, -1, 0]):
            with self.subTest(values=values):
                expected = duplicate_seen(values.copy())
                self.check_case(duplicate_seen, list(reversed(values)), expected)

    def test_regression(self):
        for values, expected in [([9, 0, 4, 0, 8], True), ([0, 0], True),
                                 ([1, 2, 2], True), ([9], False)]:
            with self.subTest(values=values):
                self.check_case(duplicate_seen, values, expected)
                self.check_case(checked_duplicate, values, expected)

    def test_hash_collision_and_large_integers(self):
        p = sys.hash_info.modulus
        self.assertEqual(hash(0), hash(p))
        for values, expected in [([0, p, 2 * p], False), ([0, p, 0], True),
                                 ([10**100, -(10**100)], False),
                                 ([10**100, 10**100], True)]:
            with self.subTest(values=values):
                for fn in (duplicate_brute, duplicate_seen, checked_duplicate):
                    self.check_case(fn, values, expected)

    def test_repeated_calls_are_isolated(self):
        for fn in (duplicate_brute, duplicate_seen, checked_duplicate):
            with self.subTest(fn=fn.__name__):
                self.check_case(fn, [4, 4], True)
                self.check_case(fn, [4], False)
                self.check_case(fn, [4, 5], False)
                self.check_case(fn, [4, 4], True)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

### 6.4 How the tests work internally

`unittest` discovers methods beginning with `test_` in a `TestCase` subclass when the module is discovered. The helper methods are not independent test methods. `check_case` creates fresh input for each call, captures a before snapshot, checks the Boolean object with `assertIs`, and checks final list contents. A method that returns integer 1 rather than `True` is caught by identity comparison. `subTest` adds context and allows later subcases to be attempted after some failures. `assertRaises(TypeError)` requires the specified exception type or a subtype, not an arbitrary failure. The demonstration checks the type contract, not an exact exception-message contract.

`compare_valid` executes the pair-enumerating oracle on its own copy, then checks the optimized core and checked boundary on independent copies. This prevents a mutating implementation from silently feeding modified input into the oracle or other candidates. `product` generates every tuple in the explicitly bounded Cartesian domain; conversion makes each a valid list. `Random(42)` owns local generator state, so unrelated calls to the module-level generator do not change its sequence. Capture actual failing inputs as well as seeds: a generator's version, code and draw sequence can matter for replay.

The regression cases include the separated zero-repeat from F04 and cases that reveal a premature false return. The property test checks that reversal leaves duplicate existence unchanged, not that every return matches the oracle. The hash-collision test uses Python's numeric hash modulus, available through `sys.hash_info.modulus`. Zero and that modulus have equal hashes for integer hashing; their numeric values differ. A correct set distinguishes unequal values despite equal hashes. This test checks correctness under selected collisions, not worst-case timing. A large integer is supported by the contract, but hashing and comparisons may cost more with increasing bit length.

The repeated-call test deliberately alternates true and false answers to detect leaked state. This matters because a module-level set or a mutable default could remember earlier values. For this function, no data needs to survive a call. For a later queue or cache, state must survive operations within a single instance and remain isolated across different instances; the tests will change accordingly.

### 6.5 Execute and interpret actual results

Run from the directory where both files are saved:

```text
python --version
python -m unittest -v
python -O -m unittest -v
```

Actual observed run (normal CPython 3.13.5):

```text
test_exhaustive_small_domain (test_duplicate_detection.DuplicateTests.test_exhaustive_small_domain) ... ok
test_hash_collision_and_large_integers (test_duplicate_detection.DuplicateTests.test_hash_collision_and_large_integers) ... ok
test_invalid_boundary (test_duplicate_detection.DuplicateTests.test_invalid_boundary) ... ok
test_known_answers (test_duplicate_detection.DuplicateTests.test_known_answers) ... ok
test_regression (test_duplicate_detection.DuplicateTests.test_regression) ... ok
test_repeated_calls_are_isolated (test_duplicate_detection.DuplicateTests.test_repeated_calls_are_isolated) ... ok
test_reversal_property (test_duplicate_detection.DuplicateTests.test_reversal_property) ... ok
test_seeded_random (test_duplicate_detection.DuplicateTests.test_seeded_random) ... ok

----------------------------------------------------------------------
Ran 8 tests in 0.016s

OK
```

Optimized run summary (actual):

```text
Ran 8 tests in 0.015s

OK
```

Both commands exited with status 0. The elapsed values describe the test runner on a particular local host, not an algorithm benchmark. Do not compare those two small measurements to infer that optimization improves performance. In a successful run, no failures or skips are reported. Check that the expected eight methods actually ran; a test runner invocation collecting zero tests is not equivalent to verification.

Fingerprints of the two UTF-8 lab files with LF line endings as executed:

| File | SHA-256 |
|---|---|
| `duplicate_detection.py` | `271e456e3e01d7a0b1a685caa254afdb1fca269c1073b9f60e2155da7b3159b1` |
| `test_duplicate_detection.py` | `519f6af11ef7c89f4541c3b388bbb404ead7a9234e3c76e5dcea4b635d2791c5` |

### 6.6 Negative control and regression

A negative control checks whether the test suite actually notices a known defect. Use a separate disposable directory, copy both lab files, and change only `if x in seen:` in the copied `duplicate_seen` function to `if x != 0 and x in seen:`. Leave the test suite and all other code unchanged. Run `python -m unittest -v` inside that copy. This intentionally broken candidate misses duplicates of zero, including `[0,0]`; the pair oracle still returns true.

Observed negative-control summary (actual separate run):

```text
Ran 8 tests in 0.020s

FAILED (failures=9)
```

Exit status 1; nine failure reports, not nine different test methods. The known-answer, exhaustive, randomized and regression checks can overlap. There were no unexpected errors reported. The regression test was present before this experiment; its purpose is to ensure the known bug stays detected. Do not delete or relax it to make the mutant pass. The original implementation was not modified; running its unchanged suite again yielded:

```text
Ran 8 tests in 0.017s

OK
```

The experiment establishes detection of this particular planted defect, not a comprehensive mutation score. Do not label intentionally corrupted source as the reference implementation. In an actual defect investigation, retain the failing code revision separately, repair the original and rerun the suite including any newly added regression. The finite domain, seeded cases and selected properties cannot prove correctness for every possible input. The proof and code review remain separate obligations.

## 7. Advanced application: adapting the standard to real problems

The examples here are previews. Study full implementations and test architecture in their curriculum owners, particularly DSA 03, 12, 17, 18, 25 and 29–32. Do not require mastery of those algorithms before completing the initial F12 orientation.

### 7.1 Multiple correct results and numerical behavior

Not all functions return a unique Boolean. A path-finding algorithm may return any shortest path when there is a tie. For a graph contract requiring a valid shortest path, a test must check that the path begins and ends at the correct vertices, each edge exists in the stated graph direction, and the path weight equals the independently established optimum. Comparing one arbitrary sequence of vertices against another can reject a perfectly valid answer. If the specification additionally requires a deterministic tie-break rule, then that rule must be checked too.

Similarly, top-k selection may permit arbitrary ordering among equal scores. Establish whether order, multiplicity and ties are part of the contract before normalizing outputs. Using a set to compare lists discards multiplicity; sorting both lists can conceal an ordering violation. Never weaken the comparison rule just to make two different implementations agree.

Numerical results may require a defined comparison policy, especially in floating-point algorithms. State absolute and relative tolerance when appropriate, units and acceptable treatment of NaN and infinity. Avoid replacing every exact comparison with a tolerance: exact integer counts should remain exact unless the problem explicitly changes to approximate counts. In an approximate retrieval project, define recall@k against a verified exact reference and measure latency and memory under matching workload and quality constraints. Approximation is a contract, not permission to ignore incorrect answers.

### 7.2 Testing data structures across operation sequences

A stateful data structure does not behave like an isolated pure function. Its output depends on previous operations. Test each transition, representation invariant and error rule. For a future FIFO queue, use a simple list as a small reference model. Append to its end for enqueue and remove index zero for dequeue. The reference is intentionally simple, not a performance recommendation. After each action, compare the logical contents and the observable result of the candidate with the reference. If dequeue on empty raises an exception, specify which exception before running tests.

| Operation | Expected returned value | Expected reference contents |
|---|---|---|
| Construct empty queue | New instance | `[]` |
| Enqueue 10 | Per contract | `[10]` |
| Enqueue 20 | Per contract | `[10,20]` |
| Dequeue | `10` | `[20]` |
| Enqueue 30 | Per contract | `[20,30]` |
| Dequeue | `20` | `[30]` |
| Dequeue | `30` | `[]` |
| Dequeue empty | Specified exception | `[]` |

This is a design example, not an executed queue implementation. After DSA 12, implement it independently and extend with bounded generated operation sequences, separate instances, empty transitions, error state and any capacity rule. For a future LRU cache (DSA 17), verify updates to existing keys, eviction order after access, capacity, missing-key behavior and instance isolation. A simple reference model with explicit recency order can expose incorrect linked-list or hash-map bookkeeping. Check externally observable behavior first; inspect internal representation invariants as a separate implementation obligation, not as a substitute for correct outputs.

### 7.3 Optional tools and their responsibilities

| Tool or technique | Appropriate use | Limitation |
|---|---|---|
| `unittest` | Standard-library executable tests, exact outputs, exceptions and case context | You must design meaningful expectations and input domains. |
| pytest parametrization | Reuse one test across many explicit input/output pairs | Mutable parameter objects may be shared; create fresh fixtures or copies when needed. |
| Hypothesis strategies | Generate varied inputs to check properties; reduce failing examples | A property and input strategy must match the contract. Generation and shrinking are not proof. |
| Hypothesis stateful testing | Generate sequences of valid actions against a stateful implementation | Requires defined action preconditions, model state and invariants. |
| Static type checker | Detect a class of interface and type inconsistencies without executing code | Does not validate arbitrary external input or establish algorithmic correctness. |
| Line and branch coverage | Show which executable statements and branch paths were exercised | High coverage does not establish that assertions are meaningful. |
| Mutation testing | Evaluate detection of selected artificial defects | Surviving mutants may be equivalent or outside scope; a score is not universal proof. |
| Compatibility CI matrix | Rerun tests in deliberately selected runtime/OS combinations | Passing one job does not imply passing every possible deployment. |

These optional techniques are not prerequisites or additional installations for the introductory lab. pytest can express the same eight hand-derived cases through a parametrized function with an independently expected Boolean, fresh input, exact-return and non-mutation checks. In Hypothesis, a bounded list-of-integers strategy could drive the independent pair oracle, and a separate property could check permutation invariance. Preserve real failing examples even if the tool can automatically replay them. Pin and record actual package versions and settings when you run these tools. No pytest, Hypothesis, static-check, CI or coverage result is claimed for this file.

### 7.4 Code review and AI-assisted implementation

Review code against the problem, not against the fluency of its explanation. Before accepting any suggested change, obtain a readable diff, verify the changed algorithm against the proof, inspect validation and mutation behavior, and review dependency changes. Preserve test files and expected outputs from the independent baseline. In a practice task, write your own approach first. If you receive a substantive hint or generated code, classify the attempt as assisted under F11, regardless of whether you type the code yourself.

When reviewing AI-generated code, look specifically for deleted or skipped tests, changed expected values, suppressed exceptions, fabricated pass reports, excessive mocking and weakened comparisons. If a test mocks the function that is supposed to be verified, it may never exercise the real implementation. A mock of a network dependency may be appropriate in another module, but it should not replace the algorithm core in its own test. Compare test counts and collection, inspect diffs, run the unchanged original tests, add independently specified holdout cases if authorized, and reproduce the implementation or fix without AI. Never upload restricted problem statements, hidden tests, credentials or proprietary code without permission. During an actual assessment, follow its rules rather than this practice protocol.

### 7.5 Engineering contexts and trade-offs

| Context | Implementation standard in use | Important trade-off or additional check |
|---|---|---|
| Backend service | Separate request validation from a deterministic algorithm core | Boundary checks improve error clarity but consume time. Avoid unchecked untrusted callers. |
| Data engineering | Deduplicate records with an explicit business key; compare small batches with a simple reference | A repeated identifier may represent an update rather than a duplicate; define equality and retention rules. |
| ML feature processing | Verify index, count or top-k computations using independent small examples | Large tensor or array workloads require additional numerical, shape and memory tests. |
| AI retrieval | Verify exact top-k reference and quality metrics for approximations | Faster results are not equivalent if recall or tie policies differ. |
| AI infrastructure | Validate priority and scheduling state transitions under explicit resource limits | A logically correct schedule may still miss service constraints; benchmark workload and concurrency separately. |

A readable implementation has a review and maintenance advantage, but it is not necessarily the fastest representation. If profiling shows a justified bottleneck, optimize after correctness is established, preserve the reference, compare output contracts, and capture new test and benchmark evidence. Avoid duplicated validation in trusted tight loops only when the boundary policy and state assumptions make it safe. Never treat this toy function as a complete production deduplication service: persistence, concurrent updates, memory quotas, retention and business semantics are separate requirements.

## 8. Common mistakes and systematic troubleshooting

| Observed issue | Likely explanation to investigate | Correction and check |
|---|---|---|
| Empty input raises `IndexError` | Code assumes an initial element exists | Trace empty execution; add the empty regression. |
| Singleton returns true | Compared index with itself or inserted before membership check | Verify pair bounds and invariant; test `[7] -> False`. |
| Separated duplicate missed | Only adjacent values checked without sortedness guarantee | Revisit F10 and test `[2,4,2]`. |
| Only first two items examined | Premature false return | Move normal false return to verified loop exit; test late duplicates. |
| `seen = {}` followed by `.add()` fails | Empty dictionary confused with empty set | Use `set()`; run distinct and repeat cases. |
| Invalid tail accepted | Validation placed after early exit or only checked prefix | Validate full list before core; test `[0,0,"bad"]`. |
| Boolean input accepted | `isinstance(True, int)` is true | Enforce exact-type policy if specified; test both bool and custom subclasses. |
| Test passes with integer `1` instead of Boolean `True` | Equality checks allow equal numeric values | Use exact-Boolean identity check for this contract. |
| Input changes but expected result passes | Tests only check return | Capture before/after state and compare; review temporary mutation policy. |
| Same input gives different result in later calls | Shared state or unintended mutation | Recreate inputs; test alternating calls; inspect globals and defaults. |
| Test reports success instantly with no tests | Discovery or working directory error | Check loaded module paths and expected test count. |
| Failure only under optimized execution | Relied on assertion statements for validation or side effects | Use explicit exceptions and independent test-runner checks. |
| Oracle and candidate agree but known answer fails | Shared contract mistake or incorrect oracle | Re-derive expected result manually; verify both methods. |
| Test fails only after a library/runtime upgrade | Changed dependency behavior or unsupported assumption | Capture version matrix and minimal reproduction; do not silently weaken the test. |
| Benchmark and code differ | Old evidence attached to new revision | Recompute source hash and rerun appropriate measurement. |

### 8.1 A practical diagnosis sequence

Suppose `[2,4,2]` returns false. Confirm the input is valid and the expected answer has an explicit witness (positions 0 and 2). Run only the relevant test method if using the lab: `python -m unittest -v test_duplicate_detection.DuplicateTests.test_known_answers`. Trace the set before each iteration. At the first value the set must be empty; at the second it must contain 2; at the third it must contain 2 and 4. A false return after the first iteration would expose a control-flow error. If the third iteration happens but membership is false, inspect state creation and insertion. Confirm the cause before modifying code. Retain the known-answer case; rerun the entire suite after repair.

If the code passes local cases but fails an authorized online assessment, review the actual evaluator contract and public feedback with F08. Do not infer hidden input values or try to extract confidential tests. Recreate an original analogue locally. Distinguish logic failure, parser error, time and memory constraints. Never deliberately exhaust shared resources to demonstrate a limitation.

## 9. Guided and independent practice

### 9.1 Guided tasks (with checkpoints)

**G1 — Reproduce the reference lab.** Create a fresh local directory, save both Python blocks, run the normal and optimized suites, and record actual outcomes in the blank template. Compare fingerprints if your saved bytes use the same encoding and line endings. If they differ, inspect the source rather than claim a hash match. Explain what each of the three functions assumes. Checkpoint: eight test methods run, and you can explain why the wrapper checks the tail before returning.

**G2 — Trace and connect proof to code.** Trace both algorithms on `[2,4,2]` and `[2,4,6]`. For the first list, identify the witness pair and the membership condition that permits early return. For the second, identify the normal exit that justifies false. Checkpoint: your trace agrees with the code, and you do not treat example success as proof.

**G3 — Diagnose a deliberate failure.** In a disposable copy, introduce the zero-repeat defect as described in Section 6.6. Record the actual runner output and reduce a failing input to `[0,0]`. Restore the correct implementation and confirm all tests pass without editing expectations. Checkpoint: you can describe what the negative control demonstrates and what it does not establish.

**G4 — Test isolation and validation.** Explain why each call gets its own list copy, and why a shallow copy is sufficient here. Predict the behavior for a custom list subclass and an invalid tail. Run the corresponding test method and compare actual results. Checkpoint: you can distinguish annotation, runtime validation, and a core precondition.

**G5 — Audit an implementation record.** Read the completed template and identify which evidence is local and executed, which is derived mathematically, and which remains pending. Locate the proof, oracle and complexity companion files. Checkpoint: you can explain why neither a hash nor a passing suite alone implies production readiness.

### 9.2 Independent task I1 — First repeated-value index (required transfer exercise)

Start from a blank file without AI, hints or this lab's source code visible. This is a changed contract, not a Boolean duplicate-existence question.

Contract: accept an ordinary finite list of exact integers; return the smallest index j such that there exists an earlier i < j with equal value. If no such j exists, return `None`. Indices are zero-based. The earliest second occurrence is the requested value, not the first occurrence of the repeated value, not the smallest repeated integer, and not an arbitrary duplicate pair. Preserve input contents and order. Document a trusted core and an optional checked boundary that rejects invalid inputs using `TypeError` before computing the result. Assume no concurrent mutation. The target output type is `int | None`.

| Input | Expected |
|---|---|
| `[]` | `None` |
| `[5]` | `None` |
| `[2,4,2]` | `2` |
| `[4,2,2,4]` | `2` |
| `[7,7,7]` | `1` |
| `[0,-1,0,-1]` | `2` |
| `[1,2,3]` | `None` |
| `[3,4,5,3]` | `3` |

Deliver: your own pseudocode, direct baseline and independent oracle, candidate implementation, proof including the earliest-index condition, termination, cost model, known-answer and boundary tests, invalid input tests if implementing the wrapper, bounded generated comparisons, and exact execution evidence. Include a test distinguishing a Boolean return from an integer or `None` return. Avoid using the candidate to compute oracle expected values. Specify why reversal is no longer an invariance property for the returned index. Do not copy the Boolean detector and assume it satisfies this changed contract. The solution is intentionally not provided.

### 9.3 Further independent tasks

**I2 — Alternative representation.** Design an exact duplicate detector using sorting on a copy. Compare it with pair enumeration, verify non-mutation, include duplicate and negative values, and analyze sorting and copy storage separately. Explain what changes if in-place mutation is permitted. No implementation or proof is supplied.

**I3 — Changed input policy.** Specify a contract for a read-only sequence of hashable values that deliberately differs from the exact-integer list example. Define equality, acceptable user-defined behavior, error policy and mutation assumptions before selecting an algorithm. If you have not yet studied custom hashing, restrict the contract to a clearly defined simple type family. Test a fresh valid and invalid boundary case. Do not assume the earlier proof or integer-specific hash test applies unchanged.

**I4 — Regression-first repair.** Create an original faulty implementation with a premature return or leaked state. Write a test that fails for the right reason, fix the implementation, retain the regression and rerun the complete suite. Keep an evidence record for both revisions. Explain why a skipped or mocked test is not acceptable repair evidence.

**I5 — Environment and review.** On a second interpreter that you actually have available, execute the same code and tests and document version, command and result. If no second runtime is available, mark this task pending rather than claiming compatibility. Audit a hypothetical test that collects no methods or changes a known expected result. Explain the risk and a corrective action.

**I6 — Later stateful transfer (after owner modules).** Implement the queue model exercise in Section 7.2 after DSA 12 or an LRU model exercise after DSA 17. Generate bounded operation sequences, compare outputs and state after each action, preserve failing sequences and assess resource costs. This task is deferred at introductory orientation, not an entry failure.

## 10. Mastery verification, remediation and continued use

### 10.1 Observable acceptance gates

Use these gates for the initial file-level assessment. Full stage readiness is governed by the relevant completion standard and F13, not this file alone. Advanced stateful or approximate algorithms are assessed in their owners.

| Gate | Objective | Required evidence | If not met |
|---|---|---|---|
| M1 | LO1 | State contract, exact return type, invalid policy, mutation and concurrency assumptions | Revisit upstream 02, 06 and 11; write a smaller contract. |
| M2 | LO2 | Independently explain baseline/candidate code, loop invariant and every return branch | Trace by hand; revisit F02 and simplify the implementation. |
| M3 | LO3 | Design meaningful known-answer, boundary, invalid and regression tests | Derive expected outputs manually; revisit Stage 1 testing. |
| M4 | LO4 | Run an independent oracle comparison with stated finite bounds and seed; explain limits | Validate the reference on known answers; revisit F04. |
| M5 | LO5 | Reproduce a defect and show an unchanged regression detects it before correction and passes after | Reduce the failing input; inspect assertions and test discovery. |
| M6 | LO6 | Provide exact implementation/test revisions, environment, command and actual outcome | Rerun from a clean local workspace; mark unsupported evidence pending. |
| M7 | LO7 | Solve I1 or a comparable fresh variant independently; defend proof, tests, complexity and limitations | Record assistance/gaps; practise a prerequisite and reassess on a fresh task. |

A correct solution with no meaningful tests is incomplete. A green suite with incorrect expected outcomes is incomplete. An assisted solution does not count as independent mastery. Do not compensate for an unresolved critical correctness or integrity failure with unrelated strengths. Keep each gate's evidence and date, note whether it was assessed or deferred, and record remediation and the next review. If you have only completed the worked example, label it as such. The initial gate expects basic valid-input reasoning and local testing, not production deployment, exhaustive unbounded verification or advanced testing tools.

### 10.2 Final self-review checklist for each substantive algorithm

- [ ] Contract matches the problem record and includes input, output, assumptions and side effects.
- [ ] Baseline, candidate, proof and actual code are consistent; termination and early returns are justified.
- [ ] Type hints are not used as a substitute for runtime validation where required.
- [ ] Return type, boundary, invalid, adversarial and regression cases are checked as applicable.
- [ ] Independent oracle or validator has an explicit rationale and known-answer checks.
- [ ] Seed, finite domain, comparison policy and exact failing inputs are recorded where relevant.
- [ ] Tests do not share mutated inputs, skip the core, or relax assertions to force a pass.
- [ ] Implementation and test revisions, interpreter, dependencies and commands match observed evidence.
- [ ] Cost claims and any benchmark refer to the correct scope and code version.
- [ ] Failures and corrections remain traceable; unknown or untested items are marked honestly.
- [ ] Source permissions, attempt classification and assistance are recorded in F11.
- [ ] Independent fresh-task performance, not just demonstration reproduction, supports mastery.

### 10.3 Revisit points

Revisit this template during DSA 03 toolkit setup, throughout algorithm modules 04–32, and during interview/capstone modules 33–38. For each new algorithm, use the simplest verification appropriate to the risk and scope. At stage completion, be able to write, run, debug and defend an unseen implementation without unauthorized assistance, and trace its current proof, complexity and tests to the exact evidence. Apply F13 and F15 for targeted remediation and delayed independent transfer. Preserve the original curriculum tree; the optional practice workspace and template instances are learning artifacts, not new required curriculum files.
