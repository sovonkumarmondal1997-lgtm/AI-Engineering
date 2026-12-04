# 04 — `grep`: Pattern Search, Case, Inversion, and Line Numbers

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC02-Search-Pattern-Matching-and-Regular-Expressions/`  
**Lesson:** 04/39; scheduled file 04/59  
**Level:** Beginner → intermediate engineering reasoning  
**Suggested study time:** 2–3 hours, including independent exercises; progress by mastery.  
**Environment:** Authorized ordinary-user Linux/Bash workspace with GNU grep; no network, privileged access or paid services needed.

## 1. Purpose, motivation and learning outcomes

Imagine receiving a 100 MB application log. You need to locate lines containing errors, learn where they occur, and distinguish the absence of error lines from a failed search. Printing the complete file is inefficient and may expose unrelated confidential data. A text search is the appropriate first step if the log is known to have one event per physical line and the severity is represented by a declared field.

`grep` is a command-line text-selection utility: it tests input lines against one or more patterns and selects lines according to that test. It does not execute matching text, edit the source, or understand the business meaning of records. Its value is that it connects raw file inspection to evidence-driven investigation. The name derives from the historical editor command `g/re/p` (global regular-expression search and print).

By the end of this lesson, you should be able to:

- Choose an authorized set of input files, inspect their format and define a match criterion before searching.
- Construct a quoted grep command for a file, multiple files or standard input.
- Explain the difference between a pattern, matching substring, selected line, occurrence and logical record.
- Use case-sensitive and case-insensitive matching, inversion, whole-line matching, line numbers, selected-line counts, matching filenames and surrounding context.
- Interpret output prefixes, zero counts, diagnostics and exit statuses without confusing no match with a failure.
- Independently predict and reconcile results using a known input and negative tests.
- Handle empty input, incomplete final lines, locale differences, misleading substrings, and partial output safely.
- Decide when to defer to a literal search, a structured-data parser, or later regex and recursive-search lessons rather than forcing grep to solve every problem.

The next lesson expands fixed-string, extended-regex and recursive search. This lesson deliberately does not teach directory recursion, advanced regex construction, ripgrep, redaction, structured parsers or production observability.

## 2. Prerequisites and learning sequence

| Prior learning | What you must reuse | Entry check |
|---|---|---|
| Stage 0 number systems and file representation | Bytes, encodings, LF and CRLF | Explain why a CR byte may remain in a Linux line. |
| Stage 1 module 01: command syntax and shell quoting | Arguments, options, single/double quotes, redirection, exit status | Predict arguments in `grep -e 'two words' file.txt`. |
| Stage 1 module 02: filesystem search and permissions | Relative paths, readable files, authorized scope | Identify two permitted input files without broad traversal. |
| [Lesson 01](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Text/binary distinction, locale, record boundaries | Distinguish byte interpretation from file encoding. |
| [Lesson 02](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Newline and record-count distinction | Predict newline count for `A\nB`. |
| [Lesson 03](../SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md) | Bounded previews, stdin, early pipe closure | Explain why a preview cannot certify the entire input. |

If an entry check fails, revisit that topic before the guided work. The preceding lessons are references, not proof you have mastered them. Recommended method: predict → run → observe stdout, stderr and status → compare to an independent expected result → vary one input → explain the difference. Do not memorize option strings without reasoning about their effect.

## 3. The selection model

A pattern is a rule used to test text. The simplest useful pattern is an ordinary ASCII word such as `ERROR`. In default grep mode the pattern is a basic regular expression (BRE). Ordinary letters behave literally, but punctuation may be special; the string `a.b` is not automatically a literal search. Shell quoting preserves an argument; it does not disable regex syntax. Lesson 05 covers `-F` for literal strings and `-E` for extended regular expressions; lesson 06 develops the regex rules.

With ordinary Linux newline-delimited text, grep treats each input line separately. The trailing LF is a separator, not part of the candidate text tested by the ordinary line matcher. A successful substring match anywhere in a line is sufficient by default. It does not require the complete line to equal the pattern, does not automatically test whole words, and does not search across ordinary LF record boundaries. GNU grep processes a final unterminated line as if it ended with a newline for this purpose. POSIX text-file guarantees are narrower: do not assume every implementation must behave identically for non-text input.

```text
shell parses command into arguments
          |
          v
      grep process <--- pattern(s), options, locale
          |
 file(s) or stdin --> buffered bytes --> line boundaries --> match test
                                                             |
                                          optional inversion (-v)
                                                             |
                                             selected / not selected
                                                             |
                              output mode: lines, count, filenames, quiet
                                                             |
                                        stdout        stderr diagnostics
                                             \         /
                                             exit status
```

The diagram is a conceptual model, not a promise that grep loads one line at a time with an exact fixed buffer size. Actual implementations can use optimized matching algorithms, buffering, fast literal prefilters and early exits. GNU grep can use different algorithms depending on pattern syntax and locale. There is no universal guarantee of constant memory, a fixed read size, or a single matching algorithm. Extremely long lines or complicated patterns may increase resource use. Do not depend on internal read-ahead boundaries to coordinate processes.

### 3.1 Match versus selected line versus record

Consider these four lines:

```text
ERROR ERROR retry
INFO okay
error timeout
NOERROR marker
```

For the case-sensitive pattern `ERROR`, line 1 is selected despite having two occurrences; line 4 is selected because it contains the substring. Line 3 is not selected because case differs. There are two selected lines and three non-overlapping literal occurrences, not three selected lines. With `-i`, line 3 joins the selection. With `-v`, lines not satisfying the match rule are selected. These are properties of textual matching only. Nothing here establishes how many requests failed: line 4 is not necessarily an error, and repeated messages can belong to one request.

A **logical record** is defined by the format. A quoted CSV field may contain a newline; a stack trace can cover several lines; one JSON document can contain many values. Grep normally selects physical lines, not parsed records. The file-format contract determines whether selected-line counts mean anything more.

### 3.2 Predicates and truth table

For a line `L`, let M(L) be true if any supplied pattern matches it. Default selection is M(L); inversion is NOT M(L). Multiple `-e` arguments represent alternatives, not a required conjunction.

| Pattern A matches | Pattern B matches | `-e A -e B` | `-v -e A -e B` |
|---|---|---|---|
| No | No | Not selected | Selected |
| No | Yes | Selected | Not selected |
| Yes | No | Selected | Not selected |
| Yes | Yes | Selected once | Not selected |

An ordinary empty regex matches every input line, including empty lines. An empty input stream contains no lines to select. Therefore an empty pattern and an empty file are different cases. If a user intends a nonempty literal query, explicitly validate it; do not run a blank query over a large dataset.

## 4. Syntax, options and command arguments

```text
grep [OPTIONS] PATTERN [FILE ...]
grep [OPTIONS] -e PATTERN [-e PATTERN ...] [FILE ...]
grep [OPTIONS] -f PATTERN_FILE [FILE ...]
```

Square brackets in syntax descriptions denote optional elements, not text to type. The first command word resolves to a utility through the shell; options configure behavior, patterns are interpreted by grep, and file operands identify inputs. Without a file operand, a normal nonrecursive grep reads stdin. GNU grep accepts `-` as an explicit stdin operand. Use an explicit path such as `./-notes.txt` for a file whose name starts with a dash; the special operand `-` still denotes stdin even after `--`.

| Option | Meaning | Typical use / caveat |
|---|---|---|
| `-e PATTERN` | Supply a pattern explicitly | Protects a leading dash in a pattern; repeat for alternatives. |
| `-f FILE` | Read newline-separated patterns from a file | Review trusted pattern list; blank line selects every line. GNU empty file gives no patterns. |
| `-i` | Ignore case distinctions | Locale-dependent; not Unicode normalization or fuzzy search. |
| `-v` | Select nonmatching lines | NOT of the combined pattern test. |
| `-n` | Prefix output with 1-based input line numbers | Numbers restart for each file. |
| `-c` | Count selected lines per input | Not occurrence count; `-v -c` counts nonmatches. |
| `-l` | List names of files with a selected line | Lowercase L; presence only, may stop scanning each file early. |
| `-x` | Require the whole line to satisfy the pattern | Excludes terminating LF; CR or trailing spaces can prevent a match. |
| `-q` | Suppress ordinary stdout and test existence | Can terminate early and mask errors when a match is found. |
| `-s` | Suppress certain missing/unreadable file diagnostics | Does not make failed input valid. Avoid in diagnostic workflows. |
| `-H`, `-h` | Force or suppress filename prefixes | GNU/common extensions; not both POSIX guarantees. |
| `-A N`, `-B N`, `-C N` | Show N lines after, before, or on both sides | GNU/common extensions; context is not an additional match. |
| `-m N` | Stop after N selected lines per file | GNU/common extension; incomplete search by design. |
| `-o` | Print nonempty matching portions separately | GNU/common extension; distinguish occurrences from selected lines. |
| `-w` | Require a match bounded by non-word characters or line edges | GNU/common extension; word constituents include letters, digits and underscore; not a field parser. |
| `--color=never` | Disable GNU output highlighting | Useful for reproducible machine-readable outputs. |
| `-F`, `-E` | Fixed strings / extended regex | Preview only; full coverage next lesson. |

Short options that take no argument can often be combined (`-in` = `-i -n`). Prefer readable separate options in scripts. Do not combine conflicting output modes such as `-c`, `-l`, `-q` just to see what happens; POSIX describes them as alternatives. GNU may define extra combinations, but portability and interpretation suffer. GNU long options need version verification.

### 4.1 Shell quoting is not regex quoting

`grep -e 'two words' input/log.txt` passes one pattern argument. Without quoting, the shell splits words and may interpret a later token as a filename. Single quotes preserve literal shell characters including `$`, `*` and spaces; double quotes permit parameter expansion but protect the expanded value from ordinary word splitting and pathname expansion. Use `grep -e "$pattern" "$file"` for a trusted regex supplied by a variable. Use `grep -F -e "$query" "$file"` for literal text after validating the query is nonempty and does not contain LF if a single pattern is required. Even with `-F`, LF in a pattern argument separates patterns. Do not use `eval`, unquoted variables, or assemble executable shell code from data. Protect paths with `./` or GNU `--` where supported. A pattern starting with `-` must be consumed as a pattern, for example `grep -e '-flag' ./input/options.txt`.

### 4.2 Case and locale

By default `ERROR` differs from `error`. `-i` makes case-insensitive comparisons according to locale and matcher behavior. It does not erase accents, merge composed and decomposed Unicode forms, or necessarily implement every multi-character case mapping. `LC_ALL=C` yields a reproducible ASCII-oriented lab; use an installed UTF-8 locale for Unicode text when needed. Check `locale -a` and record the locale used. `LC_ALL` overrides category-specific choices; `LC_CTYPE` affects character interpretation, and `LC_COLLATE` can affect regex collation. Do not change the entire system locale for a search. A wrong locale can change classification or cause data to be treated as binary. A locale is not a conversion of the file's bytes.

## 5. Practical admission and fixture preparation

Use an authorized, private, guest-native filesystem directory in a Linux VM, native Linux, WSL 2 or an unprivileged container. Do not use real source repositories, production logs, personal data, shared host mounts or unknown binaries. No `sudo`, installation or broad scan is required. Ensure GNU grep, Bash, `id`, `df`, `head`, `mkdir`, `mktemp`, `printf`, `cat`, `wc`, `od`, `sha256sum` and `locale` are available. Read local `grep --help` and `man grep` if installed. If GNU-specific options are absent, study the documented examples and mark the corresponding live exercise pending, rather than forcing installation. Use a dedicated Bash session (not an existing important shell) without inherited `errexit`; a failed admission exits only that session. Work with the small supplied fixtures; initial data < 1 MiB, scratch allowance 10 MiB and practical command time budget 10 seconds. The allowance is a planning limit, not kernel-enforced quota. No long-running stream is used. Verify free storage with `df -h .` and use only a private parent directory. If the environment is untrusted, stop.

**Guided block 01 — environment and synthetic fixtures.** Run in an approved writable directory as an ordinary user. The setup creates a new workspace; subsequent blocks run from its root in the same Bash session. Do not re-run setup in an existing fixture workspace. The `printf` escapes intentionally define exact newlines and byte sequences.

```bash
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
for tool in grep id df head mktemp mkdir printf cat wc od sha256sum locale; do
    command -v "$tool" >/dev/null || exit 1
done
umask 077
lab=$(mktemp -d ./grep-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir -p input output || exit 1
export LC_ALL=C
set -o pipefail
grep --version | head -n 1 || exit 1
printf '%s\n' 'INFO req-1 ok' 'ERROR req-2 rate' 'ERROR req-3 timeout' > input/log.txt || exit 1
printf '%s\n' 'INFO req-4 ok' 'error req-5 retry' 'NOERROR marker' 'ERROR ERROR req-6' 'WARN req-7 slow' > input/second.log || exit 1
printf '%s\n' 'TODO improve checks' 'done' 'TODO TODO test' > 'input/source notes.txt' || exit 1
printf '%s\n' 'mode=demo' 'debug=false' 'debugger=true' '# debug=true' > input/config.txt || exit 1
printf '%s\n' 'ERROR' 'INFO' '' 'ERROR ' 'NOERROR' > input/exact.txt || exit 1
printf 'ERROR\r\nERROR\n' > input/crlf.txt || exit 1
printf 'INFO\nERROR' > input/no-final-lf.txt || exit 1
printf '%s\n' '-flag' 'normal' > input/options.txt || exit 1
printf '%s\n' 'INFO' 'ERROR' 'DEBUG' 'WARN' 'INFO' 'INFO' 'ERROR' 'INFO' > input/context.txt || exit 1
printf '%s\n' 'ERROR' 'WARN' > input/patterns.txt || exit 1
: > input/empty.txt || exit 1
printf '\303\211\n\303\251\n' > input/unicode.txt || exit 1
printf '%s\n' 'id,note' '1,"first' 'ERROR in note"' '2,ok' > input/quoted.csv || exit 1
printf '%s\n' '{"level":"INFO","message":"ERROR is mentioned"}' '{"level":"ERROR","message":"rate"}' > input/events.jsonl || exit 1
sha256sum input/* > output/input.sha256 || exit 1
printf '%s\n' 'fixtures ready'
```

Expected output: first line identifies your installed GNU grep version (variable); second line is `fixtures ready`. Inspect `pwd -P` to confirm the private location. Keep input files immutable; the checksum list records bytes of known synthetic files only. The glob in this setup expands the 14 known fixture filenames within a newly created private directory and does not split a space-containing pathname. Do not generalize glob use to untrusted data or a directory containing unknown files. Never redirect output to its own input; shell redirection can truncate a source before grep starts. If any setup step fails, stop and create a new workspace after diagnosis. The intended exit status of successful blocks is zero unless an exercise explicitly tests another status. Commands are for Bash; do not paste independent exercises' solutions from AI.

## 6. Guided search progression — single-file and multiple-file selection

**Guided block 02 — baseline matching and line numbers.** Predict the selected lines before running. The first command follows the roadmap's `grep -in -e 'error' input/log.txt` demonstration.

```bash
grep -in -e 'error' input/log.txt
grep -n -e 'ERROR' input/log.txt input/second.log
grep -n -e 'TODO' 'input/source notes.txt'
```

Expected stdout:

```text
2:ERROR req-2 rate
3:ERROR req-3 timeout
input/log.txt:2:ERROR req-2 rate
input/log.txt:3:ERROR req-3 timeout
input/second.log:3:NOERROR marker
input/second.log:4:ERROR ERROR req-6
1:TODO improve checks
3:TODO TODO test
```

Interpretation: the first command uses case-insensitive matching and prefixes original line numbers. Multiple files produce path prefixes by default, with line numbering restarted for each file. The single source path needs quoting. The repeated TODO in line 3 is output once. `NOERROR` is a substring hit, not a severity field match. None of these commands changes source data.

**Guided block 03 — case, inversion and complements.** Search `second.log`, which has a lowercase error, a misleading substring and a repeated occurrence.

```bash
grep -n -e 'ERROR' input/second.log
grep -in -e 'ERROR' input/second.log
grep -inv -e 'ERROR' input/second.log
grep -ic -e 'ERROR' input/second.log
grep -ivc -e 'ERROR' input/second.log
wc -l < input/second.log
```

Expected stdout:

```text
3:NOERROR marker
4:ERROR ERROR req-6
2:error req-5 retry
3:NOERROR marker
4:ERROR ERROR req-6
1:INFO req-4 ok
5:WARN req-7 slow
3
2
5
```

The case-sensitive count is 2; ignoring case raises it to 3. The inverted case-insensitive selection yields 2 lines. Reconciliation: 3 selected + 2 complementary lines = 5 physical lines. This holds here because the declared ASCII fixture is complete, LF-terminated, immutable and read successfully in both passes under the same matching policy. With a final unterminated line, compare to an independently defined line count instead of `wc -l`. In real logs, a file may change between passes: capture a stable authorized snapshot before making reconciliation claims.

**Guided block 04 — whole line, whole word and field-like matching.**

```bash
grep -n -e 'ERROR' input/exact.txt
grep -nx -e 'ERROR' input/exact.txt
grep -nw -e 'ERROR' input/second.log
grep -n -e '^ERROR ' input/second.log
grep -n -e '^debug=' input/config.txt
```

Expected stdout:

```text
1:ERROR
4:ERROR 
5:NOERROR
1:ERROR
4:ERROR ERROR req-6
4:ERROR ERROR req-6
2:debug=false
```

The fourth physical line of `exact.txt` ends with a space, preserved in output. `-x` excludes it. `-w` excludes `NOERROR`, but it does not enforce a severity field; a message can contain the word ERROR. The basic anchor `^` requires the start of a line; the following literal space enforces the particular ASCII separator in the fixture. In the configuration example, `^debug=` excludes `debugger=` and a comment line. This is not a complete configuration parser: whitespace, escapes, duplicate keys, continuation lines and comments may have different semantics. The anchor is a preview of lesson 06, not a comprehensive regex lesson. Never claim a line-oriented match proves a setting is effective.

## 7. Guided output controls — counts, filenames and context

**Guided block 05 — counting selected lines, not occurrences.**

```bash
grep -c -e 'TODO' 'input/source notes.txt'
grep -o -e 'TODO' 'input/source notes.txt'
grep -o -e 'TODO' 'input/source notes.txt' | wc -l
grep -c -e 'ERROR' input/log.txt input/second.log
grep -l -e 'ERROR' input/log.txt input/second.log input/config.txt
```

Expected stdout:

```text
2
TODO
TODO
TODO
3
input/log.txt:2
input/second.log:2
input/log.txt
input/second.log
```

Two lines contain TODO, but three nonempty matching substrings are emitted by GNU `-o`. For this nonempty literal ASCII pattern the occurrence count is 3. Do not generalize `-o | wc -l` to overlapping matches, empty regex matches, or structured records; handle pipeline statuses and avoid unbounded output. `-c` returns per-file counts, not a grand total. `-l` lists each matching file once and may stop at the first selected line per file: it does not certify the remainder. Lowercase `-l` is not digit `1`. An ordinary newline-delimited filename list is ambiguous for filenames containing LF; for machine processing use an explicit safe inventory and learn NUL delimiters in lessons 18–19 (GNU `-lZ` is an option, not used here).

**Guided block 06 — context and output prefixes.**

```bash
grep -n -A 1 -e 'ERROR' input/context.txt
grep -n -B 1 -e 'ERROR' input/context.txt
grep -n -C 1 -e 'ERROR' input/context.txt
grep -Hn -e 'ERROR' input/log.txt
grep -hn -e 'ERROR' input/log.txt input/second.log
```

Expected stdout:

```text
2:ERROR
3-DEBUG
--
7:ERROR
8-INFO
1-INFO
2:ERROR
--
6-INFO
7:ERROR
1-INFO
2:ERROR
3-DEBUG
--
6-INFO
7:ERROR
8-INFO
input/log.txt:2:ERROR req-2 rate
input/log.txt:3:ERROR req-3 timeout
2:ERROR req-2 rate
3:ERROR req-3 timeout
3:NOERROR marker
4:ERROR ERROR req-6
```

GNU grep separates matching lines (colon prefix) from context lines (hyphen prefix) and disjoint context groups (`--`). Overlapping context ranges are merged so a given input line is not printed twice merely because context overlaps. Context is useful for incident investigation but may expose adjacent sensitive lines and makes the output unsuitable as a raw data stream. It can exceed the number of matching lines: `-C 1` above emits six data lines and a separator although only two lines match. Never use a context-rendered report as an occurrence count. `-h` removes source identity, which can make two line numbers ambiguous across files. `-H` retains it even for a single file. Avoid parsing arbitrary paths or log values by naively splitting on colons.

## 8. Guided input and argument handling

**Guided block 07 — stdin, quoted patterns and multiple alternatives.**

```bash
printf '%s\n' 'INFO ok' 'ERROR rate' 'WARN slow' | grep -n -e 'ERROR'
grep -n -e 'ERROR' < input/log.txt
grep -n -e 'ERROR' -e 'WARN' input/second.log
grep -n -f input/patterns.txt input/second.log
grep -n -e 'TODO improve' 'input/source notes.txt'
grep -n -e '-flag' input/options.txt
```

Expected stdout:

```text
2:ERROR rate
2:ERROR req-2 rate
3:ERROR req-3 timeout
3:NOERROR marker
4:ERROR ERROR req-6
5:WARN req-7 slow
3:NOERROR marker
4:ERROR ERROR req-6
5:WARN req-7 slow
1:TODO improve checks
1:-flag
```

The pipe passes bytes from a producer; the redirection opens a file as grep's stdin. When grep sees stdin, line numbers refer to the incoming stream, not necessarily to the original file before upstream transformations. `-e ERROR -e WARN` means either pattern. `-f` reads both patterns from a known pattern file. For a conjunction of two predicates, you can apply a second filter to the first filter's raw selected lines, but its statuses and provenance need care. Do not run an unrestricted pipeline or background log follower here. If a producer never sends EOF, a full search may not terminate; use a finite source and authorized time/resource boundaries. A successful downstream filter cannot prove upstream completion.

**Guided block 08 — literal data, empty pattern and line endings.**

```bash
grep -n -e '' input/exact.txt
grep -n -e '^$' input/exact.txt
grep -nx -e 'ERROR' input/crlf.txt
grep -n -e 'ERROR' input/no-final-lf.txt
wc -l < input/no-final-lf.txt
printf '%s\n' 'a.b' 'axb' | grep -F -n -e 'a.b'
```

Expected stdout:

```text
1:ERROR
2:INFO
3:
4:ERROR 
5:NOERROR
3:
2:ERROR
2:ERROR
1
1:a.b
```

The empty regex selects all five lines; `^$` selects only the empty line. Linux GNU grep does not discard the CR before LF in this fixture, so only line 2 exactly equals `ERROR`. The final unterminated line is still searched by GNU grep, but `wc -l` counts only one LF. `-F` treats `.` as literal, illustrating why shell quotes alone cannot guarantee literal matching. The details of fixed-string modes are deferred to lesson 05. Do not normalize line endings or modify input just to make an example match; inspect bytes with `od -An -tx1 input/crlf.txt` first, choose a declared input contract and study normalization in lesson 25.

**Guided block 09 — locale-dependent Unicode case behavior.** This is a controlled Linux example, not a claim that all locales are identical. The fixture consists of UTF-8 uppercase É and lowercase é on separate lines. `LC_ALL=C` is deliberately byte-oriented. Select an installed UTF-8 locale if available. `C.utf8` and `C.UTF-8` naming varies; the test uses the name detected from `locale -a`.

```bash
od -An -tx1 input/unicode.txt
LC_ALL=C grep -in -e $'\303\211' input/unicode.txt
locale -a > output/locales.txt || exit 1
if utf8_locale=$(grep -i -m 1 -e '^C\.utf8$' -e '^C\.UTF-8$' output/locales.txt); then
    LC_ALL="$utf8_locale" grep -in -e $'\303\211' input/unicode.txt
else
    rc=$?
    if [ "$rc" -ne 1 ]; then printf '%s\n' 'Locale lookup failed' >&2; exit 1; fi
    printf '%s\n' 'SKIP: C UTF-8 locale unavailable'
fi
```

Illustrative stdout with GNU grep and the installed glibc C UTF-8 locale (hex spacing can differ):

```text
 c3 89 0a c3 a9 0a
1:É
1:É
2:é
```

The C-locale search selects uppercase bytes only. In the tested C UTF-8 locale, `-i` selects both. The fallback prints the explicit SKIP message rather than claiming Unicode verification. `locale -a` enumerates installed locales, not file encodings. The `$'...'` notation is Bash ANSI-C quoting and generates the bytes shown. The small locale inventory is saved to a scratch file so a failed locale command is not mistaken for an absent UTF-8 locale; the search reads that finite file. For a real language-sensitive search, verify target locale, normalization requirements and accepted positive/negative examples. Do not assume that case-insensitive search provides language-independent matching.

## 9. Exit status, diagnostics and automation

A command can print no output and still be successful, or print partial output and fail. Search results consist of three different channels: stdout (selected data or summary), stderr (diagnostic messages), and the exit status (process outcome). In Bash, `$?` is the most recent command or pipeline status; capture it immediately. The exit status can be changed by even a subsequent `printf` or assignment command. Do not inspect output text alone to decide whether a search completed.

| GNU grep status | Interpretation for ordinary search without `-q` | Action |
|---:|---|---|
| 0 | One or more lines selected, no reported search error | Validate scope and semantics; use result. |
| 1 | No lines selected | Valid empty selection if input and scope were appropriate. |
| 2 | Search error | Investigate diagnostics; discard incomplete results. |
| Other nonzero | Possible signal, shell invocation failure or implementation-specific status | Treat as abnormal; inspect shell/process context. |

POSIX uses 0 for selected lines, 1 for none, and greater than 1 for an error. Bash may return 126 for an executable that cannot be invoked and 127 for a command not found; these are shell outcomes, not grep's normal status definitions. Signal-based termination has shell-dependent encoding; do not assume every nonzero value is grep status 2. With `-q`, GNU and POSIX allow success upon selection despite a detected error; it can also stop before later inputs. Do not use `-q`, `-l`, or `-m` as a proof of full-input scanning. Suppressing diagnostics with `-s` does not fix errors. A count of `0` printed by `-c` may accompany status 1, which is expected.

**Guided block 10 — status matrix and quiet-mode pitfall.** Capture stdout/stderr separately into fresh, known local output paths. These commands deliberately include a missing file and invalid BRE; their expected statuses are nonzero. Do not enable `set -e` blindly for this exercise. If your shell has errexit, use a dedicated session without it; production scripts should handle expected nonzero results explicitly with `if`.

```bash
for query in ERROR ABSENT; do
    if grep -c -e "$query" input/log.txt > "output/count-$query.txt" 2> "output/count-$query.err"; then rc=0; else rc=$?; fi
    printf '%s count=%s status=%s\n' "$query" "$(cat "output/count-$query.txt")" "$rc"
done
if grep -n -e 'ERROR' input/missing.txt > output/missing.txt 2> output/missing.err; then rc=0; else rc=$?; fi
printf 'missing status=%s\n' "$rc"
if [ -s output/missing.err ]; then printf '%s\n' 'missing diagnostic present'; fi
if grep -e '[' input/log.txt > output/invalid.txt 2> output/invalid.err; then rc=0; else rc=$?; fi
printf 'invalid pattern status=%s\n' "$rc"
if grep -n -e 'ERROR' input/log.txt input/missing.txt > output/partial.txt 2> output/partial.err; then rc=0; else rc=$?; fi
printf 'partial lines=%s status=%s\n' "$(wc -l < output/partial.txt)" "$rc"
if grep -q -e 'ERROR' input/missing.txt input/log.txt 2> output/quiet.err; then rc=0; else rc=$?; fi
printf 'quiet status=%s\n' "$rc"
if [ -s output/quiet.err ]; then printf '%s\n' 'quiet diagnostic present'; fi
if grep -e 'ERROR' input/empty.txt; then rc=0; else rc=$?; fi
printf 'empty input status=%s\n' "$rc"
```

Expected stdout (spacing from `wc` may vary on other implementations):

```text
ERROR count=2 status=0
ABSENT count=0 status=1
missing status=2
missing diagnostic present
invalid pattern status=2
partial lines=2 status=2
quiet status=0
quiet diagnostic present
empty input status=1
```

The partial output contains two valid-looking matches despite the failed second input. A quiet command sees the missing-file error, then the matching file and returns zero under GNU behavior. This is the crucial difference between existence search and complete inspection. The invalid pattern `[` lacks a closing bracket and should fail on GNU grep. The deliberately created `output/partial.txt` is diagnostic evidence only, not a published report. Inspect the known synthetic diagnostics if desired; avoid copying real pathnames or sensitive error messages into shared evidence.

### 9.1 Explicit status control

Use an `if` condition for grep in scripts rather than assuming every nonzero status means a fatal error. After capturing a status, branch into success, valid emptiness, or failure. A legitimate zero count is meaningful only if the correct source was selected and the input was successfully processed. When multiple files are searched, a partial result can coexist with an error. Do not do `grep ... || true` as blanket suppression; it hides both expected no-match and genuine failures. Do not combine stderr with stdout for a machine-readable count.

**Guided block 11 — pipeline and complete-search interpretation.** This block demonstrates a finite producer that writes a valid-looking record and exits with error status 7. It is a controlled failure, not an actual incident. Use Bash `PIPESTATUS` immediately after each pipeline, before any unrelated command. Keep `pipefail` set in the outer session; use a subshell to isolate changed options.

```bash
(
    set +o pipefail
    (printf '%s\n' 'ERROR partial'; exit 7) | grep -e 'ERROR'
    printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
)
(
    set -o pipefail
    if (printf '%s\n' 'ERROR partial'; exit 7) | grep -e 'ERROR'; then
        printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
    else
        printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
    fi
)
if grep -n -e 'ERROR' input/log.txt > output/complete-search.txt 2> output/complete-search.err; then
    printf 'completed: %s selected lines\n' "$(wc -l < output/complete-search.txt)"
else
    rc=$?
    case "$rc" in
        1) printf '%s\n' 'completed: no selected lines' ;;
        *) printf 'failed: status=%s\n' "$rc" >&2 ;;
    esac
fi
```

Expected stdout:

```text
ERROR partial
pipeline=0 stages=7 0
ERROR partial
pipeline=7 stages=7 0
completed: 2 selected lines
```

The status array captures producer and consumer outcomes; with pipefail off the last command determines the pipeline's status. With pipefail on the rightmost nonzero stage determines the overall nonzero status. Even pipefail does not prove semantic correctness. If a producer fails and grep finds no matching line, the final status may be 1 even with pipefail: inspect all stages before concluding that no events occurred. Early-exit consumers (`-q`, `-m`, `head`) may close a pipe before the producer finishes; the producer may receive SIGPIPE (often status 141 in Bash on Linux). Exact timing depends on buffering and scheduling. Do not deliberately generate an infinite stream to test this. Lesson 36 develops pipeline-failure handling in depth. The complete-search output above is diagnostic scratch output, not an atomically published artifact. The failure branch prints a diagnostic for learning; a production wrapper must also propagate a failure status to its caller; lesson 37 owns publication protocols.

## 10. Input contracts, structured-data boundaries and evidence

**Guided block 12 — counterexamples and independent integrity check.** These fixtures show two reasons textual matches cannot prove structured-record validity. The CSV contains a quoted field crossing an LF; JSONL contains ERROR as a message value in one event whose actual level is INFO. The inputs are synthetic and valid for the declared examples; no real log data is used.

```bash
grep -n -e 'ERROR' input/quoted.csv
grep -n -e 'ERROR' input/events.jsonl
wc -l < input/quoted.csv
wc -l < input/events.jsonl
sha256sum -c output/input.sha256
```

Expected first five stdout lines (followed by 14 `OK` integrity lines):

```text
3:ERROR in note"
1:{"level":"INFO","message":"ERROR is mentioned"}
2:{"level":"ERROR","message":"rate"}
4
2
```

Here the first three lines are actual search results, then 4 and 2 are newline counts. There are two CSV data records plus one header, and the match is only a fragment of the first record. There are two JSONL events but only one has ERROR severity. A structured parser is needed to inspect the actual severity field reliably; arbitrary JSON whitespace, ordering, escapes and nested objects defeat simplistic substring matching. Later lessons 26–31 teach CSV-aware and JSON-aware tools. The checksums show that the bytes in the original fixtures agree with a locally trusted initial manifest; they do not prove format correctness, source authenticity or appropriate search policy. Expected integrity lines identify all files under `input/` from the manifest. Do not regenerate the manifest just to hide a failed check.

### 10.1 Worked reconciliation — avoid invalid metrics

Suppose an immutable, LF-terminated text log has 1,000 lines, 85 of which satisfy an explicitly declared error-line predicate, and 915 do not. Verify 85 + 915 = 1,000. The selected-line share is 85 / 1,000 × 100 = 8.5%. It is a **line share**, not a request failure rate. If 85 lines correspond to 20 failed requests out of 400 eligible completed requests, and that mapping and denominator are independently validated, the request-level failure fraction is 20 / 400 = 5%. These are illustrative calculations, not actual measurements. If the log has 0 eligible records, a rate is undefined unless a separate reporting convention is specified. Never divide by zero or replace an unknown denominator with a guessed value. Lesson 33 owns request correlation and operational rate definitions.

A full scan of 1,000,000 records averaging 120 bytes (including line separators) represents about 120,000,000 bytes (120 MB, about 114.44 MiB). This is a raw volume estimate, not peak memory or elapsed time. Grep may read most or all input for an exhaustive search; the result size is also relevant. If 2% of those records are selected and their average length is also 120 bytes, raw matched output is approximately 2,400,000 bytes (2.4 MB) before path prefixes, context, metadata or newline normalization. With `-c`, stdout is small but the input scan still has a cost. A successful `-m 10` or `-q` can avoid scanning the remainder but cannot certify total matches. Do not extrapolate performance from a tiny fixture without measuring. Use bounded local resources only; detailed resource profiling belongs to later modules.

### 10.2 Search policy checklist

1. Identify the task and the unit of meaning: physical line, logical record, field, or occurrence.
2. Verify authorization, input paths, regular-file status, declared format, encoding and snapshot stability. Do not use broad recursive scans or symlink traversal in this lesson.
3. Choose literal versus regex intent, case policy, expected boundaries and a nonempty query.
4. Choose output mode based on the question: matching lines, line numbers, counts, filenames, or context. Keep stderr separate.
5. Predict known positive/negative examples; perform a bounded search over explicit inputs.
6. Capture exit status and per-stage statuses if piped. Distinguish no match from failure; reject partial output for complete-search claims.
7. Compare output with a manual oracle or independent parser, record scope and versions, and reconcile counts where the contract permits.
8. Retain only approved, sanitized evidence. Verify input hashes and keep temporary output private.

## 11. Industry applications and trade-offs

| Engineering domain | Appropriate foundational use | Boundary / failure risk |
|---|---|---|
| Software engineering | Locate a known marker in a few authorized source files | Comments and string literals may be false positives; not a syntax tree or code correctness proof. |
| Data engineering | Inspect known simple delimited fixture for suspicious markers | Quoted fields and multiline records require format-aware parsing. |
| DevOps/SRE/platform | Identify error-line candidates and surrounding events | Context may reveal secrets; line share is not a verified incident or root cause. |
| Backend/distributed systems | Find a known request identifier in synthetic text logs | Substring matches can collide; event count differs from request count. |
| Machine learning/MLOps | Check text intake for a declared sentinel or inspect training logs | No guarantee of labels, data quality or absence of leakage. |
| Generative AI/agent engineering | Investigate synthetic inference or tool-execution logs for an explicit error marker | A message mentioning ERROR need not be an error event; avoid prompt/payload exposure. |
| AI infrastructure/cloud | Triage authorized local diagnostic text before detailed profiling | A match is evidence for investigation, not proof of GPU failure or performance regression. |

Prefer a simple grep search for a simple text question, because it is readable, widely available and composable. Prefer structured parsing when the correctness contract is about fields, types or nested records. Case-insensitive matching increases recall but may reduce precision; context increases diagnostic information but also output volume and privacy risk. Output labels preserve provenance but complicate parsing. Exact whole-line selection reduces substring false positives but may reject valid records with different formatting. `-q` and `-m` reduce work for existence/preview queries at the expense of completeness. Pin a locale for reproducibility when appropriate, but not at the expense of required language semantics. Do not compare search-tool performance without equal search scope, pattern semantics, input format and measured conditions.

## 12. Troubleshooting and safe execution

| Symptom | Likely explanations | Controlled diagnostic / response |
|---|---|---|
| Nothing appears | No matches, empty input, wrong case, quiet mode, wrong path or failure | Capture status and stderr; compare a known positive; inspect scope. |
| `0` is printed | No selected lines for that file, not necessarily a successful larger pipeline | Verify all inputs and status; never equate with zero business errors. |
| More hits than expected | Substring match, wrong case policy, blank pattern, duplicates, unexpected file | Compare a manual line inventory; use `-x` or declared anchor only if the contract warrants. |
| Fewer hits than expected | Wrong locale, missing file, case, encoding, binary detection, partial search | Inspect bytes; verify file list and diagnostics; do not force text rendering of unknown binaries. |
| `No such file or directory` | Bad path or missing operand | Check exact quoted path inside authorized workspace; do not suppress. |
| `Permission denied` | File or parent traversal not authorized | Stop; use a permitted fixture; do not elevate privileges or alter production permissions. |
| Invalid regex | Pattern syntax mismatch or unintended metacharacters | Test a tiny corpus; use `-F` for literal intent, read lesson 05/06. |
| CRLF exact match fails | CR remains part of candidate text on Linux | Inspect `od`; choose a declared format, preserve originals. |
| `Binary file ... matches` or binary-related notice | NUL or invalidly encoded bytes may trigger GNU binary heuristics | Stop displaying the file; bounded binary inspection only; never force `-a` on unknown data. |
| Unexpected path prefixes | Multiple files, `-H`/`-h`, stdin | Read option mode; retain provenance rather than parsing with naive delimiters. |
| Context increases displayed lines | Nonmatching neighboring lines/group separators | Recount selected lines separately with the same predicate and scope. |
| Pipeline emits partial output | Producer error, early consumer exit, read/write failure | Inspect all statuses and reject incomplete output; see lessons 36–37. |
| Command appears to hang | Waiting for stdin EOF, large input, slow I/O or expensive pattern | Stop with Ctrl-C if safe; use finite fixtures and bounded authorized inputs. |

GNU grep's ordinary binary heuristic is not a reliable file-type detector. Never run an unknown binary, dump binary/control sequences to a terminal, or force output to text merely to see a match. Use synthetic inspection techniques from lesson 01; lesson 22 covers binary utilities. For security-sensitive searches, even filenames, diagnostic messages and context can disclose secrets. A pattern containing an actual credential may itself appear in shell history or process arguments; never use real secrets in these exercises. Searching a repository does not grant permission to access all its files. Do not search `/`, home directories, `/proc`, devices, sockets or FIFOs. Do not use `sudo`, `eval`, `grep -r` or unrestricted globs to bypass a scoped exercise. Do not pass untrusted patterns as code or assume all regexes are resource-safe. Maintain the original input and clean only files you created and verified. The local sandbox eliminates many hazards but not every possible host risk.

## 13. Independent practice (no complete solutions supplied)

Attempt these after the guided blocks. Work in a separate private workspace or add only new synthetic files to the existing workspace. For each task record the intended contract, predicted stdout, expected status, actual result, and explanation. Do not copy the guided command unchanged if the question requires adaptation. Use only the listed known files, and save evidence without real sensitive data.

| Task | Independent assignment | Acceptance evidence |
|---|---|---|
| 1 | Create six ASCII lines including two lowercase `warn`, one uppercase `WARN`, one `NOWARN`, one unrelated line and a blank line. Search with/without case folding. | Predict line numbers and counts; explain substring false positive and blank line. |
| 2 | Create a file with two occurrences of a marker on one line and one occurrence on a different line. Compare selected lines and occurrences. | Independent hand-count agrees with appropriate output modes; explain nonoverlapping nonempty occurrence limitation. |
| 3 | Prepare a fixture with exact `READY`, `NOTREADY`, `READY ` and an empty line. Select only exact whole lines. | Show the trailing-space distinction and verify inversion complements. |
| 4 | Search two files, one containing the marker and one not. Produce a count and a list of matching filenames. | Include file identity and compare expected per-file results; do not combine conflicting output modes. |
| 5 | Create a configuration-like fixture with comments, a `debug=` field and a `debugger=` field. Develop a simple declared line predicate for the exact key. | Positive and negative cases; explain why it is not a complete parser. |
| 6 | Build a known text fixture with separated and overlapping context regions. Compare context output to matching-line count. | Mark actual matches, context and separators; identify why raw output line count differs. |
| 7 | Test a match, no match, empty input, missing file and invalid pattern. Then search a good file plus missing file. | Record stdout, stderr and statuses separately; refuse partial report; explain quiet-mode limitation. |
| 8 | Construct a finite producer with controlled nonzero exit after emitting one matching line; compare pipeline results. | Capture both stage statuses and explain why pipefail alone does not prove semantic correctness. |
| 9 | Create a synthetic log whose message mentions ERROR but whose severity is INFO, plus one actual error event. | Define the difference between substring hits and true severity; state which later parser is needed. |
| 10 | Construct a CRLF file and a final-unterminated-line file; predict exact matching and `wc -l` results. | Inspect bytes independently, record actual behavior and explain GNU versus POSIX scope. |

Graduated hints: first identify the unit being counted; then decide which output mode is appropriate; finally revisit option syntax in local help if needed. Use a hand-written expected result before running a command. Do not ask an AI to solve independent tasks before attempting them. If your platform lacks an option, document the limitation and perform the live exercise later in a compatible lab.

## 14. Technical reasoning questions

Answer in your own words, without executing a command initially. Then verify with a tiny synthetic corpus if appropriate.

1. Why does ordinary `grep ERROR` select `NOERROR`? Why is single-quoting not enough to make a regex literal?
2. Why does `grep -c` return one for a line with three occurrences? When can `-o | wc -l` differ from a business event count?
3. What does `-v` invert when multiple `-e` patterns are supplied?
4. What is the distinction between `-x` and a word-bounded match? Give a counterexample involving an error word inside a message.
5. How do line numbers behave across multiple files or a pipeline? What provenance is lost with `-h`?
6. Why can `grep -c` print zero and return status 1? Why must an execution error be handled separately?
7. Why can `grep -q` return zero even if a required input was inaccessible? What evidence would justify a complete-search claim instead?
8. How do context lines differ from selected lines, and what privacy issue do they introduce?
9. Why can a UTF-8 locale alter `-i` behavior? Why is that not an encoding conversion?
10. Why can `wc -l` and the number of GNU grep-selected lines differ on an unterminated final line?
11. What happens when an upstream command fails after producing one match? What does Bash `PIPESTATUS` reveal?
12. Why must a quoted CSV record or a JSON log event be parsed with format-aware tools before making field-level claims?
13. How would you estimate input and output bytes before searching a large dataset? What assumptions make the estimate uncertain?
14. Why does a checksum match establish byte equality to a trusted reference but not correct selection semantics?

## 15. Mastery evidence, assessment and recovery

A file-level mastery gate is proposed here for learning progression; it is not an official frozen module-wide assessment or a numerical score. Demonstrate every applicable mandatory criterion independently. Record actual evidence, not just expected outputs.

| Mandatory criterion | Evidence required |
|---|---|
| Concepts | Explain matching versus selection, occurrence, line and logical record without notes. |
| Safe scope and arguments | Show explicit authorized inputs, preserved quotes, safe leading-dash pattern handling and no privileged access. |
| Command fluency | Independently use case, inversion, whole-line, line number, count, filename and context modes; explain each. |
| Reconciliation | Manual oracle and complete-scan count complement agree under stated assumptions. |
| Failure handling | Status matrix includes 0, 1 and 2 (or documented implementation error status), partial output and quiet-mode caveat. |
| Stream reasoning | Demonstrate upstream failure and identify all relevant Bash statuses. |
| Format/locale judgment | Explain CRLF, no-final-LF, case locale and at least one structured-record counterexample. |
| Evidence and integrity | Record tool version, locale, commands, expected/actual stdout and stderr, statuses, input hashes and limitations. |
| Independent transfer | Complete a new, unseen synthetic search scenario and justify results without AI assistance. |

An evidence template (fill with observed values only):

```text
Task / input contract:
Authorized paths and snapshot:
Environment / grep version / locale:
Search intent, case and boundary policy:
Command and output mode:
Predicted result / independent oracle:
Observed stdout / sanitized stderr:
Command status / pipeline stages:
Selected count and reconciliation:
Input integrity before/after:
Limitations / unresolved differences:
Remediation and retest outcome:
```

If any mandatory criterion fails, return to its section, diagnose the cause, create a fresh positive/negative fixture and retest independently. Missing tools or unavailable locale leave the corresponding live gate pending; reading a documented example is not equivalent to execution. Never claim learner mastery until you can defend the selection rule and evidence. No artificial threshold is required: every mandatory criterion must be satisfied before progression under this proposed gate. Keep assessment questions separate from guided answers.

Cleanup: after recording approved evidence, confirm `pwd -P` and the exact lab directory. If no other tasks need it, leave the directory and remove only the verified private fixture workspace using the authorized cleanup process from the stage overview and filesystem module. Do not issue recursive removal of an unverified path, a broad wildcard or an important parent directory. Retain the manifest/evidence only in approved storage; no real logs or credentials should be included. If a command fails mid-block, stop, preserve original inputs, discard only owned scratch outputs after verification and rerun in a fresh workspace as necessary. A read-only search does not require source rollback; if input bytes unexpectedly changed, investigate rather than recreating the original manifest.

## 16. Consolidation and next lesson

Recall the essential rule: choose the correct input and predicate first, then the output mode, and interpret the status separately from stdout. A successful match is not automatically a valid data record, a confirmed error, a complete scan or a correct operational metric. The most reusable engineering habit is to verify the search result against a known independent oracle and document what the evidence cannot establish.

When you satisfy the mastery gate, continue with [05-grep-extended-regex-fixed-strings-and-recursive-search.md](05-grep-extended-regex-fixed-strings-and-recursive-search.md). It expands pattern-mode selection, recursion and scope safety. Then study lesson 06 for systematic regex construction and lesson 07 for ripgrep. Reuse this lesson in `../Labs/01-search-and-filter-source-and-log-files.md`, later log parsing (33), pipeline reliability (36) and the synthetic AI inference log-analysis project. Those future files are planned curriculum links, not assertions of existing approved content. Do not proceed merely because a guided search printed output.
