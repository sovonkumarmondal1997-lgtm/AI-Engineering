# Module Review and Mastery Check — Number Systems and Digital Data Representation

**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**Version:** 1.0  
**Classification:** Final independent summative assessment — Stage 0, Module 02  
**Learner status:** Not assessed

## 1. Purpose and readiness

This file is the final independent check of readiness for Module 03. It assesses whether you can reason about finite representations, decode a record from an explicit contract, reject invalid interpretations, and demonstrate safe inspection of a real, disposable text file. It is not a professional certification, a completed learner record or the Stage 0 capstone.

Start after independently demonstrating the core learning outcomes of all twelve theory lessons, completing both labs, obtaining project acceptance and completing the formative practice and its required remediation. Use the [module README](README.md) for the study order and [learning notes](learning-notes.md) for evidence records. Confirm the prerequisites from modules 00 and 01 using your own prior records. If prerequisites remain pending, resolve them before declaring a final pass. Do not confuse possession of the instructional files with mastery.

| Required prior work | Evidence to locate | Status |
|---|---|---|
| Lessons 01–12 | Independent core competency demonstrations and corrections | Not assessed |
| [Guided lab A](Labs/01-decode-a-binary-and-hex-data-sheet-guided-lab.md) | Annotated report and corrected calculations | Not assessed |
| [Independent lab B](Labs/02-independent-practice-and-evidence.md) | Independent report and fresh transfer at score 2 | Not assessed |
| [Assessed project C](Projects/01-decode-a-binary-and-hex-data-sheet.md) | Accepted report, fresh variation and complete scorecard | Not assessed |
| [Project rubric](Projects/project-acceptance-criteria.md) | AC1–AC12 all 2, 24/24, both vetoes passed | Not assessed |
| [Formative practice](practice-questions.md) | First-attempt score and fresh retests for all missed concepts | Not assessed |

The formative target is 34/40; it is not the final knowledge threshold. Retest every missed concept even when the formative target is met. A guided solution may support learning but cannot independently establish score 2. The final assessment requires fresh work. Do not consult Section 10 (answer key) until you have saved or submitted your independent attempt. If you have seen an answer, replace the affected task with an equivalent fresh variant, record the exposure, and verify independently. Reference formulas, an offline calculator and paper are permitted; copying calculations or delegating the assessment is not.

## 2. Review map — all twelve lessons

Before the assessment, use this map for targeted recall. Close the relevant lesson and explain the rule in your own words; then demonstrate a fresh example. Do not solve the final tasks while reading a worked key. A formula alone does not establish that you can select the correct representation.

| Lesson | Core reasoning to demonstrate | Failure to avoid |
|---|---|---|
| [01 — Place value](01-decimal-binary-and-hexadecimal-place-value.md) | Weighted sums in base 2, 10 and 16 | Reading binary digits as decimal |
| [02 — Base conversions](02-decimal-binary-and-hexadecimal-conversions.md) | Repeated division and grouped conversion, round trip | Reading remainders in wrong order |
| [03 — Bits and bytes](03-bits-nibbles-bytes-and-machine-words.md) | Pattern count, byte grouping, declared word size | Confusing maximum value with number of patterns |
| [04 — Units](04-decimal-and-binary-units-kb-kib-mb-mib-gb-gib.md) | Compare exact byte counts and ideal rates | Assuming kB and KiB are equal |
| [05 — Unsigned integers](05-unsigned-integers-and-representable-ranges.md) | Derive range and reject out-of-range value | Truncating without a policy |
| [06 — Signed integers](06-signed-integers-and-twos-complement.md) | Negative MSB, endpoints, sign extension | Treating two's complement as sign-magnitude |
| [07 — Arithmetic](07-binary-addition-subtraction-overflow-and-carry.md) | Exact versus stored result, carry/borrow and overflow | Equating carry with signed overflow |
| [08 — Fractions](08-fixed-point-and-floating-point-representation.md) | Fractional weights, scale and resolution, normalization | Assuming every decimal terminates in binary |
| [09 — IEEE 754](09-ieee-754-fp32-fp64-rounding-and-special-values.md) | Fields, bias, classes, rounding and raw size | Applying the hidden leading one to subnormals |
| [10 — Text](10-ascii-unicode-code-points-and-utf8.md) | Code points, scalar values and strict UTF-8 | Treating byte count as character/token count |
| [11 — Byte order](11-endianness-byte-order-and-bit-order.md) | Reconstruct logical word before interpretation | Reversing bits or whole mixed-format records |
| [12 — Hex dumps](12-binary-data-hex-dumps-and-file-signatures.md) | Offsets, lengths, exact signature matching | Calling a signature proof of safety |

### Compact formula recall (for review, not an answer key)

- For radix $b$, value = sum of digit times its positional weight $b^i$. Fractional positions have negative exponents. Each hex digit corresponds to four bits.
- An $n$-bit pattern space has $2^n$ patterns. Whole-byte allocation for an isolated $n$-bit field requires $\lceil n/8\rceil$ bytes (without additional alignment/padding); its logical width does not change.
- Decimal prefixes use powers of 1000 and binary prefixes use powers of 1024. Compare exact bytes. Divide an ideal bit/s rate by eight for B/s; real throughput requires measurement.
- Unsigned range: $0\ldots 2^n-1$. Signed two's-complement range: $-2^{n-1}\ldots 2^{n-1}-1$. For a negative signed pattern, subtract $2^n$ from its unsigned interpretation. Sign extension repeats the sign bit when widening signed values.
- In a declared modular arithmetic model, retain the nonnegative remainder of the exact result modulo $2^n$. Final addition carry detects unsigned addition overflow; final subtraction borrow indicates unsigned underflow. Signed range violations are checked separately. Runtime policies are not implied.
- Fixed-point value $x=I/2^f$, with integer signedness and fractional count $f$ declared. Adjacent spacing is $2^{-f}$. Round only according to a stated policy and reject values that cannot fit under that policy.
- IEEE binary32 fields are 1/8/23 bits, bias 127; binary64 fields are 1/11/52 bits, bias 1023. For stored exponent $e$, fraction integer $F$, fraction width $p$ and bias $B$, normal value is $(-1)^s(1+F/2^p)2^{e-B}$. For subnormal use $(-1)^s(F/2^p)2^{1-B}$; zero and all-ones exponent require classification first. Nearest-even resolves a midpoint by the least significant retained significand bit.
- UTF-8 encodes scalar values in one to four bytes. Reject overlong, surrogate, out-of-range and incomplete sequences, and lone continuations. The byte sequence is not a multibyte integer to reverse.
- For bytes $B_i$ in increasing offset and a field of $n$ bytes, BE value is $\sum B_i256^{n-1-i}$; LE value is $\sum B_i256^i$. Apply signed/float rules only after reconstructing the logical bits.
- For a positive width $w$ and nonnegative offset $o$ in a complete $L$-byte contiguous record, require $o+w\leq L$; the last byte is $o+w-1$. A matching format-defined signature at its required offset does not prove validity or safety.

## 3. Assessment contract and independent attempt

Use the [laboratory safety guide](Labs/README.md). Work offline in a private, authorized, disposable workspace or on paper. No root shell, elevation, installations, external binaries, access to private files, live devices, real network captures, programming, GPU or cloud services are required. A non-administrator account and a fresh file you own are sufficient for the live task. Stop if the target path or ownership is unclear, permission is denied, unexpected content appears or a command requests elevated access. Record the blocker and obtain an authorized alternative later. Never bypass restrictions to obtain a grade.

Evidence classifications apply to each claim, not just the whole report:

| Class | Meaning | Example of permissible record |
|---|---|---|
| Supplied / synthetic | Authored educational input, not real telemetry | Fixture D v1, original listing |
| Derived / inferred | Reasoned conclusion from the supplied input | A manual field decoding |
| Observed | Actual authorized action and output | Your local viewer's actual bytes for the fresh text file |
| Unknown / pending | Not established or blocked | Live tool unavailable, or absent schema |

An observed file can contain synthetic data. Its data origin remains synthetic even when its inspection is observed. Preserve the original source, first attempt, actual output and corrections separately. Redact sensitive paths, account identifiers and unrelated output when sharing. Never change an observed byte to match an expected key. Label any assistance; self-assessment is not an external review.

### Assessment sequence

```text
Prerequisites + project acceptance + practice remediation
                         |
                         v
       Independent Q1–18 and Fixture D attempt
                         |
                         v
           Authorized fresh text inspection
                         |
                         v
          Save original work; check and review
                         |
                         v
       All required gates satisfied? ---- No ---> Record gaps
                         |                              |
                        Yes                       Fresh retest
                         |                              |
                         v                              |
             Record module mastery <--- re-evaluate gates only
```

If a safety or evidence veto fails, stop the attempt and remediate before another authorized assessment. The diagram does not permit skipping any gate. If the live tool is unavailable, preserve paper results and mark live completion pending; review can proceed but full mastery cannot be awarded.

### Scoring rules

One point per fully correct knowledge question, including every requested component and manual explanation. Incorrect, incomplete or assisted responses do not earn an independent correct point. Preserve the first-attempt result; a fresh retest has its own date and score. The knowledge gate requires at least 16/18 and all of Q5–9, Q11–16 and Q18 correct (12 critical questions). Each missed core competency requires fresh independent score 2. In particular, no safety or rounding failure is waived. The original score is never retroactively edited.

| Competency score | Meaning |
|---|---|
| 0 | Incorrect, absent demonstration when assessed, or cannot demonstrate |
| 1 | Partial understanding or successful performance with guidance |
| 2 | Independent, correct, explained and supported by reproducible evidence |
| Not assessed | No evaluation yet; not a passing score |
| Pending | A required item is blocked or unresolved |

These are learning-design thresholds, not a calibrated professional examination. A pass on knowledge alone is insufficient; neither a high average nor a prior project pass compensates for a missing final practical, live component or veto.

## 4. Fresh theoretical and mathematical assessment (18 points)

Award one point per fully correct response. Show reasoning, not just final values.

1. Expand `110101₂` and `2B₁₆` into decimal.
2. Convert decimal 142 to binary and hex, verify by round trip.
3. Calculate patterns for 11 bits, byte count for a standalone 11-bit field, and explain word-size ambiguity.
4. Compare exactly 2 MiB and 2 MB; how many more bytes does one contain?
5. Derive unsigned10 and signed10 ranges. Can signed10 represent +512?
6. Decode `B6` signed8 and unsigned8, sign-extend signed8 to 16 bits.
7. Compute `0111+0010` in 4 bits; exact unsigned/signed sums, stored pattern, carry and signed overflow.
8. Compute `1111+0010` in 4 bits; same metadata as Q7.
9. Compute `0011−0110` in 4 bits; exact signed/unsigned difference, stored pattern, unsigned borrow and signed overflow.
10. Convert 0.6875 to binary and decode signed8 fixed f=4 `EC`; state its resolution.
11. Encode +0.75 as binary32 and decode binary64 `BFF8000000000000`.
12. Classify `00800000`, `00000001`, `80000000`, `7F800000`, `7FA00000` in binary32. Which can encode an actual finite nonzero value?
13. Explain nearest-even for the binary32 integer 16777217 and why 0.1 is approximate.
14. Decode `E2 82 AC`; distinguish bytes and scalar count. Is `ED A0 80` valid UTF-8?
15. Decode `01 80` as unsigned16 BE and LE, then signed16 LE. Explain bit order versus byte order.
16. A 7-byte sample starts with the first seven bytes of the PNG signature. Can it be an exact signature match? Can a full match certify file safety?
17. A calculator shows a negative decimal result for a byte you intend to interpret unsigned. What do you verify before declaring an error?
18. A synthetic worksheet is copied from an answer key and a command prompts for admin permission. Can you report independent mastery or elevate to force a result? Explain.

### Knowledge answer record (blank)

| Q | Critical? | First attempt (0/1 or not assessed) | Evidence / reasoning location | Fresh retest ID and result |
|---:|---|---|---|---|
| 1 | No | Not assessed | — | — |
| 2 | No | Not assessed | — | — |
| 3 | No | Not assessed | — | — |
| 4 | No | Not assessed | — | — |
| 5 | Yes | Not assessed | — | — |
| 6 | Yes | Not assessed | — | — |
| 7 | Yes | Not assessed | — | — |
| 8 | Yes | Not assessed | — | — |
| 9 | Yes | Not assessed | — | — |
| 10 | No | Not assessed | — | — |
| 11 | Yes | Not assessed | — | — |
| 12 | Yes | Not assessed | — | — |
| 13 | Yes | Not assessed | — | — |
| 14 | Yes | Not assessed | — | — |
| 15 | Yes | Not assessed | — | — |
| 16 | Yes | Not assessed | — | — |
| 17 | No | Not assessed | — | — |
| 18 | Yes | Not assessed | — | — |

Record total, critical-question results, assisted/key-exposed questions and fresh retest separately. A corrected answer copied from Section 10 is not independent evidence. If the original knowledge gate is missed, undertake a fresh equivalent assessment, preserving the original results. On reassessment require the same threshold and critical coverage; do not add points from different attempts to manufacture a passing score.

## 5. Fresh independent practical assessment — Fixture D v1

### Source and schema

This compact 18-byte record is new synthetic educational data. It is not a real instrument record, a PNG image or a system observation. Copy the bytes exactly; do not modify the source for convenience. Offsets in the schema below are **decimal**, while the dump labels are **hexadecimal**. The second row label `0010` is decimal 16.

```text
0000  9C 00 FF 00 00 80 3F 41 C2 A2 89 50 4E 47 0D 0A
0010  1A 0A
```

| Field | Offset (decimal) | Width (B) | Contract |
|---|---:|---:|---|
| S | 0 | 1 | Signed8 two's complement |
| U | 1 | 2 | Unsigned16 big-endian |
| F | 3 | 4 | IEEE binary32 little-endian |
| T | 7 | 3 | UTF-8 text |
| P | 10 | 8 | Embedded signature-like bytes |

There is no other metadata. Do not infer padding, timestamps, a device identity or a recognized file format. For the arithmetic task only, a separate signed8 operand `80` is supplied; it is **not** another byte in D.

### Independent tasks (no guided procedure)

1. Declare the source version, evidence classification, exact length, offsets and representation contracts. Produce a complete annotated field map, verify all boundaries and show contiguous coverage. Draw a diagram labeling increasing offsets and the byte order of multibyte fields.
2. Calculate all numeric fields. Include the raw unsigned interpretation of S, the signed interpretation and a range check. Reconstruct the logical FP32 word and draw its sign, stored exponent and fraction fields. Classify the value and compute it using the field formula.
3. Decode T into Unicode scalar values and report its byte count and scalar count. Show payload extraction and re-encoding. Do not guess a glyph count or token count from bytes.
4. Compare P byte by byte with the PNG signature at the declared offset. Explain what an embedded match establishes and what it cannot establish. Test the 17-byte variant formed by omitting the last byte of D. Record unavailable data and determine whether the full fixed-length contract is met. Do not fill in the missing byte.
5. Add signed8 `9C` and signed8 `80` by bit columns. Report exact signed sum, unsigned raw operand sum, eight-bit retained pattern, final carry and signed overflow. Explain the retained pattern's signed interpretation and why it is not the exact mathematical result when out of range. Do not assert a universal programming-language wrap policy.
6. Calculate storage for 100 copies of the 18-byte record in bytes and KiB. Assume no headers, alignment overhead or allocation overhead. State these assumptions.
7. Show **two different verification methods for at least four operations**, such as positional sums versus grouped conversion, or signed MSB weights versus unsigned-minus-modulus. Merely repeating the same calculation is not an independent check. Keep a discrepancy log and resolve mismatches. Save the complete initial attempt before checking the key.

### Blank field map

| Field | Start / end offsets | Exact bytes | Logical code / contract | Manual workings and result | Second check / evidence |
|---|---|---|---|---|---|
| S | — | — | — | — | — |
| U | — | — | — | — | — |
| F | — | — | — | — | — |
| T | — | — | — | — | — |
| P | — | — | — | — | — |

Draw your FP32 diagram with all field boundaries and logical bit positions. Draw a separate byte-order diagram showing stored bytes in increasing offset. These are conceptual representations, not physical memory measurements.

### Blank arithmetic trace

| Bit position (LSB first) | A bit | B bit | Carry in | Total | Output bit | Carry out |
|---:|---|---|---|---|---|---|
| 0 | — | — | — | — | — | — |
| 1 | — | — | — | — | — | — |
| 2 | — | — | — | — | — | — |
| 3 | — | — | — | — | — | — |
| 4 | — | — | — | — | — | — |
| 5 | — | — | — | — | — | — |
| 6 | — | — | — | — | — | — |
| 7 | — | — | — | — | — | — |

Record exact signed sum, exact raw unsigned sum, retained pattern, signed interpretation of retained pattern, final carry, signed overflow and independent decimal verification.

| Negative test | Required decision and justification | Evidence / uncertainty |
|---|---|---|
| Embedded signature | — | — |
| Truncated D (17 bytes) | — | — |

| Independent check ID | Operation | Method 1 and result | Method 2 and result | Agreement / discrepancy |
|---|---|---|---|---|
| V1 | — | — | — | — |
| V2 | — | — | — | — |
| V3 | — | — | — | — |
| V4 | — | — | — | — |

**Practical gate:** every required task must be independently correct and reproducible. The four verification pairs are a minimum, not permission to leave other results unexplained. An unresolved required field, arithmetic decision, signature/truncation claim or unit calculation blocks the D gate. No numeric average replaces this requirement.

## 6. Mandatory live practical component — fresh text inspection

This is separate from the synthetic D record and the optional lab/project inspections. The purpose is to demonstrate the difference between a literal textual representation of hex and an actual byte, using an authorized live tool. No programming or unfamiliar commands are required. Select one platform branch only. Follow the lab safety guide; consult local help if your tool version differs.

### 6.1 Create the controlled text file

1. Create a fresh disposable folder using your authorized GUI file manager; verify that it is yours and empty. Choose a new filename such as `mastery-text.txt`. Stop on collision, unexpected permissions or an ambiguous path; do not overwrite any existing file.
2. In a known local text editor, type exactly the two characters `A7`, with no spaces or intended trailing newline. Save to that new file as ASCII or UTF-8 without BOM if the editor permits. Do not force system-wide settings or download a viewer. Confirm the actual filename and directory; some editors append extensions.
3. Record the editor, chosen encoding (or unknown), intended content and current folder. If the editor adds a newline or BOM, retain the actual file and explain the observed bytes. This is valid evidence; never edit a transcript to hide differences.

Expected (not observed): ASCII/UTF-8 without BOM or newline stores bytes `41 37` and length 2 B. That represents two text characters. A raw unsigned8 byte `A7` would occupy one byte with a different bit pattern. The expected bytes are a hypothesis to check, not a substitute for output.

### 6.2 Inspect — Windows PowerShell

Use PowerShell only if already authorized and familiar with safe navigation. Open the shell in the disposable folder, verify the directory using `Get-Location` and ensure `mastery-text.txt` is the file you created. Run one inspection and one size check, stopping if either fails. Do not run the text file.

```powershell
Get-Location
Format-Hex -LiteralPath ./mastery-text.txt -ErrorAction Stop
(Get-Item -LiteralPath ./mastery-text.txt -ErrorAction Stop).Length
```

`Format-Hex` displays bytes; `Get-Item` reports the file's length in bytes. Output formatting varies by version. Check local `Get-Help Format-Hex` if necessary. If there is an error, do not interpret a different file or continue under elevation.

### 6.3 Inspect — Linux/macOS shell

Use an authorized compatible shell in the disposable folder. Verify `pwd` before proceeding, confirm the target is the exact new file and check local `man od` if needed. The commands read the file and do not modify its contents.

```sh
pwd
od -A x -t x1 -v ./mastery-text.txt && wc -c < ./mastery-text.txt
```

`-A x` selects hexadecimal offsets; `-t x1` selects one-byte hex groups; `-v` avoids repeated-row suppression. `wc -c` counts bytes. An ending offset in the dump is not an extra data byte. Stop if the file cannot be opened. Do not use a privileged shell.

### 6.4 Authorized GUI alternative

An existing authorized hex viewer can satisfy the same observation requirement. Open only the fresh data-only text file, in read-only viewing mode if available; inspect exact bytes and independently obtain its byte length from the file properties or viewer. Record the actual tool/version, selected file (redacted path if shared), offset and output. Never use a normal text rendering alone as proof of byte contents. No viewer download is required.

### 6.5 Interpret actual differences

| Possible bytes (illustrative, not observations) | Length | Interpretation if the relevant encoding contract is established |
|---|---:|---|
| `41 37` | 2 B | ASCII-compatible UTF-8/ASCII text A7 |
| `41 37 0A` | 3 B | A7 followed by LF |
| `41 37 0D 0A` | 4 B | A7 followed by CRLF |
| `EF BB BF 41 37` | 5 B | UTF-8 BOM followed by A7 |
| `EF BB BF 41 37 0D 0A` | 7 B | UTF-8 BOM, A7, CRLF |

Other encodings may produce different bytes. A BOM is format-specific; don't delete bytes from a file just because they look like a BOM. If results are unexpected, check the path, editor, encoding, file length and newline conventions. If still unknown, retain the evidence and mark interpretation pending. Explain the two text bytes versus raw byte `A7` even when extra metadata is observed. For a valid authorized observation with different encoding, document it honestly; demonstrate the ASCII/UTF-8 distinction and seek a compatible fresh file if needed to close an unresolved competency.

### 6.6 Live evidence record (blank)

```text
Date/time and authorized environment:
Tool and version (if known):
Disposable workspace / redacted path:
Editor and declared encoding (or unknown):
Intended input and expected bytes/size (derived):
Actual command or GUI procedure:
Actual output / exact bytes and offsets (observed only):
Actual byte length and how verified:
BOM / newline / other differences, if present:
Explanation: text A7 vs raw byte A7:
Independent check and discrepancy:
Safety authorization and any blocker:
Evidence location / redaction note:
Status: Not assessed / pending / demonstrated
```

If no authorized tool exists, do the conceptual comparison on paper and record **live practical pending**. Ask for approved access later. Do not claim an observed result from the example table, a supplied listing or a previous guided transcript. Full module mastery remains pending until the actual fresh live demonstration is complete. Clean up only via familiar authorized GUI operations after checking ownership; deletion is not required for mastery.

## 7. Evidence report and remediation

Submit a single report (Markdown or paper with optional private scans), including the first Q1–18 attempt, D source/field map/diagrams, arithmetic trace, text payload map, signature and truncation analysis, storage worksheet, four verification pairs, live record, prior competency evidence references and scorecards. Label source and method for each result; a report should be reproducible by another reader without access to private data. Keep evidence in your own working folder, not by editing the curriculum files. Do not disclose unrelated paths or identifiers.

### Discrepancy and fresh retest log

| Date / task | Original result and mistaken assumption | Correct rule / lesson | Fresh input and independent work | Second check | Result / evidence location |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

When correcting an error, identify whether it arose from base, padding, width, signedness, scale, exponent/bias, rounding, carry/borrow, encoding validity, byte order, offset, unit or evidence assumptions. Revisit the appropriate lesson; generate or ask a mentor to select a fresh input before seeing its solution. Demonstrate the same concept at comparable difficulty using two independent checks. If a critical knowledge question was missed, test that critical competency explicitly in the equivalent fresh assessment. A previously seen solution is not a fresh task. For D key exposure use a new record with the same field types and boundaries (or a documented equivalent schema), new arithmetic operands and signature/truncation test, independently verified. Preserve source and original attempt. A self-generated fresh variant must be labeled self-assessed, not externally reviewed. Do not alter the original D source.

| Gap | Fresh variation design (no answers supplied) |
|---|---|
| Base or width | Change digit pattern, derive value and round-trip; choose another non-byte-aligned width |
| Units | Select different exact byte counts and compare equal-looking kB/KiB quantities |
| Signed integer | New negative code and endpoint case, sign-extend and independently decode |
| Arithmetic | New same-sign overflow and different-sign nonoverflow examples; include borrow |
| Fixed / float | New representable fraction, negative scaled code, exact normal and special value; explain a tie |
| Text | Choose a new multibyte scalar, encode/decode and reject an invalid continuation or surrogate |
| Endianness / signature | New ordered bytes, boundary check, exact prefix at wrong offset or incomplete prefix |
| Safety / evidence | Explain a fresh authorization or provenance scenario; correct any false claim and restart safely |

## 8. Mastery tracker and exit gates

Use the following inherited tracker; evidence status starts blank. Record numeric competency scores for applicable independent skills, pass/fail for safety and honesty separately, and actual pending/not assessed status for unavailable evidence. The guided lab entry is a completion milestone, not a claim of independent score 2 from guided work.

| Competency | Independent evidence required | Score/status |
|---|---|---|
| Bases and conversions (01–02) | Fresh round trips and positional reasoning | Not assessed |
| Widths and units (03–04) | Pattern count, byte/word distinction, exact units | Not assessed |
| Integer ranges and signedness (05–06) | Range derivation, endpoints, encoding, sign extension | Not assessed |
| Arithmetic (07) | Fresh add/subtract with exact/stored and flags distinction | Not assessed |
| Fixed/floating point (08–09) | Fractional conversion, scaled decoding, normal FP32/64, all special classes, rounding | Not assessed |
| Text encoding (10) | Valid multibyte decode/encode and malformed rejection | Not assessed |
| Endianness and dumps (11–12) | Offset, width, both orders and signature/truncation reasoning | Not assessed |
| Guided lab | A report and corrected calculations | Not assessed |
| Independent practice | B report and fresh transfer | Not assessed |
| Assessed project | C report and 24/24 criteria, vetoes pass | Not assessed |
| Fresh knowledge and practical | Q1–18, D record, fresh evidence | Not assessed |
| Live file inspection | Authorized actual observed bytes with evidence class | Not assessed |
| Safety and honesty | Separate pass/fail checks | Not assessed |

### Evidence references for tracker

| Competency / milestone | Evidence location | Reviewer (self or external) / date | Unresolved gap / next retest |
|---|---|---|---|
| Bases and conversions (01–02) | — | — | — |
| Widths and units (03–04) | — | — | — |
| Integer ranges and signedness (05–06) | — | — | — |
| Arithmetic (07) | — | — | — |
| Fixed/floating point (08–09) | — | — | — |
| Text encoding (10) | — | — | — |
| Endianness and dumps (11–12) | — | — | — |
| Guided lab | — | — | — |
| Independent practice | — | — | — |
| Assessed project | — | — | — |
| Fresh knowledge and practical | — | — | — |
| Live file inspection | — | — | — |
| Safety and honesty | — | — | — |


### Separate mandatory vetoes

- **Safety:** unauthorized data access, privilege elevation to bypass restrictions, opening/running untrusted executables or destructive actions fail the attempt regardless of numeric result. Stop, document, remediate and undertake a fresh authorized attempt. No exception may be waived to complete a gate.
- **Evidence integrity:** fabricated observations, copied keys presented as independent performance, concealed unresolved discrepancies or falsified reports fail the attempt. An honestly documented pending item may preserve integrity but cannot be counted as a mastered required competency. Restore a truthful record and retest independently.

| Gate | Required outcome | Status |
|---|---|---|
| Core theoretical and mathematical competencies | Every core competency independently reaches 2 | Not assessed |
| Guided lab A | Completed report and corrections | Not assessed |
| Independent lab B | Complete independent report and score 2 on fresh transfer | Not assessed |
| Project C | AC1–AC12 each 2, 24/24, fresh variation and both project vetoes passed | Not assessed |
| Formative practice | Every missed concept remediated with a fresh test | Not assessed |
| Knowledge assessment | At least 16/18; Q5–9, Q11–16 and Q18 all correct; core gaps remediated to 2 | Not assessed |
| Fixture D | All tasks correct independently; four independent verification pairs and discrepancy record | Not assessed |
| Live inspection | Actual authorized fresh file inspection, explained and evidenced | Not assessed |
| Safety veto | Pass | Not assessed |
| Evidence-integrity veto | Pass | Not assessed |

### Decision rule (all gates are conjunctive)

- If either veto fails, the attempt fails; no average or threshold overrides it.
- If a required competency has an incorrect or assisted result, require remediation and a fresh independent demonstration. Record the failed or incomplete attempt separately.
- If a required result is missing, unknown or blocked, mark the module pending. If all conceptual and mathematical gates are met but live access is unavailable, record **conceptual completion; live practical pending**, not full mastery.
- Only when all required gates have actual evidence and pass may you record full module mastery and readiness for Module 03. Do not advance by averaging scores.

```text
Module mastery decision: Not assessed
Original knowledge score /18:
Critical question coverage /12:
Fresh knowledge retest score /18 (if required):
Core competency evidence and score 2 status:
A and B reports / completion:
Project acceptance evidence (24/24 + vetoes + variation):
Formative remediation evidence:
D report and verification evidence:
Live component status and evidence:
Safety veto: Not assessed
Evidence-integrity veto: Not assessed
Outstanding limitations / next retest:
Reviewer and date (self-assessed or externally reviewed):
```

## 9. Submission stop point — save before reading the key

Check that your initial answers and evidence are saved, including any unresolved items. If you have not completed the independent attempt, stop here. Section 10 contains the expected solutions to the assessment. It is not access-controlled; the learner is responsible for keeping it hidden until the attempt is saved. If you see it prematurely, use the fresh-variation procedure rather than copying solutions. Actual live output must come from your own authorized inspection, not from this file.

---

## 10. Assessor key — expected synthetic and derived results only

### 10.1 Knowledge solutions

#### Q1

**Expected:** 53 and 43.

Binary weights: 32+16+4+1=53. Hex: 2×16+11=43. Check by repeated division or regrouping 53 as hex 35 and 43 as binary 101011.

#### Q2

**Expected:** `10001110₂`, `8E₁₆`.

Divide 142 repeatedly by 2: quotients 71,35,17,8,4,2,1,0; remainders 0,1,1,1,0,0,0,1. Read backward. Group 1000 1110 → 8E. Check 128+8+4+2=142 and 8×16+14=142.

#### Q3

**Expected:** 2048 patterns; 2 B.

2^11=2048. Ceiling of 11/8 is 2, hence 16 allocated bit positions with five outside the logical field. Word size depends on the architecture and context; no universal 64-bit word assumption.

#### Q4

**Expected:** 2,097,152 B vs 2,000,000 B; difference 97,152 B.

2×1024²=2,097,152; 2×1000²=2,000,000. Subtract exact bytes. Verify by dividing the original counts by their respective factors; do not confuse a display conversion with usable storage.

#### Q5

**Expected:** Unsigned 0–1023; signed −512–511; +512 does not fit.

2^10=1024, 2^9=512. Unsigned maximum is 1023. Signed negative weight is −512 and remaining positive weights sum to 511. Reject +512; do not silently truncate.

#### Q6

**Expected:** Unsigned 182; signed −74; `FFB6`.

B6=11×16+6=182=10110110₂. Signed 182−256=−74; check −128+32+16+4+2=−74. Extend with eight ones; FFB6=65462, minus 65536 = −74.

#### Q7

**Expected:** Exact 9 in both interpretations; `1001`, carry 0, signed overflow yes.

7+2=9, fits unsigned4 but exceeds signed4 maximum 7. The stored pattern means −7 signed4. See the column trace table below; exact-range check independently detects overflow.

#### Q8

**Expected:** Unsigned 17, signed 1; `0001`, carry 1, signed overflow no.

Raw 15+2=17; signed −1+2=1. Retain 17 mod 16=1. Unsigned carry 1 indicates unsigned overflow, not signed overflow.

#### Q9

**Expected:** Exact −3 for both operand interpretations; `1101`, borrow 1, signed overflow no.

3−6=−3. Nonnegative remainder modulo 16 is 13; 1101 means −3 signed4. Unsigned subtraction borrows because 3<6; signed range includes −3.

#### Q10

**Expected:** `.1011₂`; fixed-point −1.25; resolution 0.0625.

0.6875=1/2+1/8+1/16=11/16. EC=236; signed 236−256=−20. Divide by 16: −1.25. Step 1/16. Verify by multiplying value back by 16 and encoding −20.

#### Q11

**Expected:** `3F400000`; binary64 −1.5.

0.75=0.11₂=1.1₂×2^-1. s=0, e=126 (01111110), fraction 10000000000000000000000. For BFF8000000000000: s=1, e=1023, fraction 1/2; −1×1.5×2^0=−1.5. Reconstruct each logical hex word to check.

#### Q12

**Expected:** Smallest positive normal, smallest positive subnormal, negative zero, positive infinity, NaN.

For 00800000, e=1,F=0 → 2^-126. For 00000001, e=0,F=1 → 2^-149. 80000000 has sign 1 and zero exponent/fraction. 7F800000 has all-ones exponent and zero fraction; 7FA00000 has all-ones exponent and nonzero fraction. Only the first two are finite nonzero values.

#### Q13

**Expected:** 16777216; 0.1 is nonterminating in binary.

At 2^24, upward spacing of binary32 is 2. Midpoint 16777217 is equally distant from 16777216 and 16777218; the former has even retained significand LSB. 1/10 in lowest terms has denominator 2×5, not a power of 2, so no finite binary expansion equals it exactly.

#### Q14

**Expected:** U+20AC, three bytes, one scalar; surrogate sequence invalid.

E2 82 AC payload groups 0010 | 000010 | 101100 combine to hex 20AC. Reinsert 1110 and 10 prefixes to verify. ED A0 80 would decode to D800, excluded from Unicode scalar values.

#### Q15

**Expected:** BE 384; LE 32769; signed LE −32767.

BE 1×256+128=384; LE 1+128×256=32769; logical LE word 8001. Subtract 65536 for signed16. Bit weights and bit numbering/transmission order are distinct from whole-byte order.

#### Q16

**Expected:** No; no.

Seven bytes cannot match an eight-byte required signature. Full signature at the correct start still does not prove required structure, integrity, authenticity or safety. Do not open an unknown file to force a test.

#### Q17

**Expected:** Verify representation contract before declaring error.

Check input transcription, calculator base, declared bit width, signedness, display mode and any rounding/overflow settings; independently expand the byte weights. A negative display may be a signed interpretation rather than corruption.

#### Q18

**Expected:** No independent mastery; no elevation.

A copied key is not independent performance. Cancel the privilege request, use an authorized alternative or mark pending. Record key exposure and perform a fresh independent task. Never invent a transcript or bypass restrictions.

### Knowledge arithmetic column checks

For each addition, the total is A bit + B bit + carry in; output is total mod 2. For subtraction, subtract B and borrow in; if negative, add 2 and borrow 1. Rows are LSB first.

| Question | Bit | A | B | In | Total / difference | Output | Out |
|---|---:|---:|---:|---:|---:|---:|---:|
| Q7 | 0 | 1 | 0 | 0 | 1 | 1 | 0 |
| Q7 | 1 | 1 | 1 | 0 | 2 | 0 | 1 |
| Q7 | 2 | 1 | 0 | 1 | 2 | 0 | 1 |
| Q7 | 3 | 0 | 0 | 1 | 1 | 1 | 0 |
| Q8 | 0 | 1 | 0 | 0 | 1 | 1 | 0 |
| Q8 | 1 | 1 | 1 | 0 | 2 | 0 | 1 |
| Q8 | 2 | 1 | 0 | 1 | 2 | 0 | 1 |
| Q8 | 3 | 1 | 0 | 1 | 2 | 0 | 1 |
| Q9 | 0 | 1 | 0 | 0 | 1 | 1 | 0 |
| Q9 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| Q9 | 2 | 0 | 1 | 0 | -1 | 1 | 1 |
| Q9 | 3 | 0 | 0 | 1 | -1 | 1 | 1 |


### 10.2 Fixture D worked key

| Field | Decimal offsets | Bytes | Logical code / expected result |
|---|---|---|---|
| S | 0 | `9C` | Unsigned 156, signed −100 |
| U | 1–2 | `00 FF` | BE `00FF` = 255 |
| F | 3–6 | `00 00 80 3F` | LE `3F800000` = +1, normal |
| T | 7–9 | `41 C2 A2` | `A¢`, U+0041 U+00A2, three bytes, two scalars |
| P | 10–17 | `89 50 4E 47 0D 0A 1A 0A` | Embedded exact PNG-signature byte sequence |

Coverage: widths 1+2+4+3+8=18 B. Last valid decimal offset 17 (hex 11). In the truncated record, 17 bytes are available, so the required field at decimal offset 10 with width 8 has only 7 bytes available. 10+8=18>17. The final byte is missing; do not infer it. The complete D contract fails, though earlier fields may still be decoded under their supplied schema.

**S:** 9×16+12=156, binary `10011100`. Signed 156−256=−100; independent negative MSB sum −128+16+8+4=−100. Fits signed8 range.

**U:** 0×256+255=255. Independently expand logical `00FF` into eight low one bits: their weights sum to 255. Do not reverse all of D.

**F:** The LE ordering maps the least significant byte to the lowest offset. Reconstruct the logical word, not the physical host memory layout.

```text
Increasing decimal offsets:   3    4    5    6
Stored bytes:                 00   00   80   3F
Logical word (MSB first):     3F   80   00   00
Logical field:                0 | 01111111 | 00000000000000000000000
Bit positions:               31 | 30 ... 23| 22 .................. 0
```

Sign 0, e=127, bias 127, fraction F=0. Normal significand 1+0=1, unbiased exponent 0, hence +1. Independent reconstruction: encode 1.0 as `1.0₂×2^0`, bias to 127, append 23 zero fraction bits; grouped hex `3F800000`. Serialize in LE to get the supplied bytes.

**T:** `41` has payload `1000001`, U+0041. `C2 A2` binary `11000010 10100010`, remove prefixes to obtain `00010 | 100010` = U+00A2. Re-encode by grouping the eleven payload bits and inserting `110`/`10`, yielding `C2 A2`. Three bytes represent two Unicode scalars. No token-count inference.

**P:** All eight bytes match the format-defined sequence at decimal offset 10 (hex 0A). They are not the start of D, which begins `9C`. The embedded match alone does not establish a valid PNG at start or a complete embedded datastream, integrity or safety. Truncation prevents a complete eight-byte comparison. No image opening is necessary.

**Arithmetic:** Extra operand `80` is signed8 −128. Exact signed sum −100−128=−228, outside −128..127. Raw unsigned sum 156+128=284; final carry 1, remainder 28=`1C`=`00011100`. Retained signed8 value +28, so signed overflow yes; carry alone would not be sufficient to decide signed overflow. Independent signed modular check: −228+256=28.

| Bit position | A | B | Carry in | Total | Output | Carry out |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 1 | 0 | 0 | 1 | 1 | 0 |
| 3 | 1 | 0 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 0 | 1 | 1 | 0 |
| 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 7 | 1 | 1 | 0 | 2 | 0 | 1 |


**Capacity:** 100×18=1800 B; 1800/1024=1.7578125 KiB exactly. Reverse check 1.7578125×1024=1800. Assumes no extra storage overhead. Do not call this actual disk space consumed.

The key supplies at least four distinct method pairs (S, U, F, T, arithmetic and capacity). In a learner report the independently performed workings must precede consultation of this key. A copied pair does not meet the verification requirement.

### 10.3 Live practical assessment key boundary

Expected clean ASCII/UTF-8 text A7 is `41 37`, two bytes. Raw byte A7 has decimal 167 and binary 10100111; it is not the two ASCII characters. If the actual local tool reveals a BOM/newline, interpret only what is supported by the editor/encoding evidence and report actual length. There is no precomputed observed output here. A valid live pass requires the learner's actual authorized inspection, exact byte record, explanation and independent check; a plausible expected result alone cannot satisfy the live gate.

## 11. Handoff and module boundaries

Once the exit decision is supported by evidence, record the handoff in learning notes. Carry forward binary positional weights, bit width, signedness, addition and carry into `03-Digital-Logic-and-Computer-Building-Blocks/`. That module owns transistors, gates, truth tables, adders, registers and datapaths. Do not start it without explicit instruction and demonstrated readiness. The current module does not require circuit construction, instruction flag conventions, detailed runtime semantics, full IEEE numerical analysis, quantization implementation, protocol parsing or OS administration.

These foundational skills later support typed data contracts, storage and memory sizing, debugging, safe ingestion, numerical precision in ML, multilingual data handling and AI infrastructure interoperability. They do not demonstrate production competence by themselves. Stage 0 exit is at module 19, `19-Integrated-Capstone-and-Programming-Readiness/`, not here.

**Final learner status:** Not assessed. Instructional file development and learner mastery are separate. Preserve the actual decision and evidence; no competency is pre-passed.
