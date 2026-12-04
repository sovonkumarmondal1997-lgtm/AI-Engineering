# Sed: Addresses, Substitution, and Stream Editing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC04-Text-Transformation-and-Stream-Editing/`  
**File:** `13-sed-addresses-substitution-and-stream-editing.md`  
**Scheduled position:** 13/59 · Version 1.0 · Reviewed candidate  
**Suggested study time:** 4–6 hours, excluding remediation. Progress by mastery, not time.

## 1. Purpose and learning outcomes

A Linux engineer often needs to transform a text stream without opening an interactive editor. Consider a synthetic application that emits `ERROR req-2 rate`. A downstream report expects `FAIL req-2 rate`, but all other fields must stay exactly the same. A manual edit might work once; an explicit, tested transformation is repeatable. `sed` (stream editor) is useful when the input is a known line-oriented text format and the transformation can be expressed as a small editing program.

This lesson develops the ability to reason about the editor, not memorize one-liners. You will learn to predict which lines are selected, which part of a selected line changes, which output is printed, and which evidence establishes correctness. You will be able to:

- Explain the read–edit–output cycle and the role of pattern space.
- Use numeric, last-line, regex and inclusive range addresses; understand inverted selection.
- Construct substitutions and distinguish search grammar, replacement grammar, and shell quoting.
- Select first, all or numbered nonoverlapping matches; understand `p`, `-n`, `d` and `q`.
- Work with stdin, one file and multiple files; interpret exit status and partial output.
- Choose sed rather than tr, grep or a format-aware parser when the input contract permits it.
- Preview, independently verify and preserve source inputs, then explain portability and performance boundaries.

This is foundational single-line stream editing, not comprehensive sed programming, full regular expression theory, log redaction certification or production ETL. File 14 owns detailed capture-group replacement, multiple-expression composition, script files, redaction and safe replacement of files; file 37 owns robust publication. Here we introduce only the syntax necessary for selection and substitution.

## 2. Prerequisites and study progression

| Reuse | Admission diagnostic |
|---|---|
| Stage 0 text representation, processes and filesystem concepts | Explain what a LF byte separates and why stdout is not the original file. |
| Stage 1 overview and command-line module | Demonstrate single-quote preservation; explain pipe, stdin, stdout, stderr, redirection and exit status. |
| [01 — Encodings and locale](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Distinguish UTF-8 bytes from characters and recognize CRLF. |
| [02 — wc](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Explain why `wc -l` counts newline bytes, not business records. |
| [04 — grep](../SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md), [05 — matching modes](../SC02-Search-Pattern-Matching-and-Regular-Expressions/05-grep-extended-regex-fixed-strings-and-recursive-search.md) | Distinguish a line selected by a pattern from a literal substring. |
| [06 — regex](../SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md) | Construct an anchored pattern; explain BRE versus ERE. |
| [12 — tr](12-tr-translation-deletion-and-squeezing.md) | Explain why character translation cannot replace a substring selectively. |

If any admission diagnostic fails, revisit the corresponding lesson and explain the behavior independently. The presence of prior lesson files does not imply mastery or unconditional approval. Study sequence: conceptual model → address tracing → substitution → output control → controlled failures → independent verification → exercises. For every command predict stdout, stderr, status, and filesystem effects *before* executing it. Compare against the oracle and record mismatches rather than adjusting the oracle to fit observed output.

## 3. Mental model: stream editor versus interactive editor

A stream is a sequence of bytes delivered to a program. The producer could be a file, shell builtin, or another process. A sed script is a program of editing commands. It transforms an internal working buffer and sends output to stdout by default. It does not update the input file merely because a command is called an editor. Shell output redirection is a separate operation: redirecting to the original file may truncate it before sed reads it, even if the sed program is read-only with respect to the source.

```text
 input file or producer
         |
         v
    sed input reader  ---- read errors ----> stderr
         |
         v
    pattern space (working text)
         |
    address selection
         |
    edit command(s)   ---- explicit p -----> stdout
         |
    normal cycle end  ---- auto-print -----> stdout (unless -n)
         |
    read next input line / finish at EOF
```

The simple examples assume newline-delimited, ASCII-compatible text, bounded line lengths and immutable inputs. Sed is not a CSV, JSON, YAML or HTML parser. It does not automatically know where a record begins, which field is an identifier, or whether whitespace is significant.

| Task | Appropriate mechanism | Limitation |
|---|---|---|
| Change lowercase ASCII characters to uppercase | `tr` | Character mapping, not a conditional substring replacement. |
| Locate matching lines | `grep` | Selection, not rewriting records. |
| Replace a known prefix on selected lines | `sed` | Must specify text grammar and verification. |
| Extract known delimiter-separated fields | `cut` | No general quoted-field parsing. |
| Compute grouped totals or numeric predicates | AWK (next subcategory) | Requires a declared record grammar and validation. |
| Modify a specific field in general CSV/JSON | Format-aware parser | Tool and schema constraints must be specified. |

## 4. Execution model and invocation

### 4.1 Syntax and argument boundaries

```text
sed [OPTIONS] SCRIPT [FILE ...]
sed [OPTIONS] -e SCRIPT [FILE ...]
```

The shell first parses quoting, redirections and pipes. Sed then parses the script into editing commands; its regex engine interprets patterns. The replacement has its own syntax. Do not mix these layers. Quote constant scripts with single quotes so the shell does not expand `$`, backticks, wildcard characters or backslashes. File variables must be quoted separately, e.g. `sed -n -e '1p' -- "$file"` in GNU sed. Use explicit trusted paths and `--` with supporting utilities; a lone `-` may still designate stdin. Treat scripts as executable instructions, not untrusted data. Never concatenate untrusted text into a sed script. The GNU `--sandbox` option rejects sed commands that execute external programs or read/write auxiliary files, but is not a general OS sandbox, resource limiter, or permission boundary.

| Option / syntax | Meaning | Scope |
|---|---|---|
| `-n` | Disable normal automatic printing | POSIX core |
| `-e SCRIPT` | Add an editing program explicitly | POSIX core; detailed ordering in file 14 |
| `-f FILE` | Load editing program from a file | POSIX core; file 14 |
| `-E` | Extended regular expression mode | GNU and current POSIX; older POSIX editions did not require it |
| `-s` | Treat input files as separate streams | GNU extension |
| `--debug` | Annotated script execution | GNU extension; exposes input, synthetic only |
| `-u` | Reduce buffering | GNU extension, not zero buffering or durable delivery |
| `-z` | Use NUL record delimiters | GNU extension; later bulk-processing material |
| `--posix` | Disable GNU extensions | GNU option, not proof of cross-platform behavior |
| `--sandbox` | Reject execution / auxiliary file access commands | GNU extension, defense-in-depth only |

`-i` intentionally modifies files on supporting implementations; it is excluded from all practical commands in this lesson. A command may write output via shell redirection even without `-i`. Do not combine `-n` and `-i` to experiment on important files: suppressed printing can produce empty output. File 14 covers editing risks in more depth.

### 4.2 Pattern space, cycle and output

With ordinary single-line processing, sed reads a line into *pattern space*, omitting its trailing LF if present. It runs commands in order. An address is tested at the point where its command runs, against the current pattern space (for regex addresses) or input position (for line numbers). Substitution changes the working buffer. If the script reaches normal cycle end, sed writes the current buffer to stdout unless automatic printing is disabled. Then the next input line is read. For ordinary LF-terminated input, an emitted pattern space has its line terminator restored. Non-text input and absent final LF can behave differently across implementations.

The *hold space* is a separate persistent working buffer used by more advanced commands; normal beginner scripts do not need it. Commands such as `N` can append another input line to pattern space, so the phrase "one line at a time" describes the ordinary cycle, not an unconditional memory or record-boundary guarantee. A `d` command ends the current cycle before auto-print; `q` exits before reading all remaining input, normally auto-printing current space unless `-n`. Some scripts can accumulate very large buffers or loop; avoid unbounded programs.

Trace the roadmap example manually using the fixture introduced below:

| Input line | Address `/^ERROR/` | Command `s/ERROR/FAIL/p` | Output with `-n` |
|---|---|---|---|
| `INFO req-1 ok` | False | Skipped | No output |
| `ERROR req-2 rate` | True | Replace first ERROR | `FAIL req-2 rate` |
| `ERROR req-3 timeout` | True | Replace first ERROR | `FAIL req-3 timeout` |

There are three input lines, two selected lines, two successful substitutions, and two output lines. These counts happen to coincide for the latter three here; that is not a universal relationship.

## 5. Addressing: choose where editing happens

An address precedes an editing command. Without an address it runs on every cycle. With an address it runs on selected cycles. Two addresses separated by a comma form an inclusive range. An exclamation mark negates an address or entire range. Selection is not output: the choice of command and auto-printing controls the emitted stream.

| Form | Interpretation in basic single-line scripts |
|---|---|
| `p` | Explicitly print every pattern space |
| `3p` | Print line number 3 |
| `$p` | Print last input line |
| `2,4p` | Print input lines 2 through 4 |
| `/^ERROR /p` | Print spaces whose current text begins with `ERROR ` |
| `/^BEGIN$/,/^END$/p` | Start a range at BEGIN; keep including lines until a later END; repeat |
| `/^INFO /!p` | Print spaces not matching the INFO prefix |
| `2,4!p` | Print lines outside the inclusive range |

In these examples use `sed -n` to isolate explicitly printed lines. Numeric addressing is one-based and normally cumulative over multiple file operands. GNU `-s` resets per file. `$` normally means the final line of the combined stream, not the last line of each file. Numeric address does not mean output line number: dropping input line 1 does not renumber the following input line.

### 5.1 Ranges are stateful, not two independent predicates

```text
INACTIVE -- start matches --> ACTIVE (include start)
ACTIVE   -- end matches   --> INACTIVE (include end)
ACTIVE   -- no end match  --> ACTIVE (include current)
INACTIVE -- no start      --> INACTIVE (skip command)
```

Each range command maintains its own selection state. When the second address is a regex, GNU sed starts checking it on the next input line, not the same line that opened the range. `'/^X$/,/^X$/p'` can therefore select from one X through a subsequent X. If no closing match arrives, the active range extends to EOF; this is not an automatic syntax or data error. If the second address is a number already reached or passed, only the starting line is selected. Ranges do not nest or balance markers. For nested records or missing-end validation, use a proper parser or explicit validated state machine. GNU forms `0,/re/`, `addr,+N`, `first~step` and `addr,~N` are extensions, not generic portable sed syntax. `0,/re/` can terminate on the first line if it matches. Avoid depending on these unless the runtime is admitted.

## 6. Substitution: choose what changes

```text
[address]s/REGEX/REPLACEMENT/FLAGS
```

`s` is the command, `/` is a separator, `REGEX` selects a substring of the current pattern space, and `REPLACEMENT` describes its new text. The optional address selects *where* to attempt the substitution. The regex selects *what* to replace. By default, one substitution per selected pattern space (the first match). A missing match normally leaves the buffer unchanged and is not an execution error. Substitutions find nonoverlapping matches; they do not recursively re-run on newly inserted text in the same command.

| Flag | Interpretation |
|---|---|
| No flag | Replace first match on selected space |
| `g` | Replace every nonoverlapping match |
| `2` (positive number) | Replace the second match, if present |
| `p` | Print the resulting pattern space if substitution succeeds |
| `I` or `i` | GNU case-insensitive pattern modifier; not a portable flag |

GNU defines `2g` as skip first match then replace all subsequent matches; mixing numeric and `g` flags is not portable. The `g` flag belongs to the sed substitution expression, not the shell or grep. Do not confuse `s///p` with the standalone `p` command: the former depends on substitution success; the latter depends only on its address, if present. A successful replacement can be byte-identical to the match (`s/x/x/p` prints); therefore output from `s///p` indicates a match and substitution event, not necessarily changed bytes. If you need occurrence counts, count with an appropriate independent mechanism; a line printed once by `s///gp` can contain many replacements.

### 6.1 BRE, ERE and the replacement grammar

Default GNU sed uses BRE. `-E` selects ERE. Use the lesson 06 test method. In BRE, ordinary `+`, `?`, parentheses and `|` are literal in their portable unescaped forms (the exact meaning of escaping some operators depends on the implementation). In ERE, these are operators, and `{m,n}` denotes a repetition interval. `.` matches a character (subject to locale and valid data); `^` and `$` match pattern-space boundaries in ordinary single-line mode. The newline ending the input line is ordinarily absent from pattern space. A CR before LF remains a byte in that buffer; an anchored pattern may therefore fail on CRLF.

| Desired operation | Example on simple LF-terminated ASCII text | Why |
|---|---|---|
| Replace an initial exact prefix | `s/^ERROR /FAIL /` | Anchored and space-delimited |
| Replace a literal period | `s/\./_/g` | Escape regex metacharacter |
| Replace every digit | `s/[[:digit:]]/X/g` | POSIX class in an admitted locale |
| Replace a run of spaces | `sed -E 's/ +/ /g'` | ERE `+` repeats the previous space |
| Delete a known prefix | `s/^DEBUG: //` | Empty replacement removes matched substring |
| Use another separator | `s\|/srv/old/\|/srv/new/\|` | Avoid repeated slash escaping |

The last example is a sed expression, not a shell pipeline, when passed inside quotes. A regex `.*` may consume far more than intended; for example `s/^.*=//` removes through the last equals sign under normal POSIX longest-match semantics, not necessarily the first. `s/^[^=]*=//` removes through the first equals sign on a line that contains one. A regex is not a general field parser. Replacements treat `&` as matched text and backslash as an escape with special meanings. For a literal ampersand use `\&` in a single-quoted script; do not build a program by inserting arbitrary replacement strings. Detailed captures/backreferences, replacement escaping and script composition are deferred to file 14.

### 6.2 Selection, output and deletion are different

| Expression | Default automatic printing | With `-n` |
|---|---|---|
| `/re/p` | matching lines twice, other lines once | matching lines once |
| `s/re/new/` | all lines after attempted substitution | no output |
| `s/re/new/p` | successfully substituted lines twice, others once | only successfully substituted lines |
| `/re/d` | all unselected lines once | no output unless another command prints |
| `s/re//` | all lines, selected substring removed | no output |

The table assumes one command, simple LF input and no early errors. `d` abandons the current pattern space; it does not delete a source file. `s/re//` removes a substring, leaving the record even if it becomes empty. Do not confuse an empty record (one LF in the ordinary output) with no record. Output already explicitly printed before a subsequent `d` cannot be undone. Default output after mutation and explicit output before mutation can differ. The next practical blocks demonstrate these distinctions.

## 7. Safe environment and shared synthetic fixtures

Use a dedicated ordinary-user Linux workspace, preferably a guest-native Linux filesystem in a VM or WSL. A private native Linux directory or authorized unprivileged container also works. No sudo, paid service, actual secrets, production logs or system configuration are needed. The following uses Bash and GNU sed 4.9-compatible utilities; local versions and locale availability determine live verification. Do not install software on an important system without permission. Use approved distribution packages if the tools are missing. No command should scan a real repository or write outside your newly created private sandbox. Proposed budget: fixtures <1 MiB, bounded exercises <10 MiB, scratch <100 MiB; use a per-test 10-second outer deadline in an isolated lab if available. A timeout is not a CPU/memory/storage quota. Stop if resource admission or a setup command fails. Close this dedicated shell after the lesson, and delete only your own known workspace using the stage safety policy.

Start in an authorized writable parent directory, in a new Bash shell. `set -o pipefail` is deliberately used without `set -e`: negative tests need explicit status capture. In these guided blocks each ordinary command checks success, except when its status is intentionally measured. Stop on an unexpected result rather than proceeding. Record version, locale, execution status, expected/observed output and scope. Never redirect into `input/` after setup. The fixtures contain literal synthetic values, never sensitive data.

### Guided block 01 — Admission and deterministic fixtures

Create a new private lab and read-only-by-policy input set. The fixture inventory is limited to the exact listed names. The setup records SHA-256 digests in the separate output directory; hashes are later rechecked. Verify `df`/memory admission before setup (if the environment is constrained, stop). `LC_ALL=C` selects byte-oriented ASCII behavior for the ordinary demos. The UTF-8 block uses a separately checked locale.

```bash
[ "$(id -u)" -ne 0 ] || { printf 'Non-root lab required\n' >&2; exit 1; }
for tool in sed grep wc od cmp sha256sum mktemp mkdir cat mv rm locale; do
  command -v "$tool" >/dev/null || exit 1
done
version=$(sed --version) || exit 1
[[ $version == 'sed (GNU sed)'* ]] || exit 1
umask 077
set -o pipefail
export LC_ALL=C
lab=$(mktemp -d ./sed-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output || exit 1
printf 'INFO req-1 ok\nERROR req-2 rate\nERROR req-3 timeout\n' > input/log.txt || exit 1
printf 'outside\nBEGIN\na\nEND\nmid\nBEGIN\nb\nEND\nlast\n' > input/range.txt || exit 1
printf 'X\na\nX\nz\nX\nb\n' > input/same.txt || exit 1
printf 'red red red\nblue red\nblue\n' > input/colors.txt || exit 1
printf 'a.b axb a.b\n' > input/dots.txt || exit 1
printf '/srv/old/data\n/srv/other\n' > input/paths.txt || exit 1
printf '  name=demo  \nkey=a=b\n\n' > input/config.txt || exit 1
printf 'a\nb\n' > input/first.txt || exit 1
printf 'c\nd\n' > input/second.txt || exit 1
printf 'A\r\nB\r\n' > input/crlf.txt || exit 1
printf 'A\303\251\n' > input/utf8.txt || exit 1
printf 'last' > input/no-lf.txt || exit 1
printf 'id,notes\n1,"a,b"\n2,"line\ncontinued"\n' > input/quoted.csv || exit 1
printf '  aa   bb  \n' > input/spaces.txt || exit 1
printf 'INFO req-1 ok\nFAIL req-2 rate\nFAIL req-3 timeout\n' > input/golden.txt || exit 1
sha256sum input/* > output/input.sha256 || exit 1
printf 'fixtures='; wc -l < output/input.sha256
```

Expected stdout (illustrative; verify in your own environment):

```text
fixtures=15
```

All 15 named inputs are newly created. `sha256sum` reads them; the manifest has 15 lines because these controlled filenames contain no newlines. A successful setup establishes the test inputs, not mastery. Keep this shell and working directory for blocks 02–12. For actual lab admission inspect `pwd -P`, `df -h .`, `df -i .` and available RAM (for example `free -h` if available); do not run if the parent or budget is unsuitable.

## 8. Guided practice — addressing and stream transformation

The following blocks continue in the same private Bash workspace. Read each explanation, predict the output including duplicate or empty lines, then run it. The commands are intentionally small. All displayed results are expected outputs, not observations from your machine. Compare exact bytes for production-like evidence; a terminal alone may hide CR, trailing spaces and missing LF.

### Guided block 02 — Cycle and default versus explicit output

First use a script that performs a substitution without an address. Then compare `p` and `-n`. Each label separates independent invocations.

```bash
printf '%s\n' 'default substitution'
sed 's/red/R/' input/colors.txt || exit 1
printf '%s\n' 'explicit p plus automatic print'
sed '/^blue/p' input/colors.txt || exit 1
printf '%s\n' 'selected only'
sed -n '/^blue/p' input/colors.txt || exit 1
printf '%s\n' 'no auto-print and no p'
sed -n 's/red/R/' input/colors.txt | wc -c || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
default substitution
R red red
blue R
blue
explicit p plus automatic print
red red red
blue red
blue red
blue
blue
selected only
blue red
blue
no auto-print and no p
0
```

The first script emits three records, but only two contain a changed first match. The second emits five lines because the two blue lines are explicitly printed and also auto-printed. With `-n`, only two are printed. The last program still executes substitutions internally but emits zero bytes; absence of output does not by itself prove failure.

### Guided block 03 — Numeric addresses, last line and negation

Use the three-line log. Predict each selection based on input position, then compare numeric and regex inversion.

```bash
printf '%s\n' 'line 2'
sed -n '2p' input/log.txt || exit 1
printf '%s\n' 'last'
sed -n '$p' input/log.txt || exit 1
printf '%s\n' 'range 1,2'
sed -n '1,2p' input/log.txt || exit 1
printf '%s\n' 'not INFO'
sed -n '/^INFO /!p' input/log.txt || exit 1
printf '%s\n' 'outside range'
sed -n '2,3!p' input/log.txt || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
line 2
ERROR req-2 rate
last
ERROR req-3 timeout
range 1,2
INFO req-1 ok
ERROR req-2 rate
not INFO
ERROR req-2 rate
ERROR req-3 timeout
outside range
INFO req-1 ok
```

Both endpoints of `1,2` are selected. Negation changes whether the command executes, not whether automatic printing is enabled. `2,3!p` outside the range selects only input line 1. Try mentally moving INFO to the end: the numeric address and prefix test would then describe different records.

### Guided block 04 — Regex range state and unmatched end markers

The first fixture has two complete marker regions; the second has three X markers. Predict inclusive selections and the effect of reaching EOF while the range is open.

```bash
printf '%s\n' 'two ranges'
sed -n '/^BEGIN$/,/^END$/p' input/range.txt || exit 1
printf '%s\n' 'same start and end regex'
sed -n '/^X$/,/^X$/p' input/same.txt || exit 1
printf '%s\n' 'earlier numeric end'
sed -n '3,1p' input/range.txt || exit 1
printf '%s\n' 'missing closing marker'
printf 'BEGIN\ninside\n' | sed -n '/^BEGIN$/,/^END$/p' || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
two ranges
BEGIN
a
END
BEGIN
b
END
same start and end regex
X
a
X
X
b
earlier numeric end
a
missing closing marker
BEGIN
inside
```

The two X ranges start on lines 1 and 5. The first ends on line 3; the second reaches EOF without closing. `3,1` selects only line 3. A missing closing marker yields ordinary output and success; an application that requires matched delimiters must validate marker structure separately. Never infer nesting or balanced ranges from a successful sed status.

### Guided block 05 — Roadmap substitution: filtered report and full normalized stream

Use the exact roadmap pattern to produce a two-line report. Then preserve INFO by leaving auto-print enabled and use a stricter anchored substitution. Compare with the independently specified golden fixture.

```bash
printf '%s\n' 'filtered report'
sed -n '/^ERROR/s/ERROR/FAIL/p' input/log.txt || exit 1
printf '%s\n' 'full normalized stream'
sed 's/^ERROR /FAIL /' input/log.txt > output/normalized-preview.txt || exit 1
cat output/normalized-preview.txt || exit 1
cmp -s output/normalized-preview.txt input/golden.txt || exit 1
printf 'golden=match\n'
```

Expected stdout (illustrative; verify in your own environment):

```text
filtered report
FAIL req-2 rate
FAIL req-3 timeout
full normalized stream
INFO req-1 ok
FAIL req-2 rate
FAIL req-3 timeout
golden=match
```

The first command follows the roadmap grammar, `/^ERROR/` which would also select ERRORCODE; under the fixture contract all ERROR labels are followed by a space. For the full stream the anchored `^ERROR ` avoids that ambiguity. `-n` would drop the unselected INFO record if only successful replacements were printed. The independent golden result is a deliberately hand-authored expected file, not generated using the same sed program.

### Guided block 06 — First, all, numbered and successful substitutions

A selected line can have zero, one or several matches. Count by reasoning about the three records in colors.txt. GNU `2g` is included only as an implementation-specific illustration.

```bash
printf '%s\n' 'first'
sed 's/red/R/' input/colors.txt || exit 1
printf '%s\n' 'all'
sed 's/red/R/g' input/colors.txt || exit 1
printf '%s\n' 'second'
sed 's/red/R/2' input/colors.txt || exit 1
printf '%s\n' 'GNU second onward'
sed 's/red/R/2g' input/colors.txt || exit 1
printf '%s\n' 'successful even if identical'
sed -n 's/red/red/gp' input/colors.txt || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
first
R red red
blue R
blue
all
R R R
blue R
blue
second
red R red
blue red
blue
GNU second onward
red R R
blue red
blue
successful even if identical
red red red
blue red
```

There are four occurrences in two lines. The default changes two occurrences; `g` changes four; `2` changes one; `2g` changes two. `gp` prints each successful pattern space once, not one time per occurrence. Replacing red with red still counts as successful substitution. It is wrong to count modified bytes using the number of emitted lines.

### Guided block 07 — BRE/ERE, literal punctuation and replacement separators

Use the same punctuation-containing fixture for literal and wildcard comparisons. Demonstrate BRE and ERE through equivalent bounded repetitions, and use a different delimiter for path text.

```bash
printf '%s\n' 'wildcard dot'
sed 's/a.b/X/g' input/dots.txt || exit 1
printf '%s\n' 'literal dot'
sed 's/a\.b/X/g' input/dots.txt || exit 1
printf '%s\n' 'BRE interval'
sed 's/ \{2,\}/ /g' input/spaces.txt || exit 1
printf '%s\n' 'ERE repetition'
sed -E 's/ +/ /g' input/spaces.txt || exit 1
printf '%s\n' 'path delimiter'
sed 's|/srv/old/|/srv/new/|' input/paths.txt || exit 1
printf '%s\n' 'literal ampersand'
printf 'x\n' | sed 's/x/\&/' || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
wildcard dot
X X X
literal dot
X axb X
BRE interval
 aa bb 
ERE repetition
 aa bb 
path delimiter
/srv/new/data
/srv/other
literal ampersand
&
```

`a.b` matches both a literal dot and x, while `a\.b` matches only the literal dot. Both whitespace expressions squeeze runs of spaces to one, including leading/trailing runs; the single leading and trailing space in the expected result is intentional. This is a semantic transformation, not universally safe formatting. The replacement example emits an actual ampersand, not the matched x. Do not apply the path rewrite to arbitrary binary or structured configuration data.

### Guided block 08 — Deletion, selective printing and mutated pattern-space addresses

A tiny two-command script is used only to expose the execution order. File 14 owns detailed composition. Predict whether the second address sees the original or edited value.

```bash
printf '%s\n' 'delete ERROR lines'
sed '/^ERROR /d' input/log.txt || exit 1
printf '%s\n' 'delete only matching prefix'
sed 's/^ERROR //' input/log.txt || exit 1
printf '%s\n' 'delete empty lines'
sed '/^$/d' input/config.txt || exit 1
printf '%s\n' 'address sees transformed text'
sed -n 's/^ERROR /FAIL /; /^FAIL /p' input/log.txt || exit 1
printf '%s\n' 'early stop after two lines'
sed -n '1,2p; 2q' input/log.txt || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
delete ERROR lines
INFO req-1 ok
delete only matching prefix
INFO req-1 ok
req-2 rate
req-3 timeout
delete empty lines
  name=demo  
key=a=b
address sees transformed text
FAIL req-2 rate
FAIL req-3 timeout
early stop after two lines
INFO req-1 ok
ERROR req-2 rate
```

`d` removes whole output records by skipping the rest of a cycle; an empty replacement removes only the prefix. `^$` matches an empty pattern space, not a line containing spaces. The subsequent regex address selects transformed FAIL text, even though none of the original lines began with FAIL. The preview uses `q`, which deliberately avoids reading all the input; it is unsuitable for a complete validation scan.

### Guided block 09 — Standard input, file operands and line numbering

GNU sed reads stdin without file operands; by default multiple input files are treated as a single stream. Compare last-line and line-2 addresses with and without GNU `-s`.

```bash
printf '%s\n' 'stdin via pipe'
printf 'x\ny\n' | sed 's/^/item:/' || exit 1
printf '%s\n' 'stdin via redirection'
sed -n '1p' < input/first.txt || exit 1
printf '%s\n' 'combined line 2'
sed -n '2p' input/first.txt input/second.txt || exit 1
printf '%s\n' 'separate line 2'
sed -s -n '2p' input/first.txt input/second.txt || exit 1
printf '%s\n' 'combined last'
sed -n '$p' input/first.txt input/second.txt || exit 1
printf '%s\n' 'separate last'
sed -s -n '$p' input/first.txt input/second.txt || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
stdin via pipe
item:x
item:y
stdin via redirection
a
combined line 2
b
separate line 2
b
d
combined last
d
separate last
b
d
```

`-s` changes the input address contract and range boundaries. The filename itself is not a sed address. Never assume one header per file will be removed with `1d` unless per-file processing is explicit. Use an admitted implementation and record order and file set. A producer can fail after emitting part of its stream; `pipefail` helps reveal this, as block 11 demonstrates.

### Guided block 10 — CRLF, missing final LF, Unicode and CSV boundaries

Inspect bytes using `od`; do not print unknown binary data. The UTF-8 example uses C.utf8 only if installed under that exact spelling; otherwise stop that optional subtest and mark it pending. The complete expected block below is for the admitted C.utf8 environment. No encoding conversion is performed.

```bash
printf '%s\n' 'CRLF anchor count'
sed -n '/^A$/p' input/crlf.txt | wc -l || exit 1
printf '%s\n' 'CR still present'
sed 's/^A/X/' input/crlf.txt | od -An -tx1 || exit 1
printf '%s\n' 'unterminated line'
sed 's/last/end/' input/no-lf.txt | od -An -tx1 || exit 1
printf '%s\n' 'C locale dot'
LC_ALL=C sed 's/./X/g' input/utf8.txt || exit 1
locales=$(locale -a) || exit 1
if grep -Fxq 'C.utf8' <<< "$locales"; then
  printf '%s\n' 'UTF-8 locale dot'
  LC_ALL=C.utf8 sed 's/./X/g' input/utf8.txt || exit 1
else
  printf '%s\n' 'UTF-8 subtest pending (locale unavailable)'
fi
printf '%s\n' 'CSV comma replacement (intentionally incorrect)'
sed 's/,/|/g' input/quoted.csv || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
CRLF anchor count
0
CR still present
 58 0d 0a 42 0d 0a
unterminated line
 65 6e 64
C locale dot
XXX
UTF-8 locale dot
XX
CSV comma replacement (intentionally incorrect)
id|notes
1|"a|b"
2|"line
continued"
```

CRLF retains CR before the ordinary line boundary, so `^A$` selects nothing. GNU sed 4.9 preserves the missing final LF for this single-input substitution (not a portable non-text guarantee). Aé has three UTF-8 bytes but two code points; in C locale `.` matches bytes here, in C.utf8 it matches valid decoded characters. The CSV transformation modifies a comma *inside* a quoted field as well as the delimiters. The input has four newline bytes but only three logical CSV records including its header. A format-aware parser must preserve quoted content and multiline records; the incorrect transformed CSV is a counterexample, not a recommended export. Confirming that output parses is insufficient if it contains the wrong values.

### Guided block 11 — Statuses, invalid scripts and partial output

Unlike grep, sed normally exits successfully even when a pattern is absent. Capture each command status immediately and keep diagnostic text separate from data. GNU sed 4.9 uses 1 for invalid command/syntax/regex, 2 for an input file that could not be opened, 4 for serious processing errors (these are not generic POSIX status codes). Inject a bounded producer failure; do not fill disks or interrupt real services.

```bash
if sed -n 's/NOT_PRESENT/X/p' input/log.txt > output/no-match.txt; then
  status=0
else
  status=$?
fi
printf 'no-match status=%s bytes=' "$status"; wc -c < output/no-match.txt || exit 1
if sed 's/[broken/X/' input/log.txt > output/bad-script.txt 2> output/bad-script.err; then
  status=0
else
  status=$?
fi
printf 'invalid-script status=%s\n' "$status"
[ "$status" -eq 1 ] && [ -s output/bad-script.err ] || exit 1
if sed 's/^ERROR /FAIL /' input/log.txt input/absent.txt > output/partial.txt 2> output/missing.err; then
  status=0
else
  status=$?
fi
printf 'missing-input status=%s partial-lines=' "$status"; wc -l < output/partial.txt || exit 1
[ "$status" -eq 2 ] && [ -s output/missing.err ] || exit 1
( set +o pipefail; (printf 'ERROR req-9 partial\n'; exit 7) | sed 's/^ERROR /FAIL /' > output/masked.txt; printf 'without-pipefail=%s\n' "$?" ) || exit 1
( set -o pipefail; (printf 'ERROR req-9 partial\n'; exit 7) | sed 's/^ERROR /FAIL /' > output/incomplete.txt; printf 'with-pipefail=%s stages=%s\n' "$?" "${PIPESTATUS[*]}" ) || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
no-match status=0 bytes=0
invalid-script status=1
missing-input status=2 partial-lines=3
without-pipefail=0
with-pipefail=7 stages=7 0
```

A failed input open can leave plausible-looking complete records from other inputs. A failed producer can also leave one well-formed transformed line. The diagnostic subshells intentionally end with a successful printf to display the experiment; a real pipeline must propagate its saved failure status rather than treat the diagnostic printf as success. `PIPESTATUS` and `$?` are expanded together immediately after the pipeline. Do not use a subsequent command before saving them. Keep partial outputs private and never publish them.

### Guided block 12 — Verification-first preview and staged-result failure test

The goal is a full normalized stream: three records, two altered prefixes, one unchanged INFO record. Publish only a lab-owned preview after checking exact bytes against the golden input. A deliberate failed producer must not replace that preview. This illustrates a narrow single-writer same-directory staging pattern; detailed durability and concurrency belong to file 37. No input file is modified.

```bash
( tmp=$(mktemp output/.preview.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  sed 's/^ERROR /FAIL /' input/log.txt > "$tmp" || exit 1
  cmp -s "$tmp" input/golden.txt || exit 1
  mv -T -- "$tmp" output/verified-preview.txt || exit 1
) || exit 1
printf 'input-lines='; wc -l < input/log.txt || exit 1
printf 'output-lines='; wc -l < output/verified-preview.txt || exit 1
printf 'input-bytes='; wc -c < input/log.txt || exit 1
printf 'output-bytes='; wc -c < output/verified-preview.txt || exit 1
printf 'FAIL-lines='; grep -c '^FAIL ' output/verified-preview.txt || exit 1
sha256sum output/verified-preview.txt > output/before.sha256 || exit 1
if ( set -o pipefail
     tmp=$(mktemp output/.preview.XXXXXX) || exit 1
     trap 'rm -f -- "$tmp"' EXIT
     if (printf 'ERROR req-9 partial\n'; exit 7) | sed 's/^ERROR /FAIL /' > "$tmp"; then
       cmp -s "$tmp" input/golden.txt || exit 1
       mv -T -- "$tmp" output/verified-preview.txt || exit 1
     else
       exit "$?"
     fi
   ); then
  printf 'unexpected success\n' >&2; exit 1
else
  status=$?
  [ "$status" -eq 7 ] || exit 1
  printf 'failed-stage status=%s\n' "$status"
fi
sha256sum -c output/before.sha256 || exit 1
sha256sum -c output/input.sha256 || exit 1
```

Expected stdout (illustrative; verify in your own environment):

```text
input-lines=3
output-lines=3
input-bytes=51
output-bytes=49
FAIL-lines=2
failed-stage status=7
output/verified-preview.txt: OK
input/colors.txt: OK
input/config.txt: OK
input/crlf.txt: OK
input/dots.txt: OK
input/first.txt: OK
input/golden.txt: OK
input/log.txt: OK
input/no-lf.txt: OK
input/paths.txt: OK
input/quoted.csv: OK
input/range.txt: OK
input/same.txt: OK
input/second.txt: OK
input/spaces.txt: OK
input/utf8.txt: OK
```

The two ERROR prefixes each shrink by one byte (ERROR is 5 ASCII bytes, FAIL is 4). Input 51 bytes becomes 49 bytes; the expected output remains three lines. The injected status 7 prevents the rename; the verified preview hash is unchanged. Both the successful and failure paths clean only their own temporary file during ordinary exit. The trust assumptions are a private single-writer directory, intended file destination, same filesystem, and no adversarial modifications. A rename is not a durability guarantee and this exercise is not a multi-file transaction. SHA-256 confirms equality to the previously recorded bytes, not semantic correctness; `cmp` against the independent golden result and the explicit invariants establish correctness for this fixture.

## 9. Verification and mathematical reasoning

### 9.1 Count what the contract defines

For an LF-terminated simple text stream with N physical lines, a full one-for-one transformation that preserves the number of line terminators should emit N lines. A filter that emits each selected line once and drops the rest has output line count M, where 0 ≤ M ≤ N. With automatic printing plus one explicit `p` per selected line and no other changes, output count = N + M. An early `q`, deletion, multiple explicit prints or inserted line breaks changes the equation. A successful exit cannot establish any of these invariants unless the output is inspected. `wc -l` is valid for these declared terminated fixtures, not arbitrary logical records.

For replacement of k nonoverlapping ASCII matches of fixed byte length a with a replacement of byte length b, with no other output changes:

```text
output_bytes = input_bytes + k × (b − a)
```

Worked example: log.txt lines have byte lengths 14, 17 and 20. Count explicitly including LF: `INFO req-1 ok` = 4+1+5+1+2+1 = 14; `ERROR req-2 rate` = 5+1+5+1+4+1 = 17; `ERROR req-3 timeout` = 5+1+5+1+7+1 = 20. Total = 51 bytes. With k=2, 51+2×(4−5)=49 bytes. These are the manually computed counts for the exact fixture. When reviewing the output, reconcile with the actual `wc -c`, not an assumed count. The selected-line rate is 2/3 ≈ 66.67%; it is a *log-line* fraction, not a failed request rate without a request-level contract and denominator.

For 100,000 records of 120 bytes (including each LF), the uncompressed size is 12,000,000 bytes = 12 MB ≈ 11.44 MiB. If 25,000 records have exactly one 5-byte prefix changed to 4 bytes, then output is 11,975,000 bytes (11.975 MB). A staged replacement retaining both source and preview requires at least their combined logical byte size, 23,975,000 bytes, plus filesystem allocation, evidence, metadata, possible previous output and processing overhead. These are estimates, not measured memory or disk guarantees.

### 9.2 Acceptance workflow

1. **Declare input contract:** known encoding, terminator, allowed record grammar, bounded record length, expected selection and transformation policy; define missing/invalid input behavior before running.
2. **Inventory and inspect:** version, locale, authorized paths, sizes, counts, representative previews and original hashes. Inspect all records where required for correctness; sampling is not validation.
3. **Predict:** hand-build an oracle for small inputs; for larger tasks use an independently implemented check or explicit invariants. Include unchanged lines and counterexamples (ERRORCODE, INFO mentioning ERROR, missing final newline, empty input).
4. **Run with safe destinations:** keep raw files immutable, separate stderr, record exit statuses and stop on a required failure. A no-match substitution may legitimately produce zero changed records.
5. **Compare:** use `cmp` for exact fixture outputs; check count, schema or grammar, changed and unchanged regions, and original hash. Compare independently rather than generating an "expected" file using the same program.
6. **Release only verified results:** private staging, same-filesystem rename if authorized, no overwrite of original input. Retain previous valid output on pre-publication failure. Log limitations and version settings, not secret contents.

### 9.3 Engineering reasoning: scope versus match

Suppose the log prefix contract is `LEVEL SPACE REQUEST_ID SPACE MESSAGE` and only the LEVEL field may change. `s/ERROR/FAIL/g` is too broad: `INFO req-4 contains ERROR` would have its message changed. `/^ERROR/s/ERROR/FAIL/p` selects a broader prefix than `^ERROR ` and suppresses unselected lines under `-n`. `s/^ERROR /FAIL /` is suitable for the stated simple contract; separately validate every line before claiming success on unknown input. If tabs are permitted in place of the space, decide how they should be preserved rather than silently normalizing them. Do not claim a syntactic match validates the severity domain or the existence of a request ID.

### 9.4 Resource and performance trade-offs

A simple sed transformation typically processes a line at a time; it does not need to load the entire input before producing output. It still must read the input for a full scan and store current working data, regex state and I/O buffers. Memory depends on maximum record length, regex and script; multi-line accumulation and hold-space use can increase it. Repeated substitutions or inefficient patterns can be CPU-intensive; do not assume linear-time behavior for arbitrary expressions. Backreferences and pattern complexity matter. One very long line can be expensive even for a small number of records. Buffered pipes can block when a consumer is slow. A producer whose consumer stops early may receive SIGPIPE; the exact observed status depends on runtime and scheduling. Preview early termination differs from full validation. A successful sed stage can emit incomplete data when the producer fails. Detailed profiling, signal policy and resource estimation are owned by later lessons 35–38 and the performance module.

## 10. Portability and structured-data boundaries

| Area | Baseline practice | Important distinction |
|---|---|---|
| GNU/Linux | `sed --version`, local `man sed` | GNU extensions must not be assumed on BusyBox/BSD. |
| BRE/ERE | Quote constant patterns, use explicit `-E` for ERE where supported | Older POSIX utility specs list BRE only; not every historical binary supports `-E`. |
| Locale | Pin C for declared ASCII fixtures; test valid UTF-8 separately | Locale changes classes, ranges and multibyte matching, not the encoding of files. |
| Line endings | Inspect bytes before using `$` | CRLF leaves CR in ordinary pattern space; don't normalize blindly. |
| Missing final LF | Require terminated text where a portable contract matters | GNU behavior on nonterminated input is not an all-platform guarantee. |
| File operands | Record ordering and per-file policy | GNU `-s`, `--sandbox`, `--debug`, `-z`, `-u` are extensions. |
| Exit status | Test zero versus nonzero, classify documented GNU codes when admitted | POSIX guarantees failure as nonzero, not every specific GNU code. |
| CSV/JSON/YAML | Use parser for structure-aware edits | Sed cannot generally identify quoted, escaped or nested fields. |

WSL, containers and cloud shells may package different tools, and mounted filesystems may have different permissions, locking, links and rename behavior. A simple stream script does not depend on privileged access, but resource limits, trusted working paths and input authorization still matter. Do not download random sed scripts. GNU `--debug` can show the working text and script; never run on actual credentials or private logs. Do not use the execution/write-capable sed commands in this course until their implications have been reviewed. In later tasks format-aware CSV/JSON utilities own schema-preserving transformations. A raw regex redaction cannot prove all confidential information has been removed; the next lesson and lab use only synthetic supported formats.

## 11. Troubleshooting playbook

| Symptom | Likely cause | Controlled investigation |
|---|---|---|
| Every matching line appears twice | `p` plus auto-print | Trace one cycle; test `-n` and exact output count. |
| No output, exit 0 | `-n` without explicit print or no substitution match | Test known positive and negative input. |
| Only first match changes | Default `s` behavior | Compare `s///` and `s///g` on three occurrences. |
| Unexpected matches | Unescaped dot, unanchored pattern, wrong dialect | Write a positive/negative corpus; specify BRE or ERE. |
| `s` fails to parse | Delimiter missing or unescaped in script | Use static quoted script and alternate delimiter. |
| Literal ampersand becomes matched text | Replacement syntax | Test a synthetic literal `\&` replacement. |
| Range unexpectedly includes EOF | No closing marker; range state remains active | Inspect marker grammar independently, including same-line and repeated markers. |
| CRLF anchor never matches | CR retained | Inspect via `od`, confirm line ending contract. |
| Unicode dot yields wrong count | C locale or invalid encoding | Check encoding and locale, compare bounded valid fixture. |
| File empty after redirection | Source and destination were identical or output suppressed | Do not repeat; preserve remaining evidence, restore only from verified backup if authorized. |
| Partial output with exit 2 | Missing file among operands | Inspect stderr and manifest; reject partial result. |
| Pipeline returns 0 after producer failure | Last-stage status masking | Use `pipefail` and immediate `PIPESTATUS` capture. |
| Correct count but wrong values | Count-only validation | Compare bytes and field invariants using independent oracle. |
| CPU or memory unexpectedly grows | Long lines, complex regex, multi-line buffers | Stop bounded run; reduce fixture size and inspect script. |

Debugging discipline: reproduce in a fresh, tiny, known input; inspect the shell argument boundary; isolate one address or one substitute expression; trace pattern-space state and expected output; compare with the local manual; inspect statuses separately; expand only after the small test passes. Do not debug on a production file by running `sed -i` or repeatedly changing the original. No remediation step should destroy the evidence you are trying to diagnose.

## 12. Real-world engineering applications

| Context | Suitable bounded use | Guardrail |
|---|---|---|
| Software engineering | Produce a preview of a controlled prefix migration in a generated text fixture | Review diff/byte oracle, do not modify repository blindly. |
| Data engineering | Normalize a known line-oriented input before parser ingestion | Validate input grammar; keep raw dataset. |
| DevOps and SRE | Select a synthetic incident section between markers | Missing terminator is not detected automatically; do not expose real log data. |
| Platform engineering | Transform approved plain-text report labels | Preserve tool versions and deterministic locale. |
| ML engineering | Standardize a documented label prefix in a synthetic manifest | Preserve identifiers and labels outside the scope; validate duplicates/conflicts separately. |
| MLOps and GenAI | Prepare a text-only diagnostic view of synthetic inference logs | Use JSON-aware parsing for real structured inference events; do not infer request failure rates from line counts. |
| Backend and distributed systems | Produce local debugging summaries of known event formats | Do not treat local stream rewriting as distributed consistency or an observability platform. |

Readability matters: a short explicit address plus substitution is usually maintainable. A large, highly escaped multi-stage script may be better expressed in a general-purpose language or format-aware tool. Choosing a different tool is an engineering decision, not a failure to master sed. The cost of a silent transformation error may exceed the runtime savings of a faster one-liner.

## 13. Independent practical exercises (attempt before requesting solutions)

Use a fresh private sandbox with your own synthetic fixture for each exercise. Declare grammar, expected output and error policy before coding. Do not modify the guided input files. The goals and acceptance conditions are provided, not complete solutions.

1. **Numeric selection:** Create seven lines with unique labels. Emit lines 2–4 and the last line in separate commands. Verify exact membership and count. Explain the effect of omitting `-n`.
2. **Prefix normalization:** Create six lines including `ERROR req-1`, `INFO req-2 ERROR`, `ERRORCODE req-3`, and three other labels. Change only the exact ERROR prefix followed by a space. Keep all lines; prove unchanged message content with a hand-authored expected file.
3. **Range reasoning:** Create two valid marker regions, an unrelated prefix and suffix, and a second fixture with an unclosed marker. Extract the valid regions; separately detect and report incomplete structure. Do not treat sed's success alone as proof of balanced markers.
4. **Occurrence selection:** Design three lines with zero, two, and four repeated nonoverlapping substrings. Produce separate outputs for first, all and third occurrence. Predict replacements and output-line counts independently.
5. **Literal punctuation:** Include `a.b`, `a+b`, `a/b` and a near match. Replace only the intended exact substring; show why an unescaped regex can overmatch. Use a separator appropriate to the expression.
6. **Selective printing:** Reproduce the distinction between standalone `p`, `s///p`, default printing and `-n`. For each test give a trace table, including an identical replacement that still succeeds.
7. **Delete versus empty:** Include empty, whitespace-only and ordinary lines. Remove only the declared empty lines; separately produce a stream in which a selected substring disappears but its record remains. Verify LF counts and bytes.
8. **Multi-input address behavior:** Build two files with distinct headers and data. Compare cumulative numeric addresses and admitted per-file handling. Show an input-missing negative case and identify any partial output.
9. **Encoding and parsing boundary:** Produce an ASCII CRLF fixture and a UTF-8 fixture; use hex evidence to explain anchor and character semantics. Create a CSV quoted-comma fixture and show why a raw replacement changes its field value. Do not use a broken CSV transformation as the solution.
10. **Verification and failure:** Define a tiny full-stream normalization with an independent golden output. Stage into a private destination; verify counts, exact bytes and source integrity. Inject both a producer failure and a semantic validation failure. Prove neither replaces a prior verified preview. Repeat a successful run and check byte equality; explain why this is not a crash-durability test.

## 14. Technical reasoning questions

Attempt without running commands first. Use a new small fixture to verify any uncertain answer, then explain the mechanism in your own words.

1. What is a sed script, and how does it differ from a regex?
2. What is pattern space? What happens to the normal input LF before matching?
3. Why is an address different from the regex inside a substitution?
4. Why can a later address match text that was absent in the original input line?
5. What happens if a range opens but its closing regex never matches?
6. Why does `sed -n '/X/,/X/p'` not necessarily select only lines containing X?
7. How do numeric addresses behave when two files are supplied? What changes under GNU `-s`?
8. What does `s/red/R/g` do with a line containing three nonoverlapping matches? How does `s/red/R/2` differ?
9. Why is `s/a.b/X/` not literal-period matching?
10. What happens when a successful substitution inserts the same bytes as the matched text and has a `p` flag?
11. For six LF-terminated lines, three selected by `/re/p`, how many output lines appear with and without `-n`, assuming no other commands?
12. How does `d` differ from replacing a substring with an empty replacement?
13. Why can `$` fail to match an expected CRLF line boundary?
14. Why might `.` replace a different number of units under C and a UTF-8 locale?
15. Why does sed exit zero when a search pattern is absent? How would you prove the required substitution happened?
16. A producer exits 7 after emitting one record and sed exits 0. What is the status with and without Bash `pipefail`, and why is the result incomplete?
17. A declared dataset of 2,000 100-byte records contains 400 occurrences of a 6-byte prefix replaced by a 3-byte prefix. Calculate output size and the minimum combined logical size of source and preview; state assumptions.
18. Why is a successful CSV transformation using `sed 's/,/|/g'` insufficient evidence of correct conversion? Which tool category should own this job?

## 15. Evidence, mastery gate, cleanup and downstream handoff

Maintain a sanitized evidence record (one per task) with task ID, exact command or script, input grammar and file inventory, execution environment, utility version and locale, expected stdout/stderr/status, observed values, comparison method, hash evidence, limits, and remediation. Record any unavailable tool as pending. Record byte-level results when text display is ambiguous. Do not fabricate execution evidence or include real logs/secrets. A proposed file-level gate (not a new formal curriculum threshold) is: all mandatory guided outputs correct in an admitted environment, original fixture integrity preserved, independent exercises 1–10 complete with their declared acceptance tests, and all reasoning questions defensible without copying an AI answer. Where a locale test is unavailable, theory can continue but corresponding live portability evidence is pending. Any unexpected modification, unclassified pipeline failure, incorrect record count or invalid output blocks practical mastery until corrected and reassessed.

After the lesson, keep the evidence in an authorized location and remove only files and directories you created according to the stage's safe cleanup policy. Do not run broad recursive deletion or assume a variable points to the lab without inspecting it. The staging trap handles normal exit for a single owned temporary file; it cannot guarantee cleanup after SIGKILL, power failure or an adversarial process. If a test fails, preserve original inputs and previous valid preview, capture sanitized diagnostics, identify root cause, fix and rerun on a fresh fixture.

**Key takeaways:** sed is a stream editor that modifies a working buffer. Addresses select command application; substitution chooses matched text; automatic and explicit output are separate. A successful command or syntactically plausible result is not proof of data correctness. The safest workflow is known input contract, bounded transformation, separate output, independent validation, and explicit failure handling.

**Next scheduled lesson:** [14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md](14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md). It deepens replacement expressions and transformation composition, redaction limitations, and safe file-editing practices. Lab 02 integrates regular expressions and synthetic redaction after file 14. Subsequent AWK lessons provide computation and aggregation; structured-data and reliability lessons deepen parsing, pipeline failures and publication. Do not skip the current mastery gate merely because the next lesson exists.
