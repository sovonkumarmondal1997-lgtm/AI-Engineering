# Guided lab 01 — Decode a binary and hexadecimal data sheet

**Version:** 1.0 | **Level:** Stage 0 beginner | **Estimated study time:** 1.5–3 focused hours, plus remediation | **Mode:** guided, paper-first; optional local inspection

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**File:** `Labs/01-decode-a-binary-and-hex-data-sheet-guided-lab.md`

## 1. Purpose and learning outcomes

A colleague provides a short sequence of bytes and a description of what each field means. Your job is to reconstruct the intended values, explain your calculations and produce a report that another person can reproduce. This is a synthetic teaching record, not actual instrument telemetry, a network capture, an executable or an image. The record's schema is supplied; it cannot be deduced reliably from the bytes alone.

This lab brings together all twelve theoretical lessons. You will learn a repeatable engineering procedure: establish the contract, check the source length and boundaries, decode each field, evaluate arithmetic at a specified width, independently verify the results, and document uncertainties. A correct-looking number without its source, representation and reasoning is not sufficient.

By the end you should be able to:

- Convert among binary, hexadecimal and decimal; identify bit width, nibbles and bytes.
- Derive unsigned and two's-complement ranges and interpret the same pattern under both contracts.
- Decode multibyte integers and IEEE binary32 (FP32) and binary64 (FP64) fields in their declared byte order.
- Interpret a scaled integer, calculate resolution and explain rounding error.
- Extract UTF-8 payloads, reconstruct Unicode scalar values and reject a malformed sequence.
- Show complete carry and borrow traces; separate exact results from retained patterns and signed/unsigned range violations.
- Convert raw storage sizes using exact byte counts; compare a format signature at a specified offset without overclaiming file validity.
- Preserve the original data, produce independently checkable evidence, record corrections and distinguish supplied data from actual observations.

This is guided practice, not the independent lab or assessed project. No programming, circuit design, filesystem internals, network capture, cloud service or GPU is required.

## 2. Entry gate and study plan

Read [the laboratory guide](README.md), [the module README](../README.md) and [learning notes](../learning-notes.md). Confirm the Stage 0 overview and computer-literacy prerequisites from actual records. Before starting the integrated lab, demonstrate score 2 (independently correct with explanation) for the applicable core theory competencies, or complete targeted remediation first. Know how to use an ordinary calculator and save a disposable note. Do not infer mastery from the existence of lesson files.

| Lesson | Recall before the lab |
|---|---|
| `01-decimal-binary-and-hexadecimal-place-value.md` | Positional weights and powers |
| `02-decimal-binary-and-hexadecimal-conversions.md` | Repeated division, nibble grouping, round trips |
| `03-bits-nibbles-bytes-and-machine-words.md` | Width, bits, bytes and pattern counts |
| `04-decimal-and-binary-units-kb-kib-mb-mib-gb-gib.md` | Exact B, kB, KiB factors |
| `05-unsigned-integers-and-representable-ranges.md` | Unsigned endpoints |
| `06-signed-integers-and-twos-complement.md` | Signed endpoints, negative MSB weight |
| `07-binary-addition-subtraction-overflow-and-carry.md` | Carry, borrow, modular patterns, signed overflow |
| `08-fixed-point-and-floating-point-representation.md` | Scale, resolution, rounding, normalization |
| `09-ieee-754-fp32-fp64-rounding-and-special-values.md` | Sign, exponent bias, fraction, special classes |
| `10-ascii-unicode-code-points-and-utf8.md` | Payload prefixes and well-formedness |
| `11-endianness-byte-order-and-bit-order.md` | Whole-byte ordering |
| `12-binary-data-hex-dumps-and-file-signatures.md` | Offsets, lengths, signatures and safety |

Readiness check (write answers before looking at the recap): What is the value of `0x1C`? How many bits in three bytes? What does `FF` mean under signed8 and unsigned8? What is the signed8 maximum? How many bytes in 2 KiB? What is the difference between a supplied dump and observed tool output?

Recap: 28; 24; −1 and 255; 127; 2048 B; the former is an exercise input, the latter is an output actually produced by running a tool on an authorized fixture. If you cannot explain any answer, revisit the corresponding lesson and solve a different example before proceeding.

| Session block | Suggested minutes | Outcome |
|---|---:|---|
| Preparation and steps 1–3 | 20–35 | Correct source and integer map |
| Steps 4–6 | 25–45 | Float, fixed-point and text worksheets |
| Steps 7–9 | 25–40 | Arithmetic, capacity and signature results |
| Step 10 and report | 20–40 | Cross-checks and corrections |
| Optional local inspection | As available | Actual byte-viewer evidence or pending status |

The timings are guidance, not assessment criteria. Take breaks or extend the work when needed.

## 3. Environment, safety and evidence contract

Use paper, pencil, an offline ordinary calculator, a text editor, and optionally a platform-native hex viewer already available on a personal or approved non-administrator account. Paper-only completion of the numerical lab is valid. Live inspection is optional in this lab; the final module assessment has a separate mandatory live-tool gate that cannot be replaced by paper.

Work only in a new private disposable folder (or a paper folder). Do not access private files, secrets, unrelated documents, live device memory, physical disks, real network traffic, untrusted downloads or executables. Do not install tools, drivers or dependencies; use no elevated permissions, `sudo`, online conversion services, cloud resources or destructive commands. Never execute a `.bin` file or open the signature examples as images. Do not modify supplied curriculum files or the original fixture listing.

Before every local command, verify the current directory, authorization, shell type, target and absence of any existing target. Stop if the path is ambiguous, a file already exists, a permission prompt appears, the shell syntax is unfamiliar, or the tool behaves unexpectedly. Do not bypass restrictions. Use the paper procedure and record the reason. Do not claim live evidence if the tool was not run. Use a private working folder for your own report; suggested deliverable labels are not new curriculum files.

| Evidence class | Meaning in this lab |
|---|---|
| Supplied / synthetic | Fixture A and signature samples provided by the exercise |
| Derived / inferred | Results calculated using the declared contract |
| Observed | Output actually seen from your own authorized local inspection |
| Unknown / pending | Missing data, unavailable tool or unresolved discrepancy |

A locally created fixture remains synthetic in origin; its byte-viewer output, if actually collected, is observed. The expected key is neither observed evidence nor proof that you have mastered the topic. Preserve exact raw bytes and redact unrelated identifiers from shared transcripts.

## 4. Fixture A v1 — source and schema

### 4.1 Immutable source listing

Copy this exact 28-byte synthetic record. The leading four hex digits of each row are offsets, not data. The first row contains 16 bytes and the second 12.

```text
0000  A7 FB 34 12 12 34 00 00 D0 40 3F F0 00 00 00 00
0010  00 00 2C 41 C3 A9 E0 A6 95 7F 01 FF
```

### 4.2 Representation contract

Offsets are hexadecimal and start at zero. Lengths are decimal byte counts. All bytes are octets (8 bits). Fields are consecutive, with no padding, hidden header or trailer. BE = big-endian (most significant byte first); LE = little-endian (least significant byte first). UTF-8 is decoded as its specified sequence, not as a multibyte integer.

| Field | Start hex | Last hex | Length B | Interpretation contract |
|---|---|---|---:|---|
| U | 00 | 00 | 1 | unsigned8 |
| S | 01 | 01 | 1 | signed8 two's complement |
| L | 02 | 03 | 2 | unsigned16 LE |
| B | 04 | 05 | 2 | unsigned16 BE |
| F | 06 | 09 | 4 | IEEE binary32 LE |
| D | 0A | 11 | 8 | IEEE binary64 BE |
| Q | 12 | 12 | 1 | unsigned8 fixed-point, f=4 |
| T | 13 | 18 | 6 | UTF-8, no BOM, no newline |
| X | 19 | 19 | 1 | signed8 operand |
| Y | 1A | 1A | 1 | signed8 operand; reinterpret as unsigned8 only for specified operations |
| Z | 1B | 1B | 1 | unsigned8 operand |

```text
Increasing byte offsets (hex) ->
00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
 U  S  L  L  B  B  F  F  F  F  D  D  D  D  D  D
10 11 12 13 14 15 16 17 18 19 1A 1B
 D  D  Q  T  T  T  T  T  T  X  Y  Z
```

The table is the authoritative field map for the exercise. A label such as `12` in the offset column is hexadecimal 18, not decimal 12; a byte with the same printed digits is still a distinct piece of data.

### 4.3 Notation and compact formula card

Use `0x` or explicitly label hex. `n` = integer bit width; `m` = field length in bytes; `i` = position; `b_i` = bit at position i, counted from the least significant bit. `B_i` = unsigned value of byte i in increasing offset; `^` is exponentiation in this lab; `Σ` means sum the listed terms; `mod` means the nonnegative remainder.

| Task | Rule |
|---|---|
| Unsigned integer | U = Σ b_i × 2^i, i=0…n−1; range 0…2^n−1 |
| Signed two's complement | S=U if U<2^(n−1); otherwise S=U−2^n |
| Signed range | −2^(n−1)…2^(n−1)−1 |
| Field bounds | start + length ≤ total bytes; last = start + length − 1 |
| Byte order | BE = Σ B_i × 256^(m−1−i); LE = Σ B_i × 256^i |
| Fixed point | x=I/2^f; resolution=2^−f |
| Normal IEEE binary float | x=(−1)^s × (1+F/2^p) × 2^(e−bias) |
| Retained integer arithmetic | exact mathematical result mod 2^n |
| Digital size | 1 B=8 bits; 1 kB=1000 B; 1 KiB=1024 B |

In the floating formula, s is the sign bit, e the stored unsigned exponent, F the unsigned fraction-field integer, p the number of fraction bits. The implicit leading one applies only to normal encodings. The byte count and scale are metadata, not part of the numerical formula's result.

## 5. Guided decoding procedure

Try each numbered step on your own paper before using its hints. Record intermediate work, not only the final answer. The full expected-answer section is at the end; do not consult it until you have saved your first attempt. The hints explain the method but are not substitutes for your own calculations.

### Step 1 — Establish scope, length and field boundaries

Write: “Fixture A v1; synthetic; 28 bytes; no private input, no network; manual decoding with optional authorized read-only inspection.” Record date, environment and source version. Copy the two rows without copying their offset labels as data.

1. Count the byte tokens on each row separately and add them.
2. Convert decimal 16 to hex to explain the second row label `0010`.
3. Calculate the last valid offset using length minus one, and express it in decimal and hex.
4. Draw a 28-cell strip numbered `00` through `1B`. Place the field labels from Section 4.2. Check each field using start + length and ensure the next field begins exactly where the previous one ends.
5. Check the boundary-crossing FP64 field: its start is `0A` and length is eight; it must continue across the row break, not stop at `0F`.
6. If your copied bytes differ from the source, preserve the error in the correction log, then correct the working copy before interpretation.

| Check | My calculation / evidence |
|---|---|
| Row counts and total | |
| First and final valid offsets | |
| FP64 last offset and next field | |
| Sum of all declared field lengths | |
| No gaps/overlaps or missing bytes | |

**Boundary variation:** imagine the record ends one byte early. Identify which field becomes unavailable and why no decoder may invent its value. This variation is hypothetical, not a changed source fixture.

### Step 2 — Convert the first two bytes and derive the integer ranges

At offset `00`, read `A7`. Write the two four-bit nibbles using the hex table. Concatenate them, preserving all eight bits. Calculate the decimal value by hexadecimal place value, then check with binary positional weights. At offset `01`, read `FB`. First compute its unsigned interpretation, then use the signed rule; its MSB is 1. Check the signed result using the negative weight of bit 7 or invert-plus-one to recover the magnitude.

Example of the procedure on **different data**: `0xB2` = 11×16+2 = 178. Its binary representation is `10110010`. Under signed8, 178−256 = −78. The bytes have not changed; the interpretation has.

Derive the unsigned8 range from 2^8 possible patterns including zero. Derive the signed8 range from one negative MSB weight and seven positive positions. Identify all endpoint patterns.

| Item | My result | Independent check |
|---|---|---|
| A7: high and low nibble | | |
| A7: binary and decimal | | |
| FB: unsigned decimal | | |
| FB: signed decimal | | |
| Unsigned8 endpoints and pattern count | | |
| Signed8 endpoints and pattern count | | |

### Step 3 — Decode both 16-bit fields

Extract two bytes at `02` and two at `04`, keeping their physical order. Draw their logical high-first word separately. For LE reverse the order of the two whole bytes when writing a logical hex word; for BE keep the sequence. Do not reverse individual bits, nibbles or the whole record.

```text
Increasing offsets:  02  03      04  05
Supplied bytes:      34  12      12  34
Contract:              LE          BE
Weights:             1   256     256  1
```

Calculate each by the appropriate base-256 formula after converting `34` and `12` to decimal. Compare the logical word and arithmetic answers. Intentionally use the wrong byte order for each field once and label the result “wrong-contract demonstration,” not a corrupted observation. Restore the correct contract afterwards.

| Field | Raw bytes | Logical hex | Weighted sum | Value | Wrong-order value |
|---|---|---|---|---|---|
| L | | | | | |
| B | | | | | |

Explain why different byte sequences can represent the same value, and why an unknown byte-order contract cannot be inferred from this observation.

### Step 4 — Decode FP32 and FP64 and classify two special patterns

The four bytes at `06` use binary32 LE; the eight at `0A` use binary64 BE. Extract exact slices first. Reconstruct the high-first logical hex word, expand each hex digit to four bits, and split into fields. Do not treat exponent bits as a two's-complement integer.

| Format | Sign bits | Exponent bits | Fraction bits p | Bias | Normal exponent field |
|---|---:|---:|---:|---:|---|
| binary32 | 1 | 8 | 23 | 127 | 1–254 |
| binary64 | 1 | 11 | 52 | 1023 | 1–2046 |

```text
FP32: [s][ exponent: 8 ][ fraction: 23 ]
FP64: [s][ exponent: 11 ][ fraction: 52 ]
```

1. For FP32, label s, e and F. Calculate e−127. Convert the fraction field into fractional weights; then calculate the significand and multiply by the power of two. Classify the result.
2. For FP64, repeat with bias 1023 and 52 fraction bits. Account for the row break in the original dump.
3. Verify each finite result by writing its binary scientific notation, reconstructing the sign, biased exponent and fraction bits and comparing all original bytes after reapplying the declared byte order.
4. Separately classify logical FP32 `7F800000` and `00000001`. All-ones exponent and zero fraction encodes infinity; zero exponent and nonzero fraction encodes a subnormal with no implicit leading one. Calculate the value of the latter using `F/2^23 × 2^−126` (positive sign).

| Field | Raw bytes | Logical hex | s | e | F | e−bias (normal) | Significand | Class/value |
|---|---|---|---|---|---|---|---|---|
| F | | | | | | | | |
| D | | | | | | | | |

Do not use a display rounded to a few decimal digits as the only evidence. A logical hex word is not proof of native memory layout. These exercises decode specified interchange fields, not processor-specific operations.

### Step 5 — Decode fixed point and evaluate rounding

At offset `12`, extract one byte. Convert it to the unsigned integer I. The contract says f=4 fractional positions, so divide by 2^4. Derive the resolution and unsigned range using the endpoints of I. Verify by drawing the binary point between the high and low four-bit groups and summing their positional weights.

Now consider encoding the exact decimal number 0.1 in the same format, without changing Fixture A. Use nearest-integer rounding (ties to even if a tie occurs): calculate 0.1×16, round to an integer, check that the rounded code fits unsigned8, divide back by 16 and compute error = stored minus exact. The number 0.1 is not a halfway case here. For comparison, truncate toward zero and compute that stored value and signed error. No silent wrap or saturation is permitted; an out-of-range input would need an explicit policy.

| Quantity | My working |
|---|---|
| Byte, I, scale and decoded value | |
| Minimum, maximum, resolution | |
| 0.1 scaled exact value and nearest code | |
| Reconstructed value and signed/absolute error | |
| Truncated code, reconstructed value and signed error | |

Explain why the exact decimal quantity can differ from the stored approximation, even when the arithmetic decoder is correct.

### Step 6 — Decode UTF-8 text and reject an invalid sequence

Extract six bytes at offsets `13`–`18` inclusive. Record the exact bytes in their supplied order. Do not interpret the entire text field as a number or reverse it to match the CPU.

| UTF-8 length | Prefix and payload template | Valid scalar range |
|---|---|---|
| 1 | `0xxxxxxx` | U+0000–U+007F |
| 2 | `110xxxxx 10xxxxxx` | U+0080–U+07FF |
| 3 | `1110xxxx 10xxxxxx 10xxxxxx` | U+0800–U+FFFF excluding surrogates |
| 4 | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` | U+10000–U+10FFFF |

For each scalar, expand bytes to binary, identify the lead and continuation prefixes, strip them, join the payload and evaluate the resulting binary number. Convert it to `U+` hexadecimal notation. Check shortest encoding, length, surrogate exclusion and upper limit. Re-encode to recover exactly the original bytes. The prefixes are framing information, not separate characters. A code point is not a count of visible glyphs.

| Byte offsets | Raw bytes | Prefix/payload groups | Joined payload | Code point | Re-encoded bytes |
|---|---|---|---|---|---|
| 13 | | | | | |
| 14–15 | | | | | |
| 16–18 | | | | | |

Separately evaluate `C0 AF` as a candidate UTF-8 sequence. Show why its lead is forbidden and why the attempted two-byte encoding of an ASCII-range scalar would be overlong. Reject the input; do not silently accept a decoded slash. Report the original text's byte count and scalar count separately. Do not add a BOM or newline to the record.

### Step 7 — Perform fixed-width integer arithmetic

Extract X, Y and Z at `19`, `1A`, `1B`. Decode X and Y as signed8 and Z as unsigned8; explicitly reinterpret Y as unsigned8 for the specified unsigned operations. Use the mathematical model of retaining the low eight result bits, not a claim about a real language's overflow behavior.

For addition, start at bit 0 with carry-in 0. Let t=a+b+carry-in. Output t mod 2 and carry-out = floor(t/2). For subtraction, start with borrow-in 0; t=a−b−borrow-in. If t<0, output t+2 and borrow-out 1; otherwise output t and borrow-out 0. Use each outgoing carry/borrow as the next column's incoming value. `floor` means round down to an integer. For signed overflow, compare the exact mathematical signed result with −128…127; for unsigned addition check against 0…255, and for unsigned subtraction a negative exact difference gives a final borrow.

Perform these three tasks independently of the answer key:

- signed8 X+Y: decode both as signed, find exact sum, trace all eight columns, report retained bits, final carry and signed overflow.
- unsigned8 Z+Y: interpret both as unsigned, report exact sum, retained bits, carry and unsigned overflow.
- unsigned8 Y−Z: report exact difference, retained bits and final borrow (unsigned underflow). Verify using the nonnegative modulo-256 remainder.

Copy this trace for each operation. For subtraction use the borrow column instead of carry; use 0 or 1, never a negative borrow.

| Bit i (right to left) | a_i | b_i | Carry/borrow in | Column total t | Result bit | Carry/borrow out |
|---:|---|---|---|---|---|---|
| 0 | | | 0 | | | |
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |
| 7 | | | | | | |

| Operation | Exact result | Stored bits/hex | Stored interpreted value | Carry/borrow | Relevant overflow or underflow |
|---|---|---|---|---|---|
| signed X+Y | | | | | |
| unsigned Z+Y | | | | | |
| unsigned Y−Z | | | | | |

Verify every retained pattern by modulo 256 and the exact results by decimal arithmetic. Explain why a signed sum can overflow without a final carry. Hardware subtraction flag conventions are deferred; the borrow here is mathematical column borrow, not a processor flag.

### Step 8 — Capacity and units

Assume tightly packed raw records with no metadata, compression, padding, filesystem overhead or allocation overhead. Calculate the following through exact byte counts:

| Requirement | Calculation | Result with unit |
|---|---|---|
| One fixture in bits | | |
| One fixture in KiB | | |
| 1024 copies in B | | |
| 1024 copies in KiB | | |
| 1024 binary32 elements in B | | |

Check by multiplying KiB by 1024 to recover B and dividing bits by 8. Compare fixture storage and float-element storage only under these stated assumptions. A byte count does not measure runtime memory use, GPU allocation or disk overhead.

### Step 9 — Compare file signatures without opening files

These are separate supplied byte listings, not fields in Fixture A, not complete images, and not files to execute or open. The PNG signature is the exact sequence `89 50 4E 47 0D 0A 1A 0A` at offset zero of a PNG datastream.

```text
S1: 89 50 4E 47 0D 0A 1A 0A
S2: 89 50 4E 47 0D 0A 1A 0B
```

Compare the length, offset and each byte. Mark match/mismatch and whether the complete required PNG structure is established. A complete signature alone does not establish integrity, authenticity or safety. Required PNG chunks are not present in S1. The signature is not a cryptographic signature or checksum. Do not use the filename extension to substitute for the comparison.

| Sample | Length | First differing offset (if any) | Signature match at zero? | What remains unknown or invalid? |
|---|---|---|---|---|
| S1 | | | | |
| S2 | | | | |

### Step 10 — Independently verify and prepare a report

Perform the second method before looking at the expected key. Compare your first and second results, retain discrepancies and correct the reasoning before a fresh retest.

| Field or task | First method | Second method |
|---|---|---|
| Source and boundaries | Row count and field map | Sum lengths and verify contiguous endpoints |
| U and S | Hex weights / signed modulus | Binary weights / negative MSB or complement magnitude |
| L and B | Logical word | Base-256 weighted sum |
| F and D | Field extraction and formula | Re-normalize decoded value and reconstruct bytes |
| Q | Integer divided by scale denominator | Binary fractional positional weights |
| T | Strip prefixes | Re-encode payload and compare all bytes |
| X, Y, Z and arithmetic | Bit columns | Exact decimal result and nonnegative remainder |
| Capacity | Unit multiplication/division | Inverse unit conversion |
| Signatures | Eight-byte comparison | Recheck declared offset, length and last byte |

Do not use the same calculator output twice as two independent methods. If a mismatch remains, mark the result pending and do not certify it. A known expected value is useful for diagnosis after independent work, but not a second derivation by itself.

## 6. Optional local inspection — only after safety orientation

You may complete all calculations with the supplied listing. For actual tool evidence use only one branch below, with a known authorized shell, in an empty disposable folder that you created using the GUI. Confirm the location first; neither `fixture-a.bin` nor `text-demo.txt` may already exist. Never run the `.bin` file. No local command is required if the environment is unsafe or unfamiliar. These are fixed recipes, not a programming lesson. Refer to the platform learning resources in [Labs/README.md](README.md) and local tool help.

### 6.1 Windows PowerShell 5.1 or 7

Run `Get-Location` separately and check that it is the new authorized folder. If you cannot confirm it, stop. Check `Get-Help Format-Hex` for your version. Then run only the following block. The byte list contains exactly the fixture bytes; create-new mode prevents overwriting an existing target, and the stream is closed before inspection.

```powershell
$bytes = [byte[]](0xA7,0xFB,0x34,0x12,0x12,0x34,0x00,0x00,0xD0,0x40,0x3F,0xF0,0x00,0x00,0x00,0x00,0x00,0x00,0x2C,0x41,0xC3,0xA9,0xE0,0xA6,0x95,0x7F,0x01,0xFF)
$path = Join-Path (Get-Location).Path 'fixture-a.bin'
try {
    $stream = [System.IO.File]::Open($path, [System.IO.FileMode]::CreateNew)
    try { $stream.Write($bytes, 0, $bytes.Length) } finally { $stream.Dispose() }
    Format-Hex -LiteralPath $path -ErrorAction Stop
    (Get-Item -LiteralPath $path -ErrorAction Stop).Length
} catch { throw }
```

The creation step writes the supplied bytes as binary data; the remaining commands inspect them and their length without changing the file. If any step fails, stop. Do not inspect an existing or partially written file as if it were a successful creation. Use a new authorized empty folder or paper. No `-Force` or permission changes. Different PowerShell versions may format the dump differently; compare byte values and offsets rather than the ASCII preview.

### 6.2 Linux/macOS Bash or compatible POSIX shell

Run `pwd` separately and confirm the new disposable directory. Check local `man od` or `od --help` if supported. Do not run unfamiliar syntax in a different shell. Then run the block below:

```sh
( set -C; printf '\247\373\064\022\022\064\000\000\320\100\077\360\000\000\000\000\000\000\054\101\303\251\340\246\225\177\001\377' > fixture-a.bin ) &&
    od -A x -t x1 -v fixture-a.bin &&
    wc -c < fixture-a.bin
```

`printf` with the supplied octal escapes creates binary bytes (for example `\247` is 2×64+4×8+7=167). Octal is only a literal creation mechanism here, not an extra required topic. `set -C` enables noclobber for ordinary existing regular-file targets in this subshell; it is not a substitute for an empty authorized directory with no existing target. The `&&` chain stops subsequent commands on failure. `od -A x` displays hexadecimal offsets, `-t x1` uses one-byte hex groups, and `-v` retains repeated rows. `wc -c` counts bytes. If any command fails, stop and record why; no escalation or destructive recovery.

### 6.3 GUI or paper fallback

An already-installed and authorized GUI hex viewer may inspect a new data-only file created with an approved exact-byte tool. Do not use a normal text editor to type the literal letters `A7 FB` and call the result the fixture. Those characters are a textual representation, not the two byte values. If the file cannot be created exactly, use the supplied paper listing and label live inspection pending. Do not download software or upload bytes to a web converter for this lab.

Optional text demonstration: in a new disposable `text-demo.txt`, use an editor that explicitly supports UTF-8 without BOM and no added newline to save only `Aéক`. Inspect only this file; expected raw bytes `41 C3 A9 E0 A6 95` (6 B). A BOM, newline or normalization change must be recorded as an actual difference, not silently removed from evidence. Do not force settings you do not understand. This is not Fixture A.

### 6.4 Expected inspection and actual evidence

Expected fixture bytes are exactly those in Section 4.1. `wc -c` or file length should be 28. A GNU-style display may show the next offset `00001c` (one past the end); that is not a data byte. Output formatting varies by tool. Do not paste an expected display into your observed field.

```text
Date/time:
Platform and version (if known):
Approved tool and version:
Current directory confirmed (redact private path when sharing):
Source: synthetic Fixture A v1
Creation status (actual / not attempted / blocked):
Observed byte listing (only if actually run):
Observed file length:
Expected length: 28 B
Exact byte comparison:
Discrepancy and safe next step:
Live inspection status (observed / pending):
```

Keep your report private. Clean up only through the GUI after confirming ownership and that the folder contains only disposable files; no deletion command is necessary. If unsure, leave the files alone. A successful optional inspection proves only what was observed for this synthetic file, not independent mastery or the final live assessment.

## 7. Troubleshooting and remediation

| Symptom | Likely cause to investigate | Safe correction |
|---|---|---|
| File length differs | Wrong target, textual hex, extra BOM/newline, interrupted write | Check authorized location and creation status; stop and use paper if uncertain |
| Second row appears at offset 10 | Hex versus decimal confusion | `0x10` is 16; row labels are not data |
| FP64 field has six bytes | Row break mistaken for field boundary | Include offsets 10 and 11 hex |
| Both integer results differ from expected | Wrong byte order or grouping | Reapply each field contract independently |
| Negative value appears positive | Signedness omitted | Compare unsigned and signed rules at declared width |
| Floating result looks huge | Wrong logical word or exponent bias | Reconstruct byte order then split exact field widths |
| Text decodes to unrelated symbols | Wrong prefix grouping or changed bytes | Check exact UTF-8 sequence and scalar boundaries |
| Signed overflow disagrees with carry | Different overflow definitions | Compare exact signed result with signed range |
| Signature appears valid from first four bytes | Partial comparison | Check all eight at offset zero; do not infer complete file |
| Access denied, target exists or unexpected command | Unsafe or ambiguous environment | Stop; record blocker and use paper, never change permissions |

After any numerical error, write the incorrect assumption, correct rule, independently recomputed result, and a fresh variation that tests the same concept. If source bytes were copied incorrectly, record and repair the copy; do not rewrite the supplied source. Do not mark an unresolved item passed.

## 8. Required deliverables and report structure

Submit one coherent report or clearly organized paper worksheets. Preserve the original source listing. Use descriptive labels below in your own private notes, not new files in the curriculum tree.

| Deliverable | Required contents |
|---|---|
| Annotated byte table | All 11 fields, offsets, widths, raw bytes, logical words when applicable, representation contract |
| Range/unit worksheet | Signed and unsigned endpoints, pattern counts, exact capacity calculations and assumptions |
| Binary arithmetic trace | Three full column traces, exact and stored results, carry/borrow and range decisions |
| Floating and fixed-point map | Both IEEE layouts, bias calculations, special classes, Q scale/range/error |
| UTF-8 map | Prefix/payload groups, code points, re-encoding, malformed case rejection |
| Signature comparison | S1 and S2 byte comparison at offset zero; explicit limitations |
| Verification and corrections | One independent check for each field, discrepancies, fresh retests |
| Environment/evidence status | Date, source, manual or live mode, actual tool output if performed, pending items, privacy/safety declaration |

Use the following record for each task in your report or `learning-notes.md`:

```text
Topic / lab task (exact filename and step):
Date / environment:
Prerequisite recall:
Definition in my own words / why it matters:
Contract (base, width, signedness, scale, encoding, byte order):
Raw input / source / evidence class:
Manual steps with units and intermediate values:
My calculated result before seeing the key:
Expected result (compare after first attempt):
Observed result (only if actually performed; otherwise not observed):
Independent verification method and result:
Boundary case / misconception:
Discrepancy, uncertainty, correction and fresh retest:
Reference section or URL consulted:
Mastery score (0/1/2) / evidence location:
```

A reviewer must be able to reproduce your derived answers without needing your machine or your private files. Use the independent check before comparing with the key; record why the two methods should agree. If the key and your verified work disagree, mark the discrepancy and investigate rather than altering the evidence.

## 9. Completion gate and independent transfer

Use the 0/1/2 scale from the module: 0 = cannot demonstrate or incorrect; 1 = correct with guidance; 2 = independently correct, explained and reproducibly verified. Guided completion is at most 1 until a fresh independent demonstration. A completed guided report does not pass the project or the module. Theory mastery and lab readiness are different from independent integrated performance.

| Gate | Required evidence | Status (learner fills) |
|---|---|---|
| G1 | Exact source, all 11 fields and boundaries | Pending |
| G2 | All integer conversions, ranges and byte-order decisions correct | Pending |
| G3 | Both floating fields, special classes, fixed-point and error correct | Pending |
| G4 | All UTF-8 scalars and malformed case correct | Pending |
| G5 | Three arithmetic operations with complete traces and correct overflow/borrow decisions | Pending |
| G6 | All capacity and signature decisions correct | Pending |
| G7 | Complete report, second checks, corrected discrepancies | Pending |
| G8 | Reproduce at least three calculations without following this example | Pending |
| Safety veto | All activity authorized and non-destructive within scope | Pending |
| Evidence veto | No invented observation, omitted unresolved discrepancy or copied key as independent work | Pending |
| Optional live inspection | Actual transcript and exact bytes, or explicit pending reason | Pending |

After your report is corrected, close the example and reproduce at least three calculations (e.g., a signed decode, a byte-order sum and a binary arithmetic trace). Then try small fresh variations to confirm the method, not memory. Suggested transfer inputs, separate from Fixture A: signed8 `F7`, LE unsigned16 `21 43`, unsigned8 `FA+08`. Derive their answers yourself before consulting the small check below. Do not claim a score of 2 from these guided suggestions alone; the next independent lab provides fresh integrated tasks.

**Fresh variation check:** `F7` is −9 signed8; LE `21 43` is `4321` = 17185; unsigned8 `FA+08` gives exact 258, stored `02`, carry 1. Record your own traces and corrections. Any miss needs another fresh variation.

Both vetoes are mandatory regardless of numerical score. If a safety boundary was violated, stop and remediate safely before a fresh attempt. If evidence was fabricated or a mismatch concealed, correct the evidence and demonstrate again. Optional local inspection may remain pending without blocking the guided paper gate, but the separate mandatory final live practical gate remains pending until genuinely demonstrated.

## 10. Expected answer key — open only after your first attempt

The following are **derived expected answers for the supplied synthetic data**, not observed tool results and not learner grades. Check your manual calculations against them after completing the steps. If you read the key prematurely, label the work guided and use new cases for independent demonstration.

### 10.1 Source and integers (steps 1–3)

16+12=28 B. Last offset is 27 decimal = `1B`. FP64 begins at hex `0A` (10), ends at decimal 17 = hex `11`; Q begins at `12`. Sum of widths = 1+1+2+2+4+8+1+6+1+1+1 = 28. If the last byte is absent, Z is unavailable and the record fails its fixed-length contract.

`A7`: high nibble `1010`, low `0111`; byte `10100111`. Hex weights 10×16+7=167. Binary weights 128+32+4+2+1=167.

`FB`: `11111011`; unsigned 15×16+11=251. Signed 251−256=−5. Negative-MSB check: −128+64+32+16+8+0+2+1=−5. Invert `11111011` to `00000100`, add one to recover magnitude 5. Unsigned8 endpoints 0 (`00`), 255 (`FF`); signed8 endpoints −128 (`80`), 127 (`7F`), both 256 patterns. Signed range derives from −2^7 and 2^7−1; unsigned range from 2^8−1.

Both 16-bit fields have logical word `1234`. LE `34 12`: 52+18×256=52+4608=4660. BE `12 34`: 18×256+52=4660. Wrong-order decoding gives logical `3412`: 52×256+18=13330 in either field. Unsigned16 range is 0…65535. No physical bit reversal occurs.

### 10.2 Float and fixed-point results (steps 4–5)

FP32 raw `00 00 D0 40` LE → logical `40D00000`:

```text
0 | 10000001 | 10100000000000000000000
s      e                fraction
```

s=0; e=129; unbiased exponent 129−127=2. Fraction is 1/2+1/8=0.625, F=5×2^20=5242880. Normal significand 1.625. Value = 1.625×2^2=6.5. Reconstruct from `110.1` binary = `1.101` ×2^2; store exponent 129, fraction `101` and 20 zero bits, group to `40D00000`, then reverse whole bytes to reproduce the raw LE field.

FP64 raw `3F F0 00 00 00 00 00 00` BE → logical `3FF0000000000000`. Sign 0, exponent `01111111111` (1023), fraction 52 zero bits. e−1023=0; significand 1; value 1×2^0=1.0, normal. Reconstruct from `1.0` ×2^0, biased exponent 1023 and zero fraction to recover the same bytes in BE.

`7F800000`: s=0, e=255, F=0 → positive infinity. `00000001`: s=0, e=0, F=1 → positive subnormal 2^−149. Neither should be decoded with the normal hidden-one rule.

Q raw `2C` = 2×16+12=44. Unsigned8 f=4: scale 1/16, resolution 0.0625; range 0 to 255/16=15.9375. Decoded 44/16=2.75. Binary `0010.1100` gives 2+1/2+1/4=2.75. The binary point is implied, not stored. For exact 0.1, scaled value 1.6 → nearest integer 2, stored code `02` → 0.125; signed error +0.025, absolute error 0.025. Truncation gives 1, code `01`, 0.0625, signed error −0.0375. Both codes fit; nearest error is smaller in this case.

### 10.3 Text results (step 6)

| Offset hex | Bytes | Prefix-stripped payload | Scalar value |
|---|---|---|---|
| 13 | `41` | `1000001` | U+0041, decimal 65, A |
| 14–15 | `C3 A9` | `00011 101001` | U+00E9, decimal 233, é |
| 16–18 | `E0 A6 95` | `0000 100110 010101` | U+0995, decimal 2453, ক |

Recombine the two-byte payload as 3×64+41=233. Three-byte payload gives 0×4096+38×64+21=2453. Insert lead prefixes `0`, `110`, `1110` respectively and `10` before each continuation payload to reconstruct the exact six bytes. All three scalar values fit their shortest valid forms. Text `Aéক` contains three code points and six bytes under this declared contract, without BOM/newline. `C0 AF` would reconstruct U+002F if the payload were mechanically joined, but `C0` is prohibited and ASCII-range U+002F must use one byte `2F`; reject the overlong sequence rather than outputting it as valid text.

### 10.4 Arithmetic results (step 7)

X=`7F` signed 127; Y=`01` signed or unsigned 1; Z=`FF` unsigned 255. The following traces list bits from i=0 through i=7, so read the result column from bottom to top for the retained pattern. Incoming value at each row equals the previous outgoing value.

| i | X bit | Y bit | Carry in | t | Result | Carry out |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 1 | 0 | 2 | 0 | 1 |
| 1 | 1 | 0 | 1 | 2 | 0 | 1 |
| 2 | 1 | 0 | 1 | 2 | 0 | 1 |
| 3 | 1 | 0 | 1 | 2 | 0 | 1 |
| 4 | 1 | 0 | 1 | 2 | 0 | 1 |
| 5 | 1 | 0 | 1 | 2 | 0 | 1 |
| 6 | 1 | 0 | 1 | 2 | 0 | 1 |
| 7 | 0 | 0 | 1 | 1 | 1 | 0 |

Signed X+Y exact 128; retained `10000000` (`80`) interpreted as signed −128; carry 0; signed overflow yes. Unsigned raw sum 127+1=128 fits. The mathematical signed result does not fit the signed range.

| i | Z bit | Y bit | Carry in | t | Result | Carry out |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 1 | 0 | 2 | 0 | 1 |
| 1 | 1 | 0 | 1 | 2 | 0 | 1 |
| 2 | 1 | 0 | 1 | 2 | 0 | 1 |
| 3 | 1 | 0 | 1 | 2 | 0 | 1 |
| 4 | 1 | 0 | 1 | 2 | 0 | 1 |
| 5 | 1 | 0 | 1 | 2 | 0 | 1 |
| 6 | 1 | 0 | 1 | 2 | 0 | 1 |
| 7 | 1 | 0 | 1 | 2 | 0 | 1 |

Unsigned Z+Y exact 256; retained `00000000` (`00`), carry 1, unsigned overflow yes. 256 mod 256=0. The mathematical result is not zero.

| i | Y bit | Z bit | Borrow in | t | Result | Borrow out |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | −1 | 1 | 1 |
| 2 | 0 | 1 | 1 | −2 | 0 | 1 |
| 3 | 0 | 1 | 1 | −2 | 0 | 1 |
| 4 | 0 | 1 | 1 | −2 | 0 | 1 |
| 5 | 0 | 1 | 1 | −2 | 0 | 1 |
| 6 | 0 | 1 | 1 | −2 | 0 | 1 |
| 7 | 0 | 1 | 1 | −2 | 0 | 1 |

Unsigned Y−Z exact −254, retained `00000010` (`02`), borrow 1 and unsigned range violation. Verify −254+256=2. As an alternative modular check, the eight-bit complement of `FF` plus 1 is `01`; `01+01` retains `02`. In this case the final carry of that addition is 0, consistent with the mathematical borrow, but do not generalize truncated complement carries to every subtraction case (see lesson 07).

### 10.5 Capacity and signatures (steps 8–9)

28 B ×8=224 bits; 28/1024=0.02734375 KiB. 1024×28=28672 B=28 KiB. 1024×4 B=4096 B (4 KiB) for tightly packed binary32 elements. The raw byte assumptions exclude metadata and overhead.

S1 contains all eight required signature bytes at offset zero. It matches the signature but is not a complete PNG datastream because required chunks are absent. S2 differs at offset 7 (`0B` instead of `0A`); exact match fails. Neither listing establishes file safety or authenticity. No actual PNG parser or image viewer was used or required.

### 10.6 Annotated expected field summary

| Field | Offset hex | Raw bytes | Expected interpretation |
|---|---|---|---|
| U | 00 | A7 | 167 |
| S | 01 | FB | −5 signed, 251 unsigned |
| L | 02 | 34 12 | 4660 |
| B | 04 | 12 34 | 4660 |
| F | 06 | 00 00 D0 40 | +6.5 normal |
| D | 0A | 3F F0 00 00 00 00 00 00 | +1.0 normal |
| Q | 12 | 2C | 2.75 |
| T | 13 | 41 C3 A9 E0 A6 95 | Aéক |
| X | 19 | 7F | 127 signed |
| Y | 1A | 01 | 1 signed or unsigned |
| Z | 1B | FF | 255 unsigned |

## 11. Engineering relevance and handoff

The transferable skill is contract-aware, independently verified interpretation: software engineers validate numeric ranges and byte lengths; data engineers check schemas and malformed text; platform engineers distinguish raw capacity from actual resource usage; ML and AI infrastructure engineers reason about numeric representation, precision and raw tensor size. Future work introduces real file formats, APIs, hardware, programming languages and system performance. This lab does not implement a production parser, assess model quality, or establish the security of a file.

Review your error log, complete all guided gates and the three independent repetitions, then record the result in `learning-notes.md`. The next scheduled file is `Labs/02-independent-practice-and-evidence.md`. It uses different supplied data and requires independent reasoning without copying this guided key. Do not proceed until the guided gate and prerequisite remediation are complete. The assessed project and module mastery check remain separate.
