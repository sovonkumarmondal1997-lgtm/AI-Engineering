# 10 — ASCII, Unicode Code Points and UTF-8

**Version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**Level:** Complete beginner, following lessons 01–09; primary prerequisites are lessons 01–03.

## 1. Introduction — how computers represent text

Imagine a text editor containing the letter `A`, the digit `0`, the Bengali letter `ক`, and the emoji `😀`. A computer stores digital data as bit patterns, not as the ink or pixels of those symbols. To interpret the stored data as text, software needs a shared agreement about the meaning of the patterns. Such an agreement is an **encoding**.

In previous lessons you interpreted bit patterns as unsigned integers, signed integers and floating-point numbers. The same principle applies to text: the representation and the interpretation are separate. For example, the byte `41` (hexadecimal) has unsigned numerical value 65. If the contract says ASCII or UTF-8 text, it represents `A`. If the contract says an unsigned measurement, it represents 65. The byte itself does not tell you which interpretation is intended.

ASCII is a historical character code that defines a small repertoire, including English letters, decimal digits, punctuation and control codes. Unicode provides a much broader character standard, including scripts from around the world. UTF-8 is one way of encoding Unicode text as bytes. This lesson explains how these ideas fit together, how to compute the actual byte sequences, and how to reject malformed sequences instead of guessing what they mean.

## 2. Learning objectives and scope

After completing the lesson, independently:

- Explain character, code point, Unicode scalar value, code unit, encoding, byte sequence and rendered glyph.
- Map selected ASCII letters, digits and controls to decimal, hexadecimal and binary forms.
- Describe the ASCII-compatible portion of UTF-8 and the 1-, 2-, 3- and 4-byte encoding templates.
- Manually encode and decode selected multibyte scalars, showing payload bits and prefixes.
- Check the allowed lengths, shortest forms, continuation bytes, surrogate exclusion and upper Unicode bound.
- Distinguish byte count, code-point count and user-perceived characters; explain why these do not determine language-model token count.
- Explain UTF-8 byte-order independence and the optional, format-dependent BOM convention.
- Record manual calculations, second checks, uncertain interpretations and actual observations in `learning-notes.md`.

| Depth | Coverage |
|---|---|
| M — master now | ASCII mappings, scalar validity, UTF-8 templates, manual encoding/decoding, strict rejection cases, byte counting, reproducible evidence |
| I — introductory | Rendering, combining marks, normalization, grapheme clusters, other Unicode encodings, BOM and text pipeline implications |
| D — defer | Unicode normalization algorithms, grapheme segmentation algorithms, collation, bidirectional rendering, font shaping, security policy, programmatic decoder implementation, streaming parsers, tokenization and NLP internals |

No programming language, network connection, GPU or system configuration change is required. The exercises use supplied bytes and paper arithmetic. Optional local inspection is read-only and must follow the safety rules below.

## 3. Prerequisites and readiness diagnostic

Recall the concepts from `01-decimal-binary-and-hexadecimal-place-value.md`, `02-decimal-binary-and-hexadecimal-conversions.md`, and `03-bits-nibbles-bytes-and-machine-words.md`. You need to understand that an eight-bit byte corresponds to two hexadecimal digits, how to convert between bases, and how to pad a value on the left without changing its unsigned magnitude. Lesson 05 provides a useful reminder of ranges.

Attempt the following before reading the answers:

| ID | Question |
|---|---|
| R1 | How many bits in one byte and how many patterns? |
| R2 | Expand `A6` hex into two groups of four bits. |
| R3 | Convert `41` hex into decimal. |
| R4 | What is the unsigned range of seven bits? |
| R5 | Convert decimal 9 to six bits. |
| R6 | Explain why `41` alone does not prove a letter is stored. |

**Readiness key:** R1: 8, 256; R2: `1010 0110`; R3: 4 × 16 + 1 = 65; R4: 0–127; R5: `001001`; R6: a representation contract is required. If you miss any, review the corresponding prior lesson and solve a new value before continuing. Record the result; a completed file is not evidence of learner mastery.

## 4. Vocabulary and notation

| Term | Meaning in this lesson |
|---|---|
| Character | An abstract textual element, such as a letter or punctuation mark; not the same as its drawing. |
| Glyph | A visual form used by a font/rendering system to display text. |
| Character repertoire | The set of textual elements covered by a character standard. |
| Code point | An integer position in a character codespace. Some positions are not assigned characters. |
| Unicode scalar value | A Unicode code point outside the surrogate range U+D800–U+DFFF. |
| Code unit | The basic unit used by an encoding form; for UTF-8, one eight-bit unit. |
| Encoding | A defined mapping from textual values to code-unit sequences and corresponding interpretation rules. |
| Encode | Turn the intended scalar value or text sequence into its encoded bytes. |
| Decode | Interpret bytes under a declared encoding to recover text values, or identify malformed input. |
| Payload | Bits within a UTF-8 byte that carry part of the scalar's number. |
| Prefix | Leading bits that identify the role or length of a UTF-8 byte. |
| BOM | Byte order mark; in UTF-8 it can serve as an optional encoding signature, not a byte-order selector. |

`U+0041` means hexadecimal code point 0041. The plus sign and digits are notation, not the actual encoded bytes. `0x41` is a hex number; `41` in a byte listing is a single byte shown using two hex digits. A pair such as `C3 A9` denotes two consecutive bytes. In binary templates, `x` is a placeholder, not a literal bit. `^` denotes exponentiation, `×` multiplication, and `B` byte. Use leading zeros to preserve the declared width.

### 4.1 The representation pipeline

```text
Abstract text          Code point(s)        Encoding           Bytes
    é                    U+00E9             UTF-8             C3 A9
    |                       |                  |                  |
    +-----------------------+------------------+------------------+
                           encoding direction ->
                           <- decoding direction

Decoded text -> rendering system + font -> visible glyph(s)
```

This is a conceptual flow, not a diagram of hardware or actual RAM. Rendering is a separate process: the same scalar sequence may have different appearances across fonts and devices. An unsupported glyph does not necessarily mean the encoding is invalid.

## 5. ASCII — a seven-bit character code

ASCII stands for American Standard Code for Information Interchange. Its seven-bit codes provide 2^7 = 128 positions, numbered 0 through 127 (hex `00` through `7F`). When stored as an eight-bit byte in the formats studied here, the high bit is zero. The codes include printable characters and controls such as line feed. They are not 128 printable symbols.

### 5.1 Worked example: letter A

The ASCII table assigns `A` decimal 65. Convert the value to hex: 65 = 4 × 16 + 1, giving `41`. Expand the hex digits: 4 = `0100` and 1 = `0001`. The byte is `01000001`. Its seven-bit ASCII code is `1000001`; the extra leading zero is the octet representation.

Independently verify using positional weights: `01000001` = 64 + 1 = 65. Look up the character mapping in the ASCII table; arithmetic alone does not derive the assignment of A to 65.

### 5.2 Worked example: textual digit versus integer

`0` as a character is assigned decimal 48, hex `30`, binary `00110000`. An unsigned integer zero stored in one byte is `00`, binary `00000000`. ASCII/UTF-8 interprets `00` as NUL (the null control), not the printable digit zero.

```text
Text digit '0'     00110000 = 0x30 = 48 (ASCII code)
Unsigned number 0 00000000 = 0x00 =  0 (integer)
Text '42'         34 32                (two ASCII/UTF-8 bytes)
Unsigned 42       2A                   (one unsigned8 byte)
```

The numeric value 42 and the string consisting of `4` followed by `2` are not interchangeable. Software must explicitly parse text when a number is required.

### 5.3 Selected ASCII values

The following compact table is sufficient for these exercises. Control names appear in brackets rather than executing or displaying the controls.

| Symbol | Decimal code | Hex byte | Binary byte |
|---|---:|---|---|
| NUL (control) | 0 | `00` | `00000000` |
| TAB (control) | 9 | `09` | `00001001` |
| LF (control) | 10 | `0A` | `00001010` |
| CR (control) | 13 | `0D` | `00001101` |
| Space | 32 | `20` | `00100000` |
| ! | 33 | `21` | `00100001` |
| / | 47 | `2F` | `00101111` |
| 0 | 48 | `30` | `00110000` |
| 1 | 49 | `31` | `00110001` |
| 2 | 50 | `32` | `00110010` |
| 4 | 52 | `34` | `00110100` |
| 9 | 57 | `39` | `00111001` |
| A | 65 | `41` | `01000001` |
| B | 66 | `42` | `01000010` |
| Z | 90 | `5A` | `01011010` |
| a | 97 | `61` | `01100001` |
| b | 98 | `62` | `01100010` |
| z | 122 | `7A` | `01111010` |
| DEL (control) | 127 | `7F` | `01111111` |

Uppercase `A`–`Z`, lowercase `a`–`z` and digits `0`–`9` each occupy consecutive positions. For example, digit `7` has code 48 + 7 = 55 = `37` hex. Do not generalize such arithmetic to every writing system or assume that code-point order is linguistic sorting order. The term “extended ASCII” is ambiguous: ASCII itself has only 128 codes; other eight-bit encodings assign the remaining byte values differently.

## 6. Unicode — code points and scalar values

Unicode defines a common codespace extending from U+0000 to U+10FFFF, inclusive. The notation is hexadecimal. The upper endpoint equals 1,114,111 in decimal (16 × 65,536 + 65,535). Including zero gives 1,114,112 code points. This is the number of positions, **not** the number of assigned characters.

The 2,048 positions U+D800–U+DFFF are surrogate code points used by UTF-16's representation mechanism; they are excluded from the set of Unicode scalar values. The count follows from `DFFF − D800 + 1 = 800` hex = 2,048. Therefore the number of scalar values is 1,114,112 − 2,048 = 1,112,064. UTF-8 can represent these scalar values; that does not mean they are all assigned printable characters. Unassigned positions and noncharacters can be scalar values and have well-formed UTF-8 encodings even when a particular protocol disallows them.

```text
Unicode codespace, increasing numeric position (not to scale)
U+0000          U+D7FF U+D800        U+DFFF U+E000        U+10FFFF
|------ scalars ------| |-- surrogates --| |------- scalars -------|
                         excluded from UTF-8 scalar inputs
```

UTF-8, UTF-16 and UTF-32 are distinct Unicode encoding forms. Unicode is not itself a particular sequence of bytes. This lesson studies UTF-8 only. The same Unicode scalar has a defined UTF-8 encoding regardless of the CPU's native integer byte order.

### 6.1 Representative characters and encodings

| Character or example | Code point | UTF-8 bytes (hex) | Byte count |
|---|---|---|---:|
| A | U+0041 | `41` | 1 |
| digit 0 | U+0030 | `30` | 1 |
| é (precomposed) | U+00E9 | `C3 A9` | 2 |
| ক (Bengali letter KA) | U+0995 | `E0 A6 95` | 3 |
| € | U+20AC | `E2 82 AC` | 3 |
| 😀 | U+1F600 | `F0 9F 98 80` | 4 |

Notice that A is U+0041, but UTF-8 uses the single byte `41`, not `00 41`, and not the four ASCII characters `0`, `0`, `4`, `1`. The choice of number of bytes comes from the UTF-8 encoding rules, not the number of digits used when writing a code point.

## 7. UTF-8 — encoding templates and payload mathematics

UTF-8 is a variable-length encoding. Each Unicode scalar value is encoded in one, two, three or four bytes. ASCII's 0–127 range uses the same numerical byte values as ASCII, which makes ASCII byte sequences valid UTF-8.

### 7.1 Length and prefix table

| Scalar range (hex, inclusive) | Bit template | Payload bits | Bytes |
|---|---|---:|---:|
| 0000–007F | `0xxxxxxx` | 7 | 1 |
| 0080–07FF | `110xxxxx 10xxxxxx` | 11 | 2 |
| 0800–FFFF, excluding D800–DFFF | `1110xxxx 10xxxxxx 10xxxxxx` | 16 | 3 |
| 10000–10FFFF | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` | 21 | 4 |

A leading byte begins a scalar sequence. Its prefix determines how many bytes the sequence occupies. A continuation byte begins with `10` and carries six payload bits. A continuation byte by itself is not a valid scalar encoding. The patterns above show payload allocation; additional boundaries restrict some leading and second bytes, as Section 10 explains.

### 7.2 Why the groups have these sizes

An eight-bit byte has eight positions. For a two-byte sequence, the prefix `110` uses three positions in the first byte, leaving five; `10` uses two in the second, leaving six. Total payload capacity is 5 + 6 = 11 bits. Similarly the three-byte template has 4 + 6 + 6 = 16, and the four-byte template has 3 + 6 + 6 + 6 = 21. The capacity is not a permission to encode every possible value in that many bits: the scalar range and shortest-form rule still apply.

The mathematical value of the joined payload can be obtained without writing all its binary bits. Let the first payload group have unsigned value `g0` and the subsequent groups `g1`, `g2`, and `g3` (where present). Each continuation carries six bits, so its positional base is 2^6 = 64. Starting with the first group, multiply the accumulator by 64 and add the next group each time. This is the positional rule from lesson 01 applied to groups of six bits.

| Length | Reconstruction |
|---|---|
| 1 | `U = g0` |
| 2 | `U = 64 × g0 + g1` |
| 3 | `U = (64 × g0 + g1) × 64 + g2` |
| 4 | `U = ((64 × g0 + g1) × 64 + g2) × 64 + g3` |

`U` is the unsigned code-point number, not a signed integer. This gives an independent calculation for checking manual bit concatenation. You must still validate the byte sequence before interpreting the result as a scalar.

## 8. Manual encoding — from scalar to UTF-8 bytes

Use these steps for every example:

1. Verify that the given number is a Unicode scalar (range and surrogate check).
2. Select the unique allowed length using the scalar range table.
3. Convert the scalar number to binary and left-pad to the payload width (7, 11, 16 or 21).
4. Divide the payload into the first group of 7, 5, 4 or 3 bits followed by six-bit groups, as applicable.
5. Insert the correct prefix at the front of each group to form eight-bit bytes.
6. Convert each byte to two hex digits. Validate the sequence and independently decode it back to the original scalar.

### 8.1 One-byte example: U+0041

65 fits the seven-bit range. Binary payload `1000001`; insert `0` to form `01000001` = `41`. Confirm the ASCII mapping for A.

### 8.2 Two-byte example: U+00E9 (é)

E9 hex = 14 × 16 + 9 = 233 decimal. This exceeds 127 but is at most 2047, so two bytes are required. Binary from hex E9 is `11101001`; left-pad to 11 bits: `00011101001`.

```text
Payload:           00011 | 101001
Prefix:            110     10
Encoded bits:      11000011 10101001
Hex:               C3       A9
```

Check the payload group values: `00011` = 3 and `101001` = 41. Then 3 × 64 + 41 = 192 + 41 = 233 = E9 hex. `C3` is a permitted two-byte lead and `A9` is a continuation. This is the unique shortest encoding.

### 8.3 Three-byte example: U+0995 (ক)

995 hex = 9 × 256 + 9 × 16 + 5 = 2304 + 144 + 5 = 2453. This is within the three-byte range, outside the surrogate range. Expand each hex digit and pad to 16 bits: `0000 1001 1001 0101`.

```text
Payload:           0000 | 100110 | 010101
Prefix:            1110   10       10
Encoded bits:      11100000 10100110 10010101
Hex:               E0       A6       95
```

The group values are 0, 38 and 21. Reconstruct (0 × 64 + 38) × 64 + 21 = 2432 + 21 = 2453. The second byte A6 also satisfies the extra restriction for E0. It is a three-byte encoding, not three separate characters.

### 8.4 Four-byte example: U+1F600 (😀)

Hex 1F600 = 1 × 65,536 + 15 × 4,096 + 6 × 256 = 65,536 + 61,440 + 1,536 = 128,512. It exceeds FFFF but is at most 10FFFF. Pad the binary representation to 21 payload bits.

```text
Payload:           000 | 011111 | 011000 | 000000
Prefix:            11110  10       10       10
Encoded bits:      11110000 10011111 10011000 10000000
Hex:               F0       9F       98       80
```

Group values are 0, 31, 24 and 0. Check: (0 × 64 + 31) × 64 + 24 = 2008; 2008 × 64 + 0 = 128,512. The F0 second byte 9F is within its allowed range.

### 8.5 Boundary practice with lengths

| Scalar | Smallest permitted length | UTF-8 bytes |
|---|---:|---|
| U+0000 | 1 | `00` |
| U+007F | 1 | `7F` |
| U+0080 | 2 | `C2 80` |
| U+07FF | 2 | `DF BF` |
| U+0800 | 3 | `E0 A0 80` |
| U+D7FF | 3 | `ED 9F BF` |
| U+E000 | 3 | `EE 80 80` |
| U+FFFF | 3 | `EF BF BF` |
| U+10000 | 4 | `F0 90 80 80` |
| U+10FFFF | 4 | `F4 8F BF BF` |

U+FFFF and U+10FFFF are noncharacters, but the byte sequences in this table are well-formed UTF-8. Do not mistake a well-formed encoding for permission to use it in a specific application. U+D800, U+DFFF and any number above 10FFFF must be rejected as scalar inputs. Do not truncate a value or invent a byte sequence.

## 9. Manual decoding — from bytes to scalar values

Read bytes in their original order. At each scalar boundary, identify the first byte, its permitted length and the number of following bytes. Check that those bytes exist and satisfy the allowed ranges. Strip only the prefix bits and concatenate the payload groups in their original order. Convert the result to hexadecimal and label it U+. Independently reconstruct the value using the base-64 group calculation, then re-encode to check exact equality with the original bytes.

### 9.1 Decode C3 A9

```text
Byte               C3          A9
Binary             11000011    10101001
Prefix             110         10
Payload            00011       101001
Joined             00011101001  ->  E9 hex
```

C3 requires two bytes; A9 is in 80–BF. E9 is between 80 and 7FF. The output is U+00E9, not U+00C3 followed by U+00A9. Re-encoding returns C3 A9.

### 9.2 Decode E2 82 AC (euro sign)

E2 = `11100010`, 82 = `10000010`, AC = `10101100`. Removing prefixes leaves `0010 | 000010 | 101100`. This is `0010 0000 1010 1100`, hex 20AC. Independently, group values 2, 2, 44 give (2 × 64 + 2) × 64 + 44 = 130 × 64 + 44 = 8364. Thus U+20AC; re-encode to E2 82 AC.

### 9.3 Decode F0 9F 98 80

All four required bytes are present. F0 requires the second byte to be 90–BF; 9F satisfies that. 98 and 80 are ordinary continuation bytes. Strip prefixes to obtain `000 | 011111 | 011000 | 000000`. Using the base-64 calculation from Section 8.4 produces 128512 = 1F600 hex. Re-encoding gives exactly F0 9F 98 80.

### 9.4 Decode a mixed-length text field

Given six bytes `41 C3 A9 E0 A6 95` with a UTF-8 contract and no extra bytes:

| Byte offset (hex) | Bytes | Scalar | Length B |
|---|---|---|---:|
| 00 | `41` | U+0041 | 1 |
| 01 | `C3 A9` | U+00E9 | 2 |
| 03 | `E0 A6 95` | U+0995 | 3 |

```text
Increasing byte offset: 00 | 01 02 | 03 04 05
Byte sequence:          41 | C3 A9 | E0 A6 95
Decoded scalar:          A |   é   |    ক
```

The resulting scalar sequence represents `Aéক`: six bytes, three scalar values, and no BOM or line ending in the supplied data. The last occupied offset is 05; the next would be 06. Offsets count bytes, not glyphs. Decode the same sequence as text rather than reversing it as a six-byte integer.

## 10. Strict validity — recognizing malformed UTF-8

Checking only the leading-bit templates is insufficient. For example, C0 AF begins with apparent two-byte prefixes but encodes a value that should use one byte. A strict decoder must not interpret invalid encodings as their intended scalar. This lesson uses a reject-and-record policy: preserve the input, describe the failure and do not silently repair it. Some applications explicitly implement error replacement or recovery; their output is not evidence that the original bytes were well-formed.

### 10.1 Allowed byte ranges for one complete scalar

All ranges below are hexadecimal and inclusive. A dash in a later column means that byte does not belong to this scalar.

| First byte | Second byte | Third byte | Fourth byte | Explanation |
|---|---|---|---|---|
| 00–7F | — | — | — | ASCII-compatible |
| C2–DF | 80–BF | — | — | Two-byte shortest forms |
| E0 | A0–BF | 80–BF | — | Avoid three-byte overlong forms |
| E1–EC | 80–BF | 80–BF | — | Ordinary three-byte range |
| ED | 80–9F | 80–BF | — | Exclude surrogates |
| EE–EF | 80–BF | 80–BF | — | Remaining three-byte range |
| F0 | 90–BF | 80–BF | 80–BF | Avoid four-byte overlong forms |
| F1–F3 | 80–BF | 80–BF | 80–BF | Ordinary four-byte range |
| F4 | 80–8F | 80–BF | 80–BF | Enforce upper scalar bound |

C0–C1 and F5–FF are never permitted in well-formed UTF-8. 80–BF are permitted only in appropriate continuation positions. A valid string is a sequence of zero or more complete well-formed scalar encodings; the empty byte string is valid UTF-8, although it contains no scalars.

### 10.2 Why the special boundaries exist

The smallest two-byte scalar is 0x80. Its encoding is C2 80; C0 and C1 cannot begin a shortest two-byte encoding. For E0, the first payload group is zero; the next payload must be at least 32 (`100000`) so that 32 × 64 = 2048 = 0x800. Prefix `10` plus `100000` is A0, hence the minimum second byte is A0. For ED, allowing a second byte of A0 would produce D800, which begins the excluded surrogate range. ED 9F BF instead encodes D7FF, the last scalar before the gap. For F0 the minimum second payload is 16, giving 16 × 64 × 64 = 65536, the first four-byte scalar. For F4, the maximum second byte is 8F, ensuring the joined number does not exceed 10FFFF.

### 10.3 Required malformed examples

| Input bytes | Decision | Reason |
|---|---|---|
| `C0 AF` | Reject | Overlong attempt at U+002F; the valid slash encoding is `2F`. |
| `E2 82` | Reject | E2 requires three bytes; only two are supplied. |
| `80` | Reject | Continuation byte at a scalar boundary. |
| `ED A0 80` | Reject | Payload would give U+D800, a surrogate. |
| `F4 90 80 80` | Reject | Payload would give U+110000, outside Unicode codespace. |

Check the overlong case mathematically: C0 gives first payload 0 and AF gives 47; 0 × 64 + 47 = 47 = 2F hex. That calculation explains the invalid attempt, not a successful decoding. For ED A0 80, groups 13, 32, 0 give (13 × 64 + 32) × 64 = 55296 = D800. For F4 90 80 80, groups 4, 16, 0, 0 give ((4 × 64 + 16) × 64 + 0) × 64 = 1114112 = 110000 hex. Reject regardless of the output of a permissive viewer.

### 10.4 Additional negative tests

| Input | Decision and rationale |
|---|---|
| `C2 41` | Reject; second byte lacks continuation prefix. |
| `E0 9F BF` | Reject; overlong three-byte form below U+0800. |
| `F0 8F BF BF` | Reject; overlong four-byte form below U+10000. |
| `F5 80 80 80` | Reject; invalid leading byte. |
| `41 C2` | Reject complete text field; A is valid but C2 is incomplete. |

A byte string might be a valid prefix of a longer stream and still be incomplete as a finished text field. Do not invent missing bytes. Streaming state management belongs to later programming topics.

## 11. Code points, displayed characters, bytes and BOM

### 11.1 Similar appearance, different sequences

The precomposed scalar U+00E9 and the sequence U+0065 U+0301 (letter e followed by combining acute accent) are canonically equivalent under Unicode normalization. They may render similarly, but their scalar sequences and bytes are different.

| Representation | Code point sequence | UTF-8 bytes | Scalar count | Byte count |
|---|---|---|---:|---:|
| Precomposed é | U+00E9 | `C3 A9` | 1 | 2 |
| Decomposed é | U+0065 U+0301 | `65 CC 81` | 2 | 3 |

For the combining mark, U+0301 = 769 = 12 × 64 + 1. Payload groups `01100` and `000001` yield `11001100 10000001` = CC 81. This demonstrates why visually similar text need not be byte-identical. A user-perceived character can contain multiple scalars. A grapheme cluster is a Unicode text-segmentation concept used to approximate such units; exact segmentation and rendering are deferred. Do not count visible glyphs to infer a file size.

Normalization is a defined transformation of Unicode sequences. Do not automatically normalize identifiers, passwords or data fields without a specification. Different systems have different policies, and transforming original data may lose evidence about the input. For this module, distinguish the sequences and preserve the original bytes.

### 11.2 UTF-8 and byte order

UTF-8 prescribes a byte sequence for each scalar. A CPU's little-endian or big-endian integer representation does not reverse those bytes. `C3 A9` means U+00E9; reversing to `A9 C3` is not a valid encoding of that scalar. Other encodings using multibyte code units may have byte-order considerations, which are covered in lesson 11 only at introductory depth.

UTF-8 may begin with the three bytes `EF BB BF` (the encoding of U+FEFF) as a signature under a format-specific convention. It is commonly called the UTF-8 BOM, but no byte-order information is necessary for UTF-8. Whether a leading U+FEFF is accepted, consumed as a signature, required to be absent or treated as content depends on the surrounding format and processing policy. Do not strip arbitrary bytes, or remove all occurrences of EF BB BF.

For an exact six-byte `Aéক` field, an extra BOM would produce nine bytes. A trailing LF would add one byte; a trailing CR LF would add two. Actual file length can vary when an editor inserts these automatically; verify the bytes rather than relying on visible text. The following table gives expected synthetic possibilities, not actual observations.

| Declared bytes | Expected length |
|---|---:|
| `41 C3 A9 E0 A6 95` | 6 B |
| `EF BB BF 41 C3 A9 E0 A6 95` | 9 B |
| `41 C3 A9 E0 A6 95 0A` | 7 B |
| `41 C3 A9 E0 A6 95 0D 0A` | 8 B |
| `EF BB BF 41 C3 A9 E0 A6 95 0D 0A` | 11 B |

## 12. Engineering applications and trade-offs

UTF-8's variable length is efficient for ASCII-heavy data and allows many scripts to share a common encoding. It uses more than one byte for many non-ASCII scalars. To find the nth scalar by scanning a byte string, the decoder must account for prior scalar lengths; a byte offset is not generally a scalar index. Indexing structures or alternative internal encodings can change the performance trade-off. There is no universal rule that a particular encoding is fastest or smallest for every workload.

| Discipline | Practical application | Boundary for this lesson |
|---|---|---|
| Software Engineering | Distinguish bytes, strings and numeric text; validate inputs. | Programming language APIs and parsing are later. |
| Data Engineering | Ingest CSV, JSON and logs using declared encodings; record malformed fields. | Full format parsing, pipeline recovery and schema enforcement later. |
| DevOps / SRE | Investigate corrupted-looking log messages and inspect byte counts safely. | Runtime and observability implementation later. |
| Backend / Distributed Systems | Specify interoperable text encodings at boundaries. | Network protocols, streaming and message framing later. |
| ML / NLP | Preserve multilingual input before preprocessing; distinguish normalization from decoding. | Text preprocessing, segmentation and tokenization algorithms later. |
| GenAI / LLM Engineering | Diagnose input encoding before tokenizing; avoid estimating tokens solely from byte counts. | Tokenizer-specific vocabulary, token costs and model behavior later. |
| AI Infrastructure | Estimate raw text payload bytes; separate actual serialized size from in-memory overhead. | Profiling, transport compression and storage design later. |

Example sizing under a declared raw-only assumption: a repeated sequence of `Aéক` is six bytes per repetition. 100 repetitions occupy 600 B, not 300 B, without separators, BOM, newline, format metadata or compression. 600 B / 1024 = 0.5859375 KiB. A system limit stated in bytes must be checked with bytes, not with the number of displayed symbols. An API token limit is a different constraint: UTF-8 encoding alone does not specify how a model tokenizer maps input to token IDs.

## 13. Guided practice — safe manual and optional local inspection

**Purpose:** translate a small known text sequence into bytes and back, compare predicted and actual results only if you perform inspection, and document discrepancies.

**Requirements:** paper and pencil, ordinary calculator if needed, text editor for optional activity, and an authorized read-only local byte viewer if available. Do not install tools, elevate permissions, open executables, inspect private/system data or change OS settings. Use a new disposable file in your own workspace, never overwrite an existing file. If the environment does not support safe inspection, use the supplied byte fixture on paper and mark live observation pending. Do not upload the file to a third-party converter.

### 13.1 Manual activity (required)

1. Write the text `Aéক` and its exact scalars U+0041, U+00E9, U+0995. State that the source is synthetic and UTF-8 is the declared encoding.
2. Determine the length for each scalar. Expand and group payloads with the methods in Section 8.
3. Insert prefixes and convert each resulting eight-bit group to hex. Predict `41 C3 A9 E0 A6 95`.
4. Draw the offset map and independently decode the bytes using group values. Re-encode to check equality.
5. State the exact raw length of six bytes. Predict how a leading signature or final newline would alter the length.
6. Check the five malformed cases from Section 10.3. Explain the reason for each rejection, rather than copying a verdict.
7. Record the manual work as derived from supplied data, not as output observed on your own machine.

### 13.2 Optional live file activity

If an editor already provides an explicit UTF-8-without-BOM option, create a fresh disposable text file containing only `Aéক` (precomposed é). Save without a trailing newline if the editor permits. If the option is unavailable or unclear, do not force the setting. Use the manual alternative and record the limitation.

Open only your own disposable file in the authorized byte viewer in read-only mode. Observe the exact sequence and length. The prediction is six bytes, `41 C3 A9 E0 A6 95`. If an extra BOM, newline, decomposed sequence or another encoding appears, record the actual bytes and uncertainty. Do not edit the file merely to force a match. Do not claim that an editor performed normalization unless evidence supports it. The detailed viewer procedures belong to lesson 12 and the guided lab. After recording non-sensitive evidence, close the viewer and retain or safely clean up only the disposable file you created. Do not claim completion of a live practical requirement if you did not perform it.

| Evidence field | Learner entry |
|---|---|
| Date and environment | Not recorded |
| Source and encoding contract | Not recorded |
| Manual expected bytes and length | Not recorded |
| Actual observed bytes and length | Not observed |
| Viewer/editor details if used | Not recorded |
| Independent verification | Not assessed |
| Difference and possible explanation | Not assessed |
| Corrected reasoning and fresh retest | Not assessed |

In `learning-notes.md`, record the representation contract, manual work, evidence class (supplied/derived/observed/unknown), expected result, actual result if measured, and a second check. Refer to the module README's resource list when recording claims and references. No learner result is prefilled.

## 14. Common mistakes and troubleshooting

| Mistake | Correct reasoning |
|---|---|
| ASCII is an eight-bit code with 256 characters. | ASCII defines 128 seven-bit codes; an eight-bit storage byte can contain the code with high bit zero. |
| ASCII digit 0 equals byte 00. | The printable digit has code 30 hex; 00 is NUL under ASCII/UTF-8. |
| Unicode means UTF-8. | Unicode defines the codespace and character standard; UTF-8 is an encoding form. |
| Every code point is an assigned character. | Some are unassigned, reserved or noncharacters; surrogate positions are not scalars. |
| U+00E9 means two bytes 00 E9. | Determine the UTF-8 length and insert prefixes; correct bytes are C3 A9. |
| All scalars occupy one byte. | UTF-8 uses one to four bytes per scalar. |
| All `10xxxxxx` bytes are separate characters. | These are continuation bytes in multibyte encodings. |
| A prefix-shaped sequence is valid. | Validate exact lengths, shortest forms and restricted byte ranges. |
| A displayed replacement symbol proves input was valid. | A decoder may replace malformed input; verify original bytes. |
| Byte order depends on CPU for UTF-8. | Preserve UTF-8 bytes in encoding order. |
| One displayed character equals one code point. | Combining sequences and other multi-scalar clusters exist. |
| Byte count equals token count. | Tokenization is separate and model dependent. |
| A file must have a UTF-8 BOM. | A UTF-8 signature is optional in general and format-dependent. |
| A valid UTF-8 field must be safe text. | Encoding validity alone does not establish application semantics, policy or safety. |

If a manual decode disagrees with a calculator, first check base selection, leading zeros and byte grouping. Next verify that the lead and continuation ranges are legal. Check all payload bits separately; use base-64 reconstruction rather than repeating the same mistaken conversion. For a real file, preserve the raw bytes and record the declared format or its absence. If you cannot resolve the discrepancy, mark the conclusion unknown or the criterion pending rather than silently replacing the evidence.

## 15. Independent practice — attempt before opening the key

Complete each exercise manually. For encoding and decoding, record the scalar range, payload grouping, inserted or removed prefixes and a second verification method. For rejection, state the violated rule. These are synthetic exercises, not observed output.

1. Encode U+0042 as UTF-8.
2. Encode U+00A3 as UTF-8.
3. Encode U+03A9 as UTF-8.
4. Encode U+20B9 as UTF-8.
5. Encode U+4E2D as UTF-8.
6. Encode U+1F642 as UTF-8.
7. Decode `7A` to a scalar.
8. Decode `C2 A2` to a scalar.
9. Decode `DF BF` to a scalar.
10. Decode `E0 A4 85` to a scalar.
11. Decode `F0 9F 92 A1` to a scalar.
12. Validate `C1 BF` and explain the result.
13. Validate `E1 80` and explain the result.
14. Validate `ED BF BF` and explain the result.
15. Validate `F4 8F C0 BF` and explain the result.
16. Validate `F8 88 80 80 80` and explain the result.
17. Give the ASCII code of the digit `8` in decimal, hex and binary, then compare with unsigned8 value 8.
18. Explain the distinction between U+00E9 and U+0065 U+0301 and count their bytes.
19. Count the bytes and scalar values in `42 C2 A3 E0 A4 85`; give each starting offset in hex.
20. Explain whether a UTF-8 BOM selects little-endian or big-endian order and whether the file extension establishes the encoding.

### Answer key — open only after attempting

1. `42`; payload `1000010`; 1 byte(s). Verify by decoding to U+0042.
2. `C2 A3`; payload `00010 | 100011`; 2 byte(s). Verify by decoding to U+00A3.
3. `CE A9`; payload `01110 | 101001`; 2 byte(s). Verify by decoding to U+03A9.
4. `E2 82 B9`; payload `0010 | 000010 | 111001`; 3 byte(s). Verify by decoding to U+20B9.
5. `E4 B8 AD`; payload `0100 | 111000 | 101101`; 3 byte(s). Verify by decoding to U+4E2D.
6. `F0 9F 99 82`; payload `000 | 011111 | 011001 | 000010`; 4 byte(s). Verify by decoding to U+1F642.
7. U+007A (decimal 122); re-encode to `7A`.
8. U+00A2 (decimal 162); re-encode to `C2 A2`.
9. U+07FF (decimal 2047); re-encode to `DF BF`.
10. U+0905 (decimal 2309); re-encode to `E0 A4 85`.
11. U+1F4A1 (decimal 128161); re-encode to `F0 9F 92 A1`.
12. Reject; C1 is forbidden (would create an overlong form).
13. Reject; E1 requires three bytes, only two present.
14. Reject; ED BF BF would map to a surrogate U+DFFF.
15. Reject; C0 in third position is not a continuation.
16. Reject; F8 cannot be a UTF-8 lead and five-byte forms are invalid.
17. Text `8`: decimal 56, hex `38`, binary `00111000`. Unsigned8 value 8: `08`, `00001000`.
18. They are canonically equivalent but distinct sequences; the first uses `C3 A9` (2 B), the second `65 CC 81` (3 B).
19. Six bytes and three scalars U+0042, U+00A3, U+0905. Starting offsets 00, 01, 03.
20. A UTF-8 BOM does not specify byte order. The extension is only a label, not proof of actual encoding; use the format contract and inspect safely.

## 16. Fresh mastery assessment and remediation

Attempt without the key or an automatic converter. Reference the encoding templates if necessary, but explain the reasoning independently. These cases are separate from the guided and independent practice. Any missed case requires a fresh retest with a different scalar or byte sequence; merely reading the key does not establish mastery.

### Gate A — all four lengths and independent round trip

| ID | Task |
|---|---|
| A1 | Map ASCII `M` (decimal 77) to hex, binary and Unicode code point. Explain why the UTF-8 length is one byte. |
| A2 | Encode U+00F1, then manually decode your output back to the same scalar. |
| A3 | Decode `E1 88 B4` and re-encode it; show the payload groups. |
| A4 | Decode `F0 9F 8C 8D` and re-encode it; show the allowed second-byte range. |

### Gate B — validity and boundaries

Without the key, derive the failure reasons for all five required roadmap cases: `C0 AF`, `E2 82`, `80`, `ED A0 80`, `F4 90 80 80`. Then validate the fresh sequence `F0 8E 80 80`. Also explain whether U+D7FF, U+D800, U+E000 and U+10FFFF are Unicode scalar values, independently of whether each is an assigned printable character.

### Gate C — representation and evidence

Explain in your own words the difference between a character, code point, scalar, UTF-8 byte and rendered glyph. Compare precomposed é with e plus combining acute, including the byte counts. Explain why a UTF-8 byte sequence is not reversed on a little-endian CPU. Complete the guided manual worksheet, record its expected result and actual observations only if made, and state one downstream engineering implication. If optional live inspection is blocked, label that separately rather than claiming tool proficiency.

### Mastery answer key (after independent attempt)

- A1: U+004D, decimal 77, payload `1001101`, bytes `4D`, 1 byte(s). The full byte is `01001101`.
- A2: U+00F1, decimal 241, payload `00011 | 110001`, bytes `C3 B1`, 2 byte(s). Re-encoding must match exactly.
- A3: U+1234, decimal 4660, payload `0001 | 001000 | 110100`, bytes `E1 88 B4`, 3 byte(s). Re-encoding must match exactly.
- A4: U+1F30D, decimal 127757, payload `000 | 011111 | 001100 | 001101`, bytes `F0 9F 8C 8D`, 4 byte(s). Re-encoding must match exactly. F0 requires second byte 90–BF; 9F is allowed.
- Gate B: respectively overlong, incomplete, isolated continuation, surrogate, and above U+10FFFF. Fresh `F0 8E 80 80` is invalid because F0 needs a second byte at least 90; the joined number would be below U+10000. U+D7FF, U+E000 and U+10FFFF are scalar values; U+D800 is not. U+10FFFF is a noncharacter.
- Gate C: use the definitions and examples in Sections 4, 6 and 11, but require an independent explanation and reproducible worksheet. Do not award a score simply because the answer text is available.

### Completion criteria

| Criterion | Required evidence for score 2 | Learner status |
|---|---|---|
| ASCII and four lengths | A1–A4 all correct; at least one multibyte encoding and decoding round trip shown independently | Not assessed |
| Strict validity | All five roadmap cases and fresh case correctly rejected with reasons; scalar boundaries correct | Not assessed |
| Conceptual distinctions | Explain byte count, code points, scalar values and display; BOM/order distinction and downstream use | Not assessed |
| Verification and evidence | Manual worksheet, second checks, corrected errors and fresh retest recorded; no invented observations | Not assessed |

Use the inherited scale: 0 = cannot do or incorrect; 1 = needs guidance; 2 = independently correct, explained and supported by evidence. Require every criterion to reach 2 (8/8) before treating this lesson's mastery as achieved. No safety or evidence-integrity violation can be averaged away. This is a lesson-level rubric; module-level knowledge, project, live practical and mastery gates remain separate.

Remediation: identify the failed concept (mapping, base, padding, payload, prefix, length, scalar boundary, byte order, rendering or evidence); reproduce one guided example; write the rule in your own words; select a different case of the same difficulty; solve without guidance; verify by a second method and record the correction. If any uncertainty remains, do not mark the criterion passed. Review your notes next study day without looking at the key.

## 17. Summary and next-lesson handoff

ASCII supplies 128 seven-bit codes. Unicode supplies a larger codespace; a Unicode scalar excludes the surrogate positions. UTF-8 represents each scalar using a unique sequence of one to four bytes, with lead and continuation prefixes and strict boundary rules. A byte pattern is meaningful only under an interpretation contract. A valid encoding is not necessarily an assigned character, permitted application input, a particular glyph, or an indication of model token count. Preserve byte order and evidence, validate rather than guess, and use independent checks.

Before proceeding, independently map ASCII and all four UTF-8 lengths, manually encode and decode a multibyte scalar, reject every required malformed case plus the fresh case, explain byte versus code-point versus display distinctions, and record evidence and remediation in `learning-notes.md`. This lesson prepares you for numeric byte order without confusing text sequences with multibyte integers.

**Next lesson:** `11-endianness-byte-order-and-bit-order.md` — interpret numeric fields in big-endian and little-endian order, distinguish byte order from bit significance and transmission order, and preserve the order of text bytes. Do not skip to the next lesson until the current mastery criteria are demonstrated.
