# Regular Expressions: Anchors, Classes, Groups, and Quantifiers

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC02-Search-Pattern-Matching-and-Regular-Expressions/`  
**File:** `06-regular-expressions-anchors-classes-groups-and-quantifiers.md`  
**Sequence:** 06/59 — theoretical lesson with guided practice.  
**Suggested study time:** 4–6 hours, excluding prerequisite remediation and independent assessment.

## 1. Purpose and learning outcomes

A regular expression (regex or RE) describes a set of acceptable character sequences. Instead of searching for one known string, you can describe a family of strings: request IDs with precisely two digits, a log severity at the beginning of a line, or a configuration key followed by a restricted value. This lesson teaches how to reason about that description before running a search. It is not a catalog of patterns to memorize.

You will learn to:

- Separate literals, metacharacters, zero-width assertions, bracket expressions, concatenation, alternation and repetition.
- Trace a match character by character; distinguish a substring search, whole-line match and application-level validation.
- Construct portable BRE and ERE patterns, and identify GNU extensions and nonportable constructs.
- Use groups, optional components, bounded repetition and backreferences when the engine supports them; distinguish grouping from extracting a capture.
- Explain locale, Unicode, record boundaries and shell quoting; predict differences across tools.
- Build a positive/negative corpus, reconcile matching and rejected records and distinguish no-match from a tool failure.
- Select literal search, regular expression search, a format-aware parser or a more general program according to the input contract.
- Recognize expensive patterns and privacy limitations rather than mistake successful matching for production-grade validation or anonymization.

This is the third lesson in SC02. It extends the mode selection and safe traversal in file 05, without repeating recursive-search mechanics. It prepares you for ripgrep in file 07, Lab 01 (search/filter), Lab 02 (regex and sed redaction), sed in SC04, AWK in SC05 and later log analysis, validation and reliable pipelines in SC09–SC10.

## 2. Admission, dependencies and study method

Review these prerequisite files first:

- [01 — text, binary files, encodings and locale](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md): distinguish bytes, Unicode code points, LF and CRLF; explain `LC_ALL`.
- [02 — wc and data volume](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md): distinguish selected physical lines and logical records.
- [03 — head, tail and previews](../SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md): recognize partial input and preview limitations.
- [04 — grep fundamentals](04-grep-pattern-search-case-inversion-and-line-numbers.md): `-n`, `-v`, `-c`, `-x`, and statuses 0/1/2.
- [05 — BRE, ERE and literal search](05-grep-extended-regex-fixed-strings-and-recursive-search.md): `-E`, `-F`, `-e`, shell quoting and scope boundaries.

The preceding Computer and Digital Foundation stage establishes character encoding, file formats, processes and resource concepts. Reuse the stage-overview safe-command policy, Bash quoting, streams, pipeline statuses and filesystem authorization from modules 00–02. These are entry expectations, not a claim that you have already mastered them.

**Entry diagnostic (before continuing):** Explain what bytes `41 0d 0a` represent; predict whether `grep -F -e 'a.b'` selects `axb`; explain why `grep` returning 1 differs from missing-file status 2; explain what happens if an unquoted `*.txt` is passed to the shell; identify an authorized private workspace. If unsure, revise the referenced lessons and repeat the diagnostic.

Study sequence: (1) define input and desired records; (2) learn one construct; (3) predict positive and negative matches; (4) execute a bounded test; (5) compare output and status independently; (6) modify one assumption; (7) record the evidence; (8) complete independent exercises. Do not proceed merely because an example works.

## 3. Mental model: pattern, subject, matching, selection

A regex is interpreted by a regex engine. The subject is the text presented to that engine. The utility decides how to obtain the subject and what to emit. Ordinary `grep` reads input as newline-delimited lines and tests their contents, excluding the newline separator. An expression can succeed on part of a line. The `-x` option requires the entire line to match. `-n` adds a line number; `-o` (GNU extension) prints each nonempty, nonoverlapping matched part instead of the line. `-c` counts selected lines per input, not the number of matches. `-v` reverses line selection; it does not produce the complement of matched substrings.

```text
shell command text
    -> shell quoting / expansions / argument vector
    -> grep option parsing: BRE, ERE, fixed string or optional PCRE
    -> input bytes -> line boundaries -> locale-dependent interpretation
    -> pattern compilation -> match/no match for each subject
    -> output policy: whole line / matched part / count / filenames
    -> stdout, stderr, exit status
```

The shell does not compile the regex for grep. It constructs the argument vector; grep interprets the pattern. Compile errors can occur before input is searched. Search errors can occur after some lines have already been emitted. Neither a visible match nor a plausible count proves complete successful input processing.

Three concepts must remain distinct:

| Concept | Example | Meaning |
|---|---|---|
| Literal text | `req-12` | Characters match themselves in this context. |
| Regex | `req-[0-9]{2}` | Describes a set of strings with two digits. |
| Shell glob | `*.log` | Selects pathnames in shell expansion, not a text regex. |

In the rest of this lesson, use GNU `grep -E` (ERE) with `LC_ALL=C` for ASCII identifier contracts unless otherwise specified. Do not assume all data is ASCII; use a verified UTF-8 locale when the contract calls for Unicode text. The C locale changes interpretation, not file bytes.

### 3.1 A first trace

Pattern `req-[0-9]{2}` against `xreq-123`: the engine can start at the second character, match `req-`, match `1`, match `2`, and stop before `3`. Therefore an ordinary search succeeds. If the requirement is exactly a complete request identifier, the pattern needs `^req-[0-9]{2}$` or `grep -Ex -e 'req-[0-9]{2}'`. Both reject the leading `x` and trailing `3` in normal line-oriented ERE usage. An identifier that matches the shape may still be nonexistent, duplicated or unauthorized; validation of business semantics is separate.

## 4. Literals, metacharacters and position

A literal is a character interpreted as itself. Metacharacters are characters that express operations in a particular regex grammar; their meaning depends on position, escaping and dialect. In ERE, `.` is a wildcard for one matching character, `^` and `$` are position assertions in the usual anchor contexts, `[]` describes character alternatives, `()` groups, `|` separates alternatives and quantifiers modify the previous atom. A dot does not mean any number of characters. `.*` means zero or more matches of dot; it can match empty text.

| ERE pattern (shown as text) | Matches | Does not match |
|---|---|---|
| `a.b` with whole-line selection | `a.b`, `axb`, `a b` | `ab`, `axxb` |
| `a[.]b` with whole-line selection | `a.b` | `axb` |
| `^ERROR` | `ERROR request` | `prefix ERROR` |
| `ERROR$` | `prefix ERROR` | `ERROR request` |
| `^$` | an empty line | a line with a space |
| `^[[:blank:]]*$` | empty line, spaces and tabs | `a` |

Anchors consume no character. They constrain where matching can occur. With normal grep line processing, `^` tests start of line and `$` tests end of line; they do not assert beginning or end of the entire file. In a multi-line programming-language subject, anchor behavior depends on engine and flags. A Windows-style CR before LF remains part of the subject on GNU/Linux, so `^OK$` does not match bytes `4f 4b 0d 0a`. A file ending without LF can still be searched by GNU grep; it may supply a newline in selected output. Do not use the output as proof of original byte boundaries.

```text
Subject: | E R R O R   r e q - 1 |
         ^                       $
          <--- ERROR ---> (then remaining text)
```

An empty pattern selects every line that exists; an empty input file has no lines to select. An empty match has length zero, and GNU grep `-o` does not print it. Do not infer no-match solely from empty stdout.

## 5. Safe laboratory admission and reusable fixtures

Use an authorized Linux VM, native Linux, WSL2 guest-native filesystem or non-root container. Do not use `sudo`, real credentials, private logs, production paths, arbitrary downloads, broad filesystem scans or untrusted data. No GPU, cloud or paid API is needed. Use the existing installed GNU grep and Bash. If the selected environment differs, consult its local manuals and record the difference; do not install or modify system tools just for this lesson without authorization.

The following blocks are designed for one dedicated ordinary-user Bash subshell/session. Start it with `bash`, in an approved writable directory; run block 01 exactly once. Each subsequent block may be run in sequence. The fixture files are intentionally tiny (under 10 KiB in total); use a suggested ceiling of 1 MiB synthetic input, 10 seconds per search, and at least 10 MiB free scratch capacity. Check capacity with `df -h .` and `df -i .` before admission. Timeouts are a secondary guard, not a hard memory or output-size limit. Stop on any setup or assertion failure, diagnose the error, then start a fresh workspace. No unbounded regex stress test is required. Never substitute real data into these examples.

The helper `check_status` captures the status immediately after a command; it converts only a specifically expected status into a successful exercise assertion. It is not a generic way to suppress errors. The wrapper `g` bounds each grep invocation with GNU timeout. A normal status 124 from timeout signals a time limit, not a no-match result. Use stderr separately; these commands write only within the new private workspace.

### Guided block 01 — Create and verify private fixtures

Confirm ordinary-user identity before executing. All filenames are synthetic and controlled. The UTF-8 bytes and CRLF are deliberate, not accidental editor changes.

```bash
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
for tool in grep timeout mktemp mkdir chmod sha256sum wc od locale cmp diff sort cat; do
  command -v "$tool" >/dev/null || exit 1
done
case "$(grep --version)" in *'GNU grep'*) ;; *) printf '%s\n' 'GNU grep required' >&2; exit 1;; esac
umask 077
lab=$(mktemp -d ./regex06.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output || exit 1
export LC_ALL=C
set -o pipefail
# Do not enable errexit for exercises with intentional nonzero statuses.
set +e
g() { timeout -k 1s 10s grep "$@"; }
check_status() {
  local want=$1 actual
  shift
  "$@"
  actual=$?
  printf 'status=%s\n' "$actual"
  if [ "$actual" -ne "$want" ]; then printf 'Expected %s, got %s\n' "$want" "$actual" >&2; exit 1; fi
}
printf 'req-1\nreq-12\nxreq-12\nreq-123\nreq-00\nREQ-12\nreq-1a\n\n' > input/ids.txt || exit 1
printf 'a.b\naxb\na b\nab\naxxb\na+b\n' > input/dots.txt || exit 1
printf 'ERROR req-12 timeout\nINFO req-00 ok\nWARN req-01 retry\nprefix ERROR\nERROR\n' > input/log.txt || exit 1
printf 'a\naa\naaa\naaaa\nb\n\n' > input/repeats.txt || exit 1
printf 'color\ncolour\ncolouur\ncolr\n' > input/colors.txt || exit 1
printf 'ab\nabc\nabab\nababab\naab\nabb\n' > input/groups.txt || exit 1
printf 'abc-abc\nabc-def\nx-x\n123-123\nabc-ABC\n' > input/pairs.txt || exit 1
printf 'a\nab\n<one><two>\n' > input/choice.txt || exit 1
printf 'A\nZ\na\n9\n_\n \n\t\n\n\303\251\n' > input/classes.txt || exit 1
printf 'OK\r\nOK\nOK' > input/endings.txt || exit 1
printf 'id=01 token=SYNTHETIC123\nid=02 token=\nid=03 token="two words"\nid=04 token=SYNTHETIC456\n' > input/tokens.txt || exit 1
printf 'id,name\n1,"Doe, Jane"\n2,"Line\nbreak"\n' > input/quoted.csv || exit 1
printf 'ab\n' > input/example.txt || exit 1
sha256sum -- input/* > output/input.sha256 || exit 1
printf 'fixture_files=%s\n' "$(wc -l < output/input.sha256)"
```

Expected standard output (illustrative; compare with your actual execution):

```text
fixture_files=13
```

The manifest records the bytes of the 13 controlled input files. It is not a proof of semantic validity. Record the absolute workspace path privately (`pwd -P`), tool versions and the locale. The helper intentionally exits this dedicated Bash session on an unexpected status; never source the entire setup in a valuable interactive shell.

### Guided block 02 — Literals, wildcard and anchors

Predict which dot is an operator and which is literal, and which matches are constrained to the beginning or end.

```bash
check_status 0 g -Enx -e 'a.b' input/dots.txt
check_status 0 g -Enx -e 'a[.]b' input/dots.txt
check_status 0 g -En -e '^ERROR' input/log.txt
check_status 0 g -En -e 'ERROR$' input/log.txt
check_status 0 g -En -e '^$' input/ids.txt
check_status 0 g -Eo -e '^' input/ids.txt
```

Expected standard output (illustrative; compare with your actual execution):

```text
1:a.b
2:axb
3:a b
6:a+b
status=0
1:a.b
status=0
1:ERROR req-12 timeout
5:ERROR
status=0
4:prefix ERROR
5:ERROR
status=0
8:
status=0
status=0
```

The last search has empty stdout and status 0: the assertion matches a position, but `-o` emits no zero-length strings. Compare the two dot searches: the wildcard also matches the literal plus character, which is ordinary subject data. The first line has an actual dot, not a wildcard in the input.

## 6. Bracket expressions, character classes, negation and locale

A bracket expression normally selects one character from a set. The syntax `[abc]` means one of a, b or c, not the sequence `abc`. `[0-9]` denotes a range according to the applicable collation rules; use `LC_ALL=C` for a declared ASCII range. In more complex locales, range behavior may be surprising or implementation-dependent. POSIX bracket expressions can also express collating elements and equivalence classes; this lesson uses the simpler single-character forms. Do not use an ASCII range to validate all international names.

Negation with `[^abc]` selects one character not in that set. It is not an entire-string exclusion. `[^0-9]+` describes one or more nondigits under the chosen locale. With normal grep, no bracket expression spans the LF separator. A negated class can consume CR on a CRLF file. To reject a line containing any digit, use `grep -v -e '[0-9]'` on the declared ASCII input, or a whole-line `^[^0-9]*$` where empty lines are allowed. Decide the empty policy explicitly.

| Expression | Intent under suitable locale |
|---|---|
| `[abc]` | one of the three letters |
| `[^abc]` | one character not among them |
| `[A-Z]` | ASCII uppercase range in C locale |
| `[[:digit:]]` | digit class as defined by engine and locale |
| `[[:alpha:]]` | alphabetic class |
| `[[:alnum:]]` | alphabetic or digit class |
| `[[:upper:]]`, `[[:lower:]]` | upper/lowercase classes |
| `[[:blank:]]` | horizontal blank characters (space/tab in C) |
| `[[:space:]]` | whitespace (broader than blank; CR is included in C) |
| `[[:xdigit:]]` | hexadecimal digit class |
| `[[:punct:]]` | punctuation class |
| `[]-]` | closing bracket or hyphen (literal positions) |
| `[.]`, `[+]` | literal dot or plus |

The inner `[:digit:]` is class notation and needs outer brackets. `[digit]` instead means a single d, i, g or t. `[:digit:]` is not the correct complete POSIX bracket expression. Escape rules inside brackets are not identical to outside rules; to include a literal `]` put it first after `[` or `[^`, and to include `-` place it last (or first, as appropriate). Avoid relying on backslash escaping inside a POSIX bracket expression to mean the same thing as PCRE. Use `grep -F` for arbitrary literal strings.

Locale affects character decoding and classification. Under a UTF-8 locale, `.` can match a multibyte code point as one character; in the C locale the same bytes can be counted separately by byte-oriented matching. Regex engines differ in Unicode classification, and a code point is not necessarily one user-perceived grapheme. POSIX class names are not universal synonyms for PCRE `\d`, `\w` or `\s`. Verify the engine rather than assume shorthand is portable.

### Guided block 03 — Bracket expressions and negation

The ASCII portion of classes.txt includes a space and a tab on separate lines. Use `-c` for blanks to avoid ambiguous display.

```bash
check_status 0 g -Enx -e '[A-Z]' input/classes.txt
check_status 0 g -Enx -e '[[:digit:]]' input/classes.txt
check_status 0 g -Ec -e '^[[:blank:]]+$' input/classes.txt
check_status 1 g -Enx -e '[^0-9]+' input/ids.txt
check_status 0 g -En -e '^[^0-9]*$' input/ids.txt
```

Expected standard output (illustrative; compare with your actual execution):

```text
1:A
2:Z
status=0
4:9
status=0
2
status=0
status=1
8:
status=0
```

Every nonempty ID contains a digit, so the negated whole-line `+` expression matches none; `*` permits the empty line. This is a boundary condition, not a search error. In another corpus a negated single-character substring search would select almost any line containing a letter.

### Guided block 04 — UTF-8 locale and line endings

Locate an installed UTF-8 locale using status-aware discovery. If none is installed, the UTF-8 half is pending; do not silently change your system. The C-locale portion still runs.

```bash
check_status 0 g -En -e '^OK$' input/endings.txt
od -An -tx1 input/endings.txt
check_status 0 g -Ec -x -e '..' input/classes.txt
available=$(locale -a) || exit 1
utf=''
while IFS= read -r loc; do
  case "$loc" in C.utf8|C.UTF-8|C.UTF8|en_US.utf8|en_US.UTF-8) utf=$loc; break;; esac
done <<< "$available"
if [ -n "$utf" ]; then
  LC_ALL="$utf" g -Enx -e '[[:alpha:]]' input/classes.txt > output/alpha.txt || exit 1
  wc -l < output/alpha.txt
  LC_ALL="$utf" g -Ex -e '.' input/classes.txt > output/single.txt || exit 1
  wc -l < output/single.txt
else
  printf '%s\n' 'UTF-8 locale test pending'
fi
```

Expected standard output (illustrative; compare with your actual execution):

```text
2:OK
3:OK
status=0
 4f 4b 0d 0a 4f 4b 0a 4f 4b
1
status=0
4
8
```

Expected on the tested C.utf8 configuration; the whitespace in od output may differ. In C locale the two UTF-8 bytes for é match two dots. In C.utf8, é is alphabetic and one character; the other alphabetic lines are A, Z and a. Eight of nine class records consist of one character, including the space and tab. A locale with different classification must be recorded and checked against its actual contract. CRLF line 1 fails the exact OK match because CR remains; line 3 has no final LF but is selected. No normalization is performed.

## 7. Quantifiers: repetition of the preceding atom

A quantifier specifies how many times the atom immediately before it may occur. An atom can be a literal, wildcard, bracket expression or parenthesized subexpression. Concatenation means one atom follows another. Quantifiers have higher precedence than concatenation, which has higher precedence than alternation. Parentheses override the default structure.

| ERE syntax | Required occurrences |
|---|---|
| `a*` | zero or more a characters |
| `a+` | one or more |
| `a?` | zero or one |
| `a{3}` | exactly three |
| `a{2,4}` | two, three or four |
| `a{2,}` | at least two |
| `(ab){2}` | exactly two repetitions of the pair `ab` |

For `ab+`, only b is repeated, so `ab`, `abb`, `abbb` satisfy whole-line matching. `(ab)+` repeats the entire pair, so `ab`, `abab`, `ababab` satisfy it. For `colou?r`, the u is optional. `a*` can match an empty string at the start of a line even if no a exists; with `-x`, only an empty line or one entirely made of a qualifies. `a{2,4}` is not a guarantee of a maximum line length without a full-line constraint.

Use small explicit interval bounds. Large bounds may consume substantial resources, and different engines impose different limits. Avoid consecutive quantifiers such as `a**` or lazy syntax `a+?` in portable ERE. Some implementations interpret or reject them differently. In BRE, `*` is standard, grouping and intervals use backslashes, and the portable equivalent of ERE `a+` is `aa*` (or `a\{1,\}`); `a\+` and `a\?` are GNU-style extensions rather than portable POSIX BRE constructs.

### Guided block 05 — Quantifiers and optional components

Compare whole-line patterns so a longer invalid line cannot accidentally match a shorter substring.

```bash
check_status 0 g -Enx -e 'a*' input/repeats.txt
check_status 0 g -Enx -e 'a+' input/repeats.txt
check_status 0 g -Enx -e 'a{2,3}' input/repeats.txt
check_status 0 g -Enx -e 'colou?r' input/colors.txt
check_status 0 g -Enx -e 'ab+' input/groups.txt
check_status 0 g -Enx -e '(ab)+' input/groups.txt
```

Expected standard output (illustrative; compare with your actual execution):

```text
1:a
2:aa
3:aaa
4:aaaa
6:
status=0
1:a
2:aa
3:aaa
4:aaaa
status=0
2:aa
3:aaa
status=0
1:color
2:colour
status=0
1:ab
6:abb
status=0
1:ab
3:abab
4:ababab
status=0
```

Explain why line 6 of repeats is selected only by the star pattern. Explain why `a{2,3}` without `-x` would also select aaaa. For each expression draw boxes around the repeated atom before running a changed example.

## 8. Groups, alternation and precedence

Parentheses form a subexpression. Alternation means one branch or another. In ERE, `ERROR|WARN` matches either substring; `^(ERROR|WARN) ` requires either severity at the beginning followed by one literal space. Compare `^ERROR|WARN$`: this parses as `(^ERROR)` OR `(WARN$)`, not as `^(ERROR|WARN)$`. Anchors apply only to the branches where they occur. A pattern of alternatives can be expressed as separate `-e` arguments when they need not be embedded in a larger expression.

```text
^(ERROR|WARN) req-[0-9]{2}$
^            beginning assertion
 (ERROR|WARN)   one of two literal branches
             [space] req- literal prefix
                         [0-9]{2}   two ASCII digits (C locale)
                                  $ end assertion
```

A group is useful for precedence even when its captured value is not needed. For simple POSIX-style matching, an overall match is chosen at the earliest possible start, then the longest possible match starting there. This does not mean each group independently chooses the longest match regardless of the rest of the pattern. PCRE-style engines normally try branches in their written order, with backtracking when subsequent requirements fail. The selected match can differ even when both engines agree that a line matches.

A capturing group makes the matched text available to a mechanism that supports captures. Groups are numbered by opening parentheses from left to right (subject to dialect features). GNU grep does not directly print capture 1 merely because `-o` is used: it prints the whole nonempty match. Later sed and programming-language tools expose captures in replacements or APIs. A backreference in a pattern, such as `\1`, requires text matching the same captured substring rather than a fresh arbitrary match of the group's expression. Portable POSIX BRE supports numeric backreferences; GNU grep also supports them in ERE as an extension. Do not use ERE backreferences in code that must be portable to POSIX ERE or AWK.

### Guided block 06 — Alternation, anchoring and grouping

Compare correct and incorrect placement of anchors on a deliberately mixed log file.

```bash
check_status 0 g -En -e '^(ERROR|WARN) ' input/log.txt
check_status 0 g -En -e '^ERROR|WARN$' input/log.txt
check_status 0 g -En -e '^(ERROR|WARN)$' input/log.txt
check_status 0 g -Enx -e '(ab){2}' input/groups.txt
check_status 0 g -Eo -e 'a|ab' input/choice.txt
```

Expected standard output (illustrative; compare with your actual execution):

```text
1:ERROR req-12 timeout
3:WARN req-01 retry
status=0
1:ERROR req-12 timeout
5:ERROR
status=0
5:ERROR
status=0
3:abab
status=0
a
ab
status=0
```

The first query requires a severity plus a space; the second has mismatched anchor scope; the third requires only a severity as the whole line. The last ERE selects the longest earliest match ab on line 2, not just a because it was written first. To test both branches of the flawed anchor pattern independently, add a synthetic line ending in WARN as an independent variation.

### Guided block 07 — Capture groups and backreferences

Use only controlled ASCII text. The policy is equality of two hyphen-separated lowercase letter groups, not numeric pairs.

```bash
check_status 0 g -nx -e '\([a-z][a-z]*\)-\1' input/pairs.txt
check_status 0 g -Enx -e '([a-z]+)-\1' input/pairs.txt
check_status 0 g -Enx -e '([a-z]+)-([a-z]+)' input/pairs.txt
check_status 0 g -Eo -e '([a-z]+)-\1' input/pairs.txt
```

Expected standard output (illustrative; compare with your actual execution):

```text
1:abc-abc
3:x-x
status=0
1:abc-abc
3:x-x
status=0
1:abc-abc
2:abc-def
3:x-x
status=0
abc-abc
x-x
status=0
```

The BRE and GNU ERE equality patterns reject abc-def; independent groups accept it because they impose no equality constraint. A capture is not a new field automatically printed by grep. The last command outputs the whole matched pair. Case-sensitive equality is assumed; do not combine `-i` with identity checks unless the contract specifies that behavior.

## 9. Dialect compatibility: choose grammar before writing the pattern

BRE and ERE are syntax families, not performance guarantees. The following compares portable constructs with GNU-specific behavior in a C locale. PCRE is a separate family with additional operators; `grep -P` is optional and depends on build and library support. Do not assume a programming language's `re` module follows grep line framing or locale rules.

| Purpose | POSIX BRE | POSIX ERE |
|---|---|---|
| literal a | `a` | `a` |
| wildcard | `.` | `.` |
| zero or more | `a*` | `a*` |
| one or more | `aa*` | `a+` |
| zero or one | `a\{0,1\}` | `a?` |
| interval | `a\{2,3\}` | `a{2,3}` |
| group | `\(ab\)` | `(ab)` |
| alternatives | separate `-e` patterns where suitable | `a` or `b` via alternation |
| equality to group | `\(ab\)\1` | no portable backreference |
| literal plus | `+` | `[+]` |

GNU BRE offers escaped `\+`, `\?`, `\|` extensions. GNU grep ERE supports backreferences, unlike portable POSIX ERE. In BRE the unescaped characters `+`, `?`, `|`, `(` and `)` are ordinary in the usual contexts; they are operators in ERE. Portable BRE anchors have context-specific rules, so place them at clear boundaries. Avoid undefined escapes, empty alternatives, large intervals and engine-specific constructs unless documented and tested for the intended implementation.

| Tool | Default grammar / input subject | Key caution |
|---|---|---|
| `grep` | BRE, physical line | `-E` switches to ERE; `-F` disables regex. |
| GNU `grep -P` | PCRE2 when supported, ordinary grep line input | lazy quantifiers and lookaround are not portable ERE; Unicode behavior is flag/version-dependent. |
| `sed` | BRE, pattern space (normally line) | `-E` selects ERE; substitution replacement has separate syntax; pattern space may include multiple lines. |
| AWK | ERE, input records or string expressions | no portable pattern backreferences; dynamic string regex has an additional string-escape layer. |
| ripgrep (`rg`) | Rust regex by default, usually lines | Unicode-aware default; no lookaround or backreferences in default engine; optional PCRE2 mode if supported. |
| Python `re` (later) | programming-language regex, caller-defined string/bytes | string-literal escaping, flags and match/search/fullmatch API change semantics. |
| Bash pathname expansion | glob, path components | not a regex; `*` is a filename wildcard, not repetition of preceding atom. |
| Bash `[[ ... =~ ... ]]` | ERE-style matching | Bash-specific quoting semantics differ from grep arguments; use local Bash docs. |

The scope here is awareness of differences. Later lessons teach ripgrep, sed and AWK in detail; no Python knowledge is required. A portable baseline is an anchored ASCII ERE and explicit negative test cases. For arbitrary user-supplied literal search, prefer `grep -F -e "$needle" -- "$file"` with an authorized file and a validated single nonempty pattern. A pattern containing newline represents multiple patterns to grep even with `-F`; reject or handle such input explicitly. A leading dash is safe as the argument to `-e`, and GNU `--` terminates option parsing for filenames. Shell variables must still be quoted.

### Guided block 08 — BRE/ERE equivalence and shell escaping

These equivalent patterns should return the same lines under GNU grep. The final comparison shows glob expansion is an independent shell step.

```bash
check_status 0 g -nx -e 'req-[0-9]\{2\}' input/ids.txt
check_status 0 g -Enx -e 'req-[0-9]{2}' input/ids.txt
check_status 0 g -nx -e '\(ab\)\{2\}' input/groups.txt
check_status 0 g -Enx -e '(ab){2}' input/groups.txt
check_status 0 g -Fnx -e 'a+b' input/dots.txt
check_status 0 g -Enx -e 'a\+b' input/dots.txt
printf 'glob operand: %s\n' input/example*.txt
printf 'literal operand: %s\n' 'input/example*.txt'
```

Expected standard output (illustrative; compare with your actual execution):

```text
2:req-12
5:req-00
status=0
2:req-12
5:req-00
status=0
3:abab
status=0
3:abab
status=0
6:a+b
status=0
6:a+b
status=0
glob operand: input/example.txt
literal operand: input/example*.txt
```

Inside single quotes the backslash reaches grep unchanged; in ERE `\+` means literal plus. The first two commands match req-12 and req-00; the leading zero is significant text. The glob examples show the actual shell argument rather than a text match. In a POSIX-compatible shell an unmatched glob may remain literal; Bash options can change that behavior, so do not assume glob selection succeeded.

## 10. Escaping, pattern variables and two interpretation layers

When you type `grep -E -e 'a\.b' input/dots.txt`, Bash removes the surrounding single quotes and passes a four-character pattern: `a`, backslash, `.`, `b`. The regex engine interprets the backslash as escaping the metacharacter dot. It matches a three-character subject `a.b`. The quotes are shell syntax, not part of the regex. Using `a[.]b` expresses the same idea without a backslash. `grep -F -e 'a.b'` skips regex interpretation entirely.

Double quotes still permit variable expansion, command substitution and some backslash processing. If a pattern is stored in a variable, use `-e "$pattern"` to pass it as a single argument; variable contents are not recursively parsed as shell syntax. Do not use `eval`, generate shell code from input, or interpolate untrusted text into a regex that is intended to be literal. Single quotes cannot contain a literal single quote directly; use an appropriate shell quoting strategy or a validated pattern file. Learn the difference between escaping a regex character and escaping for the shell. No string interpolation method makes a malformed regex semantically safe.

An empty needle or a needle containing LF needs an explicit policy. Empty regex matches every existing line, and newline-separated patterns implement OR, not a multi-line literal match. Bash cannot store NUL in a normal variable. For binary data and arbitrary bytes, use suitable tools and a declared binary contract rather than this text workflow.

### 10.1 Greedy matching versus match selection

Greedy repetition generally tries to consume more characters while still permitting the remaining expression to match in common backtracking engines. POSIX whole-match selection instead prioritizes earliest start and longest possible match at that start. Do not explain all engines as if they implement the same backtracking algorithm. A pattern such as `<.*>` on `<one><two>` spans both bracketed fragments; `<[^>]*>` constrains the contents to characters other than the closing delimiter. In PCRE, `<.*?>` uses a lazy quantifier and normally chooses the shortest repetition that permits the remainder. This syntax is not portable ERE. Neither expression is a general HTML parser: nested tags, escaping, malformed markup and arbitrary grammar require different treatment.

### Guided block 09 — Longest matches, delimiter constraints and optional PCRE

First run the portable ERE examples. Probe optional PCRE with known matching input and only run PCRE examples if the probe succeeds. A missing capability is not a successful test.

```bash
check_status 0 g -Eo -e '<.*>' input/choice.txt
check_status 0 g -Eo -e '<[^>]*>' input/choice.txt
check_status 0 g -Eo -e 'a|ab' input/example.txt
if g -P -e '^ab$' input/example.txt >/dev/null 2> output/pcre-probe.err; then
  check_status 0 g -Po -e 'a|ab' input/example.txt
  check_status 0 g -Po -e '<.*?>' input/choice.txt
else
  rc=$?
  printf 'PCRE test pending; probe status=%s\n' "$rc"
fi
```

Expected standard output (illustrative; compare with your actual execution):

```text
<one><two>
status=0
<one>
<two>
status=0
ab
status=0
a
status=0
<one>
<two>
status=0
```

The result for `a|ab` is the clearest match-selection difference: GNU ERE returns ab; the normal PCRE matching mode tries a first and succeeds. The greedy delimiter pattern is too broad; the constrained pattern is easier to reason about than a lazy wildcard and is portable ERE. PCRE absence means record pending, not install packages blindly or substitute a non-equivalent command.

## 11. Design a pattern from a data contract, not from a single example

Define the grammar of a synthetic request ID: exactly lowercase ASCII `req-`, two ASCII digits (00–99, leading zero permitted), no leading/trailing content, one ID per LF-delimited record; empty line is invalid. Here syntax does not prove actual request existence or uniqueness. Use `LC_ALL=C` and the ERE `^req-[0-9]{2}$` or `-x` with the unanchored body. Start with known positives and negatives.

| Input | Expected | Reason |
|---|---|---|
| `req-12` | accept | prefix + exactly two digits |
| `req-00` | accept | leading zeros allowed |
| `req-1` | reject | too few digits |
| `xreq-12` | reject | leading content |
| `req-123` | reject | too many digits |
| `REQ-12` | reject | wrong case |
| `req-1a` | reject | nonnumeric component |
| empty | reject | required components absent |

Walk through each atom. There are 10 choices for digit one and 10 for digit two: 100 possible syntactic IDs. The corpus has eight records; two valid and six invalid. Thus accepted fraction = 2/8 = 25%, rejected fraction = 6/8 = 75%. This measures only this synthetic corpus, not production error rates. A different contract might permit only nonzero IDs or a wider range. Do not silently change it.

The practical procedure is define policy → build positive, negative, boundary, empty and malformed cases → predict output manually → execute → compare ordered results with an independently prepared oracle → inspect status and stderr → reconcile total = accepted + rejected → run new cases → record environment and limits. Separate tool failures from rule failures. An invalid regex or unreadable file can leave misleading partial output. Full validation must scan the declared input; never use quiet early exit to certify that all inputs were processed.

### Guided block 10 — Request-ID corpus and independent oracle

The manually prepared expected file represents the declared contract, not results copied from grep. Verify both selected and rejected records and inspect statuses before accepting counts.

```bash
printf 'req-12\nreq-00\n' > output/expected-valid.txt || exit 1
printf 'req-1\nxreq-12\nreq-123\nREQ-12\nreq-1a\n\n' > output/expected-invalid.txt || exit 1
pattern='^req-[0-9]{2}$'
g -E -e "$pattern" input/ids.txt > output/valid.txt || exit 1
g -Ev -e "$pattern" input/ids.txt > output/invalid.txt || exit 1
cmp -s output/expected-valid.txt output/valid.txt || exit 1
cmp -s output/expected-invalid.txt output/invalid.txt || exit 1
total=$(wc -l < input/ids.txt) || exit 1
accepted=$(wc -l < output/valid.txt) || exit 1
rejected=$(wc -l < output/invalid.txt) || exit 1
[ "$total" -eq "$((accepted+rejected))" ] || exit 1
printf 'total=%s accepted=%s rejected=%s\n' "$total" "$accepted" "$rejected"
check_status 0 g -Enx -e 'req-[0-9]{2}' input/ids.txt
```

Expected standard output (illustrative; compare with your actual execution):

```text
total=8 accepted=2 rejected=6
2:req-12
5:req-00
status=0
```

All lines in this fixture are LF-terminated, so wc -l is an appropriate record-count oracle for this specific contract. If there are zero valid or zero invalid records, grep returns 1 for that selection; an automated validator should explicitly accept the intended status 0 or 1 and separately verify any expected count. Here both sets are known nonempty. For a real pipeline validate encoding, framing, record length and domain rules before publication, rather than use this exercise verbatim.

### Guided block 11 — Negative tests, invalid patterns and partial results

Three distinct cases: valid expression with no matching input, invalid expression, and missing input. The last command deliberately produces a partial match before an error; it is a diagnostic exercise and nothing is published.

```bash
check_status 1 g -E -e '^req-99$' input/ids.txt
check_status 2 g -E -e '[' input/ids.txt 2> output/bad-pattern.err
check_status 2 g -E -e 'req' input/not-present.txt 2> output/missing.err
check_status 2 g -Eh -e '^req-12$' input/ids.txt input/not-present.txt 2> output/partial.err
[ -s output/bad-pattern.err ] && [ -s output/missing.err ] && [ -s output/partial.err ] || exit 1
printf '%s\n' 'diagnostic files nonempty'
```

Expected standard output (illustrative; compare with your actual execution):

```text
status=1
status=2
status=2
req-12
status=2
diagnostic files nonempty
```

Redirected stderr is kept in private diagnostic files. GNU grep status 2 identifies an error; portable grep specifies values greater than 1 for errors. A timeout or signal termination has a separate status from a completed grep. Quiet mode can report success even with some errors if it finds a match. In a full scan, preserve errors and do not publish any partial output. If composing a pipeline, reuse `pipefail` and capture `PIPESTATUS` immediately, but also check semantic correctness.

## 12. Practical uses and limitations: logs, controlled redaction and structured data

A format contract defines record boundaries and field grammar. A simple line-based synthetic log might allow a fixed severity followed by a request ID and an ASCII message separated by spaces. A regex can select candidate errors efficiently. A log count is not a count of unique failed requests; retries and multiple events per request complicate interpretation. Do not equate a temporal match or severity with root cause. Full log parsing belongs in SC09.

For redaction, use pattern matching to find only supported synthetic records. Example policy: `id=` plus two digits, one space, `token=` plus one or more uppercase ASCII letters or digits. The whole-line expression `^id=[0-9]{2} token=[A-Z0-9]+$` accepts only that grammar. It rejects missing values and quoted space-containing values. It does not discover every possible secret, handle escaped or multiline tokens, or prove that matched content is sensitive. Lab 02 and sed lesson 14 will perform controlled transformations and independently verify unchanged fields and absence of the synthetic token. A safe default for an unsupported format is quarantine or reject, not emit the original record as supposedly redacted. Use only synthetic data; do not put raw tokens into evidence logs.

CSV, JSON, JSONL and YAML have grammar beyond arbitrary substring matching. The same comma may be a delimiter or inside a quoted field; JSON strings can contain escapes; a newline can be inside a quoted CSV record. A regex may recognize a particular field under a strictly constrained format but is not a general structured-data parser. Use format-aware tools in SC08. Never use a line count or a match to claim the entire dataset is valid.

### Guided block 12 — Supported synthetic token grammar and parser counterexample

Print only line numbers for the synthetic-token candidates (not their contents), and verify the original data remains unchanged. Then examine the physical CSV newline count and a substring match.

```bash
g -En -e '^id=[0-9]{2} token=[A-Z0-9]+$' input/tokens.txt | g -Eo -e '^[0-9]+' > output/supported-lines.txt || exit 1
printf '1\n4\n' > output/expected-lines.txt || exit 1
cmp -s output/supported-lines.txt output/expected-lines.txt || exit 1
cat output/supported-lines.txt
check_status 0 g -E -c -e '^[0-9]+,' input/quoted.csv
wc -l < input/quoted.csv
```

Expected standard output (illustrative; compare with your actual execution):

```text
1
4
2
status=0
4
```

Token lines 1 and 4 fit the narrow grammar; 2 and 3 do not. The pipeline checks both stages under pipefail. This is candidate selection, not redaction. The CSV fixture has four physical lines including header and two logical data records, one with an embedded newline. A count of two lines beginning with a digit happens to equal the number of data records for this fixture, but the coincidence is not a parser guarantee. A quoted multiline field could itself begin with digits and a comma; the same filter would miscount.

## 13. How matching works internally and why resource costs differ

A regex engine interprets the grammar, builds an internal representation, and checks the subject against that representation. A simple conceptual finite-state model for `^ab[0-9]$` has states for start, consumed a, consumed b, consumed one digit and accepted at end. Unexpected character transitions reject the whole-line candidate. The diagram describes the language, not GNU grep's actual implementation data structures.

```text
start --a--> S1 --b--> S2 --ASCII digit--> S3 --end--> accept
  \________ any wrong transition or wrong boundary _______/ -> reject
```

Engines can compile ordinary regular patterns into automata or use optimized literal searches, or explore alternatives using backtracking. GNU grep has optimizations and may use a slower matching path for features such as backreferences. PCRE2's usual matcher may revisit earlier decisions when later parts fail. Rust regex avoids certain features such as backreferences/lookaround in exchange for bounded worst-case complexity for individual searches with respect to pattern and input lengths. None of these claims means constant memory, universal speed superiority, or guaranteed safety for arbitrary input lengths, patterns, flags and output volume.

The pattern `^(a+)+$` has nested ambiguous repetition; on a near match such as many a characters followed by b, a naive backtracking strategy may explore many partitions of the repeated a characters before failure. There are 2^(n-1) ways to partition n consecutive a characters into nonempty contiguous groups (choose cut/no-cut at each of n−1 gaps), but this is a conceptual count of candidate partitions, not a prediction of actual engine steps or timing. Optimizations and limits can change observed behavior. If the intention is simply one or more a characters, `^a+$` describes the same language without nested ambiguity. Do not run the dangerous pattern on large inputs to prove a performance claim.

Other risks include overlapping alternation, large intervals, unbounded repetition on giant records, Unicode class expansion, excessive match output, and reading an unlimited stream. Work with bounded trusted input, small records, explicit delimiter constraints, timeout and an environment that limits resources. Restrict user-supplied patterns or prefer literal search; fail closed on invalid or resource-limited regex evaluation. A timeout is not a memory, CPU quota or output-size limit; sandbox/resource controls belong to system policy. In later Python and service development, ReDoS (regular expression denial of service) matters when untrusted inputs are matched by vulnerable patterns in latency-sensitive endpoints.

### 13.1 Volume estimate and trade-offs

Suppose there are 50,000 records at an average of 80 bytes each, including LF. Raw input is approximately 4,000,000 bytes = 4 MB ≈ 3.815 MiB. Two full scans may process around 8 MB of input logically, although page cache and optimizations affect physical I/O. If 10% of records match, expect about 5,000 selected lines; if selected lines also average 80 bytes, their payload is about 400,000 bytes. Prefixes, escaping, output formatting, long records and buffering can increase consumption. These are assumptions, not measured performance. Literal search is usually easier to maintain for exact known text; ERE is useful for a compact family of alternatives; an actual parser is better for complex record semantics. Do not choose a regex engine merely from benchmark claims without equivalent inputs, patterns, output and correctness checks.

### Guided block 13 — Bounded equivalence check, cross-tool awareness and integrity

Verify a simplified safe pattern on short synthetic records; do not execute the nested ambiguous pattern. Optional cross-tool comparisons use installed tools only, and do not teach later lesson syntax as interchangeable.

```bash
check_status 0 g -Enx -e 'a+' input/repeats.txt
if command -v sed >/dev/null; then
  timeout -k 1s 10s sed -n -E '/^req-[0-9]{2}$/p' input/ids.txt > output/sed-valid.txt || exit 1
  cmp -s output/valid.txt output/sed-valid.txt || exit 1
  printf 'sed comparison passed\n'
else printf 'sed comparison pending\n'; fi
if command -v awk >/dev/null; then
  timeout -k 1s 10s awk '/^req-[0-9][0-9]$/' input/ids.txt > output/awk-valid.txt || exit 1
  cmp -s output/valid.txt output/awk-valid.txt || exit 1
  printf 'awk comparison passed\n'
else printf 'awk comparison pending\n'; fi
if command -v rg >/dev/null; then
  timeout -k 1s 10s rg --no-config --color never --no-heading -I -x 'req-[0-9]{2}' input/ids.txt > output/rg-valid.txt || exit 1
  cmp -s output/valid.txt output/rg-valid.txt || exit 1
  printf 'rg comparison passed\n'
else printf 'rg comparison pending\n'; fi
sha256sum -c output/input.sha256 > output/integrity.txt || exit 1
printf 'verified_inputs=%s\n' "$(wc -l < output/integrity.txt)"
```

Expected standard output (illustrative; compare with your actual execution):

```text
1:a
2:aa
3:aaa
4:aaaa
status=0
sed comparison passed
awk comparison passed
rg comparison passed
verified_inputs=13
```

Output assumes all three optional tools are installed and compatible. For AWK use two explicit digit expressions to avoid dependence on older interval implementations. The comparisons show equivalence on this corpus only, not equivalence of engines. The final SHA-256 check verifies the original input bytes against the manifest. Do not confuse byte integrity with proof of the grammar or semantics. Keep the workspace until evidence is reviewed.

## 14. Troubleshooting playbook

Start with the intended grammar and a tiny independent corpus. Do not make a regex broader merely to obtain some output.

| Symptom | Likely issue | Safe diagnostic and remedy |
|---|---|---|
| Too many selected lines | substring search rather than entire-line policy | compare `-x` against unanchored pattern; test extra prefix and suffix. |
| Literal dot matches any character | wildcard interpretation | use `[.]`, appropriate escaping, or `-F`. |
| Pattern unexpectedly expands to paths | unquoted shell glob | quote the pattern; inspect argument with `printf '%s\n' "$pattern"`. |
| `+` is literal instead of repetition | BRE versus ERE | use `-E` or portable BRE equivalent. |
| Expected alternation fails | wrong mode or anchor grouping | group alternatives and verify both branches. |
| Negation selects lines with digits | negated class matches nondigit substring | use whole-line rule or inverted line selection. |
| `*` accepts empty input records | zero repetitions allowed | choose `+` or bounded count if one is required. |
| Valid-looking CRLF line fails `$` | CR is part of the line | inspect bytes with `od`; normalize a copy only under an explicit contract in later SC07. |
| Unicode names behave unexpectedly | wrong locale/encoding/engine | verify encoding and installed locale; check positive/negative multibyte cases. |
| `-o` prints no match but status is 0 | zero-length match | inspect the pattern and status; do not equate empty output and no-match. |
| Captured text not separately printed | grep emits whole match | choose an appropriate capture-extraction or replacement tool later. |
| Pattern compiles in one tool but not another | dialect or string-literal escaping difference | verify exact utility, mode, options and version. |
| Count looks right after input error | partial output or hidden status | check all input paths, stderr and per-stage status; reject incomplete results. |
| Matching hangs or resource use rises | expensive expression, giant record, unbounded input or excessive output | stop safely, reduce input and pattern complexity, check limits; do not retry uncontrolled. |
| Redaction appears successful but may leak data | unsupported input grammar or incomplete pattern policy | reject unsupported records, use appropriate parsing, never claim comprehensive anonymization. |

Useful diagnostic order: authorization and file identity → version and locale → raw byte/line contract → shell argument preservation → regex dialect → positive and negative test → status and stderr → complete result reconciliation → documented limitations. Diagnose using synthetic reproductions instead of copying real logs.

## 15. Engineering applications and trade-offs

| Engineering context | Foundational use | Limit |
|---|---|---|
| Software engineering | search known source-code patterns and configuration keys | a parser/AST is needed for language syntax or semantic refactoring. |
| Data engineering | validate constrained ASCII record shapes, identify candidates for cleaning | use format-aware parsers, explicit schema and domain checks for structured records. |
| DevOps and SRE | select severity and request-id patterns in authorized logs | event counts do not establish unique incidents or causes. |
| ML/MLOps | check dataset identifier syntax and identify malformed examples | structural checks do not prove training suitability, bias or label quality. |
| GenAI and agent engineering | select known synthetic inference log events and recognize unsupported fields | regex is not a sufficient defense against prompt injection, not a policy engine, and does not prove model correctness. |
| Backend/AI infrastructure | classify bounded synthetic telemetry for debugging; choose low-overhead filters | guard against expensive untrusted regexes, excessive output, and incomplete scans; use a proper observability system later. |

Trade-offs: precision versus recall (strict patterns may reject legitimate variations; loose patterns may select invalid data), portability versus expressiveness (PCRE extensions can simplify a pattern but reduce portability), performance versus complexity (simple literal matches may avoid unnecessary regex work), maintainability (shorter is not always clearer), privacy versus debugging detail (report counts or authorized fields, not raw secrets), and reproducibility (pin versions and locale, record the corpus and intended contract). A reliable engineering workflow makes these assumptions visible.

## 16. Independent practical exercises (no complete solutions supplied)

Perform these tasks in a fresh private workspace or in new controlled fixture files under the existing sandbox, leaving all original inputs unchanged. For each task write the policy, positive/negative cases, predicted matches and statuses first. Then execute, compare with a manually written oracle, check input hashes and record the tool version, locale and limitations. Hints are not solutions.

1. **Exact ID shape:** design IDs with prefix `job-`, three ASCII digits, optionally followed by the literal suffix `-retry`. Include exactly one valid boundary case, a missing digit, excessive digits, uppercase prefix, extra suffix, empty line and leading whitespace. Explain whether leading zeros are allowed. Hint: group the entire optional suffix.
2. **Anchored alternatives:** select synthetic `WARN` or `ERROR` severities followed by one space and at least one nonempty message character. Add an `INFO` containing `ERROR` inside its message, a severity without message and a line ending in WARN. Predict how misplacing anchors changes output.
3. **Literal punctuation:** search for the exact strings `v1.2+`, `a[b]` and a leading-dash string, both as literal whole-line matches and as correctly escaped ERE. Compare results and explain the two interpretation layers. No dynamic code construction.
4. **Bracket policy:** validate an ASCII identifier containing one uppercase letter followed by two to four digits, rejecting CR, non-ASCII digits, underscore and empty values. Test under C and an installed UTF-8 locale, recording differences rather than assuming equality.
5. **Group repetition:** distinguish strings of repeated `xy` pairs from strings of x followed by repeated y. Provide at least five positives/negatives spanning both languages and explain the atom being repeated.
6. **Equality:** devise a portable BRE equality check on two lowercase word components separated by a colon; include mismatches, empty components, uppercase, numeric values and a longer nonmatching suffix. Compare with two independent groups. Explain why GNU ERE equivalence is not a portability proof.
7. **Greedy match diagnosis:** construct a tiny line containing three bracketed values. Compare a broad wildcard pattern with a delimiter-constrained pattern; optionally test PCRE lazy matching if available. Explain why none is a general parser.
8. **Empty, invalid and error:** demonstrate a valid no-match, a zero-width match with `-o`, a malformed expression and a missing file. Preserve stdout/stderr/status separately and write a clear decision rule.
9. **Synthetic redaction preflight:** define a small supported token-field grammar, design positives and negatives including missing, quoted and multiline-like values, and output only record identifiers/counts. Do not attempt to redact real records or claim privacy from the filter alone.
10. **Parser and volume:** design a CSV fixture containing a quoted comma and embedded newline. Manually derive record count and compare physical lines. Explain why regex and wc cannot certify the general format. Estimate storage for 25,000 records averaging 160 bytes including separators; explain what changes if output contains line-number prefixes.
11. **Resource reasoning:** explain why a nested ambiguous repetition can be expensive; propose a simpler expression for the same declared language and a bounded input contract. Do not benchmark a hazardous pattern. Show how a failed or timed-out search is distinguished from an empty valid result.
12. **Transfer exercise:** implement the same narrow ASCII pattern with GNU grep ERE and one admitted alternate tool (`sed`, AWK or `rg`) on a fresh corpus. Compare exact selected records and explain differences in input framing, grammar and output. If no alternate tool is available, mark execution pending.

## 17. Technical reasoning questions (attempt first)

1. What is a subject, pattern, regex engine and output policy? Which component interprets shell quotes?
2. Why does `a.b` match `axb` while `a[.]b` does not? Does dot match an arbitrary number of characters?
3. Why can `req-[0-9]{2}` select `xreq-123`? How does a whole-line constraint change that?
4. What does `^$` select? Why does a file with zero bytes differ from a file containing one LF?
5. Explain the difference between `[^0-9]` and inverted selection of lines containing a digit.
6. Explain the difference between `[[:digit:]]` and `[digit]`. Why pin C locale for ASCII identifiers?
7. Explain why `ab+` and `(ab)+` describe different languages.
8. How does `*` differ from `+`, `?`, `{m}`, `{m,n}` and `{m,}`?
9. Which branches are anchored in `^ERROR|WARN$`? What does grouping change?
10. Why does GNU ERE `a|ab` select ab on subject ab while PCRE normally selects a?
11. What is a capture group? How does a backreference differ from repeating a group's expression? What does grep `-o` emit?
12. Which BRE constructs are portable and which escaped operators are GNU extensions? Why is ERE `\1` nonportable?
13. What are the differences between shell globbing, grep ERE, AWK ERE and default ripgrep regex?
14. Why can a CRLF record fail a whole-line match? Why is changing `LC_ALL` not encoding conversion?
15. Why can `-o` produce empty output with status 0? Why can a nonempty output still be incomplete?
16. Why is validating a shape not the same as validating an entity or complete structured dataset?
17. Explain the 2^(n−1) conceptual partition count and why it is not a measured regex runtime.
18. Under what conditions is `grep -F` a better choice than regex for external search input? What must you do about empty or newline-containing patterns?

## 18. Evidence, mastery gate, cleanup and next lesson

Use the following evidence template for each practical exercise:

```text
Task ID / stated data contract:
Authorized workspace and tool versions:
Locale / encoding / record framing:
Input hash and record count:
Expected matching and nonmatching corpus:
Exact command and pattern mode:
Observed stdout (sanitized) / stderr / status:
Independent oracle and comparison result:
Failure test and intended behavior:
Count reconciliation / arithmetic if relevant:
Limitations / remediation / rerun:
```

Suggested file-level gate (not an existing numerical curriculum score): demonstrate all required foundational constructs without AI assistance, independently solve exercises 1–9 and 11, complete the parser/volume and cross-tool tasks or document a blocked optional environment, explain the reasoning questions, and pass all applicable correctness and safety checks. Mandatory safety gates: authorized non-root workspace, immutable inputs, no real sensitive records, bounded workload, explicit error handling, positive and negative tests, no claim that shape matching proves semantic correctness or anonymization. Incorrect interpretation of no-match/error, unsafe input handling, or missing independent evidence blocks mastery regardless of the number of correct answers. If a gap remains, revisit the relevant section and retest on a changed corpus. Record theory completion separately from practical completion; optional missing capability is not verified live mastery.

Do not paste entire environment variables, real logs or credential-like content into shared reports. Retain only sanitized evidence. When finished, leave the dedicated lab shell (`exit`), then inspect the exact workspace path that you recorded. Delete only the known private disposable workspace through the stage-overview cleanup procedure after evidence is saved and authorization confirmed; do not run broad recursive deletion commands or delete the parent directory. If a command fails, retain input and diagnostics; rerun in a fresh private directory rather than overwrite important output. No production changes or rollback of real files are part of the lesson.

**Consolidation:** a regex describes a matchable language under an engine's grammar and input boundaries. Good engineering requires a precise contract, appropriate mode, explicit locale, rigorous positive/negative tests, independent oracles and safe resource/error handling. Use a real parser when format semantics require one. Use literal matching when no pattern language is needed.

**Next scheduled lesson:** [07-ripgrep-rg-and-fast-source-code-search.md](07-ripgrep-rg-and-fast-source-code-search.md). Study it only after completing the applicable file-06 mastery gate. The next lesson will deepen source-code search, ignore rules, scope and performance; those are intentionally not retaught here.
