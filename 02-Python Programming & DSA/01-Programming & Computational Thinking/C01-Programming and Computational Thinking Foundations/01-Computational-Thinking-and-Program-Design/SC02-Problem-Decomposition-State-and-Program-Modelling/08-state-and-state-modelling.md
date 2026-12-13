# 08 — State and State Modelling

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC02-Problem-Decomposition-State-and-Program-Modelling/`  
**Level:** Beginner → foundational engineering reasoning  
**Suggested study time:** 150–210 minutes, excluding remediation

## 1. Purpose and learning outcomes

Imagine a shop has five notebooks. A customer buys two. The shop now has three. A second customer requests four notebooks. The program must reject the second sale and leave the inventory at three. The outcome of a request depends not only on the request itself but on what has already happened.

This is the central idea of **state**. State is the information a model must retain to determine its subsequent behavior, given the relevant future inputs and rules. State modelling is the engineering process of deciding what information matters, how to represent it, what changes are permitted, and what must remain true after each change.

An inventory system that subtracts quantities without checking current stock can produce negative inventory. A task workflow that permits completion before work starts can claim success without doing the work. Both errors are failures to model or enforce state transitions, even if the program executes without an exception.

In this lesson you will learn to:

- Explain program state, domain state, input events, output outcomes and the relationship among them.
- Identify initial states, possible states, reachable states and final states for a specified computation.
- Select a small, meaningful representation of state and distinguish stored facts from derived information.
- Define state transitions, conditions (guards), permitted actions and rejection behavior.
- Explain valid and invalid states and why a valid state does not make every requested transition legal.
- Create a state table and a state diagram for a small business process.
- Predict and track state across several events without running code.
- Implement a small, deterministic inventory transition in Python and test both its returned state and outcome.
- Identify defects involving stale state, lost updates within a sequential program, incorrect bounds and accidental resets.
- Apply the model to local data processing and simulated AI agent task lifecycles without introducing distributed-system or object-oriented implementation complexity.

The objective is not to memorize a state-machine library. It is to become capable of reasoning about changing information before writing or trusting a program.

## 2. Prerequisites and learning method

Review these lessons where needed:

- [Values, expressions, statements, and variables](../SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md)
- [Input, process, output](../SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md)
- [Sequence, selection, iteration, and abstraction](../SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md)
- [Problem decomposition](05-problem-decomposition.md)
- [Pseudocode, flowcharts, and dry runs](07-pseudocode-flowcharts-and-dry-runs.md)

Basic addition, subtraction and integer comparisons are sufficient. The Computer Fundamentals material on finite-state machines, memory and process execution supplies useful intuition, but you do not need to model registers or memory addresses here. Python functions, loops and tuple unpacking are used only as guided previews; their full semantics belong to later modules.

### 2.1 Readiness diagnostic

Before reading the solutions, answer these on paper.

| Question | Expected understanding |
|---|---|
| If stock starts at 5 and two units are sold, what is the new stock? | 3. |
| If stock is 3 and four units are requested, is subtraction mechanically possible? | Yes, but the result -1 violates the business rule. |
| Does writing `x = x + 1` mean a mathematical equation? | No. Python evaluates the right side using the current value and rebinds the name. |
| What is a dry run? | A manual trace of operations, decisions and changing values. |
| Why check a request before changing stock? | To prevent prohibited changes and preserve the state if the request is rejected. |

Remediate any gap before the guided lab. Do not use an AI assistant to answer the diagnostic for you.

### 2.2 Study sequence

1. Read the problem and make the rules explicit.
2. Identify the state and its domain (the set of permitted values).
3. Write transition rules and a rejection policy.
4. Draw the state model and write pseudocode.
5. Predict a normal, boundary and negative case before execution.
6. Implement or simulate the rules, then compare observed results with your predictions.
7. Change an assumption independently and repeat the process.

Keep your original predictions when they differ from observed behavior. Annotate the discrepancy, determine whether the design or implementation is wrong, and only then revise the relevant artifact. An observed result is not automatically the expected result.

## 3. What state means

### 3.1 A snapshot of relevant information

A state describes the relevant situation at a particular point in execution. For our one-product shop, `stock = 5` is enough to decide whether a sale of two units can proceed under a simple stock-only policy. If stock instead equals 1, the same request must be rejected.

State is not necessarily a single number. For a thermostat it might include the current temperature and whether heating is enabled. For a data processing job it might include the number of records read and the number rejected. For a simulated agent workflow it might include the task phase and whether a human approval has been received.

A useful state representation is relative to the model's purpose. If the business adds reserved stock, the total quantity alone is no longer sufficient to determine whether a new sale is allowed. Two shops can both have five units on hand, yet one can sell all five while the other has four units reserved. The model must now distinguish on-hand and reserved quantities.

A state model abstracts away irrelevant details. The color of the shop's wall is not needed for the stock decision. The product identifier becomes necessary only if the model must handle multiple products. A timestamp may become necessary if reservations expire. Each new requirement should motivate its own state information, rather than adding arbitrary fields in advance.

### 3.2 Domain state versus complete program state

| Term | Meaning in this lesson | Inventory example |
|---|---|---|
| Domain state | Business information retained between events | Available stock = 5 |
| Execution state | Information about the program at a point during execution | Current instruction, local values and intermediate comparison result |
| Event/input | Something supplied for processing | SELL, quantity 2 |
| Output/outcome | The result reported to the caller | SOLD |
| Configuration/rule | Fixed policy used for decisions | Capacity = 10 |
| History | Record of past events and outcomes | A sale of two was accepted |

The complete runtime state of a Python process is much larger than our domain state. We deliberately track only the information required by the exercise. Do not confuse a Python variable name with the actual value or with the full state of the interpreter.

A history can help with auditing, debugging or reconstruction; it is not always needed for the next decision. If a future rule limits the number of purchases per day, relevant history or a correctly maintained summary must become part of the model. In the current exercise the sequence of earlier accepted sales matters only through the stock remaining now.

### 3.3 State and name binding

Predict the output before running the following self-contained Python example.

```python
stock = 5
previous_stock = stock
stock = stock - 2
print(previous_stock)
print(stock)
```

Expected output:

```text
5
3
```

The first statement binds the name `stock` to the integer 5. The second binds another name to that integer. Python evaluates the subtraction using the current value, then rebinds `stock` to the resulting integer 3. The earlier name still denotes 5. The integer object 5 was not modified into 3. This is consistent with the earlier lesson on assignment. The example does not imply that assignments make independent copies of mutable objects; that topic is deferred to the collections and object-semantics lessons.

### 3.4 Initial, intermediate and final state

An initial state is the starting situation chosen or loaded before processing any event. An intermediate state is a situation encountered during execution. A final state is the state after a particular run ends, or a designated terminal state of a lifecycle model, depending on the problem.

For the inventory sequence, the initial stock is 5 and the stock after one accepted sale is 3. After the second request is rejected, the final stock of that sequence is also 3. Stock 3 is not a terminal business state: another valid sale or restock could follow. An empty stock of 0 also is not terminal if restocking is possible. In contrast, a task marked COMPLETED may be terminal under a lifecycle policy that forbids reopening.

A program may terminate even though the business state is not terminal. Our example stores state in memory only; a fresh run initializes it again. That is not persistence. A production system would need a separately specified durable state mechanism.

### 3.5 Stateless and stateful behavior

A calculation of the area of a rectangle can depend entirely on its supplied dimensions. With no retained data between calls, the calculation is stateless with respect to its call history. An inventory workflow is stateful because the remaining quantity influences future sales. The transition function used later is itself stateless between calls: the caller explicitly passes in the current state and retains the returned next state. A stateful system does not require every function inside it to hide state or modify global variables.

Explicit state is valuable because it makes dependencies visible. It also makes it possible to test the same transition repeatedly without resetting a hidden variable.

## 4. State representation, validity and consistency

### 4.1 Choose an appropriate representation

| Business situation | Suitable introductory representation | Reason |
|---|---|---|
| One product's available stock | Integer | A count with whole-unit semantics |
| Whether a process is enabled | Boolean | Exactly two possible values |
| Task phase | Named status string | A small set of meaningful phases |
| On-hand and reserved stock | Two named integer fields | Both quantities affect future decisions |
| Number of records processed and rejected | Two named counters | Supports processing decisions and summaries |

Avoid representing different concepts with one ambiguous field such as `status = 1`, unless the mapping is documented and justified. Avoid keeping two separately editable values that describe the same fact. For example, `is_empty` can be derived from `stock == 0`; storing both independently introduces a consistency risk if one is updated but the other is not.

A state model is not required to use strings or numbers exclusively. Later, dictionaries, data classes, enumerations and other types can express richer models. For now, choose the simplest representation that makes the business rule explicit.

### 4.2 Define the state domain

For a bounded inventory with capacity 10, the permitted states are exactly:

```text
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
```

These are whole units, not rupees or paise. The capacity is a synthetic educational choice, not a universal warehouse constraint. A negative quantity, a quantity above capacity, a fractional number, text or a missing value is outside this model's state domain. A Boolean is also excluded even though Python treats `bool` as a subtype of `int`.

A **valid state** satisfies all state restrictions. An **invalid state** violates at least one. A **reachable state** can actually be obtained from the specified initial state by applying allowed transitions. Validity and reachability are distinct: if a sales-only system starts with stock 5, stock 8 is within the domain but is unreachable without adding units. In our later model with restocking, all eleven states are reachable from 5 using legal operations.

### 4.3 Invariants: facts that must remain true

A state invariant is a property intended to hold at every defined stable state boundary. Here the inventory invariant is:

```text
stock is an exact integer AND 0 <= stock <= 10
```

The invariant must hold initially and after each completed event. The particular numeric value can change; the property remains true. An invariant is not a promise that stock stays constant. It is a promise that the stock always stays within the permitted domain.

Consider an expanded reservation model with `on_hand` and `reserved`. Each count can be individually nonnegative while the combined state is still inconsistent. For example, `on_hand = 3`, `reserved = 5` violates `reserved <= on_hand`. This is why checking individual data types is insufficient for many business models.

The appropriate stable boundary depends on the model. In a simple one-step computation, it is before and after the transition. In a multi-step real-world operation, engineering must also decide which intermediate states may be observed. Formal correctness, loop invariants and concurrent or transactional update mechanisms are later topics.

### 4.4 Invalid state is not the same as a rejected event

If the inventory is 3 and a customer asks for 4, the current state is valid. The event has a valid shape (a positive integer sale quantity), but the sale is not permitted from the current state. Rejecting it preserves the existing stock. By contrast, if the current state is -1, the system is already inconsistent. There is no trustworthy legal starting quantity to use. The model must report that invalid state rather than pretend the sale failed normally or silently reset the stock to zero.

Similarly, a malformed event such as SELL with the text `"2"` is not a valid quantity under the selected exact-integer contract. Automatic conversion would be a separate input-processing responsibility, not an implicit state-transition rule.

## 5. Events, conditions and transitions

### 5.1 The transition model

An event represents a request or occurrence that the model handles. A guard is a condition that determines whether the requested action is permitted. A transition describes what next state is produced from the current state and event. An outcome tells the caller what happened.

A compact notation is:

```text
(current state, event) -> (next state, outcome)
```

For a deterministic model with fixed rules, the same valid current state and same event produce the same next state and outcome. If decisions also depend on time, random sampling, a policy version or external services, those dependencies must be represented or controlled before making that claim.

For example:

```text
(5, SELL 2) -> (3, SOLD)
(3, SELL 4) -> (3, REJECT_STOCK)
```

The second event leaves the state unchanged. This is often described as a self-transition in a model that represents every handled event. It is not an accepted sale. A state diagram alone may fail to distinguish acceptance and rejection when both leave a state unchanged, so record the outcome explicitly.

### 5.2 A transition diagram for a small lifecycle

A state diagram places state labels in nodes and events/conditions on arrows. A flowchart from the previous lesson instead emphasizes the steps and decisions of an algorithm. Both may be useful together; they answer different questions.

```text
INITIAL
   |
   v
 PENDING -- start --> RUNNING -- finish --> COMPLETED
                        |
                        +---- fail -----> FAILED
```

This toy task lifecycle has two terminal states, COMPLETED and FAILED. A request to finish from PENDING is rejected and leaves it PENDING. An event after either terminal state is rejected and leaves that terminal state unchanged. The diagram shows only allowed changes; the rejection rule is stated separately so omitted arrows are not ambiguous. In this exercise there are no retries or reopen operations.

In a larger model, avoid listing every possible numeric stock state and every edge. Use a compact state domain and a transition table with guarded formulas instead. We will use both approaches for the inventory problem.

### 5.3 Design rules before code

For each event decide:

- What is its input shape and unit?
- Which source states allow it?
- What guard must be satisfied?
- What fields change, and by how much?
- What outcome is returned?
- What happens if the event is invalid or its guard fails?
- What invariant must be preserved?

Specify a rule for unknown events. A missing case is not permission to perform a default action. A safe default here is rejection with no stock change.

## 6. Worked case study — bounded inventory

### 6.1 Problem statement and requirements

We are modelling one synthetic product, one local sequential worker, and a fixed capacity of ten units. We are not implementing a real shop, payment system, database or multi-user service. Starting stock is five units. The required demonstration is sell two units, then attempt to sell four.

To make the state model more useful for practice, add RESTOCK and CHECK events. These are instructional extensions. The state contains only the available quantity; the event kind and quantity are supplied for each request. Event kind must be an exact built-in string and match one of three uppercase names. Quantity must be an exact built-in integer. SELL and RESTOCK require a positive quantity; CHECK requires exactly zero. For SELL, there must be sufficient stock; for RESTOCK, the resulting stock must fit within the capacity.

The outcome codes are part of the interface. Use `SOLD`, `RESTOCKED` and `CHECKED` for successful events; `REJECT_EVENT` for an unknown or wrong-type event kind; `REJECT_QUANTITY` for a malformed or disallowed quantity; `REJECT_STOCK` when requested sale quantity exceeds current stock; and `REJECT_CAPACITY` when a restock would exceed capacity. Invalid current state raises `ValueError` rather than returning a next state. The caller must stop and investigate that model violation. Error priority is invalid current state, invalid event kind, invalid quantity, then business guard.

### 6.2 Allowed state transitions

Let `s` denote current stock and `q` the event quantity, both in whole units. These are symbolic names used to describe the rules, not new Python syntax.

| Event | Guard after type checks | Next state | Outcome |
|---|---|---|---|
| SELL | 1 <= q <= s | s - q | SOLD |
| SELL | q > s | s | REJECT_STOCK |
| RESTOCK | 1 <= q <= 10 - s | s + q | RESTOCKED |
| RESTOCK | q > 10 - s | s | REJECT_CAPACITY |
| CHECK | q = 0 | s | CHECKED |
| SELL/RESTOCK | q <= 0 | s | REJECT_QUANTITY |
| CHECK | q != 0 | s | REJECT_QUANTITY |
| Known event | quantity not exact integer | s | REJECT_QUANTITY |
| Unknown/wrong-type event | any quantity | s | REJECT_EVENT |
| Any | starting stock invalid | no valid next state | ValueError |

The rows are interpreted with the validation precedence defined above; for example, a negative quantity cannot enter a successful SELL row. For valid state and event input, there must be an unambiguous result. This table establishes the expected behavior independently of the Python implementation.

Here is the required trace, represented as a small portion of the transition graph:

```text
               SELL 2 / SOLD
 initial 5 --------------------> 3
                                 | ^
                                 | |
                                 +-+
                    SELL 4 / REJECT_STOCK
```

No arrow leads to -1, since negative inventory is prohibited. An attempted sale of four is still handled and reported; it simply does not change the quantity.

### 6.3 Pseudocode (before implementation)

```text
FUNCTION APPLY_EVENT(stock, event, quantity)
    IF stock is not an exact integer
        REPORT invalid current state and stop with error
    IF stock < 0 OR stock > 10
        REPORT invalid current state and stop with error
    IF event is not an exact string
        RETURN (stock, REJECT_EVENT)
    IF event is not SELL, RESTOCK or CHECK
        RETURN (stock, REJECT_EVENT)
    IF quantity is not an exact integer
        RETURN (stock, REJECT_QUANTITY)
    IF event = CHECK
        IF quantity = 0
            RETURN (stock, CHECKED)
        RETURN (stock, REJECT_QUANTITY)
    IF quantity <= 0
        RETURN (stock, REJECT_QUANTITY)
    IF event = SELL
        IF quantity > stock
            RETURN (stock, REJECT_STOCK)
        RETURN (stock - quantity, SOLD)
    IF quantity > 10 - stock
        RETURN (stock, REJECT_CAPACITY)
    RETURN (stock + quantity, RESTOCKED)
END FUNCTION
```

The last two lines are the RESTOCK path because the earlier checks exclude other event kinds and the SELL and CHECK branches return. An error is different from a returned rejection. In the valid-current-state domain, every event either returns an allowed next stock or preserves the current stock.

### 6.4 Manual trace and execution order

Trace the following sequence before viewing the table. Use the output stock from each row as the input stock for the next. Never recompute from the initial 5 unless explicitly starting a new scenario.

| Step | Current stock | Event | Quantity | Decisive condition | Expected next stock | Expected outcome |
|---:|---:|---|---:|---|---:|---|
| 1 | 5 | SELL | 2 | 2 <= 5 | 3 | SOLD |
| 2 | 3 | SELL | 4 | 4 > 3 | 3 | REJECT_STOCK |
| 3 | 3 | SELL | 3 | 3 <= 3 | 0 | SOLD |
| 4 | 0 | SELL | 1 | 1 > 0 | 0 | REJECT_STOCK |
| 5 | 0 | RESTOCK | 10 | 10 <= 10 - 0 | 10 | RESTOCKED |
| 6 | 10 | RESTOCK | 1 | 1 > 10 - 10 | 10 | REJECT_CAPACITY |
| 7 | 10 | CHECK | 0 | 0 = 0 | 10 | CHECKED |
| 8 | 10 | SELL | -1 | -1 <= 0 | 10 | REJECT_QUANTITY |
| 9 | 10 | DELETE | 1 | unknown event | 10 | REJECT_EVENT |

The final stock is 10. The fact that steps 2, 4, 6, 8 and 9 preserve stock is just as important as the successful changes. A failure-path test that checks only the status code could miss an illegal state update.

### 6.5 Reasoning about preservation

For a valid starting stock, an accepted sale subtracts a positive quantity no larger than stock. Therefore the result is at least zero and cannot exceed the original stock, which is at most ten. An accepted restock adds a positive quantity no greater than remaining capacity. Therefore the result is nonnegative and at most ten. A CHECK or rejected request returns the unchanged stock, which was already valid.

This is a simple argument about preservation of a state property, not a formal proof about the entire production system. It assumes the stated single-worker model, the correct event validation and the prescribed arithmetic. It motivates the later lesson on correctness reasoning.

## 7. Guided Python implementation

Create a disposable `inventory_state_lab.py` in your own local study workspace, not inside an existing project repository. The following block is complete and uses no external packages. Read the pseudocode first. The function receives state explicitly and returns a pair: a proposed next stock and an outcome. The caller stores that returned stock to carry state across events.

```python
CAPACITY = 10


def apply_event(stock, event, quantity):
    if type(stock) is not int or stock < 0 or stock > CAPACITY:
        raise ValueError("Invalid current stock")
    if type(event) is not str or event not in ("SELL", "RESTOCK", "CHECK"):
        return stock, "REJECT_EVENT"
    if type(quantity) is not int:
        return stock, "REJECT_QUANTITY"
    if event == "CHECK":
        if quantity == 0:
            return stock, "CHECKED"
        return stock, "REJECT_QUANTITY"
    if quantity <= 0:
        return stock, "REJECT_QUANTITY"
    if event == "SELL":
        if quantity > stock:
            return stock, "REJECT_STOCK"
        return stock - quantity, "SOLD"
    if quantity > CAPACITY - stock:
        return stock, "REJECT_CAPACITY"
    return stock + quantity, "RESTOCKED"


stock = 5
print("Initial stock:", stock)
stock, outcome = apply_event(stock, "SELL", 2)
print(outcome, stock)
stock, outcome = apply_event(stock, "SELL", 4)
print(outcome, stock)
```

Expected output:

```text
Initial stock: 5
SOLD 3
REJECT_STOCK 3
```

### 7.1 Read the implementation line by line

- `CAPACITY = 10` declares a named policy value. Uppercase naming communicates the intention that it remains fixed; Python does not make the binding immutable. Treat the value as fixed throughout this exercise.
- `def apply_event(stock, event, quantity):` defines a reusable transition procedure. The caller supplies all three values for each event.
- `type(stock) is not int` checks exact type. The `or` conditions are evaluated in order, and a true earlier condition skips the later comparisons. This prevents comparing malformed stock such as `None` with zero. This is a preview of short-circuit evaluation, not its full treatment.
- The next checks reject invalid event kinds and invalid quantity types. Exact types intentionally reject booleans, even though `True` can otherwise behave numerically like one.
- CHECK returns the existing stock without treating zero as a permitted sale or restock.
- A positive SELL quantity larger than stock returns a rejection before performing subtraction. The same logic applies to remaining capacity on the RESTOCK path.
- A `return` ends the function and supplies the two results. A pair such as `(3, "SOLD")` is a tuple. The caller's `stock, outcome = ...` binds two names to the returned values. Tuple unpacking and function scope are explained in later modules.
- `raise ValueError(...)` signals that a caller supplied an invalid current state. It is intentionally not converted into a successful state. Exception handling is introduced only as necessary for verification in this lesson.

The function never writes to a file, makes a network request, prints a bill or changes a hidden stock variable. It calculates a next state. The caller is responsible for retaining it and presenting the result. It depends on the fixed policy value `CAPACITY`; changing that value changes the behavior. For larger systems we will prefer an explicit, versioned configuration boundary.

### 7.2 Test the complete trace

Append this block to the previous file only after writing the expected trace on paper. It depends on `apply_event` from the first block. The test cases include both expected next stock and expected outcome, so a rejected event that accidentally changes state is detected.

```python
steps = [
    ("SELL", 2, 3, "SOLD"),
    ("SELL", 4, 3, "REJECT_STOCK"),
    ("SELL", 3, 0, "SOLD"),
    ("SELL", 1, 0, "REJECT_STOCK"),
    ("RESTOCK", 10, 10, "RESTOCKED"),
    ("RESTOCK", 1, 10, "REJECT_CAPACITY"),
    ("CHECK", 0, 10, "CHECKED"),
    ("SELL", -1, 10, "REJECT_QUANTITY"),
    ("DELETE", 1, 10, "REJECT_EVENT"),
]
stock = 5
for event, quantity, expected_stock, expected_outcome in steps:
    actual = apply_event(stock, event, quantity)
    assert actual == (expected_stock, expected_outcome), (event, quantity, actual)
    stock, outcome = actual
    assert type(stock) is int and 0 <= stock <= CAPACITY
print("Trace checks passed:", len(steps))
print("Final stock:", stock)
```

Expected additional output:

```text
Trace checks passed: 9
Final stock: 10
```

An assertion here is a test expectation. It is not the input-validation mechanism; Python can omit assert statements when run with optimization. Run the lab using normal Python execution, not `python -O` or `python -OO`. In the implementation, ordinary conditional checks enforce the contract independently of assertions.

## 8. Guided practical lab and verification

### 8.1 Setup and admission

Use an existing authorized local Python 3.12-or-later environment suitable for the examples. Record the actual interpreter version; these examples use only basic language features. In a terminal, run `python --version` and `python inventory_state_lab.py` from the disposable workspace (use `python3` or the Windows `py -3` launcher if that is your verified local command). Do not install packages, access production systems, connect to real inventory data, use credentials or make network requests. No administrator privileges are required. If the interpreter is not available, perform the paper simulation and mark execution pending rather than claiming to have run it.

The guided run has only a small fixed number of events. It does not require special hardware. Keep the source and predictions in your own learning notes, record the actual output and exit status, and remove only the temporary files you created if no longer needed. Do not delete existing project files.

### 8.2 Test individual transitions

Before running the next block, explain the reason for each expected outcome. Append the following to the same file, after the function definition. These are independent cases: each starts from its explicitly supplied state instead of carrying stock across rows.

```python
cases = [
    (5, "SELL", 2, (3, "SOLD")),
    (3, "SELL", 4, (3, "REJECT_STOCK")),
    (3, "SELL", 3, (0, "SOLD")),
    (0, "SELL", 1, (0, "REJECT_STOCK")),
    (10, "SELL", 10, (0, "SOLD")),
    (3, "RESTOCK", 7, (10, "RESTOCKED")),
    (3, "RESTOCK", 8, (3, "REJECT_CAPACITY")),
    (10, "RESTOCK", 1, (10, "REJECT_CAPACITY")),
    (0, "RESTOCK", 1, (1, "RESTOCKED")),
    (5, "CHECK", 0, (5, "CHECKED")),
    (5, "CHECK", 1, (5, "REJECT_QUANTITY")),
    (5, "SELL", 0, (5, "REJECT_QUANTITY")),
    (5, "SELL", -2, (5, "REJECT_QUANTITY")),
    (5, "RESTOCK", 0, (5, "REJECT_QUANTITY")),
    (5, "SELL", True, (5, "REJECT_QUANTITY")),
    (5, "SELL", 2.0, (5, "REJECT_QUANTITY")),
    (5, "SELL", "2", (5, "REJECT_QUANTITY")),
    (5, "RESTOCK", None, (5, "REJECT_QUANTITY")),
    (5, "UNKNOWN", 1, (5, "REJECT_EVENT")),
    (5, None, 1, (5, "REJECT_EVENT")),
    (5, "sell", 2, (5, "REJECT_EVENT")),
    (5, "UNKNOWN", None, (5, "REJECT_EVENT")),
]
for starting_stock, event, quantity, expected in cases:
    actual = apply_event(starting_stock, event, quantity)
    assert actual == expected, (starting_stock, event, quantity, actual)
    next_stock, outcome = actual
    assert type(next_stock) is int and 0 <= next_stock <= CAPACITY
    if outcome.startswith("REJECT_"):
        assert next_stock == starting_stock
print("Independent transition checks passed:", len(cases))

invalid_states = [-1, 11, True, 5.0, "5", None]
for invalid_stock in invalid_states:
    try:
        apply_event(invalid_stock, "SELL", 1)
    except ValueError as error:
        assert str(error) == "Invalid current stock"
    else:
        raise AssertionError("An invalid starting state was accepted")
print("Invalid starting-state checks passed:", len(invalid_states))
```

Expected additional output:

```text
Independent transition checks passed: 22
Invalid starting-state checks passed: 6
```

The exception block means: try the operation, confirm the specified error if it occurs, and fail the test if it does not. Other unexpected exceptions are not caught and cause the run to fail. The `.startswith()` and `len()` operations are guided previews of string and collection utilities.

These tests are not exhaustive over all Python inputs. They cover the stated examples, endpoints, several invalid types, invalid values and precedence. The implementation uses explicit type and range checks rather than relying on the tests to enforce the rule.

### 8.3 Bounded model exploration

For this small capacity, you can systematically check every permitted starting stock against a representative bounded set of event quantities. On paper, choose one of the following situations for each event: invalid quantity, insufficient stock, exact stock/capacity, successful interior change. There are 11 permitted states. For quantity choices from -1 through 11 inclusive and the three known event names there are 11 × 13 × 3 = 429 combinations. This is a bounded sample of an otherwise unbounded integer input domain; it is not a proof that every possible quantity or event object has been tested. You can extend the test cases using this grid after completing the required independent work.

Check these properties: every returned stock is valid; an accepted sale reduces stock by the requested quantity; an accepted restock increases it by that quantity; a rejection or CHECK preserves stock. Also verify exact status codes and error priority against the table. A property check alone cannot prove the right action was selected: rejecting every event would preserve the invariant while violating the business requirements.

### 8.4 Evidence record

| Field | Learner's record |
|---|---|
| Interpreter version, OS and command | |
| Local source location/version | |
| Paper predictions written before execution | |
| Observed output and exit status | |
| First mismatch (if any) | |
| Cause and correction | |
| Regression checks after correction | |
| New independent input and observed result | |
| AI assistance used, if any | |

Do not mark a scenario passed until you actually compare its expected and observed results. Do not copy the expected-output block into the evidence record as though it were a terminal capture.

## 9. Common defects and state-based debugging

### 9.1 Updating before validating

A flawed procedure may calculate `stock - quantity` and then return that decreased quantity even if it detects insufficient stock. With stock 3 and request 4, the reported failure accompanies a stock of -1. The error was not the subtraction operation itself, but returning or committing an invalid candidate state. A useful design computes or checks a candidate without committing it, and retains the old state if the guard fails.

### 9.2 Losing a returned state

The following block is a deliberate faulty demonstration followed by a correction. It depends on `apply_event` from Section 7. Predict the two outputs before execution.

```python
stock = 5
apply_event(stock, "SELL", 2)  # Defect: return value discarded
stock, outcome = apply_event(stock, "SELL", 4)
print("Faulty sequence:", outcome, stock)

stock = 5
stock, outcome = apply_event(stock, "SELL", 2)
stock, outcome = apply_event(stock, "SELL", 4)
print("Corrected sequence:", outcome, stock)
```

Expected output:

```text
Faulty sequence: SOLD 1
Corrected sequence: REJECT_STOCK 3
```

The first call calculated 3 but the caller did not retain it. The next call therefore started from the stale stock of 5. Notice that the faulty final stock of 1 is within the valid domain. Invariant checks alone cannot detect this defect. The trace must also verify that each event receives the correct previous state.

A systematic investigation starts by comparing the first incorrect row, not just the final output. Write down the state passed into the function and the state returned. Determine whether the rule, the input, the function or the caller's state retention is responsible.

### 9.3 Other failure patterns

| Defect | Example consequence | Verification or correction |
|---|---|---|
| Wrong comparison at equality | Selling all remaining stock is rejected | Test exact remaining stock and one more unit |
| Resetting inside the loop | Every sale sees the initial stock | Initialize once per independent run |
| Checking only outcome | Rejection changes stock undetected | Compare status and next stock |
| Confusing state with event | Status field contains `SELL` rather than current stock or task phase | Separate state schema, event and outcome |
| Duplicated derived data | `is_empty` contradicts stock | Derive the value from authoritative quantity |
| Incomplete transition table | Unknown event silently behaves like restock | Reject unrecognized events explicitly |
| Invalid starting-state repair | Negative stock silently becomes zero | Stop and investigate; no silent reset |
| Treating bool as an ordinary unit count | `True` is accepted as one notebook | Enforce the exact-type policy |

When debugging, keep the failing input sequence unchanged until you reproduce the defect. Add a regression case that would have failed under the faulty design. Never weaken expected results simply to make a test pass.

## 10. Engineering applications and trade-offs

### 10.1 Business workflows: from stock to order lifecycle

The inventory exercise models a quantity. A lifecycle model uses named phases instead. Consider a synthetic order workflow with the states CREATED, CONFIRMED, CANCELLED and FULFILLED. Its policy permits confirmation or cancellation from CREATED, and fulfilment or cancellation from CONFIRMED. CANCELLED and FULFILLED are terminal. A request to fulfil a CREATED order is rejected. The system must not report a successful shipment before confirmation.

The model represents the business decision, not the transport mechanism. A CLI, API or graphical interface can request the same event. A service can use the transition procedure without requiring the business rules to know how the request arrived. This is the same separation of responsibilities established in problem decomposition.

A state label should have a defined meaning. CONFIRMED could mean that a customer acknowledged the order, that payment was authorized, or that stock was reserved. These are different promises. In a real business, agree on the meanings and the responsible actors before implementation.

### 10.2 Data engineering: maintaining consistent counters

Imagine a sequential data-quality job classifies each synthetic record as accepted or rejected. A useful state is `(processed, accepted, rejected)`. Initially all counters are zero. On processing a valid record, increase `processed` and `accepted` by one. On processing an invalid record, increase `processed` and `rejected` by one. At every completed record boundary, `processed = accepted + rejected` and all three counts are nonnegative.

Dry-run this example:

| Event | Processed | Accepted | Rejected |
|---|---:|---:|---:|
| Initialize | 0 | 0 | 0 |
| Valid record | 1 | 1 | 0 |
| Invalid record | 2 | 1 | 1 |
| Valid record | 3 | 2 | 1 |

This state is a summary of prior classifications. It does not preserve individual records, so it cannot identify which record was rejected. If auditing is required, record identifiers or a separate evidence log according to the data contract. Never claim a summary counter contains information that the model discarded.

### 10.3 AI engineering: bounded simulated agent tasks

A task lifecycle is often a better first abstraction than a free-form instruction for an AI agent. Consider a local simulation with these five states:

| Current state | Event | Next state | Outcome |
|---|---|---|---|
| QUEUED | START | RUNNING | STARTED |
| RUNNING | REQUEST_REVIEW | WAITING_REVIEW | REVIEW_REQUESTED |
| WAITING_REVIEW | APPROVE | COMPLETED | COMPLETED |
| WAITING_REVIEW | DENY | FAILED | DENIED |
| RUNNING | FAIL | FAILED | FAILED |
| Any of the five states | Any other event | unchanged | REJECTED |

Assume these are the only permitted transitions, both terminal states are closed, and an APPROVE event is a trusted synthetic input representing a human decision in this paper exercise. No real agent, model provider, tool invocation or external action is used.

```text
QUEUED -- START --> RUNNING -- REQUEST_REVIEW --> WAITING_REVIEW
                       |                           |      |
                      FAIL                       DENY   APPROVE
                       |                           |      |
                       v                           v      v
                     FAILED <----------------------+   COMPLETED
```

Try to approve a QUEUED task. The resulting state remains QUEUED; approval is not accepted. Now follow START, REQUEST_REVIEW, APPROVE. The final state is COMPLETED. An additional START is rejected and does not reopen the completed task.

A lifecycle label is not itself proof of authorization or successful execution. In a real agent system, approval identity, permitted action scope, evidence of work, external tool results and recovery behavior need independently enforced contracts. The simulation intentionally does not solve these later engineering problems. It introduces a useful conceptual boundary: a model's suggested action is an input to a deterministic transition decision, not automatic authority to update business state.

### 10.4 Representation and performance trade-offs

| Design choice | Benefit | Limitation |
|---|---|---|
| Single integer for inventory | Simple, easy to trace and test | Cannot represent reservations or multiple products |
| Explicit multi-field state | More expressive and traceable | Additional relationships must stay consistent |
| Return next state explicitly | Predictable tests, visible state ownership | Caller must retain the returned value |
| Hidden mutable global state | Short demonstrations may require fewer arguments | Dependencies and reset behavior become harder to reason about |
| Transition table | Easy to inspect permitted behavior | Large state spaces may require compact guarded rules |
| Complete event history | Useful evidence and reconstruction | Additional storage, privacy and retention concerns |
| Derived state | Avoids contradictory redundant fields | Recalculation may require more work for complex derivations |

With the bounded quantities in this lesson, each event uses a fixed number of comparisons and arithmetic operations; the inventory state occupies a fixed number of fields. A sequence of `n` events requires a number of transition calls proportional to `n`. Retaining every event or trace row takes additional space proportional to the number retained, whereas retaining only the current stock and outcome does not grow with the event count. These are conceptual operation-count observations, not measured performance claims. For unbounded Python integers, arithmetic and comparison cost can depend on operand size. Detailed complexity analysis belongs to later modules.

Our model assumes sequential processing with one authoritative in-memory state. It does not establish durability, transactional atomicity, concurrent access safety, exactly-once processing, deduplication or distributed consistency. For example, two workers could both read stock 3 and independently approve a sale of 2. A locally valid transition does not by itself prevent the combined overselling problem. Do not deploy this demonstration as a production inventory service. Later disciplines will address storage, transactions, concurrency and distributed state.

## 11. Independent programming and design exercises

Complete these without copying the worked implementation. Start with paper; use Python only after establishing expected outcomes. Do not request generated answers during your first attempt. If you use AI for feedback afterward, record what you asked, which advice you accepted, and how you verified it yourself. A successful test run supplied by an assistant does not establish your own mastery.

### Exercise A — Change one assumption: reserved stock

Extend the original inventory model. Capacity remains ten, but state now contains `on_hand` and `reserved`. Initially `(5, 2)`. Allowed states satisfy `0 <= reserved <= on_hand <= 10`, with exact integer quantities. Available stock is `on_hand - reserved` and is derived, not separately stored. A SELL event requires a positive integer quantity no larger than available stock, reduces on-hand only, and preserves reserved stock. RESTOCK increases on-hand up to capacity. RESERVE increases reserved stock up to availability. RELEASE decreases reserved stock by at most the currently reserved amount. Unknown or malformed events are rejected without state change. Invalid starting states are errors. Choose clear outcome codes and document validation precedence.

Trace the sequence SELL 2, SELL 2, RELEASE 1, SELL 2, RESTOCK 5, RESERVE 4. At every step record both state fields and available stock. Predict the final state before implementation. Then design and implement your own transition procedure. Do not use a second independently editable availability variable. Include at least two invalid-state combinations, one exact boundary, one excess-capacity event and one malformed input in your test table. The case of a positive sale with insufficient *available* stock must be tested separately from insufficient total stock.

Deliver: state definition, transition table, pseudocode, paper trace, code, normal and rejection tests, observed outputs, one mismatch analysis if applicable and a short technical explanation. A fresh example not present in the guided case is required.

### Exercise B — Data-quality counters

Design a record classification model starting at `(0, 0, 0)` for processed, accepted and rejected counts. Only exact Boolean classification events are accepted: `True` indicates a valid record and `False` an invalid record. Anything else is rejected without incrementing any counter. Trace `True`, `False`, `"True"`, `False`, `True`. State what the counters can and cannot establish about the original data. Test a malformed starting state where the total is inconsistent, and verify that rejected events do not change the counters. Implement the transition in plain Python with no external packages.

### Exercise C — Agent task lifecycle on paper

Use the five-state model in Section 10.3. Write a complete table covering the five named events from each state (25 combinations). Include an explicit default rejection for all other events. Trace START, APPROVE, REQUEST_REVIEW, DENY, APPROVE from QUEUED. Explain why the second event and the last event cannot cause completion. Now propose a different policy that supports one retry from FAILED. Decide what additional state is needed to enforce the limit and distinguish a failed final attempt from a retryable failure. No real agent execution is permitted. Implement only if you can defend the paper design first.

### Exercise D — Diagnose stale state

In a fictional sales-only model, stock starts at 8. The trace reports:

| Event | Reported outcome | Reported stock |
|---|---|---:|
| SELL 3 | SOLD | 5 |
| SELL 6 | SOLD | 2 |
| SELL 2 | SOLD | 0 |

Determine the first incorrect step, the likely faulty assumption, and the expected result of each step. Write a regression sequence that would detect the same defect even when all reported stocks remain nonnegative. Distinguish a broken transition function from a caller that uses a stale starting value. Do not modify the worked lesson code to manufacture passing evidence.

### Exercise E — Prepare the module project

Choose a small business-rule scenario such as an event admission queue, booking capacity, or a simulated job lifecycle. Define the initial state, all relevant state fields and units, permitted states and events, rejection behavior and terminal policy. Construct a state diagram or table and a trace covering at least one accepted change, an exact boundary, a prohibited event and an unknown event. Identify one requirement that your model cannot yet support. Retain the artifacts for the later module project, `01-trace-and-test-a-small-business-rule-algorithm.md`. The full project is not completed by this exercise alone.

## 12. Knowledge assessment and mastery verification

### 12.1 Concept questions

Answer without referring to the worked implementation. Then compare with the checking guidance below.

1. What is state, and why is it relative to the problem being modelled?
2. Why is `stock = stock - 2` a state update rather than an algebraic equation?
3. What distinguishes an input event from an outcome and a next state?
4. Why does a rejected sale from stock 3 preserve a valid state, while starting stock -1 is an invalid state?
5. Is stock 0 necessarily terminal? Explain the difference between the final state of a run and a terminal lifecycle state.
6. In a sales-only system starting with five units, is a valid state of eight reachable? What change to the rules would make it reachable?
7. What is a state invariant? Give an example involving two state fields.
8. Why is a transition function with explicit state compatible with a stateful system?
9. What is the difference between a state diagram and a flowchart?
10. Why is `True` rejected as a quantity in the worked model?
11. Why is testing only rejection codes insufficient?
12. Why could an always-reject implementation satisfy the stock invariant and still be incorrect?
13. What causes the stale-state defect in Section 9.2?
14. Why is a task status called COMPLETED insufficient evidence that real work was authorized and performed?
15. Does a valid sequential state transition establish that two concurrent updates are safe?

### 12.2 Checking guidance

Use these explanations after answering, not as a script to memorize.

| Question | Minimum acceptable reasoning |
|---:|---|
| 1 | Relevant retained information, selected according to rules and future inputs; additional requirements may require more state. |
| 2 | Right-hand subtraction is evaluated before rebinding the name. |
| 3 | Event requests a change; next state records the resulting situation; outcome reports the decision. |
| 4 | First is a disallowed event from a valid state; second violates the state domain itself. |
| 5 | Zero can be restocked; ending one run does not necessarily make a state terminal. |
| 6 | No; restocking or another explicitly authorized addition could make it reachable. |
| 7 | A property true at defined state boundaries; reserved must not exceed on-hand. |
| 8 | The caller retains the returned value across calls; the transition has no hidden stock. |
| 9 | One represents states and transitions; the other represents algorithm steps and decisions. |
| 10 | The model requires exact integers; booleans are a distinct type even though they are an integer subtype in Python. |
| 11 | A rejection may still accidentally modify the stored quantity. |
| 12 | Validity of states is necessary but does not establish the required accepted outcomes. |
| 13 | The caller discarded the first returned stock and reused the initial stock. |
| 14 | A label must be backed by actual verified events and authorization; labels alone prove neither. |
| 15 | No; the sequential assumption does not cover concurrent reads and writes. |

### 12.3 Independent mastery gate

Evaluate the evidence below using this simple rubric: 0 = absent or incorrect; 1 = correct only with guidance; 2 = independently correct with evidence. This is a lesson-level self-check, not a replacement for the approved module or stage completion gate.

| Competence | Evidence required | Score (learner fills) |
|---|---|---|
| Conceptual understanding | Explain state, event, outcome and invariant using your own example | |
| State representation | Define permitted values, initial state and meaningful field relationships | |
| Transition design | Complete rules for success, failure and unknown events | |
| Manual execution trace | Required 5 → 3 → 3 trace and a new independent trace | |
| Boundary reasoning | Predict exact remaining stock, empty inventory and over-capacity outcomes | |
| Implementation | Reproduce the guided program and independently implement the changed assumption | |
| Verification | Compare both state and outcome; show negative tests and observed results | |
| Debugging | Reproduce, diagnose and fix a state retention or update defect | |
| Engineering scope | Explain in-memory, sequential and simulated constraints | |
| Evidence integrity | Retain predictions, environment details and actual outputs, disclose assistance | |

Pass this self-check only when all ten competencies reach 2. Do not compensate for a failed negative test with high scores elsewhere. If any assertion fails, the learner must diagnose the mismatch and rerun the appropriate tests. If practical execution is unavailable, paper competence can be recorded, but implementation and verification remain pending. If evidence is copied or claimed without execution, the evidence-integrity competency fails. For remediation, repeat the relevant exercise with a new starting state and independently authored expected results.

### 12.4 Technical defense

Explain the inventory transition to another learner in five minutes. Draw the required stock trace without looking at the example. Explain why the attempted sale of four does not change three to -1, identify where the next state is retained, and describe a modification for reserved stock. Defend one negative test and explain why it could fail even when the program prints the correct status. Finally, explain why the demonstration must not be deployed as a real multi-user inventory system.

## 13. Summary and downstream learning handoff

State is the retained information relevant to subsequent behavior. A state model defines what values are allowed, where execution begins, how input events and conditions determine the next state, what outcome is returned, and what properties remain true. The worked inventory started at five, accepted a sale of two to reach three, and rejected a sale of four while retaining three. Extending the model with restocking and observation demonstrated that both successful and rejected transitions can preserve the state invariant. The stale-state example demonstrated that preserving an invariant alone does not prove that the correct event sequence occurred.

The same approach supports business workflows, data-quality counters and bounded AI task lifecycles. The key habit is to specify the state and its transition rules first, dry-run events, implement the rules, compare expected and actual state as well as outcomes, and independently change a requirement. Keep state ownership and limitations explicit.

This completes the topic sequence in `SC02-Problem-Decomposition-State-and-Program-Modelling/`. Your next scheduled lesson is [06 — Preconditions, Postconditions, and Edge Cases](../SC03-Requirements-Correctness-and-Debugging/06-preconditions-postconditions-and-edge-cases.md). It formalizes assumptions and promised outcomes before moving to requirements-derived tests, loop correctness and systematic debugging. Detailed function scope, data structures, object-oriented modelling, transactional persistence, distributed state and production agent orchestration are deferred to their designated later lessons and disciplines.
