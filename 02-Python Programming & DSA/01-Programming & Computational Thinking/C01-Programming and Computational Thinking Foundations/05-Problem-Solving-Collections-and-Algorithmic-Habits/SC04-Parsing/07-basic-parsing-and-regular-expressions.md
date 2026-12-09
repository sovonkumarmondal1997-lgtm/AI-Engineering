# Basic Parsing and Regular Expressions

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `05-Problem-Solving-Collections-and-Algorithmic-Habits/`  
**Subcategory:** `SC04-Parsing-and-Regular-Expressions/`  
**Category position:** 303/309 · **Module position:** 10/16  
**Suggested study time:** 4–6 hours, excluding independent mini-project implementation.  
**Environment:** Python 3.12 language target; standard library only; local synthetic data.

## 1. Purpose and learning outcomes

Programs receive text from files, user interfaces, service logs and other programs. The string `SKU-123` is not yet a structured product record. The string `latency_ms=42` does not automatically become an integer measurement. Before grouping, sorting or aggregating these inputs, an engineer must establish their meaning and decide which inputs are admissible.

Parsing is the process of interpreting input according to a defined structure and producing meaningful components. A regular expression (regex) is a pattern language for recognizing text. Regex can help parse a small fixed-format record, but parsing also includes ordinary string operations, type conversion, validation and error decisions. Regex alone is neither a universal parser nor a security boundary.

This lesson completes the topic sequence of Module 05. It connects the collection-processing contracts of earlier lessons with structured text admission. After completing it, you should be able to:

- Specify a text grammar, delimiters, field types, accepted values and failure policy before writing code.
- Choose literal string operations or regex according to the structure of the problem.
- Explain character classes, quantifiers, anchors, groups, alternation, escaping and evaluation order.
- Use `re.match`, `search`, `fullmatch`, `findall`, `finditer`, `split`, `sub`, `subn` and compiled patterns appropriately.
- Extract typed fields without silently accepting a valid-looking substring of a malformed record.
- Distinguish Unicode text from an explicitly ASCII identifier policy; preserve leading zeros when they are part of identity.
- Explain greedy matching, backtracking and why input budgets and simple patterns matter.
- Independently implement, test, debug and review a small parser; distinguish syntax checks from semantic and authorization checks.

## 2. Prerequisites and study procedure

You should be comfortable with Module 02–04 strings, indexing, collections, control flow and functions, and the Module 05 lessons on selection, deduplication, complexity, comprehensions, sorting and collection bugs. The immediately preceding file is `../SC03-Comprehensions-Sorting-and-Readability/10-common-collection-bugs-and-readability-review.md`.

Check your understanding before proceeding: what does `"a,,b".split(",")` produce? What happens when `int("abc")` executes? How is `None` different from `0`? Why does `len("123")` count three characters? How do you preserve a list of inputs while returning a new output? If unsure, revise string methods, exceptions and reference semantics first. The demonstrations below use a small amount of `try`/`except` to distinguish invalid data; comprehensive exception design belongs to the subsequent practical Python category.

Create a disposable local study directory. Run `python --version` (or the appropriate Python 3 command on your system). Copy each Python example into its own script, run `python example.py`, compare the output with your handwritten expectation and explain any mismatch. Each example is self-contained. The two guided labs include runnable references; independent exercises intentionally omit solutions. Never paste actual service credentials or customer logs into a learning script or AI tool.

Study in this order: **specify → predict → trace → run → explain → change → test → review**. A short expression that you cannot explain is not evidence of mastery. Keep the interpreter version, command, input fixtures, expected outputs, observed outputs and independent changes in your learning evidence.

## 3. Parsing as a contract

Consider a line of synthetic inventory data: `SKU-123|2|500`. The vertical bar is a **delimiter**. The three fields are a product identifier, quantity, and price in integer paise. A **token** is a meaningful text unit; tokenization separates units. A **grammar** describes the allowed structure. A parser can use tokens or inspect the entire record directly. The output might be `{"sku": "SKU-123", "quantity": 2, "price_paise": 500}`.

Separate four kinds of reasoning:

| Stage | Question | Example |
|---|---|---|
| Admission | Is the input of the expected type and bounded size? | Plain `str`, maximum 64 characters |
| Syntax | Does it follow the required format? | Exactly three nonempty fields separated by `\|` |
| Conversion | What typed value does each field represent? | Quantity text `2` becomes integer `2` |
| Semantics | Is the value acceptable for this application? | Quantity must be 1–100 |

A syntactically valid quantity `0` can be semantically invalid for a purchase. Conversely, `001` can be a legitimate identifier suffix that must not be converted to `1` if the canonical spelling matters. A valid identifier is not proof that the corresponding object exists or that a caller has permission to access it. These checks belong to downstream business logic and authorization.

Choose a policy about empty inputs, whitespace, line endings, case, Unicode, leading zeros, optional fields, repeated fields and maximum sizes. Do not quietly call `strip()` or `lower()` everywhere: that changes the accepted language. Some input protocols permit normalization; others require exact representation. Validate the representation that will actually be used. Decode bytes using the agreed encoding before applying a text grammar; byte counts and character counts are different. Python `len(str)` counts Unicode code points, not encoded bytes or user-perceived grapheme clusters.

A conceptual processing flow:

```text
Raw input
    |
    v
Check type and size ---- failure ---> Reject with reason
    |
    v
Recognize field structure -- failure -> Reject with reason
    |
    v
Convert required values ---- failure -> Reject with reason
    |
    v
Check semantic rules ------- failure -> Reject with reason
    |
    v
Return structured record -> collection processing / business checks
```

The rejection path is part of the contract, not an inconvenient exception. If the caller wants a best-effort report, explicitly count accepted and rejected records and define error handling. Do not return a partial report that looks complete. A parser that silently drops invalid entries can bias an ML evaluation, hide service failures or produce incorrect totals.

## 4. Ordinary string methods first

Many parsing problems need no regex. For a fixed delimiter use `split` or `partition`; for exact prefixes use `startswith`; for literal replacement use `replace`; for exact equality use `==`; for containment use `in`. This makes the permitted structure visible and often avoids unnecessary regex escaping or search behavior.

| Method | Result / use | Common pitfall |
|---|---|---|
| `s.split('\|')` | List of fields | Repeated delimiters produce empty fields |
| `s.split()` | Whitespace-separated tokens | Runs of whitespace collapse; outer whitespace disappears |
| `s.split('=', 1)` | At most two fields | Must check number of fields |
| `s.partition('=')` | `(before, separator, after)` | Missing delimiter gives an empty separator |
| `s.startswith('SKU-')` | Boolean | Prefix alone does not validate the suffix |
| `s.removeprefix('SKU-')` | New text with one exact prefix removed | Returns original text when absent |
| `s.strip()` | Removes boundary whitespace by default | Can erase an invalid character under a strict grammar |
| `s.replace('old', 'new')` | Literal replacement, new string | Not a regex operation |
| `s.find('=')` | Position or `-1` | `-1` is also a valid negative index if used accidentally |

**Example 1 — delimiters and missing fields.** Predict all outputs first.

```python
print('A||C|'.split('|'))
print(' A  B\tC '.split())
print('mode=fast=local'.split('=', 1))
print('mode=fast=local'.partition('='))
print('mode'.partition('='))
print('SKU-001'.removeprefix('SKU-'))
```

Expected output:

```text
['A', '', 'C', '']
['A', 'B', 'C']
['mode', 'fast=local']
('mode', '=', 'fast=local')
('mode', '', '')
001
```

Trace `A||C|`: the first delimiter ends `A`, the second ends an empty field, the third ends `C`, and there is an empty field after the last delimiter. Removing empty fields with `filter(None, ...)` would conceal malformed structure if every field is required. `partition` always yields three parts, making a missing separator distinguishable from a present separator followed by an empty value.

**Example 2 — a deliberately narrow key/value parser.** The grammar allows exactly `mode=fast` or `mode=safe`, without extra whitespace or additional separators. This function accepts plain strings of at most 32 code points. It returns a dictionary on success and raises `ValueError` for every rejected input in this lab.

```python
def parse_mode(text):
    if type(text) is not str or len(text) > 32:
        raise ValueError('invalid input type or length')
    key, sep, value = text.partition('=')
    if sep != '=' or key != 'mode' or value not in {'fast', 'safe'}:
        raise ValueError('invalid mode record')
    return {'mode': value}

for text in ['mode=fast', 'mode=safe', 'mode=', 'mode=fast=local', ' mode=fast']:
    try:
        print(parse_mode(text))
    except ValueError:
        print('REJECT')
```

Expected output:

```text
{'mode': 'fast'}
{'mode': 'safe'}
REJECT
REJECT
REJECT
```

The membership test is an allowlist: only two values are permitted. This solution is preferable to regex for a field with exactly two known spellings. If the grammar later permits quoting or escaping, `partition` may no longer be sufficient; reassess the parser rather than adding hidden assumptions.

## 5. Regex syntax and mental model

A regex describes a language of matching strings. The standard library `re` accepts a pattern string and input text. Think of a pattern as instructions for consuming characters and checking positions. Literal letters usually consume themselves; metacharacters specify alternatives, repetitions or conditions. Regex syntax is distinct from Python syntax: a Python string first represents the pattern, then the regex engine interprets that pattern.

### 5.1 Literals and classes

| Pattern | Meaning in Python `re` |
|---|---|
| `SKU-` | Exact literal sequence |
| `.` | One character except newline by default |
| `[ABC]` | One of the listed characters |
| `[A-Z]` | One ASCII uppercase letter under default case-sensitive matching |
| `[0-9]` | One ASCII digit |
| `[^\|]` | Any one character except vertical bar, including newline |
| `\d` | Unicode decimal digit in normal `str` patterns |
| `\w` | Unicode alphanumeric character or underscore by default |
| `\s` | Unicode whitespace by default |
| `\D`, `\W`, `\S` | Complements of those classes |
| `\.` | Literal dot |

A character class consumes one character, not an entire string. Hyphen can describe a range inside a class; outside a class it is normally literal. A caret immediately after the opening bracket negates a class. A class is not a Python set literal; its behavior is defined by regex syntax. For example, `[SKU]` means one of S, K or U, not the sequence `SKU`.

### 5.2 Quantifiers, concatenation and alternatives

| Pattern | Meaning |
|---|---|
| `A*` | Zero or more A characters |
| `A+` | One or more A characters |
| `A?` | Zero or one A |
| `[0-9]{3}` | Exactly three digits |
| `[0-9]{2,4}` | Between two and four digits |
| `[0-9]{2,}` | At least two digits |
| `AB` | A followed by B |
| `cat\|dog` | Either the literal word cat or the literal word dog (the vertical bar is regex alternation) |
| `(?:DEV\|PROD)-[0-9]{2}` | One of the prefixes, followed by hyphen and two digits |

The backslash before vertical bars in the Markdown table is table escaping only; the actual regex alternation is `cat|dog` and `(?:DEV|PROD)-[0-9]{2}`. A quantifier applies to the preceding atom (character, class or group), not to the entire preceding text. `AB{2}` accepts `ABB`; `(?:AB){2}` accepts `ABAB`. Alternatives are considered in their written order; a successful earlier branch can win even if another would match more text. An outer full match may require the engine to try alternatives again if the first choice does not complete the pattern.

**Example 3 — quantifiers and alternation.**

```python
import re

for pattern, text in [
    (r'A*', ''), (r'A+', ''), (r'A?', 'AA'),
    (r'AB{2}', 'ABB'), (r'(?:AB){2}', 'ABAB'),
    (r'(?:DEV|PROD)-[0-9]{2}', 'PROD-07'),
]:
    print(bool(re.fullmatch(pattern, text)))
print(re.search(r'cat|catalog', 'catalog').group())
print(re.fullmatch(r'cat|catalog', 'catalog').group())
```

Expected output:

```text
True
False
False
True
True
True
cat
catalog
```

### 5.3 Two escaping layers and raw strings

Python normally interprets escapes in string literals. `"\n"` represents a newline; `r"\n"` represents a backslash and `n`. The regex engine interprets the latter as a newline pattern. Raw strings avoid many double-escaping mistakes but do not disable regex metacharacters. A raw literal cannot end in an odd number of backslashes. To recognize a literal backslash use a regex containing two backslashes, written as `r"\\"` or `"\\\\"` in Python source. To find a literal dot use `r"\."`, not `r"."`.

**Example 4 — escaping and literal search.**

```python
import re

print(len('\n'), len(r'\n'))
print(bool(re.fullmatch(r'\n', '\n')))
print(bool(re.fullmatch(r'\.', '.')))
print(bool(re.fullmatch(r'\.', 'x')))
print(bool(re.fullmatch(r'\\', '\\')))
print(bool(re.fullmatch(re.escape('a+b.txt'), 'a+b.txt')))
```

Expected output:

```text
1 2
True
True
False
True
True
```

For literal containment, `'a+b.txt' in text` is usually simpler than regex. When inserting a literal into a larger trusted regex, use `re.escape` on that literal and bound its size. Do not escape an entire intended regex, because that removes its operators. Do not use `re.escape` as a general-purpose SQL, shell, HTML or replacement-string sanitizer.

## 6. Match, search and fullmatch: choose the correct operation

A regex match describes one successful recognition. `re.Match` contains the matched text and positions. An unsuccessful match returns `None`. An empty successful match is not the same as failure. The choice of API determines whether a valid substring can be accepted in an otherwise invalid record.

| Operation | Question | Return type |
|---|---|---|
| `re.match(p, s)` | Can p match starting at index zero? | Match or None |
| `re.search(p, s)` | Is there a match somewhere? | First Match or None |
| `re.fullmatch(p, s)` | Does the entire string match? | Match or None |
| `re.findall(p, s)` | What non-overlapping matches or captured values exist? | List |
| `re.finditer(p, s)` | Where are the successive matches? | Iterator of Match objects |

**Example 5 — the validation trap.**

```python
import re

pattern = r'SKU-[0-9]{3}'
for text in ['SKU-123', 'SKU-123x', 'xSKU-123', 'SKU-12', 'SKU-123\n']:
    print(repr(text), bool(re.match(pattern, text)),
          bool(re.search(pattern, text)), bool(re.fullmatch(pattern, text)))
m = re.search(pattern, 'xx SKU-123 yy')
print(m.group(), m.span())
print(re.fullmatch(r'A*', '') is not None)
```

Expected output:

```text
'SKU-123' True True True
'SKU-123x' True True False
'xSKU-123' False True False
'SKU-12' False False False
'SKU-123\n' True True False
SKU-123 (3, 10)
True
```

Positions use Python's half-open interval convention: start included, end excluded. `text[3:10]` is `SKU-123` in the search example. Do not call `.group()` before checking whether the match is `None` when input is unknown.

### 6.1 Anchors and boundaries

Anchors are zero-width conditions: they test a position without consuming a character. `^` matches the start of the string, or line starts under `re.MULTILINE`. `$` matches the end or the position immediately before a final newline, and line endings under multiline mode. `\A` matches the absolute start; `\Z` in Python 3.12 matches the absolute end. `\b` outside a character class tests the boundary between word and nonword characters (including eligible string ends). It does not mean a space, and within a class it means backspace. Prefer `fullmatch` for validating the entire ordinary string instead of relying on `^...$` alone. Do not pass a restricted `pos`/`endpos` region to a compiled fullmatch when the requirement is validation of the complete original input.

**Example 6 — anchors and flags.**

```python
import re

print(bool(re.search(r'^SKU-[0-9]{3}$', 'SKU-123\n')))
print(bool(re.fullmatch(r'SKU-[0-9]{3}', 'SKU-123\n')))
print(bool(re.search(r'\ASKU-[0-9]{3}\Z', 'SKU-123\n')))
print(re.findall(r'^ERR', 'OK\nERR\nERR', flags=re.MULTILINE))
print(re.findall(r'\bcat\b', 'cat catalog bobcat cat_ cat'))
print(bool(re.fullmatch(r'a.b', 'a\nb', flags=re.DOTALL)))
```

Expected output:

```text
True
False
False
['ERR', 'ERR']
['cat', 'cat']
True
```

Other common flags are `re.IGNORECASE` (case-insensitive matching), `re.ASCII` (ASCII behavior for shorthand character classes and boundaries), and `re.VERBOSE` (allows layout whitespace and comments outside classes, with exceptions for escaped characters and indivisible syntax). Combine flags with `|`. `MULTILINE` does not make dot match newline; `DOTALL` does. Do not change the case or Unicode acceptance policy merely to make a failing test pass.

## 7. Groups, extraction and Unicode contracts

Parentheses group operations. Capturing groups additionally save recognized substrings. Group zero refers to the entire match, and numbered captures begin at one. `(?P<field>...)` creates a named capture that makes the parser's field meanings visible. `(?:...)` groups without creating a capture. An optional group that did not participate returns `None` through `.group()`; a participating empty group can return `''` instead. Captured text is still text until conversion.

**Example 7 — named extraction.**

```python
import re

pattern = re.compile(r'(?P<name>[a-z]+)=(?P<value>[0-9]{1,3})')
match = pattern.fullmatch('latency=042')
if match is None:
    raise ValueError('invalid measurement')
print(match.group(0))
print(match.group('name'), match.group(2))
print(match.groupdict())
print(match.span('value'), int(match.group('value')))
optional = re.fullmatch(r'job(?:-(?P<id>[0-9]+))?', 'job')
print(optional.group('id'))
```

Expected output:

```text
latency=042
latency 042
{'name': 'latency', 'value': '042'}
(8, 11) 42
None
```

A compiled pattern is a reusable object; its methods omit the pattern argument. The module also caches recently used patterns, so explicit compilation is not a guarantee of major speedup. Compile trusted constant patterns to make ownership, naming, flags and reuse clear; compile errors then surface at startup or test time. Do not accept unrestricted user-supplied regex patterns in these labs.

### 7.1 Unicode and ASCII identifiers

`str` supports Unicode. Bengali numerals are real decimal digits, and Python can accept many Unicode decimal digits in both `\d` and `int`. That is not a defect in Python. It becomes a defect if a system's explicit identifier grammar permits only ASCII digits. `isdigit()` is even broader than decimal digit checks (some superscript digits are included). For a strict ASCII identifier, use `[0-9]` or an explicitly ASCII-mode pattern and test both scripts. Do not generalize this narrow identifier policy to personal names or normal multilingual text.

**Example 8 — digit policy.**

```python
import re

for text in ['123', '১২৩', '１２３', '²', '12a']:
    print(repr(text), bool(re.fullmatch(r'\d+', text)),
          bool(re.fullmatch(r'[0-9]+', text)), text.isdigit())
print(int('১২৩'))
print(bool(re.fullmatch(r'\d+', '১২৩', flags=re.ASCII)))
```

Expected output (save the script as UTF-8):

```text
'123' True True True
'১২৩' True False True
'１２３' True False True
'²' False False True
'12a' False False False
123
False
```

## 8. Finding, splitting and substitution

Use search to locate a single field in unstructured surrounding text, `findall` to materialize non-overlapping matches, and `finditer` to traverse match objects one at a time. The number of capturing groups affects `findall`'s result shape: no captures gives whole matches, one gives a list of captured strings, and multiple captures give tuples. `finditer` gives access to positions without first allocating a list of all matches; the iterator still retains its source as needed and scanning still costs time. These operations are not complete record validation. Unmatched regions remain unexamined by the pattern's acceptance rule unless explicitly checked.

**Example 9 — extraction and match shapes.**

```python
import re

text = 'cpu=12 ram=34'
print(re.findall(r'[a-z]+=[0-9]+', text))
print(re.findall(r'[a-z]+=([0-9]+)', text))
print(re.findall(r'([a-z]+)=([0-9]+)', text))
for match in re.finditer(r'[a-z]+=[0-9]+', text):
    print(match.group(), match.span())
```

Expected output:

```text
['cpu=12', 'ram=34']
['12', '34']
[('cpu', '12'), ('ram', '34')]
cpu=12 (0, 6)
ram=34 (7, 13)
```

For several delimiter alternatives, `re.split` can be convenient. Capturing delimiters are returned in the result, which may be useful for a token stream but surprising for simple field extraction. With regex splitting, `maxsplit=0` means unlimited splits; for `str.split`, `maxsplit=0` means no ordinary splits (default whitespace mode has special leading-whitespace behavior). Use simple fixed delimiters where possible. Do not split quoted CSV or nested JSON using ad hoc regex; use a dedicated parser when those formats are introduced.

**Example 10 — split behavior.**

```python
import re

print(re.split(r'[,;]', 'a,b;c'))
print(re.split(r'([,;])', 'a,b;c'))
print(re.split(r'[,;]', 'a,,b;'))
print(re.split(r'[,;]+', 'a,,b;'))
print(re.split(r'[,;]', 'a,b;c', maxsplit=1))
```

Expected output:

```text
['a', 'b', 'c']
['a', ',', 'b', ';', 'c']
['a', '', 'b', '']
['a', 'b', '']
['a', 'b;c']
```

`re.sub` replaces non-overlapping occurrences; `re.subn` also returns the number of replacements. Strings are immutable, so the original text is not changed. Replacement strings have their own escape and group-reference rules. A callable replacement returns literal replacement text for each match and is useful when the replacement data itself contains backslashes. For a fixed literal replacement with no pattern, prefer `str.replace`.

**Example 11 — substitutions with group names and a callable.**

```python
import re

text = 'latency=42 retries=2'
print(re.sub(r'[0-9]+', 'N', text))
print(re.subn(r'[0-9]+', 'N', text, count=1))
print(re.sub(r'(?P<key>[a-z]+)=(?P<value>[0-9]+)',
             r'\g<key>:\g<value>', text))
replacement = r'\1'
print(re.sub(r'[0-9]+', lambda m: replacement, 'value=7'))
print(text)
```

Expected output:

```text
latency=N retries=N
('latency=N retries=2', 1)
latency:42 retries:2
value=\1
latency=42 retries=2
```

Replacing selected text does not prove that sensitive information was fully redacted. A production privacy process needs a defined inventory, validation, access control and tests; do not use this toy example as a redaction guarantee.

## 9. Internal execution, complexity and resource safety

CPython's regex implementation compiles patterns into instructions interpreted by a matching engine. Conceptually the engine maintains a position in the text, the next instruction, and state for captures and alternative choices. It can consume a character, test a class or boundary, record a group, choose a branch or try another possible repetition length when later matching fails. This is a conceptual model, not a promise about physical stack frames, instruction layout or exact behavior of every Python implementation.

Greedy quantifiers attempt longer matches before shorter alternatives, subject to the remainder of the expression. Lazy quantifiers (`*?`, `+?`, `??`, `{m,n}?`) try shorter matches first. Neither means the engine ignores the remainder of the pattern, and neither alone guarantees fast execution. A delimiter-excluding class is often clearer than a wildcard if the grammar prohibits the delimiter.

**Example 12 — greedy, lazy and explicit delimiters.**

```python
import re

text = '[red][blue]'
print(re.findall(r'\[.*\]', text))
print(re.findall(r'\[.*?\]', text))
print(re.findall(r'\[[^\[\]\n]+\]', text))
print(re.fullmatch(r'A+AB', 'AAAB').group())
```

Expected output:

```text
['[red][blue]']
['[red]', '[blue]']
['[red]', '[blue]']
AAAB
```

Trace the last pattern on `AAAB`: `A+` can initially consume all three A characters. The following literal A cannot consume B, so matching can reconsider the repetition and use two A characters in the first part. The remaining A and B satisfy the suffix. This demonstrates backtracking on a tiny safe input. Do not benchmark pathological patterns against large inputs as a learning activity.

### 9.1 Complexity reasoning

Let L be input code points, F be the number of fields, M be matches, and B be the total length of returned substrings. For a simple fixed-delimiter scan model, scanning and splitting are O(1 + L), and materialized output needs O(1 + F + L) storage in a conservative bound. A lazy match iterator avoids allocating a list of M matches at once but still holds references and engine state. If the caller stores every returned match, that advantage is reduced. Substitution must account for output length, including expansion from replacement strings. Do not assume every regex is O(L). Engine search may retry candidate start positions and ambiguous patterns may explore many matching paths. Some ambiguous repeated alternatives can have exponential worst-case growth in backtracking engines. Bounds depend on the actual pattern, flags, input family, operation and engine.

For `SKU-[0-9]{3}` using fullmatch, with a fixed literal prefix, exact repeat count and preflight length of seven, there are only a fixed number of character checks in the abstract pattern model. This is O(1) work per bounded identifier, ignoring fixed interpreter overhead. If an identifier format instead permits an unbounded digit sequence, input scanning and output size must be considered. For a batch of N fixed-size valid identifiers, the application processes N occurrences; output collection size may grow with N. Do not confuse constant work per bounded item with constant work for the entire batch.

### 9.2 Safe failure and trust boundaries

- Check request byte size before buffering/decoding in a real service; this local lab receives already allocated strings and checks code-point length before regex or conversion. It does not protect upstream allocation.
- Use trusted fixed patterns, explicit character classes and bounded repetitions where the grammar allows. Avoid nested ambiguous repetition and unnecessary catch-all wildcards. A length limit is useful but does not by itself certify an arbitrary regex as safe.
- Standard Python 3.12 `re` does not expose a per-match timeout argument. For a service accepting complex patterns, use an appropriate engine and isolation/resource-budget design reviewed by security specialists; do not rely on a thread timeout to stop an already running regex. Such architecture is outside this lesson.
- A nonmatch is normal invalid data, not a regex compilation error. Invalid pattern syntax raises `re.error` in the Python 3.12 target. Treat mistakes in trusted constant patterns as developer defects; do not silently convert them into normal input rejection.
- Avoid emitting raw malformed text into logs; include a safe row number and reason code. Never run untrusted text through `eval`, `exec` or a shell to parse it. Input validation complements, rather than replaces, authorization and context-specific output handling.

Regular expression denial of service (ReDoS) occurs when expensive matching consumes disproportionate resources. The important beginner skill is recognizing that readability and performance depend on pattern structure and input bounds, not memorizing attack patterns. No arbitrary user patterns or large adversarial workloads are used in this lesson.

## 10. Guided lab 1 — Validate and parse SKU identifiers

**Objective:** translate a precise grammar into two equivalent validators, compare outputs, and reject malformed strings rather than recognizing valid prefixes. **Difficulty:** foundation to intermediate. **Estimated effort:** 35–50 minutes. **Tools:** standard library `re`, ordinary string methods and a local Python script.

### 10.1 Requirements and design

Input is a plain Python `str` of exactly seven code points: the literal uppercase prefix `SKU-` and exactly three ASCII digits. No leading or trailing whitespace, suffix, alternate case or Unicode numeral is accepted. Preserve the full identifier and the three-character code, including leading zeros. Return a fresh dictionary on success and raise `ValueError` on any rejected value. No product database is consulted. Do not infer that the code `000` is unavailable; this lab permits it.

Pseudocode for the regex version:

```text
IF type is not plain string OR length is not seven: reject
IF whole string does not match the SKU grammar: reject
RETURN identifier and digit suffix as text
```

For the ordinary string version: check type and length; split on `-`; require two fields, first field `SKU` and exactly three ASCII digits; return the same dictionary. The separate validator is a useful differential test because it does not share the regex implementation.

| Input | Expected outcome | Reason |
|---|---|---|
| `SKU-123` | `{'sku': 'SKU-123', 'code': '123'}` | Exact structure |
| `SKU-000` | `{'sku': 'SKU-000', 'code': '000'}` | Preserve leading zeros |
| `SKU-999` | Accepted | Upper format boundary |
| `SKU-12` | Reject | Too short |
| `SKU-1234` | Reject | Too long |
| `SKU-12a` | Reject | Not a digit |
| `SKU-১২৩` | Reject | Outside ASCII identifier policy |
| `SKU-123x` | Reject | Suffix not allowed |
| `SKU-123\n` | Reject | Newline not allowed |
| `sku-123` | Reject | Case-sensitive prefix |
| Empty string or `None` | Reject | Not a valid record |

Hand trace `SKU-123`: after type and length checking, the pattern consumes `S`, `K`, `U`, `-`, and three individual digits. The end position is seven, so fullmatch succeeds. `SKU-12a` reaches `a` where the final digit is required; no successful match exists. Write these expectations before copying the example.

**Example 13 — reference validators and regression checks.**

```python
import re

SKU_PATTERN = re.compile(r'SKU-[0-9]{3}')

def parse_sku_regex(value):
    if type(value) is not str or len(value) != 7:
        raise ValueError('invalid SKU type or length')
    if SKU_PATTERN.fullmatch(value) is None:
        raise ValueError('invalid SKU format')
    return {'sku': value, 'code': value[4:]}

def parse_sku_split(value):
    if type(value) is not str or len(value) != 7:
        raise ValueError('invalid SKU type or length')
    parts = value.split('-')
    if len(parts) != 2:
        raise ValueError('invalid SKU delimiter')
    prefix, code = parts
    if prefix != 'SKU' or len(code) != 3:
        raise ValueError('invalid SKU prefix or code length')
    if not all(ch in '0123456789' for ch in code):
        raise ValueError('invalid ASCII digit')
    return {'sku': value, 'code': code}

valid = ['SKU-123', 'SKU-000', 'SKU-999']
invalid = ['SKU-12', 'SKU-1234', 'SKU-12a', 'SKU-১২৩',
           'SKU-123x', 'SKU-123\n', 'sku-123', '', None]
for parse in (parse_sku_regex, parse_sku_split):
    for value in valid:
        expected = {'sku': value, 'code': value[-3:]}
        assert parse(value) == expected
    for value in invalid:
        try:
            parse(value)
        except ValueError:
            pass
        else:
            raise AssertionError('accepted invalid SKU')
print(parse_sku_regex('SKU-001'))
print('Both validators passed 12 fixtures each')
```

Expected output:

```text
{'sku': 'SKU-001', 'code': '001'}
Both validators passed 12 fixtures each
```

The tests use `assert` for learning verification (run Python normally, not with `-O`). Application admission uses explicit exceptions because assertions can be disabled. An invalid test must fail if the function returns successfully; merely catching `ValueError` without the `else` branch would not establish rejection. Comparing implementations is useful but insufficient: they can share the same mistaken requirement. Use hand-derived expected outputs too.

**Independent variation:** change the grammar to `ITEM-` and four ASCII digits. First state whether `ITEM-0000` is allowed, then write tests for wrong prefix, suffix, missing/extra digits, Unicode numerals, and valid boundary values. Implement both versions without copying the solution line by line. Explain which implementation you prefer and why. Acceptance: exact agreement with independently expected outcomes, preserved identifier text, explicit rejection and no implicit normalization. Evidence: revised grammar, prediction table, source, run command and test output. Remediate by tracing each failed input from admission to the point of mismatch.

## 11. Guided lab 2 — Parse and validate a synthetic ML service log

**Objective:** extract fields from a constrained line format, convert numeric text, verify semantic limits, then aggregate only fully admitted records. **Difficulty:** intermediate. **Estimated effort:** 60–90 minutes. This is a local learning simulation, not a real service logging schema or production parser.

### 11.1 Text contract

An event line must have exactly this order, with literal spaces and delimiters:

`request=REQ-007 status=OK latency_ms=42`

- Input: plain `str`, maximum 64 code points. No tabs, extra spaces, newline, omitted fields, reordered fields or extra suffixes.
- Request identifier: uppercase `REQ-` plus three ASCII digits. Preserve the identifier as a string.
- Status: exactly `OK` or `ERR`.
- Latency: 1–5 ASCII digits, leading zeros allowed, converted to integer milliseconds in range 0–10000 inclusive. Zero is a valid measurement; negative and decimal text is invalid.
- Output: fresh dictionary with keys `request_id`, `status`, `latency_ms`. Invalid input raises `ValueError` with a reason that does not expose raw input.
- Batch contract: plain list, at most 100 lines. Each line must pass its own validation. Repeated request IDs are rejected even if the payload is identical: this particular dataset defines one event per request. That differs intentionally from the earlier order retransmission policy. A failed batch returns no report. Input strings and list order must remain unchanged.
- Output report: `{'events': n, 'ok': count, 'err': count, 'total_latency_ms': sum}`. Count every admitted event including errors; for an empty batch all fields are zero. No mean is required, avoiding a hidden division-by-zero decision.

### 11.2 Decompose and derive expected results

First check the boundary. Next match the grammar with named groups. Convert latency after matching its bounded ASCII representation. Check its range. At the batch level maintain a set of admitted IDs and counters. Return only after the entire list passes.

| Input occurrence | Parsed ID | Status | Latency |
|---|---|---|---:|
| `request=REQ-007 status=OK latency_ms=42` | REQ-007 | OK | 42 |
| `request=REQ-008 status=ERR latency_ms=0` | REQ-008 | ERR | 0 |
| `request=REQ-009 status=OK latency_ms=00100` | REQ-009 | OK | 100 |

Expected aggregate: 3 events, 2 OK, 1 ERR, 142 milliseconds total. An error-status event remains a legitimate observation, not a malformed record. Validate it just as strictly as an OK event. A second occurrence of `REQ-007` must cause rejection, not overwrite or double count.

```text
RECORD -> type and length check -> full pattern match
       -> capture named text -> integer conversion -> range check
       -> typed dictionary

BATCH  -> list and size check -> for each line, parse strictly
       -> check ID absent from seen -> record ID -> update totals
       -> return report only after loop completes
```

### 11.3 Reference implementation

**Example 14 — validated parser and batch report.**

```python
import re

LOG_PATTERN = re.compile(
    r'request=(?P<request_id>REQ-[0-9]{3}) '
    r'status=(?P<status>OK|ERR) '
    r'latency_ms=(?P<latency>[0-9]{1,5})'
)

def parse_log(line):
    if type(line) is not str or len(line) > 64:
        raise ValueError('invalid log type or length')
    match = LOG_PATTERN.fullmatch(line)
    if match is None:
        raise ValueError('invalid log format')
    latency = int(match.group('latency'))
    if not 0 <= latency <= 10000:
        raise ValueError('latency out of range')
    return {'request_id': match.group('request_id'),
            'status': match.group('status'), 'latency_ms': latency}

def summarize_logs(lines):
    if type(lines) is not list or len(lines) > 100:
        raise ValueError('invalid batch type or size')
    seen = set()
    report = {'events': 0, 'ok': 0, 'err': 0, 'total_latency_ms': 0}
    for index, line in enumerate(lines):
        try:
            event = parse_log(line)
        except ValueError as exc:
            raise ValueError(f'row {index + 1}: {exc}') from exc
        request_id = event['request_id']
        if request_id in seen:
            raise ValueError(f'row {index + 1}: duplicate request ID')
        seen.add(request_id)
        report['events'] += 1
        if event['status'] == 'OK':
            report['ok'] += 1
        else:
            report['err'] += 1
        report['total_latency_ms'] += event['latency_ms']
    return report

lines = ['request=REQ-007 status=OK latency_ms=42',
         'request=REQ-008 status=ERR latency_ms=0',
         'request=REQ-009 status=OK latency_ms=00100']
before = lines.copy()
expected = {'events': 3, 'ok': 2, 'err': 1, 'total_latency_ms': 142}
assert summarize_logs(lines) == expected
assert lines == before
print(parse_log(lines[2]))
print(summarize_logs(lines))
print(summarize_logs([]))
for bad in ['request=REQ-007 status=OK latency_ms=10001',
            'request=REQ-007 status=ERR latency_ms=1 extra',
            'request=REQ-007 status=OK latency_ms=১২',
            lines[0] + '\n']:
    try:
        summarize_logs([lines[1], bad])
    except ValueError as exc:
        print(exc)
    else:
        raise AssertionError('accepted invalid log')
try:
    summarize_logs([lines[0], lines[0]])
except ValueError as exc:
    print(exc)
else:
    raise AssertionError('accepted duplicate ID')
```

Expected output:

```text
{'request_id': 'REQ-009', 'status': 'OK', 'latency_ms': 100}
{'events': 3, 'ok': 2, 'err': 1, 'total_latency_ms': 142}
{'events': 0, 'ok': 0, 'err': 0, 'total_latency_ms': 0}
row 2: latency out of range
row 2: invalid log format
row 2: invalid log format
row 2: invalid log format
row 2: duplicate request ID
```

Adjacent Python string literals inside parentheses concatenate at compilation, so the named parts form one pattern. The space after the first two fragments is intentional. The `except` around `parse_log` adds a one-based row number; it catches only the documented invalid-input exception, not every possible program error. Exception chaining preserves the cause for debugging. No output is externally published during processing; a partially built dictionary is local and is not returned on failure. This is not a transaction over external state, a concurrent pipeline or a durable logging system.

### 11.4 Correctness and resource reasoning

After each successful iteration, `seen` contains precisely the distinct IDs of the processed prefix, `events == ok + err`, and `total_latency_ms` equals the sum of all latencies in that prefix. Initialization satisfies these invariants with zeros and an empty set. Validation and uniqueness checks occur before counters change; the next admitted row increases `events` and exactly one status count, and adds its latency. Rejected rows terminate the function without a result. If the loop completes, the report covers every input occurrence exactly once. This establishes correctness under the defined input contract, not under unknown external formats.

Under expected hash-table behavior and bounded scalar operations, N lines of lengths L_i cost O(1 + N + sum(L_i)) for this fixed-pattern model. Since the pattern has only bounded repetitions and the record size is capped, the accepted-domain processing model reduces to O(1 + N), with O(1 + U) extra logical storage for U distinct request IDs, including the fixed-size report. The already allocated input is excluded. For the exercise's concrete caps, absolute resource use is bounded, but the model explains how costs grow if limits change. Hash collisions, interpreter overhead, allocation and actual matching time are not measured by these formulas. The total latency cannot exceed 1,000,000 ms for 100 events at the allowed maximum. Do not interpret that sum as elapsed wall-clock service time: requests could overlap in a real system.

### 11.5 Independent variation and test plan

Change the grammar to include `tokens=...` as a fourth field, with 1–5 ASCII digits and a semantic range of 0–20000. Extend the summary with `total_tokens`, keep existing admission rules and decide a new maximum line length explicitly. Write tests before changing code: empty batch, maximum token count, 20001 rejected, leading zeros, missing token field, extra token field, duplicate IDs, malformed ERR rows, input preservation and valid boundaries. Use a separate hand-computed oracle, not output from your new parser. Acceptance: no invalid line can contribute to a successful report, no existing required field becomes optional, and all expected totals reconcile. Evidence: revised format specification, implementation, fixtures, failing-before/fixed-after regression trace, complexity explanation and command output.

## 12. Systematic debugging and readability review

When a parser fails, separate defects in the specification from defects in the implementation. Start with the smallest input that contradicts the contract; capture its exact representation with `repr` only for synthetic local data. Predict each API's return type. Check flags, positions and captured groups separately from integer conversion and range checks. Change one thing, rerun the original fixture, then rerun negative tests and independent variations.

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Valid-looking substring accepted | `search` or prefix `match` used as validator | Use `fullmatch` and full-input fixtures |
| Final newline accepted | `$` semantics or whitespace stripping | Specify line policy; use fullmatch for exact content |
| Non-ASCII digit accepted | `\d` or `isdigit` is broader than intended | Explicit ASCII class or policy |
| `NoneType` error | `.group()` called on failed match | Check match before extraction |
| Captured result has unexpected shape | `findall` changes return structure with groups | Noncapturing groups or named extraction |
| Empty field disappears | Repeated delimiter quantifier or dropping falsy fields | Preserve empty fields until checked |
| First alternative produces shorter result | Alternation ordering / search semantics | Clarify grammar and test full matches |
| Too much text is captured | Greedy wildcard / missing delimiter class | Restrict the grammar, test multiple records |
| Regex compile warning or error | Python escape or regex syntax mistake | Raw strings and isolated pattern tests |
| Zero measurement is rejected | Truthiness used as range check | Explicit numeric comparisons |
| Duplicate or malformed error record disappears | Filtering before admission | Validate every row before business processing |
| Report changes when input is reordered | Hidden first/last-wins policy | Define identity, conflict and ordering explicitly |
| Matching takes unexpectedly long | Ambiguous repetition or huge input | Bound input, simplify pattern, review engine behavior |

Consider this defective conceptual rule: `if re.search(r'SKU-[0-9]+', value): accept`. It does not enforce exact length, prefix position or absence of a suffix. The smallest useful regression fixture might be `SKU-1`, which must be rejected under the original grammar. A second fixture `xSKU-123` catches the substring mistake. Do not merely add `.strip()` or convert the regex to `.*SKU.*` in response to a failing test; those edits widen acceptance rather than establishing correctness.

A meaningful review comment states the defect, violated requirement, counterexample, impact and desired test. For instance: “The validation accepts a trailing newline because `$` can match before it. The contract requires exactly seven characters. Add `SKU-123\n` as a negative fixture and use whole-string recognition.” This is more actionable than “Improve regex.”

Refactoring must preserve the contract. An explicit string parser may be preferable if the grammar is fixed and obvious. A named compiled regex may be clearer if several field patterns must be checked together. A massive regex mixing lexical recognition, numeric ranges and business policy is often harder to maintain than a small regex followed by readable Python checks. Keep error reasons safe and consistent. A review should compare the entire output shape, failure behavior, input ownership, deterministic behavior and resource limits, not just whether the happy-path result looks correct.

## 13. Independent programming exercises

Attempt these without AI-generated solutions. For each exercise, record the grammar, pseudocode, expected outcomes before execution, actual test results and complexity assumptions. Write a fresh function; use the guided references only for concepts. Every rejection below means `ValueError`; use explicit checks for admission rather than assertions. Use synthetic inputs only.

### Exercise 1 — Strict product codes (foundation)

**Objective:** distinguish ASCII digit validation, exact matching and identity preservation. **Task:** implement `parse_product(text)` for `PRD-` followed by exactly four ASCII digits. Return `{'product_id': text, 'code': suffix}`. Require a plain string of length eight; no normalization. **Example:** `PRD-0042` → `{'product_id': 'PRD-0042', 'code': '0042'}`. **Design hint:** derive separate literal and class constraints. Use either regex or ordinary string methods, then implement the other as a comparison. **Tests:** `PRD-0000` and `PRD-9999` accepted; `PRD-42`, `PRD-0042x`, `prd-0042`, `PRD-০০৪২`, `PRD-0042\n`, `None` rejected. **Acceptance:** both validators produce the exact independently expected dictionary or rejection; no leading zero lost. **Evidence:** grammar, two implementations, test table and explanation of fullmatch.

### Exercise 2 — Fixed delimiter record (foundation/intermediate)

**Objective:** choose string methods and preserve empty fields during validation. **Task:** implement `parse_stock(text)` for `SKU-123|2|500`, with the SKU contract from Lab 1, quantity 1–100 and price 0–100000 paise. Plain string, maximum 32 code points, exactly three fields, quantity 1–3 ASCII digits, price 1–6 ASCII digits; leading zeros permitted. Return `{'sku': ..., 'quantity': int_value, 'price_paise': int_value}`. **Example:** `SKU-001|002|000000` → `{'sku': 'SKU-001', 'quantity': 2, 'price_paise': 0}`. **Design hint:** split once by the fixed delimiter and check cardinality before indexing. **Tests:** boundary quantities 1 and 100; `SKU-999|100|100000` accepted; `SKU-123||500`, `SKU-123|0|500`, `SKU-123|101|500`, `SKU-123|2|-1`, `SKU-123|2|100001`, `SKU-123|2|500|`, `SKU-123|২|500` rejected. **Acceptance:** no silent dropping of empty fields, no floating-point money, all required fields validated. **Evidence:** reference fixtures, failure reasons, implementation and comparison with a hypothetical regex parser.

### Exercise 3 — Extract occurrences without deduplicating (intermediate)

**Objective:** use `finditer` and half-open spans. **Task:** implement `extract_codes(text)` accepting a plain string of at most 200 code points. Recognize literal `ID-` followed by exactly two ASCII digits, not immediately adjacent to an ASCII letter, digit or underscore on either side. Return an ordered list of `(matched_text, start, end)` tuples. This is extraction, not validation of the entire surrounding text. Empty input returns `[]`. **Example:** `ID-01; ID-01` → `[('ID-01', 0, 5), ('ID-01', 7, 12)]`. **Design hint:** find candidate matches then inspect the neighboring characters with bounds checks; alternatively study ASCII word boundaries. **Tests:** `XID-01`, `ID-012`, `ID-01_` give `[]`; `ID-02!` gives `[('ID-02', 0, 5)]`; `ID-০১` gives `[]`; `None` and strings exceeding 200 code points rejected. **Acceptance:** occurrence order and duplicates preserved; every span reproduces its reported text. **Evidence:** span trace and a comparison with a simple scanning oracle.

### Exercise 4 — Controlled normalization (intermediate)

**Objective:** use substitution without changing the original text. **Task:** implement `normalize_labels(text)` for plain strings up to 100 code points. Replace each nonempty run of ASCII spaces or tabs with one space, then remove leading and trailing ASCII spaces. Return the new string and the number of regex substitutions performed before trimming. Preserve all other characters; do not silently normalize newlines or Unicode spaces. **Example:** `"  a\tb  "` → `('a b', 3)`. **Design hint:** consider `subn` and a specific `strip(' ')` policy. **Tests:** empty input → `('', 0)`; `'a b'` → `('a b', 1)`; `'a\nb'` → `('a\nb', 0)`; `'a\u00a0b'` unchanged with count 0; wrong type and over-limit strings rejected. **Acceptance:** count includes a run of length one even if replacement leaves it identical, no unrelated normalization, original retained. **Evidence:** explicit meaning of count and before/after tests.

### Exercise 5 — Repair an admission boundary (intermediate/challenge)

**Objective:** identify defects in a compact parser design. **Task:** a proposed design searches for `status=(OK|ERR)` and `latency_ms=\d+` independently, then converts latency and discards ERR records. Replace it with a function `report(lines)` satisfying the complete Lab 2 contract. Do not reuse the guided regex; write a strict fixed-delimiter or field parser instead, then compare against the Lab 2 implementation on fresh fixtures. **Inputs:** plain lists of at most 100 lines. **Expected:** a report for all admitted rows or explicit rejection. **Tests:** reordered fields, repeated fields, suffix garbage, malformed ERR row, duplicate request ID, valid zero, semantic maximum and empty list. Include two valid records with different statuses and latencies 0 and 10000: expected `{'events': 2, 'ok': 1, 'err': 1, 'total_latency_ms': 10000}`. **Acceptance:** whole input validated, no missing or ignored records, preserved input, exact totals. **Evidence:** defect report, counterexamples, fresh implementation, differential and independent expected-result tests.

## 14. Integrated mini-project — Synthetic ML evaluation text ingestion

**Objective:** integrate parsing, collection validation, deterministic aggregation and resource reasoning in one bounded task. **Difficulty:** intermediate. **Expected effort:** 1–2 hours after the lesson. This is a separate small practice assignment, not the scheduled Module 05 order-record project. Do not use real logs or inference APIs.

### Specification

Each plain string has exactly the format `model=M-01|case=C-03|score_bp=8500`. The input is a plain list of at most 100 lines, each at most 64 code points. Models and cases consist of their specified uppercase prefix and exactly two ASCII digits; the score is 1–5 ASCII digits, leading zeros allowed, converted to integer basis points (10000 basis points = 100%). Accept the inclusive range 0–10000. No whitespace normalization, additional fields or field reordering. All lines must pass validation before the caller receives a report.

Identity is `(model, case)`. Identical typed scores for a repeated identity are retransmissions and count once, even if the numeric text has different leading zeros. Different typed scores for the same identity are conflicting records and must reject the entire batch. The input remains unchanged. For each model, return a fresh dictionary containing `model`, `cases`, `passed`, and `total_score_bp`, sorted by model in ascending ASCII order. Pass means score >= 8000. Return a list of these dictionaries; empty input yields `[]`. Use `ValueError` for rejected inputs. This identity policy is specific to this project, and differs from Lab 2's strict duplicate rejection.

### Hand-derived fixtures

```text
model=M-02|case=C-01|score_bp=7999
model=M-01|case=C-01|score_bp=8000
model=M-01|case=C-02|score_bp=0
model=M-02|case=C-02|score_bp=10000
model=M-01|case=C-01|score_bp=08000
```

Expected report:

```text
[{'model': 'M-01', 'cases': 2, 'passed': 1, 'total_score_bp': 8000},
 {'model': 'M-02', 'cases': 2, 'passed': 1, 'total_score_bp': 17999}]
```

Five input occurrences correspond to four distinct identities and one retransmission. M-01 has scores 8000 and 0; M-02 has 7999 and 10000. The inclusive threshold makes 8000 pass, while 7999 fails. Adding `model=M-01|case=C-01|score_bp=8001` causes rejection, not last-wins. Adding a malformed low-scoring row must also reject, not disappear before grouping.

### Implementation milestones and verification

1. Write the grammar and failure policy. Predict all fixtures before coding.
2. Implement `parse_evaluation(line)` with a simple string parser or trusted fixed regex, type/length checks and typed conversion.
3. Implement `summarize_evaluations(lines)` with a dictionary keyed by identity. Verify conflict detection before aggregation.
4. Aggregate unique values and sort model keys. Explain your choice of structures and why sorting a set's input alone would not enforce identity rules.
5. Test empty input, one zero score, exact threshold, maximum, invalid Unicode digits, malformed delimiter, invalid score, duplicate with different leading zeros, duplicate conflict, reversed input order, non-string row, 101 rows and input preservation.
6. Review all code for naming, small functions, explicit error policy and bounds. Independently compute totals using a simple reference loop or handwritten table; do not use the implementation under test to generate its own oracle.

**Acceptance:** exact report for all normal fixtures, explicit rejection of every invalid/conflicting fixture, deterministic output under input permutation, fresh returned records, preserved input, and an explanation of expected hashing cost plus sorting cost. Let N be input count, U distinct identities, G distinct models. Under bounded fields and expected hashing, a suitable design has O(1 + N + G log(G + 1)) time and O(1 + U + G) extra storage including returned report. State any assumptions and distinguish modeled cost from measured runtime. Do not implement a second unbounded parser merely to claim production readiness.

**Evidence:** requirements, pseudocode, implementation, independent expected-result table, execution command, observed test results, one defect/retest trace, review findings and a short explanation without AI. The project solution is intentionally not supplied; demonstrate your implementation independently. If the conflict test fails, return to grouping and deduplication before proceeding. If the parser accepts malformed text, revisit whole-string recognition and test negative cases before aggregation.

## 15. Industry applications and engineering boundaries

Parsing is a bridge between external representations and internal data models. In software services it supports protocol fields and configuration ingestion. In data engineering it helps validate controlled identifiers, classify simple log records and produce typed inputs for pipelines. In ML engineering it can detect malformed evaluation records before computing metrics, and in AI engineering it can check a narrowly specified response field before downstream use. In each case define what an accepted record means, who controls the format, how errors are surfaced, and how format changes are tested.

Do not use this introductory regex lesson to parse arbitrary HTML, JSON, CSV, programming languages or LLM responses that require structured schemas. Dedicated parsers and schema validation are the appropriate next layers. A model may produce syntactically valid but false or unauthorized content; matching the grammar does not establish truth, safety, authorization or correct reasoning. A text pattern cannot by itself defend against prompt injection. A valid log record also does not prove a measurement was collected honestly. Real systems require provenance, safe logging, versioned schemas, bounded ingestion, access controls, monitoring and explicit policy for incomplete data. Those topics belong to later engineering stages.

## 16. Safety, reproducibility and AI-assisted coding verification

Use synthetic fixtures and fixed patterns. Do not install unnecessary regex packages, execute input as code, upload private logs, or run expensive matching experiments. Document code-point and byte limits separately. In a real ingestion boundary impose byte and record-count limits before allocating full inputs; an in-memory exercise cannot provide that guarantee. Use standard library syntax compatible with Python 3.12; avoid relying on later additions such as the `\z` anchor introduced after that target. Do not use engine-specific behavior as a universal guarantee across regex flavors.

When AI assists with parser code, first write the grammar and expected results yourself. Inspect changes for broadened character classes, removed length checks, `search` in place of `fullmatch`, unrequested normalization, permissive wildcards, unsafe user-controlled patterns and ignored malformed rows. Verify that tests were not deleted or modified to accept an incorrect result. Maintain at least one holdout test not used while generating the code: for example a final newline, Unicode decimal digit, empty field, malformed ERR row or duplicate ID. Run tests locally and record actual outputs, not AI claims. Deliberately introduce one safe local defect (for instance use `\d` instead of `[0-9]` for an ASCII field), show that the test fails, then restore the original implementation and rerun. Never test dangerous workloads. Explain and reproduce the fix without AI assistance.

A suggested evidence record:

| Evidence item | Your entry |
|---|---|
| Interpreter and command | |
| Written grammar and business rules | |
| Hand-derived normal and invalid fixtures | |
| Observed output and mismatch explanation | |
| Independent variation and holdout test | |
| Deliberate defect and failed test | |
| Restored behavior and review finding | |
| AI assistance used, if any | |
| Complexity and resource assumptions | |

## 17. Knowledge assessment and mastery gate

Answer before consulting the preceding sections. Give one point per correctly justified answer (suggested target 14/16; this is a local lesson recommendation, not the official module completion policy).

1. What is the difference between parsing and semantic validation? Give a case that passes syntax but fails range checks.
2. Predict `'a||b|'.split('|')` and explain why removing empty strings may be wrong.
3. Why does `partition` return a separator, and how does it expose missing fields?
4. Explain the difference between `r'\d'` and the regex interpretation of that string.
5. What does `[A-Z]{2}` consume under default case-sensitive matching?
6. Compare `match`, `search` and `fullmatch` for `xSKU-123` using the SKU grammar.
7. Why can `$` allow a trailing newline in a search-based validator?
8. Explain why `\d` is not equivalent to `[0-9]` for Unicode text.
9. What is a successful empty match, and why is it not `None`?
10. Predict `re.findall(r'([A-Z])([0-9])', 'A1 B2')` and explain the shape.
11. What happens to captured separators in `re.split`?
12. Explain why `subn` can count a replacement even when the resulting text is unchanged.
13. Trace how `A+AB` matches `AAAB`. What does backtracking mean?
14. Why is an arbitrary regex not guaranteed linear time? Give two defensive design measures without executing an unsafe pattern.
15. Explain why a valid request ID does not imply permission to access that request.
16. Given a duplicate identity and conflicting typed values, describe the explicit handling required by the mini-project.

### Practical mastery requirements

Pass the guided labs and at least one independent parser variation. Demonstrate exact rejection of a suffix, a trailing newline, an invalid ASCII digit under the declared policy, and an out-of-range semantic value. Show that original inputs are preserved and malformed records do not disappear in reports. Explain your pattern, API choice, failure path and resource assumptions without AI. Complete the mini-project independently before treating this lesson as mastered; no score can compensate for an untested critical invalid-input path. If a gap remains, repeat the owning section and rerun the same expected-result tests, then use a fresh input. Do not change expected output merely to agree with a defect.

## 18. Summary and subsequent learning requirements

Choose the simplest parser that expresses the grammar. Use fullmatch when validating an entire fixed-format string, named groups when extracting fields, explicit type and size checks before matching, and semantic checks after conversion. Preserve meaningful textual identities, distinguish Unicode from deliberately ASCII formats, and never silently accept malformed records. Use independent fixtures, regression tests and clear failure behavior to establish trust in the code.

The next scheduled file is `../Projects/01-group-and-deduplicate-order-records.md`. That project integrates the module's collection-processing skills; this lesson does not change its original requirements or introduce a new required project repository. Review the earlier grouping, deduplication, sorting and complexity lessons before starting it. Formal module completion depends on the designated completion gate and independent evidence, not the number of learning files read.
