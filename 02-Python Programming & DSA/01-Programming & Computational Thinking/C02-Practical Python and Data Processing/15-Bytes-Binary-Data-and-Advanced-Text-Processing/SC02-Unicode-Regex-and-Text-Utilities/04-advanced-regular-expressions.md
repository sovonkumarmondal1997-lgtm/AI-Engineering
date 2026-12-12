# 04 — Advanced Regular Expressions

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Subcategory:** `SC02-Unicode-Regex-and-Text-Utilities/`  
**Scheduled position:** 62/88 in category · 04/16 in module  
**Technical baseline:** Python 3.13; standard library only  
**Level:** Beginner to advanced within the assigned scope  
**Suggested study time:** 4–5 focused hours, plus independent practice (estimate).

## 1. Purpose, prerequisites and learning outcomes

Imagine an inference service emitting thousands of lines of operational data. Each line should contain a severity, request identifier, latency and result. A loose text search might find an apparently valid identifier inside a corrupted line. A complicated search expression might also monopolize a worker when a malformed input causes excessive matching work. A useful parser needs an exact grammar, a predictable failure policy and explicit limits, not just an expression that succeeds on one example.

A regular expression (regex) describes a text pattern. Python's `re` module implements a specialized matching engine. You can use it to validate formats, locate substrings, extract fields or transform text. It is not a general-purpose parser, a guarantee of semantic correctness or a security boundary by itself.

After this lesson you should be able to independently:

- Translate written format requirements into a readable pattern and choose the correct matching API.
- Explain captures, alternation, backreferences, assertions, repetition and flags by tracing a match.
- Compare greedy, lazy and possessive repetitions and atomic groups, including when they change accepted inputs.
- Inspect match objects, handle failures, extract named fields and perform controlled substitutions.
- Reason about Unicode character classes, offsets and normalization without silently rewriting identifiers.
- Recognize ambiguous matching paths and design bounded input processing without executing stress payloads.
- Implement and verify a small synthetic log parser with negative tests and an explicit input contract.

### 1.1 Entry diagnostic

| Prerequisite | Check before continuing | Remediation |
|---|---|---|
| C01 Module 02 strings | Explain indexing, slicing, string immutability and escapes. | String and sequence lessons |
| C01 Module 03 Boolean logic | Explain why `if value is None` differs from `if not value`. | Conditional expressions |
| C01 Module 04 functions | Write a function returning a dictionary without global mutation. | Function contracts |
| C01 Module 05.07 | Recall literals, character classes and basic parsing. | Basic parsing and regular expressions |
| Module 06.07–08 | Reject bad external input with an explicit exception, not `assert`. | Boundary validation |
| Module 07.05, 07.10 | Explain byte versus text limits and why line iteration alone is not a record-size cap. | Encoding and streaming |
| [15.03 Unicode normalization and text pitfalls](03-unicode-normalization-and-text-pitfalls.md) | Explain why `é` and `e` + combining acute can compare unequal. | Unicode equivalence and field policy |

Diagnostic cues: an empty string is a value, `None` signifies absence; Python indexes text by code points; a successful `re` match may have length zero. Module 09 test knowledge helps; minimal `unittest` use is explained here. Do not claim prerequisites mastered just because you have read the files.

### 1.2 How to study and run examples

Use a private scratch directory and a UTF-8 editor. Run `python --version` (on Windows, `py -3.13 --version` if appropriate). No network, packages, production logs, credentials, GPUs or paid services are needed. Each numbered demonstration is independent; only the guided implementation and test suite share files. Expected output blocks are learning oracles, not your own observed results.

For each example: predict → execute → compare → modify one assumption → test a failure → explain without AI. Keep samples tiny; do not increase the size of deliberately ambiguous patterns or test them against live services. Use only synthetic records. Stop an exercise if it fails to complete promptly; do not retry with larger inputs. Use a supervised execution timeout for automated practice, not a claim that `re` supplies one.

## 2. From a written contract to a regular expression

### 2.1 Vocabulary and construction

| Term | Meaning in this lesson |
|---|---|
| Pattern | Expression describing acceptable text shapes |
| Subject | String being examined |
| Match | Successful result with start/end positions and optional captures |
| Literal | Character matched as itself |
| Metacharacter | Character with special pattern meaning |
| Character class | Set of permitted alternatives for one character |
| Quantifier | Repetition constraint applied to the preceding atom/group |
| Anchor/assertion | Position or context condition that consumes no characters |
| Capture | Matched substring recorded by a group |
| Backtracking | Revisiting an earlier matching choice after a later failure |

Start with a product code contract: exactly two ASCII uppercase letters followed by three ASCII digits. Derive `[A-Z]`, repeat it twice, then `[0-9]` repeated three times. Join the parts: `[A-Z]{2}[0-9]{3}`. Use `fullmatch`, rather than adding unnecessary anchors. A syntactically valid code still might not exist in the catalog.

| Syntax | Example | Interpretation |
|---|---|---|
| Literal | `AB` | A then B |
| Class | `[A-Z]` | One ASCII uppercase letter |
| Negated class | `[^,]` | One character other than comma (including newline unless excluded) |
| Dot | `.` | One character, normally excluding LF |
| Repetition | `a?`, `a*`, `a+` | Zero or one, zero or more, one or more |
| Bounded repetition | `a{2,5}` | Between two and five occurrences |
| Exact repetition | `a{3}` | Exactly three occurrences |
| Alternation | `cat\|dog` | Either alternative; `\|` is the operator |
| Literal special character | `\.` | A real period, not wildcard |

A raw string handles the Python-string layer, not the regex layer. `r'\d'` stores a backslash and `d`; the regex engine interprets them as a digit class. `r'\.'` becomes a literal dot match. A raw string cannot end in an odd number of backslashes. Avoid ordinary Python literals with invalid escapes.

**Demonstration 1 — derive and compare.**

```python
import re

pattern = r'[A-Z]{2}[0-9]{3}'
for text in ('AB123', 'prefix AB123', 'AB123x', 'AB১২৩'):
    print(repr(text), bool(re.fullmatch(pattern, text)))
print(bool(re.fullmatch(r'v\.[0-9]+', 'v.12')))
print(bool(re.fullmatch(r'v\.[0-9]+', 'vx12')))
```

```text
'AB123' True
'prefix AB123' False
'AB123x' False
'AB১২৩' False
True
False
```

Do not use a regex when a direct string operation is clearer. For an exact delimiter, `str.partition`, `split` with an explicit separator, or `startswith` often expresses the contract directly. Use `csv` for CSV quoting, `json` for JSON structure, and an appropriate parser for nested or formal languages. Regex can validate an already-extracted field but should not replace the complete grammar of those formats.

### 2.2 Choosing a matching API

| API | Purpose | Result if no match |
|---|---|---|
| `re.search(pattern, text, flags=0)` | First match anywhere | `None` |
| `re.match(pattern, text, flags=0)` | Match at start | `None` |
| `re.fullmatch(pattern, text, flags=0)` | Match the complete subject | `None` |
| `re.finditer(pattern, text, flags=0)` | Iterator of non-overlapping match objects | Empty iteration |
| `re.findall(pattern, text, flags=0)` | List of non-overlapping matching text/captures | Empty list |
| `re.compile(pattern, flags=0)` | Build a reusable pattern object | Invalid pattern raises `re.PatternError` |

A pattern object provides methods of the same names, with optional position/end-position parameters on matching operations. Compile once for stable rules in loops. This makes configuration and reuse clear; it does not prove faster matching or safe complexity. Python also caches some recently used patterns, but do not depend on cache capacity or eviction behavior.

**Demonstration 2 — matching boundaries.**

```python
import re

code = re.compile(r'[A-Z]{2}[0-9]{3}')
for text in ('AB123 trailing', 'x AB123', 'AB123'):
    print(bool(code.search(text)), bool(code.match(text)), bool(code.fullmatch(text)))
m = re.search(r'[0-9]+', 'id=42')
if m is not None:
    print(m.group(), m.span(), m.start(), m.end())
print(re.fullmatch(r'a*', '') is not None)
print(re.search(r'Z', 'abc') is None)
```

```text
True True False
True False False
True True True
42 (3, 5) 3 5
True
True
```

Match spans are half-open: `[start, end)`. For `str` subjects, these are code point offsets, not UTF-8 byte positions or visual columns. For `bytes`, they are byte offsets. A match is truthy even if the matched substring is empty. Never call `.group()` on `None`.

### 2.3 Groups, named captures and alternation

Parentheses change precedence: `ERR|WARN-code` means `ERR` or `WARN-code`, whereas `(?:ERR|WARN)-code` requires the suffix for both alternatives. Capturing parentheses additionally store text. Non-capturing groups `(?:...)` only organize the pattern. Named captures `(?P<name>...)` label fields for maintainers. Numeric capture groups begin at 1; group 0 represents the complete match. An optional group that never participated returns `None` unless a default is specified in `groups` or `groupdict`.

**Demonstration 3 — capture shape.**

```python
import re

p = re.compile(r'(?P<level>INFO|WARN):(?P<code>[0-9]{2})(?:-(?P<tag>[a-z]+))?')
for text in ('INFO:07-alpha', 'WARN:12'):
    m = p.fullmatch(text)
    if m is not None:
        print(m.group(0), m.groups(), m.groupdict())
print(re.findall(r'([A-Z])([0-9])', 'A1 B2'))
print(re.findall(r'(?:[A-Z][0-9])', 'A1 B2'))
print(re.search(r'cat|cater', 'cater').group())
print(re.fullmatch(r'cat|cater', 'cater').group())
```

```text
INFO:07-alpha ('INFO', '07', 'alpha') {'level': 'INFO', 'code': '07', 'tag': 'alpha'}
WARN:12 ('WARN', '12', None) {'level': 'WARN', 'code': '12', 'tag': None}
[('A', '1'), ('B', '2')]
['A1', 'B2']
cat
cater
```

Alternation attempts branches in order, not by longest possible match. If the rest of a pattern cannot succeed, an earlier branch can be reconsidered. `findall` returns whole matches with no captures, strings with one capture and tuples with multiple captures. Use `finditer` when offsets or the original match are required; avoid materializing its results unnecessarily.

### 2.4 Backreferences: match what was captured

A backreference demands the text previously captured, rather than repeating the capture's pattern. For example, `(?P<word>[a-z]+) (?P=word)` checks two identical lowercase words. Numeric `\1` refers to capture 1. In a replacement string, use `\g<name>` or `\g<1>` to avoid ambiguity with following digits. A capture can be updated by repetition; the last successful participation is what you inspect.

**Demonstration 4 — repeated text and capture history.**

```python
import re

for s in ('echo echo', 'echo other'):
    print(s, bool(re.fullmatch(r'(?P<word>[a-z]+) (?P=word)', s)))
print(bool(re.fullmatch(r'([a-z]+)-\1', 'abc-abc')))
print(re.fullmatch(r'([A-Z])+', 'ABC').group(1))
```

```text
echo echo True
echo other False
True
C
```

Backreferences are useful for small local consistency conditions. For more complicated relationships between fields, compare extracted values in Python instead. Backreferences extend expressive power beyond the simplest regular-language models; do not assume a linear-time guarantee.

## 3. Position assertions and repetition strategies

### 3.1 Anchors and zero-width conditions

`^` and `$` test positions at the beginning and end (with newline-specific behavior); `\A` and `\Z` test absolute string boundaries in Python 3.13. `$` also permits a position just before a final newline. For a complete-field validator, `fullmatch` avoids that final-newline surprise. `\b` tests a word boundary according to the current `\w` definition; it is not a language-aware word segmenter. In a class, `[\b]` represents a backspace.

Lookarounds check context without consuming it in the overall match:

| Assertion | Purpose | Example |
|---|---|---|
| `(?=...)` | Positive lookahead | `[0-9]+(?=ms)` |
| `(?!...)` | Negative lookahead | `(?!admin\Z)[a-z]+` |
| `(?<=...)` | Positive lookbehind | `(?<=id=)[0-9]+` |
| `(?<!...)` | Negative lookbehind | `(?<![0-9])[0-9]{2}(?![0-9])` |

Lookbehind in standard `re` requires a fixed-width subpattern: `(?<=AB|CD)` has width two; `(?<=A+)` does not. A negative lookahead is not a general denylist security strategy. The expression `(?!admin\Z)[a-z]+` is a small illustrative exclusion when used with `fullmatch`, not an authorization check.

**Demonstration 5 — assertions and compile errors.**

```python
import re

print(re.findall(r'[0-9]+(?=ms)', '10ms 2s 45ms'))
print(re.findall(r'(?<=id=)[0-9]+', 'id=12 code=34'))
print(re.findall(r'(?<![0-9])[0-9]{2}(?![0-9])', '7 23 456'))
print(bool(re.fullmatch(r'(?!admin\Z)[a-z]+', 'admin')))
print(bool(re.fullmatch(r'(?!admin\Z)[a-z]+', 'adminx')))
try:
    re.compile(r'(?<=a+)b')
except re.PatternError:
    print('invalid variable-width lookbehind')
```

```text
['10', '45']
['12']
['23']
False
True
invalid variable-width lookbehind
```

Trace `(?<=id=)[0-9]+` on `id=12`: the engine tries candidate positions; at index 3 the preceding three characters satisfy the assertion. The digits occupy indices 3–4, so the result spans `(3, 5)`. The `id=` prefix is not part of the matched substring. Captures inside successful positive assertions may be accessible, but avoid unnecessary side effects on capture numbering and keep assertions small.

### 3.2 Greedy, lazy and possessive quantifiers

A greedy repetition first tries to consume as much as allowed. A lazy repetition first tries as little as allowed. Both may revisit earlier choices. A possessive repetition commits to the chosen extent and does not give back characters to satisfy later tokens. Possessive syntax (`*+`, `++`, `?+`, `{m,n}+`) and atomic groups `(?>...)` are supported from Python 3.11.

**Demonstration 6 — different accepted matches.**

```python
import re

text = '[one][two]'
print(re.search(r'\[.*\]', text).group())
print(re.findall(r'\[.*?\]', text))
print(re.findall(r'\[[^\]\r\n]*\]', text))
print(bool(re.fullmatch(r'a+a', 'aaa')))
print(bool(re.fullmatch(r'a+?a', 'aaa')))
print(bool(re.fullmatch(r'a++a', 'aaa')))
print(bool(re.fullmatch(r'(ab|a)b', 'ab')))
print(bool(re.fullmatch(r'(?>ab|a)b', 'ab')))
```

```text
[one][two]
['[one]', '[two]']
['[one]', '[two]']
True
True
False
True
False
```

Dry run for `a+a` on `aaa`: the first `a+` consumes all three characters. The last literal `a` fails at end-of-input. The repetition gives back one character, the literal consumes it, and the match succeeds. For `a++a`, the first part does not give back a character; the same later literal fails. For `(?>ab|a)b`, the group consumes `ab`, then commits before the final `b` fails. This is why atomic constructs are not mechanical performance fixes: they may alter semantics. Prefer an unambiguous delimiter-aware class when appropriate. A bracket pattern here does not support nesting, escapes or arbitrary structured markup.

## 4. Flags, multiline handling and Unicode behavior

| Flag | Effect / caution |
|---|---|
| `re.I` / `IGNORECASE` | Case-insensitive matching; not full Unicode case folding |
| `re.M` / `MULTILINE` | Changes `^`/`$` behavior at LF boundaries; does not turn `match` into `search` |
| `re.S` / `DOTALL` | Allows dot to include LF |
| `re.X` / `VERBOSE` | Permits explanatory whitespace/comments outside character classes; escape literal spaces or use `[ ]` |
| `re.A` / `ASCII` | Restricts several shorthand classes and Unicode case-insensitive behavior for `str` patterns |
| `re.L` / `LOCALE` | Bytes-only, locale-sensitive behavior; avoid for portable Unicode processing |
| `re.U` / `UNICODE` | Redundant for `str` on Python 3; not for bytes |

Combine flags with `|`, or use scoped inline modifiers, for example `(?i:warn)` where only that group is case-insensitive. Global inline flags such as `(?i)` must appear at the beginning on this baseline. Avoid accidentally applying an entire pattern's relaxed case rules to identifiers that are supposed to be exact.

**Demonstration 7 — lines, dots and anchor surprises.**

```python
import re

text = 'INFO one\nWARN two\nINFO three'
print(re.findall(r'^INFO [^\n]+$', text, re.M))
print(bool(re.match(r'^WARN', text, re.M)))
print(bool(re.search(r'^WARN', text, re.M)))
print(bool(re.fullmatch(r'a.b', 'a\nb')))
print(bool(re.fullmatch(r'a.b', 'a\nb', re.S)))
print(bool(re.match(r'^OK$', 'OK\n')))
print(bool(re.fullmatch(r'OK', 'OK\n')))
```

```text
['INFO one', 'INFO three']
False
True
False
True
True
False
```

Treat LF/CRLF as a framing contract. A dot normally excludes LF but can include CR. Stripping everything with `.strip()` changes inputs: leading spaces and extra trailing characters may disappear before validation. Remove only a documented terminator and reject other embedded line breaks. Full incremental stream decoding belongs to 15.09.

### 4.1 Unicode character classes and comparison policies

For a Python `str` pattern, `\d` includes Unicode decimal digits, `\w` includes Unicode alphanumerics plus underscore, and `\s` covers Unicode whitespace. `\b` follows transitions around `\w`. These classes do not mean ASCII digits, user names, linguistic tokens or grapheme clusters. A combining mark need not be a word character. `re.ASCII` can be useful for a protocol, but it does not normalize text, and it does not make every literal or dot ASCII-only.

**Demonstration 8 — multilingual data.**

```python
import re
import unicodedata as u

print(bool(re.fullmatch(r'\d+', '১২৩')))
print(bool(re.fullmatch(r'\d+', '১২৩', re.A)))
print(bool(re.fullmatch(r'[0-9]+', '১২৩')))
print(bool(re.fullmatch(r'\w+', 'বাংলা')))
print(re.findall(r'\w+', 'e\u0301'))
print(bool(re.fullmatch('é', 'e\u0301')))
print(bool(re.fullmatch('é', u.normalize('NFC', 'e\u0301'))))
print(bool(re.fullmatch('ss', 'ß', re.I)))
print('ß'.casefold() == 'ss')
print(bool(re.fullmatch(r'[A-Z]', 'K', re.I)))
print(bool(re.fullmatch(r'[A-Z]', 'K', re.I | re.A)))
```

```text
True
False
False
False
['e']
False
True
False
True
True
False
```

Bengali vowel signs are combining marks, so treating `\w+` as a Bengali word validator can reject meaningful text. Case-insensitive ranges such as `[A-Z]` can match extra non-ASCII characters under Unicode case-insensitive matching (including Kelvin sign). A full casefold may expand one character into several. Normalize only where the field contract calls for it; retain original text, and document whether offsets refer to the source or the transformed string. NFC does not remove spoofing risk. Standard `re` does not provide a general Unicode grapheme matcher `\X` or property escape `\p{...}`. Use Unicode-aware tools in later specialized NLP work when needed.

### 4.2 Bytes patterns versus text patterns

`re` supports byte patterns for byte-oriented protocols. A bytes pattern cannot be mixed with a text subject. Unicode case/normalization policy applies to decoded `str`, not to arbitrary binary content. Decode according to the format, never use `str(raw_bytes)` as if it were decoding.

**Demonstration 9 — bytes and offsets.**

```python
import re

text = 'é ID=42'
raw = text.encode('utf-8')
print(re.search(r'ID=[0-9]+', text).span())
print(re.search(rb'ID=[0-9]+', raw).span())
try:
    re.search(r'ID=', raw)
except TypeError:
    print('pattern and subject types differ')
```

```text
(2, 7)
(3, 8)
pattern and subject types differ
```

The byte offset starts one later because `é` occupies two UTF-8 bytes. Binary framing remains the responsibility of the record format, not regex.

## 5. Substitution, splitting and literal user input

`sub(pattern, repl, string, count=0, flags=0)` replaces non-overlapping matches; `subn` also returns the replacement count. A replacement can be a string with reference syntax or a callable receiving a match. `split` splits around matches and includes separator captures if present. Empty matches require care: a zero-width expression is not equivalent to a visible delimiter. `re.escape` is for literal fragments embedded into patterns, not arbitrary replacement strings.

**Demonstration 10 — controlled transformations.**

```python
import re

print(re.sub(r'(?P<key>[a-z]+)=(?P<value>[0-9]+)',
             r'\g<key>:[\g<value>]', 'x=12 y=7'))
print(re.subn(r'[0-9]+', '#', 'x12 y7', count=1))
print(re.split(r'([,;])', 'a,b;c'))
print(re.split(r'[,;]', 'a,b;c'))
fragment = 'v1.2+'
print(bool(re.fullmatch(re.escape(fragment), 'v1.2+')))
print(bool(re.fullmatch(re.escape(fragment), 'v1x22')))
replacement = r'\1'
print(re.sub(r'X', lambda m: replacement, 'X'))
```

```text
x:[12] y:[7]
('x# y7', 1)
['a', ',', 'b', ';', 'c']
['a', 'b', 'c']
True
False
\1
```

For a user-provided search term, prefer `term in text` if all you need is literal containment. If composition with a regex is necessary, validate the term's size, escape it, and embed it into an otherwise fixed pattern. Escaping prevents interpreting that fragment as regex syntax; it does not validate the rest of the application or bound output expansion. A callable replacement can return literal backslashes without interpreting reference syntax. Do not claim regex-based redaction finds every secret or piece of personal data.

## 6. How the matching engine works and why resource limits matter

### 6.1 A conceptual execution model

```text
Pattern text + flags
        |
        v
Syntax analysis and compilation (invalid grammar -> pattern error)
        |
        v
Matching engine + subject + chosen start position
        |
        +-- literal/class consumes input
        +-- quantifier or alternation introduces choices
        +-- assertion checks position/context
        +-- group records a capture
        |
        +-- success -> Match object
        +-- failure -> reconsider eligible choices or return None
```

This is a teaching model, not a stable specification of CPython internal instructions. The engine can optimize some searches. Do not infer runtime just from this diagram or count a regex token as exactly one CPU instruction. Compiling the expression does not remove ambiguity. Searching unanchored text may examine multiple candidate starts. `fullmatch` removes the need for arbitrary substring starts but still may backtrack inside the pattern.

### 6.2 Ambiguity and ReDoS

Consider a hypothetical nested repetition that can split four identical letters into groups of one, two, three or four letters. There are three gaps between four letters; each gap can either be a boundary or not. Thus there are `2 ** 3 = 8` possible partitions, including `[4]`, `[1,3]`, `[3,1]`, `[2,2]`, `[1,1,2]`, `[1,2,1]`, `[2,1,1]`, and `[1,1,1,1]`. At length n (n >= 1) the partition count is `2 ** (n-1)`. This counts possible partitions, not measured engine steps. If a late condition rejects all candidates, ambiguous repetition can cause very large matching costs. ReDoS is a denial-of-service risk when matching consumes excessive CPU or prevents useful work.

**Demonstration 11 — safe arithmetic only.** No ambiguous expression is executed in this demonstration.

```python
for n in (1, 2, 3, 4, 5, 6):
    print(n, 2 ** (n - 1))
```

```text
1 1
2 2
3 4
4 8
5 16
6 32
```

Risk factors: overlapping branches in repeated groups, nested ambiguous repetition, unbounded input, long near-miss strings and dynamically supplied regexes. A simpler expression matching one or more ASCII letters does not need nested repetitions over the same alphabet. Rewrite based on the intended language, then check positive and negative fixtures. Lazy quantifiers alone do not eliminate ambiguity. Atomic groups may help only when committing is correct for the contract.

### 6.3 Defensive engineering checklist

- Fix patterns in reviewed application code. Do not compile arbitrary external regexes for this lab.
- Bound raw bytes before decoding or expensive processing; cap decoded text and record count as applicable.
- Prefer deterministic delimiters, non-overlapping branches and finite field lengths. Bound variable-size output and accumulator state.
- Match at the correct scope and check semantic rules after extraction. Keep failure diagnostics small and avoid echoing raw input.
- Standard `re` in Python 3.13 has no general timeout parameter for matching. An outer thread waiting with a timeout is not reliable cancellation of an already-running match.
- For a service that truly needs untrusted patterns, treat it as a separate design problem: assess restricted engines, compatible syntax, isolated processes, termination/CPU/memory budgets, concurrency limits and abuse controls. A timeout is not a substitute for sound pattern design. Defer implementation to concurrency and security modules.
- Do not run large adversarial inputs, live load tests or timing experiments against external systems. This lesson establishes correctness and conservative input budgets, not production throughput or attack resistance.

## 7. Guided practical coding — bounded synthetic log parser

### 7.1 Requirements before implementation

We will parse an already-framed record from a fictional inference worker. This is an original teaching format, not an actual service log format or a modification to the module's Q1 binary format.

```text
INFO req=AB123 latency=42ms result=OK
```

| Field | Exact contract |
|---|---|
| Severity | INFO, WARN or ERROR |
| Separator | One ASCII space at each specified position |
| Request code | Two ASCII uppercase letters, three ASCII digits |
| Latency | One to four ASCII digits; leading zero only for zero itself; 0–2500 ms inclusive |
| Result | OK or FAIL |
| Semantic rule | ERROR requires FAIL |
| Input | Exact built-in bytes, already framed, 1–96 bytes, strict UTF-8 |
| Output | Dict with level, request_id, latency_ms (integer), result |
| Failure | TypeError for wrong input type; ValueError or subclass for invalid record; short stable reason |

The bound is a lesson-specific defense. It cannot recover memory already allocated by a caller that materialized an enormous message. A real ingress layer must enforce limits while reading. No trailing line terminators are part of the record; the caller owns framing. The syntax is intentionally ASCII, so valid UTF-8 non-ASCII characters are still rejected. Preserve case and do not normalize fullwidth or lookalike identifiers into valid ASCII. Leading-zero rejection is a semantic choice for this synthetic format. This parser is a pure function: no files, network, logging or external side effects.

### 7.2 Data flow

```text
raw bytes -> type/length guard -> strict UTF-8 decode
          -> fullmatch(fixed grammar) -> named captures
          -> integer conversion -> semantic rules -> result dict
                    any invalid step -> reject, no result
```

Save the following as `bounded_log.py` in your scratch folder. First implement just the grammar and test it on one fixture. Then add the size guard and semantics. Do not change the expected tests to accommodate a bug.

**Demonstration 12 — guided implementation.**

```python
import re

MAX_RECORD_BYTES = 96
MAX_LATENCY_MS = 2500
LOG_PATTERN = re.compile(r'''
    (?P<level>INFO|WARN|ERROR) [ ]
    req=(?P<request_id>[A-Z]{2}[0-9]{3}) [ ]
    latency=(?P<latency>0|[1-9][0-9]{0,3})ms [ ]
    result=(?P<result>OK|FAIL)
''', re.VERBOSE | re.ASCII)


def parse_record(raw):
    """Return validated fields from one bounded synthetic log record."""
    if type(raw) is not bytes:
        raise TypeError('record must be bytes')
    if not 1 <= len(raw) <= MAX_RECORD_BYTES:
        raise ValueError('record size outside limit')
    try:
        text = raw.decode('utf-8', errors='strict')
    except UnicodeDecodeError as exc:
        raise ValueError('invalid UTF-8') from exc
    match = LOG_PATTERN.fullmatch(text)
    if match is None:
        raise ValueError('invalid record syntax')
    latency = int(match.group('latency'))
    if latency > MAX_LATENCY_MS:
        raise ValueError('latency outside limit')
    if match.group('level') == 'ERROR' and match.group('result') != 'FAIL':
        raise ValueError('ERROR requires FAIL')
    return {
        'level': match.group('level'),
        'request_id': match.group('request_id'),
        'latency_ms': latency,
        'result': match.group('result'),
    }


if __name__ == '__main__':
    print(parse_record(b'INFO req=AB123 latency=42ms result=OK'))
    for raw in (b'WARN req=AB123 latency=2501ms result=OK',
                b'ERROR req=AB123 latency=0ms result=OK',
                b'INFO req=AB123 latency=0ms result=OK extra'):
        try:
            parse_record(raw)
        except ValueError as exc:
            print(str(exc))
```

```text
{'level': 'INFO', 'request_id': 'AB123', 'latency_ms': 42, 'result': 'OK'}
latency outside limit
ERROR requires FAIL
invalid record syntax
```

Walkthrough: `len(raw)` counts bytes. Calculate the sample size: 4 for INFO, 1 separator, 9 for req=AB123, 1 separator, 12 for latency=42ms, 1 separator, 9 for result=OK; the total is **37** bytes. `decode` makes text without replacing bad bytes. `fullmatch` requires all fields; named captures return strings. `int` converts the already constrained digits. The maximum latency and cross-field rule remain readable Python logic. A dictionary is created only on success. The longest syntactically valid record is 42 bytes: 5 + 1 + 9 + 1 + 14 + 1 + 11 = 42. The 96-byte ingress budget is intentionally larger than any valid grammar record, permitting a clear syntax-failure category for some malformed records.

The `VERBOSE` pattern ignores ordinary formatting whitespace in the source pattern; `[ ]` explicitly requires one space in the record. Do not replace it with an unescaped space or `\s+`. The three severity choices start with distinct letters. Latency choices start with zero or a nonzero digit, and all repetitions are bounded. The input size check executes before decoding. Exception chaining retains the decode failure for internal debugging; a public boundary should report only a safe error category, not a full traceback or raw cause.

### 7.3 Trace the contract before running tests

| Input variation | Expected outcome | Stage |
|---|---|---|
| `INFO req=AB123 latency=0ms result=OK` | Accepted, integer 0 | Success |
| `ERROR req=AB123 latency=2500ms result=FAIL` | Accepted | Success |
| Latency 2501 | Rejected | Semantic range |
| Latency 01 | Rejected | Syntax |
| Extra field or LF | Rejected | Syntax |
| Bengali digits or fullwidth code letters | Rejected | Syntax, not encoding |
| Invalid UTF-8 byte | Rejected | Decode |
| 97 bytes | Rejected before decode | Size |
| Python string instead of bytes | Rejected | Type |

Keep validation separate from batch accounting. Do not catch every exception and call it a malformed record; programming errors must not be silently discarded. The mini-project will count known validation failures and stop on unexpected failures.

## 8. Automated testing and independent verification

Save the next block as `test_bounded_log.py` beside `bounded_log.py`. `unittest.TestCase` provides assertion methods that run even with optimized Python. `assertRaisesRegex` checks the exception class and an expected message fragment. Here all messages are fixed and harmless. `subTest` identifies failing examples without hiding them. The tests compare exact fields or exact error categories rather than simply checking that no crash occurred.

```python
import unittest
from bounded_log import parse_record, MAX_RECORD_BYTES


class LogParserTests(unittest.TestCase):
    def test_known_record(self):
        self.assertEqual(parse_record(b'INFO req=AB123 latency=42ms result=OK'), {
            'level': 'INFO', 'request_id': 'AB123', 'latency_ms': 42, 'result': 'OK'})

    def test_latency_boundaries(self):
        for n in (0, 1, 2499, 2500):
            with self.subTest(n=n):
                raw = f'WARN req=ZZ999 latency={n}ms result=OK'.encode('ascii')
                self.assertEqual(parse_record(raw)['latency_ms'], n)

    def test_semantic_range(self):
        for n in (2501, 9999):
            with self.subTest(n=n), self.assertRaisesRegex(ValueError, 'latency outside'):
                parse_record(f'INFO req=AB123 latency={n}ms result=OK'.encode('ascii'))

    def test_error_result_rule(self):
        self.assertEqual(parse_record(b'ERROR req=AB123 latency=0ms result=FAIL')['result'], 'FAIL')
        with self.assertRaisesRegex(ValueError, 'ERROR requires FAIL'):
            parse_record(b'ERROR req=AB123 latency=0ms result=OK')

    def test_missing_and_extra(self):
        for raw in (b'INFO req=AB123 latency=1ms',
                    b'INFO req=AB123 latency=1ms result=OK x',
                    b'x INFO req=AB123 latency=1ms result=OK'):
            with self.subTest(raw=raw), self.assertRaisesRegex(ValueError, 'syntax'):
                parse_record(raw)

    def test_spacing_and_line_endings(self):
        base = b'INFO req=AB123 latency=1ms result=OK'
        for raw in (base + b'\n', base + b'\r\n', base + b' ',
                    base.replace(b' ', b'\t', 1), base.replace(b' ', b'  ', 1)):
            with self.subTest(raw=raw), self.assertRaisesRegex(ValueError, 'syntax'):
                parse_record(raw)

    def test_numeric_grammar(self):
        for token in (b'01', b'-1', b'+1', b'10000', b'1.5', b''):
            with self.subTest(token=token), self.assertRaisesRegex(ValueError, 'syntax'):
                parse_record(b'INFO req=AB123 latency=' + token + b'ms result=OK')

    def test_non_ascii(self):
        for record in ('INFO req=AB১২৩ latency=1ms result=OK',
                       'INFO req=ＡB123 latency=1ms result=OK',
                       'INFO req=AB123 latency=১ms result=OK'):
            with self.subTest(record=record), self.assertRaisesRegex(ValueError, 'syntax'):
                parse_record(record.encode('utf-8'))

    def test_invalid_utf8(self):
        with self.assertRaisesRegex(ValueError, 'invalid UTF-8') as caught:
            parse_record(b'\xff')
        self.assertIsInstance(caught.exception.__cause__, UnicodeDecodeError)

    def test_size_precedes_decode(self):
        for raw in (b'', b'\xff' * (MAX_RECORD_BYTES + 1)):
            with self.subTest(n=len(raw)), self.assertRaisesRegex(ValueError, 'size outside'):
                parse_record(raw)
        with self.assertRaisesRegex(ValueError, 'syntax'):
            parse_record(b'X' * MAX_RECORD_BYTES)

    def test_type(self):
        for raw in ('INFO', None, bytearray(b'INFO')):
            with self.subTest(raw=raw), self.assertRaises(TypeError):
                parse_record(raw)

    def test_unexpected_severity_and_result(self):
        for raw in (b'DEBUG req=AB123 latency=1ms result=OK',
                    b'INFO req=AB123 latency=1ms result=MAYBE'):
            with self.subTest(raw=raw), self.assertRaisesRegex(ValueError, 'syntax'):
                parse_record(raw)


if __name__ == '__main__':
    unittest.main()
```

Run `python bounded_log.py`, `python -m unittest -v test_bounded_log` and `python -O -m unittest -v test_bounded_log`. Expect 12 passing test methods for each test command; actual elapsed time varies. Passing tests show agreement with these fixtures, not proof of every possible input or independent production approval.

### 8.1 Test design beyond the provided suite

Before writing your own tests, construct an independent table of expected accept/reject decisions from the field specification. For a fixed pattern, exercise each branch and each lower/upper boundary. Include near misses differing by one character. Check error precedence: a too-long invalid UTF-8 fixture must fail size validation, not decode. An exact input cap is not necessarily a valid record. Test zero-length matches separately from failure. Verify that a normalized candidate identifier is not silently substituted for the raw input.

A mutation is a deliberately introduced defect in a scratch copy. Remove the size guard, rerun the unchanged test suite and expect failure. Restore the original before continuing. A suite that still passes may lack a necessary assertion. Never weaken the test to make the faulty code pass; use source-control review or file comparison to prove restoration. Do not run this exercise against a real service or increase fixture sizes.

## 9. Complexity, memory and architecture

Let n be input length, m the pattern size, k the number of matches and L total replacement output length. For the guided parser, m is fixed and n <= 96 bytes; output fields have fixed maximum lengths. Type and length checks on built-in bytes are constant-size operations. UTF-8 decoding scales with input size and allocates a text representation. The fixed grammar has bounded repetitions and no overlapping unbounded alternatives. The number of fields is fixed; extraction and conversion have small bounded costs. This is a structural argument for the exercise's limited work, not a measured throughput guarantee. General regex matching has no single universal linear bound; input, pattern, engine and failed paths matter.

| Operation | Resource reasoning |
|---|---|
| Compile fixed pattern | Compilation work/metadata; reuse rather than rebuilding per record |
| Search | May examine several start positions; matching cost depends on pattern |
| `findall` | Allocates result list and captured strings/tuples; can grow with k |
| `finditer` | Avoids eager result list; iterator retains subject; retained matches can retain input |
| `sub` / `subn` | Builds output; replacement count and size matter; L can exceed n |
| Guided parser | Small fixed output, input cap before decoding, no external resource handles |
| Batch parser | Record cap plus aggregate byte/count cap and bounded state; not just a per-line limit |

A useful service boundary separates framing, parsing, semantic validation and business logic. Store a pattern near the domain contract and keep synthetic golden fixtures in tests. Prefer named captures and verbose patterns when several fields are involved; for trivial patterns a one-line expression is clearer. For a real service, track record rejection counts, reasons, input sizes and latency percentiles without logging sensitive records. Alert thresholds and profiling belong to Modules 18 and 21. Regex-based preprocessing in ML can affect token distribution and label consistency; version it and test multilingual regressions. In RAG and agent pipelines, regex can extract known structured markers but cannot authenticate commands, enforce permissions or neutralize prompt injection.

### 9.1 Industry applications and limitations

| Domain | Appropriate application | Boundary / trade-off |
|---|---|---|
| Backend | Route token or constrained field validation | Authorization remains separate |
| Data engineering | Extract fields from known semi-structured records | Use schema-aware tools for CSV/JSON; count rejects |
| DevOps/SRE | Filter synthetic operational logs | Avoid scanning unlimited payloads or claiming complete secret redaction |
| ML/NLP | Extract a fixed annotation format | Avoid language-dependent assumptions; preserve raw corpus |
| MLOps | Validate run metadata or artifact naming convention | Integrity/signature verification is separate |
| Generative AI | Check shape of model-generated text | Schema validation, tool authorization and semantic checks still required |
| AI infrastructure | Parse a documented telemetry format | Measure CPU/latency and protect ingestion budgets |

## 10. Debugging and common mistakes

| Symptom | Likely explanation | How to investigate / repair |
|---|---|---|
| Valid example returns `None` | Literal whitespace, wrong flag, escaping or boundary | Inspect `repr(text)`, `.pattern`, `.flags`; reduce to smallest fixture |
| Extra suffix accepted | Used search/match instead of fullmatch | Test appended garbage; choose fullmatch |
| `AttributeError` from `.group` | No match | Handle `None` before access |
| Wrong extracted group | Capture numbering changed | Use named captures; non-capturing groups for structure |
| Multiline behavior surprising | Confused M with S or `$` with exact end | Test LF and CRLF independently |
| Unicode digits accepted | `\d` on text is broader than ASCII | Use `[0-9]` for an ASCII contract |
| Canonical equivalent not found | Regex sees different code point sequence | Apply the agreed field normalization before matching; preserve original |
| Repeated output or slow near miss | Ambiguous repetitions or overly broad wildcard | Reduce pattern; use delimiter-aware grammar and small fixture |
| Pattern fails compilation | Invalid syntax, variable-width lookbehind, unsupported feature | Catch `re.PatternError` when diagnosing; consult version; fix configuration |
| Literal user text changes regex | Unescaped fragment | Prefer direct string search or `re.escape` with length limits |
| Backslash in replacement behaves unexpectedly | Replacement syntax interpreted | Use callable for literal replacement |
| Match offsets cannot locate bytes | Text offsets used as byte offsets | Use format's byte framing and explicit mapping |

Debug systematically: write the contract in one sentence, minimize the failing input, predict the desired span, inspect pattern flags, compare `search` and `fullmatch`, then add a regression test. `re.DEBUG` can print a compilation diagnostic for a trusted small pattern; its output is implementation-dependent. It is not a performance trace. Never print untrusted records or secrets while debugging real systems.

## 11. Independent coding exercises (do not use AI for the first attempt)

For each exercise write input/output contracts and tests before implementation. The examples below provide oracles, not complete solutions. All input is synthetic. Keep every record below 96 bytes unless the case intentionally tests rejection at 97 bytes; cap collections at 20 elements. No network or adversarial performance runs.

### Exercise 1 — exact code validator (foundation)

Implement `valid_code(text)` returning a Boolean for exact `str` inputs that satisfy the two-letter/three-digit contract. Reject non-str with `TypeError`; return False for length other than five. Use a compiled pattern. Cases: AB123 → True, AB012 → True, AB১২৩ → False, ab123 → False, AB123 followed by LF → False, empty → False. Explain why a partial search is wrong. Hint: compare with direct length and character checks as an independent oracle.

### Exercise 2 — named field extractor (intermediate)

Implement `parse_measurement(text)` for exact ASCII `sensor=AA12 value=7C`, with two uppercase letters and two digits in sensor id, unsigned canonical integer 0–99, unit C or F. Use one literal space, `fullmatch`, named groups, maximum 40 code points and explicit range checks if needed. Return a dict with integer value; reject missing unit, `07`, 100, non-ASCII digits, extra fields. Validate `sensor=AA12 value=0C` and `sensor=ZZ99 value=99F`. Explain how syntax and semantics differ. Do not interpret the numbers as physically plausible temperature ranges without a separate specification.

### Exercise 3 — literal keyword search (intermediate)

Implement `has_literal(text, term)` using direct containment as the oracle and an escaped regex for a secondary implementation. Accept exact `str` only, nonempty term up to 16 code points, subject up to 64. Case sensitive, no normalization. Inputs `('a v1.2+ b','v1.2+')` → True, `('v1x22','v1.2+')` → False, `('abc','.')` → False. Test backslashes, brackets and an empty term (reject). Compare both implementations on 20 tiny cases. Explain why replacement escaping differs.

### Exercise 4 — lookaround and boundaries (intermediate)

Extract exactly two-digit ASCII runs from a 64-code-point subject while excluding digits that are part of a longer ASCII digit run. Return `(substring, span)` pairs in order. For `7 23 456 89`, expect `('23',(2,4))` and `('89',(9,11))`. For `1234`, expect none; for `A12B`, expect `12` because letters are not prohibited. Include Unicode decimal digits next to ASCII digits and state that the rule is specifically about ASCII adjacency. Explain why a word boundary would express a different contract.

### Exercise 5 — Unicode-aware field policy (advanced)

Compare two modes: exact literal search and NFC-normalized literal search for the same authorized text field. Cap original and normalized text at 64 code points, reject empty search terms, use exact string containment or escaped regex. `Café` versus `Cafe\u0301` should match only in NFC mode. `ＡB` versus `AB` remains distinct in both modes. Return only a Boolean so transformed offsets are not mistaken for original offsets. Preserve originals. Add casefold as a separate optional policy on paper, not an implicit behavior. Explain why NFC is not sanitization.

### Exercise 6 — independent parser and regression defense (advanced)

Reimplement the guided record parser using simple string splitting and direct field checks, without copying the regex or guided solution. Enforce identical types, size, syntax, numeric and cross-field rules. Use the original 12-method test contract with a separate import (do not overwrite original tests). Create at least ten additional holdout cases, including one mutation in the regex parser: accept an extra trailing field by switching to `match` in a private copy. The independent implementation should reject it, and a regression test should fail on the mutant. Restore the original. Explain which implementation is more maintainable for this specific grammar and why. Do not attempt to generalize to arbitrary quoted or nested logs.

## 12. Practical mini-project — Synthetic Log Quality Auditor

This small lesson project is separate from the canonical module project. Build it only after completing the guided lab and attempting the independent exercises. Its purpose is to turn validation into observable batch accounting, not to design a full log ingestion platform.

### 12.1 Functional and non-functional contract

Input: a finite list of already-framed synthetic bytes, with a maximum of 20 records and 1,024 aggregate raw bytes. Each record must obey Section 7 for acceptance. For this exercise use an exact built-in list of exact bytes elements; reject a wrong container/element type as a fatal caller contract failure. Check count before iterating and aggregate budget before parsing any records. Do not silently truncate over-budget input. In a real reader the budget belongs before full materialization; this is a small in-memory lab.

Output: one dictionary containing total, accepted, rejected, accepted counts by level (INFO/WARN/ERROR, including zero counts), and counts by documented reason. No raw record, user identifier or full traceback in the summary. A malformed record is rejected and counted, and the batch continues; a batch-level budget violation or unexpected exception is fatal with no published summary. No files need to be written. Retain no unbounded list of matches or errors. The parser API remains separate from the aggregator. Use `ValueError` only for documented record errors; when classifying errors, check stable reason categories and re-raise unknown failures rather than hiding defects. A dedicated domain exception could improve this contract in a later revision.

### 12.2 Known-answer fixture

| Index | Record (shown as text; encode valid text as ASCII/UTF-8) | Expected |
|---:|---|---|
| 1 | INFO req=AB123 latency=42ms result=OK | Accepted |
| 2 | WARN req=CD456 latency=2500ms result=OK | Accepted |
| 3 | ERROR req=EF789 latency=0ms result=FAIL | Accepted |
| 4 | INFO req=AB123 latency=2501ms result=OK | Range reject |
| 5 | ERROR req=CD456 latency=1ms result=OK | Semantic reject |
| 6 | INFO req=EF789 latency=01ms result=OK | Syntax reject |
| 7 | INFO req=AB১২৩ latency=1ms result=OK | Syntax reject |
| 8 | Single byte 0xFF | Decode reject |
| 9 | Empty bytes | Size reject |
| 10 | INFO req=AB123 latency=42ms result=OK followed by LF | Syntax reject |

Expected: total 10; accepted 3; rejected 7; accepted counts INFO=1, WARN=1, ERROR=1; rejected reason counts syntax=3, range=1, semantic=1, decode=1, size=1. Verify the arithmetic independently. Duplicate request identifiers are not deduplicated; each record is a separate observation. Do not infer the health of a real system from these synthetic counts.

### 12.3 Implementation milestones and acceptance gate

1. Write the batch contract and expected fixture report before coding.
2. Implement validation of the batch type, count, element types and aggregate size. A 21-record fixture and a 1,025-byte aggregate fixture should fail before record processing (use small synthetic bytes only).
3. Call the guided parser or your independently verified equivalent. Separate syntax/encoding errors from unexpected implementation errors. Count known rejects by reason.
4. Verify the summary and invariant `total == accepted + rejected`. Return zero counts for an empty list. Include all severity keys. No data-dependent growth beyond the fixed categories.
5. Inject an unexpected `RuntimeError` in a scratch test or use a small test double with a deliberate failure; show it propagates and no successful summary is returned. Do not mock the parser for tests of actual grammar behavior.
6. Record your version, commands, fixture, expected/actual result, limitations and any correction. Write a short README in your private learner workspace, not an additional canonical curriculum file.

Acceptance: the fixture matches every specified count, wrong types and budget violations are fatal, valid 20-record and exact 1,024-byte boundary batches are processed (they may contain malformed records), 21 and 1,025 are rejected, source records unchanged, an unexpected failure propagates, no raw record data appears in output, and all independent tests pass. Explain why a bounded list implementation is not a streaming service. No claims about production-scale performance or deployment.

## 13. Knowledge assessment, mastery and evidence

Answer without the code open. Then compare the answer cues below and implement one short demonstration of each failed concept.

| Question | What to demonstrate in your answer |
|---|---|
| Why is `match` not a whole-field check? | Prefix acceptance vs fullmatch |
| What does a zero-length successful match return? | Match object, not None |
| When does `findall` return tuples? | Multiple capturing groups |
| What does a backreference constrain? | Previously captured text, not group pattern |
| Does lazy matching remove backtracking? | No; it changes choice order |
| What does an atomic group sacrifice? | Reconsideration of committed internal choices |
| Why does variable-width lookbehind fail here? | Standard re's fixed-width requirement |
| How do M and S differ? | Anchor behavior vs dot behavior |
| Why is `\d` unsuitable for some protocols? | Unicode decimal digits vs ASCII contract |
| Why can `\w` fail on Bengali text? | Not every combining mark belongs to its class |
| What is the risk in treating regex offsets as bytes? | Text indices and byte offsets differ |
| What does `re.escape` protect? | A literal pattern fragment, not arbitrary replacement or application security |
| What is ReDoS? | Excessive matching work that threatens availability |
| Can `re.compile` guarantee a runtime limit? | No; bound inputs and review pattern structure |
| Why validate latency after regex matching? | Domain constraint is separate from shape |

Mastery gate (lesson-level proposal, not official stage policy): explain all five core distinctions (partial/full match, capture/grouping, greedy/lazy/possessive, Unicode/ASCII, syntax/semantics); independently solve Exercises 1–4 and one of 5–6; complete the mini-project; pass own holdout tests including size, malformed Unicode and trailing fields; demonstrate the mutation test; explain the implementation without AI. Any failed critical safety or correctness check blocks progression, regardless of other scores. Repeat failed exercises after revising the responsible section. Revisit them the following day and week as a study habit.

### 13.1 Evidence record template (proposed)

| Field | Your evidence |
|---|---|
| Python version / OS / environment | Not recorded yet |
| Source file and test command | Not recorded yet |
| Input fixture and expected output | Not recorded yet |
| Actual output and test result | Not executed by learner |
| Negative and boundary case | Not executed by learner |
| Mutation failure and restoration | Not executed by learner |
| Independent explanation and remaining gaps | Pending |

For AI-assisted coding, first derive the grammar and tests manually. Review every generated change against the input contract, inspect pattern flags and ambiguity, execute the unchanged tests, and retain holdout fixtures that were not provided to the generator. Reject suggestions that remove caps, switch from fullmatch to search, silently normalize identifiers, swallow exceptions or weaken tests. Reproduce the solution without AI. An agent's claim of success is not execution evidence.

## 14. Version compatibility and handoff

Python 3.13 is the teaching baseline; possessive quantifiers and atomic groups need 3.11 or later. `re.PatternError` is the preferred exception name in 3.13; `re.error` remains an alias and is appropriate for older versions. Do not use newer syntax such as `\z` on this baseline; choose fullmatch or appropriate existing boundaries. Unicode behavior depends on the runtime's character database. There is no third-party `regex` dependency in this lesson. Other engines may have different syntax, timeout capabilities, character classes and matching order. Test behavior explicitly before porting a pattern. All paths in this lesson are logical curriculum paths, not assumptions about your operating system.

Next: [05 — difflib, textwrap and string utilities](05-difflib-textwrap-and-string-utilities.md) builds on controlled text comparison and transformations; [09 — text/binary boundaries and stream decoding](09-text-binary-boundaries-and-stream-decoding.md) covers incremental decoding and framing. Module 17 owns deeper security engineering, Module 21 owns measured performance, and the DSA stage owns formal string algorithms. The module project retains its Q1 header, byte-length checks, strict UTF-8 and NFC text-field policy; regex is only an optional field-level check when the chosen project contract requires one.

**Key engineering principle:** a regular expression is a small executable specification. Its success is useful only when the matching scope, input limits, text representation, semantic rules and verification evidence are explicit.
