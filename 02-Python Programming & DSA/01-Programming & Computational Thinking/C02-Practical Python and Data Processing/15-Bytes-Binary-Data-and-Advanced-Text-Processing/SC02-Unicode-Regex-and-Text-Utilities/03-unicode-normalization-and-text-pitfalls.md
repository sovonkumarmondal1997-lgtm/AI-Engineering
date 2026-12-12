# 03 — Unicode Normalization and Text Pitfalls

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Subcategory:** `SC02-Unicode-Regex-and-Text-Utilities/`  
**Scheduled position:** 61/88 in category · 03/16 in module  
**Technical baseline:** Python 3.13, Unicode Character Database (UCD) 15.1.0, standard library only  
**Level:** Beginner → intermediate → advanced within the assigned text-processing scope  
**Suggested study time:** 3–4 focused hours plus independent practice (instructional estimate).

## 1. Purpose, prerequisites and learning outcomes

Suppose two users search for `Café`. One keyboard produces a single accented letter; another produces an ordinary `e` followed by a combining accent. Both names look alike, yet Python may report that the strings differ. A search index may miss a result; a duplicate detector may count the names twice. Conversely, a system that removes all accents and folds every symbol into ASCII can accidentally merge different names or product identifiers. Neither problem is solved by simply choosing UTF-8.

This lesson teaches you to distinguish **representation equivalence** from **application-defined equivalence** and to design an explicit text transformation contract. You will use the built-in `str` type and the `unicodedata` standard library, not reimplement the Unicode algorithms.

By the end, independently:

- Explain characters, code points, scalar values, code units, encoded bytes and grapheme clusters.
- Inspect multilingual text using hexadecimal code points, byte lengths, names and properties.
- Distinguish canonical equivalence and compatibility equivalence, and select NFC, NFD, NFKC or NFKD with justification.
- Explain decomposition, canonical ordering and composition, including why normalization does not always shorten text.
- Compare strings exactly, canonically and without case; distinguish case folding from lowercasing, collation and accent removal.
- Recognize confusables, joining controls, bidirectional text and changes to byte offsets or character counts.
- Preserve original text while deriving bounded comparison keys; detect ambiguous matches without merging identities.
- Verify equivalent and intentionally distinct strings using independent fixtures, negative tests and resource limits.

### 1.1 Entry diagnostic

| Prerequisite | Predict or explain before coding | Revision if blocked |
|---|---|---|
| Computer Fundamentals: number systems and byte representation | Convert `0xE9` to decimal; distinguish a bit from a byte. | Number systems and encoding foundations |
| C01 Module 02: strings, indexing, immutability | What does `len('ab')` return? Does `s.lower()` mutate `s`? | String operations and mutability |
| C01 Modules 03–05: functions, loops, dictionaries, sets | Write a function that counts items without altering the input. | Functions and collections |
| Module 06: exceptions, boundary validation | Explain why a production input check must not rely on `assert`. | 06.01, 06.07–08 |
| Module 07.05: encodings and newlines | Distinguish `.encode('utf-8')` from `.decode('utf-8')`. | 07.05 |
| [15.01 — bytes, bytearray and memoryview](../SC01-Binary-Representation-and-Binary-Formats/01-bytes-bytearray-and-memoryview.md) | Predict `b'AB'[0]`, explain bytes versus `str`. | 15.01 |
| [15.02 — struct and binary file formats](../SC01-Binary-Representation-and-Binary-Formats/02-struct-and-binary-file-formats.md) (context bridge) | Why is a binary length prefix a byte count rather than a text length? | 15.02 |

Diagnostic cues: E9 = 14 × 16 + 9 = 233; a byte has eight bits; strings are immutable; `len('ab')` is 2; `b'AB'[0]` is integer 65. If you cannot explain these, revise and repeat the diagnostic. Module 09 testing knowledge is helpful; the guided lab introduces only the minimal `unittest` interfaces it needs.

### 1.2 Learning workflow and safe setup

Use a private scratch folder and a UTF-8 source editor. Verify `python --version` and `python -c "import unicodedata as u; print(u.unidata_version)"`. On Windows, use `py -3.13` if that is how your interpreter is installed. No packages, external services, GPU or personal data are necessary. All samples are synthetic. Run one example at a time in a new script or interpreter; only the guided implementation and its test block share files.

For each demonstration: predict the code points, run it, compare the expected result, change one input, deliberately check a failure, and explain it without AI. Record interpreter version and UCD version separately. An older or newer UCD may recognize different characters; the examples use established characters. The printed outputs are expected results, not a record of your own execution.

## 2. Unicode from first principles

### 2.1 What problem does Unicode solve?

Computers store numbers. A text system needs a common agreement on what those numbers represent. ASCII assigns codes 0–127 for a small collection of letters, digits, punctuation and controls. Unicode assigns code points across many writing systems and defines properties and relationships for text processing. An encoding defines how the numerical representation becomes code units and eventually bytes.

| Term | Meaning | Example |
|---|---|---|
| Abstract character | A text element with an identity, not necessarily one visible shape | Latin letter A |
| Code point | Integer position in the Unicode codespace, conventionally written `U+...` | `U+0041` |
| Unicode scalar value | Code point excluding surrogate range U+D800–U+DFFF | U+0041 is a scalar; U+D800 is not |
| Code unit | Fundamental fixed-width unit of an encoding | 8 bits in UTF-8; 16 in UTF-16; 32 in UTF-32 |
| Byte | Eight bits; storage or transport unit | `0x41` |
| Glyph | Shape produced by a font and rendering system | The drawn letter A |
| Extended grapheme cluster | Default segmentation unit approximating a user-perceived character | `e` plus combining acute accent |
| Encoding | Rules mapping scalar values to code units | UTF-8 |
| Normalization | Standardized transformation of a Unicode string into a chosen form | NFC |

The Unicode codespace ranges from U+0000 through U+10FFFF: 0x110000 = 1,114,112 positions. Not every position has an assigned character. Excluding 2,048 surrogate code points leaves 1,112,064 scalar values; this is not a count of assigned characters. Python `str` can contain lone surrogates even though a strict UTF-8 encoder rejects them. Do not assume every Python string is valid external UTF-8 text.

The following layers are different:

```text
Human-language text
    ↓ represented as a sequence of code points
Python str: [U+0065, U+0301]
    ↓ UTF-8 encoding
Bytes: [0x65, 0xCC, 0x81]
    ↓ file/network/storage
Physical bytes
```

Rendering is a different path: text plus script shaping, bidirectional layout and fonts produces glyphs. The displayed shape cannot reliably tell you the original code point sequence. A character may also have no visible glyph.

### 2.2 Python strings and escape notation

`str` is an immutable sequence of Unicode code points. `len(s)` counts code points; indexing gives a one-code-point string, not an integer. `ord(c)` converts a one-code-point string to its integer, and `chr(n)` performs the reverse for a valid code point number. `\u` escapes contain four hexadecimal digits; `\U` escapes contain eight. These are ways to write code points in Python source, not an encoding of a file.

```python
s = '\u00e9'
t = 'e\u0301'
print(f'U+{ord(s):04X}', ord(s), chr(233) == s)
print([f'U+{ord(c):04X}' for c in t])
print(len(s), len(t), s == t)
print(s.encode('utf-8').hex(), t.encode('utf-8').hex())
```

Expected output:

```text
U+00E9 233 True
['U+0065', 'U+0301']
1 2 False
c3a9 65cc81
```

`ord(t)` raises `TypeError` because `t` has two code points. `chr(0x110000)` raises `ValueError` because it is beyond the codespace. In contrast, bytes indexing returns an integer. `s[0]` is `é`; `t[0]` is `e`; `t[1:]` is the combining accent, which may appear detached when rendered. Exact equality compares the stored sequence, not visual similarity or natural-language meaning. String sorting uses lexicographic code point order, not a dictionary order specific to a language.

### 2.3 UTF-8, UTF-16 and UTF-32: counts and boundaries

UTF-8 represents a scalar using one to four bytes. UTF-16 uses one or two 16-bit code units, and UTF-32 uses one 32-bit unit. For byte-count examples choose `utf-16-le` and `utf-32-le` so that no byte-order mark is inserted. Generic `utf-16` and `utf-32` encoding can include a BOM; do not confuse it with text length.

| Text (shown with explicit representation) | Code points | UTF-8 bytes | UTF-16 code units | UTF-32 code units |
|---|---:|---:|---:|---:|
| `A` | 1 | 1 | 1 | 1 |
| `é` U+00E9 | 1 | 2 | 1 | 1 |
| `e\u0301` | 2 | 3 | 2 | 2 |
| `ক` U+0995 | 1 | 3 | 1 | 1 |
| `😀` U+1F600 | 1 | 4 | 2 | 1 |
| `👩‍💻` U+1F469 U+200D U+1F4BB | 3 | 11 | 5 | 3 |

Worked calculation: U+1F600 is above U+FFFF. Subtract 0x10000 to obtain 0xF600. The high ten bits are 0x3D and the low ten bits are 0x200. Adding these to 0xD800 and 0xDC00 respectively gives UTF-16 surrogate pair D83D DE00. Each unit is two bytes, so the little-endian representation is `3d d8 00 de`. It is still one scalar and one Python code point, not two Python characters.

```python
samples = ['A', '\u00e9', 'e\u0301', '\u0995', '\U0001f600',
           '\U0001f469\u200d\U0001f4bb']
for text in samples:
    print(len(text), len(text.encode('utf-8')),
          len(text.encode('utf-16-le')) // 2,
          len(text.encode('utf-32-le')) // 4)
print(samples[4].encode('utf-16-le').hex())
```

Expected output:

```text
1 1 1 1
1 2 1 1
2 3 2 2
1 3 1 1
1 4 2 1
3 11 5 3
3dd800de
```

The `len(utf16_bytes) // 2` calculation counts 16-bit units, not characters. Do not use `sys.getsizeof(s)` as encoded byte count. CPython uses an internal representation that depends on string contents and object overhead, not necessarily UTF-8 or UTF-16; detailed layout is owned by later runtime modules.

A useful rule for the module project: if a header declares 3 UTF-8 bytes for `e\u0301`, validate exactly those three input bytes before normalizing. After NFC the text has one code point and re-encodes to two bytes. Never reuse the old length field when serializing the transformed payload.

### 2.4 Encoding failure is not normalization failure

Decode only when the protocol specifies the encoding. A valid Unicode sequence may be in any normalization form; a malformed byte sequence is a different problem. `errors='ignore'` discards input and can turn an invalid identifier into a valid-looking one. `errors='replace'` inserts replacement characters and is suitable only under an explicit lossy display policy, never silently for an authoritative key. A valid decode also does not prove the chosen encoding was correct.

```python
raw = b'\xc3\xa9'
print(ascii(raw.decode('utf-8')))
print(ascii(raw.decode('latin-1')))
for bad in (b'\xff', b'\xc3'):
    try:
        bad.decode('utf-8', errors='strict')
    except UnicodeDecodeError as exc:
        print(type(exc).__name__, exc.start)
try:
    '\ud800'.encode('utf-8', errors='strict')
except UnicodeEncodeError as exc:
    print(type(exc).__name__)
```

Expected output:

```text
'\xe9'
'\xc3\xa9'
UnicodeDecodeError 0
UnicodeDecodeError 0
UnicodeEncodeError
```

The Latin-1 interpretation is syntactically valid but represents different text. Normalization cannot infer the sender's intent or repair arbitrary mojibake. Do not try codecs until one happens not to raise. A transport can be split in the middle of a UTF-8 code unit sequence; File 09 teaches incremental decoding. Here use complete, bounded text fields.

## 3. Combining characters, properties and grapheme clusters

### 3.1 Combining characters and canonical ordering

A base letter may be followed by marks that modify its pronunciation or shape. An accent may be encoded separately. Indic scripts can use vowel signs, viramas and joining behavior; the same concept is not restricted to accented Latin text. Some marks occupy display space, others do not. Canonical combining class (CCC) is a normalization property used to order certain code points. It is not a flag that reliably detects every mark or grapheme extension.

Python exposes Unicode data through `unicodedata`. A character category is a two-letter classification such as `Lu` (uppercase letter), `Ll` (lowercase letter), `Lo` (other letter), `Mn` (nonspacing mark), `Mc` (spacing mark), `Me` (enclosing mark), `Nd` (decimal digit), `No` (other number), `Zs` (space separator), `Cf` (format), `Cc` (control), `So` (other symbol). Broad groups include L (letters), M (marks), N (numbers), P (punctuation), S (symbols), Z (separators), C (other). Neither category nor CCC tells you whether a character is safe for all purposes.

```python
import unicodedata as ud
for c in ['A', '\u0301', '\u0323', '\u0995', '\u09be', '\u09e7', '\u200d', '\u00bd']:
    print(f'U+{ord(c):04X}', ud.category(c), ud.combining(c), ud.name(c, '<unnamed>'))
```

Expected output:

```text
U+0041 Lu 0 LATIN CAPITAL LETTER A
U+0301 Mn 230 COMBINING ACUTE ACCENT
U+0323 Mn 220 COMBINING DOT BELOW
U+0995 Lo 0 BENGALI LETTER KA
U+09BE Mc 0 BENGALI VOWEL SIGN AA
U+09E7 Nd 0 BENGALI DIGIT ONE
U+200D Cf 0 ZERO WIDTH JOINER
U+00BD No 0 VULGAR FRACTION ONE HALF
```

Notice the Bengali spacing mark has CCC 0. Removing every nonzero CCC would miss it; removing every mark category would destroy legitimate text. Neither is a multilingual accent-insensitive algorithm.

### 3.2 Grapheme clusters are not code points or glyph counts

Consider `e\u0301`: two code points usually correspond to one extended grapheme cluster. A flag sequence, emoji with skin tone, or emoji joined by U+200D can contain several code points but be treated as one cluster under the default Unicode segmentation rules. Some scripts need tailored segmentation for particular applications; clusters are a useful approximation, not a universal definition of a human character.

```text
String:       [e] [combining acute] [x]
Code points:   0           1         2
Clusters:     └─────── 1 ───────┘   2
UTF-8:        65        CC 81        78
```

The code point slice `s[:1]` of this string drops the accent. It is not a user-visible character truncation method. Nor is counting code points with nonzero CCC a grapheme segmentation algorithm: regional indicators, joiners, variation selectors and Indic conjunct rules require more context. Python 3.13 standard-library `str` and `re` do not offer a full extended grapheme cluster iterator. In a later application, select a maintained segmentation library implementing the appropriate Unicode version, then verify against its conformance fixtures; no additional package is needed here.

### 3.3 Other property APIs and their contracts

| API | Input | Result and notable errors |
|---|---|---|
| `ud.name(c, default)` | One code point | Name or default; absent name with no default raises `ValueError` |
| `ud.lookup(name)` | Name string | Matching character or named sequence; unknown name raises `KeyError` |
| `ud.category(c)` | One code point | General category string |
| `ud.combining(c)` | One code point | CCC integer, zero if no nonzero class |
| `ud.decomposition(c)` | One code point | Mapping description or empty string; compatibility tags may appear |
| `ud.decimal(c, default)` | One code point | Decimal integer or default; missing value without default raises `ValueError` |
| `ud.digit(c, default)` | One code point | Digit integer, broader than decimal |
| `ud.numeric(c, default)` | One code point | Numeric value as float, broader than digit |
| `ud.bidirectional(c)` | One code point | Bidi property string or empty string |
| `ud.east_asian_width(c)` | One code point | Width property; not actual terminal column width |
| `ud.unidata_version` | No call | Version string for the database |

Invalid-length arguments to single-code-point functions generally raise `TypeError`. Property mappings are Unicode data, not your validation policy. For a protocol requiring ASCII digits, use an explicit ASCII condition rather than `isdigit()`, which also accepts certain non-ASCII digits. `isdecimal`, `isdigit` and `isnumeric` answer different questions. Numeric value metadata cannot replace parsing an entire numeric field with a defined grammar and range.

```python
import unicodedata as ud
for c in ['1', '\u09e7', '\u00b2', '\u00bd']:
    print(f'U+{ord(c):04X}', c.isdecimal(), c.isdigit(), c.isnumeric(),
          ud.decimal(c, None), ud.digit(c, None), ud.numeric(c, None))
```

Expected output:

```text
U+0031 True True True 1 1 1.0
U+09E7 True True True 1 1 1.0
U+00B2 False True True None 2 2.0
U+00BD False False True None None 0.5
```

## 4. Unicode equivalence and normalization

### 4.1 Canonical versus compatibility equivalence

Canonical equivalence means the Unicode standard considers two representations equivalent at the abstract-text level, such as U+00E9 and U+0065 U+0301. Compatibility equivalence is broader: fullwidth Latin letters, circled digits, ligatures, superscripts and certain typographic forms have mappings to other sequences. These differences can be significant in a particular application.

For example, a search service may want `ﬃ` and `ffi` to match. A transcription service preserving typography may not. The superscript `²` and digit `2` are compatibility-related but replacing `m²` with `m2` loses a distinction. NFC preserves that compatibility distinction; NFKC does not. NFC itself can change the exact original code points and bytes even while preserving canonical equivalence. Store the original when fidelity matters.

Equivalence is not visual similarity. Latin `a` and Cyrillic `а` (U+0430) look similar in many fonts but are not canonically or compatibly equivalent. No normalization form makes all visual lookalikes equal. Conversely, canonically equivalent text might render differently in a defective or incomplete font.

### 4.2 Four normalization forms

| Form | Decomposition used | Composition step | Typical reason to choose |
|---|---|---|---|
| NFC | Canonical | Yes | Canonically consistent storage or exact-text search keys |
| NFD | Canonical | No | Inspect decomposed sequences; canonical comparison |
| NFKC | Compatibility (includes canonical) | Yes | Explicitly approved compatibility-insensitive keys |
| NFKD | Compatibility (includes canonical) | No | Inspect expanded representations or a specialized transformation |

Think of the algorithm as three conceptual stages: recursively decompose according to the chosen mappings (Hangul has algorithmic handling), canonically reorder eligible marks using their classes, then for C forms perform allowed canonical composition. Composition is not an arbitrary combining of any base and mark; blocking rules and composition exclusions matter. Reordering is constrained by starters and stable order for equal classes; do not sort the whole string or sort every mark indiscriminately.

```text
Input: U+0065 U+0301
      ↓ canonical decomposition + canonical ordering
NFD:   U+0065 U+0301
      ↓ allowed canonical composition
NFC:   U+00E9

Input: U+FB03 (ligature ffi)
      ↓ compatibility decomposition + ordering
NFKD:  U+0066 U+0066 U+0069
      ↓ canonical composition where allowed
NFKC:  U+0066 U+0066 U+0069
```

NFC is not a shortest-string guarantee: some canonically equivalent forms expand, and no composition exists for every sequence. NFD does not remove accents. NFKD does not transliterate arbitrary scripts to Latin. None changes case as its defining purpose. All forms are idempotent for a fixed Unicode version: normalizing a normalized result using the same form produces an equal string. This does not imply object identity, no allocation or reversibility to the original representation.

### 4.3 Inspect the four forms

```python
import unicodedata as ud
forms = ('NFC', 'NFD', 'NFKC', 'NFKD')
for text in ['\u00e9', '\ufb03', '\uff21', '\u00b2', '\u00bd', '\u2460']:
    print(f'U+{ord(text):04X}', *(ascii(ud.normalize(f, text)) for f in forms))
print(ud.normalize('NFC', 'e\u0301') == '\u00e9')
```

Expected output (columns NFC, NFD, NFKC, NFKD):

```text
U+00E9 '\xe9' 'e\u0301' '\xe9' 'e\u0301'
U+FB03 '\ufb03' '\ufb03' 'ffi' 'ffi'
U+FF21 '\uff21' '\uff21' 'A' 'A'
U+00B2 '\xb2' '\xb2' '2' '2'
U+00BD '\xbd' '\xbd' '1\u20442' '1\u20442'
U+2460 '\u2460' '\u2460' '1' '1'
True
```

The half fraction expands to `1`, U+2044 FRACTION SLASH, `2`, not ASCII `1/2`. Fullwidth A maps to uppercase A, not lowercase a. The two K forms intentionally discard the compatibility distinctions in these examples. Avoid treating that loss as an unconditional data-cleaning improvement.

### 4.4 Canonical order and non-Latin examples

```python
import unicodedata as ud
left = 'a\u0301\u0323'
right = 'a\u0323\u0301'
print(left == right, ud.normalize('NFD', left) == right)
print(ascii(ud.normalize('NFD', left)))
print(ascii(ud.normalize('NFC', '\u1100\u1161')))
print(ascii(ud.normalize('NFD', '\uac00')))
print(ascii(ud.normalize('NFC', '\u09a1\u09bc')))
```

Expected output:

```text
False True
'a\u0323\u0301'
'\uac00'
'\u1100\u1161'
'\u09a1\u09bc'
```

Trace the first pair: after starter `a`, dot below has class 220 and acute 230. They are canonically reordered. The Hangul Jamo L and V combine to a syllable under NFC despite their zero CCC; a general-purpose implementation cannot simply assume every zero-class code point is an independent normalization boundary. The Bengali letter DDA plus nukta stays decomposed in NFC because the corresponding precomposed character U+09DC is a composition exclusion. This demonstrates why “NFC always uses single letters” is incorrect.

### 4.5 API usage and errors

`unicodedata.normalize(form, text)` returns a `str`; it accepts exactly the four form names (uppercase). An invalid name raises `ValueError`; passing bytes instead of text raises `TypeError`. Decode explicitly first. `unicodedata.is_normalized(form, text)` returns a Boolean and is useful when the contract requires already-normalized input. It does not transform or validate a field's other constraints. `normalize` may reuse an unchanged object internally; depend on value equality, not object identity.

```python
import unicodedata as ud
text = 'e\u0301'
normalized = ud.normalize('NFC', text)
print(ud.is_normalized('NFC', text), ud.is_normalized('NFC', normalized))
print(normalized == ud.normalize('NFC', normalized))
for form, value in [('nfc', text), ('NFC', b'abc')]:
    try:
        ud.normalize(form, value)
    except (ValueError, TypeError) as exc:
        print(type(exc).__name__)
```

Expected output:

```text
False True
True
ValueError
TypeError
```

A strict protocol can require NFC and reject non-NFC input instead of modifying it. A display or search field can accept both and derive a normalized key. These are different engineering contracts. Document which one applies.

## 5. Case folding, text comparison and field-specific policies

### 5.1 Exact, canonical and caseless comparisons

`lower()` is useful for lowercased display text, but Unicode default case folding is designed for caseless comparisons and can expand characters. It is not a locale-sensitive mapping. Turkish dotted/dotless I needs a deliberate locale policy. For example, Python's default fold maps U+0130 to `i` followed by combining dot above; it does not equate every I variant.

```python
import unicodedata as ud
for value in ['Stra\u00dfe', 'STRASSE', '\u03a3', '\u03c2', 'I', '\u0130', '\u0131']:
    print(ascii(value), ascii(value.lower()), ascii(value.casefold()))
print(ud.is_normalized('NFC', '\u01f0'.casefold()))
print(ascii(ud.normalize('NFC', '\u01f0'.casefold())))
```

Expected output:

```text
'Stra\xdfe' 'stra\xdfe' 'strasse'
'STRASSE' 'strasse' 'strasse'
'\u03a3' '\u03c3' '\u03c3'
'\u03c2' '\u03c2' '\u03c3'
'I' 'i' 'i'
'\u0130' 'i\u0307' 'i\u0307'
'\u0131' '\u0131' '\u0131'
False
'\u01f0'
```

Folding can produce a sequence outside the original normalization form. For canonical caseless matching, the Unicode-defined comparison uses NFD before and after default case folding. The guided implementation uses this defined sequence and then converts to NFC for storing the derived key, which preserves its canonical equivalence classes. This is not Unicode `NFKC_Casefold` (a separate defined mapping) and does not implement locale-specific matching, collation, diacritic-insensitive search or full-text tokenization.

### 5.2 Choose equivalence by field

| Field or task | Appropriate policy example | Risk of applying a global policy |
|---|---|---|
| Original document or exact evidence | Preserve original bytes under authorization; separately derive text | Byte offsets, signatures and fidelity lost |
| Case-sensitive title search | NFC key | False negatives if normalization omitted |
| Caseless catalog search | Canonical caseless key | False matches if used as entity identity |
| Width-insensitive product search | NFKC only if explicitly approved | Circled digits or superscripts collapse |
| Machine-readable ASCII protocol identifier | Validate specified ASCII grammar | Transforming invalid characters could accept forbidden inputs |
| Passwords, tokens and cryptographic material | Follow the applicable protocol exactly; no ad hoc transforms | Credential changes or invalid verification |
| Natural-language sorting | Appropriate locale-aware collation | Code point order differs from language order |

For an exact identifier or signed record, do not normalize before checking the signature unless the signing protocol defines that exact canonicalization. For names, no choice of normalization proves two strings refer to the same person. For language models, token counts depend on the actual tokenizer and model; neither code point count nor grapheme count estimates an exact token budget. A normalized passage can change tokenization and offset alignment.

On accepted inputs, equality of keys for a fixed deterministic policy defines an equivalence relation (reflexive, symmetric and transitive). Version the policy. Every producer and consumer of its keys must agree on the sequence of transformations. A change of policy can merge existing keys; run a collision audit and plan a migration before changing a unique index. A database may have its own collation rules; do not assume its comparisons equal Python comparisons.

### 5.3 International text, confusables and security

Some visual similarities arise across scripts. A synthetic example: Latin `A` and Cyrillic `А` are different code points. Case folding and normalization alone are not spoof detection. A script restriction, identifier profile and confusable analysis may be appropriate for a specific security boundary; use maintained Unicode security tooling and an explicit allowlist where a narrow identifier grammar is appropriate. A blanket ban on every non-ASCII character is not a sensible global text policy.

Joining controls such as U+200D are meaningful in many scripts and emoji. Bidirectional controls can affect the displayed ordering of text. Unicode categories can help investigate but are insufficient to detect every dangerous or invisible string. Do not strip every `Cf` character in prose. Instead, reject or permit characters according to the field's actual contract, and display suspicious samples with escaped code points in an authorized diagnostic context. Avoid dumping personal text into logs. HTML escaping, SQL parameterization, authorization and file path validation are separate controls; NFC is not a replacement.

```python
import unicodedata as ud
latin = 'A'
cyrillic = '\u0410'
print(ascii(latin), ascii(cyrillic), latin == cyrillic)
print(ud.normalize('NFKC', latin) == ud.normalize('NFKC', cyrillic))
print(ud.category('\u200d'), ud.bidirectional('\u202e'))
print(ascii(ud.normalize('NFC', 'x\u200dy')))
```

Expected output:

```text
'A' '\u0410' False
False
Cf RLO
'x\u200dy'
```

The example escapes the control characters rather than printing them directly. `ascii()` is a debugging representation, not a sanitizer for an arbitrary output context. For diagnostics on untrusted values, bound the size and avoid including the raw value; ASCII escapes may still reveal secrets.

### 5.4 Normalized fragments do not guarantee normalized concatenation

Normalizing fragments independently and joining them is not the same as normalizing a complete field. This issue is separate from UTF-8 decoding boundaries. A chunk can decode perfectly but end just before a combining mark; composing across the boundary is then necessary.

```python
import unicodedata as ud
parts = ['e', '\u0301']
joined = ''.join(ud.normalize('NFC', part) for part in parts)
print(ud.is_normalized('NFC', joined), ascii(joined))
print(ascii(ud.normalize('NFC', ''.join(parts))))
```

Expected output:

```text
False 'e\u0301'
'\xe9'
```

For this lesson, normalize complete bounded logical fields. For streaming, use correct decoder state and a normalization algorithm that preserves cross-chunk context or frame complete fields under explicit limits. Do not assume a fixed one-character lookbehind is universally sufficient; long combining sequences are possible. File 09 owns decoder implementation; advanced stream-safe normalization algorithms are beyond this lesson.

## 6. Guided lab — bounded multilingual search keys

### 6.1 Problem and data contract

A small synthetic catalog needs exact canonical search, canonical caseless search, and an optional compatibility search. The system must preserve original text for display and return all matching record positions, never silently overwrite one record with another. This is a search utility, not authentication, account deduplication, security filtering or a full-text index.

| Contract dimension | Teaching decision |
|---|---|
| Raw input | Exact built-in `bytes`, one complete UTF-8 field, 1–64 bytes |
| Policy | Exact built-in `str` in `canonical`, `caseless`, `compatibility` |
| Decoder | Strict UTF-8; no guessing, no replacement, no automatic BOM stripping |
| Field validation | Reject empty input and category `Cc` controls; allow other categories including marks, joiners and spaces. This is not an identifier profile. |
| Canonical key | NFC, case-sensitive |
| Caseless key | NFD → default casefold → NFD → NFC |
| Compatibility key | NFKC, case-sensitive; no implicit case folding |
| Key output | Nonempty UTF-8 key, at most 128 bytes; reject if exceeded |
| Output | `(original_text, key)`; original text retained unchanged |
| Catalog | Exact built-in list with at most 32 fields; build new local result or raise, no partial publication |
| Matching | Group record positions by key; retain duplicates and original text |
| Failure | `TypeError` for wrong types, `ValueError` for invalid policy/limits/controls, `UnicodeDecodeError` for malformed UTF-8 (a `ValueError` subclass) |

These caps are chosen for a small exercise, not universal production settings. An input limit before decoding is essential; the output cap is checked after the transformation (it limits accepted key size, not the size of every intermediate allocation). The 64-byte input limits intermediate exposure here. Real services need request-body limits at the upstream transport, total work, concurrency and retention limits as well. The code has no real data, external I/O or side effects beyond caller-owned returned objects.

Data-flow architecture:

```text
raw bytes → validate type/size → strict decode → field policy
                                                │
                                                ├── original text (unchanged)
                                                └── derived key → output cap
                                                        ↓
                                       key → list of record positions
```

### 6.2 Implementation

Save the following as `unicode_keys.py` in a private scratch directory. The demonstration runs only when invoked as a script. The test file in Section 7 imports the functions. Read the contract before typing; do not copy mechanically.

```python
import unicodedata as ud

MAX_INPUT_BYTES = 64
MAX_KEY_BYTES = 128
MAX_RECORDS = 32
POLICIES = ('canonical', 'caseless', 'compatibility')


def validate_policy(policy):
    if type(policy) is not str:
        raise TypeError('policy must be str')
    if policy not in POLICIES:
        raise ValueError('unsupported comparison policy')


def make_key(raw, policy='canonical'):
    """Return original text and a bounded derived key for one UTF-8 field."""
    validate_policy(policy)
    if type(raw) is not bytes:
        raise TypeError('field must be bytes')
    if not 1 <= len(raw) <= MAX_INPUT_BYTES:
        raise ValueError('field byte length outside limit')
    original = raw.decode('utf-8', errors='strict')
    if any(ud.category(c) == 'Cc' for c in original):
        raise ValueError('control character not permitted in catalog field')
    if policy == 'canonical':
        key = ud.normalize('NFC', original)
    elif policy == 'caseless':
        decomposed = ud.normalize('NFD', original)
        folded = ud.normalize('NFD', decomposed.casefold())
        key = ud.normalize('NFC', folded)
    else:
        key = ud.normalize('NFKC', original)
    if not 1 <= len(key.encode('utf-8')) <= MAX_KEY_BYTES:
        raise ValueError('key byte length outside limit')
    return original, key


def build_index(records, policy='canonical'):
    """Return a new (originals, index) pair; invalid record aborts the build."""
    validate_policy(policy)
    if type(records) is not list:
        raise TypeError('records must be list')
    if len(records) > MAX_RECORDS:
        raise ValueError('too many catalog records')
    originals = []
    index = {}
    for position, raw in enumerate(records):
        original, key = make_key(raw, policy)
        originals.append(original)
        index.setdefault(key, []).append(position)
    return originals, index


if __name__ == '__main__':
    records = [b'Caf\xc3\xa9', b'Cafe\xcc\x81', b'CAFE',
               b'Stra\xc3\x9fe', b'STRASSE', b'\xc2\xb2', b'2']
    originals, exact = build_index(records)
    _, caseless = build_index(records, 'caseless')
    _, compatible = build_index(records, 'compatibility')
    print(ascii(originals[1]), exact['Caf\u00e9'])
    print(caseless['strasse'], compatible['2'])
    print(exact['\u00b2'], exact['2'])
```

Run `python unicode_keys.py`. Expected output:

```text
'Cafe\u0301' [0, 1]
[3, 4] [5, 6]
[5] [6]
```

### 6.3 Walkthrough and invariant

The first record contains UTF-8 bytes `43 61 66 c3 a9` (5 bytes). The second contains `43 61 66 65 cc 81` (6 bytes). Both pass the input cap and strict decoding. NFC maps their strings to the same four-code-point key `Café`; the `originals` list retains both representations. `CAFE` has no accent and remains distinct even under the caseless policy. `Straße` and `STRASSE` share a caseless key because `ß` folds to `ss`; under canonical case-sensitive search they differ. Superscript two remains separate in NFC but maps to ASCII `2` in NFKC.

For every accepted position `i`, the result contains exactly one original text, and `i` appears once in the bucket for its derived key. Multiple positions can have the same key; the function never decides that the records represent the same entity. Every published key satisfies the byte limit. Because the dictionary is local until the return, an exception aborts the result instead of exposing a partial index. The input list and byte objects are not modified. This assumes ordinary single-threaded use; concurrent mutation of the input list is outside the contract.

`type(x) is bytes` is a deliberately narrow boundary. A generic library may accept `bytes`, `bytearray` and `memoryview` using a carefully documented copy/lifetime contract; that would broaden this teaching example. The caller already allocated `raw` before the function sees it, so its size check cannot undo upstream memory allocation. No `assert` enforces a production condition.

### 6.4 Guided modifications

1. Before running, predict results for `A`, fullwidth A and Cyrillic A in each policy. Verify that canonical equivalence is not a confusable detector.
2. Add a Bengali `ক` and `কা`. Verify that the second has a vowel sign and remains distinct; do not strip marks to make it match.
3. Add `b'\xff'` to the end of the record list. Predict which exception is raised and why no index is returned. Keep the input list unchanged.
4. Try U+FDFA (a compatibility ligature) repeated four times. The input is 12 UTF-8 bytes; the expanded NFKC key exceeds 128 bytes. The function must reject it. This is a tiny bounded fixture, not a stress payload.
5. Design a separate function to accept exact ASCII protocol IDs. Keep that validation separate from the natural-language search key function. Test that fullwidth A is rejected rather than rewritten to ASCII.

## 7. Automated tests and independent verification

Write expected values by hand before reading the implementation again. A round-trip test using the same function as an oracle may hide defects. Include fixed literals with independently known code points and byte sequences. Save as `test_unicode_keys.py` next to `unicode_keys.py`.

```python
import unittest
import unicodedata as ud
from unicode_keys import make_key, build_index


class UnicodeKeyTests(unittest.TestCase):
    def test_canonical_equivalence_and_originals(self):
        self.assertEqual(make_key(b'e\xcc\x81'), ('e\u0301', '\u00e9'))
        self.assertEqual(make_key(b'\xc3\xa9'), ('\u00e9', '\u00e9'))

    def test_accent_and_case_distinctions(self):
        self.assertNotEqual(make_key(b'e')[1], make_key(b'\xc3\xa9')[1])
        self.assertNotEqual(make_key(b'A')[1], make_key(b'a')[1])
        self.assertNotEqual(make_key(b'e', 'caseless')[1],
                            make_key(b'\xc3\xa9', 'caseless')[1])

    def test_canonical_caseless(self):
        self.assertEqual(make_key(b'Stra\xc3\x9fe', 'caseless')[1], 'strasse')
        self.assertEqual(make_key(b'STRASSE', 'caseless')[1], 'strasse')
        self.assertEqual(make_key(b'\xc3\x89', 'caseless')[1], '\u00e9')
        self.assertEqual(make_key(b'\xc7\xb0', 'caseless')[1], '\u01f0')

    def test_compatibility_is_explicit(self):
        self.assertEqual(make_key(b'\xc2\xb2')[1], '\u00b2')
        self.assertEqual(make_key(b'\xc2\xb2', 'compatibility')[1], '2')
        self.assertEqual(make_key(b'\xef\xbc\xa1', 'compatibility')[1], 'A')
        self.assertNotEqual(make_key(b'A', 'compatibility')[1],
                            make_key(b'a', 'compatibility')[1])

    def test_confusables_stay_distinct(self):
        for policy in ('canonical', 'caseless', 'compatibility'):
            self.assertNotEqual(make_key(b'A', policy)[1],
                                make_key(b'\xd0\x90', policy)[1])

    def test_bengali_and_joiner_preserved(self):
        raw = b'\xe0\xa6\x95\xe0\xa6\xbe'
        self.assertEqual(make_key(raw), ('\u0995\u09be', '\u0995\u09be'))
        self.assertEqual(make_key(b'x\xe2\x80\x8dy')[1], 'x\u200dy')

    def test_invalid_utf8(self):
        for raw in (b'\xff', b'\xc3', b'\xed\xa0\x80', b'\xc0\xaf'):
            with self.subTest(raw=raw):
                with self.assertRaises(UnicodeDecodeError):
                    make_key(raw)

    def test_types_policy_and_control(self):
        for raw in ('abc', bytearray(b'abc'), None):
            with self.assertRaises(TypeError):
                make_key(raw)
        with self.assertRaises(TypeError):
            make_key(b'x', None)
        with self.assertRaises(ValueError):
            make_key(b'x', 'guess')
        for raw in (b'x\x00', b'x\n', b'\xc2\x85'):
            with self.assertRaises(ValueError):
                make_key(raw)

    def test_byte_boundaries(self):
        self.assertEqual(make_key(b'a' * 64)[1], 'a' * 64)
        self.assertEqual(make_key(b'\xc3\xa9' * 32)[1], '\u00e9' * 32)
        for raw in (b'', b'a' * 65, b'\xc3\xa9' * 33):
            with self.assertRaises(ValueError):
                make_key(raw)

    def test_expansion_limit(self):
        # U+FDFA compatibility expansion is 33 UTF-8 bytes per code point.
        raw = b'\xef\xb7\xba'
        self.assertEqual(len(make_key(raw * 3, 'compatibility')[1].encode()), 99)
        with self.assertRaises(ValueError):
            make_key(raw * 4, 'compatibility')

    def test_index_preserves_collisions(self):
        source = [b'e\xcc\x81', b'\xc3\xa9', b'e']
        before = source[:]
        originals, index = build_index(source)
        self.assertEqual(originals, ['e\u0301', '\u00e9', 'e'])
        self.assertEqual(index, {'\u00e9': [0, 1], 'e': [2]})
        self.assertEqual(source, before)

    def test_catalog_limits_and_failure(self):
        self.assertEqual(build_index([]), ([], {}))
        self.assertEqual(build_index([b'a'] * 32)[1]['a'], list(range(32)))
        with self.assertRaises(ValueError):
            build_index([b'a'] * 33)
        with self.assertRaises(ValueError):
            build_index([], 'unknown')
        with self.assertRaises(TypeError):
            build_index((b'a',))
        source = [b'a', b'\xff']
        with self.assertRaises(UnicodeDecodeError):
            build_index(source)
        self.assertEqual(source, [b'a', b'\xff'])

    def test_normal_forms_idempotent(self):
        for form in ('NFC', 'NFD', 'NFKC', 'NFKD'):
            for text in ('', 'a\u0301\u0323', '\ufb03', '\u09dc', '\u1100\u1161'):
                with self.subTest(form=form, text=text):
                    result = ud.normalize(form, text)
                    self.assertTrue(ud.is_normalized(form, result))
                    self.assertEqual(ud.normalize(form, result), result)


if __name__ == '__main__':
    unittest.main()
```

Commands: `python -m unittest -v test_unicode_keys` and `python -O -m unittest -v test_unicode_keys`. Expected: 13 test methods pass in each run; elapsed time varies. `unittest` assertion methods still enforce expectations under optimized Python. Real input validation must also remain active. If a test fails, diagnose before changing a test; do not remove it to obtain a green report.

Test strategy: positive examples establish valid cases; negative examples probe types, malformed UTF-8, controls, invalid policy, limits; boundary cases check exactly 64 and above; grouping checks collisions; idempotence checks a metamorphic property (an expected relation between outputs). These tests do not prove that Python conforms to every Unicode rule or that this lab is a hardened international identifier system.

## 8. Engineering design, complexity and operational trade-offs

Let `b` be input bytes, `n` code points and `m` output code points. Strict UTF-8 decoding consumes the input bytes and produces text; inspection visits each code point. Normalization may decompose and reorder long mark sequences and create intermediate strings. Do not promise a universal linear running time or zero allocation across Python implementations or input shapes. A single input can expand; intermediate work may exceed output size. UTF-8 encoding of the key visits its contents and allocates a byte object. Holding both source and output costs memory proportional to their representations, plus object overhead and temporary buffers. `ascii(text)` may expand output further. Avoid printing or creating large escaped dumps by default.

For `r` bounded records, the lab holds the originals, keys, dictionary buckets and `r` integer positions; total storage is proportional to retained input/output data and record count, with dictionary overhead. Hash lookups are usually efficient, but key hashing and equality have character-dependent costs; no absolute constant-time claim is made. The cap of 32 records with at most 64 input bytes per record implies at most 2,048 bytes of input payload retained by the caller, and at most 4,096 accepted UTF-8 key bytes if every record has a maximum-sized distinct key. These are encoded byte budgets, not the Python process's RAM footprint. A bounded record size without a bounded count is insufficient for a retained index.

| Design choice | Benefits | Costs / constraints |
|---|---|---|
| Normalize on ingest for a derived field | Consistent query behavior | Extra storage; migration needed when policy changes |
| Normalize at comparison time | No persistent key | Repeated work; careful cache invalidation |
| Preserve original plus derived key | Auditability, display fidelity, repeatable transforms | Storage and access-control overhead |
| Require normalized input | Simplifies some protocols | Rejects otherwise valid text; client responsibility |
| Compatibility folding | Finds more candidate matches | Merges meaningful distinctions; needs policy and collision handling |

Avoid repeated whole-string concatenation in loops for large strings. Use bounded pieces and join when appropriate. Do not normalize arbitrary slices as a substitute for a correct streaming algorithm. No timing or memory benchmarks are claimed here; Module 21 owns rigorous profiling. A performance experiment may compare bounded representative fixtures under the same interpreter and Unicode data version, but report input sizes, repetitions, measured outputs and limits rather than claiming a universal speedup.

### 8.1 Production engineering applications

| Domain | Example of using this lesson | Boundary / follow-on |
|---|---|---|
| Software engineering | Search a multilingual settings catalog using derived keys | Preserve displayed labels and define uniqueness separately |
| Data engineering | Canonicalize approved fields in an ingestion transform | Preserve lineage, version policy and count ambiguous groups |
| Backend engineering | Accept UTF-8 requests and validate identifier contracts | Enforce request limits, authorization and parameterized queries |
| DevOps / SRE | Investigate visually confusing configuration or log entries | Escape bounded diagnostic metadata; do not expose raw secrets |
| ML engineering | Consistent preprocessing of multilingual training samples | Evaluate task metrics; keep train/serve transformations identical |
| MLOps | Record preprocessing policy and UCD version with artifacts | Regression-test key changes when upgrading runtimes |
| Generative AI / retrieval | Normalize selected search fields while preserving source chunks | Track offset mappings; use actual tokenizer; measure retrieval impact |
| Agentic AI | Treat external tool text as data and inspect suspicious controls | Normalization does not neutralize prompt injection or grant authority |
| AI infrastructure | Validate UTF-8 payload length and reproducible preprocessing before batching | Byte/character/token budgets remain separate |

## 9. Systematic debugging and common pitfalls

Start by writing the exact expected comparison policy. Reproduce with the smallest synthetic strings. Compare raw bytes (if available and authorized), escaped representations, lengths and code points; inspect properties only for the problematic positions. Verify the declared encoding and error handling. Check which normalization form and case transformation were applied, in what order and at which boundary. Compare the actual key to an independently constructed literal; check intentionally distinct cases as well as equivalence. Finally add a regression test and verify no changes to raw data or downstream offsets.

| Symptom | Likely issue | Corrective action |
|---|---|---|
| Visually identical text compares unequal | Canonical difference or visual confusable | Inspect code points, test NFC; do not force all visual matches equal |
| `UnicodeDecodeError` | Malformed, incomplete or wrong-encoding bytes | Check transport/encoding contract; reject or explicitly quarantine |
| `UnicodeEncodeError` | Nonrepresentable target text or lone surrogate | Validate scalar/encoding policy; do not silently drop characters |
| `TypeError` from `normalize` | `bytes` or wrong type | Decode at boundary; check API contract |
| `ValueError` from `normalize` | Unknown form name | Use an exact supported form |
| Accents or vowel signs disappear | Unapproved mark stripping | Preserve original and use a field-specific policy |
| Two unrelated records share a key | Compatibility or case-fold collision | Keep all candidates; require a separate identity rule |
| Character budget is unexpectedly exceeded | Byte vs code-point vs grapheme vs token count | Use the specified unit and recheck after transformation |
| Mark appears detached after truncation | Code-point slicing through a grapheme | Use grapheme-aware segmentation if UI semantics require it |
| Normalized fragments join into non-NFC text | Composition/reordering across boundary | Normalize the complete bounded field |
| File header length no longer matches | Re-encoded normalized payload has a new length | Recompute byte count before serialization |
| Search changes after an upgrade | UCD, collation or transformation policy changed | Compare versioned fixtures; audit collisions and migrate |

Common anti-patterns: calling `.decode()` on `str`; assuming UTF-8 automatically normalizes; using `lower()` for all caseless matching; treating `NFKC` as sanitization; using `unicodedata.name()` prefixes to implement complete script classification; rejecting all format characters in all languages; using `assert` for input checks; comparing normalized hashes to establish original-byte identity. Each mistakes a representation operation for a larger application contract.

## 10. Independent coding exercises (no AI for the first attempt)

For every exercise, write inputs, outputs, limits and error behavior before implementation. Predict the expected results, code it from scratch, create normal and negative tests, and record the actual run. These tasks intentionally omit full solutions. Review the cues only after attempting.

### Exercise 1 — Unicode inspector (foundation)

Implement `inspect_text(text)` for a `str` of at most 32 code points. Return a list of rows with index, `U+...`, name (default for unnamed), category, CCC and UTF-8 byte length for that one code point. Reject lone surrogates with an explicit or strict encoding error. For `e\u0301`, expect two rows, U+0065 and U+0301, byte lengths 1 and 2. For `ক`, expect U+0995, category `Lo`, 3 bytes. Test empty string, wrong type, 32 and 33 code points, and a surrogate. Do not claim each row is a grapheme.

Hint: iterate over the string with `enumerate`, use `ord` and `ud.name(c, '<unnamed>')`. The total row-byte lengths equal the strict UTF-8 length of the entire string when all scalar values are valid.

### Exercise 2 — Four-form comparison (foundation/intermediate)

Write `compare_forms(a, b)` accepting two complete strings, each at most 32 code points and strict UTF-8 encodable. Return a mapping with exact equality and equality under NFC, NFD, NFKC and NFKD. For `é` vs `e\u0301`, exact is false and all four normalized comparisons are true. For `²` vs `2`, exact, NFC and NFD are false; both K forms are true. For Latin A vs Cyrillic A all are false. Test invalid types and excessive length. Do not implement visual comparison.

Hint: use a single tuple of supported forms and a loop; expected values should be fixed independent literals, not derived using your own comparator.

### Exercise 3 — Unicode-aware caseless search (intermediate)

Implement a pure function `canonical_caseless_equal(a, b)` on bounded valid strings. Use the canonical caseless relation described in Section 5; test `Straße` vs `STRASSE`, `É` vs `e\u0301`, `I` vs `ı` (false under default folding), `i` vs `İ` (false), and `e` vs `é` (false). Include the U+01F0 example and compare normalized outputs of your independent key function. Explain why default Unicode matching is not Turkish locale matching.

### Exercise 4 — Byte-budget validator (intermediate)

Write `prepare_field(raw)` using a 16-byte input and 24-byte output budget, strict UTF-8 and NFC. Return original text, normalized text, original byte count and normalized byte count. For `b'e\xcc\x81'`, expect original count 3 and output count 2. Check 16 ASCII bytes, 17 ASCII bytes, eight `é` values, nine `é` values, malformed input, and a canonical expansion such as U+0344. Decide whether empty is allowed and document that choice. Test six U+0344 characters (12 input bytes, 24 output bytes) and seven (14 input bytes, 28 output bytes, rejected). Each U+0344 canonically decomposes to U+0308 U+0301, two two-byte UTF-8 code points. Verify these counts independently. Use explicit runtime checks, not assertions.

### Exercise 5 — Compatibility collision audit (advanced within scope)

Given at most 16 synthetic records (each at most 64 UTF-8 bytes), produce groups of record IDs that collide under NFKC but not under NFC. Preserve originals; a group qualifies only if it contains at least two distinct NFC keys. Example records: `A`, `Ａ`, `²`, `2`, `é`, `e\u0301`; expected qualifying groups are the A pair and the 2 pair, not the accent pair. Reject malformed input before returning any report. Use a 128-byte normalized-output cap. Test duplicate identical raw inputs, empty list, and a compatibility expansion rejection.

Hint: group by compatibility key, then compare the set of canonical keys in each bucket. Do not use a single dict value that silently overwrites a prior row.

### Exercise 6 — Regression and boundary reasoning (advanced within scope)

Construct an independent test suite for Section 6 without copying its tests verbatim. Include the concatenation counterexample, Hangul composition, Bengali composition exclusion, different CCC classes, an overlong UTF-8 sequence, default case folding distinction and exact count limits. In your own scratch copy temporarily remove the output-cap check, run the relevant test and verify it fails. Restore the original check and rerun the suite. Never alter a canonical curriculum file or remove an inconvenient test. Explain the difference between mutation testing of your scratch copy and evidence of full correctness.

## 11. Mini-project — multilingual catalog quality auditor

### 11.1 Problem and requirements

A fictional catalog contains labels from different scripts. Build a small local utility that identifies canonical-equivalent duplicates, additional caseless candidates and additional compatibility candidates while maintaining the original label. It must not make irreversible deduplication decisions. Use standard library only; no external datasets or personal names. This mini-project is lesson-level practice, not a replacement for the module project.

Create a scratch `catalog_audit.py` and `test_catalog_audit.py`. Use a list of `(id, raw_bytes)` tuples; IDs are distinct positive integers, not booleans. At most 16 records, 1–64 input bytes each, with at most 128 output bytes per derived key. Reject malformed UTF-8, Cc controls, invalid IDs and duplicate IDs. Preserve original order in lists. A group contains at least two distinct IDs; an “additional” group requires two distinct canonical keys. Report each policy's groups separately (overlap is possible). No files need be written; return a dictionary. If you optionally serialize a synthetic report, choose UTF-8 explicitly and exclusive creation in a private temporary directory. Do not expose raw data in failure diagnostics.

### 11.2 Fixture and expected acceptance behavior

| ID | Raw UTF-8 hex | Original representation |
|---:|---|---|
| 1 | `65 cc 81` | `e\u0301` |
| 2 | `c3 a9` | `é` |
| 3 | `65` | `e` |
| 4 | `53 74 72 61 c3 9f 65` | `Straße` |
| 5 | `53 54 52 41 53 53 45` | `STRASSE` |
| 6 | `c2 b2` | `²` |
| 7 | `32` | `2` |
| 8 | `41` | Latin A |
| 9 | `d0 90` | Cyrillic A |
| 10 | `ef bc a1` | Fullwidth A |

Expected canonical group: `[1, 2]`. Additional caseless group: `[4, 5]`. Additional compatibility groups: `[6, 7]`, `[8, 10]`. ID 3 does not join the accented pair. ID 9 does not join Latin A. Original representations remain unchanged. The report counts 10 processed records; all 10 originals are available in ID/input order. Group counts are not a count of distinct people, identities or products. If any record is invalid, fail the whole build and return no report.

### 11.3 Implementation steps and architecture

1. Write a short data contract and a decision record explaining why each policy exists, how collisions are presented, and why identity is not inferred.
2. Implement a narrow validator for IDs and the record collection; define clear exceptions.
3. Reuse the concept of bounded derived-key functions, but implement the grouping logic independently. Separate field validation from policy calculation and report assembly.
4. Use dictionaries keyed by the appropriate policy. Track original values and canonical keys for each group; preserve list order.
5. Run independent fixture checks. Add boundary cases: 16 vs 17 records, duplicate IDs, Boolean ID, invalid UTF-8, invalid type, invalid control, key expansion and empty catalog.
6. Review the output: verify each returned ID maps to its original input, no record disappears and additional groups satisfy the distinct-NFC-key requirement.
7. Record the exact environment, command, expected and actual outputs, test count, failure cases and unresolved limitations. Run in both normal and optimized Python. Demonstrate the effect of changing the normalization policy and explain why a search decision is not an identity decision.

Completion criteria: all listed fixture groups exact; no raw input mutation; every invalid record causes a documented exception; all caps enforced; original text retained; no unauthorized I/O; tests verify distinct as well as equivalent pairs; independent implementation and explanation without AI. The project is complete only when you provide observed evidence, not when you read these requirements.

## 12. Knowledge assessment and mastery gate

Answer before reading the cues below. For practical questions write a small runnable demonstration. Use spaced repetition: repeat weak items the following day and approximately a week later.

1. What is a Unicode scalar value, and why can Python contain a non-scalar code point?
2. How many code points and UTF-8 bytes are in `e\u0301`? What are its NFC values?
3. Why does U+1F600 require two UTF-16 units but one Python code point?
4. Describe canonical decomposition, ordering and composition. What does K add?
5. Why does NFD not remove accents? Why is NFC not guaranteed to shorten text?
6. Explain why `NFKC('²')` and `NFC('²')` differ, and why the change can matter.
7. What does `ud.combining(c)` measure? Why is it not a grapheme test?
8. Compare `lower()` and `casefold()` for German sharp S.
9. Why normalize before and after folding for canonical caseless matching?
10. Explain why code point ordering is not locale-aware collation.
11. Why does strict UTF-8 decoding not guarantee that the intended encoding was used?
12. Why do NFC and NFKC not make text secure? Give a confusable example.
13. Why is normalizing each chunk separately not sufficient for a normalized stream?
14. Why must a binary length prefix be recomputed after text changes?
15. How can a search key collision be reported without merging records?
16. Why must input size, output size and total record count be bounded separately?
17. What is the difference between a code point count and grapheme segmentation? Does Python 3.13 have a full standard-library grapheme iterator?
18. What information must you record when upgrading a runtime used to produce persistent keys?

Answer cues: (1) non-surrogate code point; Python `str` can hold surrogates that strict UTF-8 rejects. (2) 2 and 3, then 1 and 2. (3) supplementary scalar, surrogate pair in UTF-16. (4) mapping, eligible mark ordering, permitted composition; K includes compatibility mappings. (5) decomposition preserves marks; exclusions or expansion prevent a shortest guarantee. (6) superscript distinction is lost in K form. (7) canonical combining class; spacing marks and other cluster rules cannot be inferred from it. (8) fold maps ß to ss. (9) canonical-equivalent input and folds that introduce decomposed sequences. (10) lexical order lacks locale tailoring. (11) multiple codecs can accept same bytes with different meanings. (12) Latin/Cyrillic A remain different; security policy is separate. (13) boundary composition/order. (14) byte count changes. (15) bucket all IDs; preserve originals. (16) expansion and aggregate retention. (17) user-perceived cluster approximation; no full iterator in baseline stdlib. (18) Python/UCD/policy versions, fixtures, collisions, migration decision and observed outcomes.

### 12.1 Mastery checklist (proposed lesson gate)

- [ ] Explain the representation layers and correctly compute all six rows in Section 2.3.
- [ ] Independently reproduce all four forms and demonstrate intentionally distinct pairs.
- [ ] Explain canonical ordering, Bengali exclusion, Hangul composition and chunk boundary behavior.
- [ ] Explain casefold expansion, locale limits, grapheme limits and confusable risk without assistance.
- [ ] Run all 13 guided tests normally and under optimization; retain the commands and actual outcomes.
- [ ] Complete the six exercises with independent code and negative tests, including a regression detection demonstration.
- [ ] Complete the mini-project fixture and failure checks without modifying the original curriculum tree.
- [ ] Defend your chosen transformation policy, limits, original-data preservation and collision handling without AI.

Suggested threshold: all critical safety and correctness checks must pass, and all conceptual gaps must be remediated. No aggregate score can compensate for a failed critical boundary check. If blocked, isolate the failing fixture, revisit the relevant section, correct your implementation, rerun regression tests and explain the failure in your own words.

### 12.2 Evidence and AI-assisted coding verification

Record the date, Python version and executable, `unicodedata.unidata_version`, platform, policy name/version, input fixture hex, expected and actual output, test command, test count, failures and remediation. Use synthetic data only. Keep the implementation and tests in your scratch workspace. Do not claim a passing result from expected output alone. If using AI after your independent attempt, review any suggested changes line by line, preserve your original test suite, challenge any claim of universal equivalence, check unexpected transformations, rerun tests and implement one unseen variation without assistance. An AI review is not independent learner mastery or an independent human approval.

## 13. Compatibility, limitations and next topics

Python 3.13 uses UCD 15.1.0 for `unicodedata`; verify locally rather than assuming every Python version has the same data. `str.casefold()` has been available since Python 3.3; `unicodedata.is_normalized()` since 3.8. Normalization stability protects established assigned-character text across Unicode versions under the standard's conditions, but newer versions may add characters and change some properties or segmentation/case data. Record policy and database versions for persistent comparisons. Terminal glyph support varies by font and OS; the escaped demonstrations avoid reliance on rendering. Filenames and filesystem normalization behavior depend on filesystem/OS; do not normalize filesystem paths indiscriminately.

Next: [04 — advanced regular expressions](04-advanced-regular-expressions.md) builds on character classes, explicit text contracts and safe bounded processing. [05 — difflib, textwrap and string utilities](05-difflib-textwrap-and-string-utilities.md) examines heuristic sequence comparison and formatting. [09 — text/binary boundaries and stream decoding](09-text-binary-boundaries-and-stream-decoding.md) handles incremental decode state. The [module project](../Projects/01-unicode-and-binary-record-parser.md) uses its existing `Q1` binary layout, 64-byte payload maximum, strict UTF-8 and NFC for the chosen field. Its length remains the payload's original byte length, not the normalized length. This lesson neither changes that format nor claims the project is implemented. Advanced security profiles, locale collation, grapheme implementation, text search algorithms, performance measurement and NLP/ML-specific tokenization belong to their later modules or disciplines.
