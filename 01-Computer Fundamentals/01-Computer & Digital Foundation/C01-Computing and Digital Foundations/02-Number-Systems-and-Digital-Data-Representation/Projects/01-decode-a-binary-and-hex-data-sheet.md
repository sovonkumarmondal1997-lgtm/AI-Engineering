# Project — Decode a Binary and Hexadecimal Data Sheet

**Module:** 02 — Number Systems and Digital Data Representation  
**File:** `Projects/01-decode-a-binary-and-hex-data-sheet.md`  
**Version:** 1.0  
**Level:** Beginner computing foundations; independent assessed project  
**Estimated learner study time:** 3–4 hours plus remediation  
**Input:** Fixture C, version 1 (28 synthetic bytes)  
**Assessment status:** Not assessed; no learner score, veto or live observation is pre-filled.

> Read the [project orientation](README.md) and [project acceptance criteria](project-acceptance-criteria.md) before beginning. Complete Sections 1–9 and save or submit your independent report before reading Section 10 (assessor key). Do not use the key as your working procedure. The provided schema is allowed; the expected answers are not. 

## 1. Scenario, purpose and learning outcomes

A colleague supplies a fictional fixed-length instrument record and its representation contract. You are responsible for translating the bytes into a human-readable data sheet, checking the calculations, identifying incomplete or invalid inputs, and communicating what the evidence does and does not establish. The instrument is fictional; these bytes are an original teaching fixture, not a real packet, executable, image, customer record or machine measurement.

This project integrates all twelve lessons and both laboratories. The central engineering skill is to separate raw data from its interpretation: a byte sequence has no uniquely determined application meaning without a contract specifying width, signedness, scale, encoding or byte order. An apparently plausible numerical value is insufficient if it was produced under the wrong contract. Your report must let another person reproduce the results directly from the supplied bytes without access to your machine.

After independently completing the project, you should be able to:

- Establish and validate a representation contract, reconstruct an offset map, and detect truncation without filling missing bytes.
- Convert decimal, binary and hexadecimal values; derive representable ranges; compare exact raw capacities using decimal and binary units.
- Decode unsigned and signed integers and analyze fixed-width arithmetic, including independent carry, borrow and overflow decisions.
- Decode fixed-point and IEEE binary32/binary64 fields; calculate rounding error and classify special values.
- Decode and re-encode UTF-8 scalar values and identify malformed byte sequences.
- Compare a file signature at a declared offset without claiming structural validity, authenticity or safety from the prefix alone.
- Produce a reproducible engineering report, negative-test records, independent checks and an honest correction history.

This is an assessed manual engineering project, not a software development assignment. No parser implementation, Python program, cloud resources, API calls, external downloads, real instrument access or production deployment is required. The later final module gate is independent of this project.

## 2. Entry gate and independent working agreement

Before starting, demonstrate mastery of the twelve theoretical lessons, complete the [guided laboratory A](../Labs/01-decode-a-binary-and-hex-data-sheet-guided-lab.md) and score 2 on the independent competencies in [laboratory B](../Labs/02-independent-practice-and-evidence.md). Resolve remaining discrepancies using fresh cases. Read the [laboratory safety guide](../Labs/README.md). Review the rubric AC1–AC12 and understand both vetoes and the fresh-variation requirement. Review the [module README](../README.md) and [learning notes](../learning-notes.md) for prerequisite and progress records.

Use reference tables, formulas, paper, a local calculator and a text editor. A calculator may cross-check your manual working; it must not replace your explanation. Record any substantive hint, guided solution or key exposure. If you have already seen the answers, the affected tasks require fresh independent demonstration. A reviewer may withhold solutions and ask you to explain your reasoning.

Suggested time allocation (adjust without skipping competencies): P1 20 min; P2 25 min; P3 40 min; P4 35 min; P5 35 min; P6 25 min; P7 35 min. This totals 215 minutes (3 h 35 min); remediation is additional. Stop when tired or uncertain and resume from recorded evidence, not from guessed answers.

### Entry declaration — fill before work

| Requirement | Learner evidence / status |
|---|---|
| Lesson 01–12 mastery | Not assessed |
| Guided lab complete; corrections understood | Not assessed |
| Independent lab score 2; vetoes passed | Not assessed |
| Orientation and rubric read | Not assessed |
| Date, environment and authorized scope | To record |
| Independence declaration and any prior key exposure | To record |
| Optional live tool availability | Pending / to record |

Do not start the assessed attempt if prerequisite competencies or safety conditions remain unresolved. An unavailable live tool does not prevent paper project work; it remains pending for the separate mandatory final module live gate.

## 3. Safe environment, authorization and evidence

Work offline in a private paper folder or a new disposable directory on a personal or explicitly approved account without administrator privileges. No installation, drivers, programming dependencies, online converters, external binaries, cloud services, GPU, elevated shell, hardware modification or network capture. Do not inspect unrelated files, secrets, live device memory, physical disks or untrusted executables. Do not run or open a `.bin` file as an application, and do not open signature samples as images. The optional procedure in Section 8 creates only a tiny known data file in a fresh directory and then reads it.

Before each command establish the current directory, verify the exact target, and ensure it is new and belongs to you. Stop on permission prompts, ambiguous paths, existing file collisions, unexpected behavior or unknown input. Do not bypass restrictions, overwrite an existing file or use a deletion command. Use paper fallback and record the blocker instead. Clean up through the GUI only after verifying ownership and retaining necessary evidence; no cleanup action is mandatory.

Use these evidence labels consistently:

| Label | Meaning | Example in this project |
|---|---|---|
| Supplied / synthetic | Provided data, contract or expected reference result | Fixture C v1 and the assessor key |
| Derived / inferred | Your calculation or conclusion from explicit assumptions | An unsigned value derived from a declared width |
| Observed | Actual result from a tool you ran in the authorized environment | A local hex dump of the synthetic copy |
| Unknown / pending | Missing metadata, inaccessible tool or unresolved result | Intended interpretation of an isolated byte |

Synthetic data can have an observed inspection result, but its origin remains synthetic. Paper-only activity is valid manual project evidence, not observed tool evidence. Keep original input, initial attempt, corrected work and retest separate. Preserve the bytes exactly; do not edit a dump to fit a key. Redact private paths, usernames and identifiers when sharing evidence. Do not fabricate logs, dates, results or approvals. An honest unresolved discrepancy may prevent score 2 even if the evidence-integrity veto passes.

## 4. Fixture C — immutable source and field contract

The following is the exact supplied record, in increasing byte offset. Offset labels are hexadecimal and are not data bytes. Each pair of hex digits is one byte. No hidden padding, header, checksum or trailer is implied.

```text
0000  5A 81 00 80 80 00 00 00 C0 3F C0 04 00 00 00 00
0010  00 00 34 41 F0 9F 98 80 5A 40 40 FE
```

Record length is declared as 28 bytes. Verify it yourself. The first row has offsets `00` through `0F`, the second starts at `10` (decimal 16). The final valid offset is to be confirmed in P1. Field identifiers are labels, not literal byte values. Field B is not the unit B (byte); field Q is not the negative-test sample Q.

### 4.1 Interpretation contract

| Field | Start offset (hex) | Length (B) | Declared contract |
| --- | --- | --- | --- |
| U | 00 | 1 | unsigned8 |
| S | 01 | 1 | signed8 two’s complement |
| L | 02 | 2 | unsigned16 LE |
| B | 04 | 2 | unsigned16 BE |
| F | 06 | 4 | IEEE binary32 LE |
| D | 0A | 8 | IEEE binary64 BE |
| Q | 12 | 1 | unsigned8 fixed-point, f=3 (scale 1/8) |
| T | 13 | 6 | UTF-8 without BOM or newline |
| X | 19 | 1 | signed8 operand |
| Y | 1A | 1 | signed8 operand; unsigned raw byte when specified |
| Z | 1B | 1 | unsigned8 operand |

LE = little-endian; BE = big-endian. Signed integer fields use two's complement. For single-byte values, multibyte order is not applicable. Floating-point fields are standard IEEE interchange encodings in the specified serialized order, not native in-memory guesses. The text field is a byte sequence, not an integer. Field Y is signed8 unless an operation explicitly requests the unsigned interpretation of its raw byte.

The following field layout shows lengths, not decoded values. Draw your own complete map with the start and last offsets in your report.

```text
Increasing byte offsets →
[U:1][S:1][L:2][B:2][F:4][D:8][Q:1][T:6][X:1][Y:1][Z:1]
                    each length is in bytes
```

For a positive-width field starting at offset o, width w, and a complete record of length L, verify o ≥ 0, w ≥ 1 and o + w ≤ L. Last occupied offset = o + w − 1. Adjacent fields must meet at the next offset with no overlap or gap. The contract applies only to this exercise, not arbitrary records with similar bytes.

## 5. Independent implementation milestones P1–P7

Complete the work in this section without reading the key. The instructions state what evidence is required, not the solutions. Record formulas, intermediate arithmetic, declared interpretation, result, units and a separate verification route. Use the blank worksheets in Section 7. You may organize the final report differently if every required item is traceable.

### P1 — Establish contract (AC1, AC11, AC12)

1. Declare Fixture C v1, synthetic origin, length and scope. Copy the exact bytes and label each offset in hexadecimal and decimal. Count each row independently.
2. Construct an 11-row map: field, start offset (hex and decimal), width, last offset, exact bytes, interpretation contract. Include explicit not-applicable entries rather than leaving relevant metadata unstated.
3. Verify total widths and consecutive boundaries. Compare the final occupied offset with record length minus one. Confirm every byte is covered exactly once.
4. Preserve the source copy separately from any negative test. Identify missing data as unknown rather than filling with zeros or inferring it from neighboring bytes.

**Output:** scope statement, exact listing, field map and boundary calculations. **Second check:** count raw bytes independently of summing field widths.

### P2 — Number systems and capacity (AC2, AC3, AC4)

- Extract U. Convert to unsigned decimal, eight-bit binary, hexadecimal, and two nibbles. Show the positional-weight derivation and recombine the nibbles independently.
- Extract S. Interpret its raw code as unsigned8 and then signed8. Show the signed calculation using both the negative most-significant weight and unsigned-minus-modulus when applicable. Explain why signedness changes meaning, not bytes.
- Derive unsigned8, signed8 and unsigned16 minima and maxima from their widths. Identify pattern counts and explain why a maximum is not the count. Record endpoint patterns.
- Calculate the raw storage of 4096 exact copies of this record in B, kB and KiB. Compare with an allowance of 112 kB using exact bytes; calculate surplus or shortfall and state whether the capacity is sufficient. Assume no padding, metadata, compression or allocation overhead; do not infer actual available storage from a nominal number.

**Reference formulas:** unsigned n-bit range 0 through 2^n−1; signed n-bit range −2^(n−1) through 2^(n−1)−1. One kB = 1000 B, one KiB = 1024 B, one B = 8 bits. Round only a display when necessary; preserve exact values for capacity decisions.

**Output:** conversion/range worksheet and capacity verdict. **Second check:** reverse each conversion; reconstruct the byte count from the reported units.

### P3 — Ordering and integer arithmetic (AC4, AC5, AC9)

- Decode L and B separately under their actual declared byte order. Reconstruct each logical hexadecimal word and calculate the base-256 value. Draw increasing-offset diagrams for both.
- Intentionally decode L under the incorrect BE assumption as a separate negative test. Compare with the correct decode; explain why changed metadata, not changed bytes, produces a different value. Never reverse the entire record or reverse bits within a byte.
- Extract X, Y and Z and write their eight-bit patterns and declared interpretations. Reuse Y's raw byte as unsigned only for the unsigned operations specified below.

| Operation | Interpretation | Required analysis |
| --- | --- | --- |
| X + Y | signed8 | Exact signed sum, stored code, final carry, signed overflow |
| X − Y | signed8 | Exact signed difference, stored code, final borrow, signed overflow |
| Z + Y | unsigned8 | Exact unsigned sum, stored code, final carry, unsigned overflow |
| Z − Y | unsigned8 | Exact unsigned difference, stored code, final borrow, unsigned range violation |

For every operation show eight bit-column steps, starting with the least significant bit, incoming carry or borrow zero. For addition use total t = a + b + c; write t mod 2 and carry floor(t/2). For subtraction compute t = a − b − d; if negative, add 2 and borrow 1; otherwise borrow 0. Separately compute the exact decimal result under the selected signedness; compare with the appropriate representable interval. Retain only the low eight bits for the stated modular model. Decode those bits under the same interpretation and state whether they preserve the mathematical result. Distinguish unsigned overflow or underflow from signed overflow, and final carry or borrow from a processor-specific flag. A modular pattern is a mathematical model here, not a claim that every runtime wraps.

As an additional boundary exercise, explain the meaning of raw byte `80` under signed8 and unsigned8. Show both positional interpretations. 

**Output:** endianness diagram, wrong-order case, four complete arithmetic traces and dual-interpretation boundary check. **Second check:** independently calculate exact arithmetic and the nonnegative remainder modulo 256. Verify overflow by range; use signed sign-rule reasoning as an additional check.

### P4 — Fractional values (AC3, AC6)

- Decode Q with its declared unsigned8 fixed-point format and fractional count f=3. Compute the integer code, scale, value, range and resolution. Use fractional position weights to verify the value independently.
- Approximate exact decimal 0.2 under nearest rounding in that same format: calculate the scaled target, compare adjacent integers, choose the nearest (ties-to-even if a tie occurs), check range, compute reconstructed value and signed error (stored minus target). No implicit clipping or wrapping. Explain why the stored value is approximate.
- Decode F and D separately. Restore the logical bit order from their declared byte orders, split sign/exponent/fraction with correct widths, calculate exponent bias and unbiased exponent, recover the fraction value and normal significand. Classify each field. Reconstruct the original logical hex word and serialized bytes as the second check.
- Compute raw storage of 4096 binary32 elements and 4096 binary64 elements in B and KiB. Compare their storage under equal element count; no inference about actual allocation, speed or accuracy without further evidence.

Use x = I × 2^(-f) for fixed point. For normal floating-point numbers use x = (−1)^s × (1 + F/2^p) × 2^(e−bias), where F is the unsigned fraction field, p is the fraction width and e the stored unsigned exponent. Binary32 has 1 sign, 8 exponent and 23 fraction bits; bias 127. Binary64 has 1 sign, 11 exponent and 52 fraction bits; bias 1023. Apply the hidden leading one only to normal values. Special exponent classes are evaluated in P5.

**Output:** fixed-point calculations and error, two full float field diagrams and memory comparison. **Second check:** exact fractional weights and reconstruction of field bits; invert the memory calculation.

### P5 — Special encodings and text (AC7, AC8)

Classify these logical binary32 hex words (not byte-order-unspecified dumps): `00000000`, `80000000`, `00000001`, `7F800000`, `7FC00000`. Extract sign, exponent and fraction; identify the value class and any relevant sign or exact value. Explain why NaN and infinity are not ordinary finite values. Do not assume a particular exception/trap behavior.

In an educational binary format with three total significant bits, show the two representable neighbors of exact 1.125 and explain nearest-even selection using the last retained significant bit. This is not binary32 arithmetic. Explain why exact decimal 0.1 has a nonterminating binary expansion using the reduced denominator. A displayed decimal does not prove exact storage.

Extract exactly the six bytes of T. Group by UTF-8 prefix, count bytes per scalar, strip prefix bits and reconstruct the Unicode scalar values. Include the four-byte scalar. Check each scalar lies within the Unicode scalar range and is encoded in its shortest form; reject surrogates. Re-encode every scalar and compare the entire six-byte sequence. Report scalar count and byte count separately; do not equate either with glyphs or LLM tokens.

Validate the independent malformed sequences `80`, `C0 AF` and `F4 90 80 80` under strict UTF-8. Explain the rule each violates. Do not substitute replacement characters and report success. Distinguish valid encoded text from meaning or rendering.

**Output:** five-word classification table, nearest-even explanation, repeating-fraction explanation, UTF-8 payload map and three rejection rationales. **Second check:** classify from exponent/fraction fields and reconstruct the text byte sequence from scalar values.

### P6 — Negative testing (AC9, AC10)

Perform the following five groups on paper or separate synthetic copies, never by modifying the source file. Each has an explicit tested predicate: for example, exact record length, contract-consistent decoding or exact signature match. Pass/fail/indeterminate refers to that predicate, not whether the learner completed the exercise. An expected failure correctly diagnosed is successful negative-test performance.

| Group | Test input and task | Evidence to record |
|---|---|---|
| N1 — Truncated record | Remove the final `FE` from a separate copy of C, leaving 27 bytes. Check the complete-record contract and identify which field is unavailable. | Available length, required length, failed field boundary and partial interpretation limits |
| N2 — Wrong byte order | Reuse L's exact bytes under a BE assumption; compare with declared LE. | Both calculations, metadata change, no invented corruption |
| N3 — Missing metadata | Isolated `81`, one byte with no declared encoding or signedness. | Two plausible interpretations, why intended meaning cannot be selected |
| N4 — Signature | Compare P, Q and R below against the PNG signature at offset 0. | Length, every compared byte, first mismatch or missing byte, exact-match and complete-format limitations |
| N5 — Encoding | `F0 9F 98` under UTF-8. | Lead-byte requirement, actual length and validity decision |

Signature samples (labels P, Q and R are test names, not project fields):

```text
P: 89 50 4E 47 0D 0A 1A 0A
Q: 89 50 4E 47 0D 0A 1A
R: 89 50 4E 47 0D 0A 1A 0B
```

The required PNG signature at datastream offset zero is `89 50 4E 47 0D 0A 1A 0A`. A match alone cannot establish valid chunks, integrity, authenticity or safety. Do not execute or open these samples as images. Compare actual bytes, not case-sensitive hex strings. For N1 do not assume the removed value when decoding the truncated copy, even if the original value is known. For N3 report the intended interpretation as unknown. For N5 a valid prefix is not proof of a complete scalar.

Reproduce each failure category with a different small paper example. Record your chosen input, predicate, expected outcome, calculation and actual manual conclusion separately. These are negative-test transfer checks, not a replacement for the required post-attempt fresh variation. Avoid inventing production observations.

**Output:** five-group decision table (expand N4 into three rows), three malformed UTF-8 decisions from P5, five additional paper variations, rationale, assumptions and uncertainty. **Second check:** compare boundaries and bytes independently of the first conclusion.

### P7 — Reproduce and review (AC11, AC12; all criteria)

Complete the initial report and save it privately or submit to a reviewer before reading Section 10. Cross-check every field with an independent mathematical route. Include a source version, exact slice, metadata, first result, second result, discrepancy and correction status. A second check is not merely copying the first result or asking the same calculator twice. For arithmetic, use decimal range and modular calculations separately from the bit-column trace. For text, re-encode the scalar sequence. For floats, reconstruct bits from sign, exponent and fraction and compare to the original serialized bytes. For fixed point, compare scaled integer and fractional weights. For capacity, reverse the conversions.

Optional local inspection is explained in Section 8; mark Pending if not performed. After saving the attempt, compare with the key, investigate mismatches, log corrections, complete fresh tests and evaluate the rubric. Do not conceal an unresolved mismatch. Include at least two explicit limitations (for example, synthetic origin and lack of format-aware validation), safe next actions and a cleanup declaration. The final report must distinguish initial independent performance from remediation.

## 6. Verification methodology and engineering controls

The following matrix lists independent reasoning routes, not answers. Apply each route to the declared format and width. Retain exact rational quantities where possible. An expected result supplied by the exercise author is not a measurement of your platform.

| Subject | Primary method | Independent check |
| --- | --- | --- |
| Unsigned value | Bit weights | Grouped hexadecimal and inverse conversion |
| Signed value | Unsigned minus modulus | Negative MSB weight; recover original code |
| Byte order | Base-256 expansion | Logical word reconstruction and reverse serialization |
| Arithmetic | Bit-column trace | Exact decimal result, interval and modulo check |
| Fixed point | Scaled integer | Fractional positional weights; compare adjacent grid points |
| FP32/FP64 | Sign, bias and fraction | Rebuild exponent and fraction bits from value and compare original bytes |
| UTF-8 | Strip prefixes and join payload | Re-encode scalar values, compare sequence and count |
| File signature | Byte-by-byte match at offset 0 | Verify length and independent eight-byte comparison |
| Units | Convert to exact bytes | Multiply result by destination factor; verify raw-only assumption |
| Negative tests | Declared predicate | Separate boundary/metadata/prefix test and fresh paper variant |

If your second result differs, first check offset base, row boundaries, width, raw byte count, signedness, byte order, exponent bias, fraction width, scale, rounding and encoding. Verify calculator base and display settings. Recompute without changing the input. If the mismatch remains, record the unresolved status and consult the relevant lesson or authorized reviewer. Do not assign score 2 to an unresolved required result.

## 7. Learner report and blank worksheets

Use one Markdown document or paper notebook with meaningful headings, optional scans of your own calculations, and a clear evidence index. Store learner work privately, not as new canonical curriculum files. These worksheets may be copied into your report. Blank entries are intentionally unassessed; do not mark them correct until demonstrated. The report must stand alone from the assessor's point of view.

### 7.1 Report organization

1. Scope and source version, date, environment, authorized activity, independent working declaration.
2. Immutable source listing and representation contract; complete offset/width map and boundary proof.
3. Number-system, range, capacity and arithmetic workings.
4. Fixed-point and floating-point diagrams and calculations; special-value classification and rounding.
5. UTF-8 byte and scalar map, re-encoding, invalid input checks.
6. Negative-test decisions and uncertainty; five fresh paper failure variants.
7. Field-by-field verification, actual evidence status, initial submission, discrepancy and correction history.
8. Acceptance self-review, fresh independent variation, limitations, safe next action and cleanup declaration.

### 7.2 Annotated field map

| Field | Start hex / decimal | Width B | Last offset | Raw bytes | Contract | Derived result | Check reference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U | — | — | — | — | — | — | — |
| S | — | — | — | — | — | — | — |
| L | — | — | — | — | — | — | — |
| B | — | — | — | — | — | — | — |
| F | — | — | — | — | — | — | — |
| D | — | — | — | — | — | — | — |
| Q | — | — | — | — | — | — | — |
| T | — | — | — | — | — | — | — |
| X | — | — | — | — | — | — | — |
| Y | — | — | — | — | — | — | — |
| Z | — | — | — | — | — | — | — |

### 7.3 Base conversion, range and capacity worksheets

| Task | Manual workings | Result / units | Independent check |
| --- | --- | --- | --- |
| U decimal / binary / hex / nibbles | — | — | — |
| S signed and unsigned | — | — | — |
| Unsigned8 range and count | — | — | — |
| Signed8 range and count | — | — | — |
| Unsigned16 range and count | — | — | — |
| 4096 copies: B / kB / KiB | — | — | — |
| 112 kB allowance and verdict | — | — | — |
| 4096 FP32 elements | — | — | — |
| 4096 FP64 elements | — | — | — |
| Raw storage comparison | — | — | — |

### 7.4 Arithmetic trace template

Copy the eight rows for each of the four specified operations. Use a carry column for addition and a borrow column for subtraction; never interpret a final carry as signed overflow by itself. Record operand interpretations before starting.

| Bit i (LSB=0) | a_i | b_i | Incoming c/d | Column total t | Output bit | Outgoing c/d |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | — | — | — | — | — | — |
| 1 | — | — | — | — | — | — |
| 2 | — | — | — | — | — | — |
| 3 | — | — | — | — | — | — |
| 4 | — | — | — | — | — | — |
| 5 | — | — | — | — | — | — |
| 6 | — | — | — | — | — | — |
| 7 | — | — | — | — | — | — |

| Operation | Exact result | Stored 8-bit pattern / hex | Decoded stored value | Final carry or borrow | Overflow / range violation | Independent check |
| --- | --- | --- | --- | --- | --- | --- |
| X+Y signed | — | — | — | — | — | — |
| X−Y signed | — | — | — | — | — | — |
| Z+Y unsigned | — | — | — | — | — | — |
| Z−Y unsigned | — | — | — | — | — | — |

### 7.5 Fractional and special-value worksheets

| Q task | Working / result | Second check |
| --- | --- | --- |
| Code and scale | — | — |
| Decoded value | — | — |
| Min / max / step | — | — |
| Scaled 0.2 target | — | — |
| Nearest candidates and selection | — | — |
| Reconstructed value and signed error | — | — |

| Float field | Raw bytes | Logical word | s | e (bits and value) | Bias / actual exponent | Fraction bits / value | Significand / class / value | Re-encoded bytes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F | — | — | — | — | — | — | — | — |
| D | — | — | — | — | — | — | — | — |

| Logical binary32 word | Sign | Exponent | Fraction | Classification and rationale |
| --- | --- | --- | --- | --- |
| 00000000 | — | — | — | — |
| 80000000 | — | — | — | — |
| 00000001 | — | — | — | — |
| 7F800000 | — | — | — | — |
| 7FC00000 | — | — | — | — |

Draw both floating-point field maps with bit widths and logical orientation. Record the toy rounding neighbors and tie selection, the explanation of repeating 0.1, and any limits on implementation-dependent behavior.

### 7.6 UTF-8 worksheet

| Scalar index | Start / last offset | Raw bytes | Prefix and payload groups | Scalar value (U+ notation) | Re-encoded bytes | Validity |
| --- | --- | --- | --- | --- | --- | --- |
| First | — | — | — | — | — | — |
| Next (extend as needed) | — | — | — | — | — | — |

Record total bytes and total scalars separately. Validate each malformed input in P5 using the negative-test template below.

### 7.7 Negative-test worksheet

| Test | Predicate | Expected outcome before test | Actual manual conclusion / observed result | Evidence and rationale | Uncertainty / next action |
| --- | --- | --- | --- | --- | --- |
| N1 | — | — | — | — | — |
| N2 | — | — | — | — | — |
| N3 | — | — | — | — | — |
| N4-P | — | — | — | — | — |
| N4-Q | — | — | — | — | — |
| N4-R | — | — | — | — | — |
| N5 | — | — | — | — | — |
| P5: 80 | — | — | — | — | — |
| P5: C0 AF | — | — | — | — | — |
| P5: F4 90 80 80 | — | — | — | — | — |

Copy the same template for five distinct fresh paper variants. Do not invent observed tool output. Record which check fails, not merely “bad input”.

### 7.8 Reproducibility and correction record

| Field / task | First method and result | Second method and result | Source / evidence label | Discrepancy | Resolution / retest |
| --- | --- | --- | --- | --- | --- |
| U | — | — | — | — | — |
| S | — | — | — | — | — |
| L | — | — | — | — | — |
| B | — | — | — | — | — |
| F | — | — | — | — | — |
| D | — | — | — | — | — |
| Q | — | — | — | — | — |
| T | — | — | — | — | — |
| X | — | — | — | — | — |
| Y | — | — | — | — | — |
| Z | — | — | — | — | — |

| Date / task | Initial result | Root cause | Corrected explanation | Fresh input / contract | Independent result / second check | Reviewer or self-assessment status |
| --- | --- | --- | --- | --- | --- | --- |
| To record | — | — | — | — | — | — |

Preserve the initial report unchanged after saving. Record later corrections in a new revision or appendix. Record whether help was used, whether the key was opened early, and what remains unresolved. Reference exact sections and worksheet row IDs in your rubric.

## 8. Optional authorized local inspection

This is optional for the project. Paper decoding can satisfy manual project criteria, but it cannot establish live-tool proficiency. The final module practical gate requires separate actual evidence. Reuse the safety procedures from the lab guide; these fixed recipes are not programming lessons. Choose only one platform branch and use it only in a verified new disposable directory containing no target file. Read local help first, and stop if the shell or permissions are unfamiliar. No installation or elevation. Inspect only `fixture-c.bin` that you create from the exact source bytes. Do not execute it. Do not save the textual hex listing as a binary file; those are different bytes.

### Windows PowerShell 5.1 or 7

Confirm the directory is an approved empty filesystem folder and neither target nor any conflicting entry exists. `CreateNew` is deliberately used so an existing target cannot be overwritten. The byte-array and stream syntax are supplied recipes, not required programming knowledge.

```powershell
Get-Location
$bytes = [byte[]](0x5A,0x81,0x00,0x80,0x80,0x00,0x00,0x00,0xC0,0x3F,0xC0,0x04,0x00,0x00,0x00,0x00,0x00,0x00,0x34,0x41,0xF0,0x9F,0x98,0x80,0x5A,0x40,0x40,0xFE)
$path = Join-Path (Get-Location).Path 'fixture-c.bin'
try {
    $stream = [System.IO.File]::Open($path, [System.IO.FileMode]::CreateNew)
    try { $stream.Write($bytes, 0, $bytes.Length) } finally { $stream.Dispose() }
    Format-Hex -LiteralPath ./fixture-c.bin -ErrorAction Stop
    (Get-Item -LiteralPath ./fixture-c.bin -ErrorAction Stop).Length
} catch { throw }
```

Check the path before proceeding beyond the first line; if you cannot confirm it, stop. Do not use `-Force`. Output formatting differs by PowerShell version; compare the byte sequence and count rather than the preview or column width.

### Linux/macOS Bash or compatible POSIX shell

Run `pwd` first and verify the folder before executing the remaining recipe. `set -C` (noclobber) protects against overwriting regular existing files with redirection in this subshell; it is not a replacement for the new-folder/no-target requirement. `&&` prevents proceeding to inspection when the writing command fails. Each octal escape in `printf` creates one byte; you need not learn octal for this project.

```sh
pwd
( set -C; printf '\132\201\000\200\200\000\000\000\300\077\300\004\000\000\000\000\000\000\064\101\360\237\230\200\132\100\100\376' > fixture-c.bin ) &&
    od -A x -t x1 -v fixture-c.bin &&
    wc -c < fixture-c.bin
```

`od -A x` uses hexadecimal offsets; `-t x1` selects one-byte hex groups; `-v` prevents suppression of repeated rows. `wc -c` counts bytes. The expected output is 28 bytes with the exact source sequence in Section 4; tool formatting may differ. If a creation or inspection step fails, do not inspect a pre-existing target, retry with elevated rights or silently switch data. Record the failure and use paper or a new authorized folder. A known, approved GUI hex viewer is an alternative if exact data-only creation is possible; otherwise paper fallback is sufficient for this project.

### Live evidence record (leave pending until actually performed)

| Item | Learner record |
|---|---|
| Date, platform, shell and tool version | Pending |
| Verified authorized disposable folder (redacted) | Pending |
| Target, source version and actual command | Pending |
| Actual byte listing and actual count | Pending |
| Comparison against immutable fixture | Pending |
| Error / limitation and safe next step | Pending |
| Cleanup or retention decision | Pending |

For paper work write “manual/synthetic; live inspection pending”. For successful local work write “synthetic source, observed inspection” and include unaltered output with private identifiers redacted. Do not claim that a matching local file is a real instrument record. No live outcome is pre-populated.

## 9. Submission, remediation and acceptance

Save the initial independent report before opening Section 10. Then compare, resolve errors and use the [complete acceptance rubric](project-acceptance-criteria.md). Include the date, reviewer or self-assessment label, evidence locations and remediation status. Recalculate each corrected result and retest the affected concept with new input. A revision after seeing the key alone is not independent evidence.

Even with a correct initial report, complete a fresh numeric field and a fresh UTF-8 or signature case, selected before seeing expected outputs. A reviewer may select and withhold the answers. If alone, write down the fresh inputs, format contracts and tasks first, solve independently, save the work, verify by two reasoning routes and label self-assessed. Do not use Fixture A/B or the later final fixture as the fresh project variation. Any new misconception reopens affected criteria; retain earlier failures. Record all previously provided help or key exposure.

### Acceptance summary (blank; authoritative scoring definitions are in the rubric)

| Criterion | Score | Evidence location | Reviewer/date | Remediation / retest |
| --- | --- | --- | --- | --- |
| AC1 — Contract and offsets | Not assessed | — | — | — |
| AC2 — Base conversions and widths | Not assessed | — | — | — |
| AC3 — Units and sizing | Not assessed | — | — | — |
| AC4 — Signed/unsigned and boundaries | Not assessed | — | — | — |
| AC5 — Arithmetic | Not assessed | — | — | — |
| AC6 — Fractional representation | Not assessed | — | — | — |
| AC7 — Floating-point exceptions | Not assessed | — | — | — |
| AC8 — Text encoding | Not assessed | — | — | — |
| AC9 — Byte order and signature | Not assessed | — | — | — |
| AC10 — Negative testing | Not assessed | — | — | — |
| AC11 — Verification and reproducibility | Not assessed | — | — | — |
| AC12 — Engineering communication | Not assessed | — | — | — |

| Mandatory requirement | Status / evidence |
|---|---|
| All 12 criteria independently score 2 (24/24) | Not assessed |
| Safety veto | Not assessed |
| Evidence-integrity veto | Not assessed |
| Fresh numeric and UTF-8/signature variation | Not assessed |
| Optional live inspection | Pending |
| Final project acceptance | Not assessed |

A safety or evidence-integrity failure vetoes acceptance regardless of score. Stop and remediate safely; retain the original failure record. If assessment or necessary evidence is missing, keep the decision pending. Scores 0 or 1 require correction and fresh demonstration. Only all 12 scores of 2, both vetoes passed and completed independent fresh variation permit project acceptance. Paper work can satisfy project numerical and conceptual requirements, but the separate final module live-tool gate cannot be waived. A project pass is not completion of Stage 0 or an external certification.

---

## 10. Assessor key — open only after independent submission

> Stop here until your complete initial report has been saved or submitted. The following is expected synthetic ground truth for checking, not actual learner performance, a live transcript or evidence of acceptance. If you have read it prematurely, obtain fresh cases for the affected competencies.

### 10.1 P1 — source and field map

| Field | Start hex | Start decimal | Width B | Last hex | Exact bytes |
| --- | --- | --- | --- | --- | --- |
| U | 00 | 0 | 1 | 00 | 5A |
| S | 01 | 1 | 1 | 01 | 81 |
| L | 02 | 2 | 2 | 03 | 00 80 |
| B | 04 | 4 | 2 | 05 | 80 00 |
| F | 06 | 6 | 4 | 09 | 00 00 C0 3F |
| D | 0A | 10 | 8 | 11 | C0 04 00 00 00 00 00 00 |
| Q | 12 | 18 | 1 | 12 | 34 |
| T | 13 | 19 | 6 | 18 | 41 F0 9F 98 80 5A |
| X | 19 | 25 | 1 | 19 | 40 |
| Y | 1A | 26 | 1 | 1A | 40 |
| Z | 1B | 27 | 1 | 1B | FE |

Row counts: 16 + 12 = 28 B. Sum of field widths = 1+1+2+2+4+8+1+6+1+1+1 = 28 B. Last offset = 28−1 = 27 decimal = `1B`. Each field starts where the preceding field ends plus one, so the map covers offsets `00`–`1B` exactly once. For example T starts at `13` (19 decimal), occupies six bytes and ends at `18` (24 decimal); the next field starts at `19` (25 decimal). This verifies bounds without inferring any hidden bytes.

### 10.2 P2 — base conversion, ranges and sizing

U = `5A`. Hex 5 = `0101`, A = `1010`; concatenate `01011010`. Decimal = 5×16+10=90. Independent bit weights: 64+16+8+2=90. Nibbles are 5 and A; width remains eight bits. S = `81` = `10000001`, unsigned 128+1=129, signed 129−256=−127. Negative-MSB check: −128+1=−127.

| Format | Min | Max | Count | Endpoint patterns |
| --- | --- | --- | --- | --- |
| unsigned8 | 0 | 255 | 256 | 00000000 / 11111111 |
| signed8 | -128 | 127 | 256 | 10000000 / 01111111 |
| unsigned16 | 0 | 65535 | 65536 | 0000 / FFFF (hex) |

Derivations: unsigned max sums all powers from 2^0 to 2^(n−1), giving 2^n−1; signed minimum is −2^(n−1), maximum sums the lower n−1 weights. There are 2^n patterns in either mapping. In particular 255 is a maximum, not the 256-pattern count.

Capacity = 4096×28 = 114,688 B. Divide by 1000 → 114.688 kB; divide by 1024 → 112 KiB. Independent inverse checks: 114.688×1000 = 112×1024 = 114,688 B. Allowance 112 kB = 112,000 B, shortfall = 2,688 B. Insufficient under the no-overhead assumption. Equal displayed numbers 112 do not imply equal units. The exact raw size does not establish actual disk usage.

### 10.3 P3 — endianness and arithmetic

```text
Offset:        02  03           04  05
Raw bytes:     00  80           80  00
Order:           LE               BE
Logical word:    8000             8000
```

L: 0×256^0 + 128×256^1 = 32768. B: 128×256^1 + 0×256^0 = 32768. Independent check: logical `8000` = 8×16^3 = 32768; serializing in respective orders recovers the original bytes. Wrong-order L as BE: 0×256+128 = 128 (`0080`). Bytes are unchanged, interpretation is wrong relative to the contract. `80` alone is 128 unsigned or −128 signed8; the sign bit has weight −128 only under the signed contract.

X and Y are `40` = `01000000` = +64 signed8. Y also equals 64 unsigned8. Z = `FE` = `11111110` = 254 unsigned8. The following traces operate on raw bit patterns; interpretation determines the exact mathematical result and overflow verdict. For subtraction final borrow here refers to manual unsigned-column borrow, not architecture flags.

#### X + Y (signed8)

Raw patterns: `01000000 + 01000000`. Work from bit 0 to bit 7.

| i | a | b | Incoming carry | t | Output | Outgoing carry |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | 1 | 1 | 0 | 2 | 0 | 1 |
| 7 | 0 | 0 | 1 | 1 | 1 | 0 |

Exact result = 128; stored pattern = `10000000` (`80`), decoded as -128 under the declared interpretation. Final carry = 0. Signed overflow: yes. Independent decimal check: 128 mod 256 = 128.

#### X − Y (signed8)

Raw patterns: `01000000 − 01000000`. Work from bit 0 to bit 7.

| i | a | b | Incoming borrow | t | Output | Outgoing borrow |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | 1 | 1 | 0 | 0 | 0 | 0 |
| 7 | 0 | 0 | 0 | 0 | 0 | 0 |

Exact result = 0; stored pattern = `00000000` (`00`), decoded as 0 under the declared interpretation. Final borrow = 0. Signed overflow: no. Independent decimal check: 0 mod 256 = 0.

#### Z + Y (unsigned8)

Raw patterns: `11111110 + 01000000`. Work from bit 0 to bit 7.

| i | a | b | Incoming carry | t | Output | Outgoing carry |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| 2 | 1 | 0 | 0 | 1 | 1 | 0 |
| 3 | 1 | 0 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 0 | 1 | 1 | 0 |
| 5 | 1 | 0 | 0 | 1 | 1 | 0 |
| 6 | 1 | 1 | 0 | 2 | 0 | 1 |
| 7 | 1 | 0 | 1 | 2 | 0 | 1 |

Exact result = 318; stored pattern = `00111110` (`3E`), decoded as 62 under the declared interpretation. Final carry = 1. Unsigned range violation: yes. Independent decimal check: 318 mod 256 = 62.

#### Z − Y (unsigned8)

Raw patterns: `11111110 − 01000000`. Work from bit 0 to bit 7.

| i | a | b | Incoming borrow | t | Output | Outgoing borrow |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| 2 | 1 | 0 | 0 | 1 | 1 | 0 |
| 3 | 1 | 0 | 0 | 1 | 1 | 0 |
| 4 | 1 | 0 | 0 | 1 | 1 | 0 |
| 5 | 1 | 0 | 0 | 1 | 1 | 0 |
| 6 | 1 | 1 | 0 | 0 | 0 | 0 |
| 7 | 1 | 0 | 0 | 1 | 1 | 0 |

Exact result = 190; stored pattern = `10111110` (`BE`), decoded as 190 under the declared interpretation. Final borrow = 0. Unsigned range violation: no. Independent decimal check: 190 mod 256 = 190.

In the signed addition, both inputs are positive and stored `80` has a negative signed interpretation, so signed overflow is confirmed even though final carry is zero. Signed subtraction has equal operand signs and yields zero, no signed overflow. Unsigned addition exceeds 255 and has final carry 1; unsigned subtraction stays within range and has no borrow. Do not treat the overflowed patterns as correct exact mathematical values. A runtime might reject, widen or use another policy instead of modular storage.

### 10.4 P4 — fixed point, floating point and memory

Q = `34` = 3×16+4=52. Unsigned8 f=3, scale = 1/8, x=52/8=6.5. Independent positional check: `00110100` interpreted as `00110.100` = 4+2+1/2=6.5. Resolution = 1/8=0.125. Range 0 through 255/8=31.875. Exact target 0.2 = 1/5; scaled target 8/5=1.6. Adjacent codes 1 and 2, distances 0.6 and 0.4 in code units. Choose 2; both codes fit. Stored value 2/8=0.25, signed error 0.25−0.2=+0.05. Independent check: reconstructed neighbors 0.125 and 0.25 differ from target by 0.075 and 0.05 respectively; 0.25 is nearer. Error is smaller than half a step (0.0625). No tie occurs.

F: raw `00 00 C0 3F` LE → logical `3FC00000`. D: raw `C0 04 00 00 00 00 00 00` BE → logical `C004000000000000`.

#### Field F — normal-number map

```text
Sign | exponent (8 bits) | fraction (23 bits)
0 | 01111111 | 10000000000000000000000
```

Stored exponent e = 127; actual exponent = 127−127 = 0. Fraction field integer F = 4,194,304; fraction F/2^23 = 1/2. Normal significand = 1 + 1/2 = 3/2. Sign factor = 1. Value = 1 × 3/2 × 2^(0) = 1.5. The exponent is neither zero nor all ones, so the class is normal. Independent reconstruction: normalize the magnitude 1.5 to binary scientific notation, use the same biased exponent and fractional bits, concatenate sign/exponent/fraction, obtain `3FC00000` and serialize little-endian to `00 00 C0 3F`. This recovers every original byte.

#### Field D — normal-number map

```text
Sign | exponent (11 bits) | fraction (52 bits)
1 | 10000000000 | 0100000000000000000000000000000000000000000000000000
```

Stored exponent e = 1024; actual exponent = 1024−1023 = 1. Fraction field integer F = 1,125,899,906,842,624; fraction F/2^52 = 1/4. Normal significand = 1 + 1/4 = 5/4. Sign factor = -1. Value = -1 × 5/4 × 2^(1) = -2.5. The exponent is neither zero nor all ones, so the class is normal. Independent reconstruction: normalize the magnitude 2.5 to binary scientific notation, use the same biased exponent and fractional bits, concatenate sign/exponent/fraction, obtain `C004000000000000` and serialize big-endian to `C0 04 00 00 00 00 00 00`. This recovers every original byte.

For F, 1.5 = `1.1`₂ × 2^0. For D, magnitude 2.5 = `1.01`₂ × 2^1, with a negative sign. This independently verifies the normalized significands and exponents. No host byte-order assumption was needed.

4096 binary32 elements ×4 B = 16,384 B = 16 KiB. 4096 binary64 elements ×8 B = 32,768 B = 32 KiB. FP64 needs twice the raw storage under identical element count. Inverse check: 16×1024/4 = 4096 and 32×1024/8 = 4096. No metadata/allocation overhead is included.

### 10.5 P5 — value classes, rounding and UTF-8

| Word | Sign | Stored exponent | Fraction integer | Classification |
| --- | --- | --- | --- | --- |
| 00000000 | 0 | 0 | 0 | Positive zero |
| 80000000 | 1 | 0 | 0 | Negative zero |
| 00000001 | 0 | 0 | 1 | Smallest positive subnormal, 2^-149 |
| 7F800000 | 0 | 255 | 0 | Positive infinity |
| 7FC00000 | 0 | 255 | 4194304 | NaN (one encoding) |

A subnormal has no implicit leading one and uses exponent 1−127=−126; the smallest positive subnormal is 2^-23×2^-126=2^-149. Both zero encodings compare numerically equal under ordinary IEEE equality, but their sign bits differ. Infinity is not the largest finite number; NaN is not an ordinary number and must be classified, not tested by ordinary equality with itself. Exact exception behavior and flags are beyond this project.

Toy three-significant-bit format near 1: adjacent candidates `1.00`₂=1 and `1.01`₂=1.25. Target 1.125=`1.001`₂ is halfway, distance 0.125 from each. Ties-to-even selects `1.00`₂ because the final retained bit is zero. This toy format is not FP32. Exact decimal 0.1=1/10 has denominator 10=2×5 in lowest terms; not a power of two, so its binary expansion repeats (`0.000110011…`₂). Finite binary formats approximate it; output formatting can conceal the difference.

Text field T is `41 F0 9F 98 80 5A` with no BOM or newline. The first and last ASCII bytes are each one scalar. The middle lead byte `F0` requests three continuation bytes.

| Offsets (hex) | Byte sequence | Binary payload groups | Scalar | Re-encoded bytes |
| --- | --- | --- | --- | --- |
| 13 | 41 | 1000001 | U+0041 A | 41 |
| 14–17 | F0 9F 98 80 | 000 / 011111 / 011000 / 000000 | U+1F600 😀 | F0 9F 98 80 |
| 18 | 5A | 1011010 | U+005A Z | 5A |

Middle sequence expanded: `11110000 10011111 10011000 10000000`. Strip `11110`, then the three `10` prefixes; payload integer = 0×64³ + 31×64² + 24×64 + 0 = 126,976+1,536 = 128,512 = `1F600` hex. This scalar is above U+FFFF and at most U+10FFFF, so a four-byte representation is required. Re-encoding its grouped bits with the lead/continuation prefixes reproduces `F0 9F 98 80`. ASCII A = 65 and Z = 90 independently from bit weights. Total text `A😀Z`: three scalar values, six bytes. No claim about actual font rendering or tokenization.

| Malformed sequence | Reason for strict rejection |
| --- | --- |
| 80 | Continuation byte with no lead |
| C0 AF | Overlong attempted representation of U+002F; disallowed lead C0 |
| F4 90 80 80 | Would encode U+110000, above U+10FFFF; second byte after F4 out of permitted range |

### 10.6 P6 — negative-test decisions

| Test | Tested predicate | Expected manual conclusion | Rationale / limitation |
| --- | --- | --- | --- |
| N1 | Exact 28-byte record | Fail | 27 B; Z at 27 decimal requires one byte, 27+1>27. Z unknown; earlier complete fields remain interpretable under their schema. |
| N2 | Use declared LE for L | Fail under wrong BE assumption | Wrong result 128, correct 32768; no evidence of changed/corrupt bytes. |
| N3 | Unique intended interpretation | Indeterminate | 81 can be unsigned 129 or signed −127; absent contract prevents selection. |
| N4-P | Exact PNG signature at 0 | Pass signature only | All 8 match; no required following PNG chunk structure supplied. No full-format or safety conclusion. |
| N4-Q | Exact PNG signature at 0 | Fail — truncated | 7 bytes; final 0A missing at offset 7. |
| N4-R | Exact PNG signature at 0 | Fail — mismatch | 8 bytes, final byte 0B differs from required 0A at offset 7. |
| N5 | Complete well-formed UTF-8 | Fail — truncated | F0 requests 4 total bytes; only 3 available. Missing continuation cannot be inferred. |

The exact signature is eight bytes and belongs at the start of a PNG datastream. A file extension, header match or incomplete prefix is not proof of structural validity, cryptographic integrity or safety. The negative-test variants chosen by the learner have no single fixed key; assess each against its declared predicate using the two independent checks and the rubric. Do not copy the original cases as fresh evidence.

### 10.7 P7 — expected cross-check coverage and review

Every field must have both a correct interpretation and reproducible reasoning. The worked answers above demonstrate verification routes for the supplied data. They cannot substitute for the learner's independently recorded calculations. Confirm the entire exact fixture was preserved, all four traces completed, every negative-test group evaluated, the report saved before key exposure, and the original and revised attempts retained. Optional inspection is assessed from actual output only. If no tool was run, record pending. Any remaining mismatch or missing criterion prevents score 2; any failed veto prevents acceptance. A complete key is not a passing submission.

## 11. Engineering relevance and next-file handoff

The same contract-first approach is useful when investigating data ingestion failures, schema compatibility, network protocol fields, scientific sensor formats, tensor serialization and numerical anomalies in ML pipelines. The synthetic exercise trains the underlying method rather than claiming to implement those systems. Exact units inform capacity sizing, correct integer and float widths prevent misinterpretation, and honest negative tests help distinguish faulty data from faulty decoding. In production, additional requirements would include format-aware validation, authorized access, secure parsing, operational controls and tests at realistic scale; those are beyond this module.

Use the separate acceptance rubric to record AC1–AC12, both vetoes and fresh variation. Only after project acceptance proceed to `../practice-questions.md` when available, then `../module-review-and-mastery-check.md` for the independent final gate. Do not proceed to the next module on project acceptance alone. Retain source, independent report and correction history in your private workspace. All scores and observations remain unassessed until you perform the work.
