# 09 — paste, join, and comm with Sorted Inputs

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `03-Linux-Text-and-Data-Processing/` |
| Subcategory | `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/` |
| Scheduled file | 09/59 |
| Version | 1.0 — reviewed candidate |
| Suggested study time | 4–6 hours, adjusted to demonstrated mastery |

## 1. Purpose, prerequisites and learning outcomes

Suppose a service inventory associates request IDs with latency values, and another inventory associates request IDs with regions. To investigate which regions have which latency values, you need to combine records by ID. If a region is missing, that absence is important evidence, not a value to invent. If the same ID appears twice in each input, there may be four possible pairs, not two. A positional merge may look plausible even when it assigns the wrong region to a request.

This lesson teaches three distinct operations on declared, simple text records: positional combination (`paste`), equality-based matching (`join`), and comparison of whole sorted lines (`comm`). The goal is to reason about input contracts, key identity, multiplicity, ordering, output shape and complete execution rather than memorize commands.

You should independently be able to:

- Identify a record, field, join key, payload, positional alignment and comparison unit.
- Combine corresponding lines and combine consecutive lines within each file using `paste`.
- Select compatible join keys, sort the inputs by those keys, check the order and join the records.
- Predict inner, left, right and full outer-like output and unmatched-only results for simple text.
- Calculate duplicate-key expansion and distinguish joined row counts from distinct identifiers.
- Classify left-only, right-only and common line occurrences using `comm`.
- Verify result contents, counts, statuses and input integrity independently; recognize successful emptiness and invalid partial output.
- Select appropriate tools for CSV, complex relationships and larger workloads rather than overextend simple line utilities.

### Admission diagnostic and curriculum dependencies

| Prerequisite | Demonstrate before proceeding |
|---|---|
| Stage 0 digital representation and filesystem basics | Distinguish bytes, text, physical lines and logical records. |
| Stage 1 overview and command-line foundations | Use a private non-root workspace; explain quoting, operands, stdout/stderr, exit status and Bash pipefail. |
| Stage 1 filesystem administration | Preserve inputs, identify regular files, check disk/inodes and verify hashes. |
| [Lesson 01](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Explain LF, CRLF, encoding and locale. |
| [Lesson 02](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Count bytes and LF separately from logical records. |
| [Lesson 03](../SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md) | Explain why previews do not prove complete correctness. |
| Lessons 04–07 | Use literal searches, quoting and status-aware diagnostics. |
| [Lesson 08](08-cut-delimiters-fields-and-character-ranges.md) | Extract the correct field from a declared simple delimiter format; preserve identifiers. |
| Lesson 10 — sorting (forward dependency) | Use the short sorting bridge in §3 before joining; study the complete lesson when scheduled. |

No SQL, Python, database or machine learning knowledge is assumed. Revisit failed diagnostic items before the guided exercises. The bridge intentionally introduces only the sorting required here; numeric, version, human-readable and multi-key sorting, stable ordering and detailed external sorting belong to lessons 10 and 38. Deduplication policy is deepened in lesson 11. Labs 03 and 08 and the ETL and dataset profiling projects later reuse these checks. None of these dependencies asserts that earlier candidates are frozen or that you have mastered them.

## 2. Three distinct models of combination

Use simple ASCII or valid UTF-8 text with LF-terminated physical records and a single declared separator. For the main join examples, `:` separates fields; fields contain neither colons nor LF, the key is nonempty, and all records in each file have their declared width. Keys are case-sensitive opaque strings: `001` is not `1`. Headers are absent except where expressly declared. Inputs are immutable for a run. These are input contracts, not automatic utility guarantees.

```text
A                 B
id1:120           id2:west
id2:80            id1:east

paste: row 1 with row 1, row 2 with row 2
id1:120:id2:west   <-- misaligned IDs
id2:80:id1:east    <-- misaligned IDs

join: after matching key order
id1:120:east
id2:80:west

comm: compare complete lines (not key fields)
id1:120 and id1:east are different lines
```

| Question | Utility | Comparison unit | Order requirement |
|---|---|---|---|
| Combine aligned records row by row? | `paste` | ordinal position | no lexical sorting required; correct positional alignment required |
| Combine payloads with the same ID? | `join` | selected key field | both inputs sorted compatibly by their respective keys |
| Which exact lines are missing, extra, shared? | `comm` | whole line | both inputs sorted compatibly by complete line |
| Compare logical CSV records containing quoted commas? | format-aware parser | parsed record/key | parser-specific; not raw delimiter splitting |

A positional operation never checks that two IDs agree. A keyed operation does not establish key uniqueness, valid values or referential integrity. A whole-line operation is not a key lookup. Sorting both files independently can corrupt positional alignment. Do not independently reorder two aligned feature and label lists and then paste them; preserve row association or join by a verified ID.

## 3. Minimal sorting prerequisite bridge

A sort orders records using a comparator. A join or comparison uses that comparator to advance through records without rescanning all earlier records. If the order is wrong, the consumer may advance past a key before its counterpart appears. It cannot reliably recover merely by seeing that key later.

For ASCII identifiers pin the locale in the dedicated lab session with `export LC_ALL=C`. This makes ordering predictable byte by byte, and case-sensitive equality is based on the bytes. It does not translate, normalize or validate a file's encoding. In other locales collation can treat distinct strings as equivalent; case-folding behavior may change. Keep the comparator, delimiter and key selection consistent from preparation to execution. For an authorized Unicode application choose and document the appropriate collation/normalization policy separately.

A minimal command reference (syntax examples, not additional exercises):

```text
LC_ALL=C sort -t ':' -k1,1 LEFT
LC_ALL=C sort -t ':' -k2,2 RIGHT
LC_ALL=C sort -c -t ':' -k1,1 LEFT_SORTED
LC_ALL=C sort -c -t ':' -k2,2 RIGHT_SORTED
LC_ALL=C sort -c WHOLE_LINE_SORTED_FILE
```

`-t ':'` defines the field separator; `-k1,1` restricts the sort key to field 1. `-k2,2` uses field 2. Do not confuse `-k1` (from the first field to the end) with `-k1,1`. GNU sort normally uses a whole-line comparison as a final tie-breaker. For a strict key-order-only check on GNU, use `sort -c -s -t ':' -k1,1` (stable mode disables that last comparison). A file sorted using the first example passes the corresponding check. A file with descending payloads within a repeated key can still be valid for join, even if a full sort comparison rejects it. `--check-order` on GNU join checks its actual join order. This subtlety matters for duplicate groups; it does not change what counts as a match.

With default blank-delimited `join`, use `sort -k1b,1` under the same locale to ignore leading blanks when selecting the default first field. Explicit delimiter mode does not collapse repeated separators; use matching `-t` on both. For `comm`, use plain `sort`, not key sorting. Numeric ordering (1,2,10) is not lexical ordering (1,10,2); do not feed `sort -n`, reverse sorting or version sorting into ordinary `join` or `comm`. Do not use `sort -u` merely to make a file sorted: it can discard meaningful rows. Sorting headers alongside data may corrupt header semantics.

If `sort -c` returns nonzero, distinguish an ordering violation from an input/read failure. GNU `sort -c` returns 1 for disorder and 2 for other errors. Do not proceed with either. In this lesson use the simple bridge, not the complete sorting lesson.

## 4. Practical environment and fixture setup (guided block 01)

Use a dedicated Bash session as an ordinary user in an approved Linux VM, WSL guest-native filesystem or other authorized private Linux workspace. The examples use GNU Coreutils (check your installed version). No network, root, package installation, real repositories, real financial transactions or personal data are required. If a required utility is absent or behavior differs, consult its local manual; record the compatibility limitation and do not blindly execute the GNU extensions. Never use production files. Use a fresh private workspace for each full run, never write to existing valuable input paths.

Proposed budget: synthetic inputs under 1 MiB, expected output under 1 MiB, scratch budget 20 MiB with free-space and inode checks, individual operations under 10 seconds. These are admission policies, not OS-enforced quotas. If you extend an exercise, calculate output expansion and check space/time limits before executing. `timeout` is not a memory/disk quota. Use a suitable isolated lab if actual enforcement is required. Avoid unbounded streams and attacker-writable trees; the safe-write demonstration assumes a private single-writer directory on one filesystem.

Before running, read the code, verify the current directory is approved, and check available CPU/memory/storage locally. Abort if any setup or test fails. The following blocks share the private directory created here. Keep the same shell session. `set -e` helps abort simple failures in this dedicated shell but has exceptions (conditionals, lists, substitutions); explicit checks still matter. The `if` branches intentionally inspect expected failures. Use `set -o pipefail` to make upstream pipeline failures visible. Do not paste these commands into an important ongoing shell session.

```bash
# Guided block 01 — create immutable synthetic inputs in a fresh workspace
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
set -e
set -o pipefail
umask 077
export LC_ALL=C
for tool in paste join comm sort cut wc cmp sha256sum mktemp od head tail grep cat mv rm mkdir df id; do
    command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 1; }
done
for tool in paste join comm sort; do
    version=$("$tool" --version) || exit 1
    case "$version" in *'GNU coreutils'*) ;; *) printf 'GNU variant required: %s\n' "$tool" >&2; exit 1;; esac
done
# Inspect these locally before proceeding (no private absolute paths in evidence).
df -Pk . > /dev/null
df -Pi . > /dev/null
lab=$(mktemp -d ./linux-join-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output
printf 'a:10\nb:20\n' > input/left.txt
printf 'a:west\nb:east\n' > input/right.txt
printf 'a\nb\n' > input/set1.txt
printf 'b\nc\n' > input/set2.txt
printf 'x\ny\nz\n' > input/long.txt
printf 'A\nB\n' > input/short.txt
printf 'b:20\na:10\nc:30\n' > input/left-unsorted.txt
printf 'west:a\nnorth:d\neast:b\n' > input/right-unsorted.txt
printf 'a:L1\na:L2\nb:L3\nc:L4\n' > input/dupl.txt
printf 'a:R1\na:R2\na:R3\nb:R4\nd:R5\n' > input/dupr.txt
printf 'a\na\nb\nd\n' > input/multi1.txt
printf 'a\nb\nb\nc\n' > input/multi2.txt
printf 'id:ms\nb:80\na:120\n' > input/latency.txt
printf 'id:region\na:east\nb:west\n' > input/region.txt
printf 'id,name\n1,"Doe, Jane"\n' > input/quoted.csv
printf '1\n10\n2\n' > input/ids.txt
printf 'a:\nb:0\n' > input/empty-field.txt
printf 'a:x\nc:y\n' > input/extra.txt
: > input/empty.txt
printf 'a\nc\nb\n' > input/disorder.txt
sha256sum input/*.txt input/quoted.csv > output/input.sha256
printf 'fixture count='; wc -l < output/input.sha256
```

Expected output (assuming the required tools are present):

```text
fixture count=20
```

`printf` creates precisely declared bytes. All input paths are fixed synthetic names; the glob is bounded by the unique private directory. The hash inventory is stored outside `input/`. `df` commands above check command success only; separately inspect the free-space and inode values, and stop if insufficient. Record utility versions using `paste --version`, `join --version`, `comm --version` and `sort --version`. Verify the locale using `locale` if installed. Input hashes protect the original bytes against accidental mutation, not the truth of the contents. Actual learner results must be collected locally; all expected outputs here are teaching oracles, not evidence you already performed the activities.

## 5. paste: positional combination

### 5.1 Execution model and syntax

`paste [OPTIONS] [FILE ...]` reads one line from each input, emits the payloads separated by delimiters and finishes the combined row with LF. The default separator is a tab, not a space. In parallel mode (the default), “parallel” describes the positional operation; it does not promise threads or simultaneous CPU execution. If one file reaches EOF, it contributes empty payloads until the longest file finishes. For nonempty finite files under our LF contract, row count is the maximum of input line counts. Equal counts do not prove alignment: the original ordering, IDs and missing-row policy must also be verified.

Serial mode `-s` takes the lines from one file and combines them into a single output line per file (test empty-file semantics on your implementation if relying on them). It is not the same as concatenating the files with `cat`. A delimiter list `-d LIST` cycles through separator characters; it is not a single multi-character separator. In parallel mode the cycle restarts for each row; in serial mode it restarts for each file. Portable escape elements include `\t` (tab), `\n` (newline), `\\` (backslash) and `\0` (empty separator, **not** a NUL byte). GNU `-z` changes the record terminator to NUL, not the field separator. Quote the list to prevent shell interpretation. Do not use `-d '\n'` if your downstream contract is one combined logical record per physical line.

### 5.2 Parallel and serial modes (guided block 02)

```bash
printf '%s\n' 'parallel:'
paste -d ':' input/long.txt input/short.txt
printf '%s\n' 'serial:'
paste -s -d ':' input/long.txt input/short.txt
printf '%s\n' 'cyclic:'
paste -d ':,' input/set1.txt input/set2.txt input/short.txt
printf '%s\n' 'no-separator:'
paste -d '\0' input/set1.txt input/set2.txt
```

Expected stdout:

```text
parallel:
x:A
y:B
z:
serial:
x:y:z
A:B
cyclic:
a:b,A
b:c,B
no-separator:
ab
bc
```

The third positional row has a separator followed by no right-hand payload. This padding is indistinguishable from a genuinely empty right-hand line using the result alone. A schema may need explicit presence information. `paste` does not reject length imbalance. If position pairing is critical, reject differences before combining and independently compare IDs or evidence of aligned order.

### 5.3 Standard input, default tab and exact bytes (guided block 03)

`-` denotes stdin. GNU paste also reads stdin when no input operand is provided. Repeated `-` operands consume successive records from the same stream; they do not rewind it or create independent copies. Limit any stdin source to known finite content. The following byte display avoids ambiguity between tabs and spaces.

```bash
printf 'p\nq\n' | paste -d ':' - input/short.txt
printf 'a\nb\nc\nd\n' | paste -d ':' - -
paste input/set1.txt input/set2.txt | od -An -tx1
```

Expected stdout (od spacing can differ):

```text
p:A
q:B
a:b
c:d
 61 09 62 0a 62 09 63 0a
```

The first tab-separated record has bytes `61 09 62 0a`, the second `62 09 63 0a`. If your real values can contain tabs or colons, the apparent output columns may be ambiguous. Use a parser/serializer that understands escaping and quoting rather than inserting delimiters blindly.

## 6. join: equality matching of sorted keys

### 6.1 Conceptual execution model

A join key is a field whose equality represents an intended relationship. Two rows with equal keys form a matching pair. Payloads are the remaining values. Conceptually, a sorted merge reads the current key from each side. If left key precedes right key, no future right key can match that left key (assuming correct order); advance the left group. If the right key precedes, advance the right group. If keys are equal, gather their groups and produce all matching pairs, then advance both groups. This is a conceptual algorithm, not a claim about every implementation's buffers or code paths.

```text
left cursor         right cursor
   a:10                a:west     equal -> a:10:west
   b:20                b:east     equal -> b:20:east
   c:30                d:north    c < d -> left-only c, advance left
   EOF                 d:north    right-only d
```

A default inner join emits only matched pairs. It does not raise an error because a key is unmatched. Outer-like options include unmatched lines when requested. `join` writes text, not typed relational rows; no schema enforcement, SQL NULL semantics, indexes, arbitrary conditions, multi-column key expressions or transactional consistency are supplied by the command.

### 6.2 Syntax and output schema

| Option | Purpose |
|---|---|
| `-t CHAR` | Explicit input and output field separator; default splits on blanks, ignoring leading blanks. |
| `-1 N`, `-2 N` | Select one-based key field N independently for each file. |
| `-j N` | GNU shorthand for the same key field in both inputs. |
| `-a 1`, `-a 2` | Include unpaired records from that input as well as pairs. Both options give full outer-like results. |
| `-v 1`, `-v 2` | Emit only unpaired records from selected input(s), not matched pairs. |
| `-o LIST` | Explicit output fields: `0` = selected key from either side; `1.2` = file 1 field 2; `2.1` = file 2 field 1. Quote the list. |
| `-e STRING` | Replacement for empty/missing selected fields; not a typed NULL and may conflate cases. |
| `--check-order` | GNU strict order checking, including fully pairable inputs. |
| `--nocheck-order` | GNU disables ordering checks; not a fix for unsorted inputs. Avoid in this course. |
| `--header` | GNU treats first line of each file as a header and emits header fields without matching header keys. |
| `-i` | GNU case-insensitive keys; requires compatible case-insensitive ordering, and an explicit identity policy. |
| `-z` | GNU NUL record terminators; not a general structured-data parser. |

`join [OPTIONS] FILE1 FILE2` requires two input operands. One can be `-` for stdin; not both. With explicit delimiter `:` and no `-o`, the default output contains the join key, remaining fields of file 1, then remaining fields of file 2. The join field may have been at another position; the default moves it to the beginning. For a stable downstream schema, especially unpaired rows, specify `-o '0,1.2,2.2'` or the correct fields for your key layout. GNU `-o auto` derives field counts from the first line of each file; later wide records can be truncated and short ones padded. Do not infer schema from the first record alone.

For text files under a C locale, a key is an exact byte string: numeric-looking values are not parsed numerically. Keys `001` and `1` are distinct, and `A` and `a` are distinct. Do not normalize case, whitespace or leading zeros silently. For default whitespace fields multiple blanks form separators; a colon-based schema treats empty fields as meaningful. Validate the input before trusting any match.

### 6.3 Roadmap example and differing key positions (guided block 04)

The roadmap's canonical example uses two preordered inputs and compares three distinct operations. Next, the intentionally unordered fixtures are sorted into separate files using the bridge; the second key is field 2, not field 1.

```bash
join --check-order -t ':' input/left.txt input/right.txt
comm --check-order -12 input/set1.txt input/set2.txt
paste -d ':' input/set1.txt input/set2.txt
printf '%s\n' 'different-key-positions:'
sort -t ':' -k1,1 input/left-unsorted.txt > output/left.sorted
sort -t ':' -k2,2 input/right-unsorted.txt > output/right.sorted
sort -c -t ':' -k1,1 output/left.sorted
sort -c -t ':' -k2,2 output/right.sorted
join --check-order -t ':' -1 1 -2 2 -o '0,1.2,2.1' output/left.sorted output/right.sorted
```

Expected stdout:

```text
a:10:west
b:20:east
b
a:b
b:c
different-key-positions:
a:10:west
b:20:east
```

The unmatched left key `c` and right key `d` are not emitted by default. For a request latency-to-region mapping this omission may be unacceptable unless the specification explicitly permits it. Verify unmatched records separately.

### 6.4 Join types and missing-value policy (guided block 05)

For the sorted files from block 04: left keys a,b,c; right keys a,b,d. With explicit output positions, the right payload is field 1. `[MISSING]` is a synthetic sentinel reserved outside the valid value domain. The inputs in this example contain no empty values. This makes it possible to distinguish unmatched rows from valid values in the resulting text. If empty fields are valid, a sentinel replacement may conflate valid emptiness and missing partner: preserve presence in separate evidence or use a richer representation.

```bash
printf '%s\n' 'left:'
join --check-order -t ':' -1 1 -2 2 -a 1 -e '[MISSING]' -o '0,1.2,2.1' output/left.sorted output/right.sorted
printf '%s\n' 'right:'
join --check-order -t ':' -1 1 -2 2 -a 2 -e '[MISSING]' -o '0,1.2,2.1' output/left.sorted output/right.sorted
printf '%s\n' 'full:'
join --check-order -t ':' -1 1 -2 2 -a 1 -a 2 -e '[MISSING]' -o '0,1.2,2.1' output/left.sorted output/right.sorted
printf '%s\n' 'left-only:'
join --check-order -t ':' -1 1 -2 2 -v 1 -o '0,1.2' output/left.sorted output/right.sorted
printf '%s\n' 'right-only:'
join --check-order -t ':' -1 1 -2 2 -v 2 -o '0,2.1' output/left.sorted output/right.sorted
```

Expected stdout:

```text
left:
a:10:west
b:20:east
c:30:[MISSING]
right:
a:10:west
b:20:east
d:[MISSING]:north
full:
a:10:west
b:20:east
c:30:[MISSING]
d:[MISSING]:north
left-only:
c:30
right-only:
d:north
```

`-a 1` is not left-only: it includes matched and unmatched left records. `-v 1` is unmatched-only. Two distinct source rows can share a key; a matching row count is not a count of matched unique keys. Use `0` in `-o` for outer-like outputs because `1.1` is absent on right-only rows and `2.2` is absent on left-only rows in this example.

### 6.5 Repeated keys, multiplicity and resource costs (guided block 06)

Let L(k) and R(k) be the number of source records on each side with key k. The inner join emits L(k) × R(k) pairs for that key. Total inner rows = sum of those products over keys. For a full outer-like result, add all L(k) where R(k)=0 and all R(k) where L(k)=0. The left outer-like result adds only unmatched left rows; the right adds only unmatched right rows. This formula is valid for an equality join with the same key comparator and each record participating once in its group, not for arbitrary database predicates.

| Key | Left records | Right records | Inner pairs | Left-only rows | Right-only rows |
|---|---:|---:|---:|---:|---:|
| a | 2 | 3 | 6 | 0 | 0 |
| b | 1 | 1 | 1 | 0 | 0 |
| c | 1 | 0 | 0 | 1 | 0 |
| d | 0 | 1 | 0 | 0 | 1 |
| Total | 4 | 5 | 7 | 1 | 1 |

Thus inner = 7, left = 8, right = 8, full = 9; matched distinct keys = 2. Three left records and four right records have partners. The seven pairs are not seven distinct left records. The identity policy for this exercise is intentionally many-to-many; in a one-to-one contract duplicate keys must instead fail validation before join. In one-to-many, check the designated unique side; in many-to-one, check the opposite side. Never arbitrarily deduplicate or choose a survivor to make counts match.

```bash
join --check-order -t ':' input/dupl.txt input/dupr.txt > output/pairs.txt
cat output/pairs.txt
printf 'inner='; wc -l < output/pairs.txt
join --check-order -t ':' -a 1 -a 2 -e '[MISSING]' -o '0,1.2,2.2' input/dupl.txt input/dupr.txt > output/all-pairs.txt
printf 'full='; wc -l < output/all-pairs.txt
```

Expected stdout on GNU Coreutils:

```text
a:L1:R1
a:L1:R2
a:L1:R3
a:L2:R1
a:L2:R2
a:L2:R3
b:L3:R4
inner=7
full=9
```

The exact within-group presentation should not become an undocumented cross-platform contract. If order matters, define it and verify it independently. A group with 1,000 records on both sides creates 1,000,000 pairs; at an illustrative 80 bytes per emitted record including LF, that is 80,000,000 bytes = 80 MB ≈ 76.29 MiB. A single group with 100,000 rows on both sides would create 10 billion pairs: at 80 bytes each, 800 GB (about 745.06 GiB). These are arithmetic estimates, not benchmarks, and the latter workload must not be generated. Predict maximum group products and output storage before running. Inputs may be small compared with output.

## 7. comm: sorted whole-line comparison

`comm [OPTIONS] FILE1 FILE2` compares complete sorted lines using the current collation. Default display has three classifications, not a rectangular tabular file: left-only has no prefix, right-only has one TAB, common has two TABs. Suppressing columns reduces indentation accordingly. This is not a CSV/TSV serialization format. Use single-class output for machine processing; the retained line may itself contain tabs.

| Options | Result |
|---|---|
| `-23` | Only occurrences unique to the first input |
| `-13` | Only occurrences unique to the second input |
| `-12` | Only paired common occurrences |
| `-3` | Both unmatched classes, differentiated by indentation |
| `--check-order` | GNU explicit sorted-input verification |
| `--output-delimiter=STR` | GNU custom class-prefix delimiter (not input parsing) |
| `--total` | GNU summary of class counts; suppress detailed columns if totals alone are wanted |
| `-z` | GNU NUL record mode; both inputs must be consistently sorted in that mode |

One operand can be `-`, not both. With ordinary `comm`, equality is whole-line equality under the selected comparator, not key equality. Under C and this text contract a common line is byte-identical (ignoring the record terminator). Trailing spaces and CR are significant. Under other collations equivalence may differ; use the same comparator and independently verify byte equality if the requirement demands it.

### 7.1 Classifying lines (guided block 07)

```bash
comm --check-order input/set1.txt input/set2.txt | od -An -tx1
printf '%s\n' 'left-only:'
comm --check-order -23 input/set1.txt input/set2.txt
printf '%s\n' 'right-only:'
comm --check-order -13 input/set1.txt input/set2.txt
printf '%s\n' 'common:'
comm --check-order -12 input/set1.txt input/set2.txt
printf '%s\n' 'summary:'
comm --check-order -123 --total --output-delimiter=':' input/set1.txt input/set2.txt
```

Expected stdout:

```text
 61 0a 09 09 62 0a 09 63 0a
left-only:
a
right-only:
c
common:
b
summary:
1:1:1:total
```

Decode the bytes: a + LF, TAB TAB b + LF, TAB c + LF. The summary reports one first-only, one second-only and one common. `comm` returns success when it compares unequal files correctly; it is not `cmp` and does not return a difference status as a Boolean indicator. A successful empty `comm -12` is possible. If checking equality, compare appropriate counts or use `cmp` for byte-identical files, after verifying the commands completed.

### 7.2 Duplicate lines: multiset rather than mathematical set (guided block 08)

For each distinct line x, if it occurs L times in file 1 and R times in file 2, common occurrences = min(L,R); first-only = max(L−R,0); second-only = max(R−L,0). Unlike join, `comm` pairs occurrences one for one rather than outputting their Cartesian product. For mathematical sets both inputs need an explicit unique-line policy, usually via sorting and deduplicating the projected lines, not silently deleting source records.

| Line | Left multiplicity | Right multiplicity | First-only | Second-only | Common |
|---|---:|---:|---:|---:|---:|
| a | 2 | 1 | 1 | 0 | 1 |
| b | 1 | 2 | 0 | 1 | 1 |
| c | 0 | 1 | 0 | 1 | 0 |
| d | 1 | 0 | 1 | 0 | 0 |
| Total | 4 | 4 | 2 | 2 | 2 |

Conservation: left count = first-only + common = 2+2=4; right count = second-only + common = 2+2=4. Combined multiset maximum multiplicity across the two sides has 2+2+2=6 occurrences. If the left and right were distinct sets of IDs instead, the union/intersection formulas operate on unique values only.

```bash
printf '%s\n' 'first-only:'
comm --check-order -23 input/multi1.txt input/multi2.txt
printf '%s\n' 'second-only:'
comm --check-order -13 input/multi1.txt input/multi2.txt
printf '%s\n' 'common:'
comm --check-order -12 input/multi1.txt input/multi2.txt
printf '%s\n' 'unique-set-common:'
sort -u input/multi1.txt > output/set1.unique
sort -u input/multi2.txt > output/set2.unique
comm --check-order -12 output/set1.unique output/set2.unique
```

Expected stdout:

```text
first-only:
a
d
second-only:
b
c
common:
a
b
unique-set-common:
a
b
```

The two common outputs happen to be identical here because common multiplicities are one. The left-only classification changes after deduplicating (a is no longer left-only); try that as independent practice. Preserve the original multiset inventory if repeated observations matter.

## 8. Header handling, record contracts and parser boundaries

Headers are metadata, not data rows. Do not blindly sort them into the body. If a file has a declared header, inspect it exactly, extract the body into a fresh output, sort by the correct key, and construct a well-defined result header. GNU join `--header` can be used if both first lines are headers; it does not validate the header names or count. With `--check-order`, only body records are subject to order checks. The following fixture uses ASCII exact keys and two fields per row. In a real workflow check every row, not only the header. A missing field or an empty key may be accepted and matched by utilities; reject such records under our contract. Keep invalid rows separate from valid-but-unmatched rows.

### 8.1 Explicit header handling (guided block 09)

```bash
[ "$(head -n 1 input/latency.txt)" = 'id:ms' ]
[ "$(head -n 1 input/region.txt)" = 'id:region' ]
# Preserve the header while sorting only the body.
{ head -n 1 input/latency.txt; tail -n +2 input/latency.txt | sort -t ':' -k1,1; } > output/latency.sorted
{ head -n 1 input/region.txt; tail -n +2 input/region.txt | sort -t ':' -k1,1; } > output/region.sorted
join --header --check-order -t ':' -o '0,1.2,2.2' output/latency.sorted output/region.sorted
```

Expected stdout:

```text
id:ms:region
a:120:east
b:80:west
```

For a portable variant, separate each body with `tail -n +2`, sort both bodies, verify the input headers, print a manually specified output header, then join the bodies into staging. Do not publish if any step fails. In this fixed guided fixture the width and values are declared; §10 demonstrates a stricter validation workflow.

### 8.2 Empty, missing, quoted and incompatible fields (guided block 10)

A header is not always required, nor is an empty field inherently invalid. The domain contract decides. `join -e` replaces selected empty fields as well as absent fields in the tested implementation. A sentinel that can occur naturally in data is ambiguous. This example deliberately violates the main nonempty-payload assumption to show what the utility does, not what the main validator should accept. `paste` is not a parser, `cut` splits literal delimiters, and `join -t ','` is no better for general CSV quoted commas or multiline fields. The correct logical CSV name in the fixture is `Doe, Jane` (one field), not two columns. An escaped delimiter can create the same ambiguity in custom formats. Use a format-aware parser in lessons 26–27, not a clever delimiter hack. TSV is safe for these commands only with a declared unescaped tab format and no embedded tab or LF in a field.

```bash
printf '%s\n' 'replacement:'
join --check-order -t ':' -a 1 -e '[MISSING]' -o '0,1.2,2.2' input/empty-field.txt input/extra.txt
printf '%s\n' 'naive CSV projection (incorrect):'
cut -d ',' -f 2 input/quoted.csv
printf '%s\n' 'lexical IDs:'
sort input/ids.txt
```

Expected stdout:

```text
replacement:
a:[MISSING]:x
b:0:[MISSING]
naive CSV projection (incorrect):
name
"Doe
lexical IDs:
1
10
2
```

Here a's left value is present but empty, while b's right partner is absent; the same replacement marker covers different cases. b's `0` is a valid textual value. Do not convert it to missing. In the main contract, reject empty keys, invalid widths, disallowed characters, stray CR, malformed text and values outside the schema before combination. If Unicode keys are expected, validate encoding and document normalization; byte equality does not imply human-equivalent names. A case-insensitive match can create duplicate-key groups that did not previously exist. A delimiter's multi-byte support is implementation-sensitive; this lesson uses single-byte ASCII separators only.

For real structured data, use CSV-aware tooling, jq for JSON/JSONL, or appropriate general-purpose programs later. A database can enforce uniqueness, foreign keys, multi-column joins, transactions and null semantics when configured correctly. Neither a database nor `join` automatically guarantees business correctness; choose the right representation and validate its constraints.

## 9. Errors, order checks and partial results (guided block 11)

Exit status 0 from paste/join/comm indicates normal completion, not a guarantee that the output is semantically valid. Nonzero signals failure; consult the local documentation rather than assuming grep's 0/1/2 conventions apply. `join` with no pairs and `comm` with no common lines can both succeed with zero bytes of output. A GNU default order check can miss disorder in certain fully pairable inputs. Use strict `--check-order` and prevalidate sorting under the exact comparator. Never use `--nocheck-order` to suppress a real problem.

A late read error, output write failure or order failure may leave partial output. Redirection opens/truncates the destination before the program starts. Do not redirect to an input or a final important output. `set -o pipefail` exposes a failing upstream command even if a later count succeeds; it does not undo output. Expected early consumer closure may generate SIGPIPE; do not use `head` to validate the full join. Capture statuses immediately, keep stderr separate, and discard failed staged output. The following intentionally triggers errors only in the private fixture directory and leaves them in diagnostic files, not in final output. `sort -c` and strict comm/join checks are diagnostic examples, not a substitute for a separate schema validator.

```bash
if sort -c input/disorder.txt > output/sort.bad 2> output/sort.err; then
    printf '%s\n' 'unexpected sort success'; exit 1
else
    printf '%s\n' 'sort rejected disorder'
fi
if comm --check-order input/disorder.txt input/set2.txt > output/comm.bad 2> output/comm.err; then
    printf '%s\n' 'unexpected comm success'; exit 1
else
    printf '%s\n' 'comm rejected disorder'
fi
if join --check-order -t ':' input/left-unsorted.txt input/right.txt > output/join.bad 2> output/join.err; then
    printf '%s\n' 'unexpected join success'; exit 1
else
    printf '%s\n' 'join rejected disorder'
fi
if paste input/set1.txt input/absent.txt > output/paste.bad 2> output/paste.err; then
    printf '%s\n' 'unexpected paste success'; exit 1
else
    printf '%s\n' 'paste rejected missing input'
fi
join --check-order -t ':' input/left.txt input/empty.txt > output/no-match.txt
[ ! -s output/no-match.txt ]
printf '%s\n' 'empty inner join succeeded'
```

Expected stdout:

```text
sort rejected disorder
comm rejected disorder
join rejected disorder
paste rejected missing input
empty inner join succeeded
```

Inspect synthetic diagnostic files locally, and record the actual status in the independent exercise (avoid printing a sensitive path). The nonzero tests above prove rejection of the controlled cases, not all failures. Whether `.bad` outputs contain partial bytes depends on implementation and the point of failure; never trust them. Empty output has meaning only after the intended input existence, schema, order and status have been established. Do not classify a missing file as an empty dataset.

## 10. Integrated reconciliation: validate, match, audit, stage (guided block 12)

Problem: combine the latency and region bodies already prepared from the fixed fixtures; require exactly two well-formed records in each original body, unique key in each side, complete matching, correct output fields and expected exact bytes. It is a tiny one-to-one join, not a universal ingestion system. The validator uses fixed ASCII grammar and checks the actual source bodies, not just the sorted derivative. Counts plus exact independent expected values form the acceptance oracle. Sorting is checked again on both staged copies. Verify uniqueness by comparing record count to the count of distinct projected keys; do not deduplicate original records. If you need many-to-many semantics, explicitly substitute the cardinality contract instead.

```bash
# This exercise runs only inside the private, single-writer lab.
# The original fixtures were declared with exactly one header and two LF records.
tail -n +2 input/latency.txt > output/latency.body
tail -n +2 input/region.txt > output/region.body
# Fixed grammar validators; grep -v status 1 means no invalid line.
for spec in latency region; do
    case "$spec" in
        latency) pattern='[a-z]+:[0-9]+';;
        region) pattern='[a-z]+:(east|west)' ;;
    esac
    if grep -E -x -v -e "$pattern" "output/$spec.body" > "output/$spec.rejects"; then
        printf '%s\n' 'invalid input' >&2; exit 1
    else
        status=$?; [ "$status" -eq 1 ] || exit 1
    fi
    [ "$(wc -l < "output/$spec.body")" -eq 2 ]
    sort -t ':' -k1,1 "output/$spec.body" > "output/$spec.keys-sorted"
    sort -c -t ':' -k1,1 "output/$spec.keys-sorted"
    cut -d ':' -f 1 "output/$spec.keys-sorted" > "output/$spec.keys"
    sort -u "output/$spec.keys" > "output/$spec.unique"
    cmp -s "output/$spec.keys" "output/$spec.unique" || { printf '%s\n' 'duplicate key' >&2; exit 1; }
done
comm --check-order -23 output/latency.keys output/region.keys > output/missing-region.txt
comm --check-order -13 output/latency.keys output/region.keys > output/missing-latency.txt
[ ! -s output/missing-region.txt ] && [ ! -s output/missing-latency.txt ] || exit 1
printf 'a:120:east\nb:80:west\n' > output/expected.txt
(
    tmp=$(mktemp output/.join-stage.XXXXXX) || exit 1
    trap 'rm -f -- "$tmp"' EXIT
    join --check-order -t ':' -o '0,1.2,2.2' output/latency.keys-sorted output/region.keys-sorted > "$tmp" || exit 1
    [ "$(wc -l < "$tmp")" -eq 2 ] || exit 1
    cmp -s "$tmp" output/expected.txt || exit 1
    # Only the explicitly authorized private target may be replaced.
    if [ -L output/reconciled.txt ] || { [ -e output/reconciled.txt ] && [ ! -f output/reconciled.txt ]; }; then exit 1; fi
    mv -T -- "$tmp" output/reconciled.txt || exit 1
)
cat output/reconciled.txt
printf 'published bytes='; wc -c < output/reconciled.txt
sha256sum -c --status output/input.sha256
printf '%s\n' 'input integrity OK'
```

Expected stdout:

```text
a:120:east
b:80:west
published bytes=21
input integrity OK
```

The fixed oracle is constructed by hand from the input records (a latency 120/east, b latency 80/west), not by a second call to the same join. a's output length is 11 bytes including LF, b's is 10 bytes including LF; 11 + 10 = 21 bytes in total. The validator is limited to the known LF-terminated ASCII fixture, exact header check in block 09, width 2 and the declared grammar. It is not general Unicode, arbitrary CSV, hostile concurrent-input or newline-framing validation. Under a different input contract check encoding, exact LF termination, key range, domain and expected counts before running. Reconcile rejected and unmatched records explicitly. The staging rename occurs beside its target on the same filesystem and only after checks. It is not crash durability or a transaction across multiple files; lessons 36–39 extend these guarantees. A single writer is assumed. A SIGKILL can leave owned temporary files; inspect and remove only known owned staging files after confirming no writer remains.

## 11. Operational reasoning, safety and compatibility

For N and M finite records in compatible sorted order, the conceptual merge scan requires O(N+M) record advances, plus output work. A join with duplicate groups may retain group data and emit P pairs, so a useful cost model includes O(N+M+P) record-related work, plus bytes per comparison, buffering, storage and sorting. That is a model, not a bound on implementation RSS or runtime. `comm` can advance one line at a time and does not need a Cartesian product. `paste` can operate in positional order, but a long line or serial output can be huge. The number of file descriptors and downstream I/O also matter. Input records, comparator complexity and implementation determine actual costs. Sorting unordered inputs can require memory and scratch space; detailed sort resource control is deferred to lesson 38.

Example: if the two files each contain 50,000 unique keys of which 40,000 are shared, inner result 40,000, left-only and right-only each 10,000, full outer-like output 60,000. Matched left coverage = 40,000/50,000 = 80%. At an assumed 100 bytes per full output row, 60,000 × 100 = 6,000,000 bytes = 6 MB ≈ 5.72 MiB. This does not include the input, sorted copies, temporary runs or metadata. If keys are not unique, use the group cardinality formulas rather than this distinct-key arithmetic. Do not benchmark on real datasets to demonstrate this; measure a small admitted workload only if necessary and record version, locale and inputs.

| Area | Required approach |
|---|---|
| POSIX portable core | `paste -s/-d`, `join -t/-1/-2/-a/-v/-o/-e`, `comm -1/-2/-3` for declared text inputs. Consult local documentation for precise standard/implementation behavior. |
| GNU extensions | `--check-order`, `--header`, `-o auto`, `-j`, `-i` for join; `--total`/`--output-delimiter` for comm; `-z` for NUL modes; GNU `sort -s`, `mv -T`, `sha256sum --status`. Do not assume BSD/BusyBox equivalents. |
| Locale | Use C for exact ASCII/byte ordering in this lab; do not infer locale from file encoding. Match sort and comparison keys and case policy. |
| Native Linux/VM/WSL/container | Use trusted installed utilities, non-root, guest-native private files; verify the exact local behavior. Filesystem and locale availability can differ. |
| Safety | Use fixed or quoted operands, `--` for supported tools if needed, explicit paths and approved finite regular files; don't follow arbitrary symlinks or scan outside scope. |
| Privacy | Synthetic records only. Share sanitized counts/statuses, not real IDs, request payloads, personal filenames or credentials. |
| Failure and recovery | Keep originals immutable; do not publish until all checks pass. On failure retain prior good output, inspect diagnostics and remove only owned synthetic temporary files as allowed. |
| Cost | Avoid expensive infrastructure: bounded local fixture tests are sufficient. Estimate expansion and scratch storage first. |

If strict GNU order checks are unavailable, pre-sort and verify using a compatible `sort -c` under identical comparison conditions; keep statuses explicit and verify the independent result. Do not simulate a successful exercise by substituting unverified syntax. Standard portable text files have constraints such as newline termination; GNU behavior for unterminated records is not a general portability guarantee. If using NUL modes for arbitrary filenames later, use NUL-compatible producers, sort and consumers end to end; newline-based `wc -l` will not count NUL records. This lesson uses simple names and LF text, not arbitrary filename inventories (lessons 18–19).

### Troubleshooting matrix

| Symptom | Possible explanation | Diagnostic and correction |
|---|---|---|
| `paste` produced an apparently wrong association | Missing row or mismatched order | Compare original IDs and counts before combining; prefer keyed matching. |
| Empty padded last field | Unequal lengths or legitimate empty input | Inspect source counts and presence contract; don't infer NULL. |
| `join` output empty | Disjoint keys, wrong key, locale/format mismatch | Inspect statuses, declared separator, extracted keys, order and unmatched-only output. |
| Join reports not sorted | Wrong key, order, locale or header included | Sort body by same key and comparator; use `--check-order`. |
| Join output much larger than expected | Many-to-many group expansion | Predict sum of products and check uniqueness policy; don't run an oversized test. |
| `comm` marks similar rows as different | Whole-line comparison includes payload, CR or spaces | Inspect bytes; project declared keys if key comparison is required. |
| `comm` common count differs from unique count | Duplicate occurrences | Choose and document multiset or set policy; preserve raw inputs. |
| Output missing field | Wrong output selector, short record or absent partner | Validate widths, key/presence policy and explicit `-o` schema. |
| All commands return zero but result is wrong | Invalid semantic assumptions | Independently calculate key counts, exact expected pairs and unmatched records. |
| Nonzero with a nonempty result | Late failure after partial output | Inspect separate stderr/status, reject entire staged output; rerun after correction. |

## 12. Engineering applications and boundaries

In software engineering, compare expected and generated artifact inventories to find missing or extra entries. In data engineering, reconcile simple reference tables and fact IDs before using format-aware ETL or SQL. In DevOps/SRE, correlate synthetic deployment IDs and service names, compare desired and observed resources; ID equality or time correlation alone does not prove cause. In ML/MLOps, match feature IDs with labels, detect missing labels and reject ambiguous duplicates; a join does not establish dataset suitability or eliminate leakage. In Generative AI and AI Agent Engineering, correlate sanitized synthetic request IDs with event metadata while distinguishing event counts from unique requests and retry attempts. In infrastructure engineering, reconcile provisioned versus observed artifact inventories and capacities. None of these tasks requires real model endpoints, paid APIs or a production service at this stage. Advanced SQL joins, composite relationships, many-to-many business modeling, distributed processing, observability and AI performance optimization belong to later disciplines.

## 13. Independent exercises (do not read a complete solution before attempting)

Use new private synthetic fixtures, predict outcomes on paper, then verify command statuses and exact result bytes. Keep expected output independently constructed, not copied from actual output. Do not edit the guided inputs. For each exercise submit input contract, command choice, predicted result, actual stdout/stderr/status, count reconciliation, input hashes and limitations. No full solutions are provided here; compare against manual enumeration or a reviewer-approved oracle after your attempt.

1. **Positional imbalance:** Create a four-line left list and two-line right list; include one actual empty right line. Explain which output positions cannot distinguish absence from emptiness. Show expected row count and a byte-level tab check.
2. **Serial and cycling delimiters:** Create three small files, choose a two-character delimiter list and predict serial versus parallel outputs. Include a single-line file. Prove the delimiter cycle reset.
3. **Key placement:** Build two files with ID in field 2 of the left and field 3 of the right. Sort on the correct fields, select an explicit output schema and show correct matches with at least one unmatched record per side.
4. **One-to-one versus repeated keys:** Create groups of 3×2 and 1×2 plus one unmatched record. Calculate expected pairs and reject under a one-to-one policy. Demonstrate a deliberately authorized many-to-many version only after confirming the small output budget.
5. **Header and data contracts:** Use a header plus a valid row, short row, empty key and delimiter embedded in a payload. Design a fail-closed validator before joining. State why the invalid cases are not merely unmatched keys.
6. **Multiset comparison:** Use different multiplicities of two values, one shared unique value and one left-only value. Predict all three comm classes and reconcile counts before and after distinct-set projection.
7. **Order and locale:** Use ASCII IDs `001`, `1`, `2`, `10`, `A`, `a`. Predict lexical order, explain why numeric order is invalid for ordinary comm, and test strict order detection with deliberately disordered files.
8. **Status and safe output:** Seed a known prior synthetic result. Inject a missing input or unsorted input, redirect only to fresh staging, verify nonzero and unchanged prior hash; then publish a valid result twice and compare bytes. Do not claim crash durability.
9. **Format-aware boundary:** Use a tiny quoted CSV containing a comma and an embedded LF. Describe the correct logical records manually and demonstrate why raw delimiter operations are incorrect. Defer the parser implementation to lessons 26–27.
10. **Dataset reconciliation:** Design a tiny synthetic feature/label manifest with duplicate IDs, missing labels and extra labels. Choose a cardinality policy, produce a discrepancy inventory, and explain whether joining should be blocked. Do not train a model.

## 14. Technical reasoning questions

Answer without running commands first; then verify any proposed commands against your own fresh fixtures.

1. Why is equal line count insufficient evidence for a positional merge?
2. What happens when paste reaches EOF on one of several inputs?
3. How do `paste -s` and default mode differ? What is `-d '\0'`?
4. Why is `sort -t ':' -k2,2` appropriate for a second-field join key but not generally for comm?
5. What happens to 4×5 records sharing one key? How does this differ from comm on identical repeated lines?
6. Why is `-a 1` not equivalent to `-v 1`?
7. What does output selector `0` mean, and why does it matter for right-only rows?
8. Why might a sentinel confuse present empty fields and absent partners?
9. Explain why key equality does not prove the payload values are correct.
10. What distinguishes 0 status with no output from a failed command with partial output?
11. Why may default join checks fail to diagnose some disordered inputs?
12. Why does using `LC_ALL=C` not repair text encoding? Why must all ordering steps agree?
13. If L=1000 and R=2000 for one key, and each output row is 60 bytes including LF, calculate expected pairs and byte volume without generating them.
14. With comm counts left-only=7, right-only=3, common=8, calculate both input occurrence counts.
15. Why is a raw comma delimiter insufficient for general CSV? When would a simple TSV contract be acceptable?
16. Why does a successful staged rename not establish durable or multi-file transactional publication?
17. Explain why a streaming merge cannot automatically guarantee constant memory and storage for arbitrary duplicate groups.
18. What evidence would distinguish duplicate events from duplicate business entities in an inference-log use case?

## 15. Evidence, cleanup and mastery gate

Recommended evidence fields: lesson identifier and environment version; declared delimiter/encoding/record rule; sorted-key contract; predicted cardinality per key; expected output and actual result; complete input/output counts and hashes; statuses and sanitized diagnostics; separate unmatched and rejected counts; limitations; corrective action and rerun. Mark documentation-only outcomes as such. Evidence of a passing guided example is not evidence of independent learner mastery.

Proposed file-level mastery gate (learning guidance, not an original official scoring threshold):

| Capability | Evidence required |
|---|---|
| Conceptual distinction | Explain all three operation models and give a counterexample for each misuse. |
| Correct execution | Complete all guided blocks with expected output and input hashes intact in an admitted environment. |
| Cardinality | Correctly derive inner and full row counts on a new duplicate-key corpus, distinguish distinct keys and occurrences. |
| Data contract | Show explicit key, width, format, delimiter, missing-value and uniqueness rules; reject unsupported input. |
| Comparison | Reconcile all three comm counts independently on duplicate-containing inputs. |
| Reliability | Show expected failure and preserve a previously validated synthetic result; explain empty successful output. |
| Independence | Complete the independent tasks without copying a complete solution; defend the approach and limitations orally or in writing. |

A failure of safety, correctness, cardinality, format validation or independent verification is blocking regardless of other results. Revisit the relevant section, repeat on a fresh fixture, and reassess. If utilities or locale unavailable, study conceptual content and mark execution pending rather than claim mastery. After work, retain only approved sanitized evidence. Exit the dedicated shell after recording the lab path. Inspect the known private directory and remove only its owned synthetic files under the stage's authorized cleanup policy; no broad recursive deletion, no cleanup of user data, no removal of a directory while another process is using it. Do not run these commands outside the controlled workspace.

## 16. Next learning step

The original next scheduled file is `10-sort-numeric-human-version-key-and-stable-sorting.md`. This lesson used a minimal key-order bridge to make join and comm safe without changing the curriculum's original file order. Continue to the complete sorting lesson after the relevant readiness checks. Lesson 11 deepens deduplication; later AWK lessons develop grouping and aggregation; structured-format lessons provide the proper parser alternatives. Use the original roadmap and assessment documents as the authority when they are available, and reconcile conflicts explicitly.
