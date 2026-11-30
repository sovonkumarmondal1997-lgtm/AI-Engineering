# Practice questions — Number Systems and Digital Data Representation

**Version:** 1.0  
**Discipline:** 01-Computer Fundamentals  
**Stage:** 01-Computer & Digital Foundation  
**Category:** C01-Computing and Digital Foundations  
**Module:** 02-Number-Systems-and-Digital-Data-Representation  
**Purpose:** Formative assessment, mathematical practice and targeted remediation before the final independent module mastery check.

## 1. How to use this question bank

This file consolidates all twelve numbered lessons. It is a practice resource, not a substitute for the guided laboratory, independent laboratory, assessed project or final module gate. Work through the relevant questions after studying each lesson, and repeat the entire bank after the project before attempting the final assessment.

- Begin with the [module guide](README.md) and [learning notes](learning-notes.md). If a prerequisite remains unclear, return to the corresponding lesson before trying more complex questions.
- Use paper, an ordinary offline calculator if needed, and a private notebook or text editor. No programming, software installation, external binary download, cloud account or administrator access is required.
- For the first attempt, hide Sections 5 and 8 (the answer keys). A Markdown heading does not enforce access control: you are responsible for not reading solutions early.
- Write the question number, input, declared representation contract, calculation steps, result with units, and a second check. An answer without the requested reasoning is incomplete.
- Save your original attempt before consulting the answers. Label corrections separately; do not replace an incorrect original attempt and report it as independently correct.
- After checking, classify every error, review the relevant lesson, and solve a genuinely new example without the answer key. If a supplied retest has already been read, change its values or ask a reviewer to choose a fresh variant.

### 1.1 Evidence and safety

All numbers, bit patterns and byte listings supplied here are synthetic educational inputs. A mathematical result is **derived**; it is not a live observation from a computer. If a local tool is actually used, record its authorized environment, actual command, exact input and actual output. Mark unavailable or unresolved information **unknown** or **pending**. Do not claim that a supplied transcript is your own observation. Follow the [laboratory safety guide](Labs/README.md): do not inspect private or unrelated files, devices or untrusted executables, do not elevate privileges, and stop if a path or command is ambiguous. Paper reasoning is sufficient for this practice bank but cannot prove live-tool competency.

### 1.2 Learning progression

| Block | Questions | Focus |
|---|---|---|
| A | 1–9 | Place value, base conversion, bits and widths |
| B | 10–19 | Digital units, unsigned/signed ranges and sign extension |
| C | 20–26 | Fixed-width arithmetic and fractional representations |
| D | 27–32 | IEEE binary32/binary64, classification, rounding and storage |
| E | 33–37 | ASCII, UTF-8 and byte order |
| F | 38–40 | Hex dumps, signature uncertainty and evidence integrity |

Difficulty grows from direct calculation to interpretation, boundary decisions and engineering reasoning. The block labels are navigation aids, not separate examinations.

## 2. Scoring and completion rules

The original bank has exactly **40 numbered questions**, each worth **one point when all requested components are correct**. There are no half points. Record the first-attempt score separately from any corrected or later attempt. A missing requested explanation, incorrect unit, unjustified representation assumption or incorrect component earns 0 for that question. Mark an unattempted/unreviewed answer as not assessed until evaluated, rather than pretending it was scored.

Suggested first-attempt target: **34/40 (85%)**. This is a formative target, not a pass certificate, not a replacement for the 0/1/2 competency scale and not the final module threshold. Even a score above 34 does not waive remediation of any missed concept. If the target is not reached, review the weak blocks and attempt fresh problems. Do not inflate a score after reading a key.

A score of 2 on a concept requires independently correct, explained and reproducibly verified performance. A score of 1 indicates partial or guided performance; 0 means absent/incorrect performance. Record these competency scores separately from the one-point practice marks.

## 3. Representation and verification contract

Use the following conventions unless a question states otherwise. They define the mathematical model, not a universal programming-language or hardware policy.

| Item | Convention |
|---|---|
| Binary and hexadecimal | Subscript 2 or 16, or a clearly declared base; hex letters A–F represent 10–15 |
| Width | A declared n-bit field retains exactly n positions; pad without changing the value when justified |
| Integers | Unsigned or two's complement as specified; do not infer signedness from the MSB alone |
| Arithmetic | Retained result is the nonnegative remainder modulo 2^n; keep exact result separate; final carry for addition, final borrow for subtraction |
| Fixed-point | Stored integer I interpreted with declared signedness; value I/2^f; resolution 2^-f |
| Floating-point | IEEE binary32 (FP32), binary64 (FP64); logical hexadecimal word unless a byte order is specified |
| Units | 1 B = 8 bits; 1 kB = 1000 B; 1 KiB = 1024 B; MB and MiB are not interchangeable |
| Text | Strict ASCII or UTF-8 as declared; count bytes separately from scalar values and visible symbols |
| Byte order | Numeric fields only; preserve byte contents and follow the specified order |
| Hex dump | Offset labels in hex when declared; byte offsets begin at zero |
| Evidence | Supplied/synthetic, derived/inferred, observed, unknown/pending |

When solving arithmetic, draw columns from bit 0 (rightmost) to bit n−1. Use a separate column for incoming carry or borrow and outgoing carry or borrow. Then independently compute the exact result in decimal and check the declared range. A carry is not a signed overflow flag.

When decoding floating-point, first identify the exponent and fraction class. Only normal numbers use an implicit leading 1. For finite normal values use `(-1)^s × (1 + F/2^p) × 2^(e−B)`; for subnormals use `(-1)^s × (F/2^p) × 2^(1−B)`. For binary32, p=23, B=127; for binary64, p=52, B=1023. Do not apply a normal-number formula to infinity or NaN.

For text, check sequence length, prefixes and scalar boundaries before claiming a valid decoding. For a signature, compare the required number of bytes at the specified offset. A matching prefix is not a complete parser or a safety guarantee.

## 4. Original scored practice bank — attempt before reading the key

The numbering, questions, lesson mappings and 40-point scoring are preserved from the module roadmap. For Question 38, the stated dump offset is hexadecimal and the ASCII interpretation applies to the byte `41`, not the offset. For Question 12, use an ideal raw rate without overhead. For Questions 20–23, use the four-bit modular model, not a claim about real runtime overflow behavior.

| # | Question | Lesson |
|---:|---|---|
| 1 | Evaluate `10110₂` using weights. | 01 |
| 2 | Evaluate `3C₁₆`; explain why G is invalid in hex. | 01 |
| 3 | Why is `10₂` not ten? Give its decimal value. | 01 |
| 4 | Convert 73 decimal to binary by repeated division and to hex. | 02 |
| 5 | Convert `B4₁₆` to binary and decimal. | 02 |
| 6 | Convert `1011011₂` to hex using padding. | 02 |
| 7 | How many patterns in 5 bits? How many bits in 3 bytes? | 03 |
| 8 | What is the minimum whole-byte space for a standalone 17-bit field? | 03 |
| 9 | Why is a machine word not always 64 bits? | 03 |
| 10 | Convert 3 MiB to B and 3 MB to B. | 04 |
| 11 | Convert 3072 B to KiB and kB. | 04 |
| 12 | At an ideal raw 120 Mbit/s, what is the rate in MB/s? | 04 |
| 13 | Derive unsigned12 range and count. | 05 |
| 14 | Minimum unsigned width to represent 1024? | 05 |
| 15 | Encode unsigned8 239; can 256 fit? | 05 |
| 16 | Decode `E1` as unsigned8 and signed8. | 06 |
| 17 | Encode −42 signed8; verify by subtracting 256 from unsigned pattern. | 06 |
| 18 | What are signed16 endpoints? Why does signed8 −128 have no positive signed8 counterpart? | 06 |
| 19 | Sign-extend signed8 `A0` to signed16. | 06 |
| 20 | 4-bit `0110+0011`: stored pattern, carry, signed overflow. | 07 |
| 21 | 4-bit `1110+0011`: stored pattern, carry, signed overflow. | 07 |
| 22 | 4-bit `0010−0101`: stored result, unsigned borrow, signed overflow. | 07 |
| 23 | 4-bit `1000−0001`: stored result, signed overflow; unsigned borrow? | 07 |
| 24 | Convert `11.011₂` to decimal and 0.375 to binary. | 08 |
| 25 | Unsigned8 f=2: step, max, decode `19` hex. | 08 |
| 26 | Signed8 f=4: decode `D8`; normalize `0.101₂`. | 08 |
| 27 | Encode +2.5 in binary32. | 09 |
| 28 | Decode `BFC00000` as binary32 using fields. | 09 |
| 29 | Decode `4008000000000000` as binary64. | 09 |
| 30 | Classify `80000000`, `00000001`, `FF800000`, `7FC00000` in binary32. | 09 |
| 31 | Nearest-even toy format with three significant bits: round 1.011₂. Why can't finite binary encode 0.1 exactly? | 09 |
| 32 | Compare bytes for 2048 raw FP32 vs FP64 elements; explain why performance is not inferred. | 09 |
| 33 | ASCII digit '7': hex byte, decimal value; contrast numeric integer 7. | 10 |
| 34 | Encode U+00A2 (cent sign) as UTF-8; decode `C3 A9`. | 10 |
| 35 | Reject `80`, `C0 AF`, `E2 82`; explain each reason. | 10 |
| 36 | Write `0x01020304` as BE and LE byte sequences. | 11 |
| 37 | Decode `00 FF` as unsigned16 BE and LE; does reversing byte order reverse bits? | 11 |
| 38 | In a dump with offset `00000010` and first byte `41`, what is that offset in decimal? What if it is ASCII? | 12 |
| 39 | Does a file beginning `89 50 4E 47 0D 0A 1A 0A` necessarily contain a valid PNG? Explain. | 12 |
| 40 | A paper-only synthetic dump and an actual terminal transcript are provided. Which supports a live-tool claim? What if a command requests administrator access? | Evidence |

### 4.1 Learner worksheet (copy for each question)

```text
Question number / date:
Lesson and concept:
Input and representation contract:
Manual steps (weights / division / bit columns / fields):
Answer and units:
Independent second check:
Assumptions or limitations:
Evidence status:
First-attempt mark (after review): Not assessed
Correction and fresh retest ID:
```

**Stop here until the independent attempt has been saved.** The following section contains worked solutions.

## 5. Worked answer key — original 40 questions

All results below are expected, derived answers to supplied questions. They do not represent learner observations or mastery evidence. Use the second check to verify the reasoning, not merely to copy the final number.

### Q01 — Lesson 01

**Expected result:** 22.

**Reasoning:** The weights of `10110` from left to right are 16, 8, 4, 2, 1. Multiply each bit by its weight: 1×16 + 0×8 + 1×4 + 1×2 + 0×1 = 22.

**Second check:** 22 = 16+4+2; setting those positions reconstructs `10110`.

**Common error:** Do not give the leftmost digit weight 2^5; five positions begin at exponent 4.

### Q02 — Lesson 01

**Expected result:** 60; G is invalid.

**Reasoning:** In base 16, C=12, so `3C` = 3×16+12 = 60. Legal digits are 0–9 and A–F (lowercase equivalents allowed); G is not among them.

**Second check:** 60÷16 gives quotient 3 remainder 12 (C).

**Common error:** Digit validity depends on the base, not on what a calculator happens to accept.

### Q03 — Lesson 01

**Expected result:** 2 decimal.

**Reasoning:** In binary, `10` = 1×2^1 + 0×2^0 = 2. Ten decimal uses `1010` in binary.

**Second check:** Two distinct weights explain why `10₂` and `10₁₀` differ.

**Common error:** Never drop the base when identical glyphs can represent different values.

### Q04 — Lesson 02

**Expected result:** `1001001₂`, `49₁₆`.

**Reasoning:** Repeatedly divide 73 by two. Record remainders in production order and read them backwards. For hex, 73÷16=4 remainder 9.

**Second check:** 64+8+1=73 and 4×16+9=73.

**Common error:** Reading the remainder column top-to-bottom produces an incorrect conversion in general.

| Dividend | Quotient | Remainder |
|---:|---:|---:|
| 73 | 36 | 1 |
| 36 | 18 | 0 |
| 18 | 9 | 0 |
| 9 | 4 | 1 |
| 4 | 2 | 0 |
| 2 | 1 | 0 |
| 1 | 0 | 1 |

### Q05 — Lesson 02

**Expected result:** `10110100₂`, 180.

**Reasoning:** B=11=`1011`; 4=`0100`. Join them into `10110100`. Decimal is 11×16+4=180.

**Second check:** 128+32+16+4=180.

**Common error:** Keep all four bits for the second hex digit; `100` alone loses the nibble boundary.

### Q06 — Lesson 02

**Expected result:** `5B₁₆`.

**Reasoning:** Pad one zero on the left: `0101 1011`. The groups are 5 and B (11).

**Second check:** 5×16+11=91; original binary is 64+16+8+2+1=91.

**Common error:** Do not pad on the right: that would multiply the value by a power of two.

### Q07 — Lesson 03

**Expected result:** 32 patterns; 24 bits.

**Reasoning:** Five independent binary positions each offer two possibilities: 2^5=32. Three bytes occupy 3×8=24 bits.

**Second check:** The five-bit unsigned codes run from 0 to 31, inclusive.

**Common error:** Pattern count is not the maximum unsigned value.

### Q08 — Lesson 03

**Expected result:** 3 B.

**Reasoning:** Two bytes provide only 16 positions; three bytes provide 24. Ceiling(17/8)=3 whole bytes. The remaining seven positions are outside the 17-bit field.

**Second check:** 2×8<17≤3×8.

**Common error:** Do not imply a schema always reserves three bytes if several fields may be packed together; this is standalone whole-byte space.

### Q09 — Lesson 03

**Expected result:** Architecture/context defines a word.

**Reasoning:** A machine word describes a quantity associated with a particular architecture, instruction set or convention. It is not universally 64 bits; a specification can use other widths or name a 16-bit word.

**Second check:** Check the declared architecture or format rather than assuming from the machine name.

**Common error:** Byte is eight bits in this module; word is contextual.

### Q10 — Lesson 04

**Expected result:** 3,145,728 B; 3,000,000 B.

**Reasoning:** 3 MiB = 3×1024×1024 = 3,145,728 B. 3 MB = 3×1000×1000 = 3,000,000 B.

**Second check:** Divide each answer by its original exact factor to recover 3. Difference is 145,728 B.

**Common error:** Do not exchange decimal and binary prefixes.

### Q11 — Lesson 04

**Expected result:** 3 KiB; 3.072 kB.

**Reasoning:** 3072÷1024=3 KiB; 3072÷1000=3.072 kB.

**Second check:** 3×1024=3072 and 3.072×1000=3072.

**Common error:** Keep kB capitalization and distinguish bytes from bits.

### Q12 — Lesson 04

**Expected result:** 15 MB/s ideal.

**Reasoning:** 120 Mbit/s = 120,000,000 bit/s. Divide by 8 bit/B to obtain 15,000,000 B/s, then divide by 1,000,000 B/MB: 15 MB/s.

**Second check:** 15 MB/s ×8 =120 Mbit/s.

**Common error:** Actual application throughput may be lower; this is not a measured rate.

### Q13 — Lesson 05

**Expected result:** 0–4095; 4096 patterns.

**Reasoning:** For unsigned n bits, maximum is 2^n−1 and count is 2^n. For n=12, 2^12=4096, so range is 0..4095.

**Second check:** All 12 ones correspond to `FFF` = 15×256+15×16+15 =4095.

**Common error:** Zero is one of the patterns.

### Q14 — Lesson 05

**Expected result:** 11 bits.

**Reasoning:** 10 bits allow 0..1023, so 1024 does not fit. 11 bits allow 0..2047; 1024 is `10000000000`.

**Second check:** 2^10=1024, so the bit at position 10 needs an eleventh position.

**Common error:** The minimum width is not the exponent alone.

### Q15 — Lesson 05

**Expected result:** `EF` = `11101111`; 256 does not fit.

**Reasoning:** 239=14×16+15, therefore E/F nibbles. Unsigned8 maximum=255. 256 needs nine bits.

**Second check:** 128+64+32+8+4+2+1=239.

**Common error:** Reject 256 before encoding; do not silently keep only the low eight bits.

### Q16 — Lesson 06

**Expected result:** 225 unsigned; −31 signed.

**Reasoning:** `E1` = 14×16+1=225. MSB is 1. Under signed8 two’s complement, 225−256=−31.

**Second check:** `11100001` has signed weight −128+64+32+1=−31.

**Common error:** Do not strip the leading sign bit as if this were sign-magnitude.

### Q17 — Lesson 06

**Expected result:** `D6` = `11010110`.

**Reasoning:** −42 fits −128..127. Encode +42 as `00101010`, invert to `11010101`, add one: `11010110` = D6.

**Second check:** 13×16+6=214; 214−256=−42.

**Common error:** Invert alone yields −43, not −42.

### Q18 — Lesson 06

**Expected result:** −32768..32767; +128 cannot fit signed8.

**Reasoning:** Signed16 uses range −2^15..2^15−1. Signed8 range is −128..127, so mathematical negation of −128 is +128, which exceeds maximum.

**Second check:** Endpoint patterns `8000` and `7FFF` decode using negative MSB and positive remainder.

**Common error:** An explicitly truncated negation may retain `80`; that does not represent +128 in signed8.

### Q19 — Lesson 06

**Expected result:** `FFA0`.

**Reasoning:** A0 is `10100000`, so the sign bit is 1. Extend by eight 1 bits: `11111111 10100000`.

**Second check:** A0 unsigned=160, signed=−96; FFA0 unsigned=65440, signed=65440−65536=−96.

**Common error:** Zero extension would produce +160; declare signedness before widening.

### Q20 — Lesson 07

**Expected result:** `1001`, carry 0, signed overflow yes.

**Reasoning:** Unsigned 6+3=9 fits 0..15. Signed4 operands also mean 6 and 3, but +9 exceeds +7. Stored 1001 is −7 signed.

**Second check:** Retained code is 9 mod 16 = 9. Same-sign positive inputs yield negative stored sign, confirming signed overflow.

**Common error:** No final carry does not imply no signed overflow.

**Column trace (least-significant bit first):**

| Bit | A | B | Incoming carry/borrow | Column total | Result bit | Outgoing carry/borrow |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 0 | 2 | 0 | 1 |
| 2 | 1 | 0 | 1 | 2 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 1 | 0 |

### Q21 — Lesson 07

**Expected result:** `0001`, carry 1, signed overflow no.

**Reasoning:** Unsigned 14+3=17; retained 1. Signed `1110` is −2, so −2+3=1, which fits −8..7.

**Second check:** 17=16+1; different-sign signed addition cannot overflow.

**Common error:** Do not interpret carry 1 as signed overflow.

**Column trace (least-significant bit first):**

| Bit | A | B | Incoming carry/borrow | Column total | Result bit | Outgoing carry/borrow |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 0 | 2 | 0 | 1 |
| 2 | 1 | 0 | 1 | 2 | 0 | 1 |
| 3 | 1 | 0 | 1 | 2 | 0 | 1 |

### Q22 — Lesson 07

**Expected result:** `1101`, borrow 1, signed overflow no.

**Reasoning:** Unsigned 2−5=−3: borrow because 2<5. Retained −3 mod 16=13. Signed operands also mean 2 and 5, so result −3 fits.

**Second check:** 13−16=−3; signed4 stored pattern has correct value.

**Common error:** Borrow indicates unsigned underflow of subtraction, not signed overflow.

**Column trace (least-significant bit first):**

| Bit | A | B | Incoming carry/borrow | Column total | Result bit | Outgoing carry/borrow |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 0 | -1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 0 | 0 | 0 |
| 2 | 0 | 1 | 0 | -1 | 1 | 1 |
| 3 | 0 | 0 | 1 | -1 | 1 | 1 |

### Q23 — Lesson 07

**Expected result:** `0111`, signed overflow yes; unsigned borrow 0.

**Reasoning:** Unsigned 8−1=7, no borrow. Signed `1000` means −8, so signed exact result −9 is below −8. Retained 0111 means +7.

**Second check:** −9 mod16=7; different-sign subtraction changes the minuend sign in the retained result.

**Common error:** Check signed minimum before assuming subtracting one is safe.

**Column trace (least-significant bit first):**

| Bit | A | B | Incoming carry/borrow | Column total | Result bit | Outgoing carry/borrow |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 0 | -1 | 1 | 1 |
| 1 | 0 | 0 | 1 | -1 | 1 | 1 |
| 2 | 0 | 0 | 1 | -1 | 1 | 1 |
| 3 | 1 | 0 | 1 | 0 | 0 | 0 |

### Q24 — Lesson 08

**Expected result:** 3.375; `0.011₂`.

**Reasoning:** `11.011₂` = 2+1+0/2+1/4+1/8=3.375. For 0.375: doubling gives 0.75→0; 1.5→1 with remainder .5; 1.0→1 with remainder 0.

**Second check:** 1/4+1/8=0.375.

**Common error:** Fractional positions have negative exponents, not positive ones.

### Q25 — Lesson 08

**Expected result:** Step 0.25; maximum 63.75; decoded 6.25.

**Reasoning:** Unsigned8 f=2 has scale 1/4. I ranges 0..255; maximum=255/4=63.75. Hex 19=1×16+9=25; value=25/4=6.25.

**Second check:** 6.25×4=25; 63.75×4=255.

**Common error:** The point is a format convention, not an extra stored bit.

### Q26 — Lesson 08

**Expected result:** −2.5; `1.01₂ × 2^-1`.

**Reasoning:** D8=13×16+8=216. Signed8 I=216−256=−40, scale 1/16, so x=−2.5. `0.101₂`=0.625; shift point right once to `1.01₂` and compensate by 2^-1.

**Second check:** −2.5×16=−40; (1+1/4)/2=0.625.

**Common error:** Decode signed integer before scaling.

### Q27 — Lesson 09

**Expected result:** `40200000`.

**Reasoning:** 2.5=`10.1₂`=`1.01₂×2^1`. Sign 0; biased exponent 1+127=128=`10000000`; fraction `01000000000000000000000` (23 bits). Concatenate as `0 | 10000000 | 01000000000000000000000` and group by four bits.

**Second check:** (1+1/4)×2=2.5; exponent is neither zero nor all ones.

**Common error:** The leading 1 is implicit for normals; it is not stored in the fraction field.

### Q28 — Lesson 09

**Expected result:** −1.5.

**Reasoning:** `BFC00000` has sign1, e=127, fraction bits `10000000000000000000000` so fraction=1/2. Value=−(1+1/2)×2^(127−127)=−1.5.

**Second check:** Re-encode −1.5 as sign1, exponent 127, first fraction bit 1 and all others 0.

**Common error:** Sign bit is not a two’s-complement weight for the entire float.

### Q29 — Lesson 09

**Expected result:** 3.

**Reasoning:** `4008000000000000` has sign0, exponent 1024 (`10000000000`), fraction first bit 1 and remaining 51 zero. Value=1.5×2^(1024−1023)=3.

**Second check:** 3=`1.1₂×2^1`; encode with bias 1023.

**Common error:** Use 11 exponent bits and bias 1023, not the FP32 layout.

### Q30 — Lesson 09

**Expected result:** −zero; smallest positive subnormal; −infinity; NaN.

**Reasoning:** In the given order: `80000000` sign1 exponent0 fraction0; `00000001` sign0 exponent0 fraction1 (value 2^-149); `FF800000` sign1 exponent255 fraction0; `7FC00000` exponent255 fraction nonzero.

**Second check:** Classify by exponent and fraction first; only apply the normal formula when exponent is 1..254.

**Common error:** NaN is not infinity; signed zero is not a negative finite nonzero number.

### Q31 — Lesson 09

**Expected result:** `1.10₂`; 0.1 repeats in binary.

**Reasoning:** With three total significant bits, adjacent values are `1.01₂`=1.25 and `1.10₂`=1.5. `1.011₂`=1.375 is exactly halfway, so choose the candidate whose final retained bit is 0: 1.10. Decimal 0.1=1/10 in lowest terms; denominator contains factor 5 and is not a power of two.

**Second check:** Both distances are 0.125. Any terminating binary fraction equals an integer divided by a power of two.

**Common error:** Do not truncate halfway cases or treat decimal display as proof of exactness.

### Q32 — Lesson 09

**Expected result:** 8192 B (8 KiB) versus 16384 B (16 KiB).

**Reasoning:** FP32 is 4 raw bytes per element, FP64 is 8. 2048×4=8192 B; 2048×8=16384 B. Divide by 1024 for KiB.

**Second check:** FP64 raw payload uses exactly twice the bytes for this same element count.

**Common error:** Exclude metadata and overhead. Compute speed depends on hardware, operation and workload; storage ratio alone proves no performance ratio.

### Q33 — Lesson 10

**Expected result:** `37` hex = 55 decimal; numeric 7 = `07` unsigned8.

**Reasoning:** ASCII digit characters start at `30` for digit 0. The digit 7 is `30`+7=`37`, or 3×16+7=55. Numeric unsigned8 7 is `00000111`=`07`.

**Second check:** 55 = 48+7, which is the ASCII digit offset.

**Common error:** Text bytes encode symbols; an integer representation encodes a number.

### Q34 — Lesson 10

**Expected result:** `C2 A2`; U+00E9.

**Reasoning:** U+00A2 =162, within the two-byte range. Write its 11-bit payload `00010100010`; split 5+6 into `00010` and `100010`; add prefixes 110 and 10 → `11000010 10100010`. For C3 A9, strip prefixes: `00011 101001` = 3×64+41=233=E9.

**Second check:** Re-encode U+00E9 with the same 5+6 rule to reproduce C3 A9.

**Common error:** A prefix is not a payload bit; use the shortest permitted encoding.

### Q35 — Lesson 10

**Expected result:** All three invalid.

**Reasoning:** `80` is a lone continuation byte; `C0 AF` is an overlong attempted encoding of U+002F (should be one byte 2F); `E2 82` begins a three-byte sequence but has only two bytes.

**Second check:** Check lead class, continuation count and shortest-form range before accepting a scalar.

**Common error:** Do not silently invent missing bytes or accept malformed input just because a permissive display replaces it.

### Q36 — Lesson 11

**Expected result:** BE `01 02 03 04`; LE `04 03 02 01`.

**Reasoning:** Separate the logical 32-bit word into four whole bytes. Place most significant first in BE, least significant first in LE.

**Second check:** BE reconstructs 1×256^3+2×256^2+3×256+4; LE reconstructs the same value by increasing weights.

**Common error:** Never reverse the bits inside a byte for numeric endianness conversion.

### Q37 — Lesson 11

**Expected result:** BE 255; LE 65280; bits are not reversed.

**Reasoning:** For bytes 00 FF, BE=0×256+255=255. LE=0+255×256=65280. Logical words are 00FF and FF00 respectively.

**Second check:** Re-encode each value into its corresponding order to reproduce the same bytes.

**Common error:** No byte order can be inferred merely from the raw bytes.

### Q38 — Lesson 12

**Expected result:** 16 decimal; A if ASCII.

**Reasoning:** The row begins at offset `00000010` hex =1×16+0=16 decimal. Its first byte `41` is 4×16+1=65, which maps to ASCII A under that contract.

**Second check:** Offset and byte content are distinct quantities; the following byte, if present, has offset 0x11.

**Common error:** Do not read hexadecimal offset 10 as decimal ten or assume text semantics without encoding metadata.

### Q39 — Lesson 12

**Expected result:** No.

**Reasoning:** The eight bytes are an exact PNG signature at offset zero. A valid PNG datastream requires additional correctly structured chunks. A signature-only sample has no complete image structure.

**Second check:** Compare all eight bytes and separately check whether required structure exists; full format validation is beyond this practice.

**Common error:** An extension or signature cannot establish authenticity, integrity or safety.

### Q40 — Lesson Evidence

**Expected result:** Only an actual authorized inspection transcript supports the specific live-tool claim; cancel elevation.

**Reasoning:** A paper-only synthetic dump supports mathematical reasoning, not evidence of command execution. A transcript is evidence only for the operation actually performed, with trustworthy provenance and declared environment. If administrator permission is requested, stop/cancel; use an authorized alternative or mark live evidence pending.

**Second check:** Record source, environment, input, command, output and limitations without presenting copied or expected output as observed.

**Common error:** Never bypass restrictions or invent successful results to satisfy a gate.

## 6. Score recording and concept-level review

Record the first attempt independently of corrections. The counts in the table are denominators, not assessed results. A first-attempt total is meaningful only once all forty questions have been attempted and scored. If you have not finished, record the number attempted separately.

| Lesson | Questions | Available marks | First attempt | Missed concept / retest ID |
|---|---|---:|---|---|
| 01 | 1, 2, 3 | 3 | Not assessed | — |
| 02 | 4, 5, 6 | 3 | Not assessed | — |
| 03 | 7, 8, 9 | 3 | Not assessed | — |
| 04 | 10, 11, 12 | 3 | Not assessed | — |
| 05 | 13, 14, 15 | 3 | Not assessed | — |
| 06 | 16, 17, 18, 19 | 4 | Not assessed | — |
| 07 | 20, 21, 22, 23 | 4 | Not assessed | — |
| 08 | 24, 25, 26 | 3 | Not assessed | — |
| 09 | 27, 28, 29, 30, 31, 32 | 6 | Not assessed | — |
| 10 | 33, 34, 35 | 3 | Not assessed | — |
| 11 | 36, 37 | 2 | Not assessed | — |
| 12 | 38, 39 | 2 | Not assessed | — |
| Evidence | 40 | 1 | Not assessed | — |
| Total | 1–40 | 40 | Not assessed | — |

### 6.1 Per-question marking record

Use the blank record to preserve the original score, not to award credit automatically. Mark a corrected response in the separate retest column.

| Q | First attempt (0/1 or Not assessed) | Error category / evidence ID | Fresh retest result |
|---:|---|---|---|
| 1 | Not assessed | — | — |
| 2 | Not assessed | — | — |
| 3 | Not assessed | — | — |
| 4 | Not assessed | — | — |
| 5 | Not assessed | — | — |
| 6 | Not assessed | — | — |
| 7 | Not assessed | — | — |
| 8 | Not assessed | — | — |
| 9 | Not assessed | — | — |
| 10 | Not assessed | — | — |
| 11 | Not assessed | — | — |
| 12 | Not assessed | — | — |
| 13 | Not assessed | — | — |
| 14 | Not assessed | — | — |
| 15 | Not assessed | — | — |
| 16 | Not assessed | — | — |
| 17 | Not assessed | — | — |
| 18 | Not assessed | — | — |
| 19 | Not assessed | — | — |
| 20 | Not assessed | — | — |
| 21 | Not assessed | — | — |
| 22 | Not assessed | — | — |
| 23 | Not assessed | — | — |
| 24 | Not assessed | — | — |
| 25 | Not assessed | — | — |
| 26 | Not assessed | — | — |
| 27 | Not assessed | — | — |
| 28 | Not assessed | — | — |
| 29 | Not assessed | — | — |
| 30 | Not assessed | — | — |
| 31 | Not assessed | — | — |
| 32 | Not assessed | — | — |
| 33 | Not assessed | — | — |
| 34 | Not assessed | — | — |
| 35 | Not assessed | — | — |
| 36 | Not assessed | — | — |
| 37 | Not assessed | — | — |
| 38 | Not assessed | — | — |
| 39 | Not assessed | — | — |
| 40 | Not assessed | — | — |

### 6.2 Prioritize high-consequence errors

| Error family | Why it matters | Review and retest action |
|---|---|---|
| Base, width or padding | Changes value or field size | Redo a positional expansion and independent round trip |
| Signedness or endpoint | Invalid field interpretation, out-of-range input | Derive the interval, decode with two methods, test an endpoint |
| Carry/borrow/overflow | Correct retained pattern may be wrong mathematical result | Trace bit columns and compare exact signed/unsigned decimal results |
| Units | Capacity shortfall or misleading rate | Convert via exact bytes and inverse-check |
| Scale, fraction or rounding | Numeric precision or range loss | Reconstruct the stored integer or fraction, calculate error |
| Floating-point classes | Misinterpreted zero, subnormal, infinity or NaN | Classify exponent/fraction before arithmetic |
| UTF-8 validity | Data corruption or invalid text ingestion | Check shortest form, continuation count and scalar boundaries |
| Byte order and offsets | Misread fields or incomplete records | Draw byte positions and check field length |
| Signature overclaim | False file-format or safety assurance | Compare exact bytes and separate signature from validation |
| Safety or evidence | Invalid or unsafe learning proof | Stop, correct the claim, repeat only within authorized scope |

A high total score does not make any of these errors acceptable. For each missed concept, write the original mistake, its cause, the corrected rule, and a fresh independent test. Record unresolved issues as pending. The supplementary problems below are a starting point; a learner who misses multiple distinct skills in one category must generate additional fresh examples.

## 7. Supplementary unscored remediation and integration bank

These problems were authored to support transfer and engineering reasoning. They are **not** additions to the original 40-point bank. Use them after marking the initial attempt. Do not use already-read solutions as proof of independent mastery. All records are fictional data-only examples, and none is Fixture A, B, C or the final assessment fixture.

| ID | Related question(s) | Fresh problem |
|---|---|---|
| R01 | 1–3 | Expand `1100101₂` and `7D₁₆` into decimal. Explain why `102₂` is invalid. |
| R02 | 4–6 | Convert 109 decimal to binary by repeated division and to hex. Convert `C6` to eight bits and decimal. Pad `100111₂` to hex. |
| R03 | 7–9 | Give pattern count for 9 bits, minimum whole-byte storage for a standalone 25-bit field, and why word size requires context. |
| R04 | 10–12 | Compare 7 MiB and 7 MB in exact bytes; convert 5120 B to KiB and kB; calculate ideal 64 Mbit/s in MB/s. |
| R05 | 13–15 | Derive unsigned7 range/count, minimum width for 128, and encode 121 in unsigned8. Decide whether 260 fits unsigned8. |
| R06 | 16–19 | Decode `C9` in signed8 and unsigned8; encode −37 in signed8; derive signed12 endpoints and sign-extend `C9` to signed16. |
| R07 | 20–21 | Add `0101 + 0100` and `1101 + 0101` at width 4; report exact results for both interpretations, stored patterns, carry and signed overflow. |
| R08 | 22–23 | Subtract `0001 − 0100` and `0110 − 1010` at width 4; report both exact interpretations, stored patterns, borrow and signed overflow. |
| R09 | 24–26 | Decode `100.101₂`; convert 0.4375 to binary; signed8 f=3 decode `E4` and derive range/step; normalize `0.0101₂`. |
| R10 | 27–29 | Encode +3.25 as logical binary32, decode `C0900000` as binary32 and `4014000000000000` as binary64. |
| R11 | 30–32 | Classify `00000000`, `807FFFFF`, `7F800000`, `FFC00001` as binary32. Round `1.101₂` to three total significant bits using nearest-even. Compare raw FP32 and FP64 storage for 1536 elements. |
| R12 | 33–35 | Compare ASCII digit '4' with numeric unsigned8 4. Encode U+03A9 as UTF-8; decode `E0 A6 95`; reject `C1 81`, `F4 90 80 80` and `E2 41 AC`. |
| R13 | 36–37 | Write `0x9ABCDEF0` in BE and LE. Decode bytes `81 02` in both orders as unsigned16 and then signed16; explain why only whole bytes change positions. |
| R14 | 38–39 | Use the miniature record below; find byte at hex offset 0x06, decode its numeric and text fields, compare its embedded signature and reject a truncated field. |
| R15 | 40 | A learner copies an expected output and labels it observed. A tool also asks to elevate privileges. Explain which claims are unsupported, what to do, and what counts as fresh evidence. |

### R14 — Synthetic miniature record (not a file to open)

```text
Offset    Bytes
00000000  2B 01 00 BF 41 C2 A3 89
00000008  50 4E 47 0D 0A 1A 0A
```

Contract: 15 bytes, increasing offsets, no padding. Offsets 0–1 are unsigned16 little-endian, offsets 2–3 are signed16 big-endian, offsets 4–6 are a strict UTF-8 text field, and offsets 7–14 are eight bytes for signature comparison only. A separate hypothetical field starts at decimal offset 14 and requires 2 bytes. Find the available byte count, decide whether it is complete, and explain why an embedded match is not a PNG datastream beginning at offset zero.

### Optional engineering transfer reflection (unscored)

For each of the following, name the representation contract you would need, a possible mistake, a mathematical check and what remains unknown. No system building or performance testing is required.

| Context | Question |
|---|---|
| Data ingestion | How would you avoid confusing UTF-8 byte lengths with scalar counts when validating a fixed-width text field? |
| ML model storage | How would you estimate raw bytes for a known FP32 or FP64 array without claiming total memory usage or speed? |
| Distributed systems | Why must two services agree on the byte order and signedness of a serialized integer? |
| Observability | Why must a metric label distinguish MB/s from Mbit/s and distinguish an estimate from observed throughput? |
| File triage | What can an exact file signature establish, and what must be left to format validation and authorized security controls? |

**Stop before the supplemental key.** Save your fresh independent attempt first.

## 8. Supplementary worked solutions — unscored

### R01

**Expected result:** 101 and 125.

**Reasoning and check:** 64+32+4+1=101; 7×16+13=125. Binary allows only 0 and 1, so digit 2 invalidates `102₂`. Verify 101=0x65 and 125=0x7D.

### R02

**Expected result:** `1101101`, `6D`; `11000110`, 198; `27`.

**Reasoning and check:** 109÷2 remainder sequence 1,0,1,1,0,1,1; reverse. 6×16+13=109. C6=12×16+6=198 and `1100 0110`. Pad `100111` to `0010 0111` =27 hex =39 decimal; 32+4+2+1=39.

### R03

**Expected result:** 512 patterns; 4 B.

**Reasoning and check:** 2^9=512. 3 B=24 positions insufficient; 4 B=32, seven positions outside the field. Word width is defined by the relevant architecture or specification.

### R04

**Expected result:** 7,340,032 B vs 7,000,000 B; 5 KiB, 5.12 kB; 8 MB/s.

**Reasoning and check:** 7×1,048,576=7,340,032; 7×1,000,000=7,000,000; difference 340,032 B. Divide 5120 by 1024 and 1000 respectively. 64,000,000/8/1,000,000=8 ideal MB/s. Invert each conversion.

### R05

**Expected result:** 0..127, 128 patterns; 8 bits; `79`=`01111001`; reject 260.

**Reasoning and check:** 2^7=128, max 127. 128=2^7 requires position 7, hence 8 bits. 121=7×16+9=64+32+16+8+1. 260 exceeds 255.

### R06

**Expected result:** 201/−55; `DB`; −2048..2047; `FFC9`.

**Reasoning and check:** C9=12×16+9=201, signed=201−256=−55; negative MSB gives −128+64+8+1=−55. −37 encoded as 256−37=219=DB. Signed12 endpoints are −2^11 and 2^11−1. FFC9=65481−65536=−55.

### R07

**Expected result:** `1001`, carry0, signed overflow yes; `0010`, carry1, signed overflow no.

**Reasoning and check:** First unsigned and signed exact 9, stored 9 (signed −7). Second unsigned 13+5=18, retained2, carry1; signed −3+5=2, fits. Verify each column from bit0 and compare to exact sums.

### R08

**Expected result:** `1101`, borrow1, signed overflow no; `1100`, borrow1, signed overflow yes.

**Reasoning and check:** First exact unsigned and signed −3, stored 13. Second unsigned 6−10=−4, retained12; signed 6−(−6)=12, too large for signed4, retained −4. In both cases raw A<B; borrow=1. Opposite operand signs in second subtraction and negative stored sign corroborate overflow.

### R09

**Expected result:** 4.625; `0.0111`; −3.5, range −16..15.875, step .125; `1.01₂×2^-2`.

**Reasoning and check:** 4+1/2+1/8=4.625. 0.4375=1/4+1/8+1/16. E4=228, signed integer −28; divide by 8. Range −128/8..127/8. Normalization value (1+1/4)/4=0.3125, same as 1/4+1/16.

### R10

**Expected result:** `40500000`; −4.5; 5.

**Reasoning and check:** 3.25=`1.101₂×2^1`, sign0, exponent128, fraction .101. C0900000 sign1, e129, fraction .001 (1/8), so −1.125×4=−4.5. FP64 4014000000000000 sign0, e1025, fraction .01 (1/4), gives 1.25×4=5. Reconstruct the original words.

### R11

**Expected result:** +zero; negative subnormal; +infinity; NaN; `1.10₂`; 6144 B vs 12288 B.

**Reasoning and check:** 807FFFFF has exponent0, fraction 2^23−1, sign1 (largest magnitude negative subnormal). FFC00001 has all-one exponent and nonzero fraction, so NaN. 1.101₂=1.625 midway between 1.10₂=1.5 (even retained bit) and 1.11₂=1.75. Choose 1.10. 1536×4=6144 B=6 KiB; ×8=12288 B=12 KiB. No inference of speed.

### R12

**Expected result:** ASCII `34`=52 vs `04`; `CE A9`; U+0995; all three invalid.

**Reasoning and check:** U+03A9=937; payload 5+6 groups `01110 101001`, prefixes yield `11001110 10101001`. E0 A6 95 strips to `0000 100110 010101`=0x0995. C1 81 overlong; F4 90 80 80 beyond U+10FFFF; E2 41 AC has a non-continuation second byte. Verify by strict re-encoding or validity bounds.

### R13

**Expected result:** BE `9A BC DE F0`; LE `F0 DE BC 9A`; BE 33026/−32510; LE 641/641.

**Reasoning and check:** 81=129, 02=2; BE=129×256+2=33026, signed=33026−65536=−32510. LE=129+2×256=641, signed unchanged. Both orders preserve bit patterns within each byte.

### R14

**Expected result:** 0x06 = A3; unsigned16 299; signed16 191; text A£; embedded signature only; field truncated.

**Reasoning and check:** Offsets 0–1: 2B 01 gives 43+256=299. Offsets 2–3: 00 BF gives 191, MSB clear. UTF-8 41 C2 A3 gives U+0041 U+00A3, three bytes/two scalars. At offsets 7–14 exact PNG signature matches, not at offset zero. Field beginning decimal14 with width2 ends at offset15, outside last valid offset14; one byte present and one missing. Reject complete-field decoding.

### R15

**Expected result:** Correct the evidence claim and stop on elevation.

**Reasoning and check:** Copied expected text is supplied evidence, not an actual observed command result. Label it correctly. Do not elevate. If allowed, use a fresh authorized disposable synthetic file and record actual output; otherwise record paper reasoning and pending live evidence. Demonstrate new calculations independently and never present an answer-key copy as mastery.

### Engineering transfer — review guide

A good ingestion answer states the declared encoding and field boundary, validates strict UTF-8, counts bytes separately from scalar values, and rejects truncation rather than guessing. A good model-storage answer uses element count × bytes per element, states the assumed format and excludes metadata, buffers and allocation overhead; it does not infer throughput. A good distributed-systems answer reconstructs the logical word under a declared contract and tests a mismatched interpretation independently. A good observability answer converts bits to bytes using 8 and decimal/binary prefixes explicitly, distinguishing a measured rate from an ideal rate. A good file-triage answer limits the claim to an exact signature match at the required offset and leaves structural/security assessment pending.

## 9. Fresh remediation and readiness handoff

### 9.1 Correction log

| Question / concept | Original answer and cause | Correct rule and second check | Fresh input and result | Date / evidence ID / status |
|---|---|---|---|---|
| — | — | — | — | Not assessed |

When creating fresh tests, alter one factor at a time (width, sign, operand, scale, order, scalar or field length) while preserving the target skill. Include a boundary or invalid case when relevant. Work without the expected result, then cross-check using two independent mathematical routes. A previously solved or read item is review, not a fresh assessment. If a reviewer is unavailable, label your assessment self-assessed and explain the method used to select the new example.

### 9.2 Completion checklist

- [ ] Original forty questions attempted with manual workings before reading the key.
- [ ] First-attempt score recorded accurately, separate from any corrections.
- [ ] All missed concepts categorized, reviewed and freshly retested (not merely copied).
- [ ] Critical errors in boundaries, overflow, float classes, encoding, byte order, truncation, safety and evidence resolved or explicitly pending.
- [ ] Evidence labeled accurately, with no fabricated observations.
- [ ] Project acceptance assessed separately using the [project rubric](Projects/project-acceptance-criteria.md).
- [ ] Ready to attempt the separate final module assessment independently only after prerequisites and remediation have been demonstrated.

If a live tool remains unavailable, do not silently waive the final practical gate. This practice file does not award project acceptance, module completion, certification or Stage 0 completion. It prepares you for the next file, `module-review-and-mastery-check.md`, which contains a distinct fresh summative assessment and its own completion requirements. That file is scheduled separately; do not use its key as practice evidence.

Keep your worksheets and correction log in the private working folder, not in the canonical instructional tree. Consult the module README and learning notes for the roadmap's subject-specific R1–R18 reference mapping and lesson navigation.
