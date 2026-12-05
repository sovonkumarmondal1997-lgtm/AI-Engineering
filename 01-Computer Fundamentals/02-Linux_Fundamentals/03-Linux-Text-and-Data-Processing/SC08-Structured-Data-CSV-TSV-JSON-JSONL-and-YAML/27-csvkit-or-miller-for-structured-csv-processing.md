# 27 — csvkit or Miller for Structured CSV Processing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/`  
**File:** `27-csvkit-or-miller-for-structured-csv-processing.md`  
**Scheduled position:** 27/59 (27th of 39 numbered lessons)  
**Version:** 1.0 — reviewed lesson candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested study time:** 2–3 hours plus independent practice (estimate).

## 1. Curriculum placement and learning contract

This file expands the File 27 roadmap entry in `03-Linux-Text-and-Data-Processing(2).md`, applying the design, technical research, safety and review requirements from `Pasted text(20261204-222516).txt`. The exact 71 descendant entries (59 files and 12 directories) agree with both attachments and `Computer_Fundamentals(20261204-222049).md` after removal of parent indentation. The older exact `Computer_Fundamentals(2).md` revision named in the prompt is not available. Structural agreement is not verification of unseen upstream lesson bodies or policies. The roadmap and previous lessons retain their pending freeze gates.

```text
03-Linux-Text-and-Data-Processing/
└── SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/
    ├── 26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md
    ├── 27-csvkit-or-miller-for-structured-csv-processing.md  <-- current
    ├── 28-jq-json-types-selectors-and-pretty-printing.md
    ├── 29-jq-filter-map-select-and-object-construction.md
    ├── 30-jq-grouping-aggregation-and-jsonl-processing.md
    └── 31-yq-yaml-processing-and-implementation-differences.md
```

### 1.1 Prerequisites and boundaries

| Reused owner | Entry diagnostic |
|---|---|
| Stage 0 data representation, filesystems, memory and processes | Explain bytes vs records, file vs memory and exit status. |
| Module 00 safe execution; Module 01 shell and streams | Explain `>` truncation, single quotes, pipes, `pipefail`, private non-root workspace. |
| Module 02 integrity verification | Explain how a trusted hash detects byte changes. |
| Lessons 08–11, 15–17 | Explain projection, exact filtering, key sorting, grouping and independent sums. |
| Lessons 22–26 | Explain UTF-8, CRLF, quoted commas, doubled quotes and multiline fields; explain why `cut -d ','` is not a CSV parser. |

If any diagnostic fails, revisit its owner. File 26 owns format fundamentals; here we apply them to format-aware CLI tools. File 34 owns general schema design; Files 35–39 deepen resource and publication guarantees. Lab 05 and Projects 01–02 reuse the resulting workflow. File 28 introduces JSON separately; SQL, Python programming, distributed ETL, advanced statistics and dataframe libraries are not prerequisites. A supplied Python reference aid is only a black-box verifier, not a replacement learning track.

### 1.2 Outcomes

By completion, choose either csvkit or Miller and independently inspect a header, project fields, filter by exact values, preserve textual identifiers, detect bad widths and duplicate keys, compute a bounded grouped total, and verify a result using a separate oracle. Explain why parser success is insufficient, why a physical line count is not a row count and why formatting is not serialization. Complete one native tool track in an authorized environment before claiming practical mastery; the other is optional comparison.

Progression: concepts → predict small records → verify reference fixtures → execute chosen native track → compare outputs → inject failures → independent mini-project and assessment.

## 2. Why a structured parser matters

CSV encodes a sequence of records and fields; a quoted field can contain a comma, double quote or line break. A parser consumes characters while maintaining whether it is inside a quoted field. A delimiter outside quotes closes a field; a delimiter inside quotes is content. A pair of double quotes inside a quoted field represents one literal quote. A record terminator outside quotes closes the record. This is the operational distinction from line-based shell splitting. See File 26 and [S1].

```text
raw bytes --> decode UTF-8 --> CSV parser --> ordered field values
                                 | malformed input
                                 v
                              rejection
parsed records --> header/width/key/type contract --> select/filter/group
                --> CSV serializer --> staged result --> independent comparison
                --> accepted local report (only after checks)
```

A parser interprets the syntax; it does not inherently know a unique transaction ID, valid amount or allowed region. A serializer converts records back into text, potentially changing line endings or quote placement without changing parsed fields. Distinguish the exact byte hash of a source from semantic equality of two outputs.

### 2.1 Choosing your tool

| Need | csvkit | Miller (`mlr`) |
|---|---|---|
| Architecture | Suite of separate commands composed with shell pipes | One executable with chainable verbs |
| Inspect field names | `csvcut -n` | `cat` with a bounded input or `head -n 1` verb; inspect header of result |
| Project | `csvcut -c` | `cut -f` |
| Exact field filtering | `csvgrep -c ... -m ...` | `filter '$field == "value"'` |
| Check CSV row width | `csvclean --length-mismatch` (2.x) | Normal CSV reader, then `check`; do not enable relaxed width |
| Numeric summary | `csvstat` (bounded input; select only numeric columns) | `stats1` with group fields |
| Preserve strings | Text projection; check inference flags per subcommand | `-S` / `--infer-none` |
| Formatting | `csvlook` | `--opprint` |

These are documented capabilities, not observed execution in this authoring environment. csvkit 2.2.0 and Miller 6.23.1 documentation are the reference targets; local installed versions govern actual flags. Learn one track thoroughly, not both by rote. csvkit suits small composable utilities; Miller is convenient when many record-level operations can be chained. Neither replaces schema validation or a tested production ingestion system. [S2–S12]

### 2.2 Type inference and missingness

CSV has textual fields, not a universal typed schema. `001` can be an identifier, `00012` a postal code, `NA` a legitimate code, and `0` a valid amount. Automatic type inference can change representations or interpret special strings as null. CSV quoting is not a type annotation. Keep all values as text for identity-sensitive projection; explicitly convert only validated numeric fields for arithmetic. Avoid silently mapping missing fields to zero. `-I` disables inference in supporting csvkit commands; `--blanks` prevents automatic null-token coercion where supported. Miller `-S` disables inference; default treatment of leading-zero numbers differs with version and flags, so do not claim all defaults strip zeros. [S2,S9,S10]

## 3. Safe environment and tool admission

Use an authorized ordinary-user Linux VM, native Linux guest filesystem under WSL2, or private unprivileged container. Do not use sudo, install packages without approval, or touch production or personal CSVs. Start with <64 KiB synthetic fixtures, a 100 MiB scratch budget and a 10-second limit per demonstration. These are instructional bounds, not measured requirements. The reference aid deliberately caps each input at 65,536 bytes and 1,000 rows. Larger inputs need a different validation plan (File 35). Check available disk space and memory before running. `timeout` is not a memory or disk sandbox.

Reference environment: Debian GNU/Linux 13, Bash 5.2.37, GNU coreutils 9.7, CPython 3.13.5. Neither csvkit nor Miller is installed. Do not simulate a native tool by renaming a Python script. The native blocks below are documentation-derived and Bash syntax-checked; their output and status remain expected, not observed. If you have neither tool, perform the reference workflow and manual predictions now; native mastery is pending. In an approved lab, request the distribution's trusted package or a pinned isolated environment from its official package channel. Confirm package origin and version; no global or root installation is needed for this lesson. Recheck options before running, because csvkit 1.x `csvclean` can create differently named files and the 2.x interface differs.

Run in a dedicated Bash session, from an approved writable parent. Stop on setup error. All examples assume the same new private workspace. Run each native track at most once per workspace; for repeat tests create a new workspace. Never redirect stdout to an input filename. All input data are fictional. Use only the generated script and fixed fixture names.

```bash
# RUN A — create private lab and fixtures
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root required' >&2; exit 1; fi
umask 077
lab=$(mktemp -d ./csv-tools-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output expected || exit 1
export LC_ALL=C
set -o pipefail
set -o noclobber
# Setup is guarded as a unit so a failed write cannot be hidden.
set -e
cat > input/transactions.csv <<'CSV'
id,region,amount_cents,note
001,east,1200,"Doe, Jane"
002,west,800,"line one
line two"
003,east,300,"He said ""yes"""
004,west,0,NA
CSV
cat > expected/east.csv <<'CSV'
id,note
001,"Doe, Jane"
003,"He said ""yes"""
CSV
cat > expected/group.csv <<'CSV'
region,amount_cents_count,amount_cents_sum
east,2,1500
west,2,800
CSV
printf 'id,name\n001,"Doe, Jane"\n' > input/quoted.csv
printf 'id,region,amount_cents,note\n001,east,10,x,extra\n' > input/long.csv
printf 'id,region,amount_cents,note\n001,east,10\n' > input/short.csv
printf 'id,id,amount_cents,note\n001,east,10,x\n' > input/duplicate-header.csv
printf 'id,region,amount_cents,note\n001,east,10,x\n001,west,20,y\n' > input/duplicate-id.csv
printf 'id,region,amount_cents,note\n001,east,1e3,x\n' > input/bad-amount.csv
printf 'id,region,amount_cents,note\n001,east,10,"unterminated\n' > input/bad-quote.csv
printf 'id,region,amount_cents,note\n001,east,10,ab"c\n' > input/stray-quote.csv
printf 'id,region,amount_cents,note\n001,north,10,x\n' > input/bad-region.csv
printf 'id,region,amount_cents,note\n001,east,,x\n' > input/missing-amount.csv
printf 'id,region,amount_cents,note\n' > input/header-only.csv
printf 'id,region,amount_cents,note\n001,east,10,\377\n' > input/bad-utf8.csv
printf 'id,region,amount_cents,note\n001,east,10,x\000y\n' > input/nul.csv
printf 'id,region,amount_cents,note\n1,east,10,x\n' > input/bad-id.csv
sha256sum input/*.csv expected/*.csv > output/source.sha256 || exit 1
printf 'fixtures ready\n'
set +e  # Subsequent negative tests handle statuses explicitly.
```

Expected stdout: `fixtures ready`. This workspace contains four data records (not four physical lines); the header is a separate logical record. The example uses LF record endings and supports quoted LF. RFC 4180 describes CRLF convention; the local contract intentionally admits LF and not CR. Do not normalize a real source indiscriminately (File 25).

```bash
# RUN B — identify available tools; a missing tool is not a failed fixture
for tool in csvcut csvgrep csvclean csvstat csvlook csvformat mlr; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available\n' "$tool"
        "$tool" --version || exit 1
    else
        printf '%s: missing (native exercise pending)\n' "$tool"
    fi
done
printf 'LF count: '; wc -l < input/transactions.csv
```

On the authoring environment the seven commands were absent. Expected LF count: 6 (header + 4 records + one embedded LF). In an environment where tools exist, log their actual versions and run `csvcut --help`, `csvgrep --help`, `csvclean --help`, `csvstat --help`, `mlr --help`, `mlr cut --help`, `mlr filter --help` and `mlr stats1 --help` as applicable. Stop if the documented flags are not supported. For Miller also verify `--norc` and `-S`; do not load untrusted configuration or scripts. `--norc` avoids local `.mlrrc` influence. [S2,S10]

## 4. Manual oracle and worked calculations

| id (string) | region | amount (integer cents) | note (decoded text) |
|---|---|---:|---|
| 001 | east | 1200 | Doe, Jane |
| 002 | west | 800 | line one followed by LF then line two |
| 003 | east | 300 | He said "yes" |
| 004 | west | 0 | NA |

- Logical data rows = 4; header = 1; total logical records = 5; LF count = 6. A naive newline count minus 1 gives 5, an overcount by 1 (25% of the actual 4 rows).
- East rows 001, 003: count = 2; sum = 1,200 + 300 = 1,500 cents; mean = 750 cents.
- West rows 002, 004: count = 2; sum = 800 + 0 = 800 cents; mean = 400 cents.
- Reconcile count: 2 + 2 = 4; reconcile sum: 1,500 + 800 = 2,300 cents. Overall mean = 2,300 / 4 = 575 cents. Zero is included, not discarded as null.
- East projection includes only `id,note`, two data rows in original order. Its identifiers remain three-character strings.
- For a hypothetical 100,000 records averaging 120 serialized bytes, raw size is 12,000,000 bytes = 12 MB ≈ 11.44 MiB, excluding header and parser overhead. This is an estimate, not observed memory. A count operation can retain little state; grouping retains state per key; full sort and exact quantiles may retain much more.

## 5. Independent reference aid (provided, not a Python lesson)

The following script is a small, deliberately restricted teaching validator, not a general CSV conformance library. It accepts UTF-8 without BOM, LF-only, four exact headers, no blank data records, IDs of exactly three ASCII digits, unique IDs, two allowed regions, 1–6 ASCII digits for amount (no redundant leading zeroes), maximum 1,000 rows, no C0 control except LF (and no DEL). It permits commas, doubled quotes and embedded LF in notes. It first checks a restricted CSV grammar using a linear scanner, then uses the standard-library reader with explicit delimiter, quoting and `newline=''`. This avoids treating the reader's `strict=True` option as universal grammar proof. It intentionally rejects other valid dialects (CRLF, tab-containing fields, etc.). This is a local policy, not an RFC mandate. Output comparisons check the restricted quoting grammar (also allowing CRLF outside quoted fields), then admit LF or CRLF record terminators through the reference reader and compare full decoded ordered fields to a separately authored golden fixture; they do not assert canonical byte equality.

Copy the supplied script exactly; understanding Python syntax is not a prerequisite. The script is a black-box oracle for small known fixtures, not a substitute for the chosen native tool. It never modifies inputs, writes only to a fresh destination using exclusive creation, and emits sanitized rejection diagnostics. Use it only in the lab's trusted single-owner directory.

```bash
# RUN C — create the supplied verification aid
cat > verify_csv.py <<'PYCODE'
import csv
import io
import re
import sys
from pathlib import Path

HEADER = ['id', 'region', 'amount_cents', 'note']
LIMIT = 65536

def bounded_text(path):
    with open(path, 'rb') as f:
        data = f.read(LIMIT + 1)
    if len(data) > LIMIT:
        raise ValueError('size limit')
    return data.decode('utf-8', errors='strict')

def grammar(text, allow_crlf=False):
    # Four states: beginning of field, unquoted, quoted, after quote.
    state = 'start'
    for i, ch in enumerate(text):
        if ch == '\r' and state != 'quoted':
            if allow_crlf and i+1 < len(text) and text[i+1] == '\n':
                continue
            raise ValueError('bare carriage return')
        if state == 'quoted':
            if ch == '"': state = 'after'
        elif state == 'after':
            if ch == '"': state = 'quoted'
            elif ch in ',\n': state = 'start'
            else: raise ValueError('unexpected character after closing quote')
        elif state == 'start':
            if ch == '"': state = 'quoted'
            elif ch not in ',\n': state = 'unquoted'
        else:
            if ch == '"': raise ValueError('stray quote')
            if ch in ',\n': state = 'start'
    if state == 'quoted': raise ValueError('unclosed quote')

def parse(text):
    return list(csv.reader(io.StringIO(text, newline=''), delimiter=',',
                           quotechar='"', doublequote=True, strict=True))

def source(path):
    text = bounded_text(path)
    if text.startswith('\ufeff') or any(ord(ch) < 32 and ch != '\n' or ord(ch) == 127 for ch in text):
        raise ValueError('unsupported BOM or control character')
    grammar(text)
    rows = parse(text)
    if not rows or rows[0] != HEADER: raise ValueError('header mismatch')
    rows = rows[1:]
    if not 1 <= len(rows) <= 1000: raise ValueError('row-count limit')
    seen = set()
    for row in rows:
        if len(row) != 4: raise ValueError('field-count mismatch')
        key, region, amount, note = row
        if not re.fullmatch('[0-9]{3}', key): raise ValueError('invalid id')
        if key in seen: raise ValueError('duplicate id')
        seen.add(key)
        if region not in ('east', 'west'): raise ValueError('invalid region')
        if not re.fullmatch('0|[1-9][0-9]{0,5}', amount): raise ValueError('invalid amount')
    return rows

def write_new(path, rows):
    with open(path, 'x', encoding='utf-8', newline='') as f:
        csv.writer(f, lineterminator='\n').writerows(rows)

def main(args):
    mode = args[0]
    if mode == 'validate' and len(args) == 2:
        rows = source(args[1])
        print(f'valid rows={len(rows)} sum={sum(int(r[2]) for r in rows)}')
    elif mode == 'reference' and len(args) == 4:
        rows = source(args[1])
        selected = [['id','note']] + [[r[0],r[3]] for r in rows if r[1]=='east']
        groups = {}
        for _, region, amount, _ in rows:
            n, total = groups.get(region, (0,0))
            groups[region] = (n+1, total+int(amount))
        grouped = [['region','amount_cents_count','amount_cents_sum']]
        grouped += [[k,*groups[k]] for k in sorted(groups)]
        # Two new local outputs, not a multi-file transaction.
        write_new(args[2], selected)
        write_new(args[3], grouped)
        print(f'reference rows={len(rows)} selected={len(selected)-1} groups={len(groups)}')
    elif mode == 'compare' and len(args) == 3:
        texts = [bounded_text(p) for p in args[1:]]
        for text in texts: grammar(text, allow_crlf=True)
        observed, expected = (parse(text) for text in texts)
        if observed != expected: raise ValueError('parsed output mismatch')
        print(f'match rows={len(expected)-1}')
    else:
        raise ValueError('invalid verification arguments')

try:
    main(sys.argv[1:])
except (ValueError, OSError, csv.Error, IndexError):
    print('verification rejected (inspect synthetic input and contract)', file=sys.stderr)
    sys.exit(2)
PYCODE
python3 verify_csv.py validate input/transactions.csv
```

Expected: `valid rows=4 sum=2300`, status 0. The script deliberately reports status 2 on a contract, I/O or comparison failure; this is the aid's interface, not csvkit/Miller exit-code documentation. Since the two reference outputs are written separately, failure during the second write may leave a first output; neither is a release until both comparisons pass. On any error retain diagnostics and abandon that run directory. The user-facing status is not a claim of atomic multi-file publication.

```bash
# RUN D — verify the manual oracle with a separate implementation
python3 verify_csv.py reference input/transactions.csv output/reference-east.csv output/reference-group.csv &&
python3 verify_csv.py compare output/reference-east.csv expected/east.csv &&
python3 verify_csv.py compare output/reference-group.csv expected/group.csv
```

Expected stdout:

```text
reference rows=4 selected=2 groups=2
match rows=2
match rows=2
```

## 6. Track A — csvkit (documented native workflow)

Study this track if csvkit is installed. The commands in this section are documented for the 2.2.0 documentation baseline, not tested in the current reference runtime. Read [S2–S8]. The common flags do not apply to every subcommand. For projection/filtering, specify delimiter comma (`-d ','`), quote character (`-q '"'`) and UTF-8 (`-e utf-8`). The 2.2.0 documented usage for `csvcut`, `csvgrep` and `csvclean` does not advertise `-I` or `-y`; these are omitted rather than assuming the common options work everywhere. They operate on textual CSV fields; verify identity preservation with the oracle. For tools such as `csvstat` and `csvlook`, `-y 0` disables dialect sniffing and `-I` disables inference when needed. `--blanks` is relevant to commands performing null conversion; do not add unsupported options blindly. Check output dialect independently; each piped CSV stage receives serialized CSV, not an in-memory table. No `-I` claim implies byte-for-byte preservation of the original file.

### 6.1 Inspect and project

Syntax: `csvcut [common flags] -c COLUMN_LIST FILE`. `-n` lists names with positions; `-c` selects a comma-separated list of names or indices, `-C` excludes columns. Projection is distinct from filtering records.

```bash
# NATIVE A1 — documentation-based, execute only with admitted csvkit
csvcut -d ',' -q '"' -e utf-8 -n input/transactions.csv &&
csvcut -d ',' -q '"' -e utf-8 -c name input/quoted.csv
```

Expected names: id, region, amount_cents, note (one-based indices). The second command emits a header `name` and a single value `Doe, Jane` serialized with quotes. Actual whitespace and CRLF may vary. It must not output the truncated value `"Doe` produced by naive comma splitting. `csvcut` documentation explicitly warns that additional fields beyond header width can be discarded. Always validate raw input *before* projecting. [S3]

### 6.2 Filter then project

`csvgrep -c region -m east` selects exact cell matches. `-r` uses a regex instead; `-i` inverts the match (not ignore-case). Do not use unescaped user text as regex. The shell's single quotes protect the literal expression or pattern; they are not CSV quotation marks. Always filter by the field name rather than arbitrary matches elsewhere in a note. `csvgrep` retains headers. A no-match result is a legitimate empty selection only if expected by contract; check actual status and parsed count.

```bash
# NATIVE A2 — documentation-based; fixed new output, no overwrite
(
    set -o pipefail
    python3 verify_csv.py validate input/transactions.csv || exit 1
    csvgrep -d ',' -q '"' -e utf-8 -c region -m east input/transactions.csv |
        csvcut -d ',' -q '"' -e utf-8 -c id,note > output/csvkit-east.csv || exit 1
    python3 verify_csv.py compare output/csvkit-east.csv expected/east.csv || exit 1
)
```

Expected reference aid messages: `valid rows=4 sum=2300`, then `match rows=2`. The result is a candidate, not a published artifact; failure may leave a partial candidate. Do not run subsequent processing from it until the comparison passes. The private session has `noclobber` enabled. [S4]

### 6.3 Detect width problems and inspect stats

`csvclean --length-mismatch` in the documented 2.x interface checks width. It is not a complete schema validator. Do not apply `--omit-error-rows`, `--join-short-rows` or fill options as automatic repairs: they may alter data or silently change cardinality. Capture stdout and stderr separately. In older releases the command can create additional files; use only a disposable copy and version-matched docs if studying those versions.

```bash
# NATIVE A3 — documentation-based; intentionally invalid synthetic row
(
    csvclean --length-mismatch -d ',' -q '"' -e utf-8 input/long.csv > output/clean-candidate.csv 2> output/clean-diagnostics.txt
    rc=$?
    printf 'csvclean status=%s\n' "$rc"
    test "$rc" -eq 1 && test -s output/clean-diagnostics.txt || exit 1
    # Regardless of native diagnostic/status, the original must fail our contract.
    if python3 verify_csv.py validate input/long.csv; then
        printf 'ERROR: malformed input accepted\n' >&2; exit 1
    else
        test "$?" -eq 2 || exit 1
    fi
)
```

Expected for the documented 2.2.0 interface: status 1 with row-length diagnostic on stderr; verify actual version and message. The wrapper requires status 1 and nonempty diagnostics rather than treating any arbitrary failure as a successful negative test. Do not accept the candidate. The reference aid must reject with 2. A successful wrapper is evidence of a correctly handled negative case only, not native success. [S5]

```bash
# NATIVE A4 — documentation-based; bounded descriptive statistics
python3 verify_csv.py validate input/transactions.csv &&
csvstat -y 0 -d ',' -q '"' -e utf-8 -c amount_cents --sum input/transactions.csv
```

Expected numerical sum: 2300 (format may vary). `csvstat` uses inferred numeric values here intentionally; IDs are not used for numerical calculations. `csvstat` can load input into memory; do not run on an unbounded dataset. The manual oracle also gives mean 575. For a small display use `csvlook -I -y 0 output/csvkit-east.csv`; never feed a rendered table back to a CSV parser. `csvformat` can set output formatting, but any new dialect requires a corresponding reader configuration. [S6–S8]

## 7. Track B — Miller 6 (documented native workflow)

Syntax: `mlr [global options] VERB [verb options] [then VERB ...] [FILE]`. `--csv` selects CSV input and output; `--norc` suppresses configuration loading; `-S` keeps input values as strings. The `then` chain passes records between verbs within one executable, reducing intermediate text serialization; it is not a guarantee of constant memory. `--csvlite` is not appropriate for quoted commas or multiline fields. Avoid `--lazy-quotes`, ragged input, auto-fill or in-place `-I` mode in this lesson. Note **Miller `-I` means in-place, unlike csvkit `-I`**. Use only static DSL expressions, never concatenate untrusted values into code. [S9–S12]

### 7.1 Projection and filtering

```bash
# NATIVE B1 — documentation-based
mlr --norc --csv -S cut -f name input/quoted.csv
```

Expected parsed header `name`, one row `Doe, Jane`. The `cut` here is a Miller verb, not GNU `cut`. It selects named fields after parsing. Header placement/line endings may differ from csvkit.

```bash
# NATIVE B2 — documentation-based
(
    python3 verify_csv.py validate input/transactions.csv || exit 1
    mlr --norc --csv -S filter '$region == "east"' then cut -f id,note input/transactions.csv > output/miller-east.csv || exit 1
    python3 verify_csv.py compare output/miller-east.csv expected/east.csv || exit 1
)
```

Expected: same two records as Track A. Single quotes prevent shell expansion of `$region`. If double quotes are used around the whole expression, Bash may expand a shell variable before Miller sees the field reference. The `filter` expression must evaluate to a boolean. Use the literal `east` in this exercise; do not generate DSL expressions dynamically from untrusted input.

### 7.2 Group counts and sums

`stats1 -a count,sum -f amount_cents -g region` calculates per-region field counts and sums. Only validated numeric data are admitted. In this example explicitly cast the amount while retaining the other fields as text. The synthetic amounts have no leading zeroes except zero itself; for other numeric-string policies confirm the version-specific integer conversion semantics first. `then sort -f region` establishes output order. The count of amount values equals row count only because our contract excludes missing/invalid amounts and every row contains one. Group state grows with distinct group keys. The sum of up to 1,000 rows with maximum 999,999 cents is 999,999,000 cents, safely within signed 64-bit integer range; this does not prove every native aggregation implementation uses exact integer arithmetic in all conditions.

```bash
# NATIVE B3 — documentation-based
(
    python3 verify_csv.py validate input/transactions.csv || exit 1
    mlr --norc --csv -S put '$amount_cents = int($amount_cents)' then stats1 -a count,sum -f amount_cents -g region then sort -f region input/transactions.csv > output/miller-group.csv || exit 1
    python3 verify_csv.py compare output/miller-group.csv expected/group.csv || exit 1
)
```

Expected parsed result:

```text
region,amount_cents_count,amount_cents_sum
east,2,1500
west,2,800
```

The exact header names and serialization are expected from the documented verb interface and require live verification. If the installed version emits a different representation (e.g. `1500.0`), do not silently loosen comparison: investigate version and types, then explicitly decide whether the output contract permits numeric equivalence. Record any change with a separate expected file and rationale. Do not rewrite the original fixture or golden results simply to make a test pass.

### 7.3 Width checks

```bash
# NATIVE B4 — documentation-based; valid input then malformed input
mlr --norc --csv -S check input/transactions.csv || exit 1
if mlr --norc --csv -S check input/long.csv > output/miller-bad.stdout 2> output/miller-bad.stderr; then
    printf 'Unexpected acceptance: investigate parser/version\n' >&2; exit 1
else
    rc=$?
    test "$rc" -ne 126 && test "$rc" -ne 127 && test -s output/miller-bad.stderr || exit 1
    printf 'native rejection status=%s\n' "$rc"
fi
```

Expected: first check succeeds, second returns nonzero with a width diagnostic. Do not require a universal numeric error code. Verify locally; `check` is a parser exercise, not a semantic schema check. Do not relax CSV parsing to force success. [S10–S12]

## 8. Failure handling, trade-offs and troubleshooting

| Symptom | Likely cause | Evidence-driven response |
|---|---|---|
| Identifier `001` becomes `1` | Type inference or later spreadsheet import | Compare exact parsed strings; disable inference and inspect consumer. |
| `NA` becomes empty | Null coercion | Check `--blanks`/null settings and schema; preserve declared literal. |
| Extra field disappears | Projection masks long row | Validate original widths before projection; stop on mismatch. |
| Header appears twice or changes | Multiple files, wrong dialect or heterogeneous record keys | Process known files individually; compare exact ordered header. |
| Parser rejects a quote | Invalid grammar or mismatched dialect | Inspect minimal synthetic record; repair producer or explicitly define dialect; do not blindly enable lazy quotes. |
| Count differs from `wc -l` | Embedded newline / header / final LF | Count logical parsed rows; reconcile header separately. |
| `csvclean` flag unknown | 1.x vs 2.x mismatch | Read local help; avoid assuming new stdout/stderr semantics. |
| `$region` missing in Miller | Shell expansion | Use single-quoted static DSL. |
| Empty output with status 0 | Legitimate no-match or missed data | Verify validated input count, expected filter count and header. |
| A file exists after failure | Shell opened destination or tool emitted partial output | Mark candidate invalid; do not consume it. Use fresh run directory. |
| Out-of-memory | Whole-table operation, many groups, huge record | Bound input/record/key counts; choose streaming-friendly operations; defer profiling to later modules. |

CSV parser correctness and schema checks matter more than fast but incorrect delimiter splitting. csvkit projection generally processes row by row, while csvsort/csvstat can buffer data; Miller's chain can avoid repeated CSV parsing, but sort and group stages retain state. Do not claim comparative speed without identical fixtures, options, correctness oracle and resource measurement. [S7,S11,S13]

Security: never feed untrusted file paths into shell code or Miller DSL; avoid in-place writes, private source logs, arbitrary file globs, formula injection into spreadsheets and raw terminal control characters. CSV quoting is not a spreadsheet formula safety mechanism. A value beginning with `=`, `+`, `-` or `@` may be interpreted specially by spreadsheet software; handle spreadsheet export as a separate explicit consumer policy, not silent modification of raw records. Use synthetic strings and whitelisted output. No actual spreadsheet execution is required. No paid compute is necessary.

## 9. Negative testing and integrated mini-project

Problem: create a validated east-region transaction excerpt and reconcile all transaction amounts. A report is not accepted unless the raw input contract passes and the chosen tool's result agrees with the separately written golden output. No real transactions are used. The reference lane teaches and verifies the acceptance criteria without claiming native tool mastery.

### 9.1 Execute the rejection suite

```bash
# RUN E — every negative case must reject with the reference aid's status 2
(
    for name in long short duplicate-header duplicate-id bad-amount bad-quote stray-quote bad-region missing-amount header-only bad-utf8 nul bad-id; do
        if python3 verify_csv.py validate "input/$name.csv" > "output/$name.stdout" 2> "output/$name.stderr"; then
            printf 'unexpected acceptance: %s\n' "$name" >&2; exit 1
        else
            rc=$?
            test "$rc" -eq 2 || exit 1
            printf '%s rejected\n' "$name"
        fi
    done
)
```

Expected 13 rejection lines, one per named fixture. The malformed input's logical record count can be unknown; do not fabricate accepted/rejected counts when parsing fails. Inspect only the sanitized diagnostics. A duplicate header, duplicate ID or invalid amount can be syntactically readable but still invalid for this application.

### 9.2 Negative output and pipeline cases

```bash
# RUN F — successful serialization is not proof of matching values
(
    printf 'id,note\n1,"Doe, Jane"\n003,"He said ""yes"""\n' > output/wrong-id.csv || exit 1
    if python3 verify_csv.py compare output/wrong-id.csv expected/east.csv; then exit 1; else test "$?" -eq 2 || exit 1; fi
    # Deliberate failed producer; candidate is incomplete even if consumer succeeds.
    (printf 'id,note\n001,"Doe, Jane"\n'; exit 7) | cat > output/partial.csv
    printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
    if python3 verify_csv.py compare output/partial.csv expected/east.csv; then exit 1; else test "$?" -eq 2 || exit 1; fi
    before=$(sha256sum output/reference-east.csv) || exit 1
    if python3 verify_csv.py reference input/transactions.csv output/reference-east.csv output/another-group.csv; then exit 1; else test "$?" -eq 2 || exit 1; fi
    after=$(sha256sum output/reference-east.csv) || exit 1
    test "$before" = "$after" && test ! -e output/another-group.csv || exit 1
    printf 'id,note\r\n001,"Doe, Jane"\r\n003,"He said ""yes"""\r\n' > output/crlf-east.csv || exit 1
    python3 verify_csv.py compare output/crlf-east.csv expected/east.csv || exit 1
    printf 'id,note\n001,"Doe, Jane"\n003,He said "yes"\n' > output/stray-output.csv || exit 1
    if python3 verify_csv.py compare output/stray-output.csv expected/east.csv; then exit 1; else test "$?" -eq 2 || exit 1; fi
    printf 'wrong id, partial output, destination collision and invalid output grammar rejected\n' 
)
```

Expected stdout: `pipeline=7 stages=7 0` then `match rows=2`, then `wrong id, partial output, destination collision and invalid output grammar rejected`. Four sanitized diagnostics on stderr. The CRLF serialization is semantically identical, but a stray unquoted double quote is rejected even if a permissive reader could recover the same field value. This test intentionally creates only synthetic bad outputs. `pipefail` propagates status but does not roll back the partial file. Compare against a trusted expected result and discard the failed run. In a native track the `|| exit 1` guards are essential; failure may occur after writing some output. File 37 owns full same-filesystem publication.

### 9.3 Deliverables and acceptance

- Input contract and hashes, chosen tool path/version and help flags, exact commands and locale, manually computed result, native output or explicitly pending evidence, observed stderr and statuses, independent comparison, rejection matrix, limitations and cleanup record.
- Run Track A or B for projection/filter; for Track B also group and compare. Track A uses the independently verified grouped reference plus csvstat total as the bounded summary route (do not claim native grouped csvkit arithmetic). For either route explain east/west reconciliation. Native commands must actually execute in an admitted environment to satisfy the selected-tool gate.
- Use a new candidate file, keep source immutable, compare parsed rows exactly against the independent oracle, and refuse release for any nonzero command or mismatch. No final release automation or multi-file transaction is asserted. A valid empty selection should be explicitly allowed and tested separately with a matching header-only expected output.

```bash
# RUN G — original input and golden files must remain unchanged
sha256sum -c output/source.sha256
```

Expected every entry `OK`; no missing or changed fixture. This checks bytes against the recorded baseline, not semantic correctness or provenance authenticity. Preserve the evidence in your lab notes. After completion leave the private directory and remove only your known lab files through the authorized lab cleanup procedure; no recursive deletion command is supplied.

## 10. Independent practice and mastery assessment

First predict without running tools. Then use manuals and a new synthetic workspace. The following are independent practice, not authoring test observations.

1. Add `005,east,200,"a,b"`. Predict new record count, east count and sum, total and mean. Create a new golden result before running.
2. Create a multiline note that contains the word `east` in a west record. Prove field filtering excludes it, unlike a general text search.
3. Add two duplicate IDs with different amounts; explain why deduplication is not an automatic repair.
4. Create a semicolon-delimited equivalent. Explicitly define delimiter and quotation, verify the chosen tool supports it, and compare decoded values. The supplied verifier's fixed comma contract is intentionally not valid for that file: use a separately reviewed compatible oracle, not a relaxed check.
5. Create a legal header-only CSV that is invalid for this project's minimum-row contract. Explain the difference.
6. Create a dataset in which `000`, `NA`, an empty note and zero amount all have meaning. Show they are not conflated. Use a new golden file.
7. Select the appropriate tool for a 10 GB CSV; identify resource and correctness questions before committing to an approach. Do not generate the large file in this lab.
8. On an approved machine, execute `csvclean` or `mlr check` against a long row and a short row, then validate a syntactically readable duplicate ID. Explain the different outcomes and capture actual statuses.

### Answer cues (read after attempting)

1. Five data records, east count 3 and sum 1700, overall 2500 and mean 500 cents. West unchanged at 800. East projected IDs 001,003,005 in order.
2. The region field is west, so the row fails the east predicate even though its note contains the string east.
3. Conflicting values for one ID require a key and business retention policy; reject or route for adjudication, never silently choose the first.
4. Delimiter is part of the dialect, not a global string-replacement operation. Use a parser/serializer and separate oracle.
5. Syntactic validity is not a semantic or operational acceptance decision.
6. A string identity, literal token, empty string and numerical zero are different values.
7. Measure bounded representative samples, row/field size and group cardinality; distinguish streaming projections from global sorting and statistics. Consider later data engineering tools only if necessary.
8. Width is a shape constraint; uniqueness is a semantic constraint. Exact status depends on tool version and options.

### Mastery rubric (proposed local rubric)

| Category | Points | Evidence |
|---|---:|---|
| Explain parsing and type preservation | 20 | Trace a quoted comma/newline and leading-zero ID. |
| Native command proficiency | 25 | Independently execute chosen tool's projection, filter and width diagnostic. |
| Data correctness | 25 | Separate oracle, exact header, row and total reconciliation. |
| Reliability and negative tests | 20 | Detect malformed input, wrong output and partial result; preserve source. |
| Documentation and reasoning | 10 | Version, options, resource limit, evidence and limitations. |

Suggested threshold 80/100 and at least 70% of each category, plus mandatory safety and correctness gates: authorized non-root workspace, source hashes intact, valid raw contract, actual native tool verification, independently matching output and rejection of invalid runs. No average score overrides a gate. If a tool is unavailable, theory/reference work can be completed but native mastery is pending. Learner completion is not inferred from authoring tests. Repeat with a previously unseen fixture and defend your decisions without copying this solution.

## 11. Concise command reference and downstream reuse

| Command family | Purpose | Caveat |
|---|---|---|
| `csvcut -n` / `-c` | Inspect/project | Can discard extra fields; prevalidate. |
| `csvgrep -c region -m east` | Exact cell filter | `-r` regex differs; `-i` invert. |
| `csvclean --length-mismatch` | Width diagnostic (2.x) | Do not automatically repair or omit. |
| `csvstat -c amount_cents --sum` | Numeric sum | Inference/memory; bounded use. |
| `csvlook` / `csvformat` | Human view / serialization | Not interchangeable. |
| `mlr --norc --csv -S cut -f id,note` | Preserve text in projection | Not GNU cut. |
| `mlr ... filter '$region == "east"'` | Field filtering | DSL quoting, static expression. |
| `mlr ... check` | Parse check | Not uniqueness or business schema. |
| `mlr ... stats1 -a count,sum -f amount_cents -g region` | Group counts/sums | Convert validated amounts; bound key state. |

Lab 05 reuses the quoted-field, width, duplicate-header and leading-zero cases. Project 01 reuses integer-cents reconciliation; Project 02 reuses stable IDs and integrity manifests. Later File 34 generalizes contracts; 35–39 deepen resource estimates and failure-safe publication. File 28 introduces JSON selectors, not CSV. In software/data/ML engineering, use this discipline when preparing test fixtures, dataset inventories or operational reports; in DevOps/SRE use field-aware summaries for declared exports, not ad hoc parsing of unknown logs. These are foundational local exercises, not production certification.

## 12. Technical source register

Research date 2026-12-05. The following primary or authoritative documentation was retrieved as search extracts or opened pages, not exhaustively read in entirety. Direct versioned csvkit 2.2.0 URLs failed retrieval; the `latest` pages returned documentation labeled 2.2.0. Pin actual installed version and local help before execution. No command behavior is claimed live-verified solely from a source.

| ID | Source | Verification scope |
|---|---|---|
| S1 | [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180.html) | CSV quotation/records; informational convention. |
| S2 | [csvkit common arguments](https://csvkit.readthedocs.io/en/latest/common_arguments.html) | Dialect, inference and flag availability. |
| S3 | [csvcut](https://csvkit.readthedocs.io/en/latest/scripts/csvcut.html) | Names/projection; extra-column truncation warning. |
| S4 | [csvgrep](https://csvkit.readthedocs.io/en/latest/scripts/csvgrep.html) | Column-specific matching. |
| S5 | [csvclean](https://csvkit.readthedocs.io/en/latest/scripts/csvclean.html) and [1.0.6 manual](https://csvkit.readthedocs.io/en/1.0.6/scripts/csvclean.html) | 2.x width checks and version distinction. |
| S6 | [csvstat](https://csvkit.readthedocs.io/en/latest/scripts/csvstat.html) | Numeric statistics. |
| S7 | [csvkit troubleshooting](https://csvkit.readthedocs.io/en/latest/tricks.html) | Streaming vs buffering, sniffing/inference. |
| S8 | [csvlook](https://csvkit.readthedocs.io/en/latest/scripts/csvlook.html), [csvformat](https://csvkit.readthedocs.io/en/latest/scripts/csvformat.html) | Human view vs output dialect. |
| S9 | [Miller 6.23.1 data types](https://miller.readthedocs.io/en/6.23.1/reference-main-data-types/) | Explicit string inference policy. |
| S10 | [Miller flags](https://miller.readthedocs.io/en/6.23.1/reference-main-flag-list/index.html) and [6.21.0-labeled flag extract](https://miller.readthedocs.io/en/latest/reference-main-flag-list/index.html) | CSV flags, no rc, relaxed parsing and in-place risks; version-check. |
| S11 | [Miller verbs](https://miller.readthedocs.io/en/6.23.1/reference-verbs/) | Projection, filter, check, put, stats1 and sorting. |
| S12 | [Miller file formats](https://miller.readthedocs.io/en/6.23.1/file-formats/) and [CSV troubleshooting](https://miller.readthedocs.io/en/6.23.1/troubleshooting-csv-and-json-input/) | Quoted fields, strict/relaxed behavior and errors. |
| S13 | [Miller online help](https://miller.readthedocs.io/en/6.23.1/online-help/) | CLI structure and chained aggregation examples. |
| S14 | [Python 3.13 csv reference](https://docs.python.org/3.13/library/csv.html) | Explicit reader dialect, newline handling and string values. |

Cross-checks: RFC grammar with parser docs; csvkit common flags with individual utility docs and troubleshooting; Miller types with flags and file formats, verbs with online help; Python reader with the manual oracle and bounded execution. These are targeted corroborations, not two independent full sources for every statement. Native exact status, serializer behavior, version differences and performance remain untested here. The local contract, synthetic fixtures, resource limits and mastery rubric are authored decisions, not mandates from RFC or original roadmap.

## 13. Authoring execution evidence and re-review

Authoring tests ran the seven `RUN` Bash blocks verbatim in order in a newly created private temporary directory as user `nobody` (non-root), with `/usr/bin:/bin`, no shell profiles, C locale, no network or installations and a 15-second overall harness timeout. All 15 Bash blocks passed `bash -n` (syntax checking only for the eight native blocks). The harness checked status and exact expected stdout for the deterministic blocks; it checked all rejection lines and individual hash-success lines. Native examples were not executed and no native result, performance measurement or learner outcome is claimed.

| Block | Status | Observed evidence |
|---|---|---|
| A | 0 | `fixtures ready` |
| B | 0 | All seven tool names absent; `LF count: 6` |
| C | 0 | `valid rows=4 sum=2300` |
| D | 0 | `reference rows=4 selected=2 groups=2`; two `match rows=2` lines |
| E | 0 | 13/13 named malformed fixtures rejected with status 2 |
| F | 0 | `pipeline=7 stages=7 0`; `match rows=2`; wrong ID, partial result, collision and invalid output grammar rejected; four sanitized stderr diagnostics |
| G | 0 | 17/17 source and golden fixture SHA-256 checks passed |
| A1–A4, B1–B4 (native) | Pending | Bash syntax checks passed; actual utility behavior not executed |

Independent harness also compared both generated reference files byte-for-byte with the manually authored golden files: 2/2 exact matches. The CRLF-serialized east output passed the semantic comparison without altering the original LF golden. A deliberately unquoted literal double quote failed the stricter output grammar. Arithmetic verified independently: 4 records, 6 LF, 2 selected; 1500 + 800 = 2300; 2300/4 = 575; 12000000/1048576 ≈ 11.44 MiB. Bounds are instructional estimates, not performance measurements.

**Correction and re-review:** The initial draft used common `-I` and `-y` flags in several csvkit commands; individual 2.2.0 usage sections do not advertise them for csvcut, csvgrep or csvclean. Removed them from those examples, retained inference controls only where documented, and documented that the roadmap's suggested `csvcut -I` needs version-specific confirmation. Tightened csvclean's expected error-status check and Miller's missing-command guard. Added strict output quote grammar, CRLF semantic comparison and malformed-output rejection, constrained numeric cents to canonical nonnegative decimal syntax and guarded fixture setup. Reran all seven actual reference blocks, all 15 Bash syntax checks and independent comparisons after correction; all passed. No native command execution was possible.

## 14. Mandatory quality assurance register

The 76 original roadmap criteria are adapted to the target file. Out-of-scope means another scheduled file owns that criterion, not a pass for the entire module. Addressed indicates content reviewed; bounded pass indicates a specific executed check; conditional indicates unresolved verification. No native-tool pass is claimed.

| # | Review criterion | Status | Basis / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Scope-adapted lesson; native checks pending. |
| 2 | Curriculum alignment | Structural pass | §1 original tree and prerequisite alignment. |
| 3 | Project tree coverage | Structural pass | 71 descendant entries compared; only target expanded. |
| 4 | Topic completeness | Conditional | §§2–11 target topics; native demonstrations pending. |
| 5 | Technical accuracy | Conditional | §12 authoritative documentation and §13 limited tests. |
| 6 | Source verification | Conditional | §12 retrieved primary sources; not exhaustive. |
| 7 | Learning sequence | Addressed | §1 progression and separate tracks. |
| 8 | Beginner accessibility | Addressed | §§2–5 examples and supplied reference aid. |
| 9 | Technical depth | Addressed | §§6–9 operational correctness and trade-offs. |
| 10 | Text and binary data accuracy | Reused | §§1–4 physical vs logical boundaries. |
| 11 | Character encoding accuracy | Bounded pass | §5 strict UTF-8 decode; malformed byte test. |
| 12 | Data-volume calculation accuracy | Bounded pass | §4 counts and sums; §13 independent arithmetic. |
| 13 | Large-file inspection | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 14 | Grep accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 15 | Regular expression accuracy | Addressed | §§5–6 anchored ASCII validation and exact vs regex filters. |
| 16 | Shell quoting accuracy | Addressed | §§6–7 shell quoting; static DSL. |
| 17 | Ripgrep accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 18 | Field-extraction accuracy | Addressed | §§2,6,7 structured projection; native pending. |
| 19 | Dataset combination accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 20 | Sorting accuracy | Addressed | §7 deterministic group ordering; native pending. |
| 21 | Locale-dependent behavior | Addressed | §3 locale/encoding and version evidence. |
| 22 | Deduplication accuracy | Bounded pass | §9 duplicate-ID rejection. |
| 23 | Character transformation | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 24 | Sed accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 25 | Safe file editing | Addressed | §§3,9 no in-place modification. |
| 26 | AWK processing accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 27 | AWK transformation accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 28 | Aggregation accuracy | Bounded pass | §§4–5 reference counts/sums; native pending. |
| 29 | Bulk-processing accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 30 | Filename-handling safety | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 31 | Stream splitting and formatting | Reused | §1 arbitrary chunk boundaries break CSV. |
| 32 | Binary inspection accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 33 | Encoding-conversion accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 34 | Base64 accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 35 | Line-ending normalization | Reused | §§3,5,9 explicit LF input and CRLF output comparison. |
| 36 | CSV and TSV accuracy | Bounded pass | §§4–5,9 quoted fields, header and record counts. |
| 37 | Structured CSV parsing | Conditional | §§6–7 both native tools unavailable. |
| 38 | JSON format accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 39 | Jq processing accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 40 | JSONL processing accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 41 | YAML processing accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 42 | Yq implementation compatibility | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 43 | Compressed-stream processing | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 44 | Log-processing accuracy | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 45 | Data-validation accuracy | Bounded pass | §§5,9 thirteen input contract rejection cases. |
| 46 | Data-transformation correctness | Bounded pass | §§5,9 exact independent field comparison. |
| 47 | Streaming and memory behavior | Addressed | §§2,4,8 state, buffering, bounded fixtures. |
| 48 | Pipeline failure handling | Bounded pass | §9 producer exit 7 and partial output rejection. |
| 49 | Safe output publication | Addressed | §§3,9 private candidates; publication belongs to File 37. |
| 50 | Idempotency and reproducibility | Addressed | §§3,9 new run directories and unchanged inputs. |
| 51 | Large-data processing | Addressed | §§4,8 resource estimates only. |
| 52 | Data provenance accuracy | Reused | §§9,11 hashes, versions; later provenance lesson. |
| 53 | Data-integrity verification | Bounded pass | §9 seventeen hashes and golden comparison. |
| 54 | ETL project accuracy | Reused | §§9,11 integer-cents mini-project; full project separate. |
| 55 | ML dataset profiling | Reused | §§2,11 textual ID and dataset integrity. |
| 56 | AI inference log-analysis project | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 57 | Command and pipeline verification | Conditional | §13 seven reference blocks executed; eight native syntax-only. |
| 58 | Platform compatibility | Conditional | §§3,6,7 version/environment; native pending. |
| 59 | Troubleshooting methodology | Addressed | §8 diagnostic table. |
| 60 | Evidence integrity | Addressed | §§3,12,13 distinguish evidence categories. |
| 61 | Practical applicability | Addressed | §§9–11 practical tasks and transfer. |
| 62 | Practical safety and accessibility | Addressed | §3 non-root synthetic workspace and budget. |
| 63 | Data protection | Bounded pass | §9 source integrity and collision checks. |
| 64 | Security and privacy | Addressed | §8 synthetic data, static DSL and spreadsheet caveat. |
| 65 | Redaction correctness | Out of scope | Owned by another scheduled lesson or module deliverable; not certified here. |
| 66 | Resource and cost awareness | Addressed | §§3–4,8 bounded resources; no paid compute. |
| 67 | Laboratory coverage | Reused | §11 Lab 05 handoff; not completed here. |
| 68 | Practical project coverage | Addressed | §9 mini-project; full projects separate. |
| 69 | Supporting document coverage | Reused | §§9,11 reference and evidence handoff. |
| 70 | Prerequisite management | Conditional | §1 exact older upstream revision unavailable. |
| 71 | Scope management | Addressed | §1 scope and ownership. |
| 72 | Learning outcomes | Addressed | §1.2 outcomes. |
| 73 | Assessment coverage | Addressed | §10 rubric and gates; learner pending. |
| 74 | Industry relevance | Addressed | §11 engineering applications. |
| 75 | Structural consistency | Structural pass | §1 exact filename and original tree preserved. |
| 76 | Objective fulfillment | Conditional | Missing live tools and inherited freeze requirements. |

### Finalization and change control

**Reviewed lesson candidate; unconditional freeze withheld.** Both native tool tracks remain documentation-based and require actual execution with recorded versions and independent output comparisons. Exhaustive dialect/conformance, cross-platform and exact older upstream-reference verification remain outstanding; earlier lesson freeze requirements are unchanged. The supplied verification aid is bounded and intentionally restricted. No learner mastery or complete module laboratory/project approval is claimed. Prior files remain unchanged. Revise only on explicit authorization, version the correction and rerun the relevant checks.

**Next scheduled file (28/59), subject to outstanding freeze requirements:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md`.
