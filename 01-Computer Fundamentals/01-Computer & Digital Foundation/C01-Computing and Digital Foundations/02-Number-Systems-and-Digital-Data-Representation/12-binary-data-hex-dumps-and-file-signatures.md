# 12 — Binary data, hex dumps and file signatures

**Version:** 1.0  
**Level:** Complete beginner — Stage 0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**File:** `12-binary-data-hex-dumps-and-file-signatures.md`

## 1. Introduction — reading bytes without guessing their meaning

A file is commonly exposed to software as a sequence of bytes. A text editor interprets those bytes using a character encoding, an image decoder interprets a particular image format, and a numerical application interprets fields according to its data contract. The bytes themselves do not tell you which interpretation is intended in every situation.

A **hexadecimal dump**, or **hex dump**, displays byte values in hexadecimal, often with their positions and a character preview. You can use it to inspect a small authorized data sample without executing the sample or asking an application to interpret it as an image or program. A hex dump is not itself the original binary file; it is a textual representation of selected contents. The display can be incomplete, grouped or transformed by tool options.

A **file signature**, sometimes called magic bytes, is a byte pattern a particular format specifies at a particular position. Comparing a signature is a useful first diagnostic, not a complete format validator or a security scan. A file named `example.png` might not contain PNG data. Equally, eight bytes that resemble a PNG signature do not establish that the remaining data forms a valid image.

This lesson combines the skills developed in lessons 01–11. You will locate bytes by offset, check field boundaries, reconstruct numerical and text values, compare signatures and write an evidence-based interpretation. The goal is not to memorize a catalogue of file types. The goal is to reason accurately from bytes and explicit metadata.

## 2. Learning objectives and scope

After completing this lesson independently, you should be able to:

- Distinguish raw binary data, a hexadecimal value, a textual hex listing and an optional character preview.
- Read offsets in the stated base and locate individual bytes across row boundaries.
- Calculate field boundaries and detect missing or truncated data before decoding.
- Interpret multibyte fields with explicit width, signedness, scale, encoding and byte order, as applicable.
- Decode selected UTF-8 fields without confusing their bytes with preview characters.
- Compare all eight bytes of a PNG signature at the specified datastream start, and explain why an embedded match or partial prefix is insufficient.
- Distinguish a filename extension, magic bytes, structural validity, integrity and safety.
- Inspect a tiny, authorized, locally created data-only file using read-only inspection, or record an honest paper-only fallback.
- Document given inputs, expected and actually observed results, independent checks, discrepancies and limitations.

**M — master now:** offset arithmetic, byte extraction, field boundaries, schema-driven interpretation, signature comparison and evidence integrity. **I — introductory now:** format-aware inspection, structural validation, file extensions and corruption triage. **D — deferred:** filesystem internals, image decoding, chunk checksums, cryptographic signatures and hashes, reverse engineering, malware analysis, memory acquisition and parser implementation. No programming, network capture, elevated permissions or paid software is required.

## 3. Prerequisites and readiness diagnostic

Review lessons 01–03 for binary/hex notation and width, 04 for digital units, 05–07 for integer representations and arithmetic, 08–09 for scaled integers and floating-point representations, 10 for UTF-8 and 11 for byte order. Module 01 introduced files, storage and safe handling of system information.

Attempt the diagnostic before opening the key.

| ID | Question |
|---|---|
| D1 | Convert hexadecimal `10` to decimal. |
| D2 | How many bytes and bits does `00 A7 FF` contain? |
| D3 | Convert `34` and `12` separately from hex to decimal. |
| D4 | Decode `34 12` as unsigned16 little-endian. |
| D5 | Decode `FF` as unsigned8 and as signed8 two's complement. |
| D6 | What does `C3 A9` encode under UTF-8? |
| D7 | Can an isolated `FF` be a well-formed UTF-8 byte sequence? |
| D8 | Explain why reading a byte does not reveal its intended type. |

**Readiness key:** D1 = 16. D2 = 3 bytes, 24 bits. D3 = 52 and 18. D4 = 52 + 18 × 256 = 4660. D5 = 255 and −1. D6 = U+00E9, é. D7 = no. D8 = interpretation depends on the contract (for example, the same bits can represent signed or unsigned numbers). Remediate any gap with a fresh example from the relevant lesson before proceeding. Record readiness and evidence in `learning-notes.md`. Do not mark it passed merely because the answer key is available.

## 4. Terminology and representation contracts

| Term | Meaning in this lesson |
|---|---|
| Byte | Eight bits in the formats studied here; displayed by two hex digits. |
| Raw byte sequence | Ordered byte values, independent of how they are displayed. |
| Offset | Distance from a declared starting position; here measured in bytes from zero. |
| Row offset | Offset of the first byte displayed in a dump row. |
| Column index | Zero-based position of a byte within that row. |
| Field | A specified region of bytes with a declared length and meaning. |
| Schema / contract | Rules that determine field positions, types and interpretation. |
| ASCII preview | An optional convenience display of some bytes as readable symbols. |
| Signature / magic bytes | A format-defined pattern at a specified position. |
| Datastream | An ordered sequence of bytes; it may be a complete file or part of one. |
| Truncation | Required bytes are absent from the available data. |
| Structural validity | The data satisfies the relevant format's structural requirements. |

Notation: `0x` indicates hexadecimal in a written value; `B` is byte; `bit` is bit. A written hex pair such as `0A` stands for a byte value of decimal 10. The `0x` marker and spaces are not extra stored bytes. We write offsets in hex unless otherwise stated, and use decimal counts for field lengths. `o` is a start offset measured in bytes, `w` is field width measured in bytes, and `L` is the available length in bytes. `B_i` denotes the byte at index `i` in a field. `BE` means big-endian and `LE` little-endian. Every diagram is a conceptual representation, not a measured memory layout.

## 5. Raw bytes versus the display of bytes

Start with one byte, `41`. Convert its hex digits to binary: `4` becomes `0100` and `1` becomes `0001`. The full byte is `01000001`. Interpreted as an unsigned number, it is 4 × 16 + 1 = 65. Under ASCII and UTF-8 it represents the letter `A`. The underlying byte is the same in both cases.

```text
                   raw byte
                   01000001
                        |
            displayed in hex: 41
                  /            \
       unsigned integer     ASCII / UTF-8
             65                  A
```

A text file containing the two literal characters `41`, saved as UTF-8 without a BOM or newline, instead contains `34 31`: ASCII/UTF-8 digit `4` followed by digit `1`. It is two bytes, not the single raw byte `41`. Likewise, copying `41 42` into a text editor does not automatically create the two raw bytes `41 42`.

| Representation | Exact bytes if saved as specified | Length |
|---|---|---:|
| Raw byte 0x41 | `41` | 1 B |
| UTF-8 text `A` | `41` | 1 B |
| UTF-8 text `41` | `34 31` | 2 B |
| UTF-8 text `41 42` | `34 31 20 34 32` | 5 B |

The text examples assume no BOM (byte order mark) and no line ending. An editor may add either. Never assume a saved file's contents based solely on what it displays. Preserve the raw byte listing for verification.

A byte may be zero or contain a pattern that has no printable ASCII representation. It is still data. Do not discard it, convert it into a space, or stop reading just because it is not printable.

## 6. Anatomy of a hexadecimal dump

The following is the roadmap's illustrative 20-byte record, here called lesson fixture H12 v1. It is synthetic, not an observed command output, authentic telemetry, or a valid PNG image. Its origin is offset zero.

```text
Offset    Hex bytes                                         ASCII preview
00000000  41 42 00 FF 34 12 C3 A9 89 50 4E 47 0D 0A 1A 0A   AB..4....PNG....
00000010  01 02 03 04                                       ....
```

Read the left column first. `00000000` represents offset 0. `00000010` is a hexadecimal label: 1 × 16 + 0 = 16 decimal, not 10 decimal. The first row contains 16 bytes and the last contains four. Therefore the complete supplied fixture has 16 + 4 = 20 bytes. Its last offset is 19 decimal (`0x13`), not 20.

A row need not contain 16 bytes in every tool. A partial final row contains only the bytes actually shown. The following expanded diagram annotates the first row of H12:

```text
Column (hex)    00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
Row 0x00 bytes  41 42 00 FF 34 12 C3 A9 89 50 4E 47 0D 0A 1A 0A
Row 0x10 bytes  01 02 03 04
```

The preview at the right of this example uses an illustrative policy: bytes from 0x20 to 0x7E display their corresponding printable ASCII characters, and other bytes display a dot. A genuine dot byte `2E` would also appear as a dot. Other tools use different policies or omit the preview. It is not a reliable decoder for UTF-8, not a replacement for the byte column, and not a source of additional bytes. For example, `C3 A9` appears as two dots here but is one Unicode scalar value under UTF-8. `FF` at offset 3 does not form valid UTF-8 by itself, so the complete fixture is not a well-formed UTF-8 text sequence.

## 7. Offset arithmetic and locating exact bytes

For a row whose first byte is at offset `r`, the byte at zero-based column `c` has offset `r + c`. Add numbers expressed in the same base (or convert both to decimal first). The spaces between bytes do not occupy offsets.

**Worked example 1 — first row:** find offset `0x05`. The row starts at zero and the column is 5. Count columns from zero: `41` is column 0, `42` is 1, `00` is 2, `FF` is 3, `34` is 4, and `12` is 5. The result is `12`.

**Worked example 2 — second row:** find offset `0x12`. Convert `0x12` to decimal: 1 × 16 + 2 = 18. The row begins at decimal 16; subtract 18 − 16 = 2. The third byte (column 2) is `03`. Conversely, `0x10 + 0x02 = 0x12`.

For this regular 16-byte-row display, you can divide a decimal offset by 16. The quotient tells you how many complete rows precede it, and the remainder gives its column. For offset 19: 19 = 16 × 1 + 3, so the byte is on row 1, column 3, value `04`. This shortcut applies only when the display begins at offset zero with consecutive, fixed-width rows and no skipped content.

| Offset hex | Offset decimal | Byte |
|---|---:|---|
| `00` | 0 | `41` |
| `03` | 3 | `FF` |
| `04` | 4 | `34` |
| `05` | 5 | `12` |
| `0A` | 10 | `4E` |
| `0F` | 15 | `0A` |
| `10` | 16 | `01` |
| `12` | 18 | `03` |
| `13` | 19 | `04` |

Verify by expanding the listing into a one-byte-per-index table or by counting from a known row boundary. Do not count the character preview, header, or offset digits as data. Some dump tools show offsets in octal or decimal by default. Always establish the base and the origin. A dump may represent a window into a larger file: offset zero relative to the displayed window need not be the beginning of the original file.

## 8. Field boundaries, lengths and truncation

A field beginning at offset `o` and having positive width `w` occupies offsets `o` through `o + w − 1` inclusive. The **exclusive end** is `o + w`: it is the first position after the field. For a complete contiguous record of length `L` starting at zero, a positive-width field is available exactly when its offset and width are nonnegative/positive respectively and:

```text
o >= 0, w > 0, o + w <= L
```

Equivalently, after establishing `0 <= o <= L`, require `w <= L − o`. This subtraction form is useful later in programming to avoid overflow in a fixed-width addition. We are calculating with exact mathematical integers here. The condition checks availability, not type validity, legal ranges or correct field content. An empty field, if the schema allows it, is a separate case with width zero. A non-contiguous or partial dump requires checking whether every required offset was actually supplied; the last visible offset alone cannot establish availability.

**Worked example 3 — complete field:** H12 has length 20 B. A two-byte field starts at decimal 4: end = 4 + 2 = 6; occupied offsets 4 and 5; 6 ≤ 20, so both are available. Extract `34 12`.

**Worked example 4 — cross-row field:** a three-byte field starts at `0x0F` = 15. End = 15 + 3 = 18. It covers `0F`, `10` and `11`, whose values are `0A 01 02`. A row break does not terminate a field.

**Worked example 5 — truncated field:** a four-byte field starts at `0x12` = 18. End = 18 + 4 = 22; 22 > 20, so only two required bytes (`03 04`) are available and two are absent. Do not append zero bytes or infer values. Mark the field unavailable under its declared contract.

```text
Available H12 offsets:  [0........................19] 20 (exclusive end)
Field start 18, w=4:                         [18 19 20 21]
                                                present | missing
```

A useful review rule: check field order, length, gaps and overlap against the schema. Overlap is not universally forbidden (some formats intentionally expose alternate views), but must be specified, not silently assumed. A complete record of a fixed declared size must satisfy its length requirement, even if an earlier field can be decoded independently. Never treat an absent byte as zero.

## 9. Schema-based numerical and text interpretation

Consider this teaching-only contract for selected regions of H12. It does not claim to be a recognized file format.

| Field | Start hex | Length B | Interpretation |
|---|---|---:|---|
| Label | `00` | 2 | ASCII text |
| Flag | `02` | 1 | unsigned8 |
| Sample | `03` | 1 | signed8 two's complement |
| Count | `04` | 2 | unsigned16 LE |
| Name | `06` | 2 | UTF-8 |
| Marker | `08` | 8 | raw bytes for comparison only |
| Tail | `10` | 4 | opaque bytes; no numeric contract |

First, check that all fields are available and that their widths sum to 2+1+1+2+2+8+4 = 20 B. The starts are adjacent, cover offsets 0 through 19 and do not overlap. Now decode according to the declared type, not the apparent value.

**Label:** `41 42` = `AB` in ASCII. **Flag:** `00` = unsigned zero. **Sample:** `FF` = 15 × 16 + 15 = 255 as unsigned8; the signed8 interpretation is 255 − 256 = −1. It would be wrong to give 255 for the declared signed field. The same byte cannot establish its intended signedness without this contract.

**Count:** extract `34 12` in increasing offset order. For LE, apply the weights 256^0 and 256^1. The first byte is 3 × 16 + 4 = 52. The second is 1 × 16 + 2 = 18. Hence 52 × 1 + 18 × 256 = 52 + 4608 = 4660. Independently reconstruct logical `1234` and expand its hex positions: 1 × 4096 + 2 × 256 + 3 × 16 + 4 = 4660. BE would instead yield 52 × 256 + 18 = 13330; it is not the contract here. Do not reverse individual bits.

**Name:** extract exactly `C3 A9`. The first binary byte is `11000011`, so it announces a two-byte UTF-8 sequence; the second is `10101001`, with continuation prefix `10`. Remove prefixes to obtain `00011 | 101001`. Join payload bits `00011101001`; their value is 3 × 64 + 41 = 233 = hex E9. This is U+00E9, é. Re-encode to verify `C3 A9`. The field occupies two bytes, one scalar value; do not reverse it for endianness. The preview does not determine the text.

**Marker:** extract `89 50 4E 47 0D 0A 1A 0A`. Do not interpret it as one integer, eight ASCII characters or an image. Its contract is raw comparison. **Tail:** preserve `01 02 03 04` as four opaque bytes. You could calculate various numeric interpretations if asked, but the intended type is unknown; do not select one without metadata.

For more complex schemas, use the same order of operations. Reconstruct a logical integer from bytes, then apply the signed rule from lesson 06, fixed-point scale from lesson 08 or IEEE field formulas from lesson 09 as specified. UTF-8 fields retain their sequence. Not every group of four bytes is an FP32 value; a width alone is not a type.

## 10. File signatures and PNG comparison

The PNG format specifies this exact eight-byte signature at the start of its datastream:

```text
Relative offset: 00 01 02 03 04 05 06 07
Required bytes:  89 50 4E 47 0D 0A 1A 0A
```

The readable `PNG` portion corresponds to bytes `50 4E 47`, but those letters by themselves are not the signature. The leading byte and trailing bytes also matter. A complete PNG datastream has required structure after the signature, including an initial IHDR chunk, image data (IDAT) and an ending IEND chunk. A chunk is a format-defined block of bytes. Parsing its lengths, content and integrity checks belongs to a later module. We compare only the signature in this lesson.

### 10.1 Exact comparison procedure

1. Establish which datastream or field is being compared and its declared start offset.
2. Check that all eight bytes are available at that position.
3. Compare the bytes in increasing order with the required sequence; compare numerical values, not whether letters in printed hex are uppercase.
4. If bytes differ, record the first mismatch and all other known differences. If bytes are missing, report that an exact match cannot be established; a matching available prefix is not enough.
5. If all eight match, report the narrow result: “exact PNG signature match at the declared offset.” Separately assess whether additional structure is available or validated. Do not infer safety.

### 10.2 Worked comparison of H12

At H12 offset zero, the first eight bytes are `41 42 00 FF 34 12 C3 A9`. The first required byte is `89`; the observed-in-listing byte `41` differs. No PNG signature match at the beginning of the supplied record.

At offset `08`, eight bytes are available (`08` through `0F`). The sequence exactly matches the required PNG signature. This is an embedded match, not evidence that H12 starts with a PNG datastream. No contract defines a PNG image at that offset. Even if offset 8 were the declared datastream start, the remaining four bytes would not establish a complete PNG structure. Report “embedded signature pattern at 0x08; no matching signature at record offset zero; PNG structural validity not established.” These are findings about supplied synthetic bytes, not an inspected actual image.

### 10.3 Other comparison cases

| Synthetic sequence at declared start | Signature result | Structural conclusion |
|---|---|---|
| `89 50 4E 47 0D 0A 1A 0A` (all available bytes) | Match | Eight-byte-only sample is incomplete as a PNG. |
| `89 50 4E 47` | Incomplete, only 4 of 8 bytes | Not sufficient for an exact match. |
| `89 50 4E 47 0D 0A 1A 0B` | Mismatch at relative offset 7 | Fails the specified signature. |
| `00 89 50 4E 47 0D 0A 1A 0A` | Mismatch at offset zero; match at offset 1 | Embedded pattern alone does not establish a valid PNG. |

A datastream embedded in a container could legitimately begin later than the container's offset zero, but this requires a trusted container contract. Do not automatically scan for a sequence and declare a new file type wherever it appears. Many formats require additional rules; some have no unique leading magic sequence.

## 11. File extension, integrity, validity and safety

| Question | Evidence needed | What a signature alone cannot tell you |
|---|---|---|
| What does the name suggest? | Filename and extension | Whether the content matches the name. |
| Does the header match? | Required exact bytes at the specified position | Whether the rest is valid. |
| Is the data structurally valid? | Format-aware validation of all applicable requirements | Whether chunks, lengths or other fields are correct. |
| Is the data unchanged or authentic? | Appropriate trusted integrity/authenticity evidence | Whether a source is genuine or data was modified. |
| Is the data safe to process? | Authorization, provenance, security controls and appropriate validation | Whether processing it can cause harm. |

File signatures in this lesson are format markers, not cryptographic digital signatures or hashes. A cryptographic signature is used to verify authenticity/integrity under a cryptographic trust model; a hash summarizes data and only supports an integrity comparison against a trustworthy expected value. Neither is the same as checking fixed header bytes. Cryptographic mechanisms are deferred. A filename can be renamed without altering the underlying bytes; a correct signature can coexist with damaged, incomplete or maliciously crafted content. Do not open, execute, rename to force an application to load, or upload suspicious files merely to investigate a file extension.

## 12. Engineering workflow and independent verification

```text
Authorized sample + trusted contract
              |
              v
    Establish origin, length and base
              |
              v
    Locate exact bytes and verify bounds
              |
              v
    Interpret each field as declared
              |
              v
    Independently recompute / compare
              |
              v
    Record findings, uncertainty and evidence
```

If length, provenance, encoding or byte order is missing, stop that interpretation and report what can be established. A second method should genuinely recheck the first: count from a row boundary and independently enumerate bytes; decode a numeric field by a weighted sum and by reconstructing the logical hex word; re-encode a UTF-8 scalar; compare a signature against the format's expected eight-byte sequence position by position. Reading the same viewer twice without a new check is not independent verification. Tool output can itself be formatted differently from the raw data. Never edit the supplied sample or the observed output to make a comparison pass.

Evidence classes:

- **Supplied/synthetic:** fixture bytes or schema given by an exercise, not an observation of your computer.
- **Derived:** your manually calculated field values and conclusions from the supplied data.
- **Observed:** actual output obtained by performing an authorized action; label the data's synthetic origin separately if applicable.
- **Unknown:** information not established, such as a type without metadata or a blocked tool result.

For every result record the fixture name and version, date, environment, original byte sequence, offset base/origin, declared length, field contract, intermediate calculations, verification method and discrepancies. If you do not perform a live activity, write “not observed” rather than pasting the expected output as measured evidence. Use the lesson 12 entry in `learning-notes.md`.

## 13. Guided practical work — safe local byte inspection

**Purpose:** reproduce the supplied H12 v1 listing on paper, optionally create the exact synthetic record locally, inspect it using a read-only display command and compare the result with the original. This is a lesson exercise, not guided lab A or the assessed project. No actual learner result has been prefilled.

### 13.1 Required environment and safety

Use paper, an ordinary calculator and a private notes folder. For optional live inspection, use a personal or explicitly authorized non-administrator account, an ordinary local disposable directory and an already available tool. Do not inspect live system memory, physical disks, unrelated files, personal records, secrets, downloaded executables or unknown attachments. Do not install tools, request elevated permissions, change system settings or use online converters to meet this exercise. Do not open the sample as an image or execute it. Only a tiny synthetic data file is created; the inspection operation reads that file without intentionally modifying its contents.

Choose an empty authorized folder and verify its location before creating anything. Do not use a shared or production directory. If a path, permission prompt, command or existing file is unexpected, stop. Do not overwrite or reuse an existing target. Use the manual alternative if you cannot confidently establish a safe workspace. Commands below assume the named shell and compatible local tools; use only the appropriate branch. Detailed shell concepts belong to the Linux fundamentals stage.

### 13.2 Paper-first activity (required)

1. Copy the original H12 fixture from Section 6, preserving all 20 bytes and the labels.
2. Expand it into an index table from `00` through `13`. Explain why `10` is hexadecimal 16 and why row boundaries are display conventions.
3. Find offsets `00`, `03`, `04`, `05`, `0A`, `0F`, `10`, `13` and record their exact bytes. Check the index table against Section 7 after completing your own work.
4. Verify that each declared field in Section 9 is complete. Decode the Count and Name fields by hand using the given contract, then verify by the alternate methods.
5. Compare the PNG signature at record offset zero and at offset 8. Report match/mismatch separately from structural validity and safety.
6. Pretend a field starts at `0x12` with width four. Identify the two present bytes and the missing positions without filling them in.
7. Explain the difference between a raw `41` byte and the two text digits `41`.

**Expected synthetic results:** 20 bytes; Count = 4660, Name = U+00E9, é; record offset zero does not match the PNG signature; offset 8 has an embedded exact match; the four-byte field at `0x12` is incomplete. These are predictions, not actual device measurements.

### 13.3 Optional Windows inspection — Windows PowerShell 5.1 or PowerShell 7

Only use this branch if the stated tools are available. In PowerShell, first inspect the location and local command help:

```powershell
Get-Location
Get-Help Format-Hex -Parameter LiteralPath
```

Check that the displayed path is the empty disposable directory you intended to use. Stop if help, permissions or the path do not match. The next block creates `lesson12-h12.bin` from literal byte values. It uses create-new mode, which refuses to open an already existing target for creation; do not add overwrite flags. The file is not a script and must not be executed.

```powershell
# Only in your confirmed empty, authorized disposable directory:
$bytes = [byte[]](0x41,0x42,0x00,0xFF,0x34,0x12,0xC3,0xA9,0x89,0x50,0x4E,0x47,0x0D,0x0A,0x1A,0x0A,0x01,0x02,0x03,0x04)
$path = Join-Path (Get-Location).Path 'lesson12-h12.bin'
try {
    $stream = [System.IO.File]::Open($path, [System.IO.FileMode]::CreateNew)
    try { $stream.Write($bytes, 0, $bytes.Length) } finally { $stream.Dispose() }
    Format-Hex -LiteralPath $path -ErrorAction Stop
    (Get-Item -LiteralPath $path -ErrorAction Stop).Length
} catch { throw }
```

The literal list is the 20 raw bytes, not the text spelling of the hex pairs. `Format-Hex` displays bytes at offsets; the final property returns the file length in bytes. `-LiteralPath` avoids interpreting path characters as wildcards. The error handling stops the sequence on creation or inspection failure. The programming details are not prerequisites; follow the recipe only in the specified environment. If creation partially fails, do not inspect the result as a complete fixture, overwrite it or force continuation. Record the issue and use the paper fallback.

### 13.4 Optional Linux/macOS inspection — Bash or compatible POSIX shell

Use only a familiar, compatible shell. Check the working location (`pwd`) and local documentation (`man od`, if available) before proceeding. Confirm that the options `-A x`, `-t x1` and `-v` are supported. If not, do not experiment with other commands against unknown files. Use the paper exercise.

```sh
pwd
```

After verifying the directory, run the following as a single sequence:

```sh
( set -C; printf '\101\102\000\377\064\022\303\251\211\120\116\107\015\012\032\012\001\002\003\004' > lesson12-h12.bin ) &&
    od -A x -t x1 -v ./lesson12-h12.bin &&
    wc -c < ./lesson12-h12.bin
```

The octal escapes in the single-quoted `printf` format describe exact byte values (for example, `\101` is 1 × 64 + 0 × 8 + 1 = 65 = hex `41`). No octal conversion mastery or shell programming is required. `set -C` enables no-clobber behavior for the regular-file output redirection in the subshell; it is an additional safeguard, not a substitute for a fresh, authorized directory. The `&&` chain prevents subsequent commands from running when creation or inspection fails. `od -A x` requests hex offsets, `-t x1` shows single-byte hex groups, and `-v` prevents suppression of repeated rows. `wc -c` counts bytes. Do not use `od -x` as a substitute: on common implementations it groups bytes into two-byte quantities, which can obscure raw order.

The expected byte listing, with lowercase or uppercase hex and tool-dependent spacing, is equivalent to:

```text
000000 41 42 00 ff 34 12 c3 a9 89 50 4e 47 0d 0a 1a 0a
000010 01 02 03 04
000014
```

The final offset-only line shown by this style of `od` is the exclusive end, `0x14` = 20 decimal, not another byte. The expected count from `wc -c` is 20. Different viewers may omit the end offset, arrange rows differently, or display another character preview. Compare exact offsets and bytes rather than whitespace or the number of rows. These lines are expected illustrations, not a claim of your own output.

### 13.5 Alternative viewer or paper fallback

An already installed and authorized hex viewer may be used in read-only mode for a file created from the exact synthetic bytes using an approved tool. If you cannot verify how the tool creates or displays bytes, do not create a file by typing the hex listing into a text editor. It would be a different representation. Work with the supplied byte sequence on paper instead; record live inspection as pending. This fallback can establish manual reasoning but not live file-inspection competence. Later module practical gates require their own evidence; do not silently substitute paper evidence for a required live gate.

### 13.6 Evidence and verification record

| Item | Learner's actual record |
|---|---|
| Date, environment, fixture/version and permission boundary | — |
| Original H12 bytes and declared length | — |
| Manual offset table and field calculations | — |
| Expected listing and count | — |
| Actual output and count (or not observed) | — |
| Independent byte-for-byte comparison and second calculation | — |
| Signature findings and structural limitations | — |
| Errors, discrepancies, corrections and fresh retest | — |
| Live practical status / evidence location | Not assessed |

If a discrepancy occurs, distinguish a display-format difference from a true byte mismatch. Check offsets, row grouping, exact length and the creation recipe. Stop on unexpected bytes rather than modifying the source or output. Do not delete unrelated files or use recursive cleanup commands. You may retain the tiny synthetic file in your private disposable workspace or remove only that file using a familiar safe method after verifying its identity. Redact private paths and identifiers from any shared evidence. Record whether an action was actually performed.

## 14. Engineering applications and trade-offs

| Discipline | Example use of this lesson | Limitation / further learning |
|---|---|---|
| Software Engineering | Diagnose incorrect serialization or mismatched field lengths. | Implement robust parsers and error handling later. |
| Data Engineering | Investigate incorrect encodings or a malformed ingestion record. | Full schema validation, provenance and data quality checks are later topics. |
| Backend / Distributed Systems | Compare bytes at system boundaries under an agreed contract. | Protocol framing and interoperability testing are later topics. |
| DevOps / SRE | Compare authorized synthetic diagnostic samples when troubleshooting. | Do not collect secrets, uncontrolled production artifacts or live memory. |
| Operating systems / storage | Understand why a file extension and data contents are different. | Filesystem structures, metadata and storage internals belong to later modules. |
| Machine Learning / AI Infrastructure | Investigate declared tensor element widths, numeric byte order and raw serialized fields. | Model format parsers, real tensor layouts, integrity checks and deployment security are deferred. |
| Generative AI / LLM Engineering | Distinguish raw UTF-8 bytes, text and malformed encodings. | Tokenization and model-specific representations are separate later topics. |
| Cybersecurity | Recognize the need to validate content rather than trust its name. | No malware examination or offensive techniques are required. |

Hex display is relatively direct and exact for individual bytes, but lengthy and difficult to interpret without metadata. Character previews improve readability while losing precision about nonprintable bytes. Format-aware applications can interpret complex structures efficiently, but their results depend on the chosen format and implementation. A tool's detection result is evidence, not a universal guarantee. Manual byte checking is useful for short fixtures but does not scale to large datasets. Later engineering work uses tested, bounded parsers with explicit error handling, resource controls and provenance checks. A signature comparison is a small part of that workflow.

## 15. Common mistakes and troubleshooting

| Mistake | Why it fails | Correction |
|---|---|---|
| Treat `00000010` as decimal ten in a hex-offset display. | The declared offset base is hexadecimal. | Convert `10` hex to 16 decimal. |
| Count offsets or spaces as file bytes. | Those characters belong to the display. | Count only byte pairs in the hex column. |
| Treat first column as index 1. | Offsets start at zero in this contract. | Label columns 0 through 15. |
| Assume all rows have 16 bytes or are contiguous. | Tools can wrap, omit repeated lines or limit displayed input. | Check display options, origin, row lengths and continuity. |
| Treat an end-offset-only line as data. | It can denote the position just after the final byte. | Count data pairs, and distinguish the exclusive end. |
| Stop a field at the display's row boundary. | Fields depend on offsets and widths, not visual rows. | Read across rows if the schema requires it. |
| Add zeros to missing data. | A zero byte and an absent byte are different facts. | Mark the field unavailable/truncated. |
| Interpret `FF` as 255 regardless of type. | Signedness changes interpretation. | Decode using the declared representation. |
| Reverse all bytes in a mixed record. | Numeric order is field-specific; text has its own sequence. | Reverse only the logical multibyte numeric field when appropriate. |
| Trust the character preview as decoded UTF-8. | Preview policy may replace bytes with dots or other symbols. | Decode exact field bytes under the UTF-8 rules. |
| Treat a partial PNG prefix as a full signature. | Eight required bytes must be available and equal. | Compare all eight at the specified offset. |
| Assume embedded magic bytes prove a complete image. | The datastream start and structural requirements are separate. | Report the match at its actual offset and retain uncertainty. |
| Assume a matching header proves integrity, authenticity or safety. | A fixed prefix does not validate all data or processing risks. | Keep these claims separate; do not open suspicious files. |
| Report the expected sample listing as actual device output. | This fabricates evidence. | Label supplied, derived, observed and unknown separately. |

## 16. Independent practice — new synthetic record

Do not consult the answer key until you have completed the questions. The following 18-byte record P12 v1 is synthetic and uses hex offsets starting at zero. A preview is deliberately omitted so that you reason from bytes.

```text
00000000  48 69 2E 00 12 34 FE FF 40 20 00 00 C2 A3 03 02
00000010  01 00
```

| Field | Start hex | Length B | Contract |
|---|---|---:|---|
| Text | `00` | 3 | ASCII |
| Flag | `03` | 1 | unsigned8 |
| Counter | `04` | 2 | unsigned16 BE |
| Delta | `06` | 2 | signed16 two's complement LE |
| Reading | `08` | 4 | binary32 BE |
| Symbol | `0C` | 2 | UTF-8 |
| Tail | `0E` | 4 | unsigned32 LE |

| ID | Question |
|---|---|
| Q1 | Give the length of P12 in bytes and bits; give its last offset in hex and decimal. |
| Q2 | Find bytes at hex offsets `02`, `06`, `0D` and `10`. |
| Q3 | Explain whether the displayed `00000010` label is data. |
| Q4 | Locate offset decimal 15; give its hex label and byte. |
| Q5 | Identify the offsets of the four-byte Tail field and list the bytes in increasing order. |
| Q6 | Is a three-byte field at hex offset `10` complete? Show the boundary calculation and missing position(s). |
| Q7 | Verify the schema covers the record exactly without gaps or overlaps. |
| Q8 | Decode the ASCII Text and unsigned Flag fields. |
| Q9 | Decode Counter manually under BE; show a second check. |
| Q10 | Calculate the value of Counter under an intentionally wrong LE assumption. Explain the discrepancy. |
| Q11 | Decode Delta as the declared signed16 LE field; independently check its signed value. |
| Q12 | Interpret the same Delta bytes as unsigned16 LE. Why does the value differ? |
| Q13 | Decode Reading using the IEEE binary32 field formula from lesson 09. |
| Q14 | Decode Symbol into a code point using payload groups; verify by re-encoding. |
| Q15 | Decode Tail as unsigned32 LE with base-256 weights. |
| Q16 | Does P12 begin with the PNG signature? What can you infer about other file formats? |
| Q17 | Compare the supplied bytes `89 50 4E 47 0D 0A 1A` with the required PNG signature at zero. |
| Q18 | A filename ends in `.png` and its only eight bytes are the complete PNG signature. Give separate signature, structure and safety findings. |
| Q19 | In the illustrative ASCII preview policy, why do both `2E` and `00` display as `.`? Do the underlying bytes match? |
| Q20 | You have completed only the paper exercise; a viewer is unavailable. What evidence and status should you record? |

### Independent practice key — open after attempting all questions

| ID | Expected answer and reasoning |
|---|---|
| Q1 | 18 B = 144 bits; last offset 17 decimal = `11` hex. |
| Q2 | `2E`, `FE`, `A3`, `01`, respectively. |
| Q3 | No; it labels the first byte of the second row, decimal offset 16. |
| Q4 | Decimal 15 = `0F`; byte `02`. |
| Q5 | `0E`, `0F`, `10`, `11`; bytes `03 02 01 00`. |
| Q6 | No: `0x10` = 16; 16+3=19 > 18; bytes at 16 and 17 are `01 00`; offset 18 (`12`) is missing. |
| Q7 | Widths 3+1+2+2+4+2+4=18; successive starts 0,3,4,6,8,12,14 and final exclusive end 18. |
| Q8 | ASCII `Hi.`; Flag 0. |
| Q9 | `12 34` BE: 18×256+52=4660; logical `1234` = 4096+512+48+4=4660. |
| Q10 | LE: 18+52×256=13330; different weights, same bytes; contract specifies BE. |
| Q11 | `FE FF` LE → logical `FFFE`; U=65534; 65534−65536=−2. Independently (255−256)×256+254=−2. |
| Q12 | 65534; unsigned and signed are different mappings of the same 16-bit code. |
| Q13 | `40200000`: sign 0, stored exponent 128, unbiased exponent 1, fraction 1/4; 1.25×2=2.5. |
| Q14 | `C2 A3` → binary `11000010 10100011`; payload `00010` and `100011`; 2×64+35=163=`A3` hex, U+00A3 (£). Restore prefixes to check. |
| Q15 | 3×1+2×256+1×65536+0×16777216=66051, logical `00010203`. |
| Q16 | No; first byte `48` differs from `89`. Other format identity is not established. |
| Q17 | Seven matching available bytes, but the eighth is missing; no complete signature match can be established. |
| Q18 | Exact signature match; incomplete PNG structure; safety not established, do not open as an image. |
| Q19 | `2E` is a literal period; `00` is nonprintable and represented by the placeholder. They are different raw byte values. |
| Q20 | Record supplied bytes, derived calculations and verification, tool unavailable, actual output not observed, live competency pending. |

For every incorrect answer, identify the mistaken base, offset, width, metadata, encoding or evidence assumption. Solve a fresh equivalent problem, independently check it and enter the correction in `learning-notes.md`.

## 17. Fresh mastery assessment and remediation

Complete this independently before opening the key. The fixture M12 v1 is a new 24-byte synthetic record; all offsets are hexadecimal, with origin zero. Do not execute it or treat it as a real image.

```text
00000000  53 31 FF 80 2D 01 00 00 20 C0 E2 82 AC 2E 00 7F
00000010  89 50 4E 47 0D 0A 1A 0A
```

| Field | Start hex | Length B | Contract |
|---|---|---:|---|
| Label | `00` | 2 | ASCII |
| Raw status | `02` | 1 | unsigned8 |
| Signed status | `03` | 1 | signed8 two's complement |
| Count | `04` | 2 | unsigned16 LE |
| Reading | `06` | 4 | binary32 LE |
| Text | `0A` | 3 | UTF-8 |
| Opaque | `0D` | 3 | raw bytes |
| Marker | `10` | 8 | raw bytes for comparison only |

| Gate | Independent task | Required evidence |
|---|---|---|
| M1 — Offsets | Read bytes at `00`, `03`, `05`, `0C`, `10`, `17`. Give decimal offsets, record length and last offset. | Six correct offsets/bytes; correct zero-based indexing and length. |
| M2 — Field boundaries | Locate all Count and Text bytes; determine whether a hypothetical four-byte field at `16` is complete. | Correct occupied offsets, boundary calculation, no invented bytes. |
| M3 — Numeric field | Decode Count under LE and demonstrate a second independent method. | Correct 16-bit logical word, weighted sum and round trip. |
| M4 — Text field | Decode Text into a Unicode scalar and verify by re-encoding. | Correct three-byte payload extraction, code point and preserved order. |
| M5 — Signature | Compare the full eight-byte PNG signature at offset zero and at `10`; classify a separate sample consisting only of the complete eight-byte signature. | Exact position, comparison and distinction between signature and structure. |
| M6 — Interpretation and evidence | Decode Reading using its declared contract. Explain what is known about Opaque, why the record cannot be declared safe by a signature, and which findings are supplied/derived/observed/unknown. | Correct FP32 value and reconstruction; no unsupported type or safety claim; honest evidence. |

### Mastery key — open only after completing the assessment

| Gate | Expected result |
|---|---|
| M1 | Hex `00`/decimal 0=`53`; `03`/3=`80`; `05`/5=`01`; `0C`/12=`AC`; `10`/16=`89`; `17`/23=`0A`. Length 24 B, last offset `17` hex (23 decimal). |
| M2 | Count at `04`–`05`=`2D 01`; Text at `0A`–`0C`=`E2 82 AC`; `16` hex is 22, end 22+4=26>24. Present at `16`–`17`: `1A 0A`; missing `18`–`19`. |
| M3 | `2D 01` LE: 45+1×256=301; logical `012D` = 1×256+2×16+13=301; re-encode LE `2D 01`. |
| M4 | `E2 82 AC` → `11100010 10000010 10101100`; payload `0010 000010 101100`; 2×4096+2×64+44=8364=`20AC`; U+20AC (€). Reinsert `1110`, `10`, `10` and confirm all three bytes. |
| M5 | Offset zero: first byte `53` differs from `89`, so no match. Offset `10`: all eight match, embedded at decimal 16; no PNG datastream contract. The separate eight-byte-only sample matches at zero but lacks required chunks. Safety is not established. |
| M6 | `00 00 20 C0` LE → `C0200000`; sign 1, e=128, exponent 1, fraction 1/4, value −1.25×2=−2.5; re-encode `00 00 20 C0`. Opaque is `2E 00 7F`, type beyond raw bytes unknown. Signature does not prove validity or safety. Given fixture/schema are supplied/synthetic, calculations derived; live output only observed if actually obtained, otherwise not observed. |

### Completion criteria

Use the inherited 0/1/2 scale: 0 = absent or incorrect; 1 = partially correct or guided; 2 = independently correct with explanation and reproducible evidence. All six gates must reach 2; all six individual offset readings in M1 must be correct. The FP32 reinforcement uses the previous lesson's formula, not new hardware requirements. M5 must include the exact eight-byte comparison and the distinction from structural validity and safety. M2 must correctly reject truncation. No result is pre-scored.

| Gate | Score | Evidence location / fresh retest |
|---|---|---|
| M1 | Not assessed | — |
| M2 | Not assessed | — |
| M3 | Not assessed | — |
| M4 | Not assessed | — |
| M5 | Not assessed | — |
| M6 | Not assessed | — |
| Safety veto | Not assessed | — |
| Evidence integrity veto | Not assessed | — |
| Optional lesson live inspection | Not assessed | — |

Correct any missed gate by explaining the error and attempting a fresh variant with new bytes or offsets, before consulting the expected result. Verify the new result by an independent calculation. A correct answer obtained only by copying the key is not evidence of mastery. Unauthorized access, execution of unknown content, destructive action or fabricated evidence triggers the relevant veto regardless of score. Stop, record the problem and remediate safely before retesting. Manual mastery does not establish live platform competence or complete the module's assessed lab/project requirements.

## 18. Summary and next-file handoff

A hex dump shows ordered bytes and their locations; it does not automatically explain their intended meaning. Offsets are zero-based relative to a declared origin and may be displayed in different bases. Each byte requires two hex digits. A field's width and start determine its boundaries independently of the display's row breaks. Check availability first; missing bytes remain missing. Interpret numerical or text fields only using the specified contract. Verify results using a second method.

A PNG signature consists of eight specified bytes at the beginning of its datastream. A partial or embedded pattern is not sufficient evidence of a complete PNG, and even a correct leading signature is not a safety or integrity guarantee. Keep the original bytes and actual observations separate from derived calculations and expectations.

This concludes the 12 theoretical lessons, not the module itself. Record the lesson evidence and mastery status in `learning-notes.md`. Any unresolved theoretical competency must be remediated before attempting the integrated activities. The next scheduled file is `Labs/README.md`, which establishes the laboratory's safety, environment, entry and evidence requirements before the guided laboratory. Do not skip the folder guide, independent exercise, project acceptance criteria or final module assessment. No learner completion or production-readiness claim is implied by this document.
