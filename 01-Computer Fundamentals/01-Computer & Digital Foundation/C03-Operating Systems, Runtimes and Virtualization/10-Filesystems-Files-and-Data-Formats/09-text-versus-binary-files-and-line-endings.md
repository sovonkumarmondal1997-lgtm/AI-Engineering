# 09 — Text versus Binary Files and Line Endings

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 09 — Text versus Binary Files and Line Endings

## 1. Introduction and purpose

Imagine receiving two dataset notes that look identical when opened in an editor. One occupies nine bytes and the other ten. A verification tool reports different hashes. Has the visible information necessarily changed? No. One file may end its line with one byte, while the other uses two bytes. A different encoding, a byte order mark, or a different Unicode representation can also explain the difference.

A regular file supplies a sequence of bytes. Text is an interpretation of bytes as encoded characters; binary formats may interpret bytes as numeric fields, pixels, compressed streams or other structured information. The filesystem does not generally decide whether bytes form valid text, a valid image or a correct dataset. Applications must use the appropriate encoding and format rules. An extension, successful decoding, and attractive display are not substitutes for format validation.

This distinction matters in software engineering, data ingestion, logs, model artifacts, configuration, cross-platform collaboration and reproducibility. You will learn to predict bytes independently, distinguish visual equivalence from byte equality, and inspect known synthetic examples without modifying the source. This is not a programming or parser implementation lesson.

## 2. Prerequisites, objectives and study method

### 2.1 Recall before starting

| Earlier material | Required recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bits, bytes, hexadecimal, ASCII, Unicode, UTF-8, endianness and file signatures. |
| Module 06 — Storage Devices and Data Persistence | Logical length versus physical allocation. |
| Lesson 01 | A regular file exposes a sequence of bytes; directory names organize objects. |
| Lessons 03–04 | Extension is a hint; metadata and logical file size do not prove content identity. |
| Lesson 07 | File offsets, access modes, read-only access and library-level file objects. |
| Lesson 08 | Authorization and least privilege. |

Revisit [Lesson 01](01-files-directories-and-directory-trees.md), [Lesson 03](03-file-names-extensions-hidden-files-and-case-sensitivity.md), [Lesson 04](04-filesystem-metadata-timestamps-and-file-identifiers.md), [Lesson 07](07-file-descriptors-handles-and-open-read-write-close.md) or [Lesson 08](08-file-permissions-ownership-and-access-control.md) if necessary.

**Entry diagnostic (closed notes):**

1. How many bits are in a byte?
2. Convert hexadecimal `41` to decimal.
3. Does a filename ending in `.txt` prove it is valid UTF-8?
4. Is a logical file length necessarily its allocated disk usage?
5. What does a byte offset of 0 identify in a nonempty regular file?
6. Does read-only access to content automatically authorize a later write?

**Key:** 1. 8. 2. `4 × 16 + 1 = 65`. 3. No; verify the bytes and applicable encoding. 4. No. 5. Its first byte position. 6. No. Correct all six before starting; this is a supplementary recall gate, not a replacement for the module entry diagnostic.

### 2.2 Learning objectives

After studying this lesson, independently:

- Distinguish stored bytes, code points, user-perceived characters, displayed glyphs and file formats.
- Draw the encoding, decoding and binary parsing mechanisms.
- Explain ASCII compatibility, UTF-8 variable length and UTF-16 byte-order awareness.
- Identify valid UTF-8 byte examples, recognize an invalid sequence, and count exact bytes under a stated encoding.
- Distinguish LF, CR and CRLF, and calculate the effects of line endings and a UTF-8 BOM.
- Explain why visually equivalent text can have different bytes and digests, including composed and decomposed representations.
- Decode Case G notes, recognize its custom binary signature, and reconcile supplied CSV and note lengths with the manifest.
- Use a safe read-only inspection route or clearly labeled supplied evidence; preserve original bytes.

### 2.3 Study order and depth

Recall → draw the mechanism → learn byte notation → work the required 4/5/8-byte examples → analyze Case G → inspect or use the supplied case → solve independent exercises → review and retest. Record your own explanation and one diagram in [learning-notes.md](learning-notes.md).

M = independently master; A = explain at awareness level; D = defer implementation. All required calculations, interpretation and safety checks are M. Unicode normalization internals, grapheme segmentation and UTF-16 details are A; writing decoders, language encoding APIs, version-control configuration, parser development and signal processing are D.

## 3. Bytes, text and binary representation

### 3.1 The common storage abstraction

A byte is a group of eight bits. A regular file with logical length 5 B exposes five byte positions numbered 0 through 4. Each byte can have a value from 0 to 255, displayed conveniently as two hexadecimal digits from `00` to `FF`. The meaning of a byte depends on an interpretation contract.

| Term | Meaning | Example |
|---|---|---|
| Bit (b) | One binary digit | `1` |
| Byte (B) | Eight bits | `01000001` |
| Hexadecimal | Base-16 representation, using 0–9 and A–F | `41` represents decimal 65 |
| Encoding | Rules mapping text representations to bytes, and back for valid input | UTF-8 |
| Code point | Number in the Unicode code space | U+00E9 |
| Unicode scalar value | Code point excluding the surrogate range U+D800–U+DFFF | U+00E9 |
| User-perceived character | A textual unit a reader may perceive as one character; may consist of multiple code points | `é` represented by `e` plus combining acute accent |
| Glyph | Visual shape produced by text rendering | A font's drawing of `A` |
| Format | Agreement defining the structure and interpretation of data | CSV, PNG |
| Parser | Component interpreting data according to format rules | A component that recognizes CSV fields |
| Logical length | Number of bytes in the regular file | 9 B |

`0x41`, hex `41` and decimal `65` are different representations of the same byte value. Writing the two printed symbols `4` and `1` into a UTF-8 text file produces **two** bytes `34 31`, not the single byte `41`. Spaces in a hex dump are normally separators used for display, not actual bytes.

### 3.2 Text files versus binary files

| Aspect | Text-oriented file | Binary-oriented file |
|---|---|---|
| Storage | Bytes | Bytes |
| Interpretation | Decode using a specified character encoding; additional format rules may apply | Interpret according to byte-level format, including fields, lengths and possibly compression |
| Typical examples | Plain notes, CSV, JSON, YAML, source code | PNG, PCM WAV container, compressed archive |
| Human readability | Often readable in a compatible editor, but may contain control characters | Not necessarily directly readable as text; may contain text fields |
| Correctness checks | Encoding validity, then syntax/structure/meaning as needed | Signature and format checks, field consistency, decoding and semantic checks as appropriate |
| Safe inspection | Plain-text viewer for known trusted small files | Known byte listing or approved format-specific viewer; do not resave as text |

This is an engineering distinction based on intended interpretation, not two different physical storage media. Text files are binary data in the broad sense that all bytes are made of bits. A binary format can include ASCII strings. A short binary field may also happen to be valid UTF-8. Conversely, a valid text file encoded in UTF-16 may contain zero bytes. Neither a zero byte nor a decoding result alone provides a universal classifier.

Plain text uses an encoding and does not require a universal rich-document layout or structured record grammar. An application can still impose conventions on it (e.g. one event per line). CSV, JSON and YAML are text-based structured formats: decoding characters is a necessary step for interpreting them, but not sufficient to establish their structure or meaning. Lesson 10 covers those format contracts.

### 3.3 Original roadmap mechanism (conceptual model)

```text
Text meaning -> code points -> encoding -> bytes -> file
file bytes -> specified decoder -> code points -> display
binary bytes -> format parser (header/fields) -> structured meaning
```

Each arrow indicates a representation change or interpretation step, not a claim that the storage device understands characters. Text meaning may involve language and application context beyond code points. Rendering converts decoded text to glyphs; it may hide line terminators, shape several code points together, or use different fonts. Format parsing may follow decoding for structured text. Binary format parsers also may decode text fields as part of their work.

## 4. Character encoding fundamentals

### 4.1 ASCII and Unicode are not the same as UTF-8

ASCII defines 128 character/control values (0–127), representable by seven bits. UTF-8 stores the corresponding Unicode scalar values U+0000 through U+007F in one byte each. Many early text examples therefore use the same bytes under both conventions. ASCII alone cannot represent `é` or Bengali letters.

Unicode supplies a common code space and character properties; code points are written `U+` followed by hexadecimal digits. UTF-8 is one encoding of Unicode scalar values, not a second alphabet. UTF-16 and UTF-32 are other Unicode encoding forms. The surrogate code points are not scalar values and cannot be encoded as valid UTF-8. Not every code point corresponds to an assigned, visible standalone character.

| Text or control | Code point | UTF-8 bytes (hex) | Byte count |
|---|---|---|---:|
| `A` | U+0041 | `41` | 1 |
| space | U+0020 | `20` | 1 |
| `é` | U+00E9 | `C3 A9` | 2 |
| `ব` | U+09AC | `E0 A6 AC` | 3 |
| `€` | U+20AC | `E2 82 AC` | 3 |
| `🙂` | U+1F642 | `F0 9F 99 82` | 4 |
| LF | U+000A | `0A` | 1 |
| CR | U+000D | `0D` | 1 |

Do not confuse the code point U+00E9 with a single stored byte `E9` under UTF-8. That one-byte representation is possible in some other encodings, such as ISO-8859-1, but is not the UTF-8 encoding of `é`.

### 4.2 Why UTF-8 uses one to four bytes

UTF-8 uses leading-bit patterns to indicate the sequence length and continuation bytes. The patterns below show intuition, not a full validation algorithm. `x` stands for a payload bit; leading fixed bits identify the byte's role.

| Scalar-value range (hex) | Byte count | Structural bit pattern |
|---|---:|---|
| U+0000–U+007F | 1 | `0xxxxxxx` |
| U+0080–U+07FF | 2 | `110xxxxx 10xxxxxx` |
| U+0800–U+FFFF excluding surrogates | 3 | `1110xxxx 10xxxxxx 10xxxxxx` |
| U+10000–U+10FFFF | 4 | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

Valid encodings also require shortest-form encoding, scalar-value limits and appropriate continuation bytes; the patterns alone would allow invalid values. For example, `FF` is never a valid UTF-8 byte, `80` cannot start a UTF-8 character, and the sequence `C3 28` is invalid because `28` is not a continuation byte. The bytes `C3 A9` are valid together. If only `C3` is present at the end of a file, the sequence is incomplete.

**Worked derivation at foundational depth:** U+00E9 = `233` in decimal = `11101001` in binary. For a two-byte UTF-8 encoding, pad the payload to 11 bits: `00011101001`. Split into five and six bits: `00011` and `101001`. Prefix with `110` and `10`: `11000011 10101001` = `C3 A9`. The encoded length is two bytes (16 stored bits). These framing bits are not additional characters. You need not implement a general encoder in this module.

### 4.3 UTF-16 and byte order (A)

In UTF-16, a Unicode scalar value is represented by one or two 16-bit code units. When serialized as bytes, the order of the two bytes in each code unit matters. For `A`, a UTF-16 little-endian representation without BOM is `41 00`; big-endian is `00 41`. Both can encode the same meaning. UTF-8 uses ordered byte sequences directly and does not require choosing little- or big-endian byte order. Do not reverse the bytes of a multibyte UTF-8 character.

### 4.4 Decoder failures and misleading display

A decoder uses an assumed encoding to transform bytes into text. If the encoding is wrong, it may reject the input, display incorrect characters (mojibake), or insert a replacement character (commonly U+FFFD). Some applications skip invalid bytes depending on their error policy. A successful decode is not proof that the intended encoding was selected; different encodings can accept the same bytes and produce different results.

Example: UTF-8 `C3 A9` represents `é`. Interpreting those two bytes using ISO-8859-1 instead yields U+00C3 and U+00A9 (`Ã` and `©`), typically displayed as `Ã©`. If those mistaken characters are then saved in UTF-8, the resulting bytes become `C3 83 C2 A9`, not the original `C3 A9`. An editor could similarly save U+FFFD in place of invalid input, destroying the original byte information. Never resave unknown binary or damaged text to see whether it becomes readable. Preserve the original and establish the intended encoding first.

## 5. Code points, visible text and normalization awareness

A Unicode code point is not necessarily one displayed glyph or one user-perceived character. Consider two valid encodings for visually similar `é`:

| Representation | Code points | UTF-8 bytes | Bytes |
|---|---|---|---:|
| Composed | U+00E9 | `C3 A9` | 2 |
| Decomposed | U+0065 U+0301 | `65 CC 81` | 3 |

The second representation contains `e` plus a combining acute accent. A suitable renderer may make these representations look the same. The number of code points differs (1 versus 2), so the byte strings differ even though a user may perceive one character in both cases.

Normalization is a family of Unicode transformations that can standardize equivalent representations under a chosen normalization form. It is useful for some search, comparison and naming workflows. It is not universally appropriate: normalizing a source dataset changes its exact bytes in some cases and can break a byte-fidelity contract. Do not apply normalization to original fixtures. A later engineering system can define and record a deliberate transformation, preserve the input, and validate the output. Detailed normalization algorithms and grapheme segmentation are deferred.

A byte-wise hash operates on bytes, not on perceived characters. Distinct byte sequences may theoretically collide in a finite digest space; for these supplied examples SHA-256 produces different digests. Lesson 15 develops integrity and authenticity; a hash here is only a preview of byte-comparison consequences.

## 6. Line endings and byte order marks

### 6.1 What is a line ending?

Text editors present lines by interpreting characters or character sequences as line boundaries. In the module's UTF-8 profile, LF (line feed), CR (carriage return) and CRLF (CR followed by LF) have the following representations:

| Convention | Code points | UTF-8 bytes | Bytes per terminator |
|---|---|---|---:|
| LF | U+000A | `0A` | 1 |
| CR | U+000D | `0D` | 1 |
| CRLF | U+000D U+000A | `0D 0A` | 2 |

Unix-like text commonly uses LF. Many Windows text tools use CRLF; modern tools may support both. CR by itself is a historical convention in some formats. These are conventions rather than universal operating system restrictions. A single file may contain mixed terminators or lack a final terminator, and a format may impose a particular requirement. Do not infer stored newline bytes merely from OS, extension or appearance. A wrapped display line is not necessarily a stored newline.

In educational text notation `\n` denotes LF and `\r` denotes CR. These are not two literal characters stored in the example. A literal backslash followed by the letter `n` would be `5C 6E` in UTF-8.

```text
Same visible line(s) in an editor (illustrative)
LF file:     41 C3 A9 0A        -> Aé + line boundary
CRLF file:   41 C3 A9 0D 0A     -> Aé + line boundary
             |-----| |---|
             content  terminator bytes (one or two)
```

An editor might translate line endings during save, display an end-of-line indicator, or hide the distinction. Some text I/O libraries translate newlines during read and/or write; a logical text stream is not always the raw byte sequence. In binary I/O, such translations are generally absent for ordinary file streams. Actual APIs and modes differ (see Lesson 07); programming them is outside this lesson.

### 6.2 BOM — byte order mark

A BOM is a leading encoded U+FEFF used in some Unicode representations as a signature and, for appropriate encodings, a byte-order indicator. The UTF-8 BOM is `EF BB BF` (3 B); it is not needed to choose byte order in UTF-8. Some UTF-8 readers accept and remove it at the beginning, others treat it as part of the decoded input or reject it according to their format contract. The bytes still contribute to logical file size and byte-wise hashes. An occurrence of U+FEFF elsewhere in a file is not automatically a leading BOM.

For UTF-16, examples of serialized BOM bytes are `FF FE` for little-endian and `FE FF` for big-endian. The meaning depends on the encoding context; do not blindly strip a prefix from arbitrary binary data. A BOM is not a general-purpose magic identifier or proof of valid content. In the module all canonical text fixtures use UTF-8 without BOM. For interoperable JSON exchanged across systems, RFC 8259 specifies UTF-8 and forbids generators from adding a BOM to network-transmitted JSON; parsers may ignore one rather than error. Lesson 10 covers the module's stricter format profile.

### 6.3 Compatibility and reproducibility

- A parser with a restricted newline contract can reject otherwise readable text.
- A version-control diff may report widespread changes after newline conversion even if visible text is unchanged. Some version-control configurations transform line endings between a repository and working copy; compare the exact representation required by the artifact contract.
- An exact-byte checksum or hash includes newline and BOM bytes, even when a viewer does not show them.
- Input normalization can improve interoperability when intentionally specified, but an implicit editor conversion can invalidate a manifest. Keep originals and derived data separate.

## 7. Mathematical foundations and mandatory worked examples

### 7.1 Formula card

Use B for bytes, b for bits. 1 B = 8 b; 1 KiB = 1024 B; 1 MiB = 1024² B. Here `n` is the number of scalar values excluding separately counted line endings and BOM, `l_i` is the UTF-8 encoded byte length of scalar value `i`, `L` is the number of LF-only terminators, `R` the number of CR-only terminators, `P` the number of CRLF pairs, and `H` the leading BOM length in bytes (0 or 3 for UTF-8).

```text
S = sum(l_i for i = 1..n) + L + R + 2P + H
Bits = 8S
KiB = S / 1024
```

`S` is the logical byte size of the exact serialized file. If the character sequence already includes CR and LF, count their encoded lengths in the sum and do **not** add the terminator terms again. A BOM is counted separately only when not already included in the sum. The formula assumes valid UTF-8 text, no additional format bytes except those explicitly counted, and no other encoding or transformation. Empty text without BOM occupies 0 B; a file containing only a UTF-8 BOM occupies 3 B, but whether it is valid content is format-dependent. Logical size does not establish allocation or physical usage.

When `k` LF-only terminators are each replaced by CRLF, with all other bytes unchanged, `S_new = S_old + k`. When all `k` CRLF pairs are replaced by LF, `S_new = S_old - k`. These formulas do not assume every visual line has a stored terminator. Do not blindly count all LF bytes in arbitrary binary or mixed text as replaceable LF-only terminators.

### 7.2 Required example: `Aé` and LF, CRLF, BOM

**Assumptions (S):** composed U+00E9, UTF-8, one explicit terminating newline, no other bytes unless stated.

| Part | Code point | UTF-8 hex | Length |
|---|---|---|---:|
| A | U+0041 | `41` | 1 B |
| é | U+00E9 | `C3 A9` | 2 B |
| LF | U+000A | `0A` | 1 B |

1. LF-only: `Aé\n` → `41 C3 A9 0A`. Length `1+2+1 = 4 B` = 32 bits; 3 code points including LF.
2. CRLF: `Aé\r\n` → `41 C3 A9 0D 0A`. Length `1+2+2 = 5 B` = 40 bits; 4 code points including CR and LF.
3. CRLF with leading UTF-8 BOM: `EF BB BF 41 C3 A9 0D 0A`. Length `3+1+2+2 = 8 B` = 64 bits. If counted as the decoded scalar sequence including the leading U+FEFF there are five code points; a BOM-aware reader may consume the leading marker instead of returning it as text. The payload text still has four code points with CR/LF.

All three may show the same visible letters in a compatible viewer. They have different byte strings. Reproduce these calculations from the byte sequences without relying on a word processor's character counter.

### 7.3 Multilingual calculation

For `Aব🙂\n` under UTF-8 without BOM, use `41 E0 A6 AC F0 9F 99 82 0A`. Length = `1 + 3 + 4 + 1 = 9 B`; 4 code points including LF. With CRLF and BOM, add 1 B for CR and 3 B for BOM, giving 13 B. Different fonts may render the examples differently; this calculation is about code points and bytes, not glyph appearance.

### 7.4 Multiple lines and final terminator

Consider `A\né\nB` (no final LF): content lengths `1+2+1=4 B`; two LF terminators = 2 B; total 6 B. With both terminators converted to CRLF, size = 8 B. Adding one final CRLF increases it to 10 B. Adding a BOM increases it to 13 B. The count of visible nonempty lines is three, but the original example has only two stored terminators. Use the byte contract rather than multiplying visible line count automatically.

## 8. Case G exact-byte reasoning and canonical fixture reference

All figures in this section are supplied synthetic data (S) or calculated expectations (C), not your machine's observations (O). The organized dataset is the one defined by the roadmap, not an additional curriculum file tree. Do not alter the original fixtures.

### 8.1 Required note: `docs/notes.txt`

The exact Case G note is `G: café\n` (composed `é`, UTF-8, no BOM). Trace its byte positions from zero:

| Offset (decimal) | Hex byte | Interpretation |
|---:|---|---|
| 0 | `47` | G |
| 1 | `3A` | colon |
| 2 | `20` | space |
| 3 | `63` | c |
| 4 | `61` | a |
| 5 | `66` | f |
| 6 | `C3` | first byte of é |
| 7 | `A9` | continuation byte of é |
| 8 | `0A` | LF |

Exact sequence: `47 3A 20 63 61 66 C3 A9 0A`. Six ASCII bytes before `é`, two bytes for `é`, one for LF = **9 B**. There are eight code points including LF. The final LF is at offset 8; the position immediately after the final byte is 9 (EOF in this simple regular-file model).

Paper mutation only: replace LF by CRLF to predict `47 3A 20 63 61 66 C3 A9 0D 0A` = **10 B**. Original content remains untouched. A real controlled mutation is reserved for the appropriate later lab and performed only on its disposable copy. Adding a UTF-8 BOM to the LF variant would produce 12 B; adding it to the CRLF variant would produce 13 B.

### 8.2 Required custom binary example: `data/signature.bin`

Exact supplied bytes: `00 FF 10 80 47` = 5 B. `FF` is invalid anywhere in well-formed UTF-8; `80` is also not a valid starting byte. The complete sequence cannot be decoded as valid UTF-8. The leading four bytes form a custom educational prefix, not a registered file signature, and the final byte encodes the ASCII case letter `G`. This does not make the whole object a text file. A valid format may contain fields that resemble character encodings. Do not open and resave this binary fixture in a text editor. Use the supplied byte sequence for reasoning.

### 8.3 CSV line-ending ledger (preview of Lesson 10)

Case G `data/records.csv` contains the following three records, each with a terminating CRLF, including the last. The code block displays text; it is **not** a guarantee of the Markdown viewer's own newline bytes.

```text
id,label,count
g01,"red,blue",3
g02,cafe,5
```

All content characters here are ASCII. The header occupies 14 B, the first data record 16 B, and the second data record 10 B. For the first record, count `g01` (3 B), comma (1 B), quoted label `"red,blue"` (10 B), comma (1 B), digit (1 B): `3+1+10+1+1 = 16 B`. Three CRLF pairs add 6 B, so the total is `14+16+10+6 = 46 B`. Delimiters and quotes are part of the stored bytes and must be counted. For a hypothetical LF-only variant with all three terminators retained, `46-3 = 43 B`. Neither conversion nor actual CSV validation is required in this lesson. The canonical profile requires CRLF and the provided exact bytes; Lesson 10 explains the quoting rules.

### 8.4 Reference manifest subset (S/C)

| Relative path from `dataset/` | Logical size | SHA-256 (canonical exact bytes) |
|---|---:|---|
| `data/records.csv` | 46 B | `6f3e3a4cc5a0ddcb5c13cd9c750bff74c39379f18b77da1a07d6b4d2dcb4ac62` |
| `data/signature.bin` | 5 B | `55dac8f61b77db2a7a173a21f64e21f65029cfbabbe89c61fc0dc23d1be77fd4` |
| `docs/notes.txt` | 9 B | `6c8299228b226a5de4a96cb55ec1401f7cce58cb409a024cc4158dd11c6c8868` |

These are the original Case G manifest values; compare the path spelling exactly. The roadmap's complete manifest remains the authoritative reference. A matching size is not proof of byte equality. If you have not computed a digest on your own fixture, do not label the reference hash as your observation. If a noncanonical manually created sample differs, label it noncanonical rather than editing the reference to match. Use the actual verification procedure later in Lesson 15 and the guided lab. For the LF/CRLF note pair, the expected SHA-256 values differ; visual similarity is insufficient to pass a canonical-byte check.

## 9. Safe practical activities and evidence worksheet

### 9.1 Preflight and permitted scope

Follow the module [README.md](README.md) and roadmap safety contract. Paper is a fully valid route for this lesson's byte reasoning. The optional live inspection uses only already available, known, tiny, trusted synthetic fixtures; do not create the organized dataset prematurely if it is not yet available. Select a private local non-synced sandbox with an ordinary account, verify its location and expected object types, ensure at least 128 MiB free, and avoid links, junctions, network/shared paths, production or system directories and existing project roots. No root/admin, installations, permission changes, unknown executables or scripts, archive extraction, automatic newline conversion, crash tests, or recursive deletion. Keep the module's limits (each fixture ≤1 MiB, total dataset ≤4 MiB, workspace ≤32 MiB and at most 100 created files; one small foreground operation at a time, stop if it exceeds 30 seconds). No new files are required for this lesson. If tools, safe path or permissions are uncertain, stop and use supplied data. Do not upload files to an online validator.

### 9.2 Paper laboratory (required)

1. Redraw the original three-line encoding/decoding/parser diagram; label the application and stored bytes.
2. Write the hexadecimal bytes for `Aé` with LF, CRLF and CRLF+BOM. Count code points and bytes separately; explain the BOM convention used for counting.
3. Reconstruct the Case G note from its nine supplied bytes. Check offsets and calculate the ten-byte CRLF variant without altering the note.
4. Analyze the binary prefix and explain why strict UTF-8 decoding fails.
5. Reconstruct the CSV byte ledger, including all quotes, separators and final CRLF. Compare exact logical sizes to the supplied manifest.
6. Independently compare the composed/decomposed `é` example and predict why a digest differs. Record no actual observed digest unless separately computed later.

### 9.3 Optional read-only observation (choose one GUI route)

Only if a mentor-provided or previously generated safe Case G sandbox is available, use the file manager to identify the exact `dataset/docs/notes.txt` and `dataset/data/records.csv` paths. In Windows use File Explorer Properties, on macOS Finder Get Info, and on Linux the file manager Properties panel. Record logical size in exact bytes if available; do not use allocated size or rounded KB as if it were exact bytes. Use a trusted local plain-text viewer or existing editor in read-only/view mode, with no automatic saving; explicitly choose plain-text handling for the CSV, not spreadsheet evaluation. Inspect encoding and newline indicators if already available. Do not switch encoding, normalize, use Save/Save As, or edit the originals; close without changes. Do not open `signature.bin` in a text editor. If the viewer cannot establish exact bytes, note that limitation. A status bar can reflect a decoder's assumption rather than proof of on-disk encoding. If the viewer hides newlines, record U rather than guessing. Read-only content inspection may still affect access-time metadata. The tool-specific fields are optional; paper evidence is sufficient for this lesson. Core live hash and restore evidence in later module work remains essential.

### 9.4 Evidence classification and worksheet

S = supplied synthetic input; C = calculated expectation; D = documented fact; O = actual learner observation; I = inference; U = unknown/unavailable. V = author verification, not learner observation. Use a consistent time zone if recording timestamps. Sanitize real paths, usernames, device information and other private details. Do not invent missing fields.

| Alias | Check | S/C expectation | Your O value or U | Method / assumption | Discrepancy and next check |
|---|---|---|---|---|---|
| G-note | Exact size | 9 B | ___ | UTF-8 no BOM, composed `é`, LF | ___ |
| G-note | Newline indicator | LF (S) | ___ | Viewer may translate/hide it | ___ |
| G-note | Encoding indicator | UTF-8 (S) | ___ | Indicator is not conformance proof | ___ |
| G-csv | Exact size | 46 B | ___ | 3 terminating CRLF pairs, ASCII content | ___ |
| G-csv | Newline indicator | CRLF (S) | ___ | Plain-text viewer only | ___ |
| G-bin | Byte interpretation | `00 FF 10 80 47` (S) | U unless independently established safely | supplied bytes, no text save | ___ |
| G-note-variant | Paper CRLF prediction | 10 B (C) | Not observed | paper transformation only | ___ |

If the supplied case route is used, label all supplied/calculated entries S/C and leave observation fields U or not performed. If your actual sample does not match the reference, record the discrepancy and stop rather than "fixing" originals. Possible hypotheses include encoding, BOM, newline policy, Unicode composition, wrong file, or manual fixture construction. A size discrepancy alone does not identify which hypothesis is correct; seek appropriate evidence later. Keep a note of method, assumptions, platform and tool version if accessible. No cleanup beyond closing viewers without changes; do not delete any dataset or evidence.

## 10. Engineering applications and trade-offs

| Engineering context | Relevant reasoning |
|---|---|
| Software and backend engineering | Specify input/output encodings and error handling; distinguish byte offsets from decoded character positions. |
| Data engineering and architecture | Ingestion contracts need encoding, dialect and schema; reject malformed input or record explicitly approved transformations. |
| DevOps, SRE and platform engineering | Log collection, configuration, build pipelines and cross-platform checkouts must account for newline/encoding differences. |
| Distributed systems | Independent components must agree on serialization and encoding; successful transfer does not establish semantic correctness. |
| ML and deep learning | Dataset identity and reproducible training depend on known byte representations; character count is not token count. |
| MLOps and AI infrastructure | Artifact inventories and digest validation must preserve exact bytes; large-scale normalization may add I/O and compute overhead. |
| Generative and agentic AI | Documents and tool payloads need explicit decoding and validation; do not treat arbitrary embedded content as trusted instructions. |
| Multimodal AI | Image/audio/video bytes require format-specific interpretation; text decoding is not media decoding (Lesson 11). |

Text formats often improve inspectability, debugging and cross-language exchange. UTF-8 is efficient for ASCII-heavy text and widely interoperable, but different characters consume different byte counts. UTF-16 may occupy less space for some text and more for other text; compare actual content and format requirements rather than asserting universal savings. Binary formats can be more compact or better suited to numeric and multimedia data; they may need specialized tools and have version/compatibility constraints. A binary format is not automatically compressed, encrypted, unsafe or unreadable. Similarly text is not automatically safer, smaller, correct or suitable for a specific workload. Engineering decisions balance compatibility, byte fidelity, human readability, parsing cost, storage, security and operational requirements. This lesson does not benchmark any implementation.

## 11. Common misconceptions and diagnostic reasoning

| Misconception | Correction |
|---|---|
| One character always equals one byte. | Count bytes under a stated encoding; visible characters may have multiple code points. |
| UTF-8 and Unicode are synonyms. | Unicode defines the code space/properties; UTF-8 encodes scalar values into bytes. |
| `C3 A9` is two characters in UTF-8. | It is one valid two-byte scalar-value encoding. |
| UTF-8 uses little-endian and big-endian versions. | It has an ordered sequence of bytes, without a byte-order choice like serialized UTF-16. |
| A successful text decode proves the file format. | Encoding and format interpretation are separate checks. |
| Every Windows file has CRLF; every Linux file LF. | Conventions differ by format, tool and configuration; inspect actual bytes or record uncertainty. |
| The editor's displayed line count gives the number of terminators. | Last line may have no terminator; wrapping and mixed endings may obscure counts. |
| BOM bytes do not occupy storage. | BOM is part of the stored byte sequence when present. |
| Equal size proves exact content identity. | Different byte strings may have the same length; compare bytes or appropriate trusted digests. |
| Same display proves equal bytes. | Newline, BOM, encoding and normalization may differ. |
| Re-saving a binary file as text makes it a text version of the original. | Wrong decoding and saving may destroy byte information; do not do this. |
| A data mismatch means the baseline should be updated. | Preserve the reference; diagnose and document the discrepancy. |

**Diagnostic sequence (paper example):** An expected 9 B note appears as 10 B while the editor displays the same words. Check the intended path and canonical case first. Compare logical size, expected encoding, newline policy and BOM under the supplied contract. A CRLF variant is a plausible hypothesis, not an established observation. A different Unicode representation could also add one byte. Establish exact bytes by a later safe verification method; never alter the baseline to make a check pass.

## 12. Independent exercises (closed notes)

Use a calculator if necessary. All examples are paper-based; do not modify files or execute code to solve them. State assumptions, label predictions C, and consult the key only after attempting each task.

1. Define byte, code point, encoding, glyph and format. Draw text encoding/decoding and binary parsing.
2. Explain ASCII and UTF-8 compatibility; explain why Unicode code points are not identical to serialized bytes.
3. Given `41 C3 A9 0A`, decode the text, count bytes and code points, and identify the terminating byte.
4. Convert the example in Q3 to CRLF, then add a UTF-8 BOM. Write exact byte sequences, lengths and bits.
5. Derive the two-byte UTF-8 encoding of U+00E9 using the supplied payload-bit pattern. Explain why arbitrary matching prefixes are not sufficient for complete validation.
6. Compare `C3 A9` and `65 CC 81` under UTF-8. Count bytes and code points and explain possible rendering equality.
7. Decode `41 E0 A6 AC F0 9F 99 82 0A` using the table. Compute the size after CRLF conversion and BOM addition.
8. A UTF-8 file has 200 content bytes excluding line terminators and BOM, 12 LF-only terminators and no BOM. Determine original size, size with all 12 replaced by CRLF, and size after also adding a BOM.
9. For `A\né\nB`, compute bytes with LF, with CRLF, and with an additional final CRLF. Explain why three visible lines do not imply three original terminators.
10. Classify `FF`, `80`, `C3`, `C3 28`, and `C3 A9` as valid or invalid complete UTF-8 sequences. Explain the failure reason in each invalid case.
11. Explain why `00` in a file is not a universal test for binary format and why successful UTF-8 decoding is not proof of a text-oriented format.
12. Explain how `C3 A9` can become `C3 83 C2 A9` after mistaken decoding and saving. Explain what should happen if a trusted reader reports a decoding error.
13. Reproduce Case G note hex and offsets, calculate logical size and CRLF variant length. Explain why 9 B is not a measurement of physical allocation.
14. Interpret the Case G custom signature `00 FF 10 80 47`. Identify invalid UTF-8 byte and final case marker. Explain safe inspection limitations.
15. Recount Case G CSV header, both records and three CRLF pairs. Compute canonical total and hypothetical LF-only length. Do not treat the displayed code block as physical bytes.
16. A valid text file has 1024 logical bytes, no BOM, and exactly 20 LF-only terminators. Add CR before each terminator and a UTF-8 BOM. Calculate new B and KiB (round to six decimals). Is its allocated size known?
17. Explain why two equal-length, identically displayed notes might fail a byte-integrity check. Give a concrete pair using different encodings or byte representations and a safe diagnostic plan. Explain why an unkeyed matching hash alone would not prove authenticity.
18. Complete the paper lab and worksheet. Identify at least two U fields or limitations if applicable, distinguish S/C/O, explain why no original should be saved, and propose a fresh retest for one error you made.

## 13. Answer key and remediation

1. Byte = 8 bits; code point = Unicode numerical value; encoding = rule translating text representation and bytes; glyph = rendered shape; format = structural/interpretive agreement. Draw the three roadmap flows. The device stores bytes, not textual meaning.
2. ASCII values 0–127 use identical single bytes in UTF-8. Unicode supplies code points and associated properties, whereas UTF-8 supplies byte representations of scalar values. Non-ASCII values may require multiple bytes.
3. `Aé` plus LF; four bytes, three code points including LF; `0A` terminator.
4. `41 C3 A9 0D 0A`: 5 B = 40 b. `EF BB BF 41 C3 A9 0D 0A`: 8 B = 64 b. BOM contributes three bytes.
5. U+00E9 decimal 233; padded payload `00011101001` splits `00011`/`101001`. Prefix yields `11000011 10101001` = `C3 A9`. Valid scalar range, shortest-form rule and continuation restrictions also apply.
6. Composed 2 B, 1 code point; decomposed 3 B, 2 code points. A renderer may show the same perceived character; bytes differ. No normalization of originals.
7. `Aব🙂` plus LF; 9 B. CRLF conversion adds 1 B; BOM adds 3 B; 13 B.
8. `200+12=212 B`; `200+24=224 B`; `224+3=227 B`.
9. Content 4 B, two LF → 6 B; two CRLF → 8 B; additional final CRLF → 10 B. Final original line lacks terminator.
10. `FF` invalid anywhere; `80` invalid as standalone continuation; `C3` incomplete; `C3 28` invalid continuation; `C3 A9` valid (`é`).
11. U+0000 is encodable as `00` in UTF-8; UTF-16 commonly contains zero bytes. A binary field can happen to consist of valid UTF-8 bytes. Format contract and validation are separate.
12. Wrong ISO-8859-1 decoding produces U+00C3/U+00A9; UTF-8 re-encoding produces `C3 83 C2 A9`. Stop on error, preserve input, identify expected encoding and error policy. Never save an unknown binary file as text.
13. `47 3A 20 63 61 66 C3 A9 0A`; offsets 0–8; 9 B. Replace final LF on paper by `0D 0A` → 10 B. Allocation can include block slack, metadata, storage sharing and other effects.
14. `FF` invalid UTF-8; `80` cannot stand alone; `47` is G. Custom educational signature, not a registered format. Use supplied bytes; no resaving or unsafe execution.
15. `14+16+10+3×2=46 B`; LF-only `14+16+10+3=43 B`. Quotes and commas are counted; final terminator present by contract.
16. `1024+20+3=1047 B`; `1047/1024=1.0224609375 KiB` → 1.022461 KiB. Actual allocated size unknown.
17. An equal-length example is `é` without BOM under UTF-8 (`C3 A9`) and under UTF-16LE without BOM (`E9 00`), both 2 B and rendered as `é` with the correct decoder. Compare intended path, encoding and exact bytes against trusted reference; keep originals. Unkeyed hash comparison does not identify the author or establish a trustworthy reference. Hash collisions are theoretically possible.
18. All paper results must be S/C, unavailable live fields U, actual observed values O only when actually established. Explain read-only scope and discrepancy method; retest a different encoding/newline case without consulting prior answers. Do not claim a live verification that was not done.

**Remediation:** If Q1–5 or Q10–12 fail, return to the representation diagram, trace byte and code-point tables, and work two fresh byte examples. If Q6–9 or Q16–17 fail, construct an explicit byte ledger and check each counted component exactly once. If Q13–15 fail, compare with supplied manifest and redo the calculation without copying expected totals. If Q18 fails, fix the evidence classification and safety checks; use paper if tools are unavailable. Record initial error, correction and independent retest in learning notes; do not erase failed attempts.

## 14. Mastery and completion criteria

Use the module's 0/1/2 rubric: 0 = unable/incorrect; 1 = partial or assisted; 2 = independent and correct. All required competencies must reach 2. This is an instructional mastery gate, not certification.

| Required competency | Independent success condition | Score |
|---|---|---|
| Representation model | Draw and explain all three original flows; distinguish byte, code point, user-perceived character, glyph, encoding and format. | ___ |
| Required byte calculations | Correctly reproduce the 4/5/8 B examples, hex sequences and code-point counts under explicit BOM assumptions. | ___ |
| Canonical Case G | Decode notes, compute 9/10 B variants, explain `FF` in custom binary and verify CSV byte ledger. | ___ |
| UTF-8 and newline concepts | Explain variable length, invalid sequences, LF/CRLF, BOM, platform caveats and why decoder success is insufficient. | ___ |
| Byte identity | Explain composed/decomposed representation, visual similarity, digest differences in examples and limitations of matching hashes. | ___ |
| Practical safety and evidence | Complete paper lab and supplied or read-only observation worksheet with accurate S/C/D/O/I/U labels; preserve originals. | ___ |
| Engineering transfer | Explain an ingestion or reproducibility failure and a safe diagnostic sequence. | ___ |

- [ ] All required competencies score 2 without unresolved safety or evidence violations.
- [ ] All independent exercises checked; mistakes retained, corrected and retested with fresh examples.
- [ ] Notes include own mental model, diagram, assumptions, prediction, evidence, discrepancy, engineering transfer and retest score.
- [ ] Schedule formative questions 25–27 in [practice-questions.md](practice-questions.md); the module formative and summative gates remain unchanged.
- [ ] Revisit after 24 hours and one week; do not advance with unresolved core gaps.

A supplied-case route satisfies this lesson's paper-based reasoning gate, not the later module-wide live hash and restore gate. Never report learner mastery solely because this instructional file has been delivered.

## 15. Summary and next lesson

All ordinary file contents are bytes. Encodings turn Unicode scalar values into bytes and back; format rules assign additional meaning. UTF-8 uses one to four bytes per scalar value, so code-point count and user-perceived character count do not establish file size. LF, CRLF, BOM and Unicode composition affect exact bytes. The required `Aé` examples occupy 4, 5 and 8 B under their respective assumptions. Case G notes occupy 9 B with LF or 10 B with a hypothetical CRLF replacement; the custom 5 B binary fixture is not valid UTF-8. A visually unchanged text display is not proof of byte identity. Preserve source bytes and validate under a documented contract.

After mastery, proceed to [10-csv-json-yaml-and-plain-text-format-awareness.md](10-csv-json-yaml-and-plain-text-format-awareness.md). That lesson builds on decoding to teach structured format syntax and semantic validation. The later integrity mechanism is in [15-checksums-integrity-backups-and-restore-verification.md](15-checksums-integrity-backups-and-restore-verification.md). Practical and assessment handoffs remain [Labs/README.md](Labs/README.md), [Projects/README.md](Projects/README.md) and [module-review-and-mastery-check.md](module-review-and-mastery-check.md).
