# Independent laboratory — Decode a fresh binary data sheet and produce evidence

**File:** `Labs/02-independent-practice-and-evidence.md`  
**Module:** 02 — Number Systems and Digital Data Representation  
**Version:** 1.0  
**Activity:** Independent lab B (not guided lab A, assessed project C or final assessment)  
**Estimated learner effort:** 1.5–2.5 hours, excluding remediation. Work at your own pace.

## 1. Purpose and learning outcomes

A competent engineer can interpret a new record from its specification, not just reproduce the answer to a familiar record. This activity tests whether you can transfer the mathematical and technical methods from the twelve lessons and the guided laboratory to different data. The same field location can have a different interpretation when the format contract changes. The contract, not a convenient-looking numerical result, determines the decoding.

By the end of this activity, independently demonstrate that you can:

- Preserve a supplied byte sequence and establish its length, offsets and field boundaries.
- Interpret integers, binary fractions, scaled integers, floating-point fields and text using explicit metadata.
- Distinguish exact arithmetic, a finite-width stored pattern, unsigned carry/borrow and signed overflow.
- Identify malformed UTF-8, incomplete or misplaced signatures, and insufficient interpretation metadata.
- Compare exact data capacities in decimal and binary units.
- Draw byte-order and floating-point field diagrams and verify every field through a second reasoning method.
- Produce a reproducible report with an honest correction log, limitations and evidence status.

The task is intentionally less guided than lab A. It is a small offline engineering exercise, not a production parser, a deployment, a programming assignment or a certification test.

## 2. Entry gate and independent working rules

Read [Labs/README.md](README.md), [the guided laboratory](01-decode-a-binary-and-hex-data-sheet-guided-lab.md), the [module guide](../README.md) and the relevant [learning notes](../learning-notes.md). The guided activity must be complete, including its corrections and independent repetitions. Review the core theory competencies and complete any remaining prerequisite remediation. Being able to repeat a guided answer is not evidence of independent competence.

Before beginning, answer these entry questions without the guided key:

1. What information determines the numerical meaning of a sequence of bytes?
2. Why can a stored arithmetic result be valid as bits but wrong as a mathematical value?
3. Why must an endianness conversion preserve each byte's internal bits?
4. What does a matching file signature establish, and what does it not establish?
5. How will you distinguish a calculated result from a real tool observation?

If you cannot explain any of these, revisit the corresponding theory lesson and repeat a different question. Do not advance simply because the next file exists.

| Working rule | Requirement |
|---|---|
| References | Consult theory formulas, format tables and documented tool usage when needed. |
| Guided solutions | Do not follow fixture A step by step or copy its answers into B. |
| Answer key | Keep Section 10 hidden until the complete independent attempt has been saved. |
| Assistance | Record any hints, tool checks, mentor guidance or answer exposure. |
| Workings | Show intermediate calculations, not only final values. |
| Verification | Use a second method before consulting the expected key. |
| Retest | A failed or assisted task requires a fresh variant for independent score 2. |

Suggested allocation: 10–15 minutes for scope and mapping, 35–55 minutes for decoding and diagrams, 20–30 minutes for arithmetic, 10–20 minutes for negative cases and capacity, and 15–30 minutes for evidence and review. These are planning ranges, not a speed requirement. Optional live inspection and remediation may take additional time.

## 3. Safe environment and evidence boundary

Use a non-administrator personal or approved account, an offline calculator, paper or a text editor and a private disposable workspace. A platform-native read-only hexadecimal viewer is optional. No installation, programming dependency, GPU, cloud service, online converter or external binary download is required.

- Use only the supplied synthetic bytes and authorized, newly created data-only files. Never execute the `.bin` file or open the signature samples as images.
- Do not inspect physical disks, device memory, unrelated files, credentials, captured network data or production/customer data.
- Before a local command, verify the current directory and exact filename. Use only the appropriate shell and existing approved tools.
- Stop on an ambiguous path, existing target, unexpected output, permission prompt, failed creation, missing tool or untrusted input. Do not elevate privileges, disable protections or change system settings.
- Never overwrite original data, use a destructive command, or upload bytes to an online decoder. Keep your notes private; redact personal paths, account names and identifiers when sharing.

If live tools are unavailable, complete the paper exercise and mark optional live inspection **not observed / pending**, with the reason and a future authorized opportunity. Ask a responsible administrator or mentor for authorized access if needed. Do not waive a safety boundary to obtain evidence.

| Evidence label | Meaning in this laboratory |
|---|---|
| Supplied / synthetic | Fixture B, the field contract and the negative-test listings are teaching inputs, not measured telemetry. |
| Derived / inferred | A result calculated under the declared representation rules. |
| Observed | Actual output from an authorized inspection of your own newly created synthetic file, or an actual action explicitly identified. |
| Unknown / pending | Missing metadata, unavailable tool evidence or an unresolved discrepancy. |

A file created from a synthetic byte list remains synthetic in origin. The actual viewer output, if obtained, is observed only for that file. A paper exercise is valid manual evidence of reasoning but is not a live platform observation. Expected answers are not learner observations.

## 4. Source fixture and interpretation contract

### 4.1 Immutable fixture B, version 1

The following record is exactly 28 bytes, in increasing byte-offset order. It is a fictional teaching record, not an actual instrument, network packet, file image or executable.

```text
0000  D2 80 FF 00 00 FF 00 00 20 C0 40 04 00 00 00 00
0010  00 00 E8 42 E2 82 AC C3 A9 80 FF 02
```

The leading four-digit labels are hexadecimal offsets, not stored bytes. Spaces and line breaks in the listing are formatting, not data. Each two-digit hexadecimal group is one byte. Copy the list exactly before working. Do not change a byte to make your result agree with an answer.

### 4.2 Field schema

The field names below are worksheet labels; they are not additional stored data. All offsets are hexadecimal; lengths are in bytes. `LE` means little-endian and `BE` means big-endian.

| Field | Offset hex | Length (B) | Interpretation contract |
|---|---|---:|---|
| U | 00 | 1 | Unsigned8 integer |
| S | 01 | 1 | Signed8 two's complement |
| L | 02 | 2 | Unsigned16 LE |
| B | 04 | 2 | Unsigned16 BE |
| F | 06 | 4 | IEEE binary32 LE |
| D | 0A | 8 | IEEE binary64 BE |
| Q | 12 | 1 | **Signed8** two's-complement fixed-point, f=4, scale 1/16 |
| T | 13 | 6 | UTF-8 text; no BOM or newline |
| X | 19 | 1 | Signed8 operand X |
| Y | 1A | 1 | Signed8 operand Y |
| Z | 1B | 1 | Unsigned8 operand Z |

**Important change:** unlike A, Q is signed in B. Do not apply A's unsigned scaled-integer contract. The field offsets and widths are unchanged, but the bytes and the interpretation of Q are different. In explicitly designated unsigned arithmetic tasks below, the raw Y byte is reinterpreted as unsigned8; its original field contract remains signed8.

There is no padding or hidden header. Before calculating, check that each field lies inside the record and that the fields collectively cover every byte exactly once. For a field of positive width w at offset o in a complete record of length L, verify o ≥ 0 and o + w ≤ L. Its last occupied offset is o + w − 1. Do not decode a partial field as if it were complete.

## 5. Independent tasks

Complete the tasks in an order that works for you. This section specifies what to deliver, not a worked solution. Keep the raw input and derivations separately. You may use blank worksheets in Section 6 and the formula references in the theory files.

### A — Source integrity and offset map

Copy the exact fixture and label all 28 byte positions in hex. Count the bytes in each row; record the total in bytes and bits. For all eleven fields, record the start offset in hex and decimal, width, last occupied offset, exact field bytes and contract. Explain why offset `0010` denotes decimal 16. Confirm there are no gaps, overlaps or truncated fields. If your copy differs from the source, log the transcription error before correcting it.

### B — Integer decoding and endianness

Decode U and S in binary and decimal; identify the two nibbles of U. For S, show both unsigned and signed interpretations and the reason the intended value is signed. Derive the unsigned8 and signed8 ranges, including their pattern count.

Decode L and B from their declared byte order. Show logical hexadecimal words and base-256 arithmetic. Draw one diagram with increasing offsets, each complete byte and its positional weight. Deliberately decode L or B using the opposite order, label the result as an intentional wrong-contract example, then correct it. Explain why reversing the whole record or the bits within a byte would not be the required operation.

### C — Floating-point and fixed-point decoding

Decode F and D into logical hexadecimal patterns. For each, identify the sign, unsigned stored exponent, bias, unbiased exponent, fraction field and value class. Show the numerical contribution of each nonzero fraction bit. Draw at least one complete field diagram with widths and positions; independently cross-check both values by constructing the corresponding exact binary scientific notation and re-encoding to the field's bytes.

For Q, interpret the signed8 integer before applying its scale. Give the binary and decimal integer, fractional bit count, resolution and exact reconstructed value. State the signed range for that format. Cross-check using weighted signed fractional positions. Explain why the unsigned interpretation would give a different result.

Classify these independent logical IEEE patterns (not fields of fixture B):

| Pattern ID | Declared format | Logical hexadecimal pattern |
|---|---|---|
| P1 | FP32 | `7FC00000` |
| P2 | FP32 | `80000000` |
| P3 | FP64 | `7FF0000000000000` |

Show the exponent and fraction conditions that establish each class. Do not apply the normal hidden-leading-one rule to exceptional values.

### D — UTF-8 decoding and validation

Decode T strictly as UTF-8. Identify the byte boundaries of each scalar, remove the encoding prefixes, reconstruct the binary payloads and convert them to U+ notation. Record the displayed text if your editor supports it, otherwise retain code points as the authoritative result. Report bytes and code-point count separately. Re-encode the scalar values and compare to all six original bytes. A viewer's ASCII preview is not an independent UTF-8 decoder.

Reject or accept the following separate sequences under strict UTF-8 rules and explain the particular validity condition. Treat them as complete supplied sequences, not as a streaming fragment waiting for more bytes.

| Test | Hexadecimal bytes |
|---|---|
| M1 | `ED A0 80` |
| M2 | `E2 82` |

Do not replace malformed bytes silently, infer text from a partial sequence or add missing bytes. Error classification is part of the deliverable.

### E — Arithmetic, carry, borrow and overflow

Record X and Y under their signed8 contracts and Z under its unsigned8 contract. Also record Y under an explicitly unsigned8 interpretation for the unsigned operations. All four operations use an eight-bit modular model: the retained pattern is the nonnegative remainder modulo 256. This is a stated mathematical model, not a promise that every language or API wraps on overflow.

| Case | Operation | Declared primary interpretation |
|---|---|---|
| E1 | X + Y | Signed8 |
| E2 | Z + Y | Unsigned8 (reinterpret Y as unsigned) |
| E3 | Z − Y | Unsigned8 (reinterpret Y as unsigned) |
| E4 | X − Y | Signed8 |

For every case, compute the exact decimal result under the primary interpretation, show all eight bit columns starting at the least significant bit, record the final carry (addition) or borrow (subtraction), and give the retained binary and hex pattern. Decode the retained pattern as signed8 and unsigned8. Compare the exact primary result with its range. Also compute the alternative signed or unsigned exact result for those same raw operands and decide signed overflow independently of unsigned carry or borrow. State which interpretation is primary and which is a diagnostic comparison.

For addition, carry out is based on raw unsigned operand bits. For subtraction, final borrow is the ordinary column borrow, not an architecture-specific hardware flag. When using complement subtraction, retain the distinction between carry/no-borrow conventions and the required ordinary borrow. Verify each arithmetic result with exact decimal arithmetic and the modulo model; do not infer signed overflow from the final carry alone.

### F — Capacity and digital units

Determine the exact byte and bit capacity of the record, and the exact size in KiB. Calculate the raw capacity for 2048 copies of B in bytes and KiB, assuming no metadata, padding, allocation or container overhead. Compare with exactly 56 kB: which is larger and by how many bytes? Show the factors used. Do not assume that nominal raw payload equals actual filesystem space or memory usage.

### G — File signatures and missing metadata

The declared comparison rule is the PNG datastream signature, eight bytes at offset zero: `89 50 4E 47 0D 0A 1A 0A`. Examine these three separate synthetic listings. Do not open them as images.

| Test | Complete supplied listing (hex) |
|---|---|
| T1 | `89 50 4E 47 0D 0A 1A` |
| T2 | `89 50 4E 47 0D 0A 1A 0A` |
| T3 | `00 89 50 4E 47 0D 0A 1A 0A` |

For each listing, record available length, whether eight bytes at offset zero exist, whether every required signature byte matches, and what conclusion is justified. For T3 also identify the embedded pattern's offset. Distinguish an exact signature match from complete PNG structure, file integrity, authenticity and safety. A signature-only listing is not a complete PNG datastream.

Separately, someone provides just `80`, without a schema. Give at least two plausible interpretations, and state what is unknown. Do not choose one interpretation as the intended meaning without evidence.

### H — Verification and limitations

Provide one second-method check per field (including X, Y and Z), independent of the first reasoning method. For arithmetic use the bit-column and exact decimal/modulo calculations; for text use re-encoding; for signatures compare each byte at the declared offset. Merely repeating a calculator result or reading a key is not an independent check. State at least two limitations of your report, one concerning supplied data or missing metadata and another concerning actual observations or generalizability. Include any unresolved discrepancy and the steps needed to resolve it.

## 6. Blank worksheets and report templates

These tables are not completed learner evidence. Copy and fill them in your private workspace. Use additional space or paper wherever necessary. Record the original and corrected attempts separately.

### 6.1 Field map

| Field | Start hex / decimal | Width B | Last offset | Raw bytes | Logical code / interpretation | Result with units if applicable | Second check and result |
|---|---|---:|---|---|---|---|---|
| U | | | | | | | |
| S | | | | | | | |
| L | | | | | | | |
| B | | | | | | | |
| F | | | | | | | |
| D | | | | | | | |
| Q | | | | | | | |
| T | | | | | | | |
| X | | | | | | | |
| Y | | | | | | | |
| Z | | | | | | | |

Draw diagrams using your own values. A byte-order map must label increasing offsets and weights; a floating-point map must show the logical MSB-to-LSB ordering and the field widths. Label raw stored byte order separately from the reconstructed logical word.

### 6.2 Numeric representation worksheet

| Item | Manual calculation | Independent check | Discrepancy / status |
|---|---|---|---|
| 8-bit ranges and count | | | |
| Deliberately wrong byte order and correction | | | |
| FP32 sign/exponent/fraction/class | | | |
| FP64 sign/exponent/fraction/class | | | |
| Fixed-point signed integer, range, scale and resolution | | | |
| P1, P2, P3 classification | | | |
| Capacity and 56 kB comparison | | | |

### 6.3 Arithmetic trace (copy once per operation)

State case ID, operands, primary interpretation and exact mathematical result above the table. Start with incoming carry or borrow zero. For addition t = a + b + incoming; for subtraction t = a − b − incoming. Use the column rules in lesson 07, then record output and outgoing carry or borrow.

| Bit position | A bit | B bit | Incoming carry/borrow | Column total t | Output bit | Outgoing carry/borrow |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | | | | | | |
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |
| 7 | | | | | | |

| Case | Exact primary result | Exact alternative result | Stored bits/hex | Signed/unsigned stored values | Carry or borrow | Signed overflow? | Unsigned range violation? |
|---|---|---|---|---|---|---|---|
| E1 | | | | | | | |
| E2 | | | | | | | |
| E3 | | | | | | | |
| E4 | | | | | | | |

### 6.4 UTF-8, negative tests and ambiguity

| Scalar index | Byte offsets and raw bytes | Prefixes / payload | Code point | Re-encoded bytes |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

| Test | Length / metadata | Expected rule | Actual manual conclusion and reason | Verification |
|---|---|---|---|---|
| M1 | | | | |
| M2 | | | | |
| T1 | | | | |
| T2 | | | | |
| T3 | | | | |
| Isolated 80 | | | | |

### 6.5 Evidence record (repeat for each field or task)

```text
Task ID / attempt ID:
Date and environment:
Authorized workspace and tool/version (if actually used):
Source: Fixture B v1 (synthetic) or named negative test:
Exact input bytes and length:
Offset / width / signedness / scale / encoding / order (as applicable):
Manual workings and primary result:
Independent verification method and result:
Actual tool output (or Not observed — manual exercise):
Expected answer comparison (after independent attempt):
Discrepancy and corrected rule:
Fresh retest input, workings and result:
Evidence location / assistance received / status:
```

Use `Not applicable` for irrelevant metadata, rather than leaving ambiguity about whether it was forgotten. Use `Unknown` when metadata genuinely is absent. Never place an expected output in an observed-output field.

## 7. Optional authorized live inspection

This is optional for lab B, not a replacement for independent calculations. You may use the documented safe creation method from the guided lab after establishing a fresh private disposable folder. Use **fixture-b.bin**, not the existing fixture A file, and substitute only the exact B byte sequence using an approved data-only creation method. No new shell programming is required. If you cannot safely adapt the guided recipe, choose paper or ask an authorized mentor; do not improvise or change privileges. Do not write the textual hex listing into a file and claim that it is the raw byte record.

Before inspection, confirm the file was newly created successfully, contains only intended synthetic data and is in your current disposable directory. Stop if the target exists unexpectedly or creation fails. Use only the relevant branch below, which reads an already-created file. No writing or deletion is performed by these inspection commands.

Windows PowerShell 5.1 or 7 (after confirming folder and tool availability):

```powershell
Get-Location
Format-Hex -LiteralPath ./fixture-b.bin -ErrorAction Stop
(Get-Item -LiteralPath ./fixture-b.bin -ErrorAction Stop).Length
```

Linux/macOS Bash or compatible shell (after confirming folder and tool availability):

```sh
pwd
od -A x -t x1 -v fixture-b.bin && wc -c < fixture-b.bin
```

The options request hexadecimal offsets, one-byte hexadecimal groups and display of repeated rows. Use local help or the platform documentation listed in the lab README. A previously installed approved GUI hex viewer is also acceptable for inspecting your own known fixture. Inspect read-only; do not use a general image viewer or run the file.

Expected (not observed) length: 28 bytes. Compare the observed byte sequence to the original in Section 4. Row widths, hex capitalization, offsets and preview formatting may differ. Record the actual output, tool/version and whether all bytes match. If length differs, do not force the result; stop and investigate the cause. If the viewer is unavailable, mark optional live inspection pending and continue with the supplied listing. Do not copy an author-side transcript or the fixture listing as your own observation.

The final module practical assessment has a separate mandatory live-tool requirement. Neither this optional inspection nor the guided inspection automatically fulfills it. If that later requirement is blocked, final module mastery remains pending.

## 8. Deliverables, troubleshooting and correction

Prepare one independent report in your private workspace, on paper or in Markdown. A suggested working filename is `fixture-b-independent-report.md`; it is a learner-produced artifact, not an additional canonical curriculum file. A reviewer should be able to reconstruct every answer without accessing your computer. Preserve your initial attempt before opening Section 10.

| Deliverable | Required contents |
|---|---|
| Source and scope | Fixture identity/version, exact bytes, length, environment and authorization declaration |
| Field map | All 11 fields, offsets, widths, bytes, contracts and decoded results |
| Integer and byte-order worksheet | Both integer ranges, two byte-order calculations, deliberate wrong-order example and correction |
| Representation diagrams | At least one endianness map and one float field diagram |
| Numeric worksheets | FP32/FP64, signed fixed-point, three special values and capacity comparison |
| Arithmetic traces | Four complete eight-column traces, exact/stored results, carry/borrow and signed overflow distinctions |
| Text and negative cases | UTF-8 payloads and re-encoding, malformed sequences, three signature decisions, ambiguity example |
| Verification and correction | Independent checks for all fields, discrepancies, corrected reasoning, fresh retests |
| Evidence and limitations | Evidence labels, optional inspection status, assistance declaration, at least two limitations |

Use the troubleshooting guidance in [Labs/README.md](README.md) and the [learning notes](../learning-notes.md). Prioritize source and field-boundary checks before diagnosing mathematical errors.

| Symptom | Diagnose before correcting |
|---|---|
| Incorrect byte count | Offset labels counted as data, missing pair, wrong copy or textual rather than raw hex file |
| Correct-looking but wrong numeric value | Wrong field contract, byte order or signedness |
| Incorrect fixed-point result | Unsigned decode of Q, or scaling by f instead of 2^f |
| Float magnitude/class mismatch | Incorrect byte grouping, exponent bias or hidden bit |
| Wrong arithmetic decision | Primary interpretation unclear, or carry/borrow confused with signed overflow |
| Text preview differs | Wrong encoding, malformed/truncated input or reliance on glyph rendering |
| Signature declared valid file | Confusion between exact prefix and full structure or safety |
| Evidence unavailable | Mark not observed/pending; do not escalate, guess or fabricate |

Keep a correction log with task ID, original attempt, rule violated, corrected reasoning, independent check, new variant and outcome. If results disagree, do not erase the first attempt. If an error persists, record unresolved and seek guidance before claiming mastery. No live observation or competency score is prefilled.

## 9. Completion gate and independent mastery

Use the module's 0/1/2 scoring: 0 = incorrect or unable to demonstrate; 1 = correct with guidance or partial understanding; 2 = independently correct, explained and supported by reproducible evidence. An unattempted task is not assessed; a blocked required task is pending. Never convert a copied answer into independent score 2 merely by changing formatting.

| Gate | Evidence required | Initial status |
|---|---|---|
| G1 Source and field boundaries | Exact 28 bytes, complete nonoverlapping 11-field map | Not assessed |
| G2 Integer/byte order | Correct calculations and intentional wrong-order correction, diagram | Not assessed |
| G3 Scaled and floating representations | Correct Q signedness, F/D field arithmetic, diagram and all special classes | Not assessed |
| G4 Text | Exact scalar decoding, re-encoding and both invalid-sequence rejections | Not assessed |
| G5 Arithmetic | All four correct traces, interpretations and overflow/borrow/carry decisions | Not assessed |
| G6 Units | Exact capacity comparison and stated assumptions | Not assessed |
| G7 Negative tests and ambiguity | All three signature decisions, missing-metadata explanation and limitations | Not assessed |
| G8 Reproducibility | Second method for every field, complete evidence, corrected errors and fresh transfer | Not assessed |
| Safety veto | Authorized, safe, non-destructive procedure; stop conditions honored | Not assessed |
| Evidence-integrity veto | Authentic work, assistance declared, no false observations or hidden discrepancies | Not assessed |

Pass only after the independent report is complete, all critical interpretation decisions are correct, all assessed competencies demonstrate score 2 independently, and both vetoes pass. These vetoes are separate; averaging scores cannot compensate for either. Optional live inspection may remain pending without invalidating manual lab competence, but must never be represented as performed.

If you opened the key before attempting, received material solution guidance, or made a critical error, correct the misunderstanding and solve a new variant without its solution. Have a mentor select fresh operands, byte order or scale as appropriate, or choose new valid input yourself and independently verify it. For integrated transfer use a fresh, separately labeled synthetic record with a documented contract; do not change original B or use project C as a remediation answer sheet. Save the new input and both checks. Self-assessment must be labeled self-assessment. A score of 2 is demonstrated, not automatically awarded by reading this file.

## 10. Expected answer key — consult only after saving your independent attempt

The values below are derived from the supplied synthetic record and representation rules. They are not observed outputs from your computer, actual learner results or evidence of competency. Compare them only after completing your own manual work and second checks.

### 10.1 Source and all field results

The first row has 16 bytes and the second 12. The total is 28 B = 224 bits; offsets run from hex `00` to `1B` (decimal 0–27). Hex `0010` = 1×16 = 16. The field widths sum to 1+1+2+2+4+8+1+6+1+1+1 = 28.

| Field | Start hex / decimal | Last hex | Raw bytes | Logical pattern / result |
|---|---|---|---|---|
| U | 00 / 0 | 00 | `D2` | `11010010`, unsigned 210 |
| S | 01 / 1 | 01 | `80` | signed −128; unsigned raw code 128 |
| L | 02 / 2 | 03 | `FF 00` | `00FF`, 255 |
| B | 04 / 4 | 05 | `00 FF` | `00FF`, 255 |
| F | 06 / 6 | 09 | `00 00 20 C0` | `C0200000`, −2.5, normal |
| D | 0A / 10 | 11 | `40 04 00 00 00 00 00 00` | `4004000000000000`, +2.5, normal |
| Q | 12 / 18 | 12 | `E8` | signed integer −24, scaled −1.5 |
| T | 13 / 19 | 18 | `42 E2 82 AC C3 A9` | `B€é`, 3 code points, 6 B |
| X | 19 / 25 | 19 | `80` | signed −128 (unsigned raw 128) |
| Y | 1A / 26 | 1A | `FF` | signed −1 (unsigned raw 255) |
| Z | 1B / 27 | 1B | `02` | unsigned 2 |

For U, `D` = 13 = `1101`, `2` = `0010`; 13×16+2 = 210. Independently 128+64+16+2 = 210. The unsigned8 range is 0..255 and signed8 range −128..127; each has 256 patterns. For `80`, negative positional weight gives −128; unsigned-minus-modulus gives 128−256=−128. For Y, `FF` sums to 255 unsigned; 255−256=−1 signed, independently −128+127=−1. For Z, `00000010` has only weight 2 set. The same signed boundary check applies to X independently of S's role.

Byte order check:

```text
Increasing offsets ->  02      03       04      05
Bytes                  FF      00       00      FF
Field                  L (LE)           B (BE)
Byte weights           256^0   256^1    256^1   256^0
```

L = 255 + 0×256 = 255; B = 0×256 + 255 = 255. Logical order for both is `00 FF`, hence 0×256+255=255. Intentionally wrong interpretation of L as BE gives 255×256+0=65,280 (`FF00`). B as LE also gives 65,280. Correct the interpretation, not the data. Re-encode `00FF` under each contract to recover both original field byte sequences.

### 10.2 Floating-point and scaled results

```text
F: logical binary32, MSB -> LSB
  1 | 10000000 | 01000000000000000000000
  s | exponent | fraction
  1     8          23 bits
D: logical binary64, MSB -> LSB
  0 | 10000000000 | 0100 followed by 48 zero bits
  s | exponent   | fraction
  1      11          52 bits
```

The FP64 fraction starts with `01` and has 50 zero bits after that prefix (equivalently `0100` and 48 zeros). Both normal significands are 1.01₂ = 1+1/4 = 1.25.

| Item | F (binary32) | D (binary64) |
|---|---|---|
| Sign s | 1 | 0 |
| Stored exponent e | 128 | 1024 |
| Bias | 127 | 1023 |
| Actual exponent | 1 | 1 |
| Fraction F / 2^p | 1/4 | 1/4 |
| Class | Normal | Normal |
| Calculation | −1 × 1.25 × 2 = −2.5 | +1 × 1.25 × 2 = 2.5 |

Second check: 2.5 = `10.1`₂ = `1.01`₂ × 2¹. Construct the positive or negative normal encoding with exponent bias and fraction .01, then serialize using the specified byte order. The resulting F and D raw bytes match the field table. Byte order is separate from logical IEEE field ordering.

Q = `E8` = 232 unsigned, so signed I = 232−256 = −24. With f=4, x = I/16 = −1.5 exactly. Resolution is 1/16 = 0.0625 and range −128/16..127/16 = −8..7.9375. Independently `11101000` with signed scaled weights is −8+4+2+0.5=−1.5. Incorrect unsigned decoding would give 232/16=14.5, not the intended result. Re-encode −1.5×16=−24, 256−24=232=`E8`.

| Test | Exponent field | Fraction field | Classification |
|---|---|---|---|
| P1 `7FC00000` | 255 (all ones) | Nonzero | NaN |
| P2 `80000000` | 0 | 0 | Negative zero (sign=1) |
| P3 `7FF0000000000000` | 2047 (all ones) | 0 | Positive infinity (sign=0) |

Negative zero has a distinct bit encoding but compares numerically equal to positive zero under ordinary IEEE comparison. NaN is not an ordinary numeric result; infinity is not the largest finite value. The special patterns are not decoded with the normal-number formula.

### 10.3 Text and malformed cases

| Offsets hex | Bytes | Payload after prefix removal | Code point | Display |
|---|---|---|---|---|
| 13 | `42` | `1000010` | U+0042 | B |
| 14–16 | `E2 82 AC` | `0010 000010 101100` | U+20AC | € |
| 17–18 | `C3 A9` | `00011 101001` | U+00E9 | é |

The euro payload is 16 bits: `0010000010101100`, hex 20AC, decimal 8364. For é the 11 payload bits form 233 = hex E9. B is ASCII 66. Re-insert prefixes `0`, `1110/10/10` and `110/10`, respectively; the concatenation is exactly `42 E2 82 AC C3 A9`. There are three code points and six bytes; rendered glyph count is not the basis of the byte calculation.

M1 `ED A0 80` is invalid: stripping prefixes would give U+D800, a surrogate, not a Unicode scalar value. For lead ED the second byte must be 80..9F; A0 violates that boundary. M2 `E2 82` is invalid as a complete sequence: E2 requires two continuation bytes, but only one is present. Report truncation without inventing the missing byte.

### 10.4 Arithmetic results and independent checks

Each operation uses the same raw byte patterns across its primary and alternative interpretations. The following table includes both exact signed and exact unsigned arithmetic, regardless of primary interpretation.

| Case | Exact signed | Exact unsigned | Retained binary / hex | Retained signed / unsigned | Carry or borrow | Signed overflow | Unsigned range violation |
|---|---:|---:|---|---|---|---|---|
| E1 X+Y (signed) | −129 | 383 | `01111111` / `7F` | 127 / 127 | Carry 1 | Yes | Yes |
| E2 Z+Y (unsigned) | 1 | 257 | `00000001` / `01` | 1 / 1 | Carry 1 | No | Yes |
| E3 Z−Y (unsigned) | 3 | −253 | `00000011` / `03` | 3 / 3 | Borrow 1 | No | Yes |
| E4 X−Y (signed) | −127 | −127 | `10000001` / `81` | −127 / 129 | Borrow 1 | No | Yes |

E1: signed −128+(−1)=−129, outside −128..127. Unsigned 128+255=383=256+127. E2: unsigned 2+255=257=256+1; signed 2+(−1)=1. E3: unsigned 2−255=−253, add 256 to obtain retained code 3; signed 2−(−1)=3. E4: signed −128−(−1)=−127, in range; unsigned raw 128−255=−127, add 256 to obtain retained code 129. Although both exact E4 results happen to equal −127, the representability decisions differ. `81` means −127 signed or 129 unsigned.

The traces below list incoming and outgoing carry for E1/E2 and incoming and outgoing borrow for E3/E4. Each tuple is `(a,b,in,t,out-bit,out-carry-or-borrow)`. Rows run from bit 0 to bit 7.

| Bit | E1 X+Y | E2 Z+Y | E3 Z−Y | E4 X−Y |
|---:|---|---|---|---|
| 0 | `(0,1,0,1,1,0)` | `(0,1,0,1,1,0)` | `(0,1,0,-1,1,1)` | `(0,1,0,-1,1,1)` |
| 1 | `(0,1,0,1,1,0)` | `(1,1,0,2,0,1)` | `(1,1,1,-1,1,1)` | `(0,1,1,-2,0,1)` |
| 2 | `(0,1,0,1,1,0)` | `(0,1,1,2,0,1)` | `(0,1,1,-2,0,1)` | `(0,1,1,-2,0,1)` |
| 3 | `(0,1,0,1,1,0)` | `(0,1,1,2,0,1)` | `(0,1,1,-2,0,1)` | `(0,1,1,-2,0,1)` |
| 4 | `(0,1,0,1,1,0)` | `(0,1,1,2,0,1)` | `(0,1,1,-2,0,1)` | `(0,1,1,-2,0,1)` |
| 5 | `(0,1,0,1,1,0)` | `(0,1,1,2,0,1)` | `(0,1,1,-2,0,1)` | `(0,1,1,-2,0,1)` |
| 6 | `(0,1,0,1,1,0)` | `(0,1,1,2,0,1)` | `(0,1,1,-2,0,1)` | `(0,1,1,-2,0,1)` |
| 7 | `(1,1,0,2,0,1)` | `(0,1,1,2,0,1)` | `(0,1,1,-2,0,1)` | `(1,1,1,-1,1,1)` |

Read the output bits from bit 7 down to bit 0 to reconstruct the retained word. The final carry or borrow is the outgoing value of row 7. All four traces finish with 1, but only E1 has signed overflow. This is why neither final carry nor final borrow by itself diagnoses signed overflow. Independently check each retained code by reducing its exact mathematical result modulo 256, then apply the declared signedness. This is not a claim about traps, language overflow rules or architecture-specific flags.

### 10.5 Units and negative cases

28 B = 224 bits = 28/1024 KiB = 0.02734375 KiB. For 2048 raw copies: 2048×28 = 57,344 B; 57,344/1024 = 56 KiB. Independent check: 2048 = 2×1024, so each byte per record contributes 2 KiB for all copies, giving 28×2=56 KiB. Decimal 56 kB = 56,000 B. Thus 56 KiB exceeds 56 kB by 1,344 B. No allocation or metadata overhead is included.

| Signature test | Length | Offset-zero decision | Justified conclusion |
|---|---:|---|---|
| T1 | 7 B | Truncated; eighth byte absent | Available prefix matches but cannot establish the full signature |
| T2 | 8 B | All eight bytes match | Exact PNG signature only; required following chunks are absent |
| T3 | 9 B | Eight bytes available, mismatch at offset zero | Signature pattern is embedded at offset 1, not the required beginning of this listing |

For T3, offset zero is `00`, not `89`; the sequence at offsets 1..8 matches. None of these listings establishes a complete valid PNG, authenticity, integrity or safety. A file extension cannot establish those either. No actual image opening or parsing is required.

Isolated `80` could represent unsigned8 128, signed8 −128, or a continuation byte in UTF-8 when accompanied by an appropriate lead and other required bytes. Alone it is not a complete valid UTF-8 sequence. Its intended meaning is unknown without a contract. Do not assume that the signed field interpretation in this exercise applies to all instances of the byte elsewhere.

### 10.6 Evidence and limitations check

The second methods in this key are examples of mathematical checks, not learner evidence. Your report must contain your own work for all eleven fields. A correct limitation could be that the fixture is fictional and does not establish real instrument behavior; another could be that live inspection was not performed (only if that is true for your attempt). Other appropriate limitations include missing metadata for the isolated byte, raw capacity excluding actual allocation, and a signature match not proving structural validity or safety. State limitations applicable to your actual report, not a copied claim.

If your result disagrees with the key, compare bytes and contracts, recalculate independently, and retain the discrepancy until resolved. If the key was seen too early, use a genuinely fresh variant rather than repeating these numbers. Record status honestly.

## 11. Handoff and engineering relevance

This lab exercises the same habits used when debugging a binary record, data-ingestion failure, serialized model artifact, numeric boundary issue or multilingual text pipeline: preserve the source, declare a schema, calculate rather than guess, test failure cases and record reproducible evidence. It does not validate a production system or confer engineering certification.

After all independent gates and both vetoes pass, update the independent-lab record in `learning-notes.md` without rewriting the original fixture or claiming unobserved evidence. The next scheduled file is `Projects/README.md`, followed by `Projects/project-acceptance-criteria.md` before the implementation brief. The assessed project uses a separate fixture and must be completed independently. Passing lab B does not imply a project pass or final module mastery. Do not start the assessed work before reading its acceptance criteria.
