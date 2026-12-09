# 09 — Strings, Indexing, Slicing and Formatting

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC03-Strings-and-Text-Operations  
**Position:** 232/309 · Module 09/29  
**Baseline:** Python 3.12; standard library only.

## 1. Purpose and prerequisites

Text is an essential data type: file names, model identifiers, document excerpts, API messages, prompts and experiment labels all contain text. A program must extract the right portion of text without corrupting its meaning and present values without changing their underlying data.

You should already understand input–process–output, name binding, `None`, `len()` at an introductory level, console formatting, integer arithmetic and expression evaluation. Before continuing, independently explain why `input()` returns a string, why `12` differs from `'12'`, and why formatting `3.125` to two decimal places does not change the numeric object. Revisit lessons 03, 04, 06 and 07 if needed. This lesson does not require loops, user-defined functions, exception handling or external packages.

### Learning outcomes

By the end you should be able to:

- Create strings with appropriate quoting, escaping and multiline literals.
- Explain Unicode code points, UTF-8 bytes and user-perceived characters as different units.
- Predict positive and negative indexes, slice boundaries, default bounds and signed steps.
- Distinguish invalid indexing from valid empty slicing.
- Explain immutability, rebinding and why text transformations do not mutate an existing string.
- Compose text using concatenation, repetition, interpolation and format specifications.
- Design and independently verify a bounded, fixed-layout text extraction and reporting script.
- Recognize when character slicing is unsuitable for byte protocols, display truncation, security or LLM token limits.

### Working method

Save each numbered example into a separate UTF-8 `.py` file in a local practice directory. Run `python --version` (or your configured `python3` / `py -3.12` command), then `python example.py`. Use the same interpreter throughout. The outputs below are expected results, not evidence that you personally ran the examples. For each, write your prediction first, run it, compare, explain any discrepancy and change one input. Negative examples intentionally raise exceptions; run them separately and continue only after understanding the diagnostic. Exception wording may vary, so the required outcome is the exception class, not exact traceback text. Use synthetic labels only; never paste customer data, credentials or real prompts into practice outputs.

## 2. What a string actually is

A Python `str` is an immutable, ordered sequence of Unicode code points. Ordered means that a position identifies a particular element. Immutable means that after creation, the sequence cannot be edited in place. A single indexed element is itself a `str` of length one; Python has no separate built-in character type.

The quotes used to write a literal are delimiters in source code, not automatically part of the value. A string may contain digits, whitespace, punctuation, line breaks, non-Latin scripts or no elements at all. A numeric-looking string still represents text until converted.

### Example 01 — Values and types

```python
text = '232'
number = 232
empty = ''
print(type(text).__name__, type(number).__name__)
print(text == number)
print(len(empty), repr(empty))
```

Expected stdout:

```text
str int
False
0 ''
```

The empty string is present text of length zero, not `None`. A space is a real element: `len(' ')` is one. Do not conflate absent input with empty input or a string containing spaces.

## 3. String literals and escaping

Choose single or double quotes to minimize escaping. Triple quotes permit source newlines; indentation and newlines inside the literal may become part of the value. Adjacent literals in source can be combined by the compiler; use `+` to concatenate expressions at runtime. Use explicit escapes when a character would otherwise conflict with the delimiter or needs a visible notation in source.

### Example 02 — Quotes, newlines and tabs

```python
single = 'model "A"'
double = "engineer's note"
multiline = '''first
second'''
print(single)
print(double)
print(repr(multiline))
print(repr('A\tB\nC'))
```

Expected stdout:

```text
model "A"
engineer's note
'first\nsecond'
'A\tB\nC'
```

`print()` displays the text; `repr()` provides a diagnostic representation that exposes escapes and delimiters. It is not a universal serialization or sanitization mechanism.

| Escape in a regular literal | Meaning |
|---|---|
| `\n` | Line feed |
| `\t` | Horizontal tab |
| `\r` | Carriage return |
| `\\` | Backslash |
| `\'`, `\"` | Quote characters |
| `\u00e9` | Unicode code point U+00E9 |
| `\U0001f600` | Unicode code point U+1F600 |

### Example 03 — Raw strings and literal concatenation

```python
regular = 'C:\\lab\\new'
raw = r'C:\lab\new'
label = ('model-' 'v2')
print(regular == raw)
print(repr(raw))
print(label)
```

Expected stdout:

```text
True
'C:\\lab\\new'
model-v2
```

A raw literal usually preserves backslashes instead of interpreting escapes. Its source still obeys delimiter rules: it cannot end in an odd number of backslashes immediately before its closing quote. Raw strings do not automatically make a file path valid, make regular expressions safe, or disable all Python syntax rules. Use a path library in later filesystem work.

### Example 04 — Invalid literal (intentional failure)

```python
text = r'C:\lab\'
```

Expected exception: `SyntaxError` (no stdout). The delimiter cannot terminate this raw literal. Correct it using a regular literal with escaped backslashes, or construct a value from valid parts. A syntax error prevents a script from executing, as learned in lesson 02.

## 4. Unicode: code points, encodings and grapheme clusters

Unicode assigns numeric identifiers (code points) to textual elements. For example, `A` has code point U+0041 and `é` can be represented as U+00E9. An encoding translates text to bytes for a file, network interface or another binary boundary. UTF-8 represents Unicode scalar values with variable-length byte sequences. Python `str` is not a UTF-8 byte buffer; its indexes count code points, not encoded bytes.

A grapheme cluster is a sequence of one or more code points that often corresponds to a user-perceived character. Combining accents, emoji sequences and many scripts make the distinction important. A grapheme cluster is also not necessarily one terminal column: font, terminal and rendering behavior matter.

### Example 05 — Code points versus bytes

```python
text = 'A\u00e9\U0001f600'
encoded = text.encode('utf-8')
print(len(text), len(encoded))
print(ord(text[0]), hex(ord(text[1])), hex(ord(text[2])))
print(encoded.hex())
print(encoded.decode('utf-8') == text)
```

Expected stdout:

```text
3 7
65 0xe9 0x1f600
41c3a9f09f9880
True
```

Trace: ASCII `A` occupies one UTF-8 byte; U+00E9 occupies two; U+1F600 occupies four. The total is seven bytes, but the string has three code points. `ord()` maps a one-code-point string to its integer code point; `chr()` performs the reverse operation for valid code point integers.

### Example 06 — Visually similar text, different sequence

```python
precomposed = '\u00e9'
combining = 'e\u0301'
print(len(precomposed), len(combining))
print(precomposed == combining)
print(ascii(combining[:1]), ascii(combining[1:]))
print(chr(65))
```

Expected stdout:

```text
1 2
False
'e' '\u0301'
A
```

The two forms may look identical but do not compare equal as raw sequences. A slice can separate a combining accent from its base letter. Unicode normalization and grapheme-aware segmentation are separate tasks; blindly deleting accents or changing identifiers is not a safe universal normalization policy.

### Example 07 — Encoding boundary failure

```python
encoded = '\u00e9'.encode('utf-8')
print(encoded[:1].decode('utf-8'))
```

Expected exception: `UnicodeDecodeError` (no stdout). The first byte of the two-byte encoding is incomplete. A byte limit must be handled by encoding-aware logic; do not discard malformed bytes silently to conceal defects.

### Internal representation: language guarantee versus implementation

Python guarantees the sequence behavior of `str`, not a particular memory layout. CPython uses a flexible representation that can select a one-, two- or four-byte internal code-unit width according to the contents. ASCII has a compact special case. This is not the same as storing UTF-8 bytes, and object headers, caching and allocation details add overhead. Do not infer process memory consumption from `len(text)` or UTF-8 length alone. Do not rely on whether an interpreter reuses a particular string object.

For ordinary CPython strings, length and direct integer indexing are constant-time operations in the usual algorithmic model; constructing a nontrivial slice normally requires work and storage proportional to the selected length. A full slice or other special cases may reuse a string object. These are implementation-oriented complexity expectations, not performance benchmark results or cross-interpreter guarantees.

## 5. Indexing: selecting exactly one element

For `text = 'python'`:

```text
positive index:  0   1   2   3   4   5
                 p   y   t   h   o   n
negative index: -6  -5  -4  -3  -2  -1
```

For length `n`, positive indexes range from zero through `n-1`; negative indexes range from `-n` through `-1`. Negative index `i` refers to position `n+i`. `-0` is just zero. Empty strings have no valid single-element index.

### Example 08 — Positive and negative indexing

```python
text = 'python'
print(text[0], text[2], text[-1], text[-6])
print(type(text[0]).__name__, len(text[0]))
print(text[-0])
```

Expected stdout:

```text
p t n p
str 1
p
```

### Example 09 — Off-by-one error

```python
text = 'python'
print(text[len(text)])
```

Expected exception: `IndexError` (no stdout). The last valid positive index is five, not six. Use `text[-1]` only when nonempty input is guaranteed.

### Example 10 — Empty input failure

```python
text = ''
print(text[-1])
```

Expected exception: `IndexError` (no stdout). Establish a nonempty contract or use a slice when a missing suffix should become empty text. That choice changes the contract; it is not simply a workaround.

### Example 11 — Wrong index type

```python
text = 'python'
print(text[1.0])
```

Expected exception: `TypeError` (no stdout). A float representing a whole number is not a valid integer index. Avoid blindly converting arbitrary indexes with `int()` because truncation can hide invalid input. Boolean values can serve as indexes due to their integer subtype relationship, but should not be accepted as numeric positions in a strict external contract.

## 6. Slicing: selecting a subsequence

Syntax: `text[start:stop:step]`. All three fields are optional. The stop boundary is excluded; the start is included if it is a valid selected position. For positive step the defaults are start zero, stop length and step one. Python clips out-of-range slice bounds rather than raising `IndexError`. Slicing with step zero is invalid.

Think in boundaries rather than elements:

```text
boundary: 0   1   2   3   4   5   6
          | p | y | t | h | o | n |
              [-----------)
               text[1:4] = 'yth'
```

The interval `[1, 4)` has length three and selects indexes 1, 2, 3. This convention makes adjacent non-overlapping slices straightforward: `text[:k] + text[k:]` reconstructs the string for an integer split boundary `k` (including clipped bounds).

### Example 12 — Half-open slices and omitted bounds

```python
text = 'python'
print(text[1:4])
print(text[:3], text[3:])
print(text[:3] + text[3:] == text)
print(text[:])
```

Expected stdout:

```text
yth
pyt hon
True
python
```

### Example 13 — Negative bounds and clipping

```python
text = 'python'
print(text[-4:-1])
print(repr(text[99:]), repr(text[-99:2]))
print(repr(text[4:2]), repr(''[:5]))
```

Expected stdout:

```text
tho
'' 'py'
'' ''
```

`-4` becomes 2 and `-1` becomes 5; indexes 2, 3, 4 are selected. A start beyond the end, or a positive-step slice with start at or after stop, yields empty text. Clipping can conceal malformed fixed-width records: a short field is not proof that a record is valid.

### Example 14 — Positive step

```python
text = 'python'
print(text[::2])
print(text[1:6:2])
print(text[2:5:10])
```

Expected stdout:

```text
pto
yhn
t
```

Trace `text[1:6:2]`: start at 1; select 1, 3 and 5; the next position 7 is beyond stop. The step changes positions visited, not the number of elements to return.

### Example 15 — Negative step and omitted stop

```python
text = 'python'
print(text[::-1])
print(text[4:1:-1])
print(text[2::-1])
print(repr(text[2:-1:-1]))
```

Expected stdout:

```text
nohtyp
oht
typ
''
```

With a negative step, the omitted start means the final element, and the omitted stop means the boundary before index zero. Explicit `-1` is normalized to the last actual element; it is not the same as that omitted stop. `text[4:1:-1]` selects indexes 4, 3, 2 and excludes index 1. Reversing code points does not reliably reverse grapheme clusters or bidirectional display text.

### Example 16 — Zero step (intentional failure)

```python
text = 'python'
print(text[::0])
```

Expected exception: `ValueError` (no stdout). A zero step cannot progress through positions.

### Example 17 — Inspecting normalized slice bounds

```python
text = 'python'
selection = slice(-99, 99, 2)
print(selection.indices(len(text)))
print(text[selection])
print(slice(None, None, -1).indices(len(text)))
```

Expected stdout:

```text
(0, 6, 2)
pto
(5, -1, -1)
```

`slice()` constructs a slice object. `indices(n)` produces normalized bounds suitable for traversing positions (later taught with `range`). Do not paste the normalized reverse triple directly into a new string slice: the explicit `-1` would be normalized again. This is an inspection tool, not a required technique for ordinary extraction.

### Predict before running: slice table

| Expression for `s = 'python'` | Selected indexes | Result |
|---|---|---|
| `s[2:5]` | 2, 3, 4 | `tho` |
| `s[:2]` | 0, 1 | `py` |
| `s[-2:]` | 4, 5 | `on` |
| `s[5:0:-2]` | 5, 3, 1 | `nhy` |
| `s[2:2]` | none | `''` |
| `s[3:0]` | none | `''` |

When debugging, explicitly write the normalized start, stop, direction and selected positions. If the step is positive, keep selecting while the index is less than stop; if negative, keep selecting while the index is greater than stop. The stop is always excluded.

## 7. Immutability and composition

Strings cannot be edited at a position. Create the desired text and bind a name to it. If two names refer to the original string, changing one binding does not modify the other. This is the same name-binding principle introduced in lesson 03.

### Example 18 — Invalid mutation

```python
text = 'cat'
text[0] = 'b'
```

Expected exception: `TypeError` (no stdout).

### Example 19 — Constructing a modified value

```python
original = 'cat'
saved = original
original = 'b' + original[1:]
print(original, saved)
original += '!'
print(original, saved)
```

Expected stdout:

```text
bat cat
bat! cat
```

Augmented assignment does not mutate a string's existing sequence. The resulting value is bound to the target. Object reuse is an implementation detail; test values with equality, not `is`.

### Example 20 — Concatenation, repetition, membership

```python
prefix = 'run'
number = 7
print(prefix + '-' + str(number))
print('-' * 5)
print(repr('x' * 0), repr('x' * -2))
print('run' in 'run-007', 'RUN' in 'run-007')
print('' in prefix)
```

Expected stdout:

```text
run-7
-----
'' ''
True False
True
```

`+` combines strings, `*` repeats a string an integer number of times, and membership tests whether a substring occurs. Empty substring membership is true, so reject an empty search term if the domain does not allow it. Detailed searching and joining belong to lesson 10. For large text construction, repeated concatenation can repeatedly copy intermediate content and become quadratic in total output length in the general case; CPython may optimize particular patterns, so no universal timing claim is made. Avoid unbounded repetition and externally supplied huge widths.

### Example 21 — Mixed-type concatenation

```python
print('run-' + 7)
```

Expected exception: `TypeError` (no stdout). Convert explicitly or interpolate the numeric value with a format specification.

## 8. Formatting strings: separating content and presentation

A format operation produces a string. It does not change the source numeric or textual value. Prefer f-strings when a known template and local expressions make the intent clear; use `str.format()` when a trusted template is stored separately, and `format()` for one value. Existing code may use `%` formatting; read it without assuming it has the same mini-language. Lesson 04 covered console output; here the goal is constructing text values to pass between components.

### Example 22 — Expressions, braces and result type

```python
model = 'encoder'
count = 7
message = f'{model}: {count + 1:04d} {{ready}}'
print(message)
print(type(message).__name__, count)
```

Expected stdout:

```text
encoder: 0008 {ready}
str 7
```

A replacement field `{expression!conversion:format_spec}` evaluates the expression, optionally converts it, then formats it. The expression is evaluated at runtime. Doubled braces in literal text produce one literal brace. `!s` uses `str()`, `!r` uses `repr()` and `!a` uses `ascii()` before formatting. F-string expressions execute as Python expressions in the source program; inserted string data is not recursively interpreted as code.

### Example 23 — String width, fill, alignment and precision

```python
name = 'encoder'
print(f'|{name:<10}|')
print(f'|{name:>10}|')
print(f'|{name:*^11}|')
print(f'|{name:.3}|')
print(f'|{name:3}|')
```

Expected stdout (spaces are significant):

```text
|encoder   |
|   encoder|
|**encoder**|
|enc|
|encoder|
```

Width is a minimum field size, not a maximum. A string precision limits the number of code points copied into the formatted field; it does not guarantee grapheme or byte safety. `<` left-aligns, `>` right-aligns, `^` centers; the character before an alignment symbol can specify fill. For numeric values, precision has a type-dependent meaning (for example, decimal places with `f`).

### Example 24 — Numeric values in a text record

```python
count = 1250
score = 0.875
latency = 12.375
print(f'count={count:,}; score={score:.1%}; latency={latency:.2f} ms')
print(f'{count:06d}', f'{count:x}')
print(latency)
```

Expected stdout:

```text
count=1,250; score=87.5%; latency=12.38 ms
001250 4e2
12.375
```

The displayed latency is rounded; the numeric value is unchanged. Percentage formatting multiplies the value by 100 for presentation, so `0.875` denotes 87.5% in this contract. Do not format model evaluation values before applying numerical acceptance thresholds.

### Example 25 — Diagnostic representation and dynamic width

```python
text = 'a\nb'
width = 6
print(f'|{"xy":>{width}}|')
print(f'{text!r}')
print(f'{"é"!a}')
print(f'{width=}')
```

Expected stdout:

```text
|    xy|
'a\nb'
'\xe9'
width=6
```

Dynamic formatting fields are useful for known bounded widths. Diagnostic conversion can help expose hidden line breaks, but it is not redaction, HTML escaping or a substitute for a structured log encoder. The source uses Python 3.12-compatible f-string syntax.

### Example 26 — Alternative formatting APIs

```python
name = 'encoder'
count = 7
print('{name}:{count:03d}'.format(name=name, count=count))
print(format(count, '03d'))
print('%s:%03d' % (name, count))
```

Expected stdout:

```text
encoder:007
007
encoder:007
```

The template determines the substitution positions and presentation. Never treat arbitrary external text as a trusted format template: `str.format()` fields can access attributes and items, and excessive widths can consume resources. Keep templates application-owned; pass external values as data. Never use `eval()` to interpolate text. Use context-appropriate escaping or parameterization for SQL, HTML, shell commands and structured formats; f-strings themselves are not protection against injection.

### Example 27 — Invalid format specification

```python
print(f'{"encoder":d}')
```

Expected exception: `ValueError` (no stdout). The `d` presentation code is for integers, not strings. Check the data type and format specification before changing values.

## 9. Guided implementation — Fixed-layout experiment label

### Problem and contract

A synthetic upstream service supplies an ASCII experiment identifier `ML-2026-0042` and a numeric latency in milliseconds. Extract the two-character project, four-character year and four-character run number; format a readable summary. The label is exactly 12 ASCII code points, with hyphens at indexes 2 and 7. The project is uppercase ASCII letters; year and run fields are ASCII digits. Year and run are identifiers, not numbers to perform arithmetic on: preserve leading zeros. Latency must be a finite, nonnegative number in milliseconds. For this introductory version, the caller supplies valid inputs; the script reports a structural diagnostic, but does not implement complete rejection. Full character-class validation, control flow and exception handling belong later. Do not deploy the example as an input validator.

### Design before coding

```text
Record:     M L - 2 0 2 6 - 0 0 4 2
Indexes:    0 1 2 3 4 5 6 7 8 9 10 11
Project:   [0:2]
Year:      [3:7]
Run:       [8:12]
```

IPO: read supplied variables → check length and separators with slices → extract fixed-width fields → construct display string → print diagnostic and result. Slices are used in the structural check so that short input does not crash. A failed diagnostic must prevent publication in a real system; this lab intentionally shows why the report alone is insufficient.

### Example 28 — Reference script

```python
record = 'ML-2026-0042'
latency_ms = 12.375
structural_ok = len(record) == 12 and record[2:3] == '-' and record[7:8] == '-'
project = record[:2]
year = record[3:7]
run = record[8:12]
summary = f'{project}/{year}/{run} | latency={latency_ms:.2f} ms'
print(f'structure={structural_ok}')
print(summary)
```

Expected stdout:

```text
structure=True
ML/2026/0042 | latency=12.38 ms
```

### Guided verification matrix

Change only the input variables between runs. Write the expected diagnostic and exact summary before executing. In the table, latency stays 12.375 unless specified. `structure=True` only means length and separators passed, not complete semantic validation.

| Record / latency variation | Expected diagnostic | Expected summary or observation |
|---|---|---|
| `AI-2025-0000` / `0.0` | True | `AI/2025/0000` with latency `0.00 ms` |
| `ML-2026-042` | False | `ML/2026/042` with latency `12.38 ms`; short field |
| `ML_2026-0042` | False | `ML/2026/0042` with latency `12.38 ms`; extraction hides wrong delimiter |
| empty string | False | `//` with latency `12.38 ms` |
| `ml-2026-0042` | True | `ml/2026/0042` with latency `12.38 ms`; violates uppercase policy |
| `ML-20X6-0042` | True | `ML/20X6/0042` with latency `12.38 ms`; violates digit policy |
| `\u00c9L-2026-0042` (actual U+00C9) | True | `ÉL/2026/0042` with latency `12.38 ms`; violates ASCII policy |
| `ML-2026-0042` / `-1.0` | True | `ML/2026/0042` with latency `-1.00 ms`; violates latency policy |

A successful slice or well-formatted result is not sufficient evidence of valid input. Explain where complete validation would be placed (before extraction or publication, according to the interface), what rules are missing, and how an invalid record should be rejected without exposing its raw contents. Do not add unstudied exception-handling syntax just to finish this exercise.

### Independent guided variation

Without copying the existing extraction expressions, design a label `GPU:003:AB` with three-character device kind, three-character index and two-character suffix. Use `:` as separator and display the fields as `|KIND|INDEX|SUFFIX|`, with the kind left-aligned in a minimum-width six-character field. Preserve zero padding. Predict the full output for `GPU:003:AB` and `GPU:003:A`, then implement and record observations. Explain why formatting width is not a substitute for validating input length.

## 10. Independent exercises (no complete solutions supplied)

Work without AI or copying the guided solution on the first attempt. Use assignments, comparisons, indexing, slicing and formatting; loops and functions are not required. Each exercise is a separate script. Keep expected results in your notes and actual observations in a separate column. Use a maximum of 100 code points per practice string and bounded format widths.

### Exercise A — Sequence inspector

Given `text` as a string, display exactly these lines using `repr()` for extracted text: `length=N`, `first=...`, `last=...`, `middle=...`, `reverse=...`. Use slices for first and last (at most one code point), and select the middle by excluding the first and last positions. Reverse by code point. Do not use string methods for extraction. Treat empty and single-character inputs explicitly in your predictions.

| Input | length | first | last | middle | reverse |
|---|---:|---|---|---|---|---|
| `python` | 6 | `'p'` | `'n'` | `'ytho'` | `'nohtyp'` |
| `A` | 1 | `'A'` | `'A'` | `''` | `'A'` |
| empty | 0 | `''` | `''` | `''` | `''` |
| `AB` | 2 | `'A'` | `'B'` | `''` | `'BA'` |
| ` A ` | 3 | `' '` | `' '` | `'A'` | `' A '` |

Additional negative drill: replace the safe last extraction with direct `[-1]`, run the empty case separately and record the exception. Restore the original contract and rerun all cases. Explain why a slice may be appropriate here but not for a mandatory field.

### Exercise B — Bounded experiment display

Given a textual name, integer step and finite numeric score (caller guarantees a valid range 0 through 1), build exactly one line: `|NAME|STEP|SCORE|`. The name occupies a six-code-point field: use at most its first six code points, then pad on the right with spaces. Step is a nonnegative integer up to 9999, formatted with four digits and leading zero padding. Score is formatted as a percentage with one decimal place. The output is a human-readable display, not a serialization or a numerical comparison.

| Name | Step | Score | Expected line (spaces significant) |
|---|---:|---:|---|
| `bert` | 7 | 0.875 | `\|bert  \|0007\|87.5%\|` |
| `encoderXL` | 42 | 1.0 | `\|encode\|0042\|100.0%\|` |
| empty | 0 | 0.0 | `\|      \|0000\|0.0%\|` |
| `ABCDEF` | 9999 | 0.125 | `\|ABCDEF\|9999\|12.5%\|` |

Negative contract drill: supply step 10000 and observe that minimum width does not truncate it. Explain why a format specification cannot enforce the allowed step range. Separately try a combining-accent sequence whose sixth code point is the base letter and whose seventh is a combining mark; explain why code-point truncation is not user-perceived-character truncation. Do not claim terminal column alignment for arbitrary Unicode.

### Exercise C — Text versus byte budget

Given a valid Unicode scalar-value string (no isolated surrogate code points), create a diagnostic with four lines: `code_points=N`, `utf8_bytes=N`, `preview=...`, `preview_bytes=N`. The preview is at most the first two code points, represented using `ascii()` so the expected output is terminal independent. Count the UTF-8 bytes of the preview separately. No byte budget enforcement is requested: this is a diagnostic.

| Input literal | Code points | UTF-8 bytes | Preview (`ascii`) | Preview bytes |
|---|---:|---:|---|---:|
| `'abc'` | 3 | 3 | `'ab'` | 2 |
| `'A\u00e9\U0001f600'` | 3 | 7 | `'A\xe9'` | 3 |
| `'e\u0301x'` | 3 | 4 | `'e\u0301'` | 3 |
| `'\U0001f600'` | 1 | 4 | `'\U0001f600'` | 4 |
| `''` | 0 | 0 | `''` | 0 |

Negative drill: encode U+00E9, deliberately take only one byte and decode it. Record the exception in a separate script. Explain why slicing Unicode text, slicing encoded bytes and counting LLM tokens are different operations. Token count depends on the specific tokenizer; neither `len(text)` nor `len(text.encode('utf-8'))` is a universal token count.

## 11. Systematic debugging and engineering transfer

| Symptom | Likely cause | Diagnostic and corrective approach |
|---|---|---|
| `IndexError` | Mandatory position absent | Check `len`, expected record shape and index range; validate before access. |
| `TypeError` on index | Wrong index type | Inspect `type`; do not silently truncate floats. |
| `ValueError` on slicing | Step zero | Check direction and progress; choose nonzero step. |
| Empty slice unexpectedly | Reversed bounds or clipping | Trace normalized bounds and direction; inspect actual input length. |
| Missing final element | Stop is excluded | Re-evaluate interval or use omitted stop when intended. |
| `TypeError` on assignment | String immutability | Construct a new string and rebind. |
| Wrong output width | Width is minimum, precision is separate | Check field spec and code-point versus display-column contract. |
| Incorrect visual comparison | Different Unicode sequences | Inspect `ascii`, lengths and code points; define normalization policy later. |
| Decode error | Broken byte boundary or wrong encoding | Confirm encoding and complete input; reject malformed data as appropriate. |
| Incorrect formatted metric | Display confused with computation | Retain the numeric value and apply numerical checks before formatting. |

Engineering applications: fixed-format experiment identifiers, readable batch summaries, bounded diagnostics, and text preparation for model APIs. For variable-length records, use an appropriate parser instead of assuming offsets. For international text, choose normalization and segmentation policies appropriate to the field. For prompts, preserve text boundaries and tokenize with the deployed model's tokenizer. Untrusted prompt content remains untrusted even after interpolation; formatting does not neutralize prompt injection. Do not use raw user data in logs; redaction and structured encoding are separate safeguards. Avoid slicing secrets as a purported anonymization strategy.

### Resource and operational constraints

Use only the local practice interpreter and synthetic data. Do not open external files or connect to services. Cap generated string size and formatting width; do not experiment with enormous repetition or allocations. Avoid timing claims based on one small run. Keep exercise scripts separate, and delete temporary scratch copies only when you have saved your own learning evidence.

## 12. Knowledge assessment and mastery gate

Answer in your own words before reviewing the lesson:

1. What is a string, and how do a literal and a string value differ?
2. Why can `len('é')` and its UTF-8 byte length differ? Why might visually identical strings compare unequal?
3. What are the valid indexes of an empty string and of a six-code-point string?
4. Predict `s[1:4]`, `s[-4:-1]`, `s[5:0:-2]` and `s[2:-1:-1]` for `s = 'python'`; explain each selection.
5. Why does `s[100:]` return empty text but `s[100]` raise an exception?
6. Why do `s[::-1]` and `s[:-1:-1]` behave differently?
7. How can you change a string value assigned to a name without mutating the original object?
8. Explain the difference between `f'{text:6}'` and `f'{text:.6}'` and between numeric and string precision.
9. Why is `str.format()` with an external template not equivalent to a trusted template containing an external string value?
10. How would you verify a byte limit, a character-display limit and an LLM-token limit separately?

Proposed lesson mastery gate (not a substitute for the module completion gate): correctly explain at least 8/10 questions without assistance, including questions 2, 4, 5 and 7. Complete all three independent exercises and the guided variation without AI on the first attempt. All listed normal and boundary cases must match the expected output, and all deliberate failures must produce the expected exception class or documented contract violation. Add one original Unicode case and one original slicing case, with predictions before execution. Repair any discrepancy and rerun affected cases. Explain your final code line by line without AI. If AI is used afterward for review, record the suggestion, independently test it and reject unsupported claims. Do not mark mastery from reading alone.

### Evidence template

| Case ID / input | Prediction before running | Actual output or exception | Match? | Explanation / correction |
|---|---|---|---|---|
| A-01 | | | | |

Record interpreter version, platform, script filename, exact synthetic input, output and any exception. Keep expected and observed results distinct. For one deliberate defect, retain the failing case and the successful repair evidence. A completed assessment is learner evidence, not author-side execution verification.

## 13. Summary and navigation

Strings are immutable Unicode code-point sequences. Indexes select one element; slices select a half-open subsequence with direction and step. Slices can clip, so valid-looking extraction is not proof of valid data. Encoding translates text into bytes, and grapheme clusters and tokenizer units require their own rules. Formatting builds presentation text rather than changing input objects.

Previous: `../SC02-Numeric-Types-Operators-and-Precision/08-decimal-fractions-and-choosing-numeric-types.md`.

Next scheduled topic: `10-string-methods-split-join-strip-and-search.md` (normalization, splitting, joining and searching). Do not advance until you have completed the practice and obtained the required curriculum progression approval.
