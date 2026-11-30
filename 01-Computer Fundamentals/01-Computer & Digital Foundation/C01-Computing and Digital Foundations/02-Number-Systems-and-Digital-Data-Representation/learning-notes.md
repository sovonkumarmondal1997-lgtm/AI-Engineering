# Learning notes — Number Systems and Digital Data Representation

**File:** `learning-notes.md` | **Version:** 1.0 — instructional template

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C01-Computing and Digital Foundations/` |
| Module | `02-Number-Systems-and-Digital-Data-Representation/` |

## 1. Purpose and how to use this file

Read this file after the module-root [README.md](README.md), before lesson 01. This is your reusable reasoning notebook, not another theory lesson, an answer key or a certificate of completion. Its purpose is to help you reconstruct your calculations and explain your decisions without relying on memorized answers. Keep the distributed instructional template unchanged; fill a personal working copy in your private study workspace (or reproduce the tables on paper). This working copy is learner evidence, not an additional required entry in the curriculum tree.

A complete entry lets another reader identify what you started with, how you interpreted it, what you calculated, how you checked it, and what remains uncertain. Use the exact topic filename and an evidence ID of your choice, such as `L01-attempt-01`. Record a separate entry for every concept within a lesson and each lab/project task; the twelve lesson records below are starting indexes, not a limit on entries. Duplicate the reusable entry as often as necessary. Record your own definitions rather than copying the lesson. Keep original errors and corrected attempts separately.

### Study cycle

```text
Prerequisite recall -> State the representation contract
    -> Explain concept in your own words -> Manual calculation
    -> Record expected result -> Perform permitted activity (if needed)
    -> Record actual observation or not observed
    -> Verify independently -> Explain boundary / misconception
    -> Correct errors -> Fresh retest -> Record mastery evidence
```

At the end of each session, explain the most important rule without looking at your notes. On the next study day, repeat with new inputs. If an answer was seen before solving, label the work guided and use a fresh variation. Refer to the associated lesson for the actual teaching and per-topic gate. Do not skip core material or move to the next module based on note completion alone.

### Depth and scope

- **M (master now):** core manual calculations, representation contracts, safe interpretation and evidence handling.
- **I (introductory now):** word conventions, more detailed normalization, IEEE exception behavior, bit transmission/numbering, format-validation internals.
- **D (defer):** circuit implementation, CPU flag conventions, programming-language numeric semantics, numerical analysis, quantization implementation, memory organization and binary parser implementation.

No programming, paid software, cloud, GPU, VM or hardware modification is required. Paper, pencil, an ordinary offline calculator and text editor suffice for conceptual tasks. Use only a permitted local byte viewer for actual file observation. Follow the applicable lab guide before using tools. Never inspect real device memory, physical disks, unrelated files or untrusted binaries; never elevate privileges or bypass restrictions. Stop on ambiguous paths, collisions, permission prompts or unexpected behavior. Keep raw inputs unchanged, avoid online converters and redact private identifiers in shared copies. A paper fallback is valid conceptual evidence, not live-tool evidence.

## 2. Entry readiness and session planning

Record prior evidence rather than assuming the preceding modules are complete. Attempt the diagnostic in the README before checking answers. The suggested initial score is 10/12; questions 4–8 and 10–12 must be correct before dependent lessons. Remediate any missing prerequisite with fresh tasks. No rows are pre-passed.

| Requirement | Evidence ID/location | Status | Remediation / retest |
|---|---|---|---|
| `00-Stage-0-Overview/` readiness | — | Not assessed | — |
| `01-Computer-Systems-and-Digital-Literacy/` knowledge gate | — | Not assessed | — |
| Module 01 practical gate | — | Not assessed | — |
| Module 01 project gate | — | Not assessed | — |
| Arithmetic diagnostic (score /12) | — | Not assessed | — |
| Required diagnostic items 4–8, 10–12 | — | Not assessed | — |
| Authorized workspace or paper alternative | — | Not assessed | — |

**Session record** (repeat each study day):

- Date / session ID / topic or task:
- Goal and estimated focused time:
- Actual time (if tracked):
- Prerequisite recall attempt and result:
- Environment (paper, calculator, local tool and version if used; OS if relevant):
- Authorization / safe workspace check:
- Evidence IDs produced:
- Main insight in my own words:
- Remaining gaps / fresh retest planned:
- Next-study-day recall outcome (record only after attempting):

The module estimates 26–42 focused hours before extra remediation; this is not a completion requirement. Shorten or split sessions rather than skipping core topics.

## 3. Evidence and representation conventions

| Evidence class | What it means | Recording rule |
|---|---|---|
| Supplied / synthetic | Provided example, worksheet or constructed fixture | Preserve exact input and source/version; do not call it a device observation. |
| Derived / inferred | Result computed from explicit rules | Show assumptions, units, intermediate work and independent check. |
| Observed | Output obtained by actually performing an authorized activity | Record actual bytes/output, tool/version, date and context; never invent it. |
| Unknown / pending | Missing schema, blocked access, incomplete task or unresolved discrepancy | State exactly what is missing and how it could be resolved. |

A synthetic fixture can be written into an authorized local file and then actually inspected: its origin remains synthetic, while the output of that specific inspection is observed. If a task only involves paper, write `Not observed — manual exercise` for the observation field. An expected answer is not an observation. Record `N/A — reason` when a contract property does not apply; write `Unknown — reason` when it matters but is not supplied. Do not confuse these labels.

Use consistent notation: base subscripts or `0b` / `0x`, explicit bit width, two hexadecimal digits per byte, exact byte count before rounding, `B` for bytes and `bit` for bits, `kB`/`MB`/`GB` versus `KiB`/`MiB`/`GiB`, `≈` for approximation. In this notebook `^` denotes a mathematical power. `U+` labels a Unicode code point. Use increasing offsets and specify whether they are decimal or hex. A logical high-first bit drawing is not proof of physical bit layout. Draw your own diagrams, label width and orientation, and never attribute them to a vendor or actual hardware without evidence.

## 4. Reusable topic / task entry

Copy this entry for every concept, worked example, practical task or fresh retest. Use more space for calculations than for summaries.

```markdown
### Topic / task (exact original filename)
Evidence ID / attempt number:
Date and environment:
Prerequisite recall / result:
Depth (M / I / D) and scope boundary:
Definition in my own words:
Why it works (rule / mechanism):
Why it matters / downstream owner:
Representation contract (base, width, signedness, scale, encoding, byte order as applicable):
Rounding / overflow policy and offset convention (if applicable):
Given input / source / fixture version / evidence class:
Manual steps (include units, bit positions, intermediate values):
My diagram (width, significance, direction, labels):
Expected result (calculated or reference; identify which):
Observed result (if actually performed; otherwise not observed):
Independent verification method and result:
Boundary case / exception / misconception:
Discrepancy, uncertainty, correction and fresh retest:
Reference ID / URL / relevant section / date accessed / claim / version or limitation:
Mastery score (0/1/2 or Not assessed) and evidence location:
Next review / handoff:
```

A second check should use a genuinely different reasoning route, for example positional weights versus repeated division, or negative-MSB weights versus subtracting the modulus. Entering the identical expression into a calculator twice is not independent verification. If both methods share a transcription mistake, compare the original input again. Keep unresolved mismatches visible.

### Illustrative filled mini-entry (synthetic; not learner evidence)

| Field | Illustration |
|---|---|
| Topic | `06-signed-integers-and-twos-complement.md` |
| Input and contract | Supplied `F0`; base 16; 8 bits; signed two's complement; scale 1; single byte, so multi-byte order not applicable. |
| Definition / why | The declared signed mapping assigns a negative weight to the highest bit, allowing negative integers in a finite width. |
| Manual work | `F0` = `11110000`; unsigned value = 15 × 16 + 0 = 240; signed value = 240 − 256 = −16. |
| Second check | Negative-MSB weighting: −128 + 64 + 32 + 16 = −16. |
| Boundary / misconception | 240 is correct only for the unsigned interpretation. The signed8 range is −128 through 127. |
| Expected result | −16 under the signed contract (derived). |
| Observation | Not observed — illustrative manual exercise. |
| Downstream use | Interpreting signed sensor fields or later typed numeric representations. |
| Reference location | R1, MIT 6.004, “Two’s Complement Encoding” — https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/ ; record actual access date when studying. |
| Mastery | Not assessed; solve a new example independently before claiming score 2. |

```text
Logical signed8 pattern (MSB at left, LSB at right)
Position:    7    6   5   4   3   2   1   0
Bits:        1    1   1   1   0   0   0   0
Weight:   -128   64  32  16   8   4   2   1
```

The diagram is an authored representation example, not a picture of a register or memory device. Try the blank template on a different byte after lesson 06; retain both checks.

## 5. Numbered lesson records

Complete these in ascending order, following the lesson files when supplied. Each prompt set is a reminder of the required coverage; explanations and lesson-specific assessments belong to the respective lesson, not this notebook. For **every** concept, create a full Section 4 entry. At least one manually solved example per lesson is required; a topic with several distinct skills will normally require several entries. A filled record is not automatically a mastery pass.

### 5.1 `01-decimal-binary-and-hexadecimal-place-value.md`

**Concept prompts:** Radix, allowed digits, positional weights, zero placeholder, integer positions and introductory negative powers.

**Evidence prompt:** Label the positions of a fresh binary and hex numeral; expand to decimal; check using a second expansion or round trip.

**Boundary to explain:** Invalid digits, leading zeros, same written digits in different bases.

**Downstream connection:** Hardware specifications and logs.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.2 `02-decimal-binary-and-hexadecimal-conversions.md`

**Concept prompts:** All conversion directions among decimal, binary and hexadecimal; repeated division, remainder order, grouping in fours and width padding.

**Evidence prompt:** Show division table and reverse remainders; independently expand back to the original value; cross-check binary/hex grouping.

**Boundary to explain:** Zero, non-multiple-of-four length, left versus right padding; negative encoding deferred to lesson 06.

**Downstream connection:** Offsets and configuration values.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.3 `03-bits-nibbles-bytes-and-machine-words.md`

**Concept prompts:** Bit, nibble, byte, machine word, pattern count, MSB/LSB and packing assumptions.

**Evidence prompt:** Draw an annotated bit group; compute pattern count and whole-byte allocation for a standalone field; check by regrouping.

**Boundary to explain:** Non-byte-aligned width, unknown word size, padding bits not assumed zero.

**Downstream connection:** Memory and tensor element sizes.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.4 `04-decimal-and-binary-units-kb-kib-mb-mib-gb-gib.md`

**Concept prompts:** Decimal and binary units, exact factors, conversion to bytes, ideal raw bit/s versus byte/s.

**Evidence prompt:** Compute a fresh size comparison in bytes then both units; inverse conversion; label approximate quantities and throughput assumptions.

**Boundary to explain:** Ambiguous KB labels; no claim that ideal line rate equals application throughput.

**Downstream connection:** Data sizing, DevOps resource planning and AI infrastructure.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.5 `05-unsigned-integers-and-representable-ranges.md`

**Concept prompts:** Unsigned range, pattern count, minimum width, encoding and decoding.

**Evidence prompt:** Derive endpoints and check width using powers of two; encode and decode a new value; reject an out-of-range input.

**Boundary to explain:** Zero counts as a value; distinguish rejection from explicitly modular arithmetic.

**Downstream connection:** Schema and counter sizing.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.6 `06-signed-integers-and-twos-complement.md`

**Concept prompts:** Signed two’s complement, negative MSB, range asymmetry, encoding, decoding and sign extension.

**Evidence prompt:** Solve fresh positive/negative cases with unsigned-minus-modulus and negative weights; demonstrate a signed widening.

**Boundary to explain:** Minimum negative, unsigned interpretation, zero-extension versus sign-extension.

**Downstream connection:** Typed numeric data and later quantized representations.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.7 `07-binary-addition-subtraction-overflow-and-carry.md`

**Concept prompts:** Binary column addition/subtraction, carry, borrow, signed overflow, exact and stored results.

**Evidence prompt:** Trace columns with declared width; compare independent signed and unsigned decimal computations; state policy for modular result.

**Boundary to explain:** Carry is not signed overflow; subtraction flag conventions and language behavior deferred.

**Downstream connection:** Digital logic and later CPU arithmetic.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.8 `08-fixed-point-and-floating-point-representation.md`

**Concept prompts:** Binary fractions, terminating versus repeating expansion, fixed-point scale/range/resolution, normalization and variable exponent.

**Evidence prompt:** Convert a new fraction, decode a scaled integer, calculate rounding error with stated policy; reverse the conversion.

**Boundary to explain:** Resolution/range trade-off; approximate 0.1; no implicit saturation or wrap.

**Downstream connection:** Numeric storage and later ML precision.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.9 `09-ieee-754-fp32-fp64-rounding-and-special-values.md`

**Concept prompts:** IEEE binary32/binary64, sign/exponent/fraction, bias, normal and subnormal, signed zero, infinity, NaN, nearest-even.

**Evidence prompt:** Draw logical field layouts; decode fresh normal FP32 and FP64, classify exceptional patterns, explain a rounding midpoint and reconstruct bits.

**Boundary to explain:** No hidden leading one for subnormals; NaN not a finite number; avoid assuming runtime trap behavior.

**Downstream connection:** Numerical reasoning for deep learning and accelerator architecture.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.10 `10-ascii-unicode-code-points-and-utf8.md`

**Concept prompts:** ASCII, Unicode code points and scalar values, UTF-8 sequences, validity, encoding versus display.

**Evidence prompt:** Map valid short sequences to scalars, re-encode and compare exact bytes; reject malformed and truncated inputs.

**Boundary to explain:** Surrogates, overlong sequences, continuation bytes, byte count versus displayed text.

**Downstream connection:** Data ingestion, multilingual AI and software interoperability.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.11 `11-endianness-byte-order-and-bit-order.md`

**Concept prompts:** Big/little-endian byte order, logical numeric word, bit significance/numbering/transmission distinction.

**Evidence prompt:** Draw increasing offsets, compute both orders by byte weights, then check by reconstructing logical hex; include signed and floating-point fields.

**Boundary to explain:** Do not reverse bits or UTF-8 text; unknown schema remains unknown.

**Downstream connection:** Binary protocols and cross-platform serialization.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

### 5.12 `12-binary-data-hex-dumps-and-file-signatures.md`

**Concept prompts:** Hex dumps, offset bases, byte grouping, declared field widths, signature position and truncation.

**Evidence prompt:** Annotate fresh offsets, decode a multibyte and text field, compare a full signature byte by byte and test missing bytes.

**Boundary to explain:** File extension/ASCII preview are not authoritative; matching signature does not establish validity or safety.

**Downstream connection:** Format inspection, debugging and later security.

| Learner record | Fill with your own work |
|---|---|
| Date / environment / evidence IDs | — |
| Prerequisite recall and result | — |
| Own definition(s) and why each works | — |
| Contract and original input | — |
| Manual calculations and diagram location | — |
| Expected / actual observed (or not observed) | — |
| Independent check and result | — |
| Boundary, misconception and downstream explanation | — |
| Reference URL / section / access date / claim | — |
| Discrepancy, correction and fresh retest ID | — |
| Lesson-specific gate and score | Not assessed |

Use Section 4 for each individual concept or task. Retain fresh assessment evidence separately from guided examples.

## 6. Calculation worksheets (copy as needed)

These layouts are intentionally blank; the lesson or task supplies the operands and format. Record source and attempt ID above every table, and attach the matching Section 4 entry.

### 6.1 Positional expansion and conversion

| Position i | Digit | Base r | Weight r^i | Digit × weight |
|---:|---|---:|---|---|
| — | — | — | — | — |

| Dividend | Divisor / destination base | Quotient | Remainder | Digit |
|---:|---:|---:|---:|---|
| — | — | — | — | — |

Input / source base: —  
Destination base / requested width: —  
Read remainders in reverse order / group bits from right where applicable: —  
Round-trip result and agreement: —

### 6.2 Widths, units and integer range

| Quantity / field | Declared width / unit | Exact bytes or pattern count | Converted value / legal range | Assumptions and check |
|---|---|---|---|---|
| — | — | — | — | — |

| Raw bits / hex | Width | Unsigned value | Signed scheme / value | Fits target width? | Independent check |
|---|---:|---:|---|---|---|
| — | — | — | — | — | — |

Specify if allocating whole bytes for each field or packing multiple fields; record overhead separately. For signed endpoints write the derivation as well as the range. Check a capacity limit in exact bytes before displaying rounded values.

### 6.3 Fixed-width arithmetic trace

Operation / width / operand patterns: —  
Declared interpretation(s) and modulo policy: —

| Bit position (start at 0) | A bit | B bit | Carry/borrow in | Column calculation | Result bit | Carry/borrow out |
|---:|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

| Item | Result / explanation |
|---|---|
| Exact unsigned mathematical result | — |
| Exact signed mathematical result | — |
| Stored n-bit pattern (under declared modulo model) | — |
| Final addition carry or subtraction borrow | — |
| Unsigned range violation | — |
| Signed range violation / overflow | — |
| Independent decimal check | — |

Do not infer a CPU flag or programming-language behavior from this worksheet. Record those as deferred, unless the task supplies a specific contract.

### 6.4 Fractional values and IEEE formats

| Fixed-point input | Width and signedness | Stored integer I | Fractional bits f / scale | Decoded value | Range / resolution | Check |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

Exact target: —; rounding policy: —; selected representable value: —; error (stored minus target): —; range policy: —.

| Float format | Logical bits (after byte-order handling) | Sign | Encoded exponent / bias | Fraction bits / value | Class | Exact or approximate value | Reconstruction check |
|---|---|---|---|---|---|---|---|
| binary32 | — | — | — | — | — | — | — |
| binary64 | — | — | — | — | — | — | — |

Record a diagram with field lengths, and select the formula only after classifying the pattern. For a rounding midpoint, write both neighboring values and justify the selected result. Record exceptions separately; do not apply a normal-number formula to every encoding.

### 6.5 UTF-8 decoding and re-encoding

| Byte offset(s), base stated | Original bytes | Sequence length / prefix and payload bits | Code point / scalar validity | Display (if known) | Re-encoded bytes / verdict |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

Total bytes: —; scalar count if valid: —; encoding contract: —; malformed case and reason: —. A displayed glyph is not a byte count. Do not silently replace invalid input or fabricate missing continuation bytes.

### 6.6 Byte order, hex dump and signature

| Start offset and base | Length B | Raw bytes in increasing offset | Field interpretation / order | Logical numeric word if applicable | Decoded value / check |
|---|---:|---|---|---|---|
| — | — | — | — | — | — |

Draw addresses increasing left to right, annotate BE/LE where appropriate and preserve original bytes. Check that offset plus required field length does not exceed available length. A UTF-8 field is not a single multibyte integer to reverse.

| Signature test | Required start / bytes | Available bytes / length | Exact match, mismatch or truncated | What remains unknown |
|---|---|---|---|---|
| — | — | — | — | — |

## 7. Practical task records

Read the relevant folder guides before each activity and the project acceptance criteria before implementation. Use one Section 4 entry per field or task and the following record to index them. Store detailed outputs privately; preserve fixtures and original attempts. All expected results belong to the task's reference material; do not fill the record from an answer key.

### 7.1 `Labs/01-decode-a-binary-and-hex-data-sheet-guided-lab.md`

**Input:** fixture A v1, 28 bytes, synthetic. Read `Labs/README.md` before beginning. This is guided practice, not independent project evidence.

| Required evidence | Evidence ID / location | Status |
|---|---|---|
| Exact bytes, length and field contracts | — | Not assessed |
| Base conversion, ranges and unit worksheet | — | Not assessed |
| Byte order and arithmetic trace | — | Not assessed |
| Fixed point, FP32/64 field maps and special values | — | Not assessed |
| UTF-8 scalar map and rejection case | — | Not assessed |
| Signature comparisons and limitations | — | Not assessed |
| Second check per field and discrepancy log | — | Not assessed |
| At least three calculations reproduced without the example | — | Not assessed |
| Actual optional local output or not observed | — | Not assessed |
| Safety and evidence-integrity checks | — | Not assessed |

Date / environment / source version: —  
Corrections / fresh variation: —  
Guided gate outcome: —  
Guided work alone is at most score 1 until independently demonstrated.

### 7.2 `Labs/02-independent-practice-and-evidence.md`

**Input:** fixture B v1, 28 bytes, synthetic; note the signed8 fixed-point contract differs from A. Complete guided work first. Use the supplied schema rather than assuming all fields match the previous fixture.

| Required evidence | Evidence ID / location | Status |
|---|---|---|
| Exact bytes, contract and length | — | Not assessed |
| All decoded fields and independent arithmetic/range/unit reasoning | — | Not assessed |
| Endianness and float diagrams; one intentionally wrong-order decode corrected | — | Not assessed |
| Text validity and signature/truncation cases | — | Not assessed |
| Independent check per field, ambiguity and at least two limitations | — | Not assessed |
| Fresh transfer without copying A or the answer key | — | Not assessed |
| Optional live observation or not observed | — | Not assessed |
| Safety and evidence-integrity checks | — | Not assessed |

Date / environment / source version: —  
Independence declaration and any assistance: —  
Corrections / fresh variation: —  
Independent gate outcome: —

### 7.3 `Projects/01-decode-a-binary-and-hex-data-sheet.md`

**Input:** fixture C v1, 28 bytes, synthetic. Review `Projects/README.md` and `Projects/project-acceptance-criteria.md` before starting. The project is independent; do not reuse guided answers. Use the project file for its precise schema, five negative tests and acceptance requirements. This table indexes evidence, not the full project instructions.

| Milestone | Evidence ID / location | Status |
|---|---|---|
| P1 Contract, source and complete offset map | — | Not assessed |
| P2 Number systems, ranges and capacity | — | Not assessed |
| P3 Ordering and arithmetic | — | Not assessed |
| P4 Fixed/floating-point and raw storage | — | Not assessed |
| P5 Special encodings, rounding and text | — | Not assessed |
| P6 Five negative tests (separate entry per test) | — | Not assessed |
| P7 Reproduction, correction and acceptance review | — | Not assessed |

| Criterion | Score 0/1/2 or Not assessed | Evidence ID | Fresh retest / reviewer and date |
|---|---|---|---|
| AC1 Contract and offsets | Not assessed | — | — |
| AC2 Base conversions and widths | Not assessed | — | — |
| AC3 Units and sizing | Not assessed | — | — |
| AC4 Signed/unsigned and boundaries | Not assessed | — | — |
| AC5 Arithmetic | Not assessed | — | — |
| AC6 Fractional representation | Not assessed | — | — |
| AC7 Floating-point exceptions | Not assessed | — | — |
| AC8 Text encoding | Not assessed | — | — |
| AC9 Byte order and signature | Not assessed | — | — |
| AC10 Negative testing | Not assessed | — | — |
| AC11 Verification and reproducibility | Not assessed | — | — |
| AC12 Engineering communication | Not assessed | — | — |

Project acceptance requires 24/24 (every criterion score 2), both vetoes passed and a fresh variation. Self-assessment must be labeled as such; independent review only if actually performed. A project pass does not automatically pass the module.

### 7.4 Fresh final practical and live observation

Use `module-review-and-mastery-check.md` after practice remediation and project acceptance. The fresh practical uses fixture D v1 (18 bytes) and a separate authorized disposable-file inspection. Do not copy a reference answer; if exposed to the key, use a fresh variant under the rubric.

| Component | Evidence ID / location | Status |
|---|---|---|
| Fresh D field map, arithmetic and storage | — | Not assessed |
| Signature location, truncation and limitations | — | Not assessed |
| Two methods for at least four operations and discrepancy log | — | Not assessed |
| Authorized actual text-file inspection | — | Not assessed |

**Live observation entry** (only after actually performing the activity):

- Date / OS / viewer and version:
- Authorized disposable target (redact private path if shared):
- Source origin and intended contents / encoding:
- Expected bytes and length:
- Actual bytes / length / transcript location:
- Differences such as BOM or newline, and explanation:
- Distinction between text containing hex digits and a binary byte:
- Safety / cleanup / limitations:
- If blocked: reason, paper alternative, live gate pending and next authorized attempt:

Do not perform live inspection merely to fill the template if no authorized tool is available.

## 8. Error, uncertainty and remediation log

Mistakes are useful only when you understand why they happened and demonstrate the corrected reasoning on a new input. Retain the first attempt, identify the mistaken assumption, record the correct rule, verify independently, then retest on a fresh variation. Use the following categories: base, padding, width, signedness, units, carry/overflow (including borrow), exponent/bias, encoding validity, byte order, offset and evidence. Add scale/rounding or other precise categories if needed.

| Error ID / topic | Category | Original mistake / evidence | Correct rule / explanation | Fresh test / second check | Outcome / next review |
|---|---|---|---|---|---|
| — | — | — | — | — | Not assessed |

| Unknown ID | Missing information or blocked tool | What can be concluded now? | What cannot be concluded? | Safe resolution / retest | Status |
|---|---|---|---|---|---|
| — | — | — | — | — | Pending if applicable |

### Remediation routine

1. Compare original bytes, declared width/base, interpretation and units with the task.
2. Locate the first incorrect step; explain why it changes the result.
3. Consult the relevant lesson and reference section; derive the corrected result.
4. Preserve the original work, add the corrected work and perform a genuinely different check.
5. Solve a new problem without the old answer visible. Record independence, evidence and next-day recall.
6. If still inconsistent, leave the gate pending. Safety or evidence-integrity failures require remediation and a fresh attempt; never average them away.

## 9. Personal glossary

Define each term in your own words after studying its lesson. Include an example, distinction or boundary; mark unknown until you can explain it without notes. The prompts are not prefilled learner answers.

| Term | My definition | Example / distinction | Evidence or lesson | Recall status |
|---|---|---|---|---|

| Base | — | — | — | Not assessed |

| Radix | — | — | — | Not assessed |

| Bit | — | — | — | Not assessed |

| Nibble | — | — | — | Not assessed |

| Byte | — | — | — | Not assessed |

| Machine word | — | — | — | Not assessed |

| MSB | — | — | — | Not assessed |

| LSB | — | — | — | Not assessed |

| Range | — | — | — | Not assessed |

| Scale | — | — | — | Not assessed |

| Resolution | — | — | — | Not assessed |

| Significand | — | — | — | Not assessed |

| Exponent | — | — | — | Not assessed |

| Bias | — | — | — | Not assessed |

| Subnormal | — | — | — | Not assessed |

| NaN | — | — | — | Not assessed |

| Code point | — | — | — | Not assessed |

| Scalar value | — | — | — | Not assessed |

| UTF-8 | — | — | — | Not assessed |

| Endianness | — | — | — | Not assessed |

| Offset | — | — | — | Not assessed |

| Signature | — | — | — | Not assessed |

| Schema | — | — | — | Not assessed |

## 10. Reference and claim notes

The roadmap explicitly requires a reference URL and relevant section with each concept. Use the authoritative learning-resource register in the module README and roadmap Section 11. For your actual study notes record only resources you personally consult; do not mark a source as read merely because it is listed. Use these identifiers consistently. The illustrative entry uses the roadmap's R1 identifier. Record the precise source version or access limitation, not a claim that all standards have been read.

| Claim / evidence ID | Reference ID | URL and named section | Date accessed / version | What it supports / access limitation |
|---|---|---|---|---|
| — | — | — | — | — |

Suggested source lookup for the relevant lesson (not learner completion evidence):

| Roadmap IDs | Use |
|---|---|
| R1–R3 | Place value, conversion and integer/fraction reasoning |
| R4 | Exact decimal/binary unit conventions |
| R2, R3, R5–R9 | Fractional representation, IEEE format and rounding/exception context |
| R10–R13 | ASCII, Unicode and UTF-8 |
| R14 | Specific network byte-order example |
| R15 | PNG signature and structure |
| R16–R18 | Platform-specific byte inspection tools |

Use the relevant section, not an entire advanced standard as a beginner. Distinguish a reference that defines a rule from your calculation that applies it. A source citation is not proof that your own work is correct; independent calculation and fresh testing remain necessary.

## 11. Mastery tracker and exit record

### Scoring

| Score/status | Meaning |
|---|---|
| Not assessed | No independent assessment has been recorded. |
| 0 | Cannot explain or perform the task, or work is incorrect/absent when assessed. |
| 1 | Can complete with guidance or only partially explain. |
| 2 | Can independently perform, explain and verify using reproducible evidence. |
| Pending | A prerequisite, tool, fresh attempt or discrepancy remains unresolved. |

A guided example cannot establish 2 on its own. Apply each lesson's specific gate, not an average across topics. Use the full final mastery document for the decision. Record assessment date and evidence; if no reviewer, identify self-assessment honestly.

| Core competency / activity | Evidence required | Score/status | Evidence ID / retest |
|---|---|---|---|
| Bases and conversions (01–02) | Fresh positional work and round trips | Not assessed | — |
| Widths and units (03–04) | Pattern count, word distinction and exact units | Not assessed | — |
| Integer ranges and signedness (05–06) | Endpoints, encoding, sign extension | Not assessed | — |
| Arithmetic (07) | Fresh add/subtract; exact/stored and carry/borrow/overflow | Not assessed | — |
| Fixed/floating point (08–09) | Scale, fraction, FP32/64, classes and rounding | Not assessed | — |
| Text encoding (10) | Fresh encode/decode and malformed rejection | Not assessed | — |
| Endianness and dumps (11–12) | Both orders, offsets, signature and truncation | Not assessed | — |
| Guided lab | A report and corrected work | Not assessed | — |
| Independent practice | B report and fresh transfer | Not assessed | — |
| Assessed project | C report; AC1–AC12, 24/24 and vetoes | Not assessed | — |
| Fresh knowledge and practical | Q1–18 and D; independent reasoning | Not assessed | — |
| Live file inspection | Actual authorized byte inspection | Not assessed | — |
| Safety and honesty | Separate veto checks | Not assessed | — |

### Assessment summary

| Gate | Roadmap requirement | Learner result / evidence |
|---|---|---|
| Practice bank | Suggested first attempt 34/40; fresh remediation of all missed concepts | Not assessed |
| Project | 24/24; every criterion 2; both vetoes pass; fresh variation | Not assessed |
| Final knowledge | At least 16/18; Q5–9, Q11–16 and Q18 all correct; fresh remediation for missed core skills | Not assessed |
| Final practical | Fresh record D independently accurate, verification evidence complete | Not assessed |
| Live practical | Actual authorized inspection completed; paper-only does not pass this gate | Not assessed |
| Safety veto | No unauthorized or destructive action, no bypass | Not assessed |
| Evidence-integrity veto | No fabricated observations, copied work presented as independent, or concealed discrepancies | Not assessed |

**Exit decision:** all core competencies reach 2 independently; project accepted; practice remediation complete; knowledge threshold and required items met; fresh practical accurate; live practical completed; both vetoes passed. If any requirement is pending, record remediation and retest rather than advancing. If live access is blocked, conceptual work can be recorded separately but full module mastery remains pending.

### Module handoff record (complete only after evidence review)

- Assessment date / reviewer or self-assessed:
- Core competencies and evidence IDs:
- Project acceptance and fresh variation:
- Knowledge/practical results:
- Live inspection evidence:
- Safety and evidence-integrity verdicts:
- Remaining gaps / retest plan:
- Decision: Not assessed / pending / full mastery demonstrated:
- Next module on successful exit and explicit instruction: `03-Digital-Logic-and-Computer-Building-Blocks/`.

## 12. Notes completion checklist

Before closing your working record, confirm each item using evidence, not assumptions.

- [ ] Entry readiness, prerequisite gaps and remediation recorded.
- [ ] Twelve lesson records completed, with individual concept entries and at least one manually solved example per lesson.
- [ ] Each concept has an own-words definition, explanation, boundary/misconception, second check and downstream use.
- [ ] Diagrams are self-drawn, labeled and logically interpreted, with no unsupported hardware attribution.
- [ ] Guided A, independent B and project C records completed; fresh final assessment recorded when attempted.
- [ ] Expected, derived, observed and unknown evidence clearly distinguished; actual live inspection recorded only if performed.
- [ ] Reference URLs, relevant sections and claim notes recorded for resources consulted.
- [ ] Glossary reviewed, original mistakes retained, every missed concept remediated or explicitly pending.
- [ ] All scores supported by actual evidence; no invented results or pre-passed gates.
- [ ] Exit decision respects separate safety, evidence, knowledge, project and live practical requirements.

Completing this checklist confirms the quality of the notes, not mastery on its own. Continue to `01-decimal-binary-and-hexadecimal-place-value.md` when explicitly instructed and prerequisites are ready. Do not proceed to the next module until its predecessor's mastery gate is satisfied.
