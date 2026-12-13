# 02 — Values, Expressions, Statements, and Variables

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC01-Computation-Expressions-and-Control-Basics/`  
**Level:** Beginner → foundational engineering reasoning  
**Suggested study time:** 90–150 minutes, excluding remediation

## 1. Purpose and learning outcomes

In the previous lesson, you learned to separate a problem, its data, an algorithm and its implementation. This lesson examines the smallest building blocks used to express an algorithm in Python: values, literals, expressions, statements and names. An engineer must understand what each line does before using these building blocks in a larger program.

Consider the instruction “calculate a total price.” The program needs values for quantity and unit price, a calculation that combines them, and a way to remember or display the result. The expression computes the total; an assignment binds a name to the result. These two actions are related but not identical.

After completing the lesson, you should be able to independently:

- Distinguish a value, literal, object, expression, statement, identifier and variable.
- Identify operators and operands and evaluate small arithmetic expressions with correct grouping.
- Explain the distinction between assignment (`=`) and equality comparison (`==`).
- Trace how Python reads existing bindings, evaluates expressions and binds or rebinds names.
- Explain why a computed value does not automatically update when an earlier input name is rebound.
- Draw a conceptual name-to-object diagram and maintain a table of state changes.
- Predict outputs before execution, distinguish syntax errors from execution failures and logical defects, and verify a repair independently.
- Transfer these habits to a simple business or ML feature calculation while preserving units and input assumptions.

This lesson is paper-first. Detailed numeric types, operator tables, interpreter setup, type conversion, mutable collections, identity, scope and control flow belong to later lessons.

## 2. Prerequisites and learning method

You need basic arithmetic, the ability to follow ordered instructions, the preceding lesson [Algorithms, Programs, and Data](01-algorithms-programs-and-data.md), and the Stage 1 overview. From Computer Fundamentals, recall that a running program uses memory and that program text is different from the data it processes.

Before reading further, answer these questions on paper:

| Diagnostic | Expected understanding |
|---|---|
| What is the total of 3 and 2? | 5 |
| What is the difference between an algorithm and a program? | The procedure versus its executable implementation |
| Is `"12"` necessarily the same kind of data as `12`? | No; text and an integer have different meanings and operations |
| Does a successful execution guarantee a correct business result? | No; compare with the specified behavior |

Revisit the previous lesson if you cannot explain these answers. You do not need functions, loops, classes, formal algebra or an installed Python package to start the paper exercises.

**Learning cycle:** read → translate to pseudocode → predict → trace → run or simulate → compare → diagnose → repair → solve a new case independently → explain.

Keep guided work and independent assessment separate. AI may help explain a misconception after an honest attempt, but do the independent trace, implementation and defense without AI or copying the worked answer.

## 3. Values, literals, objects and types

### 3.1 What is a value?

A value is the data represented by an object, such as the number three, the text PAID, or the truth value true. Values can be given directly, obtained from another name, calculated, or returned by an operation. A value has meaning in a particular problem: `3` might be a product quantity, a retry count or a number of records.

### 3.2 What is a literal?

A literal is notation in source code that directly expresses a value. For example, `3` is integer literal notation and `"PAID"` is string literal notation. The source characters are not the same thing as the runtime object produced by evaluating them.

| Code | Meaning | Category at this level |
|---|---|---|
| `3` | Whole number three | Integer literal |
| `0` | Whole number zero | Integer literal |
| `2.5` | A floating-point number | Numeric literal |
| `"PAID"` | Text containing four characters | String literal |
| `"3"` | Text containing one character | String literal, not an integer |
| `True` | Boolean true | Reserved constant |
| `None` | No value of interest in the relevant context | Reserved constant |
| `3 + 2` | A computation yielding 5 | Expression containing two literals |
| `-3` | Negation of 3 | Unary operator applied to a literal |

`True`, `False` and `None` are special reserved names for constant objects, rather than numeric or string literals in Python's lexical grammar. You will examine their types and intended uses in Module 02. A floating-point value may be an approximation; do not assume all decimal fractions are represented exactly. We will use whole-number arithmetic for most exercises here.

### 3.3 Python's basic object model

Python represents data using objects. An object has a type, a value and an identity. A type describes what kind of data the object represents and which operations it supports. Identity distinguishes an individual object from another object, even if they represent equal values. We do not need to inspect identity or memory addresses yet.

For example, the integer object represented by `3` supports arithmetic. The string object represented by `"3"` supports text operations. The same `+` symbol can mean different operations depending on the operands. Do not decide the behavior of an operation merely by looking at the symbol.

The following script demonstrates the difference. Predict before running it.

```python
print(3 + 2)
print("3" + "2")
```

Expected output:

```text
5
32
```

The second line joins text; it does not add numbers. `print` is a built-in operation that displays its argument. Its detailed use belongs to Module 02. Neither displayed line includes a type label, so an engineer must know the data contract instead of relying on appearance.

## 4. Expressions and expression evaluation

### 4.1 What is an expression?

An expression is a piece of program syntax that, when evaluated successfully, produces an object as its result. Some expressions are simple; others combine smaller expressions. Expressions may also perform effects or fail during evaluation. It is incorrect to say that every expression is free of side effects.

| Expression | Result in the given context | Explanation |
|---|---|---|
| `8` | `8` | Evaluate a literal |
| `3 + 2` | `5` | Add two integer values |
| `4 * (2 + 3)` | `20` | Combine multiplication and addition |
| `quantity` | Current object bound to `quantity` | Resolve a name, assuming it is bound |
| `3 == 2` | `False` | Compare two integer values |

A **subexpression** is an expression that forms part of a larger expression. In `4 * (2 + 3)`, `2 + 3` is a subexpression. The arithmetic part can be traced as a tree:

```text
          multiplication (*)
          /               \
         4             addition (+)
                        /        \
                       2          3

          4 * (2 + 3)
          4 * 5
          20
```

The tree describes grouping, not physical CPU execution or the actual in-memory layout. In particular, Python can evaluate the left operand before evaluating the grouped right operand; the addition result must nevertheless be available before multiplication can finish.

### 4.2 Operators and operands

An operator specifies an operation. An operand is an expression to which the operation applies. In `8 - 3`, subtraction is the operator and `8` and `3` are operands. A binary operator takes two operands, while a unary operator takes one, as in `-3`.

| Operator | Introductory example | Result | Meaning for these operands |
|---|---|---:|---|
| `+` | `8 + 3` | 11 | Addition |
| `-` | `8 - 3` | 5 | Subtraction |
| `*` | `8 * 3` | 24 | Multiplication |
| `/` | `8 / 2` | 4.0 | True division of integers, producing a float |
| `//` | `8 // 3` | 2 | Floor division |
| `%` | `8 % 3` | 2 | Remainder |
| `**` | `2 ** 3` | 8 | Exponentiation |
| `==` | `8 == 3` | False | Equality comparison |
| `!=` | `8 != 3` | True | Inequality comparison |

For negative integers, floor division rounds toward negative infinity, not toward zero: `-8 // 3` is `-3`. Remainder and floor division are connected: `-8 = (-3 * 3) + 1` in mathematical notation. The detailed operator and precision lessons are in Module 02. No need to memorize every operator now.

### 4.3 Grouping, precedence and evaluation order

Operator precedence determines how an expression is grouped when parentheses are absent. For the ordinary arithmetic operators in this lesson, multiplication, division, floor division and remainder bind more tightly than addition and subtraction. Exponentiation has special grouping rules that you will study later. Parentheses make the intended grouping explicit.

| Expression | Grouped reasoning | Result |
|---|---|---:|
| `2 + 3 * 4` | `2 + (3 * 4)` | 14 |
| `(2 + 3) * 4` | `5 * 4` | 20 |
| `10 - 3 - 2` | `(10 - 3) - 2` | 5 |
| `10 - (3 - 2)` | `10 - 1` | 9 |

Precedence is not the same as the order of evaluating operands. Python generally evaluates operand expressions from left to right, subject to each construct's rules. Precedence determines the expression structure; evaluation order determines when its components are evaluated. Do not infer a universal “run multiplication before reading any other operand” rule.

```python
print(2 + 3 * 4)
print((2 + 3) * 4)
print(10 - 3 - 2)
print(10 - (3 - 2))
```

Expected output: `14`, `20`, `5`, `9`, each on its own line. Parentheses that clarify a business formula are often more maintainable than requiring a reader to remember subtle precedence rules.

## 5. Statements and their execution

A statement is a grammatical unit of program code that directs execution. An assignment statement binds a name; an expression statement evaluates an expression; later lessons introduce selection, iteration, function definitions and other statements. A statement need not print anything, and an expression may appear as part of a statement.

Consider:

```python
price_paise = 300
quantity = 2
total_paise = price_paise * quantity
print(total_paise)
```

Expected output: `600`.

| Complete statement | Main expression evaluated | Effect |
|---|---|---|
| `price_paise = 300` | `300` | Bind `price_paise` |
| `quantity = 2` | `2` | Bind `quantity` |
| `total_paise = price_paise * quantity` | `price_paise * quantity` | Compute and bind the total |
| `print(total_paise)` | The function-call expression | Display the total |

The last line is an expression statement: the call is an expression that returns `None` after displaying the value. An assignment statement such as `quantity = 2` is not itself an ordinary value-producing expression. The separate assignment-expression syntax is deferred to Module 03.

### 5.1 Script versus interactive execution

A script is a file of Python source. A normal interactive Python prompt (REPL) also evaluates expressions, but displays their non-`None` results automatically. In a script, a standalone arithmetic expression is evaluated but its result is not automatically displayed. The two code lines below have no visible output in a normal script:

```python
3 + 2
x = 5
```

At an ordinary interactive prompt, typing `3 + 2` shows `5`; typing `x = 5` does not display a result. The prompt markers are not part of a Python source file. Use `print` explicitly when you want a predictable visible result in these practice scripts.

A semicolon may separate multiple simple statements on a single logical line, but write one statement per line in this course to make traces and errors easier to inspect. Not every physical line of all Python programs is a complete statement; the detailed syntax lesson will explain this distinction.

## 6. Variables, identifiers and assignment

### 6.1 What is a variable in Python?

For this lesson, a variable is a name used to refer to an object in a program. An identifier is the source-code spelling of a name. A binding is the association between a name and an object in a particular execution context. Python does not require a separate type declaration before a simple assignment.

```text
name                  object (conceptual)
quantity ------------> integer with value 3
```

A useful first analogy is a label attached to an object, rather than a box that always contains a private copy of the object. The label can later refer to a different object. The analogy is not a claim about RAM addresses, allocation, reference counting or physical implementation.

### 6.2 Choosing names

For beginner examples use ASCII letters, underscores and digits, with a letter or underscore first. Python also permits many Unicode characters in identifiers; the full lexical rules are outside this lesson. Names are case-sensitive, and reserved keywords cannot be used as ordinary variable names.

| Spelling | Decision |
|---|---|
| `total_paise` | Valid, descriptive name |
| `item_count` | Valid, descriptive name |
| `count2` | Valid name |
| `_count` | Valid, but avoid special conventions until needed |
| `2count` | Invalid; starts with a digit |
| `total-paise` | Not one identifier; hyphen is a subtraction operator |
| `class` | Reserved keyword |
| `Total` and `total` | Distinct names |

Prefer descriptive `snake_case` names such as `unit_price_paise` over `a` and `b` when domain meaning matters. Avoid rebinding built-in names such as `print`. A name does not enforce a unit, type or business rule: `price_paise` can accidentally be bound to text or a number in rupees. Meaning still requires a contract and checks.

### 6.3 Assignment reads, computes and binds

For a simple name assignment of the form `target = expression`, Python evaluates the right-hand expression first. If evaluation succeeds, the target name is bound to the resulting object. If it was previously bound, that binding is replaced. Evaluating the right side can fail before the binding occurs.

```text
              Read the right-hand expression
                           |
                           v
             Resolve referenced names and compute
                           |
                           v
                  Obtain result object
                           |
                           v
                 Bind the target name
```

The diagram describes successful simple name assignment. If evaluation fails, the new binding does not take place. More complex assignments can modify objects and have additional rules; they belong to later lessons.

### 6.4 Assignment versus equality

In mathematics, `x = 3` commonly states that x equals three. In Python, `x = 3` is an instruction to establish or replace a binding. `x == 3` evaluates a comparison. It does not rebind `x`.

```python
x = 3
print(x == 3)
print(x == 9)
x = 9
print(x == 3)
print(x)
```

Expected output:

```text
True
False
False
9
```

The line `x = x + 1` is a useful example. It is not a mathematical equation requiring a number to equal itself plus one. It means read the old object associated with `x`, add one, and bind `x` to the resulting object.

```python
x = 3
x = x + 1
print(x)
```

Expected output: `4`. Integer objects are immutable: the existing integer object does not become a different integer. The binding changes. Detailed mutation and identity distinctions are deferred.

## 7. Guided example — the required name-binding trace

### 7.1 Problem and pseudocode

We need to calculate a value from an original reading, then replace the current reading. The stored calculated value should remain the result of the original calculation. Assume both readings are integers; no input parsing or external data is involved.

```text
SET x TO 3
COMPUTE x PLUS 2 AND BIND y TO THE RESULT
SET x TO 9
DISPLAY x AND y
```

Before implementation, predict the final values of both names. Would the last assignment automatically recalculate `y`?

### 7.2 Python implementation

The roadmap's compact trace is `x = 3; y = x + 2; x = 9`. Here it is expanded into readable statements with explicit output:

```python
x = 3
y = x + 2
x = 9
print(x)
print(y)
```

Expected output:

```text
9
5
```

### 7.3 Line-by-line trace

| Step | Statement | Right-hand expression and result | `x` after step | `y` after step |
|---:|---|---|---:|---:|
| 0 | Before execution | No assignment yet | Unbound | Unbound |
| 1 | `x = 3` | `3` → 3 | 3 | Unbound |
| 2 | `y = x + 2` | Read 3; add 2 → 5 | 3 | 5 |
| 3 | `x = 9` | `9` → 9 | 9 | 5 |
| 4 | `print(x)` | Display 9; call returns `None` | 9 | 5 |
| 5 | `print(y)` | Display 5; call returns `None` | 9 | 5 |

The table tracks only the relevant names. “Unbound” means a name has not been established in this fresh example; it does not mean zero or `None`.

```text
After step 1:     x ---> [int: 3]

After step 2:     x ---> [int: 3]
                  y ---> [int: 5]

After step 3:     x ---> [int: 9]
                  y ---> [int: 5]
```

These are conceptual bindings to objects. They do not imply exactly how many allocations occur, whether objects are reused, or when unreachable objects are reclaimed.

### 7.4 Why y remains 5

The expression `x + 2` was evaluated when the second statement ran. Python did not store a live spreadsheet-style formula in `y`. Rebinding `x` does not rerun that statement. If you need a recalculated value, you must execute a new calculation:

```python
x = 3
y = x + 2
x = 9
y = x + 2
print(y)
```

Expected output: `11`. This is an explicit recomputation, not automatic propagation.

### 7.5 Two names referring to the same object

```python
original = 7
saved = original
original = 10
print(original)
print(saved)
```

Expected output: `10` and `7`. At `saved = original`, the name `saved` is bound to the object obtained by resolving `original`; ordinary name assignment does not copy that object. Later, `original = 10` changes only that binding. Since integers are immutable, no shared integer value changes. With mutable objects, operations that change an object can be visible through more than one name; Module 02 will teach that behavior and copying. Do not generalize this integer example into a claim that assignment always creates independent copies.

## 8. Program state and engineering reasoning

Program state is the information needed to describe the program at a particular point in execution. A complete state includes more than variables: execution position and other runtime or external information may matter. In our small scripts, a table of relevant bindings and output is sufficient for reasoning about the specified result.

### 8.1 State transitions in a ledger

Suppose an expense ledger begins with a recorded total of 1,250 paise and receives two valid purchases of 250 and 500 paise. Use the same integer-minor-unit representation as the previous lesson. Refunds and missing values are outside this practice contract.

```text
SET total to opening amount
SET previous total to current total
ADD first expense to total
ADD second expense to total
DISPLAY previous total and current total
```

```python
total_paise = 1250
previous_total_paise = total_paise
total_paise = total_paise + 250
total_paise = total_paise + 500
print(previous_total_paise)
print(total_paise)
```

Expected output: `1250` and `2000`.

| Step | Operation | Previous total | Current total |
|---:|---|---:|---:|
| 1 | Initial assignment | Unbound | 1250 |
| 2 | Save earlier total | 1250 | 1250 |
| 3 | Add 250 | 1250 | 1500 |
| 4 | Add 500 | 1250 | 2000 |

The required relationship is final total = opening total + first expense + second expense. The trace checks intermediate results and the final relationship. The earlier total is preserved because the integer is immutable and the current-total name is rebound. This is not a persistent financial ledger, audit log or database transaction; it is a small calculation for learning.

### 8.2 Why intermediate names matter

A single expression can be correct yet difficult to inspect. Intermediate names can clarify a calculation and make a failed step easier to identify. They may also become stale if source values change. Recompute derived results at the correct point, and do not keep two competing values unless their different meanings are explicit.

For short scalar calculations, optimize for correctness and readability first. The worked examples execute a fixed number of arithmetic operations on small integers. No benchmark or universal constant-time claim is justified from this lesson; integer cost can depend on operand size. Detailed resource analysis belongs to later modules.

## 9. Guided practical lab — synthetic feature calculation

### 9.1 Goal and contract

ML systems often derive a feature (an input variable used by a model) from other measurements. This lab implements a deliberately simple feature-like calculation, not a trained model. A sensor supplies an integer reading and an offset. The output is the difference `reading - offset`, expressed in the same synthetic unit. The original corrected reading must be retained after a new reading is assigned, and a new correction must be calculated explicitly.

| Item | Practice specification |
|---|---|
| Inputs | Original reading, offset, updated reading; each a whole integer from 0 to 100 inclusive |
| Output 1 | Original reading minus offset |
| Output 2 | Updated reading minus offset |
| Valid result range | -100 to 100 inclusive |
| Invalid input | Text, missing data or any input outside the stated integer range |
| Exclusions | Sensor access, file IO, networking, type conversion, automated validation and model training |

Negative corrected results are allowed; negative raw readings are not allowed under this particular practice contract. Use synthetic values only. The script assumes the contract was checked before execution.

### 9.2 Prepare a safe local workspace

Use an authorized, disposable practice directory and a supported Python 3 interpreter. The semantics in this lesson target Python 3.12. Record your actual interpreter version and OS before running. For these examples no third-party packages, administrator rights, internet requests or credentials are needed.

Check the command available in your existing environment (do not run both if only one is configured):

```bash
python --version
```

or on a system using `python3`:

```bash
python3 --version
```

On Windows, `py --version` may be available; use it only if it selects the intended interpreter. If Python is unavailable or the version cannot be established, finish the paper trace and mark live verification pending. Interpreter installation and detailed environment troubleshooting belong to the next module.

Save only the lab code in a new scratch file named `feature_trace.py`, not inside an existing stage project. Do not overwrite previous work. Use the same interpreter command for the version check and the execution, for example `python feature_trace.py` or `python3 feature_trace.py`. The command should be run from the directory containing your file. On Windows with the launcher, `py feature_trace.py` is the corresponding option if it uses the selected interpreter.

### 9.3 Predict before coding

Use original reading 40, offset 5 and updated reading 55. Complete the trace on paper before looking at the implementation:

```text
SET reading TO 40
SET offset TO 5
SET original_corrected TO reading MINUS offset
SET reading TO 55
SET updated_corrected TO reading MINUS offset
DISPLAY original_corrected
DISPLAY updated_corrected
```

Write down the expected outputs and name bindings for each step. The original correction is 35; the updated correction is 50. Compare your reasoning with the requirements, not merely with the script.

### 9.4 Implement and run

```python
reading = 40
offset = 5
original_corrected = reading - offset
reading = 55
updated_corrected = reading - offset
print(original_corrected)
print(updated_corrected)
```

Expected output:

```text
35
50
```

| Statement completed | `reading` | `offset` | `original_corrected` | `updated_corrected` |
|---|---:|---:|---:|---:|
| `reading = 40` | 40 | Unbound | Unbound | Unbound |
| `offset = 5` | 40 | 5 | Unbound | Unbound |
| `original_corrected = reading - offset` | 40 | 5 | 35 | Unbound |
| `reading = 55` | 55 | 5 | 35 | Unbound |
| `updated_corrected = reading - offset` | 55 | 5 | 35 | 50 |

This exercise illustrates why training-time and inference-time feature calculations must follow the same specified formula. Real pipelines require much more: versioned transformations, missing-data rules, testing and monitoring. Those requirements are not implemented by this lab.

### 9.5 Test matrix

For each valid case replace only the three input literals in the lab, predict the two results independently, then record actual outputs. Invalid cases are manual contract checks: do not treat this demonstration as a validator.

| Case | Original reading | Offset | Updated reading | Expected outputs or decision |
|---|---:|---:|---:|---|
| Normal | 40 | 5 | 55 | 35, 50 |
| All zero | 0 | 0 | 0 | 0, 0 |
| Upper boundary | 100 | 0 | 100 | 100, 100 |
| Negative corrected result | 0 | 100 | 1 | -100, -99 |
| Unchanged reading | 30 | 5 | 30 | 25, 25 |
| Equal to offset | 6 | 6 | 7 | 0, 1 |
| Outside range | -1 | 5 | 55 | Reject at contract boundary |
| Unexpected text | `"40"` | 5 | 55 | Reject at contract boundary |
| Missing | Not supplied | 5 | 55 | Reject at contract boundary |
| Above range | 101 | 5 | 55 | Reject at contract boundary |

The final four decisions are requirements, not observed runtime behavior. For example, the arithmetic script would calculate a result for -1 if supplied; this does not make the input valid. Validation is not implemented because conditionals and parsing have not been taught yet.

### 9.6 Independent failure and recovery drill

Assume a developer mistakenly reuses the old correction instead of computing a new one:

```python
reading = 40
offset = 5
original_corrected = reading - offset
reading = 55
updated_corrected = original_corrected
print(original_corrected)
print(updated_corrected)
```

This intentionally faulty code runs and displays `35` and `35`. Compare with the required `35` and `50`. The first divergence is the assignment of `updated_corrected`: it reads a stale value rather than evaluating the required expression. Repair just that assignment and rerun the normal case and the unchanged-reading case. Also rerun a negative-result case to check the repair did not silently clamp negative values.

An unchanged-reading test alone cannot detect this defect: both versions would produce equal outputs. A meaningful test must include a case that distinguishes correct behavior from incorrect behavior. This is an early introduction to testing against a deliberately faulty implementation.

## 10. Common errors and systematic diagnosis

A syntax error means the source is not grammatically valid. An execution-time failure occurs when valid syntax cannot be evaluated successfully for the given state or values. A logic defect occurs when the program runs but produces an incorrect result under its contract. These examples are separate snippets, each run in a fresh script or session. Do not concatenate them.

| Intentional faulty code | Category | Why | Correction or decision |
|---|---|---|---|
| `2count = 3` | `SyntaxError` | Invalid identifier | Use `count2 = 3` |
| `print(missing_reading)` | `NameError` | Name not bound in fresh script | Establish the required input before use |
| `print("3" + 2)` | `TypeError` | Incompatible operand types | Clarify data contract; use numeric inputs for addition |
| `print(8 / 0)` | `ZeroDivisionError` | Division by zero | Reject zero divisor or define a different policy |
| `x == 3` when intending to update an already bound x | Logic defect | Comparison instead of assignment | Use `x = 3` for assignment |
| `total = 2 + 3 * 4` when the contract requires 20 | Logic defect | Incorrect grouping | Use `(2 + 3) * 4` |
| `updated_corrected = original_corrected` | Logic defect for changed reading | Stale derived result | Recompute from the updated input |

The error names are expected categories, not promises about the full diagnostic wording on every interpreter. Do not use conversion merely to suppress a type error; first determine the intended type and meaning. Detailed exception handling is deferred. Avoid executing code copied from an untrusted source, and never evaluate arbitrary text as Python code to make a calculation work.

### 10.1 A failed right-hand expression

Consider the following two steps conceptually in a fresh REPL. After the first line, `result` refers to 7. The second line raises `ZeroDivisionError` before it can rebind `result`:

```text
>>> result = 7
>>> result = 8 / 0
ZeroDivisionError (diagnostic abbreviated)
>>> result
7
```

This is a schematic interactive transcript, not a script or the full traceback. A normal unhandled exception in a script stops that execution; it will not automatically continue to a later print statement. The example illustrates the order of operations for simple assignment, not a general rollback guarantee: an expression can perform an effect before it fails.

### 10.2 Debugging checklist

1. Read the problem contract and expected result again. Check units and types.
2. Reproduce the issue with the smallest relevant synthetic input.
3. List the bindings and expression results before each statement.
4. Find the earliest divergence from the independently predicted state.
5. Repair the cause without changing the expected result to match faulty code.
6. Rerun the original failure and a previously passing case.
7. Record the actual output, remaining uncertainty and assistance used.

## 11. Independent practice — do not consult answers first

For each exercise, create a paper trace before writing any Python. The snippets use only concepts introduced in this lesson. For invalid inputs, state the rejection rule manually; do not implement parsing or branching yet. Preserve the learner-owned evidence of your first attempt, even if it is wrong.

### Exercise A — classify the components

Given `subtotal_paise = unit_price_paise * quantity`, identify the statement, its target name, its right-hand expression, the operator and its operands. Suppose unit price is 125 and quantity is 3. Predict the result. Explain why the target name itself cannot enforce the currency unit.

### Exercise B — predict and change an assumption

```python
x = 8
y = x - 3
x = 20
print(x)
print(y)
```

Trace every statement and explain the output. Then independently change the second statement to calculate a value twice the original reading and choose a new updated reading of your own. Predict before execution. Record your chosen values, the changed formula, the expected result and the observed result. Draw both binding diagrams. Do not merely copy the guided `x + 2` trace.

### Exercise C — write a stock calculation

An inventory counter begins with 12 units, receives 4 units, and ships 5 units. Retain the opening quantity separately and compute the final quantity with two assignments. Only nonnegative integer input amounts up to 100 are allowed; shipment cannot exceed the available quantity. No input reading or automated validation is required.

Design pseudocode, then write the implementation yourself. Test the supplied case, all zero quantities, and a case where shipment exactly equals available stock. For a shipment above available stock, write a manual rejection decision. Explain why a mathematically valid negative result would be unacceptable under this contract.

### Exercise D — find a distinguishing test

A developer calculates `total_paise = quantity + unit_price_paise` instead of multiplying. The correct formula is quantity times unit price, both nonnegative integers no greater than 100. Find a valid case where both formulas accidentally agree and a case where they differ. Explain why passing the first test is weak evidence. Repair the expression and rerun both.

### Exercise E — no-AI transfer and review

Design a tiny data-engineering example for a count of valid records. Start with a batch containing 18 records, of which 3 are invalid. Record the valid count, then update the batch total to 25 while the invalid count remains 3. Preserve the first result and explicitly calculate the second. Use descriptive names, write a contract including invalid cases, and provide normal and zero-boundary tests. Independently explain why the previous result does not update itself. Use only integer arithmetic and name assignments.

### Answer checkpoints (read after attempting)

- A: the whole line is an assignment statement; `subtotal_paise` is the target; `unit_price_paise * quantity` is the right-hand expression; `*` is the operator; the two name expressions are operands. Result 375 paise. A name is descriptive, not a runtime unit check.
- B: `x` becomes 20 and `y` remains 5. For the independent variant the derived value is twice 8 (16) unless you also change the original input. Your updated reading should not affect that saved result. Use your own chosen case and verify its trace.
- C: opening 12, after receipt 16, final 11. All-zero case gives 0; for 12 opening, 4 received and 16 shipped, final 0. Shipment 17 in that latter case violates the contract.
- D: quantity 2 and price 2 yield 4 for both formulas. Quantity 3 and price 4 yield 12 correctly and 7 incorrectly. Zero quantity and nonzero price is another useful distinguishing case.
- E: valid counts 15 and 22. For zero total and zero invalid records, result is 0. Invalid counts greater than total, negative counts, text and missing counts are outside the intended domain. The previous result remains bound to the object produced by the earlier subtraction.

Do not use these checkpoints as proof that you completed the exercises. Produce actual independent reasoning and execution evidence.

## 12. Real-world applications and trade-offs

| Domain | Application | What the engineer must verify |
|---|---|---|
| Software engineering | Checkout subtotal | Quantity × unit price, both in agreed units |
| Data engineering | Derived data field | Correct source values, types, transformation and missing-data policy |
| DevOps/SRE | Requests remaining in a quota | Correct snapshot, limits and update order |
| ML engineering | Feature transformation | Consistent formula, units and recomputation across training and inference |
| AI engineering | Remaining request budget | Explicit usage calculation, stale state and valid limits |

A misleading name, a wrong operator, a stale derived value or a calculation using the wrong units can produce plausible but incorrect results. In a larger service, those mistakes can propagate into decisions, dashboards and model inputs. Test at the boundary of the component that owns the calculation. A simple scalar script does not establish distributed consistency, security, model quality or production readiness.

The Stage 1 ledger, data-quality pipeline, risk-review engine and inventory projects will reuse these reasoning skills once their later prerequisites are satisfied. The Module 01 project will require you to trace and test a business rule; this lesson provides the underlying state-tracing habit, not a completed project.

## 13. Knowledge assessment and mastery verification

Answer the following without the lesson, answer checkpoints or an AI assistant. Then verify with your own small examples.

1. Explain a value, a literal, an object, an identifier and a variable with one example for each.
2. Is every value produced by a literal? Give a counterexample.
3. Distinguish an expression from a statement. Explain why `print(3 + 2)` is both a call expression and, when written alone, an expression statement.
4. Evaluate `2 + 3 * 4` and `(2 + 3) * 4`. Explain their different groupings.
5. Explain the difference between `x = 3` and `x == 3` when x has an existing binding.
6. Draw a name-binding trace for `x = 3; y = x + 2; x = 9` and explain why `y` stays 5.
7. Explain why `x = x + 1` is meaningful in Python.
8. Why does `saved = original` not guarantee a separate object copy? Why is rebinding different from changing an object?
9. Predict what happens if an unbound name is used, or if an incompatible arithmetic operation is attempted.
10. Why can a normal script containing only `3 + 2` produce no displayed output?
11. Explain the difference between invalid data under a domain contract and invalid Python syntax.
12. Give a new example of a stale derived value, design a distinguishing test and repair the calculation.

**Answer checkpoints:** Q1–3: distinguish represented data, source notation, runtime objects, names, evaluation and execution; `3 + 2` produces a value without being a single literal. Q4: 14 and 20. Q5: bind versus compare. Q6: 3/unbound → 3/5 → 9/5. Q7: evaluate using old binding, then rebind. Q8: name assignment binds the evaluated object; rebinding one name need not change that object. Q9: `NameError` in the fresh unbound-name example; `TypeError` for incompatible operands such as text plus integer. Q10: no automatic expression display in a normal script. Q11: syntax may be legal but a value may violate a contract. Q12: evaluate against an independently written requirement and a test that actually distinguishes stale and recalculated values.

### Mastery rubric

This lesson-level rubric supplements, rather than replaces, the stage and module completion requirements. Score each row 0 = not demonstrated, 1 = demonstrated with assistance, 2 = independently demonstrated.

| Competency | Required evidence |
|---|---|
| Terminology and syntax | Correct classification and own-word explanation, Q1–3 and Exercise A |
| Expression reasoning | Correct grouping, operators, operand values, Q4 and Exercise D |
| Assignment and name bindings | Correct mandatory trace and independent variation, Q5–8 and Exercise B |
| State and domain contracts | Pseudocode, initial/final state, valid and invalid cases, Exercise C |
| Practical execution | Interpreter record, prewritten predictions, observed outputs and test matrix for the lab |
| Debugging | Reproduce stale-value defect, locate the first divergence, repair, rerun distinguishing and regression cases |
| Independent transfer | Exercise E and a fresh explanation without AI |
| Safety and integrity | Synthetic inputs, authorized workspace, honest reporting of tests and assistance |

Target 2 in each applicable row before claiming mastery. An assisted success is not an independent success. A paper-only attempt can demonstrate reasoning but does not establish live execution; mark that criterion pending until it is independently completed. Any safety or evidence-integrity issue requires remediation even if all other work is correct.

### Evidence record (complete yourself)

| Field | Learner entry |
|---|---|
| Date and exercise ID | |
| OS and interpreter version, or paper-only mode | |
| Contract, units and assumptions | |
| Pseudocode and independent predicted outputs | |
| Name-binding trace | |
| Exact code version or saved filename | |
| Actual output / exception, or simulated result | |
| Case decision and reason | |
| Failure, repair and retest evidence | |
| Assistance used and independent defense | |
| Remaining gaps and planned fresh retest | |

Keep only synthetic inputs and redacted evidence; never include credentials or private business records. Close your practice interpreter or terminal session when finished. Retain the scratch file if needed for learning; there is no required deletion or system cleanup.

## 14. Summary and handoff

A literal is notation for a value. Python evaluates expressions to obtain objects; statements direct execution. A simple assignment evaluates the right side and then establishes or replaces a name binding. Equality compares values for the examples in this lesson; it does not perform assignment. Program state changes as statements run, so trace the current bindings rather than assuming earlier formulas are automatically recalculated.

Continue with [03 — Input, Process, Output](03-input-process-output.md) when you can independently predict and explain the required trace, use a new example and verify the result. That lesson builds on values and assignments to separate the responsibilities of acquiring data, transforming it and presenting results. Detailed syntax, numeric precision, object semantics, control flow and functions will be taught in their own designated modules.
