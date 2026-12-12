# 05 — Difflib, Textwrap and String Utilities

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Subcategory:** `SC02-Unicode-Regex-and-Text-Utilities/`  
**Scheduled position:** 63/88 in category · 05/16 in module  
**Technical baseline:** Python 3.13, standard library only  
**Level:** Beginner to advanced within the assigned scope  
**Suggested study time:** 3–4 focused hours plus independent practice (estimate).

## 1. Purpose and learning outcomes

Suppose a deployment review contains two configuration snapshots. One changes a retry setting, one reorders lines, and another changes only the Unicode representation of a label. A reviewer needs to see the differences without accidentally modifying the source. A similarity score may help prioritize reviews, but it cannot establish that two configurations behave identically. A readable report must distinguish what was observed from what was inferred.

This lesson develops three complementary capabilities: comparing sequences (`difflib`), formatting text for readers (`textwrap`), and constructing or transforming strings (`str` and `string`). The preceding Unicode lesson establishes why textual identity depends on representation. Here you apply that understanding to real processing workflows rather than repeating normalization theory. The next lesson (15.09) addresses decoding text across arbitrary byte-stream boundaries.

By the end you should be able to:

- Select exact equality, canonical comparison or heuristic similarity according to an explicit field policy.
- Trace matching blocks, similarity calculations and edit opcodes, and produce readable differences without claiming minimal edits.
- Compare two small reports using a unified diff while preserving both originals, including whitespace and line boundaries.
- Wrap, fill, shorten, indent and dedent display text without confusing presentation with data transformation.
- Use string methods, ASCII constants, translation tables and `string.Template` correctly, including failure cases.
- Implement a bounded configuration review tool with strict decoding, explicit contracts, meaningful errors and automated tests.
- Explain the trade-offs between accuracy, readability, memory, computational cost and security, and reproduce the work without AI.

### 1.1 Entry diagnostic

| Prerequisite | Diagnostic | Remediation |
|---|---|---|
| C01 Modules 02–04 | Explain immutable strings, lists, slices, functions and loops. | Review core types and function contracts. |
| 06.07–08 | Reject a bad input with an explicit exception; explain why `assert` is insufficient. | Boundary validation and assertions. |
| 07.01, 07.05, 07.10 | Explain strict UTF-8 decoding, newline translation, and byte versus character limits. | Text files, encodings and bounded reads. |
| 15.01 and [15.03](03-unicode-normalization-and-text-pitfalls.md) | Predict the byte and code-point counts of composed and decomposed `é`; explain NFC. | Bytes and Unicode normalization. |
| 15.04 | Explain why CSV cannot be reliably parsed with `split(',')` or an arbitrary regex. | Advanced regex and format-aware parsing. |
| Module 09 (bridge) | Describe a positive test, a negative test and a regression test. | Basic testing; the lab introduces `unittest` usage if needed. |

Diagnostic answers: composed `é` has one code point and two UTF-8 bytes; `e` followed by U+0301 has two code points and three UTF-8 bytes. NFC can make their code-point sequences equal. Neither representation is inherently an invalid name. An immutable string cannot be edited in place; assigning the result of a method binds a name to a value. If you cannot independently explain these answers, revisit the indicated lessons before the guided exercise.

### 1.2 Study and environment

Use a UTF-8 editor and a private scratch directory. Run `python --version`; on Windows use `py -3.13` if appropriate. Run `python -c "import unicodedata as u; print(u.unidata_version)"` to record the Unicode database version. No external packages, network, GPU, credentials or production documents are needed. Each demonstration is independent; only the guided implementation and its test suite share files. Expected outputs are learning oracles, not a claim about your own execution.

For each example: predict the result, run it, compare against the expected output, change one input, check a failure, then explain the result in your own words. Keep original text and derived representations separate. Do not increase sample sizes merely to stress the comparison algorithm.

## 2. Text comparison from first principles

### 2.1 A comparison is a contract

| Term | Meaning |
|---|---|
| Sequence | An ordered collection, e.g. code points in a string or lines in a list. |
| Element | One item at the chosen granularity, e.g. a code point, line or token. |
| Exact equality | Both sequences contain equal elements in the same order. |
| Normalization | Transformation into a specified representation, such as Unicode NFC. |
| Similarity | A score under a chosen algorithm; not necessarily an equivalence relation. |
| Diff | A description of how one sequence differs from another. |
| Opcode | A tagged pair of index ranges describing a change. |
| Context | Unchanged lines displayed around a changed region. |
| Hunk | A group of nearby changes and their surrounding context. |
| Presentation | A derived representation intended for readers, not the original data. |

Consider two reports `status=ready` and `status=not_ready`. They share many characters, but may describe opposite operational states. A one-character change in `allow=false` to `allow=true` can be consequential even if most of a long configuration is unchanged. Do not interpret a score of 0.95 as a 95% probability of correctness, a confidence level, or evidence that a deployment is safe.

Choose your equality relation first:

| Question | Suitable approach |
|---|---|
| Are files byte-for-byte identical? | Compare `bytes`; use a trusted integrity mechanism where appropriate. |
| Are decoded strings identical? | `a == b` after explicit decoding. |
| Are these canonically equivalent labels? | Compare NFC values, only when that field allows canonical equivalence. |
| Are these search candidates worth reviewing? | A heuristic score and human or domain-specific verification. |
| Are the configurations behaviorally equivalent? | Parse actual format, validate schema and compare relevant domain values. |
| What exact lines changed? | Line-oriented diff retaining original boundaries. |

The order of elements matters. A dictionary comparison after parsing can ignore key order where the format permits it, but cannot prove identical text; a line comparison retains presentation differences. A comparison is not a merge, edit or authorization decision.

### 2.2 Demonstration 1 — exact versus normalized comparison

```python
import unicodedata as ud

a = 'café'
b = 'cafe\u0301'
print(a == b)
print(len(a), len(b))
print(len(a.encode('utf-8')), len(b.encode('utf-8')))
print(ud.normalize('NFC', a) == ud.normalize('NFC', b))
print(a.encode('utf-8').hex(), b.encode('utf-8').hex())
```

Expected output:

```text
False
4 5
5 6
True
636166c3a9 63616665cc81
```

The first three letters use three bytes; the composed letter uses two, whereas the decomposed final letter and combining accent use three in total. The original values remain unchanged. Do not overwrite the raw document with NFC output unless its data contract calls for that. `NFKC`, casefolding, whitespace collapse and accent removal can erase intentional distinctions. For example `①` and `1` can become equal under NFKC but need not denote the same identifier. A derived key must never silently replace a primary identifier, signature, password, code snippet or protected original.

## 3. `difflib`: sequence comparison and similarity

`difflib` is a standard-library module that operates on sequences, most commonly strings or lists of lines. No installation is needed. A `SequenceMatcher` works with hashable elements (strings and integers qualify; lists and dictionaries do not). The granularity is a design decision: passing a string compares code points, passing a list of lines compares lines, and passing a list of words compares words. Results cannot be directly compared across granularities as if they were calibrated on the same scale.

### 3.1 How `SequenceMatcher` works

Constructor: `SequenceMatcher(isjunk=None, a='', b='', autojunk=True)`. The first argument is a predicate identifying elements that should not serve as primary match anchors, or `None`. The second and third arguments are the old and new sequences. `autojunk` enables a heuristic for frequently repeated elements of the second sequence.

A useful mental model (not executable implementation):

```text
Sequence A                    Sequence B
    |                              |
    |        index elements of B   |
    +---------- match ------------ +
               contiguous block
                 /          \
           compare left     compare right
                 \          /
                 ordered matching blocks
                         |
                 score or change opcodes
```

The implementation looks for contiguous matching regions, choosing a longest suitable block and examining surrounding regions. It is designed to find human-understandable matches, not necessarily the smallest possible edit script. It indexes eligible elements in `b` to candidate positions and can reuse that index if many candidate sequences are compared against the same `b`. A match block stores a start in each sequence and the number of matched elements; different blocks do not overlap. Ties favor earlier positions in `a` and then `b` for `find_longest_match`.

With default autojunk, if `b` has at least 200 elements, sufficiently frequent non-junk elements are removed from the main candidate index: the number of occurrences beyond the first must exceed one percent of `len(b)` (integer threshold in the implementation). They may still appear in extended matching blocks. Turning it off can help repeated data, but can increase work substantially. An explicit `isjunk` predicate influences matching, not a transformation that deletes whitespace from the sequences. Neither option promises that a change in an ignored character is irrelevant.

Example of choosing granularity: a 100-line report with one changed digit in one line has 99 identical lines (line score often 0.99 when order is unchanged), while a character score also counts all the unchanged characters within that edited line. The two answers are answering different questions. For a configuration review, prefer exact lines and display changed content rather than relying on a score.

### 3.2 The ratio formula

Let `M` be the sum of lengths of the chosen matching blocks and `T = len(a) + len(b)`. When `T > 0`:

```text
ratio = (2 × M) / T
```

For two empty sequences, the method returns `1.0`. For one empty sequence and one nonempty sequence, `M = 0` and the result is `0.0`. For `abcX` and `abcY`, the common block `abc` has three elements, `T = 4 + 4 = 8`, so `2 × 3 / 8 = 0.75`. The units cancel: this is a dimensionless score. It is not Levenshtein edit distance, cosine similarity, Jaccard similarity or semantic similarity. Those methods have different objectives and belong to later algorithm and ML topics.

### 3.3 Demonstration 2 — inspect the score and blocks

```python
from difflib import SequenceMatcher

s = SequenceMatcher(None, 'abcX', 'abcY', autojunk=False)
print(s.ratio())
print([tuple(block) for block in s.get_matching_blocks()])
print(s.get_opcodes())
print(SequenceMatcher(None, '', '').ratio())
```

Expected output:

```text
0.75
[(0, 0, 3), (4, 4, 0)]
[('equal', 0, 3, 0, 3), ('replace', 3, 4, 3, 4)]
1.0
```

The final zero-length match is a sentinel at the ends, not an extra character. `get_opcodes()` returns tuples `(tag, i1, i2, j1, j2)`, using ordinary half-open slice bounds. The first tuple says `a[0:3]` equals `b[0:3]`; the second says replace `a[3:4]` with `b[3:4]`. A replacement can cover unequal lengths.

| Tag | Interpretation |
|---|---|
| `equal` | Slices are identical. |
| `replace` | Substitute the old slice with the new slice. |
| `delete` | Remove the old slice; the new range is empty. |
| `insert` | Insert the new slice; the old range is empty. |

`get_grouped_opcodes(n=3)` yields groups of edits with nearby unchanged elements. `find_longest_match(alo, ahi, blo, bhi)` locates a matching block in selected ranges. `quick_ratio()` and `real_quick_ratio()` are upper bounds on `ratio()`; they are not interchangeable with it and may substantially overestimate it. `set_seq1` and `set_seq2` change the inputs and invalidate appropriate cached results; use fresh immutable snapshots, or do not mutate supplied sequences while the matcher is in use.

### 3.4 Demonstration 3 — trace change operations and rebuild

```python
from difflib import SequenceMatcher

old = ['alpha', 'old', 'beta', 'drop', 'gamma']
new = ['alpha', 'new', 'beta', 'gamma', 'added']
matcher = SequenceMatcher(None, old, new, autojunk=False)
rebuilt = []
for tag, i1, i2, j1, j2 in matcher.get_opcodes():
    print(tag, old[i1:i2], '->', new[j1:j2])
    if tag == 'equal':
        rebuilt.extend(old[i1:i2])
    elif tag in ('replace', 'insert'):
        rebuilt.extend(new[j1:j2])
print(rebuilt == new)
```

Expected output:

```text
equal ['alpha'] -> ['alpha']
replace ['old'] -> ['new']
equal ['beta'] -> ['beta']
delete ['drop'] -> []
equal ['gamma'] -> ['gamma']
insert [] -> ['added']
True
```

For `delete`, the program appends nothing. For `replace` and `insert`, it appends the corresponding new elements. This reconstruction is a useful invariant to test; it does not demonstrate that the script is minimal. It requires access to the new sequence, so it is not a stand-alone patch representation.

### 3.5 Demonstration 4 — asymmetry and candidate suggestions

```python
from difflib import SequenceMatcher, get_close_matches

for a, b in [('tide', 'diet'), ('diet', 'tide')]:
    print(a, b, SequenceMatcher(None, a, b).ratio())
s = SequenceMatcher(None, 'ab', 'ba')
print(s.ratio(), s.quick_ratio(), s.real_quick_ratio())
print(get_close_matches('retrys', ['retry', 'retries', 'timeout'], n=2, cutoff=0.6))
```

Expected output:

```text
tide diet 0.25
diet tide 0.5
0.5 1.0 1.0
['retry', 'retries']
```

Even with autojunk disabled, tie choices can yield order-dependent results. A similarity threshold must be treated as an application policy calibrated on representative examples, not a universal constant. `get_close_matches(word, possibilities, n=3, cutoff=0.6)` returns up to `n` candidate strings, ordered by the implementation's similarity ranking, after excluding scores below `cutoff`. It requires a positive `n` and a cutoff in [0,1]. Use it for spelling or label suggestions, not to automatically join customer records or correct permissions. Limit candidate count and candidate lengths. Do not rely on tie ordering as a business rule.

### 3.6 Demonstration 5 — repeated elements and autojunk

```python
from difflib import SequenceMatcher

# Small controlled example, just enough to cross the heuristic threshold.
a = 'X' + 'a' * 200
b = 'Y' + 'a' * 200
for flag in (True, False):
    s = SequenceMatcher(None, a, b, autojunk=flag)
    print(flag, round(s.ratio(), 3))
```

Expected output:

```text
True 0.0
False 0.995
```

There are 201 elements in each string. The repeated `a` cannot act as a primary match anchor with the default heuristic, and the first elements differ. With autojunk disabled the matcher finds a 200-element block, so the ratio is `400 / 402 ≈ 0.995025`. This is an illustration of heuristic behavior, not a performance benchmark. Repeated symbols are normal in DNA-like data, whitespace-heavy reports and generated code; measure the actual impact before selecting a policy.

## 4. Generating differences for humans

### 4.1 Unified diff anatomy

A unified diff generally has a header for the old and new inputs, one or more hunk headers and changed/context lines. In a hunk, a space marks a context line, `-` marks a line from the old input, and `+` marks a line from the new input. The header `@@ -1,3 +1,3 @@` means a region starting at line 1 with three old lines and a region starting at line 1 with three new lines. A count of 1 is usually omitted; zero-length ranges follow diff range conventions. Line numbers in headers are not Python indices. The header labels are descriptions, not file content.

`difflib.unified_diff(a, b, fromfile='', tofile='', fromfiledate='', tofiledate='', n=3, lineterm='\n')` accepts sequences of strings and returns an iterator producing diff lines. `n` controls surrounding context. `lineterm` controls the endings of generated control lines such as headers; it does not add missing newlines to every original line. Input strings should retain their line terminators if the output will be joined as a text document. If inputs have no endings, one may choose `lineterm=''` and join elements with `\n` for display; do not mix conventions unintentionally.

### 4.2 Demonstration 6 — preserve a configuration snapshot

```python
from difflib import unified_diff

old = 'mode=batch\nretry=2\nregion=local\n'
new = 'mode=batch\nretry=3\nregion=local\n'
diff = ''.join(unified_diff(old.splitlines(keepends=True),
                            new.splitlines(keepends=True),
                            fromfile='before', tofile='after', n=1))
print(diff, end='')
print('old unchanged:', old == 'mode=batch\nretry=2\nregion=local\n')
```

Expected output:

```text
--- before
+++ after
@@ -1,3 +1,3 @@
 mode=batch
-retry=2
+retry=3
 region=local
old unchanged: True
```

Use `print(diff, end='')` to avoid adding another newline. Identical inputs yield no diff lines, not an error. Keep the originals: a diff may omit unchanged regions, and does not by itself encode all original data. If an input contains a final line without a newline, `difflib` may output a content line without a newline and joining can run it into the next line. It does not guarantee conventional external patch-tool handling of missing final newlines. Inspect `repr()` or display line entries separately, record final-newline state, or require a precise format contract (as in the guided lab).

### 4.3 Alternative views and appropriate boundaries

| API | Purpose and limitation |
|---|---|
| `context_diff` | Another line-oriented format with separate old/new context sections. |
| `Differ().compare` / `ndiff` | Human-oriented lines with intraline hints (`? `); hints are not original content. |
| `restore(delta, which)` | Recovers sequence 1 or 2 from an `ndiff`-style delta, not a unified diff. Materialize the iterator if reused. |
| `HtmlDiff` | Creates an HTML comparison table or document; descriptions must be escaped if untrusted. Browser output and sensitive content need separate policy. |
| `diff_bytes` | Supports byte-line comparisons through a chosen diff function, returning byte lines; no guessed text encoding. |

### 4.4 Demonstration 7 — reversible `ndiff` and byte comparison

```python
import difflib

old = ['cat\n']
new = ['cut\n']
delta = list(difflib.ndiff(old, new))
print(list(difflib.restore(delta, 1)) == old)
print(list(difflib.restore(delta, 2)) == new)
print(list(difflib.diff_bytes(difflib.unified_diff,
                             [b'\xff\n'], [b'\xfe\n'],
                             fromfile=b'old', tofile=b'new'))[-2:])
```

Expected output:

```text
True
True
[b'-\xff\n', b'+\xfe\n']
```

`diff_bytes` is appropriate when comparing small raw byte lines with an unknown or inconsistent encoding; it does not validate or infer encoding. Avoid printing raw untrusted binary to terminals. For a structured binary format use the preceding `struct` lesson instead of assuming bytes form meaningful lines. For JSON, YAML, TOML, CSV or source code, distinguish display comparison from semantic validation. Never feed a diff directly into a deployment or automatically apply changes based only on a similarity score.

## 5. `textwrap`: presentation for readers

Reports may need a narrow console, a paragraph in an email or an indented explanation under a heading. `textwrap` is for presentation, not protocol encoding, schema validation or terminal escape removal. Its usual width is measured in Python string characters (code points), not UTF-8 bytes or terminal cells. For example a combining accent may occupy no separate display cell and an East Asian character may occupy two; an emoji cluster can contain many code points. Do not split user-visible text by arbitrary code points when grapheme-safe truncation is required.

### 5.1 Select the right API

| API | Input and result | Suitable use |
|---|---|---|
| `wrap(text, width=70, **kwargs)` | Single paragraph → list of lines without final newlines | Line-by-line rendering. |
| `fill(text, width=70, **kwargs)` | Single paragraph → newline-joined string | Simple report paragraph. |
| `shorten(text, width, placeholder=' [...]', **kwargs)` | Whitespace-collapsed shortened text | Display preview; drops words if needed. |
| `dedent(text)` | Text → common indentation removed | Multiline source literals used as fixtures. |
| `indent(text, prefix, predicate=None)` | Text → selected lines prefixed | Quoted blocks and nested report sections. |
| `TextWrapper(...)` | Reusable object with options and `wrap`/`fill` methods | Multiple paragraphs with a consistent style. |

Options: `initial_indent` and `subsequent_indent` consume part of the target width; `expand_tabs`, `tabsize` and `replace_whitespace` control whitespace handling; `drop_whitespace` drops line-edge whitespace; `break_long_words` and `break_on_hyphens` control break points. `max_lines` and `placeholder` can discard remaining content. A non-positive width is invalid; too-long placeholders can raise `ValueError` when truncation is needed. If breaking long words is disabled, output may exceed the requested width. `fix_sentence_endings` is a heuristic for English-like text, not a multilingual language model. Wrapping arbitrary source files can change the meaning of code, Markdown tables, config fields and quoted values.

### 5.2 Demonstration 8 — wrap, fill, shorten and reuse

```python
from textwrap import TextWrapper, wrap, fill, shorten

s = 'review the new model report'
print(wrap(s, width=12))
print(repr(fill(s, width=12)))
print(shorten('review   the new model report', width=16, placeholder='...'))
w = TextWrapper(width=10, initial_indent='> ', subsequent_indent='  ',
                break_long_words=False, break_on_hyphens=False)
print(w.wrap('alpha beta gamma'))
print(w.wrap('unbreakableword'))
```

Expected output:

```text
['review the', 'new model', 'report']
'review the\nnew model\nreport'
review the...
['> alpha', '  beta', '  gamma']
['> unbreakableword']
```

`fill` joins the wrapped lines; it is not a separate algorithm. `shorten` collapses whitespace before truncating by words. Do not interpret the resulting text as a complete audit record. Use a visible placeholder and keep the full original. `TextWrapper` keeps a reusable configuration, not a cache of all prior paragraphs. Avoid changing its options unexpectedly in shared code.

### 5.3 Demonstration 9 — indentation and Unicode width

```python
from textwrap import dedent, indent, wrap

fixture = '  alpha\n    beta\n  gamma\n'
print(repr(dedent(fixture)))
print(repr(indent('a\n\nb\n', '> ')))
print(repr(indent('a\n\nb\n', '> ', lambda line: True)))
print(wrap('e\u0301e\u0301', width=1))
```

Expected output:

```text
'alpha\n  beta\ngamma\n'
'> a\n\n> b\n'
'> a\n> \n> b\n'
['e', '́', 'e', '́']
```

`dedent` removes a common leading whitespace prefix. Tabs and spaces are different indentation characters even if rendered at similar columns. On the selected Python baseline blank-only lines are normalized to a newline by `dedent`; do not use it to preserve a byte-identical fixture. `indent` skips whitespace-only lines by default; supply a predicate to control this. The combining marks in the last example can be separated from their base letters. This illustrates why wrapping is not grapheme segmentation. Use a proper Unicode line-breaking/display-width solution if required by the application, outside this standard-library lab.

## 6. Built-in `str` and the `string` module

### 6.1 Transformations and information loss

Most of the useful operations are methods of `str`; the `string` module supplies constants, `Template`, `Formatter` and a few other helpers. All these transformations produce values; they do not edit the original string in place.

| Method | Meaning and risk |
|---|---|
| `strip(chars=None)` / `lstrip` / `rstrip` | Remove a set of characters at the specified ends; default is whitespace. Not literal substring removal. |
| `removeprefix(prefix)` / `removesuffix(suffix)` | Remove exactly one matching prefix/suffix; otherwise return the original value. |
| `split(sep=None, maxsplit=-1)` | Default collapses whitespace; explicit separator preserves empty fields, including trailing fields. |
| `rsplit` | Split from the right when limited. |
| `splitlines(keepends=False)` | Recognize line boundaries including Unicode separators; optional endings. Empty input gives no lines. |
| `partition(sep)` / `rpartition` | Return a three-element tuple, including separator or empty values when absent. |
| `sep.join(iterable)` | Join strings with a separator; non-string elements cause `TypeError`. |
| `replace(old, new, count=-1)` | Literal substitution, potentially all occurrences; empty old string has special insertion behavior. |
| `translate(table)` / `str.maketrans(...)` | Map code points to code points, strings or `None` for deletion. |
| `startswith` / `endswith` | Test a literal prefix/suffix (or tuple); does not change data. |
| `find` / `index` | Locate a literal substring; `find` gives -1 when missing, `index` raises `ValueError`. |
| `casefold` / `lower` | Case transformation; not interchangeable for Unicode caseless matching. |
| `isdecimal` / `isdigit` / `isnumeric` | Different Unicode number predicates; not validation for an ASCII-only protocol. |

### 6.2 Demonstration 10 — whitespace, prefixes and separators

```python
s = 'report.txt'
print(s.rstrip('.txt'), s.removesuffix('.txt'))
print(' a  b '.split(), 'a,,b,'.split(','))
print('key=a=b'.partition('='))
print('missing'.partition('='))
print('a\r\nb\n'.splitlines(keepends=True))
print(repr(' | '.join(['a', 'b', ''])))
```

Expected output:

```text
repor report
['a', 'b'] ['a', '', 'b', '']
('key', '=', 'a=b')
('missing', '', '')
['a\r\n', 'b\n']
'a | b | '
```

`rstrip('.txt')` treats each of `.`, `t`, `x` as removable; it also removes the `t` at the end of `report`. `removesuffix` is the intended operation for a literal suffix. Default `split()` loses whitespace structure; the explicit comma split preserves empties but cannot handle quoting rules in CSV. `partition` separates the first `=` and leaves the remaining `=` in the value. `splitlines` recognizes more than LF and CRLF (e.g. U+2028), while `split('\n')` recognizes just LF. The last represented string ends with a space after the final `|`; `repr` makes the boundary visible. In data pipelines, define the chosen boundary and avoid accidental newline conversion.

### 6.3 Demonstration 11 — constants and explicit mappings

```python
import string

print('A9'.isascii(), '９'.isdecimal(), '９' in string.digits)
print(string.ascii_lowercase[:4], string.hexdigits)
print('a—b  c'.translate(str.maketrans({'—': '-', ' ': None})))
print(string.capwords('  API   SERVICE '))
```

Expected output:

```text
True True False
abcd 0123456789abcdefABCDEF
a-bc
Api Service
```

`ascii_letters`, `ascii_lowercase`, `ascii_uppercase`, `digits`, `hexdigits`, `octdigits`, `punctuation`, `whitespace` and `printable` describe ASCII-oriented sets, not every character in Unicode with similar properties. `isascii()` alone also accepts the empty string; combine it with domain constraints. A translation table is explicit and efficient for controlled mappings, but deleting spaces or replacing punctuation can collapse distinct data. `capwords` calls split, capitalization and join, changing case and usually whitespace. It is not a reliable name formatter across languages or an acronym-preserving operation. Keep raw data and document the display transformation.

### 6.4 `string.Template`: simple named substitution

`Template` uses `$name` or `${name}` placeholders; `$$` denotes a literal dollar sign. Braces disambiguate a placeholder next to literal letters. `substitute(mapping, **kwargs)` returns the constructed string; a missing key raises `KeyError`, malformed placeholder syntax raises `ValueError`. Keyword arguments override matching mapping entries. `safe_substitute` may leave missing or malformed placeholders in output; its name does not mean secure rendering. `is_valid()` and `get_identifiers()` (Python 3.11+) help inspect syntax and expected names, not whether the value is safe for a destination.

### 6.5 Demonstration 12 — template contract and failures

```python
from string import Template

t = Template('Hi ${name}! Budget: $$${amount}')
print(t.is_valid(), t.get_identifiers())
print(t.substitute({'name': 'Ada', 'amount': 3}, amount=5))
print(t.safe_substitute(name='Ada'))
for template, values in [(Template('$missing'), {}), (Template('$'), {})]:
    try:
        template.substitute(values)
    except (KeyError, ValueError) as exc:
        print(type(exc).__name__)
print(Template('$value').substitute(value='$name'))
```

Expected output:

```text
True ['name', 'amount']
Hi Ada! Budget: $5
Hi Ada! Budget: $${amount}
KeyError
ValueError
$name
```

Values are not recursively substituted. A dollar sign in a supplied string remains ordinary text. For mandatory report fields, prefer `substitute` so missing values fail visibly. A template itself should be fixed or approved; untrusted strings can request fields you did not intend to expose if you provide a broad mapping. Do not pass secrets as mapping values. `Template`, f-strings and `str.format` do not escape HTML, parameterize SQL or safely quote shell commands. Use context-specific mechanisms (`html.escape` for HTML text/quoted attribute contexts as appropriate, database parameters for SQL, argument lists for subprocesses with the correct platform controls). Never construct a command or query from a text-report template.

`string.Formatter` is the extensible engine for format-style replacement fields (including field access and format specifications). Prefer f-strings for fixed developer-written formatting and `Template` for simple names. Do not interpret untrusted format strings against arbitrary application objects; fields may traverse attributes or reveal data. Do not confuse this utility with Python 3.14 template string syntax, which is outside the 3.13 baseline.

## 7. Guided practical coding — bounded configuration snapshot reviewer

### 7.1 Problem and requirements

Build a small local, read-only comparison tool for synthetic configuration snapshots. The tool is not a TOML parser, access-control checker or automatic patch generator. Its job is to make exact textual changes visible and report whether the two snapshots are canonically equivalent as whole strings. The NFC flag is advisory, not evidence that arbitrary configuration formats permit NFC rewriting. The output must never imply that a high similarity score proves safety.

Use the following deliberately narrow lab contract (not a universal format or security policy):

| Property | Rule |
|---|---|
| Input type | Immutable `bytes`; two complete snapshots. |
| Encoding | Strict UTF-8; no automatic encoding detection or replacement. |
| Size | At most 2,048 bytes per snapshot before decoding. |
| Newlines | LF only; nonempty input must end in LF. Empty snapshot allowed. |
| Text policy | Every non-LF code point must satisfy `str.isprintable()`; reject tabs, CR, ESC, bidi controls, Unicode line separators and other nonprintable elements. This is a restrictive fixture policy, not general multilingual validation. |
| Lines | At most 32 lines; each at most 128 code points excluding LF. Empty lines are permitted. |
| Comparison | Exact bytes equality, NFC equality, exact line-level ratio (`autojunk=False`), and exact unified diff with one context line. |
| Output | Plain-text report with fixed labels and a fixed template; no rendering as HTML; up to 8,192 UTF-8 bytes. |
| Failure | Wrong type: `TypeError`; invalid encoding: `UnicodeDecodeError`; invalid shape/limit: `ValueError`. I/O errors propagate. No partial report is returned on failure. |
| Side effects | Pure comparison; optional local file adapter reads only and closes files. No network, writes to original, patches or secrets. |

This contract intentionally rejects certain legitimate text, including some joiners and non-ASCII spaces. Real language-processing pipelines should use field-specific policies; this is a synthetic config review exercise. The bounded size constrains work in this example, but is not a production latency guarantee. Inputs that are already large have already consumed memory; the adapter checks size at the acquisition boundary.

### 7.2 Architecture and data flow

```text
optional private local file reader
       | bytes, at most limit+1
       v
validate both snapshots: type -> byte count -> decode -> text policy -> lines
       | unchanged originals + exact line lists
       v
compare: exact equality | NFC advisory | line ratio | unified diff
       | metrics and unwrapped diff
       v
render: fixed Template + wrapped explanatory paragraph + exact diff
       | output byte cap
       v
return complete report to caller (no write or patch)
```

Separating acquisition, validation, comparison and presentation allows independent tests without file access. The raw diff is never passed to `fill`, `strip`, normalization or a templating engine as a template. Only a fixed explanatory paragraph is wrapped. A template receives already computed, bounded values. The same two immutable byte strings can be supplied to the function again without mutation.

### 7.3 Implementation

Save the following complete block as `snapshot_review.py` in your private scratch directory. Read the contract first and predict the output before executing `python snapshot_review.py`.

```python
from difflib import SequenceMatcher, unified_diff
from pathlib import Path
from string import Template
from tempfile import TemporaryDirectory
from textwrap import fill
import unicodedata

MAX_INPUT = 2048
MAX_LINES = 32
MAX_LINE = 128
MAX_REPORT = 8192

REPORT = Template(
    'Exact bytes equal: $exact\n'
    'NFC text equal: $canonical\n'
    'Line similarity: $score\n'
    '$note\n'
    'Diff:\n$diff'
)


def validate_snapshot(data):
    """Return decoded text and original LF-terminated lines."""
    if not isinstance(data, bytes):
        raise TypeError('snapshot must be bytes')
    if len(data) > MAX_INPUT:
        raise ValueError('snapshot exceeds byte limit')
    text = data.decode('utf-8', errors='strict')
    if text and not text.endswith('\n'):
        raise ValueError('nonempty snapshot must end in LF')
    if any(ch != '\n' and not ch.isprintable() for ch in text):
        raise ValueError('snapshot contains prohibited character')
    lines = text.splitlines(keepends=True)
    if len(lines) > MAX_LINES:
        raise ValueError('snapshot exceeds line-count limit')
    if any(len(line) - 1 > MAX_LINE for line in lines):
        raise ValueError('snapshot exceeds line-length limit')
    return text, lines


def review(before, after):
    """Build a complete plain-text report; never modify either input."""
    a, old_lines = validate_snapshot(before)
    b, new_lines = validate_snapshot(after)
    matcher = SequenceMatcher(None, old_lines, new_lines, autojunk=False)
    score = matcher.ratio()
    delta = ''.join(unified_diff(old_lines, new_lines,
                                 fromfile='before', tofile='after', n=1))
    note = fill('Similarity is descriptive, not proof of equivalent behavior.',
                width=48)
    result = REPORT.substitute(
        exact=before == after,
        canonical=(unicodedata.normalize('NFC', a)
                   == unicodedata.normalize('NFC', b)),
        score=f'{score:.3f}',
        note=note,
        diff=delta or '(no textual changes)\n',
    )
    if len(result.encode('utf-8')) > MAX_REPORT:
        raise ValueError('report exceeds output limit')
    return result


def read_snapshot(path):
    """Read from an authorized, private, regular scratch file only."""
    with Path(path).open('rb') as source:
        data = source.read(MAX_INPUT + 1)
    if len(data) > MAX_INPUT:
        raise ValueError('snapshot exceeds byte limit')
    return data


def main():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        old = root / 'before.txt'
        new = root / 'after.txt'
        with old.open('xb') as target:
            target.write(b'mode=batch\nretry=2\nregion=local\n')
        with new.open('xb') as target:
            target.write(b'mode=batch\nretry=3\nregion=local\n')
        print(review(read_snapshot(old), read_snapshot(new)), end='')


if __name__ == '__main__':
    main()
```

Expected output:

```text
Exact bytes equal: False
NFC text equal: False
Line similarity: 0.667
Similarity is descriptive, not proof of
equivalent behavior.
Diff:
--- before
+++ after
@@ -1,3 +1,3 @@
 mode=batch
-retry=2
+retry=3
 region=local
```

### 7.4 Walkthrough and execution trace

1. `main` creates a private temporary directory and exclusively creates two synthetic fixtures with `xb`. No existing file is overwritten. The file objects close at context exit. `TemporaryDirectory` removes these teaching files when it exits in ordinary execution.
2. `read_snapshot` reads no more than 2,049 bytes per call, then rejects excess. This is a regular blocking local-file adapter; it is not a safe opener for arbitrary paths, devices, pipes or remote files. Use only known private fixture paths. Hardened filesystem authorization is owned by Module 17; timeouts and adversarial file replacement are not addressed here.
3. `validate_snapshot` checks the type and byte cap before decoding. Invalid UTF-8 raises `UnicodeDecodeError`. LF endings and printability are enforced before splitting; because the only permitted line separator is LF, each returned line ends in exactly one LF. An empty document gives an empty list, and an LF by itself gives one empty content line.
4. For the sample each document has three lines. The unchanged first and third lines give `M = 2`, `T = 6`, and ratio `2/3 ≈ 0.6666667`, displayed as `0.667`. This is not a percentage of correct values. The raw line diff contains the actual changed retry value.
5. The NFC comparison creates separate normalized values temporarily. If two labels differ only by canonical composition, the byte flag is false, the NFC flag true, and the exact diff still shows the change. Neither source is rewritten.
6. The report uses a fixed template and wraps only an explanatory sentence; its diff keeps original lines. Formatting is descriptive, not a patch format. The report-byte check runs after construction and therefore is a postcondition, not a hard peak-memory limit. Input limits already bound the example. The final value is returned only on success.

| Input state | Expected outcome |
|---|---|
| Same bytes, valid text | Exact and NFC flags true; ratio 1; no changes. |
| Two empty inputs | Valid; both flags true, ratio 1. |
| One empty, one nonempty | Valid; ratio 0. |
| Canonically equivalent labels with different bytes | Exact flag false; NFC flag true; raw diff remains. |
| Invalid UTF-8 | Reject before comparison. |
| CRLF, terminal escape, missing final LF | Reject; no guessed correction. |
| Too many lines or too many bytes | Reject; no unbounded comparison. |

The unified diff helper uses its own matcher with default autojunk; with at most 32 lines that heuristic does not activate. The explicit score policy remains independent. Do not infer that the score explains every choice in the diff on arbitrary larger inputs. The `isprintable()` check is not comprehensive spoof protection and does not authorize exposing sensitive fields. Never apply the lab to credentials, real infrastructure configs or private records.

## 8. Automated tests and independent verification

Before running tests, write a test oracle for the valid sample using the three-line count and hand-written diff. Expected values must not be derived using the same function under test. Save this block as `test_snapshot_review.py` alongside `snapshot_review.py`. Run `python -m unittest -v test_snapshot_review` and `python -O -m unittest -v test_snapshot_review`. The `-O` run checks that validation is not dependent on `assert` statements. No tests should rely on a machine-specific clock or network.

```python
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch
import snapshot_review as sr


class ReviewTests(unittest.TestCase):
    def test_change_and_exact_diff(self):
        a = b'mode=batch\nretry=2\nregion=local\n'
        b = b'mode=batch\nretry=3\nregion=local\n'
        expected = ('--- before\n+++ after\n@@ -1,3 +1,3 @@\n'
                    ' mode=batch\n-retry=2\n+retry=3\n region=local\n')
        result = sr.review(a, b)
        self.assertIn('Exact bytes equal: False\n', result)
        self.assertIn('NFC text equal: False\n', result)
        self.assertIn('Line similarity: 0.667\n', result)
        self.assertEqual(result.split('Diff:\n', 1)[1], expected)
        self.assertEqual(a, b'mode=batch\nretry=2\nregion=local\n')
        self.assertEqual(b, b'mode=batch\nretry=3\nregion=local\n')

    def test_equal_and_empty(self):
        for data in (b'', b'\n', b'a\n'):
            with self.subTest(data=data):
                r = sr.review(data, data)
                self.assertIn('Exact bytes equal: True\n', r)
                self.assertIn('Line similarity: 1.000\n', r)
                self.assertTrue(r.endswith('(no textual changes)\n'))
        self.assertIn('Line similarity: 0.000\n', sr.review(b'', b'a\n'))

    def test_canonical_not_exact(self):
        r = sr.review('café\n'.encode(), 'cafe\u0301\n'.encode())
        self.assertIn('Exact bytes equal: False\n', r)
        self.assertIn('NFC text equal: True\n', r)
        self.assertIn('-café\n+cafe\u0301\n', r)
        self.assertIn('Line similarity: 0.000\n', r)
        self.assertIn('NFC text equal: False\n',
                      sr.review('①\n'.encode(), b'1\n'))

    def test_whitespace_is_visible(self):
        r = sr.review(b'a \n', b'a\n')
        self.assertIn('-a \n+a\n', r)

    def test_wrong_type_and_bad_encoding(self):
        with self.assertRaises(TypeError):
            sr.review('text', b'')
        with self.assertRaises(UnicodeDecodeError):
            sr.review(b'\xff\n', b'')

    def test_text_policy(self):
        for bad in (b'x', b'x\r\n', b'x\t\n', b'\x1b\n',
                    'a\u2028b\n'.encode(), 'a\u202eb\n'.encode()):
            with self.subTest(bad=bad):
                with self.assertRaises(ValueError):
                    sr.review(b'', bad)

    def test_input_byte_boundary(self):
        valid = (b'x' * 127 + b'\n') * 16
        self.assertEqual(len(valid), 2048)
        sr.review(valid, b'')
        # Only the byte budget fails: 17 lines, all at most 128 chars.
        with self.assertRaisesRegex(ValueError, 'byte limit'):
            sr.review(valid + b'\n', b'')

    def test_line_boundaries(self):
        sr.review(b'a\n' * 32, b'')
        sr.review(b'a' * 128 + b'\n', b'')
        with self.assertRaisesRegex(ValueError, 'line-count'):
            sr.review(b'a\n' * 33, b'')
        with self.assertRaisesRegex(ValueError, 'line-length'):
            sr.review(b'a' * 129 + b'\n', b'')

    def test_output_limit_branch(self):
        # Lower the constant only to exercise the otherwise generous cap.
        with patch.object(sr, 'MAX_REPORT', 1):
            with self.assertRaisesRegex(ValueError, 'output limit'):
                sr.review(b'a\n', b'b\n')

    def test_read_adapter(self):
        with TemporaryDirectory() as directory:
            path = Path(directory) / 'fixture'
            path.write_bytes(b'a' * 2048)
            self.assertEqual(len(sr.read_snapshot(path)), 2048)
            path.write_bytes(b'a' * 2049)
            with self.assertRaisesRegex(ValueError, 'byte limit'):
                sr.read_snapshot(path)
            with self.assertRaises(FileNotFoundError):
                sr.read_snapshot(path.with_name('absent'))

    def test_template_literals(self):
        r = sr.review(b'$note\n', b'$diff\n')
        self.assertIn('-$note\n+$diff\n', r)

    def test_multibyte_budget(self):
        data = ('é' * 63 + 'a\n').encode() * 16
        self.assertEqual(len(data), 2048)
        sr.review(data, b'')
        with self.assertRaisesRegex(ValueError, 'byte limit'):
            sr.review(data + b'\n', b'')


if __name__ == '__main__':
    unittest.main()
```

Expected: 12 test methods pass in each run. Subtests cover multiple inputs. The mocked output limit exercises an otherwise generous defensive branch; it does not prove the normal limit is reachable or that peak memory is at most 8,192 bytes. The adapter test uses private regular files; cleanup is ordinary context-manager cleanup, not a power-loss guarantee. If a test fails, read the failure message, reproduce the specific input, examine the stage in the contract that failed, repair the implementation and rerun the complete suite.

Independent test activity: copy the implementation and tests into a separate scratch directory. Deliberately remove the input-size guard (only in the disposable copy), run the unchanged tests and identify the failure. Restore the original and rerun. Next replace the raw diff inputs with NFC-normalized lines and see which test fails. If tests pass on either defective implementation, improve the tests before claiming the contract is enforced. Do not delete tests, substitute fake functions that hide the defect, or modify expected results to match incorrect code. Record actual outcomes and distinguish a passing test from complete correctness.

## 9. Engineering reasoning, resource budgets and design choices

### 9.1 Complexity and memory

Let `B` be total input bytes, `C` the decoded code-point count, `L` the number of lines, and `D` the generated diff size. Strict UTF-8 decoding and scanning for limits inspect input proportional to its size; line splitting constructs lists and strings, consuming space related to `C` and `L`. String joining allocates the resulting text. Normalization can change length and may require extra working storage; do not assume it is allocation-free or fixed-size. Repeated string concatenation in a loop may repeatedly copy prefixes; using `join` with bounded pieces is generally clearer. `textwrap` constructs output lines, and wrapping plus joining can allocate another representation.

For comparable sequence lengths `n`, `SequenceMatcher` can require quadratic worst-case time; its best cases can be linear, with typical behavior depending on repetition and shared elements. Long string elements also incur hashing/comparison work: a line-level `n` does not capture line-length cost. Avoid a universal time formula or claim of constant-memory operation. The matcher maintains indexes, matching blocks and change information; it is not streaming just because a diff is returned as an iterator. Joining materializes all emitted lines. `get_close_matches` may compare many candidates; total cost grows with their count as well as their lengths. Use small, meaningful candidate sets and avoid all-pairs comparisons over large datasets.

The lab admits no more than 64 total lines across two documents and 4,096 total raw input bytes. The line cap and code-point cap constrain each element before matching. The report contains two copies of a changed region at most in the usual diff plus context, and fixed headers/summary; no general peak memory claim follows from the output cap. The code may simultaneously retain raw bytes, decoded strings, line copies, matcher structures, normalized strings and result text. Measure with appropriate tools in Module 21 rather than promising a certain resident-set size or latency. The normal case is intentionally tiny; no benchmark is claimed.

### 9.2 Trade-offs and scaling choices

| Decision | Benefit | Cost or limitation |
|---|---|---|
| Byte equality before normalization | Preserves forensic exactness. | Can show representational differences that are harmless under domain rules. |
| NFC advisory comparison | Distinguishes canonical forms. | Does not establish permission to rewrite identifiers or configurations. |
| Line-level diff | Human-readable with context. | May obscure details within a long line; not semantic parsing. |
| Disable autojunk for small line lists | Explicit comparison policy. | Risk of higher cost on repetitive large input; bounded here. |
| Strict UTF-8, LF-only contract | Simple framing and reproducible output. | Rejects valid CRLF files and other formats; deliberate lab limitation. |
| Input caps and reject policy | Predictable bounded processing. | Larger legitimate documents require different workflow, not silent truncation. |
| Fixed template and separate note | Keeps data and presentation separate. | Not HTML escaping or generic sanitization. |

Production approaches may use a format-aware parser, stable record IDs, content hashes for unchanged chunks, sorted-key comparisons where schema permits, or specialized diff engines for large data. A chunk-wise diff can miss a change spanning a chunk boundary. If a complete exact diff is required and the tool cannot safely compute it, return a clear limit error rather than inventing an incomplete result. For user-facing summaries, cap and visibly label truncated output; keep original documents in authorized storage. For untrusted workloads use quotas, supervised process deadlines, cancellation and isolation appropriate to the environment. A Python function-level input limit is not an OS resource sandbox.

### 9.3 Real-world application map

| Engineering context | Appropriate use | Required additional controls |
|---|---|---|
| Backend/software engineering | Compare configuration versions or error-message changes. | Schema-aware validation, authorized release review, rollback plan. |
| Data engineering | Inspect schema/record transformation differences or suspected duplicate labels. | Stable identifiers, collision policy, preserve provenance and counts. |
| DevOps/SRE | Review expected versus observed synthetic config snapshots. | Redaction, actual deployment semantics, least privilege, no automatic patching. |
| ML engineering/MLOps | Compare dataset label inventories, preprocessing rules and experiment manifests. | Versioned data, deterministic tests, metrics and dataset validation. |
| Generative AI | Review changes to prompt templates and generated text. | Behavioral evaluation; text similarity is not factuality or task quality. |
| Agentic AI | Present proposed edits to an operator. | Tool authorization, injection resistance, independent approval and validation. |
| AI infrastructure | Review inference configuration and resource-policy changes. | Typed units, effective config validation, benchmarks, capacity and cost review. |

For example, two prompts can be near-identical but differ in a negation that changes behavior. A score is a prioritization signal only. Do not use heuristic similarity as a substitute for model evaluations, policy checks, human review, semantic retrieval or verified business rules. Similarly, never infer that two AI model weights are equivalent from a textual filename comparison.

## 10. Systematic debugging and common mistakes

| Symptom | Likely cause | Investigation and remedy |
|---|---|---|
| Visually identical strings show a diff | Canonical forms, invisible controls or line endings differ. | Inspect synthetic `repr`, UTF-8 hex and code points; compare NFC separately. |
| Score changes when inputs swapped | Matcher tie-breaking or autojunk asymmetry. | Record direction, granularity and policy; test both directions where meaningful. |
| Repeated data has unexpectedly low score | Popular elements not used as anchors. | Compare tiny bounded examples with autojunk on/off; decide based on domain. |
| Diff lines run together | Missing final LF or wrong `lineterm`/joining. | Inspect line ends; use a documented output convention. |
| No diff for a changed value | Normalization or stripping occurred before comparison. | Restore raw comparison and keep derived advisory result. |
| A wrapped config no longer parses | Presentation applied to structured data. | Wrap explanatory paragraphs only. |
| Width visually incorrect | Code-point width differs from display cells. | Use a suitable rendering/segmentation library where necessary. |
| `rstrip` removes part of a filename | Character set removal, not suffix removal. | Use `removesuffix`; test repeated suffix characters. |
| `KeyError` from Template | Missing required placeholder. | Inspect `get_identifiers` and supply only expected fields. |
| `safe_substitute` leaves `$name` | Missing data concealed. | Prefer strict substitution for required fields. |
| Very slow comparison | Long or highly repetitive sequences, many candidates. | Reject beyond size budget, profile safe fixtures; redesign algorithm. |
| Incorrect Unicode decode | Wrong encoding or malformed bytes. | Do not guess or use `ignore`; preserve authorized evidence and reject. |

Debugging workflow: reproduce using the smallest synthetic input; identify whether the issue belongs to acquisition, decoding, transformation, comparison or display; inspect the intermediate state (not private real inputs); state expected output independently; make one change; add a regression test. The error class is part of the contract. Do not broadly catch all exceptions and return an empty diff, which would falsely suggest no changes. In production, diagnostic messages should identify the stage and policy without leaking raw secrets or private content.

## 11. Independent programming exercises

Attempt these without AI. Write the contract and hand-computed test cases before coding. The hints are not full solutions. Use only small synthetic strings and no external dependencies.

| Exercise | Task | Required acceptance cases | Hint |
|---|---|---|---|
| 1 — Literal suffix remover | Implement `remove_extension(name, suffix)`; require nonempty suffix, return unchanged when absent. | `report.txt`→`report`, `x.txt.txt`→`x.txt`, `abc` unchanged, empty suffix rejected. | `removesuffix`, not `rstrip`. This is string handling, not filesystem security. |
| 2 — Similarity inspector | Return ratio and matching-block lengths for two strings capped at 64 code points; fix autojunk false. | `abcX`/`abcY`: 0.75, lengths `[3,0]`; empty pair: 1.0; over limit rejected. | Include the zero-length sentinel deliberately; sum lengths independently. |
| 3 — Exact versus canonical report | Return exact text equality, NFC equality and byte lengths for two strict UTF-8 inputs capped at 64 bytes each. | Composed/decomposed `é`: false/true, 2/3 bytes; `①`/`1`: false/false; malformed UTF-8 rejected. | Never alter the original strings. |
| 4 — Display formatter | Write a function wrapping each paragraph separately at width 20, preserving empty paragraph separators; reject inputs over 256 code points. | Empty input defined by you; normal paragraph; blank separator; long word; no modification of original; width caveat for Unicode documented. | Use explicit paragraph boundaries and `TextWrapper` options; specify long-word policy. |
| 5 — Strict report template | Use `Template` with exactly `title` and `count` keys, reject missing or extra fields and non-integer/negative count (reject booleans). | `title='Lab', count=2`; absent title; extra key; `True`; literal dollar in title retained. | `type(count) is int`; fixed template; no secrets. |
| 6 — Bounded candidate ranking | Find suggestions from at most 20 strings of at most 40 code points; compare literal case-sensitive values with a fixed threshold. | Exact candidate first; no candidate above cutoff; ties resolved by a documented secondary rule; invalid cutoff; over-budget candidate collection. | Define threshold and tie policy yourself; use a fixed direction, score explicitly rather than assuming helper tie ordering. |

For each exercise submit: a function with documented inputs/outputs, at least three normal/boundary/invalid tests, the command used, observed result and one failure you debugged. Add a variant not supplied here, such as a decomposed Bengali label or a repeated-line case. Compare results to independent expected values. The examples are intentionally not answered in full; inability to solve an exercise is a signal to revisit the corresponding section, not to copy an AI solution.

## 12. Practical mini-project — configuration change review bundle

This is a small learner-owned exercise, separate from the original module project `01-unicode-and-binary-record-parser.md`. Do not add files to the canonical curriculum tree. The module's Q1 format (magic Q1, unsigned 16-bit big-endian payload length, maximum 64-byte UTF-8 payload, strict decode and NFC for its selected field) remains unchanged.

### 12.1 Problem and scope

A small team needs a read-only review of several synthetic configuration pairs. Build a deterministic plain-text report showing which snapshots changed exactly, which are canonically equivalent, and which pairs were rejected by validation. Preserve originals and make rejected records visible without raw payloads. This is not an application deployment tool, a parser for real configuration formats, or a fuzzy entity-resolution system.

Use Python 3.13 standard library: `pathlib`, `tempfile`, `difflib`, `unicodedata`, `textwrap`, `string`, `unittest`. No external dependencies, network, paid services or production data. The optional adapter may only read private local regular fixture files; the core must accept in-memory fixtures so tests need no filesystem. A proposed learner workspace is `reviewer.py`, `test_reviewer.py`, `README.md`, with fixtures defined in code or exclusively created in a private temporary directory. These are learner workspace files, not additions to the canonical roadmap.

### 12.2 Contracts and implementation steps

- Accept a list of at most eight `(id, before_bytes, after_bytes)` tuples. ID must be a unique, nonempty ASCII alphanumeric string of at most 12 characters. Fail fast on malformed tuple, duplicate ID, invalid ID, non-list input or more than eight pairs. Require the snapshot bytes types at batch entry. Limit aggregate input to 8,192 bytes before processing; count both sides even if a pair will be rejected.
- For each pair, apply the guided per-snapshot contract. Catch `ValueError` (including `UnicodeDecodeError`) narrowly around per-pair snapshot validation; count it as rejection, with a fixed reason label. Unexpected processing/rendering errors propagate rather than being disguised as a rejected record. No arbitrary input included in errors. If output budget is exceeded, fail the whole operation without returning a partial bundle.
- Record per-pair outcome: ID, accepted/rejected, exact equality, NFC equality, line score and exact diff for accepted pairs. Rejected pairs have no score or diff. Summarize `total`, `accepted`, `rejected`, `exactly_changed` among accepted, `canonical_only` among accepted (bytes differ but NFC equal). Require reconciliation: accepted + rejected = total; canonical_only <= exactly_changed <= accepted. Input order is preserved.
- Use fixed templates to render headings and counts, wrap only explanatory text; retain each accepted diff exactly. Cap final UTF-8 report at 32,768 bytes, after construction; because per-pair reports and pair count are bounded, intermediate output is also bounded by those contracts, not by the final cap alone. No writes to inputs. If choosing to publish a report file, exclusively create a new path in a private directory; avoid a partial published file by completing the report in memory first and explicitly handling write failures. Do not claim atomic publication or crash durability.

Suggested implementation: define constants and validate batch structure; implement a pure per-pair result function (return metrics and diff as separate values rather than parsing report strings); reuse the validated snapshot logic; build the summary from outcomes; render once with a fixed template; implement tests. Keep validation, metrics and presentation separate. Document the contract and provide commands for running tests. If the same pair is reviewed twice, the result should be identical under the same interpreter/UCD and contract.

### 12.3 Hand-computed fixture and acceptance tests

| ID | Before / after (Python byte or text notation) | Expected |
|---|---|---|
| A | `b'a\n'` → `b'a\n'` | Accepted, exact equal, NFC equal, ratio 1. |
| B | `b'a\n'` → `b'b\n'` | Accepted, exact changed, NFC distinct, ratio 0. |
| C | `'é\n'.encode()` → `'e\u0301\n'.encode()` | Accepted, exact changed, NFC equal, ratio 0. |
| D | `b'a\n'` → `b'\xff\n'` | Rejected, invalid UTF-8. |
| E | `b''` → `b''` | Accepted, exact equal, ratio 1. |
| F | `b'a \n'` → `b'a\n'` | Accepted, exact changed, NFC distinct, ratio 0. |

Expected aggregate: total 6; accepted 5; rejected 1; exactly_changed 3; canonical_only 1. For C the display diff must retain both forms, and for F it must retain the trailing space. No rejected raw data is rendered. Test a duplicate ID, invalid ID, nine pairs, aggregate cap plus one (construct using tiny bounded fixture repetitions), per-pair oversize, malformed tuple, empty batch, and a forced output limit. Check unchanged originals and deterministic output on two calls. Do not generate giant input or run adversarial stress payloads.

Acceptance: all specified counts match independently computed fixture values; exact diffs preserve whitespace and NFC distinctions; limits are enforced before expensive comparison; failure does not return a partial successful bundle; no untrusted template, real secret, network or original overwrite; tests pass in normal and optimized modes. Deliver the implementation, tests, README, sample report and evidence transcript in your scratch workspace. The project is a specification to implement independently, not an already accepted implementation. Review performance limits, security boundaries, and why semantic configuration equivalence would require another layer.

## 13. Knowledge assessment and mastery gate

Answer before looking at the cues. Explain each answer and give a small counterexample if applicable.

| Question | Answer cue |
|---|---|
| Why can `a == b` be false for visually identical labels? | Code-point sequences differ; NFC may make them equal under policy. |
| What is the ratio for matching lengths 4 and 0 in two five-element sequences? | `2×4/10 = 0.8`; sentinel contributes zero. |
| What is the ratio for two empty sequences? | 1.0 by the API's convention. |
| Why is a high ratio not proof of equivalent behavior? | Heuristic sequence similarity ignores domain meaning and impact. |
| Why can input order change the score? | Tie selection and second-sequence heuristics. |
| What does `replace, 2, 4, 3, 4` mean? | Replace old slice `[2:4]` with new `[3:4]`; not necessarily equal lengths. |
| Why keep line endings when generating unified diff? | To preserve boundaries; control-line `lineterm` does not fix content endings. |
| Can a unified diff alone reconstruct both files? | Generally no; unchanged regions may be omitted. |
| How does `ndiff` differ from `unified_diff`? | Intraline hints and complete delta vs compact hunks; restore applies to ndiff. |
| How do `wrap`, `fill`, `shorten` differ? | List of lines, joined text, lossy preview. |
| Why isn't `width=20` necessarily 20 terminal cells? | Code points, graphemes and display widths differ. |
| Why does `rstrip('.txt')` remove more than a suffix? | It strips a set of characters repeatedly. |
| What is the difference between `split()` and `split(',')`? | Whitespace collapse vs explicit delimiter and empty-field retention. |
| Why does `safe_substitute` not make SQL safe? | It handles missing/malformed placeholders, not context-specific escaping. |
| What does the report's 8,192-byte cap prove? | Returned report size bounded; not peak memory or hard runtime. |
| Why avoid comparing arbitrary large input with `difflib`? | Potential quadratic time, indexing/storage and output costs. |
| What should happen on invalid UTF-8? | Explicit rejection under this contract; no silent repair. |

### 13.1 Evidence and independent defense

Before marking this lesson mastered, reproduce the guided report without copying it line-for-line, explain the byte/line/output limits and demonstrate a normal and rejected pair. Implement the six exercises and mini-project, run their tests, and explain a deliberately introduced defect detected by unchanged tests. In a no-AI session, write the core comparison function from the contract, explain each operation and reconstruct the three-line diff manually. If you need AI afterwards, request hints or a review; inspect all changes, verify claims against documentation and run original tests plus independent cases. Never let a generated solution remove negative tests or change the oracle to make it pass.

Record evidence for each activity (use the actual approved completion-evidence template when available):

| Field | Learner entry |
|---|---|
| Interpreter / UCD / OS | Record actual versions. |
| File or revision ID | Record actual revision/hash if available. |
| Synthetic fixture and expected result | Write independently before running. |
| Execution command | Record exact command. |
| Observed output and tests | Paste actual safe output, including failures. |
| Defect, root cause, repair | Explain one corrective change. |
| Limits and assumptions | State byte/line/candidate budgets and supported text contract. |
| Remaining gaps | Record honestly; distinguish design from execution. |
| Status | Not started / in progress / blocked / passed with evidence. |

Mastery gate: all three primary utility families explained correctly; manual similarity and opcode exercise correct; exact vs NFC comparison preserved; independent exercises and project satisfy their contracts; failure cases tested; demonstrate why formatting and similarity are not security controls. Any failed required check remains a blocker; revisit the responsible subsection, repair, repeat and re-explain without AI. Revisit the assessment after a day and a week. Reading the lesson is not completion of the gate.

## 14. Compatibility and downstream boundaries

The reference baseline is Python 3.13, with no third-party dependencies. `removeprefix` and `removesuffix` were introduced in 3.9; Template inspection methods in 3.11. `autojunk` is available in modern Python; `diff_bytes` was added in 3.5. Do not assume newer Python formatting syntax exists in 3.13. Unicode properties depend on the database version; terminal rendering, newline behavior and filesystems differ across platforms. Record interpreter and UCD; explicit binary reads avoid text-mode newline translation for this lab. Use `repr` and encoded bytes when terminal rendering is ambiguous.

This file builds on normalization and regex without re-teaching those topics. The next scheduled topic is [09 — Text-Binary Boundaries and Stream Decoding](09-text-binary-boundaries-and-stream-decoding.md), which explains why chunks cannot be decoded independently and how to finish an incremental decoder. Later topics cover serialization safety, compression and memory mapping. Formal algorithmic string-search/edit-distance techniques belong to the DSA stage; production performance profiling to Module 21; hardened secure coding to Module 17. The original module project remains the place for versioned Q1 binary records and strict bounded decoding. Do not advance before completing the applicable mastery requirements.
