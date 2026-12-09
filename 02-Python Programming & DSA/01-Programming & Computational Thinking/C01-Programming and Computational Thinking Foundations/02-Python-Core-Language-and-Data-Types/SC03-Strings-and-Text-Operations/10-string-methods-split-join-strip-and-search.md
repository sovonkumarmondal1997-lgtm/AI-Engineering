# 10 — String Methods, Split, Join, Strip and Search

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC03-Strings-and-Text-Operations  
**Position:** 233/309 · Module 10/29  
**Baseline:** Python 3.12; standard library only.

## 1. Purpose, prerequisites and working method

Raw text rarely arrives in the exact format an application needs. A model identifier may have extra spaces, an event may contain a delimiter, and a search may use a different letter case from the stored text. String methods let you transform and inspect these values without mutating the original string. Correct text processing preserves the information required by the next component; it does not simply make input look cleaner.

Prerequisites: Module 01 input–process–output (IPO), expression reasoning, lesson 03 name binding, lesson 04 input/output, lesson 06 comparisons and Boolean operators, and lesson 09 string indexing, slicing, immutability and formatting. List and tuple literals are used as small ordered containers here; their full semantics belong to lessons 11–14. No loops, user-defined functions, exception handlers or external packages are required.

By the end, you should be able to:

- Explain a method call, its receiver, arguments and returned value.
- Predict the difference between whitespace splitting and explicit-delimiter splitting, including empty fields and limited splits.
- Combine text fragments with `join()` and preserve delimiter semantics.
- Distinguish whitespace trimming, character-set trimming and exact prefix/suffix removal.
- Choose membership, position search, counting or prefix/suffix tests according to a requirement.
- Replace literal substrings, normalize permitted fields and apply simple character predicates.
- Trace and test a small text-processing pipeline, including malformed records and security limitations.
- Explain why code-point splitting is not linguistic or LLM tokenization and why delimited text is not necessarily CSV.

Create a local practice directory and save each numbered example separately as a UTF-8 `.py` file. Check `python --version` and run `python example.py` (or the equivalent configured `python3`/`py -3.12`). The outputs here are expected results, not observations from your own computer. Predict each result on paper before executing it; record the observed result and explain discrepancies. Intentional failures must be run separately. For negative examples compare exception class, not exact message wording. Use only synthetic inputs, at most 256 code points per practice record. No network, external files, credentials or customer records are needed.

## 2. Methods and the immutable value model

A method is an operation accessed through an object. In `text.strip()`, `text` is the receiver, `strip` is the attribute that resolves to a method, and parentheses invoke it. In `text.replace('A', 'B')`, the two string arguments specify the old and replacement substrings. You do not pass the receiver again when calling its bound method. A call can return a string, list, tuple, integer or Boolean; the return type depends on the operation.

Conceptually, Python resolves the receiver and the method, evaluates arguments, runs the operation and returns a result. Because `str` is immutable, transforming it cannot edit the original sequence in place. It may return the same object if no change is necessary; do not use object identity to determine whether a transformation worked. Save or use the returned value.

### Example 01 — Return values and rebinding

```python
raw = '  Encoder  '
raw.strip()
print(repr(raw))
clean = raw.strip().lower()
print(repr(clean), repr(raw))
```

Expected stdout:

```text
'  Encoder  '
'encoder' '  Encoder  '
```

The first result is discarded. The second expression chains two methods: trim first, then lower the resulting string. The name `raw` still refers to the original value. Chaining is appropriate when each return type supports the next operation. Introduce intermediate variables if you need debugging evidence or if chaining obscures the contract.

| Operation | Return type | Primary purpose |
|---|---|---|
| `s.split(...)`, `s.rsplit(...)`, `s.splitlines(...)` | `list` of strings | Extract multiple fields |
| `s.partition(...)`, `s.rpartition(...)` | `tuple` of three strings | Split around one boundary |
| `sep.join(parts)` | `str` | Assemble fragments |
| `s.strip(...)`, `s.replace(...)`, `s.lower()` | `str` | Transform text |
| `s.find(...)`, `s.index(...)`, `s.count(...)` | `int` if successful | Locate or count |
| `s.startswith(...)`, `s.isdecimal()`, `sub in s` | `bool` | Test a condition |

## 3. Splitting text

### 3.1 Whitespace splitting

Call `split()` without a separator to treat runs of whitespace as boundaries. Leading and trailing whitespace do not create fields. Spaces, tabs, line breaks and other recognized Unicode whitespace can act as separators. This is useful for simple word-like fields when spacing itself is not meaningful.

### Example 02 — Whitespace runs

```python
raw = '  model\tready  \n now  '
print(raw.split())
print(' \t\n'.split())
print(''.split())
```

Expected stdout:

```text
['model', 'ready', 'now']
[]
[]
```

### 3.2 Explicit delimiters and empty fields

A delimiter is a known sequence that separates fields. With `split(',')`, each comma defines a boundary even when two commas are adjacent. Empty fields may represent missing measurements or deliberately empty text; do not silently discard them. The delimiter is removed from the returned fields. Spaces are not stripped automatically.

### Example 03 — Repeated and edge separators

```python
print(' A, B '.split(','))
print('A,,B,'.split(','))
print(',A'.split(','))
print(''.split(','))
```

Expected stdout:

```text
[' A', ' B ']
['A', '', 'B', '']
['', 'A']
['']
```

Trace `A,,B,` with a conceptual cursor:

```text
A , , B ,
0 1 2 3 4  (code-point indexes)
field [0:1] -> 'A'
field [2:2] -> ''
field [3:4] -> 'B'
field [5:5] -> ''
```

No characters exist between adjacent delimiters, so the corresponding field is empty. An empty list (`[]`) is different from a list containing one empty string (`['']`).

### Example 04 — Multi-character separators are literal sequences

```python
print('model::ready:now::done'.split('::'))
print('A|B,C'.split('|,'))
```

Expected stdout:

```text
['model', 'ready:now', 'done']
['A|B,C']
```

`'|,'` means a pipe followed by a comma, not either character. Multiple alternative delimiters require a different parser or pattern-based method. Avoid replacing delimiters indiscriminately if the same characters may be meaningful inside fields.

### 3.3 Limiting the number of boundaries

`maxsplit` limits the number of splits, not the number of fields. For nonnegative `maxsplit=k`, there are at most `k+1` fields. The unsplit remainder preserves its internal text. `rsplit()` with a limit starts from the right; returned fields retain their original left-to-right order. The default `-1` means split at all possible non-overlapping boundaries.

### Example 05 — Left and right limits

```python
record = 'INFO:encoder:ready'
print(record.split(':', 1))
print(record.rsplit(':', 1))
print(record.split(':', 0))
print('  A  B  '.split(maxsplit=1))
print('  A  B  '.split(maxsplit=0))
```

Expected stdout:

```text
['INFO', 'encoder:ready']
['INFO:encoder', 'ready']
['INFO:encoder:ready']
['A', 'B  ']
['A  B  ']
```

For whitespace splitting with `maxsplit=0`, only leading whitespace is discarded; whitespace-only input still gives an empty list. This differs from an explicit separator and zero splits. Do not assume that limited whitespace splitting trims the last field.

### Example 06 — Empty separator (intentional failure)

```python
print('ABC'.split(''))
```

Expected exception: `ValueError`.

An empty delimiter would not define a progressing boundary for this API. Use indexing or slicing for individual code points; later sequence lessons introduce general iteration.

### 3.4 Lines and single-boundary partitioning

`splitlines()` recognizes several line boundaries, including `\n`, `\r`, `\r\n` and Unicode line separators. It does not create an extra field merely because the string ends with a line break. `keepends=True` retains the line endings. Use `split('\n')` instead when the protocol specifically defines newline as an exact delimiter and terminal empty fields matter.

### Example 07 — Line boundaries

```python
record = 'A\r\nB\n\nC\r'
print(record.splitlines())
print(record.splitlines(keepends=True))
print('A\n'.split('\n'))
print('A\n'.splitlines())
```

Expected stdout:

```text
['A', 'B', '', 'C']
['A\r\n', 'B\n', '\n', 'C\r']
['A', '']
['A']
```

`partition(sep)` always returns three strings: the text before the first separator, the matched separator itself, and the remaining text. If absent, the first item is the original string and the other items are empty. `rpartition` uses the last match; when absent, the original string is the last item. This makes a missing boundary explicit without relying on an unpredictable number of fields.

### Example 08 — Partition and missing boundary

```python
print('model=v2=experimental'.partition('='))
print('model=v2=experimental'.rpartition('='))
print('model'.partition('='))
print('model'.rpartition('='))
print('model='.partition('='))
```

Expected stdout:

```text
('model', '=', 'v2=experimental')
('model=v2', '=', 'experimental')
('model', '', '')
('', '', 'model')
('model', '=', '')
```

The middle item distinguishes an absent separator from a present separator with an empty value. An empty separator raises `ValueError`, as with splitting.

## 4. Joining fragments

The separator, not the collection, owns `join()`: `separator.join(parts)`. A collection of strings is processed in order. The separator appears only between adjacent elements, not before the first or after the last. A joined result is text, not the original collection.

### Example 09 — Join and empty elements

```python
print('|'.join(['ML', '2026', '0042']))
print(repr(','.join(['A', '', 'B', ''])))
print(repr(','.join([])))
print(repr(','.join(['A'])))
print('-'.join('ABC'))
```

Expected stdout:

```text
ML|2026|0042
'A,,B,'
''
'A'
A-B-C
```

A string itself is iterable over its code points, which explains the final example. `join` accepts an iterable (an object yielding elements in order), not only a list. Do not accidentally pass one whole string when you mean a collection containing that string.

### Example 10 — Non-string fragment (intentional failure)

```python
print('-'.join(['run', 42]))
```

Expected exception: `TypeError`.

### Example 11 — Explicit conversion

```python
run_number = 42
print('-'.join(['run', f'{run_number:04d}']))
```

Expected stdout:

```text
run-0042
```

Choose conversion according to the interface, not merely to avoid a type error. For example, `str(None)` gives `'None'`, which may violate a missing-field policy. Numeric identifiers may need leading zeros; an identifier `'0042'` may be best kept as text.

For a nonempty literal delimiter `d`, `d.join(s.split(d)) == s`. This is a useful reconstruction property for simple literal splitting, including empty fields. The reverse direction is not generally guaranteed for arbitrary field lists: a field containing `d` introduces extra boundaries. Whitespace splitting also loses original whitespace information.

### Example 12 — Reconstruction and loss of spacing

```python
raw = ',A,,B,'
print(','.join(raw.split(',')) == raw)
raw = '  A\t B  '
print(repr(' '.join(raw.split())))
print('|'.join(['A|B', 'C']).split('|'))
```

Expected stdout:

```text
True
'A B'
['A', 'B', 'C']
```

## 5. Trimming versus exact substring removal

### 5.1 Whitespace trimming

`strip()` removes leading and trailing whitespace; `lstrip()` removes only at the left and `rstrip()` only at the right. Internal spaces remain unchanged. Trimming is safe only when the field contract permits removing its outer whitespace. Indentation in code, exact document excerpts or whitespace-sensitive tokens may be meaningful.

### Example 13 — Left, right and both ends

```python
raw = '\t  A  B \n'
print(repr(raw.strip()))
print(repr(raw.lstrip()))
print(repr(raw.rstrip()))
print(repr(' \t'.strip()))
```

Expected stdout:

```text
'A  B'
'A  B \n'
'\t  A  B'
''
```

### 5.2 Character-set trimming

The argument to `strip(chars)` describes permitted individual characters to remove from the ends, in any order and any number of repetitions. The operation advances inward from each end until a character not in the permitted set is encountered. It never searches for the whole argument as a substring. `strip('')` removes nothing. Passing `None` has the default whitespace behavior.

### Example 14 — A dangerous suffix mistake

```python
name = 'config.json'
print(name.rstrip('.json'))
print(name.removesuffix('.json'))
print('banana'.strip('ab'))
```

Expected stdout:

```text
config
config
nan
```

Both methods happen to give `config` for this input. Matching outputs on one happy path do not prove that two operations are equivalent.

### Example 15 — A counterexample that exposes the bug

```python
name = 'session.json'
print(name.rstrip('.json'))
print(name.removesuffix('.json'))
print('run-001'.lstrip('run-'))
print('run-run-001'.removeprefix('run-'))
```

Expected stdout:

```text
sessi
session
001
run-001
```

The incorrect `rstrip` consumes the suffix and then more trailing characters from the remaining name, because `o` and `n` belong to the specified set. Use `removesuffix` and `removeprefix` (available since Python 3.9) to remove one exact matching suffix or prefix. A missing prefix/suffix leaves the value unchanged. An empty prefix/suffix also leaves the value unchanged.

### Example 16 — Exact removal boundaries

```python
print('pre-pre-item'.removeprefix('pre-'))
print('item.log.log'.removesuffix('.log'))
print('item.LOG'.removesuffix('.log'))
print('item'.removesuffix(''))
```

Expected stdout:

```text
pre-item
item.log
item.LOG
item
```

## 6. Searching, membership and counting

### 6.1 Select the operation by required result

| Question | Operation | Missing-match behavior |
|---|---|---|
| Is the substring present? | `sub in s` | `False` |
| What is the first position? | `s.find(sub)` | `-1` |
| What is the last position? | `s.rfind(sub)` | `-1` |
| Must a match exist and where? | `s.index(sub)`, `s.rindex(sub)` | `ValueError` |
| How many non-overlapping matches? | `s.count(sub)` | `0` for missing nonempty substring |
| Is the boundary correct? | `s.startswith(prefix)`, `s.endswith(suffix)` | `False` |

All these operations match literal text and are case-sensitive unless you transform the operands first. Positions are code-point indexes, not byte offsets. Membership also supports `not in` to test absence.

### Example 17 — Membership and the `-1` trap

```python
text = 'ERROR: model ready'
print('ERROR' in text, 'error' in text)
print(text.find('ERROR'), text.find('WARN'))
print(bool(text.find('ERROR')), bool(text.find('WARN')))
print(text.find('WARN') != -1)
```

Expected stdout:

```text
True False
0 -1
False True
False
```

An index of zero is falsy; `-1` is truthy. Therefore `if text.find(query):` (a later control-flow construct) would not reliably test membership. Prefer `query in text`, or compare the returned position explicitly to `-1`. Likewise, never use a missing-match `-1` directly to index the string: it would select the last code point instead of reporting failure.

### Example 18 — Search bounds and rightmost position

```python
text = 'ab|ab|ab'
print(text.find('ab'))
print(text.find('ab', 1, 6))
print(text.rfind('ab'))
print(text.find('ab', 4, 7))
print(text.index('ab', 1))
print(text.rindex('ab'))
```

Expected stdout:

```text
0
3
6
-1
3
6
```

The end is exclusive; matches must fit inside the requested range. Returned offsets refer to the original string. Compare with `text[1:6].find('ab')`, which returns an offset relative to the sliced string instead.

### Example 19 — Required match absent (intentional failure)

```python
print('model=ready'.index(':'))
```

Expected exception: `ValueError`.

### Example 20 — Count non-overlapping occurrences

```python
print('aaaa'.count('aa'))
print('banana'.count('ana'))
print('abc'.count(''))
print(''.count(''))
print('' in '')
```

Expected stdout:

```text
2
1
4
1
True
```

Overlapping matches can begin at positions that a previous match already consumed. `count` does not count those as separate occurrences. Empty substrings are valid matches, including boundaries between and around code points. An empty query is therefore not a useful search filter unless the policy intentionally permits it.

### Example 21 — Prefix and suffix tests

```python
name = 'model-v2.json'
print(name.startswith('model-'))
print(name.endswith(('.json', '.yaml')))
print(name.endswith('.JSON'))
print(name.startswith('v2', 6))
```

Expected stdout:

```text
True
True
False
True
```

A tuple of candidate strings means any matching candidate suffices. A filename suffix is not evidence that file contents have the corresponding format; actual parsing and validation are required.

## 7. Replacement and case transformation

`replace(old, new, count)` substitutes non-overlapping literal matches, left to right, limited to `count` occurrences when specified. Without a limit (or with `-1`), it replaces all occurrences. It does not perform regex matching and does not mutate its receiver. `count=0` makes no replacements. Replacing a substring with `''` removes it everywhere it matches, not merely at the ends.

### Example 22 — Literal and bounded replacement

```python
raw = 'A--B--C'
print(raw.replace('--', '|', 1))
print(raw.replace('--', '|'))
print(raw.replace('--', '', 0))
print(raw.replace('--', ''))
print(raw)
```

Expected stdout:

```text
A|B--C
A|B|C
A--B--C
ABC
A--B--C
```

### Example 23 — Non-overlap and empty pattern

```python
print('aaaa'.replace('aa', 'b'))
print('ab'.replace('', '-'))
print('a'.replace('a', 'aa'))
```

Expected stdout:

```text
bb
-a-b-
aa
```

The replacement is not recursively applied to its own output. Empty patterns insert at boundaries, which may unexpectedly expand data. Limit input and output sizes in any processing of untrusted text.

### 7.1 Letter case

`lower` and `upper` convert cased characters; `casefold` is a stronger default Unicode caseless-comparison transformation. `capitalize` titlecases the first character and lowercases the remainder; `title` applies titlecasing according to its word-boundary rules and may not respect names, apostrophes or acronyms. `swapcase` switches case where applicable, but applying it twice is not guaranteed to restore every Unicode string. These are not translation, spelling correction or locale-aware sorting.

### Example 24 — Case transforms and Unicode expansion

```python
print('mL ENGINE'.lower())
print('mL ENGINE'.upper())
print('mL ENGINE'.capitalize())
print('mL ENGINE'.title())
print('mL ENGINE'.swapcase())
print('Straße'.lower(), 'Straße'.casefold())
print('Straße'.casefold() == 'STRASSE'.casefold())
print(len('ß'), len('ß'.upper()))
```

Expected stdout:

```text
ml engine
ML ENGINE
Ml engine
Ml Engine
Ml engine
straße strasse
True
1 2
```

Case transformations can change length. Offsets found in transformed text cannot always be reused against the original. Do not lowercase or casefold passwords, cryptographic material, case-sensitive paths or identifiers unless their authoritative contract specifically requires it. Distinct identifiers can collide after normalization.

## 8. Character predicates and validation basics

Character predicates answer questions about whole strings. They are useful building blocks, not complete business validation. Many return false for empty strings; `isascii()` is a notable exception. Unicode character categories are broader than ASCII letters/digits.

| Method | Meaning |
|---|---|
| `isalpha()` | Nonempty string of Unicode letters |
| `isalnum()` | Nonempty string of letters or numeric-category characters accepted by Python's alphabetic/numeric predicates |
| `isdecimal()` | Nonempty string of Unicode decimal digits |
| `isdigit()` | Nonempty string of decimal digits or other Unicode digit characters |
| `isnumeric()` | Nonempty string of Unicode numeric characters, including certain fractions |
| `isspace()` | Nonempty string of recognized whitespace |
| `isascii()` | All code points in ASCII, or empty string |
| `isidentifier()` | Syntactically valid Python identifier shape (does not reject keywords) |
| `isprintable()` | Printable characters according to Python's definition, or empty string |
| `islower()`, `isupper()`, `istitle()` | Case properties; require relevant cased characters |

### Example 25 — Predicates are not interchangeable

```python
print('42'.isdecimal(), '42'.isdigit(), '42'.isnumeric())
print('²'.isdecimal(), '²'.isdigit(), '²'.isnumeric())
print('½'.isdecimal(), '½'.isdigit(), '½'.isnumeric())
print('٤٢'.isdecimal(), '٤٢'.isascii())
print(''.isdecimal(), ''.isascii())
print('-42'.isdecimal(), '3.5'.isdecimal())
```

Expected stdout:

```text
True True True
False True True
False False True
True False
False True
False False
```

### Example 26 — Digit classification does not guarantee conversion (intentional failure)

```python
print('²'.isdigit())
print(int('²'))
```

Expected stdout before the exception:

```text
True
```

Expected exception: `ValueError`.

A signed integer may be valid input to `int()` but fail `isdecimal()`. Conversely, `isdigit()` includes characters that `int()` cannot interpret as decimal digits. An ASCII-only digit field can use `field.isascii() and field.isdecimal()` before conversion, together with length/range rules. This is a deliberately strict field contract, not a general integer parser.

### Example 27 — More predicate boundaries

```python
print('encoder'.isalpha(), 'v2'.isalnum())
print(' \t'.isspace(), ''.isspace())
print('class'.isidentifier(), 'run-1'.isidentifier())
print('ready\n'.isprintable(), ''.isprintable())
print('ABC2'.isupper(), '123'.isupper())
```

Expected stdout:

```text
True True
True False
True False
False True
True False
```

As learned in lesson 02, keywords remain reserved even if their spelling passes `isidentifier()`. No character predicate establishes that a value is authorized, unique, safe to execute or appropriate for a business domain.

## 9. Text normalization as a contract

Normalization in an application means mapping permitted variations to an agreed representation. Typical choices include trimming fields, folding case for a known case-insensitive category, and collapsing whitespace where spacing has no meaning. Make each choice explicit. Preserve the original when audit, exact text reconstruction or highlighting is required. Never assume that every field should undergo the same transformation.

A normalization policy may be idempotent: applying the same policy twice gives the same value. This is useful when events pass through multiple stages. Not every transformation is idempotent: repeated prefix removal or bounded replacement may continue changing the result. Test the property for the actual domain and policy, not as a universal requirement.

### Example 28 — Bounded whitespace and case normalization

```python
raw = '  MODEL\t   Ready  '
normalized = ' '.join(raw.split()).casefold()
print(repr(normalized))
print(' '.join(normalized.split()).casefold() == normalized)
print(repr(raw))
```

Expected stdout:

```text
'model ready'
True
'  MODEL\t   Ready  '
```

Canonical Unicode normalization is a different technical concept: visually equivalent strings can contain different sequences of code points. Case folding or whitespace trimming does not automatically make them canonically equivalent. A later module covers Unicode normalization and encoding in depth. For now, recognize the boundary and avoid promising that simple transforms solve all international text matching.

### Example 29 — Canonically different representations

```python
composed = '\u00e9'
decomposed = 'e\u0301'
print(len(composed), len(decomposed))
print(composed.casefold() == decomposed.casefold())
```

Expected stdout:

```text
1 2
False
```

## 10. Parsing boundaries, safety and engineering trade-offs

A delimiter is safe only if the data contract says how it may appear inside fields. CSV permits quoted fields containing commas and may permit embedded newlines. Splitting such a record on every comma is not equivalent to CSV parsing. Use the standard-library `csv` module when the actual format is CSV; structured JSON needs a JSON parser. Do not use `eval` to interpret input. Regex is suitable for patterns more complex than a literal substring, but not a substitute for all structured parsers; it is covered later.

### Example 30 — Naive CSV splitting (deliberate logical failure)

```python
row = '42,"encoder,large",ready'
parts = row.split(',')
print(parts)
print(len(parts) == 3)
```

Expected stdout:

```text
['42', '"encoder', 'large"', 'ready']
False
```

The intended fields are `42`, `encoder,large`, and `ready`. This is a failed application contract despite successful Python execution. Do not attempt to repair quoted CSV with ad hoc replacements. Full CSV usage belongs to later structured-data processing.

### Complexity and resource reasoning

Let `n` be input length in code points, `m` the number of output fragments, and `L` their combined length including delimiters where relevant.

- Simple whitespace scanning, boundary trimming and fixed small literal-delimiter splitting normally require work proportional to the input inspected; materializing fragments needs additional storage for their contents and collection references. Trimming can inspect just the ends, but producing the result may copy the retained text.
- A join of already available strings can determine result size and build output with work proportional to the total output length plus fragment count. It needs memory for the result; a general iterable may also be materialized by the implementation.
- Repeated concatenation of growing immutable strings can copy the accumulated text many times, with quadratic total copying in an unfavorable construction pattern. Prefer collecting fragments then joining for general multi-fragment construction; CPython can optimize some concatenation patterns. This is a qualitative cost model, not a timing guarantee.
- Substring-search complexity depends on pattern length, data and implementation. Python does not prescribe one search algorithm or universal Big-O bound for all interpreters. For reasoning, a naive scan that compares a pattern of length `p` at each candidate position can cost O(n × p); that is not a claim that CPython uses the naive algorithm.
- A case conversion or replacement may expand the output. Limit the source record, number of fields and output length according to the actual interface. Do not treat character count as byte count, grapheme count or model-token count.

Safety: keep raw confidential text out of logs. Do not construct shell commands, SQL queries or HTML by joining arbitrary input; use parameterized APIs and context-appropriate escaping. Reject or safely encode control characters according to the destination. A successful split is not proof that a record is trusted. Distinguish validation (whether input satisfies a contract) from transformation (how it is represented). Do not silently sanitize malformed fields into different valid identifiers.

## 11. Guided practical — Normalize a two-field tag record

### Scenario and contract

An experiment report receives two case-insensitive tags separated by one comma. For this lab, accept only bounded strings of at most 256 code points, exactly two fields, and trimmed nonempty ASCII alphanumeric tags of at most 16 code points each. Outer whitespace around fields is permitted; inner whitespace, punctuation and non-ASCII characters are not. The normalized output joins the lowercased tags with `|`. Preserve input order and do not silently discard empty fields. This is a synthetic tag format, not CSV, a generic log format or an LLM tokenizer.

Before coding, predict the fields for `' A, B '`, then identify where repeated delimiters or missing fields violate the contract.

### Design

```text
raw record
   |
   v
length and separator-count check -- invalid --> reject
   |
   v
split(',', 1) -> two strings
   |
   v
strip each field
   |
   v
ASCII + alphanumeric + length checks -- invalid --> reject
   |
   v
lower each tag -> join('|') -> normalized record
```

The complete design must reject invalid data before normalized output. This introductory implementation intentionally reports a Boolean shape check and a candidate on bounded two-field inputs; it does not implement branching or controlled rejection yet. The caller is responsible for respecting the stated preconditions. Never pass a candidate to a real downstream system if `valid` is false. In later control-flow lessons you will convert the design into a rejecting implementation.

### Example 31 — Guided normalizer (bounded two-field demonstration)

```python
raw = ' A, B '
parts = raw.split(',', 1)
left = parts[0].strip()
right = parts[1].strip()
valid = (len(raw) <= 256 and raw.count(',') == 1
         and left.isascii() and left.isalnum() and len(left) <= 16
         and right.isascii() and right.isalnum() and len(right) <= 16)
candidate = '|'.join([left.lower(), right.lower()])
print(f'valid={valid}')
print(f'candidate={candidate!r}')
```

Expected stdout:

```text
valid=True
candidate='a|b'
```

`maxsplit=1` bounds the number of resulting fields to at most two; it does not ensure exactly one delimiter existed. Counting commas catches additional separators. The use of `parts[1]` is intentionally not protected for absent delimiters; this reveals why structure validation must precede indexing in production code.

### Trace

| Stage | Value | Type |
|---|---|---|
| Input | `' A, B '` | `str` |
| Split once | `[' A', ' B ']` | `list` |
| Left trimmed | `'A'` | `str` |
| Right trimmed | `'B'` | `str` |
| Contract diagnostics | `True` | `bool` |
| Candidate joined | `'a\|b'` | `str` |

### Verification matrix

Change only the `raw` assignment. Predict validity and candidate before running; use `repr` to inspect whitespace. The invalid cases below are expected diagnostic outcomes of the teaching script, not acceptable production behavior.

| Raw input | Expected valid | Expected candidate or exception |
|---|---|---|
| `' A, B '` | True | `'a\|b'` |
| `'ML, Run42'` | True | `'ml\|run42'` |
| `'0,1'` | True | `'0\|1'` |
| `'A,'` | False | `'a\|'` |
| `',B'` | False | `'\|b'` |
| `'A,,B'` | False | `'a\|,b'` |
| `'A,B,C'` | False | `'a\|b,c'` |
| `'A B,C'` | False | `'a b\|c'` |
| `'é,B'` | False | `'é\|b'` |
| `'abcdefghijklmnopq,B'` | False | `'abcdefghijklmnopq\|b'` |
| `'A'` | No diagnostic printed | `IndexError` |
| `''` | No diagnostic printed | `IndexError` |

Explain which stage should prevent the final two failures in a complete implementation. Do not add exception handling or a loop until you can explain the mechanism and the intended control-flow policy. Write pseudocode for the complete rejecting version; do not claim the demonstration already rejects malformed records.

### Independent variation (without copying the guided solution)

Change the source format to `project::version`, with exactly one `::`, two nonempty ASCII alphanumeric fields of at most 16 code points, and outer whitespace permitted. Produce a candidate in the format `project/version`, preserving project and version letter case. Use only bounded records containing a separator when executing; write pseudocode for rejecting a missing separator before indexing. Predict these results first:

| Raw input | Expected validity | Candidate |
|---|---|---|
| `' ML :: V2 '` | True | `'ML/V2'` |
| `'ML::::V2'` | False | `'ML/::V2'` |
| `'ML::'` | False | `'ML/'` |

Notice the counting of non-overlapping `::` occurrences. An extra single colon within a field also violates alphanumeric validation even if the count is one. Keep your implementation separate from the guided code.

## 12. Independent programming exercises

Complete these independently before consulting AI or a solution. Use the same bounded synthetic data and the concepts already introduced. A passing happy path is insufficient: record boundary and negative behavior. The tasks describe output contracts, not complete implementation answers.

### Exercise A — Delimiter inspector

Given `raw` and a literal separator `sep`, print the field list, field count, and whether joining the fields with `sep` reconstructs the original. Assume `sep` is nonempty. For the intentional failure use `sep=''` separately and explain the exception. The output should be three lines: the list representation, the integer count, then `True` or `False`.

| Raw | Separator | Expected fields | Count | Reconstruction |
|---|---|---|---:|---|
| `'A,B'` | `','` | `['A', 'B']` | 2 | True |
| `'A,,B,'` | `','` | `['A', '', 'B', '']` | 4 | True |
| `''` | `','` | `['']` | 1 | True |
| `'::A::'` | `'::'` | `['', 'A', '']` | 3 | True |
| `'ABC'` | `'\|'` | `['ABC']` | 1 | True |
| `'ABC'` | `''` | `ValueError` | — | — |

Additional reasoning: explain why replacing the separator argument with `None` creates a different contract and why a split list may not be a reversible encoding of arbitrary fields.

### Exercise B — Safe filename-label transformation

Use a synthetic label, not a path. Trim outer whitespace, remove one exact lowercase `.json` suffix if present, and preserve all other characters including case. Print the transformed label with `repr()` so empty results are visible, then print whether the trimmed input originally ended with `.json`. This is a label transformation only, not file validation or authorization.

| Input | Expected label | Suffix present |
|---|---|---|
| `' session.json '` | `'session'` | True |
| `'config.json.json'` | `'config.json'` | True |
| `'session.JSON'` | `'session.JSON'` | False |
| `'json'` | `'json'` | False |
| `'.json'` | `''` | True |
| `' \t '` | `''` | False |

Show a counterexample where `rstrip('.json')` fails. Explain why even the exact suffix transformation does not prove a file is JSON, and why a blank output needs a separate policy.

### Exercise C — Literal query diagnostics

For a bounded `text` and `query`, print four lines: exact membership, first match position, last match position, non-overlapping match count. Then add a fifth line comparing caseless membership via `casefold()`. Empty queries are intentionally included to expose the built-in behavior; a real search interface would need an explicit policy before invoking search. Do not use the folded offsets to highlight original text.

| Text | Query | Member | First | Last | Count | Caseless member |
|---|---|---|---:|---:|---:|---|
| `'ERROR:ERROR'` | `'ERROR'` | True | 0 | 6 | 2 | True |
| `'ERROR:ready'` | `'error'` | False | -1 | -1 | 0 | True |
| `'banana'` | `'ana'` | True | 1 | 3 | 1 | True |
| `'Straße'` | `'STRASSE'` | False | -1 | -1 | 0 | True |
| `'abc'` | `''` | True | 0 | 3 | 4 | True |
| `''` | `'x'` | False | -1 | -1 | 0 | False |

Change one text and query combination yourself. Write the expected positions and count before running it, then explain the result. Include a missing-match case and a position-zero case in your evidence.

## 13. Systematic debugging and review workflow

1. Restate the input grammar: separator, permitted empties, case policy, allowed characters, length and output schema.
2. Inspect bounded synthetic input with `repr()` and `len()`; identify hidden whitespace or line endings.
3. Predict intermediate values: split fields, trimmed fields, predicate results and joined output. Inspect return types if unsure.
4. Verify structure before indexing or interpreting fields; a `split()` result is not automatically well-formed.
5. Distinguish runtime failure (`ValueError`, `TypeError`, `IndexError`) from logical failure (data loss, bad matching, an invalid candidate).
6. Reproduce a defect with the smallest possible input. For suffix bugs use a stem ending in one of the unwanted trimming characters. For missing searches test both position zero and `-1`.
7. Fix the operation or contract, not the expected output simply to make the test pass. Repeat the happy-path, boundary and failure cases.
8. Record any unresolved defect honestly. Do not print secrets to debug parsing or replace failures with guessed defaults.

Industry applications:

| Context | Appropriate use | Boundary |
|---|---|---|
| ML dataset ingestion | Normalize a documented categorical label | Do not collapse distinct labels or missing values |
| Model telemetry | Extract a delimiter in a known simple record | Structured logs need a documented format and parser |
| Retrieval preprocessing | Compare normalized text under a search policy | Preserve original text and position mapping |
| LLM prompt construction | Join controlled fragments with known boundaries | Word splitting is not model tokenization; joining text is not a security boundary |
| API integration | Inspect field prefixes and suffixes | Validate schema and authorization separately |

AI-assisted work: first solve without AI. If you later ask a coding assistant to review your script, compare its proposed changes to your original contract and run your original tests plus new holdout cases. Reject any change that discards empty fields, changes case-sensitive values, removes tests or claims complete validation without implementing it. Explain each method and each failure without AI assistance.

## 14. Knowledge assessment and mastery gate

Answer without executing Python first. Then verify where applicable and explain the reasoning in your own words.

1. What does `raw.strip()` return, and why is `raw` unchanged when the result is ignored?
2. Predict `' A,,B '.split(',')` and explain how it differs from `' A  B '.split()`.
3. Compare `''.split()` and `''.split(',')`. What information does each result preserve?
4. Why does `'-'.join(['run', 42])` fail? What representation decision must you make before converting the number?
5. Why is `rstrip('.json')` not suffix removal? Construct a counterexample.
6. Why is `bool(text.find(query))` a faulty membership test? Explain both sentinel and zero-position cases.
7. Explain why `'banana'.count('ana')` and the number of possible overlapping starts differ.
8. Why can `isdigit()` return true for a string rejected by `int()`? What contract would you use for ASCII decimal digits?
9. Explain why `casefold()` may alter length and why it does not guarantee canonical equivalence or safe identifiers.
10. Explain the limitations of the guided tag normalizer. Where should rejection happen, and why does successful splitting not prove data validity?

Proposed lesson-level gate (not a substitute for the module completion gate): at least 8/10 conceptual answers correct, all three independent exercises implemented, all specified cases verified with honest observations, and the independent variation explained and tested. Regardless of score, you must correctly explain the `find()` sentinel trap, exact suffix removal, empty-field preservation, and guided rejection gap. Revisit any failed topic and repeat changed-input cases until you can defend your solution independently.

Use this evidence template for each program:

```text
Python version / platform:
File / exercise:
Input contract:
Predicted intermediate states:
Expected stdout or exception class:
Observed stdout or exception class:
Pass / fail:
Reason for mismatch (if any):
Correction and rerun evidence:
Changed-input prediction and observation:
Remaining validation or security limitation:
```

## 15. Summary and next learning boundary

String methods are typed operations over immutable Unicode values. Explicit delimiters preserve empty fields; whitespace splitting collapses runs. Join assembles fragments but does not escape structured data. Trim character sets only when that is the intended policy; use exact prefix/suffix operations otherwise. Search by membership when you need a Boolean and by position when you need an index. Normalization must follow field-specific contracts and must not conceal errors. Full parsing, Unicode normalization, exception handling, controlled rejection and tokenization are later topics.

Next lesson: `../SC04-Lists-Tuples-and-Sequence-Operations/11-lists-mutation-copying-and-aliasing.md`. You have used small lists as method results and join inputs; the next lesson explains their mutable sequence model, references, copying and aliasing. Do not advance until you can demonstrate the current lesson's competencies.
