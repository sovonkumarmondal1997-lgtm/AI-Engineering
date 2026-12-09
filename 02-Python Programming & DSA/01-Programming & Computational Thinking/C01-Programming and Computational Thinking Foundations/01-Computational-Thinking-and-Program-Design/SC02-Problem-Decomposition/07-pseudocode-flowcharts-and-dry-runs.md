# 07 — Pseudocode, Flowcharts, and Dry Runs

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC02-Problem-Decomposition-State-and-Program-Modelling/`  
**Level:** Beginner → foundational engineering reasoning  
**Suggested study time:** 150–210 minutes, excluding remediation

## 1. Purpose and learning outcomes

Suppose a business asks you to write a program that accepts eligible orders. What does eligible mean? Does an order worth exactly ₹100 qualify? What if the product is unavailable? What if the amount is missing? If you start typing Python immediately, you may accidentally make these decisions yourself, write a program that runs successfully, and still implement the wrong policy.

Engineering starts with making the intended behavior understandable and checkable. This lesson teaches three complementary representations of that behavior:

- **Pseudocode:** a structured, human-readable description of an algorithm, independent of a particular programming language.
- **Flowchart:** a graphical representation of operations, decisions and the paths between them.
- **Dry run:** a manual simulation of the algorithm for a specific input, tracking which operations execute, how values change and what result is produced.

They are different tools for understanding the same computation. None replaces a clear requirement, and none by itself proves that the implementation works for every possible input. Used together, they help discover mistakes before implementation and locate discrepancies after it.

This lesson follows problem decomposition. You have already learned to divide a problem into responsibilities with explicit inputs, outputs and dependencies. You will now describe how these responsibilities actually execute. This prepares you for program state modelling, formal correctness reasoning, and the module project involving a small business-rule algorithm.

By the end, you should be able to:

- Distinguish a requirement, an algorithm, pseudocode, a flowchart, a trace and executable code.
- Write pseudocode with unambiguous assignments, conditions, input/output operations and stopping rules.
- Use common flowchart symbols and labelled decision arrows to represent sequence, selection and iteration.
- Translate an informal business request into an explicit algorithm without silently inventing business policy.
- Manually track values and program state using execution-tracing tables.
- Identify uninitialized values, missing branches, incorrect comparison operators, stale values and nonterminating loops.
- Predict normal, boundary and rejected outcomes before executing Python.
- Translate an approved design into a small executable program, compare behavior against independent expected results, and correct discrepancies.
- Change one requirement independently, update all representations consistently, and explain the resulting behavior.

## 2. Prerequisites and learning method

Review the following curriculum files if necessary:

- [01 — Algorithms, Programs, and Data](../SC01-Computation-Expressions-and-Control-Basics/01-algorithms-programs-and-data.md)
- [02 — Values, Expressions, Statements, and Variables](../SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md)
- [03 — Input, Process, and Output](../SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md)
- [04 — Sequence, Selection, Iteration, and Abstraction](../SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md)
- [05 — Problem Decomposition](05-problem-decomposition.md)

Basic arithmetic, simple comparisons and the idea that variables can change during execution are sufficient to begin. The earlier Computer Fundamentals lessons on computation, Boolean logic and instruction execution provide useful intuition. You do not need to understand assembly language or processor internals to perform a dry run. Detailed Python control-flow syntax and function semantics belong to later modules; the code here is a guided preview.

### 2.1 Readiness check

| Question | Expected understanding |
|---|---|
| What is an algorithm? | A procedure for solving a specified computational problem. |
| If `x = 3`, then `y = x + 2`, then `x = 9`, what is `y`? | 5, because it is a previously computed value. |
| What does a condition do? | Determines which execution path is taken. |
| What is the difference between an empty collection and an invalid input? | Emptiness may be valid; invalidity depends on the defined input contract. |
| Why separate validation from calculation? | So calculations can rely on established assumptions. |

If you cannot answer a question without guessing, revisit the corresponding prerequisite and write a small trace before continuing.

### 2.2 How to study

Use the following workflow for every problem in this lesson:

```text
Understand the request
        ↓
Clarify inputs, units, rules and outputs
        ↓
Write the algorithm in pseudocode
        ↓
Draw the control-flow paths
        ↓
Write expected outcomes from the requirements
        ↓
Dry-run the algorithm on paper
        ↓
Correct ambiguities or discrepancies
        ↓
Implement or simulate the corrected design
        ↓
Compare observed results with independent expectations
        ↓
Change one requirement and repeat independently
```

Do not copy the Python program before completing the paper exercise. In the guided examples, cover the supplied trace and expected result tables while attempting your own version, then use them to check your reasoning. For independent exercises, do not ask a coding agent to supply the design, trace or solution. Record the evidence yourself first.

## 3. Pseudocode: describing an algorithm before choosing syntax

### 3.1 What pseudocode is and what it is not

A natural-language request describes an outcome: for example, “calculate the amount payable.” An algorithm defines the operations that produce it. Pseudocode expresses those operations in a format that a person can follow without having to know a particular programming language. It is not an executable file and does not automatically have the formal semantics of Python.

There is no single universal pseudocode syntax. Different textbooks, teams and examination systems use different conventions. What matters is that the notation is explained, used consistently and sufficiently precise for the intended audience to predict execution. In particular, pseudocode should not be an ambiguous collection of intentions such as “handle errors appropriately” when the handling policy is part of the requirement.

Consider the request “calculate the total of two prices in paise.”

```text
READ first_price, second_price
SET total ← first_price + second_price
OUTPUT total
```

This sketch deliberately assumes the prices have already been validated. The full algorithm must establish that assumption or state it in its contract. A reader knows the input values, operation and output, but the sketch does not imply a console, a database or any particular language.

Its Python equivalent for fixed valid example data is:

```python
first_price = 1250
second_price = 750
total = first_price + second_price
print(total)
```

Expected output:

```text
2000
```

The algorithm is the computation, not the exact spelling of the statements. Another implementation could use a function receiving the two values and returning their sum, rather than printing it. Whether that is equivalent depends on the specified interface; a function return and terminal output are not the same observable action.

### 3.2 Notation used in this lesson

| Pseudocode notation | Meaning | Python preview |
|---|---|---|
| `READ x` | Acquire an input from the declared boundary | A parameter or an input operation |
| `SET x ← expression` | Evaluate the expression and assign its result | `x = expression` |
| `x = y` inside a condition | Compare values for equality | `x == y` |
| `x ≥ y` | Greater than or equal | `x >= y` |
| `IF condition THEN` | Execute a branch when its condition is true | `if condition:` |
| `ELSE` / `END IF` | Alternative branch / end of selection | `else:` / indentation ends |
| `FOR EACH item IN collection` | Visit each item in the collection's specified order | `for item in collection:` |
| `WHILE condition DO` | Repeat while the condition is true | `while condition:` |
| `END FOR` / `END WHILE` | End of loop body, not necessarily end of repetition | Indentation ends |
| `RETURN result` | Finish the current algorithm call with a result | `return result` inside a function |
| `OUTPUT value` | Present or emit a value at the declared output boundary | `print(value)` in a console example |
| `REJECT reason` | Produce the declared failure result and stop this algorithm | For this lesson, return a rejection status |

`←` is an assignment arrow, not Python syntax. Mathematical equality in a pseudocode condition is translated to Python `==`, not `=`. The terms `READ`, `RETURN` and `OUTPUT` are not interchangeable. This lesson uses `RETURN` when the caller receives a result and `OUTPUT` when the program visibly presents it. Indentation makes the scope of branches and loops readable even when explicit end markers are present.

### 3.3 Properties of useful pseudocode

A design should state the domain of its inputs, initialize values before reading them, specify decisions as questions with evaluable conditions, describe each outcome and show where execution ends. It should make units explicit: `subtotal_paise` is more informative than `amount` when money might be represented in rupees or paise. It should also make repeated operations finite for permitted inputs, rather than using an unspecified instruction to repeat until something works.

A vague version of a rule might say:

```text
IF the order is large enough THEN
    accept the order
```

The threshold is missing, equality is unspecified, the input type is unknown, and no outcome is defined for the false branch. A more precise sketch, assuming an already validated integer `subtotal_paise`, is:

```text
IF subtotal_paise ≥ 10000 THEN
    RETURN "ELIGIBLE"
ELSE
    RETURN "INELIGIBLE"
END IF
```

This is precise about the monetary rule, but it is not yet the full order policy if stock availability also matters. Precision in an incomplete algorithm does not make it complete. Later in this lesson you will add the other required decisions and reject invalid inputs.

### 3.4 How much detail should you include?

Choose a level of detail that lets you answer the next engineering question. A high-level plan can say `VALIDATE order` when the validation contract is defined elsewhere. A beginner learning validation must also be able to expand that step into concrete checks. Conversely, pseudocode need not repeat every Python indentation rule or describe machine instructions. Unnecessary detail makes a design harder to review and creates more places that must be updated when a requirement changes.

A useful review question is: could two people independently implement this pseudocode and produce the same required observable results? If not, identify which information they are missing. Different internal implementations may legitimately satisfy the same contract, so the aim is agreed behavior, not necessarily identical code.

## 4. Flowcharts: making execution paths visible

### 4.1 Common symbols

A flowchart uses shapes and directed edges to communicate the order and conditions under which operations occur. The following conventions are enough for foundational program design. Other notations exist; this is not a complete formal flowchart standard.

| Symbol | Purpose | Example |
|---|---|---|
| Oval or rounded terminator | Start or end of the specified process | Start, End |
| Rectangle | Processing operation | `SET total ← total + price` |
| Diamond | Decision with labelled outgoing paths | Is `subtotal_paise ≥ 10000`? |
| Parallelogram | Input or output | Read prices; return status |
| Arrow | Direction of control flow | After validation, go to calculation |
| Small circle / labelled connector | Continue a path elsewhere in a diagram | Connector A |

A decision label should be a question or predicate, not an unexplained word such as “eligibility.” Each outgoing edge must identify the outcome that selects it. For a Boolean decision, use `Yes` and `No` or `True` and `False` consistently. A process box describes an operation; it does not silently decide which path to follow.

Here is a small text legend that remains readable in a plain Markdown viewer:

```text
 ( Start/End )     terminator
 [ Operation ]     process
 < Question? >     decision (diamond represented in text)
 / Input/Output /  data boundary (parallelogram represented in text)
       ↓           directed control flow
```

The diagrams in this lesson use Mermaid notation as an optional rendering convenience. If your Markdown viewer does not render Mermaid, read the node labels and arrows as text or draw the corresponding shapes on paper. You do not need to install any tool or send data to an external diagram service.

### 4.2 Sequence

The sum-of-two-prices example uses ordered execution. The addition must occur after the two prices are available, and presentation must occur after the total has been computed.

```mermaid
flowchart TD
    A([Start]) --> B[/Read two validated prices/]
    B --> C[Calculate total in paise]
    C --> D[/Output total/]
    D --> E([End])
```

Following arrows is not the same as physically moving through CPU hardware. This diagram models the algorithm's logical control flow. The interpreter and operating system implement execution at different abstraction levels, which are not represented here.

### 4.3 Selection

```mermaid
flowchart TD
    A([Start]) --> B[/Read validated subtotal/]
    B --> C{Subtotal at least 10000 paise?}
    C -- Yes --> D[/Return ELIGIBLE/]
    C -- No --> E[/Return INELIGIBLE/]
    D --> F([End])
    E --> F
```

Each possible Boolean outcome leads to exactly one branch. At the shared end the algorithm is finished; it does not execute the other return node. A merge point means different paths may arrive there, not that every incoming path must execute before continuing.

### 4.4 Iteration

A loop repeats a body and returns control to the loop decision. As a warm-up, consider a validated finite list of prices. Initialize `total` and `index` to zero. While `index` is less than the number of prices, add the price at that position and increment the index. Once the condition is false, output the total.

```mermaid
flowchart TD
    A([Start]) --> B[/Read validated list of prices/]
    B --> C[Set total and index to 0]
    C --> D{Index less than number of prices?}
    D -- Yes --> E[Add current price to total]
    E --> F[Increment index by 1]
    F --> D
    D -- No --> G[/Output total/]
    G --> H([End])
```

The loop-back arrow is essential. Without it the chart would represent a single decision rather than iteration. The `No` branch is equally important: it defines the path that is taken when there is no more work. If the list is empty, the first decision is false; zero iterations occur and the total remains zero. If the index update is missing, the same item may be processed repeatedly without termination for a nonempty list. The design must explicitly define progress and the stopping condition.

### 4.5 Constructing and reviewing your own flowchart

First define where the process begins and ends. List actions in the order implied by the requirements, insert decision diamonds where a choice must be made, and connect all outcomes with labelled arrows. Identify any path that leads to a dead end, returns to an earlier step, or reaches a success output without establishing its assumptions. Then walk the chart using actual example values, not merely the intended story.

A chart is a communication tool, not proof of behavior. A diagram can have a visually complete path but still contain the wrong comparison or missing requirement. A beautiful chart with an undefined decision is less useful than a rough paper diagram that fully specifies the rule. For large systems, use multiple charts with clearly defined boundaries instead of drawing every function and every statement in one enormous diagram.

## 5. Dry runs: manually simulating execution

### 5.1 What to track

A dry run applies the specified semantics of each instruction to concrete values without asking the interpreter to execute the program. It is a manual prediction. The term is also used in operations for software modes that preview changes without applying them; that is not the meaning used here. A hand trace does not prove that a program executed or that no real-world changes occurred.

Program state, for this lesson, means the relevant information at a particular point: the current variable bindings, the next instruction, and any outputs already produced. We represent only the information necessary to follow the algorithm. A trace table is not a complete memory dump and does not claim anything about Python object addresses or CPU registers. Detailed state modelling follows in Lesson 08.

Use the following procedure:

1. Choose a specific input and write the expected final result independently from the requirement.
2. Number the operations or assign stable labels to decisions.
3. Record the starting values; mark any value that has not been assigned as `—` (not yet assigned), rather than zero or `None`.
4. Follow the actual next operation. Evaluate its expression using the current values.
5. Record changes after the operation, including evaluated conditions and emitted output.
6. For a loop, record each relevant condition check, repeated body and final false condition.
7. For a branch, record the path taken; do not execute the unselected path in your imagination.
8. Stop at the specified end and compare the predicted result with the independently expected result. Investigate the first divergence if they disagree.

Use a consistent row convention. In this lesson, values in a row are the values **after** the labelled operation or condition evaluation. A condition itself need not change any tracked value. `—` in a decision column means that no condition is evaluated on that row. A skipped operation gets no execution row unless you explicitly label it skipped.

### 5.2 Warm-up: tracing sequence and rebinding

```text
S1  SET x ← 3
S2  SET y ← x + 2
S3  SET x ← 9
S4  OUTPUT y
```

| Step | x | y | Output so far |
|---|---:|---:|---|
| Initial | — | — | None |
| S1 | 3 | — | None |
| S2 | 3 | 5 | None |
| S3 | 9 | 5 | None |
| S4 | 9 | 5 | `5` |

At S2, the old value of `x` participates in the expression. At S3, `x` is rebound to a different integer. `y` is not a continuously recalculated formula; it still has the previously computed value. If you predicted 11, the dry run helps locate the misconception. You can explain the error before using a debugger.

### 5.3 Warm-up: tracing a loop

The iteration chart in Section 4.4 corresponds to the following pseudocode. The indexing convention here is zero-based: the first element has position 0.

```text
L1  SET total ← 0
L2  SET index ← 0
L3  WHILE index < length(prices) DO
L4      SET total ← total + prices[index]
L5      SET index ← index + 1
    END WHILE
L6  OUTPUT total
```

Assume `prices = [1250, 750, 500]`, already validated, and independently calculate the expected total as 2500 paise.

| Step | index | total (paise) | Condition result | Output |
|---|---:|---:|---|---|
| Initial | — | — | — | — |
| L1 | — | 0 | — | — |
| L2 | 0 | 0 | — | — |
| L3 | 0 | 0 | True (0 < 3) | — |
| L4 | 0 | 1250 | — | — |
| L5 | 1 | 1250 | — | — |
| L3 | 1 | 1250 | True (1 < 3) | — |
| L4 | 1 | 2000 | — | — |
| L5 | 2 | 2000 | — | — |
| L3 | 2 | 2000 | True (2 < 3) | — |
| L4 | 2 | 2500 | — | — |
| L5 | 3 | 2500 | — | — |
| L3 | 3 | 2500 | False (3 < 3) | — |
| L6 | 3 | 2500 | — | `2500` |

Notice that the final condition is evaluated even though no fourth element is read. With three elements, there are three body executions and four condition checks in this particular loop. This is not a claim about how many CPU instructions execute. The extra false check is evidence of the stopping behavior in the algorithm. At the moment `index` reaches 3, it equals the list length, so `prices[3]` would be an invalid index; the false decision protects the access.

The corresponding Python preview is:

```python
prices = [1250, 750, 500]
total = 0
index = 0
while index < len(prices):
    total = total + prices[index]
    index = index + 1
print(total)
```

Expected output: `2500`. `len(prices)` returns the list's length; brackets with an index access an element. This demonstration assumes a validated list that is not modified during the loop. The `while` condition is evaluated before each body execution. Do not run a version that intentionally omits the index update: it can run indefinitely. Trace that defect on paper instead.

For an empty list, `0 < 0` is false immediately; no index access occurs. For a one-element list, the condition is true once and then false. These are useful independent checks because a trace of a three-element list alone does not establish how a loop handles emptiness or a single item.

## 6. Worked case study — designing an eligible-order algorithm

### 6.1 Resolve ambiguity before writing code

A fictional retailer asks: “An order is eligible if its value is high enough and stock is available.” This is a teaching scenario, not a real order acceptance or payment system. The earlier lessons used a discount threshold of 10,000 paise. We will reuse that number for familiarity, but the eligibility policy is a separate business rule: eligibility does not calculate or apply a discount.

The vague request does not tell us whether the threshold includes equality, what value is being compared, what counts as available stock, or how malformed input is handled. A professional engineer would ask the responsible stakeholder and record the answers. For this exercise, the following answers are explicitly stipulated as synthetic requirements.

| ID | Agreed requirement | Why it matters |
|---|---|---|
| R1 | The input is a subtotal in integer paise, before discounts, from 0 through 1,000,000 inclusive. | Makes the amount, unit and range precise; the upper bound matches the earlier ten-price basket. |
| R2 | Stock availability is a Boolean: exactly `True` or `False`. | A text value such as `"yes"` must not be silently interpreted. |
| R3 | Any unsupported input produces `INVALID`. Both fields must satisfy their contracts before eligibility is evaluated. | Distinguishes malformed input from a valid order that does not qualify. |
| R4 | A valid subtotal of at least 10,000 paise meets the monetary threshold. | Equality is explicitly included. |
| R5 | A valid order is `ELIGIBLE` only if the monetary threshold is met and stock is available. Otherwise return `INELIGIBLE`. | Both conditions are required. |
| R6 | Return one status string; do not modify the input, reserve stock, charge money or make an external request. | Defines the output and limits the side effects. |

The exact Python types are part of this teaching adapter: `type(subtotal_paise) is int` and `type(stock_available) is bool`. This excludes Boolean amounts, numeric strings, floating-point amounts and custom subclasses. It also excludes integers used as stock flags. In Python, `bool` is a subclass of `int`, so a check that accepts all instances of `int` alone would not enforce our stricter amount contract. Detailed type and identity semantics will be taught later.

A missing field is represented by `None` when a candidate is passed to the function. Calling the function with an omitted argument is a different interface error and is outside the supplied two-argument contract. An application that reads a file, API payload or terminal input must establish the required input boundary before invoking this function; do not claim this example provides those adapters.

Write the expected output domain on paper: `INVALID`, `INELIGIBLE`, `ELIGIBLE`. A valid subtotal of zero is not malformed. A stock flag of `False` is not missing. No status grants authority to place an order.

### 6.2 Decompose the solution and define dependencies

The earlier bill example separated validation, calculation and display. Here the design needs validation, eligibility assessment and an output boundary. We need not introduce a separate function for every comparison: the behavior is small enough for a single clear classifier. Conceptually the validation responsibility establishes assumptions, the eligibility responsibility evaluates the business policy, and the caller decides how to present the returned status.

| Responsibility | Contract |
|---|---|
| Validate | Given two candidate values, establish whether both meet R1 and R2; otherwise finish with `INVALID`. |
| Assess | Given valid values, determine whether the threshold and stock conditions both hold. |
| Return | Deliver exactly one of the three defined status strings to the caller. |

The validation step must precede assessment. Checking the threshold first would be unsafe for inputs such as `None` and would misclassify malformed stock values for orders below the threshold. The order of checks is therefore part of the intended algorithm, even though multiple equivalent implementations may exist.

### 6.3 First draft and ambiguity repair

A first draft could look like this:

```text
IF amount > 10000 AND stock THEN
    RETURN "ELIGIBLE"
ELSE
    RETURN "INELIGIBLE"
END IF
```

Do not implement it yet. Compare it with the agreed requirements:

- `amount` does not encode whether the value is in rupees or paise.
- `>` excludes exactly 10,000 despite R4.
- `stock` is not explicitly checked against its required Boolean domain.
- An invalid input has no separate output path.
- The evaluation order and validation policy are not specified.

For example, an order worth 10,000 paise with available stock should be eligible. The draft's comparison is false. This discrepancy can be found by hand before any Python is written. The missing invalid path is a separate defect that cannot be repaired by merely changing `>` to `≥`.

### 6.4 Corrected numbered pseudocode

For this representation `EXACT INTEGER` and `EXACT BOOLEAN` refer to the precise input-domain checks above; the stock decision is evaluated only after validation.

```text
ALGORITHM order_status(subtotal_paise, stock_available)
D1  IF subtotal_paise is not an EXACT INTEGER THEN
        RETURN "INVALID"
    END IF
D2  IF subtotal_paise < 0 OR subtotal_paise > 1000000 THEN
        RETURN "INVALID"
    END IF
D3  IF stock_available is not an EXACT BOOLEAN THEN
        RETURN "INVALID"
    END IF
D4  IF subtotal_paise < 10000 THEN
        RETURN "INELIGIBLE"
    END IF
D5  IF stock_available = FALSE THEN
        RETURN "INELIGIBLE"
    END IF
D6  RETURN "ELIGIBLE"
END ALGORITHM
```

D1 ensures that D2 and D4 compare integers, not unrelated types. D2 establishes the range. D3 ensures the stock input is valid even when the amount is low. D4 rejects only amounts below the threshold, so equality passes. D5 checks stock. D6 can be reached only if all earlier return paths were avoided. Since every input produces a return at one of these points, the procedure has no missing outcome for the declared domain.

The requirements use a positive formulation (“at least 10,000 and available”). The algorithm uses early returns for failed checks. Both are consistent. The early-return style makes it easy to distinguish invalid and ineligible paths without deep nesting. If the business later needs detailed rejection reasons rather than a single status, that would be a change to the output contract, not merely a different formatting choice.

### 6.5 Flowchart of the corrected algorithm

```mermaid
flowchart TD
    S([Start]) --> I[/Receive subtotal_paise and stock_available/]
    I --> D1{D1: Exact integer amount?}
    D1 -- No --> X[/Return INVALID/]
    D1 -- Yes --> D2{D2: Amount in 0 through 1000000?}
    D2 -- No --> X
    D2 -- Yes --> D3{D3: Exact Boolean stock?}
    D3 -- No --> X
    D3 -- Yes --> D4{D4: Amount below 10000?}
    D4 -- Yes --> N[/Return INELIGIBLE/]
    D4 -- No --> D5{D5: Stock false?}
    D5 -- Yes --> N
    D5 -- No --> D6[/D6: Return ELIGIBLE/]
    X --> E([End])
    N --> E
    D6 --> E
```

D1–D3 are drawn as positive questions for readability, whereas the corresponding pseudocode tests the negative condition. The edge semantics are equivalent: `Yes` on the diagram's D1, D2 or D3 means the pseudocode's rejection condition is false. D4 and D5 use the same negative questions in both representations. Do not compare branch labels mechanically without reading the actual predicates.

To reproduce the diagram by hand, draw the five diamonds vertically. Connect the negative answers of the first three to a shared `INVALID` output. Connect the positive answers of D4 and D5 to a shared `INELIGIBLE` output. Connect the negative answer of D5 to `ELIGIBLE`. Every output leads to End. The path does not return to Start, so this single-order algorithm contains no loop.

### 6.6 Expected results before tracing

These results are derived from R1–R6, not from running the implementation. Cover this table and derive them yourself before looking at the worked traces.

| Case | Subtotal (paise) | Stock | Reasoning | Expected status |
|---|---:|---|---|---|
| A | 9999 | True | Valid, below threshold | INELIGIBLE |
| B | 10000 | True | Valid, exact threshold, available | ELIGIBLE |
| C | 10001 | False | Valid, above threshold, unavailable | INELIGIBLE |
| D | 10001 | True | Valid, above threshold, available | ELIGIBLE |
| E | 0 | False | Valid minimum, below threshold | INELIGIBLE |
| F | 1000000 | True | Valid maximum, available | ELIGIBLE |
| G | 1000001 | True | Outside permitted range | INVALID |
| H | -1 | True | Negative amount | INVALID |
| I | None | True | Missing amount | INVALID |
| J | 9999 | `"yes"` | Invalid stock even below threshold | INVALID |
| K | True | True | Boolean is not an exact integer | INVALID |
| L | 10000 | 1 | Integer flag is not an exact Boolean | INVALID |
| M | `"10000"` | True | Text amount | INVALID |
| N | 10000.0 | True | Floating-point amount | INVALID |
| O | 10000 | None | Missing stock | INVALID |

The three principal roadmap traces are A, B and C. Additional cases D and J isolate the positive above-threshold path and a subtle invalid-input ordering issue. Cases G–O show why validation needs its own design and tests.

### 6.7 Dry run A — below threshold, stock available

Input: `(9999, True)`. Predicted result from the requirement: `INELIGIBLE`. In the following three tables the decision column follows the **pseudocode predicate**, not the positive wording of the validation diamonds. The input bindings remain unchanged throughout; the result is not assigned until a return is reached.

| Step | subtotal_paise | stock_available | Pseudocode condition result | Returned status |
|---|---:|---|---|---|
| Entry | 9999 | True | — | — |
| D1 | 9999 | True | False (not exact integer) | — |
| D2 | 9999 | True | False (outside range) | — |
| D3 | 9999 | True | False (not exact Boolean) | — |
| D4 | 9999 | True | True (9999 < 10000) | INELIGIBLE |

D5 is not evaluated, and D6 is not executed. On the flowchart, follow Yes, Yes, Yes, Yes, then End through `INELIGIBLE`. The status is not invalid just because the amount fails the monetary rule. This example demonstrates a valid negative business outcome.

### 6.8 Dry run B — exactly at threshold, stock available

Input: `(10000, True)`. Predicted result: `ELIGIBLE`.

| Step | subtotal_paise | stock_available | Pseudocode condition result | Returned status |
|---|---:|---|---|---|
| Entry | 10000 | True | — | — |
| D1 | 10000 | True | False | — |
| D2 | 10000 | True | False | — |
| D3 | 10000 | True | False | — |
| D4 | 10000 | True | False (10000 < 10000) | — |
| D5 | 10000 | True | False (stock = FALSE) | — |
| D6 | 10000 | True | — | ELIGIBLE |

This is the exact boundary that the first draft mishandled. The flowchart follows Yes, Yes, Yes, No, No, then the eligible output. Nothing has to change in the amount or stock variables; control flow itself changes as each decision determines the next instruction. This illustrates why a trace should include the decision history even when all input values remain constant.

### 6.9 Dry run C — above threshold, stock unavailable

Input: `(10001, False)`. Predicted result: `INELIGIBLE`.

| Step | subtotal_paise | stock_available | Pseudocode condition result | Returned status |
|---|---:|---|---|---|
| Entry | 10001 | False | — | — |
| D1 | 10001 | False | False | — |
| D2 | 10001 | False | False | — |
| D3 | 10001 | False | False | — |
| D4 | 10001 | False | False (10001 < 10000) | — |
| D5 | 10001 | False | True (stock = FALSE) | INELIGIBLE |

D6 is not executed. The stock check is necessary even when the amount is above the threshold. Trace case D independently and compare it with C: the only changed input is stock availability. Then trace case J: it returns `INVALID` at D3, never D4. A different order of checks could return `INELIGIBLE` incorrectly, even though the amount itself is below threshold.

### 6.10 Check equivalence before implementation

Use this decision table for already-valid inputs:

| Meets threshold? | Stock available? | Required outcome |
|---|---|---|
| No | No | INELIGIBLE |
| No | Yes | INELIGIBLE |
| Yes | No | INELIGIBLE |
| Yes | Yes | ELIGIBLE |

The table summarizes the conjunction of two business conditions. It does not replace validation; invalid inputs bypass this table and produce `INVALID`. The pseudocode and flowchart encode the same choices. Each condition has been specified precisely enough to implement; the examples expose both threshold equality and stock behavior.

## 7. Translating the design into Python

### 7.1 Complete guided implementation

Only read this after completing your paper design. The following file is a local exercise using fixed synthetic values. No libraries or network access are needed. The function is defined once and then called with an example order.

```python
def order_status(subtotal_paise, stock_available):
    # D1: establish the exact amount type before comparing numbers.
    if type(subtotal_paise) is not int:
        return "INVALID"
    # D2: enforce the admitted range.
    if subtotal_paise < 0 or subtotal_paise > 1000000:
        return "INVALID"
    # D3: enforce the stock contract before any eligibility decision.
    if type(stock_available) is not bool:
        return "INVALID"
    # D4: reject valid orders below the threshold.
    if subtotal_paise < 10000:
        return "INELIGIBLE"
    # D5: reject valid orders with unavailable stock.
    if stock_available == False:
        return "INELIGIBLE"
    # D6: all conditions have been satisfied.
    return "ELIGIBLE"


print(order_status(10000, True))
```

Expected output:

```text
ELIGIBLE
```

The explicit comparison to `False` mirrors the pseudocode's decision. In ordinary Python style, after the exact Boolean check, `if not stock_available:` is a clearer equivalent; detailed Boolean operators are taught later. We use the explicit comparison here to keep D5 visibly aligned with the trace. Do not interpret this as a recommendation to compare arbitrary unvalidated values to `False`.

### 7.2 Code walkthrough

The `def` statement defines a function with two parameter names. When called with `10000` and `True`, those names are bound to the provided objects in the function's execution context. The function body runs when called, not when the definition is first read. An `if` evaluates a condition and executes its indented body only when the condition is true. Each `return` ends the current function call and provides a value to its caller. The outer `print` displays that returned string; the classifier itself does not print or make external changes.

`type(value)` identifies the exact type of an object. `is not` checks that the type object is not the specified type object. `or` in D2 joins two comparisons, and Python evaluates its right operand only when the left is false in this case. Because D1 rejects non-integers first, D2's comparisons are safe for the admitted type. A function with ordinary Python objects as inputs is not a security sandbox for arbitrary hostile code or a substitute for validating an external transport. The example's domain is simple local data.

Observe how the comments use the design's step labels. Such labels help trace a small learning example; in professional code, meaningful names and clear responsibilities are generally preferable to comments that merely restate the next line. If the algorithm changes, update the relevant contract, diagrams, tests and code together so they cannot silently diverge.

### 7.3 Running the example locally

Use a new learner-owned scratch directory, separate from your curriculum files and existing repositories. Save the complete Python block from Section 7.1 as `order_status_demo.py` in that directory. Do not overwrite an existing file with that name; choose a different scratch directory if needed. Use your already installed Python interpreter. From the scratch directory, run:

```bash
python --version
python order_status_demo.py
```

On systems that use `python3` or the Windows `py` launcher instead, use that interpreter consistently for both commands. Record the actual version. The examples target ordinary Python 3 syntax, with Python 3.12 as the study reference baseline. No external dependencies are required; do not install packages simply to run this lesson. If the interpreter is unavailable, complete the paper trace and mark runtime verification pending.

## 8. Guided practical lab — trace, implement, verify

**Difficulty:** foundational. **Prerequisites:** Lessons 01–05 and Sections 3–6 of this lesson. **Goal:** independently reconcile a written policy, an algorithm, a flowchart and runtime observations.

### 8.1 Procedure and acceptance contract

1. Write R1–R6 in your own words. Clarify threshold inclusion, validity of zero, validity of `False`, permitted types and the output domain.
2. Write the corrected pseudocode without copying the Python code. Draw the flowchart on paper with labels on all decision arrows. Mark every exit.
3. Produce the three required dry runs A, B and C using a row-after-execution convention. Mark unexecuted steps explicitly or omit them with an explanation.
4. Predict cases D–O independently from the requirements. At least one prediction must test input validity, not only eligibility.
5. Implement the program or type the guided implementation after completing steps 1–4. Compare the observed outputs with your predictions.
6. Intentionally introduce the threshold defect from the next section, reproduce the failure, then restore the correct implementation and rerun the checks.
7. Change one requirement in a separate independent exercise and record what changed in each representation. Do not edit the original expectations to hide a mismatch.

Your successful lab evidence includes your original predictions, pseudocode, chart, traces, code, test results and a correction note. The input contract must hold for all tested cases, and the output must be one of the three defined statuses. A classifier that always returns `INELIGIBLE` fails even if many negative cases happen to pass. A classifier that returns an eligibility status for malformed input fails even if its monetary arithmetic is correct.

### 8.2 Executable checks

After executing or copying the definition of `order_status` from Section 7.1 into the same scratch file, append the following verification block. It depends on that function definition and is not a standalone program. You can keep the earlier `print` line; if retained, its `ELIGIBLE` demonstration output appears before the test results.

```python
cases = [
    (9999, True, "INELIGIBLE"),
    (10000, True, "ELIGIBLE"),
    (10001, False, "INELIGIBLE"),
    (10001, True, "ELIGIBLE"),
    (0, False, "INELIGIBLE"),
    (1000000, True, "ELIGIBLE"),
    (1000001, True, "INVALID"),
    (-1, True, "INVALID"),
    (None, True, "INVALID"),
    (9999, "yes", "INVALID"),
    (True, True, "INVALID"),
    (10000, 1, "INVALID"),
    ("10000", True, "INVALID"),
    (10000.0, True, "INVALID"),
    (10000, None, "INVALID"),
]
passed = 0
for amount, stock, expected in cases:
    actual = order_status(amount, stock)
    if actual == expected:
        passed = passed + 1
        print("PASS", repr(amount), repr(stock), actual)
    else:
        print("FAIL", repr(amount), repr(stock), expected, actual)
print("Passed:", passed, "of", len(cases))
```

Expected final line: `Passed: 15 of 15`. The `for` loop visits each tuple in the list. Each tuple contains two inputs and one independently established expected output. Tuple unpacking binds three names to those values; detailed collection processing is taught in Module 02. `repr` produces a representation useful for distinguishing strings from numbers in the displayed evidence. The counter starts at zero and increases only when a comparison succeeds. The expected status is explicitly stored, not calculated using the implementation under test. This example uses printed outcomes for a beginner demonstration; it does not automatically set a failing process exit status. Later modules will introduce formal automated testing tools. Inspect the summary and treat any failed case as a failed lab until corrected.

If a case fails, record its original input, predicted result, actual result, first differing decision, and corrected design. Keep the original case in the verification list. Do not discard a test merely because it is inconvenient. An exception is also a failure if the contract requires a returned status; record it and investigate rather than reporting the case as passed.

### 8.3 Trace the verification loop itself

For the first three cases in the list, the correct classifier returns the predicted value every time. If you trace the `passed` counter after each completed comparison, the values are 1, 2 and 3. A failure would leave the counter unchanged. The counter does not measure total orders processed in a real system and does not measure business success. It only counts matches in this particular set of test cases.

Practice adding a separate `checked` counter on paper and trace the distinction between attempted cases and passed cases. Do not alter the supplied verification results; perform your variation in a separate scratch copy. This small distinction later becomes important in ML evaluation: the number of attempted predictions and the number that satisfy a correctness criterion are different metrics.

## 9. Debugging through traces and representation consistency

### 9.1 Exact-threshold regression

Consider this deliberately faulty version, which changes the D4 comparison to `<=` while retaining the other checks. Run it only in your local scratch exercise; it is not a real order system.

```python
def defective_order_status(subtotal_paise, stock_available):
    if type(subtotal_paise) is not int:
        return "INVALID"
    if subtotal_paise < 0 or subtotal_paise > 1000000:
        return "INVALID"
    if type(stock_available) is not bool:
        return "INVALID"
    if subtotal_paise <= 10000:  # Deliberate defect.
        return "INELIGIBLE"
    if stock_available == False:
        return "INELIGIBLE"
    return "ELIGIBLE"


print(defective_order_status(10000, True))
```

Observed behavior should be `INELIGIBLE`; expected correct behavior is `ELIGIBLE`. The program runs without a syntax or runtime error, yet violates R4. The first divergence occurs at D4: with exactly 10,000, the intended condition `10000 < 10000` is false, but the defective `10000 <= 10000` is true. The defective program returns early, so stock is never evaluated. This is a logical error caused by an incorrect boundary assumption.

| Amount (paise), stock True | Required | Defective prediction | Corrected prediction |
|---|---|---|---|
| 9999 | INELIGIBLE | INELIGIBLE | INELIGIBLE |
| 10000 | ELIGIBLE | INELIGIBLE | ELIGIBLE |
| 10001 | ELIGIBLE | ELIGIBLE | ELIGIBLE |

The correction is to restore `< 10000`. Do not change the threshold or make the original test expect `INELIGIBLE`. Retest all three values and then rerun the complete 15-case suite. This distinguishes a targeted regression check from a broader set of contract checks.

### 9.2 Validation-order defect

A second design might check D4 before D3 because the engineer assumes stock is irrelevant when the amount is below the threshold. Trace `(9999, "yes")`. D1 and D2 pass; D4 is true, returning `INELIGIBLE`. The contract requires `INVALID` because the stock value is not Boolean. The problem is not the stock comparison itself but the ordering of responsibilities. Repair the control-flow structure so all field validation finishes before eligibility assessment. This example is a paper-only defect challenge; you need not run unsafe or unsupported input through other programs.

### 9.3 Loop progress and off-by-one defects

Return to the summation loop in Section 5.3. Suppose `index < length(prices)` is accidentally replaced with `index ≤ length(prices)`. In a three-element list, the algorithm attempts to access the element at index 3 after processing the last valid element. There is no element at that index. A Python list access would raise `IndexError`. With an empty list the mistake appears even earlier, at the first check.

Another defect is forgetting to increment the index. For a nonempty list, the first condition stays true, the same price is repeatedly added, and the algorithm has no progress toward termination. Trace two hypothetical body executions on paper and stop. Never execute the deliberately nonterminating program. Correct the update, verify the false exit check, and compare with the expected sum for empty, single-element and multiple-element lists.

### 9.4 General debugging procedure

Start from a reproducible failing input and its independently derived expected output. Confirm which representation is authoritative for the intended behavior. Walk the pseudocode and the chart, checking whether they agree about the next operation. Trace the actual program from its entry, tracking only the values relevant to the failure. Find the first divergence, not merely the final symptom. Decide whether the defect is in the requirement, pseudocode, diagram, implementation or expected result; document the reason for any change. Rerun both the failing case and related boundary cases. If the original requirement was genuinely ambiguous, obtain or record an explicitly revised policy rather than pretending the previous implementation was always correct.

Common mistakes include drawing an unlabeled decision edge, changing a variable's value without executing an assignment, treating a skipped branch as executed, forgetting a loop's initial or terminal condition, confusing `=` and `==`, and equating a manually predicted value with a runtime observation. The cure is consistent notation and evidence that distinguishes predictions from execution.

## 10. Engineering applications and trade-offs

### 10.1 Where these representations are useful

| Discipline | Example design question | Useful evidence |
|---|---|---|
| Software engineering | Does every order validation outcome have a defined response? | Labelled decision paths and boundary traces |
| Backend engineering | Does malformed input reach the business calculation? | Input contract, rejection path and component tests |
| Data engineering | Are invalid records separated before aggregation? | Loop trace tracking accepted and rejected records |
| DevOps | Does a deployment preflight stop when a required check fails? | Control-flow chart and simulated failure trace |
| Machine learning | Is a model prediction above a specified decision threshold? | Decision table and exact-boundary cases |
| MLOps and model serving | What happens when a model is unavailable or the request is invalid? | Defined failure and fallback paths with request traces |
| Generative AI and agent engineering | Is a proposed action authorized, and does missing approval block execution? | Explicit branching and termination on rejection |
| AI infrastructure | Does a request exceed an admitted resource limit? | Resource admission decision and limit-boundary examples |

These are examples of the reasoning pattern, not complete production architectures. A real backend needs an explicit transport contract, authorization, concurrency and failure handling. ML decisions may depend on model versions, numerical tolerances, calibration and business risk. An agentic system requires authorization checks that are enforced outside the model's textual plan. A flowchart alone cannot implement those guarantees.

### 10.2 Model-serving design example (paper-only)

Imagine an application with one fixed model version in a synthetic simulation. It receives a candidate feature vector and checks its format. If invalid, it returns `INVALID_REQUEST`. If valid but the model is unavailable, it returns `MODEL_UNAVAILABLE`. If both checks succeed, the simulation returns a locally supplied placeholder prediction. The workflow has no retry, network call or actual model invocation. A simple flowchart is enough to explain the three paths.

```mermaid
flowchart TD
    A([Start]) --> B[/Receive candidate features/]
    B --> C{Features valid?}
    C -- No --> D[/Return INVALID_REQUEST/]
    C -- Yes --> E{Model available?}
    E -- No --> F[/Return MODEL_UNAVAILABLE/]
    E -- Yes --> G[/Return simulated prediction/]
    D --> H([End])
    F --> H
    G --> H
```

For an invalid request, the availability decision is skipped because the policy says malformed input must be rejected first. For valid input, availability selects success or failure. In a real service, the model could become unavailable after a check; this diagram does not solve that race condition. It also omits deadlines, access control, safe output validation and other operational requirements that belong to later disciplines. The important current skill is to make the intended decision path explicit before implementing it.

### 10.3 Resource reasoning

The order classifier performs at most five decisions and returns one short string. For ordinary admitted integer values and Boolean flags, the number of operations does not grow with the number of items in a prior basket because the subtotal is already supplied. In this bounded teaching domain, its per-call time and additional storage are constant with respect to basket size. This is a conceptual count, not a measured latency claim or a general bound for arbitrary Python objects and arbitrary-sized integer inputs.

The separate summation example visits `n` elements, where `n` is the list length, with `n + 1` condition evaluations and `n` additions and index increments. Under the usual bounded-value arithmetic assumption, its time grows linearly with `n` and it uses a constant number of additional scalar variables. A manually stored trace table grows with the number of recorded steps. The input collection itself is not counted as auxiliary storage. Do not claim that an implementation stores a trace if it does not actually do so. Formal complexity analysis is developed in Module 05.

### 10.4 Choosing the appropriate representation

Pseudocode is easy to revise and review in plain text, but readers need shared conventions. Flowcharts expose branching and loops, but become cluttered at excessive detail. Trace tables provide concrete evidence about particular inputs, but reviewing every possible input is generally impractical. Executable tests establish observed behavior for the cases that actually ran, but their usefulness depends on the quality and independence of their expectations.

For a two-line operation, a brief pseudocode sketch and a small trace may be enough. For a branching business policy, a decision table and a flowchart help reviewers spot missing paths. For a complex stateful service, a state model, interface contracts and broader verification become necessary. The engineering goal is not to maximize documentation; it is to reduce ambiguity and make correctness easier to reason about. Keep documentation proportionate and revise it when behavior changes.

## 11. Independent programming and design exercises

Do these without consulting a complete solution or asking AI to generate one. For each exercise, first specify requirements and expected outputs, then produce pseudocode, a flowchart and a trace. Implement only after completing the paper design. Record actual runtime outcomes separately. Use synthetic data and local scratch files only. No packages, external services, customer data or real transactions are needed. Each exercise has graduated hints; use them only after an independent attempt.

### 11.1 Exercise A — changed order policy

**Difficulty:** beginner. **Purpose:** independently revise a boundary condition and demonstrate trace consistency. **Prerequisites:** the order case study and guided lab.

A revised synthetic business policy changes the minimum eligible subtotal to 15,000 paise. All other requirements R1–R6 remain unchanged, except R4's threshold. The output domain is still `INVALID`, `INELIGIBLE`, `ELIGIBLE`. Do not change validation order or input types. Do not copy the full worked implementation; rebuild your design from the revised requirements.

Prepare a decision table and manually trace `(14999, True)`, `(15000, True)`, `(15001, False)` and `(14999, "yes")`. Also include one above-threshold available order and one invalid amount. Establish expected outputs before implementing. Your changed policy must not make invalid input appear valid.

**Hints:** First write the inclusive condition in plain English. Then express its complement for an early return. Finally identify the one decision whose monetary boundary changes; the validity checks do not change.

**Deliverable and acceptance:** a revised requirements record, numbered pseudocode, a labelled chart, at least six predictions, Python code and actual test results. All results must match the revised policy. Explain precisely why the boundary result differs from the adjacent smaller amount and why a malformed stock flag remains invalid. Compare your result to the original design only after the attempt.

### 11.2 Exercise B — count qualifying measurements

**Difficulty:** beginner to intermediate within this module. **Purpose:** combine iteration and selection and track an accumulator. **Prerequisites:** summation trace and basic conditions.

Given a prevalidated finite list of 0–10 integer sensor readings, each from 0 through 100, count how many readings are at least 60. Return or display the count, according to the interface you explicitly choose. Do not mutate the readings. The domain excludes malformed lists, which are handled by a hypothetical earlier validation component; record that assumption rather than silently accepting malformed data.

Use `[45, 60, 80, 59]`, `[60]`, `[]`, `[59, 59]` and `[100, 100]` as test inputs. Include an additional permitted list that contains repeated readings and a paper-only discussion of a malformed input. Derive expected counts independently. Your trace should show the current element, index or iteration number, comparison result and counter after each completed iteration. If you use an index-based loop, record the final false condition as well.

**Hints:** Initialize the count before the loop; check one reading at a time; change the count only for qualifying readings. A repeated qualifying reading is another occurrence, not a duplicate to remove.

**Deliverable and acceptance:** a complete trace for at least three cases, including the empty list, a diagram with a loop-back arrow, a local implementation and a test record. Explain why the number of qualifying readings can be less than the number processed and show that no input element is modified. State why the number of visits grows with the number of readings.

### 11.3 Exercise C — repair an incomplete delivery policy

**Difficulty:** intermediate foundational reasoning. **Purpose:** identify incomplete requirements and trace failures before coding.

A fictional delivery service requests: “If the distance is acceptable, return a delivery fee.” This requirement is incomplete. For this exercise, the following synthetic policy is agreed: distance must be an exact integer number of kilometres from 0 through 20; any other value returns `INVALID`. For a valid distance of at most 5 km the fee is 3000 paise, otherwise the fee is 3000 plus 500 paise for each kilometre beyond 5. Output either the integer fee in paise or the status `INVALID`; no external delivery is scheduled.

An incomplete design says:

```text
IF distance < 5 THEN
    OUTPUT 3000
ELSE
    OUTPUT 3000 + 500 × distance
END IF
```

Find at least three discrepancies against the stated contract. Do not assume that a program that outputs a number has implemented the policy. Trace distances 0, 4, 5, 6, 20, 21 and -1, and a malformed input of your choice. Establish the expected result independently, correct the design, and implement a consistent return or display interface.

**Hints:** Check the domain before arithmetic, inspect the exact equality condition, and distinguish total distance from the additional distance beyond the included allowance. For the output, decide whether the caller receives the result or the terminal displays it and document the mapping to the requirement.

**Deliverable and acceptance:** a defect log showing the original draft and each correction, a revised flowchart, trace evidence and executable checks. Explain the first divergence for at least two defective cases and how the changed design addresses them. Do not weaken the input domain or change the fee policy to match the defective draft.

### 11.4 Exercise D — trace a simulated inference admission policy

**Difficulty:** intermediate conceptual application. **Purpose:** transfer the same decision reasoning to AI systems without deploying infrastructure.

A mock model-serving component receives an exact integer request length (in tokens) from 1 through 2048 and an exact Boolean model availability flag. Invalid fields return `INVALID_REQUEST`. A valid request with an unavailable model returns `MODEL_UNAVAILABLE`. A valid request with an available model returns `ADMITTED`. This is a policy simulation, not a tokenizer or a model call; the length is supplied by the caller. Do not send any data to an external model.

Write pseudocode and a flowchart with all validation before availability assessment. Create at least six independent cases covering lower and upper valid boundaries, one invalid length, a malformed flag, valid unavailability and a normal valid admission. Trace at least three. Implement locally only if you have completed the paper design.

**Hints:** Keep the input validity decision separate from the operational availability decision. A length of zero is not valid under this new policy. A `False` model availability flag is valid input, even though it leads to rejection.

**Deliverable and acceptance:** the design, manually justified expectations, actual results if executed, and a concise explanation of why `ADMITTED` does not imply the inference has run or succeeded. Explain at least two additional concerns that would need separate design before a real model-serving deployment, without implementing them now.

### 11.5 Exercise E — independent project preparation

**Difficulty:** integration and technical defense. **Purpose:** prepare for the module-level small business-rule project without completing that later project file prematurely.

Choose a small synthetic business decision not already solved here, such as determining whether a local inventory request is eligible for manual review. Write your own precise requirements, input contract, output domain and non-goals. Include at least two decisions and one finite repeated operation in the overall workflow. Limit your inputs to a small finite dataset of at most ten records. Use no external side effects.

Create a responsibility sketch, numbered pseudocode, flowchart, at least three detailed execution traces and a test table that includes normal, exact-boundary and invalid cases. Predict all results before implementing. Write a small Python demonstration or simulate the design by hand if runtime access is unavailable. Then independently change one requirement and show which representations and tests must be updated. Keep both versions so the change is visible.

**Acceptance:** another reader should be able to reproduce the required behavior from your specification without making an unstated policy decision. Your trace must explain every exit, and any actual output must agree with the independent expectation. If execution was unavailable, mark executable verification pending rather than claiming a completed implementation. This exercise prepares you for, but does not replace, the later project and its formal acceptance criteria.

## 12. Knowledge assessment and mastery verification

### 12.1 Conceptual and practical questions

Answer these independently before reviewing the relevant sections. Explain with your own examples rather than repeating a definition.

1. What is the difference between an algorithm and pseudocode? Why does pseudocode not have one universal syntax?
2. What is the difference between an assignment arrow, mathematical equality and Python equality comparison?
3. Why does a chart need a label on each outgoing decision edge? What happens at a merge point?
4. How does a loop-back arrow differ from a simple selection? What information establishes progress toward termination?
5. Why is a manual trace not evidence of actual interpreter execution?
6. What does a trace row marked `—` mean? How is that different from zero or a bound `None` value?
7. Why must the order classifier validate stock before checking whether the amount is below threshold?
8. Why is a valid order at 10,000 paise with available stock eligible? Identify the exact decision that establishes the boundary.
9. What is the difference between `INVALID` and `INELIGIBLE`? Give a fresh example of each.
10. Why must the verification suite contain at least one successful case as well as negative cases?
11. How many times is the condition evaluated in the specific summation loop with two items? What if the list is empty?
12. If the threshold and stock conditions do not modify any variable, why should a trace still record them?
13. If pseudocode and Python both make the same mistake, what independent evidence could reveal it?
14. How could you safely investigate a missing loop increment without executing an unbounded loop?
15. Why does an order eligibility result not authorize a real payment or stock reservation?
16. What documentation should change if a business rule changes? How would you test that an old assumption is no longer embedded in the implementation?

### 12.2 Independent demonstration and evidence record

Use a learner-owned note or scratch file. Do not add folders to the official curriculum tree. Record the following for each attempted activity:

| Evidence field | Your record |
|---|---|
| Exercise and version of requirements | |
| Input, units, output domain and assumptions | |
| Location of pseudocode and chart | |
| Date of predictions and manual traces | |
| Interpreter version and platform, if executed | |
| Input cases and independently predicted outputs | |
| Actual outputs and observed exceptions, if executed | |
| First discrepancy and diagnosed cause | |
| Corrective change and regression evidence | |
| Independent variation and your explanation | |
| AI assistance, if any, and your independent verification | |
| Remaining limitations or pending work | |

Do not present the sample outputs as personal execution evidence. Record the actual observations, including failures. A screenshot alone may omit the input or version; preserve enough context to reproduce the behavior. Do not include credentials, personal customer records or confidential logs.

### 12.3 Provisional lesson-level mastery rubric

Score each competency from 0 to 2: 0 = not demonstrated, 1 = demonstrated with substantial guidance, 2 = demonstrated independently with correct evidence. Leave the score blank until assessed. This is an instructional self-check, not the approved module or stage completion gate.

| Competency | Evidence for a score of 2 | Score |
|---|---|---|
| Requirements interpretation | Clarifies threshold, units, input validity and outputs before coding. | |
| Pseudocode | Uses clear notation, complete branches and defined stopping points. | |
| Flowchart | Correct symbols, labelled decision arrows and complete exits or loop-back paths. | |
| Manual execution trace | Correct row-by-row state for at least three cases with skipped branches distinguished. | |
| Boundary and negative reasoning | Derives expected results before execution, including exact equality and invalid input. | |
| Implementation | Produces a readable local program equivalent to the design. | |
| Debugging | Identifies the first divergent operation and preserves regression cases. | |
| Independent adaptation | Changes one requirement, revises all relevant representations and verifies the change. | |
| Engineering judgment | Explains trade-offs, resource bounds and why the example is not a production system. | |
| Evidence integrity | Separates predictions from observations; can explain and modify code without AI assistance. | |

Aim for a score of 2 in each competency, not just a high total. If you cannot execute code, the implementation and execution evidence remains incomplete even if the paper design is correct. An unsafe action or falsified evidence cannot be compensated for by other scores. For a fresh assessment, use a problem with different conditions from the worked example.

### 12.4 Remediation

If your pseudocode is ambiguous, return to the requirements and write the missing units, thresholds and failure outcomes. If your chart has incorrect arrows, follow it with a concrete input and draw the first point at which there is no defined path. If your traces contain unexplained variable changes, number the instructions and record values only after the corresponding step. If boundary tests fail, write the values immediately below, at and above the threshold and compare the actual decision predicates. If loops are difficult, trace an empty list, a one-element list and a three-element list before implementing a new loop.

If AI assistance was used to complete an independent exercise, start a fresh variation without assistance, create the pseudocode and traces manually, implement or modify the program yourself, and explain the verification strategy. AI can critique your completed reasoning, but it should not be the sole source of requirements, expected outputs or correctness claims. Do not allow it to delete failing tests, substitute its own policy, or claim execution that you have not independently reproduced.

## 13. Summary and downstream learning handoff

Pseudocode describes a computational procedure in a consistent, language-independent notation. A flowchart shows the paths through that procedure, including decisions, repeated operations and exits. A dry run predicts a specific execution by recording values, decisions and outputs without running the interpreter. These techniques make mistakes visible earlier, but their correctness depends on the requirements and independent expectations used to check them.

In the eligible-order case, the requirement was first made precise: integer paise, an inclusive monetary threshold, a Boolean availability flag, validation before assessment and a three-status output. The corrected pseudocode and flowchart encoded the same policy, and the three principal traces exposed below-threshold behavior, equality and unavailable stock. Additional invalid cases established the distinction between malformed inputs and valid ineligible orders. The Python preview and verification loop then provided a way to compare observed results with those predictions.

Before moving on, demonstrate a new problem on paper, explain every decision arrow, predict at least three cases, implement or simulate the design, and record the outcome of an independent changed requirement. The next lesson is [08 — State and State Modelling](08-state-and-state-modelling.md). It develops the idea of initial states, valid transitions, events and consistency that this lesson introduced through execution traces. Detailed preconditions and postconditions, test-case design, loop invariants and systematic debugging follow in SC03. The original filename numbering is intentionally nonconsecutive within SC02. Detailed Python control flow, collections, functions and testing remain assigned to their designated later modules.
