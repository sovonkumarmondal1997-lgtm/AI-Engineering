# Project 01 — Trace and Test a Small Business Rule Algorithm

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Location:** `Projects/`  
**Classification:** Module-level foundational project  
**Level:** Complete beginner → independent computational design  
**Required implementation medium:** Paper or plain-text pseudocode and manual simulation. Python is optional and is not a Module 01 acceptance requirement.

## 1. Project overview and problem statement

A small fictional retail business wants a predictable rule for calculating a discount on the subtotal of an order. A stakeholder initially says, “Give a discount for sufficiently large orders.” This is not yet a usable specification: two people could implement different thresholds, rounding rules, or behavior for invalid amounts and both believe that they satisfied the request.

Your job is to convert that request into a precise computational problem, design a small algorithm, predict its behavior before executing it, verify it using independently established examples, and explain why the result is correct. The business does not need a website, shopping application, database or AI model. It needs a reliable decision rule that another engineer can understand, reproduce and review.

This project integrates all eleven technical lessons in Module 01. It is a small design-and-verification assignment, not a full software repository. The focus is your reasoning, not how many lines of Python you can write. A sound paper solution with reproducible traces satisfies the implementation requirement at this stage.

The project uses synthetic monetary values measured in minor units. In an INR example, 100 paise equals one rupee. No real purchases, payment processing, customer records, authentication or deployment are involved. Treat the policy as a fictional learning exercise, not as a recommendation for financial systems.

### 1.1 Learning outcomes

By completing the project independently, you should be able to:

- Turn ambiguous stakeholder language into precise functional requirements and constraints.
- Define an input domain and an output contract, including an explicit rejection result.
- Distinguish data from information, a computational problem from an algorithm, and an algorithm from its implementation.
- Decompose the problem into validation, decision, arithmetic and result production.
- Represent the algorithm in structured pseudocode and a labelled flowchart.
- Define initial, intermediate and final computational states, including values that are not yet assigned.
- Calculate expected outcomes independently before writing pseudocode or running code.
- Trace normal, boundary and invalid cases, including the four mandatory inputs 999, 1000, 1001 and a negative amount.
- Establish preconditions, postconditions and simple case-based correctness reasoning; justify termination.
- Explain why a loop is unnecessary for one subtotal; specify an invariant and progress measure if choosing the optional batch extension.
- Reproduce a defect, locate its first divergence, correct the cause and rerun unchanged regression cases.
- Independently modify a requirement and defend your decisions without AI assistance.
- Record reproducible evidence without confusing a design, expected result, actual observation and demonstrated mastery.

### 1.2 Real-world engineering context

Discounts are a small example of deterministic business logic. Similar reasoning is used for shipping eligibility, subscription limits, data-quality decisions, access policies and resource-admission rules. In an AI application, for instance, a separate service could decide whether a request is within an allowed token budget before calling a model. A reliable decision can be implemented with ordinary rules; using a machine-learning model for an exact arithmetic policy would add unnecessary uncertainty.

The project also demonstrates why the decision logic should be independent of the way the input arrives or the result is displayed. Later, the same logic might be called by a CLI, an API or a batch processor. For now, the input is a conceptual value supplied to the algorithm and the output is a conceptual record written on paper.

## 2. Prerequisites and curriculum integration

Complete all eleven technical lessons before attempting independent acceptance. Basic arithmetic, integer comparisons and the Stage 1 overview are required. Previous exposure to Python previews helps but is not a prerequisite for this project.

| Lesson (study order) | Evidence expected in this project |
|---|---|
| [01 — Algorithms, programs and data](../SC01-Computation-Expressions-and-Control-Basics/01-algorithms-programs-and-data.md) | A finite, unambiguous computational procedure |
| [02 — Values, expressions, statements and variables](../SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md) | Named values, arithmetic and assignment trace |
| [03 — Input, process and output](../SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md) | Explicit input and result domains |
| [04 — Sequence, selection, iteration and abstraction](../SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md) | Ordered steps, decision branches and justification for no mandatory loop |
| [05 — Problem decomposition](../SC02-Problem-Decomposition-State-and-Program-Modelling/05-problem-decomposition.md) | Component responsibilities and one-line contracts |
| [07 — Pseudocode, flowcharts and dry runs](../SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md) | Structured pseudocode, labelled flowchart and manual traces |
| [08 — State and state modelling](../SC02-Problem-Decomposition-State-and-Program-Modelling/08-state-and-state-modelling.md) | State snapshots, valid transitions and rejection behavior |
| [06 — Preconditions, postconditions and edge cases](../SC03-Requirements-Correctness-and-Debugging/06-preconditions-postconditions-and-edge-cases.md) | Preconditions, success/failure postconditions and boundaries |
| [09 — Requirements, constraints and test cases before coding](../SC03-Requirements-Correctness-and-Debugging/09-requirements-constraints-and-test-cases-before-coding.md) | Test oracle, expected cases and traceability |
| [10 — Loop invariants and basic correctness reasoning](../SC03-Requirements-Correctness-and-Debugging/10-loop-invariants-and-basic-correctness-reasoning.md) | Case reasoning, termination and invariant if a loop is used |
| [11 — Debugging by tracing and checking assumptions](../SC03-Requirements-Correctness-and-Debugging/11-debugging-by-tracing-and-checking-assumptions.md) | Reproduced defect, first divergence, repair and regression |

The numeric prefixes above intentionally retain the original study sequence. Do not reorder them merely by filename number.

### 2.1 Readiness diagnostic

Before reading the detailed policy, explain aloud or write short answers:

1. What is the difference between a value of zero and a missing value?
2. What is the difference between “greater than” and “greater than or equal to”?
3. What is a precondition, and which component establishes it when input is untrusted?
4. Why should a test's expected result be determined independently of the code being tested?
5. How would you distinguish an incorrect result from an incorrect intermediate state?
6. When is iteration necessary? When is it unnecessary?

If any answer is uncertain, review the owning lesson. Do not treat completion of a lesson file as evidence that you personally mastered it.

## 3. Scope, environment and tools

### 3.1 Minimum required environment

| Item | Requirement |
|---|---|
| Computing environment | None beyond paper, pencil and basic arithmetic; a local text editor is an alternative |
| Diagrams | Hand-drawn or plain-text flowcharts with readable arrows and labels |
| Verification | Manual simulation and written comparisons against expected outcomes |
| Python | Not required for Module 01. Optional implementation after establishing the paper design; revisit after the relevant Python and control-flow lessons |
| Optional Python baseline | Python 3.12 language semantics; record the actual interpreter version if executing code |
| Dependencies | None; no package installation or testing framework required |
| Data | Synthetic values in this brief and learner-generated synthetic variations |
| Configuration | Fixed policy constants documented below; no external configuration file |
| Infrastructure and cost | No cloud, GPU, API key, database, paid service or network access |

A basic calculator may be used to double-check arithmetic after you record your first prediction. It must not replace your explanation of the boundary or rounding behavior.

### 3.2 Original project-tree boundary

```text
01-Computational-Thinking-and-Program-Design/
└── Projects/
    ├── 01-trace-and-test-a-small-business-rule-algorithm.md
    └── README.md
```

The project brief is the scheduled artifact. The directory index is a separate scheduled file. There is no project repository in this module's original tree. Keep learner work in a personal notebook or separately approved workspace; do not add mandatory source files, test directories, configuration files or datasets to the curriculum tree. You may submit one Markdown evidence document or equivalent paper scans using the shared standards. File layout does not determine mastery.

### 3.3 Shared standards to reuse

Use the approved entries from `00-Shared_Standards_and_Templates/` when available. The minimum evidence described here is task-specific, not a replacement for those templates.

| Shared standard | Application here |
|---|---|
| `README.md` | Locate approved standards and their versions |
| `lesson-template.md` | Record prerequisite review notes if remediation is needed |
| `coding-exercise-template.md` | Record the task contract and independent work |
| `test-plan-and-edge-case-template.md` | Freeze expected cases before algorithm design |
| `code-review-checklist.md` | Review pseudocode, flowchart and optional code changes |
| `security-and-data-handling-checklist.md` | Confirm synthetic data and local safe execution |
| `project-readme-template.md` | Provide lightweight reproduction instructions, not an invented repository |
| `architecture-decision-record-template.md` | Record consequential choices, such as integer rounding or avoiding loops |
| `completion-evidence-template.md` | Assemble acceptance evidence and unresolved items |

Also apply the Stage 1 overview's AI-assisted coding verification, project acceptance and evidence standards. If an approved template is unavailable, record that gap and use the lightweight tables in this brief for provisional work. Do not claim formal shared-standard compliance until the actual approved template is applied.

## 4. Business policy and requirements

### 4.1 Clarifying the stakeholder request

Before designing the algorithm, identify what the sentence “Apply a discount to sufficiently large orders” leaves unspecified. Consider threshold, equality, rate, basis for calculation, units, rounding, permitted domain, invalid inputs and returned information.

For this project, the following fictional policy is fixed. It differs deliberately from the earlier 10,000-paise lesson examples: **the required project threshold is 1,000 minor units**. Do not copy the preceding threshold into your project.

| Policy item | Agreed value |
|---|---|
| Policy identifier | `DISCOUNT-V1` |
| Input | One order subtotal in minor units |
| Permitted subtotal | Exact integer, inclusive range 0–1,000,000 |
| Eligibility threshold | 1,000 minor units, inclusive |
| Discount rate | 10% of the entire subtotal when eligible |
| Rounding | Round the discount down to the nearest whole minor unit |
| Below threshold | No discount |
| Invalid amount | Reject; do not calculate a successful amount |
| Output | Status, discount and payable total |
| State | No persistence, no externally visible mutation |

The cap and rate are educational design parameters; they are not implied by the roadmap threshold or universal retail policy. The subtotal is already calculated upstream. Do not add a cart, tax, shipping, coupons or stacking rules.

### 4.2 Functional requirements

| ID | Requirement |
|---|---|
| FR01 | Accept exactly one subtotal value; only exact integers in the specified range are valid. |
| FR02 | Reject values outside that domain, including negative amounts and noninteger values, before the eligibility or monetary calculation steps. |
| FR03 | For valid amounts below 1,000, the discount is zero. |
| FR04 | For valid amounts at or above 1,000, the discount is 10% of the entire subtotal, rounded downward to a whole minor unit. |
| FR05 | For every successful result, payable equals subtotal minus discount. |
| FR06 | Return status `OK` with exact integer discount and payable fields on success. |
| FR07 | Return status `INVALID_AMOUNT` with both monetary fields present but containing the absent-value marker (`NONE`) on invalid input. |
| FR08 | Return one result and terminate for every candidate in the abstract input model; do not modify input or other external state. |

### 4.3 Non-functional requirements and constraints

| ID | Requirement or constraint |
|---|---|
| NFR01 | Deterministic: the same input and fixed policy produce the same result. |
| NFR02 | Traceable: each rule is represented in pseudocode, decision table and at least one test. |
| NFR03 | Understandable: use descriptive names and one clear responsibility per major step. |
| NFR04 | Reproducible: record policy version, input, expected and observed results and actual verification medium. |
| NFR05 | Safe: use synthetic data, avoid external side effects and validate before arithmetic. |
| NFR06 | Proportional: the one-subtotal algorithm does not need a loop or a network dependency. |

No service latency, throughput or deployment SLA is imposed. Reason about work qualitatively and state the operation model if using complexity notation. Do not invent benchmark measurements.

### 4.4 Assumptions and decisions

The input is an already represented value, not raw keyboard text. An integer value and a string containing digits are different. The conceptual type check determines whether the input is an exact integer; Boolean values, missing values and floating-point values are not integers for this domain. If an optional Python implementation uses Python's type system, account for `bool` being a subclass of `int`: exact built-in integer checking is appropriate for this deliberately strict policy. Do not silently coerce candidate inputs.

A missing value is represented by `NONE` in pseudocode (Python `None` in a later translation). A call with no argument at all is a different interface error and is outside the single-candidate model. Do not conflate it with passing a missing value. No parsing grammar is required. If you later build a console adapter, define its text parsing contract separately.

## 5. Data contracts and correctness conditions

### 5.1 Input and output specification

| Field | Domain | Meaning |
|---|---|---|
| `subtotal` | Candidate value; valid if exact integer 0–1,000,000 | Order subtotal in minor units |
| `status` | `OK` or `INVALID_AMOUNT` | Success or rejection |
| `discount` | Nonnegative integer on success; `NONE` on rejection | Discount in minor units |
| `payable` | Nonnegative integer on success; `NONE` on rejection | Amount after discount in minor units |

Represent output as an ordered conceptual record `(status, discount, payable)` or a clearly labelled three-field table. Use the same ordering in the specification, tests and trace. The names `OK`, `INVALID_AMOUNT` and `NONE` are abstract notation, not Python syntax requirements.

### 5.2 Mathematical rule and rounding

For valid subtotal `s`, the discount is 0 when `s` is below the threshold. Otherwise the discount is the greatest integer less than or equal to `s × 10 / 100`. With a nonnegative integer subtotal, this is the integer quotient of `s` divided by 10. The payable amount is `s − discount`.

The entire subtotal is discounted, not merely the portion above the threshold. Do not round to the nearest unit. Do not calculate 10% using binary floating-point arithmetic when exact integer arithmetic is sufficient. Displaying currency is separate from arithmetic. The minimum successful subtotal is zero; the maximum successful subtotal is 1,000,000 minor units.

**Worked arithmetic illustration (not one of the mandatory four trace cases):** Suppose a valid order subtotal is 1,259 minor units. One tenth is 125.9 minor units. Rounding down yields 125. The payable amount is 1,134. The expected result is `(OK, 125, 1134)`. Check the arithmetic independently: 125 + 1,134 = 1,259. This is a specification-derived example, not an executed program result.

### 5.3 Preconditions and postconditions

The public algorithm accepts candidate values for validation, including invalid candidates. It does not assume the public input is valid. The internal business-rule calculation, however, may rely on the following precondition after validation: the subtotal is an exact integer within the inclusive permitted range and the policy constants are fixed.

On success, the postconditions require:

- `status = OK`, with exact integer monetary fields.
- The discount follows the appropriate eligibility and rounding rule.
- `0 ≤ discount ≤ subtotal` and `0 ≤ payable ≤ subtotal`.
- `discount + payable = subtotal`.
- The input remains unchanged and no external action occurs.

On rejection, `status = INVALID_AMOUNT`, `discount = NONE`, `payable = NONE`, and no successful calculation occurs. There is no partial monetary result or stale result from a prior call. The original candidate remains unchanged.

Conservation alone is necessary but insufficient: an algorithm that always applies zero discount still satisfies conservation, yet violates the eligible-order rule. Your correctness argument must establish the specific discount policy in addition to consistency properties.

## 6. Architecture, state and decomposition

### 6.1 Responsibility map

Use a small logical decomposition. These responsibilities do not require separate files, Python functions or classes.

| Responsibility | Input | Output | Contract to refine in your own words |
|---|---|---|---|
| Validate | Candidate subtotal | Valid/rejected classification | Establish the numeric domain or reject without monetary arithmetic |
| Evaluate eligibility | Valid subtotal | Eligible/ineligible classification | Compare the valid amount against the agreed inclusive threshold |
| Calculate | Valid subtotal and eligibility | Discount and payable | Apply the appropriate policy and preserve the monetary relationship |
| Produce result | Success values or rejection outcome | Three-field result | Present a consistent result without modifying external state |

Draw the data dependencies, not merely a hierarchy. In particular, show that validation must complete before the eligibility decision, and that rejection does not feed the calculation. Explain why separating result presentation makes it possible to change a display label without changing arithmetic.

### 6.2 Computational state

Create a state snapshot at each significant boundary. Use descriptive names and explicitly mark fields not yet established. `UNSET` means a field has not been calculated; `NONE` is a deliberately returned absent value. Neither is zero.

| State field | Initial representation | Purpose |
|---|---|---|
| `subtotal` | Supplied candidate | Immutable input for one evaluation |
| `valid` | UNSET | Records validation outcome |
| `eligible` | UNSET | Records business-rule decision after validation |
| `discount` | UNSET | Records calculated monetary value on success |
| `payable` | UNSET | Records calculated monetary value on success |
| `status` | UNSET | Records final outcome |

Suggested conceptual phases: received, validated or rejected, eligibility decided, amounts calculated, result returned. A rejected candidate may go directly to result production with absent monetary values. A valid candidate goes through the decision and calculation phases. Do not model this as a persistent order lifecycle: each evaluation is independent. An eligible result is not a payment authorization.

### 6.3 Correctness and termination requirements

Your design should be explainable by three mutually exclusive cases: invalid candidate, valid amount below threshold, valid amount at or above threshold. Show that every candidate belongs to exactly one case, and that each case produces its promised result. Use the postconditions to check each successful branch. For the rejection branch, explain why no monetary arithmetic or eligibility decision is needed.

For the one-subtotal design, each path has a finite number of operations and returns without a loop. Explain that termination follows from this acyclic structure. There is no loop invariant requirement for a design without a loop; record “not applicable — no loop” and justify it. A state property such as unchanged input can still be checked independently.

If choosing the optional batch extension, a loop invariant and a strictly decreasing nonnegative remaining-item measure are required for that extension. Do not add a loop solely to satisfy an assessment checkbox.

## 7. Implementation pathway — work before code

The order matters. Preserve each version of your specification and expected results rather than rewriting evidence retrospectively. A paper simulation is an implementation of the algorithm for the purposes of this project: execute the instructions one by one against a candidate and record observations.

### Phase A — Requirements and test plan

1. Restate the stakeholder goal and identify ambiguities.
2. Write the fixed requirements and input/output contract in your own words without changing the policy.
3. Construct the decision table and independently derive the expected outcomes for the reference cases in Section 8.
4. Record the version and date of that expected-results table before writing the pseudocode. Keep a snapshot in your notebook. Do not use the optional Python implementation or an AI-generated solution to determine those values.

Decision-table scaffold (fill the blank cells independently):

| Rule | Candidate valid? | At/above threshold? | Calculation required? | Returned status | Discount rule | Payable rule |
|---|---|---|---|---|---|---|
| D1 | No | Not evaluated | ___ | ___ | ___ | ___ |
| D2 | Yes | No | ___ | ___ | ___ | ___ |
| D3 | Yes | Yes | ___ | ___ | ___ | ___ |

Explain why these cases are exhaustive and mutually exclusive. A rejected input must not be classified as merely ineligible. Both `OK` with a zero discount and `INVALID_AMOUNT` are possible, but they have different meanings.

### Phase B — Algorithm design

Write your own pseudocode. Use structured notation for input, selection, assignment and return. Use `DIV` to mean nonnegative integer quotient, if helpful, and define it in the notation legend. Avoid language-specific syntax requirements. You may use the following incomplete planning outline; the actual decisions, conditions and return values are your work.

```text
PROCEDURE evaluate_discount(candidate)
    [establish validity and define rejection behavior]
    [determine the correct business-rule branch]
    [derive monetary fields using the agreed policy]
    [produce the specified result]
END PROCEDURE
```

This is a task scaffold, not executable pseudocode or a complete reference solution. Your submitted version must be sufficiently precise for another person to execute without guessing. Use at most one result per evaluation and ensure every branch reaches a result. Write explicit predicates rather than “if big enough” or “round correctly.”

Construct your own flowchart with a terminator, input/output symbol, processes and labelled decision arrows. The validation and threshold decisions should have distinguishable paths. A diamond should pose a question; each outgoing arrow must say which answer it represents. Include a rejection route that cannot flow into arithmetic. Draw the end of each branch and check for dead ends or unintended cycles. Hand-drawn diagrams are sufficient.

### Phase C — Guided rehearsal on a separate rule

To practice the method without receiving the complete discount solution, use a different fictional example: a delivery fee of 40 minor units is waived when a valid order subtotal is at least 500. An invalid negative subtotal is rejected. Assume integer values in this rehearsal only.

For a subtotal of 499, validation passes; the waiver guard is false; fee becomes 40; the result is a successful fee of 40. For a subtotal of 500, validation passes; the waiver guard is true; fee becomes zero. For -1, validation fails and no fee is produced. Notice that a successful zero and rejected input remain distinct.

| Observation | 499 | 500 | -1 |
|---|---|---|---|
| Valid? | Yes | Yes | No |
| Waiver condition? | False | True | Not evaluated |
| Fee field | 40 | 0 | NONE |
| Outcome | OK | OK | Invalid |

Use this as a model for recording state and guard decisions, not as a replacement for your discount algorithm. The fee policy is intentionally separate from `DISCOUNT-V1`. Do not copy the fee threshold or output fields into your project.

### Phase D — Execute manual traces

Use your completed pseudocode to simulate each mandatory case. Do not recalculate the expected column from the pseudocode: it is your independent oracle from Phase A. Record one row per observed computational boundary.

| Case ID | Boundary or line | Subtotal | Valid? | Eligible? | Discount | Payable | Status | Explanation |
|---|---|---|---|---|---|---|---|---|
| ___ | Input received | ___ | UNSET | UNSET | UNSET | UNSET | UNSET | Candidate acquired |
| ___ | After validation | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | Decision, if reached | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | Calculation, if reached | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | Return | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

For rejected inputs omit the decision/calculation rows, or mark them explicitly “not executed.” Never fill them with a fictitious zero result. Preserve traces for 999, 1000, 1001 and -1 at minimum, plus the rounding-sensitive case you choose. Compare your flowchart path and pseudocode trace for each.

### Phase E — Implement and verify

The mandatory implementation is your precise paper/plain-text algorithm and manual execution. Run it on every reference candidate in Section 8 and your independently designed cases. An “observed” result means the recorded outcome of actually following the written instructions; if you have only calculated the expected result, the observed field must remain blank.

**Optional Python translation:** After the design and expected-results snapshot exist, you may translate into a small local script or a pure function. Use the same policy, a strict input-type check before comparisons, integer quotient for rounding, and a labelled status/result representation. Do not read real customer data or change files. Use the local interpreter and record its version, script identifier, exact command and outputs. A missing function argument is a language-level error distinct from invalid input. Detailed Python function syntax, collections, testing frameworks and exception design are later curriculum topics; do not let them become blockers to the mandatory paper pathway.

If you use Python, do not use `assert` as the public rejection mechanism. Explicit validation must continue to work if Python assertions are disabled. For testing, a simple comparison of expected versus actual values and a printed result is sufficient; an external framework is not required. Compare the status, both monetary fields and their types, not just the payable number. Keep all expected values independent.

## 8. Test plan and acceptance evidence

### 8.1 Reference test inputs

Write the expected status, discount and payable before designing the algorithm. Then use the finished algorithm to record the observed result separately. The case list is a required minimum, not an answer key. The notation `"1000"` means a text value; `1000.0` means a floating-point value even though it represents a whole numeric quantity. `TRUE` and `FALSE` mean Boolean candidates. All valid values are in minor units.

| Case ID | Candidate | Purpose | Requirements |
|---|---|---|---|
| T01 | 0 | Valid lower endpoint, legitimate zero | FR01, FR03, FR05, FR06 |
| T02 | 1 | Adjacent lower value | FR01, FR03, FR05, FR06 |
| T03 | 999 | Immediately below threshold; mandatory trace | FR03, FR05, FR06 |
| T04 | 1000 | Exact threshold; mandatory trace | FR04, FR05, FR06 |
| T05 | 1001 | Immediately above threshold; mandatory trace | FR04, FR05, FR06 |
| T06 | 1005 | Rounding tie would distinguish nearest rounding | FR04, FR05, FR06 |
| T07 | 1009 | Fractional remainder just before next quotient | FR04, FR05, FR06 |
| T08 | 1010 | Next whole discount increment | FR04, FR05, FR06 |
| T09 | 1259 | Worked arithmetic example; reproduce it independently | FR04, FR05, FR06 |
| T10 | 2500 | Ordinary eligible subtotal | FR04, FR05, FR06 |
| T11 | 999999 | Adjacent upper value | FR01, FR04, FR05 |
| T12 | 1000000 | Maximum permitted subtotal | FR01, FR04, FR05, FR06 |
| T13 | -1 | Immediately below lower limit; mandatory negative trace | FR02, FR07, FR08 |
| T14 | -1000 | Negative amount with large magnitude | FR02, FR07 |
| T15 | 1000001 | Immediately above upper limit | FR02, FR07 |
| T16 | `"1000"` | Numeric text, not exact integer | FR01, FR02, FR07 |
| T17 | `1000.0` | Floating-point candidate | FR01, FR02, FR07 |
| T18 | `TRUE` | Boolean candidate | FR01, FR02, FR07 |
| T19 | `FALSE` | Boolean candidate, not valid zero | FR01, FR02, FR07 |
| T20 | `NONE` | Missing value | FR01, FR02, FR07 |
| T21 | `""` | Empty string | FR01, FR02, FR07 |
| T22 | `[]` | Collection rather than a scalar | FR01, FR02, FR07 |

For each candidate, record a complete expected record. Use integer values rather than approximate rupee amounts. The worked example in Section 5 is the only prefilled project result; independently reproduce it as a calibration check. At least three additional independently chosen cases are required: one valid ordinary case, one valid case that discriminates between rounding policies, and one invalid case not identical to the listed candidates. Explain which defect each could detect.

### 8.2 Test evidence template

Create the expected columns before implementation. Record actual observations afterward. Repeat the following row for every case; a blank actual field is not a pass.

| ID | Input (value and type) | Requirement | Expected record | Expected path | Observed record | Observed path | Pass/fail | Evidence or mismatch |
|---|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | Not run | ___ |

Compare the complete record, including presence/absence and exact types of the monetary fields. Check that the chosen path matches the intended validation and calculation sequence. In the optional Python pathway, remember that equality alone may not distinguish a Boolean or floating-point result from an integer. Do not report a test as passed simply because the code runs without raising an exception.

### 8.3 Additional state and repeatability checks

- Run an eligible candidate followed by an invalid candidate. Verify that the second result contains no numeric monetary values left over from the first evaluation.
- Run an eligible candidate twice, starting with a new evaluation each time. Compare the complete results and paths.
- Run an invalid candidate followed by a valid zero. Verify that rejection does not prevent the subsequent independent evaluation or turn zero into an error.
- Confirm that all inputs and the fixed policy remain unchanged. If you implement an optional batch, examine the caller's original collection and individual values after the run.

For every rejected case, record that eligibility and calculation were not executed. A return tuple alone cannot establish that arithmetic was skipped; use the trace or, for optional code, an appropriate simple instrumentation method. In a paper simulation, the absence of visited calculation instructions is the evidence.

### 8.4 Traceability and coverage

Use a matrix that connects each requirement to at least one design element and test. Do not confuse requirement coverage with correctness. A test can be linked to a requirement and still be badly designed.

| Requirement | Pseudocode line or flowchart node | Test IDs | Evidence location | Result |
|---|---|---|---|---|
| FR01–FR08 (one row each) | ___ | ___ | ___ | Not assessed |
| NFR01–NFR06 (one row each) | ___ | ___ | ___ | Not assessed |

For non-functional requirements such as simplicity and evidence reproducibility, a review or repeatability observation may be more appropriate than an input-output test. The acceptance assessment must verify the actual artifact, not just count test cases.

## 9. Debugging and regression investigation

### 9.1 Deliberate threshold defect

A hypothetical implementation of the same policy uses the decision “subtotal greater than 1000” instead of the inclusive condition required by `DISCOUNT-V1`. Investigate it independently after establishing your correct test oracle.

1. Predict which of 999, 1000 and 1001 would expose the defect. Explain why the other cases might pass.
2. Make a temporary paper copy of your algorithm with the defective decision. If using Python, use a disposable local copy and never replace your verified version without preserving it.
3. Trace the affected case through the original and defective designs. Identify the first divergent state or guard, not just the final difference.
4. Record the causal hypothesis and the evidence supporting it. Explain why changing rounding or output formatting would not repair this particular defect.
5. Correct the condition in the temporary version. Rerun the three threshold cases and the complete reference and independent case sets. Keep the expected values unchanged.
6. Record the precise correction and any remaining limitations.

Do not present a deliberately faulty version as the final deliverable. The objective is evidence-driven debugging, not guessing the answer after observing the output.

### 9.2 Additional defect investigation

Choose one additional defect and reproduce it on a temporary copy: round to the nearest unit instead of downward; apply the discount only to the excess above the threshold; accept a negative amount by converting it to zero; swap the discount and payable fields; or omit a rejection return and allow execution to continue. Choose a discriminating input from your prewritten cases, or design a new case with an expected result recorded before running the defective version. Then locate the first divergence and repair it. For the invalid-input defect, include a rejection-path trace.

| Debugging record | Your evidence |
|---|---|
| Policy and test identifier | ___ |
| Expected behavior | ___ |
| Actual defective behavior | ___ |
| Reproduction steps | ___ |
| First divergence | ___ |
| Suspected cause and supporting observation | ___ |
| Correction | ___ |
| Original and regression test observations | ___ |
| Remaining limitations | ___ |

If the defect does not produce a wrong final value for a particular test, consider whether the trace still exposes incorrect behavior. Do not weaken the test suite to accommodate the defect. If you discover a genuine error in your expected arithmetic, explain it against the unchanged specification, record the correction separately with its reason, and then rerun the relevant tests. An incorrect oracle should be fixed transparently, not silently rewritten.

## 10. Independent variation and optional extension

### 10.1 Mandatory independent variation — change one assumption

A stakeholder changes the inclusive eligibility threshold from 1,000 to 1,500 minor units. All other policy conditions remain unchanged. Call this `DISCOUNT-V2`. This is a separate policy revision, not a repair to `DISCOUNT-V1`.

Without copying a complete solution or asking AI to write it:

- Identify which functional requirement changes and which remain unchanged. Record the reason and the two policy versions.
- Derive independent expected outcomes for 1499, 1500, 1501, 1509, 1510, 0 and -1 before modifying the algorithm. Include at least one case where V1 and V2 differ.
- Revise the decision table, pseudocode and flowchart only where necessary. Explain which component owns the threshold.
- Trace at least the three adjacent threshold cases and the invalid case. Run the complete V2 case set including the original V1 candidates with V2 expectations where the policy changes.
- Compare expected and observed results, preserve the original V1 evidence, and explain any mismatch against the appropriate policy version.
- Explain why a genuine change in requirements can change expected results, while changing expectations merely to hide a defect is not acceptable.

No complete variation solution or expected result table is provided. This task is mandatory even if the original project was completed using Python. The reviewer must be able to inspect your own reasoning and distinguish policy changes from implementation fixes.

### 10.2 Optional batch extension — after the single-input design passes

This extension is not required to pass Module 01. It exists to connect the project with the loop-invariant lesson, without requiring Python or advanced data structures. Imagine a finite ordered list of at most ten candidate subtotals. Evaluate each independently under V1. Preserve the order, keep one result per candidate, count accepted and rejected candidates, and sum payable amounts only for accepted candidates. For this extension, an invalid candidate is rejected individually; it does not abort the batch. A malformed outer collection is outside the extension's permitted input domain; if you add public batch validation, document and test its rejection contract separately.

Design and document the following independently:

- State for the current position, accumulated payable total, accepted/rejected counts and output records.
- A loop guard, initialization, transition and final result.
- An invariant describing the relationship between those state values and the processed prefix; a bound on the current position; a decreasing nonnegative measure for termination.
- A correctness argument covering initialization, preservation, exit and termination. Explain how a rejected item advances the position without contributing to the payable sum.
- Manual traces for an empty batch, a single invalid candidate and a mixed batch such as `[999, 1000, -1, 1009]`. Derive independent expected records and counters first.
- Checks for one result per input, original order, unchanged original values, and the relationship between counts and number processed.

Do not provide a complete extension if it prevents you from completing the core project independently. If you choose the extension, its own invariant and tests are mandatory for claiming extension completion. A correctly omitted extension does not reduce the core project's assessment result.

## 11. Engineering quality, resources and limitations

### 11.1 Resource reasoning

For one candidate in the fixed bounded domain, the minimum algorithm uses a bounded number of type/domain checks, comparisons, integer operations and a fixed-size result. Treating those bounded integer operations as constant-cost, the conceptual calculation takes O(1) time and O(1) auxiliary space. The term does not claim a fixed number of CPU cycles, constant cost for arbitrary-size integers or constant cost for reading an arbitrarily long raw input. The core input is already represented and does not require parsing.

For the optional batch, under the same model and a variable length parameter `n`, one pass takes O(n) time. Retaining one result per input requires O(n) output space; scalar counters and the running total require O(1) additional working space, excluding output and original inputs. If the design retains a full trace, that trace consumes additional storage. The small educational bound does not change the explanatory purpose of the variable-length analysis.

No performance benchmark is required. Do not confuse fewer operations caused by skipping a required rule with a legitimate optimization. Correctness takes priority over removing a necessary validation or test.

### 11.2 Security, privacy and operational safety

All values are invented. Do not use real order records, credentials, payment information, personal details or production endpoints. Work locally; do not install unneeded packages or run unknown commands. If using Python, validate before arithmetic and never dynamically execute input text as code. Do not use assertions as the only runtime enforcement of a public input contract. Do not rely on a UI hiding invalid values; the rule boundary must establish its own assumptions. Record no sensitive information in traces.

This algorithm does not authorize payment, enforce financial regulation, handle multiple currencies, implement concurrent updates, guarantee persistence or support network calls. It is not production software. Later projects address those responsibilities. There is no recovery task beyond rejecting an invalid candidate and allowing a new independent evaluation; no retry loop or external rollback is necessary.

### 11.3 Common implementation mistakes and review questions

| Mistake | Review question |
|---|---|
| Reusing the lesson's 10,000-paise threshold | Does the project actually use 1,000 minor units in V1? |
| Excluding equality | Does the comparison include the exact threshold? |
| Discounting only the excess | Is the discount basis the entire subtotal? |
| Using approximate floating-point arithmetic or nearest rounding | Does the exact whole-unit policy hold at nonmultiples of ten? |
| Treating invalid negative input as valid zero | Does the result distinguish rejection from a legitimate zero? |
| Comparing invalid text with a numeric threshold | Is the type/domain check completed first? |
| Using an inappropriate integer type check | Are Boolean and floating-point candidates rejected? |
| Leaving result fields from a prior call | Is each evaluation independent and is rejection explicit? |
| Checking only the payable amount | Do status, discount, payable, types and path all match? |
| Deriving expected values from the implementation | Is the oracle independently calculated and preserved? |
| Adding a loop, repository, cloud service or AI model without need | Does the solution remain proportionate to the requirement? |
| Reporting expected results as observed | Can another person reproduce the actual run or manual trace? |

## 12. Submission, reproducibility and assessment

### 12.1 Required submission evidence

Organize your evidence in a notebook or a single document. Use the approved shared templates when available. There is no requirement to create additional curriculum files.

| Evidence ID | Required artifact | Minimum content |
|---|---|---|
| E01 | Requirements and constraints | V1 policy, assumptions, domain, functional/non-functional requirements |
| E02 | Independent expected-results snapshot | 22 reference and at least 3 additional cases, version/date recorded before pseudocode |
| E03 | Design | Responsibility map, one-line contracts, decision table, state model, complete pseudocode and labelled flowchart |
| E04 | Manual traces | 999, 1000, 1001, -1 and a rounding-sensitive case; matching paths and state values |
| E05 | Correctness reasoning | Preconditions/postconditions, complete branch argument, termination; invariant or justified not-applicable |
| E06 | Executed verification | Expected-versus-observed comparisons for all required cases, state/repeatability checks, rejection paths |
| E07 | Debugging and regression | Threshold defect plus one additional defect, first divergence, repair and unchanged regression results |
| E08 | Independent variation | V2 requirements, prewritten expectations, revised design, traces, observed tests and explanation |
| E09 | Review and reproducibility | Requirement-to-evidence matrix, execution medium, instructions, review checklist, unresolved issues and independent defense |

If an optional Python translation is submitted, attach or identify the actual code version, interpreter, command, inputs, outputs and observed failures. If an optional batch is submitted, include its separate contract, invariant argument and tests. Optional work must not be substituted for the mandatory paper-first evidence. Do not label author examples or mentor-provided verification as learner evidence.

### 12.2 Reproduction instructions

Record the policy version, pseudocode version and verification date. For paper execution, explain the notation, state boundary order, how to select a candidate, how to follow each branch, and how to compare its final result to your independent expected record. A reviewer should be able to select any candidate from the test plan and repeat the execution without asking what an instruction means.

For optional Python work, record the actual file location, command and version used in your personal workspace. No repository or file name is mandated for that optional work. Record environment limitations and any observed differences. Mark tests as not run where applicable; never copy an illustrative output into your actual evidence column.

### 12.3 Measurable project acceptance criteria

These are project-level criteria. The module completion gate is a separate curriculum document and may require additional evidence; this brief does not declare completion of the entire module.

| Gate | Mandatory acceptance condition | Evidence |
|---|---|---|
| A01 — Specification | V1 threshold, equality, rate, entire-subtotal basis, rounding, bounds and invalid policy correctly stated | E01 |
| A02 — Independent oracle | All 22 reference expectations plus at least 3 added cases derived before algorithm design, and recorded transparently | E02 |
| A03 — Design | Complete unambiguous pseudocode, decision table, decomposition, state and labelled flowchart agree | E03 |
| A04 — Required traces | Four mandated inputs and one rounding case traced correctly, with no eligibility/calculation on rejection | E04 |
| A05 — Correctness | Explain all three cases, postconditions, and termination; if using loops, establish invariant and progress | E05 |
| A06 — Verification | All required valid/invalid cases and independent cases pass against the documented policy; repeatability and state checks pass | E06 |
| A07 — Debugging | Reproduce two specified defects, locate first divergences, repair and rerun unchanged cases | E07 |
| A08 — Independent variation | V2 expectations, design, trace and verification correct, V1 evidence retained | E08 |
| A09 — Independent defense | Reproduce a selected case and explain the design, limits and mistakes without AI or a supplied answer | E09 |
| A10 — Evidence integrity and safety | Observations distinguished from predictions, no fabricated evidence or sensitive data, unresolved issues explicitly recorded | E09 |

Every mandatory criterion must be satisfied. A good total score cannot compensate for an incorrect contract, an untested critical case, a rejected input reaching calculation, or inability to explain the reasoning. A submission can be incomplete, needs remediation, or accepted after evidence review. Do not infer acceptance from completion of this brief, the length of a submission or the existence of optional code.

### 12.4 Independent assessment conditions

Complete the required design and independent variation without asking AI for a complete algorithm, answers, traces or expected values. After your first attempt, AI may help explain a concept or review a specific discrepancy if the applicable shared AI rules permit it. Record any assistance: what was asked, what was suggested, how you independently verified it, and what you changed. Do not accept an AI claim that tests passed without running or manually executing the test yourself. Do not ask a tool to remove failing tests, replace an independent oracle or fabricate evidence.

For the final defense, use only the allowed problem statement and your own reasoning, without AI assistance. Ask a reviewer to select an unseen input and, if useful, a small new policy change. The reviewer should check your prediction before execution and ask why the selected path is correct. Explain why zero differs from rejection, why inclusive equality matters, why rounding is exact, why you do not need a loop for one candidate, and why a correct final number does not always establish correct execution. The unseen case should be a fresh synthetic example, not a memorized answer.

### 12.5 Review checklist and remediation

Before submitting, mark each item with a real evidence reference rather than ticking it automatically:

- [ ] Policy version and threshold match this project, not the earlier lesson.
- [ ] Expectations were written and preserved before implementation.
- [ ] Every decision-table row corresponds to a flowchart and pseudocode path.
- [ ] Validation precedes numeric operations and ineligible is not confused with invalid.
- [ ] Both valid zero and rejected input are independently verified.
- [ ] Arithmetic and result types follow the contract.
- [ ] Original and independent cases, defect investigations and regression observations are present.
- [ ] V2 is a separate requirement change, with revised expectations justified and V1 preserved.
- [ ] Scope, security and resource assumptions are documented.
- [ ] Evidence identifies what was actually performed and any unresolved items.
- [ ] Applicable approved shared standards have been applied or their unavailability is disclosed.

If you fail a criterion, identify the owning lesson using the map in Section 2. For a boundary defect, revisit preconditions, edge cases and test design; for an inconsistent trace, revisit pseudocode and state modelling; for a wrong calculation, revisit expressions and independent arithmetic; for unexplained failure, revisit debugging. Preserve the initial failure, revise the relevant design, rerun the original and regression cases, and repeat the defense. Do not progress on the basis of elapsed time or guessed mastery.

## 13. Completion and downstream handoff

The core project is a compact example of the engineering sequence: requirements → independent expected results → decomposition and state → pseudocode and flowchart → manual execution → correctness reasoning → debugging and regression → independent variation → evidence review. This sequence remains useful even when later projects introduce Python packages, APIs, databases, data processing and AI systems.

Return to the [project index](README.md) and [module overview](../README.md) for navigation when those files are available. Use the [module completion gate](../completion-gate.md) for the separate module-level competency decision. Those documents are scheduled after this project brief; their links preserve the original tree and do not imply they are already generated or approved. Revisit the optional Python translation after the corresponding language and control-flow lessons. Do not assume that a completed paper design is a tested production application.

The final deliverable is your own verified work, not this brief. Only claim project acceptance when the required evidence has been assessed.
