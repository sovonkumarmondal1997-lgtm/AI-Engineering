# 11 — Debugging by Tracing and Checking Assumptions

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC03-Requirements-Correctness-and-Debugging/`  
**Level:** Beginner → foundational engineering debugging  
**Suggested study time:** 150–210 minutes, plus independent practice and remediation

## 1. Purpose and learning outcomes

A program receives `[1250, 750, 500]` and prints `1250`. It finishes normally. The numbers are all valid. No exception is raised. Yet the required result is `2500`. How can you identify precisely which instruction caused the error, rather than changing several lines until the example happens to pass?

Debugging is the disciplined process of investigating unexpected behavior, identifying its cause, correcting that cause, and verifying the correction. It is not random editing. A developer needs evidence about what was expected, what actually happened, and where the execution first departed from the intended behavior. This applies to small Python programs, data transformations, business-rule engines, and AI systems that use preprocessing and postprocessing stages.

This final technical lesson of Module 01 combines the preceding ten lessons. You already have the conceptual tools: input–process–output, decomposition, pseudocode, dry runs, state, contracts, requirements, test cases and invariants. Here you apply them to a defect that skips the first list element, then investigate related defects independently. The example remains deliberately small, local, deterministic and free of external dependencies.

By the end, you should be able to:

- Distinguish a symptom, defect, triggering input, failure and evidence-supported cause.
- Distinguish syntax errors, runtime exceptions and incorrect behavior with normal completion.
- Reproduce a failure under recorded conditions and establish an independent expected result.
- Write expected and observed state traces at matched execution boundaries.
- Locate the first divergence and inspect the instructions responsible for that state.
- Test assumptions about input validity, indexing, initialization, accumulation, guard evaluation, progress and output.
- Form a falsifiable hypothesis, select a diagnostic input and use evidence to confirm or reject it.
- Correct a skipped-first-item defect with a minimal change and rerun the original and regression cases.
- Explain why a passing example can conceal a defect and why changing expected results to match faulty code is not a legitimate fix.
- Verify rejection behavior and preservation of inputs, and explain the difference between output correctness and state correctness.
- Perform an independent variation and defend the cause, repair and limitations without AI assistance.
- Transfer the method to data pipelines and model preprocessing without prematurely introducing production debugging tools.

## 2. Prerequisites and study methodology

Review these lessons in the original study sequence:

- [Values, expressions, statements, and variables](../SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md).
- [Sequence, selection, iteration, and abstraction](../SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md).
- [Problem decomposition](../SC02-Problem-Decomposition-State-and-Program-Modelling/05-problem-decomposition.md).
- [Pseudocode, flowcharts, and dry runs](../SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md).
- [State and state modelling](../SC02-Problem-Decomposition-State-and-Program-Modelling/08-state-and-state-modelling.md).
- [Preconditions, postconditions, and edge cases](06-preconditions-postconditions-and-edge-cases.md).
- [Requirements, constraints, and test cases before coding](09-requirements-constraints-and-test-cases-before-coding.md).
- [Loop invariants and basic correctness reasoning](10-loop-invariants-and-basic-correctness-reasoning.md).

Basic arithmetic, comparisons and the conceptual meaning of a list index are sufficient. Python functions, tuples, `while`, `for` and diagnostic printing appear as guided previews; their full syntax and semantics are taught in later modules. You do not need a debugger, external package, GPU, database or cloud account.

### 2.1 Readiness diagnostic

Cover the answer column and answer aloud first.

| Question | Self-check |
|---|---|
| What is the first valid index in a nonempty Python list? | 0. |
| What is the number of items in `[4, 7, 2]`? | 3. |
| What is the sum before processing any items? | 0. |
| Does an empty list contain an item at index 0? | No. |
| What should `k` mean at a prefix-sum loop boundary? | Number of processed items, and the next index if one exists. |
| What should happen when the guard `k < n` is false? | Exit the loop without executing its body. |
| Does a successful zero result mean input rejection? | No. The output contract distinguishes them. |
| Can a program finish without an exception and still be wrong? | Yes. Its observed behavior can violate the specification. |

If you cannot explain these, revisit the corresponding lesson and trace a smaller example before advancing. Do not rely on memorizing the correct initialization line alone.

### 2.2 Study workflow and environment

Use paper first. Record `python --version` (or `python3 --version`) in a disposable local scratch workspace. The instructional baseline is Python 3.12 or a compatible later Python 3 interpreter. A suggested scratch filename is `debug_total_practice.py`; it is not an additional required curriculum file. Use only synthetic inputs. Do not overwrite existing project files, install unknown packages, connect to production services, expose credentials, or execute unbounded defective loops.

Your workflow is: specify → predict → reproduce → trace → locate divergence → check assumptions → hypothesize → discriminate → repair → rerun → document → vary independently. All sample outputs here are expected observations for you to verify, not claims that you have personally executed them. Keep actual evidence separately.

## 3. What debugging means in engineering

### 3.1 Symptom, defect, failure and cause

A symptom is an observable indication that something may be wrong. A failure is a deviation from a specified behavior under particular execution conditions. A defect is a flaw in the implementation, specification or other relevant artifact that can contribute to a failure. A triggering input is a case that exposes the defect. A cause is an explanation supported by evidence linking the defect to the observed failure.

| Term | Example |
|---|---|
| Intended behavior | Add every integer in `[1250, 750, 500]` once. |
| Observed behavior | Return 1250. |
| Failure | Expected 2500 but received 1250. |
| Triggering input | The three-item list above. |
| Defect | Start the index at 1 instead of 0 while the total is zero. |
| Causal explanation | The first iteration starts at the second element, so the first element is never added. |
| Repair | Initialize the index to 0 and leave the existing correct guard and body unchanged. |
| Regression evidence | Original failure passes after repair, along with unchanged boundary and rejection tests. |

These are distinct. The observed error of 1250 does not alone establish a skipped element; several defects could produce that number. The trace provides the connection. Also distinguish the immediate code defect from deeper organizational causes, such as a missing review or ambiguous requirement. Do not claim a deeper root cause without evidence. This lesson establishes the direct computational cause only.

### 3.2 Error categories

| Category | Example | Initial diagnostic |
|---|---|---|
| Syntax error | Missing colon after a `while` condition | Read the parser message and inspect nearby syntax. |
| Runtime exception | Accessing index 3 in a three-item list | Read the exception type, traceback and actual index. |
| Logical error | Returning a total that omits a valid item | Compare results and trace states against the requirements. |
| Contract violation | Treating a rejected input as successful zero | Inspect complete status/result and caller assumptions. |
| Nontermination | Forgetting to advance an index in a true loop | Reason about the progress measure; do not execute an unbounded loop. |

An exception is not automatically a defect: intentionally raising an exception may be part of a correct interface. Likewise an `OK` status is not proof of correctness. The contract determines whether behavior is acceptable. Python's error location is an observation, not necessarily the exact source of a defect; for example a malformed earlier line can make a later token impossible to parse.

### 3.3 Debugging versus testing and verification

Testing exposes differences between observed and expected behavior. Debugging investigates the differences and repairs their causes. Verification checks whether the implementation satisfies the defined requirements, using suitable evidence such as tests, traces and reasoning. They reinforce one another, but passing one test does not establish every requirement.

A test failure might also be due to an incorrect test expectation. Establish the requirement before deciding what should change. If the business requirement is changed legitimately, version the changed specification and test expectations. Do not disguise a code defect as a policy change.

### 3.4 Avoid random edits

Suppose you see an incorrect total and decide to change the initial index, the guard, the addition expression, and the returned value simultaneously. A subsequent correct output does not tell you which change mattered, whether other defects were introduced, or whether the changes cancel one another. You have destroyed the comparison with the earlier execution.

Instead, preserve the failing input and original implementation, record the hypothesis, make one controlled change when possible, and verify its effect. Some real defects require coordinated changes across multiple components; minimal change means the smallest coherent correction justified by the cause, not necessarily a single line.

## 4. A repeatable evidence-driven debugging procedure

### 4.1 Establish an independent expectation

Before running a suspect program, derive the expected result from its agreed specification. For ordinary integer summation, you can calculate `1250 + 750 + 500 = 2500` on paper. This expectation does not depend on reading the suspect implementation. If the program returns a status/result pair, predict both fields, not only the number.

Record the input representation, units, expected output, state assumptions and any relevant limits. Do not quietly replace a list containing strings with integers just to make the code work. If text conversion is required, it belongs at a separate documented boundary.

### 4.2 Reproduce and minimize

A reproducible failure is one that can be observed again under identified conditions. Save a synthetic copy of the triggering input, actual code version or snippet, invocation and interpreter version. In this local deterministic example, repeating the same call with the same valid data should produce the same observed result.

Minimization means finding a smaller case that still demonstrates the same relevant defect. The three-item failure can be reduced to `[7]`, whose correct sum is 7 and faulty sum is 0. An empty list is smaller but does not expose the missing-first-item error through the final result. `[0]` also hides the error numerically. A minimal failure is not necessarily the only valuable test; keep the original too.

### 4.3 Match the program points

A trace is an ordered record of computational state and decisions. Select comparable semantic boundaries before collecting observations: after initialization, before each guard, after the completed body and at return. A trace from the middle of a loop body cannot be compared directly with a boundary invariant that only applies after the entire body completes.

Use a table containing the event or program point, expected state, observed state, decision and evidence. For a `while` loop, include the final false guard. Label the expected trace as a prediction until you obtain observations from the actual implementation. When an implementation performs a different number of iterations, do not force an invalid one-to-one alignment; compare corresponding semantic boundaries or identify the first point at which the executions diverge.

### 4.4 Locate the first divergence

The first divergence is the earliest observed program point where the actual state or decision differs from the specified or independently designed expected state. It is a starting point for investigation, not automatic proof of the ultimate cause. If tracing starts late, earlier defects may be missed. If the expected state is over-specified, a correct alternative algorithm can appear different; compare the same design or the relevant contract, not arbitrary internal implementation choices.

For our reference algorithm the expected initialized state is `(k=0, total=0)`. The defective algorithm starts at `(k=1, total=0)`. The earliest divergence is already present before the guard is evaluated. There is no need to first change the addition or output statement.

### 4.5 Check assumptions explicitly

| Assumption | Diagnostic question | Evidence to collect |
|---|---|---|
| Input domain | Is the supplied object a valid list of integers? | Type, length and permitted value checks. |
| Index convention | Does indexing begin at zero? | First valid index and actual initialized value. |
| Accumulator meaning | Does total include exactly the processed prefix? | Prefix sum at matched boundaries. |
| Guard | Does the loop run while a valid next item exists? | Current index, length and guard result. |
| Progress | Does every iteration advance exactly one index? | Consecutive boundary indices. |
| Input stability | Is the sequence unchanged during processing? | Before/after values and length. |
| Result contract | Is the return value complete and correctly ordered? | Status, exact result type and value. |

Do not assume that every plausible cause is present. Use these questions to eliminate candidates. For example, the first observed incorrect state happens before any addition, so a wrong addition expression cannot explain that initial divergence.

### 4.6 Make a falsifiable hypothesis

A hypothesis is a candidate explanation with a prediction that can be checked. For this defect: “If initialization skips the first item, then on every nonempty valid list the actual total will equal the sum of items starting at index 1. A nonzero first item will expose a difference equal to that first value.” This prediction can be falsified by an appropriate test. A statement such as “Python is broken” is too vague to guide a useful investigation.

Choose a discriminating input. `[7]` separates skipping the first item from a correct sum. `[0, 7]` checks whether a passing result could conceal the defect. `[-7, 2]` shows that an omitted negative value can make the faulty total larger rather than smaller.

### 4.7 Repair, retest and document

Change the cause rather than patching a particular symptom. Hardcoding `2500` or adding a constant `1250` would make one example pass but violates general summation. Changing the expected result to 1250 would invalidate the requirement. Instead repair the initialization and rerun the same tests plus boundary, negative and independent cases. Document what was changed, why, and what remains unverified.

```text
SPECIFY → PREDICT → REPRODUCE
                       ↓
                 TRACE STATES
                       ↓
             FIRST DIVERGENCE
                       ↓
             CHECK ASSUMPTIONS
                       ↓
             TEST A HYPOTHESIS
                       ↓
          Cause supported by evidence?
             No: refine and trace again
             Yes: repair the cause
                       ↓
              RERUN REGRESSIONS
                       ↓
             RECORD THE EVIDENCE
```

## 5. Traces and invariants as debugging tools

### 5.1 Use the previous lesson's invariant

For the ordinary prefix-sum loop, at each guard boundary we expect:

```text
0 <= k <= n
total = sum of items at indices 0 through k-1
n and items remain unchanged
```

The sum of an empty prefix is zero. The remaining-item count `n - k` decreases by one after each completed correct iteration. The invariant and progress measure serve different purposes. A changing total is not a reliable measure of progress: negative values may decrease it and zeros may leave it unchanged.

A violated invariant localizes a problem to initialization or the most recently completed transition, provided the earlier boundary was verified. A preserved invariant does not guarantee that the final postcondition follows. An incorrect guard may stop prematurely while preserving the prefix relation. Always inspect the exit condition too.

### 5.2 Why a zero-first input can hide a defect

For `[0, 7]`, starting at `k = 1` and `total = 0` accidentally satisfies the numeric prefix relationship at initialization because the first element is zero. The final sum also happens to be correct. Yet the stated initialization requirement `k = 0` is violated and the first item was not visited by this implementation.

The lesson is not that every algorithm must visit a zero if its specification only requires a sum. Rather, the specified reference loop processes every item in order, and the faulty initialization is incorrect over the general input domain. An equivalent alternative algorithm could legitimately skip known zeros if it established that fact and preserved its contract. Here the code skips an item without checking its value.

For an empty list, starting at `k = 1` violates `k <= n`, although no item is accessed and the final total is zero. This demonstrates why normal completion and correct output on one case can coexist with a state defect.

### 5.3 Observe without changing the behavior being studied

Diagnostic printing exposes selected local state. It should not change the values, order or control flow used by the calculation. Printing can affect timing and output, so diagnostic versions must be distinguished from production interfaces. In this local example there is no concurrency or timing dependency; printing only adds diagnostic output. Do not treat a separately rewritten diagnostic algorithm as evidence about the original unless you have checked the correspondence.

A debugger can pause and inspect state, but the conceptual process remains the same. Detailed breakpoint tools and interactive debugging are downstream topics. You can complete this entire exercise with paper traces and a few local `print()` calls. In later systems, logs and traces may contain sensitive data; select minimal synthetic or redacted observations instead of recording full customer records or secrets.

## 6. Worked case study — a faulty total that skips the first item

### 6.1 Specification and rejection policy

Carry forward the bounded measurement-sum contract of the preceding lesson. This is a synthetic local computation, not a real payment or measurement service.

| ID | Requirement |
|---|---|
| R1 | Accept exact built-in lists with 0–100 items inclusive. |
| R2 | Each item must be an exact built-in integer in the inclusive range -100000 through 100000. Booleans are not permitted. |
| R3 | For valid inputs return `("OK", total)` where total is the exact integer sum of all items; empty sum is zero. |
| R4 | Return `("INVALID_LIST", None)` for invalid list type or length, before item validation. |
| R5 | Return `("INVALID_ITEM", None)` for an invalid item in a permitted list. Reject before calculation. |
| R6 | Do not change the input list or perform external side effects. The private calculation assumes validated inputs and no concurrent mutation. |
| R7 | The reference algorithm initializes `k = 0`, accumulates each item once in index order and terminates at `k = n`. |

The public function accepts a Python object and returns the status/result pair; the private calculator assumes validation already occurred. Missing a required positional argument causes Python call-time `TypeError`, outside the explicit input-object status contract. No implicit conversion or clamping is allowed. The maximum absolute total is `100 * 100000 = 10000000`.

### 6.2 Expected cases before implementation

Write the following results independently before inspecting or executing the faulty algorithm. The normal, empty, single, zero-first, signed and extreme cases are needed because different defects can hide on different data. An exact type check is included later because Python regards `True == 1` and `1.0 == 1` as true; numerical equality alone does not establish the specified type.

| ID | Input | Expected result | Purpose |
|---|---|---|---|
| T01 | `[1250, 750, 500]` | `("OK", 2500)` | Original failure |
| T02 | `[]` | `("OK", 0)` | Empty boundary |
| T03 | `[7]` | `("OK", 7)` | Single nonzero item |
| T04 | `[0, 7]` | `("OK", 7)` | Masked defect |
| T05 | `[-7, 2]` | `("OK", -5)` | Negative first item |
| T06 | `[4, -7, 2]` | `("OK", -1)` | Signed aggregation |
| T07 | `[0, 0, 0]` | `("OK", 0)` | All zero |
| T08 | `[5, 5, 5]` | `("OK", 15)` | Repeated values |
| T09 | `[-100000, 100000]` | `("OK", 0)` | Extreme cancellation |
| T10 | `[100000] * 100` | `("OK", 10000000)` | Max count and value |
| T11 | `[-100000] * 100` | `("OK", -10000000)` | Max negative magnitude |
| T12 | `[0]` | `("OK", 0)` | Single masked item |
| T13 | `None` | `("INVALID_LIST", None)` | Missing value |
| T14 | `"1250"` | `("INVALID_LIST", None)` | Wrong container |
| T15 | `(1, 2)` | `("INVALID_LIST", None)` | Wrong collection |
| T16 | `[0] * 101` | `("INVALID_LIST", None)` | Excess count |
| T17 | `[True]` | `("INVALID_ITEM", None)` | Boolean |
| T18 | `[1.0]` | `("INVALID_ITEM", None)` | Float |
| T19 | `[100001]` | `("INVALID_ITEM", None)` | Upper violation |
| T20 | `[-100001]` | `("INVALID_ITEM", None)` | Lower violation |
| T21 | `["2"]` | `("INVALID_ITEM", None)` | Numeric text |
| T22 | `[1, None]` | `("INVALID_ITEM", None)` | Mixed valid and missing |
| T23 | `[[1]]` | `("INVALID_ITEM", None)` | Nested list |
| T24 | `[None] * 101` | `("INVALID_LIST", None)` | Rejection precedence |

### 6.3 Intended pseudocode

```text
FUNCTION SUM_VALID_ITEMS(items):
    n ← LENGTH(items)
    k ← 0
    total ← 0
    WHILE k < n:
        total ← total + items[k]
        k ← k + 1
    RETURN total

FUNCTION SUM_MEASUREMENTS(items):
    IF items is not an exact list:
        RETURN INVALID_LIST, NONE
    IF LENGTH(items) > 100:
        RETURN INVALID_LIST, NONE
    FOR EACH item IN items:
        IF item is not an exact integer:
            RETURN INVALID_ITEM, NONE
        IF item < -100000 OR item > 100000:
            RETURN INVALID_ITEM, NONE
    RETURN OK, SUM_VALID_ITEMS(items)
```

The type check precedes arithmetic and comparisons, preventing invalid values from reaching the calculation. The validation loop and aggregation loop are distinct responsibilities. The public function returns immediately on rejection. Valid zero is not equivalent to `NONE`.

### 6.4 Faulty pseudocode — predict before execution

```text
FUNCTION FAULTY_SUM_VALID_ITEMS(items):
    n ← LENGTH(items)
    k ← 1
    total ← 0
    WHILE k < n:
        total ← total + items[k]
        k ← k + 1
    RETURN total
```

Before looking at the tables, predict the result for T01, T02, T03, T04 and T05. Write down the first item visited, number of body executions and final index. Do not fix the algorithm yet.

### 6.5 Expected and predicted faulty traces

For `[1250, 750, 500]`, the intended algorithm has these boundary states:

| Boundary | k | total | Guard `k < 3` | Next item | Prefix relation |
|---|---:|---:|---|---|---|
| Initialized | 0 | 0 | True | 1250 | Holds |
| After 1 body | 1 | 1250 | True | 750 | Holds |
| After 2 bodies | 2 | 2000 | True | 500 | Holds |
| After 3 bodies | 3 | 2500 | False | None | Holds |

The faulty algorithm predicts:

| Boundary | k | total | Guard `k < 3` | Next item | Prefix relation |
|---|---:|---:|---|---|---|
| Initialized | 1 | 0 | True | 750 | Fails: first item missing |
| After 1 body | 2 | 750 | True | 500 | Fails |
| After 2 bodies | 3 | 1250 | False | None | Fails |

At the first corresponding program point, the expected state is `(0, 0)` and the faulty state is `(1, 0)`. The first divergence is `k`, not `total`. After the first faulty body, both the index and the total differ from the expected first completed body. After that, comparing rows by raw index or iteration count needs care because the executions no longer cover identical prefixes.

The first divergent value is caused by `k ← 1`. The faulty algorithm then performs exactly two iterations instead of three. Its guard and addition are individually appropriate for the intended algorithm, but the initial state violates the design.

### 6.6 Boundary and masked cases

| Input | Expected initialized state | Faulty initialized state | Correct total | Faulty total | Final output exposes defect? |
|---|---|---|---:|---:|---|
| `[]` | `(0, 0)` | `(1, 0)` | 0 | 0 | No |
| `[7]` | `(0, 0)` | `(1, 0)` | 7 | 0 | Yes |
| `[0, 7]` | `(0, 0)` | `(1, 0)` | 7 | 7 | No |
| `[-7, 2]` | `(0, 0)` | `(1, 0)` | -5 | 2 | Yes |

For `[]`, the incorrect starting index is outside the permitted invariant bounds, but the guard is false immediately. For `[7]`, the guard is also false immediately, so the one valid item is skipped. For `[0, 7]`, the omitted value is zero and the numerical result hides the problem. For `[-7, 2]`, the faulty result is greater than the correct result, because subtracting a negative omitted value increases it.

### 6.7 Explain the hypothesis mathematically

For any nonempty valid input, let the first item be `a` and the sum of all remaining items be `b`. The correct total is `a + b`. The faulty algorithm returns `b`. Therefore `correct - faulty = a`. When `a = 0`, the two outputs match. When `a` is negative, `correct < faulty`. The empty case has no first item, so this equation with `a` is not applied; both loops return zero but the faulty initialization remains invalid.

This argument explains every valid nonempty input under the stated assumptions, rather than only a few successful traces. It also explains why the guard should not be altered to compensate for the initialization. Starting at zero is consistent with the accumulator's meaning, and then the previous lesson's initialization, preservation, exit and termination reasoning applies.

## 7. Guided Python implementation and instrumentation

### 7.1 Reproduce the original fault

This is an intentionally defective demonstration; do not reuse it as correct code. It assumes validated data. The function definition, assignment, list indexing and return are guided syntax previews.

```python
def faulty_sum_valid_items(items):
    n = len(items)
    k = 1  # Deliberate defect: the first item is skipped.
    total = 0
    while k < n:
        total = total + items[k]
        k = k + 1
    return total

print(faulty_sum_valid_items([1250, 750, 500]))
print(faulty_sum_valid_items([7]))
print(faulty_sum_valid_items([0, 7]))
```

Expected output (faulty behavior):

```text
1250
0
7
```

Observe that all three calls complete normally. Only comparing with the specification exposes the incorrect totals in the first two cases.

### 7.2 Instrument the actual faulty design

The following diagnostic version has the same arithmetic, index initialization and guard as the faulty version. It adds observations at each guard boundary, including the final one. It is kept separate so the public interface can remain free of diagnostic output. It is safe for the small permitted inputs because the index advances and the loop is bounded.

```python
def trace_faulty_sum(items):
    n = len(items)
    k = 1
    total = 0
    print("boundary", k, total, k < n)
    while k < n:
        total = total + items[k]
        k = k + 1
        print("boundary", k, total, k < n)
    return total

print("result", trace_faulty_sum([1250, 750, 500]))
```

Expected diagnostic output:

```text
boundary 1 0 True
boundary 2 750 True
boundary 3 1250 False
result 1250
```

Compare this observation with the predicted faulty trace and the intended initialization. The output ordering is deliberate: the function's internal print calls occur before its return value is printed by the caller. The trace shows the state after initialization, not the intermediate state between addition and index increment. A separate diagnostic copy can become inconsistent if edited independently; when diagnosing real code, instrument the actual execution path or use a debugger to verify its states.

### 7.3 Correct the cause and preserve the interface

Change only the private calculator's initial index to zero. Keep the guard and addition unchanged. The wrapper validates the entire input before calling the calculator. The function `type(value) is int` checks the exact type, rather than accepting `bool` or integer subclasses; this is a deliberately narrow educational contract, not a general requirement for all Python APIs.

```python
def sum_valid_items(items):
    n = len(items)
    k = 0
    total = 0
    while k < n:
        total = total + items[k]
        k = k + 1
    return total


def sum_measurements(items):
    if type(items) is not list:
        return ("INVALID_LIST", None)
    if len(items) > 100:
        return ("INVALID_LIST", None)
    for item in items:
        if type(item) is not int:
            return ("INVALID_ITEM", None)
        if item < -100000 or item > 100000:
            return ("INVALID_ITEM", None)
    return ("OK", sum_valid_items(items))


print(sum_measurements([1250, 750, 500]))
print(sum_measurements([]))
print(sum_measurements([-7, 2]))
print(sum_measurements([True]))
```

Expected output:

```text
('OK', 2500)
('OK', 0)
('OK', -5)
('INVALID_ITEM', None)
```

`sum_valid_items` returns an integer only, while `sum_measurements` returns a two-field tuple with a status and either an integer or `None`. The wrapper checks list type before using `len`, checks length before iterating, and checks item type before range comparisons. All rejection paths return before calling the calculator. The private function reads but never modifies the list. There is no persistent or external state. The top-level `print` examples are demonstrations, not part of the public function's behavior.

### 7.4 Verify actual boundaries after correction

Run this diagnostic preview after the previous definitions. It mirrors the corrected loop, reports the current index and total, and checks the prefix property using explicit conditional failure. The repeated slicing and summing are diagnostic overhead, not the recommended aggregation algorithm. The prefix expression `items[:k]` means the first `k` elements; for `k = 0`, it is empty.

```python
def trace_correct_sum(items):
    n = len(items)
    k = 0
    total = 0
    while True:
        if not (0 <= k <= n and total == sum(items[:k])):
            raise RuntimeError("invariant failed")
        print("boundary", k, total, k < n)
        if k == n:
            return total
        total = total + items[k]
        k = k + 1

print("result", trace_correct_sum([1250, 750, 500]))
print("result", trace_correct_sum([]))
```

Expected output:

```text
boundary 0 0 True
boundary 1 1250 True
boundary 2 2000 True
boundary 3 2500 False
result 2500
boundary 0 0 False
result 0
```

The `while True` diagnostic has an explicit return at `k == n` and increases `k` each iteration; for the stated valid inputs it terminates after at most `n` additions. The guard structure differs from the reference but is equivalent at the displayed boundaries under the invariant. It is a diagnostic illustration, not proof that all states of the original function have been observed. Do not generalize the diagnostic to unbounded inputs or remove the exit condition.

## 8. Guided practical lab — reproduce, trace, repair and verify

**Difficulty:** Beginner, integrated computational reasoning. **Associated theory:** Sections 3–7 of this lesson and the preceding loop-invariant lesson. **Objective:** Diagnose a logical failure from state evidence and demonstrate a correction without weakening the original specification.

### 8.1 Task and required evidence

Use the bounded list contract R1–R7 from Section 6. Your task is to preserve the defective implementation for comparison, reproduce the failure, derive an independent expected trace, identify the first divergent state, repair the cause and execute regression tests. Use a local disposable Python file, with no external packages. Keep the defective version under its clearly labelled name, so it cannot be confused with the final implementation.

Your deliverables are:

1. The recorded interpreter version, invocation and original failing example.
2. A requirements table with the acceptance and rejection rules, and expected cases written before execution.
3. Intended pseudocode and the original faulty pseudocode, marked clearly.
4. Predicted and observed trace tables, including empty and single-element inputs, and a highlighted first divergence.
5. An evidence-supported explanation of the faulty initialization, a one-line repair and a justification for preserving the original guard.
6. A corrected implementation and actual regression results, including complete returned status/result pairs.
7. Evidence that invalid inputs bypass calculation and that valid inputs are not modified.
8. An independent variation, a new hypothesis, and observed outcomes with a mismatch explanation if necessary.

### 8.2 Step-by-step guided activities

**Step 1 — Specify.** Copy the functional contract in your own words. Explain why `True` is rejected, why empty lists succeed and why a missing required argument is different from a supplied `None`. Calculate all 24 expected results before using the interpreter.

**Step 2 — Reproduce.** Execute the first Python example. Record the actual outputs for the three inputs. In the scratch file, call the faulty function with `[7]` and `[-7, 2]` as well. Does the observed difference match the first omitted value?

**Step 3 — Trace.** Execute the diagnostic example on the three-item input. Draw matched boundary tables on paper. Then trace `[]` and `[0, 7]` independently, predicting every displayed boundary. Run those two diagnostic calls after prediction. Identify the earliest wrong state, even when the output is right.

**Step 4 — Hypothesize.** Formulate the index-initialization hypothesis. Explain why a wrong return statement does not account for the observed first divergence. Identify one experiment that could contradict the hypothesis. For example, if a nonempty valid list's incorrect total did not equal the sum of its tail, the skip-first hypothesis alone would be insufficient.

**Step 5 — Repair.** Use the corrected implementation from Section 7.3. Compare it with the faulty function. The intended one-line change in the calculator is `k = 1` to `k = 0`. The validation wrapper implements a separate input contract; do not confuse introducing validation with fixing the skipped item.

**Step 6 — Verify.** Use the unchanged cases below and compare the full returned results. Observe both successes and rejections. Reproduce the defect before the fix and observe it disappear afterward. Do not modify the expected values to make an incorrect implementation pass.

**Step 7 — Independently vary.** Use Exercise A in Section 11 after completing the guided work. Predict outcomes first and write a new test for the modified requirement. The guided example is not a substitute for an independent solution.

### 8.3 Reference test runner

Append this block after the definitions of `faulty_sum_valid_items`, `sum_valid_items` and `sum_measurements`. It uses a list of test triples: case identifier, input and fixed expected result. A tuple is a fixed ordered collection here. A `for` loop visits each triple. These features are previews of later Python modules.

This runner compares exact returned field types and values. It does not use the implementation to generate its expectations. It reports every case before raising an explicit exception if any corrected case fails; this failure mechanism is not removed by Python's `-O` option. All cases are local and use disposable inputs.

```python
reference_cases = [
    ("T01", [1250, 750, 500], ("OK", 2500)),
    ("T02", [], ("OK", 0)),
    ("T03", [7], ("OK", 7)),
    ("T04", [0, 7], ("OK", 7)),
    ("T05", [-7, 2], ("OK", -5)),
    ("T06", [4, -7, 2], ("OK", -1)),
    ("T07", [0, 0, 0], ("OK", 0)),
    ("T08", [5, 5, 5], ("OK", 15)),
    ("T09", [-100000, 100000], ("OK", 0)),
    ("T10", [100000] * 100, ("OK", 10000000)),
    ("T11", [-100000] * 100, ("OK", -10000000)),
    ("T12", [0], ("OK", 0)),
    ("T13", None, ("INVALID_LIST", None)),
    ("T14", "1250", ("INVALID_LIST", None)),
    ("T15", (1, 2), ("INVALID_LIST", None)),
    ("T16", [0] * 101, ("INVALID_LIST", None)),
    ("T17", [True], ("INVALID_ITEM", None)),
    ("T18", [1.0], ("INVALID_ITEM", None)),
    ("T19", [100001], ("INVALID_ITEM", None)),
    ("T20", [-100001], ("INVALID_ITEM", None)),
    ("T21", ["2"], ("INVALID_ITEM", None)),
    ("T22", [1, None], ("INVALID_ITEM", None)),
    ("T23", [[1]], ("INVALID_ITEM", None)),
    ("T24", [None] * 101, ("INVALID_LIST", None)),
]


def matches_contract(actual, expected):
    if type(actual) is not tuple or len(actual) != 2:
        return False
    return (
        type(actual[0]) is type(expected[0])
        and type(actual[1]) is type(expected[1])
        and actual == expected
    )


passed = 0
faulty_mismatches = 0
for case_id, candidate, expected in reference_cases:
    actual = sum_measurements(candidate)
    if matches_contract(actual, expected):
        print(case_id, "PASS")
        passed = passed + 1
    else:
        print(case_id, "FAIL", "expected", expected, "actual", actual)
    # The private faulty calculator must only receive valid inputs.
    if expected[0] == "OK":
        faulty_actual = ("OK", faulty_sum_valid_items(candidate))
        if not matches_contract(faulty_actual, expected):
            faulty_mismatches = faulty_mismatches + 1

print("corrected", passed, "of", len(reference_cases))
print("faulty mismatches on valid cases", faulty_mismatches)
if passed != len(reference_cases) or faulty_mismatches != 8:
    raise RuntimeError("reference verification failed")
```

Expected output: lines `T01 PASS` through `T24 PASS`, followed by:

```text
corrected 24 of 24
faulty mismatches on valid cases 8
```

The faulty calculator fails eight of the twelve valid reference cases. Four cases hide the defect at the result boundary: T02, T04, T07 and T12. Invalid inputs are not passed to the private faulty calculator; the public wrapper's rejection behavior is tested separately. A correct public result on an invalid input does not imply the private function handles arbitrary invalid objects.

### 8.4 Verify the rejection path, not merely the output

To test whether a rejected candidate ever reaches calculation, a small diagnostic probe can temporarily replace the calculator in the same scratch module. This is a guided preview of a test double: a substitute used to observe whether a function was invoked. It is not a recommendation to replace production functions at runtime. The original function is restored in a `finally` clause even if the check fails. Detailed exception handling and test fixtures belong to later modules.

Append this block after Section 8.3.

```python
original_calculator = sum_valid_items
calculator_calls = []


def observed_calculator(items):
    calculator_calls.append(len(items))
    return original_calculator(items)


sum_valid_items = observed_calculator
try:
    rejection_checks = 0
    for case_id, candidate, expected in reference_cases:
        if expected[0] != "OK":
            calculator_calls.clear()
            actual = sum_measurements(candidate)
            if not matches_contract(actual, expected) or calculator_calls:
                raise RuntimeError("incorrect rejection path: " + case_id)
            rejection_checks += 1
    calculator_calls.clear()
    actual = sum_measurements([2, 3])
    if actual != ("OK", 5) or calculator_calls != [2]:
        raise RuntimeError("positive control failed")
    print("rejection checks", rejection_checks)
    print("positive control passed")
finally:
    sum_valid_items = original_calculator
```

Expected output:

```text
rejection checks 12
positive control passed
```

The positive control is essential: a probe that never observes a call could otherwise appear to prove all rejection cases bypassed calculation even if the probe was disconnected. This diagnostic checks invocation, not all possible side effects. In this small reference function, input non-mutation also follows from inspection: it only reads list elements and changes local integers. Independently save a copy of each valid integer list before running the public function, then compare the original list after execution. For rejected nested objects, a shallow copy is not sufficient to establish arbitrary deep non-mutation; use controlled synthetic fixtures and inspect the code or an appropriate deep snapshot.

### 8.5 Acceptance criteria and mastery

| Criterion | Required evidence |
|---|---|
| Original defect reproduced | Actual T01 faulty result 1250 against expected 2500. |
| First divergence localized | Initialized `k` is 1 rather than 0; trace includes both sides. |
| Cause justified | Explain why the omitted item accounts for the difference and why zero can hide it. |
| Correct repair | Start at index 0; preserve guard and accumulation. |
| Regression correctness | All 24 corrected cases pass; exact output types checked. |
| Rejection path | Twelve invalid cases bypass calculator; positive control observes a valid call. |
| Input preservation | Valid input list values and length unchanged; rejected synthetic inputs inspected. |
| Independent variation | New predicted trace, new implementation or simulation, actual comparison and explanation. |
| Safe and reproducible work | Local version, command and outputs recorded; no secrets or external side effects. |

Graduated hints: if stuck, first compare the number of visited items; then compare the initial index with the index convention; finally compare the accumulator's meaning with the prefix of the input. Read one hint at a time. Do not skip the expected trace merely because you now know the repair.

## 9. Common defects and systematic diagnosis

### 9.1 Recognize characteristic failures, then confirm them

The following are hypotheses, not a substitute for evidence. Each suggested defect must be checked against the actual program. For `[4, 7, 2]`, the intended final total is 13.

| Candidate defect | Predicted symptom | First diagnostic point |
|---|---|---|
| Start at index 1 | Returns 9 | Initialization `(k=1, total=0)` |
| Initialize total to 1 | Returns 14 | Initialization `(k=0, total=1)` |
| Use `k < n - 1` | Returns 11 | Guard at `k=2` becomes false prematurely |
| Overwrite total with current item | Returns 2 | Second accumulation replaces 4 with 7 |
| Increase index by 2 | Returns 6 | First completed transition skips index 1 |
| Use `k <= n` | Attempts out-of-range access | Final guard at `k=n` incorrectly true |
| Never increase index | Does not terminate for nonempty input | Remaining measure does not decrease |

For the last two examples, diagnose the invalid access and missing progress through a paper trace before considering a bounded isolated reproduction. Never run a deliberately nonterminating loop. A loop with a finite incorrect guard may raise `IndexError`; read the traceback and check the state rather than masking the exception with a broad handler.

### 9.2 Different defects can share a final result

For `[4, 0, 2]` the correct sum is 6. A defect that increments the index by two also returns 6. This does not mean the loop is correct generally. Test `[4, 7, 2]` to expose that defect. A missing first item and an incorrect accumulator initialization can also cancel each other for a particular input. This is why inspecting the internal trace and selecting diverse independent tests matter.

Likewise, an incorrect output may have multiple plausible causes. If the returned number is 2, it might be the last item due to overwrite, or the result of a caller passing only the last element. Inspect the actual received input before investigating the loop. Decomposition gives you boundaries: compare the upstream output contract and downstream input contract first.

### 9.3 Do not treat a symptom patch as a repair

Bad fixes include adding a constant to compensate for the omitted item, resetting the total after the loop, returning zero on every error, removing the failing test, or weakening the guard to permit an invalid index. Such changes either work only for one input or conceal the original failure. If requirements are unchanged, the reference test cases must remain unchanged. If a test is truly wrong, document the specification-based reason for correcting it and keep its history distinct from the implementation change.

### 9.4 Check assumptions at component boundaries

Consider an upstream data-cleaning operation that returns `[750, 500]` rather than `[1250, 750, 500]`. A perfectly correct downstream summation algorithm returns 1250. Its result is correct for its received input but incorrect for the end-to-end requirement. Changing the downstream index to compensate would be a new defect. Record the expected and observed outputs at each interface and locate the earliest divergence across components.

A caller can also misinterpret the status. If an invalid list produces `("INVALID_LIST", None)` and a caller substitutes zero, the apparent total may look like a valid empty aggregate. Preserve the status through the interface and treat valid zero, rejected data, and missing data as distinct according to the contract.

### 9.5 Record a defect investigation

Use the following evidence structure for your own work. Fill it from observed executions rather than copying the lesson's expected outputs as if they were your results.

| Field | What to record |
|---|---|
| Requirement and case ID | Contract clause and exact triggering case |
| Environment | Interpreter version, local invocation and code revision |
| Expected behavior | Independently derived before execution |
| Actual behavior | Exact result or relevant exception text |
| Reproduction | Steps and whether the failure repeats |
| First divergence | Matched program point and expected/actual state |
| Assumptions | Which held, failed, or remain untested |
| Hypothesis | Predicted behavior on a discriminating test |
| Repair | Specific change and reason |
| Regression evidence | Original, boundary, negative and independent case results |
| Limits | Untested domains, conditions or dependencies |

If you cannot reproduce a reported failure, say so. Keep the available evidence and state the missing information; do not manufacture a cause or mark the defect as resolved. In production systems, environment, configuration, data versions and concurrent events may affect reproducibility. They are outside this deterministic local lab.

## 10. Engineering applications and trade-offs

### 10.1 Business software — invoice aggregation

An invoice may contain several line totals. A skipped first line undercharges a customer when that amount is positive. A zero-valued promotional line can mask the defect in some test invoices. The engineering method is to establish the line-item contract, compare the exact sequence of accepted line totals with the aggregator input, trace the first iteration and rerun zero, single-line and multi-line examples. This lesson uses synthetic values; real financial policies and audit requirements are more complex and must be specified by the relevant business.

### 10.2 Data engineering — batch records and counters

A batch processor may maintain counters for accepted and rejected records. A useful state property is that processed count equals accepted count plus rejected count, provided each processed record belongs to exactly one of those categories. If a counter is wrong, find the earliest record at which the relation fails. Also check whether records were omitted upstream: counters can be internally consistent while failing to account for every required record. Comparing input count, accepted records and the final guard helps distinguish these problems.

### 10.3 AI/ML engineering — preprocessing and feature construction

Suppose a synthetic model input consists of three measurement values. A preprocessing stage computes their sum as a simple feature. If the first measurement is skipped, the feature sent to a model differs from the training-time definition. The model can be functioning correctly while the overall prediction is unreliable because the input feature is wrong. Trace the preprocessing boundary, expected feature, actual feature and data representation. Verify units, ordering, missing-value policy and feature definitions before changing model parameters.

For example, if `[4, -7, 2]` is supposed to produce feature sum -1 and the observed feature is -5, a skipped first value is one plausible hypothesis. Check the actual received sequence, index initialization and complete trace. Do not infer that a model is defective from a preprocessing mismatch alone. A real ML system also needs appropriate evaluation data and monitoring; those are later topics.

### 10.4 Agentic AI workflows — state and decision boundaries

A local simulated agent may process a queue of tasks and update success and failure counts. If its first queued task disappears from the processed count, compare the initial queue, first selected index, outcome and final bookkeeping. A trace can show a skipped transition, but actual agents have external tools, retries, side effects, authorization and concurrency. Do not deploy this local list example as an agent implementation. Those concerns belong to later engineering modules.

### 10.5 Complexity and resource reasoning

Let `n` be the number of valid input items, and treat arithmetic on the bounded integers of this lesson as constant-cost. The validator and reference loop each visit at most `n` items, so the combined valid-input path is linear in `n`, with constant auxiliary state apart from the input and fixed-size returned tuple. Invalid input may stop earlier. These are scaling descriptions under the operation model, although the teaching contract imposes a fixed maximum of 100 items.

The faulty loop is also linear in the input length for nonempty valid input; its lower number of iterations is not a legitimate efficiency improvement because its behavior is wrong. Correctness is required before comparing efficiency.

The trace-only diagnostic emits `n+1` boundary records for the corrected loop. A retained in-memory record per boundary would require linear auxiliary space; streaming the observations does not require retaining them all in the algorithm. The prefix-check diagnostic creates slices and recomputes each prefix sum. Its cumulative work grows quadratically, with up to linear temporary auxiliary space for the largest slice. Do not add that diagnostic computation permanently to a simple sum without a reason. In real workloads, logging also has I/O and storage costs and can change timing. No measured runtime claims are made here.

### 10.6 Safety, evidence integrity and AI-assisted debugging

Use only synthetic inputs and a local authorized scratch workspace. Do not paste private logs, API tokens, personal data or proprietary code into external AI tools without authorization. A coding assistant can suggest hypotheses or generate a test, but verify the suggestion against the specification and actual program behavior. Do not allow it to delete a failing case, loosen expected output comparisons, replace the tested implementation with a mock that always passes, or label unexecuted tests as passed.

For this lesson, independently reproduce the failure and explain the earliest divergent state before consulting AI. If you later ask AI for help, record the suggestion, what you accepted or rejected, and the evidence behind the decision. The mastery exercise requires a no-AI first attempt and independent oral or written defense. This is a learning requirement, not a prohibition on using an assistant for general clarification after the attempt.

## 11. Independent programming and design exercises

Use the practical evidence template in Section 8.1 and the defect investigation record in Section 9.5 for each task. Write expected outputs before execution. The exercises progressively reduce guidance. Complete solutions are intentionally not supplied. For every exercise, record the interpreter or paper simulation environment, intended behavior, trace, first divergence, hypothesis, minimal coherent correction, test outcomes and limitations. If you simulate on paper, identify the evidence as simulation, not executed code. Work locally with synthetic data; do not execute unbounded defective loops. A failed test is useful evidence and must be retained until resolved.

### Exercise A — changed assumption: sum only positive measurements

**Difficulty:** Beginner. **Purpose:** Transfer the same debugging procedure to a changed functional requirement rather than copying the ordinary sum. **Prerequisites:** Selection, iteration, prefix invariants and the bounded list contract.

The input domain and rejection policy remain exactly R1, R2, R4 and R5. The successful result now equals the sum of strictly positive items only; zero and negative items make no contribution but still count as visited. Return `("OK", total)` for valid input and preserve the list. No other requirement changes. The intended loop still visits indices 0 through n-1, advancing once per iteration. A candidate implementation incorrectly begins at index 1. Design the intended pseudocode first, then reproduce that defect in your scratch implementation and repair it. Do not reuse the guided ordinary-sum code without reasoning about the new selection condition.

Required predicted cases: `[4, -7, 2]` returns 6, `[-7, 2]` returns 2, `[7]` returns 7, `[]` returns 0, `[0, -3]` returns 0 and `[True]` is rejected as `INVALID_ITEM`. Add a maximum-count case, a mixed invalid case and an independently selected case where the defect is hidden. Identify the first divergent index even if final outputs match. State an invariant for positive contributions from the processed prefix. Hints: first separate visited count from selected count; next examine what contributes to the total; finally compare the index before the first guard. Acceptance: correct full status/result for all specified and additional cases, unchanged input, first divergence explained, and linear scanning work under the same bounded model.

### Exercise B — a counter that overwrites rather than accumulates

**Difficulty:** Beginner to intermediate within this module. **Purpose:** Locate a divergence after a correct initialization. **Prerequisites:** Boolean conditions, state and guard tracing.

Count the number of measurements greater than or equal to 5. Reuse the bounded list contract and status/result interface, but the numeric result is the count. Every accepted item must be visited once. A suspect pseudocode body is:

```text
IF items[k] >= 5:
    count ← 1
k ← k + 1
```

Initialize count and k to zero, and repeat while k < n. Predict results for `[]`, `[5]`, `[4, 5, 6]`, `[6, 6, 6]`, `[-1, 0, 4]` and `[5, None]`. The correct counts for the five valid cases are 0, 1, 2, 3 and 0; the last case must reject. Draw the state trace for `[4, 5, 6]` and identify the first boundary where expected and actual counts differ. Test the threshold at 4, 5 and 6. Repair the counting rule without changing the threshold. Hint 1: ask what the count means after two qualifying values. Hint 2: distinguish setting a value from incrementing it. Deliver pseudocode, a small runnable or simulated implementation, boundary and negative checks, a non-mutation check and a short complexity explanation. Acceptance: exact count and rejection behavior for all specified cases plus a new distinguishing input.

### Exercise C — an upstream preprocessing discrepancy

**Difficulty:** Intermediate design exercise. **Purpose:** Debug across component boundaries instead of editing the downstream calculator. **Prerequisites:** Decomposition, contracts and dry runs.

A synthetic preprocessing stage must preserve every input integer in order while multiplying each value by 2. For this exercise inputs are exact lists with 0–10 exact integers in -100 through 100; invalid inputs return `("INVALID_INPUT", None)` and stop before preprocessing. The next component sums the transformed list and returns `("OK", total)`. No external state is used. A report records this observed case: input `[4, -7, 2]`, transformed list `[-14, 4]`, final status/result `("OK", -10)`. The intended transformed list is `[8, -14, 4]` and the correct total is -2. The report does not prove the exact faulty line.

Design a component boundary trace, form at least two plausible explanations, and identify an experiment that distinguishes them. For example, compare the received input at preprocessing entry with the original input and observe the first transformation. Write your own minimal synthetic reproduction and repair for one evidence-supported cause; label it as a simulated reconstruction, not the uniquely established cause of the report. Include empty, one-element, negative, zero-first and invalid cases. The first value of a zero-first input might disappear without changing the sum, so verify the transformed sequence itself. Hint: a correct sum of an incorrect intermediate sequence is not a defect in summation. Acceptance: complete intermediate and final contracts verified, no changes to upstream input, cause distinguished from symptom, and a new case that catches the omission at the interface.

### Exercise D — stale state and invalid assumptions

**Difficulty:** Intermediate reasoning. **Purpose:** Identify a caller defect and distinguish rejection from success. **Prerequisites:** State modelling and contracts.

A local workflow calls the public measurement-sum function with two successive batches. Its reporting policy is to display the most recent returned pair, including rejection status, without reusing earlier totals. First batch `[2, 3]` succeeds with 5. Second batch `[True]` is rejected with `("INVALID_ITEM", None)`. A report incorrectly displays `("OK", 5)` again. Form two hypotheses: the second call was never made, or the second return value was discarded. Write a trace of caller state and component outputs that distinguishes the two. Simulate a chosen cause, repair it and verify the original case plus a valid empty second batch and two successful successive batches. Do not change the validator. Hint: inspect both the returned pair and the caller's retained state. Acceptance: second output faithfully reflects second call, valid zero stays distinct from rejection, and the evidence supports the chosen cause rather than merely a plausible story.

### Exercise E — independent project preparation

**Difficulty:** Integrated beginner-to-intermediate design. **Purpose:** Prepare for the existing Module 01 project without completing its separate brief prematurely. **Prerequisites:** All eleven technical lessons in Module 01.

Select a small synthetic business rule of your own with an inclusive threshold, integer units, invalid-input behavior and a deterministic output. Define the exact domain and rounding policy before coding. Create a requirements table, at least six independently derived cases (below, equal to and above threshold, zero if applicable, a maximum and an invalid case), pseudocode, and matched traces. Introduce one controlled logical defect in a separate scratch version. Have a peer or your own independent test suite detect it without changing expectations. Repair the cause, rerun the original and regression cases, and defend the result without AI. If a loop is involved, state a relevant invariant and a progress measure. If no loop is needed, state that these are not applicable. Do not create a new curriculum project folder or reuse real financial/customer data. Acceptance: explicit contract, independent test expectations, reproducible evidence, evidence-supported repair, independent variation and stated limitations. Use paper simulation if needed; do not claim a runnable artifact before you can execute it.

## 12. Knowledge assessment and mastery verification

Answer without consulting the worked solution. Explain your reasoning, not just the expected number.

1. Distinguish a symptom, a failure, a defect and an evidence-supported cause.
2. Why can a program that returns `OK` still be incorrect?
3. Why is the first observed divergence not always the ultimate cause?
4. What information must a minimal reproducible example preserve?
5. Explain why `[7]` exposes the skip-first defect and `[0, 7]` may hide it.
6. Trace the faulty loop for `[-3, 4, 1]`. Predict its initialized and final states and compare with the intended result.
7. Why does starting at index 1 violate the design for an empty list, even though the returned total is correct?
8. At which boundaries should a prefix invariant be checked? Why might it fail temporarily between addition and increment?
9. Explain why an incorrect loop guard may preserve the invariant but fail the postcondition.
10. Distinguish a rejected input from valid zero. How would a caller accidentally confuse them?
11. Why is testing only the final output insufficient for the preprocessing discrepancy?
12. Explain why modifying both implementation and expected result simultaneously is risky.
13. What does the positive control establish in the rejection-path probe, and what does it not establish?
14. Why is the diagnostic prefix check more expensive than the reference loop?
15. Describe how you would investigate a nonreproducible reported defect without inventing a cause.

### 12.1 Applied mastery task — unseen trace and repair

In a local scratch file or paper simulation, create a running sum for a valid bounded integer sequence. The reference must visit every item in order. A suspect implementation initializes correctly but advances the index twice after each addition. Do not consult AI or copy the worked example during your first attempt. Use a nonzero four-element sequence of your choosing, derive the expected result, trace both designs, identify the first divergence, explain the skipped-item pattern and repair the cause. Test empty, single, repeated, negative, zero-containing and invalid inputs under an explicitly stated public contract. Include one case where final equality masks the defect and explain the masking. If using Python, record actual execution results; if using pseudocode, record simulation results. Do not claim both unless both occurred.

### 12.2 Mastery gate

The gate is evidence-based, not a claim that reading this file proves mastery. Demonstrate all mandatory capabilities below before proceeding to the integrated project. If one is missing, revisit the relevant section and attempt a fresh case.

| Capability | Required evidence |
|---|---|
| Explain the concept | Own-word explanation of debugging, trace boundaries and assumptions. |
| Predict | Independently calculated expected results before execution. |
| Reproduce | Actual faulty behavior or explicitly labelled paper simulation. |
| Trace | Correct expected and observed states at matched boundaries. |
| Diagnose | First divergence and a falsifiable, tested hypothesis. |
| Repair | Minimal coherent correction justified against the unchanged contract. |
| Verify | Original, normal, boundary and invalid scenarios with complete outcomes. |
| Transfer | At least one independent changed-assumption exercise completed and defended. |
| Maintain evidence integrity | Record environment, observations and unresolved limitations accurately. |
| Retain independent skill | Complete first applied attempt and explain the repair without AI assistance. |

If a code example fails in your environment, preserve the exception or mismatch, check the interpreter and copied definitions, and reproduce with a smaller input. Do not declare the learner gate passed while a required capability is absent. This lesson's reference examples are not evidence of your individual performance.

## 13. Summary and downstream learning handoff

Debugging begins with a specification and independent expectations, not with editing. A trace turns invisible computation into inspectable states. Comparing matched boundaries helps locate the first divergence; assumptions and hypotheses then turn that observation into a supported cause. A correction should restore the intended contract, and regression testing should preserve all previously required behavior. A passing final result can hide a state defect, and a correct component can receive an incorrect upstream input. Invariants, guard checks, progress reasoning and interface contracts provide complementary evidence.

The mandatory example demonstrated a total initialized with the wrong index: the first item is skipped, causing 1250 instead of 2500 for `[1250, 750, 500]`. Correct initialization is `k = 0`. An empty input or zero first item can hide the defect in the final output. The correct reference design processes every permitted item once and exits at `k = n`. The independent exercises extend this reasoning to conditional aggregation, counters, preprocessing and retained caller state.

You have reached the final technical lesson in `01-Computational-Thinking-and-Program-Design/`. The next scheduled curriculum file is the existing [module project brief](../Projects/01-trace-and-test-a-small-business-rule-algorithm.md). Its design and completion are separate from this lesson, and its exact requirements must be read from that brief rather than inferred from these examples. Complete the applicable mastery evidence and follow the module's project and completion-gate sequence. Detailed Python syntax, debugger tooling, advanced testing, data processing and production ML/AI engineering remain downstream. No new mandatory project files or dependencies are introduced here.
