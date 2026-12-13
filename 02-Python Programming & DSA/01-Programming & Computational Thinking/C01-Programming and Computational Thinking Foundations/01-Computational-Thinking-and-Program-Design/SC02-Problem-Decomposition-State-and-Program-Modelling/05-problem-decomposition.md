# 05 — Problem Decomposition

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC02-Problem-Decomposition-State-and-Program-Modelling/`  
**Level:** Beginner → foundational engineering reasoning  
**Suggested study time:** 150–210 minutes, excluding remediation

## 1. Purpose and learning outcomes

Suppose a shop owner asks you to write a program that calculates a customer's bill. Your first instinct might be to open an editor and write Python. But what if a price is negative? What if the basket is empty? What if the discount rule changes? What if the same calculation is needed in a website rather than a command-line program?

These are not primarily syntax problems. They are design problems. Before writing code, an engineer must understand the desired outcome, identify the responsibilities needed to achieve it, and establish how those responsibilities cooperate. **Problem decomposition** is the practice of breaking a problem into smaller, related subproblems whose solutions can be combined to satisfy the original requirement.

This lesson builds on algorithms, values, expressions, input–process–output, and the four ideas introduced in the preceding lesson: sequence, selection, iteration and abstraction. We will reuse the synthetic discount policy from Lesson 04, but focus on the structure of the solution rather than on learning more Python syntax. In particular, you will separate validation, calculation and display, write a one-line contract for each, and compose and trace the result.

By the end, you should independently be able to:

- Translate an informal request into an explicit computational problem.
- Distinguish requirements, constraints, assumptions, inputs, outputs and non-goals.
- Identify cohesive subproblems rather than merely divide a program into arbitrary pieces.
- Recognize reusable computational patterns and distinguish them from domain-specific policies.
- Define an abstraction boundary with explicit inputs, outputs, dependencies and failure behavior.
- Determine which operations must precede others and which may be independent.
- Combine partial solutions into one coherent algorithm and trace both successful and rejected inputs.
- Evaluate whether a decomposition is complete, understandable, testable and proportionate to the task.
- Explain why separating business rules from input/output, transport and persistence is useful in software and AI systems.
- Independently adapt a design to a changed requirement and verify its behavior against expectations established before execution.

## 2. Prerequisites and study method

Review these lessons first:

- [01 — Algorithms, Programs, and Data](../SC01-Computation-Expressions-and-Control-Basics/01-algorithms-programs-and-data.md)
- [02 — Values, Expressions, Statements, and Variables](../SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md)
- [03 — Input, Process, and Output](../SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md)
- [04 — Sequence, Selection, Iteration, and Abstraction](../SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md)

You need basic arithmetic and the ability to follow a simple trace. You do not need prior experience designing Python functions, exceptions, classes or application architectures. A few function and collection constructs appear as readable previews; their complete semantics belong to later modules.

| Readiness question | Expected understanding |
|---|---|
| What is an algorithm? | A procedure for solving a specified computational problem. |
| What is the difference between an input and an output? | Information supplied to a computation versus its result or observable response. |
| Why validate an input before calculating? | To prevent unsupported values from reaching operations that assume valid data. |
| What does an abstraction expose? | The behavior and information needed by its caller, without requiring all implementation details. |
| If a basket subtotal is 10,000 paise and the discount is 1,000 paise, what is payable? | 9,000 paise. |

If any answer is unclear, revisit the earlier lesson. Use this sequence throughout:

1. Understand the request and define the observable outcome.
2. Record the assumptions and constraints that make the problem precise.
3. Decompose the problem on paper and write the contracts.
4. Draw dependencies and define how success or failure moves between steps.
5. Predict results independently, including at least one invalid case.
6. Read or implement the code, trace it and compare observed behavior with your predictions.
7. Change one requirement without copying the guided solution.
8. Record the evidence, explain discrepancies and retest.

Use only synthetic values in a private local workspace. No packages, network calls, files containing real financial data, paid services or administrative privileges are needed. If you cannot access Python, complete the paper work and mark runtime evidence as pending. Make your first design and all independent assessment attempts without AI assistance.

## 3. What problem decomposition means

### 3.1 From a large problem to manageable responsibilities

Imagine receiving this request: “Prepare a monthly expense summary.” It contains several questions. Where are the expenses supplied? Which amounts are permitted? Which month should be included? What totals should be reported? What happens if no expenses exist? How should the summary be presented?

A possible first decomposition is:

```text
Prepare expense summary
├── Understand and validate expense records
├── Select records belonging to the requested month
├── Calculate totals by category
└── Present the summary or a defined rejection
```

Each child is a meaningful responsibility, not necessarily a function or separate file. At this stage you can implement the entire solution in one short script, with named sections. Later, when you understand functions and modules, the responsibilities may become callable units or modules. The problem tree is not a directory tree and does not prescribe the order in which all steps run.

A subproblem should have a purpose that you can explain in ordinary language. For example, “calculate category totals” is a meaningful responsibility. “Execute lines 14–26” merely describes a location in code. It does not tell another engineer why the operations belong together or what they promise to accomplish.

### 3.2 Why decomposition matters

When multiple responsibilities are tangled together, a small requirement change can affect unrelated behavior. For example, changing a monetary display from `INR 12.50` to `₹12.50` should not require editing the rule that determines discount eligibility. A good decomposition isolates those concerns so that the change can be made where it belongs.

Decomposition helps engineers reason about a smaller portion of the problem at a time. It also helps them test individual responsibilities, locate defects, explain the design to others and reuse logic when it is genuinely needed in another context. These benefits do not arise automatically from increasing the number of components. Poor boundaries may make the program harder to understand than a single clear script.

Consider two designs for a price calculator:

| Design | Consequence |
|---|---|
| One block that reads data, changes prices, applies a discount and prints a bill | Easy to start, but different responsibilities can become difficult to test separately as requirements grow. |
| Three named responsibilities that validate, calculate and display | The calculation can be tested without capturing console output; the formatter can change without modifying discount policy. |
| A separate function for every addition, comparison and assignment | The design may create unnecessary navigation and obscure a simple rule. |

The objective is not maximum fragmentation. It is a solution whose parts are understandable and whose combined behavior matches the problem.

### 3.3 Decomposition, abstraction and pattern recognition

These three ideas reinforce each other but answer different questions.

| Idea | Question | Billing example |
|---|---|---|
| Decomposition | What smaller responsibilities make up the problem? | Validate the basket, calculate totals and display the result. |
| Abstraction | What does another part need to know about this responsibility? | A calculator accepts valid prices and returns totals, without exposing its internal loop. |
| Pattern recognition | Which underlying structure appears in other problems? | Validate a collection, aggregate values and present a summary. |
| Algorithm design | What exact steps solve each responsibility? | Visit prices, add them, select the discount and subtract it. |

The same validate–aggregate–present pattern might occur in an expense ledger and an ML evaluation summary. The rules are not interchangeable: expenses and predictions have different permitted values and failure semantics. Recognizing a structural similarity is a starting point for design, not evidence that the same code must be used everywhere.

### 3.4 Granularity, cohesion and coupling

Granularity is the size of the parts into which you divide a problem. Cohesion describes how closely the operations within a part support a common responsibility. Coupling describes how much one part depends on the details or behavior of another.

A calculation that accepts a list of valid prices and returns the subtotal, discount and payable amount is cohesive: these values belong to the same business calculation. A calculation that also opens a file, prompts for a password, changes a global setting and prints a receipt mixes unrelated responsibilities.

Some coupling is necessary. The display step must know which totals it receives and what they mean. That is a legitimate dependency on the contract. It should not need to know whether the calculator added the prices using a loop or another equivalent method.

Avoid both extremes:

- **Too coarse:** everything is performed in one growing operation, so unrelated changes collide and tests become difficult to isolate.
- **Too fine:** every tiny expression is hidden behind a separately named step, so the reader must jump around to understand a basic calculation.

A useful stopping rule: stop decomposing when the responsibility has a clear purpose, explicit input/output, an understandable algorithm and a practical verification method. Split further when a part still contains independently changing policies, complicated failure paths or unrelated work. This is a judgment rule, not a mathematical law.

## 4. Defining the computational problem before coding

### 4.1 The difference between a request and a specification

“Calculate the final bill” is a request. It does not establish what a valid price is, what qualifies for a discount, or how to report an invalid basket. Two programmers can implement different answers while both believing they followed the request.

A specification describes what observable behavior is required. It is not necessary to know the exact Python code to write it. For a small problem, the specification may fit in a table or a short paragraph.

| Element | Question to answer | Example |
|---|---|---|
| Objective | What problem should be solved? | Produce an accurate final bill for a basket. |
| Input | What information is provided? | A finite list of item prices in integer paise. |
| Output | What must the caller receive or see? | Subtotal, discount and payable amount, or a rejection. |
| Functional rule | What operation is required? | Apply a 10% discount when subtotal is at least 10,000 paise. |
| Constraint | What limits must be respected? | At most ten prices; each between 0 and 100,000 paise. |
| Assumption | What is being taken as given? | The input has already been acquired as a Python object; there is no tax or currency conversion. |
| Failure behavior | What happens if an assumption is violated? | Reject invalid baskets and produce no successful bill. |
| Non-goal | What is intentionally outside scope? | Payment processing, invoices, databases and authentication. |

A requirement is not the same as a design decision. The discount policy determines required behavior. Using three named responsibilities is a design decision about how to achieve that behavior. A different decomposition could still be correct if it satisfies the same observable requirements.

### 4.2 Resolve ambiguity before choosing an algorithm

Suppose a stakeholder says “10% off orders over ₹100.” Does exactly ₹100 qualify? How are fractional paise rounded? Does an empty basket return a zero bill or an error? Does a negative price represent a refund or invalid data? These details change the expected result.

For our synthetic example, the rules are explicitly fixed in Section 6. In real engineering work, confirm unresolved business decisions with the responsible stakeholder and record the result. Do not silently select a rule simply because a convenient Python operator exists.

Consider why a unit is part of a contract. If a producer sends `100` intending rupees while a consumer treats it as paise, both may operate on a valid integer yet produce a bill off by a factor of 100. Type agreement is not enough: meaning, unit and valid range must also agree.

### 4.3 Two ways to discover subproblems

**Top-down reasoning:** begin with the overall desired outcome, break it into responsibilities, then refine each as necessary. For the bill, start with `produce_bill`, identify validation, calculation and display, then refine calculation into subtotal, eligibility, discount and payable amount.

**Bottom-up reasoning:** recognize small useful operations you already understand and combine them to address the larger requirement. For the bill, you already know addition, comparisons, integer division and formatting. These are building blocks, but their availability does not determine the business policy.

Use both approaches. Top-down reasoning guards against losing sight of the goal. Bottom-up reasoning helps assess whether the smaller responsibilities are implementable. If you cannot implement a step, refine it into simpler operations or identify a genuine prerequisite gap. Do not conceal an unresolved subproblem behind an impressive name.

## 5. Contracts, dependencies and composition

### 5.1 The one-line contract

A contract is a statement of the behavior a caller can rely on, together with obligations on the caller. At this level, begin with a one-line description that specifies the input, output and essential failure or validity condition. Then expand it only where needed.

A useful form is:

```text
Responsibility: given <permitted input>, produce <specified result>;
               if <relevant failure>, do <defined behavior>.
```

Weak contract: “Validate data.” It does not say what data is, what validity means or what happens when validation fails.

Stronger contract: “Given a candidate basket, return True only if it is a list of at most ten exact integer prices in the inclusive range 0–100,000 paise; otherwise return False.” The caller now knows what `True` establishes and what `False` requires it to do.

Contracts should specify observable behavior, not unnecessary implementation details. The validation contract does not need to require a particular loop syntax. An implementation can change while its contract stays stable. Formal precondition/postcondition reasoning will be developed in Lesson 06, after the remaining SC02 lessons.

### 5.2 Dependencies and execution order

A dependency exists when one responsibility needs a result, guarantee or resource supplied by another. A calculation that expects valid input depends on validation having succeeded. Formatting depends on totals having been calculated. Rejection does not require those totals.

A hierarchy describes a whole and its parts; a dependency graph describes relationships among them. They answer different questions. A tree drawn on paper is not enough if its children must run in a particular order or if one branch must stop early.

```text
Candidate basket
       |
       v
Validate basket
       |
       +--- invalid ---> Display rejection ---> End
       |
       +--- valid -----> Calculate bill
                              |
                              v
                         Display bill ---> End
```

The successful path has a definite order. The validation result controls whether calculation is permitted. On an invalid path there are no meaningful bill totals. Do not use a zero total as an error indicator because zero is also a legitimate result for an empty basket.

### 5.3 How partial solutions compose

For each edge between components, check the following questions:

- Does the producer supply all the information the consumer requires?
- Do the types, meaning, units and permitted ranges agree?
- Does the producer establish the assumptions the consumer relies on?
- What happens when the producer cannot produce a successful result?
- Does the composition preserve the intended side effects and their order?

For example, `calculate_bill` may return three values, whereas `display_bill` expects three individual monetary amounts in a specific order. If the caller swaps the discount and payable values, each function may be correct in isolation yet the receipt is wrong. Testing the boundary and the complete workflow is therefore necessary.

A side effect is an observable change beyond returning a result, such as printing, writing to storage or sending a request. In the example, calculation returns values; display prints text. The distinction makes it possible to test the calculation without performing output. It also prepares you to separate business rules from external I/O in later projects.

## 6. Worked example — decompose a customer bill

### 6.1 Requirements and scope

Reuse the Lesson 04 policy. The program receives an already acquired Python object, which is a candidate basket. No text parsing or console input is part of this exercise. Values are synthetic and represent integer paise, not floating-point rupee amounts.

| ID | Requirement |
|---|---|
| R1 | Accept a built-in list of zero to ten items, inclusive. Each item must be an exact Python `int` between 0 and 100,000 paise, inclusive. Reject booleans, strings, floats and missing values. |
| R2 | Subtotal is the sum of all validated prices. An empty basket has subtotal zero. |
| R3 | If subtotal is at least 10,000 paise, discount is 10% rounded down to a whole paise. Otherwise discount is zero. |
| R4 | Payable is subtotal minus discount. |
| R5 | For a valid basket display subtotal, discount and payable in rupees, with two digits after the decimal point. |
| R6 | For an invalid basket display only `Invalid basket`; do not calculate or display a successful bill. No mutation of the basket is permitted. |

The exact-type rule is intentionally narrow so we can reason about a simple input domain. Python's `bool` is a subclass of `int`, so a check using `isinstance(value, int)` alone would accept `True` and `False`. Here we intentionally use `type(value) is int` to exclude them. In other systems the accepted type policy may differ. The basket rule similarly accepts only the built-in list, not arbitrary iterables or custom subclasses. This is an educational policy, not a general recommendation to reject subclasses.

No payment is taken, no real invoice is issued and no external service is contacted. Taxes, product quantities, refunds, multiple currencies, persistent storage and concurrent updates are non-goals. These exclusions matter: a correct solution to this small problem is not a complete checkout system.

### 6.2 Responsibility hierarchy

```text
Produce a bill or reject a candidate basket
├── Validate the basket
│   ├── Check container type and size
│   └── Check each price type and range
├── Calculate bill totals (only after successful validation)
│   ├── Accumulate subtotal
│   ├── Determine discount eligibility
│   ├── Calculate whole-paise discount
│   └── Calculate payable amount
└── Display outcome
    ├── Format subtotal, discount and payable on success
    └── Display rejection on failure
```

The caller coordinates the responsibilities. Coordination is itself a small, meaningful design role: it selects the correct path and transfers the results. The caller does not duplicate the price validation or discount formula.

### 6.3 Contracts for the three responsibilities

| Responsibility | One-line contract |
|---|---|
| `validate_basket(candidate)` | Given any candidate object, return a Boolean indicating whether it meets R1; do not change it or print. |
| `calculate_bill(prices)` | Given a validated, unchanged basket, return `(subtotal, discount, payable)` in integer paise according to R2–R4; do not mutate the input or print. |
| `display_bill(totals)` | Given the three valid monetary totals in the specified order, print exactly three labeled amounts in INR with two decimal digits (R5). |

The rejection path belongs to the presentation responsibility at the orchestration boundary: if validation returns `False`, print `Invalid basket` and stop (R6). There is no call to `calculate_bill` or `display_bill` on that path. We deliberately keep this single-line rejection in the caller rather than inventing another function for it.

There is a small supporting abstraction, `format_money(amount)`: given a nonnegative integer number of paise from the valid bill domain, return a string in the form `INR X.YY`. It does not print. Its caller is `display_bill`, not the validator or calculator. The calculator does not need to know the display format.

The permitted input is unchanged between validation and calculation in this synchronous local example. If another actor could mutate the basket between those steps, a previous validation might no longer be reliable; defensive copying, immutable representations and concurrency control are later subjects.

### 6.4 Pseudocode first

```text
VALIDATE_BASKET(candidate)
    IF candidate is not an exact built-in list: RETURN false
    IF length(candidate) > 10: RETURN false
    FOR each price IN candidate
        IF price is not an exact integer: RETURN false
        IF price < 0 OR price > 100000: RETURN false
    RETURN true

CALCULATE_BILL(valid_prices)
    subtotal ← 0
    FOR each price IN valid_prices
        subtotal ← subtotal + price
    IF subtotal >= 10000
        discount ← subtotal integer-divided by 10
    ELSE
        discount ← 0
    payable ← subtotal - discount
    RETURN subtotal, discount, payable (in that order)

FORMAT_MONEY(amount)
    whole_rupees ← amount integer-divided by 100
    remaining_paise ← amount remainder 100
    RETURN formatted text with exactly two remainder digits

DISPLAY_BILL(totals)
    PRINT labeled formatted subtotal
    PRINT labeled formatted discount
    PRINT labeled formatted payable

PRODUCE_BILL(candidate)
    IF VALIDATE_BASKET(candidate) is false
        PRINT "Invalid basket"
        STOP
    totals ← CALCULATE_BILL(candidate)
    DISPLAY_BILL(totals)
    STOP
```

Observe the order inside validation: the container type is checked before measuring its length, and the price type is checked before comparing numeric ranges. This avoids attempting numeric comparisons on objects that the contract does not permit.

### 6.5 Dry run of a normal basket

Input: `[2500, 3500, 3000, 1000]`.

First predict the result without executing Python. The type and size are valid; all four prices are exact integers within the permitted range. The validator returns `True`.

| Calculation step | Current price | Subtotal in paise |
|---|---:|---:|
| Initialize | — | 0 |
| 1 | 2,500 | 2,500 |
| 2 | 3,500 | 6,000 |
| 3 | 3,000 | 9,000 |
| 4 | 1,000 | 10,000 |

The threshold comparison is `10000 >= 10000`, which is true. Discount is `10000 // 10 = 1000` paise. Payable is `10000 - 1000 = 9000` paise. The calculator returns `(10000, 1000, 9000)`. The display responsibility formats the values, without changing the original tuple or recalculating the discount.

```text
Subtotal: INR 100.00
Discount: INR 10.00
Payable: INR 90.00
```

### 6.6 Dry run of an invalid basket

Input: `[2500, -1]`.

| Responsibility | Observed paper state | Next step |
|---|---|---|
| Validate | List size is 2; first price accepted; second price is below zero. | Return False. |
| Coordinate | Validation failed. | Select rejection branch. |
| Calculate | Not called. | None. |
| Display success | Not called. | None. |
| Present rejection | Print `Invalid basket`. | End. |

The correct result is not a subtotal of 2,499 paise. It is a rejection. Silently dropping the invalid price would also violate the contract because it would change the input basket without permission.

### 6.7 Dry run of the empty and rounding boundaries

An empty list satisfies the size constraint. The validator visits zero items and returns `True`. The calculator also visits zero items; subtotal remains zero, discount is zero, payable is zero. Display prints three zero amounts. A missing basket (`None`) instead fails container validation. Empty and missing are not interchangeable.

For `[10009]`, discount is `10009 // 10 = 1000`, not 1001. Payable is 9009. For `[10010]`, discount is 1001 and payable is again 9009. Rounding down is a policy choice in this exercise and must be explicitly specified. The nonnegative domain ensures that floor division gives the desired whole-paise result.

## 7. Python demonstration — compose the responsibilities

### 7.1 Read the reference implementation

The following script is a guided preview. Type it into a temporary file in your private practice workspace, or read it line by line and simulate it first. No additional curriculum file or directory is required. Use an existing Python 3 installation (the examples are intended for Python 3.12-compatible syntax).

```python
def validate_basket(candidate):
    if type(candidate) is not list:
        return False
    if len(candidate) > 10:
        return False
    for price in candidate:
        if type(price) is not int:
            return False
        if price < 0 or price > 100000:
            return False
    return True


def calculate_bill(prices):
    subtotal = 0
    for price in prices:
        subtotal = subtotal + price
    if subtotal >= 10000:
        discount = subtotal // 10
    else:
        discount = 0
    payable = subtotal - discount
    return subtotal, discount, payable


def format_money(amount):
    rupees = amount // 100
    paise = amount % 100
    return f"INR {rupees}.{paise:02d}"


def display_bill(totals):
    subtotal, discount, payable = totals
    print("Subtotal:", format_money(subtotal))
    print("Discount:", format_money(discount))
    print("Payable:", format_money(payable))


def produce_bill(candidate):
    if not validate_basket(candidate):
        print("Invalid basket")
        return
    totals = calculate_bill(candidate)
    display_bill(totals)


basket = [2500, 3500, 3000, 1000]
produce_bill(basket)
```

Expected output:

```text
Subtotal: INR 100.00
Discount: INR 10.00
Payable: INR 90.00
```

### 7.2 Syntax and execution walkthrough

You have already encountered assignment, arithmetic, comparisons, loops and named abstractions. Here are the additional features you need to read this example, without studying their full language specification yet:

| Construct | Meaning in this example |
|---|---|
| `def validate_basket(candidate):` | Defines a named function with one parameter. Defining it does not execute its body. |
| `validate_basket(candidate)` | Calls the function with an object supplied by the caller. |
| `type(candidate) is not list` | Checks whether the object's exact type differs from the built-in list type. |
| `len(candidate)` | Returns the number of list items. |
| `for price in candidate:` | Visits each list item in order. The indented body executes for each item. |
| `price < 0 or price > 100000` | Rejects a price outside the inclusive range. |
| `return False` | Finishes that invocation and supplies a Boolean result to its caller. |
| `return subtotal, discount, payable` | Returns a tuple containing the three values in that order. |
| `subtotal, discount, payable = totals` | Unpacks three values into three names. The order must match the contract. |
| `if not validate_basket(candidate):` | Enters the rejection branch if validation is false. |
| Bare `return` | Ends the current function, returning `None` implicitly as its result. |
| `f"INR {rupees}.{paise:02d}"` | Formats the whole rupees and zero-pads a nonnegative integer remainder to at least two digits. Since remainder is 0–99, it displays exactly two. |
| `print(...)` | Writes the supplied text to standard output in this example. |

Python first executes the function definitions, binding their names to function objects. When execution reaches `produce_bill(basket)`, a call begins and its body executes. A successful validation returns a Boolean. Only then is `calculate_bill` called. Its three returned integers are passed as a tuple to `display_bill`. The formatter returns strings; the display function prints them. The display and orchestration functions return `None` when they finish, because their purpose here is output, not returning a bill object.

A function call does not automatically copy the passed list. The parameter is bound to the supplied object. The implementation does not change the list, so the same object remains valid in this sequential example. Local variable bindings used in one function are not directly used by the other functions; information crosses the boundary through arguments and return values. Detailed scope, object identity, mutability and parameter semantics belong to Modules 02 and 04.

### 7.3 Why the boundary matters

Notice what is absent from `calculate_bill`: no `input`, no `print`, no file access, no payment request and no hidden lookup of discount settings. For the specified domain, its result depends only on the input prices and the fixed synthetic policy. You can verify the returned values without caring how a receipt is displayed. A different presentation can reuse the calculator if it respects its contract.

This does not imply the calculation is safe for arbitrary caller input. The calculator deliberately assumes its input has been validated. Calling it directly on an invalid list is outside its contract; a future public API would need to enforce its own entry boundary. A good composition makes the obligation clear and keeps the route through validation explicit.

### 7.4 Run the invalid path

After reading the complete script, change only the last two lines to use a different input (do not change any function):

```text
basket = [2500, -1]
produce_bill(basket)
```

Expected output is exactly `Invalid basket` followed by a newline. Then try `[10000]`, `[]`, and `None`, recording your predictions first. The invalid path must not print a successful monetary result. A visible rejection alone is not proof that no calculation happened; inspect the call path or use the failure test below.

## 8. Guided practical lab — design and verify the bill

**Purpose:** demonstrate the ability to decompose and compose a small business rule before writing code.  
**Prerequisites:** Sections 1–7, paper arithmetic, ability to run a local Python script if available.  
**Difficulty:** foundational.  
**Input/output contract:** R1–R6 in Section 6.  
**Allowed tools:** paper, local text editor and existing Python interpreter; no external data or network.  
**Deliverables:** problem specification, decomposition tree, three one-line contracts, dependency map, traces, runnable guided code or explicit execution blocker, test table and independent variation evidence.

### 8.1 Phase A — design before implementation

Hide the reference implementation temporarily. In your notebook, describe the task in one sentence, then record every requirement R1–R6 in your own words. For each requirement identify the responsibility that owns it. Draw the successful and rejected paths, including the exact point at which the workflow stops on failure.

Write a contract for validation, calculation and display. Check that output units and tuple ordering agree. Explain why rejecting a missing basket is different from processing an empty basket. Draw a trace for `[2500, 3500, 3000, 1000]`, `[9999]`, `[10000]`, `[10001]`, and `[2500, -1]` before executing any code.

### 8.2 Phase B — test the component boundaries

Once you have saved the guided script, the following verification block can be appended after the script's final `produce_bill(basket)` call. It uses Python assertions as checks of expected behavior. Run normally, not with `python -O`, which can disable assertions. Assertions here are testing aids, not the runtime validation mechanism.

```python
assert validate_basket([]) is True
assert validate_basket([100000]) is True
assert validate_basket([True]) is False
assert validate_basket([100001]) is False
assert validate_basket(None) is False
assert calculate_bill([9999]) == (9999, 0, 9999)
assert calculate_bill([10000]) == (10000, 1000, 9000)
assert calculate_bill([10009]) == (10009, 1000, 9009)
assert format_money(5) == "INR 0.05"
assert format_money(100) == "INR 1.00"
print("Component checks passed")
```

The assertion checks compare actual return values against previously specified expected results. The message prints only if execution reaches it. It does not establish that every possible basket is correct. Notice that the component test calls the calculator directly only with valid baskets, satisfying its contract.

### 8.3 Phase C — test composition with a protected expected-results table

For every row, replace the basket at the bottom of the guided script, predict the result and run it (or trace it on paper). Record observed output separately from the expected values below. The figures in the table are integer paise; presentation must still format all three correctly.

| ID | Candidate | Subtotal | Discount | Payable / rejection |
|---|---|---:|---:|---|
| V1 | `[2500, 3500, 3000, 1000]` | 10000 | 1000 | 9000 |
| V2 | `[9999]` | 9999 | 0 | 9999 |
| V3 | `[10000]` | 10000 | 1000 | 9000 |
| V4 | `[10001]` | 10001 | 1000 | 9001 |
| V5 | `[]` | 0 | 0 | 0 |
| V6 | `[0, 0]` | 0 | 0 | 0 |
| V7 | Ten prices of 100000 each | 1000000 | 100000 | 900000 |
| V8 | `[10009]` | 10009 | 1000 | 9009 |
| V9 | `[10010]` | 10010 | 1001 | 9009 |
| V10 | `[6000, 6000]` | 12000 | 1200 | 10800 |
| V11 | `[5]` | 5 | 0 | 5 |
| N1 | `None` | — | — | Invalid basket |
| N2 | `"10000"` | — | — | Invalid basket |
| N3 | `(10000,)` | — | — | Invalid basket |
| N4 | `[100001]` | — | — | Invalid basket |
| N5 | `[-1]` | — | — | Invalid basket |
| N6 | `[True]` | — | — | Invalid basket |
| N7 | `[10000.0]` | — | — | Invalid basket |
| N8 | `["10000"]` | — | — | Invalid basket |
| N9 | Eleven zero prices | — | — | Invalid basket |
| N10 | `[10000, None]` | — | — | Invalid basket |
| N11 | `[10000, -1]` | — | — | Invalid basket |

Use explicit list notation or a repeated list expression such as `[100000] * 10` for V7. The expression repeats the item ten times; it is a short way to construct the test fixture. List operations are covered in depth later.

Do not alter the expected results merely to match a faulty implementation. If the result differs, preserve the mismatch and find its cause. If the requirements themselves were changed deliberately, version both the requirement and the test expectation and explain the change.

### 8.4 Phase D — change a requirement independently

The business owner now requests free delivery for baskets of at least 20,000 paise **after the discount**, otherwise a delivery charge of 500 paise. Keep all previous rules, including rejection and integer arithmetic. For this variation, an empty basket still has no delivery charge. The payable display must distinguish the amount after discount, delivery charge, and final amount. Do not modify the original working example until you have recorded the new requirements and predictions.

Decide whether the delivery rule belongs in the calculation responsibility or merits a named subproblem. Both can be reasonable at this scale; justify the choice. Identify which old contracts must change and which remain valid. Design cases for immediately below, at and above the delivery threshold, the empty basket and invalid input. Be careful: eligibility is determined using the post-discount amount, not the original subtotal. Use hand calculations to select baskets that actually reach the desired boundary values. Implement or simulate your design without copying a solution. No complete solution is provided.

Hints, only after a first attempt:

1. Identify the value that the delivery policy consumes and which responsibility produces it.
2. Some adjacent subtotals have the same post-discount amount because of whole-paise rounding; construct boundary cases from the desired amount, then verify them.
3. Preserve the no-calculation rejection path. Extend the presentation contract only after deciding exactly which new totals it will receive.

**Acceptance:** demonstrate the old rules are still correct except where the new specification explicitly changes them, show a valid case where the fee applies, demonstrate boundary behavior, prove rejection produces no success output, and defend your new decomposition without AI. A correct paper solution can establish design evidence; runnable implementation evidence remains pending until executed.

### 8.5 Evidence record

Use a table like this for actual results. Do not fill it with anticipated passes.

| Test ID | Requirement | Expected outcome (before running) | Actual outcome | Method (paper / executed) | Decision and next action |
|---|---|---|---|---|---|
| | | | | | |

Record interpreter version (`python --version`, or the equivalent command for your environment), OS, example revision, any changes, date, actual output, unresolved mismatches and whether assistance was used. If a terminal command is unavailable, use the interpreter you already have or mark execution blocked; do not install unknown software merely to finish this exercise.

## 9. Evaluate the decomposition and debug its boundaries

### 9.1 Requirement-to-responsibility traceability

A decomposition is complete only relative to a defined problem. A component list that looks organized but does not cover all required behavior is incomplete. Review the following map against Section 6.

| Requirement | Owning responsibility | Evidence needed |
|---|---|---|
| R1 — permitted type, size and prices | Validation | Normal, empty, maximum-size and rejection cases |
| R2 — subtotal | Calculation | Single and multi-item sums, zero items |
| R3 — discount | Calculation | Below, at and above threshold; rounding |
| R4 — payable | Calculation | Exact arithmetic and independently expected results |
| R5 — successful presentation | Display and formatter | All three labels, correct order, two decimal digits |
| R6 — rejection and no mutation | Coordinator (rejection); all components (no mutation) | No success output, no calculation on rejection; original list unchanged |

This is a small example of requirements traceability: relate each requested behavior to its implementation responsibility and verification evidence. Detailed requirements and acceptance-test design are taught in Lesson 09. Here the map helps you check that decomposition has not lost part of the original problem.

### 9.2 Four common interface defects

| Symptom | Likely boundary defect | Diagnostic question |
|---|---|---|
| Bill printed for a negative price | Validation result was ignored or validation itself is incorrect. | Was calculation reached only after successful validation? |
| Discount printed as payable | Values passed in the wrong order. | Does the caller follow the calculator's return contract? |
| Correct number of paise but incorrect display | Incorrect formatting or units. | What values did calculation return before display? |
| Different answer on a second run with the same list | Accidental mutation or hidden state. | Did any responsibility alter the supplied input or depend on an external value? |

When debugging a decomposed solution, do not randomly modify each part until the output looks correct. Establish the smallest reproducible input, predict the correct intermediate results, inspect each boundary and locate the first point at which observed behavior diverges from the expected contract.

### 9.3 Worked defect: correct components, incorrect composition

Suppose an engineer writes the following separate script. Predict its output and compare it with the contract before reading the explanation.

```python
def calculate_bill(prices):
    subtotal = 0
    for price in prices:
        subtotal = subtotal + price
    if subtotal >= 10000:
        discount = subtotal // 10
    else:
        discount = 0
    return subtotal, discount, subtotal - discount


def display_bill(totals):
    subtotal, discount, payable = totals
    print("Subtotal (paise):", subtotal)
    print("Discount (paise):", discount)
    print("Payable (paise):", payable)


# Deliberate defect: the two values are swapped at the call boundary.
subtotal, discount, payable = calculate_bill([10000])
display_bill((subtotal, payable, discount))
```

This small diagnostic uses a paise-only display contract to isolate the tuple-order issue from currency formatting. It assumes a valid fixture and omits validation for that reason. It is not the complete billing program from Section 7.

Actual output of the defective design should be:

```text
Subtotal (paise): 10000
Discount (paise): 9000
Payable (paise): 1000
```

The expected discount and payable values are 1,000 and 9,000 paise respectively. The calculation returned the correct tuple, but the caller rearranged two positions. Both functions can still pass tests when called correctly. A workflow test detects the integration defect.

Correct just the final call to `display_bill((subtotal, discount, payable))` and verify the three lines again. A simpler change, if the caller does not need the individual names, is `display_bill(calculate_bill([10000]))`. That version preserves the tuple order directly. A later module can introduce named data structures that make such ordering errors less likely. For now, the interface must be explicit and tests must detect a mismatch.

Run the correction against `[9999]`, `[10000]`, and `[10001]`. Use the existing expected table, not the corrected implementation, as the source of truth. A check such as `subtotal == discount + payable` is useful but not sufficient: swapping the discount and payable would still satisfy the sum. Check each field's meaning independently.

### 9.4 Failure-path verification

A program can display `Invalid basket` while still secretly calculating the invalid input first. To distinguish those behaviors, use the following optional test after the complete script in Section 7. This is an advanced reading preview of a test double — a temporary replacement used to observe whether a dependency is reached. You are not expected to memorize the replacement technique yet.

```python
original_calculator = calculate_bill


def forbidden_calculator(prices):
    raise RuntimeError("Calculation must not run for invalid input")


try:
    calculate_bill = forbidden_calculator
    produce_bill([-1])
finally:
    calculate_bill = original_calculator
```

Expected output: `Invalid basket`. If the coordinator incorrectly calls the calculator, the replacement raises an error and the test fails. `finally` restores the original name binding even if an exception occurs; exception handling and function objects will be covered later. This test intentionally changes a function binding only inside the temporary practice script, never in a real billing application. It does not measure the actual calculator's behavior. It checks the control path through the caller.

A test double must not replace the behavior you are trying to verify. Continue to run actual calculation tests with the original implementation. Do not weaken the failure test, remove the error, or change the invalid input just to obtain a pass.

### 9.5 Is the decomposition good enough?

Use the following questions in a design review:

- Can you state each responsibility in one short sentence?
- Does each responsibility have a clear input and output or observable effect?
- Does every requirement map to at least one responsible part?
- Are the successful and failure paths both complete?
- Are dependencies explicit, including ordering, units and assumptions?
- Can a single component be tested without executing unrelated external actions?
- Can a likely policy change be localized without breaking other contracts?
- Is there unnecessary duplication, indirection or hidden state?
- Can a beginner explain the complete data flow in a single diagram?

If changing the display format requires editing validation, calculation and display, investigate why. If moving from a console to a web interface requires rewriting the arithmetic, investigate the business boundary. If every simple arithmetic expression requires another file and layer, simplify. No fixed number of functions guarantees a good design.

## 10. Engineering applications and resource trade-offs

### 10.1 From a small script to software services

In a later backend project, the bill might arrive as a JSON request and the result might be stored in a database. The same conceptual responsibilities are still useful:

```text
External request → decode/parse → validate → business calculation
                                            ↓
                                  approved result → persistence (if required)
                                            ↓
                                   response formatting → external response
```

This is a conceptual success path, not an implementation. A real service must define what happens when parsing, authorization, database operations or response delivery fail. The calculation should not depend on a specific HTTP framework or database merely because a service needs those technologies. This makes the core logic easier to verify without creating accounts, connections or persistent records.

Transport concerns include receiving and sending messages. Persistence concerns include storing and retrieving information so that it survives the current process. Business rules determine what results are permitted and how they are derived. Each is a legitimate engineering responsibility, but they change for different reasons. Separating them is often valuable; introducing a network service for each responsibility is not necessary. A single application with a few well-designed functions can be the better starting point.

### 10.2 Pattern recognition across disciplines

The following examples are conceptual applications, not additional implementations or prerequisites for this lesson.

| Discipline | Example decomposition | Boundary to protect |
|---|---|---|
| Software engineering | Validate order, calculate amount, present outcome | Pricing policy independent of UI. |
| Data engineering | Read synthetic rows, validate schema, transform, summarize, write results | Invalid records handled according to an explicit data policy. |
| DevOps/SRE | Collect log records, parse, classify, aggregate, report | Analysis separated from any remediation action. |
| Backend engineering | Parse request, authorize, validate, run domain rule, construct response | Authorization and validation precede protected operations. |
| Machine learning | Validate dataset, compute features, fit or infer, evaluate, report | Training and evaluation data boundaries remain explicit. |
| MLOps | Admit model artifact, run evaluation, compare release criteria, decide promotion | Do not promote when required checks fail. |
| Generative AI | Validate request, retrieve permitted context, invoke model, evaluate output, respond | Untrusted input and model output are not automatically authorized instructions. |
| Agentic AI | Specify task, select allowed action, check authority, execute if permitted, verify result | A proposed action is not itself authorization to execute. |
| AI infrastructure | Collect usage, validate records, aggregate consumption, estimate cost, reconcile | Measured usage and estimated cost are distinct from billed amounts. |

All of these problems use some combination of input validation, transformation, decisions, external effects and verification. They differ in their data, failure modes and risk. You should recognize the reusable pattern without assuming that a toy billing script solves those systems. Service architecture, machine learning pipelines, deployment, distributed failure handling and agent authorization are later roadmap topics.

### 10.3 Time and memory reasoning

Let `n` be the number of prices in a valid list. The validation loop visits `n` items, and the calculation loop visits `n` items again. The total is two passes, not a nested loop. The number of per-item visits is `2n`; with bounded-size integers and the usual constant-cost model for these simple operations, the generalized running time grows linearly with `n`, written `O(n)`. On an invalid input, validation may return early; the number of visited items can be smaller. An oversized list is rejected before the item loop.

The literal exercise has a maximum of ten items, so it has a fixed upper bound on item visits (20 on the successful path). Discussing growth with `n` describes the generalized pattern rather than an unbounded runtime for this specific capped exercise.

The validator does not create a second list. The calculator holds a running subtotal, discount and payable, and returns a fixed-size tuple. The formatter produces a small string per amount. Excluding the existing input, the fixed-size output and interpreter overhead, the number of additional scalar variables is constant with respect to `n`. For these bounded prices and basket size, the example uses bounded extra storage. For a generalized problem with arbitrary-precision integers, bit size and arithmetic costs can grow; this lesson uses the simpler bounded-number model.

Could you validate and sum in one pass? Yes, if the design explicitly permits internal partial calculations while withholding all successful results until validation finishes. But our current requirement R6 says no calculation for invalid baskets, and the guided implementation deliberately establishes validity before starting the calculator. A fused loop would change that responsibility or failure-path contract and requires review, not merely an optimization. Two simple passes are inexpensive here and provide a clean testing boundary. Later, for very large datasets or streaming inputs, different contracts and careful performance measurements may justify another approach.

Do not claim a speed improvement just because you split or merged functions. Functions have call overhead, and extra copies or expensive I/O may dominate runtime. No measured performance benchmark is required here. Choose a clear, correct design first and optimize when a real requirement and evidence justify it.

### 10.4 Security, safety and evidence discipline

Validate before performing sensitive operations. A valid numeric value does not establish identity, authorization or permission to charge a customer. Our validator is only a data contract check. Do not confuse a safe synthetic local demonstration with an authorized real financial system.

Keep examples local and synthetic. Never paste customer records, financial statements, access tokens, private logs or confidential source code into an AI tool for this exercise. Do not execute code or shell commands supplied by an untrusted model without reviewing their effects. This exercise needs neither network nor file writes beyond your own temporary practice file.

If using AI after your first independent attempt, ask it to explain a specific discrepancy or suggest additional cases, then independently verify the claim. Retain the original expected results. Examine whether the suggested solution skips validation, silently changes the policy, hides a side effect, deletes a failing test, or adds an unnecessary dependency. You remain responsible for the design and its evidence.

## 11. Independent practice — progressively remove guidance

The following activities are intentionally unsolved. Before implementing each, write a problem statement, identify inputs and outputs, list constraints, draw a decomposition tree and dependency flow, write one-line contracts, predict normal and boundary/negative outcomes, and then implement or simulate. Use only the constructs you can explain. Pseudocode and paper traces are acceptable where a needed Python concept belongs to a later lesson; mark executable work pending until you actually run it. The activities are part of this lesson, not separate project repositories.

### Exercise 1 — Delivery quotation

**Level:** beginner. **Objective:** distinguish validation, computation and presentation for a new domain.

A parcel has a weight supplied as an exact integer number of grams, from 1 to 5,000 inclusive. The delivery charge is 2,000 paise for weights up to and including 1,000 grams and 4,000 paise otherwise. Reject all other inputs, including missing values, booleans and decimal weights. On success, display the charge as INR with two decimal places. Do not perform an actual delivery request.

Examples: a parcel of 1,000 grams costs INR 20.00; a parcel of 1,001 grams costs INR 40.00. Include tests for weights 1, 0, 5,000, 5,001, `True`, `None`, and `"1000"`. Write expectations yourself before running. Reuse the idea of formatting, not a billing policy that does not apply to parcels.

**Hint after an attempt:** Which step determines whether weight is permitted? Which step owns the pricing threshold? Which should know the output format?

**Acceptance:** complete contracts, trace the exact threshold, reject invalid values before quoting, and demonstrate one previously unseen valid weight. Explain how a change in the charge would affect the design.

### Exercise 2 — Synthetic measurement summary

**Level:** beginner to intermediate. **Objective:** transfer the validate–aggregate–present pattern without copying a price calculator.

Input is an exact list of zero to eight exact integer readings in the range 0–100 inclusive. Count readings at least 60 and report total count, qualifying count and non-qualifying count. An empty list is valid and produces three zero counts. If any reading is invalid, reject the entire list and publish no success summary. Do not mutate the input. The data are synthetic, not actual sensor or health readings.

Example: `[20, 60, 100]` produces counts `(3, 2, 1)` in the order specified. Design cases for `[59, 60, 61]`, `[]`, eight valid readings, nine readings, `[101]`, `[False]`, and a mixture of valid and invalid readings. Predict each result.

**Hint after an attempt:** a count is a different aggregate from a sum of monetary values. Decide whether to compute the non-qualifying count directly or derive it from the other two counts.

**Acceptance:** clear responsibilities, correct threshold inclusivity, explicit rejection path, unchanged original list and a test that checks each output field independently.

### Exercise 3 — Change the presentation without changing the calculation

**Level:** intermediate. **Objective:** practice abstraction and localized change.

Using the guided billing program, design a second presentation that prints the payable amount first, followed by subtotal and discount, using the `₹` symbol rather than `INR`. The calculation still returns the same three integer values in its original order. Keep invalid-input behavior unchanged. Use the ordinary terminal only if it supports displaying the symbol; otherwise verify the string representation or perform a paper trace and record the environment limitation.

For the fixture `[10000]`, the first displayed line should be `Payable: ₹90.00`. Establish complete expected output before changing the code. Verify below, at and above the discount threshold and one invalid fixture.

**Hint after an attempt:** the contract of the presentation changes; the discount rule does not. Reordering display lines is not equivalent to reordering the calculator's returned values.

**Acceptance:** no changes to validation or calculation behavior, exact new display contract, same numeric results and preserved rejection path. Explain why the change can be localized.

### Exercise 4 — Inspect a proposed decomposition

**Level:** intermediate design review. **Objective:** identify incomplete requirements and excessive coupling.

A teammate proposes: `read_prices → print_discounted_receipt → save_receipt`. The second step reads a global discount setting, skips negative prices and prints totals. The third step saves whatever the second step produced, even on failure. The stakeholder requires the original R1–R6 behavior, plus storage only after a successful calculation. No actual storage operations are required: use paper simulation or a local in-memory marker if you already know how to implement it.

Identify missing responsibilities, conflicting assumptions, hidden dependencies and unsafe side effects. Draw an improved dependency graph. Specify what a storage failure would mean for the observable outcome; record it as a stakeholder decision if the requirement does not specify it. Propose tests that distinguish a successful calculation, invalid basket, and simulated storage failure. Do not silently claim that a printed receipt establishes durable storage.

**Hint after an attempt:** trace the invalid input to every possible external effect and ask whether each effect is authorized by the contract.

**Acceptance:** identify all visible conflicts, preserve the original rules, explicitly identify unresolved storage behavior, and explain the revised composition without implying that storage has been implemented or tested when it has only been simulated.

### Exercise 5 — Independent business-rule project preparation

**Level:** intermediate synthesis. **Objective:** prepare for the module's business-rule project without copying its future solution.

Choose a synthetic business problem such as a library borrowing rule, inventory restocking suggestion, or subscription eligibility rule. Define one simple finite input contract, at least two business rules, one boundary, one invalid case and one success presentation. No personal information, real transactions or external resources are permitted.

Design at least three meaningful responsibilities and one failure path. Write contracts and a dependency map, then derive at least six test cases, including normal, boundary, missing or invalid and changed-requirement cases. Implement or simulate the algorithm. After you have recorded the original behavior, change a single rule and show which part of the design changes and which expected outputs remain stable.

**Hint after an attempt:** if a subproblem has no clear input, output or effect, it may not be a meaningful decomposition boundary.

**Acceptance:** demonstrate requirement coverage, explicit dependencies, no unapproved side effects, independently calculated expectations, an honest evidence record and an oral or written technical defense. This is preparation, not acceptance of the later module-level project.

## 12. Knowledge assessment and mastery verification

### 12.1 Questions — answer without consulting the examples

1. What is problem decomposition, and why is it different from writing more functions?
2. How do a requirement, a constraint, an assumption and a non-goal differ? Give an original example of each.
3. Explain how decomposition, abstraction and pattern recognition cooperate when designing software.
4. What distinguishes a responsibility tree from a dependency graph?
5. Why should the calculator not depend on the receipt's currency symbol?
6. Why is a `False` validation result not equivalent to a valid zero subtotal?
7. How can two correct components produce an incorrect combined result? Give an example other than the worked tuple-order defect.
8. Why is the exact threshold case important for verifying the discount policy?
9. What additional evidence would show that an invalid basket never reaches calculation?
10. When might one clear function be better than ten tiny functions?
11. If a valid list of `n` prices is traversed twice, why is the number of visits `2n` rather than `n²`?
12. Why does a program that passes a synthetic test not establish production readiness or authorization for real-world actions?

Do not treat recognition of terminology as mastery. Use a concrete example and explain how the design would behave. The questions do not have a supplied answer key because they are independent assessment tasks; compare your reasoning to the earlier explanations only after your initial attempt.

### 12.2 Demonstration gate

Use this provisional self-assessment rubric as a lesson-level learning aid. Score 0 for not demonstrated, 1 for demonstrated with substantial guidance, and 2 for demonstrated independently with correct evidence. Do not fill in scores until you have performed the activity.

| Competency | Required demonstration | Score |
|---|---|---|
| Problem definition | Write an unambiguous new specification with constraints and non-goals. | |
| Decomposition | Identify cohesive responsibilities and justify granularity. | |
| Contracts | Write compatible inputs, outputs, units and failure behavior. | |
| Dependencies | Draw success and rejection paths and explain their ordering. | |
| Composition | Trace the flow of actual values across boundaries. | |
| Correctness | Predict and verify normal, boundary and invalid cases. | |
| Debugging | Locate and correct a boundary defect without weakening expected results. | |
| Adaptation | Change one requirement independently and demonstrate affected behavior. | |
| Engineering judgment | Explain separation of rules, presentation and external side effects. | |
| Evidence integrity and safety | Record actual methods and outcomes; use only permitted synthetic inputs and local execution. | |

Aim for 2 on each competency before considering this lesson independently mastered. A strong score elsewhere does not compensate for an unsafe action, false evidence, or failure to explain the design. If your actual execution is unavailable, record the relevant programming verification as pending; a paper trace is useful evidence of reasoning, not proof of execution. This lesson self-check does not replace the official module or stage completion gate.

### 12.3 Remediation and retest

- If you cannot define the task clearly, revisit Section 4 and write the specification for a different small problem before trying again.
- If your decomposition has unclear boundaries, write the one-line contracts before drawing the tree. Remove or combine steps that do not have distinct purposes.
- If results are correct in isolation but wrong when combined, trace arguments and return values at the first failing interface.
- If you repeatedly miss edge cases, select a threshold, write the values immediately below, at and above it, and predict results before running.
- If you relied on AI to create the independent solution, start a fresh task without assistance. Explain the code, manually trace it and make a small requirement change yourself.

Keep the failed attempt and its correction. A fresh successful attempt is stronger evidence than editing an original record to make it appear that there was never a mistake.

## 13. Summary and downstream learning handoff

Problem decomposition starts with understanding the required outcome. A good design divides the problem into meaningful responsibilities, specifies their contracts, makes dependencies visible and combines their solutions without losing success or failure behavior. Abstraction lets callers rely on those contracts without needing all the implementation details. Pattern recognition helps you identify useful approaches in a new domain, while the domain's own requirements determine correctness.

In the worked bill, validation establishes the permitted domain, calculation derives the three monetary values, and display presents them. The coordinator ensures that calculation and successful presentation occur only after validation. A small formatter handles monetary text. The complete solution is verified at both individual component boundaries and the integrated workflow, including invalid inputs and deliberate defects.

Before moving on, you should be able to answer: What does each part do? What does it receive? What does it produce or change? What does it depend on? What happens if it fails? How would you know the whole design satisfies the original requirements?

Next in the intended study sequence: [07 — Pseudocode, Flowcharts, and Dry Runs](07-pseudocode-flowcharts-and-dry-runs.md). The filename numbering is preserved; Lesson 06 belongs to the next subcategory and follows Lessons 07 and 08 in the roadmap's study order. Detailed program-state modelling, formal preconditions and postconditions, requirements-to-test design and correctness reasoning have their own lessons. Python collection semantics, full control-flow syntax, exception handling, function scope, advanced testing and software architecture will be developed in their designated later modules rather than re-taught here.
