# Uniq: Counts and Deduplication After Sorting

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/`  
**File:** `11-uniq-counts-and-deduplication-after-sorting.md`  
**Version:** 1.0 — reviewed learning candidate  
**Suggested study time:** 4–6 hours, including independent practice. This is a proposed pacing guide, not a deadline.

## 1. Purpose and learning path

A dataset may contain repeated measurements, retry-generated events, duplicate imports, repeated text, or conflicting records sharing an identifier. Removing repetitions without understanding what they mean can destroy valid data. This lesson develops the ability to count and investigate duplicate lines, select an appropriate equality rule, and prove that any proposed deduplication preserves the records required by the data contract.

You will learn theory → trace by hand → controlled demonstrations → independent tasks → mastery review. Do not advance merely because the commands run.

Prerequisites: [File 08 — field extraction](08-cut-delimiters-fields-and-character-ranges.md), [File 09 — sorted inputs and joins](09-paste-join-and-comm-with-sorted-inputs.md), [File 10 — sorting](10-sort-numeric-human-version-key-and-stable-sorting.md), and [File 02 — counting](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md). Review line endings and locale in [File 01](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md). Reuse safe execution, pipes, exit statuses and quoting from module 01 and checksums from module 02. Before continuing, explain why a numeric key comparison differs from full-line comparison; predict the effect of sorting `b,a,b`; demonstrate `wc -l` on a final unterminated line. If unable, revisit those lessons.

This lesson completes SC03. Later SC04 teaches transformation, SC05 teaches general keyed aggregation, SC08 teaches format-aware parsing, and SC10 teaches robust validation and publication. Lab 03 and the transaction and ML profiling projects reuse this audit. Do not implement database-level entity resolution, model-data leakage detection systems, distributed deduplication or advanced orchestration here.

## 2. What exactly is a duplicate?

An input line is a physical unit delimited by LF in the ordinary mode. A record is the logical unit defined by the format. A key is one or more values chosen to identify a record or group. Equality is a contract, not a universal property.

| Equality contract | Example | Appropriate decision |
|---|---|---|
| Exact line bytes, excluding LF | `r1:cat` and `r1:cat` | Candidate exact copies |
| Same identifier | `r1:cat` and `r1:dog` | Investigate conflict; retain both pending policy |
| Same payload, different identifiers | `r1:cat` and `r2:cat` | May be legitimate distinct observations |
| Case-insensitive text | `INFO` and `info` | Equal only if the contract says case is irrelevant |
| Numerically equal key | `01` and `1` | May be equal numbers, but not necessarily equal IDs |
| Repeated event | Two identical error messages | Usually preserve occurrences for frequency analysis |

A *duplicate group* contains more than one equivalent member. A *singleton* contains one. A *representative* is the member retained by a rule. An *excess occurrence* is any member beyond the one retained in a one-per-group policy. These terms must be attached to a specific comparison and grouping scope. Do not call every repetition invalid.

For example, three legitimate purchases could have identical amounts. Removing two just because amount matches changes the revenue total. Likewise repeated AI inference error events may represent different requests or retries. A log message is not a transaction identifier. For supervised learning, identical features with different labels could be annotation conflicts or genuine ambiguity; do not arbitrarily choose a label. Dataset suitability requires later statistical and domain checks.

## 3. How `uniq` works internally

`uniq` compares consecutive input lines using a selected comparison rule. It retains the first full line of a run as a candidate output, counts the run as needed, and finalizes it when a different line arrives or input ends. It does not look up every previously seen value in a global dictionary. Think of a queue of adjacent groups, not a database unique index.

```text
input:     a  a  b  a  a  c
runs:      [a a] [b] [a a] [c]
counts:      2    1    2    1
uniq:        a    b    a    c
sort:      a  a  a  a  b  c
runs:      [a a a a] [b] [c]
counts:        4      1   1
```

Trace `a,b,a`: the first `a` run ends at `b`; the `b` run ends at the last `a`; EOF finishes the third run. No global repetition is removed. Trace `a,a,b`: run lengths 2 and 1, representatives `a` and `b`. An empty input has zero runs. An empty *line* is still a line. A file containing two LF bytes has two empty lines in one adjacent run.

Conceptual algorithm for representative/count modes: read first line if available; establish comparison value; read next line; if equal increment count, otherwise emit previous run according to the selected mode and start another; at EOF emit the pending group. The real utility uses input buffers and implementation-specific optimizations; the conceptual algorithm is not source-code pseudocode for every option. GNU `-D` emits repeated members rather than just a representative. `uniq` does not guarantee a constant byte footprint for arbitrarily long records; the amount of line data retained depends on maximum record size, not only number of runs. A sorted stream can be processed incrementally; the preceding sort may require memory, temporary disk and completion of its input.

## 4. Syntax, operands and comparison rules

General syntax: `uniq [OPTION]... [INPUT [OUTPUT]]`. Without INPUT it consumes stdin. `-` as INPUT selects stdin. One input and optionally one output are supported; two path operands are NOT two inputs. Prefer stdout or a new explicitly named output using redirection in a private workspace; never select the same input and output, even via different names or links. `uniq` is not a multi-file reader; if combining files intentionally, concatenate under a declared framing and header policy and check every stage.

| Option | Meaning | Compatibility |
|---|---|---|
| no option | One first representative per adjacent equal run | POSIX |
| `-c` | Prefix each run representative with its total run size | POSIX |
| `-d` | One representative from each run of size at least two | POSIX |
| `-u` | Only runs of size one | POSIX |
| `-f N` | Skip first N blank-separated fields for comparison | POSIX |
| `-s N` | Skip first N characters after field skipping | POSIX intent; verify multibyte behavior |
| `-i` | Ignore case differences | GNU extension |
| `-w N` | Compare at most N characters after skipping | GNU extension |
| `-D` | Emit all members of repeated runs | GNU extension |
| `--group` | Display every run, separated by an empty line by default | GNU extension |
| `-z` | Use NUL rather than LF record terminators | GNU extension |
| `--help`, `--version` | Inspect local implementation | GNU conventions |

GNU supports combinations such as `-c -d`, but portable POSIX syntax presents `-c`, `-d` and `-u` as alternatives; verify combined options in the local implementation. `-D` and `--group` have option-combination restrictions; do not mix arbitrary display modes. Counts are padded for presentation; parse with a declared output grammar rather than assuming column positions. `-c` counts total occurrences in the run, including the representative. It does not count only excess duplicates. `-u` is NOT the same operation as default `uniq` or `sort -u`: a repeated group disappears entirely under `-u`.

`-f` uses blanks (usually space and tab), not an arbitrary delimiter; the field definition includes leading blanks before a nonblank sequence. Skipping a field does not strip whitespace from the remaining comparison string. There is no `uniq -t ':'`. `-s` skips positions, not a substring; `-w` limits a comparison prefix. Output remains the original full representative, not only the compared text. `-f` is applied before `-s`. Skipping too much can make unrelated short lines compare as empty. In GNU, `-w 0` compares zero characters and therefore merges every adjacent line under the default mode. Do not use it accidentally.

POSIX describes character-based skipping; check exact versions and locale on non-ASCII data. Case folding, character width and collation depend on locale and implementation. `LC_ALL=C` is the declared byte-oriented contract for this lesson, not a linguistic normalization rule. UTF-8 graphemes can span multiple code points; neither `-s` nor `-w` means skip a user-perceived character or screen column. Canonically equivalent Unicode strings, trailing spaces, CRLF, case and numeric spellings are not automatically the same byte string. Do not normalize them without authorization and a format contract.

Exit status 0 means the utility completed; nonzero indicates error. An empty result from `-d` or `-u` may be exactly correct. It is not a grep-style no-match status. Successful execution does not prove intended comparison, input completeness, or acceptable data loss.

## 5. Practical admission and synthetic fixtures

Use an authorized ordinary-user Bash session in a private, guest-native Linux workspace. No sudo, host-mounted important data, real logs, secrets or untrusted files. A VM or WSL Linux filesystem is suitable if admitted and checked; container must be isolated and not root. Inspect `id -u`, `pwd -P`, `df -h .`, `df -i .`, available memory and `locale -a`. Stop if the environment does not satisfy the stage safety policy. Use trusted installed GNU Coreutils, Bash and cmp (diffutils); inspect `uniq --version`, `sort --version`, `man uniq`, `man sort` or their `--help`. Do not install anything on a primary system without consent. Keep fixture input below 1 MiB, generated tests below 10 MiB, scratch below 100 MiB, and a proposed 10-second bound per individual command where practical. Those are admission budgets, not enforcement by `sort` or `uniq`; use appropriate external isolation for unfamiliar workloads. No benchmark is required. Use one dedicated Bash session, run blocks sequentially, stop on unexpected failure, compare the outputs, and never run the setup twice in the same workspace. Expected stdout is a learning oracle, not evidence of your own execution. Record stderr and exit status separately.

### Guided block 01 — Create a private fixture workspace

```bash
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'non-root required' >&2; exit 1; fi
for tool in id uniq sort cut wc cmp sha256sum mktemp mkdir mv rm od grep cat; do
  command -v "$tool" >/dev/null || exit 1
done
case "$(uniq --version)" in *'GNU coreutils'*) ;; *) exit 1;; esac
case "$(sort --version)" in *'GNU coreutils'*) ;; *) exit 1;; esac
umask 077
lab=$(mktemp -d ./uniq-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output || exit 1
export LC_ALL=C
set -o pipefail
printf 'a\nb\na\na\nc\nb\n' > input/runs.txt || exit 1
printf 'a\na\nb\nc\nc\nc\n' > input/sorted.txt || exit 1
printf '1 east\n2 east\n3 west\n4 west\n' > input/fields.txt || exit 1
printf '01:INFO\n02:INFO\n03:WARN\n' > input/prefix.txt || exit 1
printf 'INFO one\nINFO two\nWARN one\n' > input/width.txt || exit 1
printf 'INFO\ninfo\nWARN\nwarn\n' > input/case.txt || exit 1
printf 'a\r\na\na\r\n' > input/endings.txt || exit 1
printf 'a\na' > input/no-final-lf.txt || exit 1
printf '\n\n' > input/blank.txt || exit 1
: > input/empty.txt || exit 1
printf '2 red\n02 blue\n2 red\n10 green\n' > input/numeric.txt || exit 1
printf 'r2:dog\nr1:cat\nr2:dog\nr1:dog\nr3:cat\n' > input/labels.txt || exit 1
printf 'ERROR\nINFO\nERROR\nWARN\nERROR\nINFO\n' > input/levels.txt || exit 1
printf 'id,note\n1,"x\ny"\n2,"x\ny"\n' > input/quoted.csv || exit 1
printf '\303\251x\n\303\252x\n' > input/utf8.txt || exit 1
printf 'file\nname\0other\0file\nname\0' > input/names.nul || exit 1
sha256sum -- input/* > output/input.sha256 || exit 1
printf 'fixtures='; wc -l < output/input.sha256
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
fixtures=16
```

The fixture names are fixed, trusted and simple. The NUL-framed data contains an embedded newline, not an actual filename traversal. All inputs are immutable after setup. Check `pwd -P` before each block. Use stdout for inspection and separate named output files where required. The manifest records byte equality against the original test fixtures, not their semantic validity. If an input changes, restart in a new sandbox rather than rewriting its checksum to hide the change.

## 6. Adjacent runs and frequency modes

Predict five runs for `a,b,a,a,c,b`: lengths 1,1,2,1,1. Do not count distinct values yet. The default command leaves `a,b,a,c,b`. The repeated run is the middle pair of `a`s; the first `a` is a singleton under adjacent scope. The two `b`s are singleton runs even though b occurs twice globally.

### Guided block 02 — Trace adjacent runs and count total run sizes

```bash
uniq input/runs.txt
printf '%s\n' 'run counts'
uniq -c input/runs.txt
printf '%s\n' 'repeated runs'
uniq -d input/runs.txt
printf '%s\n' 'singleton runs'
uniq -u input/runs.txt
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
a
b
a
c
b
run counts
      1 a
      1 b
      2 a
      1 c
      1 b
repeated runs
a
singleton runs
a
b
c
b
```

The sum of run sizes is six. Five adjacent groups remain. One adjacent excess occurrence would be removed, not the three global excess occurrences. Counting repeated groups (`uniq -d ... | wc -l`) is not the same as counting all records belonging to those groups or calculating removable duplicates. Count stdout only when the pipeline status is valid.

### Guided block 03 — Distinguish representatives, repeated members and singletons

```bash
printf '%s\n' 'representatives'
uniq input/sorted.txt
printf '%s\n' 'one per repeated group'
uniq -d input/sorted.txt
printf '%s\n' 'all members of repeated groups'
uniq -D input/sorted.txt
printf '%s\n' 'singletons'
uniq -u input/sorted.txt
printf '%s\n' 'repeated group sizes'
uniq -c -d input/sorted.txt
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
representatives
a
b
c
one per repeated group
a
c
all members of repeated groups
a
a
c
c
c
singletons
b
repeated group sizes
      2 a
      3 c
```

Here there are six rows, three groups, two repeated groups, five records in repeated groups, and three excess occurrences. `-D` includes all five repeated-group members including potential representatives. It does not identify which three records should be removed. GNU `--group` displays singleton groups too, with separating blank lines; blank input lines can make these visual separators ambiguous, so do not treat it as a robust machine-readable framing format.

## 7. Comparison slices: fields, characters and case

Use skipping only when the declared comparison value occupies the indicated suffix/prefix and equivalent values are adjacent. For `1 east` and `2 east`, skipping one field compares the same suffix ` east`. For `01:INFO` and `02:INFO`, skipping three positions compares `INFO`. A prefix-width rule compares only the leading characters and can accidentally group unlike values; for example `INFO one` and `INFO two` compare equal at width 4. These options do not extract records or split CSV. Keep the original data for audit.

### Guided block 04 — Observe how comparison keys change while output stays intact

```bash
printf '%s\n' 'field skip'
uniq -c -f 1 input/fields.txt
printf '%s\n' 'character skip'
uniq -c -s 3 input/prefix.txt
printf '%s\n' 'prefix width'
uniq -c -w 4 input/width.txt
printf '%s\n' 'case-insensitive runs'
uniq -c -i input/case.txt
printf '%s\n' 'zero compared characters'
uniq -c -w 0 input/width.txt
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
field skip
      2 1 east
      2 3 west
character skip
      2 01:INFO
      1 03:WARN
prefix width
      2 INFO one
      1 WARN one
case-insensitive runs
      2 INFO
      2 WARN
zero compared characters
      3 INFO one
```

Why the original lines matter: field skipping above drops the records beginning `2` and `4` in default output despite their distinct leading values. That is not safe if those are unique request IDs. If a sort key is different from the comparison slice used by `uniq`, equal comparison values need not become adjacent. For reliable grouping, explicitly derive a simple canonical comparison key under a validated grammar, sort those keys consistently, and count them. Do not derive a lossy key and discard source records as a side effect.

## 8. Global exact-line deduplication after sorting

When reorder is acceptable, sorting whole lines under C collation makes identical byte lines adjacent. Then `uniq` can count or filter whole-line groups globally. Set locale for the entire pipeline, not only one command; `LC_ALL=C sort ... | uniq ...` alone changes the locale for sort, not necessarily uniq. Our setup exported the locale for both. Keep header rows separate; don't sort headers into the data. Pin both record framing and comparator. This use of `sort` is not key-specific.

### Guided block 05 — Compare raw and globally sorted counts

```bash
printf '%s\n' 'global counts'
sort input/runs.txt | uniq -c || exit 1
printf '%s\n' 'global repeats'
sort input/runs.txt | uniq -d || exit 1
printf '%s\n' 'global singletons'
sort input/runs.txt | uniq -u || exit 1
sort input/runs.txt | uniq > output/distinct.txt || exit 1
sort -u input/runs.txt > output/distinct-sort-u.txt || exit 1
cmp output/distinct.txt output/distinct-sort-u.txt || exit 1
printf '%s\n' 'exact-line results agree'
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
global counts
      3 a
      2 b
      1 c
global repeats
a
b
global singletons
c
exact-line results agree
```

The global counts are a=3, b=2, c=1. Five records participate in repeated groups; excess is 2+1=3; the three representatives are sorted. This result is not chronological order. The original input was a,b,a,a,c,b. Stable sorting only preserves relative order within equal sort keys, not the original order across distinct keys. If first-seen order matters, preserve source position and design an explicit order-preserving solution later (e.g. a validated stateful grouping approach); do not claim a sort pipeline preserves it. Such a solution may require memory growing with distinct keys.

## 9. Why `sort -u` and `sort | uniq` are not interchangeable

With C locale, the default full-line comparator and consistent LF framing, `sort -u` and `sort | uniq` remove identical whole lines. Once sort uses other comparison rules, `-u` uses those rules to decide equality and disables last-resort full-line comparison. Ordinary `uniq` still examines the complete adjacent lines. Numeric strings such as 02 and 2 can compare equal while text and payload differ. Sorting on one field does not mean the entire record is duplicate. `sort -s` alone does not remove anything. In GNU `sort -u` retains the first of equal-key records under its documented comparison; this is a mechanism, not permission to keep the first conflicting record.

| Input | Numeric key | Full line identity |
|---|---:|---|
| `2 red` | 2 | distinct from `02 blue` |
| `02 blue` | 2 | distinct from `2 red` |
| `2 red` | 2 | duplicate of first row |
| `10 green` | 10 | distinct |

Expected: full-line dedup after numeric sorting retains three lines. Numeric-key uniqueness retains two. If these strings are identifiers, collapsing 02 and 2 is likely incorrect.

### Guided block 06 — Compare numeric and stable-key uniqueness

```bash
printf '%s\n' 'numeric then exact uniq'
sort -n input/numeric.txt | uniq || exit 1
printf '%s\n' 'numeric-key unique'
sort -n -u input/numeric.txt || exit 1
printf '%s\n' 'stable numeric sort, no removal'
sort -s -n input/numeric.txt || exit 1
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
numeric then exact uniq
02 blue
2 red
10 green
numeric-key unique
2 red
10 green
stable numeric sort, no removal
2 red
02 blue
2 red
10 green
```

Notice that stable sorting can leave identical full records separated by a different record with the same numeric key. Thus `sort -s -n | uniq` is not a universal exact dedup method. To globally compare exact lines, sort by whole lines under the chosen exact contract. Conversely, to audit a key, explicitly project that key and count all occurrences, preserving raw records for review.

## 10. Line endings, empty input, Unicode and NUL framing

Under C locale LF is the separator, not part of the compared line contents. A CR preceding LF remains data. `a` and `a` differ. When inspecting bytes use `od -An -tx1` rather than dumping unusual characters to the terminal. GNU `uniq` on this implementation supplies a final LF when emitting an unterminated input line; this is not a byte-identical file-copy tool or a normalization guarantee for every platform. The POSIX text-file contract ordinarily expects terminated lines. Empty files and blank records differ; `wc -l` counts LF, not logical records. UTF-8 encodings require a validated locale and implementation before character skipping; in C byte-based comparison, skipping one byte of a two-byte character leaves the remaining byte. Optional UTF-8 test: if `locale -a` lists `C.utf8`, run `LC_ALL=C.utf8 uniq -s 1 input/utf8.txt` and inspect the actual bytes. Compare with C behavior and consult your utility's version. Don't infer grapheme support. The tested required block uses only the C locale.

### Guided block 07 — Inspect edge cases and successful empty output

```bash
printf '%s\n' 'CRLF versus LF'
uniq input/endings.txt | od -An -tx1 || exit 1
printf '%s\n' 'missing final LF'
uniq input/no-final-lf.txt | od -An -tx1 || exit 1
printf 'empty output bytes='; uniq input/empty.txt | wc -c || exit 1
printf '%s\n' 'blank line run count'
uniq -c input/blank.txt | od -An -tx1 || exit 1
printf '%s\n' 'C locale skip one byte'
uniq -s 1 input/utf8.txt | od -An -tx1 || exit 1
if uniq -d input/case.txt > output/no-repeats.txt; then
  printf 'no-repeats bytes='; wc -c < output/no-repeats.txt
else exit 1; fi
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
CRLF versus LF
 61 0d 0a 61 0a 61 0d 0a
missing final LF
 61 0a
empty output bytes=0
blank line run count
 20 20 20 20 20 20 32 20 0a
C locale skip one byte
 c3 a9 78 0a c3 aa 78 0a
no-repeats bytes=0
```

An embedded newline may be part of a filename, so LF-separated filename lists are ambiguous. GNU `sort -z | uniq -z` preserves NUL-framed records provided both stages agree about the delimiter. It does not make unsafe filesystem actions safe; this demonstration only counts synthetic byte strings. Do not store NUL records in shell variables or print arbitrary names directly to a terminal. Use an appropriate byte-oriented consumer. For actual traversal reuse upstream `find` safety and defer bulk execution to SC06.

### Guided block 08 — Compare NUL-delimited records without losing embedded newlines

```bash
sort -z input/names.nul | uniq -z > output/names-distinct.nul || exit 1
printf '%s\n' 'deduplicated NUL stream'
od -An -tx1 output/names-distinct.nul
printf 'bytes='; wc -c < output/names-distinct.nul
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
deduplicated NUL stream
 66 69 6c 65 0a 6e 61 6d 65 00 6f 74 68 65 72 00
bytes=16
```

Two names survive: the 9-byte `file` + LF + `name` string, followed by NUL (10 bytes total), and `other` plus NUL (6 bytes). Input size 10+6+10=26 bytes, output 16 bytes; 10-byte reduction. Do not calculate record count by `wc -l` on these NUL streams. Avoid mixed framing, and never use `-z` as a substitute for a format-aware CSV or JSON parser.

## 11. Frequency analysis and reconciliation mathematics

Let N be accepted input records, G distinct groups under the declared global equality, n_i each group size, R groups with n_i ≥ 2, S singleton groups, P total records belonging to repeated groups, and E excess records if one representative survives each group. Then:

- N = sum(n_i); G = R + S; N = P + S; E = N − G = P − R.
- Excess occurrence percentage = 100 × E / N, for N > 0. This is not the same as percentage of records in repeated groups (100 × P / N).
- For an empty accepted dataset N=0, counts are zero but a percentage with denominator zero is undefined; report N/A, not zero percent.
- If malformed rows are present, separately reconcile raw logical records = accepted + rejected; exclude a header only under the declared schema. Never silently drop invalid records.

Worked example: the six level entries have ERROR=3, INFO=2, WARN=1. N=6, G=3, R=2, S=1, P=5, E=3. Excess fraction 50%; repeated-group membership 83.33%; ERROR event share 50%. The latter is not request failure rate because this data has no request-level denominator. These repeated labels are expected, not data loss candidates. Frequency is a report, not a deduplicated event stream.

Rank by descending count and use an explicit tie-break. Here the labels are ASCII single tokens, so sort's whitespace key fields are safe; arbitrary labels containing spaces require a different report grammar. The output of `uniq -c` is padded human-readable text, not a generic structured serialization.

### Guided block 09 — Build a frequency report and reconcile independent totals

```bash
sort input/levels.txt | uniq -c > output/level-counts.txt || exit 1
sort -k1,1nr -k2,2 output/level-counts.txt > output/level-ranked.txt || exit 1
cat output/level-ranked.txt || exit 1
printf 'input records='; wc -l < input/levels.txt
printf 'distinct groups='; wc -l < output/level-counts.txt
printf 'count sum='; total=0
while read -r n level; do
  case "$n" in ''|*[!0-9]*) exit 1;; esac
  case "$level" in ERROR|INFO|WARN) ;; *) exit 1;; esac
  total=$((total + n))
done < output/level-counts.txt
printf '%s\n' "$total"
[ "$total" -eq "$(wc -l < input/levels.txt)" ] || exit 1
printf '      3 ERROR\n      2 INFO\n      1 WARN\n' > output/expected-levels.txt || exit 1
cmp output/expected-levels.txt output/level-ranked.txt || exit 1
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
      3 ERROR
      2 INFO
      1 WARN
input records=6
distinct groups=3
count sum=6
```

The Bash sum is for the tiny validated synthetic counts, not arbitrary unbounded integers or production analytics. The golden expected frequencies are calculated from the known six inputs independently, not generated by a second copy of the same sorting pipeline. A matching sum alone could hide a mislabeled count; compare each group and multiplicity as well.

Resource reasoning: assume a declared 1,000,000 LF-terminated records averaging 120 bytes inclusive of newline. Raw input is 120,000,000 bytes = 120 MB ≈114.44 MiB. If 900,000 exact representatives survive and each also averages 120 bytes, estimate output 108 MB ≈103.0 MiB. Reduction is 12 MB (10% under the equal-average assumption). Actual output depends on which records survive, and count prefixes add bytes. Sort may require extra temporary disk beyond input plus output; `sort -S` is not a strict process-memory ceiling. Do not extrapolate actual throughput from theoretical counts. Measure bounded synthetic workloads later in lesson 38, after checking disk and inode capacity. Sorting is generally more expensive than adjacent scanning; a hash-based order-preserving approach may use O(G) stored keys, and a full key/conflict map may need additional state. This is conceptual, not a benchmark.

## 12. Key-based audit and conflict-aware retention policy

Consider the synthetic ML label file (`id:label`, exactly one colon, ASCII id r followed by digits, label cat or dog; no whitespace, empty fields, quoting, embedded newline or header). It contains five rows. Exact duplicates may be replayed copies if the source contract confirms that assumption. The repeated `r1` key has different labels; the repeated `r2` key has identical labels. First validate every record before projecting, then produce two different reports. Do not silently choose a winning label. In real datasets, examine stable sample IDs, source provenance, repeated observations, split boundaries, feature/label disagreement and authorized retention rules; no claim of complete ML dataset suitability.

A decision matrix:

| Condition | Safe default |
|---|---|
| Identical full row, contract explicitly permits removing replay copies | Retain one representative, record excess and original provenance |
| Same ID, distinct payload or label | Flag conflict; block release or quarantine according to explicit policy |
| Same payload, different ID | Keep unless a reviewed domain rule says otherwise |
| Missing/invalid key | Reject or quarantine explicitly, no implicit empty-key collapse |
| Ordered log events | Count occurrences; retain original chronological evidence |

The goal of this block is audit, not deletion. The separate `sort -u` result is a candidate for exact-line review, not a final dataset. Independent golden data is authored before processing. Key counts on raw rows differ from key counts after exact-line grouping; comparing the two identifies conflicting keys under this specific schema. More general key aggregation belongs to AWK lessons 15–17.

### Guided block 10 — Audit exact duplicates, repeated keys and conflicting labels

```bash
# Validate declared grammar before projecting. Every record must match.
[ -s input/labels.txt ] || exit 1
if grep -Exv 'r[0-9]+:(cat|dog)' input/labels.txt > output/bad-labels.txt; then
  printf '%s\n' 'invalid input' >&2; exit 1
else
  rc=$?; [ "$rc" -eq 1 ] || exit 1
fi
printf '%s\n' 'exact repeated rows'
sort input/labels.txt | uniq -c -d || exit 1
printf '%s\n' 'raw key counts'
cut -d ':' -f1 input/labels.txt | sort | uniq -c || exit 1
sort -u input/labels.txt > output/labels-exact-candidate.txt || exit 1
printf '%s\n' 'keys with different retained labels'
cut -d ':' -f1 output/labels-exact-candidate.txt | sort | uniq -d > output/conflict-ids.txt || exit 1
cat output/conflict-ids.txt || exit 1
printf 'r1\n' > output/expected-conflict-ids.txt || exit 1
cmp output/expected-conflict-ids.txt output/conflict-ids.txt || exit 1
printf 'candidate records='; wc -l < output/labels-exact-candidate.txt
printf '%s\n' 'release withheld: unresolved label conflict'
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
exact repeated rows
      2 r2:dog
raw key counts
      2 r1
      2 r2
      1 r3
keys with different retained labels
r1
candidate records=4
release withheld: unresolved label conflict
```

Independent derivation: r2:dog appears twice, so one excess exact occurrence exists. The exact candidate has r1:cat, r1:dog, r2:dog, r3:cat. There are four distinct rows but three distinct IDs. r1 is the conflicting key. r3 shares the label cat with r1 but is a different sample. A policy that keeps one row per ID would discard meaningful information here; a human or authorized data owner must decide how to handle that conflict. The fixture validation above assumes admitted LF-terminated input and only validates the declared line grammar, not source authenticity or complete dataset validity.

## 13. Format boundaries and common wrong approaches

A quoted CSV field can contain an embedded newline. A physical line might be a fragment of a record, not a whole record. The supplied `quoted.csv` has header id,note and two logical data rows: (1, `x` + LF + `y`) and (2, `x` + LF + `y`). A naive exact-line sort/dedup would remove the repeated `y"` fragment and reorder other lines. It is not a valid CSV deduplication operation. Use a proper parser in SC08, then define schema, keys and retention behavior. JSONL line identity is not object semantic equality (key order, formatting, numeric forms); JSON arrays and YAML require format-aware parsing. TSV is only simple if its dialect explicitly prohibits unescaped delimiters/newlines in fields. Do not apply `uniq` to structured records unless the framing and equality rule truly support line comparison.

### Guided block 11 — Expose the physical-line CSV trap without changing the input

```bash
printf 'physical newlines='; wc -l < input/quoted.csv
printf '%s\n' 'repeated physical fragments'
sort input/quoted.csv | uniq -d || exit 1
printf 'naive distinct physical lines='; sort -u input/quoted.csv | wc -l || exit 1
printf '%s\n' 'not a valid CSV record deduplication'
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
physical newlines=5
repeated physical fragments
y"
naive distinct physical lines=4
not a valid CSV record deduplication
```

Compare the known two logical records, neither duplicate by ID, with five physical lines including header. This example intentionally does not write a transformed CSV. No parser installation is needed for this conceptual counterexample. In a production workflow use an admitted format-aware parser and test that logical record counts and values remain valid. A successful naive pipeline does not prove anything about logical records.

## 14. Reliability: prevent partial output from becoming trusted data

A producer can write some data and then fail; a downstream `uniq` may legitimately finish on the bytes received. Bash normally reports the last process status; `pipefail` exposes an upstream nonzero status but cannot establish semantic correctness. Capture statuses immediately, check independent expectations, and stage output in a trusted private same-filesystem directory. Never truncate the input using `sort input | uniq > input`. Avoid using `uniq INPUT OUTPUT` if paths alias. In this lesson the one output destination is explicitly named, private and under the learner's control. The full atomic-publication and durability discussion belongs to lesson 37.

The example below injects a controlled failure without using real files or exhausting disk. A known-good previous output must survive. The success path uses a golden result and a private temporary output in the destination directory. `mv -T` is GNU-specific; atomic replacement on the same filesystem provides visibility, not crash durability, transactionality or safe concurrent writers. No background processes, shared paths or root operations. Trap cleans only its owned temporary file on ordinary shell exit; abrupt termination may leave stale temp files. Do not treat cleanup as guaranteed rollback.

### Guided block 12 — Reject a failed pipeline and publish only the validated result

```bash
printf 'previous\n' > output/published.txt || exit 1
sha256sum output/published.txt > output/previous.sha256 || exit 1
if (
  set -o pipefail
  tmp=$(mktemp output/.uniq-stage.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  (printf 'a\na\n'; exit 7) | sort | uniq > "$tmp" || exit "$?"
  # This branch must never run for the failing fixture.
  exit 1
); then
  printf '%s\n' 'unexpected success' >&2; exit 1
else
  rc=$?; [ "$rc" -eq 7 ] || exit 1
  printf 'rejected pipeline status=%s\n' "$rc"
fi
sha256sum -c output/previous.sha256 || exit 1
printf 'a\nb\nc\n' > output/expected-distinct.txt || exit 1
(
  set -o pipefail
  tmp=$(mktemp output/.uniq-stage.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  sort input/runs.txt | uniq > "$tmp" || exit 1
  cmp -s "$tmp" output/expected-distinct.txt || exit 1
  sort -cu "$tmp" || exit 1
  [ -f output/published.txt ] && [ ! -L output/published.txt ] || exit 1
  mv -T -- "$tmp" output/published.txt || exit 1
) || exit 1
printf '%s\n' 'validated published output'
cat output/published.txt || exit 1
sha256sum -c output/input.sha256 > output/input-integrity.txt || exit 1
printf 'unchanged inputs='; wc -l < output/input-integrity.txt
```

Expected stdout (for the declared GNU/C environment; spaces in count columns are significant where shown):

```text
rejected pipeline status=7
output/published.txt: OK
validated published output
a
b
c
unchanged inputs=16
```

The failure pipeline deliberately exits 7 after writing `a,a`; pipefail detects that incomplete input. The code never attempts a rename in the failure path. A SHA-256 comparison proves the earlier bytes are unchanged relative to the recorded hash, not that those bytes are correct for every scenario. The success candidate is compared with an independently authored oracle and `sort -cu` checks sorted unique lines under the same C locale. For a real workflow also reconcile counts, rejection ledger, schema, source completeness and retention policy. Repeat in a fresh sandbox if necessary. If any unexpected output occurs, stop, retain original inputs and previous validated result, inspect stderr/status, and correct the contract or command before rerunning. Avoid `set -e` as a replacement for explicit expected-status handling.

## 15. Troubleshooting and engineering choices

| Symptom | Likely cause | Diagnostic and correction |
|---|---|---|
| A value appears twice after uniq | Nonadjacent runs | Trace original order; use whole-line sort only if reordering permitted |
| `uniq -u` removes many records | It selects singleton runs | Choose default uniq or sort -u for one representative per group |
| Counts differ from global expectations | Input unsorted or comparator mismatch | Inspect runs, pin locale, verify grouping with independent counts |
| Distinct labels vanish | Key-based unique mode chosen without policy | Restore original input; audit conflicts before approving any retention |
| Different outputs across systems | Locale or version differences | Record `locale`, version, flags; test bounded fixtures locally |
| Prefix comparison merges unrelated data | `-w` too small, `-s`/`-f` too large | Trace exact comparison substring; include negative cases |
| `-f` doesn't recognize colons | Blank-separated fields, not configurable delimiters | Validate simple format and project key via cut; use parser for structured data |
| CSV output becomes malformed | Line-oriented processing used on logical records | Stop, preserve original, use a CSV-aware parser |
| `wc -l` disagrees with expected logical count | Missing final LF or quoted multiline data | Inspect framing and use a format-aware count |
| Exit status 0 but output empty | Correct empty selection or incomplete producer | Check upstream statuses, input contract and expected results |
| Sort fails or scratch space grows | Memory/disk constraints | Check capacity, stop before publish, reduce admitted workload |
| Input unexpectedly changed | In-place redirection or mistaken second operand | Stop, recover independently backed-up bytes; do not overwrite evidence |

Choose direct `uniq` for known consecutive groups; whole-line C-locale `sort | uniq -c` for a global frequency audit; `sort -u` only for the exact declared sort equality and permitted order loss. When first-seen order or complex keys matter, use a stateful validated algorithm in later lessons. For source-code lists, verify exact paths and framing. For data engineering, separate duplicate investigation from deletion and preserve rejected records according to a reviewed policy. For SRE, DevOps and MLOps, count repeated event labels without suppressing operational evidence. For AI infrastructure, aggregate categories only with clearly defined units and denominators; distinguish inference requests, retries and log events. This lesson is local Linux data processing, not distributed stream deduplication or exactly-once delivery.

Performance and portability: core POSIX options are widely available; GNU extensions (`-D`, `-i`, `-w`, `-z`, `--group`, GNU `sort -s`) require version-specific checks; BSD or BusyBox behavior is not guaranteed identical. WSL mount semantics, filesystem permissions and resource limits depend on configuration. C locale reproducibility does not imply the correct human collation or Unicode semantic comparison. No privileged access, cloud API or paid infrastructure is required. When a tool is unavailable, study local documentation or use an authorized compatible lab; do not claim live mastery for unexecuted capabilities.

## 16. Independent practice (attempt without a supplied solution)

For each task create a fresh named synthetic input in a new private lab. Predict outputs and statuses, implement a command or workflow, then independently verify. Do not reuse the guided oracle as an answer to a different fixture. Record the declared equality, framing, accepted/rejected count, expected groups, raw and output hashes, commands, stderr/status and limitations. Use official local documentation as needed. No complete solutions are provided before an attempt.

1. Build a ten-line sequence containing a nonadjacent repeated value, an adjacent pair and an empty line. Predict direct and sorted groups and all count modes.
2. Generate three repeated groups with sizes of your choice and two singleton groups. Compute N, G, R, S, P, E, excess and membership percentages; verify each count independently.
3. Design three whitespace-prefixed records; compare normal, field skip and character skip modes. Include one negative case differing only in retained whitespace. Explain which actual full line survives.
4. Construct IDs with leading zeros and numeric spellings that collide under `sort -n -u`. Preserve raw identifiers and demonstrate why key-based uniqueness is unsuitable for this contract.
5. Create equal numeric keys with distinct payloads, including two identical rows separated by another equal-key row. Compare stable numeric sort followed by uniq with full-line exact sorting. Verify no silent data loss.
6. Create LF, CRLF, no-final-LF and blank-line fixtures. Inspect byte representations and state whether normalization is authorized. Reconcile counts under the declared framing.
7. Create a tiny NUL-delimited stream with one embedded-newline record repeated nonadjacently. Prove record framing survives; do not create or modify real filesystem entries.
8. Build a frequency report from 12 synthetic event categories. Include tied counts and specify deterministic rank order. Verify each label count and total; explain why event share is not request error rate.
9. Create a simple ID:label dataset with both exact duplicates and conflicting labels. Validate every line, report raw key multiplicities and conflicts, preserve all source records and block any unapproved release. Include malformed ID and blank-field tests.
10. Seed a previous valid output, simulate an upstream failure after partial data and a separate validation failure after command success. Demonstrate that neither changes the prior hash. Compare a valid rerun with an independently written golden file. Keep any additional validation code within previously learned Bash capabilities.

## 17. Reasoning questions and mastery gate

Answer without consulting a complete solution. Explain, not just name options.

1. Why does `uniq` on a,b,a emit all three lines?
2. What is a run, and when is its count final?
3. Compare default, `-c`, `-d`, `-u` and GNU `-D` for a size-three run.
4. Why is `uniq -u` not equivalent to `sort -u`?
5. Which data is printed by `uniq -f 1` when two original lines differ only in the first field?
6. Why can skipping too many characters collapse unrelated short lines?
7. What is the difference between total run size and excess count?
8. Why does global sorting change event order? What does stable sorting preserve?
9. Under what exact comparison contract do `sort -u` and `sort | uniq` agree?
10. Explain how `sort -n -u` can destroy a significant leading-zero identifier.
11. Why might a stable key sort fail to bring all exact copies together?
12. For N=20, G=14, S=10, compute R, P, E and both percentages.
13. Why must the N=0 denominator be handled explicitly?
14. Why are LF count and CSV logical record count different in a multiline example?
15. Why should labels differing for the same ML sample ID be audited rather than silently discarded?
16. How can a pipeline generate a plausible output after its producer fails?
17. Why does a matching SHA-256 hash not prove semantic correctness?
18. What data and assumptions must be recorded to reproduce an exact-line dedup audit?

**Proposed file-level mastery gate:** Independently demonstrate all ten tasks or equivalent unseen fixtures. Explain all eighteen reasoning questions; any unresolved safety, count, comparator, framing, retention-policy or error-propagation gap blocks advancement. No numerical threshold is implied by the upstream roadmap. Provide a short evidence table (input contract, command/version/locale, expected vs actual, stdout/stderr/status, counts, original/output hashes, failure tests, limitations, pass/pending). Verify every group against a hand-calculated or independently prepared oracle; prove input unchanged, no unapproved key loss, correct N/G/R/S/P/E reconciliation and preserved previous output on failures. If missing GNU extensions, mark those live checks pending and retest on an admitted environment. Use a new fixture to reassess failed competencies. Only clean up owned files within your private workspace using the stage's safe cleanup policy after evidence is recorded; no broad recursive deletion. Learner mastery is not yet assessed by reading this lesson.

Next: [File 12 — tr translation, deletion and squeezing](../SC04-Text-Transformation-and-Stream-Editing/12-tr-translation-deletion-and-squeezing.md). This moves from selecting and grouping records to character transformations. Do not treat normalization as harmless; preserve original values and validate the format and intended semantics first.

