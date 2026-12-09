# 05 — Integer, Float, Complex, Bool and Numeric Representations

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC02-Numeric-Types-Operators-and-Precision/`  
**Level:** Beginner | **Environment:** Local Python 3, standard library only

## 1. Learning objectives and prerequisites

A program that records 120 requests, measures 12.375 milliseconds of latency and records whether a service is healthy needs three different kinds of information. Although all can participate in arithmetic in Python, they have different meanings. The numeric type you choose controls which values are representable, which operations are supported and what errors may occur.

By the end of this lesson you should be able to:

- Distinguish `int`, `float`, `complex` and `bool` by meaning, syntax, behavior and representational limits.
- Read decimal, binary, octal, hexadecimal, scientific and imaginary notation.
- Explain arbitrary-precision integers, finite-precision binary floats and the two-component representation of complex numbers.
- Distinguish Python language guarantees from the internal storage details of a particular interpreter and platform.
- Predict the value and type of basic arithmetic, including mixed numeric arithmetic.
- Explain why `bool` is a subtype of `int` but a Boolean flag is usually not an acceptable count.
- Identify finite versus special floating-point values and recognize potentially lossy conversions.
- Select types and express a basic numeric data contract for counts, features, measurements and flags.
- Independently trace, implement, test and explain a small numeric program.

### 1.1 Prerequisites

Recall the Module 01 input–process–output model, expressions, dry runs and expected results. Revisit [File 03 — Variables, basic types and None](../SC01-Interpreter-Syntax-Variables-and-Console-IO/03-variables-basic-types-and-none.md) and [File 04 — Input, print and console formatting](../SC01-Interpreter-Syntax-Variables-and-Console-IO/04-input-print-and-console-formatting.md). The earlier Computer Fundamentals discipline introduced number systems, binary arithmetic and floating-point representation; this lesson applies them to Python rather than repeating digital logic or hardware design.

**Readiness check:** Predict the types of `7`, `7.0`, `"7"`, `True`, and `None`; explain why displaying two decimal places does not change the original value. If you cannot, revisit the preceding lessons.

### 1.2 Practice setup

Use Python 3.12 as the instructional baseline. Record your actual version and platform. In a terminal, run `python --version` (or the already verified `python3` or `py` launcher). Save each numbered example in a separate UTF-8 file such as `e01.py` and run it using `python e01.py`. The examples are self-contained; do not concatenate intentional failures with other scripts.

All results marked **Expected** are predictions for comparison, not evidence of your own execution. Platform-specific outputs are explicitly identified. All values are synthetic. Use bounded, small inputs; do not allocate huge integers, change interpreter resource protections or connect to real services. No packages, network access or paid compute are needed.

Study pattern: predict value and type → trace → execute → compare → explain mismatch → change one assumption → rerun.

## 2. Numbers, types and representation

A mathematical number is an abstract value. A Python object represents a value using a particular type. A literal is source-code notation for creating a value. A formatted string is a textual presentation of that value. These are separate layers.

```text
Source notation       Python object          Display text
0x2A           --->   int, value 42    --->  "42" or "0x2a"
4.2e1          --->   float, 42.0      --->  "42.00" (formatted)
42j            --->   complex, 0+42j  --->  "42j"
True           --->   bool, true      --->  "True"
```

Python groups integers, floating-point numbers and complex numbers as distinct numeric types; Booleans are a subtype of integers. All four are immutable: arithmetic produces a result rather than changing the numeric value of an existing object. A name can subsequently be rebound to that result.

| Type | Meaning | Example | Typical use | Primary limitation |
|---|---|---|---|---|
| `int` | Whole number, including negatives and zero | `42` | Counts, indexes, exact integer arithmetic | Memory, time and external range limits |
| `float` | Finite-precision real-number approximation, plus special values | `3.5` | Measurements, model metrics | Limited precision and range |
| `complex` | Real and imaginary components | `2+3j` | Signal processing, frequency-domain calculations | Two finite-precision components; no ordinary ordering |
| `bool` | Logical truth value | `True` | Status and decision flags | Arithmetic compatibility can hide domain errors |

### Example 01 — Inspect the four types

```python
print(42, type(42).__name__)
print(3.5, type(3.5).__name__)
print(2 + 3j, type(2 + 3j).__name__)
print(True, type(True).__name__)
```

**Expected:**

```text
42 int
3.5 float
(2+3j) complex
True bool
```

`type(value).__name__` retrieves the name of the type for display. Treat the attribute syntax as a supplied inspection idiom for now. Notice that a type tells you how a value behaves, but does not tell you whether the value makes business sense.

## 3. Integers (`int`)

### 3.1 Meaning and literal notation

An integer can be positive, negative or zero. It has no fractional component. Integers are suitable for values that must remain discrete and exact: number of requests, sample counts, sequence positions and bytes.

The decimal system uses powers of ten. Other number bases express the same number using different place values. For example, decimal 42 can be calculated from binary `101010` as `32 + 8 + 2`. Hexadecimal `2A` means `2 × 16 + 10`. Octal `52` means `5 × 8 + 2`.

| Base | Prefix | Digits | Example for decimal 42 |
|---|---|---|---|
| Decimal (10) | None | 0–9 | `42` |
| Binary (2) | `0b` | 0–1 | `0b101010` |
| Octal (8) | `0o` | 0–7 | `0o52` |
| Hexadecimal (16) | `0x` | 0–9, A–F | `0x2A` |

The base prefixes are case-insensitive. A minus sign is an operator applied to a literal, not part of the numeric literal itself. Underscores may separate digits for readability; a single underscore immediately following a base prefix is also allowed. They do not change the numeric value. Nonzero decimal integer literals cannot have leading zeros; use `0o` explicitly for octal. An identifier like `"0042"` is text and may need its leading zeros preserved.

### Example 02 — Equivalent integer representations

```python
print(42, 0b101010, 0o52, 0x2A)
print(1_000_000, -42, 0)
print(type(0x2A).__name__)
```

**Expected:**

```text
42 42 42 42
1000000 -42 0
int
```

### Example 03 — Convert between notation and values

```python
value = 42
print(bin(value), oct(value), hex(value))
print(int("101010", 2), int("52", 8), int("2A", 16))
print(type(hex(value)).__name__)
```

**Expected:**

```text
0b101010 0o52 0x2a
42 42 42
str
```

`bin()`, `oct()` and `hex()` return text. `int(text, base)` interprets valid text in the indicated base. Neither operation makes a different mathematical number. For user input, conversion still needs the input-size and domain checks discussed in File 04.

### Example 04 — Invalid digit for a base (intentional failure)

```python
print(int("102", 2))
```

**Expected:** `ValueError`; no normal output. Binary cannot contain the digit 2. This code is syntactically valid, but the conversion fails during execution.

### Example 05 — Invalid integer literal (intentional failure)

```python
value = 042
print(value)
```

**Expected:** `SyntaxError`; the file cannot execute. A leading zero does not make a nonzero decimal literal valid. Use `42` for decimal or `0o42` for octal (decimal 34), according to the requirement.

### 3.2 Arbitrary precision and internal storage

Python's built-in integers are not limited to a fixed signed 32-bit or 64-bit width. In ordinary integer addition, subtraction and multiplication, the result remains exact when the operation succeeds. The number of bits needed grows with the magnitude. Arbitrary precision means a variable-size representation, not unlimited physical memory or unlimited computation time.

A useful model of CPython storage is a sign and a sequence of magnitude digits, where each digit holds a group of binary bits. The exact object layout, metadata, digit size and optimizations are implementation details. If a digit holds `k` bits, its base is `B = 2**k`; a magnitude can be represented as `d0 + d1*B + d2*B**2 + ...`. This is analogous to decimal place value with a much larger base.

```text
Conceptual representation (not a physical memory diagram)
small integer:  sign | digit 0
large integer:  sign | digit 0 | digit 1 | digit 2 | ...
                         increasing place values --->
```

CPython may allocate more storage to represent larger magnitudes; object size is not simply the number of value bits divided by eight. Do not assume a Python integer occupies one CPU register or stores its entire magnitude in fixed-width two's complement.

### Example 06 — The required large-integer experiment

```python
large = 2 ** 100
print(large)
print(large + 1 - large)
print(large.bit_length())
print(type(large).__name__)
```

**Expected:**

```text
1267650600228229401496703205376
1
101
int
```

`**` means exponentiation. `bit_length()` reports the number of binary digits needed for the magnitude, excluding a sign and leading zeros; zero has bit length zero. The value `2**100` has a single 1 followed by 100 zeros in binary. Do not confuse exponent 100 with bit length 101.

### Example 07 — Inspect interpreter-specific integer storage

```python
import sys

print(sys.implementation.name)
print(sys.int_info.bits_per_digit)
print(sys.int_info.sizeof_digit)
print((0).bit_length(), (-42).bit_length())
```

**Expected on a common 64-bit CPython build:**

```text
cpython
30
4
0 6
```

The first three lines depend on the interpreter/build. The last line follows the integer method's semantics. `sizeof_digit` is not the total object size. `import sys` makes the standard library's interpreter information available; detailed imports and modules come later.

### 3.3 External fixed-width boundaries and resource safety

A system using an unsigned 8-bit field can store 0 through 255. A signed 32-bit field commonly uses −2**31 through 2**31−1. The receiving format or library defines its limits and overflow behavior; Python's unlimited integer precision does not expand those external fields. Always check the external contract before conversion or transmission. Never assume another runtime, database, tensor or file format accepts a Python integer of arbitrary magnitude.

### Example 08 — Boundary inspection (not a production validator)

```python
maximum = 255
print(maximum + 1)
print(0 <= maximum <= 255)
print(0 <= maximum + 1 <= 255)
```

**Expected:**

```text
256
True
False
```

The chained comparison checks both endpoints inclusively. File 06 explains comparisons in detail. Python produced 256 exactly, but the third line shows it does not fit the declared unsigned 8-bit range. CPython also has a configurable limit for many conversions between extremely long integer strings and integers (including non-power-of-two bases). This is separate from the arithmetic range; do not disable it to complete the lab. Bound input length and arithmetic workloads at application boundaries.

## 4. Floating-point numbers (`float`)

### 4.1 Meaning and scientific notation

Floating-point numbers are useful for measurements and numerical calculations requiring fractional values or large dynamic ranges. A decimal point or exponent notation creates a float, even when the mathematical value is a whole number. `e` means a power of ten in these literals: `3.5e2` means 350, not 3.5 multiplied by Euler's constant. The underlying representation is generally binary, not decimal.

### Example 09 — Float literals

```python
print(3.5, 7.0, .5, 5.)
print(3.5e2, 3.5e-2, 1e3)
print(type(1e3).__name__)
```

**Expected:**

```text
3.5 7.0 0.5 5.0
350.0 0.035 1000.0
float
```

### 4.2 Internal representation: a finite binary approximation

Most CPython environments use the C `double` format for `float`, commonly IEEE 754 binary64. Python does not promise that every implementation and platform stores floating-point objects in an identical 64-bit layout.

For common binary64, the floating-point payload has a sign bit, 11 exponent bits and 52 stored fraction bits. Normal numbers have 53 bits of significand precision including an implicit leading 1. This is roughly 15–17 decimal significant digits in relevant contexts, not a guarantee of 17 exact decimal digits or 17 decimal places. Subnormal numbers and special encodings follow different rules. The object itself also has implementation-specific overhead.

```text
Conceptual binary64 payload (normal finite values)
+------+----------------+----------------------------------+
| sign | exponent (11)  | fraction (52)                    |
+------+----------------+----------------------------------+
   1 bit     scale           precision information

value = sign multiplier × significand × 2**exponent
```

The exponent moves the effective binary point; the significand supplies a finite number of meaningful bits. With 3.5, the binary representation is `11.1` (2 + 1 + 1/2), which terminates. With 0.1, the binary fractional expansion repeats indefinitely; a finite representation must approximate it. A float can exactly represent some integers and binary fractions but cannot represent all integers or all decimal fractions.

### Example 10 — Inspect the actual floating-point environment

```python
import sys

print(sys.float_info.radix)
print(sys.float_info.mant_dig)
print(sys.float_info.dig)
print(sys.float_info.max_exp)
```

**Expected on common binary64:**

```text
2
53
15
1024
```

Record the actual outputs. `mant_dig` counts radix digits in the significand; `dig` describes decimal round-trip precision in the decimal-to-float-to-decimal direction under its documented conditions; `max_exp` is an exponent bound, not the largest numeric value. `sys.float_info` describes the actual environment. Do not infer payload layout solely from a single reported attribute.

### Example 11 — Exact versus approximate stored fractions

```python
print((3.5).as_integer_ratio())
print((0.1).as_integer_ratio())
print((0.625).as_integer_ratio())
```

**Expected on binary64:**

```text
(7, 2)
(3602879701896397, 36028797018963968)
(5, 8)
```

`as_integer_ratio()` returns two integers describing the exact stored finite value as numerator/denominator. This output is a pair (a tuple; detailed later). The second fraction is close to 1/10 but not equal to it. The first and third are exact binary fractions. This method is a diagnostic aid, not a recommendation to manually implement floating-point arithmetic.

### Example 12 — Distinct integers can become the same float

```python
boundary = 2 ** 53
print(boundary, boundary + 1)
print(float(boundary), float(boundary + 1))
print(float(boundary) == float(boundary + 1))
```

**Expected on binary64 with ordinary nearest rounding:**

```text
9007199254740992 9007199254740993
9007199254740992.0 9007199254740992.0
True
```

A binary64 value near this boundary cannot represent every adjacent integer. At `2**53`, the next larger representable value is `2**53 + 2`. This is why counts and large identifiers must not silently pass through floating-point storage. Python's comparison of an integer and float is not implemented by blindly converting both to float; the loss in this example is due to the explicit conversions. Detailed precision and comparison policy belongs to File 07.

### Example 13 — Display versus stored value

```python
measurement = 12.375
print(f"{measurement:.2f}")
print(measurement)
print(type(measurement).__name__)
```

**Expected:**

```text
12.38
12.375
float
```

Formatting returns text and does not change the measured value. File 04 introduced formatting; File 07 treats rounding and tolerances in depth.

### 4.3 Special values and finite-data contracts

A float may be positive infinity, negative infinity or NaN (not a number). These values can express unusual numerical results or missing/undefined computations in certain systems; they are not universally accepted data. `None` is a separate nonnumeric object. NaN is not equal to itself. Signed zero also exists on typical IEEE 754 platforms: `0.0` and `-0.0` compare equal, although their signs can matter in some numerical operations. Do not automatically replace nonfinite values with zero.

### Example 14 — Recognize special values

```python
import math

missing_numeric = float("nan")
unbounded = float("inf")
print(math.isfinite(3.5), math.isfinite(unbounded))
print(math.isnan(missing_numeric), missing_numeric == missing_numeric)
print(math.isinf(float("-inf")), math.isfinite(0.0))
print(0.0 == -0.0)
```

**Expected:**

```text
True False
True False
True True
True
```

`math.isfinite`, `math.isnan` and `math.isinf` test numerical properties; they are not full domain validators. A finite negative latency, for example, may still violate the measurement contract. Use only the supplied real numeric examples here; later lessons cover robust validation and exception handling.

### Example 15 — Large integer to float overflow (intentional failure)

```python
print(float(10 ** 400))
```

**Expected on common CPython binary64:** `OverflowError`; no normal output. The integer exponentiation is small enough for this demonstration, but the resulting integer is outside the finite float range. Do not increase the exponent to arbitrary sizes. Float overflow behavior depends on the operation: not every out-of-range float calculation raises this exception.

## 5. Complex numbers (`complex`)

### 5.1 Mathematical meaning and Python notation

A complex number has the form `a + bj`, where `a` and `b` are real-valued components and `j*j = -1`. Mathematics often writes `i`; Python uses the suffix `j` or `J` for an imaginary literal. A bare `j` is an identifier, not the imaginary unit. The expression `2+3j` adds a real integer to an imaginary literal, producing a complex object. A complex value with zero imaginary part is still a complex object.

```text
                imaginary axis
                       ^
                4      |         ● (3, 4)
                       |        /|
                       |     5 / | 4
                       |      /  |
                       +---------+----> real axis
                                 3
```

This is a mathematical diagram for `3+4j`, not an object memory layout. Python represents the real and imaginary parts as floating-point values; each has finite precision. The magnitude is the distance from the origin: the square root of `a*a + b*b`. Python can represent this kind of number directly without a separate user-defined class.

### Example 16 — Create and inspect complex values

```python
z = 2 + 3j
print(z, type(z).__name__)
print(z.real, z.imag)
print(complex(2, 3) == z)
print(type(2j).__name__, type(complex(2, 0)).__name__)
```

**Expected:**

```text
(2+3j) complex
2.0 3.0
True
complex complex
```

### Example 17 — Arithmetic, magnitude and conjugation

```python
z = 3 + 4j
print(z + (1 - 2j))
print(z * (1j))
print(abs(z))
print(z.conjugate())
print(z * z.conjugate())
```

**Expected:**

```text
(4+2j)
(-4+3j)
5.0
(3-4j)
(25+0j)
```

Multiplication by `1j` rotates this point by 90 degrees counterclockwise in the complex plane. Conjugation flips the sign of the imaginary component. The product of a number and its conjugate is mathematically the squared magnitude; actual complex arithmetic is subject to floating-point precision/range. `abs()` returns a real float for a complex number. These examples use small exactly representable components.

### Example 18 — Unsupported ordering (intentional failure)

```python
print((2 + 3j) < (3 + 4j))
```

**Expected:** `TypeError`; no normal output. Ordinary less-than/greater-than ordering is not defined for built-in complex numbers, even if both imaginary parts are zero. Equality is supported. If a domain needs to order complex values, it must explicitly define a criterion such as magnitude, not invent a natural complex ordering.

### Example 19 — Unsupported conversion (intentional failure)

```python
print(float(2 + 0j))
```

**Expected:** `TypeError`; no normal output. A zero imaginary component does not permit implicit conversion to float. Explicitly accessing `.real` is appropriate only when the application has established that dropping the imaginary component is valid. Complex floor division and remainder are also unsupported. Do not discard meaningful dimensions to satisfy a type error.

**Industry use:** Signal processing, telecommunications, frequency-domain analysis and some scientific computing use complex values. A complex number is not automatically the right representation for two unrelated business fields or a generic two-feature vector.

## 6. Boolean values (`bool`)

### 6.1 Logical meaning and numeric relationship

A Boolean represents one of two logical states: `True` or `False`. They are case-sensitive Python constants, not quoted text. A status flag, eligibility decision or validation result should be modeled as Boolean, rather than a count that happens to equal zero or one.

Python deliberately defines `bool` as a subtype of `int`. This permits Boolean values in some integer operations: `True` behaves numerically as 1 and `False` as 0. Their actual type remains `bool`; ordinary arithmetic involving them commonly returns `int`. This is a language feature, not an instruction to treat flags and counts interchangeably.

### Example 20 — Boolean arithmetic and type relationships

```python
print(True + 1, False + 1)
print(type(True + 1).__name__)
print(True == 1, False == 0)
print(isinstance(True, int), type(True) is int)
print(issubclass(bool, int))
```

**Expected:**

```text
2 1
int
True True
True False
True
```

`isinstance(value, int)` recognizes instances of `int` and its subtypes, while `type(value) is int` checks for the exact built-in type. `issubclass()` checks the class relationship. Treat these as supplied idioms; object-oriented inheritance and identity are explained later.

### Example 21 — Boolean-to-count bug

```python
submitted_count = True
print(isinstance(submitted_count, int))
print(type(submitted_count) is int)
print(submitted_count + 5)
```

**Expected:**

```text
True
False
6
```

The program accepts the flag under a broad integer check and silently calculates six. The calculation is legal Python but incorrect if the requirement says a count must be an exact built-in integer. Type compatibility is not the same as domain compatibility.

A conceptual contract for a nonnegative count is: first require `type(value) is int` if the interface accepts only exact built-in integers, then require `value >= 0`, and then check any upper bound. In an interface allowing integer subtypes, exclude Boolean explicitly and specify which subtypes are supported. This strict check intentionally rejects subclasses and third-party numeric scalar types; broader numerical interoperability requires its own policy. A Boolean feature can legitimately be encoded as 0 or 1 at an explicit, documented model boundary, but that is a different contract.

### Example 22 — Boolean conversion is not text parsing

```python
print(bool(0), bool(3.5))
print(bool(""), bool("False"))
print(type(False).__name__)
```

**Expected:**

```text
False True
False True
bool
```

`bool("False")` is true because the string is nonempty. Do not use `bool(input())` to parse a user's yes/no or true/false answer. Define accepted tokens and reject unknown tokens. Full truthiness and text conversion policies belong to File 19 and control flow belongs to Module 03.

## 7. Numeric arithmetic and type relationships

For ordinary built-in mixed arithmetic, Python commonly widens the narrower numeric operand toward the wider type: integer → float → complex. Boolean is an integer subtype and ordinarily participates as zero or one in arithmetic. This is a useful predictive model for basic addition, subtraction and multiplication, not a universal rule for every operator or custom numeric class. In particular, division and exponentiation have additional result-type rules.

| Expression | Expected value | Result type | Reason |
|---|---|---|---|
| `2 + 3` | `5` | `int` | Exact integer sum |
| `2 + 3.5` | `5.5` | `float` | Mixed real arithmetic |
| `2.5 + 3j` | `(2.5+3j)` | `complex` | Complex result |
| `True + 1` | `2` | `int` | Boolean numeric participation |
| `6 / 3` | `2.0` | `float` | True division of integers |
| `2 ** -1` | `0.5` | `float` | Negative integer exponent |
| `6 // 4` | `1` | `int` | Floor division of integers |
| `6.0 // 4` | `1.0` | `float` | Float operand |

### Example 23 — Predict mixed result types

```python
print(2 + 3, type(2 + 3).__name__)
print(2 + 3.5, type(2 + 3.5).__name__)
print(2.5 + 3j, type(2.5 + 3j).__name__)
print(True + 1, type(True + 1).__name__)
print(6 / 3, type(6 / 3).__name__)
print(2 ** -1, type(2 ** -1).__name__)
print(6 // 4, type(6 // 4).__name__)
print(6.0 // 4, type(6.0 // 4).__name__)
```

**Expected:**

```text
5 int
5.5 float
(2.5+3j) complex
2 int
2.0 float
0.5 float
1 int
1.0 float
```

### Example 24 — Explicit conversions may change meaning

```python
print(int(3.75), int(-3.75))
print(float(7), complex(7))
print(int(True), int(False))
print(7 == 7.0, type(7) is type(7.0))
```

**Expected:**

```text
3 -3
7.0 (7+0j)
1 0
True False
```

`int()` applied to a finite float truncates toward zero; it is not floor for negative values. Value equality does not imply equal type. Conversions must be deliberate and checked for loss. In particular, a count containing a fractional value should usually be rejected rather than truncated. Conversion of NaN and infinity to an integer fails; a comprehensive conversion matrix comes in File 19.

### Example 25 — Division by zero (intentional failure)

```python
print(10 / 0)
```

**Expected:** `ZeroDivisionError`; no normal output. A denominator of zero is a violation of this operation's precondition. In application code, check the domain and define what an absent or undefined result means; never silently substitute zero for an undefined ratio.

## 8. Choose types by contract, not convenience

The type decision begins with the meaning of the field. Ask whether the value is discrete, a measurement, a mathematical complex quantity or a Boolean state; then specify units, allowed range, missingness and precision. Finally verify compatibility with downstream consumers.

| Domain field | Suggested type | Example contract | Why not the alternatives? |
|---|---|---|---|
| Request count | `int` | Exact built-in int; 0–1,000,000 for this lab | Float may lose integer precision; bool is a flag |
| Latency in milliseconds | `float` | Finite and nonnegative | Integer truncation can lose fractional measurements |
| Service enabled | `bool` | Exactly True or False | Integer counts do not express the intended domain |
| Signal coefficient | `complex` | Two finite components under a declared convention | A real float loses the imaginary component |
| Account reference | `str` (not numeric) | Preserve leading zeros | Numeric conversion destroys representation |
| Money | Later: integer minor units or `Decimal` | Explicit currency, scale and rounding policy | Binary float is not a default for exact decimal accounting |
| Exact rational quantity | Later: `Fraction` if suitable | Exact numerator and nonzero denominator | Float may approximate the rational value |

Python `int` and `float` are not interchangeable with fixed-width NumPy scalars or GPU tensor dtypes. A model might use FP32, BF16 or another representation for engineering reasons, but its data and arithmetic contract must explicitly specify that choice. No tensor implementation or performance claims are needed here. File 08 will compare decimal and rational representations in detail.

## 9. Guided practical — Synthetic telemetry numeric report

**Goal:** Combine the four numeric types in a local console report; reason about the contract before implementing validation. This is a teaching script, not a production telemetry service.

### 9.1 Requirements and design

The input values are fixed synthetic literals (no real traffic or service access). A request count is an exact built-in integer between 0 and 1,000,000. A sample latency is an exact built-in float, finite and nonnegative. The readiness flag is a bool. The example complex signal coefficient has two finite components; a real telemetry report would only include such a coefficient when it is actually meaningful. In this exercise the coefficient is an independent synthetic diagnostic. The report prints the count, two-decimal latency, flag, signal magnitude, and whether each contract check passes. It deliberately does not suppress reporting on invalid data; the proposed production flow would reject invalid values before downstream calculations. The provided variants are limited to compatible scalar types. Do not pass arbitrary objects to the numerical checks.

```text
fixed synthetic input -> inspect type and range -> calculate diagnostic magnitude
                     -> report values and checks (educational only)

production boundary: receive -> validate all contracts -> accept and process OR reject
```

Pre-calculate: `120` is a count, `12.375` formats to `12.38`, `True` is a flag, and magnitude of `3+4j` is 5. The type of the count must be `int`, not merely integer-compatible.

### Example 26 — Guided report

```python
import math

request_count = 120
latency_ms = 12.375
is_ready = True
coefficient = 3 + 4j

count_ok = type(request_count) is int and 0 <= request_count <= 1_000_000
latency_ok = type(latency_ms) is float and math.isfinite(latency_ms) and latency_ms >= 0
flag_ok = type(is_ready) is bool
coefficient_ok = type(coefficient) is complex and math.isfinite(coefficient.real) and math.isfinite(coefficient.imag)

print(f"Requests: {request_count}")
print(f"Latency: {latency_ms:.2f} ms")
print(f"Ready: {is_ready}")
print(f"Signal magnitude: {abs(coefficient):.1f}")
print("Checks:", count_ok, latency_ok, flag_ok, coefficient_ok)
```

**Expected:**

```text
Requests: 120
Latency: 12.38 ms
Ready: True
Signal magnitude: 5.0
Checks: True True True True
```

The `and` idiom requires both conditions and stops evaluating later conditions when an earlier one is false. It is supplied here as a preview; File 06 and Module 03 teach it in detail. Type checks precede operations on the corresponding value. Reporting and magnitude calculation remain outside a controlled rejection path. A large finite coefficient can have a magnitude outside the finite range, so component checks alone do not guarantee a finite derived magnitude for arbitrary inputs. Keep coefficients small in this lab.

### 9.2 Dry-run table

| Expression | Type | Reasoning |
|---|---|---|
| `request_count` | int | Exact count 120 |
| `count_ok` | bool | Exact type and both bounds satisfied |
| `latency_ms` | float | Finite, fractional measurement |
| `latency_ok` | bool | Exact type, finite, nonnegative |
| `is_ready` | bool | Actual flag, not text or count |
| `coefficient` | complex | Real 3 and imaginary 4 |
| `abs(coefficient)` | float | Magnitude sqrt(9 + 16) |
| `f"{latency_ms:.2f}"` | str | Presentation only |

### 9.3 Guided failure and boundary drills

Make one change at a time to a fresh copy. Predict the entire check line before running. Restore the original after each case.

| Changed input | Expected `Checks:` values | Explanation |
|---|---|---|
| `request_count = 0` | True True True True | Valid empty count |
| `request_count = 1_000_000` | True True True True | Inclusive upper boundary |
| `request_count = 1_000_001` | False True True True | Beyond lab maximum |
| `request_count = True` | False True True True | Flag is not exact int |
| `request_count = -1` | False True True True | Negative count |
| `latency_ms = 0.0` | True True True True | Valid zero measurement |
| `latency_ms = -0.5` | True False True True | Finite but outside domain |
| `latency_ms = float("nan")` | True False True True | Not a finite observation |
| `is_ready = 1` | True True False True | Integer is not a Boolean flag |
| `coefficient = complex(3, float("inf"))` | True True True False | Nonfinite imaginary part |

For invalid latency or coefficient, the current report can still display a nonfinite result. Explain why printing a failed check is not equivalent to preventing invalid data from being used. Write pseudocode for a controlled accept/reject path without implementing `if`/exception handling before the appropriate lesson. In an independent variation, change a contract assumption to a maximum request count of 500, use counts 500 and 501, and predict the revised check line. Record what actually happens and justify any discrepancy.

## 10. Independent programming exercises (no complete solutions)

Complete these without copying the guided report or asking AI to write your solution. Use the stated contracts and known inputs. Before execution, create a handwritten or plain-text prediction table. Use small synthetic constants, type checks, basic expressions and formatted output. Full branch-based rejection is not a requirement yet.

### Exercise A — Representation inspector

Build a script with `number` assigned an integer. Print exactly three lines: `Decimal: <value>`, `Binary: <binary text>`, and `Hex: <hex text>`. Use the built-in representation functions, not hardcoded answers. Test these fixtures:

| number | Decimal | Binary | Hex |
|---:|---|---|---|
| 42 | 42 | 0b101010 | 0x2a |
| 0 | 0 | 0b0 | 0x0 |
| 255 | 255 | 0b11111111 | 0xff |
| -42 | -42 | -0b101010 | -0x2a |

Explain why the negative textual form is not an unsigned fixed-width binary encoding. Independent variation: choose a positive value under 1024 and calculate its hexadecimal form by hand before checking it.

### Exercise B — Batch-size contract inspector

The supported domain is an exact built-in integer between 1 and 1024 inclusive. Print `Accepted: True` or `Accepted: False` based on the type and range; use an exact type check before comparisons. Do not convert incoming values to int to make them pass. This script reports validity only; it does not allocate a batch or initiate any work.

| batch_size | Expected acceptance |
|---|---|
| `1` | True |
| `1024` | True |
| `0` | False |
| `1025` | False |
| `True` | False |
| `8.0` | False |
| `"8"` | False |
| `None` | False |

Explain why the final two inputs must not trigger a range-comparison exception when the type condition is false. Independent variation: change the maximum to 128 and test 128/129. Document why this is a domain-policy change, not a Python type-system change.

### Exercise C — Complex diagnostic magnitude

Given small finite complex literal `signal`, display `Real: <one decimal place>`, `Imag: <one decimal place>`, `Magnitude: <one decimal place>` on separate lines. Derive each expected magnitude by hand before using the supplied `abs()` idiom. The output should be calculated, not hardcoded. Do not convert the entire value to float or discard its imaginary component.

| signal | Real | Imag | Magnitude |
|---|---:|---:|---:|
| `3+4j` | 3.0 | 4.0 | 5.0 |
| `0j` | 0.0 | 0.0 | 0.0 |
| `-5+12j` | -5.0 | 12.0 | 13.0 |
| `8-15j` | 8.0 | -15.0 | 17.0 |

Separate negative drill: try ordering `1+1j` and `2+2j` with `<`; record the exception type and explain why sorting by magnitude would be a new domain rule. Independent variation: choose a new pair of small Pythagorean-triple components and predict the magnitude.

### Evidence to retain for every exercise

Record the actual interpreter version and OS, the input fixture, expected value and type (or error class), actual value and type, and pass/fail. Keep your own code and a brief explanation of any corrected defect. Include one independently selected variation per exercise. No real identifiers, customer data, secrets or proprietary datasets are needed.

## 11. Systematic debugging and engineering practices

A valid numeric expression can still violate requirements. A useful diagnostic sequence is:

1. Restate the domain: count, real measurement, flag or complex value; identify units, range and precision.
2. Inspect `type(value)` before assuming that its displayed value proves its type.
3. Inspect the original literal or input text; distinguish source notation from formatted output.
4. Trace each conversion or arithmetic result, including its resulting type.
5. For floats, identify whether the value is finite and whether the application needs exactness or an approximate comparison policy.
6. Check boundaries, including zero, maximum allowed values and incompatible types.
7. Fix the smallest erroneous assumption, then rerun both positive and negative tests.

| Symptom | Likely cause | Correct investigative action |
|---|---|---|
| `042` fails before execution | Invalid decimal literal | Check source notation and intended base |
| `int("102", 2)` fails | Invalid digit in input text | Check text and base contract |
| Flag silently increments a count | Bool accepted as int subtype | Check type and domain before arithmetic |
| A large ID changes after conversion | Float cannot represent all integers | Keep as int or text according to contract |
| `float(2+0j)` raises TypeError | Unsupported conversion | Decide whether component extraction is meaningful |
| NaN appears in report | Nonfinite calculation or input | Inspect origin and define rejection/missingness policy |
| Rounded display hides extra digits | Formatting differs from stored value | Inspect original value and documented precision |

Never use `eval()` to parse untrusted numeric input. Do not suppress exceptions or disable integer string limits just to obtain a passing run. Avoid arbitrary exponent sizes and huge conversions. A production pipeline must validate both input and derived output, not only the initial type. No timing or memory benchmark is claimed by the examples.

## 12. Real-world engineering applications

- Software engineering: exact counters and bounded identifiers; preserve identifier text when representation is significant.
- Data engineering: enforce schema types and ranges at ingestion, and keep missing, zero and invalid distinct.
- ML engineering: define discrete counts, finite measurement features and intentional Boolean encodings; check conversion to a tensor's dtype rather than assuming Python semantics transfer.
- AI infrastructure: model token counts as discrete quantities, latency as measurements and health signals as flags; use a documented monetary representation for billing.
- Speech and signal processing: use complex values to represent appropriate frequency-domain quantities; document real/imaginary conventions and numerical limits.

## 13. Knowledge check and mastery gate

Answer independently before executing any code:

1. What is the distinction between a value, its type, its literal and its formatted representation?
2. Why do `42`, `0b101010`, `0o52` and `0x2A` produce equal integers?
3. Why does `2**100` require 101 magnitude bits, and why is arbitrary precision not infinite memory?
4. What does `sys.int_info.bits_per_digit` report? Why is it not a Python language guarantee about object size?
5. Why is `1e3` a float? What is the difference between decimal scientific notation and the actual stored binary representation?
6. Why is 3.5 exactly representable in binary, while 0.1 is not?
7. Why can converting two adjacent large integers to float make them equal?
8. What is a complex number's magnitude for `3+4j`, and why is `<` unsupported?
9. Why does `True + 1` produce an integer, and why can `isinstance(True, int)` be unsafe for a count contract?
10. Predict the value and type of `6 / 3`, `6.0 // 4` and `2.5 + 3j`.
11. Why are `bool("False")` and parsing the word False different?
12. Why must finite-value validation and domain validation be separate, and why should a failed validation prevent production processing?

**Self-check anchors:** Q2: same place-value sum. Q3: one leading bit plus 100 zeros, resource-bounded storage. Q5: exponent notation creates float. Q6: 7/2 terminates in binary; 1/10 repeats. Q8: 5; no natural ordering provided. Q9: bool subtype, domain meaning differs. Q10: `2.0` float, `1.0` float, `(2.5+3j)` complex. Explain the remaining answers in your own words; a correct final value without reasoning is insufficient.

**Proposed lesson mastery gate:** At least 10/12 knowledge answers correct, with correct explanations of integer limits, approximate floats, bool/count distinction and validation (Q3, Q6, Q9, Q12 mandatory). All three independent programs must pass their stated cases, including negative/boundary cases. Complete the guided independent variation and all three exercise variations, retaining observed evidence and explaining differences. Demonstrate one correction and one type-selection decision without AI assistance. An AI-generated solution or successful copying alone does not establish mastery. If any mandatory item fails, revisit the corresponding section, solve a fresh case and reassess. This is a local lesson self-assessment, not a substitute for the approved module/stage completion gate.

## 14. Summary and next learning boundary

Use `int` for exact whole quantities, `float` for appropriate approximate real measurements, `complex` for real/imaginary quantities and `bool` for logical states. Representation is not the same as meaning. Understand resource limits, avoid lossy conversions at boundaries and check domain contracts even when Python permits the operation. Python's language semantics and an interpreter's implementation details must remain distinct.

Next lesson: [06 — Operators and precedence](06-operators-and-precedence.md), followed by floating-point precision, rounding and `math.isclose()`, then decimal and rational number representations. Proceed only after independently demonstrating the current objectives.
