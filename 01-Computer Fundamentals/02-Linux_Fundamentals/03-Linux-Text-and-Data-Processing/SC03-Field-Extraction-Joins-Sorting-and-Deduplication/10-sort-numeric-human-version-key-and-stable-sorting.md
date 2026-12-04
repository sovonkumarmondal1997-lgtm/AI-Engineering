# 10 — sort: Numeric, Human, Version, Key, and Stable Sorting

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `03-Linux-Text-and-Data-Processing/` |
| Subcategory | `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/` |
| Scheduled file | 10/59 |
| Version | 1.0 — reviewed candidate |
| Suggested study time | 4–6 hours, adjusted to mastery |

## 1. Purpose and learning outcomes

Sorting is the operation of arranging records according to a declared comparison rule. Suppose inference requests take 2, 10 and 100 milliseconds. A lexical sort puts 10 before 2; a numeric sort correctly places 2 first. Sorting by a numeric latency alone does not determine which request should come first when latencies tie. An engineer must define the data format, units, comparison mode, key boundaries, direction and tie policy before executing a command. Sorting is often required before a streaming join or comparison, but does not validate the data or remove duplicates by itself.

After this lesson you should be able to predict GNU sort results, choose suitable comparison modes, select and combine keys, explain stability and default tie-breaking, verify sortedness and record preservation, detect failures, and estimate resources for small local workflows. You should distinguish an ordered result from a correct dataset, and a line from a logical record.

### Prerequisite diagnostic

| Reuse | Demonstrate before continuing |
|---|---|
| Stage 0 number systems, memory, storage and filesystem knowledge | Explain byte representation, memory versus disk, and LF boundaries. |
| Stage 1 overview and command-line fundamentals | Use authorized non-root workspace, quote arguments, capture exit status, distinguish stdout/stderr and pipefail. |
| Filesystem administration | Check disk/inodes, preserve input hashes and recognize safe output paths. |
| [Lesson 01](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Distinguish bytes and characters; explain locale. |
| [Lesson 02](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Count physical LF and bytes; identify missing final LF. |
| [Lesson 03](../SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md) | Explain why preview is not validation. |
| [Lesson 08](08-cut-delimiters-fields-and-character-ranges.md) | Extract fields under a simple delimiter contract. |
| [Lesson 09](09-paste-join-and-comm-with-sorted-inputs.md) | Explain why sorted keys and common collation matter. |

If a diagnostic fails, revise the referenced lesson and retest. No Python, SQL, statistics or ML is required. Later lesson 11 deepens deduplication, lesson 26 covers CSV, lessons 34–39 develop validation, resources and publication; Lab 03 and the synthetic ETL project reuse sorting. Do not mistake this lesson for distributed sorting or production data engineering.

## 2. Mental model: records, keys, comparison, ordering

```text
input bytes -> record framing (LF by default) -> identify comparison keys
    -> compare primary key -> if equal, compare secondary key(s)
    -> if all keys equal, apply tie policy -> emit original records in order
```

A key is the portion of a record used for comparison. The payload is the remainder of the record. `sort` typically emits entire records, not merely the selected key. Consider `b:2`, `a:2`, `c:1`. Sorting by numeric field 2 puts `c:1` first; for the two rows with score 2, an explicit secondary key would decide their order, whereas stable sorting retains `b` before `a`. Default GNU sort uses a whole-record comparison if selected keys tie, so `a` comes first under the C locale. Neither behavior changes the values of the records. Sorting is a permutation of records only if uniqueness is not requested and record framing/serialization is accounted for. GNU sort adds a final LF to an unterminated last line.

Conceptual comparison sorting repeatedly compares items; common algorithms perform on the order of n log2(n) comparisons, not a promise about exact GNU execution. GNU sort can sort runs in memory, write temporary runs and merge them. It may read ahead and buffer substantially; it cannot generally emit a globally smallest item before seeing all unsorted input. A pipe does not guarantee constant memory. Detailed external sorting is deferred to lesson 38.

## 3. Syntax and mode selection

`sort [OPTION]... [FILE]...` writes ordered concatenated input to stdout by default; no file operand or `-` means stdin. Multiple file operands are inputs to one sort, not separate sorting jobs. Quote paths, use `--` with GNU utilities to end options, and avoid dangerous paths. Use a separate authorized output file; never `sort input > input` because the shell truncates it before sort opens it. GNU `-o FILE` is an explicit file-writing option, not a safety or rollback mechanism; avoid in-place use in this curriculum.

| Option | Meaning and appropriate use |
|---|---|
| No mode | Locale-dependent lexical comparison; in C locale compares bytes. |
| `-n` | Ordinary decimal numeric prefix, exact GNU comparison; validate syntax. |
| `-g` | General numeric conversion, e.g. scientific notation; approximate floating point. |
| `-h` | Human-readable numbers with consistently scaled suffixes; not arbitrary unit conversion. |
| `-V` | GNU version-like ordering of embedded digit runs, not a package manager or SemVer comparator. |
| `-r` | Reverse comparison; can also be attached to an individual key. |
| `-t ':'` | Use colon field separator; not a CSV parser. |
| `-k 2,2n` | Start/end at field 2, numeric comparison. |
| `-b` | Ignore leading blanks for key location/comparison as applicable. |
| `-f` | Ignore case for comparison; locale dependent. |
| `-s` | GNU stable ordering, disables fallback comparison. |
| `-u` | Emit one line per equal comparison-key group; may lose distinct payloads. |
| `-c` / `-C` | Check sortedness with diagnostic / quiet, not output sorted records. |
| `-m` | Merge already sorted inputs; assumes compatible order. |
| `-S`, `-T`, `--parallel` | GNU buffer, temporary directory and worker configuration; not hard resource caps. |
| `--debug` | GNU key annotation and diagnostic; never use annotated output as data. |
| `-z` | GNU NUL-framed records (not ordinary LF text). |

Use `sort --version`, `sort --help` and `man sort` or `info '(coreutils) sort invocation'` if installed. POSIX covers basic modes including `-n`, `-r`, `-k`, `-t`, `-u`, `-c`, `-C`, `-m`; do not assume GNU long options, `-s`, `-g`, `-h`, `-V`, `-z` or tuning flags on other implementations. Verify actual version and locale in WSL, VM, container or native Linux. No package installation or paid services needed if GNU sort is available.

## 4. Lab admission, fixtures and execution contract

Use an ordinary user in a dedicated Bash session inside an approved writable directory, preferably a guest-native filesystem. No root, real logs, sensitive files, host mounts or shared production directories. Keep input immutable. Use `umask 077`, a fresh `mktemp` workspace, and a private single-writer output directory. Confirm free disk and inodes and sufficient memory before admission. Proposed limits: fixtures under 1 MiB, generated work under 10 MiB, scratch budget 100 MiB, each demonstration under 10 seconds (outer execution control if available). Reduce budgets for constrained systems. Check available resources manually before setup using `df -h .`, `df -i .` and, if available, `free -h`; a timeout alone is not a memory/disk isolation guarantee. Never intentionally exhaust storage. Run each block in sequence in the same dedicated session. Stop if an unexpected error occurs. Outputs shown are expected, not evidence from your machine. Save status, stdout and stderr separately, and compare independently. A fresh session is needed for re-running all blocks. For setup failures stop rather than attempting cleanup outside the owned workspace.


### Guided block 01 — Create bounded synthetic fixtures

Predict the result before running.

```bash
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root required' >&2; exit 1; fi
for tool in sort mktemp mkdir sha256sum wc cmp cat grep head tail cut uniq join df od mv rm locale; do
  command -v "$tool" >/dev/null || exit 1
done
case $(sort --version) in *'GNU coreutils'*) ;; *) exit 1;; esac
umask 077
lab=$(mktemp -d ./sort-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output output/tmp || exit 1
export LC_ALL=C
set -o pipefail
set -e
printf '10\n2\n1\n' > input/ints
printf '2\n-3\n0.5\n-0.25\n10\n' > input/decimal
printf '2e2\n3\n+4\n1e-2\n' > input/science
printf '9007199254740993\n9007199254740992\n' > input/precise
printf '2G\n900M\n12K\n1G\n' > input/sizes
printf 'model-1.10\nmodel-1.2\nmodel-2.0\n' > input/versions
printf 'b:2\na:2\nc:1\n' > input/ties
printf 'r2:east:20\nr1:west:10\nr3:east:10\nr4:west:20\nr5:east:20\n' > input/events
printf 'x:2:b\ny:2:a\nz:1:c\n' > input/keybounds
printf 'a:2\na:2\na:02\nb:1\n' > input/dup
printf 'b\na\n' > input/disorder
printf 'id,name,score\nr1,"Doe, Jane",2\nr2,Lee,10\n' > input/quoted.csv
printf '2026-01-01T00:00:02Z INFO r2\n2026-01-01T00:00:01Z ERROR r1\n2026-01-01T00:00:02Z ERROR r3\n' > input/log
printf 'z\na\nB\n' > input/case
printf 'b\na' > input/no-final-lf
printf 'a:west\nb:east\n' > input/regions
printf 'b:20\na:10\n' > input/latency
sha256sum input/* > output/input.sha256
printf 'fixtures=%s\n' "$(wc -l < output/input.sha256)"
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
fixtures=17
```

All paths are owned and fixed. Hashes record original input bytes, including the unterminated fixture. `set -e` in this dedicated session is a convenience, not a full error-handling strategy; expected failures are handled explicitly below. Keep the printed workspace path privately if needed (`pwd -P`).


## 5. Lexical, numeric and general numeric order

Lexical order compares text by collation rules. Under C, `1` precedes `10` because the shorter prefix sorts first, and `10` precedes `2` because its first byte is smaller. Numeric order compares values rather than text. A numeric prefix is not proof of a valid complete value: under C, GNU `-n` accepts leading blanks, optional minus, digits and optional decimal fraction; empty numeric prefix compares as zero. It does not recognize leading plus or exponent notation as part of that numeric grammar. For general numeric input `-g` parses a floating-point prefix, with nonnumeric, NaN and infinities handled according to documented ordering; do not silently accept such inputs. Finite numbers can round to the same representable value. Validate syntax, range and units before sorting; preserve identifiers such as `001` as strings unless a numeric identity contract explicitly says otherwise.


### Guided block 02 — Compare lexical, decimal and reverse order

Predict the result before running.

```bash
printf '%s\n' lexical
sort input/ints
printf '%s\n' numeric
sort -n input/ints
printf '%s\n' reverse-numeric
sort -nr input/decimal
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
lexical
1
10
2
numeric
1
2
10
reverse-numeric
10
2
0.5
-0.25
-3
```

The same input can be ordered differently without changing its records. In descending numeric order, negative numbers come after positive values; -0.25 is greater than -3.


### Guided block 03 — Compare ordinary and general numeric interpretation

Predict the result before running.

```bash
printf '%s\n' ordinary
sort -s -n input/science
printf '%s\n' general
sort -s -g input/science
printf '%s\n' exact-decimals
sort -n input/precise
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
ordinary
+4
1e-2
2e2
3
general
1e-2
3
+4
2e2
exact-decimals
9007199254740992
9007199254740993
```

For the ordinary numeric prefix, +4 has no recognized number, 1e-2 is interpreted by its leading 1 and 2e2 by its leading 2. In general numeric mode the values are 0.01, 3, 4 and 200. The last example uses exact decimal comparison, not binary floating-point conversion. Do not assume `-g` distinguishes all large integers on every platform; long-double precision varies. For IDs avoid numeric mode altogether.


## 6. Human-readable and version-like sorting

Human-readable output is often produced by disk and storage tools. GNU `-h` orders by sign, suffix rank and numeric component; it assumes a consistent suffix scaling convention. For positive sizes `12K < 900M < 1G < 2G` under its comparison rule. It is not an arbitrary converter: `1000K` versus `1M` depends on decimal/binary meaning, and mixed spellings such as `MiB`, `MB`, `ms` or strings with spaces do not constitute a common byte unit contract. Convert raw counts to one unit first (prefer bytes), sort precisely, and format for display afterwards. Do not infer storage capacity from rounded display values. For decimal units 1 kB=1000 B, 1 MB=1,000,000 B; binary 1 KiB=1024 B, 1 MiB=1,048,576 B. Example: 900 MiB = 943,718,400 B; 1 GiB = 1,073,741,824 B. Under a consistent binary convention 900 MiB is smaller.

Version sort handles digit runs embedded in names: `model-1.2` before `model-1.10`. It has special ordering rules for punctuation and suffixes, so it is not universal semantic version ordering. For SemVer 2.0.0, `1.0.0-alpha` precedes `1.0.0` and build metadata does not influence precedence; use a version-aware parser for dependency decisions. Lexical and version order are also not arbitrary calendar or floating-point comparisons. ISO 8601 strings may be sorted lexically only when normalized to a uniform format/time zone/precision.


### Guided block 04 — Human-readable and version-like modes

Predict the result before running.

```bash
printf '%s\n' human
sort -h input/sizes
printf '%s\n' lexical-version
sort input/versions
printf '%s\n' version
sort -V input/versions
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
human
12K
900M
1G
2G
lexical-version
model-1.10
model-1.2
model-2.0
version
model-1.2
model-1.10
model-2.0
```

Compare the suffix rank and the digit-run ordering manually. Do not claim this is SemVer validation or actual byte conversion.


## 7. Field boundaries, key syntax and multiple keys

For a simple delimiter contract, `-t ':'` treats each colon as a field separator; consecutive separators create empty fields. Without `-t`, GNU uses blank/nonblank transitions to locate fields; initial blanks can be part of the key unless `-b` changes the starting position. Do not assume it is identical to AWK whitespace splitting. Key specification `-k F[.C][OPTS][,F[.C][OPTS]]` uses 1-based field and character positions; omitted end extends to end of line. The end character, if omitted or zero, is the last character of its field. For example `-k2,2` isolates field 2, `-k2` takes the remainder of the line from field 2, `-k2.1,2.2` selects two character positions (when available), `-k3,3nr` selects field 3 numerically descending. Local ordering modifiers on a key override global ordering modifiers for that key, so specify each key explicitly when mixing comparison modes. Do not accidentally apply `-n` to a text key. In `-k2,2 -k3,3nr -k1,1`, compare region ascending, latency descending, then request ID ascending. Tie comparisons proceed in the order keys are specified, not field order.

```text
record: r2:east:20
field:   1   2    3
key 1:      east   (text, ascending)
key 2:           20 (numeric, descending)
key 3:  r2          (text, ascending)
```

Use `--debug` only on small synthetic records to see which part of each record is compared. Its annotated stdout differs from canonical sorted data and its stderr may contain warnings. Never feed annotated results back into your pipeline. For character positions with multibyte text verify local behavior; do not equate byte positions with terminal columns.


### Guided block 05 — Key boundaries versus open-ended keys

Predict the result before running.

```bash
printf '%s\n' field-only
sort -s -t ':' -k2,2 input/keybounds
printf '%s\n' to-end
sort -s -t ':' -k2 input/keybounds
printf '%s\n' two-positions
printf 'x:ab2\ny:aa9\nz:ab1\n' | sort -s -t ':' -k2.1,2.2
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
field-only
z:1:c
x:2:b
y:2:a
to-end
z:1:c
y:2:a
x:2:b
two-positions
y:aa9
x:ab2
z:ab1
```

With the field-only key, the two `2` keys tie and retain input order. With the open-ended key, `2:a` sorts before `2:b`. The third example ties on the prefix `ab`, ignoring the final digit.


### Guided block 06 — Multi-key numeric descending within lexical groups

Predict the result before running.

```bash
sort -t ':' -k2,2 -k3,3nr -k1,1 input/events > output/ordered
cat output/ordered
sort -c -t ':' -k2,2 -k3,3nr -k1,1 output/ordered
printf 'records=%s\n' "$(wc -l < output/ordered)"
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
r2:east:20
r5:east:20
r3:east:10
r4:west:20
r1:west:10
records=5
```

Within east, 20 precedes 10 and r2 precedes r5 because of the explicit third key. Count 5 confirms no obvious record loss, but count alone does not prove membership or correct order.


## 8. Stable sorting, deterministic tie-breaking, and uniqueness

Stability preserves the original relative order of records that compare equal on all specified keys. Default GNU sorting falls back to the complete line as a final comparison when keys are equal (using the global reverse setting if specified), unless `-s` or `-u` disables that comparison. Therefore sorting without `-s` can reorder tied records. Stable does not mean deterministic across different input permutations, nor does it remove duplicates. If a reproducible order across input permutations is needed, define all business-relevant keys and an explicit unique tie key; pin locale and implementation. If arrival order carries meaning, use `-s` and preserve that input sequence. Reverse with stable sorting reverses comparison direction, not the order within an equal-key group.

Unique output (`-u`) keeps one record per equivalence class of the selected comparison keys. GNU sort emits the first of equal-key lines. `sort -t ':' -k2,2n -u` may remove distinct records with equal numeric value (e.g., 2 and 02), so use it only with an explicit retention rule. `sort | uniq` instead removes adjacent identical lines after sorting (with applicable locale and uniq options); detailed deduplication is lesson 11. Never deduplicate actual business IDs merely because latencies coincide. `sort -c -u` checks strict ordering rather than permitting equal keys.


### Guided block 07 — Observe default ties, stable order and unique-key loss

Predict the result before running.

```bash
printf '%s\n' default
sort -t ':' -k2,2n input/ties
printf '%s\n' stable
sort -s -t ':' -k2,2n input/ties
printf '%s\n' reverse-stable
sort -s -t ':' -k2,2nr input/ties
printf '%s\n' unique-key
sort -t ':' -k2,2n -u input/dup
printf '%s\n' unique-line
sort -u input/dup
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
default
c:1
a:2
b:2
stable
c:1
b:2
a:2
reverse-stable
b:2
a:2
c:1
unique-key
b:1
a:2
unique-line
a:02
a:2
b:1
```

This reproduces the roadmap stable-tie example using b then a. Numeric key uniqueness produces only two rows; complete-line uniqueness produces three. In neither case does sort decide the business meaning of the rows.


## 9. Locale, encoding, framing, and sorted-input verification

`LC_ALL=C` establishes byte collation and C numeric punctuation, which suits ASCII identifiers and compatible join keys. `LC_COLLATE` affects text ordering and `LC_NUMERIC` affects number punctuation; `LC_ALL` overrides both. C is not a universal human-language sort. Use `locale -a` to see installed locales and pin the actual chosen one. Locale cannot repair bad encoding; UTF-8 and CRLF must be validated under a declared input contract. CR may remain part of the key. GNU sort supplies a final LF if missing; a byte-identical multiset comparison must account for that change. NUL framing (`-z`) is useful for arbitrary filenames later; do not mix newline and NUL contracts.

GNU `sort -c` checks the same comparator and reports the first disorder; `-C` suppresses the disorder diagnostic. Status 0 means sorted/success, 1 means disorder in check mode (also nonunique under strict checking), 2 means error in GNU sort. POSIX distinguishes 1 for failed check and greater than 1 for errors. The check must use the identical mode, keys, directions, stability and locale; key order with arbitrary ties may be valid for `join` even when default whole-line fallback is not. Check does not prove contents, numeric validity, record counts or preservation. `-c` accepts one file or stdin, not a multi-input aggregate check. `-m` merges inputs already sorted according to the chosen order. Verify each input before merge. Never treat `sort -c` as a sort operation.


### Guided block 08 — Check locale, case, framing and status

Predict the result before running.

```bash
printf '%s\n' C-order
sort input/case
printf '%s\n' folded
sort -f input/case
printf '%s\n' final-bytes
sort input/no-final-lf | od -An -tx1
if sort -C input/disorder; then rc=0; else rc=$?; fi
printf 'disorder=%s\n' "$rc"; [ "$rc" -eq 1 ]
if sort -C input/absent > output/check.stdout 2> output/check.stderr; then rc=0; else rc=$?; fi
printf 'missing=%s\n' "$rc"; [ "$rc" -eq 2 ]
if sort -C -u -t ':' -k2,2n output/ordered; then rc=0; else rc=$?; fi
printf 'different-comparator=%s\n' "$rc"; [ "$rc" -eq 1 ]
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
C-order
B
a
z
folded
a
B
z
final-bytes
 61 0a 62 0a
disorder=1
missing=2
different-comparator=1
```

The last check intentionally uses the wrong key (field 2 is region text, not a number) and strict uniqueness. It is not evidence about the intended order. Keep diagnostics private; inspect status, not just text. On your installation verify locale spelling with `locale -a`; this fixture uses C only.


## 10. Correctness boundaries: structured data and validation

The delimiter is not a parser. In the CSV row `r1,"Doe, Jane",2`, the comma within quotes belongs to a field. GNU sort does not interpret quoting or escaped delimiters. It would treat the third comma-separated field as ` Jane"`, rather than numeric score 2. A multiline quoted CSV row may be broken apart by line sorting. Do not sort arbitrary CSV or JSON by raw line/key boundaries: use an appropriate format-aware parser later, sort parsed typed records, and serialize using an explicit dialect. Header handling also requires deliberate processing; a header is metadata, not a data row. A simple TSV format is safe only under a restricted contract excluding embedded tab/LF, with consistent encoding and column count. Empty fields, malformed numbers, missing keys and units must be rejected or reported, not quietly treated as zero.


### Guided block 09 — CSV counterexample and input grammar check

Predict the result before running.

```bash
printf '%s\n' wrong-raw-third-field
cut -d ',' -f3 input/quoted.csv
printf '%s\n' validated-simple-records
if LC_ALL=C grep -Ev -e '^[a-z][0-9]+:(east|west):[0-9]+$' input/events > output/bad; then rc=0; else rc=$?; fi
[ "$rc" -eq 1 ] && [ ! -s output/bad ] || exit 1
printf 'valid=%s\n' "$(wc -l < input/events)"
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
wrong-raw-third-field
score
 Jane"
10
validated-simple-records
valid=5
```

The raw third field is wrong for r1, demonstrating why this is not a CSV parser. The controlled events grammar is intentionally narrow; it checks record shape only, not uniqueness, size limits, valid encoding or business meaning. Input files are known synthetic ASCII and final-LF by setup. grep -v returns 1 when all lines satisfy the grammar; a different nonzero value is an error. Do not run this as arbitrary data ingestion.


## 11. Practical sorting workflows

### Log ordering

When the input contract guarantees canonical UTC timestamps of equal precision, select the timestamp field and use stable sorting if arrival sequence breaks ties. A log event count is not a distinct request count; preserve all rows. Arbitrary offsets or multiline logs require parsing and normalization first. A time-sort does not establish causal relationships. A lexical timestamp order also cannot fix skewed clocks.


### Guided block 10 — Stable log ordering and join-ready key sort

Predict the result before running.

```bash
sort -s -k1,1 input/log > output/log-order
cat output/log-order
sort -s -c -k1,1 output/log-order
sort -s -t ':' -k1,1 input/latency > output/latency.sorted
sort -s -c -t ':' -k1,1 output/latency.sorted
sort -s -c -t ':' -k1,1 input/regions
join --check-order -t ':' output/latency.sorted input/regions
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
2026-01-01T00:00:01Z ERROR r1
2026-01-01T00:00:02Z INFO r2
2026-01-01T00:00:02Z ERROR r3
a:10:west
b:20:east
```

The stable timestamp ties preserve r2 before r3. The key-sort is lexical on the same colon-delimited identifier under C locale, not numeric by latency. Join then matches the keys from lesson 09; it does not prove uniqueness or complete coverage in arbitrary inputs.


### Independent verification and resource awareness

Sort output must satisfy ordering and a record-permutation contract. For small final-LF, plain ASCII fixtures, independently hand-write a golden output. Check each row, count, and compare a separately canonicalized input and output to detect loss or duplication; using sort again for membership is a secondary check, not an independent comparator oracle. Preserve raw hashes, record locale and flags. For the five-event fixture, calculate input bytes from components: `r2:east:20` has 10 visible bytes plus LF = 11; each row has a 2-byte ID, two separators, 4-byte region, 2-byte value, LF = 11. Total 55 bytes. Stable output with no added/removed records has 55 bytes.

For 1,000,000 fixed-size 120-byte rows (including LF), raw data is 120,000,000 B = 120 MB ≈114.44 MiB. If an existing input occupies this amount, an illustrative admission budget for another 120 MB output and 240 MB temporary runs is an additional 360 MB, plus reserve and metadata. This is a planning assumption, not a universal sort requirement. A comparison-scale estimate n log2 n for 1,000,000 rows is approximately 19.93 million comparisons, not a timing or precise GNU algorithm count. CPU, key extraction, locale, length distribution, memory and I/O affect performance. GNU `-S 1M` requests a main buffer size, not an enforced total memory cap; a long record can enlarge it. `-T` directs temporary files; `--parallel=1` limits sort concurrency, not other processes. Check free storage/inodes and actual environment limits before admission; use a dedicated private scratch directory, no deliberate resource exhaustion. Detailed benchmarking/spill tests belong to lesson 38.


### Guided block 11 — Bounded resource options and independent golden comparison

Predict the result before running.

```bash
sort -S 1M -T output/tmp --parallel=1 -t ':' -k2,2 -k3,3nr -k1,1 input/events > output/bounded
printf 'r2:east:20\nr5:east:20\nr3:east:10\nr4:west:20\nr1:west:10\n' > output/golden
cmp output/golden output/bounded
sort -c -t ':' -k2,2 -k3,3nr -k1,1 output/bounded
sort input/events > output/input.canonical
sort output/bounded > output/output.canonical
cmp output/input.canonical output/output.canonical
printf 'bytes=%s rows=%s\n' "$(wc -c < output/bounded)" "$(wc -l < output/bounded)"
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
bytes=55 rows=5
```

This is deliberately small; do not infer that spilling occurred. The golden file was independently specified from the primary/secondary/tertiary key rule. The canonical comparison preserves multiplicity for these fixtures. Neither count nor sortedness alone establishes permutation correctness.


## 12. Failure handling, staged output and safe recovery

A command can fail after emitting output. Even if sort exits successfully it may have processed an incomplete upstream stream. Enable Bash pipefail and explicitly check the entire pipeline; validate result shape, expected counts and content. Do not redirect into a known-good final path. For this single-writer private lab only, stage beside the intended destination, verify, then rename on the same filesystem. Rename gives atomic namespace visibility under the stated conditions, not crash durability, concurrency safety or multi-file transactions. Use `mv -T` only on the fixed regular-file destination in the private directory; never on arbitrary paths, symlinks or important files. Cleanup only temporary files you created. Later lesson 37 develops the full mechanism. The next block deliberately injects a finite producer failure without filling a disk. It uses a subshell for the trap, and the owned temporary path is removed at normal exit. If killed abruptly, inspect owned leftovers before cleanup.


### Guided block 12 — Reject partial data and preserve prior output

Predict the result before running.

```bash
printf 'previous-good\n' > output/published
sha256sum output/published > output/prior.sha256
(
  tmp=$(mktemp output/.stage.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  if (printf '2\n1\n'; exit 7) | sort -n > "$tmp"; then
    printf 'unexpected-success\n' >&2; exit 1
  else
    rc=$?
    [ "$rc" -eq 7 ] || exit 1
    printf 'pipeline-status=%s\n' "$rc"
  fi
)
sha256sum -c output/prior.sha256
(
  tmp=$(mktemp output/.stage.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  if sort -t ':' -k2,2 -k3,3nr -k1,1 input/events > "$tmp" && cmp -s "$tmp" output/golden && sort -c -t ':' -k2,2 -k3,3nr -k1,1 "$tmp"; then
    mv -T -- "$tmp" output/published || exit 1
  else exit 1; fi
)
cmp output/published output/golden
sha256sum -c output/input.sha256 >/dev/null
printf 'published-valid; input-integrity-ok\n'
```

Expected stdout (illustrative; compare exact bytes where relevant):

```text
pipeline-status=7
output/published: OK
published-valid; input-integrity-ok
```

The producer writes data then fails; pipefail makes the overall status 7. A previous valid artifact remains intact because the failed branch never publishes. The successful branch validates before rename. This fixed-path demonstration assumes no competing writers; use an independent backup/recovery plan for real files. Verify that only owned staged outputs are cleaned. Keep evidence before manually removing your exact authorized lab directory according to the stage policy.


## 13. Troubleshooting and engineering applications

| Symptom | Likely cause | Verification and corrective approach |
|---|---|---|
| 10 before 2 | Lexical comparison | Confirm numeric grammar, select `-n` for validated decimal values. |
| 1e3 near 1 | Ordinary numeric prefix | Declare scientific notation and precision needs; use `-g` only when appropriate. |
| Human-readable size order seems wrong | Mixed units/suffixes | Use original byte counts and one unit. |
| Version order differs from release policy | Version-like rather than SemVer rules | Use a parser matching the release specification. |
| Unexpected tie order | Whole-line fallback or wrong key boundary | Compare key-only with `-s`; inspect `--debug` safely. |
| Some records disappeared | `-u` or incorrect preprocessing | Compare multiplicities and define a retention policy. |
| Join rejects sorted input | Inconsistent keys/collation or numeric versus lexical order | Check using same delimiter, key and locale as join; do not hide errors. |
| Valid-looking output from failed pipeline | Masked upstream status | Enable pipefail, capture statuses promptly, reject staged result. |
| Header appears in middle | Header treated as data | Separate and validate header before sorting records. |
| CSV field split incorrectly | Quoting/embedded delimiter | Choose a format-aware parser. |
| Temporary storage runs low | Oversized workload or insufficient scratch | Stop safely, inspect own files, adjust budget or workload; no broad deletion. |
| Different order on another host | Locale, implementation or input differences | Record version, locale, checksum and exact comparator. |

Software engineering: order synthetic versioned build artifact names for inspection, not dependency resolution. Data engineering: sort validated simple records before join and reconciliation; later use format-aware tools for general data. DevOps/SRE: order normalized event timestamps and numeric latencies for inspection, not causation. ML/MLOps: deterministic manifests and dataset profiling rely on explicit sort keys and preservation of IDs; sorting is not shuffling, stratification or leakage prevention. Generative AI and infrastructure: order synthetic inference latencies or token counts in a declared unit; this is a local diagnostic, not a production cost optimizer. Backend/distributed systems: learn deterministic key ordering and tie policy, defer distributed partitioning and transactional semantics. Trade-offs: stable preserves arrival order but depends on input order; explicit tie keys improve reproducibility but require a meaningful key; human-readable order is convenient but less precise than raw bytes; larger buffers/parallelism can trade RAM for disk/time, not guarantee acceleration. Never present fabricated performance measurements.

## 14. Independent exercises (attempt before reviewing with a mentor)

Use a new authorized non-root workspace and small synthetic fixtures. Record predictions, commands, actual outputs, status, and independent expected data. Do not reuse the guided golden answers as your own. Each task must preserve input hashes and explain any expected serialization changes.

1. Build five signed decimal values and calculate lexical, ascending numeric and reverse numeric order by hand. Verify each order separately.
2. Build four scientific-notation/leading-plus values. Predict ordinary numeric prefixes and actual numbers, then compare modes. Explain precision risk.
3. Create five consistently scaled human-readable sizes; compute all exact byte counts separately. Explain why mixed unit labels are unsafe.
4. Create five version-like names with embedded digit runs; compare lexical and version sort. Give a SemVer counterexample conceptually.
5. Create colon-delimited records where `-k2` and `-k2,2` yield different order. Predict and demonstrate both.
6. Design a three-key sort: service ascending, latency descending, request ID ascending. Hand-create a golden result, compare content and count.
7. Construct three tied numeric keys with distinct payloads. Demonstrate default, stable, reverse stable, and unique-key output. State the lost-record count and explain why uniqueness may be wrong.
8. Validate sorted and disordered fixtures with matching and deliberately mismatched comparators. Distinguish status 1 from missing-file error.
9. Construct quoted CSV with a comma and show why naive key extraction misidentifies the field. Describe the appropriate parser contract without implementing a general CSV parser here.
10. Design a bounded log sort with normalized timestamps, a tie policy and failure injection. Verify old output survives failure and new output matches an independently calculated oracle. Record disk budget, locale, version and input hashes.

## 15. Reasoning questions

Attempt independently; full solutions are intentionally omitted for assessment independence.

1. What is the difference between a comparison key and output record?
2. Why is C-locale lexical ordering different from numerical ordering?
3. What does GNU `-n` do with an unrecognized numeric prefix, and why is that unsafe as validation?
4. Why can `-g` lose information even when its output looks ordered?
5. Why should storage figures be converted to bytes before sorting mixed units?
6. Why is `-V` not equivalent to SemVer precedence?
7. What is the difference between `-k2` and `-k2,2`?
8. How do primary and secondary keys interact?
9. What is GNU sort's last-resort comparison?
10. Does reverse stable sort reverse input order among tied records?
11. Why can stable sorting fail to produce byte-identical results across input permutations?
12. Why can `sort -u -k2,2n` discard nonidentical records?
13. What are statuses 0, 1 and 2 for GNU check mode?
14. Why is a matching row count insufficient to establish correctness?
15. What changes when a last line has no LF?
16. Why is piping into sort not a guarantee of bounded memory?
17. What is the difference between atomic visibility and durability?
18. How would you prove that two datasets are sorted by compatible join keys without accidentally treating identifiers numerically?

## 16. Mastery gate, evidence and next lesson

Proposed file-level gate (not a fixed original score): pass all safety gates, correctly predict each mode and tie policy, produce independently verified exact output for the three-key exercise, prove multiplicity preservation, explain unique-key loss, distinguish check status from errors, and demonstrate failure preserves prior output. Record environment/version/locale, input contract, checksum manifest, exact commands and statuses, independent expected result, actual output, differences and remediation, estimated resource budget and limitations. Do not publish confidential outputs. Do not claim learner mastery from reading or copying commands. If any gate fails, revisit the relevant section, rerun on a fresh fixture and explain the corrected reasoning without AI assistance. After passing, study lesson 11 (`11-uniq-counts-and-deduplication-after-sorting.md`), which deepens adjacent duplicate detection and retention policy. Lab 03 will combine sorting, aggregation and deduplication; later reliability lessons formalize staged publication and resource-aware sorting.

