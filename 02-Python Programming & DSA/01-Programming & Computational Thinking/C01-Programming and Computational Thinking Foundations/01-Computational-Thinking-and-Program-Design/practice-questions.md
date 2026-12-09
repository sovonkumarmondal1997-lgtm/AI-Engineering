# Practice Questions — Computational Thinking and Program Design

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 01-Computational-Thinking-and-Program-Design  
**File:** `practice-questions.md` (module root)  
**Scheduled position:** 222/309 category; 16/17 module  
**Revision:** 1.0 — reviewed candidate; formal freeze pending

## 1. Purpose and scope

Use this question bank to consolidate the eleven technical lessons, identify learning gaps, and prepare for the integrated project and independent module assessment. The intended exit outcome is to specify an algorithm, state, invariants and cases before code. This is practice, not a replacement for the [completion gate](completion-gate.md). Completing a question or copying a solution does not establish mastery.

The bank is organized into three progressively more demanding passes: A (foundational explanation), B (prediction and tracing), C (independent design, repair and verification), followed by D (integrated challenges). Each pass follows the original lesson order, including lessons 05, 07, 08, 06 in that order. The advanced questions are advanced **within this module**, not advanced Python language, formal verification or distributed system design.

All scenarios are synthetic. Work on paper or in a plain-text editor first. Python translation is optional here; revisit it after Modules 02–03, and defer detailed function semantics to Module 04. No external packages, network, credentials or real records are needed. Complete answers and reference implementations are deliberately not included in this learner-facing file; obtain feedback or a separate reviewer answer key after recording an independent attempt.

## 2. How to practice and record evidence

Start with the [module README](README.md) and consult the [module roadmap](roadmap-Computational-Thinking-and-Program-Design.md) when available. Review the owning lesson before a guided attempt, then close worked examples for independent work. Do not ask AI to solve, rewrite, or debug the independent attempt. After recording your own evidence, use feedback to identify the gap and attempt a fresh variant unaided.

For any computational task:

1. Restate the requirement and identify unresolved assumptions. If a task deliberately leaves policy open, state and justify your chosen policy rather than silently inventing one.
2. Specify the input domain, units, output and failure behavior. Preserve given rules, including equality at thresholds.
3. Record expected results **before** writing or executing pseudocode. Use arithmetic, the specification, or a separate manual derivation; do not copy results from the algorithm being tested.
4. Design or trace the algorithm. Observe the initial state, each relevant decision and the final state, including the final false loop guard.
5. Compare the actual manual or executable result against the independent expectation. Record mismatches, first divergence, hypotheses and justified corrections. Never change a correct expectation to match a defect.
6. Add a normal and relevant boundary/negative case, and a fresh variation when requested. For a conceptual question, use a concrete example rather than forcing an artificial invalid input.
7. Record whether evidence is a paper simulation or actual Python execution. For optional execution, retain the code, interpreter version, input and output. Never run a deliberately nonterminating loop; reason about it on paper.

Use the following blank record for each applicable question. Leave unobserved values blank until you actually simulate or run the algorithm.

| Question ID | Requirement / assumption | Input | Expected (before execution) | Observed | Match? | Cause / next action |
|---|---|---|---|---|---|---|
| | | | | | | |

For a trace, add columns for the actual state variables and a decision or loop guard. For a debugging question retain the original trace and a separate repaired trace; distinguish the failing input from the underlying defect. For a design question provide the decision table, pseudocode, labelled flowchart, and correctness argument where relevant.

**Notation:** In pseudocode, `←` means assignment, `=` means mathematical equality, `AND` means both conditions hold, `length` counts elements, indices start at zero, `DIV` means integer floor division (all its operands in monetary tasks are nonnegative), and `RETURN` ends the current operation. `None` is an absent value, not zero. Python snippets use Python syntax (`=`, `==`, `//`, `and`). Exact integer excludes Boolean, float and text; exact list excludes tuples. Treat these as conceptual type checks on paper. A list stays unchanged unless mutation is explicitly permitted. Unless otherwise stated, tasks use local deterministic computation with no external effects. When a task specifies a rejection status without a numeric result, use that status with absent numeric fields, not a fabricated zero.

## 3. Competency and lesson navigation

The C identifiers below correspond to the competency identifiers in the completion gate, not to new curriculum categories. The A, B and C question IDs use the study position (not the original filename number).

| Competency | Owning lesson | Practice IDs |
|---|---|---|
| C01 | [Algorithms, programs and data](SC01-Computation-Expressions-and-Control-Basics/01-algorithms-programs-and-data.md) | A01a–b, B01a–b, C01a–b |
| C02 | [Values, expressions, statements and variables](SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md) | A02a–b, B02a–b, C02a–b |
| C03 | [Input, process and output](SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md) | A03a–b, B03a–b, C03a–b |
| C04 | [Sequence, selection, iteration and abstraction](SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md) | A04a–b, B04a–b, C04a–b |
| C05 | [Problem decomposition](SC02-Problem-Decomposition-State-and-Program-Modelling/05-problem-decomposition.md) | A05a–b, B05a–b, C05a–b |
| C06 | [Pseudocode, flowcharts and dry runs](SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md) | A06a–b, B06a–b, C06a–b |
| C07 | [State and state modelling](SC02-Problem-Decomposition-State-and-Program-Modelling/08-state-and-state-modelling.md) | A07a–b, B07a–b, C07a–b |
| C08 | [Preconditions, postconditions and edge cases](SC03-Requirements-Correctness-and-Debugging/06-preconditions-postconditions-and-edge-cases.md) | A08a–b, B08a–b, C08a–b |
| C09 | [Requirements, constraints and test cases before coding](SC03-Requirements-Correctness-and-Debugging/09-requirements-constraints-and-test-cases-before-coding.md) | A09a–b, B09a–b, C09a–b |
| C10 | [Loop invariants and basic correctness reasoning](SC03-Requirements-Correctness-and-Debugging/10-loop-invariants-and-basic-correctness-reasoning.md) | A10a–b, B10a–b, C10a–b |
| C11 | [Debugging by tracing and checking assumptions](SC03-Requirements-Correctness-and-Debugging/11-debugging-by-tracing-and-checking-assumptions.md) | A11a–b, B11a–b, C11a–b |

## 4. Pass A — Explain the mechanism (beginner)

Answer in your own words, with a small example and a reason. Where asked to compare, explain why the distinction changes engineering behavior.

### SC01 — Computation, expressions and control basics

- **A01a.** Distinguish data, an algorithm and a program using a procedure for determining the larger of two readings. Is a written procedure necessarily executable by a computer? Explain.
- **A01b.** Give two instruction sequences that solve the same small problem. Explain determinism, finiteness and why the expected result must be defined before comparing them.
- **A02a.** Classify `7`, `a + 2`, `a = 7` and `a == 7` in Python as values, expressions or statements (categories may overlap where appropriate, e.g. a literal is an expression). Explain the difference between assignment and equality comparison.
- **A02b.** Explain name binding using two integer variables. Why does assigning a new value to one name not automatically recompute an earlier arithmetic result assigned to another name?
- **A03a.** Describe input, process and output for a synthetic electricity-use calculation: multiply a nonnegative whole-number usage by a nonnegative integer tariff in paise. Identify types and units at every boundary.
- **A03b.** Distinguish an empty input, an invalid input and a valid zero result. Explain why formatting a numeric result should not be confused with calculating it.
- **A04a.** Define sequence, selection and iteration. Give a small example of each and explain how a loop stops.
- **A04b.** Explain abstraction using a named conversion operation. State its input/output contract, which detail it hides, and why abstraction is not a fourth control-flow statement.

### SC02 — Problem decomposition, state and program modelling

- **A05a.** Explain cohesion and coupling with a delivery quote split into validation, calculation and presentation. What makes a responsibility appropriately small rather than unnecessarily fragmented?
- **A05b.** Explain the difference between a decomposition tree and an execution dependency graph. Give an example where a correct component is invoked too early.
- **A06a.** Explain the purposes of pseudocode, flowcharts and dry runs. Describe the usual shapes for a start/end, process, decision and input/output; explain why arrows on a decision should be labelled.
- **A06b.** Explain why a trace should record the final false loop condition and why one successful trace does not prove the algorithm correct for every input.
- **A07a.** Define state, event, guard, transition and outcome using a ticket counter. Explain the difference between an invalid starting state and a rejected event in a valid state.
- **A07b.** Explain why a final stock count alone cannot establish whether every previous transition was permitted. Give an example of two distinct event histories that end at the same valid stock.

### SC03 — Requirements, correctness and debugging

- **A08a.** Distinguish preconditions, postconditions, invariants and validation. Give a caller obligation and a promised result for a bounded multiplication operation.
- **A08b.** Explain the difference between an endpoint, an unusual valid input and an invalid input. Why must an `assert` not be the only check enforcing an untrusted-input contract in Python?
- **A09a.** Distinguish functional requirements, quality requirements, constraints, assumptions and design decisions using a fictional delivery fee. Provide one measurable acceptance criterion.
- **A09b.** Explain a test oracle, independent expected results, boundary cases and regression testing. Why is copying actual output into a failing expected-result field dangerous?
- **A10a.** Define a loop invariant, loop guard and decreasing progress measure. Explain initialization, preservation and exit reasoning in your own words.
- **A10b.** Distinguish partial correctness and total correctness. Explain why a running sum of signed numbers cannot generally be used as a strictly decreasing nonnegative measure.
- **A11a.** Distinguish symptom, defect, triggering input and hypothesis. Explain what evidence would support a claim that a defect has been repaired rather than merely hidden.
- **A11b.** Explain first divergence, instrumentation and regression testing. Give an example of a bug that can be masked by a particular input and explain why broader testing is needed.

## 5. Pass B — Predict and trace (intermediate)

Record the specification-derived expectation before tracing. Python snippets are optional code-reading previews; equivalent pseudocode reasoning is sufficient. None of the snippets should be copied into a production system.

### SC01 — Computation, expressions and control basics

- **B01a.** For readings `[8, 3, 8]`, trace a procedure that starts with the first reading as the current maximum and compares the remaining readings in order. Record the current maximum after each comparison. Repeat for `[3]`; explain what contract is missing for an empty list.
- **B01b.** A packing procedure repeatedly subtracts 4 from a nonnegative count while at least 4 remain, counting full packs from zero. Trace counts 0, 4 and 11. Compare the final pack count and leftover with independently derived arithmetic expectations. State the stopping condition.
- **B02a.** Predict every printed line, then draw the bindings after each assignment:

```python
x = 6
y = x * 2
x = 4
z = y + x
print(x, y, z)
print(x == y)
```

- **B02b.** Read the following independent snippet. Predict its output; label the arithmetic and equality expressions, the assignments and the output statement. Explain why the assignment of `a` does not retroactively change `b`.

```python
a = 2
b = a + 5
a = a + 1
print(a, b, a == b)
```

### SC01 continued

- **B03a.** A two-price calculator accepts exactly two lines of 1–6 ASCII digits, each parsed to an integer 0–100000 paise inclusive. No signs, spaces or empty lines; leading zeros allowed. Extra or missing lines cause rejection. It outputs `Total: INR R.PP` with exactly two fractional digits. Trace the input lines `005` and `105`, then `0` and `0`, then an empty first line followed by `5`, then `abc` and `5`. Record acquisition, validation, arithmetic and presentation separately; rejected inputs produce no successful total.
- **B03b.** Predict the output of this calculation-only preview. State the assumed input contract and explain how an external text-validation step would differ from this snippet.

```python
first_paise = 199
second_paise = 6
total = first_paise + second_paise
print(f"Total: INR {total // 100}.{total % 100:02d}")
```

- **B04a.** A synthetic fee is 30 minor units for subtotals below 500, otherwise zero. Trace `499`, `500`, `501` under the assumption of valid nonnegative integer subtotals. Draw the two selection paths and the final amount (subtotal plus fee). Explain what would change if the fee waiver required a subtotal strictly greater than 500.
- **B04b.** Predict the output and trace the accumulator at each completed iteration, including the initial and exit boundaries. Identify the selection and iteration structures.

```python
count = 0
for value in [2, 7, 4, 7]:
    if value >= 5:
        count = count + 1
print(count)
```

### SC02 — Problem decomposition, state and program modelling

- **B05a.** A validator accepts exact integer quantities 0–20 and a calculator returns `(quantity, charge)` with charge = quantity × 40 minor units. A presenter expects that order. Trace valid input `3`, valid zero and invalid `-1` through all responsibilities. Describe which components execute and what they receive; invalid input produces a rejection message, not a numeric quote.
- **B05b.** The calculator returns `(tax, payable)` and the presenter expects `(payable, tax)`. A synthetic valid subtotal of 200 has tax 10 and payable 210. Trace the incorrect labels if the caller forwards the tuple unchanged. Identify which interface contract is violated and propose a discriminating test without changing the tax rule.
- **B06a.** Given valid exact integer age 0–120 and exact Boolean `registered`, eligibility requires age at least 18 and registration true. Validate both fields before testing eligibility. Trace `(17, True)`, `(18, True)`, `(20, False)`, `(17, "yes")`. Draw labelled arrows and record only decisions actually reached. Use `ELIGIBLE`, `INELIGIBLE` or `INVALID`.
- **B06b.** Trace this pseudocode on `[]`, `[9]` and `[2, 3, 4]`; assume a valid list of integers. Write the guard, index, value visited and accumulator at each boundary. Predict the final total independently.

```text
k ← 0
product ← 1
WHILE k < length(items)
    product ← product × items[k]
    k ← k + 1
RETURN product
```

### SC02 continued

- **B07a.** A ticket counter has capacity 8, initial stock 4 and permits sales and restocks with positive exact integer quantities while keeping stock within 0–8. `SELL q` subtracts q only if q ≤ stock; `RESTOCK q` adds q only if q ≤ 8 − stock; otherwise reject without change. Trace `SELL 3`, `SELL 2`, `RESTOCK 7`, `RESTOCK 1`, `SELL 0`, `SELL 8`. Record old state, guard, outcome and new state. Do not reset stock between events.
- **B07b.** A synthetic job begins `QUEUED`. `START` moves it to `RUNNING`; `REQUEST_REVIEW` moves `RUNNING` to `WAITING_REVIEW`; `APPROVE` moves `WAITING_REVIEW` to `COMPLETED`; `DENY` moves it to `FAILED`. `FAIL` is permitted only in `RUNNING` and moves to `FAILED`. All other events are rejected without state change. Trace `APPROVE`, `START`, `REQUEST_REVIEW`, `START`, `DENY`, `APPROVE`. Explain which outcomes are rejected and why the terminal state does not imply all prior events succeeded.

### SC03 — Requirements, correctness and debugging

- **B08a.** A line-total operation accepts exact integer quantity 0–30 and price 0–5000 minor units; validate quantity first, then price. Return `(OK, quantity × price)` or `(INVALID_QUANTITY, None)` / `(INVALID_PRICE, None)`. Predict and trace `(0, 400)`, `(1, 400)`, `(30, 5000)`, `(-1, 400)`, `(31, 400)`, `(True, 400)`, `(0, -1)`, `(-1, -1)`. Explain why the valid zero quantity does not waive price validation.
- **B08b.** Consider the deliberately unsafe demonstration below. Predict ordinary execution and execution with `-O` for the shown negative quantity; explain the validation defect. Do not treat this code as a valid implementation.

```python
quantity = -2
assert quantity >= 0
print(quantity * 50)
```

- **B09a.** A synthetic loyalty policy accepts exact integer subtotals from 0–50000, applies 20% to the entire subtotal at or above 2500, rounds the discount down to whole minor units, and returns status, discount, payable. Reject invalid input before arithmetic. Establish expected results for 2499, 2500, 2504, 2505, 50000, -1 and 50001. Then trace a decision table you derive. Keep the expected-result snapshot unchanged.
- **B09b.** A developer claims an algorithm satisfying B09a is correct because tests at 1000 and 5000 pass. Identify at least four untested behaviors, including a rounding-sensitive value; propose a distinguishing input for each. State why this is a test coverage problem rather than proof of a defect in the unobserved implementation.
- **B10a.** Trace an index-based sum loop for `[6, -4, 3]` and `[]`, starting with `k = 0`, `total = 0`, and adding `items[k]` then incrementing k while `k < n`. At each guard record k, n, total, independent prefix sum and n − k. Explain whether the invariant holds at every boundary.
- **B10b.** Consider a loop intended to sum all items but guarded by `k < n - 1` with otherwise correct initialization and updates. Trace `[2, 5, 9]` and `[]`. Determine whether the prefix invariant holds and whether the exit proves the intended result. Explain the distinction using the final guard.
- **B11a.** The intended result is the sum of every valid integer item. Predict the specification result first, then trace this defective snippet for `[9, 2, 4]`. Identify the earliest divergent state, not just the final output. Predict what changes when you replace the list with `[0, 2, 4]`.

```python
items = [9, 2, 4]
k = 1
total = 0
while k < len(items):
    total += items[k]
    k += 1
print(total)
```

- **B11b.** The following procedure should count every value at least 5. Trace it for `[6, 1, 7]` and then replace the list with `[1, 6]`; identify a masking case and the first divergence in a failing case. State an assumption you would test before proposing a repair.

```python
count = 0
for value in [6, 1, 7]:
    if value >= 5:
        count = 1
print(count)
```

## 6. Pass C — Independently design, implement or repair (advanced within Module 01)

Close the worked examples. For each design task, derive the expected results first, supply unambiguous pseudocode, and manually simulate at least one normal and one relevant boundary or rejection case. For a repair, preserve the defective version and its trace, then justify and verify a minimal correction. Translate to Python only if ready; no syntax-dependent pass criterion applies. The optional translation should preserve the exact contract, not change the problem to fit the code.

### SC01 — Computation, expressions and control basics

- **C01a.** Design a finite procedure to allocate 0–40 identical items into full groups of 6 and leftover items. Input must be an exact integer; reject other values. Return `(OK, groups, leftover)` or `(INVALID, None, None)`. First write expectations for 0, 5, 6, 7, 40 and -1. Develop a repeated-subtraction algorithm and a second approach using arithmetic. Compare their outputs and explain termination. Independently change group size to 8 and verify new cases.
- **C01b.** A proposed maximum-finding algorithm initializes the maximum to zero, then updates it for each larger item. Its intended input is a nonempty list of up to 10 signed integers between -20 and 20. Construct a counterexample; establish an empty-list rejection policy; design a correct procedure and show why it works with repeated maxima and entirely negative lists. Independently test a list of length one.
- **C02a.** A synthetic feature computation requires `adjusted = raw + offset` and `score = adjusted × weight`. Inputs are integers in -10–10. The offset is later changed; the specification requires recomputing both dependent values. Design an assignment sequence for raw 3, offset 2, weight 4, then offset -1. Trace names and values, identify an incorrect ordering that leaves a stale score, and test another valid input. No reactive binding or external framework is implied.
- **C02b.** Review the following optional Python preview. The intended output is whether the original `x` and `y` are equal, not a new value for x. Explain why the snippet is invalid Python, then repair it without changing either input. Verify equal and unequal pairs. You may use pseudocode rather than running it.

```text
# Intentionally invalid Python notation (do not execute as written)
x = 4
y = 7
if x = y:
    print("equal")
else:
    print("different")
```

- **C03a.** Design an IPO algorithm for a duration represented as exactly one nonempty line containing 1–5 ASCII digits with no whitespace or sign, parsed into an integer from 0 to 86400 seconds inclusive. Leading zeros are accepted. Return hours, remaining minutes and remaining seconds; reject invalid input with no numeric fields. Specify units and formatting, then test `0`, `59`, `60`, `3599`, `3600`, `86400`, `86401`, empty text and `-1`. Independently modify only the presentation to `HH:MM:SS`; demonstrate that the computation does not change.
- **C03b.** A quote system accepts two integer amounts in minor units, each 0–1000, and returns their exact sum. Its calculator returns a formatted string instead of an integer and the caller then attempts another addition. Diagnose the contract mismatch. Refactor the design into validation, numeric calculation and formatting. Test valid zero, both maximum amounts and a numeric string that should be rejected. Explain which responsibility changes if the result must later be returned as structured data rather than printed.
- **C04a.** Design a named fee operation for a fictional dispatch service: an exact integer weight 0–20 incurs fee 0 for weight 0, 50 for positive weight up to and including 5, otherwise 100 minor units. Invalid weights return `(INVALID, None)`. For a valid list of at most 5 weights, validate all before summing individual fees; a rejected list returns no sum. Show sequence, selection, iteration and abstraction; trace empty list, `[0, 5, 6]`, `[20]` and `[5, -1]`. Change one fee boundary independently and retest.
- **C04b.** A routine should count values strictly above 10. The proposed pseudocode increments the counter on every iteration, then checks the condition without using its result. Repair the order using a bounded list of up to 10 exact integers in 0–20 (assume valid input). Derive expected outcomes for empty list, `[9, 10, 11]`, all qualifying and none qualifying. Extract a named eligibility predicate and explain its contract. Rework the test set if eligibility becomes inclusive.

### SC02 — Problem decomposition, state and program modelling

- **C05a.** Design a quote for exact integer distance 0–100 km and exact Boolean `express`. Validate distance then express; base charge is distance × 3 minor units; express adds 20 only if distance is positive. Return `(OK, base, surcharge, payable)` or the appropriate field rejection status with three absent values. Split validation, calculation and presentation; show dependencies and compatible contracts. Trace `(0, True)`, `(5, False)`, `(5, True)`, `(101, True)`, `(5, 1)`. Change the presentation independently without modifying calculation.
- **C05b.** Review a proposed design that prints `SUCCESS` before validation, converts invalid input to zero, computes a fee inside the formatter, and repeats the same formula in the calculator. The intended contract accepts exact integer quantity 0–10, rejects invalid values, computes quantity × 7 and reports one outcome. Identify each design defect and its observable consequences. Produce a smaller cohesive design, test a valid zero and a negative quantity, and explain which responsibilities must not depend on presentation.
- **C06a.** A synthetic queue accepts a request when an exact integer size in 1–20 is at most the exact integer available capacity in 0–20. Validate size before capacity; return `INVALID_SIZE`, `INVALID_CAPACITY`, `ACCEPTED` or `REJECTED_CAPACITY`. Construct a decision table, pseudocode and fully labelled flowchart. Trace `(5, 5)`, `(6, 5)`, `(1, 0)`, `(0, 5)`, `(5, 21)`. Independently introduce a one-unit reserve policy and state how this affects capacity zero and equality.
- **C06b.** A flowchart for a validated list of up to 5 integers in 0–10 describes an accumulator starting at zero, adding each item and returning the total when the index reaches the list length. Its pseudocode forgets to increment the index. Show the inconsistency and a safe, bounded paper trace of the first two body executions for `[3, 4]`. Do not execute the defective loop. Repair the pseudocode, label the back edge and exit in the chart, and verify empty and two-item cases. Change the operation to count items equal to zero and reconstruct the trace.
- **C07a.** Model a reservation counter with `available` and `reserved`, initial state `(6, 0)` and invariant `available ≥ 0`, `reserved ≥ 0`, `available + reserved = 6`. `RESERVE q` transfers q from available to reserved; `RELEASE q` transfers q back. Require positive exact integer q; reject any event whose source lacks q units or whose name is unknown, leaving both fields unchanged. Define allowed states and transitions. Trace reserve 2, reserve 5, release 1, release 2, reserve 5 and an unknown event. Independently change capacity to 4 and initial state to `(4, 0)`; redesign boundary cases.
- **C07b.** Design a synthetic local review workflow with states `NEW`, `IN_REVIEW`, `APPROVED`, `REJECTED`. Only `SUBMIT` from NEW, `APPROVE` or `DENY` from IN_REVIEW are permitted; approved and rejected are terminal. Return next state and outcome; reject all other events without changing state. Draw a transition table and diagram; test a successful path, an out-of-order approval and an event after a terminal state. Independently add `RETURN_FOR_EDIT` from IN_REVIEW to NEW and test a resubmission path. This is not a production authorization mechanism.

### SC03 — Requirements, correctness and debugging

- **C08a.** Design a storage estimate using exact integer record count 0–50 and bytes per record 0–200. Validate count first; return `(OK, count × size)` or `(INVALID_COUNT, None)` / `(INVALID_SIZE, None)`. Specify public rejection behavior and the internal calculator's preconditions and postcondition. Test zero, one, maximum, -1, maximum+1, a Boolean, a missing value and a zero count with invalid size. Independently change the minimum allowed size to 1; rederive affected expectations before repair.
- **C08b.** Review this unsafe pseudocode: `ASSERT 0 ≤ count ≤ 50; RETURN count × size`. The required contract is C08a. Identify missing type and size checks, explicit rejection behavior and the risk of relying on an optional assertion. Write a public validation boundary and an internal calculation contract. Design a test that detects unwanted calculator invocation on invalid input and a positive control that detects a legitimate invocation. A paper call-path trace is sufficient.
- **C09a.** A stakeholder says: 'Give frequent customers a reward.' Identify at least six unresolved questions, then use this agreed synthetic policy for design: exact integer visit count 0–30, reward of 25 points per visit when count is at least 5, otherwise zero, no external state change. Return status and points; reject malformed or out-of-range counts. Write identified requirements, constraints, acceptance criteria and independently derived tests before pseudocode. Include equality, both endpoints, one invalid type and a rejection case. Change the threshold to 8; retain version-one evidence and update only affected expected results with justification.
- **C09b.** A test author sets `expected = calculate(input)` and compares that value to a second call to `calculate(input)` for a deterministic fee. The agreed rule is a fee of 15 for exact integer amounts 0–99 and zero for 100–1000; all other inputs rejected with absent fee. Construct a counterexample implementation that passes the circular test but violates the rule. Replace it with at least six independent expected outcomes covering both sides of the boundary, endpoints and rejection. Explain how a changed requirement differs from changing expectations to conceal a bug.
- **C10a.** Design a loop to count strictly negative measurements in a valid list of at most 8 exact integers in -10–10. Use an explicit index and counter. Specify the prefix-count invariant, bounds and decreasing measure, then justify initialization, preservation for either branch, exit and termination. Trace `[]`, `[0, -1, 2, -3]` and `[-5]`; include the final false guard. Independently change the predicate to nonpositive and update the invariant and tests.
- **C10b.** Design a loop calculating both total and count for items at least 4 in an already validated list of up to 8 exact integers in 0–10. Return both integers. Define two prefix invariants and index bounds, and demonstrate preservation in qualifying and nonqualifying branches. Trace `[]`, `[3, 4, 5]`, `[0, 0]` and `[10]`. Construct a counterexample to the claim that `total ≥ 0` alone proves correct aggregation. Explain why the progress measure must decrease even when neither accumulator changes.
- **C11a.** The intended algorithm sums every value in a valid list of at most 10 signed integers in -20–20. A faulty implementation starts `k = 0`, `total = 0`, but each loop body assigns `total = items[k]` rather than accumulating; it increments k correctly. Predict correct and faulty outcomes for `[3, 1, 4]`, `[5]`, `[]`, `[2, -2, 7]`. Locate the first divergent boundary, propose a minimal repair, and preserve a regression suite with a masking case and a new failing input. Explain why changing the guard is not a supported hypothesis unless evidence indicates it.
- **C11b.** A synthetic preprocessing operation should count readings greater than or equal to 8 in an already validated list of at most 8 integers in 0–10. A review shows the code uses `value > 8`. Construct the smallest nonempty counterexample, write the expected result before tracing, and identify the first incorrect decision. Repair the comparison, then verify values 7, 8, 9, empty list and a mixed list. Independently change the rule to greater than 9 and distinguish a deliberate policy change from a defect repair.

## 7. Pass D — Integrated practical challenges

Complete these after the three passes. They are additional practice, not the formal completion-gate tasks and not substitutes for the integrated project. Do not consult a complete solution during the initial attempt. For each, produce: a requirements summary, independent expected-result table, responsibility contracts, pseudocode, labelled flowchart, state trace, correctness and termination reasoning, comparison of expected and observed outcomes, one counterexample to a plausible defective design, and one fresh variation. Where a task uses a loop, include an appropriate invariant. If no loop is needed, explain why. The following rules are deliberately separate from the discount project policy and the completion-gate data-quality assessment.

### D01 — Handwritten business-rule trace (mandatory module practice challenge)

A fictional courier computes a handling fee from an exact integer parcel subtotal 0–20000 minor units. Fee is 0 at subtotal 0, 80 for positive subtotals below 1200, and 30 at or above 1200. Return `(OK, fee, payable)` with payable = subtotal + fee, or `(INVALID_SUBTOTAL, None, None)`. No transaction occurs. The rule applies to the entire parcel subtotal once, not to each item.

- Prepare independent results for 0, 1, 1199, 1200, 1201, 20000, 20001, -1, `True`, and `"1200"`.
- Construct a handwritten decision table and trace all paths, including the exact threshold and one invalid input. Record the initial values and final returned outcome.
- Review the claim that a two-branch design checking only the threshold is enough. Construct a counterexample or justify the claim against the full specification.
- Independently change the reduced-fee threshold to 1600. Add an input that distinguishes the old and new rules and rerun unaffected boundary cases.
- Save the paper result for translation into Python after Modules 02–03. If you already translate now, compare it to your paper evidence rather than replacing that evidence.

### D02 — Bounded batch summary

Accept an exact list of at most 6 exact integer measurements, each in -5–5. Validate container/length first, then every item in order. Reject with `(INVALID_LIST, None, None)` or `(INVALID_ITEM, None, None)`; do not aggregate rejected lists. On success return `(OK, negative_count, negative_sum)` for strictly negative values. Empty list is valid. Preserve the input.

Use `[]`, `[0]`, `[-5, 0, 5]`, `[-1, -2, 3]`, six values of -5, seven zeros, `[1, -6]`, `[False]`, `None` and `(1, 2)`. Explain the correctness of both prefix accumulators and why input validity precedes aggregation. Construct a defect that counts negative values correctly but adds all values; find a counterexample and a masking case. Independently change the predicate to strictly positive, update the invariant and create two new cases.

### D03 — Local inventory transition audit

Capacity 12, initial stock 7. `SELL` and `RESTOCK` accept positive exact integer quantities and may not leave the domain 0–12. `CHECK` accepts exact integer quantity 0 and returns the unchanged state. Unknown names and invalid quantities are rejected. If both name and quantity are invalid, reject the event name first. An invalid starting state is a separate model error, not a valid state transition. Return the next state and a reasoned outcome for valid starting states.

Trace the sequential events `SELL 5`, `SELL 3`, `CHECK 0`, `RESTOCK 10`, `RESTOCK 1`, `SELL 12`, `CHECK 1`, `DELETE -1`. Specify exact status labels before the trace. Establish the state invariant and show how rejected events preserve it. Construct a counterexample to a caller that discards the returned next state. Then independently change capacity to 8 and choose a valid starting state, documenting the revised constraints and a new event sequence.

### D04 — Review a faulty pricing rule

A fixed packing fee is 25 minor units for exact integer quantities 1–9 and zero for quantities 10–50. Quantity 0 is valid with fee zero. Outside 0–50 or wrong types must return `(INVALID_QUANTITY, None)`; successful output is `(OK, fee)`. A proposed algorithm checks only `q < 10`, returns fee 25 when true and zero otherwise, without validation.

Identify missing behavior, establish independent expectations for -1, 0, 1, 9, 10, 50, 51, `False` and `"5"`, then trace the defective decisions on paper. Do not attempt numeric comparison of unvalidated incompatible objects in an actual program. Repair the design and rerun the same cases. Distinguish a wrong comparison from missing validation. Independently add a second tier (fee 10 for quantities 10–19, zero for 20–50 and 0); derive new boundary tests before modifying the design.

### D05 — Simulated inference admission rule

This is a synthetic decision exercise, not an actual service or model security policy. Inputs: exact integer estimated tokens 1–8000, exact integer remaining budget 0–8000 (in token units, not currency), exact Boolean `approved`. Validate in the stated order. Return `INVALID_TOKENS`, `INVALID_BUDGET` or `INVALID_APPROVAL` for the first invalid field. For valid inputs, return `DENIED_REVIEW` if approval is false, otherwise `DENIED_BUDGET` if the estimate exceeds budget, otherwise `ADMITTED`. This task neither invokes a model nor consumes budget.

Trace `(100, 100, True)`, `(101, 100, True)`, `(101, 100, False)`, `(1, 0, True)`, `(8000, 8000, True)`, `(0, 0, False)`, `(1, -1, False)`, `(1, 1, 1)`. Derive acceptance cases and review why authorization and budget checks are separate responsibilities. Construct an implementation defect caused by testing the budget before approval; distinguish wrong rejection status from a correct admit/deny Boolean. Independently add a 10-token reserve for valid approved requests, specify behavior when the budget is below 10, and retest.

### D06 — Fresh variant and technical defense

Choose a new domain (e.g. library lending, bounded package counting, synthetic event classification) that you have not used in an earlier answer. Write a complete finite specification with at least one inclusive boundary, one explicit invalid-input rule, and at least one state transition or loop. Record eight or more independent expected cases, including a normal case, both boundary sides, an invalid case and a counterexample to a plausible defect. Design and simulate your algorithm, identify the earliest divergence if a prediction is wrong, and preserve the correction and regression evidence. Change one assumption and solve the revised problem without AI or worked solutions. Ask a reviewer to select an additional input only after you have committed the initial expectations. Explain the result and limits of your algorithm in your own words.

## 8. Review, remediation and engineering readiness

This bank includes 66 lesson-linked questions (22 per pass) and six integrated challenges. Subparts provide additional practice; they do not represent separate scored questions. Use the following review criteria for each applicable question, not a compensatory grade or a new formal pass threshold.

| Criterion | Evidence expected | If missing or incorrect |
|---|---|---|
| Mechanism | Accurate explanation with a concrete example | Review owning lesson and explain a fresh example |
| Contract | Defined input domain, units, outcome and failure behavior | Revisit C03 or C08 |
| Design | Coherent responsibility contracts and labelled execution paths | Revisit C04–C06 |
| State | Correct initial, intermediate and final values; transition guards | Revisit C02, C06–C07 |
| Independent expectation | Prediction saved before execution | Revisit C09; prepare new cases independently |
| Correctness | Invariant where applicable, exit reasoning and termination | Revisit C10 |
| Debugging | Counterexample, first divergence, justified correction and regression | Revisit C11 |
| Independence | New variant solved and defended without copying | Repeat a fresh task without AI |
| Evidence integrity | Actual observation identified as paper or executable | Repeat honestly and record provenance |

Keep a gap register:

| Question ID | Competency | Attempt status | Misconception / first divergence | Revision action | Fresh reassessment evidence |
|---|---|---|---|---|---|
| | | Not attempted | | | |

Use statuses `Not attempted`, `Needs revision`, `Ready for review`, or `Reviewed`. A reviewer must check the explanation and observations; a checked box alone is not mastery. If a prediction was wrong, explain whether the error was in arithmetic, the requirement interpretation, the trace, or the implementation. Do not overwrite evidence of the original failure. If you cannot produce a counterexample to a proposed defect, examine whether the test is discriminating, whether the defect is reachable, and whether the specification actually rules out the behavior.

For the next independent attempt, select a question in the same competency with different inputs or a different predicate rather than memorizing the prior answer. For example, use a nonzero first element when checking a skipped-first-item bug, but invent the actual values yourself. Distinguish structural reasoning about all permitted inputs from empirical evidence from particular cases. Avoid premature optimization: a shorter or faster algorithm that violates the contract is not an acceptable repair.

## 9. Shared standards and safe practice

Apply the existing [shared standards index](../../00-Shared_Standards_and_Templates/README.md), [lesson template](../../00-Shared_Standards_and_Templates/lesson-template.md), [coding exercise template](../../00-Shared_Standards_and_Templates/coding-exercise-template.md), [test plan and edge case template](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md), [code review checklist](../../00-Shared_Standards_and_Templates/code-review-checklist.md), [security and data handling checklist](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md), [architecture decision record template](../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md), [project README template](../../00-Shared_Standards_and_Templates/project-readme-template.md), and [completion evidence template](../../00-Shared_Standards_and_Templates/completion-evidence-template.md) as appropriate once their approved versions are available. If a template is not available, record the blocker rather than inventing approval or its contents.

Review the [AI-assisted coding verification rules](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md) and [project acceptance and evidence standard](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md). Do not submit credentials, private data or real operational state. Use synthetic inputs and bounded execution. Do not use `assert` as sole required validation. Read optional Python examples locally; do not install packages for this module. Deliberately nonterminating or invalid-syntax examples are paper-only. Never label an unexecuted result as observed output.

## 10. Handoff to project and completion gate

Use [Projects/README.md](Projects/README.md) and the [integrated project brief](Projects/01-trace-and-test-a-small-business-rule-algorithm.md) after revising the lesson competencies. Preserve the project's distinct DISCOUNT-V1 threshold of 1,000 minor units and its V2 threshold of 1,500; D01–D06 are separate synthetic specifications. The project requires its own 22 reference cases, at least three independently designed cases, two defect investigations, evidence E01–E09 and acceptance A01–A10. Practice evidence may support competency review but cannot replace project acceptance.

Use the [completion gate](completion-gate.md) for the actual exit decision. All its competency requirements, independent tasks, project acceptance, technical defense and reviewer decision remain mandatory. The question bank does not reproduce the gate's complete answers or its assessment solution, and it does not change its M01–M09 criteria. If an assessment reveals a gap, return to the relevant lesson and a fresh practice variant, then follow the gate's reassessment protocol.

After the formal gate and applicable progression prerequisites are satisfied, proceed to Module 02; revisit optional Python translations after the relevant syntax and iteration lessons. The module roadmap remains scheduled for subsequent design or preservation review. No additional curriculum files or directories are established by this practice bank. Its creation does not establish learner mastery or formal module freeze.
