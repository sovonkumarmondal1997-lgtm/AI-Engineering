# 12 — Tr: Translation, Deletion, and Squeezing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC04-Text-Transformation-and-Stream-Editing/`  
**File:** `12-tr-translation-deletion-and-squeezing.md`  
**Sequence:** 12/59 — technical lesson with guided practice.  
**Suggested study time:** 3–4 hours, excluding remediation and independent assessment.

## 1. Purpose and learning outcomes

A text transformation is a deliberate change to an input representation. It is not automatically data cleaning. For example, replacing each space with an underscore in a synthetic label may satisfy a naming rule, but doing the same to a JSON document can change string values and make the document invalid. `tr` is a small, efficient utility for operations on individual characters (in GNU's supported single-byte environment, bytes). It is particularly useful when you can state the exact alphabet and input/output contract before processing anything.

By the end of this lesson, you should be able to:

- Trace translation, deletion, and squeezing separately, and predict their combined effects.
- Construct arrays using literals, ranges, escape sequences, character classes, and complements without confusing them with regex or shell globs.
- Explain how a stream becomes output, how the utility is invoked, how shell redirection affects files, and why `tr` does not parse fields or records.
- Choose between ASCII case conversion, targeted whitespace normalization, and a format-aware or Unicode-aware alternative.
- Identify GNU-specific behavior, portability risks, partial output, and unintended loss of characters or record boundaries.
- Verify exact output bytes, original-file integrity, record counts, expected transformations, and failure behavior independently.

The engineering skill is selecting a safe transformation, not memorizing flags. Learn the model first, predict examples, execute in a sandbox, compare with an independent expected result, then repeat with a changed fixture. Work toward independent mastery before continuing.

## 2. Prerequisites and curriculum boundary

| Prerequisite | Reuse now | Quick diagnostic |
|---|---|---|
| Stage 0 digital data and filesystem foundations | Bytes, LF, CRLF, encodings, files | Decode `41 0d 0a` and explain why it has three bytes. |
| Stage 1 overview and safe execution policy | Private sandbox, evidence, ordinary-user privileges | Explain why an existing input cannot also be the redirection target. |
| Linux command-line module | Quoting, pipelines, redirections, exit statuses, Bash | Describe the roles of stdin, stdout and stderr. |
| Filesystem administration module | Permissions, file integrity, checksums | Explain what a matching SHA-256 digest can and cannot establish. |
| [Lesson 01](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Byte versus character, locale | Explain why é occupies two UTF-8 bytes. |
| [Lesson 02](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Byte and newline counts | Explain why `wc -l` is not a universal record count. |
| [Lesson 06](../SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md) | Regex and shell quoting | Contrast a regex class with a `tr` array. |
| [Lesson 08](../SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md) | Delimiters and fields | Explain why deleting a tab may destroy a TSV field boundary. |

If any diagnostic fails, revise the relevant lesson and repeat the explanation before starting the practical work. Prior completion is not assumed merely because files exist.

This lesson introduces the character transformation layer. The following lesson on `sed` introduces sequence-oriented editing; lesson 14 develops capture groups and safe edits. AWK adds fields and record-level logic. Lessons 23 and 25 own encoding conversion and full line-ending normalization; lessons 26–31 own structured data; lessons 34–39 deepen validation, failure handling, publication, resource management, and provenance. Do not use `tr` as a substitute for those tools or mechanisms. No Python, SQL, ML training, or external service is required for the learner exercises.

## 3. Mental model: a transformation is a contract

Start with a declared input: for example, ASCII single-line labels containing only letters, digits, spaces, hyphens and a trailing LF. Decide whether spaces represent separators or meaningful content. Specify a precise output: uppercase letters, each run of ASCII spaces reduced to one space, digits, hyphens and LF untouched. State the failure policy: reject anything outside the supported grammar; preserve input; publish only a validated result. This is narrower than “clean up text”.

Consider the input `aab   c` (three spaces), followed by LF:

```text
Input bytes:       61 61 62 20 20 20 63 0a
Squeeze spaces:    61 61 62 20       63 0a
ASCII uppercase:   41 41 42 20       43 0a
Output:            A  A  B  space   C  LF
```

Translation replaces one selected unit with another; deletion removes selected units; squeezing keeps one occurrence from each consecutive run of a selected unit. They do not insert arbitrary strings or decide what a word means. The two `a` characters survive the example because the squeeze set contains only space. A non-adjacent repeat is not squeezed. Different selected characters beside each other are not automatically collapsed into one.

| Operation | Input | Rule | Output (LF omitted for readability) |
|---|---|---|---|
| Translation | `abca` | a→X, b→Y | `XYcX` |
| Deletion | `abca` | remove b | `aca` |
| Squeezing | `aaabbaa` | squeeze a | `abba` |
| Translate then squeeze | `aaabb` | a,b→X, squeeze X | `X` |
| Delete then squeeze | `aXaa` | remove X, squeeze a | `a` |

The delete-then-squeeze example forms a new adjacent run after removal. A command that combines operations follows a specific order; do not assume option ordering changes it.

## 4. Streams, invocation, and internal mechanism

The mnemonic `tr` comes from translate. The command reads standard input and writes standard output. It accepts operation arguments, not a list of input filenames. The shell provides a file via `<`, another program via a pipe, or interactive stdin. It does not open a positional filename as data. For a file, `LC_ALL=C tr 'a-z' 'A-Z' < input.txt` is appropriate when the contract permits it; `tr 'a-z' 'A-Z' input.txt` is not.

```text
shell parses words, quotes, redirects
      |
      +-- argv: tr, flags, string1[, string2]
      +-- fd 0: authorized input (file or pipe)
      +-- fd 1: output stream (terminal, pipe or staging file)
      +-- fd 2: diagnostics (separate from data)
                      |
                      v
              expand operation arrays
                      |
              mapping / delete membership
                      |
              optional squeeze state
                      |
              buffered output -> fd 1
```

In the supported GNU single-byte model, imagine a mapping table for the 256 possible byte values and membership flags for the delete and squeeze sets. A translator can map each byte directly; a deleter can decide whether to emit it; a squeezer needs to remember the previous emitted byte and whether it is selected. That is a conceptual algorithm, not a guarantee about specific source-code structures or buffer sizes. State must persist across read-buffer boundaries so a run spanning two chunks is still one run. Input need not be seekable. No look-ahead over a complete file, regex match tree, record parser, tokenization or sort is required.

For a finite input of n bytes and a fixed transformation, the byte-oriented scan has O(n) work and bounded transformation state, plus implementation and I/O buffers. Whole pipelines may use much more memory (e.g. a subsequent sort) or block on a slow consumer. Reading and writing large streams consumes CPU and storage bandwidth. Do not claim a speed or throughput without measurement.

### 4.1 Command forms

```text
tr [options] STRING1 STRING2       translate
tr -d [options] STRING1           delete
tr -s [options] STRING1           squeeze only
tr -s [options] STRING1 STRING2   translate then squeeze
tr -ds [options] STRING1 STRING2  delete then squeeze
```

| Option | GNU name | Meaning |
|---|---|---|
| `-d` | `--delete` | Remove units in array 1; no translation. |
| `-s` | `--squeeze-repeats` | Reduce adjacent equal units in the last array after any translation/deletion. |
| `-c`, `-C` | `--complement` | Use complement of array 1 (GNU treats these alike). |
| `-t` | `--truncate-set1` | GNU translation extension: shorten array 1 to the length of array 2. |
| `--help`, `--version` | GNU long options | Inspect support and implementation. |

Use `--` on GNU when a literal operand might begin with `-`. For portable scripts, verify option/operand handling locally. Always quote arrays. Quoting prevents the shell from expanding brackets, wildcards, spaces and backslashes before the utility receives them. Single quotes preserve literal backslashes for the utility's own interpretation. Bash `$'...'` instead decodes escape sequences at the shell layer; it is not necessary for normal `tr` array escapes. NUL cannot be embedded in a shell argument, so express it as `\000` inside a quoted array. A file can contain NUL bytes; this lesson uses `od` to inspect synthetic NUL-containing bytes and the result of a narrowly scoped byte experiment.

On success the status is 0; failures are nonzero. In contrast to grep, no transformed characters is not a special no-match status. An invalid array or I/O error can fail; redirection can fail before the program starts. Always check status and independent content conditions, not merely whether stdout exists. A pipe can deliver partial output before a producer or consumer fails. Use Bash `pipefail` for full transformations, then verify content before any publication.

## 5. Arrays, ranges, classes, escapes and complements

`STRING1` and `STRING2` specify expanded arrays. During translation, their order matters: array1 `abc`, array2 `XYZ` means a→X, b→Y, c→Z. During deletion or squeezing, membership is the main question. A single character can appear more than once; avoid duplicate source entries because the mapping can be ambiguous across implementations. GNU uses the last mapping for a repeated source entry. Always prefer a clearly defined one-to-one map or an explicit many-to-one map.

| Notation (quoted shell argument) | Meaning in the C locale |
|---|---|
| `'abc'` | a, b, c in order |
| `'a-z'` | ASCII lowercase range |
| `'0-9'` | ASCII digit range |
| `'\t\n'` | Tab and LF |
| `'\015'` | Octal 15 = decimal 13 = CR |
| `'\000'` | NUL byte |
| `'[X*3]'` | Three copies of X in an array |
| `'[X*]'` | Repeat X in array2 to fill the needed length |
| `'[:digit:]'` | Digit class |
| `'[=a=]'` | Equivalence class notation; GNU has limited support, do not assume linguistic equivalence |

A range includes both endpoints. The hyphen in a range differs from a literal hyphen: use a known literal at the beginning or end of a list, or a suitable octal escape such as `\055`. Do not write `[a-z]` as if it were required syntax: ordinary brackets may become literal array members. `[abc]` represents a, b, c and the brackets themselves, not regex alternation. Similarly `.` is a literal dot, `*` is usually literal outside repeat notation, and `^` is not a negation operator. Negate the first array with the complement option instead. Neither `tr 'cat' 'dog'` nor `tr 'ERROR' 'WARN'` means a whole-word replacement; each position defines individual mappings. Use `sed` or a parser for sequence-aware changes when appropriate.

### 5.1 Character class reference

| Class | Meaning in C locale | Example application |
|---|---|---|
| `[:lower:]` | Lowercase ASCII letters | Map to uppercase |
| `[:upper:]` | Uppercase ASCII letters | Map to lowercase |
| `[:alpha:]` | Letters | Inspect allowed alphabet |
| `[:alnum:]` | Letters or digits | Restricted synthetic identifiers |
| `[:digit:]` | Decimal digits | Delete digits in a synthetic masking demonstration, not production redaction |
| `[:xdigit:]` | Hex digits, 0–9, a–f, A–F | Validate hex alphabet separately |
| `[:blank:]` | Space and horizontal tab | Horizontal whitespace normalization |
| `[:space:]` | Space, tab, LF, CR, vertical tab, form feed | Potentially destroys record boundaries |
| `[:cntrl:]` | ASCII control bytes including DEL | Inspection, not indiscriminate stripping |
| `[:punct:]` | Printable punctuation | Narrow synthetic token exercise |
| `[:graph:]` | Printable non-space characters | Restricted display assumptions |
| `[:print:]` | Printable characters including space | Not a privacy or format-safety guarantee |

Classes normally expand in an unspecified order. In translation, the portable class-to-class pairing is `[:lower:]` with `[:upper:]` or the reverse, at corresponding positions. Do not pair unrelated classes and expect a meaningful mapping; GNU restricts classes used in the destination of a translation. For delete-plus-squeeze the second array can be a squeeze class. `[:blank:]` does not include LF in C; `[:space:]` does. For deterministic ASCII range and classification operations use `LC_ALL=C` on the specific utility, not a guessed global locale.

### 5.2 Array length and complement

For GNU translation, if array2 is shorter than array1, GNU repeats its last element to fill the map, provided the destination is nonempty. POSIX does not specify the result of ordinary translation with a shorter array2; use equal lengths or explicit repeat notation instead. Example `tr 'abc' 'XY'` under GNU maps c to Y, while `tr -t 'abc' 'XY'` maps a,b and leaves c unchanged. Excess destination units do not create new source mappings. Squeezing uses the last specified array, not merely the units that were changed. A character already present in the input can be squeezed even though it did not undergo translation.

Complement means the universe of considered units minus the members of array1. For an ASCII contract, `tr -cd '0-9\n'` keeps digits and LF, not because `-d` means keep but because `-c` selects everything other than the permitted bytes and `-d` deletes those. POSIX distinguishes `-c` (values) and `-C` (characters); GNU treats them alike. Complement translation ordering can be implementation-dependent; use an explicit repeated destination if the desired operation is mapping every disallowed byte to one replacement. Never use an allowlist deletion as validation: the invalid input `12x3` becoming `123` is not proof of a valid original identifier. Reject invalid input before transformation if data integrity matters.

## 6. Laboratory admission and shared synthetic fixtures

Use an ordinary user in an authorized Linux environment (native Linux, a private Ubuntu/Debian VM, WSL 2 on its Linux filesystem, or an unprivileged container with no sensitive host mounts). Verify the installed utility version, local locale availability, permissions, storage and memory. The examples target GNU `tr`; inspect `tr --help` and `tr --version`. Other implementations (BSD, BusyBox) may not support GNU options or behave identically. Do not install packages or use elevated privileges for this lesson; request access to a suitable authorized lab if unavailable.

This setup creates a new private directory under an approved writable parent. Run in a dedicated Bash session. All later blocks assume this session and its working directory. Initial fixtures total well under 1 KiB; keep modified exercises under 1 MiB input and 10 MiB scratch. Ten seconds per small transformation is a reasonable suggested timeout in a controlled lab; `timeout` is not a hard CPU/memory/storage sandbox. Do not increase workload limits without measuring capacity. Do not run on `/`, home directories, production logs or real datasets. Do not paste arbitrary file contents to a terminal. Use only synthetic data and fixed paths. The learner must stop if admission fails. Keep the known private directory for evidence; clean only known owned files according to the stage safe-execution policy after review.

### Setup (run once)

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'Ordinary user required' >&2; exit 1
fi
for tool in tr od wc cmp sha256sum mktemp mkdir mv rm cat grep locale df; do
    command -v "$tool" >/dev/null || exit 1
done
version=$(tr --version) || exit 1
case "$version" in *'GNU coreutils'*) ;; *) exit 1;; esac
# Inspect these before choosing the budget; stop if insufficient.
df -h . && df -i . && grep '^MemAvailable:' /proc/meminfo || exit 1
locale -a || exit 1
umask 077
lab=$(mktemp -d ./tr-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output || exit 1
set -o pipefail
export LC_ALL=C
printf 'aab   c\n' > input/roadmap.txt || exit 1
printf 'abc cab\n' > input/map.txt || exit 1
printf 'AA11-b2\n' > input/delete.txt || exit 1
printf 'aaabbaa\n' > input/runs.txt || exit 1
printf 'aXaa\n' > input/combined.txt || exit 1
printf 'a\t  b\n\nc  d\n' > input/whitespace.txt || exit 1
printf 'A\303\251\303\251\n' > input/utf8.txt || exit 1
printf 'a\r\nb\rc\r\n' > input/crlf.txt || exit 1
printf '01\tred\t\t7\n' > input/fields.tsv || exit 1
printf 'id,name\n01,"Doe, Jane"\n' > input/quoted.csv || exit 1
printf 'id=12x3\n' > input/invalid.txt || exit 1
printf '\000A\000B\n' > input/bytes.bin || exit 1
printf 'red  team\nblue   team\n' > input/labels.txt || exit 1
sha256sum input/roadmap.txt input/map.txt input/delete.txt input/runs.txt \
  input/combined.txt input/whitespace.txt input/utf8.txt input/crlf.txt \
  input/fields.tsv input/quoted.csv input/invalid.txt input/bytes.bin \
  input/labels.txt > output/input.sha256 || exit 1
```

The setup prints machine-dependent resource and locale information; do not treat these values as predictions or publish personal paths. The `printf` format strings deliberately encode exact ASCII, UTF-8 and control bytes. No data is downloaded. The only binary fixture is for bounded byte inspection and a deliberate NUL-removal counterexample, not a recommendation to transform unknown binaries. `sha256sum` records the input baseline. All normal examples use input redirection, and later writes target new private output names. If rerunning a write block, use a fresh sandbox or explicitly authorize replacement of its own generated artifacts; never overwrite the original fixtures.

For each practical block, first predict stdout, stderr, exit status and byte/record changes. Run it; stop on unexpected failure, then compare actual output with the displayed oracle. The command blocks use small known files, not unbounded streams. Where a failure is intentionally injected, the procedure captures and checks its status instead of concealing it. Learner evidence is still to be collected on your own system.

## 7. Guided practice — translation, deletion and squeezing

### Practical 01 — Translate a character array

Trace the three mappings separately. The spaces and LF are outside array1, so they should pass through.

```bash
LC_ALL=C tr 'abc' 'XYZ' < input/map.txt
printf 'cat scatter\n' | LC_ALL=C tr 'cat' 'dog'
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
XYZ ZXY
dog sdogger
```

The second command changes each c to d, a to o, t to g independently. It even changes the substring within `scatter`; it is not a token-aware replacement. Predict a new input containing an unselected punctuation mark.

### Practical 02 — Translate ASCII case and complete the roadmap example

Use both the explicit range and the matched class pair; compare them on the same restricted ASCII input.

```bash
LC_ALL=C tr 'a-z' 'A-Z' < input/roadmap.txt
LC_ALL=C tr -s ' ' < input/roadmap.txt | LC_ALL=C tr '[:lower:]' '[:upper:]'
printf 'Error-42\n' | LC_ALL=C tr '[:upper:]' '[:lower:]'
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
AAB   C
AAB C
error-42
```

Spaces remain in the first result, collapse in the second, and digits/hyphens remain in the third. Conversion can merge distinct case-sensitive identifiers: `Error` and `error` may become the same value. Do not normalize keys without a policy.

### Practical 03 — Delete only selected bytes

Use a digit class, a literal hyphen via octal, and a complement. Check the newline explicitly.

```bash
LC_ALL=C tr -d '[:digit:]' < input/delete.txt
LC_ALL=C tr -d '\055' < input/delete.txt
LC_ALL=C tr -cd '0-9\n' < input/delete.txt
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
AA-b
AA11b2
112
```

Deletion reduces length and can introduce collisions. The complement result is a digit subsequence, not a validated number. `AA11-b2` is not a number under an integer grammar. The trailing LF remains because it is explicitly allowed.

### Practical 04 — Squeeze selected consecutive runs

Predict the output by marking runs. Include repeated but nonadjacent letters and different selected characters next to each other.

```bash
LC_ALL=C tr -s 'a' < input/runs.txt
LC_ALL=C tr -s 'ab' < input/runs.txt
printf 'aabbaa\n' | LC_ALL=C tr -s 'ab'
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
abba
aba
aba
```

In the first line both a-runs shrink, while the b-run stays unchanged. In the second and third lines both selected letters are squeezed, but alternating a and b still survive. This is not global deduplication; compare lesson 11, which acts on adjacent records rather than individual units.

### Practical 05 — Combine operations in the correct order

Translation may create a repeated destination run; deletion may join previously separated runs.

```bash
printf 'aaabb\n' | LC_ALL=C tr -s 'ab' 'XX'
LC_ALL=C tr -ds 'X' 'a' < input/combined.txt
printf 'XaaXb\n' | LC_ALL=C tr -s 'a' 'X'
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
X
a
Xb
```

The first line becomes XXXXX before squeezing to X. The second becomes aaa before squeezing to a. In the third the original X bytes participate in the squeeze as well as the translated a bytes. `-s` targets the destination array, not only changed characters.

### Practical 06 — Compare array length and repetition

Inspect GNU behavior, then express the desired map explicitly. Use no option or operand that depends on unknown locale expansion order.

```bash
printf 'abc\n' | LC_ALL=C tr 'abc' 'XY'
printf 'abc\n' | LC_ALL=C tr -t 'abc' 'XY'
printf 'abc\n' | LC_ALL=C tr 'abc' '[X*]'
printf 'abc\n' | LC_ALL=C tr 'abc' 'WXYZ'
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
XYY
XYc
XXX
WXY
```

The second command truncates array1, not the input. The last command ignores surplus destination positions. Prefer explicit equal-length maps when portability matters. The repeat notation communicates intentional many-to-one translation.

## 8. Whitespace, record boundaries and encoding

Whitespace is data unless a contract says otherwise. A space can separate human-readable tokens, appear inside a quoted name, or be a significant indentation byte. Tabs can separate fields; newlines can separate records. In source code or YAML, indentation may be syntax. In logs and prompts, whitespace may be part of exact evidence. Removing or squeezing whitespace across an entire dataset can change meaning even if the result is still syntactically valid.

For a simple ASCII label contract, replacing each horizontal tab with a space and squeezing space runs can be intentional. To preserve LF, use `[:blank:]`, not `[:space:]`, in the C locale. Squeezing `[:blank:]` by itself does not unify mixed tabs and spaces; it only squeezes repeats of the same selected unit. Translating the selected blanks to a single unit first creates uniform runs. Never apply this normalization to arbitrary TSV, indentation-sensitive code, quoted CSV or user-generated text.

### Practical 07 — Compare horizontal whitespace and all whitespace

Use `od` so that tabs, spaces and line endings cannot be confused visually. Print byte lists without offsets.

```bash
od -An -tx1 input/whitespace.txt
LC_ALL=C tr -s '[:blank:]' '[ *]' < input/whitespace.txt | od -An -tx1
LC_ALL=C tr -s '[:space:]' '[ *]' < input/whitespace.txt | od -An -tx1
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
 61 09 20 20 62 0a 0a 63 20 20 64 0a
 61 20 62 0a 0a 63 20 64 0a
 61 20 62 20 63 20 64 20
```

The middle stream preserves two consecutive LFs (an empty physical line) and the final LF. The last stream has zero LFs and a trailing space. It would collapse record framing. The repeat destination `[ *]` contains one ASCII space followed by `*` inside brackets; it is not a regex.

### Practical 08 — Inspect CRLF and field boundaries

Compare input and output at the byte level; these transformations are intentional counterexamples, not production advice.

```bash
od -An -tx1 input/crlf.txt
LC_ALL=C tr -d '\r' < input/crlf.txt | od -An -tx1
od -An -tx1 input/fields.tsv
LC_ALL=C tr -s '\t' < input/fields.tsv | od -An -tx1
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
 61 0d 0a 62 0d 63 0d 0a
 61 0a 62 63 0a
 30 31 09 72 65 64 09 09 37 0a
 30 31 09 72 65 64 09 37 0a
```

The standalone CR between b and c disappears, not just CR in CRLF. The TSV originally has four fields including an empty third field; squeezing tabs reduces it to three fields. Neither change is safe by default. Lesson 25 covers line-ending conversion with explicit input checks; lesson 26 covers field boundaries.

### 8.1 Unicode and byte semantics

UTF-8 encodes non-ASCII code points with multiple bytes. GNU `tr` documents full support only in safe single-byte locales; setting a UTF-8 locale does not make this build a Unicode text-processing engine. `LC_ALL=C` establishes deterministic byte-oriented operations; it does not decode, validate, convert or repair UTF-8. A safe ASCII-only map may preserve unrelated non-ASCII bytes if the bytes targeted cannot appear inside multibyte UTF-8 sequences (ASCII bytes do not appear inside valid non-ASCII UTF-8 sequences). That still does not prove the operation is appropriate for multilingual text. A complement or deletion involving high bytes can corrupt encoding; byte-level squeezing can even collapse individual continuation bytes in some inputs.

For example, é = U+00E9 = bytes `c3 a9`. Two é characters are `c3 a9 c3 a9`, not a run of equal consecutive bytes. Deleting `a9` from that sequence leaves two leading bytes without continuations. Translating `é` to `e` with an unsupported byte-oriented implementation may map both constituent bytes separately. Full Unicode case mapping can involve multiple code points (e.g., uppercase ß may be SS in full mapping); case folding, locale-specific casing, grapheme segmentation and canonical normalization are separate concepts. Use an appropriate Unicode-aware tool or library when the data contract requires those semantics. Do not use `tr` for encoding conversion (lesson 23), transliteration, Unicode normalization, or language-aware tokenization. Treat arbitrary binary artifacts as opaque unless there is an explicit byte-level format contract.

### Practical 09 — Demonstrate byte-oriented UTF-8 limitations

The valid UTF-8 fixture contains A, two é code points, and LF. Inspect all results as bytes only, never render deliberately corrupted output as text.

```bash
od -An -tx1 input/utf8.txt
LC_ALL=C tr 'A-Z' 'a-z' < input/utf8.txt | od -An -tx1
LC_ALL=C tr -s '\303\251' < input/utf8.txt | od -An -tx1
LC_ALL=C tr -d '\251' < input/utf8.txt | od -An -tx1
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
 41 c3 a9 c3 a9 0a
 61 c3 a9 c3 a9 0a
 41 c3 a9 c3 a9 0a
 41 c3 c3 0a
```

ASCII A changes to a without touching the UTF-8 bytes. Squeezing does not collapse the two é code points in this byte-oriented implementation. The final result is not valid UTF-8. Never publish it. An installed UTF-8 locale is not a portability guarantee; an optional independent exercise compares the byte sequence under an installed locale without assuming identical results.

### Practical 10 — Observe exact framing and invalid-input risks

An absent final LF is not automatically repaired. NUL can occur in input. Deletion can make an invalid record look valid.

```bash
printf 'abc' | LC_ALL=C tr 'a-z' 'A-Z' | od -An -tx1
LC_ALL=C tr -d '\000' < input/bytes.bin | od -An -tx1
LC_ALL=C tr -cd '0-9\n' < input/invalid.txt
LC_ALL=C tr -d ',' < input/quoted.csv
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
 41 42 43
 41 42 0a
123
idname
01"Doe Jane"
```

The NUL example is a synthetic byte experiment only; NUL can be essential binary framing. The digit extraction has lost evidence of invalidity. The CSV example corrupts both header and quoted field value. A real CSV parser is required for semantic field manipulation; even a syntactically valid transformed CSV may be wrong.

## 9. Verification-first workflow and mathematical reasoning

Use an input contract to establish the allowed format before transforming. For the next example, define an ASCII label file with one nonempty line per label, letters and spaces only, no leading/trailing spaces, LF-terminated records, and at least one letter on each line. Because the fixture is explicitly created by setup, its bytes and record count are known. In general, first verify encoding and framing with appropriate tools; line-oriented regex cannot by itself validate an arbitrary binary or untrusted file. A restricted C-locale full-line check can help after those preconditions are met. In this controlled example compare against an independently written exact expected file rather than declaring success based on grep alone.

### 9.1 Count changes before execution

For single-byte translation with no deletion or squeezing, input bytes n = output bytes n. Deletion removes d selected occurrences: n_out = n − d. Squeezing a selected run of length r removes r − 1 bytes. Across selected runs, total removed = sum(r − 1). If deletion precedes squeezing, compute runs in the post-deletion stream; do not count runs in the original and assume they are unchanged. Similarly, translation may create new runs of a destination value. When a selected unit is LF, newline counts can change independently of the visible characters.

Roadmap input `aab   c\n` is 2 a + 1 b + 3 spaces + 1 c + 1 LF = 8 bytes. Squeeze removes two bytes; uppercase changes values, not the byte count. Output = 6 bytes, one LF. Byte reduction = (8−6)/8 × 100% = 25%. That is not compression ratio or data-quality improvement; it is a destructive normalization defined by a specific contract.

The label fixture has `red  team\n` (10 bytes) and `blue   team\n` (12 bytes): total 22 bytes, 2 LFs. The expected output is `RED TEAM\n` (9 bytes) plus `BLUE TEAM\n` (10 bytes): total 19 bytes. Reduction = 3 bytes = 13.636...%. The number of physical newline-terminated records remains two. A matching count alone would not establish correct spelling or mapping; exact comparison catches changed letters.

For 1,000,000 fixed 120-byte input records (including LF), input = 120,000,000 bytes = 120 MB ≈ 114.44 MiB. If each record has exactly three removable spaces under an approved rule, output = 117,000,000 bytes = 117 MB ≈ 111.58 MiB, saving 3 MB (2.5%). Existing input and newly staged output coexist, requiring about 237 MB of logical payload before filesystem overhead, old published results or logs. A second independent expected artifact adds its own cost. Streaming avoids requiring the entire dataset in RAM for `tr`, but does not eliminate output disk requirements. These are arithmetic estimates, not performance measurements. Measure actual free space, quotas and output bytes before scaling.

### 9.2 Safe publication (foundational bridge)

Never redirect `tr` output onto its own input. Shell output redirection may truncate the file before `tr` starts reading it. A successful exit with empty output can therefore conceal data loss. Avoid using direct redirection to an existing final output as well; if an upstream program fails after writing some records, a consumer may leave incomplete bytes. Stage beside the intended final name in a private, single-writer directory; require status success and independent content verification, then publish only the intended artifact. Same-filesystem rename provides atomic namespace visibility under appropriate conditions, not power-loss durability, multi-file transactions, or concurrency control. Full details belong to lessons 36–37.

### Practical 11 — Validate and stage a restricted label transformation

Run this on the known synthetic input only. The validation oracle is manually derived, not produced by the transformation. The output target must be absent in the new lab. Reject a symlink or preexisting target. The private directory is trusted and single-writer; this is not a race-safe design for shared directories.

```bash
(
  set -o pipefail
  [ ! -e output/labels.txt ] && [ ! -L output/labels.txt ] || exit 1
  printf 'RED TEAM\nBLUE TEAM\n' > output/expected-labels.txt || exit 1
  # Only the known fixture is admitted; verify its exact input bytes.
  printf 'red  team\nblue   team\n' | cmp - input/labels.txt || exit 1
  tmp=$(mktemp output/.labels.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  if LC_ALL=C tr -s ' ' < input/labels.txt |
       LC_ALL=C tr '[:lower:]' '[:upper:]' > "$tmp"; then
      cmp -s "$tmp" output/expected-labels.txt || exit 1
      mv -T -- "$tmp" output/labels.txt || exit 1
  else
      status=$?; exit "$status"
  fi
) || exit 1
cat output/labels.txt
wc -c < input/labels.txt
wc -c < output/labels.txt
wc -l < output/labels.txt
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
RED TEAM
BLUE TEAM
22
19
2
```

The staged output matches the independent oracle byte-for-byte. The `trap` cleans only the specific temporary path created in the private directory; after rename that path no longer exists. Normal reruns require a fresh lab or separate explicitly authorized names. GNU `mv -T` prevents treating the target as a directory, but the path check is not a shared-directory security mechanism. The known fixture check intentionally does not claim general-purpose validation.

### Practical 12 — Inject a failed producer and preserve the prior result

A producer writes one line, then exits 7. The downstream `tr` may succeed on the received bytes. Show the actual pipeline status, discard the partial output, and compare the previous result with its independent oracle. Use the previous block first.

```bash
(
  set -o pipefail
  tmp=$(mktemp output/.failed.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  if (printf 'partial\n'; exit 7) | LC_ALL=C tr 'a-z' 'A-Z' > "$tmp"; then
      printf '%s\n' 'Unexpected pipeline success' >&2; exit 1
  else
      status=$?
      printf 'pipeline status=%s\n' "$status"
      [ "$status" -eq 7 ] || exit 1
  fi
  printf 'partial bytes=%s\n' "$(wc -c < "$tmp")"
  cmp -s output/labels.txt output/expected-labels.txt || exit 1
  printf '%s\n' 'previous result unchanged'
) || exit 1
sha256sum -c output/input.sha256 || exit 1
```

Expected stdout (illustrative; minor spacing in `od` or `wc` may differ):

```text
pipeline status=7
partial bytes=8
previous result unchanged
input/roadmap.txt: OK
input/map.txt: OK
input/delete.txt: OK
input/runs.txt: OK
input/combined.txt: OK
input/whitespace.txt: OK
input/utf8.txt: OK
input/crlf.txt: OK
input/fields.tsv: OK
input/quoted.csv: OK
input/invalid.txt: OK
input/bytes.bin: OK
input/labels.txt: OK
```

A successful consumer did not prove complete input. The failure branch did not publish anything. The checksum comparisons prove byte equality to the recorded baseline for the listed inputs; they do not prove source authenticity or semantic correctness. The independent expected file verifies this fixture only. In a real workflow define a general validation contract and a separate reject ledger; do not silently transform rejected records.

## 10. Choosing a transformation mechanism

| Need | Appropriate approach | Why / boundary |
|---|---|---|
| Map a restricted ASCII alphabet | `tr` with explicit arrays and C locale | Straightforward byte mapping, bounded state. |
| Remove a known disallowed formatting byte in a synthetic plain-text contract | `tr -d` with a narrowly scoped set | Confirm deletion does not merge meaningful tokens. |
| Reduce consecutive ASCII spaces in labels | `tr -s ' '` | Does not remove leading/trailing space or collapse nonadjacent repetitions. |
| Trim surrounding whitespace only | Sequence-aware tool or parser | `tr` does not know beginning/end positions. |
| Replace `ERROR` with `WARN` as a word | `sed` under a declared grammar | Sequence and match context matter. |
| Change a field while preserving tab-separated columns | Field-aware processing or suitable parser | Whole-stream mapping can change delimiters. |
| Change a quoted CSV or JSON property | Format-aware parser | Quoting, escaping and embedded separators matter. |
| Unicode casing, normalization, transliteration | Unicode-aware library with specified semantics | Byte mapping cannot implement general Unicode rules. |
| Count repeated complete records | `uniq` with an appropriate order | Different unit of comparison. |

A deletion is often irreversible: `AB-12` and `AB12` both become `AB12` when a hyphen is removed. A many-to-one mapping and squeezing also lose information. A one-to-one mapping is reversible only when the entire accepted alphabet is mapped injectively (including unmapped units); for example, mapping lowercase to uppercase while leaving existing uppercase untouched is not injective. Record-level deduplication is a separate business decision. Do not treat whitespace normalization or case conversion as harmless across arbitrary applications.

### 10.1 Engineering applications and trade-offs

- Software engineering: normalize a synthetic ASCII test label, compare exact bytes to a golden fixture, but never apply a global whitespace change to source or config files. Case-sensitive identifiers and indentation must survive unless explicitly specified.
- Data engineering: enforce a small declared alphabet for a flat label export, detect unexpected values before processing, and record accepted/rejected counts. Preserve identifiers, leading zeros, original input hashes and logical records.
- DevOps/SRE/platform engineering: format a derived diagnostic summary from approved synthetic log labels. Never normalize raw evidence or credentials. Avoid unbounded input and do not infer success from status alone.
- Machine learning/MLOps: use a narrowly defined preprocessing rule for a controlled ASCII feature or synthetic dataset; document preprocessing version and apply the same rule consistently where the model contract requires. Do not assume multilingual natural language, tokenization or semantic equivalence is addressed by `tr`. Collision and distribution changes may be harmful.
- Generative AI/agent/backend infrastructure: use deterministic transformation only for explicitly specified machine labels. Do not change user prompts, model responses, JSON request bodies, authentication material or security-sensitive identifiers without an application-level contract. Whitespace changes may alter tokenization and behavior; no token-cost savings are claimed.

The benefit is low complexity and modest state requirements. The cost is limited semantics and possible irreversible changes. When correctness needs structure, context, Unicode or domain logic, a richer tool is preferable despite additional complexity. Local processing may be inexpensive, but repeated large scans incur resource cost; no cloud or GPU is needed here.

## 11. Troubleshooting and compatibility

| Symptom | Likely cause | Investigation and action |
|---|---|---|
| Shell says too many operands | Unquoted array or input filename passed as operand | Inspect intended arguments; quote arrays; provide input via redirection. |
| Output has unexpected bracket characters | Regex-style bracket syntax was treated as literal members | Use bare range or proper `[:class:]` syntax. |
| Characters map to the same last character | GNU destination padding | Verify expanded array lengths, use explicit map/repetition or GNU `-t` intentionally. |
| Spaces remain after squeezing | They are tabs, non-adjacent, or not selected | Inspect bytes with `od`; distinguish horizontal whitespace and LF. |
| Empty result with status 0 | All selected units deleted, or input empty | Validate input and allowed output emptiness independently. |
| Unicode output looks broken | Byte-level transformation damaged UTF-8 | Inspect output bytes, reject staged result, restore original, use Unicode-aware parser. |
| Fewer records or fields | Newlines/tabs were removed or squeezed | Compare logical record contract; reject result; use parser. |
| A pattern from grep fails | `tr` arrays are not regex | Use explicit character arrays; sequence matches belong to other tools. |
| Output is shorter than expected despite status 0 | Pipeline producer failure masked or unintended deletion | Inspect pipefail/per-stage statuses, counts and exact expected output. |
| Different behavior on another OS | Utility/version/locale mismatch | Read local manual and version, test synthetic fixtures, record deviation. |

GNU/Linux distributions commonly ship GNU Coreutils, but containers and embedded environments may supply BusyBox; macOS/BSD users may have another `tr`. Check local documentation for `-t`, long options, repeats, equivalence classes, non-ASCII and complement behavior. WSL uses the installed guest utility but mounted Windows files may have different newline, permissions and filesystem semantics. Use the guest-native private workspace. Do not treat an executable name or a locale name as proof of behavior. Confirm the installed locale with `locale -a`; an unavailable locale is not a successful test. Avoid forcing global shell settings in normal development; here the dedicated lab pins C to make the ASCII fixture deterministic.

## 12. Independent exercises (attempt without solutions)

Perform these in a new private workspace or on new owned synthetic files. First write the expected bytes/records and acceptance rules, then select and run commands. Do not reuse the guided result as an oracle. No full solutions are provided. Record statuses, preserve input hashes and explain any unexpected outcome.

| Exercise | Task | Acceptance condition / hint |
|---|---|---|
| E01 | Translate `abcxyz` with a declared bijection on `abc` only. | Predict all six output bytes; unselected bytes unchanged. |
| E02 | Compare deletion and squeezing on a line with three separated runs. | Show exactly which occurrences disappear; do not remove nonadjacent repeats. |
| E03 | Build a mixed tab/space ASCII label with two LF records, including an empty line. | Normalize horizontal blanks while preserving every LF. State why an all-whitespace set fails. |
| E04 | Design a many-to-one map with explicit repeat notation. | Check input/output byte count before and after an optional squeeze. |
| E05 | Construct a short invalid identifier with letters mixed among digits. | Show why digit extraction is not validation. Define a reject condition. |
| E06 | Use an array containing a literal hyphen and a dot, plus a control-byte escape. | Prove correct membership by a before/after hex dump. |
| E07 | Compare the UTF-8 fixture under C and one available UTF-8 locale. | Record exact utility/version/locale; inspect bytes only; do not assume either handles Unicode safely. If missing, mark live task pending. |
| E08 | Build a TSV with an empty field and a CSV with a quoted comma. | Demonstrate the unsafe whole-stream transform only on a copy/stream. Explain appropriate parser choice; no advanced parser implementation required. |
| E09 | Generate a small approved ASCII label dataset and independently derive expected output. | Stage output, check status, compare exact bytes, count LF, preserve input checksum. Test a second run with new output name. |
| E10 | Inject a producer failure after one valid-looking row. | Detect nonzero pipeline status, reject partial output, prove previous valid output remains unchanged and remove only owned staged files. |

For E09, document the label alphabet, whitespace policy and whether blank records are allowed. For E10, do not fill the disk or kill unrelated processes; a synthetic producer returning a known status suffices. Never ask an AI coding assistant to supply the final independent solution before your first attempt. You may consult local manuals for syntax; explain the result without copying a generated explanation.

## 13. Reasoning questions

1. What is the difference between translation, deletion and squeezing?
2. Why does `tr 'cat' 'dog'` not replace the word cat as a sequence?
3. Why does an ASCII mapping preserve bytes outside its source array?
4. How does the shell distinguish the `tr` arrays from file redirection?
5. Why should `[a-z]` not be treated as required range notation in `tr`?
6. What is the difference between `[:blank:]` and `[:space:]` in C?
7. When does GNU extend the destination array and what portability risk follows?
8. Why does translating two different bytes to one output byte sometimes create new squeeze runs?
9. Why is `-ds` different from a simple deletion followed by a squeeze on the original input?
10. What does complement mean and why is complement deletion not validation?
11. Why cannot GNU `tr` in a UTF-8 locale be assumed to perform Unicode normalization?
12. What risks arise when `tr -d '\r'` is used on an unknown file?
13. Why can `tr -s '\t'` remove an empty TSV field?
14. Calculate output bytes and percent reduction when five selected runs have lengths 1, 2, 4, 2, 6 in a 40-byte ASCII input.
15. What can and cannot be inferred from `wc -l` and input/output checksums?
16. Why can a successful `tr` process receive incomplete input, and how do you prevent publication?
17. Explain how transformation state differs from storage required for output staging.
18. Which cases need a sequence-aware editor, structured parser or Unicode-aware tool instead of `tr`?

Review your answers by constructing counterexamples and using the documented rules; request feedback after you have attempted them. Do not count reading an answer as successful independent execution.

## 14. Evidence, acceptance and mastery gate

Keep a concise evidence record in the authorized lab containing: fixture description and allowed grammar; tool versions and locale; input baseline hash, expected bytes/records, actual output and status, diagnostic stderr where relevant; independent comparisons; any negative input or failure; unchanged original hash; cleanup outcome; limitations. Label illustrative expectations as such, and actual observations separately. Avoid collecting full host environment, credentials, personal paths, real logs or unknown binary content.

Proposed file-level acceptance (subject to module assessment requirements):

| Mandatory capability | Demonstration required |
|---|---|
| Explain mechanism | Predict translation/deletion/squeeze on an unseen short ASCII stream and describe order. |
| Select correct syntax | Construct literal arrays, ranges, classes and complements safely; distinguish regex. |
| Preserve semantic boundaries | Prove a horizontal whitespace change preserves LF under a defined contract; reject unsafe TSV/CSV transformations. |
| Recognize encoding limits | Inspect before/after UTF-8 bytes and explain why byte-level processing is not general character processing. |
| Validate results | Produce an independent oracle, compare exact bytes, reconcile counts, preserve input hashes. |
| Handle failure | Demonstrate nonzero pipeline status, partial-output rejection and prior-output preservation. |
| Resource and safety discipline | Work non-root in bounded authorized workspace and clean only owned files. |
| Independent reasoning | Complete E01–E10 with explanations; missing live capability must be recorded and remediated, not silently passed. |

Failure of any mandatory safety or correctness check requires targeted revision and a new independent attempt. If an optional locale is unavailable, theory may be studied but the corresponding live check remains pending. This file does not certify learner mastery or production readiness. The later module mastery assessment and project acceptance criteria govern progression when available; reconcile any conflict explicitly.

## 15. Summary and downstream handoff

`tr` operates on individual selected units, reading stdin and writing stdout. In GNU's safe single-byte model it is useful for exact ASCII transformations. Translate with ordered mappings, delete with membership, squeeze repeated selected units after translation/deletion, and quote all arrays. Check locale, preserve format boundaries and original data. Verify content as well as status. Know when not to use it.

Next: [13 — Sed: Addresses, Substitution, and Stream Editing](13-sed-addresses-substitution-and-stream-editing.md). Extend the mental model from character transformations to line-oriented sequence matching and selective editing without modifying input files. Later labs reuse explicit before/after oracles and synthetic fixtures, not real secrets.
