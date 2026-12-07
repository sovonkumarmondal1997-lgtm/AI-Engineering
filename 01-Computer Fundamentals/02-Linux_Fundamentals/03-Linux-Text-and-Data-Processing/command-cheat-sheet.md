# Linux Text and Data Processing — Command Cheat Sheet

| Field | Value |
|---|---|
| Discipline / stage | `01-Computer Fundamentals/` / `02-Linux_Fundamentals/` |
| Module | `03-Linux-Text-and-Data-Processing/` |
| File | `command-cheat-sheet.md` — 55/59, supporting document 5/9 |
| Version | 1.0 — reviewed reference candidate; unconditional freeze withheld |
| Review date | 2026-12-06 |

## 1. How to use this reference

This is a compact retrieval aid, not a replacement for the lessons, labs or project acceptance criteria. Learn the owning lesson first, then choose a command by intent, declare its input contract, predict the result, execute on a fresh synthetic fixture and verify both status and data. Make your own one-page reference using the starter below: include only commands you can explain without assistance. The extended tables supply lookup details, not a requirement to memorize every option.

Read the [module guide](README.md), [laboratory guide](Labs/README.md), [project guide](Projects/README.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md). The recall drills, learning notes, mastery assessment and practice questions are later scheduled documents, not yet generated here.

**Source authority:** the attached `03-Linux-Text-and-Data-Processing(2).md` section 8 specifies the 11-family starter; its topic sections, `Pasted text(20261204-222516).txt` and `Computer_Fundamentals(20261204-222049).md` define coverage. The three available trees match. The exact older `Computer_Fundamentals(2).md` and actual lesson bodies 01–19 are unavailable; commands for those topics are grounded in the roadmap, existing exercises, manuals and new bounded tests, not a claim to have reread the absent bodies. Existing file-specific contracts take precedence.

### One-page starter — command choice by intent

| Intent | Family | Critical constraint |
|---|---|---|
| Inspect | `wc`, `head`, `tail`, `od`, `strings` | Physical counts and previews are not logical validation |
| Search | `grep -F/-E/-n`, `rg`, `find` | Quote patterns; authorize scope; interpret no match |
| Fields | `cut`, `paste`, `join`, `comm` | Simple declared data; matching order and key cardinality |
| Sort/dedup | `sort -n/-h/-V/-k/-s`, `uniq -c` | Locale, key equality, adjacent duplicates |
| Transform | `tr`, `sed -E`, `awk -F` | Validate fields before arithmetic; no in-place edit |
| Batch | `find -print0`, `xargs -0 -r`, `find -exec ... +` | Preserve argument boundaries and check worker statuses |
| Split/view | `tee`, `split`, `csplit`, `fold`, `column`, `nl` | Formatting is not parsing; chunks may cut records |
| Encoding | `iconv`, `base64 -d`, `dos2unix -n` | Stage output; verify conversion; Base64 is not encryption |
| Structured | `csvcut`, `mlr --csv`, `jq`, `yq` | Parser/version/dialect; syntax is not schema |
| Compressed | `zcat`, `zgrep`, `zstdcat`, `gzip -t` | Bound decoding; late failures may emit valid-looking bytes |
| Reliability | `pipefail`, `PIPESTATUS`, `mktemp`, `mv -T`, `sha256sum -c` | Verify before publish; rename is not durability |

### Reading notation and safety

- **P** = common POSIX-style syntax (check options and installed implementation); **G** = GNU-specific or GNU-oriented example; **B** = Bash; **T** = separate tool or implementation-specific syntax. Some newer POSIX versions standardize formerly GNU options; do not infer support from this label. **D** = documentation/reference only, not executed here. Inline examples are lookup syntax or illustrative fragments, not a sequence to paste blindly. C00–C11 are the complete executable examples; their bounded results are recorded in §16. A passing family test is not exhaustive verification of every inline variant.
- Unless an exception is listed, status 0 means the utility completed its operation, nonzero means failure or a tool-specific condition. Status 0 does not certify correctness. Commands read stdin where supported or a named regular file, write stdout unless an output option/redirection is used. Shell `>` opens/truncates before the command starts; never redirect back into input. Write only new synthetic destinations or authorized staged candidates. `tee`, `split`, `csplit`, `mv`, `dos2unix -n` and output redirections write files; avoid in-place modes (`sed -i`, `mlr -I`, `yq -i`, plain `dos2unix file`).
- Quote shell expansions (`"$file"`), use single quotes around literal filters, use `--` where supported and `./` prefixes for leading-dash names. Do not interpret filename data as shell code. No `eval`, unsafe recursive mutation, root, production logs, real secrets, or network installation. Check versions, authorization, `pwd -P`, `df -h .`, `df -i .`, available RAM and tool availability before work. Use private Linux-native storage, not an untrusted shared directory. Stop on unexpected status or result. Prefer owner-specific limits; for these tiny fixtures use <1 MiB inputs, ≤10 MiB total synthetic data, 100 MiB scratch admission and ≤10 seconds per bounded demonstration. These are planning limits, not hard OS quotas. No paid services required.
- Run C00 in a dedicated Bash session as an ordinary user from an approved writable directory; each subsequent C-block is a subshell that fails on unexpected commands. Stop if any block fails; do not continue with partial output. Blocks use only the generated fixtures, create named outputs in `out/`, and should be run once per fresh workspace. No cleanup of existing data. Keep the workspace for evidence and remove only your own verified lab artifacts under your lab policy. GNU tools, Bash, jq, rg and zstd are required for the full checked path; if absent, skip the affected block and mark pending, consult its owning lesson. Optional absent tools are listed separately.

**C00 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
if [ "$(id -u)" -eq 0 ]; then printf 'ordinary user required\n' >&2; exit 1; fi
umask 077
lab=$(mktemp -d ./text-reference.XXXXXX) || exit 1
cd -- "$lab" || exit 1
export LC_ALL=C TZ=UTC
set -o pipefail
mkdir input input/names out || exit 1
printf 'INFO req-1 ok\nERROR req-2 rate\nERROR req-3 timeout\n' > input/log.txt || exit 1
printf 'a.b\naxb\n' > input/patterns || exit 1
printf 'a:10\nb:5\na:20\n' > input/groups || exit 1
printf 'a:10\nb:20\n' > input/left || exit 1
printf 'a:west\nb:east\n' > input/right || exit 1
printf 'a\nb\n' > input/set1 || exit 1
printf 'b\nc\n' > input/set2 || exit 1
printf 'one\ntwo' > input/unterminated || exit 1
printf 'user=demo token=LABTOKEN_ALPHA\n' > input/redact || exit 1
printf x > 'input/names/a space.txt' || exit 1
printf yy > $'input/names/line\nbreak.txt' || exit 1
printf 'id,name\n001,"Doe, Jane"\n' > input/quoted.csv || exit 1
printf '{"id":"r1","value":null,"enabled":false}\n' > input/object.json || exit 1
printf '[{"id":"r1","level":"INFO"},{"id":"r2","level":"ERROR"},{"id":"r3","level":"ERROR"}]\n' > input/events.json || exit 1
jq -c '.[]' input/events.json > input/events.jsonl || exit 1
printf 'service:\n  port: 8080\n' > input/config.yaml || exit 1
printf 'A\r\nB\r\n' > input/crlf || exit 1
printf '\351\n' > input/latin1 || exit 1
printf 'ready\n'
```

Expected stdout:

```text
ready
```

## 2. Inspect — lessons 01–03, 22

Distinguish bytes, LF characters, logical records, decoded characters and display columns. C locale gives deterministic byte ordering; `locale -a` lists installed locales. Choose a UTF-8 locale explicitly when counting Unicode characters.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| Bytes / characters / records (01–02) | `wc -c < file`; `wc -m < file`; `wc -l < file`; `wc -w < file` | Byte count, locale-sensitive character count, LF count, whitespace-separated words; P. `wc -L` is GNU maximum display width, not bytes. |
| Preview (03) | `head -n 5 file`; `tail -n 5 file`; `tail -n +2 file` | First/last lines or starting at line 2; P. `head -c 16` is GNU-oriented byte preview; may split UTF-8. `tail -f` waits for changes; use a timeout, not unbounded follow. |
| Byte inspection (22) | `od -An -tx1 -N16 file`; `strings -a -n 4 file` | Hex bytes or printable runs; G/T; inspect bounded synthetic files only, not secrets or entire binary dump. |

**Negative case:** A file containing `one
 two` (without the space) has one LF but two logical records if final unterminated text is accepted; `wc -l` alone undercounts.

**C01 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
[ "$(wc -c < input/log.txt)" -eq 51 ]
[ "$(wc -l < input/log.txt)" -eq 3 ]
[ "$(wc -w < input/log.txt)" -eq 9 ]
[ "$(wc -l < input/unterminated)" -eq 1 ]
[ "$(awk 'END{print NR}' input/unterminated)" -eq 2 ]
[ "$(head -n 1 input/log.txt)" = 'INFO req-1 ok' ]
[ "$(tail -n 1 input/log.txt)" = 'ERROR req-3 timeout' ]
[ "$(printf 'A\n' | od -An -tx1 | tr -d ' \n')" = 410a ]
[ "$(printf '\000ABCD\000' | strings -a -n 4)" = ABCD ]
printf 'inspect: 51 bytes; 3 LF; unterminated: 1 LF, 2 records\n'
)
```

Expected stdout:

```text
inspect: 51 bytes; 3 LF; unterminated: 1 LF, 2 records
```

## 3. Search and patterns — lessons 04–07

BRE is default for grep and sed; ERE uses `-E`, fixed strings use `-F` with grep/rg. Quote the regex to prevent shell expansion. `^` and `$` anchor; `.` matches one character under engine rules; `[[:digit:]]` is a class, `[0-9]` ASCII under C; `(ab|cd)` alternation/group in ERE; `*`, `+`, `?`, `{m,n}` quantify in ERE (BRE grouping and intervals use backslashes; GNU BRE extensions are not universal). Rust regex used by default in rg lacks general backreferences/lookaround; PCRE2 is optional and different.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| Line, case, invert, count (04) | `grep -n -i -e error file`; `grep -v -e INFO file`; `grep -c -e ERROR file` | Selected lines, optionally line numbers/count. P. Count selected lines, not occurrences; 0 match, 1 none, 2 GNU error. |
| Fixed/ERE and scope (05–06) | `grep -F -e a.b file`; `grep -E -e '^req-[0-9]+$' file`; `grep -r --include='*.txt' -e ERROR input/` | Literal vs regex; G recursive options. `-r` differs from `-R` symlink behavior. Do not broaden scope to host tree. |
| ripgrep (07) | `rg -n -F -e ERROR input/log.txt`; `rg --files input/`; `rg --hidden --no-ignore -g '*.txt' -e ERROR input/` | T. Default recursive ignore/hidden/binary filters; explicit paths can differ. 0 match, 1 none, 2 error. `--hidden` and `--no-ignore` only when authorized. |
| Find scope (19) | `find -P input/names -type f -print0` | G. NUL-separated regular-file paths, not content search. Do not follow symlinks unless specifically authorized. |

**Negative case:** A regex `a.b` selects both a.b and axb; literal mode selects only a.b. No match is not a missing-file error. Avoid `grep -q` for complete multi-file validation: success can mask later errors.

**C02 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
[ "$(grep -Fc -e a.b input/patterns)" = 1 ]
[ "$(grep -Ec -e a.b input/patterns)" = 2 ]
[ "$(grep -ic -e error input/log.txt)" = 2 ]
[ "$(grep -vc -e ERROR input/log.txt)" = 1 ]
[ "$(grep -n -e '^ERROR' input/log.txt | cut -d: -f1 | paste -sd, -)" = 2,3 ]
[ "$(rg --no-config -c -F -e ERROR input/log.txt)" = 2 ]
if grep -F -e ABSENT input/log.txt > out/no-match; then exit 1; else [ "$?" -eq 1 ]; fi
if grep -F -e ERROR input/missing > out/missing-search 2>/dev/null; then exit 1; else [ "$?" -eq 2 ]; fi
printf 'search: literal=1 regex=2; no-match=1 missing=2\n'
)
```

Expected stdout:

```text
search: literal=1 regex=2; no-match=1 missing=2
```

## 4. Field extraction and joins — lessons 08–09, 26

Use these only for a simple delimiter or positional format whose contract excludes quoted/embedded separators. CSV requires a parser. Sort inputs using the same locale and join keys; check sortedness and multiplicity independently.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| Extract (08) | `cut -d: -f1,3 file`; `cut -c1-4 file`; `cut -b1-4 file`; `cut -s -d: -f2 file` | P; field, character-range (GNU cut version limitations), byte range, suppress undelimited lines. GNU cut does not reorder requested fields and character handling may be byte-oriented. |
| Paste (09) | `paste -d: left right`; `paste -sd, file` | P. Combine rows positionally or serialize; not key matching; unequal lengths may create empty fields. |
| Join (09) | `join -t: -1 1 -2 1 left right`; `join --check-order -t: left right` | P base; G check-order. Matched key pairs; duplicates multiply: m×n; `-a 1` includes unpaired left rows. |
| Compare sets (09) | `comm -12 set1 set2`; `comm -23 set1 set2`; `comm --check-order set1 set2` | P base; G check-order. Shared lines / only left / three columns; sorted inputs. Duplicate multiplicity matters; dedup first for true sets. |

**Negative case:** A quoted CSV value `"Doe, Jane"` is one field; cut sees the comma as a separator. The two tools answer different questions. A 2×3 matching duplicate-key join yields six pairs, not one.

**C03 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
[ "$(cut -d: -f1 input/left)" = $'a\nb' ]
[ "$(paste -d: input/set1 input/set2)" = $'a:b\nb:c' ]
[ "$(join --check-order -t: input/left input/right)" = $'a:10:west\nb:20:east' ]
[ "$(comm --check-order -12 input/set1 input/set2)" = b ]
[ "$(cut -d, -f2 input/quoted.csv | tail -n1)" = '"Doe' ]
printf 'b:20\na:10\n' > out/unsorted
if join --check-order -t: out/unsorted input/right > out/join-bad 2>/dev/null; then exit 1; fi
printf 'fields: correct join and intersection; quoted comma and unsorted join traps confirmed\n'
)
```

Expected stdout:

```text
fields: correct join and intersection; quoted comma and unsorted join traps confirmed
```

## 5. Sorting and deduplication — lessons 10–11, 38

Declare equality, key, locale and ordering before choosing a sort. Global sort retains all records unless asked to deduplicate; `uniq` only collapses adjacent equivalent lines.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| Sort (10) | `sort file`; `sort -n file`; `sort -h file`; `sort -V file` | Lexical / numeric / human suffix / version; G -h/-V; numeric sort not numeric validation. |
| Key/stability (10) | `sort -t: -k2,2n -s file`; `sort -c file` | Numeric second field, stable equal-key order; G -s. GNU sort -c: 0 sorted, 1 disorder, 2 error. Sorting check not record preservation. |
| Deduplicate (11) | `uniq -c file`; `uniq -d file`; `sort -u file`; `sort -t: -k1,1 -u file` | P/G. Adjacent frequencies/duplicates; global unique lines; key-only uniqueness can delete distinct payloads. |
| Resource control (38) | `sort -S 1M -T out/scratch --parallel=2 file`; `sort -m run1 run2` | G buffer hint, private existing scratch, requested workers, merge presorted runs. Buffer ≠ hard RSS; check space, CPU and records. Never merge unsorted input. |

**Negative case:** For a,b,a, raw uniq keeps three lines; sorted uniq keeps two. Key-only sort -u may silently discard different records sharing a key.

**C04 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
[ "$(printf '10\n2\n' | sort -n)" = $'2\n10' ]
[ "$(printf '2K\n1M\n' | sort -h)" = $'2K\n1M' ]
[ "$(printf 'v10\nv2\n' | sort -V)" = $'v2\nv10' ]
[ "$(printf 'a\nb\na\n' | uniq | wc -l)" -eq 3 ]
[ "$(printf 'a\nb\na\n' | sort -u | wc -l)" -eq 2 ]
[ "$(printf 'a:z\na:a\n' | sort -t: -k1,1 -s)" = $'a:z\na:a' ]
[ "$(printf 'a:1\na:2\n' | sort -t: -k1,1 -u | wc -l)" -eq 1 ]
mkdir out/scratch
sort -S 1M -T out/scratch --parallel=2 input/groups > out/sorted
sort -c out/sorted
[ "$(wc -l < out/sorted)" -eq 3 ]
[ "$(cat out/sorted)" = $'a:10\na:20\nb:5' ]
printf 'sort: stable key order; exact three-record output; uniq adjacent=3 global=2\n'
)
```

Expected stdout:

```text
sort: stable key order; exact three-record output; uniq adjacent=3 global=2
```

## 6. Transformation and aggregation — lessons 12–17

`tr` translates character sets, not substrings. sed edits a stream; addresses select lines, substitutions replace matching parts. AWK applies patterns/actions to records, `BEGIN` once before records and `END` after; `$0` entire record, `$1` first field, `NF` fields, `NR` total records, `FNR` per-file count; `FS`, `OFS`, `RS` and `ORS` govern separators. Validate before numeric conversion; use integer minor units for monetary totals and bound magnitude.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| Translate/delete/squeeze (12) | `tr '[:lower:]' '[:upper:]' < file`; `tr -d '\r' < file`; `tr -s ' ' < file` | P; char translation/deletion/repeated chars. GNU tr byte-oriented in multibyte locales; deleting CR everywhere can corrupt content. |
| Addresses (13) | `sed -n '2,4p' file`; `sed -n '/^ERROR/p' file`; `sed 's/old/new/g' file` | P; select address or transform; `-n` suppresses automatic print, `g` every match per pattern space. 0 even if no substitution. |
| Capture/multiple (14) | `sed -E -e 's/(token=)LABTOKEN_[A-Z0-9]+/\1[REDACTED]/g' -e 's/^user=demo /user=synthetic /' file` | G/P implementation-dependent ERE; replacement \1 capture, & whole match. Only validated synthetic grammar; verify no leakage and unaffected fields. No -i. |
| Fields/filter/format (15–16) | `awk -F: 'NF==2 {print $1,$2}' file`; `awk -F: '$2 ~ /^[0-9]+$/ {printf "%s %d\n",$1,$2*2}' file` | P. Validate entire batch first, not merely filter invalid rows. printf does not append LF automatically. |
| Group/count/sum (17) | `awk -F: '{c[$1]++; s[$1]+=$2} END{for(k in c) printf "%s %d %.0f %.2f\n",k,c[k],s[k],s[k]/c[k]}' file` | P; validated numeric fields; associative arrays O(K) retained state; unordered iteration, sort separately. Global mean weighted by counts. |

**Negative case:** AWK may coerce `12ms` to 12 and `nope` to 0; sed success can mean no matches. Do not use these signals as evidence of valid numbers or redaction.

**C05 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
[ "$(printf 'a  b\n' | tr -s ' ' | tr '[:lower:]' '[:upper:]')" = 'A B' ]
[ "$(sed -n '2p' input/log.txt)" = 'ERROR req-2 rate' ]
sed -E -e 's/(token=)LABTOKEN_[A-Z0-9]+/\1[REDACTED]/g' -e 's/^user=demo /user=synthetic /' input/redact > out/redacted
[ "$(cat out/redacted)" = 'user=synthetic token=[REDACTED]' ]
if grep -F LABTOKEN_ALPHA out/redacted >/dev/null; then exit 1; else [ "$?" -eq 1 ]; fi
[ "$(awk 'BEGIN{print "12ms"+0,"nope"+0}')" = '12 0' ]
# Full validation before arithmetic, for this bounded two-field fixture.
awk -F: 'NF!=2 || $1 !~ /^[ab]$/ || $2 !~ /^[0-9]+$/ || length($2)>6 {bad=1} END{exit (bad || NR<1 || NR>100)}' input/groups
awk -F: '{c[$1]++;s[$1]+=$2} END{for(k in c)printf "%s %d %.0f %.2f\n",k,c[k],s[k],s[k]/c[k]}' input/groups | sort > out/aggregate
[ "$(cat out/aggregate)" = $'a 2 30 15.00\nb 1 5 5.00' ]
printf 'transform: redaction verified; groups a=2/30/15, b=1/5/5\n'
)
```

Expected stdout:

```text
transform: redaction verified; groups a=2/30/15, b=1/5/5
```

## 7. Safe batching — lessons 18–19

NUL cannot occur inside a Linux pathname; spaces, tabs, quotes and LF can. Preserve argument boundaries. Keep traversal and worker read-only inside a trusted, non-mutating tree. `find -P` default non-following behavior does not protect against concurrent path races or hard-link aliases.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| Batch (18) | `find -P input/names -type f -print0` → `xargs -0 -r -n 2 wc -c --` | G; use pipe between commands. -0 consumes NUL, -r suppresses empty invocation, -n caps arguments; -P controls concurrent workers (avoid concurrent output races). GNU statuses 123 child 1–125; 124 child 255; 125 signal; 126 cannot run; 127 missing; 1 other error. |
| Direct exec (19) | `find -P input/names -type f -exec wc -c -- {} +`; `find -P input/names -type f -exec wc -c -- {} \;` | P base. + batches and reports child failures via final nonzero; ; per-file predicate can return false without find failing. `wc` multiple-file totals are per invocation; not a global count. |
| Safe inventory (18–19) | `find -P input/names -type f -print0 > out/paths.nul` | G. NUL-framed bytes; use NUL-aware reader; no command substitution, whitespace splitting, or filename parsing from ls output. |

**Negative case:** Whitespace splitting breaks names with spaces/LF. Empty input without GNU xargs -r can invoke a command once. Never run `for f in $(find ...)` on real data.

**C06 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
find -P input/names -type f -print0 > out/paths.nul
[ "$(tr -cd '\000' < out/paths.nul | wc -c)" -eq 2 ]
# GNU wc --files0-from reads names without splitting; total=3.
[ "$(wc -c --files0-from=out/paths.nul --total=only)" -eq 3 ]
[ "$(find -P input/names -type f -exec stat -c '%s' -- {} + | sort -n)" = $'1\n2' ]
[ "$(xargs -0 -r -n 1 stat -c '%s' -- < out/paths.nul | sort -n)" = $'1\n2' ]
[ -z "$(printf '' | xargs -0 -r printf 'called\n')" ]
[ "$(printf '' | xargs -0 printf 'called\n')" = called ]
printf 'batch: 2 exact paths, 3 bytes; empty-input suppression verified\n'
)
```

Expected stdout:

```text
batch: 2 exact paths, 3 bytes; empty-input suppression verified
```

## 8. Split and display — lessons 20–21

Treat display formatting separately from canonical output. Verify all chunks in their declared order against the input. A byte split can sever a line or UTF-8 sequence; header handling and multi-line formats need parser awareness.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| Duplicate stream (20) | `tee out/candidate < file`; `tee -a out/append-only < file` | P. Writes files and stdout; default truncates, -a appends (not idempotent); check status of tee and every stage. |
| Split (20) | `split -l 100 file out/part-`; `split -b 1M file out/part-`; `csplit -s -f out/section- file '/^SECTION/'` | P/G. New files; csplit context boundary, matched line starts next chunk by default; use fresh prefixes, check leftover/partial chunks on failure. |
| Display (21) | `fold -w 40 file`; `nl -ba file`; `column -t -s : file` (D) | P/T; fold wrap, nl all body lines, column table presentation. column absent; util-linux version varies. Not lossless transformations; no canonical parsing. |

**Negative case:** A 2-byte split of a 3-byte logical record produces fragments. A human-readable column table may lose delimiter/empty-field semantics.

**C07 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
tee out/copied < input/log.txt > out/tee-stdout
cmp -s input/log.txt out/copied; cmp -s input/log.txt out/tee-stdout
split -l 1 input/log.txt out/line-
cat out/line-aa out/line-ab out/line-ac > out/rejoined
cmp -s input/log.txt out/rejoined
split -b 2 input/unterminated out/byte-
[ "$(cat out/byte-aa)" = on ]
csplit -s -f out/section- input/log.txt '/^ERROR/'
cat out/section-00 out/section-01 > out/context-rejoined
cmp -s input/log.txt out/context-rejoined
[ "$(printf 'abcd\n' | fold -w2)" = $'ab\ncd' ]
[ "$(printf 'x\n\n' | nl -ba | wc -l)" -eq 2 ]
printf 'split/view: exact reassembly; byte fragment and display wrap observed\n'
)
```

Expected stdout:

```text
split/view: exact reassembly; byte fragment and display wrap observed
```

## 9. Binary and encoding — lessons 22–25

Inspect only synthetic bytes. Encoding maps characters to bytes; UTF-8 may need multiple bytes per code point; CRLF is 0d 0a, LF is 0a. Conversion can be lossy. Strictly validate the declared source encoding and output, check status, round-trip where appropriate; avoid ignore/transliteration options for integrity-critical input.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| Inspect (22) | `od -An -tx1 -N16 file`; `strings -a -n4 file`; `xxd -l16 file` (D); `hexdump -C -n16 file` (D) | Hex / printable strings / hex views. strings heuristics not a parser or proof of absence. xxd, hexdump absent. |
| Convert (23) | `iconv -f ISO-8859-1 -t UTF-8 file > out/utf8` | T; writes only via redirection; nonzero may leave partial output; `-c`, //IGNORE, //TRANSLIT may lose/change characters. Identity conversion is not exhaustive UTF-8 conformance. |
| Base64 (24) | `base64 -w0 file`; `base64 -d encoded > out/decoded` | G; printable reversible representation; 4×ceil(n/3) characters with standard padding, plus wrapping LF if enabled. No confidentiality/authentication. Strict canonical grammar may need extra checks. |
| Line endings (25) | `dos2unix -n file out/lf` (D); `unix2dos -n file out/crlf` (D); `sed 's/\r$//' file` | T/G; native commands absent. sed alternative only for known CRLF text in GNU sed; trailing standalone CR also removed, so prevalidate. Neither proves encoding or lossless arbitrary conversion. |

**Negative case:** Invalid Base64 or encoding input can emit decoded prefix before failing. A CR inside a field is not necessarily a line terminator; do not delete all CR indiscriminately.

**C08 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
iconv -f ISO-8859-1 -t UTF-8 input/latin1 > out/utf8
[ "$(od -An -tx1 out/utf8 | tr -d ' \n')" = c3a90a ]
iconv -f UTF-8 -t ISO-8859-1 out/utf8 > out/roundtrip
cmp -s input/latin1 out/roundtrip
[ "$(printf hello | base64 -w0)" = aGVsbG8= ]
printf aGVsbG8= | base64 -d > out/decoded
[ "$(cat out/decoded)" = hello ]
if printf 'aGVs!' | base64 -d > out/bad64 2>/dev/null; then exit 1; fi
sed 's/\r$//' input/crlf > out/lf
[ "$(od -An -tx1 out/lf | tr -d ' \n')" = 410a420a ]
[ "$(wc -c < input/crlf)" -eq 6 ]
[ "$(wc -c < out/lf)" -eq 4 ]
printf 'encoding: exact roundtrip; 5 bytes -> 8 Base64 chars; CRLF 6 -> LF 4 bytes\n'
)
```

Expected stdout:

```text
encoding: exact roundtrip; 5 bytes -> 8 Base64 chars; CRLF 6 -> LF 4 bytes
```

## 10. Structured data — lessons 26–31

CSV quoting, escaping, multiline records and dialects require format-aware parsers; simple TSV is only safe under a no-embedded-tab/newline contract. JSON values include objects, arrays, strings, numbers, Boolean and null. JSONL requires UTF-8 and one JSON value per line, no blank lines; validate schema, duplicates and size separately. YAML mappings/sequences/scalars, document boundaries, anchors, aliases and tags require a known safe parser and bounded policy.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| CSV (26–27) | `csvcut -c name,id input/quoted.csv` (D); `csvclean --length-mismatch input/quoted.csv` (D) | csvkit; projection and row-length diagnostics; can truncate extra fields; version-specific inference options. Validate original first. Never use plain cut on quoted CSV. |
| Miller (27) | `mlr --csv --infer-none cut -o -f name,id input/quoted.csv` (D) | Miller 6 documentation-oriented; keep strings and requested order, inspect version/help. -I is in-place, not no inference. Native execution pending. |
| Inspect (28) | `jq . file`; `jq -r '.id' file`; `jq -c . file`; `jq 'type' file` | T; pretty/ raw string/compact/type; jq -r can emit actual embedded newline. jq -c is not proof of input JSONL framing. |
| Select/project (29) | `jq 'map(select(.level == "ERROR") \| {id,level})' file` | Array in → projected array; inner pipe is jq filter composition, not shell. `has("value")` distinguishes missing from null; `//` replaces false and null. Pass data via --arg/--argjson, not filter interpolation. |
| Group/aggregate (30) | `jq 'group_by(.level) \| map({level:.[0].level,count:length})' file`; `jq -s 'length' file` | Array grouping sorts by key; -s materializes input values. `add` empty array returns null; use explicit empty policy. |
| JSONL (30) | `jq -R 'fromjson' file`; `jq -Rn 'reduce (inputs\|fromjson) as $x (0; .+1)' file` | One raw line per parse; -n avoids consuming first record; bounded scalar state, not complete schema/strict JSON validation. Failures may leave partial output. |
| YAML Mike Farah v4 (31) | `yq eval ' .service.port ' input/config.yaml` (D); `yq -o=json eval '.' input/config.yaml` (D) | Go jq-like engine; default YAML for YAML input, tag/type names differ. eval-all may load documents into memory. |
| YAML Kislyuk (31) | `yq '.service.port' input/config.yaml` (D); `yq -y '.' input/config.yaml` (D) | jq wrapper; default JSON; -y YAML; -Y injects roundtrip metadata affecting filters. Not interchangeable; inspect `yq --version` and help. YAML 1.1/1.2 scalar resolution differs; safe loader alone not resource bound. |

**Negative case:** jq can accept multiple JSON values on one line and duplicate members; jq -e tests the last output (0 truthy, 1 false/null, 4 no valid result). Never infer whole-file/schema validity from that status alone.

**C09 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
[ "$(jq -r '.id' input/object.json)" = r1 ]
[ "$(jq 'has("value") and (.value==null) and (has("missing")|not)' input/object.json)" = true ]
[ "$(jq '.enabled // true' input/object.json)" = true ]
[ "$(jq -c 'map(select(.level=="ERROR")|{id,level})' input/events.json)" = '[{"id":"r2","level":"ERROR"},{"id":"r3","level":"ERROR"}]' ]
[ "$(jq -c 'group_by(.level)|map({level:.[0].level,count:length})' input/events.json)" = '[{"level":"ERROR","count":2},{"level":"INFO","count":1}]' ]
[ "$(jq -Rn 'reduce (inputs|fromjson) as $x (0; .+1)' input/events.jsonl)" -eq 3 ]
if printf '{} {}\n' | jq -R 'fromjson' > out/bad-jsonl 2>/dev/null; then exit 1; fi
[ "$(printf '{} {}\n' | jq -c . | wc -l)" -eq 2 ]
[ "$(printf 'false\ntrue\n' | jq -e .)" = $'false\ntrue' ]
printf 'structured: ERROR=2 INFO=1; JSONL framing and false/null pitfalls verified\n'
)
```

Expected stdout:

```text
structured: ERROR=2 INFO=1; JSONL framing and false/null pitfalls verified
```

## 11. Compressed streams and logs — lessons 32–33

Restrict to known, tiny synthetic compressed data; enforce decoded byte, memory and runtime limits for external input using the full owner workflow. Format suffix is not identification. Compression ratio raw/compressed; savings (1−compressed/raw)×100%; small data may expand. Gzip members and Zstandard frames may concatenate; verify entire stream. A checksum in a codec is not authentication.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| gzip (32) | `gzip -n -c file > out/file.gz`; `gzip -t out/file.gz`; `zcat out/file.gz`; `zgrep -c -E '^ERROR ' out/file.gz` | G; compress without source deletion (-c), omit name/time (-n); test entire gzip stream; zcat stdout; zgrep 0 matches/1 none/2 error on GNU gzip. Late errors after output possible. |
| Zstandard (32) | `zstd -q -c file > out/file.zst`; `zstd -t out/file.zst`; `zstdcat out/file.zst`; `zstd -d -c -M8MiB out/file.zst` | T; verify installed decoder syntax, memory limit not whole-process cap; zstdcat may pass plain text or decode other codecs depending on build. Do not use as format validator. |
| Log fields (33) | `awk '$1=="ERROR"{print $2}' file`; `jq -r 'select(.level=="ERROR")\|.request_id' file.jsonl` | Simple declared log grammar or validated JSONL. Error events vs unique affected requests vs final request failure differ. Normalize UTC with strict calendar validation; lexical range comparison safe only for fixed canonical format. Use half-open [start,end). |

**Negative case:** A truncated gzip can emit all original lines and then fail; do not publish wc/grep counts before decoder success. Timestamp parse/normalization is not strict calendar validation.

**C10 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
# Only these tiny, known fixtures; do not run on external compressed input.
gzip -n -c input/log.txt > out/log.gz
gzip -t out/log.gz
zcat out/log.gz > out/gzip-decoded
cmp -s input/log.txt out/gzip-decoded
[ "$(zgrep -c -E '^ERROR ' out/log.gz)" = 2 ]
zstd -q -c input/log.txt > out/log.zst
zstd -q -t out/log.zst
zstdcat out/log.zst > out/zstd-decoded
cmp -s input/log.txt out/zstd-decoded
[ "$(zstd -q -d -c -M8MiB out/log.zst | wc -c)" -eq 51 ]
[ "$(awk '$1=="ERROR"{print $2}' input/log.txt)" = $'req-2\nreq-3' ]
head -c -1 out/log.gz > out/truncated.gz
if gzip -t out/truncated.gz 2>/dev/null; then exit 1; fi
printf 'compressed: both exact roundtrips; ERROR=2; truncation rejected\n'
)
```

Expected stdout:

```text
compressed: both exact roundtrips; ERROR=2; truncation rejected
```

## 12. Reliable processing — lessons 34–39

Validation gates: authorized file → byte/encoding/framing → parser/schema → semantic invariants → pipeline statuses → independent result comparison → publish → integrity/provenance. A nonempty file is not necessarily a nonempty dataset. Zero and false are valid values where schema permits; absence/null/empty differ. Streaming memory depends on max record length L, retained keys K, and buffer size, not just file size. Scalar streaming is O(L) plus bounded state; grouping O(K) plus records/parser; slurp O(N) records (payload size matters). External sort trades RAM for scratch I/O.

| Purpose / lesson | Syntax (illustrative) | Input → output; side effects / status / compatibility |
|---|---|---|
| Admission (34) | `test -f file`; `test -s file`; `jq -e 'type=="array" and length>0' file` | P/T; test status 0 true, 1 false; these are partial checks only. jq accepts multiple values; use one-document validation plus complete schema and uniqueness checks. |
| Streaming (35) | `wc -l < file`; `awk '{n++} END{print n+0}' file`; `jq -Rn 'reduce inputs as $x (0; .+1)' file` | Incremental physical counts; no parser validation in raw reducer; slurp/arrays/group_by retain memory. `/usr/bin/time -v` if installed; measured RSS not total system usage. |
| Status (36) | `set -o pipefail`; `snapshot=("$?" "${PIPESTATUS[@]}")` | B. Immediately after pipeline; first element overall, rest stage statuses. Without pipefail overall last; with it rightmost nonzero. Avoid errexit before capture; SIGPIPE convention 128+13=141 in Linux Bash; only allow intentional preview by explicit policy. |
| Stage / publish (37) | `mktemp out/.stage.XXXXXX`; `cmp -s candidate expected`; `mv -T --no-copy -- candidate out/report` | G. mktemp creates private file. cmp 0 same, 1 different, >1 trouble; distinguish. Only validated same-filesystem, trusted single-writer regular target; reject symlinks/directories/conflicts. --no-copy version-dependent; no fallback if unsupported. Atomic namespace replacement ≠ fsync durability; open readers keep old inode. |
| Sort budgets (38) | `df -h .`; `df -i .`; `sort -S 1M -T out/scratch --parallel=2 file` | G. Free bytes/inodes; space checks not quotas; estimate input, runs, merges, old and staged output concurrently; no benchmarking extrapolation. |
| Integrity (39) | `sha256sum file > out/source.sha256`; `sha256sum -c --strict out/source.sha256` | G. Check against trusted ledger, complete inventory and counts separately. Missing/changed listed files fail, extra unlisted files not detected. Do not check arbitrary untrusted path manifests. Hash not authenticity. |
| Reproduce (39) | `wc -c < file`; `jq -S -c . file`; `locale`; `jq --version` | G/T. Record bytes, logical records, schema, tool/code versions, parameters, locale, input and output digests. jq key sorting is project-specific deterministic serialization, not universal canonical JSON. Stable manifest separate from time/run-ID audit. |

**Negative case:** A producer exits 7 after emitting a correct line; final consumer exits 0. Even a matching oracle does not justify publication if a required stage failed. Conversely, all-zero statuses do not prove semantic correctness.

**C11 — bounded reference check** (run after C00 in the same dedicated Bash session).

```bash
(
set -euo pipefail
# Disable errexit for deliberate failure until status captured.
set +e
(printf 'verified\n'; exit 7) | cat > out/partial
snapshot=("$?" "${PIPESTATUS[@]}")
set -e
[ "${snapshot[*]}" = '7 7 0' ]
[ "$(cat out/partial)" = verified ]
printf 'old\n' > out/report
printf 'verified\n' > out/expected
sha256sum input/log.txt > out/source.sha256
sha256sum -c --strict out/source.sha256 > /dev/null
stage=$(mktemp out/.stage.XXXXXX) || exit 1
trap 'rm -f -- "$stage"' EXIT
printf 'verified\n' > "$stage"
cmp -s "$stage" out/expected
# Trusted directory, sole writer, explicitly authorized existing regular output.
[ -f out/report ] && [ ! -L out/report ] && [ "$(stat -c %h out/report)" -eq 1 ]
mv -T --no-copy -- "$stage" out/report
cmp -s out/report out/expected
before=$(stat -c %i out/report)
stage=$(mktemp out/.stage.XXXXXX) || exit 1
printf 'verified\n' > "$stage"
# In general distinguish cmp 1 from >1; here identical is required.
cmp -s "$stage" out/report
rm -f -- "$stage"
[ "$(stat -c %i out/report)" = "$before" ]
printf 'reliability: statuses=7 7 0; trusted digest; atomic replacement and no-op verified\n'
)
```

Expected stdout:

```text
reliability: statuses=7 7 0; trusted digest; atomic replacement and no-op verified
```

## 13. Status and troubleshooting pocket card

| Observation | Interpret / next step |
|---|---|
| grep/rg/zgrep status 1 | Valid no-match only after checking all stages and input scope; do not equate it with arbitrary nonzero |
| grep/rg/zgrep status 2 | Error; partial matches possible. Inspect sanitized diagnostics and file access |
| jq -e 1 or 4 | False/null last result or no valid result; parse/runtime errors can have other codes; never use as full schema proof |
| sort -c or cmp status 1 | Disorder/difference; status >1 means trouble, not merely different |
| xargs 123–127 | Aggregate worker/exec failure categories; retain individual evidence, not just overall code |
| 141 / SIGPIPE | Diagnose consumer close; intended head preview may allow it, full ETL cannot silently ignore it |
| timeout 124 | Timed out (default GNU behavior); 125/126/127 or signal-related codes possible; output may be partial |
| Bytes match, schema wrong | Correct contract and independent semantic checker; do not regenerate trusted oracle from candidate |
| Permission or capacity uncertain | Stop; do not sudo, disable checks or write into raw source |

Diagnostic loop: reproduce a minimal authorized input → check path, permissions, scope, version, locale → inspect bytes/format → isolate stages → capture statuses immediately → compare independent expected versus actual → change one cause → rerun positive and negative tests → record evidence. Use Labs/README.md and the owning lab, not a larger recursive search. Avoid reading untrusted manifests into checkers without scope validation.

### Quick calculations (hand-check first)

| Quantity | Formula / example |
|---|---|
| Decimal vs binary | 1 MB = 1,000,000 bytes; 1 MiB = 1,048,576 bytes |
| UTF-8 | A + é + LF = 1+2+1=4 bytes; 3 code points; not display width |
| Logical records | `one` LF `two` = 7 bytes, 1 LF, 2 records under unterminated-final-line policy |
| Join cardinality | 2 matching left rows × 3 matching right rows = 6 pairs |
| Group mean | a=(10+20)/2=15; b=5; overall 35/3≈11.67, not (15+5)/2=10 |
| Batching | ≥ceil(N/b) invocations with b max args; 10 files at b=2 → at least 5 (argument limits may increase it) |
| Base64 | 4×ceil(5/3)=8 encoded chars, excluding wrapping LF |
| Compression | 51 raw / 58 stored ≈0.8793:1; savings ≈−13.73%; example inherited from Lab 07, not measured again |
| Sort scratch | Planning example: 1 GiB input + 2 GiB simultaneous scratch/output + 1 GiB retained old output = 4 GiB total occupancy, plus headroom. Not a measured requirement; adjust actual layout and file sizes |
| Inference metrics | 2 ERROR events / 3 events = 66.67%; distinct affected requests need a separate denominator; not final request failure rate |

## 14. Curriculum coverage map and practical reuse

The table maps every numbered lesson to this reference; the first 19 are roadmap-derived and body review is pending. Lessons 20–39 are locally present. The complete filenames and directory paths are owned by the module README. The cheat sheet is not a replacement for source-specific acceptance rules.

| Lesson filename | Reference | Body availability |
|---|---|---|
| `01-text-binary-files-newlines-encodings-and-locale.md` | §2 | Roadmap only |
| `02-wc-line-word-byte-counts-and-data-volume.md` | §2 | Roadmap only |
| `03-head-tail-and-streaming-large-file-previews.md` | §2 | Roadmap only |
| `04-grep-pattern-search-case-inversion-and-line-numbers.md` | §3 | Roadmap only |
| `05-grep-extended-regex-fixed-strings-and-recursive-search.md` | §3 | Roadmap only |
| `06-regular-expressions-anchors-classes-groups-and-quantifiers.md` | §3 | Roadmap only |
| `07-ripgrep-rg-and-fast-source-code-search.md` | §3 | Roadmap only |
| `08-cut-delimiters-fields-and-character-ranges.md` | §4 | Roadmap only |
| `09-paste-join-and-comm-with-sorted-inputs.md` | §4 | Roadmap only |
| `10-sort-numeric-human-version-key-and-stable-sorting.md` | §5 | Roadmap only |
| `11-uniq-counts-and-deduplication-after-sorting.md` | §5 | Roadmap only |
| `12-tr-translation-deletion-and-squeezing.md` | §6 | Roadmap only |
| `13-sed-addresses-substitution-and-stream-editing.md` | §6 | Roadmap only |
| `14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md` | §6 | Roadmap only |
| `15-awk-records-fields-and-pattern-action-model.md` | §6 | Roadmap only |
| `16-awk-filtering-computed-columns-and-formatting.md` | §6 | Roadmap only |
| `17-awk-grouping-counts-sums-and-aggregations.md` | §6 | Roadmap only |
| `18-xargs-batching-null-delimiters-and-safe-filename-handling.md` | §7 | Roadmap only |
| `19-find-print0-exec-and-safe-bulk-processing.md` | §7 | Roadmap only |
| `20-tee-split-and-csplit-for-streams-and-file-chunks.md` | §8 | Local file present |
| `21-fold-column-nl-and-readable-output.md` | §8 | Local file present |
| `22-strings-od-xxd-and-hexdump-binary-inspection.md` | §2, §9 | Local file present |
| `23-iconv-encoding-conversion-and-invalid-input.md` | §9 | Local file present |
| `24-base64-encoding-decoding-and-why-it-is-not-encryption.md` | §9 | Local file present |
| `25-dos2unix-unix2dos-and-line-ending-normalization.md` | §9 | Local file present |
| `26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md` | §10 | Local file present |
| `27-csvkit-or-miller-for-structured-csv-processing.md` | §10 | Local file present |
| `28-jq-json-types-selectors-and-pretty-printing.md` | §10 | Local file present |
| `29-jq-filter-map-select-and-object-construction.md` | §10 | Local file present |
| `30-jq-grouping-aggregation-and-jsonl-processing.md` | §10 | Local file present |
| `31-yq-yaml-processing-and-implementation-differences.md` | §10 | Local file present |
| `32-compressed-streams-zcat-zgrep-and-zstdcat.md` | §11 | Local file present |
| `33-log-parsing-timestamps-levels-and-request-identifiers.md` | §11 | Local file present |
| `34-data-validation-empty-files-missing-values-and-schema-awareness.md` | §12 | Local file present |
| `35-stream-processing-vs-loading-entire-files-into-memory.md` | §12 | Local file present |
| `36-pipeline-failures-sigpipe-pipefail-and-partial-output.md` | §12 | Local file present |
| `37-safe-output-staging-atomic-rename-and-idempotency.md` | §12 | Local file present |
| `38-large-data-sorting-temporary-space-and-parallelism.md` | §5, §12 | Local file present |
| `39-reproducible-data-manifests-counts-checksums-and-provenance.md` | §12 | Local file present |

| Practical owner | Reuse reference | Mandatory evidence remains in owner |
|---|---|---|
| Lab 01 — search | §§2–3 | Scope, pattern/status, native rg |
| Lab 02 — redaction | §6 | Synthetic grammar, leakage and exact output |
| Lab 03 — aggregation | §§4–6 | Numeric validation, count/sum/mean, duplicate policy |
| Lab 04 — batch | §7 | Exact filename inventory and byte mapping |
| Lab 05 — CSV | §10 | Native csvkit or Miller, parsed values and schema |
| Lab 06 — JSONL | §10 | Framing, types, distinct ID and oracle |
| Lab 07 — compressed logs | §11 | Bounded decoder, statuses, native/fallback track |
| Lab 08 — publication | §12 | Stage, failure and idempotency checks |
| Project 01 — ETL | §§4–6,12 | 3 transactions, 2300 cents (east 1500, west 800) |
| Project 02 — profiling | §§2,6,10,12 | 3 records, labels A=2 B=1, zero missing/duplicates, manifest |
| Project 03 — inference | §§10–12 | 3 events/requests, two errors, RATE_LIMIT/TIMEOUT |

### Learner recall and evidence

Without notes, choose one command family, write the input contract, explain syntax and expected status, calculate expected output by hand, then test a different tiny synthetic fixture. Capture tool version, locale, exact command (sanitized), input digest, predicted and observed output, all statuses, negative case, correction and independent rerun. Add one line to your personal one-page cheat sheet. If you cannot explain a flag, do not use it until you consult the manual. Do not grade yourself from the author run. Preserve the module's proposed 80% overall/70% per category and mandatory lab/project gates; detailed assessment is owned by later documents.

## 15. Portability, optional tools and references

Native GNU/Linux or WSL2 guest-native filesystem preferred; macOS/BSD options may differ, BusyBox/toybox may omit switches, POSIX sh lacks Bash arrays/PIPESTATUS, AWK versions differ, GNU cut -c may count bytes, regex engines and locale affect matches. No live non-Linux or alternate implementation coverage. Use `command -v NAME`, version output and `man NAME` or local `--help`. GNU-only flags are not portable by default. No installation performed. In the authoring environment `column`, `xxd`, `hexdump`, `dos2unix`, `unix2dos`, `csvcut`, `csvclean`, `mlr`, `yq` are absent (check at runtime). The respective inline examples are D; use owner reference alternatives only where appropriate. Missing native evidence is pending, not mastery. Do not run Mike Farah and Kislyuk yq syntax interchangeably.

### Source register

Targeted current research (search extracts, 2026-12-06; version differences noted; not full manuals read line by line):

| ID | Primary reference | Applied scope |
|---|---|---|
| S01 | [GNU sort invocation](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html) | comparison, stable order, output risk; current docs newer than tested 9.7 |
| S02 | [GNU Coreutils FAQ](https://www.gnu.org/software/coreutils/faq/coreutils-faq.html) | join ordering and portability |
| S03 | [GNU sed regex addresses](https://www.gnu.org/software/sed/manual/html_node/Regexp-Addresses.html) | address regex modes |
| S04 | [GNU sed BRE syntax](https://www.gnu.org/software/sed/manual/html_node/BRE-syntax.html) | BRE/ERE differences |
| S05 | [ripgrep upstream guide](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md) | ignore/hidden/binary behavior |
| S06 | [GNU Findutils filename handling](https://www.gnu.org/software/findutils/manual/html_node/find_html/Unusual-Characters-in-File-Names.html) | unusual filenames and quoting |
| S07 | [GNU Findutils invocation](https://www.gnu.org/software/findutils/manual/html_node/find_html/Invoking-find.html) | traversal/status |
| S08 | [Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | overall status/pipefail |
| S09 | [jq 1.7 manual source](https://github.com/jqlang/jq/blob/master/docs/content/manual/v1.7/manual.yml) | versioned filters and status semantics |
| S10 | [csvcut documentation](https://csvkit.readthedocs.io/en/latest/scripts/csvcut.html) | projection |
| S11 | [csvclean documentation](https://csvkit.readthedocs.io/en/latest/scripts/csvclean.html) | length mismatch |
| S12 | [Miller in-place mode](https://miller.readthedocs.io/en/latest/reference-main-in-place-processing/) | -I risk, not inference |
| S13 | [Mike Farah yq evaluate](https://mikefarah.gitbook.io/yq/commands/evaluate) | v4 evaluation |
| S14 | [Kislyuk CLI documentation](https://github.com/kislyuk/yq/blob/main/docs/cli-doc.txt) | jq wrapper, -y/-Y |
| S15 | [Debian gzip manual](https://manpages.debian.org/trixie/gzip/gzip.1.en.html) | gzip/zcat |
| S16 | [GNU gzip zgrep manual](https://manpages.debian.org/unstable/gzip/zgrep.1.en.html) | zgrep implementation |
| S17 | [Zstandard CLI documentation](https://github.com/meta/zstd/blob/dev/programs/zstd.1.md) | decoder memory and format behavior |

Inherited roadmap source register §10 additionally identifies GNU Coreutils, GNU grep, AWK, iconv, RFC 4648, dos2unix, CSV RFC 4180, JSON RFC 8259, JSON Lines, YAML 1.2.2, RFC 3339, Linux pipe(7), rename(2) and fsync(2). Those are inherited references, not all freshly retrieved here. Read version-matched manuals and the relevant lesson register. Local bounded command evidence corroborates available utilities; optional native examples and exhaustive independent multi-source verification remain pending. No claim of universal conformance.

## 16. Author execution and review evidence

Reference environment: Debian GNU/Linux 13, Bash 5.2.37, GNU Coreutils 9.7, GNU grep 3.11, GNU sed 4.9, mawk 1.3.4, jq 1.7, ripgrep 14.1.1, gzip 1.13 and Zstandard 1.5.7 (installed versions; see owner files). Fresh private workspace, ordinary user `nobody`, clean environment, 10-second per-block timeout; no packages installed. The C-blocks were extracted from the draft exactly, syntax-checked and run sequentially with identical fixture bytes and the expected stdout above. In the harness each subsequent subshell ran with its working directory set to the generated lab directory; LC_ALL and TZ were explicitly passed. All 12 blocks exited 0, stdout matched the independently authored short expected messages, and internal assertions succeeded. All 18 original synthetic input file digests matched after execution. The root-refusal test exited 1 before fixture creation. Four local navigation links resolve. Nine optional executable names remain absent. Tiny measurements or calculations are not production benchmarks. No prior lesson/lab/project suite rerun.

| Block | Tested representative outcomes | Status |
|---|---|---|
| C00 | New workspace and synthetic fixtures | Pass |
| C01 | Counts, logical records, byte inspection | Pass |
| C02 | Literal/ERE, no match vs missing file, rg | Pass |
| C03 | Join, comm, quoted comma and unsorted input | Pass |
| C04 | Numeric/human/version sort, stable/dedup, bounded scratch | Pass |
| C05 | Redaction, numeric coercion, grouped results | Pass |
| C06 | NUL inventory, per-file exact sizes, empty selection | Pass |
| C07 | Split/context reassembly, byte fragments, display | Pass |
| C08 | Encoding round-trip, Base64, CRLF | Pass |
| C09 | jq selection, groups, strict line parse, exit semantics | Pass |
| C10 | Both native codec round-trips, corrupt gzip rejection | Pass |
| C11 | Stage statuses, digest, authorized rename, inode no-op | Pass |

These checks are not full negative suites; they cover representative examples. All inline D examples remain unexecuted. Inline flag variants not represented in the blocks are documentation/reference guidance. Learner execution and independent defense remain pending. The personal one-page reference is an independent exercise, not supplied as an extra generated curriculum file.

## 17. Mandatory review register

Adapted from the original 76 roadmap review criteria, without falsely certifying module-wide work. `Reference reviewed` means summarized in this document; `Bounded pass` means representative execution, not exhaustive conformance; `Mapped` means linked to the owning curriculum, not a rerun; `Conditional` means a blocker remains. All original labels retained.

| # | Review criterion | Disposition | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Requested file only; freeze limitations below |
| 2 | Curriculum alignment | Mapped | Parent discipline/stage and §14 |
| 3 | Project tree coverage | Mapped | Three matching 59-file trees; 39 lesson mappings, not missing body review |
| 4 | Topic completeness | Reference reviewed | Eleven roadmap command families |
| 5 | Technical accuracy | Bounded pass | C00–C11; not all variants |
| 6 | Source verification | Conditional | §15 targeted current and inherited references; exhaustive corroboration pending |
| 7 | Learning sequence | Reference reviewed | §1 learning sequence owner README |
| 8 | Beginner accessibility | Reference reviewed | §1 notation, starter and calculations |
| 9 | Technical depth | Reference reviewed | Resource and contract tradeoffs; owner depth |
| 10 | Text and binary data accuracy | Bounded pass | C01 byte/LF/record difference |
| 11 | Character encoding accuracy | Bounded pass | C08 Latin-1 to UTF-8; no exhaustive conformance |
| 12 | Data-volume calculation accuracy | Bounded pass | C01 counts; §13 units |
| 13 | Large-file inspection | Bounded pass | C01 head/tail |
| 14 | Grep accuracy | Bounded pass | C02 grep statuses |
| 15 | Regular expression accuracy | Bounded pass | C02 literal vs ERE; §3 engine differences |
| 16 | Shell quoting accuracy | Bounded pass | C06 quoted and LF path |
| 17 | Ripgrep accuracy | Bounded pass | C02 rg; scope flags described, not all retested |
| 18 | Field-extraction accuracy | Bounded pass | C03 cut and quoted comma |
| 19 | Dataset combination accuracy | Bounded pass | C03 join/paste/comm and order failure |
| 20 | Sorting accuracy | Bounded pass | C04 numeric/human/version/stable/scratch |
| 21 | Locale-dependent behavior | Reference reviewed | C locale only; Unicode locale tests pending |
| 22 | Deduplication accuracy | Bounded pass | C04 adjacent/global and key-only dedup |
| 23 | Character transformation | Bounded pass | C05 tr |
| 24 | Sed accuracy | Bounded pass | C05 substitution and addresses |
| 25 | Safe file editing | Bounded pass | C05 staged redaction, C11 rename; no in-place editing |
| 26 | AWK processing accuracy | Bounded pass | C05 fields and group state |
| 27 | AWK transformation accuracy | Bounded pass | C05 coercion and formatted output |
| 28 | Aggregation accuracy | Bounded pass | C05 exact group values and §13 weighted mean |
| 29 | Bulk-processing accuracy | Bounded pass | C06 xargs and find |
| 30 | Filename-handling safety | Bounded pass | C06 space/LF paths |
| 31 | Stream splitting and formatting | Conditional | C07 tee/split/csplit/fold/nl; column absent |
| 32 | Binary inspection accuracy | Conditional | C01/C08 od/strings; xxd/hexdump absent |
| 33 | Encoding-conversion accuracy | Bounded pass | C08 exact encoding round-trip; limited charset scope |
| 34 | Base64 accuracy | Bounded pass | C08 known encoding and failure; §9 no secrecy |
| 35 | Line-ending normalization | Conditional | C08 GNU sed CRLF alternative; native dos2unix absent |
| 36 | CSV and TSV accuracy | Reference reviewed | C03 quoted comma trap; Lab05 owner |
| 37 | Structured CSV parsing | Conditional | csvkit/Miller absent; D examples |
| 38 | JSON format accuracy | Bounded pass | C09 types/has; strict parser conformance pending |
| 39 | Jq processing accuracy | Bounded pass | C09 select/map/group/aggregation/status |
| 40 | JSONL processing accuracy | Bounded pass | C09 multi-value line rejection and raw reducer |
| 41 | YAML processing accuracy | Conditional | YAML syntax/schema limitations §10; no new native test |
| 42 | Yq implementation compatibility | Conditional | Both yq implementations absent; separate D syntax |
| 43 | Compressed-stream processing | Bounded pass | C10 gzip/zstd/late-failure awareness |
| 44 | Log-processing accuracy | Bounded pass | C10 actual severity field; strict timestamp owner not rerun |
| 45 | Data-validation accuracy | Reference reviewed | §12 gates; C09 framing/false/missing probes |
| 46 | Data-transformation correctness | Bounded pass | C03–C11 independent assertions |
| 47 | Streaming and memory behavior | Reference reviewed | §12 memory state model; no new RSS benchmark |
| 48 | Pipeline failure handling | Bounded pass | C11 immediate status capture |
| 49 | Safe output publication | Bounded pass | C11 same-directory rename; crash/concurrency pending |
| 50 | Idempotency and reproducibility | Bounded pass | C11 identical inode no-op; manifest owner mapped |
| 51 | Large-data processing | Bounded pass | C04 bounded sort; no large-scale benchmark |
| 52 | Data provenance accuracy | Reference reviewed | §12 stable manifest and provenance limits |
| 53 | Data-integrity verification | Bounded pass | C11 trusted digest; all fixture hashes |
| 54 | ETL project accuracy | Mapped | §14 Project 01, no rerun |
| 55 | ML dataset profiling | Mapped | §14 Project 02, no rerun |
| 56 | AI inference log-analysis project | Mapped | §14 Project 03, no rerun |
| 57 | Command and pipeline verification | Bounded pass | 12 syntax and execution checks, D variants pending |
| 58 | Platform compatibility | Conditional | §15 only GNU/Linux tested |
| 59 | Troubleshooting methodology | Reference reviewed | §13 diagnostic loop and negative cases |
| 60 | Evidence integrity | Reference reviewed | §16 separates new/inherited/D evidence |
| 61 | Practical applicability | Mapped | §14 practical owner cross-reference |
| 62 | Practical safety and accessibility | Bounded pass | C00 root refusal and private synthetic data |
| 63 | Data protection | Bounded pass | Fixture checksums; C11 protected output |
| 64 | Security and privacy | Reference reviewed | §1 no secrets; authorized scope |
| 65 | Redaction correctness | Bounded pass | C05 known synthetic token only |
| 66 | Resource and cost awareness | Reference reviewed | §1 budget, §§5,11,12 resource cautions |
| 67 | Laboratory coverage | Mapped | All eight labs; no rerun |
| 68 | Practical project coverage | Mapped | All three projects; no rerun |
| 69 | Supporting document coverage | Mapped | §1 guides and five remaining supporting file schedule context |
| 70 | Prerequisite management | Mapped | README prerequisites and owner rules |
| 71 | Scope management | Reference reviewed | Cheat sheet only, no unrelated curriculum |
| 72 | Learning outcomes | Reference reviewed | §1 retrieval intent and §14 recall task |
| 73 | Assessment coverage | Mapped | §14 existing mastery rules and future assessment |
| 74 | Industry relevance | Reference reviewed | ETL, profiling and log engineering applications |
| 75 | Structural consistency | Bounded pass | Exact target path and all prior hashes |
| 76 | Objective fulfillment | Conditional | Reference candidate complete; outstanding freeze blockers |

## 18. Finalization and freeze status

Reviewed reference candidate only. Outstanding: restore and inspect actual Lessons 01–19; obtain exact original upstream revision; native absent utilities and format-specific tracks; full source corroboration and portability; complete resource isolation, concurrent mutation/writer safety, crash durability and authenticated provenance; complete learner assessment. This reference introduces compact grouping, synthetic C-block fixtures, selected negative cases, illustrative calculations and review mapping as author decisions. It does not change original topic scope, contracts, assessment weights or file paths. Previous files were not modified or rerun. Correct defects with evidence and rerun relevant checks before freeze. No unconditional freeze approval.

Next scheduled supporting document: `command-recall-and-troubleshooting-drills.md` (56/59). Do not generate it until requested.
