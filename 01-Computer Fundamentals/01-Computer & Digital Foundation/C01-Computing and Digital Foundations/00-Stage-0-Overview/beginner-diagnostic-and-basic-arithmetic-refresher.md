# Beginner Diagnostic and Basic Arithmetic Refresher

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `00-Stage-0-Overview/`  
**File:** `beginner-diagnostic-and-basic-arithmetic-refresher.md`  
**Version:** 1.0  
**Study sequence:** Session B, after the orientation and readiness declaration

## 1. Introduction and purpose

Arithmetic is the study and use of basic numerical operations. Engineers use it to count objects, estimate resources, compare measurements, interpret percentages and calculate rates. Before learning how computers represent numbers internally, you need to be comfortable reasoning about numbers on paper.

For example, if you copy several files, you can estimate their combined size. If a data transfer completes in a known amount of time, you can calculate its average rate. If a monitoring dashboard shows a rising error percentage, you can distinguish the change in percentage points from the relative increase. These are foundational engineering skills, not advanced mathematics.

This file serves two purposes: diagnose your current understanding and provide targeted practice to address gaps. It is not an entrance examination that excludes beginners. A low first score identifies what to study; a high first score does not remove the requirement for a fresh independent assessment.

### 1.1 Prerequisites and materials

- Ability to read numbers, or access to suitable learning accommodations.
- Paper and pencil, an offline note-taking tool, or an accessible equivalent.
- An ordinary calculator for checking answers **after** attempting them independently.
- Your readiness declaration from [stage-prerequisites-and-learning-objectives.md](stage-prerequisites-and-learning-objectives.md).

No algebra, calculus, statistics, coding, terminal commands, GPU, cloud account or paid software is required. Do not install tools for this exercise. All quantities in the examples are hypothetical, unless you explicitly record a measurement from your own authorized environment.

### 1.2 Learning objectives

By the end, you should be able to independently:

1. Expand decimal numbers by place value and compare positive and negative numbers.
2. Perform addition, subtraction, multiplication and division, and explain why division by zero is undefined in ordinary arithmetic.
3. Evaluate numerical expressions using the correct order of operations.
4. Convert simple fractions, decimals and percentages; distinguish percentage points from relative percentage change.
5. Interpret ratios, calculate unit rates and retain units throughout a calculation.
6. Calculate powers of two and ten, including zero powers for nonzero bases; explain the introductory relationship between binary digits and powers of two.
7. Convert bits and bytes, decimal and binary data units, and milliseconds and seconds; estimate and check the plausibility of results.

### 1.3 Study method and scope

Use this sequence:

```text
Baseline diagnostic (no calculator)
              ↓
Identify incorrect or uncertain concepts
              ↓
Study explanations and guided examples
              ↓
Independent practice → correction and remediation
              ↓
Fresh equivalent diagnostic (no calculator first)
              ↓
Score + mandatory core checks + two independent explanations
              ↓
Pass → update readiness declaration and tracker
Fail → targeted practice → another fresh equivalent retest
```

The overview roadmap budgets approximately 60–120 minutes for this session. This is flexible: take additional time if you need remediation. Detailed binary/hexadecimal conversion, signed integer representation, numeric overflow and floating-point mechanisms belong to `02-Number-Systems-and-Digital-Data-Representation/`. The later `05-Machine Learning Foundation/` discipline owns deeper mathematics. Do not attempt those topics as prerequisites for this diagnostic.

## 2. Baseline diagnostic — Form A

Attempt all 16 questions **before reading the explanations or answer keys below**. Write your working, including units. Mark questions you cannot answer as uncertain rather than guessing from the key. Attempt without a calculator first, then check your arithmetic. If you use an accommodation, record it; the objective is independent reasoning, not speed.

| # | Question | Your answer |
|---:|---|---|
| 1 | Expand 407 by decimal place value. | |
| 2 | Calculate 18 + 27. | |
| 3 | Calculate 72 − 95. | |
| 4 | Calculate 9 × 6. | |
| 5 | Calculate 84 ÷ 7. | |
| 6 | Explain why 5 ÷ 0 is not an ordinary arithmetic result. | |
| 7 | Calculate 2 + 5 × 3. | |
| 8 | Calculate (2 + 5) × 3. | |
| 9 | Convert 3/4 into decimal and percentage. | |
| 10 | What is 25% of 80? | |
| 11 | What is the percentage-point increase from 30% to 45%? | |
| 12 | Calculate 2⁵ and 2⁸. | |
| 13 | Convert 5 bytes into bits. | |
| 14 | Compare 2 kB and 2 KiB in bytes. | |
| 15 | Convert 250 ms to seconds. | |
| 16 | Calculate the average rate for 90 MB transferred in 3 seconds. | |

Use one point per question. Where multiple answers are requested, all parts must be correct for the point. Numerical equivalents are acceptable; answers to quantities must include correct units. For questions 6 and 11, the explanation or type of change must be correct. The baseline score is for diagnosis, not the final gate. The answer key is in section 6.1.

## 3. Foundational concepts and guided examples

### 3.1 Place value, decimal notation and signed numbers

A **digit** is an individual symbol used to represent a number. In the decimal system, the digits are 0 through 9. A digit's position determines its contribution to the whole number. Each position to the left of the ones position is worth ten times as much as the position immediately to its right.

| Thousands | Hundreds | Tens | Ones | Decimal point | Tenths | Hundredths |
|---:|---:|---:|---:|:---:|---:|---:|
| 1,000 | 100 | 10 | 1 | . | 0.1 | 0.01 |
| 0 | 3 | 0 | 5 | . | 2 | 4 |

The second row represents `305.24`, or `3 × 100 + 0 × 10 + 5 × 1 + 2 × 0.1 + 4 × 0.01`. Zero is significant as a placeholder: 305 is different from 35. The decimal point separates whole-number positions from fractional positions.

**Signed numbers.** A positive number is greater than zero; a negative number is less than zero. Zero is neither positive nor negative. Integers are whole numbers with no fractional part, including negative whole numbers and zero.

```text
Smaller ←  -4   -3   -2   -1    0    1    2    3    4  → Larger
```

The number −2 is smaller than 1 and larger than −4. A negative quantity can represent a decrease relative to a baseline. For example, a storage change of −5 MB means 5 MB less than the previous measurement, not a physically negative amount of storage.

**Guided example 1:** Expand 604. The hundreds digit is 6, the tens digit is 0 and the ones digit is 4. Therefore `604 = 6 × 100 + 0 × 10 + 4`.

**Guided example 2:** Compare −6 and −2. On the number line, −6 is farther left. Therefore −6 is smaller than −2, despite 6 being larger than 2.

**Engineering connection:** Accurate reading of decimal positions is essential for interpreting file sizes, resource measurements and configuration values. Signed changes are useful for comparing measurements over time. The actual machine encoding of signed numbers is a later topic.

### 3.2 The four arithmetic operations

| Operation | Symbol | Meaning | Example |
|---|---|---|---|
| Addition | + | Combine quantities | 6 + 4 = 10 |
| Subtraction | − | Determine the difference or remove a quantity | 6 − 4 = 2 |
| Multiplication | × | For whole-number counts, combine equal groups | 4 × 3 = 12 |
| Division | ÷ or / | Split into equal groups or find how many groups fit | 12 ÷ 3 = 4 |

The result of addition is a sum; subtraction gives a difference; multiplication gives a product; division gives a quotient. Addition and multiplication can be checked by exchanging their operands; subtraction and division generally cannot. For example, 8 − 3 is not the same as 3 − 8.

When subtracting a positive number, move left on the number line. Subtracting a negative number reverses that direction: `4 − (−2) = 6`. For multiplication and division of nonzero signed numbers, equal signs produce a positive result and different signs produce a negative result. For example, `−3 × 4 = −12` and `−12 ÷ (−3) = 4`.

**Why division by zero is undefined:** Division reverses multiplication. If `12 ÷ 3 = 4`, then `3 × 4 = 12`. If `5 ÷ 0` had an ordinary numerical answer, multiplying it by zero would have to give 5. Every ordinary number multiplied by zero gives zero, so no such answer exists. For `0 ÷ 0`, every number multiplied by zero gives zero, so there is no unique quotient. Neither case defines an ordinary arithmetic result. By contrast, `0 ÷ 5 = 0` is valid.

**Guided example 1:** Twelve files each contain 4 MB of data. Their combined logical data size is `12 × 4 MB = 48 MB`. This ignores filesystem allocation and other overhead; it does not promise that exactly 48 MB of physical disk space will be used.

**Guided example 2:** A 60 MB collection is split into 5 equally sized parts. Each part is `60 MB ÷ 5 = 12 MB`. Check: `5 × 12 MB = 60 MB`. If there are no parts (zero), this division is undefined, not 0 MB per part.

**Quick inverse check:** If `27 + 15 = 42`, then `42 − 15 = 27`. If `8 × 7 = 56`, then `56 ÷ 7 = 8`. Use these checks to catch calculation errors.

### 3.3 Order of operations

An expression is a collection of numbers, operation symbols and possibly grouping symbols. The order of operations gives an unambiguous way to evaluate standard expressions such as `2 + 3 × 4`.

1. Evaluate grouped expressions (such as parentheses) from the innermost group outward.
2. Evaluate powers (exponents).
3. Perform multiplication and division in their order from left to right.
4. Perform addition and subtraction in their order from left to right.

Do not interpret a mnemonic such as BODMAS as a rule that division always comes before multiplication or that addition always comes before subtraction. Operations at the same precedence level in these pairs are evaluated from left to right.

**Guided example 1:** `2 + 3 × 4 = 2 + 12 = 14`. But `(2 + 3) × 4 = 5 × 4 = 20`. The parentheses change the grouping and hence the result.

**Guided example 2:** `24 ÷ 4 × 2 = 6 × 2 = 12`. Do not multiply 4 by 2 first. Similarly, `10 − 3 + 2 = 7 + 2 = 9`.

**Power preview:** `3 + 2³ × 2 = 3 + 8 × 2 = 19`. Section 3.6 explains powers. Explicit parentheses can help you document your intended calculation.

**Engineering connection:** A service produces 3 reports of 4 MB each plus one fixed 2 MB index. The total is `2 + 3 × 4 = 14 MB`, not `(2 + 3) × 4`. Later, when you write programs, learn the particular language's operator rules; mathematical notation is not necessarily valid programming syntax.

### 3.4 Fractions, decimals and percentages

A **fraction** describes a quotient or part of a whole. In `3/4`, the numerator (3) counts parts and the denominator (4) identifies how many equal parts make up one whole. The denominator must be nonzero. When comparing fractions of physical quantities, ensure that the wholes being compared are appropriate.

```text
One whole divided into four equal parts:
[filled][filled][filled][empty]
             3 of 4 = 3/4 = 0.75 = 75%
```

A **decimal** is a way of writing a number using decimal place values. A **percentage** expresses a quantity relative to 100. The symbol `%` means per hundred. These can be different notations for the same number.

| Conversion | Method | Example |
|---|---|---|
| Fraction to decimal | Divide numerator by denominator | 1/4 = 0.25 |
| Decimal to percentage | Multiply numerical value by 100 and append % | 0.25 = 25% |
| Percentage to decimal | Divide numerical percentage by 100 | 25% = 0.25 |
| Percentage to fraction | Write the percentage over 100 and simplify | 25/100 = 1/4 |
| Percentage of a quantity | Multiply the quantity by the decimal proportion | 25% of 60 MB = 15 MB |

Not all fractions have a terminating decimal. For example, 1/3 has a repeating decimal expansion; 0.33 is only an approximation. Keep the exact fraction when possible, and mark rounded answers as approximate.

**Guided example 1:** One quarter of 80 records is `80 × (1/4) = 20 records`. Equivalently, `80 × 0.25 = 20`. This is 25% of the original count.

**Guided example 2:** A hypothetical utilization measurement increases from 40% to 50%. The change is `50 − 40 = 10 percentage points`. The relative percentage increase is `(50 − 40) ÷ 40 × 100% = 25%`. These describe the same change in different ways. A relative percentage change requires a nonzero original value; it is undefined when the baseline is zero.

**Engineering connection:** Dashboards often report utilization, error rates and successful request proportions. Suppose 5 out of 100 requests fail; the failure percentage is 5%, assuming the count is complete and the definition of failure is consistent. A change from 5% to 10% is an increase of 5 percentage points and a relative increase of 100%. Sample sizes and observation periods matter; percentages alone do not establish comparable system behavior.

### 3.5 Ratios, rates and units

A **ratio** compares quantities by division. For example, if 6 of 8 files have been processed, the processed-to-total ratio is `6:8 = 3:4` and the processed fraction is `6/8 = 0.75`.

A **rate** compares quantities with different units, such as bytes per second or files per minute. A **unit rate** gives the quantity per one unit of the denominator. The slash in `MB/s` means megabytes per second.

For a positive elapsed duration:

```text
Average rate = total quantity ÷ elapsed time
Quantity     = average rate × elapsed time
Elapsed time = quantity ÷ average rate   (when rate is positive)
```

The last two relationships apply to consistent quantities, units and time intervals. A constant rate assumption is necessary when using a measured rate to predict a future duration or quantity; the observed average rate itself does not imply the instantaneous rate was constant.

**Guided example 1:** A transfer completes 120 MB in 6 s. Average rate = `120 MB ÷ 6 s = 20 MB/s`. Check the result: `20 MB/s × 6 s = 120 MB`. Seconds cancel in the check.

**Guided example 2:** Estimate the transferred quantity if 10 MB/s is sustained for 3 s. `10 MB/s × 3 s = 30 MB`. This is a simplified prediction, not a measured outcome. Actual application throughput can vary due to contention, overhead and interruptions.

Do not average rates for unequal intervals without considering their durations. For example, a process handles 10 MB in 1 s and then 20 MB in 4 s. The overall average is `(10 + 20) MB ÷ (1 + 4) s = 6 MB/s`, not the simple average of 10 MB/s and 5 MB/s.

**Engineering connection:** Throughput measures how much work is completed per time interval. Latency measures the time taken for an operation. They are related in systems but are not interchangeable. This lesson teaches basic rate arithmetic only; performance measurement and troubleshooting are studied in module 17.

### 3.6 Powers of two and ten

A **power** expresses repeated multiplication for a positive integer exponent. In `2⁵`, 2 is the base and 5 is the exponent. This means multiply five factors of 2, not multiply 2 by 5.

```text
2⁵ = 2 × 2 × 2 × 2 × 2 = 32
10³ = 10 × 10 × 10 = 1,000
```

For any nonzero base, the zero power equals 1: `2⁰ = 1` and `10⁰ = 1`. One way to understand this for positive bases is to observe that moving down one exponent divides the previous power by the base: `2² = 4`, `2¹ = 2`, `2⁰ = 1`. Do not apply this rule to `0⁰`; that expression is outside the current scope.

| Exponent | Power of 2 | Power of 10 |
|---:|---:|---:|
| 0 | 1 | 1 |
| 1 | 2 | 10 |
| 2 | 4 | 100 |
| 3 | 8 | 1,000 |
| 4 | 16 | 10,000 |
| 5 | 32 | 100,000 |
| 6 | 64 | 1,000,000 |
| 7 | 128 | 10,000,000 |
| 8 | 256 | 100,000,000 |
| 9 | 512 | 1,000,000,000 |
| 10 | 1,024 | 10,000,000,000 |

The goal is to derive powers by multiplying or doubling, not to memorize the entire table.

**Guided example 1:** `2⁸ = 2⁵ × 2 × 2 × 2 = 32 × 8 = 256`. Multiplying by two at each step doubles the previous value.

**Guided example 2:** `10³ = 1,000` and `2¹⁰ = 1,024`. They are close but not equal. This distinction explains why decimal and binary data prefixes have different exact values.

**Introduction to bases and digital information:** The base of a positional number system is the number of distinct digit values available. Decimal uses ten digit values (0–9), and binary uses two (0 and 1). Decimal positional weights are powers of ten; binary positional weights are powers of two. One bit can represent one of two possible states. Two independent bits can represent four possible patterns: `00`, `01`, `10`, `11`. Eight bits have `2⁸ = 256` possible patterns. This is a count of patterns, not a claim about the numerical range of every eight-bit data type. A detailed treatment of binary and hexadecimal conversions, signed numbers and floating point is deferred to module 02.

### 3.7 Bits, bytes, time and estimation

A **unit** tells you what is measured. A numerical value without an appropriate unit may be ambiguous. The number 100 could refer to bits, bytes, seconds or milliseconds.

#### Bits and bytes

A bit is a binary digit. A byte is eight bits in modern computing. Use `B` for byte and the explicit word `bit` for bit when ambiguity is possible. In common data-rate notation, lowercase `b` in `Mb/s` denotes bits, while uppercase `B` in `MB/s` denotes bytes.

```text
1 byte = [bit][bit][bit][bit][bit][bit][bit][bit]
1 B = 8 bits
Bytes → bits: multiply by 8
Bits → bytes: divide by 8
```

Examples: 3 B = 24 bits; 40 bits = 5 B. A rate of 80 Mb/s is numerically equivalent to 10 MB/s for the same counted data, but an advertised link rate does not guarantee that application data is transferred at that speed.

#### Decimal versus binary prefixes

| Decimal unit | Exact bytes | Binary unit | Exact bytes |
|---|---:|---|---:|
| 1 kB (kilobyte) | 1,000 | 1 KiB (kibibyte) | 1,024 |
| 1 MB (megabyte) | 1,000,000 | 1 MiB (mebibyte) | 1,048,576 |
| 1 GB (gigabyte) | 1,000,000,000 | 1 GiB (gibibyte) | 1,073,741,824 |

Decimal prefixes are based on powers of ten; binary prefixes are based on powers of two. In particular, `1 kB = 10³ B` and `1 KiB = 2¹⁰ B`. Binary prefixes are not SI prefixes. Software and product labels sometimes use conventions inconsistently; check how a tool defines the unit before comparing reported values. Do not silently treat MB and MiB as identical.

#### Time units

The second (`s`) is the time unit used here. The prefix milli means one thousandth, so 1 ms = 0.001 s and 1 s = 1,000 ms. To convert milliseconds to seconds, divide by 1,000; to convert seconds to milliseconds, multiply by 1,000.

**Guided example 1:** Compare 3 kB and 3 KiB. `3 × 1,000 = 3,000 B`, whereas `3 × 1,024 = 3,072 B`. The difference is 72 B. A quick estimate predicts that both quantities are near 3,000 B, with the binary quantity slightly larger.

**Guided example 2:** Convert 750 ms to seconds: `750 ÷ 1,000 = 0.75 s`. If 15 MB is transferred in that interval, the average rate is `15 MB ÷ 0.75 s = 20 MB/s`. Check: `20 × 0.75 = 15`.

**Guided example 3:** Convert 7 B to bits: `7 × 8 = 56 bits`. Check by dividing 56 by 8. An answer of 7 bits would confuse a byte with a bit.

**Estimation and dimensional consistency:** Estimate before calculating. A transfer of about 100 MB over about 5 s should have a rate near 20 MB/s, not 20,000 MB/s. Do not add incompatible quantities such as 5 MB and 3 s. Convert compatible quantities to a common unit before combining them. For example, `1 kB + 1 KiB = 1,000 B + 1,024 B = 2,024 B`.

### 3.8 Repeatable calculation workflow

1. Identify what is given and what is requested.
2. Estimate a plausible answer and identify its unit.
3. Convert incompatible scales to consistent units (for example, milliseconds to seconds).
4. Write the expression with appropriate grouping.
5. Calculate on paper, retaining units. Use exact values where feasible.
6. Check with the inverse operation or a calculator after your own attempt.
7. Explain why the result makes sense and label assumptions or approximations.

## 4. Independent practice and integrated exercise

### 4.1 Concept-specific practice

Complete at least the three independent questions for every concept that needs remediation. For each such concept, first work through the two guided examples in its corresponding section. If the examples do not resolve the issue, use the learning resource register for the relevant arithmetic topic; then return to new exercises. The solutions are provided separately in section 6.2.

| Group | Concept | Three independent questions |
|---|---|---|
| P1 | Place value and signed numbers | a. Expand 809. b. Expand 42.36 using place values. c. Order −5, 0, 3, −1 from smallest to largest. |
| P2 | Four operations | a. Calculate 37 + 26 and 37 − 52. b. Calculate 8 × 9 and 72 ÷ 8. c. Explain why 12 ÷ 0 is undefined and contrast it with 0 ÷ 12. |
| P3 | Order of operations | a. Calculate 4 + 6 × 2. b. Calculate (4 + 6) × 2. c. Calculate 36 ÷ 6 × 3 − 2. |
| P4 | Fractions, decimals, percentages | a. Convert 3/5 into decimal and percentage. b. Calculate 15% of 200 MB. c. A rate rises from 20% to 30%; find the percentage-point and relative changes. |
| P5 | Ratios and rates | a. Simplify the ratio 12:18. b. Calculate average throughput for 84 MB in 7 s. c. At a sustained 6 MB/s, estimate the quantity transferred in 5 s. |
| P6 | Powers | a. Calculate 2⁴ and 2⁹. b. Calculate 10² and 10⁴. c. Explain 2⁰ and calculate how many patterns three independent bits can represent. |
| P7 | Units and estimation | a. Convert 6 B to bits and 96 bits to bytes. b. Convert 4 kB and 4 KiB into bytes; compare them. c. Convert 400 ms to seconds, and estimate then calculate the rate for 8 MB transferred in that time. |

### 4.2 Integrated engineering mini-exercise: file transfer readiness

Consider a fictional local application that generates eight data files, each of 250 kB, and a single 1,000 B index. Assume decimal prefixes and logical file sizes; ignore disk allocation, metadata and compression. A separate hypothetical measurement indicates that the entire collection was transferred in 2,000 ms.

Before consulting the solution:

1. Estimate the combined data size. Is it closer to 2 MB or 20 MB?
2. Calculate the exact total size in bytes, including the index.
3. Express the index size in bits.
4. Convert the measured duration to seconds and calculate average throughput in B/s and MB/s.
5. If two of the eight data files need to be checked manually, what fraction and percentage of the data files is that?
6. If a later fictional measurement indicates a manual-check proportion of 50%, how many percentage points has it increased from the original proportion? What is the relative increase?
7. Explain one reason this calculation cannot prove the application's production performance.

No command execution or actual file creation is necessary. Treat the stated duration as a supplied hypothetical input, not evidence that you personally measured it. The solution is in section 6.3.

## 5. Fresh equivalent diagnostic — Form B

Complete this test only after studying the necessary concepts and correcting Form A. Use fresh working, do not copy previous solutions, and attempt without a calculator first. Do not read the key until finished. If you have already seen this key, use a new unseen equivalent set instead.

| # | Question | Your answer |
|---:|---|---|
| 1 | Expand 508 by decimal place value. | |
| 2 | Calculate 36 + 48. | |
| 3 | Calculate 41 − 67. | |
| 4 | Calculate 7 × 8. | |
| 5 | Calculate 96 ÷ 12. | |
| 6 | Explain why 9 ÷ 0 is not an ordinary arithmetic result. | |
| 7 | Calculate 4 + 6 × 3. | |
| 8 | Calculate (4 + 6) × 3. | |
| 9 | Convert 2/5 into decimal and percentage. | |
| 10 | What is 20% of 90? | |
| 11 | What is the percentage-point increase from 35% to 60%? | |
| 12 | Calculate 2⁶ and 2⁹. | |
| 13 | Convert 9 bytes into bits. | |
| 14 | Compare 5 kB and 5 KiB in bytes. | |
| 15 | Convert 650 ms to seconds. | |
| 16 | Calculate the average rate for 144 MB transferred in 8 seconds. | |

Form B assesses the same capabilities as the original diagnostic without simply repeating the numerical inputs. The designated mandatory items are **6, 7, 8, 12, 13, 14, 15 and 16**. These test division by zero, order of operations, powers of two, bits/bytes, decimal/binary units and time/rates. All parts of these questions must be correct. This numbering is an implementation of the roadmap's named core areas, not a new threshold.

## 6. Answer keys and explanations

**Stop here if you have not yet attempted the relevant exercises.** Fold or hide this section while taking an assessment. Compare the reasoning as well as the numerical answers. Record corrections separately from the original attempt.

### 6.1 Form A — original diagnostic solutions

| # | Correct answer and reasoning | Concept group |
|---:|---|---|
| 1 | 4 × 100 + 0 × 10 + 7 = 407. | P1 |
| 2 | 18 + 27 = 45. | P2 |
| 3 | 72 − 95 = −23; 95 exceeds 72 by 23. | P1/P2 |
| 4 | 9 × 6 = 54. | P2 |
| 5 | 84 ÷ 7 = 12; 7 × 12 = 84. | P2 |
| 6 | No ordinary number multiplied by zero yields 5, so the quotient is undefined. | P2 |
| 7 | 2 + 15 = 17; multiplication first. | P3 |
| 8 | 7 × 3 = 21; parentheses first. | P3 |
| 9 | 3 ÷ 4 = 0.75 = 75%. | P4 |
| 10 | 0.25 × 80 = 20. | P4 |
| 11 | 45 − 30 = 15 percentage points. | P4 |
| 12 | 2⁵ = 32 and 2⁸ = 256. | P6 |
| 13 | 5 × 8 = 40 bits. | P7 |
| 14 | 2,000 B vs 2,048 B; 2 KiB is 48 B larger. | P7 |
| 15 | 250 ÷ 1,000 = 0.25 s. | P7 |
| 16 | 90 MB ÷ 3 s = 30 MB/s. | P5 |

### 6.2 Independent practice solutions

| Group | a | b | c |
|---|---|---|---|
| P1 | 8 × 100 + 0 × 10 + 9 | 4 × 10 + 2 + 3 × 0.1 + 6 × 0.01 | −5, −1, 0, 3 |
| P2 | 63 and −15 | 72 and 9 | No number times zero equals 12; 0 ÷ 12 = 0 because 12 × 0 = 0. |
| P3 | 4 + 12 = 16 | 10 × 2 = 20 | 6 × 3 − 2 = 16 |
| P4 | 0.6 = 60% | 0.15 × 200 = 30 MB | +10 percentage points; 10 ÷ 20 = 0.5, or +50% relative. |
| P5 | 2:3 | 12 MB/s | 30 MB, assuming the rate is sustained. |
| P6 | 16 and 512 | 100 and 10,000 | 2⁰ = 1; 2³ = 8 patterns. |
| P7 | 48 bits; 12 B | 4,000 B vs 4,096 B; difference 96 B. | 0.4 s; estimate around 20 MB/s; exact average 20 MB/s. |

### 6.3 Integrated exercise solution

1. Eight files of roughly 0.25 MB each give approximately 2 MB, with a small additional index.
2. `8 × 250 × 1,000 B + 1,000 B = 2,001,000 B` (2.001 MB).
3. `1,000 B × 8 bits/B = 8,000 bits`.
4. `2,000 ms ÷ 1,000 = 2 s`. Average throughput = `2,001,000 B ÷ 2 s = 1,000,500 B/s = 1.0005 MB/s`.
5. `2/8 = 1/4 = 0.25 = 25%`. The denominator is eight data files, not nine objects including the index.
6. `50 − 25 = 25 percentage points`. Relative increase = `25 ÷ 25 × 100% = 100%`.
7. This is a hypothetical case with one supplied duration. It cannot establish performance under production workload, varying file sizes, concurrency, protocol overhead or failure conditions. Actual measurement requires an appropriate environment, method and repeatable evidence.

### 6.4 Form B — fresh diagnostic solutions

| # | Correct answer and reasoning | Core item? |
|---:|---|---|
| 1 | 5 × 100 + 0 × 10 + 8 = 508. | No |
| 2 | 84. | No |
| 3 | −26; 67 exceeds 41 by 26. | No |
| 4 | 56. | No |
| 5 | 8; 12 × 8 = 96. | No |
| 6 | Multiplying any ordinary number by zero gives zero, not 9. The quotient is undefined. | Yes |
| 7 | 4 + 18 = 22. | Yes |
| 8 | 10 × 3 = 30. | Yes |
| 9 | 0.4 = 40%. | No |
| 10 | 0.2 × 90 = 18. | No |
| 11 | 60 − 35 = 25 percentage points. | No |
| 12 | 2⁶ = 64; 2⁹ = 512. | Yes |
| 13 | 9 × 8 = 72 bits. | Yes |
| 14 | 5,000 B vs 5,120 B; difference 120 B. | Yes |
| 15 | 650 ÷ 1,000 = 0.65 s. | Yes |
| 16 | 144 MB ÷ 8 s = 18 MB/s. | Yes |

## 7. Common mistakes and troubleshooting

| Mistake | Why it is wrong | Corrective action |
|---|---|---|
| Treating −8 as larger than −3 | Negative numbers become smaller farther left of zero. | Draw the number line and compare positions. |
| Reporting a number for division by zero | The inverse multiplication cannot uniquely produce the requested dividend. | Write the inverse multiplication test. |
| Evaluating every operation from left to right | Different precedence levels must be respected. | Group parentheses, powers and equal-precedence pairs. |
| Assuming multiplication always precedes division | Both have equal precedence. | Evaluate the pair from left to right. |
| Assuming 2⁵ = 10 | An exponent indicates repeated factors, not multiplication by the exponent. | Write five factors of two. |
| Treating 25 percentage points as 25% relative growth | The relative change depends on the original percentage. | Calculate the absolute point difference and relative change separately. |
| Confusing bytes and bits | A byte contains eight bits. | Write `8 bits/B` as a conversion factor. |
| Equating kB and KiB | The exact multipliers are different. | Write 1,000 and 1,024 before multiplying. |
| Treating 250 ms as 250 s | Milli is a factor of 1/1,000. | Convert duration first, then calculate rate. |
| Dropping units or rounding too early | A plausible number can hide a scale or dimensional error. | Retain units and exact values through the intermediate steps. |
| Reporting a prediction as a measurement | A calculation is only as reliable as its inputs and assumptions. | Explicitly label predicted, supplied, simulated or observed evidence. |

## 8. Remediation and fresh retesting

If a concept is incorrect or uncertain, identify the group from Form A's answer key. For each affected group:

1. Record the original question, your original answer, the error category and the correct reasoning.
2. Re-read the relevant part of section 3 and, where needed, consult the corresponding arithmetic or units resource from the module's authoritative learning resources register. The register is developed later in the prescribed sequence; use the explanation here first.
3. Work through at least two guided examples, explaining each step rather than copying.
4. Solve at least three new independent examples without the solution in view (use section 4.1 or new values if already attempted).
5. Explain the original misconception in one or two sentences and use an inverse calculation, estimate or units check.
6. Attempt a fresh equivalent diagnostic of 16 questions and record the first-attempt score.

If Form B has already been attempted or its answers are familiar, ask a mentor to generate another unseen equivalent form or prepare new numbers without consulting solutions until after the attempt. Preserve the assessment blueprint: one place-value question; addition, subtraction, multiplication and division; one division-by-zero explanation; two precedence questions (with and without grouping); fraction conversion, percentage of a quantity, percentage-point change; powers of two; bit/byte conversion; decimal/binary unit comparison; time conversion; average rate. Ensure every mandatory core area is included. Check that divisions have appropriate nonzero denominators except in the deliberate undefined-division question. Do not count a familiar answer key as a fresh assessment.

### 8.1 Error log template

| Attempt and question | Original answer | Error / cause | Correct reasoning | New practice evidence | Retest status |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |

Example (illustrative only): A learner answers 24 bits as 24 bytes because they forgot the factor of eight. They record `24 bits ÷ 8 bits/B = 3 B`, solve new conversions and explain the relationship before retesting.

## 9. Assessment, mastery and evidence

### 9.1 Required arithmetic completion gate

The arithmetic gate is passed only when **all** of the following are demonstrated:

- [ ] Completed the original baseline diagnostic and recorded the first-attempt results.
- [ ] Addressed identified misconceptions through targeted practice and corrections.
- [ ] Scored at least **13/16** on a fresh equivalent diagnostic.
- [ ] Answered every designated core item correctly: division by zero, both order-of-operations questions, powers of two, bit/byte conversion, decimal/binary unit comparison, time conversion and rate calculation.
- [ ] Independently explained at least two answers, including the reasoning and the units where relevant.

The roadmap specifies the 13/16 threshold and the core areas; these are learning gates, not standardized examinations. A score of 15/16 with a wrong division-by-zero answer is a fail because a required core concept is missing. A score of 13/16 with all core items correct satisfies the score and core criteria, but the two independent explanations and remediation evidence are still required.

**Independent explanation check:** Choose two different questions from the fresh form, preferably from different core areas. Without reading the answer key, state what the question asks, write the calculation or reasoning, identify the units (where applicable), and give a check or example with different values. A mentor or a later self-check against the explanation can help identify gaps. If you cannot explain an answer, practice that concept and reassess.

### 9.2 Assessment record (fill with actual results)

| Field | Learner record |
|---|---|
| Date and assessment form | |
| Baseline score out of 16 | |
| Incorrect or uncertain concept groups | |
| Remediation and practice evidence | |
| Fresh form identifier and date | |
| Fresh first-attempt score out of 16 | |
| Core items correct? List any failures. | |
| Two independently explained answers and evidence | |
| Calculator/accommodation use and when applied | |
| Gate result: Passed / Needs remediation / Not attempted | Not attempted |
| Next action or retest date | |

Do not fill this record with example results. Keep first-attempt answers and later corrections separate. Update the readiness declaration in the previous file with your actual arithmetic status, then transfer the result to `progress-tracker-and-mastery-checklist.md` when that file is available. A self-assessed pass does not imply certification, completion of the overview, or mastery of Stage 0.

## 10. Next learning action

Once the arithmetic gate is satisfied, continue in the prescribed sequence to `safe-lab-environment-and-tooling-guide.md` (Session C). The next file addresses safe practice on an authorized computer; this arithmetic lesson does not authorize shell commands, installation or system changes. If the arithmetic gate is not satisfied, complete the relevant remediation and take a fresh test before marking it passed. Continue safe reading as appropriate, but do not bypass the gate when progressing to the next module.

Later, use these skills in `02-Number-Systems-and-Digital-Data-Representation/` for number representations and numeric limits, and in `17-System-Performance-Measurement-and-Troubleshooting/` for interpreting measured system behavior. Deeper mathematics remains within its assigned discipline.
