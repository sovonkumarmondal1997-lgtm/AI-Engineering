# 01 — Algorithms, Programs, and Data

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC01-Computation-Expressions-and-Control-Basics/`  
**Level:** Beginner → foundational engineering reasoning  
**Suggested study time:** 90–150 minutes, excluding remediation

## 1. Purpose and learning outcomes

Programming starts with deciding what a computer should do, not with writing Python syntax. In this lesson you will learn to describe a computational problem, represent its inputs, design a procedure, translate that procedure into a small program, and verify whether its result is correct.

This is the first technical lesson in Module 01. It builds on the Computer Fundamentals discipline and the Stage 1 overview. It prepares you for the following lessons on expressions, statements, variables, input–process–output, control flow, decomposition, requirements, correctness and debugging. It also establishes the reasoning habit needed for later data pipelines, ML preprocessing and AI applications.

After studying and practising, you should be able to independently:

- Explain computation, computational problems, data, information, algorithms, programs and programming languages using your own examples.
- Identify a problem's allowed inputs, required outputs and meaningful constraints.
- Explain the difference between an algorithm and its implementation, and between a program and a running process.
- Design a finite, clear procedure; trace its intermediate results before executing code.
- Compare two algorithms that solve the same problem and reason about their correctness and resource requirements at an introductory level.
- Predict, run or simulate, and independently check a small Python example on ordinary and boundary inputs.
- Identify invalid data, a faulty algorithm and an incorrect implementation without confusing them.

## 2. Prerequisite readiness and study method

You need basic whole-number arithmetic, the ability to read instructions in order, and the Computer Fundamentals concepts of CPU, memory, storage, software and processes. Review the Stage 1 overview learning plan and applicable safety and evidence rules. You do not need prior Python syntax, functions, loops, object-oriented programming or formal mathematics.

Before continuing, answer these without AI assistance:

| Diagnostic | Self-check |
|---|---|
| Add 120, 35 and 45. | 200 |
| What does the CPU do when a program runs? | Executes machine instructions. |
| Does saving a source file mean it is running? | No; it is stored until an execution mechanism runs it. |
| What is the difference between RAM and persistent storage? | RAM holds working data; persistent storage can retain data after power loss under ordinary conditions. |

If you cannot explain an answer, revisit the relevant Computer Fundamentals lesson or arithmetic practice. Do not block paper-based reasoning merely because Python is unavailable. Before live work, use an authorized local workspace and check the interpreter; if admission or setup is unresolved, record the live activity as pending.

Study in this order: **read → design on paper → predict → trace → run or simulate → compare → repair → solve independently → explain**. Do not copy a finished solution before attempting the reasoning yourself.

## 3. Computation and computational problems

### 3.1 What is computation?

Computation is the performance of defined operations on representations of information to obtain a result or change a state. Arithmetic is one kind of computation, but searching for a record, comparing two strings, classifying a transaction under a business rule, and converting a temperature are also computational activities.

For example, an expense ledger needs to combine the monetary amounts of recorded purchases. The addition is a computation. Reading the displayed result is a human activity; deciding that the total is too high is a decision that could become another computational task if we specify a rule.

### 3.2 From a human goal to a computational problem

A human goal can be ambiguous: “Tell me how much I spent.” A computer needs a more precise task. Which purchases? Which currency? Does the total include refunds, tax or missing records?

A computational problem specifies a class of allowed inputs and a required relationship between those inputs and the outputs (or resulting state). A problem instance is one particular input to that problem.

For the rest of the main example, use the following **educational contract**:

| Element | Specification |
|---|---|
| Goal | Total exactly three purchase prices. |
| Input | Three whole-number amounts in paise, each from 0 to 100,000 inclusive. |
| Output | One whole-number amount in paise, equal to the sum of all three. |
| Exclusions | Refunds, missing values, currency conversion, taxes, discounts and input parsing. |
| Invalid inputs | Reject at the input boundary; do not silently treat them as valid prices. |

The limits are chosen for practice, not an industry-wide price restriction. A rupee contains 100 paise. Using integer minor units avoids fractional binary floating-point arithmetic in this particular addition task; real financial systems must also specify currency, scale, rounding, overflow limits and business rules. Our demonstration assumes inputs have already been validated. It is not a complete financial application.

`1250, 2500, 750` is one valid problem instance. `4500` is its required result. The problem is not “print 4500”: it must work for every allowed triple.

## 4. Data, information and computational representation

**Data** are recorded or represented values that a system can store, transmit or process. **Information** is the meaning obtained when data are interpreted in a context. These terms can overlap; the distinction here is useful for engineering, not a universal division between all uses of the words.

| Representation | Meaning with context | Potential mistake |
|---|---|---|
| `1250` | A purchase of 1,250 paise | Treating it as 1,250 rupees |
| `"1250"` | Four text characters | Assuming text is already a number |
| `"0012"` | An order identifier | Removing leading zeroes without authorization |
| `0` | A valid zero-priced purchase under this contract | Treating zero as missing |
| `"PAID"` | A transaction status | Treating it as an amount |

A representation is a chosen form for encoding a value. Computers represent information using bits. A type and an encoding help the software interpret those bits correctly. The same human meaning may be represented in different ways; for example, decimal 12 and binary 1100 denote the same integer when interpreted in their respective number systems. The text `"1100"` is not automatically that integer.

In Python, `1250` denotes an integer value and `"1250"` denotes text. We will study type conversion and the Python object model later. For now, understand that the algorithm needs data of the intended meaning, type and unit. Correct arithmetic on the wrong data can still produce the wrong business result.

### 4.1 Data, metadata and representation choice

Metadata describes data: for example, the unit `paise`, currency `INR`, and the meaning of a field `purchase_price`. Without those details the integer 4500 does not tell you whether the amount is ₹45 or ₹4,500, an order number or a quantity. The data contract should supply this context.

A useful engineering question is: **What information must be preserved to solve the problem?** For addition, the individual prices and their common unit matter. The order of those three prices does not affect the total, but the order of events might matter in other tasks, such as reconstructing an account's transaction history.

## 5. Algorithms

An algorithm is a precisely described computational procedure for obtaining a required result. For the terminating problem-solving algorithms in this module, its steps must finish after a finite number of operations for each allowed input. An algorithm is independent of any particular programming language.

A useful introductory checklist:

| Characteristic | Meaning in our example |
|---|---|
| Specified input domain | Three integers in the permitted range. |
| Specified result | The sum in paise. |
| Definite steps | Add named amounts in an explicit order. |
| Executable operations | Each addition can be performed using integer arithmetic. |
| Termination | The procedure finishes after two additions. |
| Correctness | For every allowed triple, the result equals its required sum. |

Some algorithms need no external input, some produce a state change instead of a displayed number, and randomized algorithms may legitimately make random choices. Therefore do not memorize a rule that every algorithm must read keyboard input, print something or be deterministic. The requirements determine acceptable behavior.

### 5.1 Everyday example: preparing a fixed drink order

A café receives an order for three identical drinks. Each drink costs 40 rupees and no tax or discount applies. Read the quantity, multiply it by the unit price, and report the total. This is a simple arithmetic algorithm once the allowed quantity, unit and price are specified. The instruction “charge a reasonable amount” alone is not a well-defined algorithm because it leaves the rule unspecified.

### 5.2 Deterministic procedures

A deterministic procedure has its next action determined by its current state and input, with no unspecified or random choice. Under the same relevant initial conditions, the same valid input yields the same behavior in a deterministic computation. Both addition algorithms in this lesson are deterministic.

Determinism does not imply correctness: always returning zero is deterministic, but it fails the purchase-total problem for most inputs. Correctness does not require determinism either: a randomized algorithm may satisfy a specified guarantee. We will concentrate on deterministic rules here so every execution can be traced predictably.

A running program can also depend on external state, such as today's exchange rate or a changing database. Same apparent user input alone is not enough to guarantee equal results when those dependencies differ. In our exercise there is no such dependency.

## 6. Programs and programming languages

A program is a set of instructions expressed in a form that a computer's execution environment can run. A source program is written using the syntax and semantics of a programming language. Syntax defines the permitted form of code; semantics describes its meaning. Python is a programming language, not an algorithm. Python implementations provide mechanisms to execute Python programs.

| Concept | Example |
|---|---|
| Problem | Find the total of three prices. |
| Algorithm | Add the first two prices, then add the third. |
| Program | Python statements that perform that computation. |
| Data | Three integer prices and the resulting integer. |
| Process | A running instance of the interpreter executing the program. |
| Hardware | CPU, memory and other resources used by the process. |

One algorithm can be implemented in Python, C or another language. One program may combine many algorithms, input/output operations and supporting logic. Some programs, such as servers, are intended to keep running while serving finite individual requests. This does not contradict the termination requirement of the particular finite calculation used here.

### 6.1 How a Python program runs (conceptual model)

```text
Problem specification
        |
        v
Algorithm (language-independent design)
        |
        v
Python source program + input data
        |
        v
Python execution environment (running process)
        |
        v
Operations on values in memory, using hardware
        |
        v
Result / output or reported failure
```

In the usual CPython implementation, running a source script involves parsing and compiling code into bytecode that the runtime executes. The CPU executes machine instructions of that runtime and associated code. Python language semantics do not require every implementation to use the same internal execution strategy. You do not need to understand bytecode yet. The essential distinction is that an algorithm describes the intended computation, whereas the execution environment realizes a particular implementation on hardware.

## 7. Input, process, output and verification

For the three-price problem:

```text
Input (paise)        Processing              Output (paise)
1250, 2500, 750 ---> add the three prices ---> 4500
```

Input need not be interactive; it can be fixed example data, a file, a sensor, or another component. Output can be returned to another part of a program, displayed, saved or transmitted. In this lesson the result is displayed in the terminal. The printed result is not proof that the program was correct. Verification is the separate action of comparing actual behavior to a known expectation.

## 8. Worked example — design two algorithms before writing code

**Algorithm A: add from left to right**

```text
RECEIVE three valid prices p1, p2, p3
SET subtotal TO p1 + p2
SET total TO subtotal + p3
OUTPUT total
STOP
```

This is pseudocode: human-readable instructions for a computation, not runnable Python. `SET` means record a computed value under a name. `OUTPUT` means make a result available. A **dry run** means simulate each step on paper without using the computer to calculate the result for you.

| Step | Operation | Result (paise) |
|---|---|---:|
| 1 | Receive p1=1250, p2=2500, p3=750 | Inputs ready |
| 2 | 1250 + 2500 | subtotal = 3750 |
| 3 | 3750 + 750 | total = 4500 |
| 4 | Output total | 4500 |

**Algorithm B: add the last two first**

```text
RECEIVE three valid prices p1, p2, p3
SET subtotal TO p2 + p3
SET total TO p1 + subtotal
OUTPUT total
STOP
```

For the same instance, the intermediate value is 3250, and the final value is 4500. Both algorithms perform two additions; the order of grouping differs. For whole-number arithmetic, associativity of addition gives `(p1 + p2) + p3 = p1 + (p2 + p3)`. Thus both produce the specified mathematical sum for every valid triple, not merely for the example. Do not extend this reasoning uncritically to floating-point calculations, where rounding can make grouping matter.

### 8.1 Correctness and resource reasoning

A correct solution must give the specified result for every input in its stated domain and terminate. Our two algorithms meet this requirement as mathematical procedures: each contains two finite integer additions, and the associativity reasoning establishes the required sum. This argument assumes the stated representation and does not establish that a future implementation will read, validate, store or display the data correctly.

Both use two additions and a fixed number of intermediate values for exactly three bounded prices. There is no meaningful growing input count under that fixed contract. If we later generalize to n bounded prices, a sequential accumulation examines n inputs and can use one running total; the number of additions grows linearly with n. Exact bit-level cost and memory can depend on the magnitude of the sum, representation and runtime. This is an operation-count intuition, not a measured time or memory benchmark. Complexity notation and data structures are taught later.

## 9. Python demonstrations — read and trace before execution

These scripts intentionally use only named integer values, addition and `print`. You will learn the full semantics of names, expressions, functions, interpreter use and input validation in their dedicated lessons. Here `=` binds a name to the value produced on its right; `+` adds the integer operands; `print(...)` writes a textual representation to standard output, normally followed by a newline. The quoted text is a string label. No external packages are needed.

**Demonstration A — left grouping**

```python
price1 = 1250
price2 = 2500
price3 = 750
subtotal = price1 + price2
total = subtotal + price3
print("Total (paise):", total)
```

Expected output:

```text
Total (paise): 4500
```

The first three lines bind names to the supplied values. The next two lines calculate and name intermediate and final results. The last line displays the label and total separated by a space. In a script, a computation that is not printed may produce no visible output.

**Demonstration B — right grouping**

```python
price1 = 1250
price2 = 2500
price3 = 750
subtotal = price2 + price3
total = price1 + subtotal
print("Total (paise):", total)
```

Expected output:

```text
Total (paise): 4500
```

Before running the second example, predict its subtotal. Afterwards, temporarily display the subtotal too and compare with your paper trace. Restore the original output format for acceptance checks.

### 9.1 Safe execution instructions

Use an approved empty practice folder, an ordinary non-administrator account and synthetic data. No network, paid API, package installation, credentials or access to a real ledger is required. Use your editor to save Demonstration A as `total_a.py` and Demonstration B as `total_b.py` inside that folder. These are learner scratch files, not additional curriculum-tree files.

From that folder, check your interpreter and execute the scripts. On Linux, macOS or WSL, a common command is:

```bash
python3 --version
python3 total_a.py
python3 total_b.py
```

On Windows, if the Python launcher is available, use:

```powershell
py -3 --version
py -3 total_a.py
py -3 total_b.py
```

Use the interpreter already approved for your learning environment. Python 3.12 is the example baseline; the demonstrated elementary syntax is also used in other Python 3 versions. Record the actual interpreter and version; do not assume that every command exists on every computer. If Python or the launcher is missing, stop live work and use the dry-run alternative until setup is resolved. Run shell commands in a terminal, not in the Python interactive prompt. Do not use elevated privileges, untrusted scripts or installation commands to fix a missing interpreter in this lesson.

## 10. Guided practical exercise — verify a three-price total

**Difficulty:** beginner. **Prerequisite:** Sections 3–9 and arithmetic readiness. **Purpose:** connect a problem specification, two algorithms, implementation and verification without depending on advanced syntax.

1. Copy the input contract into your practice notes. Before executing code, independently compute the expected results in the following table. Reveal or compare the reference column only after calculating your own values.
2. Trace Algorithm A for each valid triple. Trace Algorithm B for at least the first two. Make a fresh copy of the scripts or edit only the three input assignments for each valid case. Save and run both scripts. Keep the original versions available in your notes.
3. Compare actual output against the expected number and unit. Record the command, version, input values, expected result, observed result, and pass/fail decision.
4. For invalid cases, apply the domain check on paper before execution. The demonstration has no automatic validator; do not claim it rejects inputs. A complete program must enforce that boundary, which is deferred to the relevant later lessons.

| Case | Inputs (paise unless text) | Reference expectation | Reason |
|---|---|---|---|
| N1 | 1250, 2500, 750 | 4500 | Ordinary purchase |
| N2 | 100, 200, 300 | 600 | New ordinary input |
| B1 | 0, 0, 0 | 0 | Minimum total |
| B2 | 100000, 100000, 100000 | 300000 | Maximum total |
| B3 | 0, 1, 100000 | 100001 | Mixed boundary values |
| I1 | -1, 200, 300 | Reject before calculation | Negative outside domain |
| I2 | 100001, 0, 0 | Reject before calculation | Above maximum |
| I3 | `"100"`, 200, 300 | Reject before calculation | Text is not the required integer |
| I4 | Only two prices | Reject before calculation | Wrong input count |

Do not write automated rejection tests for the demonstration as if validation already exists. A manual contract rejection and an implemented validation check are different forms of evidence.

**Controlled failure investigation.** In a separate scratch copy, deliberately replace the line `total = subtotal + price3` in Demonstration A with `total = subtotal + price2`. Predict the faulty result for N1: 6250. Run only with known valid sample data. Compare it to the required 4500. Trace the discrepancy to the reused second price; restore the correct line. Rerun N1 and N2. A program can execute normally and still be logically wrong. In fact, a case where price2 equals price3 would hide this particular defect; choose tests that can distinguish intended and faulty behavior.

**Acceptance and evidence:** submit both algorithms, traces, valid-case execution logs (or clearly labeled paper simulations), invalid-case classification, one defect/recovery record, and a short explanation of the grouping difference. The valid cases must match the prewritten expectations, invalid cases must not be treated as in-domain, and the repaired implementation must reproduce the expected results. No production claim is justified.

## 11. Independent practice — no AI or copied solution

Use paper first. The goal is to transfer reasoning to fresh requirements, not memorize the demonstrations. For each exercise record the contract, pseudocode, trace, prediction, observed result if run, and conclusion. Use the same safe local environment and bounded synthetic inputs. No new library is needed. You may use AI for feedback only after your independent attempt; verify any proposed change yourself.

### Exercise 1 — Four warehouse counts (easy)

**Objective:** change the input count and construct a different sequence of additions.

A small warehouse has exactly four bins. Each bin contains a whole number of units from 0 to 100 inclusive. Calculate the total count. The result must be an integer from 0 to 400. Invalid counts or missing bins are outside the calculation domain and must be classified as rejected on paper. Write pseudocode, then implement the valid-input arithmetic using four named values and `print`. Try ordinary `(12, 8, 4, 6)`, minimum `(0, 0, 0, 0)`, maximum `(100, 100, 100, 100)`, and invalid `(101, 0, 0, 0)` cases. Trace a normal and a boundary case. Compare three additions in a sequential grouping with three additions grouped into two pairs.

Hints (use one at a time): identify the number of inputs; combine two values first; calculate the expected result separately. No list or loop is required. Acceptance: correct result and unit count for all valid cases, explicit invalid classification, and an explanation of why changing input count required modifying the fixed algorithm. Record one deliberately incorrect operation and a successful repair.

### Exercise 2 — Produce a correct business rule (medium)

**Objective:** distinguish the rule from the program and identify ambiguous requirements.

A delivery business charges a base fee of 5000 paise plus 1200 paise per parcel. Accept one integer parcel count between 0 and 20 inclusive. Under this teaching contract, even zero parcels incurs the base fee. Output the total in paise. Before implementation, challenge that zero-parcel rule and note that changing it requires a specification change, not a silent code change.

Design a finite procedure; a multiplication followed by addition is sufficient. Implement with named values, `*` for multiplication and `+` for addition. Verify counts 3, 0 and 20. Classify -1, 21 and `"3"` as outside the contract; automatic validation is deferred. Hint: first calculate the variable fee, then add the fixed fee. Acceptance: trace and explain all three valid cases, distinguish requirements from implementation, and show that omitting the base fee violates the contract. Count operations rather than inventing runtime measurements.

### Exercise 3 — AI-data preprocessing scenario (challenge, paper only)

**Objective:** transfer algorithmic reasoning to future AI Engineering work. A toy image preprocessing step accepts one whole-number grayscale pixel intensity from 0 to 255 inclusive and outputs an integer intensity with 10 added, capped at 255. This is a synthetic transformation, not a trained model or a claim about real image normalization.

Design an algorithm in plain language. Decide what happens for 0, 245, 250 and 255, and classify -1, 256 and missing data as invalid. Trace the uncapped intermediate and the final output. Hint: add 10, then decide whether the result exceeds 255. Conditional syntax belongs to Module 03; do not needlessly introduce it here. Acceptance: explicit input domain, finite and unambiguous procedure, correct outputs, rejection classification, and an explanation of why blindly adding 10 would fail the output range requirement. State how the algorithm could later be implemented in Python, without writing that implementation now.

### Self-check results — use only after attempting

Exercise 1: 30, 0, 400; reject 101 case. Exercise 2: 8600, 5000, 29000; reject the listed invalid counts. Exercise 3: 10, 255, 255, 255; reject the listed invalid values. A correct paper solution is evidence of reasoning, not of a tested program. An unexplained match to an answer is not mastery.

## 12. Engineering applications and trade-offs

| Domain | Example algorithmic task | What must be specified before coding |
|---|---|---|
| Software engineering | Calculate a checkout total | Currency, discounts, rounding, invalid orders |
| Data engineering | Standardize a field in records | Source type, target type, missing-data policy |
| DevOps/SRE | Count error events in a time window | Time boundaries, duplicates, event definition |
| ML engineering | Transform an input feature | Input range, output scale, training/inference consistency |
| AI engineering | Route a request using a fixed rule | Allowed destinations, failure fallback, decision inputs |

These are examples of future application, not implemented projects. A clear algorithm helps engineers separate business intent from programming-language mechanics, test components against requirements, and replace an implementation without changing required behavior. Choosing a straightforward procedure often makes verification easier; optimizing before correctness can introduce faults. A more efficient algorithm is valuable only if it still meets the same required behavior and justified resource constraints. In real systems, testability, numerical representation, data security, throughput and operational failures matter as well as arithmetic.

The module project `../Projects/01-trace-and-test-a-small-business-rule-algorithm.md` will build on these habits. For now, design and trace a small rule; do not claim to have completed that project or the Stage 1 repositories. The ledger is a future integration context, not an assumed implemented dependency.

## 13. Common misconceptions and debugging

| Mistake | Correction |
|---|---|
| Algorithm and Python program are the same thing. | Design is independent of implementation language. |
| The computer understands the business goal by itself. | Encode an explicit contract and rules. |
| Same-looking numbers are always equivalent data. | Check type, unit, representation and meaning. |
| A deterministic program must be correct. | Check required results, not merely repeatability. |
| A program that finishes without error is correct. | It may produce the wrong result; compare against an independent expectation. |
| Passing one test proves every case. | Tests provide evidence; a general argument or stronger verification is needed for a universal claim. |
| A negative amount is always invalid in finance. | It is invalid only under this particular contract; other domains may permit refunds. |
| One correct output from an invalid input is acceptable. | A full system must enforce its domain policy; our demonstration does not. |

If a result differs, do not randomly change lines. Confirm the input, unit and expected result; trace one operation at a time; locate the first difference; change one cause; rerun the failing case and a previously passing case. If the interpreter reports a syntax error, inspect the indicated code and nearby lines. If execution fails, record the message before attempting a fix. If the output is wrong despite successful execution, compare it with the specification. These are introductory troubleshooting distinctions, not the full debugging methodology.

## 14. Knowledge assessment and mastery gate

Answer without referring to the lesson or an AI assistant first.

1. Define a computational problem and give one instance of it.
2. Explain the difference between `1250` and `"1250"` and why the unit matters.
3. Describe an algorithm, program and running process using the ledger example.
4. Can one algorithm have two implementations? Can two algorithms solve the same problem? Explain.
5. Does determinism guarantee correctness? Give a counterexample.
6. Explain why both three-price algorithms return the same sum for the stated domain.
7. For `(1000, 0, 25)`, independently trace both algorithms, including the intermediate values.
8. Why is `(-1, 0, 1)` outside the example contract even though it has a mathematical sum?
9. Why can a program that prints 4500 still be faulty? Design a distinguishing case.
10. Explain where Python interpreter details belong and why the CPU does not directly execute the English pseudocode.

**Answer checkpoints (after your attempt):** Q1–4: distinguish specification, instance, data meaning, procedure and executable representation. Q5: a constant-zero rule is deterministic but fails nonzero totals. Q6: associativity of integer addition and two terminating operations. Q7: A subtotal 1000, B subtotal 25, both total 1025. Q8: violates the nonnegative input rule. Q9: a constant-output program fails, for example, `(1, 2, 3)` whose required sum is 6. Q10: an execution environment implements the language, while pseudocode is a design representation; bytecode is an implementation detail, not a universal language requirement.

Use this lesson-level self-check (not a substitute for the module's approved gate):

| Competency | Evidence needed |
|---|---|
| Concepts | Own-word explanation with a fresh example; Q1–5. |
| Design and correctness | Two algorithms, grouping argument, trace and Q6–8. |
| Execution and testing | Normal and boundary predictions, checked outputs, invalid-domain classification, Q9. |
| Debugging | Controlled defect and repair with rerun evidence. |
| Independent transfer | Exercises 1–3, with a new unassisted trace or implementation as applicable. |
| Safety and integrity | Synthetic inputs, approved workspace, actual version and honest evidence classification; Q10. |

Score each competency 0 = not demonstrated, 1 = demonstrated with help, 2 = independently demonstrated. Aim for 2 in every row and correct any unresolved misconception before proceeding. A paper-only attempt may establish theory and tracing, but mark live execution pending until it can be performed in an authorized environment. Safety violations or fabricated evidence require remediation irrespective of numerical score. Do not mark a learner passed merely because this document exists.

**Evidence record template (complete yourself):** date; interpreter/version or paper-only; problem contract; algorithm version; input; precomputed expected output; observed output or simulated result; pass/fail; failure diagnosis; repair and retest; assistance used; remaining gaps. Keep private data and credentials out of the record. Close the terminal and retain only your own needed scratch files; no system cleanup is required.

## 15. Summary and next lesson

A computational problem states what must be achieved. Data represents the relevant inputs and results. An algorithm specifies how to solve the problem. A program encodes that procedure in an executable form, and a runtime carries out the computation. Correctness is judged against the specified contract, not against whether code runs or looks plausible.

Continue with [02 — Values, Expressions, Statements, and Variables](02-values-expressions-statements-and-variables.md) only when you can explain and apply the current concepts independently. That lesson introduces the language-level building blocks previewed here; detailed control flow, data types, functions, formal reasoning and collection algorithms are deliberately deferred to their own lessons.
