# 06 — Operators and Precedence

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC02-Numeric-Types-Operators-and-Precision/`  
**Level:** Beginner | **Environment:** Local Python 3, standard library only

## 1. Learning objectives and prerequisites

A batch-processing program must calculate how many batches are required, check a resource budget, and decide whether a request is eligible for processing. Each computation uses operators. A correct formula can produce the wrong result if its operands, grouping, units, or evaluation order are misunderstood.

After this lesson, you should be able to:

- Identify operators, operands, expressions, results and side effects.
- Predict arithmetic, comparison, logical, membership, identity and integer bitwise operations.
- Distinguish true division, floor division, remainder and truncation, including negative inputs.
- Explain precedence, associativity, evaluation order and short-circuit evaluation separately.
- Trace expressions by hand, add parentheses that preserve intent, and detect incorrect formulas.
- Explain assignment and augmented assignment for numeric names.
- Develop and independently verify a small calculation and a Boolean decision predicate.

### 1.1 Readiness and study method

Recall input–process–output, dry runs and correctness reasoning from Module 01. Review [File 05 — Numeric types](05-integer-float-complex-bool-and-numeric-representations.md), [File 03 — Variables](../SC01-Interpreter-Syntax-Variables-and-Console-IO/03-variables-basic-types-and-none.md) and [File 04 — Console I/O](../SC01-Interpreter-Syntax-Variables-and-Console-IO/04-input-print-and-console-formatting.md). Computer Fundamentals already introduced binary and Boolean logic; we apply them in Python here.

Before proceeding, explain the difference between `7` and `7.0`, why `True + 1` gives `2`, and why displaying a float to two decimal places does not alter its value.

Use Python 3.12 as the instructional baseline. Record your actual interpreter and OS (`python --version` in your terminal; use `python3` or `py` if that is your established launcher). Save each numbered example separately as a UTF-8 file, such as `e01.py`, and run `python e01.py`. Do not combine intentional failure examples with successful ones. No installation, network connection, real user data, or paid resources are required.

All **Expected** outputs are learning oracles, not a claim that you have run the code. Predict first, trace, execute, compare, explain, then vary the input. Keep numbers and shift/exponent sizes small. The supplied `type`, `bin`, and `divmod` calls are inspection aids; full function and built-in coverage comes later.

## 2. Operators, operands and expressions

An operator specifies an operation. An operand is an expression supplying a value to that operation. A unary operator takes one operand; a binary operator takes two. An expression evaluates to a result, although it may also have side effects (for example, an operand might call a function that prints). A statement performs a language-level action; assignment is a statement in ordinary `=` syntax.

```text
subtotal = 4 * 125
           | | |
           | | +-- right operand: 125
           | +---- multiplication operator
           +------ left operand: 4

Expression result: 500 (int)
Assignment: bind the name subtotal to the result
```

The operator spelling alone does not determine all behavior. Python selects behavior according to operand types. `+` adds numbers but joins strings; `*` multiplies numbers but can repeat a string. Detailed custom operator implementation belongs to later object-oriented programming.

### Example 01 — Same operator, different types

```python
print(2 + 3)
print("2" + "3")
print("ab" * 3)
print(2 + 3.5)
```

**Expected:**

```text
5
23
ababab
5.5
```

Do not infer numerical addition merely because text looks numeric. Identify the types before evaluating.

## 3. Arithmetic operators

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `7 + 3` | `10` |
| `-` | Subtraction | `7 - 3` | `4` |
| `*` | Multiplication | `7 * 3` | `21` |
| `/` | True division | `7 / 2` | `3.5` |
| `//` | Floor division | `7 // 2` | `3` |
| `%` | Remainder paired with floor division | `7 % 2` | `1` |
| `**` | Exponentiation | `2 ** 3` | `8` |
| unary `+`, `-` | Positive/negative sign operation | `-7` | `-7` |

For ordinary built-in real numeric operands, mixed integer/float arithmetic generally produces a float; true division of two integers produces a float, even when the mathematical quotient is integral. Complex true division produces a complex result. Floor division and remainder are not defined for built-in complex numbers. String formatting using `%` is a separate behavior, not numeric remainder.

### Example 02 — Arithmetic and result types

```python
print(7 + 3, 7 - 3, 7 * 3)
print(8 / 2, type(8 / 2).__name__)
print(8 // 2, type(8 // 2).__name__)
print(7.0 // 2, type(7.0 // 2).__name__)
print(7 % 2, 2 ** 3)
```

**Expected:**

```text
10 4 21
4.0 float
4 int
3.0 float
1 8
```

### 3.1 Division, floor and remainder

Floor means moving toward negative infinity, not toward zero. For integers `a` and nonzero `b`, define `q = a // b` and `r = a % b`. The exact identity is `a == b * q + r`. A nonzero remainder has the sign of the divisor. If `b > 0`, then `0 <= r < b`; if `b < 0`, then `b < r <= 0`.

| a | b | Exact mathematical quotient | q | r | Reconstruction |
|---:|---:|---:|---:|---:|---|
| 7 | 3 | 7/3 | 2 | 1 | 3 × 2 + 1 = 7 |
| -7 | 3 | -7/3 | -3 | 2 | 3 × (-3) + 2 = -7 |
| 7 | -3 | -7/3 | -3 | -2 | (-3) × (-3) - 2 = 7 |
| -7 | -3 | 7/3 | 2 | -1 | (-3) × 2 - 1 = -7 |

```text
-4       -3       -2       -1        0
          ^   x    ^
          | -7/3   |
        floor    truncation toward zero
```

For large integers, do not implement floor division as `int(a / b)` or by converting through a float: that can lose precision, and truncation also disagrees with floor for negative nonintegral quotients. For float operands the corresponding arithmetic is subject to finite precision; exact reconstruction is not a general floating-point guarantee.

### Example 03 — Signed quotients and remainders

```python
print(-7 // 3, -7 % 3)
print(7 // -3, 7 % -3)
print(-7 // -3, -7 % -3)
print(int(-7 / 3))
print(3 * (-7 // 3) + (-7 % 3))
```

**Expected:**

```text
-3 2
-3 -2
2 -1
-2
-7
```

### Example 04 — Batch sizing

```python
records = 103
batch_size = 32
full_batches = records // batch_size
remaining = records % batch_size
batches_needed = (records + batch_size - 1) // batch_size
print(full_batches, remaining, batches_needed)
```

**Expected:**

```text
3 7 4
```

The ceiling formula is intended for a nonnegative integer record count and a strictly positive integer batch size. For exact multiples it must not add an unnecessary batch. A zero count requires zero batches. Do not use `records // batch_size + 1` unconditionally. Check these boundaries independently in Exercise A.

### Example 05 — Division by zero (intentional failure)

```python
print(10 / 0)
```

**Expected exception:** `ZeroDivisionError` (no successful output).

For built-in real numbers, `/`, `//` and `%` with a zero divisor fail. A program should validate a denominator or choose an explicit missing-result policy before division. Never replace a zero denominator with `1` just to suppress an error.

### Example 06 — Complex floor division (intentional failure)

```python
print((2 + 3j) // 2)
```

**Expected exception:** `TypeError` (no successful output).

### 3.2 Powers and unary signs

`**` is exponentiation; `^` is integer bitwise XOR, not exponentiation. A negative integer exponent on a nonzero integer base typically yields a float. A zero base with a negative exponent fails. Python groups powers from the right. The unary sign on the left of a power binds less tightly than the power; the right operand can begin with a unary sign.

### Example 07 — Powers and sign placement

```python
print(2 ** 3 ** 2)
print((2 ** 3) ** 2)
print(-2 ** 2)
print((-2) ** 2)
print(2 ** -2)
print(2 ^ 3)
```

**Expected:**

```text
512
64
-4
4
0.25
1
```

Do not calculate large powers or shifts from untrusted inputs. Arbitrary precision does not imply unlimited time or memory.

## 4. Comparison, equality, identity and membership

| Operator | Question |
|---|---|
| `==` / `!=` | Are values equal / unequal? |
| `<` / `<=` | Is left smaller / smaller or equal? |
| `>` / `>=` | Is left greater / greater or equal? |
| `is` / `is not` | Do the operands refer to the same object / different objects? |
| `in` / `not in` | Is the item present / absent according to the container's membership rules? |

Comparisons of the built-in scalar types used here generally produce `bool` or raise an exception for unsupported ordering. Equality is not type identity: `3 == 3.0` is true, as is `True == 1`. Do not use equality as a substitute for exact-type validation. Use `is None` to test for absence; do not use `is` for comparing ordinary numeric or string values. A comparison between two real floats may need a tolerance (File 07); avoid using approximate comparison indiscriminately in exact integer rules.

### Example 08 — Comparisons and boundaries

```python
latency_ms = 100
print(latency_ms < 100, latency_ms <= 100)
print(3 == 3.0, True == 1)
print(3 != 4, 4 >= 4)
zero = 0
print(zero is None, None is None)
```

**Expected:**

```text
False True
True True
True True
False True
```

### Example 09 — Invalid ordering (intentional failure)

```python
print("10" < 2)
```

**Expected exception:** `TypeError` (no successful output).

Numeric-looking strings are not converted automatically for mixed ordering. Built-in complex values can be tested for equality, but do not support ordinary `<`, `<=`, `>` or `>=` comparisons.

### Example 10 — Membership

```python
print("ERR" in "ERROR: timeout")
print("err" in "ERROR: timeout")
print("" in "abc")
print("WARN" not in "ERROR: timeout")
```

**Expected:**

```text
True
False
True
True
```

For strings, membership means substring presence (case-sensitive, including the empty substring), not a whole-word search. For lists and tuples, it is element membership; for dictionaries it tests keys by default; for sets it tests element membership. Detailed collection behavior follows in Files 11–18. For access rules, prefer explicit permitted values rather than substring checks: for example, `role == "admin"` instead of `"admin" in role`, which could match `"not_admin"`.

### Example 11 — Chained comparisons

```python
score = 80
print(0 <= score <= 100)
print(0 <= score < 80)
print(10 < 20 < 30)
print(10 < 20 > 30)
```

**Expected:**

```text
True
False
True
False
```

A chain tests adjacent pairs. `a < b < c` behaves like `a < b and b < c`, with the middle operand evaluated only once; later operands are skipped if an earlier comparison fails. Do not mentally group it as `(a < b) < c`. Full tracing and control-flow use are developed in Module 03.

## 5. Boolean operators

`and`, `or`, and `not` combine or negate truth tests. For Boolean operands:

| A | B | A and B | A or B |
|---|---|---|---|
| False | False | False | False |
| False | True | False | True |
| True | False | False | True |
| True | True | True | True |

`not True` is `False`, and `not False` is `True`. `not` always yields a Boolean. With general objects, `and` and `or` return an operand, not necessarily a Boolean: `x and y` returns `x` if it is falsey, otherwise `y`; `x or y` returns `x` if it is truthy, otherwise `y`. Zero, empty strings and `None` are falsey. Comprehensive truthiness is File 19.

### Example 12 — Decisions with Boolean operands

```python
has_permission = True
within_budget = False
print(has_permission and within_budget)
print(has_permission or within_budget)
print(not within_budget)
```

**Expected:**

```text
False
True
True
```

### Example 13 — Operand-returning semantics

```python
print(0 or 10)
print("ready" and 5)
print("" and 5)
print(not "False")
```

**Expected:**

```text
10
5

False
```

The third output line is empty. The nonempty string `"False"` is truthy. `or` is not a safe general missing-value replacement: `0 or 10` changes a legitimate zero. Use a deliberate missing-value rule later in File 23.

### 5.1 Short-circuit evaluation

`and` stops when the left operand is falsey; `or` stops when the left operand is truthy. This allows an inexpensive or protective check to occur before a dependent computation.

### Example 14 — Guard a denominator

```python
count = 0
print(count != 0 and 100 / count > 5)
print(count == 0 or 100 / count > 5)
count = 10
print(count != 0 and 100 / count > 5)
```

**Expected:**

```text
False
True
True
```

The first result does not mean the average is zero; it means the predicate fails. The second deliberately treats zero count as an alternative true condition. Always choose the desired policy rather than copying a guard blindly.

### Example 15 — Reversed guard (intentional failure)

```python
count = 0
print(100 / count > 5 and count != 0)
```

**Expected exception:** `ZeroDivisionError` (no successful output).

An expression must be valid when evaluated. Short-circuiting can skip a runtime error but cannot hide invalid syntax from the parser.

## 6. Assignment-related syntax

`=` binds a name to a computed value; `==` compares values. Ordinary assignment is a statement, not a general value-producing operator. Augmented assignment such as `+=` combines an operation and assignment. For a simple numeric name, `x += 3` has the same resulting numeric value as `x = x + 3`. For mutable targets and custom objects the semantics can differ: augmented assignment evaluates its target once, before the right-hand expression, and may modify an object in place. Detailed mutation and aliasing follow later.

| Syntax | Meaning for a simple integer name `x` |
|---|---|
| `x += 2` | Add and assign |
| `x -= 2` | Subtract and assign |
| `x *= 2` | Multiply and assign |
| `x /= 2` | True-divide and assign (float for int operands) |
| `x //= 2` | Floor-divide and assign |
| `x %= 2` | Remainder and assign |
| `x **= 2` | Raise to power and assign |
| `x &= 2`, `x |= 2`, `x ^= 2` | Bitwise operation and assign |
| `x <<= 2`, `x >>= 2` | Shift and assign |

`@=` is augmented matrix multiplication for supporting types; ordinary numbers do not support it. `:=` is an assignment expression, distinct from `=`; its grammar and safe application belong to Module 03.

### Example 16 — Numeric updates

```python
count = 8
previous = count
count += 2
count *= 3
print(previous, count)
count /= 2
print(count, type(count).__name__)
```

**Expected:**

```text
8 30
15.0 float
```

For exact counts, consider whether division would change the type and violate a downstream contract. Integer objects themselves are immutable.

### Example 17 — Assignment is not comparison (intentional failure)

```python
count = 8
print(count = 8)
```

**Expected exception:** `TypeError` (no successful output).

Inside a call, `count = 8` is parsed as a keyword argument, not as an assignment or comparison. `print` does not accept a keyword named `count`. Use `print(count == 8)` to display the comparison. A bare `count = 8` statement is valid; it binds the name.

## 7. Relevant bitwise operators

Bitwise operators manipulate integer bit patterns. They are useful for masks, flags and low-level data representation. Unlike `and` and `or`, `&` and `|` do not short-circuit. Avoid substituting bitwise operations for logical decisions.

Use positive integers to visualize fixed-width patterns; leading zeros in the illustration do not impose a fixed width on Python integers.

```text
A = 12 = 1100
B = 10 = 1010
A & B =  1000 = 8   both bits set
A | B =  1110 = 14  at least one bit set
A ^ B =  0110 = 6   exactly one bit set
```

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `&` | Bitwise AND | `12 & 10` | `8` |
| `\|` | Bitwise OR | `12 \| 10` | `14` |
| `^` | Bitwise XOR | `12 ^ 10` | `6` |
| `~` | Bitwise complement | `~12` | `-13` |
| `<<` | Left shift | `3 << 2` | `12` |
| `>>` | Right shift | `12 >> 2` | `3` |

For Python integers, `~x == -x - 1`. Signed integer bitwise results behave as if using two's complement with indefinitely many sign bits; the actual internal CPython representation need not be two's complement. For nonnegative integer `n`, `x << n` equals `x * 2**n` and `x >> n` equals `x // 2**n`, including negative `x`. A negative shift count raises `ValueError`. A fixed-width complement requires a mask, e.g. `(~12) & 0b1111 == 3`. Bitwise operators also have other type-specific meanings (e.g. set intersection); defer those to their own lessons. Use `not` rather than `~` for a Boolean negation; `~` on bool is deprecated starting in Python 3.12.

### Example 18 — Bit operations and shifts

```python
print(12 & 10, 12 | 10, 12 ^ 10)
print(~12, (~12) & 0b1111)
print(3 << 2, 12 >> 2, -7 >> 1)
print(bin(12 & 10))
```

**Expected:**

```text
8 14 6
-13 3
12 3 -4
0b1000
```

### Example 19 — Feature-mask inspection

```python
READ = 0b001
WRITE = 0b010
EXPORT = 0b100
flags = READ | EXPORT
print((flags & READ) != 0)
print((flags & WRITE) != 0)
flags |= WRITE
print(flags)
flags &= ~EXPORT
print(flags)
```

**Expected:**

```text
True
False
7
3
```

These flags are synthetic local state, not a production authorization mechanism. Real systems must independently enforce permission at the protected resource. A bit mask can test any requested bit with `(flags & mask) != 0` or every requested bit with `(flags & mask) == mask`; these differ for multibit masks. Define zero-mask behavior and valid bit ranges in the contract.

### Example 20 — Negative shift (intentional failure)

```python
print(3 << -1)
```

**Expected exception:** `ValueError` (no successful output).

## 8. Precedence, associativity and evaluation order

Precedence determines expression grouping when different operators occur without parentheses. Associativity determines grouping when operators of the same priority are combined. Evaluation order determines when operand expressions are actually evaluated. These concepts are related but not interchangeable.

### 8.1 Precedence reference (high to low)

| Priority | Syntax / operators | Notes |
|---:|---|---|
| 1 | Parenthesized expressions and displays | Explicit grouping; not an arithmetic operator |
| 2 | `x[i]`, `x[i:j]`, `f(...)`, `x.attr` | Subscription, slicing, calls, attributes |
| 3 | `await x` | Preview only; asynchronous code later |
| 4 | `**` | Right grouping; unary sign asymmetry |
| 5 | unary `+`, `-`, `~` | Unary numeric operations |
| 6 | `*`, `@`, `/`, `//`, `%` | Multiplicative group; `@` preview |
| 7 | `+`, `-` | Additive group |
| 8 | `<<`, `>>` | Shifts |
| 9 | `&` | Bitwise AND |
| 10 | `^` | Bitwise XOR |
| 11 | `\|` | Bitwise OR |
| 12 | `<`, `<=`, `>`, `>=`, `==`, `!=`, `in`, `not in`, `is`, `is not` | Comparisons, membership and identity share priority and can chain |
| 13 | `not` | Logical negation |
| 14 | `and` | Logical conjunction |
| 15 | `or` | Logical disjunction |
| 16 | `x if condition else y` | Conditional expression; right grouping, preview |
| 17 | `lambda` | Anonymous function, preview |
| 18 | `:=` | Assignment expression, preview; syntax restrictions apply |

Most binary groups associate left to right, except exponentiation and conditional expressions, which group right to left. Comparisons have their special chaining behavior. Ordinary assignment `=` and augmented assignments are statements and therefore are not entries in this expression precedence table. Parentheses are recommended when they clarify intent, not just to satisfy a memorized table. The listed advanced syntax is a reference, not a requirement to implement it now.

### Example 21 — Required precedence dry runs

```python
print(2 + 3 * 4)
print((2 + 3) * 4)
print(-7 // 3)
print(-7 % 3)
print(2 ** 3 ** 2)
```

**Expected:**

```text
14
20
-3
2
512
```

```text
2 + 3 * 4                  2 ** 3 ** 2
       +                         **
      / \                       /  \
     2   *                     2    **
        / \                        / \
       3   4                      3   2
     2 + 12 = 14               2 ** 9 = 512
```

These are conceptual expression trees, not a promise about the interpreter's actual memory or optimization. The language's grouping and observable behavior matter; implementations may optimize constant calculations.

### Example 22 — Same priority: left grouping

```python
print(20 - 5 - 3)
print(20 - (5 - 3))
print(24 / 4 * 2)
print(24 / (4 * 2))
```

**Expected:**

```text
12
18
12.0
3.0
```

Multiplication does not have higher precedence than division. Operators in the same multiplicative group generally group left to right. Subtraction is not mathematically associative, so changing grouping changes results.

### Example 23 — Logical and bitwise precedence

```python
print(True or False and False)
print((True or False) and False)
print(not 3 == 4)
print(1 << 2 + 1)
print(4 & 1 == 0)
```

**Expected:**

```text
True
False
True
8
True
```

The last expression means `(4 & 1) == 0`. Prefer the explicit version. `not a == b` means `not (a == b)`; for simple inequality, `a != b` is clearer. Membership `not in` and identity `is not` are two-word operators, not separate independent negations.

### 8.2 Observable evaluation order

For ordinary expression operands, Python evaluates from left to right; grouping determines how the resulting values combine. Short-circuit logic, comparison chains and conditional expressions can skip parts. A function call can produce an observable side effect, so evaluation order is not simply the order in which arithmetic nodes are combined. In an ordinary assignment the right-hand side is evaluated before the target assignment. Augmented assignment evaluates its target before the right-hand expression, as discussed in Section 6.

### Example 24 — Observe operand evaluation

```python
print("A") or print("B")
print("C") and print("D")
```

**Expected:**

```text
A
B
C
```

`print()` returns `None`, which is falsey. The first `or` evaluates both calls, while the `and` skips `D`. This is a diagnostic example; do not use Boolean operators to sequence ordinary printing in professional code.

### Example 25 — Grouping versus call order (preview)

```python
def mark(label, value):
    print(label)
    return value

result = mark("A", 2) ** mark("B", 3) ** mark("C", 2)
print(result)
```

**Expected:**

```text
A
B
C
512
```

Treat `def` as a supplied diagnostic tool: the function prints a label and returns a number. The calls occur A, B, C, yet the power expression groups as `2 ** (3 ** 2)`. Function design belongs to Module 04.

### Example 26 — Middle operand evaluated once (preview)

```python
def middle():
    print("middle")
    return 5

print(0 < middle() < 10)
print(10 < middle() < (1 / 0))
```

**Expected:**

```text
middle
True
middle
False
```

The second chain fails at `10 < 5`; the last operand is skipped. A chain is not a general way to compare all possible pairs.

## 9. Guided practical implementation — synthetic batch admission report

**Problem:** A local experiment processes records in equal-capacity batches. Estimate the number of batches and cost in integer accounting units (not real billing), then decide if the experiment meets a budget and has the required permission. Use integer units to avoid mixing this lesson with decimal rounding rules.

**Input contract:** `records` is an exact `int` in 0–1000; `batch_size` is an exact `int` in 1–100; `cost_per_batch` and `budget` are exact nonnegative `int` values up to 1000 and 100000 respectively; `authorized` is exactly `bool`. The guided program uses trusted, fixed values satisfying this contract. Reject Boolean values as counts. The formula is not defined for invalid contract inputs; do not run arbitrary large or negative values through it as if valid.

**Output:** full batches, leftover records, required batches, cost, and `allowed`. Policy: allow iff `authorized` and `cost <= budget`. Equality at the budget is permitted. Zero records are allowed when authorized and budget covers zero. This is a local teaching model, not a security gate or spending authorization.

### 9.1 Design before coding

```text
Inputs --> contract check --> quotient/remainder --> ceiling batches
                                                   |
                     permission + budget <--- cost calculation
                                |
                            report decision
```

The supplied script assumes the contract is satisfied; the contract check is an explicit design boundary, not implemented rejection. Module 03 and later error-handling lessons teach enforcement. Work out the following oracle before running.

| Quantity | Derivation for 103 records, capacity 32, cost 7, budget 28 |
|---|---|
| Full batches | 103 = 3 × 32 + 7, so 3 |
| Leftover | 7 |
| Required batches | 4 |
| Cost | 4 × 7 = 28 |
| Permission | True |
| Allowed | True, cost equals budget |

### Example 27 — Guided script

```python
records = 103
batch_size = 32
cost_per_batch = 7
budget = 28
authorized = True

full_batches = records // batch_size
leftover = records % batch_size
batches = (records + batch_size - 1) // batch_size
cost = batches * cost_per_batch
allowed = authorized and (cost <= budget)

print(full_batches, leftover, batches, cost, allowed)
```

**Expected:**

```text
3 7 4 28 True
```

### 9.2 Guided boundary and negative tests

Change only the inputs and predict the five output fields. All ordinary cases use the same script. For the invalid zero-capacity case, test only in a disposable local script; observe the uncontrolled exception as a known limitation, not a correct validation implementation.

| Records | Capacity | Cost/batch | Budget | Authorized | Expected output |
|---:|---:|---:|---:|---|---|
| 96 | 32 | 7 | 21 | True | `3 0 3 21 True` |
| 0 | 32 | 7 | 0 | True | `0 0 0 0 True` |
| 1 | 32 | 7 | 6 | True | `0 1 1 7 False` |
| 103 | 32 | 7 | 27 | True | `3 7 4 28 False` |
| 103 | 32 | 7 | 100 | False | `3 7 4 28 False` |
| 1000 | 1 | 1000 | 100000 | True | `1000 0 1000 1000000 False` |
| 1 | 0 | 7 | 10 | True | `ZeroDivisionError` (invalid input) |

A count of `True`, negative counts, or a capacity of `32.0` violate the contract even if arithmetic produces a result. Do not claim enforcement just because a contract is documented. Explain where validation must occur and why input conversion by itself does not suffice.

### 9.3 Independent guided variation (no AI)

Change the policy: add a nonnegative fixed setup cost **only if at least one batch is required**, and require a nonnegative budget. First design the logic with pseudocode; then use the supplied idea `setup_cost * (batches > 0)` only if you can explain the deliberate Boolean-to-integer arithmetic, or prefer a conditional expression preview `setup_cost if batches > 0 else 0`. Select one, state the contract, and implement independently. Test zero records, exact budget and just-below-budget. With 0 records, capacity 32, per-batch 7 and setup 5, expected cost is 0; with 32 records the cost is 12. Do not alter the original guided script before preserving its baseline outputs.

## 10. Independent programming exercises

Do not use AI-generated solutions or copy the guided formula without being able to derive it. Use fresh scripts and write expected outputs before implementation. The tables provide public acceptance cases, not exhaustive oracles. Add at least one unseen case per exercise. For now use fixed synthetic inputs; full interactive validation, functions and automated test frameworks come later. Preserve the exact output order for comparison. No complete solution is provided.

### Exercise A — Integer pagination report

**Task:** Given a nonnegative exact integer `items` (0–1000) and a positive exact integer `page_size` (1–100), display the number of complete pages, remaining items and total required pages, separated by spaces. Derive the ceiling expression from quotient and remainder. Predict invalid size behavior separately; do not claim robust rejection unless implemented and demonstrated.

| Items | Page size | Expected |
|---:|---:|---|
| 0 | 10 | `0 0 0` |
| 1 | 10 | `0 1 1` |
| 10 | 10 | `1 0 1` |
| 11 | 10 | `1 1 2` |
| 1000 | 3 | `333 1 334` |
| 5 | 0 | `ZeroDivisionError` (out of contract, diagnostic only) |

**Acceptance:** All valid cases pass; reconstruction and remainder range are explained; zero divisor is identified as invalid; explain why a float conversion is unnecessary.

### Exercise B — Risk-review predicate

**Task:** Given `amount` and `limit` as nonnegative exact integers in synthetic units (0–10000), and `flagged` and `verified` as Boolean flags, print `True` if the amount exceeds the limit OR the transaction is flagged, provided verification is true. Otherwise print `False`. Parenthesize the policy explicitly. This is an illustrative review rule, not a real risk decision or eligibility system.

| Amount | Limit | Flagged | Verified | Expected |
|---:|---:|---|---|---|
| 100 | 100 | False | True | `False` |
| 101 | 100 | False | True | `True` |
| 100 | 100 | True | True | `True` |
| 101 | 100 | False | False | `False` |
| 100 | 100 | True | False | `False` |
| 0 | 0 | False | False | `False` |

**Acceptance:** All six cases pass, especially unverified over-limit transactions; give a counterexample for the incorrect grouping `over_limit or flagged and verified`. Explain the distinction between a Boolean result and an actual business action.

### Exercise C — Local feature flags

**Task:** Given an integer mask `flags` in 0–7, display whether all requested bits in `0b011` are set, then display the integer mask after clearing the third bit (`0b100`). Use bitwise operations, do not mutate the original name until you have recorded the first result. Treat zero request mask as a separate contract question (here the requested mask is fixed and nonzero).

| Flags | Expected output |
|---:|---|
| 0 | `False 0` |
| 1 | `False 1` |
| 2 | `False 2` |
| 3 | `True 3` |
| 4 | `False 0` |
| 7 | `True 3` |

**Acceptance:** Explain any-bit versus all-bit checks, why parentheses help, and why `and` cannot replace bitwise `&`. The operation is limited to local synthetic flags.

## 11. Debugging workflow and common mistakes

1. Restate the requirement, including units, allowed types, equality boundaries and missing data policy.
2. Locate operators and operands; annotate types.
3. Parenthesize according to actual Python precedence. Draw a small tree or split into intermediate names.
4. Predict intermediate values, including negative division and Boolean guards.
5. Run a minimal reproduction; compare exact integer results and expected exception classes.
6. Fix the smallest relevant expression. Add regression cases at equality and invalid-input boundaries. Do not weaken tests to make them pass.
7. Record the cause, observed evidence and remaining limitations.

| Mistake | Consequence | Correction principle |
|---|---|---|
| `price + quantity * tax` when tax applies to subtotal | Wrong formula and units | Define subtotal and tax separately |
| `int(-7 / 3)` for floor | -2 rather than -3 | Use `//` for exact integer floor |
| `2 ^ 3` for powers | XOR result 1 | Use `**` |
| `x is 100` for value equality | Identity is not value equality | Use `==` |
| `a or b and c` when c must always hold | a can bypass c | Write `(a or b) and c` |
| `denom and numerator / denom` for average | May return zero rather than a meaningful average | Define an explicit missing-result policy |
| `0 or default` | Valid zero replaced | Distinguish missing from falsey |
| `flags and mask` | Returns an operand, not a bit check | Use `flags & mask` and a comparison |
| Changing a test after a failure without checking the requirement | Conceals a potential bug | Establish independent expected results |

For production code, prefer named intermediate values and explicit units over clever expressions. Guard expensive operations, constrain untrusted numeric inputs, and never use `eval()` to calculate user-supplied expressions. No personal data, secrets or real billing systems should be involved in this lab. Performance depends on type and operand magnitude; no fixed cost or benchmark is asserted here.

## 12. Industry relevance and curriculum boundaries

- **Software engineering:** pagination, thresholds and consistent validation predicates.
- **Data engineering:** partition sizing, remainder accounting and filter expressions.
- **ML engineering:** batch sizing, feature checks and metric denominators. NumPy arrays and tensors have different operator overloads and truth rules; do not assume scalar `and` works elementwise. Tensor operations are taught later.
- **AI infrastructure:** resource-budget checks and flags; real systems need unit-safe accounting, concurrency controls and reliable enforcement beyond a Boolean calculation.
- **Backend systems:** authorization predicates must enforce the correct grouping and cannot treat a local toy flag as proof of authorization.

Floating-point equality, tolerances and rounding are File 07; Decimal/Fraction and monetary policy are File 08. Full collection operations, conversion and truthiness, mutability and object identity follow in Files 09–23. Module 03 develops conditionals, chains, short-circuiting, assignment expressions and loops in detail. Module 04 develops functions. Do not advance to complex vectorized operations before mastering scalar expressions.

## 13. Knowledge check and mastery gate

Answer without running Python first, then verify in a separate script. Explain the mechanism, not just the result.

1. What are the operands of `2 + 3 * 4`? Draw the expression tree and distinguish the root operation from the nested one.
2. Why do `7 / 2`, `7 // 2`, `-7 // 2` and `int(-7 / 2)` produce different results and/or types?
3. Derive the remainder for `-13 % 5` and reconstruct the dividend.
4. Explain `2 ** 3 ** 2` versus `(2 ** 3) ** 2` and `-2 ** 2` versus `(-2) ** 2`.
5. What is wrong with using `^` for exponentiation?
6. Explain why `not "False"` produces its result, and why `0 or 50` may be a domain bug.
7. For a zero count, compare `count != 0 and 10 / count > 2` with its reversed operand order.
8. Is `0 <= x <= 10` equivalent to `(0 <= x) <= 10`? Give a counterexample.
9. Why does `True == 1` not make `True` a valid integer count in a strict data contract?
10. Explain why `x += 1` is not a universal textual replacement for `x = x + 1` for every possible target.
11. Given `flags = 5`, calculate `flags & 3`, `flags | 2`, and `flags & ~4`. Explain any-bit and all-bit checks.
12. Can grouping and operand evaluation order differ? Explain Example 25 without looking at its output.

**Proposed lesson mastery gate:** Independently answer at least 10 of the 12 questions correctly with reasoning, pass every valid public case in Exercises A–C plus one independently derived unseen case each, identify the invalid-input contract gaps, and correctly repair a precedence bug and a reversed guard. Correct all remaining misunderstandings before advancing. This is a local learning target, not a substitute for the module's approved completion gate.

### Evidence to retain

| Field | Record |
|---|---|
| Environment | Actual Python version, platform, script name |
| Requirement | Inputs, types, units, boundary policy |
| Prediction | Hand trace and expected output/exception |
| Observation | Actual stdout and error class; note unexpected differences |
| Correction | Minimal change and why it fixes the requirement |
| Regression | Original case, boundary case, unseen case |
| Independence | What you wrote and explained without AI |

If AI assistance is used after the manual attempt, inspect every proposed change, rerun your independent cases, and be able to reimplement the solution without assistance. Do not accept a changed expected output without a requirement-based justification. Do not record a test as passed unless you observed it pass.

## 14. Next lesson

[07 — Floating-point precision, rounding and isclose](07-floating-point-precision-rounding-and-isclose.md) examines numerical approximation and comparison policy. Its path is scheduled in the original tree; the target may not yet exist. Before moving on, you must be able to explain the difference between an exact integer calculation and a finite-precision floating-point result, as well as the grouping and evaluation order of the expression that produced it.
