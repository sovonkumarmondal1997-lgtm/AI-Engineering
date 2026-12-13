# 04 — Sequence, Selection, Iteration, and Abstraction

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC01-Computation-Expressions-and-Control-Basics/`  
**Level:** Beginner → foundational engineering reasoning  
**Suggested study time:** 120–180 minutes, excluding remediation

## 1. Purpose and learning outcomes

A shop has a discount rule: customers qualify for a discount when the total price reaches a specified amount. The program must calculate the bill, make a decision, and produce the correct result. If there are several products, the same addition operation must be repeated. If the discount calculation is used in several parts of a system, the engineer needs a way to describe and reuse it without repeating every detail.

These needs introduce four foundational ideas: **sequence**, **selection**, **iteration**, and **abstraction**. The first three organize the order of execution; abstraction helps us manage the complexity of what we execute. Abstraction is a design principle, not a fourth control-flow statement.

In the previous lessons, you learned what an algorithm is, how names and expressions work, and how to specify inputs, processing and outputs. This lesson connects those ideas into executable logic. You will work on paper first, then inspect small Python previews. Detailed Python control-flow syntax and function design belong to later modules.

By the end, you should independently be able to:

- Explain how sequence, selection and iteration change the path of execution.
- Identify conditions, decision branches, repeated operations and stopping conditions.
- Predict the execution of simple algorithms with a trace table.
- Design and trace a discount flowchart below, at and above a threshold.
- Combine ordered operations, decisions and loops without losing track of program state.
- Extract a named calculation step with explicit inputs, outputs, assumptions and failure boundaries.
- Recognize when abstraction makes a design clearer and when it creates unnecessary indirection.
- Verify normal, boundary, empty and invalid cases before trusting an implementation.
- Apply these ideas to simple data-cleaning, software and AI workflow problems.

## 2. Prerequisites and learning method

You should have studied:

- [01 — Algorithms, Programs, and Data](01-algorithms-programs-and-data.md)
- [02 — Values, Expressions, Statements, and Variables](02-values-expressions-statements-and-variables.md)
- [03 — Input, Process, and Output](03-input-process-output.md)

Recall basic addition, subtraction, multiplication and integer division, as well as the idea that assignment changes a name binding. You do not need prior experience with writing loops or defining functions. Use a notebook or a local text editor and, for the optional execution step, an existing Python 3 environment. No external packages, accounts, networks or real customer data are required.

| Readiness question | Expected understanding |
|---|---|
| What is the difference between an algorithm and a program? | A procedure and its implementation. |
| After `x = 3` and `x = x + 2`, what is `x`? | 5. |
| What is an input contract? | A description of permitted input, its meaning and its constraints. |
| How many paise are in one rupee? | 100. |
| Is zero always an invalid numeric input? | No; its validity depends on the contract. |

If any answer is unclear, revisit the appropriate earlier lesson. The discount task below uses small nonnegative integers in paise to make the arithmetic exact and traceable.

**Study method:** define the problem → specify the contract → predict results → design pseudocode → draw the flow → trace the state → execute or simulate → compare evidence → diagnose any mismatch → independently change a requirement.

Do not use AI to produce your initial trace or independent solution. Assistance may be used after you have recorded an honest attempt. If you cannot run Python, perform the paper activities and record execution as pending, not passed. All examples use synthetic data.

## 3. Sequence — ordered execution

### 3.1 What is sequence?

Sequence means carrying out operations in a specified order. One operation completes before the next operation in that sequence begins. In a simple straight-line algorithm, there are no decisions or repetitions that change which step comes next.

Imagine the task of calculating the payable amount for a purchase with a fixed discount of 100 paise. You cannot subtract the discount from a total that has not yet been established. The calculation has dependencies.

```text
START
  price_a ← 1250
  price_b ← 750
  subtotal ← price_a + price_b
  payable ← subtotal - 100
  OUTPUT payable
END
```

The arrow `←` means assignment in this pseudocode. It is not Python syntax. Each name has a meaning, and the arithmetic takes place on values already available to the current step.

```text
[Obtain prices] -> [Calculate subtotal] -> [Subtract discount] -> [Output payable]
```

| Step completed | price_a | price_b | subtotal | payable |
|---|---:|---:|---:|---:|
| Initial state | — | — | — | — |
| Assign first price | 1250 | — | — | — |
| Assign second price | 1250 | 750 | — | — |
| Calculate subtotal | 1250 | 750 | 2000 | — |
| Subtract discount | 1250 | 750 | 2000 | 1900 |

A dash represents a name not yet assigned in this example; it is not the numeric value zero.

### 3.2 Why order matters

Some operations are independent, such as assigning the two prices above. Reversing those two assignments would not change this result. Other operations depend on earlier values. Moving the subtraction above the subtotal assignment would attempt to use a name before it is established in a fresh program. In a reused interactive session it might instead read an old binding, which could make a defect harder to notice.

The same issue appears in real systems. A data transformation should not use an unvalidated amount as if it were a trusted number. An AI application must not publish a result that has not yet passed its required checks. A correct sequence expresses the dependencies of the task, not just an arbitrary list of actions.

### 3.3 Small Python preview — sequence

Predict the output before reading it. Save this as a temporary local script or execute the entire block in a fresh interpreter session.

```python
price_a = 1250
price_b = 750
subtotal = price_a + price_b
payable = subtotal - 100
print(payable)
```

Expected output:

```text
1900
```

This is a demonstration for the specified fixed prices, not a general fixed-discount policy. For a subtotal less than 100, the same subtraction could produce a negative result. A general policy would need to define how that case is handled. Never infer a business requirement solely from an arithmetic example.

**Checkpoint:** Explain why calculating `payable` requires `subtotal`, while assigning `price_a` does not require `price_b`.

## 4. Selection — choosing an execution path

### 4.1 What is selection?

Selection means making a decision using a condition. A condition is an expression or rule that can be evaluated as true or false for the current inputs and state. Based on that outcome, the algorithm chooses which operations to perform.

For example, a shop might offer a discount only when the subtotal reaches 10,000 paise. An order worth 9,999 paise does not qualify; one worth exactly 10,000 paise does. The word **reaches** is important. It includes equality. The condition is `subtotal >= 10000`, not `subtotal > 10000`.

```text
IF subtotal >= 10000 THEN
    discount ← calculate eligible discount
ELSE
    discount ← 0
END IF
```

The two alternatives are called branches. In this particular decision, exactly one branch executes. After the branch completes, the algorithm can continue with a common step such as subtracting the discount. More complex decisions may have several alternatives, but two are enough for this lesson.

### 4.2 Conditions and boundaries

| Expression in Python-like notation | Meaning |
|---|---|
| `x < 10000` | x is strictly below the threshold. |
| `x == 10000` | x equals the threshold. |
| `x >= 10000` | x equals or exceeds the threshold. |
| `x != 10000` | x differs from the threshold. |

A single `=` in Python assigns; `==` compares values for equality. In these examples the compared values are integers. Detailed Boolean expressions, truthiness and multiple-condition evaluation are reserved for Module 03.

Every decision should have a meaning beyond the code. For a discount rule, ask whether the threshold includes tax, whether the comparison uses rupees or paise, and whether it applies to a line item or the entire order. Without these answers a technically correct comparison may implement the wrong policy.

### 4.3 Python preview — selection

```python
subtotal = 10000
if subtotal >= 10000:
    status = "eligible"
else:
    status = "not eligible"
print(status)
```

Expected output:

```text
eligible
```

`if` introduces a condition; `else` supplies the alternative for this example. The colon and indentation identify the statements controlled by each branch. The final `print` is outside both branches, so it runs once after the decision under normal execution. You will study syntax, nesting and expression details later. Do not replace the indentation with arbitrary spacing.

Change only the value of `subtotal` to `9999` and then `10001`, predicting each output before running the code again. If a branch uses a name that was not assigned on every path where it is needed, a later operation may fail. Defining the discount as zero on the nonqualifying branch prevents this ambiguity.

### 4.4 Two independent decisions versus alternatives

Suppose an order may receive a discount and also require manual review. These can be separate decisions: it may satisfy both, either or neither. In contrast, the discount example's qualifying and nonqualifying branches are mutually exclusive. Do not use a single two-way decision to represent independent rules unless the contract says they are alternatives.

**Checkpoint:** Explain why the exact threshold is a test case even though values immediately above it also qualify.

## 5. Iteration — repeated processing

### 5.1 What is iteration?

Iteration repeats an operation or group of operations. Each execution of the repeated body is an iteration. A loop is a programming construct for expressing repeated execution. It can process a collection, count through a bounded number of steps, or repeat until a condition changes.

Consider a shopping basket containing four prices. Writing a separate addition for every price works for a fixed basket size, but does not describe a reusable algorithm for arbitrary permitted basket sizes.

```text
subtotal ← 0
FOR EACH price IN prices DO
    subtotal ← subtotal + price
END FOR
OUTPUT subtotal
```

The name `subtotal` is an **accumulator**: it stores the result accumulated so far. It starts at zero because zero is the identity for addition. Each repetition reads the next price, adds it to the current subtotal and binds the name to the updated result.

| Iteration | Current price | Subtotal before | Subtotal after |
|---:|---:|---:|---:|
| 1 | 2500 | 0 | 2500 |
| 2 | 3500 | 2500 | 6000 |
| 3 | 3000 | 6000 | 9000 |
| 4 | 1000 | 9000 | 10000 |

If the collection is empty, this loop executes zero times and the subtotal stays at its initial value. Whether an empty basket is permitted is a separate policy question. In the worked discount task, it is permitted and represents a zero-valued bill.

### 5.2 Python preview — processing a collection

```python
prices = [2500, 3500, 3000, 1000]
subtotal = 0
for price in prices:
    subtotal = subtotal + price
print(subtotal)
```

Expected output:

```text
10000
```

The square brackets describe a list, an ordered collection of values. `for price in prices` obtains successive elements and binds `price` to each element in turn. The indented body updates the subtotal once per element. The last print is not repeated. For this fixed, unmodified finite list, the loop finishes after all its elements have been processed. A general iterable need not be finite; do not assume every Python `for` loop must terminate. Collections and iterator mechanics are covered later.

### 5.3 Condition-controlled repetition

Another design is to repeat while a condition holds. Imagine three synthetic records left to process. Every successful repetition decreases the number remaining by one.

```text
remaining ← 3
WHILE remaining > 0 DO
    process one record
    remaining ← remaining - 1
END WHILE
```

```python
remaining = 3
while remaining > 0:
    print(remaining)
    remaining = remaining - 1
print("finished")
```

Expected output:

```text
3
2
1
finished
```

Here the condition is checked before each repetition, including the first. If `remaining` starts at zero, the body is never executed. Each execution reduces a nonnegative integer by one, so from an initial value of 3 the loop reaches zero after three repetitions. This is a simple termination argument: there is a finite quantity that decreases toward a stopping point.

| Condition evaluation | remaining before body | Condition | remaining after body |
|---:|---:|---|---:|
| 1 | 3 | True | 2 |
| 2 | 2 | True | 1 |
| 3 | 1 | True | 0 |
| 4 | 0 | False | Body not executed |

A loop can deliberately run for a long time, for example in a service that waits for requests, but such systems need a lifecycle and a shutdown strategy. In this beginner task we require a finite calculation. If an update is missing or moves away from the stopping condition, a loop may not finish. On paper, remove the decrement and trace three checks: the value would stay at 3. Do **not** execute the broken unbounded loop.

### 5.4 Choosing a repetition pattern

| Situation | Suitable mental model |
|---|---|
| Process every item in a known finite list | For each item |
| Perform an action a fixed number of times | Counted repetition |
| Continue while a measurable amount of work remains | Condition-controlled repetition |
| Decide once for one order | Selection, not iteration |

The choice depends on the work and its termination rule. Iteration is not the same as selection: a decision may choose a branch once, while a loop can evaluate a decision repeatedly. Each loop must have a defined body, an initial state where needed, and an explanation of how it stops (or how an intentionally ongoing service is controlled).

### 5.5 Introductory resource reasoning

If a list contains n prices, the subtotal algorithm performs n additions. Doubling the item count doubles the number of these additions, not necessarily the measured runtime. The accumulator uses a fixed number of named working values beyond the supplied list; integer representation size can grow with the numeric result. Full time and auxiliary space analysis belongs to later modules. Do not claim a performance benchmark from this count.

## 6. Abstraction — managing complexity with meaningful contracts

### 6.1 What is abstraction?

Abstraction lets you reason about a task using its relevant properties while leaving irrelevant implementation details at a lower level. It is not ignorance of the details: an engineer should be able to inspect them when needed. It is a deliberate boundary between what a consumer needs to know and how a component accomplishes its work.

Consider `print(subtotal)`. You can use this operation without designing the terminal's character encoding, operating-system write calls or screen rendering. You still need to know that it displays a representation of a value and may fail if its output destination is unavailable. Abstraction hides unnecessary detail, not meaningful behavior or responsibility.

```text
                 visible contract
      input                           result
  subtotal_paise -> [Calculate discount] -> discount_paise
                            |
                     implementation
                    (threshold + arithmetic)
```

For the caller, the useful information is the input, the policy, the result and the failure conditions. The internal calculation can be developed and checked separately.

### 6.2 Extracting a named operation on paper

Assume a 10% discount applies when a nonnegative order subtotal reaches 10,000 paise. Fractions of a paise are rounded down for the discount. The operation might be specified as follows:

| Contract field | Specification |
|---|---|
| Name | `calculate_discount` |
| Input | One integer subtotal in paise, between 0 and 1,000,000 inclusive |
| Output | Nonnegative integer discount in paise |
| Behavior | 0 below 10,000; otherwise subtotal divided by 10 with the fractional part discarded |
| Guarantee for valid inputs | Discount is at most the subtotal |
| Side effects | None in the proposed calculation |
| Invalid input | Outside the operation's domain; caller must reject before invoking it |

A side effect is an externally observable change other than returning a result, such as writing a file or printing output. This paper operation is designed to compute a value only. Its caller handles output and validation. The policy is a teaching example, not a universal accounting rule.

```text
OPERATION calculate_discount(subtotal)
    IF subtotal >= 10000 THEN
        RESULT subtotal DIV 10
    ELSE
        RESULT 0
    END IF
END OPERATION
```

`DIV` here means integer floor division. With nonnegative integer inputs, dividing by 10 this way implements a 10% discount rounded down to a whole paise. The notation `OPERATION` and `RESULT` is pseudocode, not runnable Python.

The calling algorithm can now say:

```text
subtotal ← calculate basket subtotal
discount ← calculate_discount(subtotal)
payable ← subtotal - discount
OUTPUT payable
```

The operation name is meaningful because its contract makes the result predictable. It does not depend on unmentioned global prices or a hidden customer record. Notice how the high-level steps remain readable even though selection occurs inside one of them.

### 6.3 Python preview — a named calculation

You do not need to memorize function definition syntax at this stage. Read this as the executable equivalent of the paper contract for valid subtotals.

```python
def calculate_discount(subtotal):
    if subtotal >= 10000:
        return subtotal // 10
    else:
        return 0

subtotal = 10001
discount = calculate_discount(subtotal)
print(discount)
print(subtotal - discount)
```

Expected output:

```text
1000
9001
```

`def` defines a function; its body executes when called in this example. The name inside parentheses receives the supplied value. `return` finishes the function call and provides a value to the caller. `//` performs floor division; here it is used with nonnegative integers. The function does not enforce its input contract; the caller is responsible for validation. The next modules will teach argument binding, scope, return values and testable interfaces in depth.

### 6.4 Abstraction versus decomposition

Decomposition asks **what smaller responsibilities make up the problem?** Abstraction asks **what details must a consumer know about a responsibility, and what details can remain internal?** They reinforce each other but are not synonyms. Splitting a billing task into validation, calculation and presentation is decomposition. Using the calculation through its declared contract without requiring its caller to know the internal arithmetic is abstraction. The next lesson focuses on decomposition.

### 6.5 When to use abstraction and when to avoid it

A well-chosen abstraction gives a business rule a stable name, localizes changes and allows separate verification. It can reduce duplication when several callers need the same behavior. But an abstraction with a vague name, hidden dependencies or unnecessary layers can make code harder to understand.

| Good candidate | Poor candidate |
|---|---|
| A discount policy used by a console and a future API | Wrapping every trivial addition in a vaguely named operation |
| A reusable validity decision with a documented contract | A helper named `do_everything` that reads, calculates, prints and changes unrelated state |
| A calculation that can be tested independently | An operation whose behavior changes unpredictably based on an undocumented external setting |

Prefer clarity and stable responsibilities. Reuse is not a reason to hide relevant rounding, authorization, privacy or failure behavior. Abstraction does not automatically make a program secure, fast or correct. Those properties require evidence.

## 7. Worked business example — a complete discount algorithm

### 7.1 Define the contract before coding

The requirement is to calculate the payable amount for a synthetic basket. This example extends the two-price exercise from the preceding lesson to a variable number of items and a conditional business rule. These are new, deliberately chosen educational requirements, not a change to the previous lesson's contract.

| Requirement | Rule |
|---|---|
| R1: Input | A finite list of zero to ten prices. Each price must be an integer (not a Boolean), in paise, from 0 to 100,000 inclusive. |
| R2: Validation | Reject the entire basket if it violates R1. No successful subtotal, discount or payable output is produced for rejected input. |
| R3: Subtotal | Sum every permitted price exactly once, with initial subtotal zero. |
| R4: Eligibility | Apply the discount when subtotal is at least 10,000 paise. |
| R5: Discount | 10% of subtotal rounded down to a whole paise if eligible; otherwise zero. |
| R6: Payable | Subtotal minus discount. All monetary outputs are in paise. |
| R7: Presentation | For success, display subtotal, discount and payable. For rejection, report an invalid basket. |

Taxes, refunds, multiple currencies, real payments and persistence are outside the exercise. Empty input in the sense of an empty **list** is a valid zero-valued basket. A missing list, invalid text or negative element is not. That distinction comes from the contract, not the loop.

The maximum subtotal is ten times 100,000, or 1,000,000 paise. No price is negative. Hence every valid subtotal is nonnegative. A discount of zero or the floored tenth of that subtotal cannot exceed it. The payable amount is therefore nonnegative for valid inputs.

### 7.2 Pseudocode — integrated control structures

```text
START
    RECEIVE prices (or mark input missing)
    IF input is missing OR prices is not a list THEN
        OUTPUT "Invalid basket"
        STOP
    END IF
    IF number of prices > 10 THEN
        OUTPUT "Invalid basket"
        STOP
    END IF
    FOR EACH price IN prices DO
        IF price is not an integer (excluding Boolean) THEN
            OUTPUT "Invalid basket"
            STOP
        END IF
        IF price < 0 OR price > 100000 THEN
            OUTPUT "Invalid basket"
            STOP
        END IF
    END FOR

    subtotal ← 0
    FOR EACH price IN prices DO
        subtotal ← subtotal + price
    END FOR
    discount ← calculate_discount(subtotal)
    payable ← subtotal - discount
    OUTPUT subtotal, discount, payable
END
```

The type decision explicitly precedes numeric comparison: if a price has the wrong type, reject it without comparing it with numbers. The initial missing-input decision must also be checked before using the list. `STOP` means end the entire algorithm on this path, not just leave the validation loop. This design makes one validation pass and one calculation pass so that invalid baskets are rejected before any subtotal calculation. A one-pass implementation could combine validation and accumulation with careful handling of partial internal state, but that is not required here.

The named operation `calculate_discount` is defined in Section 6. It contains the eligibility decision. Sequence orders validation, summation, discount calculation and presentation. Iteration performs validation and summation over individual items. Selection chooses rejection or continuation and determines the discount. Abstraction lets the main algorithm refer to the discount calculation by name.

### 7.3 Flowchart — discount path

The following text flowchart is the successful-input calculation after the basket-level and per-price validation in Section 7.2. A rejected basket takes the separate rejection path before this chart begins.

```text
                    (START: validated basket)
                               |
                               v
                      [subtotal <- 0]
                               |
                               v
              +----> <Any unprocessed price?>
              |          | Yes           | No
              |          v               |
              |    [Read next price]     |
              |          |               |
              |          v               |
              +---- [Add to subtotal]    |
                                         v
                            <subtotal >= 10000?>
                              | Yes           | No
                              v               v
                  [discount <- subtotal    [discount <- 0]
                           DIV 10]             |
                              |                |
                              +-------+--------+
                                      v
                        [payable <- subtotal - discount]
                                      |
                                      v
                        / Output subtotal, discount, payable /
                                      |
                                      v
                                    (END)
```

The addition box returns only to the unprocessed-price decision. The No branch alone continues to the discount decision. The simplified loop graph gives the same edges:

```text
Check for next price --Yes--> Read next price --> Add price --> Check for next price
Check for next price --No--> Evaluate discount threshold
```

Use an oval for start/end, rectangles for operations, diamonds for decisions, parallelograms for input/output and arrows for direction. Label the decision exits. Flowcharts are design representations rather than programs executed by Python. Detailed notation, layout and dry-run techniques are covered in the designated later lesson.

### 7.4 Predict boundary results

Write the expected result before executing any code. Compute the percentage by hand using whole paise. The expected table is an independent specification of behavior, not an observed execution log.

| Case | Prices | Subtotal | Discount | Payable | Why |
|---|---|---:|---:|---:|---|
| D01 | [9999] | 9999 | 0 | 9999 | Immediately below threshold |
| D02 | [10000] | 10000 | 1000 | 9000 | Exactly at threshold |
| D03 | [10001] | 10001 | 1000 | 9001 | Immediately above; fraction rounded down |
| D04 | [2500, 3500, 3000, 1000] | 10000 | 1000 | 9000 | Aggregation reaches threshold |
| D05 | [] | 0 | 0 | 0 | Zero iterations |
| D06 | [0, 0] | 0 | 0 | 0 | Zero prices are valid |
| D07 | [100000] repeated ten times | 1000000 | 100000 | 900000 | Maximum valid basket |
| D08 | [10009] | 10009 | 1000 | 9009 | Round fractional discount down |
| D09 | [10010] | 10010 | 1001 | 9009 | Next whole-paise discount |
| D10 | [6000, 6000] | 12000 | 1200 | 10800 | Discount applies to total, not each item |

Notice that D08 and D09 yield the same payable amount despite different subtotals because the discount increases by one paise at D09. Do not mistake equal outputs for a calculation defect without checking the policy.

The threshold creates an intentional discontinuity: D01 costs 9,999 paise and D02 costs 9,000 paise. A larger order can have a smaller payable amount immediately at the threshold. This follows the exercise's all-subtotal discount policy. Real stakeholders may prefer a different policy; changing that behavior requires changing the requirements, not secretly adjusting the code.

### 7.5 Dry run of D04

| Step | Subtotal | Discount | Payable | Explanation |
|---|---:|---:|---:|---|
| Validate | — | — | — | Four integer prices in range |
| Initialize | 0 | — | — | Starting value |
| Process 2500 | 2500 | — | — | First addition |
| Process 3500 | 6000 | — | — | Second addition |
| Process 3000 | 9000 | — | — | Third addition |
| Process 1000 | 10000 | — | — | Fourth addition |
| Collection exhausted | 10000 | — | — | No further price |
| Threshold check: true | 10000 | 1000 | — | Divide subtotal by 10 |
| Subtraction | 10000 | 1000 | 9000 | Compute payable |
| Display | 10000 | 1000 | 9000 | Successful output |

For D01 the loop completes with subtotal 9999 and the false branch assigns zero. For D02 it completes with 10000 and the true branch assigns 1000. For D03 the true branch also assigns 1000 because 10001 divided by 10 yields 1000 whole paise and a fraction discarded by policy. Draw a path for all three; do not simply recalculate the total.

## 8. Guided practical lab — implement or simulate

### 8.1 Lab A: valid-input implementation preview

Use the following complete standalone Python script after completing the paper algorithm. The first line supplies a known-valid synthetic fixture. This preview covers R3–R7 for valid input only; R1–R2 are specified on paper and deliberately not implemented here. No raw user input, file, network or real payment processing is involved.

```python
prices = [2500, 3500, 3000, 1000]
subtotal = 0
for price in prices:
    subtotal = subtotal + price

if subtotal >= 10000:
    discount = subtotal // 10
else:
    discount = 0

payable = subtotal - discount
print("Subtotal:", subtotal)
print("Discount:", discount)
print("Payable:", payable)
```

Expected output (all numbers are paise):

```text
Subtotal: 10000
Discount: 1000
Payable: 9000
```

1. Save the snippet in a disposable learning folder as `discount_preview.py` (not a new curriculum file).
2. Record your actual interpreter version with `python --version` or your already configured platform equivalent (`python3 --version` or `py -3 --version`). Use the same interpreter to execute the script.
3. Write down the expected three output values for D01–D10 from Section 7 before running them. Replace only the `prices` fixture for each case. For D07, enter ten occurrences of `100000` explicitly.
4. Run using `python discount_preview.py` or the equivalent for your selected interpreter. Capture actual output and compare the three values, not merely the process exit status.
5. If the values differ, trace the subtotal, condition result and discount to find the first divergence. Re-run the original case after a correction.
6. Explain why this script must not be presented as a fully validated billing program.

### 8.2 Lab B: use the named abstraction

After the previous lab, compare this version on paper and then execute it with the same valid fixtures. The outer algorithm uses the discount contract from Section 6 rather than spelling out the eligibility rule inline.

```python
def calculate_discount(subtotal):
    if subtotal >= 10000:
        return subtotal // 10
    else:
        return 0

prices = [2500, 3500, 3000, 1000]
subtotal = 0
for price in prices:
    subtotal = subtotal + price

discount = calculate_discount(subtotal)
payable = subtotal - discount
print("Subtotal:", subtotal)
print("Discount:", discount)
print("Payable:", payable)
```

Expected output for the default fixture is identical to Lab A. Compare both scripts against the independently predicted values, not just against one another. Two implementations can agree and both be wrong. Identify the interface of `calculate_discount` and explain which responsibilities remain outside it. Do not introduce classes or additional helpers for this exercise.

### 8.3 Lab C: paper-based negative tests

The complete contract must reject the following inputs before summation. The introductory scripts have a narrower scope and are not designed to reject them. Do not pass these values to a real service or treat the previews as validating them. Simulate the full pseudocode and mark this as manual verification.

| Case | Input | Expected outcome | Earliest decision |
|---|---|---|---|
| N01 | Missing list | Invalid basket | Missing input/type check |
| N02 | Text `"10000"` instead of a list | Invalid basket | List type check |
| N03 | [1000, -1] | Invalid basket | Range check on second element |
| N04 | [100001] | Invalid basket | Upper price bound |
| N05 | ["10000"] | Invalid basket | Element type check |
| N06 | [True] | Invalid basket | Boolean exclusion |
| N07 | [1.5] | Invalid basket | Element type check |
| N08 | Eleven zero prices | Invalid basket | Basket size check |
| N09 | [None] | Invalid basket | Element type check |
| N10 | [1000, 2000, "bad"] | Invalid basket | Type check on third element |

Python's Boolean type is related to integers, but our contract explicitly excludes Boolean prices. A later implementation must enforce the exact domain rather than relying only on arithmetic accepting an object. For now, the type and range decisions are design requirements, not a claim of executable validation.

### 8.4 Evidence record

Copy this table into your personal study notes. Leave actual result fields blank until you perform the activity.

| Case | Expected values or rejection | Actual output or simulated path | Evidence type | Pass / mismatch | Explanation |
|---|---|---|---|---|---|
| D01 | 9999, 0, 9999 | | | | |
| D02 | 10000, 1000, 9000 | | | | |
| D03 | 10001, 1000, 9001 | | | | |
| D05 | 0, 0, 0 | | | | |
| N03 | Invalid basket | | Paper trace | | |
| N06 | Invalid basket | | Paper trace | | |
| Independent variation | Write before execution | | | | |

Extend the table to include the other cases. Record the date, Python version, script version or snapshot, commands, any failure and the corrected output. Distinguish predictions, paper simulations and observed executions. Keep the original expected results when investigating discrepancies; change them only if you discover and document a genuine requirement or oracle error.

## 9. Debugging by reasoning about control flow

The most useful question is not simply “what line is wrong?” but “at what step does the observed state first differ from the required state?” Use the threshold, loop update and output path as diagnostic boundaries.

### 9.1 Deliberate boundary defect

The next complete snippet intentionally implements the wrong comparison. Predict its output at the threshold before running it.

```python
subtotal = 10000
if subtotal > 10000:
    discount = subtotal // 10
else:
    discount = 0
print(subtotal - discount)
```

Observed behavior to expect from the defective logic: `10000`. Required result: `9000`. The first divergence is the eligibility decision, not the division or subtraction. Repair the comparison to `>=`, then recheck 9999, 10000 and 10001. A single happy-path test above the threshold would not detect this defect.

### 9.2 Common mistakes and their diagnostic signatures

| Defect | Symptom | Diagnosis and correction |
|---|---|---|
| Initialize subtotal inside the loop | Only the last price remains; empty list may leave a name unassigned | Initialize once before iteration. |
| Use assignment to the current price instead of addition | Earlier values are lost | Trace the accumulator before and after each update. |
| Use `>` for an inclusive threshold | Exact threshold fails | Compare the condition with the policy and test neighbors. |
| Forget to assign zero in the false branch | Discount may be unbound or stale | Ensure every continuing path produces a defined result. |
| Print from inside the accumulation loop | Several partial totals appear | Place final output after repetition. |
| Omit a countdown update | Repeated state; loop may not terminate | Trace safely on paper, define progress and stop conditions. |
| Compare per-item price rather than subtotal | Multi-item order is classified incorrectly | Apply the policy after aggregation. |
| Hide rounding in an undocumented helper | Different consumers assume different financial behavior | Make rounding explicit in the operation contract. |
| Treat preview script as a validator | Invalid input may fail or silently produce a value | Keep input validation and its failure outcomes explicit. |

For a suspected nonterminating loop, do not repeatedly execute the defect. If an accidental local run is stuck, stop it using your terminal/editor's interrupt mechanism (often Ctrl+C in a terminal). Record what happened; do not allow it to consume resources unattended.

## 10. Engineering applications and trade-offs

These examples illustrate control-flow designs, not complete production implementations.

| Domain | Sequence | Selection | Iteration | Abstraction |
|---|---|---|---|---|
| Expense ledger CLI | Read and validate before calculation | Accept or reject a transaction | Aggregate permitted entries | Named total calculation |
| Data-quality pipeline | Parse, validate, transform, report | Route malformed records according to policy | Process each record in a finite batch | Record validation contract |
| ML feature preparation | Load, validate, transform | Apply a documented missing-value policy | Transform each example | Reusable feature transformation |
| AI workflow | Check permissions before an action | Escalate an uncertain decision to a human | Process bounded work items | Named decision or tool interface |
| Operations automation | Inspect current state before changing it | Skip or apply a permitted change | Inspect a finite set of resources | Resource-checking operation |

### 10.1 Worked transfer example: synthetic data-quality batch

A pipeline receives a bounded batch of four numeric measurements: `[12, -1, 0, 7]`. The policy for this exercise is to accept nonnegative integers and separately count rejected negative measurements. Inputs are assumed to be integers for this paper task. An empty batch is valid.

```text
accepted_count ← 0
rejected_count ← 0
accepted_total ← 0
FOR EACH measurement IN batch DO
    IF measurement >= 0 THEN
        accepted_count ← accepted_count + 1
        accepted_total ← accepted_total + measurement
    ELSE
        rejected_count ← rejected_count + 1
    END IF
END FOR
OUTPUT accepted_count, rejected_count, accepted_total
```

| Measurement | Decision | Accepted count | Rejected count | Accepted total |
|---:|---|---:|---:|---:|
| 12 | Accept | 1 | 0 | 12 |
| -1 | Reject | 1 | 1 | 12 |
| 0 | Accept | 2 | 1 | 12 |
| 7 | Accept | 3 | 1 | 19 |

Expected output is (3, 1, 19). The sum of the two counts is 4, the number of processed items. Zero is accepted, not confused with missing data. A named `classify_measurement` operation could hide the validity rule while preserving the contract. This policy differs from the basket example: invalid records are counted individually rather than rejecting the entire batch. That is a requirements choice, not an inherent property of a loop.

In ML engineering, a similar structure can check dataset records before training. However, actual preprocessing requires an explicit schema, a missing-value policy, reproducible transformations and evaluation for effects on the resulting dataset. Silently dropping invalid rows can bias downstream results. Detailed data engineering and model evaluation belong to later disciplines.

### 10.2 Why an AI workflow needs explicit boundaries

A workflow that asks an AI system to propose a next action cannot treat the proposal as authorized merely because it has been generated. An example design may check whether an action is within its permitted scope, select an allowed or review path, and stop after a bounded number of attempts. Such checks are deterministic constraints around a potentially uncertain component. In this lesson model the workflow only on paper; do not call external APIs, use real credentials or execute actions. Actual authorization, tool execution and recovery are later engineering topics.

### 10.3 Trade-offs

Sequence is simple and predictable but cannot alone express alternative outcomes or varying work counts. Selection makes policy explicit but many deeply nested decisions can be difficult to review. Iteration avoids duplicate operations but requires progress, bounded work where appropriate, and careful state updates. Abstraction reduces cognitive load but can obscure crucial behavior if the contract is incomplete. Prefer the simplest structure that faithfully implements the requirements.

## 11. Independent exercises — do not consult solutions initially

Complete the paper design before coding. Use a fresh local script or simulate it. Record expected results before implementation, then record actual or simulated behavior and any correction. Solutions are not provided for the independent variations; the acceptance cases below are test requirements, not implementation recipes.

### Exercise 1 — changed discount policy

Change the worked example so that eligibility starts at 15,000 paise, and the eligible discount is 5% rounded down to whole paise. Keep the basket rules and output contract unchanged. Design a new flowchart and a named calculation operation. Produce a trace for each of these baskets: `[14999]`, `[15000]`, `[15001]`, `[8000, 7000]`, `[]` and `[-1]`. Explain which parts of the main algorithm need to change and which can stay the same. Derive the expected monetary values manually. Identify the rounding boundary and use one additional valid input of your own.

### Exercise 2 — inventory threshold

A list of requested quantities must contain at most five nonnegative integers, each at most 20. Starting stock is 30. The order is accepted only if its total requested quantity is positive and no more than available stock. Reject malformed lists before computing an order total. For a valid but declined order, report declined and leave stock unchanged. For an accepted order, report accepted and the remaining stock. Design pseudocode, a flowchart and traces for totals 0, 29, 30 and 31, plus an invalid quantity. Extract a named eligibility operation with inputs and outputs. Use a paper simulation if the syntax is beyond your current ability.

### Exercise 3 — bounded processing

A synthetic job has initially zero to five tasks remaining. Each iteration completes exactly one task and decreases the remaining count by one. Design a loop that terminates, and produce traces for initial counts 0, 1 and 5. Explain why the loop cannot run more than five times for valid input. Then identify what would happen if the update were accidentally reversed. Do not execute a nonterminating variant; trace the first few steps on paper.

### Exercise 4 — data-cleaning variation

For the numeric batch in Section 10, change the permitted range to 0 through 10 inclusive, retaining the individual rejection policy. Write a new named decision contract and redesign the pseudocode. Test `[12, -1, 0, 7]`, `[0, 10, 11]`, an empty batch and a batch of all invalid integers. Predict accepted count, rejected count and accepted total. Explain why the entire batch should not be rejected merely because it contains a value outside the allowed range in this exercise.

### Exercise 5 — distinguish abstraction from extra layers

Review a design that calls `do_everything` with a basket and then prints the result, but does not specify what the operation does or how it handles invalid input. Write a clearer contract for a calculation-only operation. Explain why the vague abstraction makes independent testing difficult. Do not solve this by introducing a class hierarchy or framework. Compare the benefit of a named calculation with the cost of wrapping every arithmetic operation.

### Independent deliverables

- One requirement and contract sheet for the changed discount policy.
- A complete flowchart with labeled decision branches and a loop back edge.
- Trace tables for the assigned cases, including at least one zero-iteration case and one rejected case.
- A named-operation contract with visible rounding and failure boundaries.
- A runnable valid-input implementation or explicitly labeled paper simulation.
- A comparison of predicted and observed/simulated results, including at least one independently chosen variation.
- An explanation of any mismatch, correction and regression check.

## 12. Knowledge assessment and mastery verification

Attempt these questions without consulting the explanations. Then use the answer checkpoints to diagnose gaps.

| Question | Answer checkpoint |
|---|---|
| 1. What is sequence? | Ordered execution respecting dependencies. |
| 2. How does selection differ from iteration? | Selection chooses a path; iteration repeats work. |
| 3. Why is `>=` appropriate for an inclusive threshold? | Equality is included in the policy. |
| 4. What happens if a pre-test loop's condition starts false? | The body runs zero times. |
| 5. Why initialize the sum before the loop? | The accumulator must represent all processed items, starting at zero. |
| 6. Why does the bounded countdown finish? | The nonnegative remaining count decreases until it reaches zero. |
| 7. What distinguishes abstraction from a control structure? | It is a design technique that manages detail through a meaningful interface. |
| 8. What is hidden and what stays visible in `calculate_discount`? | Internal implementation is hidden at the call site; input domain, policy, output and side effects remain specified. |
| 9. Why can two implementations agree but still be wrong? | They may share the same incorrect interpretation of the requirements. |
| 10. Why is an empty valid basket different from missing data? | The contract permits zero elements but requires a list to be supplied. |
| 11. Why can a valid-input preview not prove complete validation? | It assumes a domain without enforcing its rejection rules. |
| 12. What evidence is needed after changing a rule? | Updated specification, independent expected cases, trace/execution and comparison including regression checks. |

Use the following local lesson rubric (a study aid, not a replacement for the module-level completion gate). Score 0 for not demonstrated, 1 for demonstrated only with guidance or incomplete, and 2 for independently correct with evidence.

| Competency | Evidence required for score 2 | Score |
|---|---|---|
| Sequence | Trace a new sequence and explain one dependency | |
| Selection | Correct paths below, at and above a new threshold | |
| Iteration | Correct accumulator and zero-iteration trace | |
| Termination | Explain bounded progress and diagnose missing update | |
| Abstraction | Specify a meaningful operation with input/output contract | |
| Integrated design | Correct flowchart, pseudocode and independent variation | |
| Verification | Expected vs actual/simulated results and failure reasoning | |
| Independent engineering judgment | Explain design, limitation and correction without AI | |

For this lesson's independent mastery check, aim for 2 in every row. A high total does not compensate for an unresolved conceptual gap. A copied trace, fabricated execution evidence or unsafe unbounded run cannot demonstrate mastery. If an interpreter is unavailable, a paper simulation can demonstrate the reasoning objectives, but actual execution evidence remains pending. Revisit any weak row and repeat with a fresh example, not a memorized answer. Do not mark the entire module or stage complete from this lesson alone.

## 13. Summary and downstream handoff

The execution path of a simple program can be described using ordered steps, decisions and repetitions. A decision chooses which steps execute based on the current state; a loop repeats steps until its work or stopping condition is satisfied. Abstraction names a meaningful responsibility and makes its contract visible without exposing every implementation detail at every call site.

The discount exercise combined these ideas in a single design. Validation determines whether computation may proceed. Iteration sums the prices. Selection implements the eligibility policy. Sequence connects the steps, and the named discount operation isolates one calculation. The below/at/above-threshold tests demonstrate why policy wording matters. The empty-basket test demonstrates why loop initialization matters. Negative-case traces demonstrate why a valid-input preview is not a complete program.

The next scheduled lesson is [05 — Problem Decomposition](../SC02-Problem-Decomposition-State-and-Program-Modelling/05-problem-decomposition.md), which develops the identification of responsibilities and their dependencies. The subsequent `07-pseudocode-flowcharts-and-dry-runs.md` and `08-state-and-state-modelling.md` deepen design representations and state reasoning. Detailed contracts, edge cases, loop invariants and correctness reasoning are covered by the designated SC03 lessons. Python control-flow syntax, Boolean logic and iteration utilities belong to Module 03; function design, argument binding and scope belong to Module 04. This lesson introduces their purpose without replacing them.

The module project `../Projects/01-trace-and-test-a-small-business-rule-algorithm.md` will bring these reasoning habits together after its prerequisites are satisfied. Stage-level repositories such as the expense ledger, data-quality pipeline and rule-based risk-review engine will later apply these patterns. Do not begin full project implementation solely because this introductory lesson is complete.

Before progressing, retain your own flowchart, trace, named operation contract, evidence table and independent variation. Be prepared to explain exactly why each operation occurs, which paths are possible, how repetition stops and which details the abstraction promises to preserve.
