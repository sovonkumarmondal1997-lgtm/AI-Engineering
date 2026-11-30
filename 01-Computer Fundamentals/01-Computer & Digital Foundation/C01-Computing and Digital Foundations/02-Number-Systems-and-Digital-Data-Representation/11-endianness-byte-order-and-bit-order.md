# 11 — Endianness, byte order and bit order

**Version:** 1.0  
**Level:** Complete beginner — Stage 0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**File:** `11-endianness-byte-order-and-bit-order.md`

## 1. Introduction — the same value can have different byte layouts

In the preceding lessons, you learned how binary and hexadecimal digits represent numerical values, how signed integers and floating-point values are interpreted, and how UTF-8 represents text. In those lessons, a hexadecimal number was normally written with its highest-weight digit first. That is a notation convention, not a statement about the order of bytes in a computer's memory or a file.

Imagine that two engineers exchange a field containing two bytes: `34 12`. Both engineers receive the exact same bytes. The first interprets them as the value 4660. The second obtains 13330. Neither has necessarily made an arithmetic mistake: their interpretations use different byte-order rules. To determine which value was intended, they must know the field's representation contract.

**Endianness**, in the context of this lesson, is the convention that determines how the bytes of a multibyte numeric representation are ordered. It matters whenever systems store, exchange or read data containing numeric fields. Without a shared convention, even perfectly preserved data can be interpreted incorrectly.

You will learn to separate the logical numeric representation, ordered sequence of bytes, signedness or floating-point format, bit numbering, and transmission order. These distinctions prepare you for reading hex dumps in lesson 12, CPU and memory architecture in later modules, and interoperable software and data systems.

## 2. Learning objectives and depth boundaries

By the end, you should be able to:

- Explain big-endian (BE) and little-endian (LE) byte ordering and why a single byte does not need a multibyte ordering convention.
- Draw logical numeric words and both byte layouts, explicitly labeling increasing offsets or addresses.
- Derive and use the base-256 weighted-sum equations to decode unsigned values in either order.
- Encode a declared-width integer as an ordered byte sequence, retaining leading zero bytes where required.
- Decode signed two's-complement values after reconstructing their logical bit patterns.
- Encode and decode simple IEEE binary32 and binary64 examples with a declared byte order.
- Distinguish byte order from bit significance, bit numbering, nibble reversal, and physical bit-transmission sequence.
- Explain why UTF-8 text must not be reversed as if it were a single multibyte integer.
- Recognize missing, ambiguous or inconsistent metadata and verify results through a second method.

**M — master now:** numeric byte-order interpretation, base-256 arithmetic, exact width, signed/float decoding, diagrams, verification and uncertainty handling.

**I — introductory now:** memory addresses, protocol-defined numbering, native versus external representation, physical bit transmission and multibyte Unicode code units.

**D — defer:** memory alignment and structure padding rules, buses, CPU instruction implementations, actual network framing, bitwise programming, serialization frameworks and optimized byte-swapping instructions. No programming, network capture, elevated access, GPU or cloud resources are required. IEEE field rules are reused from lesson 09, not reintroduced as an entire floating-point course.

## 3. Prerequisites and readiness diagnostic

Review lessons 01–03 for positional notation, hex conversion, bytes and significance; lessons 05–06 for unsigned and signed widths; lesson 09 for IEEE fields; and lesson 10 for UTF-8. The earlier computer-literacy module introduces memory and storage.

Attempt the following without notes before consulting the key.

| ID | Question |
|---|---|
| D1 | How many bits and hex digits represent exactly three bytes? |
| D2 | Convert hex `34` to decimal and binary. |
| D3 | Convert hex `12` to decimal. |
| D4 | Calculate 2^8 and 2^16. |
| D5 | State the signed16 two's-complement interval. |
| D6 | Interpret logical signed16 `FFFF`. |
| D7 | How many bytes are in an IEEE binary32 and binary64 value? |
| D8 | What UTF-8 bytes encode precomposed U+00E9? |

**Readiness key:** D1: 24 bits, six hex digits. D2: 52, `00110100`. D3: 18. D4: 256 and 65536. D5: −32768 through 32767. D6: −1. D7: four and eight bytes. D8: `C3 A9`.

If any relevant answer is wrong, revisit its prerequisite lesson and solve a different example before continuing. These are readiness questions, not a score already earned. Record the outcome in `learning-notes.md`.

## 4. Terminology and representation contracts

| Term | Meaning in this lesson |
|---|---|
| Byte / octet | Eight bits; written as two hexadecimal digits in byte listings. |
| Nibble | Four bits; one hexadecimal digit. |
| Logical numeric word | A declared-width bit pattern displayed high-significance first for calculation, not a physical memory arrangement. |
| MSB / LSB | Most significant bit / least significant bit. |
| Most / least significant byte | Byte with highest / lowest positional weight within a numeric field. |
| Address | A location identifier in an illustrative byte-addressed memory model. |
| Offset | Distance in bytes from a declared starting location; offset 0 is the first byte. |
| Big-endian (BE) | Most significant byte first in increasing address or offset order. |
| Little-endian (LE) | Least significant byte first in increasing address or offset order. |
| Serialization | Converting values into a specified ordered representation for storage or exchange. |
| Deserialization | Interpreting that representation using its contract. |
| Schema / format contract | Rules identifying field boundaries, width, encoding, signedness, order and scale where applicable. |
| Native byte order | The convention relevant to a particular platform's representation of a given numeric type; not automatically the order of an external format. |

Notation: `0x1234` is a logical hexadecimal numeral. `12 34` is a two-byte sequence listed in increasing offset order. All byte listings use exactly two hex digits per byte. `unsigned16` means ordinary 16-bit unsigned binary; `signed16` means 16-bit two's complement. FP32 and FP64 refer to IEEE binary32 and binary64. `^` means exponentiation, `Σ` means sum, and `×` means multiplication. In this lesson **n denotes the number of bytes** in the base-256 equations, so the bit width is `8n`. Earlier lessons often used n for bits; always check the local definition.

Before interpreting a field, ask:

1. Where does the field start, and how many bytes does it contain?
2. Is it an unsigned integer, signed integer, scaled integer, floating-point value, text or opaque bytes?
3. If it is a multibyte numeric field, what byte order is specified?
4. Is there a scale, encoding version, or other constraint?
5. Is the input complete? Is the rule supplied by a trustworthy format definition, or merely guessed?

If a necessary property is unknown, record it as unknown rather than silently assuming native order or BE. A plausible result is not proof of a correct interpretation.

## 5. Byte order — conceptual model

### 5.1 From hex digits to bytes

The declared unsigned32 value `0x12345678` has eight hexadecimal digits, representing 32 bits. Divide the logical digits into pairs from the right, retaining the required width:

```text
Logical word:        0x12 34 56 78
Logical byte weight:  256^3  256^2  256^1  256^0
Significance:          highest ------------> lowest
```

Each byte is an integer between 0 and 255. `12` means hex 12 = decimal 18; it is not the decimal number twelve. The highest-weight byte contributes multiples of 256^3; the lowest contributes multiples of 1.

### 5.2 Two layouts for the same value

```text
Logical 32-bit number: 0x12345678
Addresses/offsets:      0    1    2    3  (increasing ->)
Big-endian bytes:      12   34   56   78
Little-endian bytes:   78   56   34   12
Inside byte 12:        00010010 (shown MSB first)
```

This is a logical model, not a measurement of your device. In BE, offset zero contains the most significant byte. In LE, offset zero contains the least significant byte. Both layouts encode the same value when decoded under their respective rules. No individual bit within any byte changes.

For illustrative byte-addressed memory starting at address 100, the offsets 0, 1, 2, 3 correspond to addresses 100, 101, 102, 103. LE does not mean addresses decrease: the sequence above is still shown in increasing address order.

### 5.3 A single byte and symmetric patterns

For a one-byte field `A7`, there is no other byte to exchange. Its unsigned value is 167 regardless of a proposed BE or LE order. Its signed value would depend on the signed interpretation, not order.

For a two-byte field `12 12`, the BE and LE numeric interpretations coincide. This does not establish the actual format. An all-zero field or symmetric pattern is therefore a poor standalone diagnostic for byte order. Select distinct bytes when testing.

## 6. Mathematical foundations — base 256

### 6.1 Why use 256?

A byte has eight bits, so it can hold 2^8 = 256 different patterns. In ordinary unsigned interpretation, those patterns represent the integers 0 through 255. Treat each byte as a base-256 digit. The next more significant byte weighs 256 times as much as the previous one, just as a decimal digit one position left weighs ten times as much.

```text
256^0 = 1
256^1 = 256
256^2 = 65,536
256^3 = 16,777,216
```

Let `B_i` denote the unsigned decimal value of the byte at offset `i` in a field of `n` bytes. Thus `i` goes from 0 to n−1. We assume n ≥ 1 and an ordinary contiguous whole-byte binary field.

### 6.2 Big-endian decoding

`U_BE = Σ B_i × 256^(n−1−i)`, for i = 0 through n−1.

For four bytes, this means `B_0×256^3 + B_1×256^2 + B_2×256 + B_3`. The exponent decreases as offsets increase because the first byte is the highest-weight byte.

### 6.3 Little-endian decoding

`U_LE = Σ B_i × 256^i`, for i = 0 through n−1.

For four bytes, this means `B_0 + B_1×256 + B_2×256^2 + B_3×256^3`. The exponent increases with offset because the first byte is the lowest-weight byte.

Both reconstruct an unsigned logical code U in the interval 0 through `256^n−1 = 2^(8n)−1`. The same U can then be interpreted under another encoding contract such as signed two's complement or IEEE floating point. U is not necessarily the final semantic value.

### 6.4 Worked unsigned example: `34 12`

| Offset i | Byte | Decimal B_i | BE weight | BE contribution | LE weight | LE contribution |
|---:|---|---:|---:|---:|---:|---:|
| 0 | `34` | 52 | 256 | 13312 | 1 | 52 |
| 1 | `12` | 18 | 1 | 18 | 256 | 4608 |
| Total | | | | 13330 | | 4660 |

BE: `52×256 + 18 = 13330`, logical word `0x3412`.

LE: `52 + 18×256 = 4660`, logical word `0x1234`.

Independent check using hexadecimal place values:

- `3412` = `3×4096 + 4×256 + 1×16 + 2 = 12288 + 1024 + 16 + 2 = 13330`.
- `1234` = `1×4096 + 2×256 + 3×16 + 4 = 4096 + 512 + 48 + 4 = 4660`.

The difference is a consequence of the interpretation, not damaged bytes. When order is absent, both are mathematically possible; the intended value is unknown.

### 6.5 Worked four-byte example

For `12 34 56 78` the individual decimal byte values are 18, 52, 86 and 120.

| Offset | Byte | BE contribution | LE contribution |
|---:|---|---:|---:|
| 0 | `12` | 18×16777216 = 301989888 | 18 |
| 1 | `34` | 52×65536 = 3407872 | 52×256 = 13312 |
| 2 | `56` | 86×256 = 22016 | 86×65536 = 5636096 |
| 3 | `78` | 120 | 120×16777216 = 2013265920 |
| Total | | 305419896 | 2018915346 |

Thus BE gives logical `12345678`; LE gives `78563412`. Re-encode either reconstructed logical word under its original order to reproduce the exact input. This is a round-trip consistency check, not proof that the selected schema is the correct one.

## 7. Encoding and converting numeric byte order

### 7.1 Manual encoding procedure

1. State the numerical type, required width and intended order.
2. Check representability; do not truncate a value simply because a field is too narrow.
3. Produce the full-width logical bit pattern using the earlier integer or floating-point rules.
4. Write the corresponding hex numeral with exactly two hex digits per byte. Retain leading zeros to meet the declared width.
5. Split the logical pattern into two-digit byte groups. Keep the groups in order for BE, reverse the sequence of whole groups for LE.
6. Verify by decoding the emitted sequence and checking the byte count.

Example: encode unsigned32 logical `0xA1B2C3D4`.

```text
Offset:  0   1   2   3
BE:      A1  B2  C3  D4
LE:      D4  C3  B2  A1
```

The byte `A1` remains `10100001` in logical high-to-low bit display in both layouts. Reversing the hex digits individually would produce `4D3C2B1A`, which is not the intended LE byte sequence.

### 7.2 Decimal input and declared width

Encode decimal 258 as unsigned16. Divide by 256: quotient 1, remainder 2. Thus its higher byte is `01` and its lower byte is `02`. The logical word is `0102`. BE bytes `01 02`; LE bytes `02 01`. Verify `2 + 1×256 = 258` for LE.

Now encode decimal 5 as unsigned32: logical `00000005`. BE is `00 00 00 05`; LE is `05 00 00 00`. Omitting three zeros changes the field length, even though the standalone integer value remains 5. A fixed-width field must preserve the full number of bytes.

For unsigned16, 65536 is outside the range 0–65535. It cannot be encoded exactly at that width. A declared larger field can represent it, but widening changes the format unless explicitly permitted.

### 7.3 Converting order versus changing interpretation

A producer sends unsigned16 BE `01 02` (258). A consumer needs LE bytes representing the **same value**. Decode under BE, preserve the value and width, then encode as LE `02 01`.

If instead the original bytes `01 02` are interpreted directly as LE, the value becomes 513. This is a different operation: reinterpretation rather than conversion.

| Action | Byte sequence | Declared interpretation | Value |
|---|---|---|---:|
| Original | `01 02` | BE | 258 |
| Change order and preserve value | `02 01` | LE | 258 |
| Change interpretation only | `01 02` | LE | 513 |

Do not reverse an entire record containing multiple fields. Convert each numeric field independently under its schema; text and opaque bytes may need to remain untouched.

## 8. Signed integer decoding

First determine the logical bit pattern from byte order. Then interpret it as two's complement at bit width `w = 8n`. Compute unsigned code U. If `U < 2^(w−1)` then `S = U`; otherwise `S = U−2^w`. This is the signed decoding rule from lesson 06. Significance is determined by the logical word, not by blindly checking the first physical byte.

### 8.1 Required example: `FE FF`

Under signed16 LE:

- Logical word: `FFFE` (high-first).
- U = `254 + 255×256 = 254 + 65280 = 65534`.
- MSB is 1; signed value `65534−65536 = −2`.

Under signed16 BE:

- Logical word: `FEFF`.
- U = `254×256 + 255 = 65024 + 255 = 65279`.
- MSB is 1; signed value `65279−65536 = −257`.

Independent negative-weight check: for a logical signed16 value with high byte h and low byte l, when h≥128, `S=(h−256)×256+l`. For LE, h=255 and l=254: `−1×256+254=−2`. For BE, h=254 and l=255: `−2×256+255=−257`.

### 8.2 Required boundary: `00 80`

For signed16 LE, the logical word is `8000`. U=128×256=32768. Subtract 65536 to obtain −32768, the minimum signed16 value. For signed16 BE, logical `0080` is positive 128. Under unsigned16 LE, the same original bytes mean 32768. This illustrates two independent metadata dimensions: byte order and signedness.

### 8.3 Encode negative values without confusing sign extension and byte swap

Encode −300 as signed16. It fits the signed range. Compute U=65536−300=65236 = hex `FED4`. Thus BE `FE D4` and LE `D4 FE`. Decode LE with `212+254×256 = 65236`, then subtract 65536 to obtain −300.

For signed8 `FB` (−5), sign extension to signed16 yields logical `FFFB`; its LE sequence is `FB FF`. Widening preserves the signed value through sign extension; merely swapping bytes cannot change an eight-bit field into a 16-bit field. Do not widen by appending a zero unless the appropriate numeric rule and target order justify it.

## 9. Floating-point byte order

IEEE binary32 uses 32 logical bits (four bytes); binary64 uses 64 logical bits (eight bytes). The sign, exponent and fraction fields are defined by their significance positions. Byte order describes the placement of whole bytes containing these fields, not the mathematical meaning of the fields themselves.

Use this two-stage procedure: reconstruct the full logical word in high-first order using the byte-order contract; then classify and decode it using lesson 09. For normal values, `x = (−1)^s × (1+F/2^p) × 2^(e−B)`, where s is sign, F is fraction-field unsigned code, p is fraction width, e is stored exponent, and B is bias. Handle special exponent patterns before applying the normal formula.

### 9.1 FP32 +6.5

From lesson 09, +6.5 = `1.101₂×2^2` and binary32 logical `40D00000`.

```text
Offset:       0    1    2    3
BE:           40   D0   00   00
LE:           00   00   D0   40
Logical word: 40 D0 00 00 (high-first)
Fields:       0 | 10000001 | 10100000000000000000000
```

Decode either sequence with its declared order: sign 0; stored exponent 129; unbiased exponent 129−127=2; fraction `1/2+1/8=0.625`; `(1+0.625)×4=6.5`. Independently re-encode from the normalized binary number and compare the bytes.

If the LE sequence `00 00 D0 40` is incorrectly read as BE, the logical word becomes `0000D040`. Its exponent is zero and its nonzero fraction code is hex D040 = 53312, making it a subnormal value `53312×2^-149`. It is not 6.5. This error demonstrates why a floating-point result that appears unusual should trigger a contract check rather than an automatic byte reversal.

### 9.2 FP32 +1

The logical word for +1 is `3F800000`: sign 0, exponent 127, fraction 0. Its LE byte sequence is `00 00 80 3F`. Its BE sequence is `3F 80 00 00`. The sign bit is in the last byte of this LE layout, although within the logical representation it is the most significant bit.

### 9.3 FP64 −2.5

The logical normalized value is `−1.01₂×2^1`. Sign=1, exponent=1024 (bias 1023), fraction=1/4. Binary64 logical word is `C004000000000000`.

```text
Offset: 0  1  2  3  4  5  6  7
BE:     C0 04 00 00 00 00 00 00
LE:     00 00 00 00 00 00 04 C0
```

Reverse the LE byte groups to reconstruct the logical word. Decode using the normal formula: `−1×(1+1/4)×2 = −2.5`. The signedness concept for floating point uses a sign field; do not apply two's-complement integer interpretation to the FP64 pattern as a method of obtaining the floating-point number.

### 9.4 Limits of these examples

A logical hex word does not establish the native memory layout of a real machine. The examples assume the external format serializes a standard IEEE bit pattern in one of the two stated whole-byte orders. Real systems and formats can impose other layout rules. The next step is to consult the documented format, not to assume every floating-point representation uses the same arrangement. No arithmetic rounding is needed when rearranging an already encoded word exactly.

## 10. Bit significance, bit numbering and bit transmission

Three distinct ideas are often called bit order. Keep them separate.

### 10.1 Bit significance

For ordinary unsigned binary, a bit at logical position i has weight 2^i. The highest bit has the largest weight. This is a mathematical property of the representation, not an ordering of electrical events.

```text
Byte:            0  0  0  1  0  0  1  0  = hex 12
Weight:        128 64 32 16  8  4  2  1
LSB-zero index:  7  6  5  4  3  2  1  0
MSB-zero index:  0  1  2  3  4  5  6  7
```

Both indexing rows label the same eight bits and the same unsigned value, 18. One convention labels the rightmost bit 0; another labels the leftmost bit 0. The bit labeled 0 is not necessarily the least significant bit unless the indexing convention says so. In mathematical equations here, i=0 always means the weight-one position; a specification may label that physical or diagram position differently.

### 10.2 Physical bit transmission

A communication link may transmit an octet's bits in a specified sequence. As an illustrative serial sequence, sending hex `12` MSB first would send `0,0,0,1,0,0,1,0`; sending it LSB first would send `0,1,0,0,1,0,0,0`. These are hypothetical sequences, not claims about any actual network interface or measured signal. A receiver that knows the same bit-transmission convention can reconstruct the original octet.

This does not imply that the field's multi-byte order changes. For example, a hypothetical BE field `12 34` could have a link-specific intra-octet transmission convention while retaining the BE byte sequence at the octet interface.

IPv4 illustrates why a specification matters: its numeric header quantities are defined most-significant octet first, and its diagrams label the most-significant bit as bit 0. This description concerns the defined octet-level representation, not a claim about how every physical link transmits individual bits. Other protocols and payloads need their own contracts.

### 10.3 Swapping bytes, nibbles and bits

| Operation | Input | Output | What changed? |
|---|---|---|---|
| Reverse whole bytes | `12 34` | `34 12` | Byte positions only |
| Swap nibbles within each byte | `12 34` | `21 43` | Four-bit group positions inside each byte |
| Reverse bits within each byte | `12 34` | `48 2C` | Bit positions inside each byte |
| Reverse byte sequence and internal bits | `12 34` | `2C 48` | All 16 bit positions reversed |

Only the first operation converts ordinary two-byte BE/LE layouts while preserving the logical value under the opposite order. None of these operations should be applied indiscriminately to a record.

## 11. Text, mixed fields and missing metadata

### 11.1 UTF-8 is not a multibyte integer

Lesson 10 established that U+00E9 is `C3 A9` in UTF-8. This ordered sequence is defined by the encoding; changing the host processor's native numeric byte order does not turn it into `A9 C3`. The latter is malformed UTF-8 because it starts with an isolated continuation byte. Even ASCII text `41 42` (AB) would become BA if reversed, not an equivalent representation of the same string.

UTF-8 can contain an optional initial encoding signature `EF BB BF` according to the enclosing format. It does not select a UTF-8 byte order. UTF-16 and UTF-32 use wider code units, for which serialized byte order may be relevant; their complete encoding rules are deferred. Do not extrapolate a numeric swapping rule to all text.

### 11.2 A synthetic mixed-format record

The following is a teaching fixture, not a real packet, file or device reading.

```text
Increasing offsets:  00 01 02 03 04 05 06 07 08
Supplied bytes:      02 01 FF FE 00 00 00 40 5A
```

| Field | Start (hex offset) | Length (B) | Declared contract | Interpretation |
|---|---|---:|---|---|
| Count | 00 | 2 | unsigned16 LE | 258 |
| Delta | 02 | 2 | signed16 BE | −2 |
| Scale sample | 04 | 4 | IEEE binary32 LE | 2.0 |
| Label | 08 | 1 | UTF-8 scalar | Z (U+005A) |

Decode Count from `02 01`: 2+1×256=258. Delta from `FF FE`: logical FFFE = 65534−65536=−2. Scale sample from `00 00 00 40`: logical `40000000`, exponent 128 (unbiased 1), fraction 0, sign 0, result 2.0. Label `5A` is the single-byte UTF-8 encoding of Z.

If a new format requires BE for all numeric fields, preserve the text and convert only the numeric fields: `01 02 FF FE 40 00 00 00 5A`. Re-decode each field under the new contract. Reversing all nine bytes would destroy field boundaries and change their meanings. This fixture is independent of the assessed lab and project fixtures.

### 11.3 Absent order, incomplete bytes and conflicting assumptions

For supplied bytes `34 12` with no type or order metadata, report the bytes and possible interpretations, such as unsigned16 BE 13330 or LE 4660. You cannot identify the intended value. Even if one seems more realistic, it is not verified without the missing rules.

For a declared four-byte numeric field with only three bytes available, mark it incomplete. Do not insert a zero or sign-extend to repair missing source bytes; such changes alter the evidence. If two format descriptions disagree, record the conflict and seek the authoritative schema or version.

## 12. Engineering relevance and trade-offs

| Discipline | Practical use | Boundary of this lesson |
|---|---|---|
| Software Engineering | Decode a binary value according to a documented external type. | Language-specific parsing and byte-swapping APIs later. |
| Data Engineering | Interpret serialized fields and validate schema, width, order and record length before ingestion. | File formats, schema evolution and pipeline tooling later. |
| Backend and Distributed Systems | Preserve numeric meaning across services using shared encoding contracts. | Protocol design, framing and implementation later. |
| Computer Architecture | Understand how a numeric word may be mapped to increasing byte addresses. | CPU load/store instructions, alignment and memory buses later. |
| DevOps and SRE | Troubleshoot discrepancies between a known data contract and diagnostic output. | Actual system inspection and telemetry tooling later. |
| Machine Learning and Deep Learning | Preserve the interpretation of stored FP32/FP64 tensor elements when exchanging numeric data. | Tensor format implementation and numerical analysis later. |
| AI Infrastructure | Verify model or telemetry field layout at interoperability boundaries. | Accelerator formats, storage formats, runtime performance and deployment later. |

A platform-native order may be convenient for its own operations, while an explicit external order supports interoperability. Conversion may be required at interfaces, but performance depends on architecture, format, implementation and workload. There is no universal claim that one order is faster. Both orders use the same number of raw bytes for a given width; changing order alone neither compresses data nor changes precision when the value is correctly reconstructed. An explicit representation contract reduces ambiguity, but the producer and consumer must both implement it correctly.

## 13. Guided paper-based practical activity

**Purpose:** independently connect byte layouts, base-256 arithmetic and numeric interpretations.

**Required environment:** paper or a local text editor, pencil and optional calculator. Use the synthetic inputs below. No coding, system setting changes, opening unknown binary executables, network capture or administrator access. If using a calculator's programmer mode, check its base, width and signedness; if unavailable, use manual arithmetic. Do not treat calculator output as your only verification method.

### Step 1 — Draw the two layouts

Use logical unsigned32 `0xA1B2C3D4`. Draw four byte cells at offsets 0–3, one row BE and another LE. Verify each byte is unchanged internally. Expected: BE `A1 B2 C3 D4`, LE `D4 C3 B2 A1`.

### Step 2 — Decode the same bytes both ways

Use `01 00` as unsigned16. Compute BE `1×256+0=256`; LE `1+0×256=1`. Reconstruct both logical words `0100` and `0001`. Explain why order is required.

### Step 3 — Interpret a signed boundary

Use signed16 LE `00 80`. Draw the logical word, calculate the unsigned code, then apply two's-complement signed decoding. Expected −32768. Check the value against the signed16 interval; note that an unsigned interpretation gives 32768.

### Step 4 — Encode a floating-point value

Encode FP32 +1 as LE. From the sign, exponent and fraction fields reconstruct `3F800000`, then produce `00 00 80 3F`. Independently decode and confirm +1.

### Step 5 — Distinguish numbering and transmission

Draw `12` as `00010010`. Label the weights, then label bit indices using both indexing conventions. Write both hypothetical serial sequences and explain why a byte-order change does not reverse these bits.

### Step 6 — Verify and document

Create a table in `learning-notes.md` using the following blank structure. Use one row per interpretation; retain the supplied raw bytes unchanged.

| Input / source | Width and type | Order | Logical word | Manual calculation | Expected result | Observed result if performed | Independent check | Status / uncertainty |
|---|---|---|---|---|---|---|---|---|
| | | | | | | Not yet observed | | Pending |

Record the calculation date, declared assumptions, diagrams, discrepancy and correction if any. The inputs and expected outcomes in this lesson are supplied or derived synthetic examples, not measurements of your hardware. Optional calculator evidence is observed only if actually performed. If a tool is unavailable, mark it not performed. No live file-inspection result is required here; that separate practical competency is assessed later.

## 14. Common mistakes and troubleshooting

| Mistake | Why it fails | Correction |
|---|---|---|
| Assume every computer is LE. | External format rules can differ from native representation. | Obtain the field's documented order. |
| Read a hexadecimal numeric word as physical byte order. | Notation alone does not specify memory layout. | Identify logical word versus byte sequence. |
| Reverse all hex digits. | Nibbles inside bytes change. | Split into two-digit groups, reverse groups only. |
| Reverse individual bits for LE. | Endianness at the byte level does not alter internal significance. | Preserve each byte as a unit. |
| Read first byte as signed sign location in LE. | The most significant byte may be at the last offset. | Reconstruct logical word before interpreting sign. |
| Apply two's complement to FP32. | IEEE float has different field semantics. | Decode sign, exponent and fraction according to lesson 09. |
| Drop leading zeros. | Changes serialized length in a fixed-width field. | Pad the logical word to the declared width before ordering. |
| Reverse all bytes in a structured record. | Field boundaries and text may change. | Convert field by field according to schema. |
| Treat text as a numeric word. | UTF-8 has ordered byte sequences. | Decode using UTF-8 without numeric reversal. |
| Infer order from a symmetric sample. | Both interpretations can coincide. | Use distinct-byte test values and authoritative metadata. |
| Fill missing bytes with guesses. | Creates fabricated source data. | Record missing data; reject or mark pending. |
| Assume bit 0 always means LSB. | Indexing conventions differ. | Check the specification's numbering convention. |

## 15. Independent practice

Attempt these on paper before opening the answer key. For numeric questions, write the contract, logical word, calculation and independent check. For conceptual questions, give a reason and, where useful, a diagram.

P1. Write BE and LE bytes for unsigned16 logical `0x2B09`.

P2. Encode decimal 513 as unsigned16, both orders.

P3. Decode unsigned16 `AB 02` in both orders.

P4. Decode unsigned24 `03 02 01` in both orders.

P5. Write both byte orders for logical unsigned32 `0x0012AB00`.

P6. Decode signed16 LE `01 FF`.

P7. Decode signed16 BE `80 01`.

P8. Encode signed16 −129 as BE and LE.

P9. Decode unsigned8 and signed8 `F0`; does byte order matter?

P10. Write both byte orders for FP32 +2.5 using its fields.

P11. Decode FP32 BE `BF 00 00 00`.

P12. Decode FP64 LE `00 00 00 00 00 00 F8 3F`.

P13. Reverse whole bytes of `9A 01`; contrast with swapping nibbles inside bytes.

P14. For byte `81`, give unsigned value and labels for its leftmost bit under both numbering conventions.

P15. For byte `96`, write illustrative MSB-first and LSB-first serial bit sequences.

P16. Should `E2 82 AC` be reversed when moving UTF-8 text between BE and LE platforms?

P17. Given unsigned16 `22 22`, can the actual byte order be established from this alone?

P18. A declared FP64 field has only seven bytes. What should you do?

P19. Decode `10 00` as unsigned16 when no order is given.

P20. A record has unsigned16 LE `03 00` followed by UTF-8 `41 42`. Convert the numeric field to BE.

### Answer key — open only after an independent attempt

| ID | Expected answer |
|---|---|
| P1 | BE `2B 09`; LE `09 2B`. |
| P2 | 513 = 2×256+1; logical `0201`; BE `02 01`, LE `01 02`. |
| P3 | BE 171×256+2 = 43778; LE 171+2×256 = 683. |
| P4 | BE 3×65536+2×256+1 = 197121; LE 3+2×256+1×65536 = 66051. |
| P5 | BE `00 12 AB 00`; LE `00 AB 12 00`. |
| P6 | Logical `FF01`; U=65281; S=−255. |
| P7 | Logical `8001`; U=32769; S=−32767. |
| P8 | U=65536−129=65407; logical `FF7F`; BE `FF 7F`, LE `7F FF`. |
| P9 | Unsigned 240; signed −16; one byte has no multibyte order. |
| P10 | 1.01₂×2^1; e=128, fraction=0.25, sign=0; logical `40200000`; BE `40 20 00 00`, LE `00 00 20 40`. |
| P11 | Logical `BF000000`; sign 1, e=126, F=0; −0.5. |
| P12 | Logical `3FF8000000000000`; sign 0, e=1023, fraction=0.5; +1.5. |
| P13 | Whole bytes `01 9A`; nibble swap `A9 10`. |
| P14 | 129; leftmost index 7 under LSB-zero and index 0 under MSB-zero; weight 128 in both. |
| P15 | MSB first `10010110`; LSB first `01101001` (in time order). |
| P16 | No; UTF-8 defines this sequence for U+20AC (€). |
| P17 | No; both give 0x2222 = 8738. |
| P18 | Mark incomplete; do not invent the missing byte or decode as a complete binary64 field. |
| P19 | BE 4096 or LE 16; intended value unknown. |
| P20 | `00 03 41 42`; value 3, text AB unchanged. |

For every error, identify whether it arose from base conversion, field width, byte order, signedness, float field extraction, bit numbering, text handling or unsupported assumptions. Solve a new variation and explain the corrected method. A matching answer without the calculation is not sufficient evidence of independent competence.

## 16. Fresh mastery assessment

Attempt without the lesson examples or answer key. A reviewer may substitute equivalent fresh inputs. The six cases below cover the roadmap's required signed and floating-point fields, numeric encoding and decoding, and ambiguous metadata. Also complete the separate conceptual gate.

| ID | Fresh task | Required demonstration |
|---|---|---|
| M1 | Encode unsigned32 logical `0x09BC34E2` in BE and LE. | Both increasing-offset diagrams, full-width byte grouping, exact reconstruction. |
| M2 | Decode `05 10 02` as unsigned24 in both orders. | Base-256 weights, both logical words, exact decimal results and second check. |
| M3 | Decode signed16 LE `35 FD`. | Reconstruct logical word, unsigned code, signed conversion, independent negative-weight check. |
| M4 | Decode FP32 LE `00 00 90 C0`. | Logical word, sign/exponent/fraction fields, bias, value and re-encoding. |
| M5 | Encode FP64 +0.75 in BE and LE. | Normalize, compute bias and fraction, full eight-byte sequences, decode check. |
| M6 | A two-byte numeric field has raw bytes `07 20`, with unspecified byte order; an adjacent field is UTF-8 `C2 A3`. Give both possible unsigned16 values and explain what remains unknown and what happens to the text. | Both values, no invented order, text unchanged. |

**Conceptual gate:** explain byte order versus bit significance and numbering; draw a single byte and both indexing conventions; describe a hypothetical serial transmission order without inferring it from the field order; explain why one byte and UTF-8 do not require numeric reversal; distinguish logical notation from measured hardware layout. Correct all misconceptions independently.

### Mastery key — open only after completing the assessment

| ID | Expected reasoning and results |
|---|---|
| M1 | BE `09 BC 34 E2`; LE `E2 34 BC 09`. Reverse only complete byte groups, reconstruct `09BC34E2` under either matching contract. |
| M2 | BE `051002`: 5×65536+16×256+2 = 331778. LE `021005`: 5+16×256+2×65536 = 135173. Verify by hex positional expansion. |
| M3 | `FD35`; U=253×256+53=64821; signed S=64821−65536=−715. Alternative: (253−256)×256+53=−715. |
| M4 | Logical `C0900000`; sign 1, exponent 129, fraction 1/8, unbiased exponent 2; −1.125×4=−4.5. Re-encode as `00 00 90 C0`. |
| M5 | 0.75 = 0.11₂ = 1.1₂×2^-1; sign 0, stored exponent 1022, fraction 1/2; logical `3FE8000000000000`; BE `3F E8 00 00 00 00 00 00`; LE `00 00 00 00 00 00 E8 3F`. |
| M6 | BE `0720` = 7×256+32=1824; LE `2007` = 7+32×256=8199. The intended unsigned value is unknown without order, and other type interpretations are possible if type is also missing. UTF-8 `C2 A3` encodes U+00A3 (£) and remains unchanged. |

### Scoring and remediation

Use the module's 0/1/2 scale: 0 = cannot explain or perform correctly; 1 = partial or guided performance; 2 = independent correct performance with explanation and evidence. No score is prefilled.

| Gate | Evidence | Score (pending) |
|---|---|---|
| Numeric cases M1–M6 | Six correct cases, manual calculations and independent checks | — |
| Conceptual distinction | Correct explanation and labeled diagrams; no internal bit or text reversal | — |
| Uncertainty handling | Missing order remains unknown; no fabricated data | — |
| Evidence integrity | Source, expected vs actual, corrections and fresh checks documented | — |

To complete the lesson, all six fresh cases and the conceptual gate must be correct independently. A copied key or a correct calculator output without explanation is insufficient. If any case fails, record the mistaken assumption, revisit the relevant subsection, and complete a fresh equivalent case without the key. If you used unauthorized data or fabricated evidence, stop and remediate before reassessment; safety and integrity cannot be averaged away. Mark pending rather than passing a blocked or unobserved competency. The lesson gate does not establish module mastery or live file-inspection proficiency.

## 17. Summary and next-lesson handoff

- Byte order applies to the placement of whole bytes within a declared multibyte representation. BE begins with the most significant byte; LE begins with the least significant byte in increasing offset order.
- Use base-256 positional arithmetic to reconstruct the unsigned logical code, then apply the correct signed, scaled or floating-point interpretation.
- Preserve width and complete byte groups. Do not reverse individual bits, nibbles or unrelated fields.
- Numeric significance, numbering labels and bit transmission are distinct. A specification may use a different bit-zero convention.
- UTF-8 byte sequences have their own encoding rules; do not reverse them with numeric fields.
- Missing or conflicting metadata is a reason to report uncertainty, not guess.
- Verify via a separate calculation and a byte-preserving round trip; distinguish mathematical consistency from correctness of the chosen schema.

**Before advancing:** finish the six independent cases, conceptual gate and correction log. Store the evidence in `learning-notes.md`. The next lesson, `12-binary-data-hex-dumps-and-file-signatures.md`, uses byte order to read offsets, isolate fields and decode supplied byte sequences. It also introduces file signatures and their limitations. Do not advance until the current lesson's mastery requirements are demonstrated.
